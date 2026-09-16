# `Samanea_Scripts/SysCompatibility/` 学习指南

> 编号接续 `06_SystemPF_学习指南.md` 之后，本篇为 `07`。

## 这个目录测的是什么

`SysCompatibility` 是**固件升级（FW Upgrade）兼容性专项目录**，41个脚本全部以 `SYS_CMPT_` 开头，主题高度集中：**在各种叠加场景下做固件升级/降级，验证升级本身成功、升级前后数据完整、升级过程中IO不受严重影响**。

和 `SystemPF` 目录的关系：两者常常同时出现（`SystemPF`里有专门测"固件升级+断电"的脚本，本目录里也有"固件升级+SystemPF"的脚本），区别在于**测试的主要维度不同**——`SystemPF`以"断电"为主线、固件升级是叠加场景之一；本目录以"固件升级"为主线，断电/GC/文件系统/内存不足/第三方卡等才是叠加场景。

固件升级看似是一个简单操作（下载新固件→激活→生效），但在真实运维环境中会遇到很多复杂情况：升级过程中恰好有大量IO在跑、恰好在做垃圾回收、恰好系统在断电重启、机器内存不足、机器上插了别家的盘、需要从很多个"历史版本"升级上来而不只是从上一个版本……本目录就是把这些"恰好"逐一构造出来测试。

## 前置概念：固件升级专属术语

### FW升级的标准API（`SpecStruct.FWDownloadCommit`）

几乎所有脚本都用同一套封装（`Samanea_Lib/SpecStruct.py` 里的 `FWDownloadCommit` 类），对应NVMe规范里的 **Firmware Image Download** 和 **Firmware Commit** 两条admin命令：

| 方法 | 对应操作 | 说明 |
| --- | --- | --- |
| `getFWImageFile()` | 从配置里取出本次要用的固件文件 | 返回 `(newFWImg, newFWVer, baseFWImg, baseFWVer)`：新固件文件/版本号，以及基线（旧）固件文件/版本号 |
| `fwDownload(fwFile=...)` | Firmware Image Download命令 | 把固件镜像下载到盘的某个槠位（Slot），此时**新固件还没生效** |
| `fwActivate(action=, slot=)` | Firmware Commit命令 | 让某个槠位的固件"生效"，`action` 就是NVMe规范里的 **Commit Action**（见下表） |
| `updateFW(fwFile=, commitAction=3, ...)` | Download+Activate的组合封装 | 大多数脚本直接调用这个高层方法，内部会先 `fwDownload` 再 `fwActivate` |
| `checkFWInfo(commitSlot=, commitAction=, fwVersion=)` | 升级后校验 | 检查当前生效槠位/固件版本是否和预期一致，不一致会抛异常 |
| `fwLog()` | 打印当前固件版本和槠位信息到日志 | 排查问题时最先要看的信息 |
| `fwCompatibilityCheck(fwInfo=, testLoop=)` | 兼容性矩阵专用 | 把盘先降级到某个"历史基线版本"，为后续测"从这个历史版本升级上来"做准备 |
| `fwCompatibilityRecovery()` | 恢复到默认固件 | 兼容性矩阵测完一个历史版本后，恢复现场 |

**Commit Action（`action`/`commitAction`参数）取值** —— 这是NVMe规范定义的标准行为，不是Samanea自己发明的：

| 值 | 行为 |
| --- | --- |
| 0 | 只下载镜像到指定槠位，**不激活**（后续需要额外发Commit才会生效） |
| 1 | 下载并替换指定槠位镜像，**下次控制器级复位（reset）时激活** |
| 2 | **不下载**，只是让指定槠位里已有的镜像在下次复位时激活 |
| 3 | 下载并**立即激活**（多数脚本默认用这个，效果最直接，也最考验固件热切换的稳定性） |

脚本名字里出现 `WithDiffAction`/`WithDiffActionAndDiffSlot` 的，就是在专门轮换测试这4种Commit Action和不同槠位（Slot，固件通常有2个槠位可以来回切换，类似A/B分区升级）的组合。

### "FWUpgrade" vs "DiffFWUpgrade"——脚本名的核心区别

这是本目录里**最重要的一个命名规律**，读懂这个就能秒懂一半脚本：

