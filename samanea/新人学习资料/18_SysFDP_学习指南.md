# `Samanea_Scripts/SysFDP/` 学习指南

> 编号接续 `17_CustomerTool_学习指南.md` 之后，本篇为 `18`。

## 这个目录测的是什么

`SysFDP` 是**FDP（Flexible Data Placement，灵活数据放置）专项目录**，17个脚本全部以 `SYS_FDP_` 开头。FDP 是 NVMe TP4146 规范定义的一个特性，核心思想是让**主机应用主动参与SSD内部的数据放置决策**：主机可以告诉盘"这些数据在逻辑上属于同一个分组（比如同一个LSM-tree的SST文件、同一次WAL写入、同一个数据库表空间），请在物理介质上尽量放在一起"，而不是像传统SSD那样"来什么写什么，写到哪个物理块全凭内部FTL决定"。这样一来，同一分组的数据往往有相近的生命周期（比如同时过期、同时被删除），当它们被物理上聚在一起后，盘做垃圾回收（GC）时就能大幅减少"一个物理块里有效数据和失效数据混杂、必须搬运有效数据才能回收整块"的情况，从而显著降低写放大（WAF）——这两个概念在 [06_SystemPF_学习指南.md](06_SystemPF_学习指南.md) 和 [01_术语表.md](01_术语表.md) 里都有介绍，建议先复习一遍再看本篇。

这个特性最典型的应用场景就是云存储/数据库：LSM-tree的SST文件按Level分组、数据库的WAL日志和数据文件分开、多租户场景里不同租户的数据分开放置——主机层非常清楚"哪些数据会一起过期"，但传统SSD的FTL完全看不到这层语义，只能靠内部算法猜。FDP把这层语义暴露给了主机，让"分组放置"从"SSD内部猜测"变成"主机主动声明"。本目录测的就是"盘对FDP这套TP4146规范的实现是否正确"，以及FDP配置和多命名空间（NS）、GC、Trim、断电、Reset、格式化/Sanitize、固件升级、WL/RDD等场景叠加时是否依然稳定——这些叠加场景在其它`Sys`目录里也反复出现，比如 [11_SysNamespace_学习指南.md](11_SysNamespace_学习指南.md) 讲的NS管理机制、[12_SysReset_学习指南.md](12_SysReset_学习指南.md) 讲的5种Reset语义，在本目录里都会和FDP组合到一起验证。

## 前置概念：FDP专属术语

