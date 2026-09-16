# `Samanea_Scripts/SysInterruptCoalescing/` 与 `SysQuarchComplianceSuite/` 学习指南

> 这两个目录都是"小而专"的专项目录（各3~4个脚本），主题完全不相关，但都属于"平时不常见、一旦遇到就得靠这份指南快速上手"的冷门领域，所以合并成一篇，分两大部分分别介绍。

## 这个目录测的是什么

**`SysInterruptCoalescing`（IC，中断聚合）** 验证的是NVMe协议里的 **Interrupt Coalescing（Set/Get Features Feature ID `0x08`）** 特性：控制器不是每完成一个IO就发一次中断，而是"攒"到一定数量或等待一定时间后再合并发一次中断，用来降低高IOPS场景下的CPU中断开销。这个特性的行为完全由IO的读写模式/队列深度/blocksize决定（比如纯读、大块顺序等模式很容易不触发聚合），所以本目录的核心思路是：**让fio在多种IO pattern之间反复切换，逼着控制器在"聚合"和"不聚合"两种状态之间来回跳变**，验证这个跳变过程本身不会导致IO异常、丢中断或者盘状态异常，长稳定性版本甚至要跑7.5天。

**`SysQuarchComplianceSuite`（QCS，Quarch热插拔合规套件）** 测的是完全不同的东西：借助 **Quarch** 这家公司专门为PCIe/U.2/U.3热插拔测试设计的硬件设备（俗称breaker module，能精确控制每一根插针的物理接触时序，精度可以到微秒级），跑一套业界通行的热插拔电气时序合规测试。和`SysReset`目录里"软件发指令触发的PCIe Link Down"不同，这里是**真实的物理插拔动作**，而且是在插针接触的"瞬间"这个尺度上做各种极限和边界场景（插拔速度、单针接触抖动、单针提前/滞后接触），验证盘在这些真实世界会发生的"不完美插拔"场景下依然能正确完成PCIe枚举、不丢卡、不产生硬件告警。

两个目录都不涉及大规模脚本群，但涉及的协议/硬件知识都比较专，读懂之后能补上"中断机制"和"热插拔物理层"这两块容易被忽略的知识空白。

## 前置概念：专属术语

