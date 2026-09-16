# `Samanea_Scripts/T3JQT/` 学习指南

## 这个目录测的是什么

`T3JQT` 是一套**腾讯（Tencent）官方定义的SSD验收测试规范**在Samanea框架里的落地实现，共38个脚本，命名格式统一为`T_SSD_<Function|Reliability|Compatibility>_<两位序号>_<英文描述>.py`（如`T_SSD_Function_01_SystemIdentifyTest.py`、`T_SSD_Reliability_09_PLPCapacitorFailTest.py`）。代码里没有直接写出"JQT"三个字母的官方全称展开，但从每个脚本docstring里那个雷打不动的`<T3JQT>`结构化区块——**用例编号、用例名称、测试目的、测试策略、最小样本量要求、测试步骤、通过标准**——可以确定：这不是ScaleFlux内部自己设计的测试项，而是**把客户（腾讯）验收文档里的一条条测试用例，逐条原文誊抄进脚本注释、再用代码实现自动化**。换句话说，读这个目录里任何一个脚本，你读到的中文段落基本等价于直接在读腾讯的验收标准文档原文。

和已经写过的[T3Case学习指南](31_T3Case_学习指南.md)（如果那篇还没写完，正常点链接即可）对比，两者命名习惯和组织方式明显不同：`T3Case`用纯数字编号+内部缩写拼英文名（如`037_MT_OSFileSystemTestBootByBIOS.py`，`MT`是内部模块缩写，含义需要查内部对照表才知道），更像是ScaleFlux工程师自己按内部体系编号写的用例集；而`T3JQT`用`Function`/`Reliability`/`Compatibility`三个一看就懂的英文分类词打头、后面跟完整的英文功能描述，编号直接对应客户文档里的`用例编号`字段（比如脚本`T_SSD_Function_01_SystemIdentifyTest.py`对应文档编号`T_SSD_Function_01`）——这种命名是"给客户/审计方看也一眼能对上号"的写法，体现出这套用例集的**交付属性**：每一个脚本本质上是"这一条客户验收条款，我们已经用自动化脚本跑通了"的证明材料。

和`SysFIO`/`SysReset`/`SysTCG`这些按"盘的某个具体特性"划分的目录相比，`T3JQT`的测试粒度明显更粗、更偏"整机验收视角"：它不深挖某个特性内部的边界值和状态机细节（那是`SysXXX`系列的活），而是站在"腾讯数据中心真实把这块盘装进服务器跑起来"的角度，验证一批更贴近客户直观体验的通过标准——比如"格式化时间不超过30秒""FW升级时IOPS跌落超过20%的时长不超过3秒""在腾讯官方OS列表的每个版本上上下电10次都能识别"。这些标准的数字往往不是SSD协议规定的，而是**腾讯根据自己数据中心的运维SLA反推出来的**，这是读这个目录时最需要建立的认知：**看到一个具体的阈值（30秒、3秒、20%），先别急着找协议依据，很可能它就是客户合同/验收文档里写死的数字**。

## 前置概念：编号与分类体系