| 术语 | 含义 |
| --- | --- |
| **RUH（Reclaim Unit Handle）/ RUHID** | FDP的核心抽象："可回收单元句柄"。主机在创建NS时通过`--phndls`（Placement Handle List）参数把NS和一个或多个RUH绑定，之后往这个NS写的数据就会被引导到该RUH对应的物理区域（Reclaim Unit）。一块盘最多支持8个RUH（脚本里`self.maxRUH = 8`），RUHID就是这些句柄的编号（0~7）。RUH可以理解成"主机可以直接指挥的、比传统FTL粒度更粗的物理分组桶" |
| **PID（Placement Identifier）** | 主机侧IO命令（写命令的Directive Specific字段，fio里对应`fdp_pli`参数）实际携带的"目的地标识"，需要和某个RUH对应；`nvme fdp status`输出里每个RUH都会列出自己当前的Placement Identifier。脚本`SYS_FDP_011_FDPEventTypeTest.py`里用`fdp_pli=255`故意指定一个不存在的PID发起写IO，来触发"Invalid Placement Identifier"事件（事件类型`0x3`） |
| **Endurance Group（耐久组，EGID）** | FDP的NS必须归属于某个耐久组，`nvme create-ns`命令里通过`--endg-id=1`指定；耐久组是介于"控制器"和"NS"之间的一层容量/寿命管理边界，本目录脚本统一固定用EGID=1 |
| **Reclaim Unit（RU）/ 可回收单元** | RUH背后实际对应的一段物理介质空间，是GC的最小回收粒度。理解RU是理解FDP价值的关键：因为同一RUH下的数据物理上聚集在同一批RU里，只要主机分组分得准（比如同一批数据同时被Trim/覆盖），这批RU就能整体回收，不需要像传统SSD那样东搬一点西搬一点，这正是WAF降低的来源 |
| **NS-RUH映射规则（1:1 / 1:N / N:1 / N:N）** | 脚本里反复出现的分类维度：**1:1**每个NS独占一个RUH（`useAllRUH`控制是否要把8个RUH全部分配完，`NSWithoutRUH`控制是否允许有NS完全不绑RUH，由控制器自动指定）；**1:N**一个NS绑定多个RUH（一个NS内部的数据还能再细分放置）；**N:1**多个NS共享同一个RUH（多个逻辑分组共用一批物理RU）；**N:N**多对多交叉绑定。这套映射关系由`Samanea_Lib/FDP/FDPLib.py`里的`generateNSWithFDPMapping`/`generateRUHList`按规则随机生成，`doubleCheck`负责校验生成结果是否真的符合对应规则的定义 |
| **FDP Configuration（Feature ID 0x1D）** | 盘是否启用FDP是一个全局开关，通过`nvme set-feature --feature-id 0x1d --value 1 --cdw12 1/0`（`cdw12=1`启用、`0`禁用）设置，`nvme get-feature --feature-id 0x1d`查询当前状态。**启用/禁用FDP前必须先删除盘上所有NS**（`NS.delNS(nsid=0xFFFFFFFF, ...)`），这是`FDPLib.enableDisableFDP()`里的强制前置步骤，也是`SYS_FDP_010_BasicFDPUsageProcessTest.py`里第一个验证的异常流程点（不删NS直接启用应该被控制器拒绝） |
| **FDP Event（FDP事件）** | 控制器在特定条件下会记录的一批事件，用`nvme fdp events <dev>`读取，用`nvme fdp set-events --event-types <列表> --enable 0/1`按Placement Handle粒度单独启用/禁用每种事件的上报。6种事件类型（`Samanea_Lib/FDP/FDPLib.py`里`enableDisableFDPEvents`的docstring列出）：`0x0`（Reclaim Unit Not Fully Written To Capacity，RU没写满就被换出）、`0x1`（Reclaim Unit Time Limit Exceeded，RU超时未写满）、`0x2`（Controller Level Reset Modified Reclaim Unit Handles，控制器复位导致RUH状态被改变）、`0x3`（Invalid Placement Identifier，主机传了一个无效PID）——以上4种是Host Events；`0x80`（Media Reallocated，介质重分配，通常和GC/坏块处理相关）、`0x81`（Implicitly Modified Reclaim Unit Handle，控制器隐式修改了RUH，比如写入量超过RU容量后控制器自动切换）——这2种是Controller Events |
| **I/O Management Send（RU切换/更新，`nvme fdp update`）** | 主机主动"回收/切换"一个RUH当前绑定的RU的命令：`nvme fdp update <dev> --namespace-id=<nsid> --pids=<PID列表>`。`FDPLib.FDPUpdateRUH()`封装了"把所有NS的RUH重新随机打乱一遍再下发更新"的逻辑，`SYS_FDP_008/009`两个"RU Switch"脚本专门验证IO进行中主动切换RU不会导致IO异常或影响其它NS |
| **FDP Statistics（`nvme fdp stats`）** | 按Endurance Group统计的FDP相关字节数：`HBMW`（Host Bytes with Metadata Written，主机写入的字节数）、`MBMW`（Media Bytes with Metadata Written，实际写入介质的字节数）、`MBE`（Media Bytes Erased，介质擦除字节数）。`SYS_FDP_010`脚本用这三个字段验证"disable FDP event后统计应该清零"这个收尾场景 |
| **Directive（数据放置Directive，02h）** | NVMe基础规范里的通用机制，FDP复用了它作为"启用/禁用某个NS的数据放置能力"的开关（`nvme dir-send --dir-type=0 --target-dir=2 --dir-oper=1 --endir=1/0`）。多个脚本（如`SYS_FDP_010`）的注释里标注"Directive command not support yet"——说明这一层在当前固件/nvme-cli组合下还没有完全启用，属于**已知的规划中功能**，遇到相关TODO不代表遗留死代码 |
| **和普通NVMe NS / GC的关系** | FDP不是取代NS机制，而是在NS之上叠加了一层"数据分组"能力——一个NS依然是独立的逻辑地址空间（参见 [11_SysNamespace_学习指南.md](11_SysNamespace_学习指南.md)），FDP只是决定"这个NS（或NS内部按RUH细分的部分）的数据物理上该聚在哪"。FDP本身**不会改变**GC/WL等盘内部机制的运行逻辑，本目录里大量`Mix GC`/`Mix WLAndRDD`脚本验证的正是"开启FDP分组后，这些内部机制依然正确运行，且理想情况下应该因为更好的分组而受益（WAF更低）" |