| 术语 | 说明 |
| --- | --- |
| **Interrupt Coalescing（中断聚合）** | NVMe Set/Get Features的Feature ID `0x08`，只作用于IO Queue（不影响Admin Queue），复位默认值是0（即关闭聚合，来一个完成就中断一次）。开启后控制器会把多个IO完成"攒"在一起再统一发一次中断，减少高IOPS场景下的CPU中断风暴 |
| **Aggregation Time（聚合时间）** | Feature `0x08`里的一个参数，位于`CDW11`的Bit[15:8]，单位是100微秒，代表"最多攒多久必须发一次中断"（即便还没攒够阈值个数） |
| **Aggregation Threshold（聚合阈值）** | Feature `0x08`里的另一个参数，位于`CDW11`的Bit[7:0]，是一个**0's based**值（即寄存器里写N代表实际阈值是N+1），代表"攒够多少个完成才发一次中断" |
| **`CDW11`编码** | 从`Samanea_Lib/FeatureIDs.py`的`setInterruptCoalescing()`看，实际下发的`cdw11 = aggregationTime << 8 \| (aggregationThrd - 1)`，两个参数被打包进同一个32位dword里一次性下发 |
| **Interrupt Vector Configuration** | Feature ID `0x09`，是`0x08`的"近亲"特性：可以针对某个具体的Interrupt Vector单独禁用聚合（`CoalescingDisable`位），本目录脚本没有直接测它，但读`FeatureIDs.py`时容易和`0x08`搞混，需要区分 |
| **`intr_coal`事件日志关键字** | 定义在`Samanea_Config/Config.py`的`sfxKeyWords`里，例如`quinceLite`产品对应`"Intr_Coal.*set 0x0404"`等几条正则，是控制器内部固件在中断聚合模式发生切换时打的日志戳，本目录脚本靠grep这些关键字确认"中断聚合模式确实被triggered了"，而不是只看IO跑没跑起来 |
| **`sfxnvmeEvtLogDump()` / `getKeyWord()`** | `initEventLog.sfxnvmeEvtLogDump()`用来把控制器的event log导出成本地文件；`self.getKeyWord(keyWord='intr_coal')`按当前产品（quince/quinceLite）取出对应的日志关键字列表——这个"按产品取不同关键字"的设计模式在其它涉及事件日志检查的目录（如`gc_start`/`wl_start`）里也反复出现，值得记住 |
| **QCS（Quarch Compliance Suite）** | Quarch官方提供的合规测试套件，采用**客户端/服务端**架构：被测服务器上跑`python3 -m quarchpy.run qcs`当服务端（监听TCP端口`9742`），真正驱动Quarch硬件、下发插拔时序、判定合规与否的图形化客户端在另一台机器上运行——本目录里的Python脚本**只负责起服务端、等人在客户端操作完、然后手动把P/F结果敲回终端**，测试的核心逻辑并不在这几个`.py`文件里 |
| **Quarch breaker module / Quarch卡** | Quarch的硬件热插拔测试模块，能对连接器上的每一根信号针独立控制其接触/断开的时序，精度到微秒级，是物理层完全区别于`SysReset`那种"软件发命令触发链路复位"的测试手段 |
| **Pin Bounce（引脚抖动）** | 从`SYS_QCS1002`的DESCRIPTION看，模拟真实插拔时"插针没有一次性接触到位，而是接触-断开反复刮擦几次才稳定"的物理现象，代码注释里给出的默认参数是抖动10ms、抖动周期500us、50%duty |
| **Signal Timing Sweep（信号时序扫描）** | 从`SYS_QCS1003`的DESCRIPTION看，专门测"某一根信号针比其它针提前或滞后一段时间才接触"这种连接器机械公差导致的边界场景，扫描的delay档位从10ms一直到1000ms |
| **UNH-IOL Hotplug Test** | 几个QCS脚本的DESCRIPTION里都提到"This test expands on the UNH-IOL Hotplug Test"——UNH-IOL指的是UNH-IOL（University of New Hampshire InterOperability Laboratory）这家第三方互操作测试实验室，具体扩展了哪些条款代码里没有给出更细的规范编号，只能确认这套用例是以业界通行的热插拔互操作基准测试为参照设计的 |
| **`RESOURCE: Manual; Server-Others; Quarch`** | 脚本头部声明的资源标记，`Manual`意味着这类脚本**不是全自动**的——运行到中途需要人守在Quarch客户端旁边完成物理操作，再回终端手动输入`P/PASS`或`F/FAIL`，这和本项目里绝大多数全自动脚本的执行模型不一样，读代码时不要被`input()`吓到 |
| **PCIe Hotplug / Link Down（回顾）** | 如果你还没读过[12_SysReset_学习指南.md](12_SysReset_学习指南.md)，建议先回顾一下里面"`resetByLinkDown`——依据PCIe规范让链路瞬间掉线再重新链接"这部分：`SysReset`测的是**软件命令触发**的链路层抖动，而`SysQuarchComplianceSuite`测的是**真实物理插拔**导致的链路重新枚举，两者都会让设备经历"掉线→重新链接"，但触发手段和信号完整性层面的严酷程度完全不同，对照着读能帮你分清"软件模拟"和"硬件真实"这两类热插拔测试的边界 |

## 子分类

| 目录 | 脚本 | 一句话定位 |
| --- | --- | --- |
| `SysInterruptCoalescing` | `SYS_IC_SwitchInDifferentInterruptCoalescingMode.py` | 长稳定性（7.5天）：随机在4种IO pattern间切换触发IC模式跳变 |
| `SysInterruptCoalescing` | `SYS_IC_DifferentInterruptCoalescing.py` | 结构化版本：背景跑固定pattern，前台每分钟插入随机pattern扰动IC状态 |
| `SysInterruptCoalescing` | `SYS_IC_DifferentIcModeWithRebootAndSystemPF.py` | IC模式切换 + reboot/断电叠加，验证复位后IC状态不影响IO |
| `SysQuarchComplianceSuite` | `SYS_QCS1001_FullRangeHotplug.py` | 全范围插拔速度扫描（Standard/Fast/极限0ms等多档速度） |
| `SysQuarchComplianceSuite` | `SYS_QCS1002_PinBounceDuringHotplug.py` | 模拟插拔瞬间的引脚接触抖动（Pin Bounce） |
| `SysQuarchComplianceSuite` | `SYS_QCS1003_SignalTimingSweepDuringHotplug.py` | 单根信号针提前/滞后接触的时序扫描 |
| `SysQuarchComplianceSuite` | `SYS_QCS1004_UNH_IOLHotplugCompliance.py` | 参照UNH-IOL热插拔互操作基准的合规测试 |

