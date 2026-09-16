# `Samanea_Scripts/SysServerCompatibility/` 学习指南

> 编号28，目录名 `SysServerCompatibility`（脚本名前缀 `SYS_SCMPT_`，SCMPT = Server ComPaTibility）。本篇多次提到的AC/DC断电机制，其底层 `PowerCycle.py` 与 [06_SystemPF_学习指南.md](06_SystemPF_学习指南.md) 中介绍的完全是同一套代码，建议先回顾该文档的"断电方式(`powerType`)"一节再看本篇。

## 这个目录测的是什么

`SysServerCompatibility` 测的不是"SSD协议/固件本身对不对"，而是**"这张卡插在一台真实的服务器整机里，工作是否正常"**——这是和 `SystemPF`、`SysFIO` 等目录完全不同的验证维度。

为什么需要单独一个目录做这件事？因为SSD最终是要插到各种品牌、各种型号的服务器主板上使用的，而不同服务器厂商（Dell、HPE、Supermicro、XFUSION、浪潮……）的**BIOS/BMC固件、电源管理实现、PCIe插槽枚举逻辑、热插拔控制器行为**都存在细微差异：同样是"断电"，不同服务器的AC掉电重新上电时序、BMC对`power cycle`/`chassis power reset`命令的具体响应可能不一样；服务器BIOS在开机自检（POST）阶段扫描每张PCIe卡的Expansion ROM（Option ROM）时，如果ROM协议不规范或占用地址与其它设备/系统保留区域冲突，可能导致某些服务器上无法正常识别；服务器背板/Bay的热插拔控制逻辑（是否支持"通知式"优雅下线）也会影响盘对热插拔事件的响应。这些都是只靠"协议层面"测试覆盖不到的风险点。

`Reset_IOMixReset.py` 里有一个很典型的例子：`checkSmart` 函数专门对某型号服务器（`XFUSION` 厂商的 `2288H V7`）做了特殊判断——这台服务器在 `HotReset` 之后，SMART里的 `power_cycles` 计数器会额外增加，这在其它服务器上不会发生。这正是"整机平台兼容性"这个维度存在的意义：**同样的测试步骤，在不同服务器上跑，可能出现平台特有的"合理差异"，需要针对性识别，而不是一刀切当作bug**。

本目录15个脚本，大部分资源标注是 `Server-Others` 或 `Manual`——意味着这些测试**强依赖具体的服务器硬件环境**（PowerSwitch、BMC网络可达、物理热插拔操作、观察LED灯这类人眼判断），比其它`Sys`系列目录更依赖"真实整机在场"。

---

## 前置概念：专属术语

### 四种"制造断电/复位"的手段——本目录的核心分类维度

复用 `Samanea_Lib/PowerCycle.py` 里的 `powerType`（详见 [06_SystemPF_学习指南.md](06_SystemPF_学习指南.md)），本目录脚本名字的第一层信息就是用的哪种手段：

| 脚本名前缀 | `powerType` | 实现方式 | 说明 |
| --- | --- | --- | --- |
| **AC**（如 `ACWithDMSPatternIO`） | 1 | PowerSwitch硬件继电器直接切断AC电源（找不到PowerSwitch时自动降级为 `powerType=2`） | 真正意义上"拔电源插头"，最贴近用户断电场景 |
| **DC**（如 `DCWithDMSPatternIO`） | 2 | `sudo ipmitool power cycle`，通过BMC远程做DC电源循环 | 不真的切断AC电，而是让BMC在DC供电层面做一次power cycle |
| **Reboot**（如 `RebootWithDMSPatternIO`） | 4 | `sudo reboot` 系统命令 | OS层面软重启，冲击力最小，最贴近"用户主动重启" |
| **IPMIReset**（如 `IPMIResetWithDMSPatternIO`） | 6 | `sudo ipmitool -I open chassis power reset` | 通过BMC远程做硬重启（不经过OS的 `reboot` 命令） |

### IPMI / BMC

**BMC（Baseboard Management Controller）** 是服务器主板上独立于主CPU/OS运行的管理芯片，即使服务器断电或系统崩溃，BMC通常仍能通过独立电源工作，管理员可通过网络远程给它发命令。**IPMI（Intelligent Platform Management Interface）** 是操作BMC的标准协议，`ipmitool` 是Linux下最常用的IPMI命令行工具。本目录里看到 `ipmitool -I lanplus -H <ip> -U <user> -P <password> chassis power off/reset` 这类命令，都是通过网络远程指挥BMC做电源操作——部分脚本需要先用 `self.pcexe.getIpmiInfo()` 拿到目标服务器的BMC IP/账号密码。