---

## 子分类

| 分类 | 特征 | 核心测试意图 | 代表脚本 |
| --- | --- | --- | --- |
| 1. 基础功能与配置切换 | `BasicFDPUsageProcessTest`、`RandomIOMixSwitchFDPConfiguration` | 验证FDP启用/禁用的异常流程边界（不删NS就启用应失败、RUH数超过8应失败、phndls与nphndls不匹配应失败），以及FDP反复启用/禁用+断电叠加下配置和IO依然正确 | `SYS_FDP_010_BasicFDPUsageProcessTest.py` |
| 2. FDP事件类型 | `FDPEventTypeTest` | 逐个验证6种FDP Event（0h/1h/2h/3h/80h/81h）在对应触发条件下能正确上报，disable后不再上报 | `SYS_FDP_011_FDPEventTypeTest.py` |
| 3. O2O（一对一）RUH基础IO/GC/Trim | `MixGCIdleInO2ORUH`、`MixIOTrimIdleInO2ORUH` | 每个NS独占一个RUH这种最基础的映射下，验证随机IO/GC/Trim长时间运行不出错，是理解FDP最直接的入口 | `SYS_FDP_001_MixGCIdleInO2ORUH.py` |
| 4. Random RUH映射 + GC/Trim/文件系统/断电/FW升级叠加 | `MixGCWithFSInO2ORUH`、`MixGCIdleInRandomRUH`、`MixPFGCIdleInRandomRUH`、`MixTrimWithFSInRandomRUH`、`MixPFTrimWithFSInRandomRUH` | 在1:1/1:N/N:1混合映射下，叠加ext4/xfs文件系统、随机PLP断电、Admin命令、固件升级等长稳场景，验证FDP配置在这些扰动后依然保持一致 | `SYS_FDP_005_MixPFGCIdleInRandomRUH.py` |
| 5. RU切换（I/O Management Command） | `RUSwitchInSeqIOWithFS`、`RUSwitchInRandomIOWithFS` | 验证IO进行中主动发送`nvme fdp update`切换/回收RU，不会导致系统挂死、崩溃，且不影响其它未被切换的NS | `SYS_FDP_008_RUSwitchInSeqIOWithFS.py` |
| 6. NS规模与生命周期变更 | `MaxNSInRandomIO`、`DelAndCreateNSDuringIOWithFS` | 验证极限规模（256个NS+共享RUH）下随机IO的隔离性，以及IO进行中动态删除/新建NS对FDP映射关系和其它NS的影响 | `SYS_FDP_012_MaxNSInRandomIO.py` |
| 7. FDP + 系统级操作（Format/Sanitize/Reset） | `RandomIOMixFormatOrSanitize`、`RandomIOMixReset` | 验证IO并行触发format（ses/lbaf）、sanitize、nvme reset这些"清空/复位类"操作时，FDP配置和NS状态不会残留异常、事件配置能正确回到默认 | `SYS_FDP_015_RandomIOMixReset.py` |
| 8. FDP + 盘内部机制（WL/RDD） | `MixWLAndRDD` | 用两个NS分别构造高频小容量随机写（诱发WL）和高频随机读（诱发Read Disturb），验证FDP分组策略下这两个内部机制依然能被正确触发 | `SYS_FDP_017_MixWLAndRDD.py` |

---

## 5 个代表脚本精读

### 1. `SYS_FDP_010_BasicFDPUsageProcessTest.py` — 基础功能与异常流程（建议第一个读）

**一句话：** 先验证一批"应该失败"的异常操作（不删NS就启用FDP、RUH数量超过8个建NS、phndls列表和nphndls数量不匹配），再遍历`NSRUHMappingRule`（1:1/1:N/N:1）×`useAllRUH`×`NSWithoutRUH`三个维度的所有组合，每种组合下建NS、跑2分钟随机IO、检查FDP相关信息，最后验证disable事件后`nvme fdp stats`的统计字段清零。这是把FDP配置的"合法边界"和"主流程"一次性摸清楚的入门脚本。

**关键步骤：**