- **`FWUpgrade...`**（不带Diff）：只测"从当前已装好的固件升级到一个新版本"这一条路径，循环次数通常不多（10~100轮），关注点是升级操作本身+某个叠加场景
- **`DiffFWUpgrade...`**（带Diff）：会遍历配置文件里定义的一份**"历史基线固件版本矩阵"**（`self.config.featureValue.baseReleaseFW`，是一个`{版本名: (版本号, 分支, 权重, 是否需要PF升级...)}`的字典），对**每一个**历史版本先降级过去、再升级到最新版本，测的是"不管你现在装的是哪个旧版本，都能正常升级上来"——这是更全面的兼容性矩阵测试，也是`Compatibility`这个目录名字真正的含义所在

```96:108:Samanea_Scripts/SysCompatibility/SYS_CMPT_DiffFWUpgradeDuringIOWithEXT4.py
        for baseFWKey, baseFWValue in self.config.featureValue.baseReleaseFW.items():
            tmpLoop = math.ceil(self.testLoop / len(self.config.featureValue.baseReleaseFW))
            if not (self.baseFWImg or self.newFWImg) and baseFWValue[2]:
                self.baseFWVer, self.baseFWBranch = baseFWValue[0], baseFWValue[1]
                tmpLoop = math.ceil(self.testLoop * baseFWValue[2])
                for devNum in range(devCnt):
                    tmpLoop = self.fwexe.fwCompatibilityCheck(fwInfo=baseFWValue, devNum=devNum, testLoop=tmpLoop)
```

### 其它高频术语

| 术语 | 含义 |
| --- | --- |
| **RSA / OTP / Nor（固件签名校验）** | 部分固件启用了RSA签名校验（`OTPEnRSA`/`GetOTPRSA`），确保只有经过签名的合法固件才能被激活；`OTP`（一次性可编程存储器）和`Nor`（一种存储介质）是存放这个签名校验开关状态的位置。`DiffFWUpgradeWithEnableRSA`专门测"开启RSA签名校验后固件升级是否正常" |
| **AES加密模式** | 盘的硬件加密开关，`FS_DiffFWUpgradeWithAESSwitch`验证固件升级过程中AES开关状态不会被意外改变(升级前后状态必须一致) |
| **IO Drop Time（IO中断/掉0时间）** | 固件"立即激活"的瞬间，控制器需要短暂重启内部逻辑，这段时间主机发的IO可能会短暂延迟甚至排队，这个"IOPS掉到0"持续的时间长度是衡量固件热切换质量的关键指标；`FWUpgradeDuringGC`用`iostat`采样+`checkIOStatDropTime`工具，明确要求这段时间**不能超过3秒** |
| **Telemetry Log / Event Log** | 固件内部记录的事件日志（通过Get Log Page读取的Telemetry区域），本目录用它来判断"GC是否已经触发"（搜索`gc_start`关键字），比`SystemPF`目录里用的`GetGCInfo().trigState`是另一种检测GC状态的手段 |
| **eatmemory + oom_adj** | `DiffFWUpgradeOnLowMemory`用一个叫`eatmemory`的小工具故意吃掉大量内存模拟"内存不足"环境，同时用`echo -16 > /proc/{pid}/oom_adj`把这个吃内存的进程设成"不容易被OOM Killer杀掉"，以维持住低内存状态,验证固件升级在这种资源紧张环境下依然正常 |
| **第三方卡（Third-party Card）** | 服务器上除了ScaleFlux/Myrtle/Quince卡之外插的其它品牌NVMe盘，`FWUpgradeWithThirdPartCard`验证"升级本厂卡的固件，不能影响同一台服务器上其它品牌盘的正常读写"——这是"兼容性"更广义的一层含义：不仅是固件版本间的兼容，也包括和其它硬件共存的兼容性 |
| **`cont`断点续跑** | 涉及断电/重启的脚本（`...WithSystemPF`/`...WithReboot`/`...WithPF`）沿用了 [SystemPF目录](06_SystemPF_学习指南.md) 里讲过的 `cont`字典+`self.powerCycle`分支模式，不再重复讲解，不熟悉的话建议先回顾那篇 |

---

## 子分类