| 术语 | 含义 |
| --- | --- |
| **`T_SSD_<Category>_<NN>_<Name>.py`（命名规则）** | `Category`只有三种取值：`Function`（功能类，28个）、`Reliability`（可靠性类，8个）、`Reliability`用数字`01/02/03/04/05/09/10/11`（06-08未出现，说明客户文档编号本身有跳号，不是脚本缺失）、`Compatibility`（兼容性类，2个）。`NN`直接对应`<T3JQT>`区块里的`用例编号`（如`T_SSD_Function_01`），改代码时不能随意改这个序号，否则和客户文档的对应关系就断了 |
| **`<T3JQT>`结构化区块（客户验收条款原文）** | 每个脚本docstring末尾都有这一段，字段固定：`用例编号`/`用例名称`/`测试目的`/`测试策略`/`最小样本量要求`/`测试步骤`/`通过标准`。这是**从客户文档直接摘抄**的内容，读一个新脚本时，先读这一段而不是先看代码——它比代码注释更权威、更接近"这条测试到底要验证什么" |
| **测试策略：新部件引入 vs 新FW引入** | 几乎每条`测试策略`都会区分这两种触发场景：**新部件首次引入**（一款新盘型号第一次要交付给腾讯，需要跑一遍完整的验收全集，往往轮次要求更高，比如`T_SSD_Reliability_02`要求1000轮）；**新FW引入**（老部件升级了一个新固件版本，只需要重跑和这次FW改动相关的用例，轮次通常减半甚至可以不覆盖，比如`T_SSD_Function_11`的FW升降级测试反而是"新部件首次引入无需覆盖，新FW引入需覆盖"——因为这条用例本身就是为了验证FW本身的健壮性）。读脚本时留意这个区分，能帮你判断"这条用例的验证重点到底是盘的通用能力，还是这次FW改动的针对性验证" |
| **最小样本量要求** | 客户文档里明确规定这条用例至少要跑几片/几台样品才算通过验收（`3片`、`单台服务器满配`、`覆盖所有待测样品`等），这是脚本之外、需要人工在测试计划层面保证的约束，脚本本身不会去检查"你是不是真的测了3片" |
| **`LEVEL`（Basic/Stress）+ `RESOURCE`（Server/Manual）** | 复用自其它目录同名概念：`LEVEL=Stress`的用例（如各类`SystemXXXPowerCycleWithIOAndAdminCommandTest`）循环轮次动辄成百上千、耗时以"天"计；`RESOURCE`里出现`Manual`（如`T_SSD_Function_01`的BIOS截图确认步骤、`T_SSD_Compatibility_01`的OS切换步骤）代表这一步需要人工介入，脚本里对应位置往往能看到被注释掉的`self.getUsrInput(...)`——这是这个目录一个常见现象：**很多用例是"半自动"的，关键的人工确认环节在当前版本里被跳过或简化成了自动pass**，读代码时留意这类被注释的人工交互，不要误以为是遗漏 |
| **`checkTotalErrCInfo` + `checkDmesgLog`（异常检查两件套）** | 几乎贯穿本目录所有涉及压力/复位/断电的脚本：前者检查SSD smart log/smart log add里的各类错误计数是否有新增，后者检查`dmesg`里是否有异常关键字。这两个检查的组合，是`Reliability`类用例判定"重启/复位/热插拔之后盘有没有暗中出问题"的标准手段 |
| **`PowerCycle.powerCycle(cont=...)` 断点续测机制** | 涉及系统重启/断电的用例（`SystemReboot`/`SystemDCPowerCycle`/`SystemACPowerCycle`/`NVMeReset`/`DiskHotPlug`/`Compatibility_01`/`Compatibility_02`）都用这套机制：执行断电前把还需要记住的状态（当前第几轮、检查点数据）打包进`cont`字典传给`powerCycle()`，脚本进程会在系统重启后**从头重新执行、但跳过已完成的步骤**，靠`getContFlag=True`读回`cont`恢复上下文继续跑。这套模式已经在[SystemPF学习指南](06_SystemPF_学习指南.md)详细讲过，本目录是它的大量重复应用场景 |
| **VU命令故障注入（`SpecStruct.injectCapFail`等）** | `T_SSD_Reliability_09_PLPCapacitorFailTest.py`用到的`setCapTestInterval`/`injectCapFail`都是通过Vendor Unique命令通道模拟硬件故障（PLP电容失效），这是"软件模拟硬件坏了"的标准手段，和[CustomerTool学习指南](17_CustomerTool_学习指南.md)里`sfx-status`章节提到的Critical Warning告警位注入是同一套思路的另一个应用 |
| **兼容性矩阵（OS版本/内核参数）** | `Compatibility`类目前只有2个脚本，但代表了两种不同维度的兼容性验证：`T_SSD_Compatibility_01`验证**操作系统/内核版本矩阵**（TencentOS Server多个版本+对应内核），`T_SSD_Compatibility_02`验证**内核引导参数矩阵**（`pci=pcie_bus_perf`等PCIe协商相关参数）。两者共同点是都要"改一个环境变量→重启生效→跑一遍基础验证→换下一个组合"，循环体的骨架高度相似 |

---

## 子分类

