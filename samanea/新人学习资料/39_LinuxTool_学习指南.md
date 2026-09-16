# `Samanea_Scripts/LinuxTool/` 学习指南（导航版）

## 这个目录是什么

`LinuxTool` 是 Samanea 里少数几个**不测盘本身功能、而是测"盘配合各种第三方工具/第三方硬件平台能否正常工作"**的目录，一共约76个脚本（含1个环境安装辅助shell脚本）。

和 `CustomerTool`（测ScaleFlux自己的周边软件工具）不同，这里集成的全是**外部/第三方**的东西：有的是开源社区工具（`stress-ng`、`LTP`、`tnvme`），有的是商业授权软件（`IOL INTERACT`），还有的是一整套需要专用硬件的第三方测试平台（`SANBlaze`）。这些工具各自的定位差异很大，但共同点是——它们都不是ScaleFlux自己写的，脚本要做的事情是"调用/驱动这个第三方工具，在它制造的场景（额外的系统压力、内核级测试套件、侧带管理通道命令等）下，验证盘的行为依然正确"。

正因为这样，`LinuxTool` 目录的排查思路和其它目录有本质区别：**大部分fail的第一步不是怀疑盘坏了，而是先怀疑"这个第三方工具/环境本身是不是没装对、没跑起来"**。读这个目录，除了了解具体测了什么，更重要的是建立起"遇到依赖外部工具的脚本，该按什么顺序排查环境"这套方法论。

---

## 前置概念

