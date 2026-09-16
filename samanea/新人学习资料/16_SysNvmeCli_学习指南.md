# `Samanea_Scripts/SysNvmeCli/` 学习指南

## 这个目录测的是什么

`SysNvmeCli` 专测 ScaleFlux **自研CLI工具/私有Log Page特性**，18个脚本，命名前缀`CLI_Sfx`（Sfx=ScaleFlux私有特性）或`SYS_CLI_`。和前面看过的很多"通用NVMe特性"目录（PI、TCG、Sanitize都是NVMe标准规范定义的）不同，本目录测的是**ScaleFlux基于标准NVMe Vendor-Specific命令扩展出来的私有调试/监控特性**，这些特性通常服务于"客户/现场工程师排查问题时能拿到更细粒度的内部状态信息"这个目的——所以学习这个目录，同时也是在学习"当你自己以后要debug一块盘时，可以用哪些私有命令拿到额外线索"。

三大类私有特性覆盖：**Slow IO阈值监控**（自动检测异常慢的IO）、**GC/WL事件日志**（记录垃圾回收/磨损均衡的触发历史）、**格式化耗时/在途IO查询**（性能与调试类查询工具）。

## 前置概念：ScaleFlux私有CLI特性

| 术语 | 含义 |
| --- | --- |
| **Slow IO（慢IO监控特性）** | 一个可配置的阈值监控机制：管理员可以给读/写分别设置一个延迟阈值（单位微秒），一旦某次IO的完成延迟超过这个阈值，控制器会把这次"慢IO事件"记录到一个专门的Log Page里，供后续排查"为什么某些IO偶尔变慢"这类难以复现的性能问题。这是**实际生产环境里定位偶发性能抖动**的重要工具——比起让客户自己猜测，直接查Slow IO Log能看到具体哪次IO、多大延迟触发了阈值 |
| **`SpecStruct.SlowIO`（阈值设置/读取封装）+ 阈值编码方式** | 设置阈值时用了一个略特殊的编码：`setValue = (threshold << 1) + writeOptValue`——把"阈值数值"左移1位后，用最低位表示"这个阈值是给写IO还是读IO用的"（`writeOptValue=1`表示写），这是典型的**位域编码**（一个寄存器里塞多个字段），读代码时留意这类"一个整数拆成多个字段"的模式在NVMe相关代码里很常见 |
| **`turnOnLatencyStatistic`（延迟统计前提开关）** | Slow IO功能依赖控制器先打开"延迟统计"这个基础开关，脚本里几乎每个Slow IO用例开头都要先`turnOnLatencyStatistic()`，收尾要关闭，这是这类特性测试的标准前后缀动作 |
| **GC Log / WL Log（垃圾回收与磨损均衡事件日志）** | 另一个私有Log Page，专门记录"什么时候触发了一次GC（垃圾回收）或WL（磨损均衡）"这类SSD内部维护事件的历史。`SpecStruct.GCLog`是读取封装。这类日志的价值在于——GC/WL是SSD内部自主决策触发的，外部无法直接控制，只能通过这类日志间接观测"控制器什么时候、因为什么触发了内部维护动作"，这对排查"为什么某段时间IO延迟突然变高"（往往和GC/WL活跃相关，可回顾[SystemPF指南](06_SystemPF_学习指南.md)里`trigState`的用法）很有帮助 |
| **PF / GSD（两种"日志应该清空"的触发条件）** | `PF`＝断电（Power Fail，非正常掉电）；`GSD`＝**Graceful ShutDown**（正常关机指令）。本目录里反复出现"PF或GSD后，Slow IO阈值应该被清0、GC Log应该被清空"这条规则——这两种关机方式虽然一个是异常一个是正常，但对这些**易失性配置/日志**来说都会导致同样的重置结果，这是这类特性设计上的一个统一约定，读代码时理解"PF和GSD在这里被同等对待"这一点很重要 |
| **`nvme format --ses`（格式化耗时/安全擦除等级）** | Format命令的`ses`参数：`0`=不做安全擦除（仅清空逻辑映射）、`1`=**User Data Erase**（用户数据擦除，效果上和[Sanitize的Block Erase](14_SysSanitize_学习指南.md)类似但走的是Format命令通道）、`2`=**Cryptographic Erase**（加密擦除）。`lbaf`（LBA Format索引）用于切换扇区大小（比如512B/4096B）。`SYS_CLI_FormatTime.py`系列脚本测的是这些不同组合下，Format命令**实际耗时**的统计数据（导出Excel），是一类"收集性能基线数据"而非单纯"Pass/Fail判定"的测试 |
| **In-flight IO Counter（在途IO计数查询）** | 一个私有查询命令，返回"当前控制器里有多少条IO命令已下发但尚未完成"，即队列深度的实时快照。这在**排查IO卡死/hang住**问题时非常有用——如果怀疑某次IO没有返回,现场查一下这个计数器，能快速判断"控制器认为自己手里还压着多少条命令"，辅助判断是主机侧驱动问题还是控制器侧问题 |

