# `Samanea_Scripts/SysReset/` 学习指南

> 编号接续 `11_SysNamespace_学习指南.md` 之后，本篇为 `12`。

## 这个目录测的是什么

`SysReset` 是**复位（Reset）专项目录**，只有3个脚本（`SYS_Reset_`开头），是目前已覆盖的`Sys`目录里规模最小的一个。不要被脚本数量少误导——"复位"这个动作本身在其它几乎每个目录里都会作为"叠加场景"出现（`SysPI`/`SysKPIO`/`SysDualPort`等目录都有专门的`MixReset`脚本），本目录则是**Reset本身作为主线**的专项验证，聚焦在"5种不同层级的NVMe/PCIe复位方式各自的语义是否正确实现，以及复位和IO/性能工具/带外监控叠加时是否稳定"这几个点上。

理解本目录最重要的前置知识是：NVMe/PCIe协议里"复位"不是一个单一动作，而是分了好几个不同的层级，层级越深、影响范围越大、耗时通常也越长。

## 前置概念：5种Reset类型详解（`Samanea_Lib/Resets.py`）

| Reset类型 | 层级 | 语义 | IO是否预期被打断 |
| --- | --- | --- | --- |
| **`HotReset`** | PCIe链路层（Hot Reset信号） | 通过PCIe桥的Secondary Bus Reset机制触发下游设备复位，是纯PCIe协议层面的复位，不涉及NVMe协议本身的语义 | 是 |
| **`resetByLinkDown`** | PCIe数据链路层 | 依据PCIe规范7.8.7节Link Control Register，直接操作链路训练状态使链路瞬间掉线再重新链接(Link Retrain)，模拟"物理链路抖动"这类故障 | 是 |
| **`resetByFLR`（Function Level Reset）** | PCIe功能层 | 依据PCIe规范6.6.2节，只复位这一个PCIe Function（对多功能设备/SR-IOV场景意义更大——只复位一个VF/PF而不影响同一物理设备上的其它Function），复位范围比Hot Reset更精确 | 是 |
| **`resetByEN`（Controller Reset）** | NVMe控制器层 | 把NVMe规范里Controller Configuration寄存器的`CC.EN`位从1改成0再改回1，这是NVMe协议自己定义的"控制器复位"：会删除所有IO Submission/Completion Queue，复位Admin Queue，但**PCIe链路本身不受影响**——是本目录里唯一不涉及PCIe链路层的复位方式，也是固件升级"立即激活"时default使用的复位方式(`fwActiveByResetList = ['resetByEN']`) | 是（IO队列被清空，需要重新创建才能继续下发IO） |
| **`resetByNSSRC`（NVM Subsystem Reset）** | NVM子系统层 | 通过NSSR寄存器触发，是NVMe规范里**范围最大**的复位方式——如果一个NVM Subsystem下有多个Controller（比如`SysDualPort`的双端口场景），子系统复位会影响到**所有**这些Controller，不是单一Controller的私有行为 | 是，且影响范围可能波及同子系统下的其它Controller |

**辅助操作：`removeRescanPCIe()`** —— 不是标准的"复位"命令，而是操作系统层面的`echo 1 > .../remove`+`echo 1 > .../rescan`，让Linux PCIe子系统"假装这个设备被拔出再插回"，用于让某些必须重新走一遍完整PCIe枚举流程才能生效的变更（比如加密模式切换、复位后设备"漂移"了PCIe地址）恢复正常，是很多脚本收尾时的"兜底恢复手段"。

**Samanea框架里"Reset+特性叠加"的通用判定套路**（在`SysPI`/`SysKPIO`等目录反复出现）：先起后台IO确认线程存活→发Reset命令→用`self.resetexe.interruptFIOList`（通常是`['HotReset', 'resetByLinkDown', 'resetByFLR', 'resetByNSSRC']`）判断"这种Reset类型本来就应该打断IO"，如果IO意外停了但这个Reset类型不在这个列表里，才判定失败→循环若干轮后做一次"最终健康检查"（一次简单的写入必须成功）。读懂这个套路，`Samanea_Scripts`里几乎所有"XxxMixReset"类脚本都能秒懂。

---

## 3 个脚本精读

