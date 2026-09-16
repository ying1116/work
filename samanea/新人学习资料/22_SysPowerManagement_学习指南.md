# `Samanea_Scripts/SysPowerManagement/` 与 `SysThrottle/` 学习指南

> 编号为`22`，合并了两个共9+6=15个脚本的小目录。两个目录表面上测的是两件不同的事——"能不能按需切换到低功耗状态"和"温度太高时会不会自己降速保护自己"——但本质上都是**盘对自己的功耗/温度进行主动管理**的能力，所以放在一篇里讲。

## 这个目录测的是什么

`SysPowerManagement` 测的是**NVMe Power State（电源状态）的Set/Get Feature行为是否正确**：一块盘可以工作在多个不同的电源状态（`PS0`到`PSn`），每个状态对应一档"最大平均功耗"上限（`maxAveragePower`）——`PS0`功耗上限最高、性能通常也最好，`PSn`功耗上限最低、性能相应受限。本目录系统性验证：Set Feature改电源状态是否真的生效、真实功耗是否真的落在对应档位的上限内、这个状态在Reset/PF/GSD/Reboot等各种"扰动"后是否按预期保持或恢复、以及切换动作本身的计数器（Power State Change Count）是否准确。

`SysThrottle`（脚本前缀`HT`，High Temperature）测的是**温控降速（Thermal Throttle）机制**：当盘的温度超过预设的告警阈值（Warning Temperature，实测约77℃）后，固件会主动降低写性能来减少发热、保护自己不因过热损坏，读性能则不受影响；温度降回正常范围后，性能应该自动恢复。如果温度继续失控超过一个更高的临界阈值（实测约85℃），固件会触发更激烈的自我保护——Surprise Removal（盘从总线上"消失"），这时候需要拔插或断电才能救回来。

这两件事在数据中心场景里都直接对应真实的运营约束：**功耗预算**（一个机柜/一台服务器能供的电是有上限的，插的盘越多、每块盘功耗管得越细，才能塞进更多盘）和**散热能力**（服务器风扇转速、机房制冷能力是有限的，如果盘在高温下还全速跑，热量堆积可能导致整机降频甚至硬件损坏）。所以云厂商/服务器厂商几乎都会在验收测试里要求这两类能力必须验证到位——这也是为什么这两个目录尽管脚本数量不多，却经常被列为"关键专项"。

## 前置概念：电源与温控专属术语