| 分类 | 特征 | 核心测试意图 | 代表脚本 |
| --- | --- | --- | --- |
| 1. 基础FW升级+IO/文件系统 | `FWUpgradeDuringIOWithEXT4/XFS`、`FWUpgradeDuringDirectIO`、`FWUpgradeDuringIOWithDiffAction`、`FWUpgradeWithLongTimeIO`、`FWUpgradeWithMutiplePartitions`、`FS_FWUpgradeWithDiffSectorSize`、`FWUpgradeWithReboot`、`FS_FWUpgradeWithReboot`、`NS_FWUpgradeWithFS` | 单一升级路径下，叠加文件系统/多分区/不同扇区大小/软重启等场景,验证升级本身+数据完整性 | `SYS_CMPT_FWUpgradeDuringIOWithEXT4.py` |
| 2. Diff兼容性矩阵变体 | `DiffFWUpgrade...`系列（`DuringIOWithEXT4/XFS`、`DuringDirectIO`、`WithLongTimeIO`、`MixFormat`、`WithUnalignIO`、`WithTrim`、`WithSectorSize512`、`WithMutiplePartitions`、`WithDiffActionAndDiffSlot`、`WithEvtLogParse`、`FS_DiffFWUpgradeWithLongTimeIO`） | 遍历历史基线固件矩阵,把类别1的每种叠加场景在"从很多历史版本升级上来"这个维度上重新验证一遍 | `SYS_CMPT_DiffFWUpgradeDuringIOWithEXT4.py` |
| 3. FW升级+断电/重启 | `FWUpgradeWithSystemPF`、`FS_FWUpgradeWithSystemPF`、`FS_DiffFWUpgradeUnionImgWithSystemPF/WithPF`、`FS_FWUpgradeWithEXT4SystemPF`、`FS_DiffFWUpgradeWithEXT4SystemPF`、`DiffFWUpgradeDuringIOWithSystemPF` | 固件升级流程中插入断电,验证升级+断电这两个"都会让控制器重启"的动作叠加时不出问题 | `SYS_CMPT_FWUpgradeWithSystemPF.py` |
| 4. FW升级+GC | `FWUpgradeDuringGC`、`DiffFWUpgradeDuringGC`、`FS_DiffFWUpgradeWhileGCTriggeredByFIO` | 等盘进入GC状态再做固件升级,重点量化考核"IO掉0时长"这个热切换质量指标 | `SYS_CMPT_FWUpgradeDuringGC.py` |
| 5. 安全特性联动 | `DiffFWUpgradeWithEnableRSA`、`FS_DiffFWUpgradeWithAESSwitch` | 验证固件升级不会破坏RSA签名校验/AES加密等安全特性的状态 | 见术语表说明,原理简单不单独深潜 |
| 6. 特殊资源/硬件环境 | `FWUpgradeOnLowMemory`、`DiffFWUpgradeOnLowMemory`、`FWUpgradeWithChangCapaCity`、`FWUpgradeWithThirdPartCard`、`FWUpgradeWithBakedCard` | 在内存紧张、容量变更、第三方卡共存、"烤机"（长时间通电老化）卡等特殊环境下验证固件升级 | `SYS_CMPT_FWUpgradeWithThirdPartCard.py` |
| 7. 特殊数据模式 | `FWUpgradeAfterRDDMixWriteAndIdlePadding` | 特定的读写混合+idle填充数据模式下做固件升级 | 归入类别1对比阅读即可 |

**环境依赖提醒：** 部分脚本`<RESOURCE>`标注`Multi-Cards`（多卡才能测第三方卡共存/多卡FW矩阵）；`WithSystemPF`/`WithPF`系列同样需要断电设备（PowerSwitch/继电器/IPMI，参考[SystemPF指南](06_SystemPF_学习指南.md)里的`powerType`说明）；`DiffFWUpgrade`系列由于要遍历整个历史固件矩阵,**实际运行时长往往远超脚本里写的循环轮数**，建议结合`<COMMENT>`里的Duration预估。

---

## 5 个代表脚本精读

### 1. `SYS_CMPT_FWUpgradeDuringIOWithEXT4.py` — 最基础的FW升级流程（建议第一个读）

**一句话：** 在EXT4文件系统上，用fio写一批带md5校验的文件，写完后下载新固件并立即激活，激活成功后再把刚写的文件全部读出来验证md5，循环100轮。这是理解FW升级"标准动作顺序"最好的入门脚本。

**关键步骤：**