```195:214:Samanea_Scripts/SysFDP/SYS_FDP_010_BasicFDPUsageProcessTest.py
        for i in range(1, self.testLoops + 1):
            for NSRUHMappingRule in ["1:1", "1:N", "N:1"]:
                for useAllRUH in [True, False]:
                    for NSWithoutRUH in [True, False]:
                        self.logger.info(
                            f"Start loops {i} config FDP with IO and query FDP info with NSRUHMappingRule:{NSRUHMappingRule} useAllRUH:{useAllRUH} NSWithoutRUH:{NSWithoutRUH}")
                        maxNSNumber, NSNumber = self.FDP.NSFDPParameterSuitable(NSRUHMappingRule, useAllRUH,
                                                                                NSWithoutRUH, self.maxNSNumber,
                                                                                self.maxRUH)
                        # enable FDP
                        self.FDP.enableDisableFDP(dev=self.dev, sectorSize=sectorSize, enableOrDisable='enable')
                        # FDP IO
                        self.NSRUHMapping = self.FDP.createNSWithFDP(sectorSize, capExtendRatio, NSNumber=NSNumber,
                                                                     NSRUHMappingRule=NSRUHMappingRule,
                                                                     useAllRUH=useAllRUH,
                                                                     maxNSNumber=maxNSNumber,
                                                                     maxRUHNumber=self.maxRUH,
                                                                     NSWithoutRUH=NSWithoutRUH,
                                                                     NVMeCharacterDevice=nvmeCharacterDevice,
```

**调用的命令/API：** `sudo nvme set-feature --feature-id 0x1d`（启用/禁用FDP）、`sudo nvme create-ns --phndls --nphndls --endg-id`（绑定RUH建NS）、`self.FDP.createNSWithFDP()`/`FDPLib.generateNSWithFDPMapping()`（生成并校验NS-RUH映射）、`sudo nvme fdp status/stats`。

**Pass/Fail 判定：** 三处异常流程校验点任一"应该失败的操作却成功了"都判`CaseFail`（如`enableFDPFail`里没出现"protocol violation"、超过8个RUH建NS没有报`unrecognized(0x2a)`）；主循环里`createNSWithFDP`返回空则跳过该组合；收尾阶段`HBMW`/`MBMW`/`MBE`任一不为0判`CaseFail`。

**如果它 fail 了：**
- 先确认是"异常流程该失败却成功了"还是"主流程该成功却失败了"，两者优先级不同：前者说明控制器对TP4146规范定义的非法配置校验不严格，后者说明基础FDP配置流程本身有问题
- 如果是`NSFDPParameterSuitable`/`generateNSWithFDPMapping`返回的组合本身有问题，现场加日志打印`NSRUHMapping`字典（`{NS: RUH字符串}`），确认RUH分配是否符合当前`NSRUHMappingRule`的定义
- 如果是收尾清零检查失败（`HBMW`/`MBMW`/`MBE`非0），现场手动执行`sudo nvme fdp stats <ns>`确认具体哪个字段没清零，并检查`nvme fdp set-events --enable 0`是否真的执行成功（`nvme fdp status`里对应RUH的event mask应该变化）
- 确认删除NS操作（`NS.delNS(nsid=0xFFFFFFFF, ...)`）是否真正生效，`sudo nvme list-ns`应该为空，否则后续enable/disable FDP的前置条件就不满足，会导致一连串误报

---

### 2. `SYS_FDP_011_FDPEventTypeTest.py` — FDP事件类型逐项验证

**一句话：** 随机创建2~8个NS（每个NS独占一个RUH），挑一个NS/RUH做靶子，先对它一次性启用全部6种事件类型，然后逐个构造能触发对应事件的操作（无效PID写、写不满RU再手动更新RU、写到一半发`nvme reset`、写超过RU容量、写满全盘触发GC），验证`nvme fdp events`里能读到对应事件；随后逐个禁用某类事件重复同样操作，验证这次读不到了。

**关键步骤：**

