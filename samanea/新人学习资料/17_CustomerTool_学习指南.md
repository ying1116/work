# `Samanea_Scripts/CustomerTool/` 学习指南

## 这个目录测的是什么

`CustomerTool` 专测 **ScaleFlux 面向客户交付的周边工具**——`sfx-status`、`sfx-cap-info`、`sfx-nvme`、`sfx-recovery`、Windows版`Sfx-windows-tool`等，共38个脚本，命名前缀`CT_`（Customer Tool）。

和前面看过的所有目录都不一样：那些目录测的是**盘本身的行为**（IO、断电、加密、复位……），而 `CustomerTool` 测的是**"人/客户用来观测和管理这块盘的软件工具"本身是否可靠**。这类工具的价值在于——现场工程师、客户运维、你自己以后debug fail case时，都要靠这些工具去"看"盘的状态，如果工具本身的输出就是错的、或者输出方式不一致、或者查询工具用久了会拖累性能，那排查问题就变成了"盲人摸象"。所以这个目录的测试思路核心是**"工具的输出必须准确、多种获取方式之间必须一致、工具本身不能拖累盘的正常使用"**。

学这个目录还有一个额外收获：因为这些脚本本身就是"如何正确使用/解读`sfx-status`等工具"的详细示例，读完你会更清楚**自己以后拿到一个真实fail case时，该怎么用这些工具去现场排查**——这正好呼应你最初提的需求。

## 前置概念：客户工具家族