### `cb_func` / `cb_position` 回调机制

`PowerCycle.py` 的 `masterSlave()`/`powerCycle()` 支持在断电流程里插入一段"回调代码"（`cb_func`+`cb_body`），`cb_position`控制这段代码在"master给slave发重启命令"的**之前(0)还是之后(1)**执行。`ACWithDMSPatternIO.py`/`ACWithoutIO.py` 用它额外注入了`pfByIPMI()`函数——在PowerSwitch断电流程里再追加一次IPMI的`chassis power off`，用于顺带验证IPMI通道本身也正常。

### DMS Pattern

同 [06_SystemPF_学习指南.md](06_SystemPF_学习指南.md) 的定义：模拟Windows平台WHQL/DMS认证测试常见IO特征的压力模式，本目录里`mode`（含`trim`/`randtrim`）、`ioengine`（`libaio`/`sync`）、`bs`/`qd`/`numjobs`全部随机化组合，即是"DMS Pattern"命名的来源。

### Expansion ROM / Option ROM

服务器在开机自检（POST）阶段，BIOS/UEFI会扫描每一张PCIe卡上是否存在**Expansion ROM**（也叫Option ROM）——一段固化在卡上、供BIOS在启动阶段执行的代码（比如让这张卡可以作为启动盘）。PCI规范（Local Bus Specification 6.3.3节）规定了这段ROM必须以固定格式开头：

| 字段 | 含义 |
| --- | --- |
| **ROM签名** | 必须是 `0xAA55`（小端存储），否则BIOS认为这不是一段合法的Expansion ROM |
| **PCIR指针** | ROM Header里存的一个偏移量，指向后面的 **PCIR（PCI Data Structure）** |
| **PCIR结构** | 包含 `"PCIR"` 签名字符串、`vendor`/`device`/`class_code`/`revision`（必须与这张卡PCI配置空间里的真实值一致）、`code_type`（代码类型，`0x03`=EFI）、`last_image`（`0x80`表示这是ROM里的最后一个镜像）、`image_len`（镜像长度，需按512字节对齐） |

`SYS_SCMPT_ExpansionRomAggreement.py` 就是围绕这套结构做协议一致性校验，同时还要检查这段ROM占用的内存地址空间**有没有和其它PCI设备/系统保留区域冲突**——这也是整机平台兼容性问题的常见来源（如果ROM地址冲突，可能导致其它设备或本身在某些服务器上初始化失败）。

### 热插拔：通知式 vs 非通知式

- **非通知式（`notify=False`）**：直接物理拔插盘，没有提前告诉OS/驱动"这个设备要被移除了"，更接近真实的误操作/意外断开场景
- **通知式（`notify=True`）**：先执行 `Resets.removeRescanPCIe(rescan=False)`（对应PCIe的 `remove` 操作，让内核先"忘掉"这个设备），再物理拔插，更接近服务器管理软件引导用户"优雅热插拔"的标准流程

### PCIe Reset 类型

`Resets.py` 里定义了一组PCIe层面的复位手段（`resetTypeList`）：`HotReset`（PCIe Hot Reset，链路复位）、`resetByLinkDown`（模拟链路掉线）、`resetByFLR`（Function Level Reset，功能级复位）、`resetByEN`、`resetByNSSRC`（NVMe Subsystem Reset，NVMe子系统复位）。`SYS_SCMPT_Reset_IOMixReset.py` 把这几种复位方式和FIO读写、SMART检查结合起来验证。

---

## 子分类