```233:241:Samanea_Scripts/SysFDP/SYS_FDP_011_FDPEventTypeTest.py
        # Step 5: Verify Event Type 0h and 1h
        self.stepStart()
        self.runFIOOnOneNS(test_ns, test_ruh, "120s", io_type="seqWrite", size_fixed="1g", nsruh_mapping=event_nsruh)
        pid = self.getPidForRUH(test_ns, test_ruh)
        if pid:
            self.sendFDPUpdateRUH(test_ns, pid)
        time.sleep(2)
        self.FDP.checkFDPEvents(test_ns, exceptEventString=EVENT_0H, shouldTrigger=True)
        self.FDP.checkFDPEvents(test_ns, exceptEventString=EVENT_1H, shouldTrigger=True)
```

**调用的命令/API：** `self.FDP.enableDisableFDPEvents(..., eventTypes="0x0,0x1,0x2,0x3,0x80,0x81")`（底层是`nvme fdp set-events`）；`self.getPidForRUH()`解析`nvme fdp status`拿到当前RUH对应的Placement Identifier；`self.sendFDPUpdateRUH()`调用`nvme fdp update --pids`主动回收RU（故意只写1G不写满就强制换出，触发"没写满"和"超时"两类事件）；`self.FDP.checkFDPEvents()`解析`nvme fdp events`并比对事件时间戳。

**Pass/Fail 判定：** `shouldTrigger=True`时如果`nvme fdp events`输出里找不到对应`Event Type`字符串，或者找到了但事件时间戳距离当前测试时间超过3600秒（`maxDeltaTime`），判`CaseFail`；`shouldTrigger=False`时如果反而找到了时间戳很新的对应事件，同样判`CaseFail`。

**如果它 fail 了：**
- 先确认`self.FDP.enableDisableFDPEvents()`是否真的执行成功——现场跑`sudo nvme fdp status <ns>`，检查对应RUH一行的事件掩码字段是否符合预期的enable/disable状态
- 如果是"应该触发却没触发"，检查触发条件本身是否真的被命中：比如事件0h/1h需要"写不满就被RU update换出"，现场确认`self.sendFDPUpdateRUH()`调用时`pid`是否成功从`nvme fdp status`里解析出来（`getPidForRUH`用正则匹配"Reclaim Unit Handle Identifier"这一行，固件输出格式变化会导致解析失败但脚本不会报错，只是`pid`为`None`跳过更新）
- 如果是事件80h（Media Reallocated）没触发，用`sfx-status`确认长时间随机写100%容量后GC是否真的被触发，这个事件天然依赖GC，如果GC没起来说明不是事件上报的问题
- 现场手动执行`sudo nvme fdp events <ns> --endgrp-id=1`看原始输出，确认脚本解析的"事件类型字符串"和实际nvme-cli输出格式是否一致（`EVENT_3H = "0x3"`这类映射依赖nvme-cli具体版本的输出格式）

---

### 3. `SYS_FDP_001_MixGCIdleInO2ORUH.py` — O2O（一对一）RUH基础GC验证

**一句话：** 随机创建2~8个NS，每个NS严格一对一绑定一个RUH（不共享、不多绑），先给所有NS做带CRC32C校验的顺序写预置，再循环10次触发"随机write/mix/read"IO（`getRandomPerfParams(gcScenario=True)`会倾向选出容易触发GC的IO模式）叠加数据校验，中间随机sleep 10秒到5分钟。这是FDP最基础的映射关系配上GC最直接的组合，建议作为理解FDP+GC联动的入口脚本。

**关键步骤：**

```109:120:Samanea_Scripts/SysFDP/SYS_FDP_001_MixGCIdleInO2ORUH.py
        # Step 1: Enable FDP
        self.FDP.enableDisableFDP(dev=self.dev, sectorSize=self.sectorSize, enableOrDisable='enable')
        # Step 2: Random create 2~8 NS in capacity(total size=capacity), each NS is associated with one RUH
        maxNSNumber = random.randint(2, 8)
        self.NSRUHMapping = self.FDP.createNSWithFDP(sectorSize=self.sectorSize, extendCapRatio=capExtendRatio,
                                                     NSNumber=None,
                                                     NSRUHMappingRule='1:1', useAllRUH=False,
                                                     maxNSNumber=maxNSNumber,
                                                     maxRUHNumber=self.maxRUH,
                                                     NSWithoutRUH=False,
                                                     NVMeCharacterDevice=nvmeCharacterDevice,
                                                     onlyGenerateMapping=False)
```