| 术语 | 含义 |
| --- | --- |
| **NVMe Power State（`PS0`~`PSn`，Feature ID `0x2`）** | NVMe规范定义的标准电源状态，通过`nvme id-ctrl`里的`npss`字段（Number of Power States Support，从0开始计数）可以知道盘支持几档：`npss=3`代表支持`PS0`/`PS1`/`PS2`/`PS3`共4档。数值越小功耗上限越高（`PS0`功耗上限25W，`PS1`约22W，`PS2`约18W，`PS3`约12W，参见`Config.testing.validNVMePowerStateMap`），也就是**编号越大越省电、但性能天花板越低**。`nvme set-feature /dev/nvme0 -f 0x02 -v 0x1`就是切到`PS1` |
| **DSSD Power State（自定义电源状态，Feature ID `0xc7`）** | ScaleFlux私有扩展，可以理解成NVMe标准`PS`档位内部的"精细调节旋钮"：每个`PSx`档位对应一段具体数值区间（比如`PS1`对应22~24），标准`PS`只能选粗粒度的4个档位，而DSSD Power State可以在同一档位区间内选一个更精确的功耗上限值。两者最终都写入并影响同一颗功耗控制芯片，`getCurrentPowerStateValue()`分别用`0x2`和`0xc7`两个Feature ID去读取，代码里会对`0x2`取bit0-4、对`0xc7`取bit0-6来还原真实数值 |
| **APST（Autonomous Power State Transition，自动电源状态切换，Feature ID `0x0C`）** | NVMe规范定义的另一个电源相关Feature：开启后，控制器会在空闲一段时间后**自动**切换到更省电的非工作状态，不需要主机每次显式发Set Feature。这是NVMe电源管理体系里和`PS0~PSn`配套的"自动挡"能力（`Samanea_Lib/FeatureIDs.py`里的`setAutonomousPowerStateTransition`/`getAutonomousPowerStateTransition`就是对应封装），本目录的脚本主要验证的是"手动挡"（显式Set Feature `0x2`/`0xc7`）这一侧，读代码时不要把两者混淆 |
| **Idle Power / Active Power（空闲态/工作态）** | 盘在没有IO一段时间（脚本里常见做法是`sleep(random.randint(10,30))`秒）后进入空闲态（Idle），此时功耗应显著低于持续跑IO的工作态（Active）。本目录用"随机执行一个admin命令/IO/长睡眠"的方式让盘"被动地"退出空闲态，验证这一进一出的切换本身不会导致状态异常（Critical Warning置位） |
| **Power State Change Count（电源状态切换计数）** | 来自SMART Log Extended（Log Page `0xC0`，`SpecStruct.SmartLogExtendedC0`）里的`power_state_change_count`字段：每次电源状态真的发生了改变（不是"设成和当前一样的值"），这个计数应该`+1`；如果目标值和当前值相同、或者Set Feature本身因为值非法被拒绝，计数不应该变化。这是本目录判定"电源状态切换是否真实生效"最硬核的一条校验，比单纯"读回来的值对不对"更可靠 |
| **Throttle（温控降速）** | 固件的自我保护机制：温度超过Warning Temperature阈值（实测约77℃，对应`nvme id-ctrl`里的`wctemp`/`cctemp`——Warning/Critical Composite Temperature Threshold两个规范定义字段）后，固件主动降低写性能来减少发热；读性能理论上不受影响（因为读操作本身发热远小于写）。温度回落到安全范围（脚本里留了余量，取68℃为"确认已恢复正常"的判定线）后，性能应自动恢复到正常水平，不需要人工干预 |
| **Thermal Throttling Status and Count（OCP telemetry字段）** | SMART Log Extended（`0xC0`）里的`thermal_throttling_status_and_counts`字段，包含`CurrentThrottlingStatus`（当前是否在降速中，0/1）和`NumberOfThermalThrottlingEvents`（累计触发次数）——这是OCP Datacenter NVMe SSD规范定义的标准遥测字段，`checkOCPSmartThermalThrottling()`（`Samanea_Lib/TestCase.py`）据此做统一判定：温度`≥77℃`时`CurrentThrottlingStatus`必须是1且计数`+1`，温度明显低于阈值时必须是0且计数不变，`76℃`这个临界点两种结果都能接受（规范允许的模糊区间） |
| **Surprise Removal（意外移除，高温下的更激烈保护）** | 比Throttle更严重的保护级别：温度持续超过一个更高的临界值（脚本注释里写的是`85℃`），固件判断降速已经不足以自保，直接让盘从PCIe总线上"消失"（`ls /dev/nvmeX`都找不到设备）。这种情况下常规的降温已经不能自动恢复，需要人工Hot-Plug（拔插）或者IPMI Power Cycle（整机断电重启）才能救回来 |
| **温度传感器读取（`sfx-status`）** | 本目录几乎所有脚本都用`sudo sfx-status <dev> | grep 'Temperature'`这条命令实时读盘温，这是最基础的现场排查手段——可以回顾[17_CustomerTool_学习指南.md](17_CustomerTool_学习指南.md)里`sfx-status`的Critical Warning章节，`Temperature too high`本身也是Critical Warning里的一个独立告警位，和这里讲的"主动降速"是两个不同层次的机制（一个是性能自保护，一个是健康告警） |

---

## 子分类