## 5个代表脚本精读

### 1. `SYS_IC_SwitchInDifferentInterruptCoalescingMode.py` —— IC目录入口，最简单的模式随机切换

**一句话：** 定义4种典型IO pattern（纯读/纯写/混合读写/大块IO几乎不触发聚合），每轮随机选一种跑60秒，循环1000次（按`weight`缩放），跑完后统一去sfx event log里确认真的抓到了`intr_coal`相关日志戳，用来给"长时间在聚合/不聚合状态间反复跳变"这件事本身摸底稳定性。

**关键步骤：**

```85:96:Samanea_Scripts/SysInterruptCoalescing/SYS_IC_SwitchInDifferentInterruptCoalescingMode.py
    def checkInterruptCoalescingNum(self):
        fileName, _ = self.initEventLog.sfxnvmeEvtLogDump(devNum=0, nsid=0xFFFFFFFF, all=False)
        cmdline = f"awk '/{self.script_name} Start/ {{ last_start=NR }} END {{ print last_start }}' {fileName}"
        start_line = self.systemCmd.sendSystemCmd(cmdline=cmdline, stdout=True).strip()
        total_cnt = 0
        for intrCoalKeyWordValue in self.intrCoalKeyWordValue:
            cmdline = f"awk -v start_line={start_line} 'NR >= start_line && /{intrCoalKeyWordValue}/ {{ print }}' {fileName} | wc -l"
            cnt = self.systemCmd.sendSystemCmd(cmdline=cmdline, stdout=True).strip()
            self.logger.info(f"Intr_Coal {intrCoalKeyWordValue} cnt:{cnt}")
            total_cnt += int(cnt)
        self.logger.info(f"Intr_Coal total cnt:{total_cnt}")
        self.assertTrue( total_cnt> 0)
```

```100:106:Samanea_Scripts/SysInterruptCoalescing/SYS_IC_SwitchInDifferentInterruptCoalescingMode.py
        pure_read = {"mode": random.choice(["read", "randread"]), "blockSize": "16k", }
        pure_write = {"mode": random.choice(["write", "randwrite"]), "numjobs": 8, "iodepth": 32, "blockSize": "4k",
                      "fillSize": "1%", "offset": "10%"}
        mixed_read_write = {"mode": random.choice(["rw", "randrw"]), "numjobs": 1, "iodepth": 64,
                            "blockSize": "4k:16k", "rwmixread": 80, "compressChunk": 4096, "oomCheck": False}
        no_interrupt_coal = {"mode": random.choice(["rw", "randrw"]), "numjobs": 1, "iodepth": 32, "blockSize": "128k"}
        mode_list = [pure_read, pure_write, mixed_read_write, no_interrupt_coal]
```

**关键设计点：** 注意`checkInterruptCoalescingNum()`不是简单粗暴地grep整个日志文件，而是先用`awk`定位到"本次脚本运行的Start标记所在行号"作为`start_line`，再只统计这个行号之后出现的关键字次数——这是为了避免把上一次跑这个脚本时留下的历史日志计入本次结果，这个"先定位本次运行起点再统计"的写法在其它带事件日志检查的脚本里也很常见，值得记住。

**调用的命令/API：** `runBgFIOByMultipleThreads`（跑fio）、`getKeyWord(keyWord='intr_coal')`（按产品取日志关键字）、`initEventLog.sfxnvmeEvtLogDump()`（导出controller event log）、`awk`（本地文本统计）。

**Pass/Fail判定：** ①任一轮次的后台fio失败（`fio_result_list`里有非0/非-1值）→`CaseFail`；②所有轮次跑完后，事件日志里`intr_coal`关键字总计数不大于0（`assertTrue(total_cnt > 0)`失败）→判fail，说明整场测试下来**一次中断聚合模式切换的日志痕迹都没抓到**。