| 分类 | 特征 | 核心测试意图 | 代表脚本 |
| --- | --- | --- | --- |
| Function-1 基础识别/外观 | `SystemIdentifyTest`、`DiskLEDVerification`、`DiskPCIeInfoVerification` | 验证盘在BIOS/OS下能被正常识别，SN/PN/FW/容量与产品手册一致，指示灯状态正常 | `T_SSD_Function_01_SystemIdentifyTest.py` |
| Function-2 NVMe协议信息一致性 | `NVMeIdentifyControllerInfoVerification`、`NVMeIdentifyNamespaceInfoVerification`、`NVMeControllerCapabilitiesRegisterInfoVerification`、`NVMeSmartLogInfoVerify`、`UserCapacitiesVerification` | 验证`nvme id-ctrl`/`id-ns`/寄存器/smart-log等标准协议信息字段与产品手册宣称完全一致 | `T_SSD_Function_05_NVMeIdentifyControllerInfoVerification.py` |
| Function-3 分区/文件系统/容量调整 | `CreatePartitionAndMakeFSFunctionTest`、`UserCapacitiesModifyTest` | 验证标准分区工具(fdisk)+主流文件系统(EXT4/XFS)可用，以及通过标准nvme指令调整OP(Over-Provisioning)容量的范围 | `T_SSD_Function_10_CreatePartitionAndMakeFSFunctionTest.py` |
| Function-4 FW升级降级健壮性 | `FWUpgradeAndDowngradeWithIOTest`、`FWUpdateWithSuddenPoweroff`、`FWUpdateWithInvalidBinFile` | 验证带IO压力下FW热升降级的可靠性/数据一致性/性能跌落幅度，以及异常场景（掉电、无效固件文件）下的健壮性 | `T_SSD_Function_11_FWUpgradeAndDowngradeWithIOTest.py` |
| Function-5 自检功能 | `ShortDSTFunctionTest`、`ExtendedDSTFunctionTest` | 验证Short/Extended Device Self Test功能可用性和执行耗时 | `T_SSD_Function_14_ShortDSTFunctionTest.py` |
| Function-6 核心NVMe管理命令 | `NVMeFormatFunctionTest`、`NVMeTrimFunctionTest`、`NVMeTrimWithSystemDCPowerCycleTest`、`NVMeFormatWithSystemDCPowerCycleTest` | 验证Format/Trim命令本身的有效性、执行耗时基线，以及命令执行过程中遭遇断电的健壮性 | `T_SSD_Function_17_NVMeFormatFunctionTest.py` |
| Function-7 高级/私有特性验证 | `TimeToReadyVerification`、`MultiNamespaceFunctionTest`、`VendorSpecificSmartLogAdditionalVerification`、`SlowIOStatisticFunctionVerification`、`LatencyTrackerFunctionVerification`、`WriteUncorrectableFunctionTest`、`VPDReadFunctionTest` | 验证初始化耗时、多命名空间、私有SMART字段、慢IO统计、延迟分桶统计、Write Uncorrectable、VPD等定制/扩展特性 | `T_SSD_Function_26_LatencyTrackerFunctionVerification.py` |
| Function-8 平台特性对接 | `NVMeMIOverSMBUSTest`、`VROCFunctionTest` | 验证通过SMBUS执行NVMe-MI命令集、以及基于Intel VROC组建软RAID(raid1/raid5)的可用性 | `T_SSD_Function_30_VROCFunctionTest.py` |
| Reliability-1 系统级复位/断电+IO+Admin叠加压力 | `SystemRebootWithIOAndAdminCommandTest`、`SystemDCPowerCycleWithIOAndAdminCommandTest`、`SystemACPowerCycleWithIOAndAdminCommandTest`、`NVMeResetWithIOAndAdminCommandTest`、`DiskHotPlugWithIOAndAdminCommandTest` | 大压力对齐/非对齐IO+高频nvme管理命令背景下，反复执行重启/DC冷断电/AC冷断电/NVMe复位/热插拔，验证识别、PCIe链路、smart log、dmesg、数据完整性(MD5)均不受影响 | `T_SSD_Reliability_02_SystemDCPowerCycleWithIOAndAdminCommandTest.py` |
| Reliability-2 故障注入 | `PLPCapacitorFailTest` | 模拟PLP备电电容失效，验证盘进入正确的保护状态（read only）且SMART告警位正确置位 | `T_SSD_Reliability_09_PLPCapacitorFailTest.py` |
| Reliability-3 性能/可靠性指标 | `WriteAmplificationTest`、`DiskThermalThrottlingTest` | 验证不同写压力模型下的写放大系数、以及高温场景下的降速保护表现 | `T_SSD_Reliability_10_WriteAmplificationTest.py` |
| Compatibility-1 操作系统兼容性 | `TencentOSCompatibilityTest` | 验证盘在腾讯官方指定的多个TencentOS Server版本/内核上均能正常识别、跑FIO | `T_SSD_Compatibility_01_TencentOSCompatibilityTest.py` |
| Compatibility-2 内核引导参数兼容性 | `PCIeMPSAndMRRSCompatibilityTest` | 验证在不同PCIe相关内核引导参数(`pcie_bus_perf`/`tune_off`/`safe`/`peer2peer`)组合下，链路协商参数和FIO均正常 | `T_SSD_Compatibility_02_PCIeMPSAndMRRSCompatibilityTest.py` |