---

## 子分类

| 分类 | 特征 | 核心测试意图 | 代表脚本 |
| --- | --- | --- | --- |
| 1. SlowIO阈值设置基础 | `SetValidThresholdForWrite`/`SetValidThresholdForRead`、`SetInvalidThresholdForRW`、`DisableSlowIOForWrite`/`DisableSlowIOForRead` | 验证阈值的合法/非法值设置、读回一致性、禁用行为符合预期 | `CLI_SfxSlowIO_SetValidThresholdForWrite.py` |
| 2. SlowIO日志行为验证 | `CheckLogPageWithValidRWThreshold`、`CheckLogPageWithRandomlySetting` | 验证超过阈值的IO确实被记录到Slow IO Log里 | 归入类别1对比阅读 |
| 3. SlowIO + PF/GSD | `GetThresholdAfterSystemPF`、`GetThresholdAfterPFGSD` | 验证断电/关机后阈值和日志被正确清空 | `CLI_SfxSlowIO_GetThresholdAfterPFGSD.py` |
| 4. GC Log基础验证 | `CheckLogPageDuringGCWL`、`CheckLogPageAfterGCWLDone`、`CheckOverwrittenLogPageDuringGCWL`/`AfterGCWLDone` | 验证GC/WL触发时和完成后，日志记录的事件数与实际触发次数一致 | `CLI_SfxGCLog_CheckLogPageDuringGCWL.py` |
| 5. GC Log + PF/GSD | `LogClearAfterSystemPF`、`LogClearAfterPFGSD` | 验证断电/关机后GC Log被正确清空 | `CLI_SfxGCLog_LogClearAfterPFGSD.py` |
| 6. Format耗时统计 | `SYS_CLI_FormatTime`、`FormatTimeWithDirectIO` | 收集不同`ses`/`lbaf`/盘状态组合下Format命令耗时的性能基线数据 | `SYS_CLI_FormatTime.py` |
| 7. 在途IO查询 | `CLI_SfxGetInflightIO` | 验证读/写/Trim等不同IO场景下，在途IO计数查询值符合预期 | `CLI_SfxGetInflightIO.py` |

---

## 5 个代表脚本精读

### 1. `CLI_SfxSlowIO_SetValidThresholdForWrite.py` — 阈值设置基础（建议第一个读）

**一句话：** 打开延迟统计开关后，循环1000次（按weight缩放）随机生成一个合法阈值、设置进去、再读回来确认一致，同时确认"读+写阈值"两者互不干扰（本例只设写阈值，读阈值应该始终保持0）。是理解Slow IO这套私有特性调用方式最直接的入口。

**关键步骤：**

```128:139:Samanea_Scripts/SysNvmeCli/CLI_SfxSlowIO_SetValidThresholdForWrite.py
            setThreshold = self.random.randint(self.minThreshold, self.maxThreshold)
            setValue = (setThreshold << 1) + self.writeOptValue          # 位域编码:阈值左移1位+最低位标记读/写
            self.logger.info("Set value:\t{0}(0x{0:x}), threshold:\t{1}(0x{1:x})".format(setValue, setThreshold))
            self.slowIOInst.enableSlowIO(value=setValue)
            ...
            currentReadThreshold, currentWriteThreshold = self.slowIOInst.getSlowIORWThreshold()
            self.stepEnd(result=(currentWriteThreshold == setThreshold and currentReadThreshold == 0))  # 写阈值符合预期,读阈值保持0
```

