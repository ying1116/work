# `Samanea_Scripts/SysFIO/` 学习指南

> 本文是"按测试目录精读"系列的第一篇（样例），用于确认格式/深度是否符合预期。确认后会按同样格式补充其他目录。

## 这个目录测的是什么

`SysFIO` 是**系统级 FIO 工作负载测试**：脚本跑在真实 Linux 系统上（走 `/dev/nvmeXnY` 块设备接口，`--driverType=1`），用 [fio](01_术语表.md) 对盘施加各种读写模式（顺序/随机/混合/Trim/不同 Block Size 和 Queue Depth 组合等），验证盘在这些工作负载下：

1. IO 本身不出错（fio 不报 `err`）
2. 数据完整性没问题（crc32/pattern verify 不失败，无 DMC）
3. 叠加一些"意外场景"（断电、FW 升级、Get Log Page 并发）时依然表现正常

一共 **130 个文件**：126 个 `SYS_FIO_*.py` 测试脚本 + 4 个 shell 脚本（`fio_stress_base.sh`、`fio_stress_fixediops_and_filesystem.sh`、`fio_stress_frag_and_stress.sh`、`iotest_ssd.sh`，被压力测试类脚本调用）。

所有脚本都遵循同一个骨架：继承 `TestCase.TestCase`，用 `@TestCase.CatchException` 包裹 `run()`，通过 `FIO.FIO(testCase=self).runFIO(...)` 拼出并执行 `sudo fio ...` 命令。读懂一个之后，剩下的 125 个大部分是"参数排列组合"的差异。

---

## 12 个子分类

| 分类 | 命名特征 | 核心测试意图（一句话） | 代表脚本 |
| --- | --- | --- | --- |
| 1. 基础顺序读写 | `SeqWriteAndRead*`、`WriteAndRead*` | 最基础的顺序读/写 + 数据校验，验证盘的"基本功" | `SYS_FIO_SeqWriteAndRead4K.py` |
| 2. 随机读写扫掠 | `RandWrite*`、`RandRead*`、`RandWriteAndRead*` | 随机读写下的稳定性，覆盖各种 block size/qd 组合 | `SYS_FIO_RandWriteWithVariousBlocksize.py` |
| 3. 混合负载 | `MixedRW*`、`MixRand*`、`RWMixed*`（非 trim） | 同时有读有写（如 70%读/30%写）的真实业务场景模拟 | `SYS_FIO_MixRandWriteAndRead.py` |
| 4. 非对齐 IO | `Unalign*`、`SmallBS*`、`4kTail*` | offset/size 不是 sector size 整数倍时盘是否正常处理 | `SYS_FIO_RWUnalignWithFIO.py` |
| 5. Trim（DSM） | `Trim*`、`RWMixedTrim*`、`ConcurrentTrim*` | Trim 命令和读写并发时，空间回收和数据正确性 | `SYS_FIO_RWMixedTrim.py` |
| 6. 数据完整性校验 | `*WithVerify*`、`PreZeroFF*` | 显式开启 crc32/pattern verify，专门验证数据一致性 | `SYS_FIO_WriteAndSeqReadWithVerify.py` |
| 7. 参数扫掠（BS/QD/线程数） | `VariousBlocksize`、`VariousQueueDepth`、`iodepthLoop*` | 系统化覆盖不同 block size/queue depth/并发数组合 | `SYS_FIO_iodepthLoopAndBigNumjobs.py` |
| 8. 压缩率相关 | `Compress*`、`AdaptCompRatio*` | ScaleFlux 在线压缩特性下，不同压缩率数据的处理 | `SYS_FIO_CompressRatioMappingConsistency.py` |
| 9. 长稳/压力测试 | `Stress*`、`48H`、`LongTime*` | 长时间（几十小时）运行下的稳定性 | `SYS_FIO_StressBaseTest.py` |
| 10. FW升级交叉场景 | `FWUpdate*` | IO 运行中做固件升级，验证不冲突 | `SYS_FIO_FWUpdateWithRWTrimOverlap.py` |
| 11. 分区/多卡 | `*Partitions*`、`MutliCard*` | 分区场景、多张卡同时测试 | `SYS_FIO_SeqAndRandWriteAndMixRWwith4Partitions.py` |
| 12. NVMe命令并发/断电交叉 | `NvmeCli*`、`GetLog*`、`Quarch*`、`GCWith*` | IO 运行时并发发 admin 命令/断电/触发GC，验证互不干扰 | `SYS_FIO_QuarchOffWithRecoveryAndIO.py`、`SYS_FIO_SeqReadMixGetLog.py` |