| 术语 | 含义 |
| --- | --- |
| **`sfx-status`（一键健康状态查询）** | 最常用的现场排查工具，一条命令输出盘的型号、容量、固件版本、SMART健康信息、Critical Warning（关键告警位）等汇总信息。框架里封装成`self.CheckSfxStatus()`方法，几乎贯穿本目录所有`CT_CheckSfxStatus*`脚本——**这是你以后现场排查任何fail case时第一条应该执行的命令**，回顾[Debug排查手册](02_Debug排查手册.md)里也提到过它 |
| **Critical Warning（关键告警位）** | `sfx-status`输出里的一组位标志，每一位代表一类严重异常：`Media error`（介质错误，回顾[SysFIO](03_SysFIO_学习指南.md)里的`errCode`概念）、`Backup Capacitor Status Bad`（备用电容故障——电容是断电保护机制的关键硬件，坏了意味着断电时可能无法完成必要的数据落盘，这是极高优先级的硬件告警）、`Temperature too high`（温度过高保护）、`Read/Write lock mode`（读写锁定模式，通常在容量耗尽/严重错误后触发的自我保护状态）。本目录大量脚本通过人工注入对应的异常条件（如温度模拟、容量耗尽）验证这些告警位被正确置位 |
| **Formatted Capacity / Free Capacity / mapSize（容量口径三件套）** | `sfx-status`里几个容易混淆但很关键的容量字段：**Max Formatted Capacity**（按GB向上取整后的最大可格式化容量）、**Current Formatted Capacity**（当前实际已用于命名空间的容量，GB对齐）、**Free Capacity（以lbacount计）**（剩余可分配的逻辑块数）。这几个字段的计算和**mapSize/mapUnit**（映射粒度，可设为4k/8k/16k，粒度越大意味着地址映射表越省内存但容量分配的最小单位越大）密切相关——这组测试验证的是"多命名空间场景下，删除/创建/扩容NS时，这几个容量字段的联动变化是否符合设计规则"，属于**数据展示的正确性**而非功能性IO测试 |
| **stdout / rawBin / SPDK Buffer（三种数据获取路径的一致性）** | 本目录里反复出现的核心测试范式：同一份信息（比如容量、延迟统计、SMART Log），`sfx-nvme`工具至少有三种拿到它的方式——①直接看命令行**格式化打印**的文本（stdout）；②拿到命令返回的**原始二进制Buffer**自己按协议解析（rawBin decode）；③在SPDK用户态驱动模式下，直接读**SPDK的内存Buffer**解析（SPDK buffer decode）。**这三条路径最终解析出来的数值必须完全一致**——如果不一致，说明工具在"格式化打印"或"某条解析路径"上存在bug，哪怍底层数据是对的，呈现给用户的也可能是错的 |
| **`sfx-recovery` + Golden/User模式 + RFS（故障恢复机制）** | 盘的固件运行在两种模式下：**User模式**（固件版本号形如`Uxxxxxxx`，正常工作模式）和**Golden模式**（固件版本号形如`Gxxxxxxx`，一个极简的恢复模式/安全模式，类似电脑的BIOS恢复模式）——当正常固件损坏无法启动时，控制器会退回Golden模式，此时只有`sfx-recovery`工具能用（`setBootOption`切换启动模式、`updateNorImg`重新刷写NOR闪存里的固件镶像bl2/bl3、`rebuildRFS`重建根文件系统分区）。这是盘"固件损坏后能否被救回来"的最后一道保险，`CT_CheckSfxRecoveryWithUpdateNorSameImgDuringGolden.py`就是验证这条恢复链路本身可靠 |
| **NAND vs NOR（两种存储介质，日志Dump位置）** | 盘上其实有两块闪存：**NAND**（大容量，存用户数据和大部分固件/日志）和**NOR**（小容量但更可靠，存最基础的启动代码和关键配置，即使NAND损坏也不受影响）。`evt-log-dump --storage=0`（NAND）和`--storage=1`（NOR）分别从两块介质各自的事件日志区导出，Golden模式恢复用的固件镶像也是刷到NOR上的 |
| **VU命令（Vendor Unique，回顾）+ `get-psid`交叉校验** | 已在[CustomerTool早期精读](../Samanea_新人上手指南.md)和其它目录反复出现：VU命令是走NVMe Admin Passthru通道直接发送厂商自定义Opcode。`get-psid`的测试思路是**"用`sfx-nvme`工具查一次PSID（TCG的Physical SID密码，通常印在盘的标签上），再直接发VU命令查一次，两者必须一致"**——这也是"多路径一致性"范式的一个具体应用 |
| **命名空间ID边界值（`-n`参数：`None`/`0`/`0xffffffff`合法，`1`~`0xfffffffe`视场景而定）** | 很多`sfx-nvme`子命令支持`--namespace-id`参数：不传（`None`）通常代表"当前活跃NS"，`0`和`0xffffffff`是NVMe规范里的特殊值（`0xffffffff`常表示"广播/所有NS"），中间的具体数字`1~0xfffffffe`代表某个确切的NS编号——但如果这个具体编号对应的NS不存在，命令应该报错拒绝。这类脚本系统性遍历这些边界值组合，验证参数校验逻辑正确 |
| **工具兼容性矩阵（SPDK版本/`nvme-cli`版本/Python版本/固件版本）** | `CT_SFXTool_WithDiffSPDK.py`、`CT_SfxNvme_NvmeCLIDiffVersionCompatibility.py`、`CT_SfxNvme_PythonDiffVerisonCompatibility.py`、`CT_SFXTool_FWDiffVersionCompatibility.py`都是"拿同一套核心校验逻辑，在一个依赖库/依赖工具的版本矩阵上重复跑一遍"——因为客户的实际部署环境千差万别（不同的Linux发行版自带不同版本的`nvme-cli`/Python/SPDK），这类矩阵测试的目标是**兼容性覆盖面**，而不是发现新的功能性问题 |
| **`static-nvme`（对照实现，交叉验证）** | 一个和`sfx-nvme`功能重叠但独立实现的工具（`CT_SFXTool_WithStaticNVMe.py`），测试思路是拿两个独立实现的工具跑同样的查询命令，**逐字段比较输出是否一致**——这也是"多路径一致性"范式的另一种体现，只不过这次比的是两个不同的工具实现，而不是同一个工具的不同解析路径 |

---

## 子分类