| 术语 | 含义 |
| --- | --- |
| **SANBlaze（第三方存储测试硬件平台）** | 该目录体量最大的子目录`LT_SANBlaze`所依赖的第三方硬件平台，来自`sanblaze.com`（`LT_SANBlaze/README.txt`里写明SJ机房有两台固定IP的SANBlaze设备）。它提供一套叫`vlun`（virtual LUN）的测试环境，可以通过HTTP的`XmlApi`发起IO/错误注入测试，还能通过I2C**真实切断/恢复插槽供电**做硬件级掉电（不是发NVMe命令模拟）。具体这台设备的产品定位/型号，**需现场确认** |
| **NVMe-MI（NVMe Management Interface，管理接口）** | `LT_SANBlaze/InternalTestCase`里所有`MI_`前缀脚本测的核心协议——一条独立于常规NVMe驱动/PCIe数据通道之外的**侧带（out-of-band）管理通道**，走SMBus/I2C传输（脚本里`mi_transport='smbus'`），即使主控PCIe链路异常，也能通过这条通道查询/管理盘的状态。脚本里反复出现的"Read NVMe-MI Data Structure"（opcode 0）按subopcode细分为NVM Subsystem Information/Port Information/Controller List/Controller Information等多种数据结构 |
| **MCTP（Management Component Transport Protocol）** | NVMe-MI命令的底层传输协议之一，`Port Information Data Structure`里的`MCTP MTU`字段就是这个协议的最大传输单元配置，具体协议细节**需现场确认** |
| **VPD（Vital Product Data，产品出厂标识数据）** | 通过NVMe-MI侧带通道可读写的一块数据区（`MI_VPDWriteReadMixIOAndPF.py`测的就是它），存放盘的出厂标识类信息；VPD走的I2C地址在`Port Information`里也能查到（如`Current VPD SMBus/I2C Address`） |
| **`SB_i2c`/`XML_API`/`MI`（sanblaze_apis.py里的三个核心类）** | `common/sanblaze_apis.py`（第三方厂商提供、体量巨大的一份Python API文件，`glin@sanblaze.com`编写）里封装的三层能力：`SB_i2c`负责**硬件级操作**（真实断电/上电、测电压电流、hotplug按钮）；`XML_API`负责通过HTTP的`vlunXxx`命令**发起/查询vlun层面的IO测试**；`MI`负责**发送NVMe-MI命令并把返回的二进制数据结构解码成字典**，供脚本按字段做数值校验 |
| **Medusa（第三方IO压力/数据完整性校验工具）** | `LT_Medusa_*`系列脚本（约19个，需要专门的"medusa env"，见脚本`<COMMENT>`标注）背后的第三方压测工具，通过`maim`命令行程序发起，支持顺序/随机/混合读写模式（`methodMode`）、可配置队列深度/block size/线程数，并内置数据签名校验（`disableSignatures`）、写入内容坏块校验（`disableCorruptionCheck`）、压缩比模拟（`medusaCompRatioMapping`）等能力。具体厂商/产品全称**需现场确认**，代码里只看到通过`Samanea_Lib/Medusa.py`封装调用 |
| **stress-ng（开源Linux系统压力测试工具）** | `LT_SNG_*`系列（5个）用到的知名开源压测工具，能同时对CPU/内存/IO/中断等系统资源施加压力。这里的用法是**在后台跑stress-ng制造资源竞争，同时前台跑FIO对盘做校验IO**，验证盘在系统资源紧张时IO依然正确、不受背景压力干扰 |
| **LTP（Linux Test Project，开源内核测试套件）** | `LT_LTP_*`系列（6个）依赖的开源项目（`github.com/linux-test-project/ltp`），配套的`myrtle_samanea_ltp_setup.sh`会在首次运行时自动`git clone`源码并本地编译安装到`/opt/ltp`。LTP覆盖文件系统、网络、POSIX、实时性等多个官方测试子集（`runltp -f <suite>`），脚本一般是"后台跑LTP某个子集 + 前台跑FIO"的组合 |
| **ipmitool（标准BMC管理命令行工具）** | `LT_IPMI_*`系列（2个）用到的行业标准工具，通过IPMI协议读取服务器BMC（Baseboard Management Controller）上报的硬件传感器数据（温度、电压等）。这里用它读到的"卡温度"与`nvme smart-log`读到的盘内部温度传感器数值做交叉校验，验证两条不同的温度上报路径互相一致 |
| **tnvme/dnvme、IOL INTERACT、PyNVMe3（仅有说明/安装包，暂无自动化脚本）** | `LT_TNVMe/`、`LT_IOL/`、`LT_PyNVM3/`三个子目录目前都只有README或安装包，没有接入Samanea框架的`.py`测试脚本：`tnvme`/`dnvme`是开源NVMe协议合规测试套件（`github.com/nvmecompliance`），README只写了编译安装步骤；`IOL INTERACT`是UNH-IOL（美国新罕布什尔大学互操作实验室）出品的**商业授权**NVMe互操作/合规测试软件，README是许可证获取说明；`PyNVMe3`只有一个压缩包+PDF用户指南，具体功能**需现场确认**。三者目前是否已在实际项目里投入使用，也**需现场确认** |
| **PostMark（经典文件系统小文件benchmark，占位未启用）** | 顶层的`LT_PostMark`不是文件夹而是一个单独的stub文件，注释里明确写着"需要调研开启测试"、"有任何疑问...请联系 Cai Xuemei"——说明这是一个**尚未真正接入自动化**的占位说明，PostMark本身是历史上常用的开源文件系统性能测试工具（最初由NetApp发布） |
| **硬件级PF vs 软件级PF** | `LT_SANBlaze`里的断电测试通过`SB_i2c.power_off()`/`power_on()`**真实切断/恢复插槽物理供电**，这与本项目其它目录常见的"发送特定NVMe命令模拟断电"或"通过PDU/IPMI远程重启"性质不同，是最接近真实用户断电场景的一种PF注入方式 |

---

## 子分类

