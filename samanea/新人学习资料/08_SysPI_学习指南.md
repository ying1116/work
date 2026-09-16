# `Samanea_Scripts/SysPI/` 学习指南

> 编号接续 `07_SysCompatibility_学习指南.md` 之后，本篇为 `08`。

## 这个目录测的是什么

`SysPI` 是**端到端数据保护（Protection Information，简称 PI，行业内也叫 T10 DIF/DIX）专项目录**，27个脚本全部以 `SYS_PI_` 开头。PI 是 NVMe/SCSI 标准里定义的一种"额外校验数据"机制：格式化时给每个逻辑块（LBA）附加 8 字节的元数据（Metadata），里面包含 CRC 校验值（Guard）、应用标签（App Tag）、参考标签（Ref Tag），主机和盘之间传输数据时可以互相校验这 8 字节，从而在**硬件层面**发现"数据在传输/存储过程中被静默损坏"这类问题——这是数据库、企业存储场景非常看重的一个特性，比单纯依赖文件系统/应用层校验更底层、更可靠。

本目录测的就是"盘支持PI这个特性，并且在各种叠加场景（Reset/断电/GC/多NS/文件系统/固件升级……）下这个特性依然工作正常"。

## 前置概念：PI 专属术语

| 术语 | 含义 |
| --- | --- |
| **PI Type（1/2/3）** | NVMe规范定义的3种PI校验强度，脚本里的 `piTypeList = [1, 2, 3]`。Type 1/2 会校验 Guard+App Tag+Ref Tag 三项；Type 3 只校验 Guard+App Tag（不校验Ref Tag），脚本里对应 `pi_chk = "GUARD,APPTAG"`（Type3）或 `"GUARD,APPTAG,REFTAG"`（Type1/2） |
| **PRACT（Protection Information Action，格式化/IO时的关键开关）** | 决定这8字节PI数据"谁来管"：`pract=0` 时PI数据要跟着用户数据一起在主机和盘之间实际传输（所以这种模式下的blocksize要写成"4096+8=4104"这种精确字节数，脚本里的`blocksizeList_act0_4096`就是这么来的）；`pract=1` 时PI由**控制器自动生成/剥离**，主机侧完全不用管这8字节，blocksize可以写成正常的"4k/8k"（`blocksizeList_act1`）。脚本注释里特别标注"PRACT 1 not support in qunice"——说明不同芯片平台对PRACT 1的支持程度不同，这也是产品特性差异的一个典型例子 |
| **`ms=1`（Metadata Size标志）+ `lbaf`（LBA Format）** | 格式化命令 `formatDevs(lbaf=, pi=, ms=1)` 里，`lbaf` 选择用哪种LBA Format（不同lbaf对应不同的扇区大小+metadata大小组合），`ms=1`表示这次格式化要带metadata（即带PI），脚本里限定`lbafList = [2, 3]`是因为"fio不支持Storage Tag"这种更复杂的metadata格式，所以只测相对常见的lbaf组合 |
| **`/dev/ngXnY`（NVMe Generic字符设备）+ `ioengine=io_uring_cmd`** | PI相关字段（`pi_act`/`pi_chk`）是NVMe Passthru命令层面的参数，Linux标准块设备接口（`/dev/nvmeXnY`）不支持直接传这些参数，所以PI测试都要切到字符设备`/dev/ngXnY`，并用fio的`io_uring_cmd`这种支持NVMe命令直通（passthru）的ioengine——这个组合和`SysKPIO`目录里做KPIO测试用的方式完全一致，属于Samanea框架里"测vendor扩展字段"的标准套路 |
| **`CheckSGLSupport()`** | Quince平台"PI + SGL（Scatter Gather List，一种I/O数据描述方式）"这个组合不支持，几乎每个PI脚本格式化后都会调用`self.CheckSGLSupport(randomSet=1)`临时关闭SGL、测完再`recover=True`恢复，这是一个平台限制导致的固定套路，遇到不用纠结原理 |
| **Host Behavior Support（`setHostBehavior`）+ `FeatureID16h.bin`** | 部分场景（如`IOWithPRACT1`）在格式化前要先用 Set Features（Feature ID `0x16`）告诉控制器"主机支持哪些高级行为"，`FeatureID16h.bin`是这条命令要下发的二进制数据，属于NVMe规范里的标准可选Feature，PRACT 1等高级PI用法可能依赖这个前置设置 |
| **`sfx-status` / 兼容性/GC/WL联动** | PI只是"加了8字节校验"，并不改变盘内部GC（垃圾回收）、WL（磨损均衡）等机制的运行逻辑——本目录里 `MixGC`/`MixWLAndRDD` 等脚本测的正是"开了PI之后，这些盘内部机制依然正常工作、数据依然完整"，验证PI功能和盘的核心存储机制没有相互干扰 |