---

## 6 个代表脚本精读

### 1. `SYS_FIO_SeqWriteAndRead4K.py` — 最基础的顺序读写 + CRC 校验

**一句话：** 全盘 4K 顺序写一遍再读一遍，用 crc32 校验数据完整性。这是整个目录里最简单的脚本，建议**第一个读**。

**关键步骤：**

```80:100:Samanea_Scripts/SysFIO/SYS_FIO_SeqWriteAndRead4K.py
    def run(self):
        self.dev = self.getDevInfo()
        idfyNs = SpecStruct.IdfyNS(testCase=self, devNum=self.dev)
        self.logger.info("ncap is %s" % idfyNs.ncap)
        self.logger.info("flbas is %s" % idfyNs.flbas)
        LogicSectorCount = idfyNs.nsze
        flbas = int(str(idfyNs.flbas), 16)
        sectorSize = 4096 if flbas == 1 or (self.aliOnly and not self.changeCapSupport) else 512
        totalSize = int(LogicSectorCount * sectorSize / 1024 / 1024 / 1024 / 1024)  # Unit T
        fioexe = FIO.FIO(testCase=self)
        qd = random.choice(self.qdList)
        for mode in self.modeList:
            for i in range(4):
                offset=str(i*25)+"%"
                if totalSize < 8:
                    self.filesize = "25%"
                else:
                    self.filesize = "1024G"
                self.logger.info(f"Run Fio job with mode:{mode} bs:{self.bs} qd:{qd} numberjobs:{self.numjobs} jobname: test{i} offset:{offset} verify:{self.verify}")
                fioexe.runFIO(mode=mode, numjobs=self.numjobs, blockSize=self.bs, iodepth=qd,  verify=self.verify,
                              verify_interval=self.verify_interval, random_generator=self.random_generator,testName="test%s"%i,offset=offset,fillSize=self.filesize,showLog=True)
```

1. 用 `SpecStruct.IdfyNS` 读 Identify Namespace 信息，算出盘的总容量（`ncap`/`flbas`/`nsze` 这些字段名直接对应 NVMe 协议字段，见术语表）
2. 按容量决定每个 job 写多大（小盘写 25%，大盘固定写 1024G，避免总耗时太长）
3. 对 `write`、`read` 两种 mode，各起 4 个 job，分别负责盘的 0%/25%/50%/75% 起始区域，`verify=crc32` 开启校验

**调用的命令/API：**
- `SpecStruct.IdfyNS` — Identify Namespace，读容量和 sector size
- `FIO.FIO.runFIO(...)` — 拼出并执行 `sudo fio --name=test0 --rw=write --bs=4K --iodepth=128 --verify=crc32 ...`

**Pass/Fail 判定：** 脚本本身没有显式 `raise`，失败来自 `FIO.runFIO` 内部——fio 命令返回非零，或 crc32 校验失败时，框架会抛异常（`CompareError`/`DataMisCompare` 类）。

**产物：** 主日志 `/samanlog/SYS_FIO_SeqWriteAndRead4K_*.log`；fio 的 verify 结果在 stdout，进主日志。

