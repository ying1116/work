# `Samanea_Scripts/SysNamespace/` 学习指南

> 编号接续 `10_SysKPIO_学习指南.md` 之后，本篇为 `11`。

## 这个目录测的是什么

`SysNamespace` 是**命名空间（Namespace，简称NS）管理专项目录**，25个脚本全部以 `SYS_NS_` 开头。NVMe规范允许把一块物理盘划分成多个逻辑上独立的"命名空间"，每个NS表现为一个独立的`/dev/nvmeXnY`块设备，有自己的容量、扇区大小配置——这类似于给一块物理硬盘"分区"，但分区发生在NVMe协议层而不是文件系统层，管理方式是通过Admin命令（Create/Delete/Attach/Detach NS）动态完成的。

本目录测的就是"NS管理这套机制本身工作正常且健壮"：能创建、删除、动态调整数量和容量；一个NS上做管理操作（创建/删除/attach/detach/格式化）不应该影响其它NS正常的IO；NS管理操作和断电、固件升级等异常场景叠加时依然稳定。

## 前置概念：NS管理专属术语

| 术语 | 含义 |
| --- | --- |
| **NSZE / NCAP（NS的逻辑/物理容量）** | NVMe规范里`Identify Namespace`返回的两个关键字段：`nsze`（Namespace Size，逻辑地址空间大小）和`ncap`（Namespace Capacity，实际可用的物理容量）。对于支持"容量扩展"（Extend Namespace，参见`SysPI`/`SysCompatibility`目录里的Extend概念）的产品，`nsze`可以比`ncap`大（比例即`extendCapRatio`），代表NS本身预留了比当前物理容量更大的逻辑地址空间，为将来扩容留出余地 |
| **`createNSUpdata()` / `nsSizeAlign()`** | `Samanea_Lib/SpecStruct.py`里`MultiNameSpace`类封装的核心方法：`createNSUpdata`发送Create Namespace命令并指定`nsze`/`ncap`/`flbas`（LBA Format）/`dps`（Data Protection Settings，即是否带PI）/`nmic`（是否多路径共享）；`nsSizeAlign`把计算出来的容量按盘要求的对齐粒度（比如映射单元大小）做对齐，避免创建NS时因为容量数值不对齐而失败 |
| **Attach / Detach NS** | NS创建之后不会自动"挂"到某个Controller上，必须显式`attachNS`才能被OS看到；`detachNS`则是反向操作——这个"创建"和"挂载可见"分离的设计，让NS可以被灵活地在多个Controller间调度（在`SysDualPort`目录里就是利用这一点做跨端口NS迁移） |
| **删除NS用`nsid=0xFFFFFFFF`（全部删除的特殊值）** | 大多数脚本收尾"恢复环境"时用`self.NS.delNS(nsid=0xFFFFFFFF)`一次性删掉所有NS再重建回原始的单一NS状态，这是NVMe规范里`nsid`字段的一个特殊约定值（代表"所有NS"），而不是某个具体编号 |
| **IO隔离性（"操作一个NS不影响另一个NS"）** | 这是本目录测试思路的核心主线：无论是删除、Attach/Detach、格式化，还是`blkdiscard`/身份查询等管理命令，理论上都应该只影响**目标NS自己**，同一块盘上其它NS的正常IO不能受到任何干扰（不能变慢、不能出错、更不能整块盘hang死）——这对多租户场景（一块盘同时服务多个"虚拟磁盘"）是硬性要求 |
| **平台差异：最大NS数量** | 不同芯片平台支持的最大NS数量不同（脚本里常见`myrtle: 8个`、`quince: 128个`这种平台判断分支），读这类脚本时要注意`Config.CONTENT["product"]`分支，同样的测试意图在不同平台上的循环次数/资源消耗会有明显差异 |
| **`cont` 断点续跑机制** | 涉及断电的NS管理脚本（`PFafterDeleteAllNS`/`PFafterRandomDeleteNS`/`RandomCreateNSWithMixIOSystemPF`等）复用了 [SystemPF目录](06_SystemPF_学习指南.md) 讲过的`cont`字典+`self.pcexe.powerCycle(cont=)`断点续跑模式，进程被断电"杀死"重启后能从`cont`里恢复出断电前NS的配置状态继续测试 |