| 分类 | 特征 | 核心测试意图 | 代表脚本 |
| --- | --- | --- | --- |
| 1. sfx-status基础状态/告警位 | `CT_CheckSfxStatusWithMediaError`、`WithCapacitorStatusBad`、`WithTemperatureChange`、`WithLsblkReadOnly`、`WithAbnormal`、`NotAddPara`/`AddPara`、`ChkPercentageUsed`、`WithWriteRead` | 验证各类异常条件下Critical Warning正确置位，基础字段（读写量/寿命百分比等）准确 | `CT_CheckSfxStatusWithMediaError.py` |
| 2. sfx-status容量口径 | `MultiNSFormattedCapGBAlignAndFreeCapacity`、`SingleNSFormattedCapGBAlignandFreeCapacity` | 验证多/单命名空间场景下容量相关字段的联动变化规则 | `CT_CheckSfxStatusMultiNSFormattedCapGBAlignAndFreeCapacity.py` |
| 3. sfx-status驱动/杂项场景 | `WithNvmeCmdWithDriverDrift`、`WithOtherScenario` | 验证驱动切换、GSD/PF/Trim/Reset/Admin命令等多场景叠加下状态展示一致 | 归入类别1对比阅读 |
| 4. sfx-cap-info输出与性能 | `CheckSfxCapInfoOutput`、`OutputWithIO`、`NotImpactSeqWritePerf`、`NotImpactRandWritePerf` | 验证容量信息输出规则、实时性(<30ms)、以及查询工具本身不影响正常IO性能 | `CT_CheckSfxCapInfoOutput.py` |
| 5. sfx-nvme多路径一致性 | `LatStatsConsistency`、`QueryCapConsistency`、`SmartLogAddOptionsAndConsistency`、`EvtLogDump`、`NorEventLogDumpBasicCheck` | 验证stdout/rawBin/SPDK Buffer三条数据路径解析结果一致，以及NAND/NOR日志导出正确 | `CT_SfxNvme_LatStatsConsistency.py` |
| 6. sfx-nvme边界值/健壮性 | `EvtLogDump`（含namespace-id边界）、`SmartLogAddOptionsAndConsistency`、`EvtLogDumpTimeConsumption` | 验证非法命名空间ID被拒绝、非法设备路径报错、导出命令不会因异常状态hang死 | `CT_SfxNvme_EvtLogDumpTimeConsumption.py` |
| 7. Golden/Nor恢复机制 | `CheckSfxRecoveryWithUpdateNorSameImgDuringGolden` | 验证固件损坏进入Golden模式后，通过`sfx-recovery`刷NOR镶像+重建RFS能成功恢复到正常运行状态 | `CT_CheckSfxRecoveryWithUpdateNorSameImgDuringGolden.py` |
| 8. 工具兼容性矩阵 | `CT_SFXTool_WithDiffSPDK`、`WithStaticNVMe`、`FWDiffVersionCompatibility`、`CT_SfxNvme_NvmeCLIDiffVersionCompatibility`、`PythonDiffVerisonCompatibility` | 验证工具在不同SPDK/nvme-cli/Python/固件版本组合下均可正常工作 | `CT_SFXTool_WithStaticNVMe.py` |
| 9. Windows工具人工测试 | `CT_SfxWinTool_BasicManualTest`、`ReadOnlyModeManualTest`、`SFXCli_ManualTest` | 提供人工测试checklist（`input()`引导），覆盖Windows版工具的GUI功能点 | `CT_SfxWinTool_BasicManualTest.py` |

---

## 5 个代表脚本精读

### 1. `CT_CheckSfxStatusWithMediaError.py` — sfx-status告警位基础（建议第一个读）

**一句话：** 先确认盘正常状态下`sfx-status`没有任何Critical Warning，然后人为注入一次介质错误（Media Error，通常通过VU命令模拟坏块超限等场景），验证`sfx-status`能立刻在Critical Warning字段里体现"Media error"这个告警位，最后恢复正常状态确认告警位清除——是理解本目录最核心的"注入异常状态→查工具输出→核对告警位"这套标准范式的最直接入口。

**调用的命令/API：** `self.CheckSfxStatus(Warning="Media error")`（框架封装，内部执行`sfx-status`并解析比对预期告警字符串）；`Buffer.Buffer()`/VU命令注入介质错误。