**如果它fail了：**
- 先分清是哪一层失败：是fio背景任务本身跑挂了，还是最后的日志计数检查失败——前者是常规IO问题，后者需要单独排查
- 如果是日志计数为0，先确认`getKeyWord(keyWord='intr_coal')`返回的关键字模式和当前设备固件实际打的日志格式是否匹配（`Samanea_Config/Config.py`里quince和quinceLite两种产品的正则字符串是不一样的，如果测试机的`Config.CONTENT["product"]`配错了产品类型，关键字永远匹配不上）
- 确认固件层面Interrupt Coalescing特性本身有没有被使能（如果Feature `0x08`当前是disable状态，即便IO模式对了控制器也不会真的进入聚合逻辑，自然不会打相关日志）
- 检查`sfxnvmeEvtLogDump`导出的日志文件本身是否完整（比如导出超时、日志被截断），必要时现场手动跑一次dump命令确认能拿到完整日志再排查关键字匹配问题

---

### 2. `SYS_IC_DifferentInterruptCoalescing.py` —— 背景IO + 前台高频扰动，逼迫IC状态反复切换

**一句话：** 依次让"纯读→纯写→混合读写"三种模式各自在后台跑一轮（每轮内部还包含顺序+随机两个子模式并发），每一轮后台跑的同时，前台每隔1分钟插入一次随机生成的第三方fio命令（连续240次，相当于4小时），用高频率的模式切换把中断聚合"逼"到反复进出，最后统一检查一次event log。

**关键步骤：**

```94:104:Samanea_Scripts/SysInterruptCoalescing/SYS_IC_DifferentInterruptCoalescing.py
    def generateDifferentFioPara(self):
        # change to mixed read write interrupt coalescing
        fio_para1 = {"mode": random.choice(["read", "randread"]), "numjobs": 1, "iodepth": 32,
                     "blockSize": "16k", "offset": "70%", "runTime": 60}
        fio_para2 = {"mode": random.choice(["write", "randwrite"]), "numjobs": 1, "iodepth": 32,
                     "blockSize": "4k", "offset": "70%", "verify": "crc32", "fillSize": "10g"}
        fio_para3 = {"mode": random.choice(["rw", "randrw"]),
                     "iodepth": random.randint(1, 128),
                     "numjobs": 1,
                     "rwmixread": random.randint(20, 80),
                     "blockSize": f"{random.randint(1, 32) * 4}k", "offset": "70%", "verify": "crc32", "fillSize": "10g"}
        return random.choice([fio_para1, fio_para2, fio_para3])
```

```137:146:Samanea_Scripts/SysInterruptCoalescing/SYS_IC_DifferentInterruptCoalescing.py
        for index, mode in enumerate([pure_read, pure_write, mixed_read_write]):
            self.logStep(f"{index * 2 + 1}. run fio trigger pure {mode[0]['mode']} mode background")
            self.fioexe.runBgFIOByMultipleThreads(kwargsList=mode)
            self.logStep(f"{index * 2 + 2}. run other fio mode let interrupt coalescing mode change or out")
            for i in range(240):
                time.sleep(60)
                fio_para = self.generateDifferentFioPara()
                self.fioexe.runFIO(**fio_para)
            self.fioexe.waitBgFioFinish(timeout=fio_runtime)
        self.checkInterruptCoalescingNum()
```

**关键设计点：** 这是本目录里唯一"后台"和"前台"两条IO同时存在的脚本——后台维持一个相对固定的基线负载（纯读/纯写/混合读写之一），前台不断插入不同blocksize/iodepth/rwmix的短时IO，模拟真实场景里"稳定负载上叠加突发流量"时IC参数（Aggregation Time/Threshold）需要跟着流量特征动态调整的场景，比第一个脚本"整体随机换一种模式"的粒度更细。

**调用的命令/API：** `runBgFIOByMultipleThreads`（起后台基线负载）、`runFIO`（同步执行单次前台扰动IO）、`waitBgFioFinish(timeout=fio_runtime)`（阻塞等待后台任务结束，内部默认会检查`fioResultList`，一旦发现非0/非-1的结果会直接抛`CaseFail`）。