---

## 子分类

| 分类 | 特征 | 核心测试意图 | 代表脚本 |
| --- | --- | --- | --- |
| 1. 基础PI功能（PRACT 0/1） | `BasicIOTest`、`IOWithPRACT1`、`FS_BasicIOTest`、`RandCreateNSWithDiffPIType` | 验证PI Type1/2/3 + PRACT0/1各种组合下，全盘写读数据不出错，是PI最基础的正确性验证 | `SYS_PI_BasicIOTest.py` |
| 2. PI + Reset/断电 | `MixReset`、`IOMixReset`、`RandCreateNSWithSystemPF`、`RandIOMixIdleAndPF` | 验证控制器复位或系统断电这类"控制器状态被打断"的场景下，PI校验依然正常，不会因为复位而误报/漏报校验错误 | `SYS_PI_MixReset.py` |
| 3. PI + 多命名空间(NS) | `MultiNSWithIO`、`MaxCreateNSWithIOTest`、`MultiNSWithFSAndSysPF`、`FS_MultiNSWithSystemPF`、`RepeatDetachAttachNSDuringIO` | 验证多个NS各自独立开启/使用PI时互不干扰，以及NS的Attach/Detach操作不影响PI数据完整性 | `SYS_PI_MultiNSWithIO.py` |
| 4. PI + 文件系统/容量变更 | `RandIOWithFS`、`ExpansionNSWithIO`、`MixChangeCapacity` | 验证在文件系统层、以及NS容量扩容(Extend Namespace)这类会改变底层LBA映射的操作下，PI数据不丢失、不错位 | `SYS_PI_RandIOWithFS.py` |
| 5. PI + GC/WL/固件升级 | `MixGC`、`MixWLAndRDD`、`MixFWUpdate` | 验证PI功能和盘内部核心机制（垃圾回收、磨损均衡）、以及固件升级操作互不干扰 | `SYS_PI_MixGC.py` |
| 6. PI + 特殊IO模式/工具 | `IOStressSeqrw`、`IOStressRandrw`、`MixDDCommand`、`NVmeCompare`、`NVmeCliWithStorageCheck`、`MultipleThreadsWriteWithRandomCompression`、`MixOOS` | 验证Linux `dd`命令、`nvme compare`命令、多线程压缩数据等更贴近真实使用场景的IO模式下PI依然生效；`MixOOS`测的是OOS（Out Of Space，空间耗尽后触发的内部行为）叠加场景 | `SYS_PI_IOStressRandrw.py` |

**环境依赖提醒：** 多个脚本`<COMMENT>`里标注"Env needs Redhat9"，说明PI相关的`io_uring_cmd`/字符设备操作对内核版本有一定要求，如果在旧系统环境上跑遇到奇怪的环境错误，先确认操作系统版本。

---

## 5 个代表脚本精读

### 1. `SYS_PI_BasicIOTest.py` — PI最基础的写读验证（建议第一个读）

**一句话：** 随机挑一种LBA Format和PI Type格式化盘，然后分别用`pract=0`和`pract=1`两种模式各做一轮"全盘写→全盘读"，验证两种PRACT模式下数据（连带PI校验）都正确，读写完还原成默认格式（无PI）。这是理解PRACT 0/1两种模式区别最直接的入口脚本。

**关键步骤：**