**Pass/Fail 判定：** 注入异常后`sfx-status`未展示对应Critical Warning，或异常恢复后告警位未清除，判失败。

**如果它 fail 了：**
- 先现场手动执行`sfx-status <dev>`，人眼确认输出里`Critical Warning`字段的实际内容，和脚本预期的字符串（比如`Media error`）做逐字比对——注意，即使实际逻辑状态是对的，如果只是**告警字符串的文案措辞变了**（固件升级后措辞微调），也会被脚本判失败，这类问题优先确认是不是纯文本层面的不匹配
- 如果确认告警位确实没有置位，进一步用`nvme smart-log <dev>`直接查底层SMART/Health Log里的`critical_warning`原始位域值，确认问题是在"固件没上报"还是"`sfx-status`工具解析展示时丢了这一位"

---

### 2. `CT_CheckSfxStatusMultiNSFormattedCapGBAlignAndFreeCapacity.py` — 容量口径联动规则

**一句话：** 在4k/8k/16k三种mapSize设置下依次测试：先删掉所有NS、创建若干个总容量小于Provisioned Capacity的小命名空间，检查`Max Formatted Capacity`/`Free Capacity(lbacount)`/`Current Formatted Capacity(GB对齐)`三个字段是否符合预期公式；删掉第一个NS后确认`Free Capacity`不受影响（因为容量口径按"曾经分配过的最大值"计算，不因删除而立即释放）但`Current Formatted Capacity`会变化；持续扩容最后一个NS直到`Free Capacity`耗尽为0；验证此时无法再继续扩容。

**关键设计点：** 这类脚本的核心难点在于**容量字段之间"什么该变、什么不该变"的规则本身就很反直觉**——例如删除一个NS，直觉上"空闲容量应该增加"，但脚本明确验证的是`Free Capacity(lbacount) not change`。读这类脚本前一定要先仔细读`<STEPS>`里每一步对应的**预期结果描述**，不要凭常识猜测，容量口径的具体规则是ScaleFlux产品设计决定的，不是通用存储常识。

**Pass/Fail 判定：** 任何一步容量字段的实际值与按规则计算出的预期值不一致，判失败；耗尽后仍能继续扩容（说明容量上限没有被正确限制）判失败。

**如果它 fail 了：**
- 先把失败具体定位到`<STEPS>`里的哪一步（比如是Step6"删除后Free Capacity不变"还是Step7"扩容到耗尽"），每一步验证的规则不同，混在一起排查容易找错方向
- 现场执行`sfx-status <dev>`配合`nvme list-ns <dev>`，把当前实际的NS列表、每个NS的NSZE/NCAP，和脚本记录的预期值逐一列出来对比，容量类问题几乎都需要这种"手工摆数据核对公式"的排查方式
- 记录清楚当时用的mapSize（4k/8k/16k），如果只在特定mapSize下失败，问题更可能和该粒度下的容量对齐计算逻辑有关

---

### 3. `CT_SfxNvme_LatStatsConsistency.py` — 三路径一致性验证的标准范式

**一句话：** 先确认延迟统计功能默认关闭时读到的值是0，打开后（`turnOnLatencyStatistic`，对应Set Feature 0xE2）用固定的4K随机读/写各跑两轮5分钟——**第一轮验证`stdout`格式化输出的总IO计数/平均延迟与FIO自己汇总的结果一致，第二轮验证`rawBin`原始二进制解码出来的数值同样与FIO结果一致**，两轮都通过才能说明这个统计特性无论走哪条解析路径都准确。

**关键步骤：**