```96:145:Samanea_Scripts/SysCompatibility/SYS_CMPT_FWUpgradeDuringIOWithEXT4.py
            newFWImg, newFWVer, baseFWImg, baseFWVer = self.fwexe.getFWImageFile()   # 取本次要用的新/旧固件文件
            # Step1: Create file system with full disk
            self.mkfsFS(fileTpye=self.testingFS[0])
            self.mountDevice(dev=self.dev, mountPoint=self.mountPoint)
            # Step2: Get current fw version,and active slot
            self.fwexe.fwLog()
            # Step3: Fio write files, and record md5 in backgroud (循环写多个文件,凑够50G)
            while True:
                ...
                self.fioexe.runFIO(mode=mode, ..., verify=self.verify, filename="{}/{}".format(self.mountPoint, filename))
                if totalWriteSize >= self.expectedWriteSize:
                    break
            self.systemCmd.sendSystemCmd("sudo sync", showLog=True)     # 确保写入落盘
            # Step4: Download new fw image
            self.fwexe.fwDownload(fwFile=newFWImg)
            startSlot = self.fwexe.afi.active_slot
            # Step5: Active new fw image immediately with slot
            self.fwexe.fwActivate(action=3, slot=startSlot)             # commitAction=3,下载+立即激活
            # Step6: Get new fw version to check fw update successfully
            self.fwexe.checkFWInfo(commitSlot=startSlot, commitAction=3, fwVersion=newFWVer)
            # Step7: Fio read files, verify md5 is correct
            for file in writeFileList:
                self.fioexe.runFIO(mode=mode, ..., verify=self.verify, filename="{}/{}".format(self.mountPoint, file))
```

**调用的命令/API：** `SpecStruct.FWDownloadCommit`的`fwDownload`/`fwActivate`/`checkFWInfo`；`FIO.FIO().runFIO(verify="md5")`。

**Pass/Fail 判定：** ① `checkFWInfo`发现升级后槠位/版本号和预期不一致 → 内部抛异常，说明升级本身失败；② 读文件时fio的md5 verify失败 → 说明升级前写入的数据在升级过程中被破坏，这是**数据完整性**问题，比升级本身失败更严重。

**如果它 fail 了：**
- 先看是`checkFWInfo`那一步报错(升级操作本身失败)还是读文件md5校验失败(数据完整性问题)，两者排查方向完全不同
- 升级操作失败 → 现场执行`nvme fw-log <dev>`确认当前实际生效的槠位和版本，对照脚本里`startSlot`/`newFWVer`的预期值，检查固件文件路径是否正确、固件文件本身是否损坏
- 数据完整性问题 → 记录是"升级前"还是"升级瞬间"写的文件出错（脚本是升级前写完再升级，理论上文件已经落盘，升级不应该影响），检查`dmesg`里升级瞬间（`fwActivate`调用附近的时间点）是否有IO超时/异常
- 磁盘空间问题：脚本每轮写50G文件不主动删除（只有空间使用率超过95%才清理），如果空间不足会影响fio写入，可以现场用`df -h`检查挂载点使用率

---

### 2. `SYS_CMPT_DiffFWUpgradeDuringIOWithEXT4.py` — 历史版本兼容性矩阵（"Diff"系列代表）

**一句话：** 和脚本1流程几乎一样（EXT4+fio写md5+FW升级+读md5校验），但外层多了一层"遍历`baseReleaseFW`历史固件矩阵"的循环——对**每一个**配置里定义的历史基线版本，先把盘降级到那个版本，再走一遍"升级到最新版本+文件系统IO验证"的完整流程。

**关键步骤：**

```96:161:Samanea_Scripts/SysCompatibility/SYS_CMPT_DiffFWUpgradeDuringIOWithEXT4.py
        for baseFWKey, baseFWValue in self.config.featureValue.baseReleaseFW.items():   # 外层:遍历历史版本矩阵
            tmpLoop = math.ceil(self.testLoop / len(self.config.featureValue.baseReleaseFW))
            if not (self.baseFWImg or self.newFWImg) and baseFWValue[2]:
                tmpLoop = math.ceil(self.testLoop * baseFWValue[2])          # 每个历史版本按权重分配循环次数
                for devNum in range(devCnt):
                    tmpLoop = self.fwexe.fwCompatibilityCheck(fwInfo=baseFWValue, devNum=devNum, testLoop=tmpLoop)

            for i in range(tmpLoop):                                          # 内层:针对当前历史版本跑tmpLoop轮
                # Step2: Downgrade FW to base FW image (降级到当前遍历到的历史版本)
                fwexeList[devNum].updateFW(devNum=devNum, fwFile=fwInfoList[devNum][2], commitAction=3, fwVersion=fwInfoList[devNum][3])
                # Step3~4: 建文件系统,fio写md5
                self.fioexe.writeFilesOnMultiMountPoints(...)
                # Step5: Upgrade FW to new FW image (升级到最新版本)
                fwexeList[devNum].updateFW(devNum=devNum, fwFile=fwInfoList[devNum][0], commitAction=3, fwVersion=fwInfoList[devNum][1])
                # Step6: 读md5校验
                self.fioexe.readFilesOnMultiMountPoints(...)
            self.fwexe.fwCompatibilityRecovery()             # 当前历史版本测完,恢复现场,进入下一个历史版本
```