---

## 子分类

| 分类 | 特征 | 核心测试意图 | 代表脚本 |
| --- | --- | --- | --- |
| 1. 基础NS创建+文件系统 | `RandomCreateNSwithFS`、`MultiCardsCreateRandNSWithFS`、`RandomCreateNSwithFSwithRandCompressData`、`RandomNSWithDiffSectorDiffSpaceAndSmallSizeIOwithFS`、`StressRandomCapWithRandomFSandNS`、`CreateAttachDeleteStresswithFS` | 验证随机数量/随机容量创建NS后,建ext4/xfs文件系统正常读写,是最基础的NS功能验证 | `SYS_NS_RandomCreateNSwithFS.py` |
| 2. NS操作的IO隔离性 | `DeleteNSDuringIO`、`DeleteNSDuringIOwithFS`、`RepeatDetachAttachNSDuringIO`、`RandomNSWithIOandOthersAdminCmd(WithFS)`、`RandomCreateNSOnlyRunIOInOneNS` | 验证删除/反复Attach-Detach/其它管理命令(idfy/blkdiscard等)只影响目标NS,不影响同盘其它NS正常IO,这是本目录测试思路的核心 | `SYS_NS_DeleteNSDuringIO.py` |
| 3. NS + 断电/重启 | `PFafterDeleteAllNS`、`PFafterRandomDeleteNS`、`RandomCreateNSwithFSSystemPF`、`RandomCreateNSWithMixIOSystemPF`、`MaxCreateNSParallelWithIOWithFSAndPF` | 验证删除部分/全部NS后系统断电重启,或者NS管理+IO+断电三者叠加,盘和NS配置能正确恢复 | `SYS_NS_PFafterRandomDeleteNS.py` |
| 4. NS + 容量变更/固件升级 | `RandomChangeCapacityAndFWUpdateRepeatlyWithIdleTime` | 验证反复变更NS容量、固件升级、带idle间隔这几种操作组合叠加时的稳定性 | 归入类别3对比阅读 |
| 5. NS + 特殊数据/擦除操作 | `RandomCreateNSBlkdiscardAfterIO`、`RandomCreateNSSecureEraseWithParallel`、`MixScenarioWithRandomNSFormatIO`、`RandCreateNSParalleWithMixIOCompressData`、`RandCreateNSParalleWithUnaligIO`、`RandCreateNSParalleWithMixIOLongTime` | 验证`blkdiscard`(trim)、Secure Erase(安全擦除)、Format、非对齐IO、压缩数据等特殊IO/擦除模式和多NS并行创建组合时的正确性 | `SYS_NS_RandomCreateNSBlkdiscardAfterIO.py` |
| 6. 极限容量测试 | `MaxCreateNSParallelWithIO` | 创建平台支持的最大数量NS(myrtle:8/quince:128),对所有NS同时跑IO,验证极限NS数量下系统不出问题 | `SYS_NS_MaxCreateNSParallelWithIO.py` |

---

## 5 个代表脚本精读

### 1. `SYS_NS_RandomCreateNSwithFS.py` — 最基础的NS创建+文件系统验证（建议第一个读）

**一句话：** 先删除原始的默认NS，随机创建2~8个新NS并均分容量，给每个NS轮流建ext4/xfs文件系统并挂载，循环写入数据直到总写入量达到预期，最后删除所有NS、还原成原始的单一NS状态。这是理解"NS怎么创建、怎么用"最直接的入门脚本。

**关键步骤：**

