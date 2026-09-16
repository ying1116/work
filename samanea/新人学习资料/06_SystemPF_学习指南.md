# `Samanea_Scripts/SystemPF/` 学习指南

> 编号接续 `05_SysDatabase_学习指南.md` 之后，本篇为 `06`。目录名是 `SystemPF`（不是`SysXXX`格式，但同样以`Sys`开头，按之前约定的优先级归入本系列）。

## 这个目录测的是什么

`SystemPF` 是 **System Power Fail（系统级断电/复位）** 专项目录，也是整个 Samanea 框架里"最硬核"的测试类别之一：故意在盘做IO的过程中突然断电/重启/复位，然后验证：

1. **数据完整性**：断电前写进去、断电前已经ACK的数据，断电重新上电后读出来必须是对的（fio md5/crc32 verify）
2. **控制器恢复能力**：断电后盘要能正常被识别、正常响应命令，不能变砖、不能进入异常状态
3. **在各种"叠加场景"下依然如此**：GC进行中断电、文件系统/LVM/RAID之上断电、只读模式/安全擦除等特殊控制器状态下断电、Atomic Write边界条件下断电……这些叠加场景比"空盘断电"复杂得多，也是本目录43个脚本的主要差异点

`SystemPF` 和 `SysFIO` 里也有的几个PF类脚本（如 `SYS_FIO_QuarchOffWithRecoveryAndIO.py`）核心机制是一样的（都依赖 `PowerCycle.py`），但 `SysFIO` 里的PF脚本更偏"作为FIO测试大类里的一种变体"，而 `SystemPF` 是把"断电"本身当作**主要测试维度**，围绕它做大量场景组合和长时间循环（很多脚本要跑100~1000轮甚至14天）。

## 前置概念：本目录专属术语

### 断电方式（`powerType`）——脚本名的第一层信息

框架支持多种"制造断电/复位"的手段，通过命令行参数 `--powerType` 指定，在 `Samanea_Lib/PowerCycle.py` 里定义：

| `powerType` | 实现方式 | 说明 |
| --- | --- | --- |
| **1**（默认，多数脚本用这个） | PowerSwitch硬件继电器直接切断AC电源 | 最"硬核"、最接近真实断电场景，需要物理PowerSwitch设备 |
| **2** | `sudo ipmitool power cycle` | 通过BMC远程做DC电源循环，本目录里**脚本名带 `DC` 前缀的**（如 `SPF_DCRWUnalignWithFIO.py`）用的就是这种方式 |
| **3** | relay（继电器，配合Quarch等设备的具体开关动作） | |
| **4** | `reboot` 系统命令 | 软重启（OS层面），**脚本名带 `Reboot` 的**用这个，冲击力比真正断电小，但更贴近"用户主动重启"场景 |
| **5** | quarchpy（Quarch编程电源模块） | 可编程电源设备，能做更精细的断电时序控制 |
| **6** | `sudo ipmitool ... chassis power reset` | 通过IPMI做硬重启 |

**这是读本目录脚本名字的关键线索**：看到 `Reboot` 就知道是软重启（powerType=4），看到 `DC` 就知道是ipmitool DC电源循环（powerType=2），其余没有特殊前缀、直接叫 `SPF_xxx` 或数字前缀的多半用默认的PowerSwitch硬断电（powerType=1）。

### `cont` 断点续跑机制——本目录的核心代码模式

因为测试本身要**把机器断电重启**，Python进程自己也会跟着死掉，所以这类脚本的 `run()` 函数几乎都遵循同一个模式（在总纲 [PowerCycle.py](../../Samanea_Lib/PowerCycle.py) 里实现）：

```python
cont = self.pcexe.powerCycle(getContFlag=True)   # 读取上次断电前保存的状态,没有就是None
testLoop = cont.get("testLoop") if cont else 0

while testLoop < self.loopCnt or self.powerCycle:
    if not self.powerCycle:                       # self.powerCycle为空 => 这是"断电前"这一段
        ...                                        # 做IO、准备现场
        cont = {"testLoop": testLoop, ...}          # 把需要在重启后恢复的状态打包成dict
        self.systemCmd.sendSystemCmd("sudo sync")   # 断电前一定要sync,否则文件系统层面的数据没法保证落盘
        self.pcexe.powerCycle(cont=cont)            # 触发断电/重启,这一行调用后进程即将被杀掉,不会返回
    else:                                          # self.powerCycle不为空 => 这是"重启后恢复执行"这一段
        cont = self.pcexe.powerCycle(getContFlag=self.powerCycle)  # 取回断电前保存的cont
        testLoop = cont["testLoop"]
        self.powerCycle = None
        ...                                        # 重新挂载/识别设备,读出数据校验
```