| 分类 | 特征 | 核心测试意图 | 代表脚本 |
| --- | --- | --- | --- |
| 1. AC/DC/Reboot/IPMIReset ×（有IO/无IO） | `ACWithDMSPatternIO`、`ACWithoutIO`、`DCWithDMSPatternIO`、`DCWithoutIO`、`RebootWithDMSPatternIO`、`RebootWithoutIO`、`IPMIResetWithDMSPatternIO`、`IPMIResetWithoutIO`（共8个） | 四种"制造断电/复位"的手段，各自再叠加"断电时是否有DMS Pattern IO在跑"两档，共同验证盘在各种服务器电源事件下的兼容性，是本目录数量最多、结构最统一的一类 | `SYS_SCMPT_ACWithDMSPatternIO.py` |
| 2. SystemPF + 多卡FIO | `SystemPFRWWithIOMultiCards`、`SystemPFRWWithoutIOMultiCards` | 和类别1类似，但用的是默认PowerSwitch断电(`powerType=1`)+`rw`/`randrw`两种fio模式，循环500轮，更接近`SystemPF`目录的裸盘断电场景,只是放在本目录做整机平台层面的验证 | `SYS_SCMPT_SystemPFRWWithIOMultiCards.py` |
| 3. 热插拔 | `HotPlugTest` | 交互式脚本，人工物理插拔硬盘（通知式/非通知式各10~30次，叠加有/无IO共4种组合），验证链路速率恢复、无掉盘无hang | `SYS_SCMPT_HotPlugTest.py` |
| 4. PCIe Reset混合IO | `Reset_IOMixReset` | 5种PCIe Reset方式各跑约30轮，每轮写入随机大小数据、复位、再读回校验，同时检查SMART里`power_cycles`/`unsafe_shutdowns`/`critical_warning`是否符合预期(含服务器型号特例) | `SYS_SCMPT_Reset_IOMixReset.py` |
| 5. ExpansionROM协议一致性 | `ExpansionRomAggreement` | 探测/转储每张卡的Expansion ROM，校验ROM Header签名与PCIR结构字段，检查ROM内存区域与其它PCI设备/系统保留区域是否冲突，最后叠加一次SystemPF | `SYS_SCMPT_ExpansionRomAggreement.py` |
| 6. LED状态人工检查辅助脚本 | `LED_AuxiliaryScriptForLEDStatusCheck_ServerReboot`、`LED_AuxiliaryScriptForLEDStatusCheck_ServerCycle` | 纯人工交互脚本，引导测试人员先reboot/ipmitool power cycle服务器，再肉眼观察硬盘状态指示灯是否符合"绿色常亮"/"读写时闪烁"的预期 | `SYS_SCMPT_LED_AuxiliaryScriptForLEDStatusCheck_ServerReboot.py` |

---

## 5个代表脚本精读

### 1. `SYS_SCMPT_ACWithDMSPatternIO.py` —— AC断电家族的代表（建议第一个读）

**一句话：** 先随机大块随机写把盘写满一次，然后循环500轮：每轮先起多线程DMS Pattern随机fio打1~3分钟做基础压力校验，再起一批更长时间(500~700秒)的后台fio、睡3~6分钟后，用PowerSwitch给服务器断AC电（同时额外用IPMI发一次`chassis power off`），验证断电重启后盘和IO均正常。

**关键步骤：**

```93:104:Samanea_Scripts/SysServerCompatibility/SYS_SCMPT_ACWithDMSPatternIO.py
        self.ipmiInfo = self.pcexe.getIpmiInfo()
        self.funcBody = f"""
import time, os
def pfByIPMI():
    cmdline = "ipmitool -I lanplus -H {self.ipmiInfo["ip"]} -U {self.ipmiInfo["user"]} -P {self.ipmiInfo["password"]} chassis power off"
    print("Send power off by IPMI %s" % cmdline)
    if os.system(cmdline):
        print("Send power off by IPMI failed!!! Please check!!!")
        exit(1)
    print("Wait 60s for power off done......")
    time.sleep(60)
"""
```

```176:181:Samanea_Scripts/SysServerCompatibility/SYS_SCMPT_ACWithDMSPatternIO.py
            time.sleep(random.randint(180, 360))
            cont = {"testLoop": testLoop, "insideStepId": self.insideStepId,
                    "output": self.outputList,"startTime": self.startTime.strftime("%Y-%m-%d %H:%M:%S.%f")}
            self.systemCmd.sendSystemCmd("sudo sync", showLog=True)
            self.pcexe.powerCycle(cont=cont, cb_func="pfByIPMI", cb_body=self.funcBody, cb_param=(), cb_position=1)
            self.stepEnd()
```

**调用的命令/API：** `self.pcexe.powerCycle(cont=cont, cb_func=..., cb_body=..., cb_position=1)`——触发`powerType=1`（PowerSwitch AC断电，找不到PowerSwitch则自动降级为`powerType=2`的DC power cycle），同时把`pfByIPMI`函数作为回调，在master发出重启指令之后（`cb_position=1`）额外执行一次IPMI层面的 `chassis power off`；`self.fioexe.runFIO(...)`跑DMS Pattern；`self.checkSatus(fioFile=self.outputList)`检查fio结果。