**关键设计点：** 每个历史版本分配的循环次数`tmpLoop`不是平均分的，而是按`baseFWValue[2]`这个"权重"来分配——意味着某些"更值得重点测的历史版本"（比如最近几个正式发布版本）会分配更多轮次，而年代久远、用户已经很少使用的版本可能权重很低甚至跳过。**这是一种基于实际用户分布情况做资源分配的思路**，脚本本身不需要你去理解权重具体怎么定的（那是配置文件`Samanea_Config`里维护的），但读代码时要知道"循环次数不是脚本里那个`testLoop`常量本身，而是被外层矩阵按权重重新分配过的"。

**Pass/Fail 判定：** 与脚本1完全相同（`checkFWInfo`+文件md5校验），只是要针对矩阵里的每一个历史版本都验证一遍。

**如果它 fail 了：**
- 第一步永远是确认**具体是哪个历史版本(`baseFWKey`)升级失败**——日志里"Downgrade FW to base FW image"这行会打出具体的固件文件名，先定位到具体版本号，这对开发定位问题范围至关重要（"所有版本都有问题"和"只有某个特定老版本升级有问题"是完全不同的严重程度）
- 如果只在矩阵靠后的某几个版本上失败,且看起来是环境问题（比如`fwCompatibilityCheck`阶段就出错）→ 可能是该历史版本的固件文件本身在当前测试环境里缺失或路径不对，需要确认`Samanea_Config`里的`baseReleaseFW`配置和实际固件仓库是否匹配
- 因为矩阵测试总耗时会明显长于单路径测试,如果怀疑是环境/资源问题导致的"假失败"(比如某次固件下载因为网络问题超时),可以先看是否只在某一轮偶发,而不是稳定复现

---

### 3. `SYS_CMPT_FWUpgradeDuringGC.py` — FW升级+GC，量化考核IO掉0时长

**一句话：** 先把盘写满触发GC，确认GC真的在跑（靠Telemetry事件日志里的`gc_start`关键字确认，不是靠猜的），然后在GC进行中下载并立即激活新固件，全程用`iostat`采样IO，要求"IO掉到0"的这段时间不能超过3秒——这是本目录里**唯一做了量化性能指标判定**（而不仅仅是"成功/失败"二元判定）的脚本，很值得精读。

**关键步骤：**

```121:150:Samanea_Scripts/SysCompatibility/SYS_CMPT_FWUpgradeDuringGC.py
        self.fioexe.runFIO(mode="write", filename=self.dev, fillSize=self.fillSize, ...)   # 先写满全盘(只做一次)
        for i in range(self.testLoop):
            self.fwexe.updateFW(fwFile=baseFWImg, commitAction=3, fwVersion=baseFWVer)      # 先固定降到基线版本
            # Step3: 后台跑randwrite,持续4小时(14400s),目的是触发GC
            self.fioexe.runFIO(mode="randwrite", ..., runTime=self.fioRunTime, background=True, ...)
            # Step4: 轮询Telemetry事件日志,确认GC真的触发了(不是靠猜时间)
            while time.time() - startTime < self.fioRunTime:
                if 后台fio提前退出:
                    raise SamaneaError.CaseFail("FIO job early exit!")
                resultFlag, logOffsetArea4, eventLogInfo = self.getInfoFromTelemetryLog(..., grepKeyWord=self.gcTriggeredKeyWord)
                if resultFlag:
                    break        # 找到"gc_start"关键字,确认GC已触发
            else:
                raise SamaneaError.CaseFail("GC not triggered! Please check the card status!")
```