**Pass/Fail判定：** ①`waitBgFioFinish`内部检测到后台fio失败→自动抛`CaseFail("Background FIO failed!")`（无需脚本自己额外判断）；②前台`runFIO`同步调用如果fio报错，按框架惯例（`raiseFlag`默认True）会在调用处直接抛异常；③三轮跑完后`checkInterruptCoalescingNum()`统计到的日志次数为0→`assertTrue`失败。

**如果它fail了：**
- 先看是三轮中的哪一轮（纯读/纯写/混合）出问题，混合读写(`rw`/`randrw`)通常是最容易暴露IC切换问题的一档，因为它本身在读写之间就会频繁触发聚合状态变化，值得重点复现
- 前台240次循环单次超时或失败，先确认是不是`generateDifferentFioPara`随机生成的参数组合本身不合理（比如`iodepth`随机到128叠加大blocksize可能导致单次60秒内跑不完就被打断）
- 如果日志检查为0但IO全部正常，和脚本1一样先怀疑产品类型（`quince`/`quinceLite`）配置与`intr_coal`关键字是否对得上
- 这个脚本总耗时接近“3轮 × 4小时”，如果只在某一轮附近失败，记录清楚是第几轮和当时的`fio_para`参数，方便复现时缩短时间只跑对应那一段

---

### 3. `SYS_IC_DifferentIcModeWithRebootAndSystemPF.py` —— IC模式切换 + 断电/reboot叠加

**一句话：** 每轮随机选一种IO pattern（纯读/纯写/混合读写）跑10分钟后台IO，再随机选择`reboot`（OS级软重启）或走`PowerSwitch`硬件突然断电（`powerTypeList = [1, 4]`）两种方式之一做一次电源事件，循环200轮（按`weight`缩放），最后统一检查IC相关日志——验证"控制器正在聚合中断的状态"被断电/重启打断后不会遗留异常。

**关键步骤：**

```120:139:Samanea_Scripts/SysInterruptCoalescing/SYS_IC_DifferentIcModeWithRebootAndSystemPF.py
        cont = self.pcexe.powerCycle(getContFlag=True)
        testLoop = cont.get("testLoop") if cont else 0

        while testLoop < self.loopCnt:
            testLoop += 1
            self.logger.info(f"*************** loop {testLoop} ***************")
            self.logStep("1. fio run into different interrupt coalescing mode")
            mode = random.choice(mode_list)
            fio_runtime = 10 * 60
            self.kwargsListTest = [dict(mode, **{"filename": filename,
                                                 "testName": f"fio_disk_run_{index}_{testLoop}",
                                                 "runTime": fio_runtime,
                                                 })
                                   for index, filename in enumerate(self.devList)]
            self.fioexe.runBgFIOByMultipleThreads(kwargsList=self.kwargsListTest)
            time.sleep(3*60)
            cont = {"testLoop": testLoop, "insideStepID": self.insideStepId,
                    "nextPowerType": random.choice(self.powerTypeList)}
            self.logStep("2. execute reboot or system pf, and disk status is normal")
            self.pcexe.powerCycle(cont=cont)
```

**关键设计点：** `self.pcexe.powerCycle(getContFlag=True)`在循环开始前先尝试恢复"断点续测"的进度（`cont`字典里记录了上次跑到第几轮），这说明本脚本设计成可以在断电测试意外中断后从上次的loop继续，而不是每次都从0开始——这个断点续测的模式在涉及`PowerCycle`模块的目录里是通用设计，值得留意。另外从`Samanea_Lib/PowerCycle.py`可以确认`powerType=1`对应`powerSwitch`（真实硬件断电开关，需要`PowerSwitch`资源，这也是脚本头部`RESOURCE`标记里声明的），`powerType=4`对应软件`reboot`。

**调用的命令/API：** `runBgFIOByMultipleThreads`（起后台负载）、`self.pcexe.powerCycle()`（触发reboot或PowerSwitch断电，`PowerCycle.PowerCycle`模块）、`checkInterruptCoalescingNum`（结尾统一检查）。

**Pass/Fail判定：** ①每轮的后台fio如果失败，`runBgFIOByMultipleThreads`+内部机制会在合适的时机抛`CaseFail`；②`powerCycle()`内部对断电/重启后设备是否正常恢复有自己的检查逻辑（不在本文件里，属于`PowerCycle`模块职责）；③200轮跑完后`checkInterruptCoalescingNum`统计为0→`assertTrue`失败。