| 分类 | 来自目录 | 特征 | 核心测试意图 | 代表脚本 |
| --- | --- | --- | --- | --- |
| 1. 电源状态基础Set/Get | `SysPowerManagement` | `CheckPowerStateAfterReset`/`AfterReboot`/`AfterSystemPF`/`AfterPFGSD` | 随机设置NVMe/DSSD电源状态后，验证各类"扰动"（Reset/Reboot/PF/GSD）前后电源状态值是否符合save语义、功耗是否落在对应档位内 | `SYS_PM_CheckPowerStateAfterReset.py` |
| 2. 电源状态与IO叠加 | `SysPowerManagement` | `ChangePowerStateDuringIO`、`CheckPowerConsumptionInDiffPSWithLongtimeIO` | 后台跑IO的同时随机切换电源状态，验证切换动作本身、切换计数、以及切换后功耗的正确性 | `SYS_PM_ChangePowerStateDuringIO.py` |
| 3. 合法性校验 | `SysPowerManagement` | `SetValueForNVMeAndDSSDPowerState` | 交替设置合法/非法的电源状态值，验证非法值被拒绝且不影响当前状态、不增加切换计数 | `SYS_PM_SetValueForNVMeAndDSSDPowerState.py` |
| 4. 空闲态(Idle)切换 | `SysPowerManagement` | `IdlePowerCheckActiveIdleModeSwitchWithAdminCommand`/`WithGSDPLPReset` | 用随机admin命令/IO/长睡眠让盘退出空闲态，或在空闲态叠加Reboot/IPMI Reset/PF等，验证状态机稳定 | `SYS_PM_IdlePowerCheckActiveIdleModeSwitchWithAdminCommand.py` |
| 5. 高温性能降级基础 | `SysThrottle` | `PerformanceCheckDuringHignTemperture`、`PerformanceDuringHignTemperture`、`ValidationTest` | 用调风扇转速间接控温，验证高温下写性能确实下降、读性能不受影响，同时核对OCP telemetry遥测字段 | `SYS_HT_PerformanceCheckDuringHignTemperture.py` |
| 6. 高温后读行为 | `SysThrottle` | `ReadAfterHighTemperture` | 高温写入后立即切读，验证读路径在刚经历降速的盘上依然数据正确、性能达标 | `SYS_HT_ReadAfterHighTemperture.py` |
| 7. 超高温自我保护与恢复 | `SysThrottle` | `CheckRecoverWayAfterSRByHighTemperature` | 温度推到85℃以上触发Surprise Removal，验证Hot-Plug/IPMI Power Cycle两种手段都能把盘救回正常状态 | `SYS_HT_CheckRecoverWayAfterSRByHighTemperature.py` |
| 8. 温控过程曲线/人工辅助 | `SysThrottle` | `CheckThermalThrottleProcessOfWarningTemperature` | 借助温箱（Chamber）逐档调环境温度，画出温度/性能曲线，人工确认整个降速-恢复过程符合预期 | `SYS_HT_CheckThermalThrottleProcessOfWarningTemperature.py` |

---

## 5 个代表脚本精读

### 1. `SYS_PM_CheckPowerStateAfterReset.py`（`SysPowerManagement`）— 电源状态Set/Get标准套路（建议第一个读）

**一句话：** 先读一次NVMe/DSSD两种电源状态的当前值并核对默认值，然后循环50轮：每轮随机选一个合法电源状态值（NVMe用`0x2`或DSSD用`0xc7`，随机决定要不要带`save`参数）设置进去，发一次`nvme reset`，检查复位后的电源状态值是否符合"带save应保持、不带save应回落到复位前的值"的语义，最后跑一段后台FIO确认实际功耗落在该档位声明的`maxAveragePower`上限内。

**关键步骤：**

```141:161:Samanea_Scripts/SysPowerManagement/SYS_PM_CheckPowerStateAfterReset.py
            # Step 3: Reset the device and check the power management value should be same as the initial value
            self.stepStart()
            expectedMAP = []
            for devNum, devInfo in enumerate(self.devList):
                lastPowerState = f"PS{self.nvmePSValue[devInfo][2]}"
                nvmeInfo=re.search(r"(/dev/nvme\d+)", devInfo).group(1)
                cmdline=f"sudo nvme reset {nvmeInfo}"
                self.systemCmd.sendSystemCmd(cmdline, showLog=True)
                if powerStateType == "nvme":
                    if not saveOperation:
                        targetPowerStateValue = self.nvmePSValue[devInfo][2]     # 不带save,复位后应回落到"saved"值
                        powerState = lastPowerState
                    expectedMAP.append(self.config.testing.validNVMePowerStateMap[powerState]['maxAveragePower'])
                    self.powerManagement.checkPowerStateValue(targetNVMEPowerStateValue=targetPowerStateValue, checkDevNum=devNum, checkDevInfo=devInfo)
```

```163:171:Samanea_Scripts/SysPowerManagement/SYS_PM_CheckPowerStateAfterReset.py
            # Step 4: Check the power consumption with FIO.
            self.stepStart()
            outputFileList = self.fioexe.runBgFIOWithRandomParas(fnList=self.devList, mandatoryArgs=self.fioParasCommon)
            time.sleep(5)
            while any(threadIns.is_alive() for threadIns in self.fioexe.bgFioThreadList):
                self.checkPowerConsumption(devNum=None,expectedMP=expectedMAP)    # 边跑IO边持续核对实测功耗不超过该档位上限
                time.sleep(1)
            self.stepEnd(result=(not any(self.fioexe.fioResultList)))
```

**关键设计点：** `save`参数是理解这个脚本的关键——NVMe Set Feature允许"只改当前值"或"连同保存值一起改"，不带`save`时Controller Reset后应该回落到上一次`save`过的值，而不是回落到出厂默认值。脚本用`self.nvmePSValue[devInfo][2]`（也就是`getCurrentPowerStateValue`返回的"saved"那一位）作为不带save场景下的预期值，这是"电源状态Set Feature save语义"最直接的验证方式。