### 1. `SYS_Reset_LinkDownMixFIORead.py` — LinkDown复位 + 全量IO模式遍历（建议第一个读）

**一句话：** 遍历几乎所有IO模式(write/randwrite/read/randread/rw/randrw/trim/randtrim)×多种blocksize×多种队列深度的组合，每种组合都先起后台IO再发一次`resetByLinkDown`（PCIe链路层复位），最内层循环结束后做一次固定参数的写入作为"最终健康检查"。这是理解本目录"复位测试标准套路"最直接的入门脚本——只涉及一种Reset类型，逻辑最简单。

**关键步骤：**

```89:111:Samanea_Scripts/SysReset/SYS_Reset_LinkDownMixFIORead.py
            for mode in self.modeList:
                for bs in self.blocksizeList:
                    for qd in self.qdlist:
                        self.fioList = [{"filename": filename, "mode": mode, ..., "runTime": self.fioRunTime, ...}
                                        for index, filename in enumerate(self.devList)]
                        self.fioexe.runBgFIOByMultipleThreads(kwargsList=self.fioList)
                        time.sleep(10)
                        if not all(threadIns.is_alive() for threadIns in self.fioexe.bgFioThreadList):
                            raise SamaneaError.CaseFail(...)                   # 后台IO没能正常起来
                        for devNum in range(deviceCount):
                            self.reset.resetByLinkDown(devNum=devNum)          # 对每个组合都发LinkDown复位
                        time.sleep(3)
```

```118:124:Samanea_Scripts/SysReset/SYS_Reset_LinkDownMixFIORead.py
        # Step3: Final check device io is good after LinkDown reset
        self.fioexe.runBgFIOByMultipleThreads(kwargsList=self.writeList, initFlag=True, waitThreadFinishTimeout=500)
        if any(self.fioexe.fioResultList):
            raise SamaneaError.CaseFail("Background FIO run failed!")        # 最终健康检查失败
```

**关键设计点：** 注意这里没有出现`interruptFIOList`那套"判断这种Reset是否该打断IO"的逻辑——因为本脚本只测LinkDown这一种Reset类型（已知它一定会打断IO），所以省略了这一层判断，直接固定跑完所有IO模式组合后统一做最终健康检查，比"多种Reset混测"的脚本（如`SYS_PI_MixReset.py`）更简单直接。

**Pass/Fail 判定：** ①任一组合下后台IO没能正常起来（发Reset前）→`CaseFail`；②所有组合跑完后的最终写入健康检查失败→`CaseFail`。中间过程里IO被LinkDown打断本身不视为失败(这是预期行为)。

**如果它 fail 了：**
- 先确认失败发生在"IO没起来"还是"最终健康检查"这一步，前者更可能是环境/资源问题（比如上一个IO模式组合的fio进程没有完全清理干净就开始了下一组合），后者才是真正"复位后设备恢复不正常"的问题
- 如果是最终健康检查失败，现场先执行`nvme reset <dev>`手动尝试恢复，然后检查`dmesg`里最后几次LinkDown复位附近是否有PCIe AER（Advanced Error Reporting）相关的异常日志，链路层复位如果处理不当容易在驱动层留下没有被正确清理的错误状态
- 记录清楚是在哪个具体的模式/blocksize/qd组合之后开始出现异常（虽然本脚本不专门针对某一种组合建立对照，但日志里每个组合都有清晰的分段打印），方便判断问题是否和特定的IO参数相关

---

### 2. `SYS_Reset_SubResetMixIOWithFS.py` — 子系统复位（NSSRC）+ 文件系统 + Critical Warning检查

**一句话：** 每轮先建文件系统写入一批带md5校验的文件并卸载，再另起一批后台IO，发送`resetByNSSRC`（NVM子系统复位，5种复位里范围最大的一种），复位后立即检查`sfx-status`里的`Critical Warning`字段必须是0（确认复位没有触发盘的任何硬件级告警），等待后台IO自然结束，循环20轮，最后做一次高队列深度的最终健康检查。

**关键步骤：**