```110:134:Samanea_Scripts/CustomerTool/CT_SfxNvme_LatStatsConsistency.py
                self.fioexe.runFIO(mode="randwrite", iodepth=1, blockSize="4k", numjobs=1, runTime=self.testTime, output=outputWrite, latencyLog=latencyLogWrite, setSaveTime=False)
                avgClat, readCountInFioSum, writeCountInFioSum = self.latStatsInst.getinfoFromFioSum(writeFioSumFromFIO)
                ret = self.latStatsInst.getLatencyStatistic(write=True, rawBin=False)
                self.latStatsInst.checkSfxNvmeWithFio(stdout=ret, checkTotalCount=writeCountInFioSum, checkAvgLatency=avgClat)   # 第1轮:比对stdout
                ...
                self.latStatsInst.getLatencyStatistic(write=True, rawBin=True)
                count, _, _ = self.latStatsInst.latStatsAnalysis()
                self.latStatsInst.checkSfxNvmeWithFio(count=count, checkTotalCount=writeCountInFioSum, checkAvgLatency=avgClat)  # 第2轮:比对rawBin解码
```

**关键设计点：** 特别注意`<DESCRIPTION>`里的括号提醒——"latency status will start from zero after latency statistic is read by host"，即**每次读取延迟统计信息本身就会把计数器清零**，这是这个私有特性的一个重要副作用，脚本里每轮测试后都要`os.system("sudo rm -rf ...")`清理临时文件、并显式再读一次来"清空"另一侧的计数器（比如读写各自独立，读Write统计不会清Read统计，需要分别处理）。这提醒我们：**读这类"查询即清零"的特性相关代码时，一定要理清楚每次查询调用的先后顺序和副作用**，顺序错了会导致统计数字对不上，但这不代表功能本身有Bug。

**Pass/Fail 判定：** `checkSfxNvmeWithFio`内部比对总IO计数和平均延迟与FIO Sum文件记录的值，允许一定误差范围，超出范围判失败。

**如果它 fail 了：**
- 先确认FIO本身是否正常完成（查`.sum`文件是否生成、内容是否合理），如果FIO本身有问题，后续的一致性比对无意义
- 如果FIO正常但计数不匹配，现场手动依次执行`sfx-nvme sfx lat-stats <dev>`（对比stdout）和拿到二进制Buffer后跟脚本同样的解析逻辑核对（rawBin），确认是哪一条路径的数值有问题——一般来说，如果stdout和rawBin互相不一致（而不是两者都和FIO不一致），说明问题出在**工具的两种解析代码路径存在不一致**，这是最值得报告给开发的一类问题
- 检查是不是有其它并发的查询操作意外"偷读"了一次延迟统计（触发了清零），导致计数被打乱，这类问题在多线程/多进程并发查询场景下容易出现

---

### 4. `CT_SFXTool_WithStaticNVMe.py` — 独立实现工具的交叉验证

**一句话：** 先动态探测`static-nvme`工具支持哪些子命令，对于`compareList`里指定的几个关键子命令（`smart-log-add`/`status`/`query-cap`），分别用`sfx-nvme sfx <cmd>`和`static-nvme sfx <cmd>`各跑一次，把输出按"字段名: 字段值"解析成字典，逐字段比较——**字段名/字段值都必须一致**（个别命名差异的字段通过`fuzzyMatchList`做名称归一化后再比较），任何"只在一个工具里出现的字段"或"同名字段值不同"都记录为差异。

**关键步骤：**

```134:158:Samanea_Scripts/CustomerTool/CT_SFXTool_WithStaticNVMe.py
    def compare(self, command, sfxtool, static):
        commonKeys = set(sfxtool.keys()) & set(static.keys())
        for key in sorted(commonKeys):
            value1 = sfxtool[key]
            value2 = static[key]
            if value1 == value2:
                self.logger.info(f"{key}: {value1}")
            else:
                self.logger.error(f'"{key}" with "{command}": in sfx-tool:"{value1}" vs in static nvme: "{value2}" ')   # 逐字段比对差异
                differentKeys.append(key)
        onlyInSFXtool = set(sfxtool.keys()) - set(static.keys())    # 只在一侧出现的字段单独记录
        onlyInStatic = set(static.keys()) - set(sfxtool.keys())
```