---

## 5个代表脚本精读

### 1. `T_SSD_Function_01_SystemIdentifyTest.py` — 最基础的识别验证（建议第一个读）

**一句话：** 这是`T3JQT`里最短、最简单的一个脚本，核心只做一件事——遍历所有待测盘，用`nvme cli`读出SN/PN/FW/容量四项关键身份信息并打印出来，配合人工在BIOS界面截图，人工确认两边信息一致；是理解本目录"客户验收条款直接对应脚本步骤"这一范式最直接的入门样例。

**关键步骤：**

```118:123:Samanea_Scripts/T3JQT/T_SSD_Function_01_SystemIdentifyTest.py
                self.logger.info(f"Start query [ {devInfo} ] by nvme cli".center(100, "="))
                identifyValues = SpecStruct.IdfyCtrl(testCase=self, devNum=devNum, update=True)
                devSN = identifyValues.sn.decode().rstrip(' ')
                devPN = SpecStruct.SmartLogExtendedC2(testCase=self, devNum=devNum, update=True).opn.decode("utf-8")
                devFW = identifyValues.fr.decode()
                devCap = self.capacity(devNum=devNum)
```

**调用的命令/API：** `SpecStruct.IdfyCtrl`（封装`nvme id-ctrl`，解析出`sn`/`fr`等字段）；`SpecStruct.SmartLogExtendedC2`（封装私有扩展SMART日志C2h页，解析出`opn`即Product Number）；`self.capacity()`（框架封装的容量查询）。

**Pass/Fail 判定：** 这个脚本的Step 1和Step 3原本设计成需要人工输入确认（代码里能看到被注释掉的`self.getUsrInput(...)`），当前版本里这两步都直接`self.stepEnd()`放行，**真正的判定其实落在了"人工看打印出来的SN/PN/FW/容量，和产品手册/腾讯提供清单去对"这一步**，脚本本身不做自动比对。

**如果它 fail 了：**
- 先确认是不是Step 2本身就抛异常了（比如`IdfyCtrl`或`SmartLogExtendedC2`查询失败）——这种情况说明盘在OS下没被正常识别或者私有扩展日志页不支持，优先级最高，需要先解决识别问题
- 如果Step 2正常跑完但人工核对时发现信息不一致，现场直接执行`nvme id-ctrl <dev>`和`nvme -intel smart-log-add <dev>`（或对应厂商扩展命令）手动核对，确认是显示的问题还是盘本身写入的身份信息就是错的
- 检查BIOS里的截图信息来源——有些服务器BIOS展示的PCIe设备信息晚于OS加载, 需要确认截图是在盘完全初始化完成后拍的，不要把BIOS早期探测阶段的不完整信息当成异常

---

### 2. `T_SSD_Function_17_NVMeFormatFunctionTest.py` — 核心NVMe管理命令+性能双重验证

**一句话：** 先对盘做4小时随机写把盘"用旧"，再在起始/中部/末尾扇区各写入1000个已知内容（`5A5A`）的扇区做标记，然后对3块样品分别执行`nvme format --ses=0/1/2`并要求30秒内完成，格式化后读回刚才标记的扇区确认数据确实被清零/加密覆盖（不再是`5A5A`），最后再跑一轮随机写确认IOPS能恢复到空盘水平——一个脚本里同时验证了Format的**有效性（数据真的被清除了）**、**耗时基线**和**对后续性能的影响**。

**关键步骤：**

```166:180:Samanea_Scripts/T3JQT/T_SSD_Function_17_NVMeFormatFunctionTest.py
            self.logger.info("Step%s: Send Nvme Format with ses=0, 1, 2 and Check format time" % self.insideTestStep)
            dicts = dict(zip(self.devList, formatList))
            for dev, ses in dicts.items():
                AESstate = self.getCurrentAESMode(devInfo=dev, showLog=True)
                stime = time.time()
                cmd = "sudo nvme format %s --ses=%s -f "%(dev, ses)
                if not AESstate and ses == 2:
                    self.logger.info("Current AES is OFF，format -s 2 return INVALID_FIELD")
                    self.systemCmd.sendSystemCmd(cmdline=cmd, raiseFlag=False)
                else:
                    self.systemCmd.sendSystemCmd(cmdline=cmd)
                take_time = time.time() - stime
                self.logger.info("Nvme Format with ses%s time: %s" % (ses, take_time))
                if take_time > 30:
                    raise Exception("Format taks more than 30 secons to finish.")
```