**调用的命令/API：** `SpecStruct.LatStats().turnOnLatencyStatistic()`；`SpecStruct.SlowIO().enableSlowIO(value=)/disableSlowIO()/getSlowIORWThreshold()`（这些封装的底层是ScaleFlux私有的`sfx-nvme`扩展子命令，现场排查时可以用`sfx-nvme`工具直接查询/设置同样的Feature）。

**Pass/Fail 判定：** 设置后读回的阈值和预期不一致；每次循环开始前先校验"上一轮设置的值是否还保持"（`originWriteThreshold != currentWriteThreshold`），确保阈值是持久稳定的而不是意外被重置。

**如果它 fail 了：**
- 先确认失败是"设置就没生效"还是"设置生效了但读回被篡改"：现场用`sfx-nvme`（或对应CLI）手动执行一次同样的Set/Get Feature命令，确认底层命令层面的实际行为
- 如果是位域编码相关的问题（比如设置写阈值却影响了读阈值），重点检查传入的`value`计算是否正确——`(threshold << 1) + writeOptValue`这个编码方式如果阈值本身超出预期的位宽范围，可能会溢出污染标记位，现场记录清楚具体的`setThreshold`数值方便复现
- 确认"读+写阈值应该互不干扰"这条规则本身在当前固件版本上是否仍然成立（可能随固件迭代有调整）

---

### 2. `CLI_SfxSlowIO_GetThresholdAfterPFGSD.py` — 断电/关机后配置清零

**一句话：** 先设置好一个非0的Slow IO阈值，然后随机执行一次断电（PF）或正常关机（GSD），恢复后立刻查询阈值——**必须变回0**（阈值这类易失性配置不会被持久化保存），同时确认Slow IO Log也被清空。

**关键步骤：**

```150:160:Samanea_Scripts/SysNvmeCli/CLI_SfxSlowIO_GetThresholdAfterPFGSD.py
            afterPFGSDThreshold = self.slowIOInst.getSlowIORWThreshold()
            self.stepEnd(result=(not any(afterPFGSDThreshold)))       # 读+写阈值必须都变回0(全部为假值)
            # Step 6: Get slow IO log and check the log is empty.
```

**关键设计点：** 这是本目录里反复出现的"PF和GSD被同等对待"设计的直接体现——无论是异常断电还是正常关机指令，只要控制器重新初始化过，这类**运行时配置（非持久化Feature）**都应该回到默认状态。理解这一点后，遇到`GetThresholdAfterSystemPF`（只测PF）和`GetThresholdAfterPFGSD`（PF和GSD都测）这两个相似脚本时，就能明白为什么要分别覆盖——因为触发条件不同，但期望结果的判定逻辑相同。

**Pass/Fail 判定：** 断电/关机恢复后阈值非0，或Slow IO Log非空，判失败。

**如果它 fail 了：**
- 先确认触发的是PF还是GSD（现场查日志确认`PowerCycle`用的具体`powerType`，回顾[SystemPF指南](06_SystemPF_学习指南.md)的类型定义表），两种触发方式对控制器状态机的影响路径不同
- 如果阈值意外"保留"了断电前的值，说明这个本应是易失性的配置被意外持久化了（可能是固件某处误把它和持久化Feature的存储路径关联了），这类问题记录清楚具体保留的数值和设置时间点
- 用同样步骤在现场手动复现（设置阈值→执行同类型断电→查询），确认是否稳定复现还是偶发

---

### 3. `CLI_SfxGCLog_CheckLogPageDuringGCWL.py` — GC/WL事件计数一致性

**一句话：** 先把盘写满（触发GC的前提条件——只有盘用满了，垃圾回收才有意义），随机决定这一轮要观察多少次GC/WL事件（必须是奇数，用于覆盖不同的日志读取时机边界），持续跑后台FIO触发GC/WL活动、期间统计"应该产生的日志条数"，然后读取GC Log**逐条比对**，最后等GC/WL彻底空闲后再读一次日志确认变为空——验证"GC Log忠实记录了每一次GC/WL的开始，但不会为同一次GC/WL的持续过程重复记录"这条规则（对照`DESCRIPTION`里明确写的"record the start of GC/WL, not record the end of the last GC/WL"）。