**如果它fail了：**
- 先确认是哪一种电源事件（`reboot`还是`PowerSwitch`断电）导致的问题——软重启相对温和，如果只在硬件断电这种更严酷的场景下失败，要重点怀疑控制器在"正在聚合中断、还没来得及把完成通知发出去"这个瞬间被断电，是否存在完成信息丢失的风险
- 如果失败发生在恢复阶段（`powerCycle`调用之后），参考[12_SysReset_学习指南.md](12_SysReset_学习指南.md)里"最终健康检查失败先手动`nvme reset`+看`dmesg`"的排查思路，断电和复位在恢复阶段面临的问题往往是同一类
- 断点续测的`cont`字典如果保存的进度和实际测试环境不一致（比如脚本被强制中断在`powerCycle`执行中途），重新跑之前建议确认一下续测的`testLoop`和`nextPowerType`是否符合预期，避免因为续测信息错乱导致误判
- 和前两个脚本一样，如果最终是日志计数为0，先排除是产品关键字配置问题，再深入怀疑固件层面的IC逻辑

---

### 4. `SYS_QCS1001_FullRangeHotplug.py` —— Quarch目录的模板范本，全范围插拔速度扫描

**一句话：** 检查并自动安装`quarchpy`/`quarchqcs`/`zeroconf`三个Python包和`smartctl`工具，确认`9742`端口在防火墙里放行，起`python3 -m quarchpy.run qcs`服务端后提示测试人员去Quarch客户端完成"全范围插拔速度扫描"（标准/快速/5ms极速/0ms极限等多档速度各插拔10次）的物理测试，人工输入P/F结果后，脚本再自行检查卡是否丢失、`sfx-status`有没有Critical Warning，最后补跑一次简单的fio确认盘能正常IO。

**关键步骤：**

```194:212:Samanea_Scripts/SysQuarchComplianceSuite/SYS_QCS1001_FullRangeHotplug.py
        for i in range(5):
            result=input("Please input 'P/PASS or F/FAIL' after you have finished this test in Client:")
            if  result and result.upper() in "PASS" :
                devCntAfter = self.getDevices()
                if devCntAfter < devCnt:
                    raise SamaneaError.CompareError("Lost card during this test!!!")
                cmdline = "lsblk"
                self.systemCmd.sendSystemCmd(cmdline, showLog=True)
                cmdline = "sudo nvme list"
                self.systemCmd.sendSystemCmd(cmdline, showLog=True)
                cmdline = "sudo sfx-status | grep 'Critical Warning' | grep 0 | wc -l"
                CriticalWn0Cnt = self.systemCmd.sendSystemCmd(cmdline, stdout=True).strip()
                if int(CriticalWn0Cnt) == devCnt:
                    self.logger.info("No Critical Warning in sfx-status")
                else:
                    self.logger.info(f"There are {CriticalWn0Cnt} deivce ready and original device cnt is {devCnt}")
                    cmdline = "sudo sfx-status"
                    self.systemCmd.sendSystemCmd(cmdline, showLog=True)
                    raise SamaneaError.CaseFail("Find Critical Warning in sfx-status!!! Please check env")
                break
```

在这段代码之前，脚本先做了三件环境准备工作（本文未贴代码）：检测并`pip install`缺失的`quarchpy`/`quarchqcs`/`zeroconf`、检查`smartctl`版本、用`firewall-cmd`放行TCP端口`9742`，然后才是`os.system("sudo python3 -m quarchpy.run qcs &")`起服务端。

**关键设计点：** 这段代码就是整个`SysQuarchComplianceSuite`目录的"公共骨架"——`SYS_QCS1002`/`1003`/`1004`三个脚本除了`DESCRIPTION`里描述的物理测试内容、`caseName`打印字符串不同之外，Python代码几乎逐行一致（连变量名、`stepDescription`都是复制的）。这意味着**这4个脚本真正的差异化测试逻辑并不在Python代码里，而在Quarch客户端里针对每个QCS编号预置的插拔时序方案**，Python这一层只是统一的"环境准备→起服务端→人工触发物理测试→读结果→跑一次fio复检"的外壳。读懂这一点之后，剩下3个脚本基本不需要再逐行细读。