**调用的命令/API：** `self.FDP.enableDisableFDP()`（`nvme set-feature 0x1d`）；`self.FDP.createNSWithFDP(NSRUHMappingRule='1:1', useAllRUH=False, NSWithoutRUH=False)`（1:1映射，不强求用满8个RUH，也不允许空绑）；`self.performanceCommon.runFIOPreconditionLoops()`/`runFIO()`，fio关键参数`ioengine=xnvme`+`verify=crc32c`。

**Pass/Fail 判定：** 预置或后续任意一轮fio写/读/校验失败（`monitorMultiThreadsException`被置位）即判`CaseFail`；fio内部crc32c校验不一致会直接体现为fio非零退出。

**如果它 fail 了：**
- 先看失败发生在"预置阶段"还是"第几轮循环的随机IO阶段"，预置失败说明FDP基础映射下最简单的顺序写读都有问题，优先级高于循环阶段的问题
- 如果是数据校验（crc32c）失败，现场执行`sudo nvme fdp status <ns>`确认失败时该NS绑定的RUH编号，再对比GC是否恰好在搬移这个RUH对应的物理区域（`sfx-status`看`Physical Used Ratio`/GC状态），这类问题往往是"GC搬移时没有把FDP分组信息一起正确迁移"
- 如果只是某一个NS偶发失败、其它NS正常，检查该NS是否使用了和别的NS不同的IO参数（`getRandomPerfParams`是每个NS独立随机的），确认是否是某个特定的bs/qd/IO类型组合触发的问题
- 现场用`dmesg`检查是否有NVMe超时/控制器复位的痕迹，排除是链路层问题而非FDP逻辑本身的问题

---

### 4. `SYS_FDP_008_RUSwitchInSeqIOWithFS.py` — RU切换（I/O Management Command）叠加文件系统

**一句话：** 创建2~8个NS（1:1/1:N/N:1混合映射），随机挑一部分NS建ext4/xfs文件系统，顺序写预置后，每一轮随机挑选一批NS跑10分钟顺序IO，IO进行中主动调用`self.FDP.FDPUpdateRUH()`把所有NS的RUH重新打乱后下发`nvme fdp update`切换/回收RU，切换完立刻再做一轮"顺序写1圈→顺序读1圈"验证数据完整性——整个过程还穿插按内轮次触发PLP断电/Admin命令/固件升级。这是验证"主机主动切RU"这个FDP特有操作在真实IO压力下是否安全的核心脚本。

**关键步骤：**

```446:459:Samanea_Scripts/SysFDP/SYS_FDP_008_RUSwitchInSeqIOWithFS.py
                ioThreads = [MultiThread(func=self.seqIOPhase4OneNSBackground, kwargs={"dev": NS}, testCase=self) for NS in ioNSList]
                for t in ioThreads:
                    t.start()
                self.monitorMultiThreadsObj.monitorMultiThreadsExe(ioThreads)

                self.logger.info("Step 5: Update RU by I/O Management Command (FDP RUH update) for NS doing write IO")
                self.NSRUHMapping = self.FDP.FDPUpdateRUH(self.NSRUHMapping)

                self.logger.info("Step 6: Seq write 1 loop -> seq read 1 loop in parallel")
                self.monitorMultiThreadsObj = monitorMultiThreads(testCase=self)
                ioThreads6 = [MultiThread(func=self.seqIOPhase6OneNSBackground, kwargs={"dev": NS}, testCase=self) for NS in self.NSRUHMapping]
                for t in ioThreads6:
                    t.start()
                self.monitorMultiThreadsObj.monitorMultiThreadsExe(ioThreads6)
```

**调用的命令/API：** `self.FDP.FDPUpdateRUH()`内部对每个NS执行`nvme fdp update --namespace-id <NS> --pids <重新打乱后的RUH列表>`（I/O Management Send命令）；文件系统场景用`ioengine=libaio`+挂载点目录，纯块设备场景用`ioengine=xnvme`；断电相关走`PowerCycle.powerCycle()`，固件升级走`SpecStruct.FWDownloadCommit`。

**Pass/Fail 判定：** Step 4顺序IO失败、Step 6"写1圈读1圈"校验失败均判`CaseFail`；PASS_CRITERIA里特别强调"RU切换不应该影响其它未被切换的NS"，即某个NS的RU更新操作不能导致其它NS的IO跟着失败。