**关键设计点：** 注意`ses=2`（Crypto Erase，加密擦除）分支有一个特判——如果盘当前AES加密处于关闭状态，`format -s 2`预期会直接返回`INVALID_FIELD`错误，脚本此时把`raiseFlag`设为`False`不让这次"预期内的报错"打断测试。读这类代码要留意：**并不是所有的命令报错都代表测试失败，有些报错本身就是通过标准的一部分**（`通过标准`里也写了"执行format -s 2的样品...均不能是5A5A"，隐含了ses=2在AES关闭时不生效这个前提）。

**Pass/Fail 判定：** 任意一次format耗时超过30秒，判失败（代码里直接`raise Exception`，不是`SamaneaError.CaseFail`，注意这个脚本里异常类型用得不完全统一）；格式化后两次读取标记扇区数据不是全`0`或全`1`（即仍残留`5A5A`或出现乱码但预期非乱码），判失败；格式化后随机写IOPS未恢复到空盘水平，走`performanceEvaluate`比对，判失败。

**如果它 fail 了：**
- 先看是耗时超标还是数据校验失败还是性能不达标，三类问题的排查方向完全不同——耗时问题要看是不是ses参数或盘的GC状态导致format本身变慢；数据校验失败要重点怀疑Format命令本身没有真正执行清除逻辑；性能不达标要结合`performanceEvaluate`的详细偏差百分比看是不是刚格式化完的GC/映射表重建还没完成
- 现场手动单独跑一次`sudo nvme format <dev> --ses=1 -f`并用`time`命令包一层，确认是否稳定复现超时，排除脚本本身多线程/环境噪音干扰的可能
- 如果是数据残留问题（`od -x`打出来的不是全0/全1），检查当时盘的AES加密开关状态，结合`self.getCurrentAESMode()`的返回值，确认这次failure是不是命中了ses=2+AES关闭这个已知的特殊分支组合，避免误判为新bug

---

### 3. `T_SSD_Reliability_02_SystemDCPowerCycleWithIOAndAdminCommandTest.py` — 系统级压力+断电叠加的标准范式

**一句话：** 在两个分区上分别跑"后台大文件MD5基线"和"高压力4k/5k随机混合读写"，同时另开一个线程每5秒轮询发一批常用`nvme`管理命令（`id-ctrl`/`id-ns`/`smart-log`/`fw-log`等）制造管理面压力，FIO跑满60秒后立即对整机发DC冷断电重启命令，重启恢复后检查所有槽位盘是否正常识别、PCIe链路是否降速/降位宽、smart log/dmesg是否有新异常，如此循环上千次（小块IO 500次+大块IO 500次），全部跑完后再校验最初写入的100G文件MD5是否与断电前一致——这是本目录里循环规模最大、最接近腾讯数据中心真实"整机反复断电重启"场景的用例。

**关键步骤：**

```289:302:Samanea_Scripts/T3JQT/T_SSD_Reliability_02_SystemDCPowerCycleWithIOAndAdminCommandTest.py
                threadIns = TestBase.SamaneaThread(target=self.sendBgNVMeCmd)
                threadIns.setDaemon(True)
                threadIns.start()
                self.stepEnd(result=threadIns.is_alive())

                # Step 7: Send DC power cycle command after the FIO runs for 60s
                self.stepStart()
                time.sleep(60)
                if not self.checkBgResults():
                    raise SamaneaError.CaseFail("Background test failed!!! Please check the log!!!")
                self.logger.info("Background test status is ok. Start DC power cycle system")
                cont = {"testLoop": self.testLoop, "insideStepId": self.insideStepId, "checkPoints": checkPoints}
                self.systemCmd.sendSystemCmd("sudo sync", showLog=True)
                self.pcexe.powerCycle(cont=cont)
```

**关键设计点：** 背景nvme命令轮询线程（`sendBgNVMeCmd`）里特别把`admin-passthru`这条命令从"报错即判失败"的名单里排除（`and "admin-passthru" not in nvmeCmd`）——因为这条命令本身发的是Opcode`0xff`这种边界测试性质的命令，预期就有可能报错，不能和其它常规查询命令一视同仁。这提醒我们：**背景压力线程里混杂的多条命令，不能假设它们的"正常返回"标准是统一的**，读代码要留意这类差异化处理。