**调用的命令/API：** `nvme reset <dev>`；`nvme set-feature -f 0x2/0xc7 -v <value> [-s]`（`self.featureList[devNum].setFeature()`封装）；`self.powerManagement.checkPowerStateValue()`；后台FIO+`checkPowerConsumption()`持续采样功耗。

**Pass/Fail 判定：** ①复位后电源状态值不符合save语义预期→`CaseFail`；②后台FIO期间任意一次采样到的功耗超过该电源状态声明的`maxAveragePower`→`CaseFail`。

**如果它 fail 了：**
- 先看是哪一类失败：电源状态值本身不对，还是功耗超限。前者要重点检查是不是`save`语义理解反了（比如带save复位后应该保持刚设的值，不带save才应该回落）
- 如果是功耗超限，现场用`sfx-status`持续观察一段时间的实测功耗曲线，确认是瞬时尖峰（可能是FIO刚启动的短暂冲高，属于正常现象）还是持续性超限（真实的功耗管理问题）
- 检查复位方式——`nvme reset`只是NVMe控制器层复位（回顾[12_SysReset_学习指南.md](12_SysReset_学习指南.md)），不涉及PCIe链路，如果怀疑是更底层的复位方式导致的行为差异，可以对照现场实际使用的复位方式核实
- 确认`self.npss`（该盘支持的电源状态档位数）读取是否正确，如果这个数读错了，后续随机选出的电源状态值范围本身就不对，会导致大量误判

---

### 2. `SYS_PM_ChangePowerStateDuringIO.py`（`SysPowerManagement`）— IO进行中切换电源状态

**一句话：** 起一个跑随机IO模式（含`JESD219`标准工作负载）的后台线程，只要这个线程还活着，就在1~60秒的随机间隔里交替调用`changePowerState(type="nvme")`和`changePowerState(type="dssd")`各切换一次电源状态，每次切换都核对目标值生效、且`Power State Change Count`按预期`+1`。

**关键步骤：**

```140:172:Samanea_Scripts/SysPowerManagement/SYS_PM_ChangePowerStateDuringIO.py
    def changePowerState(self, type="nvme"):
        for devNum, devInfo in enumerate(self.devList):
            self.smartExtendC0.updata(devNum=devNum)
            lastPSCount = self.smartExtendC0.power_state_change_count      # 切换前先记一次基线计数
            powerStateValueList = list(range(self.npssCount[devInfo] + 1))
            self.nvmePSValue[devInfo] = self.powerManagement.getCurrentPowerStateValue(devNum=devNum,
                                                                                       featureId=self.config.testing.nvmePSFeatureId)
            ...
            targetNVMEPowerStateValue = self.getRandomExpectedPowerStateValue(powerStateValueList,
                                                                              currentNVMEPowerStateValue)   # 保证目标值和当前值不同
            targetPowerState = f"PS{targetNVMEPowerStateValue}"
            if type == "nvme":
                    self.featureList[devNum].setFeature(devNum=devNum,
                                                        featureId=self.config.testing.nvmePSFeatureId,
                                                        value=targetNVMEPowerStateValue)
                    self.powerManagement.checkPowerStateValue(targetNVMEPowerStateValue=targetNVMEPowerStateValue)
            else:
                    minValue = self.config.testing.validDSSDPowerStateMap[targetPowerState]["minValue"]
                    maxValue = self.config.testing.validDSSDPowerStateMap[targetPowerState]["maxValue"]
                    targetDSSDPowerStateValue = random.randint(minValue, maxValue)      # DSSD在NVMe档位区间内再随机取一个精确值
                    self.featureList[devNum].setFeature(devNum=devNum,
                                                        featureId=self.config.testing.dssdPSFeatureId,
                                                        value=targetDSSDPowerStateValue)
                    self.powerManagement.checkPowerStateValue(targetDSSDPowerStateValue=targetDSSDPowerStateValue)

            expectedPSCount = lastPSCount + 1
            self.powerManagement.checkPSChangeCount(expectedCount=expectedPSCount, devNum=devNum)    # 必须真的变化了才能+1
```

**关键设计点：** 用`getRandomExpectedPowerStateValue()`主动排除掉"当前值"，保证每次调用都是一次**真实**的电源状态切换——这是为了让`Power State Change Count`的校验有意义：如果随机到的目标值和当前值恰好相同，Set Feature本身不会触发真正的状态迁移，计数不应该增加，这种情况下如果不排除掉，会让"计数必须+1"这条校验变得不可靠。