**Pass/Fail 判定：** ① 第2步（1~3分钟fio）结束后 `self.checkSatus(fioFile=self.outputList)` 检查所有fio job有无错误；② 断电前 `self.pcexe.powerCycle` 内部会先做`checkDmesgLog`确认没有IO timeout；③ 断电重启后如果设备没重新识别/IO异常，会在下一轮Step 1（有精简版）或Step 2里体现出来。

**如果它 fail 了：**
- 如果`checkSatus`报fio错误，先看是哪一档`mode`/`bs`/`ioengine`组合出的问题——本脚本`bsListUnalign`包含大量非4K对齐的块大小，非对齐IO更容易暴露平台/驱动层的问题
- 如果是断电本身失败或者重启后设备迟迟不出现 → 优先怀疑**这台服务器的PowerSwitch/BMC通道**是否正常，而不是盘本身，可以先手动执行一次`ipmitool -I lanplus -H <ip> ... chassis power off`验证IPMI通道是否可达
- 因为AC类脚本还叠加了IPMI回调，如果发现断电流程里出现"Send power off by IPMI failed"的报错 → 说明这台服务器的BMC网络配置或`ipmiInfo`获取的账号密码有问题，需要先排除环境因素
- 对比同一个脚本换一台不同厂商的服务器跑，如果只在特定服务器上失败 → 这正是本目录要抓的"平台兼容性问题"，记录服务器型号（`getHostDmiInfo()`）向对应厂商反馈

---

### 2. `SYS_SCMPT_HotPlugTest.py` —— 热插拔（唯一强交互式硬件操作脚本）

**一句话：** 交互式菜单脚本，人工选择"无IO/有IO" × "通知式/非通知式"四种组合之一，每种组合循环若干次（默认30次）：（如果需要）后台起fio压力 → （如果通知式）先执行PCIe `remove` → 提示人工物理拔插硬盘 → 等待nvme驱动重新就位 → 检查链路速率/宽度、错误计数、dmesg日志。

**关键步骤：**

```95:107:Samanea_Scripts/SysServerCompatibility/SYS_SCMPT_HotPlugTest.py
    def runHotPlug(self, io=True, notify=True, testLoop=10):
        loop=1
        while loop <= testLoop:
            self.logger.info(f"Start io={io} notify={notify} test loop {loop}".center(100, "-"))
            if io:
                self.logger.info(f"run fio qd=1，job=1，libaio，randrw, rwmixread=50")
                self.runBackgroundFIO()
            if notify:
                self.logger.info("Please remove all disk pcie driver")
                for devNum in range(self.getDevices()):
                    pcieInfo = Config.CONTENT.dev[devNum].pciInfo
                    self.logger.info(f"pcieInfo: {pcieInfo}")
                    self.reset.removeRescanPCIe(pciPort=pcieInfo, rescan=False)
```

```115:118:Samanea_Scripts/SysServerCompatibility/SYS_SCMPT_HotPlugTest.py
            self.checkNvmeReady()
            self.checkSpeedAndWidth()
            self.checkTotalErrCInfo()
            if not self.checkDmesgLog():
```

**调用的命令/API：** `Resets.removeRescanPCIe(rescan=False)`（通知式热插拔前先做PCIe `remove`）；`self.checkNvmeReady()`（轮询20秒内设备列表是否恢复一致）；`self.checkSpeedAndWidth()`（比较当前PCIe Link的Speed/Width和初始记录`Config.INITLINKSPEEDDICT`是否一致）；`self.checkTotalErrCInfo()`（检查Critical Warning/media error/CRC error等错误计数是否有异常增长）；`self.checkDmesgLog()`（检查dmesg里是否出现`IO error`/`Call Trace`等关键字）。

**Pass/Fail 判定：** ① `checkNvmeReady`超时20秒没找回所有设备 → 直接`CaseFail`；② `checkSpeedAndWidth`发现链路速率/宽度和初始值不一致会记录`CompareError`（这里`raiseErr`默认`False`，不会立刻中断，但日志会有明显error）；③ `checkDmesgLog`发现异常关键字时脚本**只打warning、不会直接fail**（代码里`raise`那一行被注释掉了）——这是需要注意的一点，dmesg异常不会自动拦截case，需要人工看日志。