| 分类 | 目录/脚本前缀 | 第三方工具/来源 | 数量(约) | 核心测试意图 | 代表脚本 |
| --- | --- | --- | --- | --- | --- |
| 1. NVMe-MI旁路管理接口 | `LT_SANBlaze/InternalTestCase/MI_*.py` | SANBlaze（第三方硬件测试平台，走SMBus/I2C） | ~42 | 校验NVMe-MI各数据结构（NVM Subsystem/Port/Controller信息）、VPD读写、健康状态轮询等，并叠加正常IO/PF（硬件断电）/PCIe link down/Idle状态切换等场景验证 | `MI_ReadMIDataStructureValueCheck.py` |
| 2. IO压力/数据完整性 | `LT_Medusa_*.py` | Medusa（第三方IO压测+签名校验工具） | ~19 | 在EXT4/XFS/裸盘/JD等多种文件系统组合下做顺序/随机/混合读写，叠加数据签名校验、压缩比模拟、断电后校验、固件升级中校验等场景 | `LT_Medusa_maimSeqMixReadWrite.py` |
| 3. 系统级压力注入 | `LT_SNG_*.py` | stress-ng（开源系统压力工具） | 5 | 后台制造CPU/内存/IO资源竞争，验证盘的正常IO在系统资源紧张下依然正确完成 | `LT_SNG_RunIOWithBasicIOStressors.py` |
| 4. 内核标准测试套件 | `LT_LTP_*.py` | LTP - Linux Test Project（开源） | 6 | 后台跑LTP官方测试子集（基础内核/命令/网络/OpenPOSIX/增强内核/实时性），叠加前台FIO验证IO正确 | `LT_LTP_RunIOWithLtpBasicKernelTestSuite.py` |
| 5. BMC硬件传感器交叉校验 | `LT_IPMI_*.py` | ipmitool（标准BMC管理工具） | 2 | 服务器BMC通过IPMI读到的卡温度/信息，与盘自身`nvme smart-log`温度传感器数值交叉比对是否一致 | `LT_IPMI_IPMItoolGetCardTemp.py` |
| 6. 待启用/纯说明类 | `LT_TNVMe/`、`LT_IOL/`、`LT_PyNVM3/`、`LT_PostMark` | tnvme/dnvme、IOL INTERACT、PyNVMe3、PostMark | 4 | 目前只有README安装说明/许可证说明/安装包/占位注释，还没有变成能在Samanea框架里跑的自动化脚本 | `LT_TNVMe/README.txt` |
| 7. 环境准备辅助脚本 | `myrtle_samanea_ltp_setup.sh` | — | 1 | 供第4类LTP脚本调用，负责自动`git clone`+编译安装LTP源码，本身不是测试用例 | `myrtle_samanea_ltp_setup.sh` |

---

## 6个代表脚本速览

### 1. `LT_Medusa_maimSeqMixReadWrite.py` — Medusa顺序混合读写

**一句话：** 先对整盘做1小时的128k顺序写"预处理"，之后150轮循环里每轮都从预设的模式/队列深度/block size/线程数列表里随机挑一组参数，调用第三方工具Medusa的`maim`程序跑一次300秒的顺序IO，验证每一轮Medusa都能正常返回成功。

```118:127:Samanea_Scripts/LinuxTool/LT_Medusa_maimSeqMixReadWrite.py
            for devInfo in self.devList:
                mode = random.choice(self.modeList)
                qd = random.choice(self.qdList)
                bs = random.choice(self.bsList)
                #direction=random.choice(self.ioDirection)
                numjobs = random.choice(self.numjobsList)
                self.logger.info(f"Run medusa job with  and mode:{mode} bs:{bs} qd:{qd} numberjobs:{numjobs} for {devInfo}")
                para = {"threadCount": numjobs, "bufferSize": bs, "queueDepth": qd, "methodMode": mode,
                        "fileSize": self.fileSize,"MonitoringMode": self.MonitoringMode,"duration": self.baseRuntime, "triggerMode": ""}
                threadList.append(TestBase.SamaneaThread(target=self.runMedusaThread, kwargs={"devNum": devInfo, "para": para}))
```

**Pass/Fail 判定：** `runMedusaThread`里检查Medusa进程返回码，只要不是`0`（成功）或`1`（约定的另一个正常值），就置位`self.exitFlag=True`；循环结束后只要`exitFlag`为真，就`raise SamaneaError.CompareError`判失败。

---

### 2. `LT_SNG_RunIOWithBasicIOStressors.py` — stress-ng后台压力+FIO校验