**Pass/Fail 判定：** 断电重启后任一盘识别信息变化、PCIe链路速率/位宽降级、smart log/dmesg出现异常关键字，判失败；断电前后台FIO或nvme命令线程本身已经失败（`checkBgResults()`返回False），直接在触发断电前就先判失败，不会带着"背景压力本来就已经不健康"的状态去做断电测试；全部循环跑完后MD5不一致，判失败。

**如果它 fail 了：**
- 先定位失败发生在哪一层：是`checkBgResults()`在断电前就报了背景FIO/nvme命令失败（说明问题和断电无关，是纯IO压力或管理面压力本身触发的），还是断电恢复后的`checkSSDInfo`检查不通过（说明问题和断电/复位这个动作本身相关）——这两类问题的排查方向完全不同
- 如果是PCIe链路降速/降位宽，现场执行`sudo lspci -vvv -s <bus_id>`核对当前速率位宽，同时检查服务器BIOS的PCIe插槽设置和线缆连接，这类问题往往和平台侧（主板/背板/Riser卡）而非SSD本身相关
- 如果是MD5最终不一致，先确认是在哪一轮循环之后开始出现差异（如果日志/checkpoint里能定位），再结合当时那一轮的smart log/dmesg快照回溯，看是否与某一次具体的断电事件对应得上

---

### 4. `T_SSD_Reliability_09_PLPCapacitorFailTest.py` — 故障注入验证保护机制

**一句话：** 通过VU命令人为模拟PLP（Power Loss Protection）备电电容失效，验证盘能否正确识别这一硬件故障并进入`SMP_STATE_READONLY`（只读保护）状态、SMART Critical Warning的bit4是否被正确置位，最后确认在这个受限状态下对盘发起的4K随机写确实会报错（因为只读保护应该拒绝写入）——这是本目录里少数几个**主动制造硬件故障场景**而非"叠加系统操作"的可靠性用例，代表的是"坏了之后表现是否符合预期"这一类测试思路。

**关键步骤：**

```93:107:Samanea_Scripts/T3JQT/T_SSD_Reliability_09_PLPCapacitorFailTest.py
            self.logger.info(f"Step{self.insideTestStep}: Set capacitance test interval")
            # self.vuexe.setCapTestInterval(interval_s=3, devNum=devNum)
            SpecStruct.setCapTestInterval(dev=devInfo, interval_s=3, testCase=self)
            
            self.logger.info(f"Step{self.insideTestStep}: Set broken capacitor via vu")
            # self.vuexe.injectCapFail(cap_fail_flag=1, devNum=devNum)
            SpecStruct.injectCapFail(dev=devInfo, cap_fail_flag=1, testCase=self)
            time.sleep(30)
            
            self.logger.info(f"Step{self.insideTestStep}: Check the devices status, expect: readOnly")
            # state = self.vuexe.getSmpState(devNum=devNum).state
            state = SpecStruct.GetSmpState(devInfo=devInfo).state
            if state != self.smp_state.SMP_STATE_READONLY.value:
                raise SamaneaError.CaseFail(
                    f"Unexpected disk status, please FW check!!!, Current device status: {self.smp_state(state).name}, expect status: SMP_STATE_READONLY")
```

**关键设计点：** 故障注入之后紧跟一个`time.sleep(30)`——固件从"收到故障信号"到"完成状态切换、真正进入readOnly"不是瞬时的，需要给盘留出反应时间，这个30秒是经验值。如果以后要修改这个等待时间，需要结合具体固件的故障响应设计来定，不能随意缩短。另外这个脚本里发起随机写之后用`try/except`包裹、**期望捕获到异常才算通过**（`err_flag`的逻辑是反过来的：抓到异常=测试通过，没抓到异常=测试失败），读这类"期望报错"的用例代码时要格外注意这种反向判定逻辑，不要看到`except`分支就误以为是"兜底容错"。

**Pass/Fail 判定：** 故障注入30秒后设备状态不是`SMP_STATE_READONLY`，判失败；SMART Critical Warning的bit4没有置1，判失败；进入readOnly状态后对盘的4K随机写居然没有报错（说明只读保护没有真正生效），判失败。

**如果它 fail 了：**
- 这类失败优先级很高——它验证的是PLP电容失效后的最后一道保护机制，直接关系到断电时数据是否能被正确保护，一旦这条保护链路不可靠，意味着真实电容失效时数据完整性无法保证
- 先确认卡在哪一步：状态没切到readOnly（现场手动执行故障注入VU命令后，用工具轮询状态变化过程，确认是没切换还是切换了但耗时超过30秒——如果是后者，本质是这个固定sleep时间需要跟着新FW的响应速度调整）、还是状态切了但Critical Warning bit4没置位（说明状态机和SMART上报这两块逻辑不同步，是一个更细节的FW bug）、还是保护状态下写入依然成功（这是最严重的情况，说明只读保护形同虚设）
- 排查完成后一定要执行脚本末尾的`clearCardByMat`环境恢复逻辑（或手动执行等效的清故障注入操作），确认盘真的恢复正常，避免故障注入状态残留影响后续测试