```96:123:Samanea_Scripts/SysPI/SYS_PI_BasicIOTest.py
        lbaf = random.sample(self.lbafList, 1)[0]
        pi = random.sample(self.piTypeList, 1)[0]
        pi_chk = "GUARD,APPTAG" if pi == 3 else "GUARD,APPTAG,REFTAG"
        self.formatDevs(devList=self.devList, lbaf=lbaf, pi=pi, ms=1)     # 带PI格式化
        self.CheckSGLSupport(randomSet=1)                                 # 平台限制:关闭SGL
        for pi_act in self.pi_actList:                                    # 依次测pract=0、pract=1
            if pi_act == 0:
                self.blocksize = ...(精确到"4096+8"这种字节数)
            else:
                self.blocksize = ...(正常的"4k/8k"字符串)
            self.writeList = [{"filename": filename, ..., "pi_act":pi_act, "pi_chk":pi_chk,
                                "ioengine": "io_uring_cmd", ...} for filename in self.ngList]
```

**调用的命令/API：** `self.formatDevs(pi=, ms=1)`（格式化并启用PI）；`FIO.FIO().runBgFIOByMultipleThreads()`，关键fio参数是`pi_act`/`pi_chk`/`ioengine=io_uring_cmd`；`self.CheckSGLSupport()`。

**Pass/Fail 判定：** fio写/读任一线程返回非零（`self.fioexe.fioResultList`里有非空项）即判定`CaseFail`——fio内部会自动校验PI（Guard CRC/App Tag/Ref Tag不匹配时fio本身会报错），不需要脚本额外做数据比对。

**如果它 fail 了：**
- 先看是`pi_act=0`还是`pi_act=1`那一轮失败，两种模式的失败原因指向完全不同：`pract=0`失败大概率是主机传输的PI数据本身有问题（比如blocksize算错、metadata没对齐）；`pract=1`失败大概率是控制器自动生成/校验PI这一层逻辑有问题
- 现场查看对应的fio输出日志（`write-xxx.sum`/`read-xxx.sum`），fio报的PI校验错误信息里会带具体是哪一项（Guard/App Tag/Ref Tag）不匹配，可以据此判断问题类型（Guard不对通常是数据本身损坏，Ref Tag不对通常是LBA错位）
- 确认操作系统版本（`Redhat9`要求）和`/dev/ngX`字符设备是否存在（`ls /dev/ng*`），字符设备缺失说明驱动没有正确暴露PI passthru接口

---

### 2. `SYS_PI_IOWithPRACT1.py` — 专测PRACT 1（控制器自动处理PI）

**一句话：** 固定只测`pract=1`模式（`self.pi_act = 1`），并且格式化前先发Set Features(Feature ID 0x16)设置Host Behavior Support，全盘写读一遍。脚本注释明确写"pract 1 not support in qunice, verify in intel card"——**这是一个平台差异的活教材**：同样是PI功能，不同芯片平台的支持程度不同，脚本本身要跟着目标平台调整。

**关键步骤：**

```100:110:Samanea_Scripts/SysPI/SYS_PI_IOWithPRACT1.py
        datafile ="{}/FeatureID16h.bin".format(...)
        for devNum in range(self.getDevices()):
            self.setHostBehavior(devNum=devNum, data=datafile)      # 先声明主机行为支持
        lbaf = random.sample(self.lbafList, 1)[0]
        pi = random.sample(self.piTypeList, 1)[0]
        self.formatDevs(devList=devList, lbaf=lbaf, pi=pi, ms=1)
        self.CheckSGLSupport(randomSet=1)
```

**关键设计点：** 和脚本1的`blocksizeList_act0_4096`（"4096+8"这种精确字节数）对比，本脚本的`blocksizeList = ["4k", "8K", ...]`是正常字符串——这就是`pract=1`模式下主机侧完全不用关心8字节PI数据的直接体现，写代码时blocksize可以用最自然的写法。

**Pass/Fail 判定：** 与脚本1相同，fio写/读结果非零即Fail。