**调用的命令/API：** `nvme set-feature -f 0x2/0xc7 -v <value>`（不带save，只改当前值）；`SmartLogExtendedC0.updata()`读取`power_state_change_count`。

**Pass/Fail 判定：** ①切换后读回的电源状态值不等于目标值→`CaseFail`；②`Power State Change Count`没有按预期`+1`→`CaseFail`；③后台IO线程本身异常退出。

**如果它 fail 了：**
- 优先看`Power State Change Count`是否符合预期——如果值本身对但计数不对，说明这次切换在协议层面"看起来生效了"，但控制器内部没有把它算作一次真实的状态迁移，这类问题值得单独报告，因为它可能影响后续基于这个计数做统计分析的场景
- 检查IO是否真的在跑（`ps aux | grep fio`），如果IO线程意外提前结束，电源状态切换实际上是在空闲状态下进行的，不代表"IO进行中切换"这个场景被真正覆盖到
- 如果是DSSD电源状态切换失败，注意它的取值范围是"在NVMe标准`PSx`档位对应的区间内再随机选一个精确值"，确认取到的具体数值有没有超出`validDSSDPowerStateMap`里对应档位的`minValue`/`maxValue`边界
- 交替进行NVMe和DSSD两种切换，如果只在其中一种类型下持续失败，把排查范围聚焦到对应的Feature ID（`0x2`或`0xc7`）本身的固件实现上

---

### 3. `SYS_PM_SetValueForNVMeAndDSSDPowerState.py`（`SysPowerManagement`）— 非法值必须被拒绝

**一句话：** 每轮循环先设置一次合法的随机电源状态值（验证生效），再设置一次刻意构造的非法值（`getInvalidNVMePowerStateValue`/`getInvalidDSSDPowerStateValue`按位域规则算出一个超出合法范围的值），验证非法值被拒绝后电源状态**保持不变**、切换计数**不增加**、功耗依然符合切换前那个档位的上限。

**关键步骤：**

```202:216:Samanea_Scripts/SysPowerManagement/SYS_PM_SetValueForNVMeAndDSSDPowerState.py
                featureID, powerStateValue, powerStateType = self.powerManagement.setPowerStateRandomly(checkUpdate=True, npssCount=self.npssCount[devInfo], valid=False)
                self.featureList[devNum].setFeature(devNum=devNum, featureId=featureID,
                                                    value=powerStateValue, checkPass=False, save=saveParameter)   # checkPass=False:预期这条命令本身会被拒绝
                self.logger.info("check the power state and power consumption after a invalid power state value is configured...")
                if powerStateType == "nvme":
                    self.powerManagement.checkPowerStateValue(targetNVMEPowerStateValue=currentPowerStateValue,   # 校验值必须仍是"切换前"的值
                                                              checkDevInfo=devInfo, checkDevNum=devNum)
                else:
                    self.powerManagement.checkPowerStateValue(targetDSSDPowerStateValue=currentDssdPowerStateValue,
                                                              checkDevInfo=devInfo, checkDevNum=devNum)
                # check the power state change count after changing the power state
                expectedPSCount = lastPSCount
                self.logger.info(f"before changing power state, the power state change count is {lastPSCount}")
                self.powerManagement.checkPSChangeCount(expectedCount=expectedPSCount, devNum=devNum)   # 非法值不应导致计数变化
```

**关键设计点：** `getInvalidNVMePowerStateValue()`（`Samanea_Lib/PowerManagement.py`）构造非法值的方式很值得学习——它不是简单地传一个超大数字，而是精确利用Feature `0x2`真实的位域定义：bit0-4是电源状态值本身、bit5-7是"Workload Hint"，构造出的非法值既可能是"电源状态位本身超出`npss`范围"，也可能是"Workload Hint位超出规范允许的0~2范围"，两种非法姿势都要覆盖到，这是"按协议位域构造边界值"的典型手法。

**调用的命令/API：** `nvme set-feature -f 0x2/0xc7 -v <非法值>`（预期返回非0/报错）；`checkPowerStateValue()`；`checkPSChangeCount()`。

**Pass/Fail 判定：** ①非法值设置后电源状态发生了变化（说明校验被绕过了）→`CaseFail`；②非法值设置后切换计数依然增加了→`CaseFail`；③功耗超出切换前档位的上限→`CaseFail`。