**如果它 fail 了：**
- 先看主日志里有没有 `verify failed` / `crc32 mismatch` 字样 → 是数据不一致（DMC），按 [Debug手册 4.2](02_Debug排查手册.md#42-数据不一致dmc--verify-fail) 排查
- 没有 verify 报错但 fio 整体报错 → 看 fio 输出的 `err=` 字段，多半是 IO 层问题（超时/设备异常），按 [Debug手册 4.1](02_Debug排查手册.md#41-fio-相关失败io-跑挂verify-失败) 排查
- 注意这个脚本单次运行可能要 16.5~37 小时（脚本头部注释写了 `Duration: 4T:16.5h 8T:37h`），调试时记得加 `--testLevel PreCI` 或直接看已有日志，不要重新跑一遍等一天

---

### 2. `SYS_FIO_MixRandWriteAndRead.py` — 混合随机读写

**一句话：** 先用 128K 顺序写把盘写满做预处理（precondition），再跑 32K、70%读/30%写的随机混合负载。

**关键步骤：**

```73:81:Samanea_Scripts/SysFIO/SYS_FIO_MixRandWriteAndRead.py
    def run(self):
        fioexe = FIO.FIO(testCase=self)
        self.logger.info("Precondition 128k write")
        qd = self.random.sample(self.qdList, 1)[0]
        fioexe.runFIO(mode="write", numjobs=self.numjobs, blockSize="128K", iodepth=32, fillSize=self.filesize)
        for mode in self.modeList:
            self.logger.info("{} {}".format(self.bs, mode))
            fioexe.runFIO(mode=mode, numjobs=self.numjobs, blockSize=self.bs, iodepth=qd, fillSize=self.filesize, rwmixread=self.rwmixread)
```

1. Precondition：128K 顺序写满盘（`fillSize=100%`），这是很多 fio 测试的常见前置步骤，目的是让盘进入"有真实数据、有磨损状态"的稳定状态，而不是空盘状态
2. 正式测试：`mode="randrw"`，`rwmixread=70` 表示 70% 是读、30% 是写

**为什么值得单独读这个脚本：** 它引入了 `--infoCheck=1`（脚本第 59-60 行自动追加），这是很多 `SysFIO` 脚本的标准写法——运行前后自动做 dmesg/SMART/`sfx-status` 的对比检查。

```55:61:Samanea_Scripts/SysFIO/SYS_FIO_MixRandWriteAndRead.py
argvs = " ".join(sys.argv[1:])
if "driverType" not in argvs:
    sys.argv.append('--driverType=1')
if "infoCheck" not in argvs:
    sys.argv.append('--infoCheck=1')
```

**Pass/Fail 判定：** 同脚本1（fio 层失败）+ `infoCheck` 触发的前后状态比对失败。

**如果它 fail 了：**
- 先区分是 fio 本身失败还是 `infoCheck` 报错（日志里 `infoCheck` 相关的报错通常会明确写出"哪个字段变了"）
- `infoCheck` 报错 → 对照 `SmartLog/`、`SFXStatusLog/` 前后快照，参考 [Debug手册 4.4](02_Debug排查手册.md#44-infocheck-报错前后状态对比不一致)
- Precondition 阶段就失败 → 说明连基础顺序写都跑不通，优先级比正式测试阶段的失败更高，建议先按脚本1的方法排查

---

### 3. `SYS_FIO_StressBaseTest.py` — 通过 shell 脚本跑压力测试

**一句话：** Python 脚本只是个"外壳"，真正的压力测试逻辑在 `fio_stress_base.sh` 里，Python 负责检查前置条件、调用 shell、检查返回码。

**关键步骤：**

```77:110:Samanea_Scripts/SysFIO/SYS_FIO_StressBaseTest.py
    def run(self):
        self.logger.info("*" * 100)
        if os.path.exists(self.shellScriptNamePath) and os.path.exists(self.iotestScriptNamePath):
            self.logger.info("Find the script {}".format(self.shellScriptNamePath))
            self.systemCmd.sendSystemCmd("sudo chmod 777 {}".format(self.shellScriptNamePath))
            self.logger.info("Find the script {}".format(self.iotestScriptNamePath))
            self.systemCmd.sendSystemCmd("sudo chmod 777 {}".format(self.iotestScriptNamePath))
        else:
            self.logger.error("Not find the script {} or {}".format(self.shellScriptNamePath,
                                                                    self.iotestScriptNamePath))
            raise SamaneaError.CaseFail("Case Fail!")

        self.logger.info("Create log path: {}".format(self.testLogPath))
        self.systemCmd.sendSystemCmd("sudo mkdir -p {}".format(self.testLogPath))
        if not os.path.exists(self.testLogPath):
            raise SamaneaError.CaseFail("Case Fail! No log folder created!")
        time.sleep(1)

        self.logger.info("*" * 100)
        originalPath = os.getcwd()
        self.logger.info("Change work path to [ {} ]".format(self.workPath))
        os.chdir(self.workPath)
        cmdLine = "sudo sh {} -t {} -d all".format(self.shellScriptNamePath, self.testLogPath)
        self.logger.info("Start run script:\t{}".format(self.shellScriptNamePath))
        if os.system(cmdLine):
            self.logger.error("Test failed! CMD: {}\nPlease find log in current path or [{}]".format(cmdLine,
                                                                                                     self.testLogPath))
            raise SamaneaError.CaseFail("Case Fail!")
```

1. 检查 `fio_stress_base.sh` 和 `iotest_ssd.sh` 是否存在，赋执行权限
2. 建日志目录 `{defaultLogPath}/SYS_FIO_StressBaseTest_{时间戳}/`
3. 执行 `sudo sh fio_stress_base.sh -t {logPath} -d all`，`-d all` 表示对所有盘跑
4. 检查 shell 脚本返回码，非 0 就 `raise SamaneaError.CaseFail`

**这个脚本的价值：** 让你看到 Samanea 框架里 **Python 和 shell 混用** 是很常见的模式——遇到这类脚本，真正的测试逻辑要去读对应的 `.sh` 文件，Python 层只是"调度+判断成败"。

**Pass/Fail 判定：** 三处 `SamaneaError.CaseFail`：脚本缺失 / 日志目录建失败 / shell 脚本返回非零。

**如果它 fail 了：**
- 先确认是哪个 `CaseFail`（脚本缺失/日志目录/shell返回非零），日志里报错信息已经写得很直接
- shell 返回非零 → 真正的错误信息在 shell 自己的日志里（`{testLogPath}` 目录下），要打开 `fio_stress_base.sh` 生成的日志找 `ERROR` 关键字，Python 层的日志看不到细节
- 常见现场问题：`Cannot find any nvme devices`（设备没被内核识别到，或系统盘占用了唯一的 nvme 接口）

---

### 4. `SYS_FIO_QuarchOffWithRecoveryAndIO.py` — IO 运行中断电恢复

**一句话：** IO 跑着的时候用 Quarch（可编程断电设备）连续两次断电+上电，验证盘断电后能正常恢复并继续工作。这是本目录里唯一直接结合断电（PF）场景的脚本。

**关键步骤（循环 100 次，权重缩放）：**

```100:167:Samanea_Scripts/SysFIO/SYS_FIO_QuarchOffWithRecoveryAndIO.py
    def run(self):
        ...
        while testLoop <= self.loopCnt+1:
            testLoop += 1
            ...
            # Step 1: 起后台FIO线程（每盘8个线程，随机mode/bs/qd/offset），跑300秒
            self.stepStart()
            ...
            for filename in self.devList:
                for i in range(8):
                    threadList.append(TestBase.SamaneaThread(target=self.runFioPattern, ...))
            ...
            self.stepEnd()

            # Step 2: 随机等60~180秒后，Quarch断电→检查FIO确实失败→上电→再来一次断电上电
            self.stepStart()
            sleepTime = random.randint(60,180)
            time.sleep(sleepTime)
            self.pcexe.quarchpy(0)          # 断电
            time.sleep(5)
            try:
                self.checkSatus(fioFile=self.outputList)   # 期望这里检查出FIO失败
            except Exception as e:
                flag=False
            if flag:
                raise SamaneaError.CaseFail("Quarch power off fail")   # 如果FIO"没有"失败，说明断电没生效，反而是异常
            self.pcexe.quarchpy(1)          # 上电
            ...
            self.pcexe.quarchpy(0)          # 第二次断电
            time.sleep(5)
            self.pcexe.quarchpy(1)          # 第二次上电
            self.stepEnd()

            # Step 3: 确认盘恢复就绪
            self.stepStart()
            for devNum in range(len(self.devList)):
                devInfo = self.getDevInfo(devNum=devNum)
                self.checkBlkDeviceReady(dev=devInfo.split("/")[-1],timeout=20)
                self.enableTCGGlobalRange(devNum=devNum)
            self.stepEnd()
```

这个脚本有个反直觉但很重要的逆向判定逻辑：**断电后如果 FIO 竟然没有失败，反而是异常**（`raise SamaneaError.CaseFail("Quarch power off fail")`）——因为断电本该打断正在运行的 IO，如果 FIO 还在正常跑，说明 Quarch 断电压根没生效，测试没有真正覆盖到"断电"这个场景。

**调用的命令/API：**
- `PowerCycle.PowerCycle.quarchpy(0/1)` — 通过串口控制 Quarch 断电盒断电(0)/上电(1)
- `checkBlkDeviceReady()` — 轮询等待 `/dev/nvmeXnY` 重新出现
- `enableTCGGlobalRange()` — 断电恢复后重新启用 TCG 加密的全局 Range（如果盘开了加密，断电后可能需要重新解锁）

**Pass/Fail 判定：**
- 断电后 FIO 仍成功 → `CaseFail("Quarch power off fail")`（断电没生效）
- 断电恢复后 20 秒内设备未就绪 → `checkBlkDeviceReady` 超时失败
- FIO 校验出 DMC → 说明断电保护（PLP）没能保住数据完整性，是严重问题

**如果它 fail 了：**
- `Quarch power off fail` → 先怀疑硬件层：Quarch 是否真的接上电了、串口（`/dev/ttyUSB0`）通信是否正常，这类失败**多半和测试台架本身有关**，不是产品问题
- 设备恢复超时 → `dmesg -T` 查 nvme reset/timeout 相关信息，配合 [Debug手册 4.3](02_Debug排查手册.md#43-断电pf恢复失败) 排查
- 恢复后 FIO 出现 DMC → 这是最需要重视的场景，说明电容保护可能没生效，需要保留现场（`EventFile`）详细分析
- 这个脚本需要 Quarch 硬件资源（脚本头部 `<RESOURCE>Quarch;Server-Others</RESOURCE>`），如果你的测试台架没有 Quarch，这类 case 天然跑不了，遇到"设备找不到"先确认是不是台架资源不匹配

---

### 5. `SYS_FIO_RWMixedTrim.py` — 读写与 Trim 并发（96小时长稳）

**一句话：** 随机读写和 Trim 命令同时跑 96 小时，中途通过 `sfx-status` 监控物理空间使用率，用满了就手动 `blkdiscard` 释放空间，验证 Trim+RW 并发下数据和空间管理都正常。

**关键步骤：**

```133:195:Samanea_Scripts/SysFIO/SYS_FIO_RWMixedTrim.py
    def run(self):
        ...
        # 已知内核bug(MYR-8361)会导致误判，遇到这个内核版本直接跳过
        kernelVer=self.systemCmd.sendSystemCmd("uname -r", ...).strip()
        if kernelVer in self.skipList:
            raise SamaneaError.CaseFail("skip this kernel test for MYR-8361 issue,change another kernel or machine")

        # Step 1: sector size是4k就用buffered IO，否则用direct IO
        for dev in self.devList:
            cardBS = self.systemCmd.sendSystemCmd(f"sudo blockdev --getss {dev}", ...).strip()
            sectorSizeCheckList.append(0 if cardBS == "4096" else 1)

        while True:
            if time.time() - startTime > self.runtime:   # 96h * weight
                break
            # Step 2: 5轮普通读写线程 + Trim线程并发跑
            ...
            self.waitAllThreadDone(threadList)
            self.waitAllThreadDone(threadListWithTrim)
            self.checkSatus(fioFile=self.outputList)

            # Step 3: 物理空间使用率>=50%就手动trim腾空间
            for devInfo in self.devList:
                cmdline = "sudo sfx-status %s |grep 'Physical Used Ratio' |awk '{print $4}'" % devInfo
                physicalUsedRatio = os.popen(cmdline).read().strip("\n").replace("%","")
                if int(physicalUsedRatio) >= 50:
                    self.systemCmd.sendSystemCmd(f"sudo blkdiscard {devInfo}", showLog=True)
```

值得注意的两个细节：
1. 脚本一开头就检查内核版本，命中已知问题内核直接 `CaseFail` 跳过——这是"已知环境问题的规避逻辑"，如果你看到这类判断，说明这不是产品 bug，而是特定内核版本的已知限制
2. `sfx-status` 的输出直接被 shell 命令 `grep`+`awk` 解析文本取值，这也是现场手工排查时最常用的方式——你完全可以照抄这行命令在现场手动执行

**Pass/Fail 判定：** 已知内核版本直接跳过失败；FIO 层失败（`checkSatus`）；96 小时正常跑完则 Pass。

**如果它 fail 了：**
- 先看是不是命中了 `skipList` 里的内核版本，这种情况应该换机器/换内核而不是深挖
- Trim 相关的失败要重点关注 Physical Used Ratio 的变化趋势——如果 Trim 没生效，使用率会一直涨上不封顶，最终导致后续写入失败
- Trim+RW 并发下的 DMC，需要确认 FIO 的 mode/offset 参数和 `direct` IO 设置，这类并发场景的问题往往和时序有关，不一定每次都能复现

---

### 6. `SYS_FIO_SeqReadMixGetLog.py` — 顺序读 + 并发 Get Log Page

**一句话：** 后台跑 2 小时顺序读，同时随机发 Get Log Page 命令（读延迟统计/持久事件日志），验证管理类命令和数据类 IO 并发时互不干扰。

**关键步骤：**

```111:137:Samanea_Scripts/SysFIO/SYS_FIO_SeqReadMixGetLog.py
    def run(self):
        while testLoop < self.loopCnt:
            for mode in self.modeList:
                # Step1: 所有卡后台跑128k/1job/32qd顺序读，跑2小时
                self.fioexe.runBgFIOByMultipleThreads(kwargsList=kwargsListTest)
                time.sleep(3)
                if not all(threadIns.is_alive() for threadIns in self.fioexe.bgFioThreadList):
                    raise SamaneaError.CaseFail("Step {} failed!".format(self.insideStepId).center(100, "-"))
                time.sleep(self.onlyFioTime)
                # Step2: 等1分钟后开始随机get log
                self.GetEvtAndLatLog(testTime=self.fioTestRunTime - self.onlyFioTime)
                self.fioexe.waitBgFioFinish(timeout=120)
```

```77:105:Samanea_Scripts/SysFIO/SYS_FIO_SeqReadMixGetLog.py
    def GetEvtAndLatLog(self, testTime):
        while (time.time() - startTime) < testTime:
            logIdList = {
                            0xc1: [4876,  "Read Latency Statistic"],
                            Ali_WriteLatencyStatisticId: [loglenWriteLatency, "Write Latency Statistic"],
                            0x0d: [512,   "Persistent Event Log"],
                        }
            logId = random.choice(list(logIdList.keys()))
            if logId == 0xd:
                self.initEventLog.persistentEventLog(devNum=devNum, action=2, logOffset=0)
                self.initEventLog.persistentEventLog(devNum=devNum, action=1, logOffset=0)
            else:
                getLogInst = SpecStruct.GetLog(testCase=self, devNum=devNum)
                nvmeVer = os.popen("sudo nvme --version").read()
                # nvme-cli v2和v1对logLen的对齐要求不同，这里做了兼容处理
                ...
                getLogInst.getLog(logId=logId, nsid=0, logLen=logLen, showLog=False)
```

这个脚本让你直观看到 [`GetLogPage`](02_Debug排查手册.md) 相关能力在实际用例里怎么被调用：随机选一个 Log ID（`0xc1` 读延迟统计、`0xc2/0xc3` 写延迟统计、`0x0d` 持久事件日志），发 Get Log Page 命令。同时也展示了一个常见的兼容性处理模式——**nvme-cli 版本不同，日志长度对齐要求不同**，代码里专门做了判断。

**Pass/Fail 判定：** 后台 FIO 线程如果提前挂掉（`is_alive()` 为 False）→ `CaseFail`；Get Log Page 命令本身失败的判定逻辑在 `SpecStruct.GetLog`/`initEventLog` 内部。

**如果它 fail 了：**
- 后台 FIO 线程死亡 → 说明顺序读本身跑不下去了，先按脚本1的方法排查 IO 层问题
- Get Log Page 失败 → 优先检查 nvme-cli 版本兼容性（日志里能看到 `nvme --version` 的输出和据此算出的 `logLen`）
- 这类"数据IO + 管理命令并发"的场景，如果只有并发时才失败、单独跑各自都正常，说明问题可能和命令队列的并发处理有关，值得重点记录复现条件

---

## 推荐精读顺序

按下面的顺序读，从最简单的顺序读写开始，逐步过渡到需要更多背景知识的交叉场景：

| 阶段 | 类别 | 建议脚本 | 为什么这么排 |
| --- | --- | --- | --- |
| 1 | 基础顺序读写 | `SeqWriteAndRead4K/512/128K` | 最短路径理解 fio 基本调用方式和 verify 机制 |
| 2 | 随机+混合负载 | `RandWriteAndRead4K256QD`、`MixRandWriteAndRead`、`MixWrite50AndRead50bssplit` | 覆盖 write/read/randrw 三种核心模式 |
| 3 | 参数扫掠 | `RandWriteWithVariousBlocksize`、`RandWriteWithVariousQueueDepth`、`iodepthLoopAndBigNumjobs` | 理解框架里"参数化跑一批组合"的常见写法 |
| 4 | 数据完整性校验 | `WriteAndSeqReadWithVerify`、`SmallSizeWithVerify`、`SeqWriteReadWithVerifyPattern` | 深入 crc32/pattern verify 的几种写法 |
| 5 | 非对齐 IO | `RWUnalignWithFIO`、`RandUnalignBlocksize`、`4kTailOverlapWriteWithTrim` | 理解 512/4096 sector size 混用、offset 非对齐的边界场景 |
| 6 | Trim | `RWMixedTrim`、`TrimWithDifferentQueueDepthAndBlockSize`、`ConcurrentTrimEraseLongTime` | Trim 并发与空间管理，需要先补 [术语表](01_术语表.md) 里的 GC/OP 概念 |
| 7 | 压缩率 | `CompressRatioMappingConsistency`、`WriteDiffCompressRatioWithSameMapUnit` | ScaleFlux 在线压缩特性专属场景 |
| 8 | 分区/多卡 | `SeqAndRandWriteAndMixRWwith4Partitions`、`MutliCardIOIdleFormat` | 涉及多设备/分区管理，需要理解现场硬件拓扑 |
| 9 | NVMe命令并发 | `NvmeCliWithFIOBackground`、`SeqReadMixGetLog` | 需要先熟悉 Get Log Page / admin 命令基础 |
| 10 | 长稳压力 | `StressBaseTest`（及其调用的 shell 脚本）、`StressFullTest`、`RandWriteAndRandRead48H` | 需要理解 Python+shell 混用模式 |
| 11 | 高级交叉场景 | `FWUpdateWithRWTrimOverlap`、`GCWithDiffCoreSwitch`、`QuarchOffWithRecoveryAndIO`、`FormatSes2WithVerify` | 需要先理解 FW升级/GC/PLP断电保护等背景知识，建议放到读完 [SystemPF学习指南](00_学习路线图.md) 后再看 |
| 12 | Bug复现类 | `ReproQUC8356`、`RandWithBsrangeAndBsisseqrandDecompressorHang10399`、`*_MYR*`、`*_verify7383` | 名字里带工单号的都是历史bug的回归验证，需要结合上下文，最后读 |

---

## 小结：这个目录教会你什么

读完 `SysFIO` 之后，你应该已经能：
- 看懂 fio 的核心参数（`rw`/`bs`/`iodepth`/`numjobs`/`verify`/`offset`/`fillSize`）以及它们在测试脚本里怎么被拼装
- 理解 crc32/pattern verify 是怎么发现数据不一致的
- 知道 `--infoCheck`、`sfx-status`、`SmartLog` 这些"状态检查"手段在实际用例里是怎么被使用的
- 见过 Python 调用 shell 脚本、Python 调用 Python 子脚本、多线程后台跑 fio 等几种常见框架写法
- 对"断电+IO 并发"、"Trim+RW 并发"、"管理命令+IO 并发"这几类交叉场景建立初步认识，为后续读 `SystemPF`、`Trim`、`SysNvmeCli` 等目录打基础