**如果它 fail 了：**
- 先确认失败发生在RU切换**之前**（Step4）还是**之后**（Step6），切换之后失败才是本脚本真正要抓的问题
- 如果Step6失败，重点看是"被切换RU的那个NS"失败还是"没有被涉及的其它NS"失败——如果是后者，说明RU切换命令有跨NS的副作用，这是严重问题，需要立即上报
- 现场对比切换前后的`nvme fdp status`输出，确认RUH到PID的映射是否按预期变化（`FDPUpdateRUH`会保证新映射和旧映射不完全相同），如果映射没变但脚本认为切换成功，可能是`nvme fdp update`命令本身的参数用法有误（注意`FDPLib.py`里这行传的是NS路径而不是nsid，如果怀疑命令语义不对，现场手动执行`nvme fdp update <字符设备> --namespace-id=<nsid> --pids=<PID>`核对返回值）
- 如果是断电/固件升级触发的那一轮同时出现问题，先参照 [12_SysReset_学习指南.md](12_SysReset_学习指南.md) 和 `SystemPF`相关脚本的排查思路，排除是断电本身的问题，再回头看是否和RU切换有叠加因果关系

---

### 5. `SYS_FDP_017_MixWLAndRDD.py` — FDP + 盘内部机制（WL/RDD）联动验证

**一句话：** 创建4~8个NS，挑其中2个NS分别构造两种典型的"内部机制触发器"：NS1只在固定的0~100GB范围内反复做4K随机写（人为造出局部写入热点，诱发磨损均衡WL介入），NS2则在0~300GB范围内反复"随机读30分钟→idle 10分钟"循环（反复读同一批数据诱发Read Disturb）；每2分钟轮询一次`checkFeatureTrigger`确认WL和RDD是否都已被触发，两者都触发后结束测试。

**关键步骤：**

```212:219:Samanea_Scripts/SysFDP/SYS_FDP_017_MixWLAndRDD.py
            fioMisc = {"ioengine": "xnvme", "ramp_time": 0, "size": "100G"}
            while not self.stopWorkloadEvent.is_set():
                runTime = "%ds" % WL1_CHUNK_RUNTIME_SEC
                self.performanceCommon.runFIO(
                    ["4k"], ["4"], ["64"], runTime, "randomWrite",
                    specificDriveInfoList=specificDriveInfoList,
                    linuxProcessObject=linuxProcessObject, NSRUHMapping=self.NSRUHMapping,
                    fioMiscellaneousConfig=fioMisc)
```

**调用的命令/API：** `self.performanceCommon.runFIO()`（固定`size="100G"`把随机写压缩在一个小LBA范围内，4K/4job/64QD）；`self.performanceCommon.checkFeatureTrigger(checkItem="wearLeveling"/"readDisturb")`（判断WL/RDD是否已触发的通用方法，和性能测试套件里`Perf_509`用的是同一套逻辑）；`self.performanceCommon.dumpEventLog()`配合读取事件日志。

**Pass/Fail 判定：** 两个后台workload线程本身的fio失败判`CaseFail`；如果在`STEP5_MAX_RUNTIME_SEC`（20小时）超时后WL或RDD仍未被触发，脚本只记录`warning`而不直接判Fail——这是因为WL/RDD是否触发和固件内部阈值、盘的实际磨损/读取历史相关，触发与否本身也是一个需要关注的观察点，而不是简单的通过/失败二元判定。

**如果它 fail 了：**
- 如果是fio本身报错（IO error），排查思路和普通GC/WL叠加场景一致：先用`sfx-status`确认当时盘是否正在做WL/GC相关的内部操作
- 如果是"20小时都没能触发WL或RDD"，这类问题优先看是不是**触发阈值和测试时长不匹配**——现场检查`checkFeatureTrigger`用的判定关键字/日志计数器阈值是否和当前固件版本一致，必要时找开发确认当前固件的WL/RDD触发条件（比如某个物理块的写入次数差值阈值、某个LBA的读取次数阈值）
- 如果两个workload出现"互相影响"（比如NS2的随机读性能因为NS1在做WL而大幅下降），需要区分这是"FDP分组没有起到隔离作用"还是"盘内部WL本身就会占用共享资源（如后台通道带宽）"，后者是预期行为，前者才是FDP特性层面的问题
- 检查`self.NSRUHMapping`里NS1和NS2实际绑定的RUH是否不同——如果两者共享了同一个RUH，那么"两个独立workload"实际上会互相干扰对方的物理分组，这会让WL/RDD的触发条件和现象变得难以解读，复现问题时要先确认这一点