```160:184:Samanea_Scripts/SysCompatibility/SYS_CMPT_FWUpgradeDuringGC.py
            # Step5: 开始iostat监控(采样间隔0.05s,足够精细才能测准"掉0"这种短暂事件)
            self.fioexe.startIOStat(devNum=self.devNum, logPath=iostatLog, useSiostat=True, interval=self.sampleInterval)
            # Step6~7: 下载新固件并立即激活(这一刻控制器会短暂"失能")
            self.fwexe.fwDownload(fwFile=newFWImg)
            self.fwexe.fwActivate(action=3, slot=startSlot)
            time.sleep(2)
            self.fioexe.stopIOStat()
            # Step8: 校验固件确实升级成功
            self.fwexe.checkFWInfo(commitSlot=startSlot, commitAction=3, fwVersion=newFWVer)
            # Step9: 分析iostat日志,检查IO掉0的持续时间是否超过3秒
            if not self.fioexe.checkIOStatDropTime(logPath=iostatLog, raiseFlag=False, useSiostat=True, interval=self.sampleInterval):
                self.dropNum = self.dropNum + 1     # 记一次失败,不立即抛异常,累计到最后统一判定
```

```189:194:Samanea_Scripts/SysCompatibility/SYS_CMPT_FWUpgradeDuringGC.py
        if self.dropNum > 0:
            raise SamaneaError.CaseFail(f"IO operation failure time exceeded in {self.dropNum} loops!")   # 有任何一轮超时就整体判Fail
```

**关键设计点：** 这个脚本对"失败"的处理方式很有意思——单次IO掉0超时不会立刻让脚本停下来抛异常，而是先计数(`self.dropNum += 1`)，继续跑完所有100轮，最后统一判定"只要有任意一轮超标就整体Fail"。这样即使中间某一轮出问题，也不会白白浪费掉后面还没跑的轮次，数据更完整。

**Pass/Fail 判定：** ① `GC not triggered`→环境/触发条件问题；② 后台fio提前退出→IO本身异常；③ 升级后`checkFWInfo`不一致→升级操作失败；④ 最关键的：任意一轮`checkIOStatDropTime`超过3秒阈值→整体`CaseFail`。

**如果它 fail 了：**
- 先看是`GC not triggered`还是IO掉0时间超标，前者是"没能命中GC窗口"（环境/条件问题），后者才是真正命中了"GC+固件热切换"这个高风险场景后暴露出的问题
- IO掉0超标 → 这是需要重点关注的性能类问题，把对应`loop`的`iostatLog`文件（脚本会保留失败轮次相关文件，正常轮次会被清理）拿出来看具体是哪个时间点开始掉0、持续了多久，配合`fwActivate`调用的时间点对照
- 如果所有轮次都测不到GC触发 → 现场确认盘的GC触发条件（写入量、写入模式）在当前测试环境下是否真的能达到，可能需要调整`fillSize`/`fioRunTime`或确认盘的OP（Over-Provisioning）配置是否让GC触发阈值变得很高

---

### 4. `SYS_CMPT_FWUpgradeWithSystemPF.py` — FW升级叠加系统断电

**一句话：** 用两阶段验证不同Commit Action：先用`action=0`（只下载不激活）下载新固件，然后触发系统断电（`powerType=2`，即ipmitool DC电源循环）；重启恢复后，再用随机选择的`action=1`或`action=2`（延迟到下次复位才激活）+`action=3`（立即激活）完成整个升级流程，验证断电这个"意外的复位"不会打乱固件升级的状态机。

**关键步骤：**

```103:138:Samanea_Scripts/SysCompatibility/SYS_CMPT_FWUpgradeWithSystemPF.py
            # Step2~3: 下载新固件,但只用action=0(不激活),再断电
            self.fwexe.fwDownload(devNum=devList[devNum], fwFile=newFWImg)
            self.fwexe.fwActivate(devNum=devList[devNum], action=0, slot=newSlot)   # 只下载,不激活
            ...
            cont = {"loop": loop, "newFWImg": newFWImg, "newFWVer": newFWVer, "slot": slot, "newSlot": newSlot, ...}
            self.pcexe.powerCycle(cont=cont)     # 断电,进程即将被杀掉
```