**如果它 fail 了：**
- 如果`checkNvmeReady`超时 → 这是最直接的"掉盘/hang"问题，先看`nvme list`/`lsblk`确认设备是否物理层面还在，再看服务器背板热插拔控制器的指示灯状态
- 如果链路速率/宽度对不上（比如从PCIe Gen4x4掉到Gen3x4或x2）→ 优先怀疑热插拔后PCIe重新协商（re-training）没有完全成功，可以人工再拔插一次看是否能恢复，持续复现则记录具体是哪个槽位
- 因为dmesg异常在这个脚本里不会自动fail case，**排查时不能只看最终Pass/Fail结果**，一定要主动翻一下该轮次的dmesg日志，尤其是通知式热插拔场景下有没有驱动加载异常
- 通知式和非通知式对比：如果只有非通知式（硬拔）失败、通知式（先remove再拔）正常 → 说明问题更可能出在"没有优雅下线导致的状态不一致"，而不是纯硬件链路问题

---

### 3. `SYS_SCMPT_Reset_IOMixReset.py` —— PCIe Reset混合IO（含服务器型号特例判断）

**一句话：** 把 `Resets.py` 里定义的5种PCIe Reset方式（`HotReset`/`resetByLinkDown`/`resetByFLR`/`resetByEN`/`resetByNSSRC`）打乱顺序，每种各跑约30轮（`HotReset`/`resetByLinkDown`两种更耗时的类型上限20轮）：先写1~5G随机数据，发一次对应类型的复位，再读回同样大小的数据验证，最后检查SMART里的`power_cycles`/`unsafe_shutdowns`/`critical_warning`计数是否符合该复位类型的预期（部分复位类型不应该导致`power_cycles`增加，但在特定服务器型号上是例外）。

**关键步骤：**

```91:101:Samanea_Scripts/SysServerCompatibility/SYS_SCMPT_Reset_IOMixReset.py
    def checkSmart(self, devNum, resetType=None):
        if (resetType == 'HotReset' and self._hostProductName == '2288H V7'
                and 'XFUSION' in self._hostManufacturer.upper()):
            pcMode, pcIncrease = 1, 1
        else:
            pcMode, pcIncrease = 0, 0
        self.logger.info("checkSmart dev%s resetType=%s power_cycles expect mode=%s increase=%s"
                         % (devNum, resetType, pcMode, pcIncrease))
        Config.CONTENT.dev[devNum].initSmartlog('power_cycles', mode=pcMode, exceptIncreaseValue=pcIncrease, meanRelativeError=0)
        Config.CONTENT.dev[devNum].initSmartlog('unsafe_shutdowns', mode=0, exceptIncreaseValue=0, meanRelativeError=0, update=False)
        Config.CONTENT.dev[devNum].initSmartlog('critical_warning', mode=0, exceptIncreaseValue=0, meanRelativeError=0, update=False)
```

```121:130:Samanea_Scripts/SysServerCompatibility/SYS_SCMPT_Reset_IOMixReset.py
                self.logger.info("STEP%s: Send reset" % self.insideTestStep)
                self.multiFunction(cf=self.reset.reset, cf_kwargs={'device': self, 'resetType': resetType},
                                   deviceList=range(deviceCount))

                self.logger.info("STEP%s: FIO randread the data" % self.insideTestStep)
                mode = 'randread'
                self.multiFIOJob(deviceList=range(deviceCount), mode=mode, filesize=filesize)

                self.logger.info("STEP%s: Check smart log" % self.insideTestStep)
                self.multiFunction(cf=self.checkSmart, cf_kwargs={'resetType': resetType}, deviceList=range(deviceCount))
```

**关键设计点：** `self._hostManufacturer, self._hostProductName = self.getHostDmiInfo()`——脚本在`__init__`里就读出了服务器的DMI厂商/型号信息，专门为"某台XFUSION 2288H V7服务器上`HotReset`会让`power_cycles`计数器额外增加"这个**平台特有的合理差异**开了个例外分支。这是本目录"整机平台兼容性"这个概念最直接的代码体现——同样是`HotReset`，在这台服务器上`power_cycles`应该增加，在其它服务器上不应该增加，都算Pass。

**调用的命令/API：** `Resets.reset(resetType=...)`（触发指定类型的PCIe复位）；`Config.CONTENT.dev[devNum].initSmartlog('power_cycles'/'unsafe_shutdowns'/'critical_warning', mode=, exceptIncreaseValue=, meanRelativeError=)`（记录复位前后SMART计数器变化量是否符合预期）。