---

## 推荐精读顺序

| 阶段 | 类别 | 建议脚本 | 为什么这么排 |
| --- | --- | --- | --- |
| 1 | 基础功能 | `SYS_FDP_010_BasicFDPUsageProcessTest.py` | 先吃透FDP启用/禁用的前置条件、RUH数量上限、NS-RUH映射规则的合法边界，这是看懂本目录所有其它脚本的基础 |
| 2 | O2O基础IO/GC | `SYS_FDP_001_MixGCIdleInO2ORUH.py` / `SYS_FDP_002_MixIOTrimIdleInO2ORUH.py` | 在最简单的1:1映射下理解FDP+GC/Trim联动，建立"分组放置如何影响GC"的直观认识 |
| 3 | FDP事件类型 | `SYS_FDP_011_FDPEventTypeTest.py` | 逐个吃透6种FDP Event的触发条件和`nvme fdp events/set-events`用法，这是排查其它脚本问题时的重要诊断工具 |
| 4 | Random RUH映射+叠加场景 | `SYS_FDP_005_MixPFGCIdleInRandomRUH.py`、`SYS_FDP_006/007` | 结合断电、文件系统、固件升级理解更复杂的1:N/N:1映射，可对照 [06_SystemPF_学习指南.md](06_SystemPF_学习指南.md) 复习断电测试套路 |
| 5 | RU切换 | `SYS_FDP_008_RUSwitchInSeqIOWithFS.py` / `SYS_FDP_009` | 理解FDP特有的`nvme fdp update`主动切换操作，以及"切换不该影响其它NS"这层隔离性要求 |
| 6 | NS规模/生命周期 | `SYS_FDP_012_MaxNSInRandomIO.py`、`SYS_FDP_014_DelAndCreateNSDuringIOWithFS.py` | 结合 [11_SysNamespace_学习指南.md](11_SysNamespace_学习指南.md) 理解极限NS数量和动态增删场景下FDP映射关系的稳定性 |
| 7 | 系统级操作+内部机制 | `SYS_FDP_015_RandomIOMixReset.py`、`SYS_FDP_017_MixWLAndRDD.py` | 收尾理解Reset/Format/Sanitize等"复位类"操作、以及WL/RDD这类盘内部长期机制和FDP配置的相互影响 |

---

## 小结：这个目录教会你什么

读完 `SysFDP` 之后，你应该已经能：
- 理解FDP（TP4146）的核心价值：把"哪些数据该物理上放在一起"这层语义从SSD内部猜测变成主机主动声明，从而降低GC搬移成本和WAF，并能结合 [06_SystemPF_学习指南.md](06_SystemPF_学习指南.md)/[01_术语表.md](01_术语表.md) 里GC/WAF的定义理解这个价值链条
- 看懂RUH/PID/Endurance Group/Reclaim Unit这几个FDP核心概念，以及1:1/1:N/N:1/N:N四种NS-RUH映射规则的区别，能读懂`FDPLib.py`里`createNSWithFDP`/`generateNSWithFDPMapping`的调用参数含义
- 掌握FDP的三大控制面：`nvme set-feature 0x1d`（全局开关）、`nvme fdp set-events`（事件粒度控制）、`nvme fdp update`（主动RU切换），以及对应的信息查询命令`nvme fdp status/stats/events`
- 理解FDP作为一个"叠加在NS之上的新维度"，测试套路和其它目录一脉相承——本质都是"某特性 + 断电/Reset/文件系统/GC/多NS/内部机制"的组合验证，可以把 [11_SysNamespace_学习指南.md](11_SysNamespace_学习指南.md)、[12_SysReset_学习指南.md](12_SysReset_学习指南.md) 的排查思路直接迁移过来
- 学会区分"FDP配置/事件上报本身的问题"和"FDP和盘内部机制（GC/WL/RDD）耦合导致的问题"，后者往往更隐蔽、优先级也更高，需要结合`sfx-status`等工具确认内部机制当时的真实状态
- 认识到部分校验点（如WL/RDD是否触发）本质上是**观察性指标**而非严格的Pass/Fail二元判定，这类脚本的失败排查要先弄清楚"触发条件到底有没有被真正命中"，再判断是不是产品问题