**如果它 fail 了：**
- 这类失败本质上是**输入校验缺口**——现场先确认非法值具体是哪一类（电源状态位超范围，还是Workload Hint位超范围），分别用`nvme set-feature`手动重放确认能否稳定复现
- 如果电源状态确实被非法值改变了，检查固件是否只校验了"数值是否在0~255"这种宽泛范围，而没有结合当前盘实际支持的`npss`档位数做校验
- 交叉确认`save`参数（合法/非法两种设置都会随机决定带不带`save`）是否影响了校验逻辑本身——比如是否存在"带save时校验被跳过"这类不对称漏洞
- 如果是DSSD自定义电源状态（`0xc7`）校验失败，注意它的合法范围本身就依赖于"当前对应的NVMe标准档位是哪个"，排查时要先确认非法值构造函数是否使用了正确的当前档位作为基准

---

### 4. `SYS_HT_PerformanceCheckDuringHignTemperture.py`（`SysThrottle`）— 温控降速的核心验证（建议进入`SysThrottle`后第一个读）

**一句话：** 全盘Format后先精确Precondition（随机选顺序或随机模式），起后台FIO（写或读，跑数小时），中途反复把风扇转速调低（`controlFanSpeed`）诱导盘进入高温区间（77~85℃），温度达标后立即比较高温下的IOPS相对精测基线的偏差：**写模式必须明显下降超出容差范围**（`thexpRange`取的是容差下限，意味着"降得越多越符合预期"），**读模式必须依然保持在正常容差范围内**（几乎不受影响），同时全程核对OCP telemetry的`ThermalThrottlingStatus`/`Count`字段，等温度回落到68℃以下再进入下一轮。

**关键步骤：**

```217:231:Samanea_Scripts/SysThrottle/SYS_HT_PerformanceCheckDuringHignTemperture.py
                self.ServerIns.controlFanSpeed(setSpeed=self.startSpeed)
                shouldContinueOuterLoop = True # outer loop for controlFanSpeed ,inner loop for temperature monitoring
                while shouldContinueOuterLoop :
                    if self.ServerIns.controlFanSpeed():
                        startTime = time.time()
                        shouldContinueInnerLoop = True 
                        while shouldContinueInnerLoop : 
                            htNvmeList = self.getHighTempNvmeList()          # 轮询sfx-status温度,判断是否已进入77~85℃区间
                            if htNvmeList:
                                self.logger.info(f"high temperture device:{htNvmeList}")
                                highTempertureNum += 1
                                time.sleep(20) # wait performance degradation
                                shouldContinueOuterLoop = False # exit outer loop
                                break # exit inner loop                            
```

```270:285:Samanea_Scripts/SysThrottle/SYS_HT_PerformanceCheckDuringHignTemperture.py
                        HTmaxValue, HTminValue, HTavgValue = self.perfexe.getMaxMinAvgValue(valueList)
                        self.ServerIns.setFanSpeed(curValue=self.resetSpeed)
                        thresult = True
                        thexpRange = min(self.HTexpRangeList) if "write" in mode else self.expRange
                        self.logger.info("High temperature test of performance: wirte needs to return false,read need to return true.")
                        thresult &= self.perfexe.performanceEvaluate(valueList=valueList, expRange=thexpRange) 
                        if "write" in mode and thresult is True:
                            HTnumFalse += 1        # 写性能"没有明显下降"反而是异常
                        elif "write" in mode and thresult is False:
                            HTnumTrue += 1          # 写性能"确实明显下降"才是符合预期
                        elif "read" in mode and thresult is True:
                            HTnumTrue += 1          # 读性能"保持稳定"才是符合预期
                        elif "read" in mode and thresult is False:
                            HTnumFalse += 1
```

**关键设计点：** `performanceEvaluate()`本来是"性能落在期望容差范围内则返回True"的常规校验函数，这里被反向利用——对写模式故意传一个很小的容差下限`thexpRange`（`min(self.HTexpRangeList)`，即50%这个档位），如果写性能评估结果居然还是`True`（意味着即使拿最严苛的容差衡量，性能都没怎么掉），反而被判定为`HTnumFalse`（不符合"应该降速"的预期）。读懂这种"故意用一个'性能应该差'的期望去验证'确实变差了'"的反向验证思路，是理解温控类脚本的关键。

**调用的命令/API：** `sfx-status <dev> | grep Temperature`（温度轮询）；风扇转速控制（`ServerIns.controlFanSpeed`/`setFanSpeed`，底层通常是IPMI）；`SmartLogExtendedC0`的`thermal_throttling_status_and_counts`；后台FIO+iostat日志画性能曲线。