**如果它 fail 了：**
- 第一步确认当前测试的平台是否真的支持PRACT 1（脚本注释已经提示"qunice不支持"），如果是在不支持的平台上跑了这个脚本，属于用例选择问题而不是产品Bug
- 如果平台支持但仍失败，检查`setHostBehavior`这一步是否成功（现场用`nvme get-feature <dev> -f 0x16`确认当前生效的Host Behavior配置），前置设置失败会直接导致后续PRACT 1行为异常

---

### 3. `SYS_PI_MixReset.py` — PI + 5种Reset叠加

**一句话：** 遍历5种Reset类型（`HotReset`/`resetByLinkDown`/`resetByFLR`/`resetByNSSRC`），每种Reset下再遍历所有IO模式（write/read/randrw/trim……）×多种blocksize×多种队列深度的组合，后台跑PI IO的同时发Reset命令，验证Reset不会破坏PI校验逻辑；如果是`interruptFIOList`里的Reset类型（本身就会打断IO），则允许fio提前退出但不能报错。

**关键步骤：**

```126:141:Samanea_Scripts/SysPI/SYS_PI_MixReset.py
                        self.fioexe.runBgFIOByMultipleThreads(kwargsList=self.fioList)
                        time.sleep(10)
                        if not all(threadIns.is_alive() for threadIns in self.fioexe.bgFioThreadList):
                            raise SamaneaError.CaseFail(...)              # IO没起来就直接判失败
                        for devNum in range(self.getDevices()):
                            self.reset.reset(devNum=devNum, resetType=resetType)   # 发Reset
                        time.sleep(3)
                        if self.checkFIOrunning():
                            waitFlag = 0
                            if resetType not in self.interruptFIOList:
                                raise SamaneaError.ExceptError("FIO is not running!!!")  # 不该被打断的Reset类型,IO却没了->报错
```

**Pass/Fail 判定：** ①后台IO没能正常起来直接Fail；②非"预期会打断IO"的Reset类型执行后IO意外消失→Fail；③每种Reset遍历完后，用固定的128k/32qd写入做"最终健康检查"，任何fio失败都判Fail。

**如果它 fail 了：**
- 先确定是哪种`resetType`触发的失败，5种Reset对应不同的复位层级（PCIe链路层 vs 控制器层 vs NVM子系统层），复位层级越"深"，理论上受影响的范围越大，可以对照 [`SysReset`目录学习指南](12_SysReset_学习指南.md) 理解每种Reset的具体含义
- 如果是"预期IO会被打断"的Reset类型（`interruptFIOList`）之后IO却没能恢复→现场跑`nvme reset <dev>`手动确认盘是否真的能重新响应
- 如果是"最终健康检查"那一步失败→说明经过一整轮各种Reset+PI IO组合测试后，盘的状态已经出现异常，需要结合`dmesg`看是否有持续累积的错误（比如某种Reset反复发送后controller出现了resource leak）

---

### 4. `SYS_PI_MultiNSWithIO.py` — PI + 多命名空间隔离性

**一句话：** 验证在同一张盘上创建多个NS，每个NS各自独立跑随机PI IO时互不影响——这是把 [`SysNamespace`目录](11_SysNamespace_学习指南.md) 里"多NS隔离性"的验证思路和PI特性结合起来的典型叠加场景脚本。

**关键设计点：** 由于每个NS可能有不同的容量/扇区配置，脚本在给每个NS构造fio参数时要分别处理各自的`pi_chk`/blocksize计算逻辑，这也是"多NS + 特殊字段"类脚本的通用套路——不能假设所有NS配置完全一致。

**Pass/Fail 判定：** 各NS上的fio任务分别校验结果，任何一个NS的PI校验失败都会导致整体Fail；同时暗含"其它NS的IO不应该受到某个NS异常的影响"这层隔离性要求。

**如果它 fail 了：**
- 先确认是所有NS都失败还是只有某个特定NS失败——只有单个NS失败大概率是该NS自身配置（容量/PI Type）问题；所有NS都失败则更可能是控制器级的PI处理逻辑问题
- 现场用`nvme id-ns <dev> -n <nsid>`确认失败NS的实际PI/LBA Format配置和脚本预期是否一致