**关键设计点：** 这个脚本本质上是一个"字典diff"工具——把两份文本输出各自解析成`{字段名: 字段值}`的字典，再做集合运算找差异。这种"结构化输出→比对差异"的思路，比人眼盯着两份文本输出找不同高效得多，也是你自己以后想对比两次`sfx-status`输出（比如"操作前"vs"操作后"）时可以借鉴的方法。另外注意`self.skipList`里明确排除了一些**已知会有差异或者已经在其它专项脚本单独验证过**的命令（`change-cap`、`exit-write-reject`等），读这类脚本要留意这种"显式排除"逻辑，不要误以为是遗漏。

**Pass/Fail 判定：** 存在"只在一个工具里出现的字段"（说明两个工具支持的信息范围不一致）判`self.raiseFail = True`；同名字段值不同目前脚本里标记为记录日志但**没有**触发`raiseFail=True`（代码里那一行写的是`self.raiseFail = False`，需要留意这是否是有意为之还是潜在的遗留问题——读代码时发现这种"看起来该失败却没真正触发失败"的地方，是一个值得向团队确认的点）。

**如果它 fail 了：**
- 先看日志里具体报的是哪个子命令、哪个字段"只在一侧出现"，现场分别手动执行两个工具的同一条命令，确认差异是否稳定复现
- 如果是`static-nvme`比`sfx-tools`多报了某个字段（或反之），确认这是"某个工具还没跟上最新固件的字段扩展"还是"某个工具展示了本不该展示的内部调试字段"
- 这类跨工具对比的问题一般不涉及盘本身的功能异常，而是"两套周边工具的信息展示范围没对齐"，报告时说明清楚具体是哪个工具缺哪个字段即可

---

### 5. `CT_CheckSfxRecoveryWithUpdateNorSameImgDuringGolden.py` — 固件损坏恢复链路

**一句话：** 先把NOR上的联合固件镶像（`bl3_unionFWImg`）通过`sfx-recovery`的`updateNorImg`命令刷入（模拟一次固件更新场景），然后用`setBootOption`把盘设置为下次启动进入Golden模式，发起一次断电（PF），恢复后通过`nvme id-ctrl`确认固件版本号确实带有`G`标志（成功进入Golden模式）；接着在Golden模式下分别把`bl2`和`bl3`两个镶像各刷一次并各自跟一次断电验证（这是模拟"Golden模式下修复损坏的固件"这个真实使用场景）；最后执行`rebuildRFS`重建根文件系统、正常走一次固件下载+激活+断电+清卡+Reset的完整恢复流程，确认盘最终回到`SMP_STATE_RUNNING`（正常运行状态机状态）。

**关键步骤：**

```115:127:Samanea_Scripts/CustomerTool/CT_CheckSfxRecoveryWithUpdateNorSameImgDuringGolden.py
        self.systemCmd.sendSystemCmd(cmdline=f'sfx-recovery --cmd "setBootOption {device} 0"', stdout=True, showLog=True, checkRet=True)  # 设置下次启动进Golden模式
        self.pcexe.sendPFCmd(checkSmpState=False, skipPowerConsumptionCheck=True)                                                          # 断电重启触发模式切换
        cmdline = "nvme id-ctrl %s  | sed -n 6p | cut -d ':' -f 2 | sed 's/ //g'"% device
        cont = os.popen(cmdline).read().strip()
        if 'G' not in cont:
            raise SamaneaError.CaseFail("Not into FOL Mode")   # 固件版本号必须带G标志,确认已进入Golden模式
```

**关键设计点：** 这个脚本前面临时调大了`admin_timeout`（NVMe驱动的Admin命令超时时间，从默认值改成255秒）——因为Golden模式下的固件恢复操作（刷NOR、重建RFS）通常比正常操作耗时更长，如果用默认的短超时时间，驱动可能会在命令还没执行完时就误判为超时失败。这提醒我们：**排查Golden模式/固件恢复相关问题时，如果遇到看起来像"命令卡住/超时"的报错，先检查现场的`admin_timeout`参数是否被正确调大**，这是这类特殊模式下常见的一个环境配置坑。