```116:124:Samanea_Scripts/SysNamespace/SYS_NS_RandomCreateNSwithFS.py
        self.NS.delNS(nsid=self.originalNSid, devNum=self.nvmeDevice)     # 先删掉原始默认NS,腾出空间
        cmdline = "sudo nvme reset {}".format(self.nvmeDevice)
        self.systemCmd.sendSystemCmd(cmdline, showLog=True)
        for x in range(1, self.nsNumber+1):
            self.NS.createNSUpdata(devNum=self.nvmeDevice, nsze=int(self.ncap*self.extendCapRatio),
                                    ncap=self.ncap, flbas=self.flbas, dps=0, nmic=0)    # 创建NS(均分容量)
            self.NS.attachNS(devNum=self.nvmeDevice, nsid=x)                            # 挂载,OS才能看到
        cmdline = "sudo nvme reset {}".format(self.nvmeDevice)                          # reset让OS重新扫描设备树
        self.systemCmd.sendSystemCmd(cmdline, showLog=True)
```

```193:200:Samanea_Scripts/SysNamespace/SYS_NS_RandomCreateNSwithFS.py
        self.NS.delNS(devNum=self.nvmeDevice, nsid=0xFFFFFFFF)       # 特殊值:删除全部NS
        cmdline = "sudo nvme reset {}".format(self.nvmeDevice)
        self.systemCmd.sendSystemCmd(cmdline, showLog=True)
        self.NS.createNSUpdata(devNum=self.nvmeDevice, nsze=self.LogicalSectorCount, ncap=self.physicalSectorCount, ...)
        self.NS.attachNS(devNum=self.nvmeDevice, nsid=self.originalNSid)                 # 还原成原始单一NS
```

**调用的命令/API：** `SpecStruct.MultiNameSpace().createNSUpdata/attachNS/delNS/nsSizeAlign`；`self.mkfsFS()`/`self.mountDevice()`；`FIO.FIO().runFIO(background=True)`。

**Pass/Fail 判定：** fio写入结果异常（`checkSatus`发现非"空间不足"类的错误）即`CaseFail`；空间不足是预期情况（会主动清理文件腾空间继续写，不算失败）。

**如果它 fail 了：**
- 先看是"NS创建/Attach阶段"失败还是"文件系统读写阶段"失败：前者现场用`nvme list-ns <dev>`确认NS是否真的创建成功、`lsblk`确认对应的块设备是否出现；后者按常规文件系统+FIO问题排查即可（参考[Debug排查手册](02_Debug排查手册.md)）
- 如果是收尾"还原环境"失败（比如`createNSUpdata`还原原始NS时报错），要格外重视——这意味着这台测试机可能被留在了一个"非默认NS配置"的状态，后续其它用例如果没有做前置检查，可能会因为设备路径/容量假设不对而连锁失败，需要现场手动执行`nvme list-ns`确认并手动还原
- 容量计算相关的失败（`nsSizeAlign`报错或创建的NS容量和预期不符）→ 现场核实`idfyNs.nsze`/`idfyNs.ncap`原始值和`nsNumber`（本次要创建的NS数）计算出的每个NS容量是否合理，尤其排查是否触发了对齐边界问题

---

### 2. `SYS_NS_DeleteNSDuringIO.py` — 删除NS时的IO隔离性（核心场景）

**一句话：** 创建2~8个NS，全部先写满做基线，然后每一轮**随机挑一个NS删除**，同时保证**其它没被删除的NS上的IO任务必须正常跑完、结果正确**——验证"删除操作只影响被删除的NS本身，不会波及同一块盘上其它NS"。这是本目录"IO隔离性"这条主线最直接的体现。

**关键步骤：**