**Pass/Fail 判定：** `initSmartlog`内部会对比复位前后的SMART值，如果实际增量和`exceptIncreaseValue`不匹配（超出`meanRelativeError`容差）就判fail；FIO读写本身（randwrite/randread）如果报错也会导致case失败。

**如果它 fail 了：**
- 先看是哪一种`resetType`失败——`resetByNSSRC`（NVMe子系统复位）和`HotReset`（PCIe链路复位）影响范围不同，`resetByFLR`（功能级复位）范围最小，缩小范围有助于判断问题出在协议栈哪一层
- 如果是`unsafe_shutdowns`或`critical_warning`异常增加 → 这通常意味着这次复位没有被固件当作"正常复位"处理，值得重点关注，参考[Debug手册](02_Debug排查手册.md)里SMART异常相关章节
- 如果`power_cycles`增量和预期不符，但发生在一台新的/未见过的服务器型号上 → 先确认是不是需要在`checkSmart`里为这台服务器新增一个类似XFUSION 2288H V7的例外分支，而不是直接当作bug
- FIO校验失败（randread读出的数据和randwrite写入的不一致）→ 这是数据完整性问题，优先级高于SMART计数差异，记录当时的`resetType`和`loopNum`

---

### 4. `SYS_SCMPT_ExpansionRomAggreement.py` —— ExpansionROM协议一致性（概念性最强）

**一句话：** 对每张卡的PCI Expansion ROM BAR做全1探测确定大小，dump出完整ROM镜像后按PCI规范校验ROM Header签名(`0xAA55`)和PCIR数据结构（vendor/device/class_code/revision是否与真实PCI配置空间一致、code_type/last_image/image_len是否合规），再检查这段ROM占用的内存地址是否和其它PCI设备/系统保留区域/其它SSD自己的ROM冲突，最后叠加一次SystemPF断电，循环50轮。

**关键步骤：**

```172:180:Samanea_Scripts/SysServerCompatibility/SYS_SCMPT_ExpansionRomAggreement.py
    def _probe_expansion_rom_bar(self, devNum: int) -> None:
        """探测Expansion ROM BAR并备份原始值
        
        算法说明：PCI BAR大小探测原理
        1. 写入全1值(0xFFFFFFFF)到BAR寄存器
        2. 读回BAR值，硬件会将不可写位保持为0
        3. 通过掩码0xFFFFF800提取地址位（低11位用于属性）
        4. 取反加1得到BAR大小（2的幂次对齐）
        """
```

```190:196:Samanea_Scripts/SysServerCompatibility/SYS_SCMPT_ExpansionRomAggreement.py
        self.logger.info(f"[{devLabel}] Probing Expansion ROM size via all-ones write")
        self._run_setpci(pci_addr, 0xFFFFFFFF)
        probed_str = self._run_setpci(pci_addr)
        probed_val = int(probed_str, 16)
        mask = probed_val & 0xFFFFF800
        probed_size = ((~mask) + 1) & 0xFFFFF800
        if probed_size:
```

第6步（`self.pcexe.powerCycle(cont={"testLoop": testLoop})`）会在完成上述所有ROM校验之后叠加一次默认的SystemPF断电，验证ROM相关操作本身不会影响正常的断电恢复流程。

**调用的命令/API：** `sudo setpci -s <pci_addr> 30.l[=value]`（读写PCI配置空间偏移`0x30`的Expansion ROM Base Address Register）；`sudo lspci -s <pci_addr> -vvvnn`（获取ROM映射的实际地址和大小、以及其它设备的BAR信息）；`sudo dd if=/dev/mem of=<rom_file> bs=1 skip=<rom_addr> count=<rom_size>`（从物理内存直接读出ROM镜像内容）；`sudo cat /proc/iomem`（获取系统内存映射表，用于冲突检测）；`SpecStruct.PCIExpansionRomHeader`/`PCIExpansionRomPCIR`（解析ROM二进制结构）。

**Pass/Fail 判定：** ① ROM签名不是`0xAA55`、PCIR签名不是`"PCIR"`、vendor/device/class_code/revision和真实PCI配置空间不一致、`image_len`未按512字节对齐或超出捕获大小 → 汇总进`issues`列表，任何一项不为空都会在Step 2触发`CaseFail`；② Step 3~5发现ROM内存区域与其它PCI设备/系统保留区域/其它SSD的ROM有地址重叠 → 生成冲突报告文件并`CaseFail`。