**Pass/Fail 判定：** 进入Golden模式后固件版本号未带`G`标志；恢复流程执行完毕后设备状态机不是`SMP_STATE_RUNNING`，均判失败。

**如果它 fail 了：**
- 这类失败优先级都很高——它验证的是产品"固件损坏后能否被救回来"的最后一道保险，一旦这条链路本身不可靠，意味着现场一旦真的遇到固件损坏，可能没有恢复手段
- 先确认卡在哪一步：进不了Golden模式（现场检查`admin_timeout`是否已调大、断电方式是否正确触发了模式切换）、还是进了Golden模式但刷镶像/重建RFS失败（现场重新执行对应的`sfx-recovery`命令，仔细看返回的错误信息）、还是最后恢复到User模式失败（检查固件下载/激活步骤本身，可结合[SysCompatibility固件升级指南](07_SysCompatibility_学习指南.md)的排查思路）
- 记录清楚具体在哪个镶像（bl2还是bl3）刷入后出现问题，这两个镶像各自对应不同的固件模块，问题范围可以进一步缩小

---

## 推荐精读顺序

| 阶段 | 类别 | 建议脚本 | 为什么这么排 |
| --- | --- | --- | --- |
| 1 | sfx-status基础 | `CT_CheckSfxStatusWithMediaError.py` | 先吃透"注入异常→查工具输出→核对告警位"这套本目录最核心的标准范式，同时巩固`sfx-status`这个现场排查最常用工具的使用方式 |
| 2 | 容量口径 | `CT_CheckSfxStatusMultiNSFormattedCapGBAlignAndFreeCapacity.py` | 学习"容量字段联动规则不能靠常识猜、要按`<STEPS>`里的预期结果核对"这一重要方法论 |
| 3 | 多路径一致性 | `CT_SfxNvme_LatStatsConsistency.py` | 掌握"同一份信息多条获取路径必须一致"这一贯穿本目录的核心测试范式，理解"查询即清零"这类副作用对代码顺序的影响 |
| 4 | 跨工具对比 | `CT_SFXTool_WithStaticNVMe.py` | 学习"结构化输出转字典再做集合差异比对"的实用方法，这个思路可以直接用在你自己以后对比两次工具输出时 |
| 5 | 故障恢复链路 | `CT_CheckSfxRecoveryWithUpdateNorSameImgDuringGolden.py` | 收尾，理解Golden/User模式和固件恢复这条"最后保险"机制，认识到这类失败的高优先级性质 |

---

## 小结：这个目录教会你什么

读完 `CustomerTool` 之后，你应该已经能：
- 理解这个目录和其它所有目录的本质区别——测的是"观测/管理盘的工具"本身可靠，而不是盘的功能本身，这类问题的排查重点是"工具展示的和底层真实状态是否一致"
- 掌握"注入异常状态→查工具输出→核对告警位/字段"这套标准测试范式，这也是你自己以后现场排查fail case时应该采用的思路——先用`sfx-status`等工具看一眼整体状态，再针对性深挖
- 理解"多路径一致性"这个反复出现的核心校验范式（stdout vs rawBin vs SPDK Buffer、`sfx-nvme`工具的两种解析代码路径、`sfx-tools`vs`static-nvme`两个独立实现），学会用"结构化输出转字典再比对差异"的方法去核实这类问题
- 认识到容量相关字段（Formatted Capacity/Free Capacity/mapSize）的联动规则是产品设计决定的，不能靠存储常识猜测，排查时要严格对照脚本`<STEPS>`里写明的预期规则
- 理解Golden/User双模式固件架构和NOR恢复机制，这是产品"固件损坏后的最后一道保险"，相关测试失败需要格外重视
- 认识到"工具兼容性矩阵"（SPDK/nvme-cli/Python版本）类脚本的目标是覆盖面而非发现新功能问题，遇到失败时要先确认是否是环境版本组合特有的问题
- 巩固你自己以后debug时最常用的一批命令/工具的正确用法：`sfx-status`、`sfx-cap-info`、`sfx-nvme sfx <subcommand>`、`sfx-recovery`，以及它们各自在什么场景下最有用