```120:137:Samanea_Scripts/SysReset/SYS_Reset_SubResetMixIOWithFS.py
            self.fioexe.writeFilesOnMultiMountPoints(mountPointList=self.mountPointList, ..., mandatoryArgs={"verify": "md5", ...})
            self.umountMountPoints(mountPointList=self.mountPointList)
            self.fioexe.runBgFIOByMultipleThreads(kwargsList=self.fioList, initFlag=True, checkResult=False)
            for devNum in range(deviceCount):
                self.reset.resetByNSSRC(devNum=devNum)                     # 发子系统级复位

            criticalWarning = self.systemCmd.sendSystemCmd("sudo sfx-status %s|grep 'Critical Warning:'" ...)
            if criticalWarning.strip().split(":")[-1].strip() != "0":
                raise SamaneaError.CaseFail("Find Critical Warning in sfx-status!!!")   # 复位后必须无告警
```

**关键设计点：** 这是本目录里唯一在Reset后主动检查`sfx-status`的`Critical Warning`字段的脚本——因为子系统复位（NSSRC）是范围最大的一种复位，如果控制器内部状态机在复位过程中处理不当（比如误判为介质故障/温度异常），可能会意外置起Critical Warning告警位，这是比"IO是否正常"更底层的一层健康检查，值得在其它Reset相关脚本里也留意借鉴这个检查点。

**Pass/Fail 判定：** ①`checkFioNotKilled`一类的IO被异常打断判定（本脚本用简单的`ps -aux | grep fio`循环等待方式）；②复位后`Critical Warning`非0→`CaseFail`；③最终512队列深度写入健康检查失败→`CaseFail`。

**如果它 fail 了：**
- 如果是`Critical Warning`非0，这是**优先级最高的一类失败**——说明复位操作让盘进入了它自己认为的"异常"状态，现场要立即执行`nvme smart-log <dev>`确认具体是哪一位告警（介质错误/温度/只读模式等），并保留现场（不要贸然继续操作，因为Critical Warning有些场景对应只读模式等需要谨慎处理的状态）
- 如果是文件系统层的md5校验失败（写入阶段），说明子系统复位影响了范围可能超出预期——正常预期是"复位后台IO受影响"，但"复位前已经写完并卸载的文件"不应该被波及，如果这部分数据出问题需要重点关注
- IO检测用的是简单的进程存在性检查（不是`checkFioNotKilled`那种signal检查），如果怀疑是fio进程判断逻辑本身有误报，可以现场手动`ps aux | grep fio`交叉确认

---

### 3. `SYS_Reset_ResetWhileMedusaIO.py` — 5种Reset + Medusa压测工具 + 带外(Redfish)监控

**一句话：** 用一个叫`Medusa`（`maim`工具）的第三方IO压测工具（不是fio）在后台跑IO，依次遍历5种Reset类型，每种Reset下都要"起Medusa IO→确认在跑→发Reset→杀掉Medusa进程→重新起一次Medusa确认盘状态正常→通过Redfish（带外管理接口）检查SSD的硬件状态信息"，循环30轮，最后对所有出问题的端口做`remove/rescan`兜底恢复。这是本目录里综合性最强、涉及工具最多的脚本。

**关键步骤：**

```131:172:Samanea_Scripts/SysReset/SYS_Reset_ResetWhileMedusaIO.py
        for resetType in self.resetList:                                   # 5种Reset全部遍历
            TestBase.SamaneaThread(target=self.sendMedusaIO).start()       # 后台起Medusa IO
            if self.maimexe.checkMedusaIORunning(toolType=self.toolType):
                raise SamaneaError.CaseFail("MedusaIO not running!")
            self.resetexe.reset(resetType=resetType)                       # 发对应类型的Reset
            self.maimexe.stopMedusaIO(toolType=self.toolType)               # 主动杀掉Medusa进程(不等它自然结束)
            ret = self.maimexe.runMedusa(...)                               # 重新起一次短时间Medusa,检查盘是否恢复正常
            if ret not in (0, 1):
                raise SamaneaError.CompareError("Compare Fail!")
            err_result = self.tryCheckRedfishInfo()                        # 通过Redfish(带外接口)查SSD硬件状态
```