---

### 5. `SYS_PI_MixGC.py` — PI + GC 叠加，验证核心存储机制不受影响

**一句话：** 通过长时间随机写触发盘内部GC（垃圾回收），验证GC搬移数据（Valid Data Relocation，把有效数据从旧的物理位置搬到新位置）过程中，每个LBA对应的PI校验数据（尤其是Ref Tag，因为它和LBA强绑定）依然被正确地一起搬运，不会出现"数据搬对了、PI校验值却对不上"的情况。

**关键设计点：** 这类"PI + 内部机制"叠加场景，本质上是在验证一个很容易被忽视的实现细节——**GC等内部数据搬移操作必须是"PI感知"的**，如果GC模块的实现没有专门处理好metadata的搬运，PI数据和用户数据就可能"脱节"，这种bug非常隐蔽（用户数据本身是对的，只是校验值跟原来LBA的Ref Tag不匹配了），只有专门做PI校验的测试才能发现。

**Pass/Fail 判定：** 长时间fio读写过程中任意一次PI校验失败（fio内部报Guard/App Tag/Ref Tag错误）即判定失败。

**如果它 fail 了：**
- 这类失败**优先级通常较高**，因为它暴露的是产品核心机制（GC）和PI特性的耦合问题，而不是简单的边界条件问题
- 现场结合`sfx-status`确认失败发生时盘是否确实处于GC活跃状态（`Physical Used Ratio`较高、`trigState`显示GC进行中），如果GC都没有真正触发，说明这次失败和GC无关，要重新定位根因
- 记录失败时具体的LBA地址（fio报错信息里会带），配合`nvme error-log`看是否有对应的介质错误记录，帮助区分"是GC搬移逻辑bug"还是"底层介质本身的Uncorrectable错误碰巧发生在这个时间点"

---

## 推荐精读顺序

| 阶段 | 类别 | 建议脚本 | 为什么这么排 |
| --- | --- | --- | --- |
| 1 | 基础PI功能 | `SYS_PI_BasicIOTest.py` | 先吃透PRACT 0/1两种模式的本质区别，这是理解本目录所有其它脚本的基础 |
| 2 | 平台差异 | `SYS_PI_IOWithPRACT1.py` | 理解不同硬件平台对PI高级特性支持程度不同，读脚本时要留意`<COMMENT>`里的平台限制说明 |
| 3 | Reset叠加 | `SYS_PI_MixReset.py` | 结合[SysReset指南](12_SysReset_学习指南.md)理解5种Reset类型，学习"预期会打断IO"和"不该打断IO"两类判定逻辑的区分 |
| 4 | 多NS叠加 | `SYS_PI_MultiNSWithIO.py` | 结合[SysNamespace指南](11_SysNamespace_学习指南.md)理解多NS隔离性和PI的组合验证 |
| 5 | 内部机制叠加 | `SYS_PI_MixGC.py`、`SYS_PI_MixWLAndRDD.py` | 理解PI和GC/WL这类盘内部核心机制解耦验证的重要性，这类问题隐蔽性最高，也最考验产品实现质量 |

---

## 小结：这个目录教会你什么

读完 `SysPI` 之后，你应该已经能：
- 理解PI/T10 DIF的基本原理（Guard/App Tag/Ref Tag三项校验），以及PRACT 0/1两种模式的本质区别——这是数据完整性保护特性里最基础的一层知识
- 知道PI相关测试为什么都要走`/dev/ngX`字符设备+`io_uring_cmd`这条路径，这个套路在`SysKPIO`等其它"vendor扩展字段"测试目录里同样适用
- 学会"某特性 + 盘的核心机制（GC/WL/Reset/多NS）"这种叠加测试的通用排查思路：先确定叠加的另一方是否真的被触发/命中，再判断问题是出在特性本身还是两者的耦合层
- 理解为什么这类"特性正确性"测试特别看重PI这种硬件级校验手段——它能发现应用层/文件系统层校验发现不了的、更底层的数据静默损坏问题