**关键设计点：** 这个脚本的核心难点在于**"预期日志条数"要靠脚本自己在旁路统计出来，再拿去和控制器实际报告的日志比对**——这是一类"自己维护一份影子记录，再和被测系统的真实状态做比对"的验证模式，在GC/WL这种"由控制器自主决策、外部无法精确控制触发时机"的场景下特别常用（因为没法简单地"发一条命令、断言一个确定结果"，只能持续观察再事后比对）。

**Pass/Fail 判定：** 实际GC Log内容/条数与脚本旁路统计的预期不一致；GC/WL活动结束后日志未清空为空，均判失败。

**如果它 fail 了：**
- 先确认GC/WL确实被触发了（结合[SystemPF指南](06_SystemPF_学习指南.md)提到的`SpecStruct.GetGCInfo().trigState`交叉确认当时的GC/WL活跃状态），如果GC/WL根本没被触发，那么"日志条数不对"可能只是因为触发条件（盘写满程度、后台IO强度）不够，而不是日志功能本身有问题
- 如果确认GC/WL确实发生了但日志条数不匹配，现场直接查询GC Log的原始内容（对应的`sfx-nvme`子命令），和脚本记录的时间点比对，确认是"漏记"还是"重复记"
- 记录清楚这一轮触发的具体是GC还是WL（两者虽然都走同一个Log Page，但触发条件和内部机制不同），以及触发次数，方便开发定位具体哪种事件的记录逻辑有问题

---

### 4. `SYS_CLI_FormatTime.py` — 格式化耗时基线收集

**一句话：** 遍历`ses`（0/1/2三种安全擦除等级）× `lbaf`（0/1两种扇区格式）× 盘状态（满盘/空盘）的所有组合，各执行10次（按weight缩放）`nvme format`并记录耗时，取每种组合下的最大耗时值，连同盘的型号（OPN）、固件版本、容量信息一起导出成Excel报表。这是一类**性能基线收集类**脚本，和大部分"判定Pass/Fail"的脚本不同，它的主要产出是一份可供分析对比的数据报表。

**关键步骤：**

```95:102:Samanea_Scripts/SysNvmeCli/SYS_CLI_FormatTime.py
    def getFormatTime(self, ses, lbaf):
        startTime = time.time()
        cmdline = f"sudo nvme format {self.dev} --ses={ses} --lbaf={lbaf}"
        ...
        self.systemCmd.sendSystemCmd(cmdline=cmdline, showLog=True)
        endTime = time.time()
        return round(endTime - startTime, 1)          # 直接用命令执行前后的时间差作为耗时
```

**关键设计点：** 读这类"收集数据"型脚本时，不要机械地找"哪一行代码是断言失败条件"——它的价值更多在于产出的Excel报表本身（不同`ses`/`lbaf`/盘状态组合下Format耗时的对比），如果这类任务fail了，往往是**命令执行本身失败或超时**（Format命令没跑成功），而不是"耗时数值不符合预期"（脚本本身没有对耗时设硬性上限断言）。

**Pass/Fail 判定：** `nvme format`命令执行失败（非0返回或异常）判失败；导出Excel过程异常也可能导致任务不完整，但这通常不影响"设备本身是否正常"这一核心判断。

**如果它 fail 了：**
- 先确认是`nvme format`命令本身报错还是仅仅是耗时异常长导致触发了某个外层超时——现场手动执行同样的`sudo nvme format <dev> --ses=X --lbaf=Y`命令，确认实际报错信息
- 如果是耗时明显比历史基线（可以找同型号盘之前跑出的Excel报表对比）大幅增加，即使命令本身"成功"了，也值得作为性能回归线索报告给开发，尤其要注明具体是哪个`ses`/`lbaf`组合、满盘还是空盘状态下变慢

---

### 5. `CLI_SfxGetInflightIO.py` — 在途IO计数查询