**关键设计点：** 这是唯一引入**带外管理（Out-of-Band，OOB）监控**的脚本——`Redfish`是服务器BMC（Baseboard Management Controller，独立于主CPU/OS运行的管理芯片）提供的标准管理API，`checkRedfishDictForAllDisk()`通过这条"不依赖操作系统、不经过PCIe驱动"的独立通路查询磘的健康状态。这个设计的意义在于：如果复位把OS内的NVMe驱动/PCIe链路搞出问题，标准的"跑`nvme`命令"这条路径本身可能已经不可用了，这时候带外接口是**唯一还能独立确认硬件真实状态**的手段——这是一个很有代表性的"排查复位类问题，光看OS内命令输出可能不够，要有独立于OS的验证手段"的思路。

**Pass/Fail 判定：** ①Medusa IO没能起来→`CaseFail`；②复位恢复后再跑Medusa返回值不是0/1（`Compare Fail`说明数据校验或工具本身报告了非预期状态）；③Redfish查到的带外磘信息里出现非空且非"255/None"（255通常代表"暂不可读，稍后重试"的临时状态，脚本会重试4次）的错误码→循环结束后统一判`CaseFail`。

**如果它 fail 了：**
- 先确认是哪一种Reset类型触发的，5种复位里`resetByNSSRC`范围最大，出问题概率通常也更值得关注；`resetByEN`比较特殊（不涉及PCIe链路），如果只在这种复位下出问题，要把排查方向聚焦在NVMe控制器内部状态机而不是PCIe链路层
- 如果是Redfish带外检查报错但OS内`nvme`命令一切正常——说明问题可能只是BMC/Redfish服务本身的短暂延迟或异常（脚本已经做了4次重试兼容"255临时不可读"的情况），可以先确认BMC本身是否稳定；但如果OS内命令也已经不正常，则说明这次复位问题比较严重，两条通路（in-band和out-of-band）的信息要结合起来看
- 收尾的`removeRescanPCIe`是专门用来处理"复位后设备PCIe地址漂移/枚举异常"这类问题的兜底手段，如果发现即便脚本结束后设备依然不在预期状态，现场可以手动对该PCIe端口执行同样的remove/rescan操作尝试恢复
- 涉及`PowerEdge R750`这类特定服务器型号的判断分支（`self.redfish.productName`），如果在不同型号服务器上排查同类问题，要注意Redfish接口的具体查询/等待逻辑可能因厂商实现差异而略有不同

---

## 推荐精读顺序

| 阶段 | 脚本 | 为什么这么排 |
| --- | --- | --- |
| 1 | `SYS_Reset_LinkDownMixFIORead.py` | 只涉及一种Reset类型，逻辑最简单，先建立"复位测试标准套路"的基本认识 |
| 2 | `SYS_Reset_SubResetMixIOWithFS.py` | 认识范围最大的NSSRC子系统复位，学会`Critical Warning`这个比"IO是否正常"更底层的健康检查点 |
| 3 | `SYS_Reset_ResetWhileMedusaIO.py` | 综合性最强，引入Medusa压测工具和Redfish带外监控，理解"OS内检查不够时用带外接口交叉验证"的排查思路 |

---

## 小结：这个目录教会你什么

读完 `SysReset` 之后，你应该已经能：
- 分清5种Reset类型各自的协议层级（PCIe链路层/PCIe功能层/NVMe控制器层/NVM子系统层）和影响范围大小，这个知识在`SysPI`/`SysKPIO`/`SysDualPort`等几乎所有其它目录的"MixReset"叠加脚本里都要用到
- 掌握Samanea框架"复位+IO叠加"测试的通用判定套路：先确认IO正常起来→发Reset→区分"这种Reset是否该打断IO"→最终健康检查，读懂这个模板，一大类脚本都能快速理解
- 知道复位后除了检查IO是否正常，还应该检查`sfx-status`的`Critical Warning`这类更底层的健康告警字段
- 理解带外管理（Redfish/BMC）监控的价值——当怀疑复位把操作系统内的驱动/链路状态搞坏、常规`nvme`命令都可能不可靠时，带外接口是独立于OS的"最后一道验证手段"
- 建立"这个目录虽然脚本数量少，但里面的Reset语义知识是理解其它几十个目录里`MixReset`叠加场景的必备基础"这层认识——建议在读任何带`Reset`字样的脚本之前，先回来复习一下这份指南