---

### 5. `T_SSD_Compatibility_02_PCIeMPSAndMRRSCompatibilityTest.py` — 内核参数兼容性矩阵

**一句话：** 依次给内核引导参数加入`pci=pcie_bus_perf`、`pci=pcie_bus_tune_off`、`pci=pcie_bus_safe`、`pcie=pcie_bus_peer2peer`四种PCIe链路协商相关参数（每次改完`grub.cfg`都要重启生效），每种参数生效后都查一次当前的`MaxReadReq`（Max Read Request Size）和`MaxPayload`（Max Payload Size），再跑一轮128k大块随机读写压力，确认SSD smart log/dmesg都正常——验证的是"客户在不同内核调优场景下，SSD的PCIe链路协商都不会出问题"。

**关键步骤：**

```128:141:Samanea_Scripts/T3JQT/T_SSD_Compatibility_02_PCIeMPSAndMRRSCompatibilityTest.py
                self.logger.info(f"Step{loop}-{self.insideTestStep} - {devNum}: Get PCIE bus id")
                cmdLine = f"sudo ls -l /sys/class/block/|grep {disk}|cut -d '/' -f 6"
                bus_id = self.systemCmd.sendSystemCmd(cmdLine, showLog=True, stdout=True).strip()

                self.logger.info(f"Step{loop}-{self.insideTestStep} - {devNum}: Get max read request size")
                cmdLine = "sudo lspci -s %s -vvv |grep -i MaxReadReq|awk '{print $5}'" % bus_id
                afterMaxReadReq = self.systemCmd.sendSystemCmd(cmdLine, showLog=True, stdout=True).strip()

                self.logger.info(f"Step{loop}-{self.insideTestStep} - {devNum}: Get max payload size")
                cmdLine = "lspci -s %s -vvv |grep -i MaxReadReq |grep -i MaxPayload| awk -F 'MaxPayload' '{print $2}'| awk '{print $1}'" % bus_id
                afterMaxPayload = self.systemCmd.sendSystemCmd(cmdLine, showLog=True, stdout=True).strip()
                self.logger.info(
                    f"devNum: {devNum}, afterMaxReadReq: {afterMaxReadReq}, afterMaxPayload: {afterMaxPayload}")
                current_list.append([afterMaxReadReq, afterMaxPayload])
```

**关键设计点：** 这个脚本的循环体依赖`PowerCycle`断点续测机制（`cont`字典里存了`loop`/`devNums`/`check_list`），因为改内核参数必须重启才能生效，属于典型的"跨断电续测"场景，和[SystemPF学习指南](06_SystemPF_学习指南.md)里讲的断点续测思路完全一致，只是这里触发重启的原因不是故意做断电测试，而是**内核参数生效的必要条件**——同一套续测机制，被用在了完全不同性质（可靠性 vs 兼容性）的测试目的上，说明这套机制本身是目录无关的通用基础设施。另外脚本里对比"改参数前后`MaxReadReq`/`MaxPayload`是否变化"时，只是记日志（`self.logger.error`），并没有真正`raise`导致失败——这是一个值得留意的点：目前的代码实现里，这两个字段值变化本身**不会**让用例判失败，真正的失败判定落在后面的FIO+smart log+dmesg检查上。

**Pass/Fail 判定：** `grub.cfg`参数没有生效（`/proc/cmdline`里查不到对应字符串）判失败；FIO大块随机读写期间出现报错、或smart log/dmesg检查不通过，判失败。`MaxReadReq`/`MaxPayload`前后值不一致目前只记录日志不触发失败（潜在的判定逻辑宽松点，读代码时需要留意，如果你怀疑这是遗漏，可以和团队确认）。