```120:145:Samanea_Scripts/SysNamespace/SYS_NS_DeleteNSDuringIO.py
            deleteNSid = random.randint(2, self.nsNumber)           # 随机挑一个NS(排除NS1,通常留一个稳定的对照)
            for x in range(1, self.nsNumber+1):
                ...
                if loop != 0 and x == deleteNSid:
                    self.logger.info("skip to check io result for the ns id {} due to will delete it, io will fail")
                else:
                    checkBackgroudFIOResultList += [fioOutput+".sum"]     # 只有"没被删除"的NS才会被纳入结果校验
                fioexe.runFIO(devNum=nsName, mode=mode, ..., background=True, runTime=self.runtime)
```

```150:171:Samanea_Scripts/SysNamespace/SYS_NS_DeleteNSDuringIO.py
                self.NS.delNS(devNum=self.nvmeDevice, nsid=deleteNSid)          # 在其它NS的IO正在跑的过程中删除目标NS
                time.sleep(self.runtime+120)
            self.checkSatus(fioFile=checkBackgroudFIOResultList)                # 只校验"没被删除"的NS的IO结果
            if "{}{}".format(self.nsPreName, deleteNSid) not in output:         # 确认被删NS真的从lsblk里消失了
                self.logger.info("ns deleted successfully")
            else:
                raise SamaneaError.CaseFail("ns NOT deleted successfully")      # 删除操作本身没生效,也判失败
```

**关键设计点：** 这个脚本把"预期会失败的IO"（被删除NS上的IO）主动排除在结果校验之外（`skip to check`），只对"不该受影响的NS"做严格校验——这是"隔离性测试"的标准写法：明确区分"预期被打断的对象"和"不该被打断的对象"，两者判定标准完全不同，不能一刀切地要求"所有IO都不能出错"。

**Pass/Fail 判定：** ①被删除NS确实从`lsblk`消失（删除操作生效）；②其它未被删除NS上的IO必须正常完成且结果正确；③删除后重新创建同编号NS、重新Attach，为下一轮做准备,任一步骤失败都判`CaseFail`。

**如果它 fail 了：**
- 先确认失败的是哪个NS的IO——如果是"不该受影响"的NS出现了IO错误，这是**隔离性被打破的严重问题**，需要现场用`dmesg`检查删除NS这个操作瞬间是否有波及整个Controller/PCIe总线级别的异常（比如触发了不必要的Controller Reset，导致所有NS的IO都被短暂打断）
- 如果是"删除操作本身没生效"（`lsblk`里还能看到已删除的NS），现场手动执行`nvme delete-ns`确认返回状态码，检查是否是该NS当前有活跃IO导致删除被拒绝（有些实现要求NS空闲才能删除）
- 收尾阶段"重新创建+Attach"失败会导致下一轮测试基于错误的NS状态继续跑，如果看到某一轮之后所有NS相关操作都开始报错，要往前翻找到第一次"重建失败"的那一轮

---

### 3. `SYS_NS_RandomNSWithIOandOthersAdminCmd.py` — 持续IO + 其它NS高频管理操作叠加

**一句话：** 创建若干NS，挑出一部分做"IO NS"（跑长达4~8小时的文件系统+fio持续IO），剩下的NS在这几个小时内被反复执行`attach-ns`/`detach-ns`/`ns-rescan`/`idfy-ns`/IO/`blkdiscard`等各种管理命令（循环50轮），最后检查"IO NS"上跑了几个小时的IO任务结果是否正常——这是比"删除NS"更细粒度、覆盖更多种管理命令的隔离性验证，且验证的是长时间累积影响而不是单次操作的瞬时影响。

**关键设计点：** 和脚本2相比，这个脚本的独特之处在于**"IO NS"从头到尾只跑一次长时间IO（4~8小时），而"被操作的NS"在这段时间里被高频折腾50轮**——这种"一静一动"的搭配是为了排除"偶发的、单次操作导致的瞬时影响"，重点考察**持续高频的管理操作是否会随时间累积出对其它NS的干扰**（比如资源锁竞争、内部队列拥塞等只有在高频重复下才会暴露的问题）。