**一句话：** 后台起一个`stress-ng --io`线程（随机选2~10个IO压力子任务）制造系统级IO资源竞争，同时前台跑一次5分钟带CRC32C校验的随机写FIO，验证盘在这种资源竞争下IO仍然正确完成、后台压力线程本身也正常退出，整个过程循环100次。

```106:113:Samanea_Scripts/LinuxTool/LT_SNG_RunIOWithBasicIOStressors.py
    def runStressNG(self):
        self.stressNGTreadId = self.getThreadID()
        self.logger.info("Start stress-ng thread: {}".format(self.stressNGTreadId))
        ioStressorsNum = self.random.randint(2, 10)
        self.bgThreadRet = self.systemCmd.sendSystemCmd(
            cmdline="stress-ng --io {} -t {} -v".format(ioStressorsNum, self.bgThreadRunTime),
            cb_log=self.logger.info,
            raiseFlag=False)
```

**Pass/Fail 判定：** Step4结束时`self.stepEnd(result=(not self.bgThreadRet))`——只要后台`stress-ng`命令的返回码不是0（`self.bgThreadRet`非0即真），这一步就判失败；其它几步分别校验`swapoff`/`swapon`等命令是否成功执行。

---

### 3. `LT_LTP_RunIOWithLtpBasicKernelTestSuite.py` — LTP内核测试套件+后台FIO

**一句话：** 用一个线程循环跑LTP官方测试套件里的`connectors`/`numa`/`filecaps`/`fs`几个子集（`fs`子集又细分出`fs_di`/`fsx-linux`/`racer`等多个测试点），另一个线程并行跑40分钟FIO随机写，两个线程都要全部成功才算通过，整体循环10次。

```134:145:Samanea_Scripts/LinuxTool/LT_LTP_RunIOWithLtpBasicKernelTestSuite.py
                for cmdLine, testPoints in self.runLtpCmdMap.items():
                    self.ltpTestCmdList.append(cmdLine)
                    self.logger.info("LTP loop [{}]:\tRun basic kernel test suite".format(ltpLoops))
                    for testPoint in testPoints:
                        self.logger.info("\t\t\ttest point:\t[{:^20}]\t[{}]".format(
                            testPoint, self.subTestPointMap[testPoint].center(20)))
                    if self.systemCmd.sendSystemCmd(cmdline=cmdLine, raiseFlag=False):
                        self.logger.error("LTP loop [{}]:\tTest points [{}] failed!".format(ltpLoops, testPoints))
                        self.ltpResultList.append(False)
                        self.logger.info("Run LTP test suite thread finished with failed!")
                        return
                    self.logger.info("LTP loop [{}]:\tTest point [{}]\t[PASSED]".format(ltpLoops, testPoints))
```

**Pass/Fail 判定：** 每条`runltp -f <suite>`命令的返回码非0就立刻记`False`并退出LTP线程；最终`self.stepEnd(result=(all(self.ltpResultList) and self.fioResult))`——LTP各子集全部通过**且**并行的FIO也没失败，才判这一轮通过。

---

### 4. `LT_IPMI_IPMItoolGetCardTemp.py` — BMC温度与SMART Log温度交叉校验

**一句话：** 先挑一张卡跑5分钟FIO把温度"烤"起来，再用`ipmitool sensor get`读BMC上报的NVMe传感器温度，同时用`nvme smart-log`读所有卡自身的温度，取最高值与ipmitool读数比较，两者差值必须小于等于2度，循环20次。