**调用的命令/API：** `pip install quarchpy/quarchqcs/zeroconf`（客户端依赖包）、`firewall-cmd`（放行TCP `9742`）、`python3 -m quarchpy.run qcs`（起QCS服务端）、`input()`（等待人工判定结果）、`sfx-status`（读Critical Warning）、`fioexe.runFIO(..., background=True)`（收尾跑一次fio并检查`err=0`）。

**Pass/Fail判定：** ①人工在客户端判定为FAIL并回填→`CaseFail`；②5次重试内一直没输入合法的P/F→`CaseFail("Can't get the ... test result")`；③测试后设备数量比测试前变少（丢卡）→`CompareError`；④`sfx-status`里带Critical Warning的盘数不等于设备总数→`CaseFail`；⑤收尾fio的输出里找不到`err=0`（`checkFioResult`）→`CompareError`。

**如果它fail了：**
- 先确认失败判定来自哪一层——是Quarch客户端本身判定的物理层失败（人工回填FAIL），还是Python脚本这边的收尾检查（丢卡/Critical Warning/fio）失败，两者的排查方向完全不同，前者要去看Quarch客户端记录的具体哪一档插拔速度/哪根信号失败
- 如果是丢卡（`Lost card during this test`），现场先确认是PCIe枚举没恢复还是操作系统层面设备节点没刷新，可以尝试`lsblk`/`nvme list`交叉确认，必要时参考[12_SysReset_学习指南.md](12_SysReset_学习指南.md)里`removeRescanPCIe()`的思路手动`remove/rescan`
- 如果是`sfx-status`里出现Critical Warning，这属于硬件级告警，优先级最高，现场保留环境并用`nvme smart-log`确认具体告警位，不要贸然继续下一轮插拔
- 如果连服务端本身都没起来（比如`python3 -m quarchpy.run qcs`没有正常监听），检查`9742`端口是否被其它进程占用、防火墙规则是否真的生效，以及Quarch硬件本身的网络/USB连接是否正常

---

### 5. `SYS_QCS1002_PinBounceDuringHotplug.py` —— 对比样本：验证"骨架相同、物理场景不同"

**一句话：** 代码结构和`SYS_QCS1001`几乎完全一致（同样的包安装、防火墙、起服务端、人工输入P/F、Critical Warning检查、收尾fio流程），唯一的本质差异在于Quarch客户端这次要跑的物理测试是"插拔过程中模拟引脚接触抖动（Pin Bounce）"，而不是速度扫描。

**关键步骤（与QCS1001的唯一实质差异点，测试主题的说明文字）：**

```8:12:Samanea_Scripts/SysQuarchComplianceSuite/SYS_QCS1002_PinBounceDuringHotplug.py
    QCS1002 - Pin bounce during hotplug
    When a drive is being plugged,the pins do not always mate cleanly  A bounce can coour as the pins scrape along each other.
    This test performs a series of hot-plug events,similar to the Full range hot-plug test.In this case though,we apply pin bounce to each signal of the connector in tum,looking for any possible case where the drive enumeration could fail due to contact bounce during the plug operation
    Pin bounces is applied for a time of 10mS at a 500uS bounce  period and 50% duty cycle
```

除了上面这段`DESCRIPTION`之外，`SYS_QCS1002`的`run()`方法逐行对照`SYS_QCS1001`的194:212行，只有字符串`"QCS1001"`换成了`"QCS1002"`，其余（`input()`判定、丢卡检查、`sfx-status` Critical Warning检查）完全一致，故不再重复贴代码。

**关键设计点：** 把这个脚本和`SYS_QCS1001`并排对比读，能直观确认"4个QCS脚本的Python代码就是同一个模板复制出来的"这个判断——`SYS_QCS1003`（信号时序扫描，delay档位10ms~1000ms）和`SYS_QCS1004`（对齐UNH-IOL基准）也是同样的骨架，只是`DESCRIPTION`里描述的物理测试内容、以及打印给测试人员看的提示字符串（`"QCS1003 - Signal timing sweep during hotplug"`等）不同，其它逻辑（包安装/端口检查/起服务端/人工判定/Critical Warning检查/收尾fio）逐行相同。**这意味着"读完1001+对比读1002"之后，1003和1004几乎不需要再单独精读**，重点应该放在理解每个QCS编号对应的物理测试场景差异上，而不是重复读Python代码。