`cont` 字典是**断点续跑的全部状态**——脚本重启后能不能正确恢复现场（当前是第几轮循环、刚才用的什么fio参数、文件名是什么），完全取决于这个字典有没有把关键信息都存进去。**读一个 `SystemPF` 脚本时，最快抓住其逻辑的方法就是找到 `cont = {...}` 这一行，看它存了什么——那基本就是这个脚本"断电前需要记住、断电后需要恢复"的全部内容。**

### 其它高频术语

| 术语 | 含义 |
| --- | --- |
| **GC触发（GC Trigger）** | 盘在写入达到一定程度后会启动内部垃圾回收（Garbage Collection），这时候盘内部有大量"自己产生"的读写（不是主机下发的），如果这时候断电，是对固件最严苛的考验之一；框架用 `SpecStruct.GetGCInfo(devInfo).trigState` 检测GC是否已触发 |
| **Atomic Write / NAWUN** | NVMe的"原子写"特性：只要单次写入不超过 `NAWUN`（Namespace Atomic Write Unit Normal）规定的大小，即使写入过程中断电，这次写要么完全成功要么完全没发生，不会出现"写了一半"的脏数据；本目录 `SPF_AtomicWriteWithSystemPF.py` 专门验证这个边界：块大小 ≤ NAWUN时**不允许**有任何verify错误，块大小明显超过NAWUN时**允许**少量错误（因为已经超出了原子写保证的范围） |
| **RMW（Read-Modify-Write）** | 当写入的数据没有对齐到盘的物理页/块大小时，控制器需要先读出原有数据、和新数据合并、再整体写回，这个过程比对齐写更复杂，断电时机更容易暴露问题，脚本名里的 `Unalign`/`RMW` 都和这个相关 |
| **只读模式（Read-Only Mode）** | 盘在检测到某些严重异常（比如模拟的电容失效 `injectCapFail`）时会自动切到只读模式保护数据，本目录用 `SpecStruct.injectCapFail`/`setAssertmode` 主动触发这个状态，再验证"只读模式下断电、恢复后"是否正常（`SPF_PFafterReadOnlyMode.py`） |
| **FDL模式（Field Download/Debug Mode）** | 一种特殊的启动/调试模式（通过 `setbootOption` 设置），`SPF_PFafterFDLMode.py` 验证这个模式下断电恢复是否正常 |
| **EH（Error Handling）Done** | 控制器完成错误处理流程后的状态，`SPF_PFWithReadErrorAndEHDone.py` 测的是"故意制造读错误，等控制器完成错误处理后再断电" |
| **DMS Pattern** | 类似Windows下WHQL/DMS认证测试使用的IO压力模式（一种特定的fio负载组合），用来模拟Windows平台常见的IO特征 |
| **lbaf / sector size切换** | 断电测试常常会和"改变盘的格式化扇区大小（512B/4K，即`lbaf`）"结合，因为格式化操作和断电时机的组合也是一个容易出问题的交叉点 |

---

## 子分类