```143:157:Samanea_Scripts/LinuxTool/LT_IPMI_IPMItoolGetCardTemp.py
            # Step 4: Compare the temperature by ipmitool and highest temperature by smart log, the different should less than 2
            self.stepStart()
            maxNvmeSmartTemp=max(nvmeTempList)
            maxDevNum = nvmeTempList.index(maxNvmeSmartTemp)
            maxDev = self.getDevInfo(maxDevNum)
            self.logger.info("Dev {} has the highest temprature:{}".format(maxDev, maxNvmeSmartTemp))
            if ipmiTemp  == maxNvmeSmartTemp:
                self.logger.info("ipmitool Temprature is same with the highest temprature")
            else:
                largerTemp = max(ipmiTemp, maxNvmeSmartTemp)
                smallerTemp = min(ipmiTemp, maxNvmeSmartTemp)
                if largerTemp - smallerTemp <= self.expectThres:
                    self.logger.info("ipmitool Temprature is {} and highest nvme smartlog temperatureis {}, difference is less than {}".format(ipmiTemp, maxNvmeSmartTemp, self.expectThres))
                else:
                    raise SamaneaError.CaseFail("ipmitool Temprature is {} and highest nvme smartlog temperatureis {}, difference is larger than {}".format(ipmiTemp, maxNvmeSmartTemp, self.expectThres))
```

**Pass/Fail 判定：** ipmitool读到的温度与所有卡中`nvme smart-log`最高温度的差值超过`self.expectThres`（2度）就`raise SamaneaError.CaseFail`，判失败。

---

### 5. `MI_ReadMIDataStructureValueCheck.py` — NVMe-MI数据结构基础校验（SANBlaze）

**一句话：** 依次通过NVMe-MI侧带命令读取NVM Subsystem Information、每个Port的Port Information、Controller List、Controller Information四类数据结构，逐字段与写死的期望值（如Port数量必须是3、NVMe-MI版本必须是1.1、PCI Vendor ID必须是`CC53h`等）比对。注意这个脚本**不继承**`TestCase.TestCase`，是独立于Samanea标准框架之外、直接在SANBlaze设备上跑的脚本（见`LT_SANBlaze/README.txt`）。

```74:83:Samanea_Scripts/LinuxTool/LT_SANBlaze/InternalTestCase/MI_ReadMIDataStructureValueCheck.py
    def NVMSubsystemInfoValueCheck(self,value):
        numOfPort=value["NVM Subsystem Information Data Structure"]["Number of Ports"]
        majorVerNum=value["NVM Subsystem Information Data Structure"]["NVMe-MI Major Version Number"]
        minorVerNum=value["NVM Subsystem Information Data Structure"]["NVMe-MI Minor Version Number"]
        if int(numOfPort)!=3:
            raise ValueError("value compare fail")
        if int(majorVerNum)!=1:
            raise ValueError("value compare fail")
        if int(minorVerNum)!=1:
            raise ValueError("value compare fail")
```

**Pass/Fail 判定：** 任何一个字段与写死的期望值不符，直接`raise ValueError("value compare fail")`；正常跑完所有校验点才会打印`====================PASS==========================`。

---

### 6. `MI_VPDWriteReadMixIOAndPF.py` — VPD数据在硬件断电前后的一致性（SANBlaze）

**一句话：** 先读一次VPD原始值，写一次VPD，再读一次确认写入生效；接着分别在正常IO、Trim、Format同时进行的情况下反复读VPD确认不出错；最后**真实切断插槽供电再重新上电**（`SB_i2c.power_off()`/`power_on()`，不是发NVMe命令模拟），对比断电前后VPD读到的值必须完全一致。

```202:221:Samanea_Scripts/LinuxTool/LT_SANBlaze/InternalTestCase/MI_VPDWriteReadMixIOAndPF.py
            self.logger.info("Step5: send vpd read before PF")
            res = self.mi.vpd_read()
            print(res)

            self.logger.info("Step4: send PF ")
            self.pc.power_off()
            time.sleep(5)
            self.pc.power_measure()
            self.pc.power_on()
            time.sleep(5)
            self.pc.power_measure()

            self.logger.info("Step5: send vpd read after PF and check value")
            res1 = self.mi.vpd_read()
            print(res1)
            if res != res1:
                self.logger.error("vpd read value have changed after PF")
                raise ValueError("vpd read value have changed after PF")
            else:
                self.logger.info("vpd read value haven't changed after PF")
```

**Pass/Fail 判定：** 断电前后两次`vpd_read()`结果不相等就`raise ValueError`判失败；此外脚本里还有一处`if ret != ret:`（第130行附近）明显是笔误——这个条件永远为`False`，相当于该处校验没有真正生效，读到类似代码要留意可能是遗留Bug，而不是"这里本来就不需要校验"。