**如果它 fail 了：**
- 如果是`Invalid ROM signature`或`Missing 'PCIR' signature` → 说明这张卡烤录的Expansion ROM本身不符合PCI规范，需要固件/ROM镶入团队检查ROM镜像的生成流程，而不是测试环境问题
- 如果是`vendor`/`device`/`class_code`/`revision`不匹配 → 检查是不是最近升级过固件但ROM镜像里的版本信息(`DEFAULT_ROM_FIELDS`)没有同步更新
- 如果是内存地址冲突（`Memory conflict detected`）→ 打开生成的`memory_conflict_report.txt`，看具体和哪个设备/哪个系统保留区域重叠，这类问题往往只在**特定服务器的内存映射布局**下才会触发，换一台服务器可能就不出现——记录清楚服务器型号和BIOS版本再反馈
- 如果Step1探测BAR大小时读回全0（`unable to infer BAR size`）→ 先确认该服务器BIOS有没有对这个PCIe插槽做特殊的资源限制（比如某些服务器BIOS选项会禁用某些插槽的Option ROM扫描）

---

### 5. `SYS_SCMPT_LED_AuxiliaryScriptForLEDStatusCheck_ServerReboot.py` —— 人工LED检查（纯交互式代表）

**一句话：** 引导测试人员先reboot服务器，等待60秒确认盘正常识别、`sfx-status`无Critical Warning后，分三步用`input()`交互让人工肉眼观察：① reboot后状态指示灯是否绿色常亮；② 跑2分钟FIO时磁盘指示灯是否闪烁；③ FIO结束后指示灯是否恢复常亮。这是本目录里**唯一完全没有自动化判定、依赖人工输入yes/no来决定Pass/Fail**的脚本。

**关键步骤：**

```96:105:Samanea_Scripts/SysServerCompatibility/SYS_SCMPT_LED_AuxiliaryScriptForLEDStatusCheck_ServerReboot.py
        self.logger.info("Step%s: Please reboot the server before the test begins." % self.testStep)
        while True:
            value = input("If you have finished reboot,pls input yes;If you want to reboot,pls input no:")
            if 'yes' in value:
                break
            if 'no' in value:
                cmdline = "sudo sync"
                self.systemCmd.sendSystemCmd(cmdline=cmdline, showLog=True)
                self.logger.info("Reboot now!")
                cmdline = "sudo reboot"
                self.systemCmd.sendSystemCmd(cmdline=cmdline, showLog=True)
```

```158:165:Samanea_Scripts/SysServerCompatibility/SYS_SCMPT_LED_AuxiliaryScriptForLEDStatusCheck_ServerReboot.py
        for dev in devList:
            blockdev = dev.split("/")[-1]
            fioOut = f"{self.fioOutDir}/{self.caseName}-{blockdev}"
            fioexe.runFIO(filename=dev, mode='rw', runTime=self.fioRunTime, output=fioOut ,background=True, strace=True,stracedev=blockdev)
            fioOutList.append(f"{fioOut}.sum")
        time.sleep(self.fioRunTime + 10)
        for fioOut in fioOutList:
            self.checkFioResult(fioOut)
```

**调用的命令/API：** `sudo reboot`（触发OS重启）；`sudo sfx-status | grep 'Critical Warning'`（reboot恢复后先确认所有盘都没有异常告警，作为"能不能开始观察LED"的前提条件）；`self.fioexe.runFIO(mode='rw', background=True, strace=True, ...)`（后台跑2分钟读写压力，同时开`strace`便于排查）；`input()`——人工肉眼观察后手动输入`yes`/`no`。

**Pass/Fail 判定：** ① reboot后`sfx-status`里Critical Warning数量不等于设备数（即有盘异常）→ 直接`CaseFail`；② `checkFioResult`检查fio输出里是否有`err=0`，没有则报`CompareError`；③ 三处人工观察点，任意一处测试人员手动输入`no` → `CaseFail("LED status does not match expectations")`。**最终Pass/Fail的核心判定权在人，脚本只负责引导流程和采集客观证据（fio结果、sfx-status）。**