```149:172:Samanea_Scripts/SysCompatibility/SYS_CMPT_FWUpgradeWithSystemPF.py
            # 断电重启恢复后:
            # Step6~8: 重新下载,用action=1或2(延迟激活),再用action=3把它立即激活
            self.fwexe.fwDownload(devNum=devList[devNum], fwFile=newFWImg)
            action = self.random.sample(self.actionList, 1)[0]     # 随机选1或2
            curSlot = newSlot if action == 2 else self.fwexe.randomGetSlot(reverseSlot=slot)
            self.fwexe.fwActivate(devNum=devList[devNum], action=action, slot=curSlot)   # 先标记"下次复位激活"
            self.fwexe.fwActivate(devNum=devList[devNum], action=3, slot=curSlot)        # 再立即激活生效
            # Step9: 校验最终确实升级成功
            self.fwexe.checkFWInfo(devNum=devList[devNum], commitSlot=curSlot, commitAction=3, fwUpdateDone=True, fwVersion=newFWVer)
```

**关键设计点：** 断电前故意只做`action=0`（download-only，最"半途"的状态），是为了验证**如果固件下载了但还没激活时机器就断电重启了，这个"半成品"状态不会导致固件损坏或者控制器异常**——这是升级流程里最脆弱的一个时间窗口，脚本专门针对它设计。另外整个脚本还用到了`<COMMENT>SystemPF by IPMI:Default powerType=2</COMMENT>`——说明这里用的是ipmitool DC电源循环（相当于[SystemPF指南](06_SystemPF_学习指南.md)里讲的"DC"类断电方式）而不是硬断电继电器，属于相对温和一点的复位方式。

**Pass/Fail 判定：** 最终`checkFWInfo`校验升级结果是否符合预期的槠位/版本，任何一步的`fwActivate`/`fwDownload`失败也会直接中断。

**如果它 fail 了：**
- 明确断电发生在流程的哪个阶段（下载后未激活 vs 已经标记延迟激活但还没最终生效），日志中`cont`保存的字段（`newSlot`/`slot`）能帮你还原断电前的固件状态
- 重启后如果发现固件槠位状态和预期不一致（比如`action=0`下载的固件"消失了"）→ 需要用`nvme fw-log`现场核实实际槠位内容，确认断电是否导致了固件下载数据丢失
- 如果是恢复阶段的`action=1/2`+`action=3`组合调用失败 → 分别确认是"标记延迟激活"这步失败还是"立即激活"这步失败，两者对应不同的固件内部状态机分支

---

### 5. `SYS_CMPT_FWUpgradeWithThirdPartCard.py` — 多卡共存兼容性（"兼容性"更广义的一层含义）

**一句话：** 服务器上同时插了ScaleFlux/Myrtle卡和其它品牌的第三方NVMe卡，测试目标是"升级/降级ScaleFlux卡的固件，绝对不能影响到同一台服务器上第三方卡的正常IO"。这个脚本同时也是"Diff兼容性矩阵"写法的典型代表（遍历历史固件版本）。

**关键步骤：**

```95:111:Samanea_Scripts/SysCompatibility/SYS_CMPT_FWUpgradeWithThirdPartCard.py
        # Step1: 通过型号名识别出哪些是自家卡,哪些是第三方卡
        for devNum in range(devCnt):
            cmdline = "nvme list |grep %s | awk '{print $3}'" % devList[devNum]
            self.cardType = self.systemCmd.sendSystemCmd(cmdline, stdout=True).strip()
            if any(key in self.cardType for key in ["CSD-3310", "ScaleFlux", "AF5UP"]):
                sfx_card.append(devNum)
            else:
                third_card.append(devNum)
```

```130:167:Samanea_Scripts/SysCompatibility/SYS_CMPT_FWUpgradeWithThirdPartCard.py
                # Step2: 只对自家卡(sfx_card)做固件降级
                for devnum2 in sfx_card:
                    self.fwexe.updateFW(devNum=devList[devnum2], fwFile=baseFWImg, commitAction=3, ...)
                # Step3: 只对第三方卡(third_card)跑fio压测,后台运行
                for devnum1 in third_card:
                    self.fioexe.runFIO(filename=devList[devnum1], mode="randrw", ..., background=True, output=fioOut)
                    fioOutList.append("{}.sum".format(fioOut))
                # Step4: 对自家卡做固件升级(此时第三方卡的fio还在后台跑)
                for devnum2 in sfx_card:
                    self.fwexe.updateFW(devNum=devList[devnum2], fwFile=newFWImg, commitAction=3, ...)
                # Step5: 检查第三方卡的fio job是否正常跑完,结果是否正确
                while True:
                    fioFlag = self.checkFIOProcess()
                    if fioFlag == 256:      # fio进程已结束
                        self.checkSatus(fioFile=fioOutList)    # 校验第三方卡的IO结果
                        break
                    time.sleep(20)
```