---

## 现场排查通用建议

- **先确认"第三方工具/环境"本身能跑，再怀疑盘的问题。** 这类脚本的失败大概率出在环境这一层：SANBlaze需要能连通SJ机房固定IP的专用硬件、Medusa需要预先部署好的"medusa env"、stress-ng/ipmitool需要对应软件包已安装、LTP需要能访问github把源码clone下来。拿到一个fail，第一步永远是先脱离脚本、手动执行一次这个第三方工具本身最简单的命令（比如单独跑一次`stress-ng --io 2 -t 5`、单独执行一次`ipmitool sensor list`），确认工具本身没问题，再回头看盘的表现。
- **区分"跑在Samanea框架里的脚本"和"独立运行在第三方平台上的脚本"，排查方式完全不同。** `LT_SANBlaze/InternalTestCase`下的`MI_*.py`不继承`TestCase.TestCase`，不能通过标准Samanea方式调度和看report，必须按`README.txt`的说明手动把脚本拷贝到SANBlaze设备（`10.33.118.64`）上，用`nohup python3 -u xxx.py > xxx.log 2>&1 &`的方式跑，排查时也要去这台设备上翻`.log`文件里的`print`输出，而不是找标准的Samanea测试报告。
- **注意网络/许可证类依赖会导致"环境准备"这一步直接失败，与测试逻辑本身无关。** LTP脚本第一次跑需要`git clone`LTP源码，如果当时的网络环境访问不了GitHub（或`ghproxy.com`镜像失效），脚本会卡在"install ltp"这一步；SANBlaze设备本身"没有网络，没法安装samanea环境"（见README），如果IP变更或链路不通，会直接连不上。这类问题的报错往往发生在用例正式开始验证盘之前，看到失败先看是不是卡在环境安装/连接阶段。
- **SANBlaze脚本里大量写死的期望值和具体测试拓扑绑定，不要一看到`raise ValueError`就认为盘出了功能性问题。** 比如`MI_ReadMIDataStructureValueCheck.py`里`numOfPort!=3`、`PCI Vendor ID!="CC53h"`这类硬编码值，是和当时接入的具体卡型号/SANBlaze slot配置绑定的；如果换了一张不同型号的卡或者接到了不同的slot/系统编号（`miconfig.py`里的`slot`/`system`/`pciInfo`等配置项），这些期望值本身可能就需要跟着改，报告问题前先确认现场配置和脚本里写死的期望值是否本来就该一致。

---

## 小结

- `LinuxTool`目录汇集了一批"依赖第三方硬件平台或开源/商业软件工具"的测试脚本，核心矛盾往往不是盘功能本身，而是"第三方工具+环境是否搭建正确、多路径读数是否可信"，排查思路和纯软件功能测试目录有本质区别。
- 体量最大的`LT_SANBlaze`子目录测的是NVMe-MI这条独立于常规NVMe驱动之外的SMBus/I2C侧带管理通道，且这批脚本运行在第三方SANBlaze硬件平台上、不走标准Samanea框架调度，需要按README手动拷贝部署。
- `LT_Medusa_*`/`LT_SNG_*`/`LT_LTP_*`三类的共同思路是"借助第三方IO压测/系统压力/内核测试工具制造更贴近真实用户环境的负载，验证盘的IO正确性"——外部工具负责生成负载，Samanea框架负责组织调度和结果判定。
- 还有一部分（`LT_TNVMe`、`LT_IOL`、`LT_PyNVM3`、`LT_PostMark`）目前只停留在"引入了工具/写了README/占位说明"阶段，尚未变成可在框架里跑起来的自动化脚本，具体功能和启用现状**需现场确认**。
- 拿到这个目录里任何一个fail，第一反应应该是"这个第三方工具/环境本身是不是没跑起来"，确认环境没问题之后，再去看是不是盘真的在这种特殊负载/管理通道下表现异常。