| 分类 | 特征 | 核心测试意图 | 代表脚本 |
| --- | --- | --- | --- |
| 1. 基础裸盘PF+FIO校验 | `SystemPFWithWR`、`RebootRWUnalignWithFIO`、`PF2RebootAfterFIO(For1000Loop)`、`FIOWithPowerSwitchFor1000Loop`、`SystemPFRWUnalignWithFIO`、`RebootRWWithMonitorMwaitDuringIO`、`SystemPFWithWRVerifyState` | 裸盘（不带文件系统）上做IO+断电+md5/crc校验，是最基础的场景，反复循环上百/上千轮 | `SPF_XFSWithSystemPFOnMultiCards.py`（这个虽然带文件系统，但流程最典型，见下方深度解析） |
| 2. GC期间断电 | `351_PFWhileGCTriggeredByFIOWithMultiCards`、`RebootWhileGCTriggeredByFIO`、`PF3PFWhileGCTriggeredByFIO`、`352_PFAfterGCDoneOnMultiCardsByFIO`、`PF3PFAfterGCDoneWithFIO`、`DCRWUnalignDuringGC` | 专门等盘触发内部GC后再断电（或GC结束后断电），验证GC进行中/刚结束时断电不影响数据和盘状态 | `351_SPF_PFWhileGCTriggeredByFIOWithMultiCards.py` |
| 3. 文件系统/LVM/RAID/多分区断电 | `XFSWithSystemPFOnMultiCards`、`EXT4WithSystemPFOnMultiCards`、`RebootWithFileSystemDuringIO`、`PF1lvmXFS`、`lvmSwapAutoMount`、`RebootRWUnalignForDiffFS`、`SystemPFRWUnalignWithNSForDiffFS`、`SystemPFRWUnalignMultiPartitionsForDiffFS`、`DCRWUnalignRaid1`、`PFDuringFileSystemFIOVerifyWithRMW`、`RebootRWUnalignWithNS` | 在文件系统/LVM/RAID/多命名空间/多分区之上断电，比裸盘场景多一层"文件系统自身一致性"的考验 | `SPF_XFSWithSystemPFOnMultiCards.py` |
| 4. 特殊控制器状态下断电 | `PFafterReadOnlyMode`、`PFafterFDLMode`、`PFWithFreeBlockLess12`、`PFWithReadErrorAndEHDone`、`PFDuringSecureErase`、`PF2PFAfterSecureErase`、`CleanInit0AndReboot`、`ShutdownWithDataIntegration` | 先主动构造一个特殊/异常状态（只读模式、剩余空闲块极少、安全擦除中、读错误恢复中……），再断电验证恢复能力 | `SPF_PFafterReadOnlyMode.py` |
| 5. Atomic Write边界验证 | `AtomicWriteWithSystemPF`、`AtomicWritePFRebootWithFIOPattern` | 围绕NAWUN原子写大小分三档（小于/等于/大于）构造写入块大小,验证断电后数据完整性边界是否符合原子写规格 | `SPF_AtomicWriteWithSystemPF.py` |
| 6. RMW/覆盖写特殊IO模式断电 | `PFDuringFIOVerifyWithRMW`、`PFDuringFIOWithRMW`、`4kTailOverlapWriteSystemPFWithVerify`、`PowerResetWithDMSPatternIO`、`DCAndRebootWithDMSPatternIO` | 非对齐写/尾部覆盖写/RMW/DMS特定IO模式这些"更容易触发内部数据合并逻辑"的写入方式，叠加断电 | 归入类别1/3阅读，模式与其相似 |
| 7. 超长时间综合压力 | `SystemPFWithRandBSQDMultipleThreadsAndNvmeCmdLongTime`、`SystemPFUnalignWithFIO` | 随机IO参数+并发nvme命令+固件升级+复位+断电,组合叠加,连续跑数天到14天,更接近"长期真实运行环境"的综合考验 | `SPF_SystemPFWithRandBSQDMultipleThreadsAndNvmeCmdLongTime.py` |

**环境依赖提醒：** 多数脚本 `<RESOURCE>` 标注了 `PowerSwitch`（需要物理电源开关设备）,部分标 `Multi-Cards`（需要多张卡）,长时间脚本标 `NoRelay-LongTime`（暗示这类脚本会长期占用测试机,不建议频繁手动打断）。这个目录对**物理测试环境**的依赖是全部`Sys`系列目录里最重的。

---

## 5 个代表脚本精读

### 1. `SPF_XFSWithSystemPFOnMultiCards.py` — 最典型的"文件系统+PF+md5校验"流程（建议第一个读）

**一句话：** 多张卡各自建XFS文件系统并挂载，用fio写文件并做md5校验，写到10%左右触发系统断电（`powerType=1`硬断电），重启后重新挂载、读文件验证md5，删除文件、卸载，循环100轮。这个脚本把本目录最核心的 `cont` 断点续跑模式演示得最清楚。

**关键步骤：**

```110:167:Samanea_Scripts/SystemPF/SPF_XFSWithSystemPFOnMultiCards.py
    def run(self):
        testLoop = 0
        while testLoop < self.loopCnt:
            if not self.powerCycle:                      # 断电前分支
                testLoop += 1
                # Step 1: Create xfs file system with full disk (只在第1轮做)
                if testLoop == 1:
                    self.mkfsOnDevices(devList=self.devList, fileTypeList=self.testFS[0])
                # Step 2: 挂载
                self.mountDevices(devList=self.devList, mountPointList=self.mountPointList)
                # Step 3: fio写文件+md5 verify
                self.fioexe.writeFilesOnMultiMountPoints(mountPointList=self.mountPointList, loop=testLoop,
                                                         writeSizeList=self.expectedWriteSize,
                                                         mandatoryArgs=self.mandatoryArgs)
                # Step 4: 触发断电,把loop号/fio记录存进cont
                cont = {"loop": testLoop, "insideStepId": self.insideStepId, "fioTmpRecords": self.fioexe.fioTmpRecords}
                self.pcexe.powerCycle(cont=cont)          # 触发断电,这一行之后进程会被杀掉
            else:                                          # 重启后恢复分支
                cont = self.pcexe.powerCycle(getContFlag=self.powerCycle)
                testLoop = cont["loop"]
                self.powerCycle = None
                self.insideStepId, self.fioexe.fioTmpRecords = cont['insideStepId'], cont["fioTmpRecords"]
                self.mountDevices(devList=self.devList, mountPointList=self.mountPointList)   # 重新挂载(断电后设备号可能变化)
                # Step 5: fio读文件校验md5
                self.fioexe.readFilesOnMultiMountPoints(mountPointList=self.mountPointList, verify=self.mandatoryArgs["verify"])
                # Step 6: 清理,为下一轮腾空间
                self.fioexe.removeFilesForAvailableSpaceOnMp(mountPointList=self.mountPointList, minAvailSize=2 * self.expectedWriteSize)
                self.umountMountPoints(mountPointList=self.mountPointList)
```