**一句话：** 分别在空闲、纯写、纯读、混合读写+Trim等多种IO场景下持续查询"在途IO计数"，验证这个私有查询接口本身在各种负载状态下都能正常返回、数值随负载变化而合理波动（比如高并发randrw场景下，专门起一个独立线程持续采样这个计数器，观察其随时间的变化序列）。

**关键设计点：** 注意Step4混合IO+Trim场景里，用了一个**独立的采样线程**（`inflight_io_thread`）持续调用`getInflightIoCounter`，和主线程的FIO/Trim操作并行——这是"边施压边持续采样一个监控指标"的标准写法，比起"跑完负载后只查一次"，能拿到更完整的变化趋势数据，这类写法在需要观察某个指标随时间波动的场景里很常见，值得记住这个模式。

**Pass/Fail 判定：** 查询命令本身执行异常（超时/报错）判失败；部分脚本会检查计数值是否在合理范围内（比如空闲时应该接近0，高并发时应该明显大于0），具体断言以`stepEnd(result=...)`的判定条件为准。

**如果它 fail 了：**
- 先确认查询命令本身是否稳定可用——现场在负载运行时手动多次执行同一个查询命令，确认是否偶发超时/报错
- 如果查询到的数值明显不合理（比如高并发场景下持续返回0，或空闲时返回一个很大的非0值），现场结合当时的FIO负载参数（iodepth、numjobs）交叉核对，判断是查询接口本身的问题还是队列深度确实和预期不符（有可能是驱动/队列配置本身的问题，不一定是查询接口的Bug）
- 这类"实时监控类"查询接口，如果怀疑数值不准，可以对照系统自带的`iostat`（回顾[SysDatabase指南](05_SysDatabase_学习指南.md)提到的用法）交叉验证队列深度是否量级上大致吻合

---

## 推荐精读顺序

| 阶段 | 类别 | 建议脚本 | 为什么这么排 |
| --- | --- | --- | --- |
| 1 | SlowIO基础 | `CLI_SfxSlowIO_SetValidThresholdForWrite.py` | 先吃透阈值的位域编码方式和设置/读取的基本调用流程 |
| 2 | SlowIO+PF/GSD | `CLI_SfxSlowIO_GetThresholdAfterPFGSD.py` | 理解"易失性配置在PF/GSD后应清零"这一贯穿全目录的设计约定 |
| 3 | GC Log基础 | `CLI_SfxGCLog_CheckLogPageDuringGCWL.py` | 学习"旁路统计预期值再和被测系统实际状态比对"这一验证模式，适用于GC/WL这类不可精确外部控制的场景 |
| 4 | Format耗时 | `SYS_CLI_FormatTime.py` | 认识"性能基线收集类"脚本和普通Pass/Fail判定类脚本的区别 |
| 5 | 在途IO查询 | `CLI_SfxGetInflightIO.py` | 收尾，学习"独立采样线程持续观测监控指标"这一写法，同时了解这个查询工具在日常debug中的实际用途 |

---

## 小结：这个目录教会你什么

读完 `SysNvmeCli` 之后，你应该已经能：
- 理解ScaleFlux私有CLI特性和标准NVMe特性的区别——前者服务于"给现场工程师提供更细粒度的调试/监控手段"，这意味着你以后自己排查问题时，也可以考虑这些私有命令（Slow IO Log、GC Log、在途IO计数）能不能帮上忙
- 掌握Slow IO这套"阈值设置+超阈值事件记录"机制的基本用法，以及"位域编码"（一个整数塞多个字段）这种在NVMe相关代码里常见的写法
- 理解GC Log/WL Log的价值——在GC/WL这类控制器自主决策、无法被外部精确控制触发的场景下，日志是排查"为什么IO延迟突然升高"的关键线索
- 认识到"PF和GSD被同等对待、都应清零易失性配置"是这类特性设计上的统一约定，遇到类似规则时要理解这背后的逻辑一致性
- 学会区分"收集性能基线数据"类脚本（如Format耗时）和"判定功能对错"类脚本，前者失败排查的重点通常是"命令是否执行成功"而非"数值是否精确符合预期"
- 掌握"独立采样线程持续观测一个监控指标"这一实用写法，以及在排查IO卡死问题时如何借助"在途IO计数"这类工具快速定位问题范围