**如果它 fail 了：**
- 如果是`sfx-status`阶段就失败（reboot后有Critical Warning）→ 这是自动化能捕捉到的客观问题，优先按标准SMART/Critical Warning排查思路处理，和LED本身无关
- 如果是人工判断LED不符合预期 → 第一步先确认硬盘Bay/背板的LED接线和这张卡是否匹配（常见环境问题：LED线接反、接到了别的槎位），排除环境因素后再考虑是固件LED控制逻辑的问题
- 如果"读写时不闪烁"→ 检查固件是否支持LED Activity指示（不是所有卡型号都实现了这个功能），确认这是不是本来就不支持的特性，而不是bug
- 因为这是纯人工判断脚本，**同一现象建议换2~3个人独立观察确认**，避免个人对"常亮"/"闪烁"的判断标准不一致导致误判

---

## 推荐精读顺序

| 阶段 | 类别 | 建议脚本 | 为什么这么排 |
| --- | --- | --- | --- |
| 1 | 断电家族入门 | `SYS_SCMPT_ACWithDMSPatternIO.py` | 先吃透AC/DC/Reboot/IPMIReset四种`powerType`的对应关系和`cb_func`回调机制，这8个脚本结构高度统一，读透一个基本等于读完这一类 |
| 2 | 对比WithIO/WithoutIO | `SYS_SCMPT_ACWithoutIO.py`、`SYS_SCMPT_DCWithDMSPatternIO.py` | 对比"断电时是否有IO在跑"这一个维度，以及AC与DC在代码上的具体差异（PowerSwitch回调 vs 无回调） |
| 3 | SystemPF叠加多卡FIO | `SYS_SCMPT_SystemPFRWWithIOMultiCards.py` | 结构比第1类更简单，适合巩固`cont`断点续跑模式（可对照[06_SystemPF_学习指南.md](06_SystemPF_学习指南.md)） |
| 4 | 热插拔 | `SYS_SCMPT_HotPlugTest.py` | 从"断电"切换到"热插拔"这个新维度，学习通知式/非通知式的区别和链路速率校验思路 |
| 5 | PCIe Reset | `SYS_SCMPT_Reset_IOMixReset.py` | 认识5种PCIe Reset类型，理解"平台特有的合理差异"（XFUSION例子）这个本目录的核心认知 |
| 6 | ExpansionROM协议 | `SYS_SCMPT_ExpansionRomAggreement.py` | 本目录概念密度最高、代码最长的脚本，建议放中后段，需要先熟悉PCI配置空间基础概念 |
| 7 | LED人工检查 | `SYS_SCMPT_LED_AuxiliaryScriptForLEDStatusCheck_ServerReboot.py`、`_ServerCycle.py` | 最后读，理解"不是所有测试都能100%自动化判定"，人工观察类脚本该如何设计流程和采集客观证据 |

---

## 小结：这个目录教会你什么

读完 `SysServerCompatibility` 之后，你应该已经能：

- 分清AC（PowerSwitch真断电）、DC（ipmitool power cycle）、Reboot（OS软重启）、IPMIReset（ipmitool chassis power reset）这四种"制造断电/复位"手段各自对应的`powerType`值，以及它们在冲击力和真实性上的差异
- 理解为什么需要单独一个"整机平台兼容性"维度：**协议/固件层面测好了，不代表能在所有服务器厂商的BIOS/BMC/电源管理/PCIe拓扑实现下都正常工作**，`Reset_IOMixReset.py`里XFUSION服务器的SMART计数特例就是最直接的证据
- 建立"平台特有的合理差异 ≠ bug"这个重要认知：同样的复位操作，在不同服务器上SMART计数器表现不同，需要先判断这是不是该平台的正常行为，再决定是否要修代码里的例外分支
- 看懂IPMI/BMC的基本工作方式（独立于主机OS、通过网络远程管理电源），以及`ipmitool`命令在脚本里是如何被调用的
- 理解Expansion ROM的PCI规范基础（`0xAA55`签名、PCIR结构、内存地址冲突检测），这是服务器兼容性问题里"卡插上去BIOS认不出来/系统启动异常"这类问题的重要排查入口
- 认识到本目录并非所有脚本都能自动判定Pass/Fail——热插拔、LED检查这类涉及物理操作和肉眼观察的场景，脚本设计的重点是**规范流程、采集客观证据（链路速率、SMART、fio结果），把最终判断权留给人**
- 排查这类fail的基本思路：先区分问题出在"盘本身"还是"这台服务器的平台实现"（换一台服务器复现看看），再对照具体子分类（断电/热插拔/Reset/ExpansionROM/LED）对应的排查方向逐项验证