**调用的命令/API：** 与`SYS_QCS1001`完全一致。

**Pass/Fail判定：** 与`SYS_QCS1001`完全一致（人工P/F判定 + 丢卡检查 + Critical Warning检查 + 收尾fio检查）。

**如果它fail了：**
- 排查思路和`SYS_QCS1001`完全一致，唯一要多问一句的是"这次的Pin Bounce/Signal Timing参数是否有被测试人员在Quarch客户端里调整过默认值"，因为具体的抖动时长/周期/duty这些参数是在客户端图形界面配置的，Python侧完全看不到
- 如果怀疑是特定某根信号针的问题，需要去Quarch客户端的测试报告里看是哪个针脚编号触发的失败，Python终端这边只能拿到最终的P/F结果，看不到逐针的细节
- 其余（丢卡/Critical Warning/收尾fio）排查思路直接参考上面`SYS_QCS1001`的对应部分

## 推荐精读顺序

| 阶段 | 脚本 | 为什么这么排 |
| --- | --- | --- |
| 1 | `SYS_QCS1001_FullRangeHotplug.py` | 先建立"QCS这4个脚本共享同一套Python骨架，差异在Quarch客户端里"这个最重要的认识，一次读懂整个`SysQuarchComplianceSuite`目录的框架 |
| 2 | `SYS_QCS1002_PinBounceDuringHotplug.py` | 对比读，验证骨架确实相同，把注意力转移到理解Pin Bounce这个物理概念本身，之后`1003`/`1004`可以快速扫过 |
| 3 | `SYS_IC_SwitchInDifferentInterruptCoalescingMode.py` | IC目录里逻辑最简单的入口，先认识`checkInterruptCoalescingNum`这套"按脚本运行起点过滤日志再统计关键字"的通用检查套路 |
| 4 | `SYS_IC_DifferentInterruptCoalescing.py` | 认识"后台基线负载 + 前台高频扰动"的双线程IO设计，理解更细粒度地逼迫IC状态切换的思路 |
| 5 | `SYS_IC_DifferentIcModeWithRebootAndSystemPF.py` | 综合性最强，叠加`PowerCycle`模块和断点续测机制，建议放在最后读 |

## 小结：这个目录教会你什么

读完这两个目录之后，你应该已经能：
- 准确说出NVMe Interrupt Coalescing（Feature `0x08`）的两个核心参数——Aggregation Time（100us单位，攒多久必须发中断）和Aggregation Threshold（0-based，攒够多少个才发中断），以及它们是怎么被打包进`CDW11`一次下发的
- 掌握"用多种IO pattern互相切换去逼迫某个内部状态机反复跳变，再靠事件日志关键字确认状态真的切换过"这套验证思路，这个思路不局限于中断聚合，换成别的内部状态机（GC、WL等）也是同样的套路
- 理解`getKeyWord()`+`sfxnvmeEvtLogDump()`这套"按产品类型取日志关键字，导出日志后用`awk`定位本次运行起点再统计"的通用事件日志检查模式
- 认识到`SysQuarchComplianceSuite`是本项目里少数**需要人工介入**（`RESOURCE: Manual`）的目录——Python脚本只是"环境准备+等人工判定+收尾复检"的外壳，真正的合规测试逻辑跑在独立的Quarch硬件和客户端软件里
- 学会"先读一个脚本吃透模板，再对比读第二个脚本确认骨架是否真的相同"这个提高阅读效率的方法，避免在4个几乎相同的QCS脚本上重复投入时间
- 分清"软件触发的PCIe链路复位"（`SysReset`的`resetByLinkDown`）和"真实物理插拔"（`SysQuarchComplianceSuite`的Quarch breaker module）是两类严酷程度和触发手段都不同的热插拔测试，遇到热插拔相关问题时要先分清是哪一类
- 知道热插拔/断电这类测试收尾时几乎都要检查`sfx-status`的Critical Warning字段——这是比"IO是否正常"更底层的一层硬件健康检查，贯穿`SysReset`、`SysQuarchComplianceSuite`等多个目录