**Pass/Fail 判定：** ①全部尝试都无法把风扇调低到诱发高温（30分钟内不出现高温设备）→`CaseFail`；②高温下所有盘的写性能都没有明显下降，或读性能明显下降→`CaseFail`；③`checkOCPSmartThermalThrottling`累计错误数`>0`（77℃以上状态位/计数不符合预期）→循环结束后统一`CaseFail`。

**如果它 fail 了：**
- 先确认这次循环到底有没有真的进入高温区间（看日志里`htNvmeList`是否非空），如果始终诱发不出高温，问题可能出在测试环境（机房温度太低、风扇最低转速下降热效果依然太强）而不是盘本身
- 如果确实高温但写性能没降，现场手动执行同样的`sfx-status`温度轮询+跑一段固定写IO对比降速前后的IOPS，确认降速机制本身是否被触发（看`Critical Warning`或`ThermalThrottlingStatus`），如果状态位显示"已降速"但实测IOPS没变化，问题更可能在固件的限速执行环节而不是判断环节
- 如果读性能被误伤（明显下降），这是一个相对少见但优先级较高的问题——正常设计里降速只应该限制写路径，读性能被拖累说明固件的降速策略可能没有区分读写通道
- 核对`checkOCPSmartThermalThrottling`报错具体是在哪个温度点（`76℃`这个临界点两种状态都算通过，如果失败发生在明显高于或低于`76`的温度点，才值得重点关注）

---

### 5. `SYS_HT_CheckRecoverWayAfterSRByHighTemperature.py`（`SysThrottle`）— 超高温Surprise Removal与恢复

**一句话：** 先对测试盘做一次Secure Erase，起一个跑10天量级的`128k_1job_128qd`顺序读写混合IO作为背景负载，把风扇转速直接打到很低（`fanSpeed=10`）让温度持续攀升，一直轮询到盘从`/dev/nvmeX`路径上"消失"（Surprise Removal被触发，说明温度已经超过了比Throttle阈值更高的临界点），然后分别验证两种恢复手段：先做5轮Hot-Plug（人工拔插，脚本用`input()`引导现场操作），再做10轮IPMI Power Cycle（整机远程断电重启），每种手段之后都要确认盘能重新被系统识别、状态正常。

**关键步骤：**

```105:125:Samanea_Scripts/SysThrottle/SYS_HT_CheckRecoverWayAfterSRByHighTemperature.py
    def checkSRTriggered(self, devInfo):
        findNvmeCmd = f"ls {devInfo}"
        timeCount = 0
        timeout = 7200
        self.logger.info("Start waiting to trigger SR...")
        while timeCount < timeout:
            ret, output = self.systemCmd.sendSystemCmd(cmdline=findNvmeCmd, checkRet=False, getStatusOutput=True, showLog=True, disableRepeatInfo=True)
            if ret != 0 :
                self.logger.info(f"test drive {devInfo} has lost!")     # 设备路径找不到了,说明SR已触发
                break
            if timeCount % 60 == 0:
                getTemperatureCmd = "sudo sfx-status %s |grep Temperature|awk '{print $2}'" %devInfo
                ret, temperature = self.systemCmd.sendSystemCmd(getTemperatureCmd, getStatusOutput=True, showLog=True)
                self.logger.info(f"the drive {devInfo} also exist, drive temperature is {temperature}, please wait...")
            timeCount += 1
            time.sleep(1)
        if timeCount == timeout:
            raise SamaneaError.EnvError("the test drive can't trigger SR by high temperature in this environment, please change another environment.")
```

**关键设计点：** 这个脚本把"等待触发Surprise Removal"本身设计成一个最长2小时的轮询循环，而不是假设"调低风扇之后马上就会发生"——高温积累是需要时间的物理过程，脚本每60秒打印一次当前温度方便观察进度；如果2小时内始终没有触发（`timeCount == timeout`），判定为**环境问题**（`EnvError`，不是`CaseFail`）——因为这说明当前测试环境（比如机房温度本来就低、服务器散热设计余量大）根本无法把盘逼到这么高的温度，而不是盘本身的保护机制有问题，这个"区分环境问题和真实功能失败"的判定思路值得注意。

**调用的命令/API：** `nvme format <dev> -s 1`（Secure Erase）；风扇转速控制脚本`fan_speed_control.py -s <speed>`；`ls /dev/nvmeXn1`（判断设备是否存活）；人工`input()`引导的Hot-Plug；`self.pcexe.powerCycle()`（IPMI Power Cycle）。

**Pass/Fail 判定：** ①2小时内始终无法触发Surprise Removal→`EnvError`（环境不满足条件，非盘的功能问题）；②Hot-Plug或Power Cycle之后300秒内盘没有被重新识别→`TimeoutFail`；③恢复后设备状态检查（`devsInfoCheck`）不正常→`CaseFail`。