**Pass/Fail 判定：** "IO NS"上长时间运行的fio任务最终结果必须正确，与"被操作NS"上做了多少次/哪种管理命令无关。

**如果它 fail 了：**
- 由于IO NS的检查是在整个4~8小时流程结束后才做（"Step5: check IO result in step 2"），如果失败，很难第一时间知道是哪一轮管理操作导致的，需要看日志里管理命令的执行时间点，和IO任务日志里如果有中途报错/延迟异常的时间点做交叉对比
- 如果怀疑是某类特定管理命令（比如`blkdiscard`）导致的干扰，可以尝试单独构造一个"只做这一种管理命令+持续IO"的最小复现场景，缩短复现周期
- 这类"长时间背景IO + 高频前台操作"的组合失败，优先级评估要考虑"是否在真实使用中会出现同样的操作频率"——如果50轮/几小时这种频率远超真实运维场景，即使发现问题也要和开发确认这个场景本身的合理性

---

### 4. `SYS_NS_PFafterRandomDeleteNS.py` — NS删除 + 系统断电，结合`cont`断点续跑

**一句话：** 随机删除掉除第一个NS之外的其它所有NS，然后随机选择一种断电方式（`powerType`=1/2/4）触发系统断电，重启恢复后重新跑IO并创建NS，验证"NS已经被删掉"这个状态在经历一次意外断电重启后依然正确（不会因为断电导致NS配置回滚或者出现不一致状态）。

**关键步骤：**

```88:100:Samanea_Scripts/SysNamespace/SYS_NS_PFafterRandomDeleteNS.py
        cont = self.pcexe.powerCycle(getContFlag=True)          # 断电重启后,先尝试恢复上一次运行时保存的状态
        testLoop = cont.get("testLoop") if cont else 0           # 如果有cont,说明是断电重启后的"续跑",从记录的loop继续
        while testLoop <= self.testLoops:
            if testLoop == 0:      # 全新开始(不是断电续跑)
                idfyNs = SpecStruct.IdfyNS(testCase=self)
                originalNsze, originalNcap = idfyNs.nsze, idfyNs.ncap    # 记录原始容量,后面要用同样的参数重建
```

**关键设计点：** 这是[SystemPF目录](06_SystemPF_学习指南.md)讲过的`cont`断点续跑机制在NS管理场景下的具体应用——因为断电会直接杀死Python进程，所有内存里的变量（比如"当前删除到了第几个NS"、"原始的nsze/ncap数值"）都会丢失，`cont`字典就是用来把这些**下次进程重新启动后还需要用到的关键状态**持久化保存下来，重启后的新进程能"接上"断电前的进度继续跑，而不是从头重来。

**Pass/Fail 判定：** 断电重启恢复后，IO能正常运行、NS能正常创建，且`checkFWInfo`一类的状态校验（如果涉及）符合预期；如果重启后设备完全无响应或者NS配置陷入不一致状态（比如`nvme list-ns`显示的NS和脚本记录的`cont`状态对不上），判定`CaseFail`。

**如果它 fail 了：**
- 先确认断电前的`cont`里保存了哪些关键状态（日志里搜索`cont`相关的打印），对照断电重启后实际读到的NS配置（`nvme list-ns`/`nvme id-ns`），看两者是否一致
- 如果是重启后设备迟迟不响应，按[Debug排查手册](02_Debug排查手册.md)里"断电类失败"的通用排查思路（先看是否是PCIe链路没重新链接、`dmesg`里驱动加载日志），NS相关的额外排查点是确认删除操作在断电前是否已经真正提交到了持久化介质（有些实现可能NS删除只更新了内存态的元数据，还没来得及持久化就断电了，这种情况下重启后应该表现为"NS没被删掉"而不是"配置损坏"，如果观察到的是后者才是真正的Bug）

---