**如果它 fail 了：**
- 先确认是哪一类失败：参数没生效（现场手动执行`sudo grubby --update-kernel=ALL --args=<参数>`后检查`cat /proc/cmdline`，排除是不是`grub2-mkconfig`那一步在当前系统的UEFI/BIOS启动模式下路径不对，代码里有针对CentOS/RedHat做区分处理，其它发行版可能需要额外适配）、还是参数生效了但FIO/smart log检查失败
- 如果是链路参数（`MaxReadReq`/`MaxPayload`）本身的问题，现场手动执行`lspci -s <bus_id> -vvv`查看完整的PCIe Capability信息，结合具体是哪一个内核参数组合触发的，判断是内核行为还是SSD侧PCIe配置空间响应有问题
- 排查完成后务必检查环境恢复是否完整执行（脚本会在每轮结束`grubby --remove-args`+重新生成`grub.cfg`），避免上一次失败遗留的内核参数影响下一次测试甚至污染其它无关测试的环境

---

## 推荐精读顺序

| 阶段 | 类别 | 建议脚本 | 为什么这么排 |
| --- | --- | --- | --- |
| 1 | 基础识别 | `T_SSD_Function_01_SystemIdentifyTest.py` | 全目录最短的脚本，先熟悉`<T3JQT>`结构化区块和"客户验收条款→脚本步骤"的一一对应关系，建立整体认知框架 |
| 2 | NVMe协议信息一致性 | `T_SSD_Function_08_NVMeSmartLogInfoVerify.py` | 巩固标准nvme cli工具的基础用法，这是后续几乎所有脚本背景检查（smart log）依赖的基础 |
| 3 | 核心NVMe管理命令 | `T_SSD_Function_17_NVMeFormatFunctionTest.py` | 学习"命令有效性+耗时基线+性能影响"三合一的验证思路，同时接触本目录常见的性能评估工具链(`Performance.performanceEvaluate`) |
| 4 | 系统级压力+断电 | `T_SSD_Reliability_02_SystemDCPowerCycleWithIOAndAdminCommandTest.py` | 掌握本目录规模最大、最典型的"大压力IO+管理命令+断电续测"标准范式，理解`PowerCycle`断点续测机制 |
| 5 | 故障注入 | `T_SSD_Reliability_09_PLPCapacitorFailTest.py` | 转换视角，学习"主动制造硬件故障→验证保护机制是否生效"这一类可靠性思路，注意"期望报错才算通过"的反向判定逻辑 |
| 6 | 兼容性矩阵 | `T_SSD_Compatibility_02_PCIeMPSAndMRRSCompatibilityTest.py` | 收尾，理解兼容性类用例"改环境配置→重启生效→跑基础验证→换下一个组合"的通用骨架，以及断点续测机制在非断电测试场景下的复用 |

---

## 小结：这个目录教会你什么

读完`T3JQT`之后，你应该已经能：
- 理解这个目录的特殊定位——它不是ScaleFlux内部按SSD特性划分的测试集，而是**腾讯官方验收文档的可执行版本**，每个脚本的`<T3JQT>`区块就是客户验收条款原文，遇到具体的通过标准数字（30秒、3秒、20%），先意识到这很可能是客户合同要求而非协议规定
- 掌握`Function`/`Reliability`/`Compatibility`三分类的核心区别：`Function`验证盘的功能特性本身是否正确、`Reliability`验证在系统级操作（重启/断电/复位/热插拔/故障）反复冲击下盘是否依然可靠、`Compatibility`验证盘在客户实际部署的OS/内核参数矩阵下都能正常工作
- 学会区分"新部件首次引入"和"新FW引入"两种测试策略触发场景，理解为什么同一个脚本在不同场景下的执行轮次要求会不一样
- 巩固`checkTotalErrCInfo`+`checkDmesgLog`这套"系统级操作之后必查"的标准检查组合，以及`PowerCycle.powerCycle(cont=...)`断点续测机制在断电类和非断电类（如改内核参数需要重启生效）场景下的通用复用
- 认识到本目录不少用例设计上带有"半自动"性质——关键人工确认步骤(`getUsrInput`)在当前代码里往往被注释掉直接放行，读代码时要能分辨哪些判定其实还依赖人工核对，不要误以为脚本已经做到完全自动化闭环
- 学会识别"期望报错才算通过"这类反向判定逻辑（如PLP故障注入后期望FIO报错），以及"某些异常是设计内的分支而非bug"的情况（如AES关闭时`format -s 2`预期报错），避免把这类预期行为误判为新发现的问题
- 建立"不同类别失败要看不同的第一手证据"的排查习惯：识别类问题先看`nvme id-ctrl`/`smart-log`原始输出、性能类问题先看IOPS秒级日志、断电类问题先看PCIe链路速率位宽和dmesg、故障注入类问题先看SMP状态机和Critical Warning位、兼容性类问题先看`/proc/cmdline`和`lspci -vvv`