**关键设计点：** 通过`nvme list`输出里的型号名（Model Number，比如`CSD-3310`/`ScaleFlux`/`AF5UP`是自家卡型号）自动区分自家卡和第三方卡，**整个测试过程中只操作自家卡的固件，完全不touch第三方卡**——验证点在于"自家卡固件升降级期间，PCIe总线/驱动层面不会对同一台机器上的其它设备产生干扰"，这是服务器厂商/云厂商特别关心的一类兼容性问题（一张卡出问题不能连累其它卡）。

**Pass/Fail 判定：** 第三方卡上跑的fio任务的结果校验（`checkSatus`，检查有没有IO error/verify失败），以及自家卡固件升降级本身是否成功。

**如果它 fail 了：**
- 先确认失败的是第三方卡的IO任务还是自家卡的固件操作，如果是第三方卡IO异常 → 这是比较严重的问题（本厂卡固件操作影响了别的设备），需要检查`dmesg`里固件升级期间是否有PCIe总线级别的异常（比如AER错误、链路重训练）
- 如果只是自家卡固件升降级本身失败（和第三方卡无关）→ 按普通FW升级失败的思路排查即可
- 这个脚本要求`<COMMENT>`里提到"third-party card can not in the /dev/nvme0n1"，也就是第三方卡不能是系统盘（`nvme0n1`通常是系统启动盘），如果环境搭建时把第三方卡插在了会被识别成系统盘的位置，可能导致脚本行为异常，这是本脚本特有的一个环境搭建注意点

---

## 推荐精读顺序

| 阶段 | 类别 | 建议脚本 | 为什么这么排 |
| --- | --- | --- | --- |
| 1 | 基础FW升级流程 | `SYS_CMPT_FWUpgradeDuringIOWithEXT4.py` | 先吃透`fwDownload`/`fwActivate`/`checkFWInfo`标准三步和Commit Action语义 |
| 2 | Diff兼容性矩阵 | `SYS_CMPT_DiffFWUpgradeDuringIOWithEXT4.py` | 理解`baseReleaseFW`历史版本矩阵这个"Diff"系列的核心设计 |
| 3 | 断电叠加 | `SYS_CMPT_FWUpgradeWithSystemPF.py` | 结合[SystemPF指南](06_SystemPF_学习指南.md)的`cont`机制，理解固件升级流程中"半成品状态"叠加断电的风险点 |
| 4 | GC叠加+量化指标 | `SYS_CMPT_FWUpgradeDuringGC.py` | 学习"IO掉0时长"这种量化性能判定思路，而不只是二元Pass/Fail |
| 5 | 安全特性联动 | `SYS_CMPT_DiffFWUpgradeWithEnableRSA.py`、`SYS_CMPT_FS_DiffFWUpgradeWithAESSwitch.py` | 理解固件升级不应破坏已有安全配置这条隐含要求 |
| 6 | 特殊环境/多卡 | `SYS_CMPT_FWUpgradeWithThirdPartCard.py`、`SYS_CMPT_DiffFWUpgradeOnLowMemory.py` | 拓展到"兼容性"更广义的场景:资源受限环境、多设备共存 |

---

## 小结：这个目录教会你什么

读完 `SysCompatibility` 之后，你应该已经能：
- 看懂固件升级的标准流程和NVMe规范里 Commit Action（0/1/2/3）的具体语义，不再对`fwActivate(action=...)`里的数字感到困惑
- 理解`FWUpgrade`和`DiffFWUpgrade`两类脚本命名背后的本质区别——是否遍历历史固件兼容性矩阵（`baseReleaseFW`），这个规律在`SysDatabase`（`CheckTablesMixFwUpdate`）等其它目录的固件相关脚本里同样适用
- 知道固件升级最脆弱的时间窗口在哪——"下载完但还没激活"的半成品状态、GC进行中的立即激活、断电这些"控制器状态复杂"的时刻，这个排查思路和[SystemPF指南](06_SystemPF_学习指南.md)一脉相承
- 学会区分"二元Pass/Fail判定"和"量化指标判定"（比如`FWUpgradeDuringGC`的IO掉0时长≤3秒），排查时先搞清楚这个脚本用的是哪一种判定方式
- 理解"兼容性"不仅指固件版本间的兼容，也包括与第三方硬件共存、与已有安全配置（RSA/AES）共存、在资源受限环境下的表现——这是一个比字面意思更宽泛的概念