### 5. `SYS_NS_MaxCreateNSParallelWithIO.py` — 平台最大NS数量压力测试

**一句话：** 创建当前平台支持的最大数量NS（myrtle平台8个，quince平台128个——这是产品规格上的硬性差异），全部写满做基线，然后对**所有NS同时**跑随机IO模式组合，循环多轮，验证在"NS数量拉满"这种极限场景下系统依然稳定、每个NS的IO都正确。

**关键设计点：** 这是本目录里唯一专门针对"平台规格上限"设计的脚本，读代码时要特别注意`if "myrtle" in Config.CONTENT["product"]`这类平台分支——同一份测试意图，在不同平台上实际的资源消耗（NS数量差16倍）、循环次数、甚至`numjobsList`都不同，这是一个很好的"同一个特性在不同产品规格下如何差异化配置测试参数"的例子。

**Pass/Fail 判定：** 所有NS上的fio结果必须全部正确，任意一个NS异常都判`CaseFail`。

**如果它 fail 了：**
- 先确认当前测试的产品型号（myrtle/quince/其它），核实预期的最大NS数量是否和`Config.CONTENT["product"]`分支里写的一致，如果规格文档有更新但脚本没跟着改，可能测的根本不是"当前真正的最大值"
- 极限NS数量场景下如果只是"部分NS"失败（不是全部），优先怀疑是否触及了某种资源上限的边界（比如同时打开的文件描述符数、DMA队列数），现场用`ulimit -a`和`dmesg`确认是否有资源耗尽相关的告警
- 如果是创建NS阶段就开始报错（还没到跑IO），说明可能没有真正达到平台规格标称的最大值，需要现场用`nvme id-ctrl <dev>`里的`Number of Namespaces`确认盘自身汇报的实际上限

---

## 推荐精读顺序

| 阶段 | 类别 | 建议脚本 | 为什么这么排 |
| --- | --- | --- | --- |
| 1 | 基础创建 | `SYS_NS_RandomCreateNSwithFS.py` | 先吃透Create/Attach/Delete NS的标准三步操作和收尾还原逻辑 |
| 2 | IO隔离性(单次操作) | `SYS_NS_DeleteNSDuringIO.py` | 学习"预期受影响对象"和"不该受影响对象"分开判定的核心测试思路 |
| 3 | IO隔离性(高频叠加) | `SYS_NS_RandomNSWithIOandOthersAdminCmd.py` | 从"单次删除"进阶到"长时间高频管理操作"，理解累积性影响的排查难点 |
| 4 | 断电叠加 | `SYS_NS_PFafterRandomDeleteNS.py` | 结合[SystemPF指南](06_SystemPF_学习指南.md)复习`cont`断点续跑机制在NS场景下的应用 |
| 5 | 极限规格 | `SYS_NS_MaxCreateNSParallelWithIO.py` | 理解不同平台规格差异如何体现在测试参数配置上 |

---

## 小结：这个目录教会你什么

读完 `SysNamespace` 之后，你应该已经能：
- 理解NVMe NS管理的标准流程（Create→Attach→使用→Detach/Delete），知道`nsze`/`ncap`/`flbas`/`dps`/`nmic`这些创建NS时的关键参数含义
- 掌握"IO隔离性"这条贯穿本目录的核心测试主线——任何针对单个NS的管理操作，都不应该影响同一块盘上其它NS的正常运行，排查时要先分清"预期受影响的对象"和"不该受影响的对象"
- 认识到"单次操作瞬时影响"和"长时间高频操作累积影响"是两类不同难度的隔离性问题，后者的失败更难定位，需要更细致地做时间点交叉对比
- 复习并巩固`cont`断点续跑机制在NS管理场景下的具体应用，理解断电类失败要先弄清楚"断电发生在流程的哪个半成品状态"
- 知道不同产品平台在NS数量等规格上可能有数量级差异，读脚本和排查问题时都要留意平台分支判断逻辑