**Pass/Fail 判定：** 核心校验点在 `self.fioexe.readFilesOnMultiMountPoints(..., verify="md5")` —— fio 读取时会重新计算文件md5并和写入时的md5比较，不一致就是数据完整性问题，框架内部会转成 `CaseFail`。此外断电/重启本身如果失败（比如设备没重新识别出来）会在 `mountDevices` 阶段直接报错。

**如果它 fail 了：**
- 先分清失败发生在"断电前"还是"重启恢复后"——看日志最后一条正常输出是 Step几，配合 `cont` 里存的 `loop` 编号，能知道断在了第几轮的第几步
- 如果重启后设备没找到/挂载失败 → 现场执行 `lsblk`/`nvme list` 确认盘是否正常被识别，检查 `dmesg` 里断电瞬间和重启后的内核日志，看有没有驱动加载异常或者设备号漂移（PCIe插槽枚举顺序有时断电重启后会变化）
- 如果是md5校验失败 → 这是最需要重视的数据完整性问题，记录当时的循环轮数(`loop`)、涉及哪个mountPoint/哪张卡，检查该卡当时的 `dmesg`/`smart-log`,参考 [Debug手册 4.2](02_Debug排查手册.md#42-数据不一致dmc--verify-fail)
- 如果怀疑是"断电时机"没有真正落在IO进行中（比如fio提前跑完了）→ 检查Step3执行耗时和断电触发的时间点是否合理

---

### 2. `351_SPF_PFWhileGCTriggeredByFIOWithMultiCards.py` — GC进行中断电（高风险场景）

**一句话：** 先把所有卡写满触发第一次GC（只在第1轮做），然后后台跑随机写，主动检测各卡"是否已经触发GC"（`GetGCInfo().trigState`），一旦检测到GC触发就立即断电，验证GC进行中断电不影响数据完整性和控制器稳定性。1000轮循环。

**关键步骤：**

```128:170:Samanea_Scripts/SystemPF/351_SPF_PFWhileGCTriggeredByFIOWithMultiCards.py
                # Step 1: Precondition fio write to fill up all cards（只在第1轮）
                if testLoop == 1:
                    self.fioexe.runBgFIOByMultipleThreads(kwargsList=self.kwargsListPre, initFlag=True, waitThreadFinishTimeout=self.fioFullDriveTimeout)

                # Step 2: 后台跑randwrite触发GC(不阻塞,后台线程持续写)
                self.fioexe.runBgFIOByMultipleThreads(kwargsList=self.kwargsListTest)

                # Step 3: 轮询检测是否已触发GC,检测到就立刻跳出循环去断电
                startTime = time.time()
                while time.time() - startTime < self.fioRunTime:
                    fioThreadStatus = [threadIns.is_alive() for threadIns in self.fioexe.bgFioThreadList]
                    if not all(fioThreadStatus):
                        raise SamaneaError.CaseFail("FIO job early exit!")   # fio没到期就提前退出=异常
                    gcTriggerFlag = False
                    for devInfo in self.devList:
                        currentGCInfo = SpecStruct.GetGCInfo(devInfo=self.drivePattern.match(devInfo).group())
                        if currentGCInfo.trigState == 1:
                            gcTriggerFlag = True
                    if gcTriggerFlag:
                        break

                # Step 4: 断电(此时后台fio还在跑,盘内部GC也在进行)
                cont = {"testLoop": testLoop, "insideStepId": self.insideStepId, "tmpFileList": tmpFileList, ...}
                self.systemCmd.sendSystemCmd("sudo sync", showLog=True)
                self.pcexe.powerCycle(cont=cont)
```

**关键设计点：** 这个脚本的断电时机不是"固定sleep多久"，而是**主动轮询盘的GC状态**，检测到GC已经触发才断电——这比"随便找个时间点断电"命中"GC进行中"这个窗口的概率高得多。这是本目录里"如何精准构造一个高风险时间窗口"的典型写法，值得和脚本1里"写到10%左右就断电"这种粗粒度控制对比着看。

**Pass/Fail 判定：** ① 后台fio线程提前退出（`not all(fioThreadStatus)`）视为异常直接 `CaseFail`；② fio本身内置的verify（md5/crc32等,取决于`kwargsListTest`里的`verify`参数）在**下一轮**Step1（如果有）或专门的读校验阶段体现出来——注意这个脚本本身**没有显式的读校验步骤**，数据完整性校验隐含在fio自身的 `verify` 参数机制里（fio进程如果写入时开了verify,读到不一致数据时fio自己会报错,体现在 `.sum` 结果文件或`fioResultList`里）。

**如果它 fail 了：**
- `FIO job early exit!` → 说明断电之前fio就已经异常退出了,这通常不是断电导致的问题,而是断电前的IO本身出了问题(盘响应超时、命令报错等),先看fio的输出文件和当时的 `dmesg`
- 断电后恢复失败/数据校验失败 → 这是"GC进行中断电"这个场景本身命中的问题,是本目录里**优先级最高**的一类fail,建议第一时间保留现场(不要重新格式化盘),检查 `sfx-status`/固件的GC相关日志(如果固件有GC计数器/状态寄存器可查),对照 [术语表](01_术语表.md) 里GC/WL相关概念整理现象
- 想确认断电时机是否真的命中了GC → 看日志里 `[{devInfo}] GC triggered!` 这条是否在断电前打出来了,如果1000轮里大部分轮次跑满了 `self.fioRunTime`（4小时）才断电但没检测到GC触发,可能说明当前盘的GC触发条件在测试环境下不容易满足,需要和开发确认

---

### 3. `SPF_PFafterReadOnlyMode.py` — 只读模式下断电（特殊控制器状态类代表）

**一句话：** 主动给所有盘注入"电容失效"模拟信号（`injectCapFail`），触发盘进入只读保护模式，验证写操作确实被拒绝后，立即断电，重启后清除只读状态、恢复环境，再用随机fio参数验证盘能正常读写。10轮循环，Duration标注10小时。

**关键步骤：**

```90:111:Samanea_Scripts/SystemPF/SPF_PFafterReadOnlyMode.py
    def triggerReadOnly(self):
        for dev in self.devList:
            SpecStruct.setAssertmode(assertmode=1, test_case=self, dev=dev)
            SpecStruct.injectCapFail(cap_fail_flag=1, test_case=self, dev=dev)     # 模拟电容失效
            SpecStruct.setCapTestInterval(interval_s=1, test_case=self, dev=dev)
            SpecStruct.setAssertmode(assertmode=0, test_case=self, dev=dev)
        time.sleep(2)
        for dev in self.devList:
            test_cmd = f"sudo dd if=/dev/zero of={dev} bs=512 count=1 2>&1"
            result = self.systemCmd.sendSystemCmd(cmdline=test_cmd, stdout=True, showLog=False)
            if "Read-only file system" not in result and "Permission denied" not in result:
                self.logger.warning(f"[{dev}] Read-only mode verification: write operation may not be blocked")   # 只读模式没生效,记警告
            else:
                self.logger.info(f"[{dev}] Read-only mode verified successfully")
```

```133:174:Samanea_Scripts/SystemPF/SPF_PFafterReadOnlyMode.py
    def run(self):
        ...
        while testLoop < self.testLoops or self.powerCycle:
            if not self.powerCycle:
                self.triggerReadOnly()                       # Step1: 触发只读模式(并用dd测试写入验证)
                cont = {"testLoop": testLoop, "init_sector_size_list": init_sector_size_list}
                self.systemCmd.sendSystemCmd("sudo sync", showLog=True)
                self.pcexe.powerCycle(cont=cont)              # Step2: 立即断电
            else:
                # Step3: 恢复环境 —— 清除只读状态,如果扇区大小意外变化则重新格式化纠正
                for index, dev in enumerate(self.devList):
                    self.systemCmd.sendSystemCmd(cmdline=f"sudo sfx-recovery --cmd 'cleanCard {dev}'", showLog=True)
                    if init_sector_size_list[index] != curr_sector_size_list[index]:
                        format_result = self.systemCmd.sendSystemCmd(cmdline=f"sudo nvme format -l {lbaf} {dev}", checkRet=True)
                        if verify_sector_size[index] != init_sector_size_list[index]:
                            raise SamaneaError.CaseFail(f"[{dev}] Format failed: expected sector size ...")
                # Step4: 用随机bs/qd/numjobs跑一遍fio,验证盘能正常IO
                self.fioexe.runBgFIOByMultipleThreads(kwargsList=self.kwargsListTest, waitThreadFinishTimeout=0)
                if any(self.fioexe.fioResultList):
                    raise SamaneaError.CaseFail("Background FIO run failed!")
```

注意这里的 `sfx-recovery --cmd 'cleanCard'` 命令 —— 这是ScaleFlux专属的恢复工具,专门用于清除盘的异常状态(比如只读保护),在很多"特殊状态类"脚本的恢复阶段都会看到类似命令,如果你在现场排查时发现盘处于只读/异常状态,这也是一个可以尝试的手动恢复手段(**但生产环境慎用,建议先确认这是测试环境**)。

**Pass/Fail 判定：** ① 只读模式没生效只是 `warning`（不会让case失败,只是提示环境可能有问题）；② 重新格式化后扇区大小验证不通过 → `CaseFail`；③ 恢复后的fio跑失败(`fioResultList`非空)→ `CaseFail`。

**如果它 fail 了：**
- 如果日志里出现 `Read-only mode verification: write operation may not be blocked` 的warning较多 → 说明"注入电容失效"这个模拟手段本身可能没在当前固件版本上生效,需要先确认这是环境/固件配置问题还是测试本身的预期
- `Format failed: expected sector size ...` → 说明断电+只读恢复流程中,盘的格式化状态出现了意外变化,需要检查断电时序是否影响了固件的格式化状态机
- 恢复后的fio失败 → 说明"只读模式+断电"这个组合场景下,盘没有正确恢复到可用状态,这是本类脚本要验证的核心风险点,记录现场后重点排查 `sfx-status`/`nvme smart-log` 里的 Critical Warning 位

---

### 4. `SPF_AtomicWriteWithSystemPF.py` — Atomic Write边界验证（本目录概念性最强的脚本）

**一句话：** 根据NAWUN算出这张卡的"原子写大小"（`atomicWriteSize`），构造三档不同的fio写入块大小（明显小于/等于/明显大于原子写大小），在随机写进行到一半时断电，读回验证：块大小在原子写保证范围内时**不允许**有任何数据错误，超出范围时**允许最多4个**错误点。

**关键步骤：**

```113:117:Samanea_Scripts/SystemPF/SPF_AtomicWriteWithSystemPF.py
    def getAtomicWriteSize(self, dev):
        nawun = self.idfyNSIns.idfyNs(devNum=dev).nawun            # 从Identify Namespace读出NAWUN
        originalSectorSize = self.formatIns.getSectorSize(devNum=int(dev[-3]))
        atomicWriteSize = int(((nawun+1)*originalSectorSize)/1024)  # 换算成KB
        return originalSectorSize, atomicWriteSize
```

```148:159:Samanea_Scripts/SystemPF/SPF_AtomicWriteWithSystemPF.py
            if 0 < getBlockSizeLoop <= loopCnt//3:
                blockSize = str(random.randrange(startBlockSize, atomicWriteSize-1, stepBlockSize))+'KB'   # 第1档:明显小于原子写大小
            elif loopCnt//3 < getBlockSizeLoop <= loopCnt//3*2:
                blockSize = str(atomicWriteSize)+'KB'                                                       # 第2档:正好等于原子写大小
            else:
                blockSize = str(random.randrange(atomicWriteSize+startBlockSize, atomicWriteSize * 2, stepBlockSize))+'KB'  # 第3档:明显大于
                allowVerifyErr = 4                                                                            # 只有这一档才允许有verify错误
```

```176:230:Samanea_Scripts/SystemPF/SPF_AtomicWriteWithSystemPF.py
            # Step1: 4路并发seqwrite 200G(4个不同offset,共800G)
            self.fioexe.runFIO(..., mode=self.modeList[0], blockSize=blockSize, ...)
            # Step2: 4路并发randwrite 200G,后台运行
            self.fioexe.runFIO(..., mode=self.modeList[1], blockSize=blockSize, ..., background=True)
            sleepTime = random.randint(60, FioRunTime//2)     # 睡到randwrite跑到一半左右
            time.sleep(sleepTime)
            FioFlag = self.checkFIOrunning()
            if FioFlag != 256:                                  # 确认fio确实还在跑(不是提前跑完了)
                self.logger.info("Fio job still running, will PowerCycle the test server")
            else:
                raise SamaneaError.CaseFail("Fio job has finished , please check the test script")
            # Step3: 断电(用goto机制处理断电重启后跳回同一循环体继续走)
            self.pcexe.powerCycle(cont=cont)
            ...
            # Step4: 读+verify,检查错误点数量是否在允许范围内
            fioVerifyErrCntList = self.fioexe.checkverifyErrCnt(fioFileList=fiofileList)
            for i in range(len(fioVerifyErrCntList)):
                if int(fioVerifyErrCntList[i]) > allowVerifyErr:
                    raise SamaneaError.CaseFail(f"Error count is more than allowed value: {allowVerifyErr}, please check the env")
```

**这是理解"原子写"最好的一个脚本**：如果块大小没超过NAWUN，断电后读回必须**完全正确**（`allowVerifyErr=0`）——这是NVMe规范对原子写的硬性保证；如果块大小超过了NAWUN，规范不再保证原子性，所以脚本容忍最多4个错误点（`allowVerifyErr=4`）——这不是"测试放水"，而是**准确对应了协议规格的边界**，是很典型的"根据协议定义合理的Pass/Fail阈值"的例子。

**Pass/Fail 判定：** `Error count is more than allowed value` → `CaseFail`；此外 `checkFIOrunning()` 发现fio提前结束（`FioFlag == 256`，说明进程已经不在了）也会直接失败，因为这说明断电没有命中"IO进行中"这个窗口。

**如果它 fail 了：**
- 先看是哪一档blockSize（小于/等于/大于NAWUN）失败的——日志里能看到当前的 `blockSize` 和 `allowVerifyErr` 取值,对应`cont`字典里也存了这两个值
- 如果是"小于等于NAWUN"这两档出现了verify错误（哪怕只有1个）→ **这是严重的原子写保证被打破**的问题,优先级很高,需要重点排查
- 如果是"大于NAWUN"这一档错误数超过4个（而不是0个错误都不行）→ 说明超出保证范围后的实际表现比预期更差,也值得关注但不属于"打破协议保证"这一类
- `Fio job has finished, please check the test script` → 说明断电时机没控制好(sleep时间设置不合理,或者fio跑得比预期快),这属于脚本参数调优问题,不一定是盘的问题

---

### 5. `SPF_SystemPFWithRandBSQDMultipleThreadsAndNvmeCmdLongTime.py` — 长期综合压力测试（本目录最复杂脚本）

**一句话：** 14天长跑，每3~5小时做一次断电（`powerType`在软重启`4`和硬断电`1`之间交替），期间叠加：多线程随机bs/qd/numjobs的fio、每5秒并发发送一批nvme管理命令（`smart-log`/`error-log`/`id-ctrl`等）、每5轮做一次4~8小时随机idle+固件升级、断电前后各跑一轮fio验证。这是本目录里**场景叠加维度最多**的脚本,建议放在最后读，用来综合运用前面学到的所有概念。

**关键步骤：**

```181:220:Samanea_Scripts/SystemPF/SPF_SystemPFWithRandBSQDMultipleThreadsAndNvmeCmdLongTime.py
            while True:
                if time.time() - startTime > self.runTimePerPF*3600:    # 每3~5小时做一次PF
                    break
                # Step1: 多线程随机参数fio(每张卡起8个线程,各自随机bs/qd/numjobs/运行时长)
                self.runFioThread(testLoop)
                # Step2: 后台每5秒发一批nvme管理命令,和fio同时跑,检测命令是否都成功
                threadIns = TestBase.SamaneaThread(target=self.sendBgNVMeCmd, args=(self.fioRunTime))
                threadIns.start()
                self.waitAllThreadDone(self.threadList, report=False)   # 等fio线程都跑完
                self.checkSatus(fioFile=self.outputList)                # 检查fio结果(md5/crc等)
                while threadIns.is_alive():
                    if time.time()-self.nvmeStartTime > self.fioRunTime+10:
                        raise SamaneaError.CaseFail("Background nvme command test not done!!!")   # nvme命令线程该结束却没结束=超时
                else:
                    if not self.bgNVMeCmdResult:
                        raise SamaneaError.CaseFail("Background NVMe command test failed!!!")      # nvme命令执行有失败
```

```240:283:Samanea_Scripts/SystemPF/SPF_SystemPFWithRandBSQDMultipleThreadsAndNvmeCmdLongTime.py
            # Step3: 每5轮随机idle 4~8小时,然后固件升级(模拟真实运维中偶尔升级固件的场景)
            if testIdleLoop % 5 == 0:
                time.sleep(idleTime*60)
                self.fwexe.updateFW(devNum=fimename, fwFile=newFWImg, ...)
            # Step4: fw download+active+reset,同时跑fio(验证固件升级过程中IO正常)
            self.fwexe.updateFW(devNum=fimename, fwFile=baseFWImg, ...)   # 先降级
            self.fwexe.updateFW(devNum=fimename, fwFile=newFWImg, ...)    # 再升级
            self.reset.reset(devNum=devNum)                                # 复位生效
            # Step5: 复位后重新识别设备(设备号可能漂移),验证fio能正常跑
            self.devList = [self.getDevInfo(devNum=devNum) for devNum in range(self.getDevices())]
            # Step6: 触发SystemPF,交替软重启/硬断电给下一轮用
            nextPowerType = 4 if powerType == 1 else 1
            cont = {"testLoop": testLoop, ..., "powerType": nextPowerType, ...}
            self.pcexe.powerCycle(cont=cont)
```

**关键设计点：** `nextPowerType = 4 if powerType == 1 else 1` —— 每一轮在软重启（4）和硬断电（1）之间**交替**，这样14天的长跑里两种断电方式都能覆盖到，比单一断电方式的测试覆盖面更广。另外这个脚本的 `cont` 字典存的字段特别多（`sectorSizeDict`/`fioBaseStartRunTime`/`powerType`/`output`……），是本目录里 `cont` 设计最复杂的一个,适合用来巩固"断点续跑要存哪些状态"这个概念。

**Pass/Fail 判定：** ① fio结果异常（`checkSatus`内部校验）；② 后台nvme命令线程超时未结束或执行有失败(`bgNVMeCmdResult`)；③ 固件升级/复位失败会在 `fwexe.updateFW`/`reset.reset` 内部抛异常。

**如果它 fail 了：**
- 这个脚本运行周期长（14天,单次断电间隔3~5小时）,排查时**先定位是第几个"大轮次"、处于Step几**——日志里 `Start test loop` 和 `stepStart/stepEnd` 的输出是最主要的定位线索
- `Background NVMe command test failed!!!` → 说明在fio压测过程中,某个 `nvme` 管理命令(`smart-log`/`error-log`/`id-ctrl`等)执行失败了,先看日志里具体是哪条命令、哪张卡失败,这类问题往往和"IO压力下命令队列拥塞/管理命令优先级"有关
- 固件升级相关步骤失败 → 参照固件升级类脚本的通用排查思路(检查`fwexe.fwLog()`输出、确认固件文件、槠位参数)
- 因为这个脚本要跑很久,**如果只是想复现某一类问题,不建议直接重跑整个脚本**,可以参考其中某个"子场景"（比如固件升级+fio并发这段）单独构造一个更短的手动验证步骤

---

## 推荐精读顺序

| 阶段 | 类别 | 建议脚本 | 为什么这么排 |
| --- | --- | --- | --- |
| 1 | 断点续跑机制入门 | `SPF_XFSWithSystemPFOnMultiCards.py` | 先吃透 `cont` 字典+`self.powerCycle`分支这个核心代码模式,后面所有脚本都是这个模式的变体 |
| 2 | 裸盘基础PF | `SPF_SystemPFWithWR.py`、`SPF_RebootRWUnalignWithFIO.py` | 去掉文件系统这一层,对比着看断电方式(`powerType`)和是否对齐(`Unalign`)这两个维度 |
| 3 | GC期间断电 | `351_SPF_PFWhileGCTriggeredByFIOWithMultiCards.py` | 学习"主动检测内部状态再断电"这种更精准的时机构造方式 |
| 4 | 特殊控制器状态 | `SPF_PFafterReadOnlyMode.py`、`SPF_PFDuringSecureErase.py` | 理解"先构造异常/特殊状态,再叠加断电"这类脚本的通用结构 |
| 5 | 协议边界验证 | `SPF_AtomicWriteWithSystemPF.py` | 结合NVMe规范里NAWUN的定义,理解"如何根据协议本身定义合理的Pass/Fail阈值",而不是想当然认为verify错误数必须为0 |
| 6 | 文件系统/LVM/RAID交叉 | `SPF_PF1lvmXFS.py`、`SPF_DCRWUnalignRaid1.py` | 在阶段1基础上,替换成LVM/RAID等更复杂的存储层 |
| 7 | 长期综合压力 | `SPF_SystemPFWithRandBSQDMultipleThreadsAndNvmeCmdLongTime.py` | 综合运用前面所有概念(fio、nvme命令、固件升级、复位、断电交替),适合最后读 |

---

## 小结：这个目录教会你什么

读完 `SystemPF` 之后，你应该已经能：
- 看懂脚本名字里的编码信息：`Reboot`=软重启、`DC`=ipmitool DC电源循环、无特殊前缀=默认PowerSwitch硬断电，`Unalign`=非对齐IO，数字前缀(`351_`/`352_`)只是历史编号，和功能无关
- 读懂 `cont` 断点续跑这个贯穿全目录的核心代码模式：`self.powerCycle` 为空/非空对应"断电前"/"重启后"两个分支，`cont` 字典里存的字段就是"断点要记住的全部状态"
- 理解PF测试为什么要跟GC、只读模式、安全擦除、原子写边界这些场景做叠加——因为断电对盘最有杀伤力的时刻，往往不是"空闲时随便断"，而是命中这些"控制器内部状态复杂"的窗口
- 建立一个重要认知：**不是所有verify错误都代表bug**——原子写超出NAWUN范围后允许少量错误，是协议本身定义的边界，学会先看脚本判定逻辑里的阈值再下结论
- 排查这类fail时的基本思路：先定位断在哪一轮/哪一步（日志里的loop号+`stepStart/stepEnd`），再区分是"断电前IO本身异常"还是"断电恢复后状态不对"还是"数据校验不通过"，分别对应不同的排查方向（参考 [Debug手册](02_Debug排查手册.md)）