**如果它 fail 了：**
- 这类失败优先级很高——它验证的是"盘在最极端的高温场景下，至少能通过物理手段（拔插/整机断电）救回来"这条最后的安全网，如果连这个都恢复不了，说明盘可能已经发生了硬件层面的损坏，需要格外谨慎处理现场（保留日志和温度记录，不要贸然继续通电测试）
- 如果是长时间都触发不了SR（`EnvError`），先确认风扇转速命令`fan_speed_control.py`是否真的把转速打下去了、机房本身的环境温度是否偏低，这种情况下应该换一个散热条件更接近极限的测试环境，而不是继续在当前环境里重跑
- 如果是恢复阶段超时，区分是Hot-Plug（人工操作，可能是现场操作时机/插槽接触问题）还是Power Cycle（IPMI通路本身的问题）导致的，两者排查方向完全不同
- 由于该脚本使用`powerCycle`断点续传机制（`self.pcexe.powerCycle(getContFlag=True)`），如果中途异常中断，注意查看`cont`里保存的`testLoop`/`devInfo`，确认续跑时的轮次和设备编号是否正确衔接，避免因为续跑上下文错乱而误判

---

## 推荐精读顺序

| 阶段 | 脚本 | 为什么这么排 |
| --- | --- | --- |
| 1 | `SYS_PM_CheckPowerStateAfterReset.py` | 先吃透"设置电源状态→发扰动→核对save语义→核对功耗"这套`SysPowerManagement`最基础的标准套路 |
| 2 | `SYS_PM_ChangePowerStateDuringIO.py` | 引入`Power State Change Count`这个比"读回来的值对不对"更硬核的校验点，理解IO进行中切换的场景 |
| 3 | `SYS_PM_SetValueForNVMeAndDSSDPowerState.py` | 学习"按协议位域构造非法值"的边界值测试手法，理解合法性校验为什么重要 |
| 4 | `SYS_HT_PerformanceCheckDuringHignTemperture.py` | 进入`SysThrottle`，掌握"写性能应该降、读性能应该稳"这条核心判定逻辑，以及OCP telemetry字段的校验方式 |
| 5 | `SYS_HT_CheckRecoverWayAfterSRByHighTemperature.py` | 认识比Throttle更严重的Surprise Removal保护机制，理解"环境问题"和"功能失败"的判定区分思路，作为温控降速专题的收尾 |

---

## 小结：这个目录教会你什么

读完 `SysPowerManagement` 和 `SysThrottle` 之后，你应该已经能：
- 分清NVMe标准电源状态（Feature `0x2`，`PS0~PSn`，档位越大越省电性能越低）和ScaleFlux私有的DSSD电源状态（Feature `0xc7`，在标准档位区间内做更精细的功耗调节）这两个"看似同一件事、实际是粗细两层控制"的Feature，以及APST（Feature `0x0C`）作为"自动挡"和它们的关系
- 掌握`save`参数的语义——带`save`应在复位/断电后保持，不带`save`应回落到上一次保存的值，这是电源状态Set Feature测试里最容易搞混也最核心的一条规则
- 学会用`Power State Change Count`这个计数器来判断"电源状态是否真的发生了迁移"，比单纯比较"读回来的值和目标值是否相等"更能发现"值对但内部状态机没真正切换"这类隐蔽问题
- 理解温控降速（Throttle）的核心设计目标——牺牲写性能来保护硬件，读性能理论上应该几乎不受影响，以及"写性能该降、读性能该稳"这条反直觉但符合产品设计的判定逻辑
- 认识到高温保护是分级的：`Throttle`（性能降速，可自动恢复）→`Surprise Removal`（设备消失，需要人工拔插或整机断电才能恢复）→再往上可能是不可逆的硬件损坏，级别越高，测试失败后现场处理越要谨慎
- 学会区分"环境无法满足测试前置条件"（比如机房太冷诱发不出高温，应判`EnvError`换环境）和"盘本身功能确实异常"（应判`CaseFail`）这两类完全不同的失败，这个判定思路在几乎所有依赖外部环境条件（温度、风扇、机房）的测试里都通用
- 巩固`sfx-status`的温度字段和`SmartLogExtendedC0`（Log Page `0xC0`）的`thermal_throttling_status_and_counts`遥测字段这两个现场排查温控问题最常用的信息来源，串联起[17_CustomerTool_学习指南.md](17_CustomerTool_学习指南.md)里关于Critical Warning的相关知识
