# `Samanea_Scripts/SysMI/` 与 `SysSmbus/` 学习指南

> 本篇合并讲解两个"带外管理接口"专项目录：`SysMI`（4个脚本，NVMe-MI over MCTP + Redfish）和`SysSmbus`（4个脚本，SMBus/I2C直连总线），两者都不走"NVMe驱动→PCIe"这条主线通道，而是走独立的管理侧信道去查询盘的状态信息。

## 这个目录测的是什么

前面读过的[`12_SysReset_学习指南.md`](12_SysReset_学习指南.md)里已经提到过一次"带外管理（Out-of-Band, OOB）"的概念——在`SYS_Reset_ResetWhileMedusaIO.py`里，Redfish被当作"复位把OS/驱动搞坏之后，唯一还能验证硬件真实状态"的兜底手段。`SysMI`和`SysSmbus`这两个目录，就是把"带外管理"这件事从"复位测试里的一个辅助检查点"提升为"专项测试的主线"：不管OS内的`nvme`命令是否还能跑，不管PCIe链路是否还在，都要能通过一条完全独立的管理信道，把盘的序列号、容量、温度、健康状态、电源状态等信息正确地查出来。这是企业级存储运维的刚需——机房里的盘出问题时，运维人员往往是先通过带外通道（BMC/IPMI/Redfish）远程确认"这块盘还活着吗、健康吗"，而不是登录到出问题的主机里去跑命令。

这两个目录分别覆盖了两条完全不同的带外信道，理解它们的区别是本篇最重要的前置知识：

- **`SysMI`：MI over MCTP + Redfish，走BMC。** NVMe-MI（NVMe Management Interface）是NVMe规范定义的"管理专用命令集"，通过MCTP（Management Component Transport Protocol，管理组件传输协议）这层传输协议来承载。在实际服务器里，这条链路是：SSD ←MCTP→ BMC（Baseboard Management Controller，主板上一颗独立于主CPU运行的管理芯片，有自己的电源和网络）←Redfish/IPMI→ 运维人员。因为BMC是独立供电、独立联网的，所以即便**整台服务器已经关机断电**，只要BMC还在，依然能通过Redfish/`ipmitool`查到盘的信息——`SysMI`里"PF后立刻查Redfish"这类脚本正是在验证这个最核心的价值点。测试时需要知道BMC的IP、用户名、密码（`ipmiInfo`），需要在Dell R7525/R750这类自带BMC的整机服务器上跑。
- **`SysSmbus`：裸的SMBus/I2C，走host本机总线，不经过BMC。** SSD的U.2/U.3连接器上除了PCIe信号，还预留了SMBus/I2C的边带（sideband）引脚，这条线直接接到服务器主板自己的I2C控制器上（不是接到BMC）。`SysSmbus`的脚本直接在被测主机的OS上用`i2c-tools`（`i2cdetect`/`i2cdump`/`i2cset`）去读写这条总线，完全不需要网络、不需要BMC账号，也完全绕开了NVMe驱动栈——即便NVMe驱动崩了，只要host OS本身还活着、I2C总线接线正常，这条通道就还能用。测试在Supermicro SYS-1029U-TN10RT这类支持I2C直连的平台上跑。

一句话总结两者的关系：**`SysMI`验证的是"即便整机断电，BMC也能独立汇报盘状态"这个更强的高可用能力；`SysSmbus`验证的是"绕开NVMe驱动，直接从总线字节级校验盘上报的管理信息是否完全符合协议标准"这个更底层的正确性。** 两者共同构成了"当主通道（PCIe+驱动）不可信时，还有几条独立的路可以确认盘的真实状态"这个完整图景。

---

## 前置概念：带外管理专属术语

| 术语 | 含义 |
| --- | --- |
| **带外管理（Out-of-Band, OOB）** | 泛指"不经过服务器主CPU/OS/PCIe驱动"的独立管理信道，与"带内（In-Band，即正常跑`nvme`命令）"相对。本篇两个目录都是OOB测试，但走的物理信道不同（见上文） |
| **NVMe-MI（NVMe Management Interface）** | NVMe规范里专门定义的"管理接口"子集，提供跟正常IO无关、专门用于查询盘健康状态/温度/固件信息/做健康监控的命令集，设计目标就是"哪怕主机侧OS/驱动不正常，管理侧依然能查询盘的基本状态" |
| **MCTP（Management Component Transport Protocol）** | 承载NVMe-MI命令的传输层协议，可以跑在SMBus/I2C、PCIe VDM等不同物理链路上；`SysMI`脚本的Docstring明确写"test mi over mctp"，即"通过MCTP传输层承载的MI命令" |
| **BMC（Baseboard Management Controller）** | 主板上独立于主CPU运行的管理控制芯片，有自己的固件、网络接口（常见走独立的管理网口），`SysMI`里通过`ipmitool`/`redfishtool`连接的目标就是BMC |
| **Redfish** | DMTF制定的业界标准服务器带外管理RESTful接口，本项目通过`App/Redfishtool/redfishtool.py`（社区`DMTF/Redfishtool`）向BMC发`GET`请求，按`@odata.id`路径查询盘信息，`Samanea_Lib/Redfish.py`里针对不同厂商服务器（Dell/华为/浪潮/新华三/中兴/超微等）各自维护了一套"标准值字典"用于比对 |
| **IPMI / `ipmitool`** | Intelligent Platform Management Interface，比Redfish更早的服务器管理协议标准，本项目用`ipmitool -I lanplus -H <bmc_ip> -U <user> -P <passwd> mc reset cold`这类命令直接操作BMC（比如让BMC自己重启），`Samanea_Lib/IPMI.py`封装了这个操作 |
| **SMBus/I2C** | System Management Bus，基于I2C的低速总线标准，服务器/存储行业广泛用它做"设备管理侧带外通信"，`SysSmbus`直接在这条总线上收发字节 |
| **`i2c-tools`（`i2cdetect`/`i2cdump`/`i2cset`）** | Linux下操作I2C总线的命令行工具集：`i2cdetect`扫描总线上有哪些从设备地址；`i2cdump`把某个地址上的寄存器/存储区整块读出来；`i2cset`往某个地址的某个寄存器写字节。`Samanea_Lib/Smbus.py`的`checkI2CtoolPlatformSupport()`会在测试机上自动检测并安装这套工具 |
| **VPD（Vendor Product Data）** | 本项目里VPD实际存放在I2C地址`0x53`，其字节布局完全是标准的**IPMI FRU（Field Replaceable Unit）**格式（Common Header/Chassis/Board/Product Info Area，见`Smbus.py`的`getVPDValue()`），包含制造商名称、产品名称、序列号、总容量、PCIe Port信息等"这块盘出厂时写死的身份/规格信息"，其中还有一个专门的`MCTP Support`字段，说明VPD结构本身就带有"是否支持MCTP"的声明位 |
| **SMD（Subsystem Management Data）** | 脚本Docstring原文"check **Subsystem Management Data** Info"，存放在I2C地址`0x6a`，是一块**动态**的管理信息结构（对比VPD的"出厂静态信息"）：SMART Warnings、当前温度、寿命百分比、当前电源状态、GUID、固件版本/安全版本号、**Firmware Update Flags**（固件更新权限开关）等，见`Smbus.py`的`getSMDValue()` |
| **GUID / PEC** | SMD结构里有一段16字节的固定`GUID`（`738920e56bee42589a7acebdb35f0085`），是NVMe-MI规范里管理端点结构的标识常量，不因盘而变；`PEC`（Packet Error Code）是SMBus协议自带的CRC校验字节，穿插在SMD各字段之间，脚本解析时会跳过不校验 |
| **Firmware Update Flags** | SMD结构offset 91处的一个字节，其中第6 bit是"固件更新是否被锁定"的开关，可以通过`i2cset`直接写这个地址来锁定/解锁固件升级权限，是SMBus通道"不仅能读、还能写"能力的典型代表 |
| **odata.id / Redfishtool** | Redfish资源用`@odata.id`这个字段表示"这个资源的URL路径"，`Samanea_Lib/Redfish.py`里按不同服务器厂商维护了`odataID`字典（比如Dell是`/redfish/v1/Systems/System.Embedded.1/Storage/CPU.1`），先查出所有盘各自的`odata.id`，再逐个GET详情比对 |

---

## 子分类

| 分类 | 来源目录 | 特征 | 核心测试意图 | 代表脚本 |
| --- | --- | --- | --- | --- |
| 1. BMC重置期间MI/Redfish可用性 | `SysMI` | `ResetBMCWithIO`/`ResetBMCWithUnalignedIO` | BMC自身重启(冷重启)期间，前台IO和`nvme`命令不受影响，重启完成后Redfish查到的信息依然正确 | `SYS_MI_CheckRedfishInfoAfterResetBMCWithIO.py` |
| 2. 系统断电(PF)前后带外信息核对 | `SysMI` | `CheckRedfishInfoAfterPFWithUnalignedIO` | 服务器整机掉电瞬间(OS已关机)依然能通过BMC查到盘信息，且跟开机后查到的信息完全一致 | `SYS_MI_CheckRedfishInfoAfterPFWithUnalignedIO.py` |
| 3. 固件升级前后带外信息一致性 | `SysMI` | `CheckRedfishInfoAfterFwUpdate` | 固件升级(冷/热激活)+断电叠加场景下，带外查到的固件版本、状态信息要和实际一致 | `SYS_MI_CheckRedfishInfoAfterFwUpdate.py` |
| 4. SMBus地址级基础发现 | `SysSmbus` | `CheckSmbusAddressByI2Ctool` | 总线扫描出的盘专属I2C地址(`0x53`/`0x6a`/`0x1d`/`0x10`)符合预期，没有多出或缺失的地址 | `SYS_SMBUS_CheckSmbusAddressByI2Ctool.py` |
| 5. VPD(FRU)字节级结构校验 | `SysSmbus` | `CheckVPDByI2CtoolWithIO` | 后台IO压力下，`0x53`地址读出的VPD每个字段(序列号/型号/容量/校验和等)都要跟标准值逐字节比对一致 | `SYS_SMBUS_CheckVPDByI2CtoolWithIO.py` |
| 6. SMD字节级结构+电源/温度联动校验 | `SysSmbus` | `CheckSMDByI2CtoolWithIO` | 后台IO压力下SMD各字段正确，IO停止后进入idle电源状态可被SMD感知，可动态设置的温度告警阈值能同步到SMD | `SYS_SMBUS_CheckSMDByI2CtoolWithIO.py` |
| 7. SMD权限位与固件升级联动 | `SysSmbus` | `SMDCheckForFirmwareUpdateFlags` | 通过`i2cset`直接翻转SMD里的`Firmware Update Flags`权限位，验证锁定态下固件升级被拒绝、解锁态下能正常升级 | `SYS_SMBUS_SMDCheckForFirmwareUpdateFlags.py` |

**环境依赖提醒：** 全部8个脚本`<RESOURCE>`都标注`Manual`（需要人工/半自动介入，不是全自动流水线用例）。`SysMI`需要在自带BMC管理网络的整机服务器（Dell R7525/R750等）上跑，且要求`Samanea_Config`里配置好BMC的IP/账号密码（`ipmiInfo`）；`SysSmbus`需要在支持SMBus sideband直连的平台（Supermicro SYS-1029U-TN10RT）上跑，不需要网络配置，但要求盘的电气连接把I2C边带引脚正确接到主板。两类环境不能互相替代，现场如果发现`ipmiInfo`获取失败或者`i2cdetect`扫不到总线，先确认是不是在了错误类型的机型上跑错了目录的脚本。

---

## 5 个代表脚本精读

### 1. `SYS_MI_CheckRedfishInfoAfterResetBMCWithIO.py` — BMC重启期间MI通路的可用性（建议第一个读）

**一句话：** 后台跑6小时randwrite的同时，循环对BMC做`mc reset`冷重启，重启等待的360秒窗口内不断遍历一批`nvme`命令（`id-ctrl`/`smart-log`/`fw-log`等）确认前台命令通路不受BMC重启影响，重启完成后再通过`redfishtool`把所有盘的Redfish信息查出来跟"厂商标准值字典"比对，全程结束后再检查fio的IOPS性能曲线没有异常波动。

**关键步骤：**

```173:186:Samanea_Scripts/SysMI/SYS_MI_CheckRedfishInfoAfterResetBMCWithIO.py
            if testLoop > 0:
                self.logger.info("Start test loop {}".format(testLoop).center(100, "-"))
                self.stepStart()
                bmc_reset_wait = 360
                self.ipmi.bmcReset(wait_time=0)
                self.logger.info(f"BMC is resetting, traversing nvme_cmd_list during {bmc_reset_wait}s wait...")
                bmc_reset_start = time.time()
                loop_cnt = 0
                while time.time() - bmc_reset_start < bmc_reset_wait:
                    loop_cnt += 1
                    self.logger.info(f"Traverse nvme_cmd_list loop {loop_cnt} during BMC reset...")
                    self.sendBgNVMeCmd()
                self.logger.info(f"BMC reset wait finished, total nvme_cmd_list traverse loops: {loop_cnt}")
                self.stepEnd()
```

```79:88:Samanea_Lib/IPMI.py
    def bmcReset(self, bmc_ip=None, bmc_user=None, bmc_passwd=None, reset_type="cold", wait_time=360):
        ...
        cmd = self._buildIpmiCmd(f"mc reset {reset_type}", bmc_ip, bmc_user, bmc_passwd)
        self.logger.info(f"Sending BMC reset command: {cmd}")
        ret = self.systemCmd.sendSystemCmd(cmdline=cmd, showLog=True, raiseFlag=False)
```

**调用的命令/API：** `ipmitool -I lanplus -H <ip> -U <user> -P <passwd> mc reset cold`（重置BMC本身，不影响主机OS）；BMC重启期间反复执行`nvme id-ctrl`/`smart-log`/`fw-log`/`error-log`等命令确认PCIe通路完好；`self.checkTest(testCase=self).checkRedfishDictForAllDisk()`（`Samanea_Lib/Redfish.py`）按序列号比对Redfish查到的字段和`getStandardValue()`算出的期望值。

**Pass/Fail 判定：** ①BMC重启期间任一`nvme`命令执行失败→记`bg_nvme_cmd_result=False`；②`tryCheckRedfishInfo`返回非零错误（重试4次后仍非"255临时不可读"）→记入`redfish_result`；③fio的randwrite IOPS曲线超出`performanceEvaluate`允许的波动范围。三者任一触发都会汇总成`CaseFail`并列出具体原因。

**如果它 fail 了：**
- 先看是`bg_nvme_cmd_result`失败还是`redfish_result`失败：前者说明BMC重启把PCIe/驱动层带崩了（不应该发生，两者理论上独立），后者才是Redfish/MI通路本身的问题
- Redfish查询失败时，现场先用`ipmitool -I lanplus -H <bmc_ip> -U <user> -P <passwd> mc info`确认BMC是否已重启完成；如果不通，说明360秒等待对这台机型不够，需要适当加长
- 如果`redfishtool`能连上BMC但字段不一致，用`python3 App/Redfishtool/redfishtool.py -r <bmc_ip> -S Always -u <user> -p <passwd> raw GET /redfish/v1/Systems/System.Embedded.1/Storage/CPU.1/Drives/<Disk.Bay.X>`手动核对，确认是产品Bug还是`Samanea_Lib/Redfish.py`标准值字典没跟上新固件行为

---

### 2. `SYS_MI_CheckRedfishInfoAfterPFWithUnalignedIO.py` — 断电瞬间带外信息依然可查（MI核心价值场景）

**一句话：** 后台跑不同随机IO模式后，随机选择一种掉电方式(Power Cycle/Power Reset/Reboot)让主机断电，**在主机(slave)完全掉电、OS已经关机的状态下**，通过另一台控制机(master)登录BMC执行Redfish查询并把结果保存下来，等主机恢复上电后，再在主机本地重新查一次Redfish，把"掉电时查到的信息"和"开机后查到的信息"逐字段递归比对，验证两次查询完全一致。这是"即便整机断电，带外通道依然工作"这个核心价值主张最直接的验证脚本。

**关键步骤（PF发生前，在slave端准备好BMC连接信息，通过`cb_func`让master在掉电后执行Redfish查询）：**

```390:406:Samanea_Scripts/SysMI/SYS_MI_CheckRedfishInfoAfterPFWithUnalignedIO.py
                cont = {
                        "loop": testLoop,
                        "redfishInfoFile": f"redfish_info_after_pf_{slaveIP}.json",  # master 端保存的文件名
                        "redfishCmdInfo": {
                            "ipmiInfo": ipmiInfo,
                            "productName": productName,
                            "drives_odataIDList": drives_odataIDList,
                        }
                    }
                self.systemCmd.sendSystemCmd("sudo sync", showLog=True)
                # cb_position=2 表示在 master 发送掉电命令之后执行回调函数
                self.pcexe.powerCycle(cont=cont, cb_func="getRedfishInfoOnMaster", cb_body=cbFuncBody, cb_param=(), cb_position=2)
```

**恢复上电后，递归比对"掉电时的Redfish信息"和"开机后的Redfish信息"，最后再查一次带外信息确认已恢复正常：**

```449:468:Samanea_Scripts/SysMI/SYS_MI_CheckRedfishInfoAfterPFWithUnalignedIO.py
                                def compare_dict(shutdown_dict, start_dict, path="", diff_list=None):
                                    ...
                                    if isinstance(shutdown_dict, dict) and isinstance(start_dict, dict):
                                        for key in all_keys:
                                            ...
                                            compare_dict(shutdown_dict[key], start_dict[key], current_path, diff_list)
                                    elif shutdown_dict != start_dict:
                                        if (path.endswith(".Health") or path.endswith(".HealthRollup")) and shutdown_dict is None:
                                            pass  # Health/HealthRollup在掉电时为None属于正常
                                        else:
                                            diff_list.append(f"{path}: os shutdown={shutdown_dict}, os start={start_dict}")
                                    return diff_list
```

**关键设计点：** `cb_position=2`是这个脚本最精妙的地方——`PowerCycle`库支持在"发送掉电命令之后"插入一段回调代码，这段代码被当作**字符串**（`cbFuncBody`）通过SSH/SFTP传到master控制机上执行，因为此时slave已经掉电、没法自己执行任何代码，只能靠还在正常运行的master去连BMC查询。`Health`/`HealthRollup`字段在掉电时读到`None`被显式列为"正常情况"而非差异——这提醒我们带外查询的字段里，哪些是"设备物理存在就有"（序列号/型号/容量），哪些是"依赖OS/驱动状态才有意义"（健康聚合状态），排查一致性问题时要分清这两类。

**Pass/Fail 判定：** ①掉电时master连不上BMC或查不到任何盘的Redfish信息→直接`CaseFail`；②`compare_dict`递归比对出的`differences`列表非空（除`Health`/`HealthRollup`为None的豁免情况）→记错误日志（当前实现里这一步只打日志未`raise`，但排查时同样要重点关注）；③开机恢复后重新查询`tryCheckRedfishInfo`本身失败→`CaseFail`；④之后的randrw verify（md5）失败→`CaseFail`。

**如果它 fail 了：**
- 先确认失败发生在哪个阶段：master连BMC失败(网络/账号问题) vs 数据比对出差异(真正的产品行为问题)，日志里"Preparing redfish command info on slave"/"Execute get redfish info on master"附近能看出卡在哪一步
- master端连不上BMC时，现场用`curl -k -u <user>:<passwd> https://<bmc_ip>/redfish/v1/Chassis/1/Drives`或`python3 /home/Redfishtool/redfishtool.py -r <bmc_ip> -S Always -u <user> -p <passwd> raw GET /redfish/v1/Systems/System.Embedded.1/Storage/CPU.1/Drives`交叉确认BMC网络和账号是否可用
- 如果差异集中在容量/序列号/型号这类"静态"字段，属于比较严重的问题（BMC在掉电状态下汇报了错误信息）；如果集中在链路速率/状态类"动态"字段，多半是PF后设备还没枚举完成，是查询时机问题
- 如果PF本身没有成功触发，现场用`ipmitool -I lanplus -H <bmc_ip> -U <user> -P <passwd> chassis power status`确认掉电前后的电源状态变化，先确认PF动作是否真正生效

---

### 3. `SYS_SMBUS_CheckSmbusAddressByI2Ctool.py` — SMBus总线地址扫描（建议SMBus部分第一个读）

**一句话：** 用`i2cdetect`扫描出盘所在I2C总线上"实际检测到的地址集合"，跟一份人工维护的"没插盘时的地址集合"做差集，算出"这块盘专属占用的I2C地址"，再和预期值`['53', '6a', '1d', '10']`逐一核对，重复100次确认扫描结果稳定。

**关键步骤：**

```546:571:Samanea_Lib/Smbus.py
    def checkI2CAddress(self):
        err = 0
        i2cAddressWithDiskList = self.getI2CAddressWithDisk()
        i2cAddressWithoutDiskList = self.getI2CAddressWithoutDisk()
        i2cAddressOfDisk = list(set(i2cAddressWithDiskList) ^ set(i2cAddressWithoutDiskList))
        i2cAddressOfExpected = ['53', '6a', '1d', '10']
        i2cAddressList = ['30', '31', '34', '35', '61']
        ...
        for i in i2cAddressOfExpected:
            if i in i2cAddressOfDisk:
                i2cAddressOfDisk.remove(i)
                self.logger.info(f"Expected i2c address are {i2cAddressOfExpected}, and find i2c address {i}")
            ...
            else:
                err += 1
                self.logger.error(f"Expected i2c address are {i2cAddressOfExpected}, but not find i2c address {i}")
        for addr in i2cAddressOfDisk:
            if addr not in i2cAddressList:
                err += 1
        return err
```

**调用的命令/API：** `i2cdetect -l | grep smbus`（先找出哪个总线编号是SMBus）；`i2cdetect -y -a <bus>`（扫描该总线上所有存在的从设备地址）；用集合的对称差`^`算出"插盘后多出来的地址"。

**Pass/Fail 判定：** 预期地址`0x53`(VPD)/`0x6a`(SMD)/`0x1d`/`0x10`任一个没被扫描到，或者扫描出了不在已知列表(`i2cAddressList`)里的陌生地址，都记一次`err`。

**如果它 fail 了：**
- 先确认是"少了预期地址"还是"多了陌生地址"：前者通常是硬件连接问题（I2C边带引脚没接好），后者可能是总线上还挂了别的设备（背板/风扇控制器）干扰了识别
- 现场手动跑`i2cdetect -y <bus>`（不加`-a`更安全）肉眼确认哪个地址缺失或多余；如果`0x53`/`0x6a`缺失，再用`i2cdump -y <bus> 0x53`(或`0x6a`)单独试一下能不能强行读到数据，判断是探测行为不一致还是真的读不到
- 如果总线编号本身找错了（`getI2CBus()`解析`i2cdetect -l`的结果），确认机器上是否有多条SMBus，人工确认哪条才是接了这块盘的那条

---

### 4. `SYS_SMBUS_CheckSMDByI2CtoolWithIO.py` — SMD结构字节级校验 + 电源/温度联动

**一句话：** 后台跑20分钟带md5校验的randrw，期间循环从`0x6a`地址`i2cdump`出SMD结构，逐字段跟"根据NVMe标准信息(smart-log/id-ctrl等)算出的期望值"比对；IO结束后再验证盘静置1分钟能进入idle电源状态，最后验证通过`nvme set-feature`动态设置的温度告警阈值，能同步反映到SMD结构里。

**关键步骤（SMD结构逐字段比对，注意"Composite Temperature"允许±3的误差范围，其余字段要求完全相等）：**

```487:506:Samanea_Lib/Smbus.py
    def checkSMDInfo(self):
        StandardSMD = self.getStandardSMD()
        SMDValue = self.getSMDValue()
        err = 0
        for i in StandardSMD:
            if i == 'Payload length of Command Code 32' and self.testCaseIns.aliOnly:
                break
            elif i == "Composite Temperature":
                if StandardSMD[i] - 3 <= SMDValue[i] <= StandardSMD[i] + 3:
                    ...
                else:
                    err += 1
            else:
                if StandardSMD[i] == SMDValue[i]:
                    ...
                else:
                    err += 1
        return err
```

**IO结束静置后确认进入idle电源状态、以及动态设置温度阈值后SMD同步更新：**

```141:166:Samanea_Scripts/SysSmbus/SYS_SMBUS_CheckSMDByI2CtoolWithIO.py
        time.sleep(60)
        SMDValueAfterIdle = self.smbus.getSMDValue()
        currentPower = self.smbus.getConfiguredNVMePowerState(idle=True)[0]
        if SMDValueAfterIdle['Current Power'] == currentPower:
            ...
        else:
            raise SamaneaError.CaseFail(f"SSD not enter the idle state after sleep 1 min, please Check!")
        ...
        tempThrd = random.randint(50, 75)
        originalTempThrd = self.getTemperatureThreshold(devNum=self.devNum)
        self.setTemperatureThreshold(devNum=self.devNum, tempThrd=tempThrd)
        currentTempThrd = self.getTemperatureThreshold(devNum=self.devNum)
        if currentTempThrd == tempThrd:
            SMDValue = self.smbus.getSMDValue()
            if currentTempThrd != SMDValue['Current Over Temperature Warning Threshold']:
                raise SamaneaError.CaseFail(f"check Current Over Temperature Warning Threshold FAIL, please Check!")
        self.setTemperatureThreshold(devNum=self.devNum, tempThrd=originalTempThrd)
```

**调用的命令/API：** `i2cdump -y <bus> 0x6a`（`Smbus.py`的`i2cdumpInfo`封装，解析出256字节的SMD原始数据）；`nvme get-feature --feature-id=0x02`（查当前NVMe Power State）；`self.setTemperatureThreshold()`/`self.getTemperatureThreshold()`（走标准NVMe Set/Get Feature，Feature ID对应Temperature Threshold）。

**Pass/Fail 判定：** ①`checkSMDInfo`累计的`err`非零→`CaseFail`；②静置1分钟后SMD里的`Current Power`没有反映出idle电源状态→`CaseFail`；③动态设置的温度阈值没有同步出现在SMD结构里→`CaseFail`。

**如果它 fail 了：**
- 先看是哪一类字段不一致：`Serial Number`/`Model Number`/`Firmware Version Number`这类静态字段不一致基本可断定SMD结构编码实现有Bug；`SMART Warnings`/`Composite Temperature`这类动态字段超出±3°C容差仍频繁出现，要怀疑上报延迟或取值时序问题
- 现场手动跑`i2cdump -y <bus> 0x6a i`拿到原始256字节，对照`Samanea_Lib/Smbus.py`的`getSMDValue()`偏移量表逐字节反查，定位是哪个偏移量的字节错了
- idle电源状态没被感知到时，先用`nvme get-feature /dev/nvmeX --feature-id=0x02 --sel=0`确认NVMe侧本身是否真的进入了低功耗状态，区分是电源管理问题还是SMD上报没同步
- 温度阈值不同步时，检查`setTemperatureThreshold`对应的Feature ID，确认SMD对应字节的更新是否有延迟，必要时设置后加几秒再读一次SMD重试

---

### 5. `SYS_SMBUS_SMDCheckForFirmwareUpdateFlags.py` — SMD权限位与固件升级权限联动（唯一一个"写"总线的脚本）

**一句话：** 先读出SMD里`Firmware Update Flags`字节的当前锁定状态，验证"当前状态下固件升级的行为是否符合预期"（锁定时应该被拒绝、解锁时应该能升级），然后用`i2cset`直接向`0x6a`地址写入字节翻转这个锁定位，验证翻转后固件升级行为随之反转，最后把标志位恢复原状——这是`SysSmbus`目录里唯一一个真正"写"总线（而不仅仅是读）的脚本，验证的是SMBus通道本身具备的管理写权限能力。

**关键步骤：**

```113:129:Samanea_Scripts/SysSmbus/SYS_SMBUS_SMDCheckForFirmwareUpdateFlags.py
        updateFlagBeforeSet = (int(FirmwareUpdateFlags, 16) >> 6) & 1
        self.updateFwCheck(flag=updateFlagBeforeSet)
        ...
        cmdline = 'i2cset -y 1 0x6a 0x5a 0x04 0x7f 0x00 0x00 0x00 0xf3 i' if updateFlagBeforeSet else 'i2cset -y 1 0x6a 0x5a 0x04 0xff 0x00 0x00 0x00 0xc2 i'
        self.systemCmd.sendSystemCmd(cmdline=cmdline)
        FirmwareUpdateFlags = self.smbus.getSMDValue()['Firmware Update Flags']
        updateFlagAfterSet = (int(FirmwareUpdateFlags, 16) >> 6) & 1
        if (cmdline == 'i2cset -y 1 0x6a 0x5a 0x04 0x7f 0x00 0x00 0x00 0xf3 i' and updateFlagAfterSet != 0) \
            or (cmdline == 'i2cset -y 1 0x6a 0x5a 0x04 0xff 0x00 0x00 0x00 0xc2 i' and updateFlagAfterSet != 1):
            raise SamaneaError.CaseFail(f"set firmware update flags fail, please Check!")
```

**关键设计点：** `updateFwCheck(flag=0)`（锁定态）会故意用`checkPass=False`+`checkCode='OPERATION_DENIED...'`去下载新固件，验证盘会明确拒绝并返回`OPERATION_DENIED: The command was denied due to lack of access rights`这个错误码，而不是静默失败或者卡死——"锁定态下拒绝升级"本身也是一个需要显式验证的正确行为，不能只测"能升级"这一条路径。

**调用的命令/API：** `i2cset -y 1 0x6a 0x5a 0x04 0x7f 0x00 0x00 0x00 0xf3 i`（往`0x6a`地址、`0x5a`寄存器写一段字节序列，把标志位设为0/解锁，末尾`0xf3`是PEC校验字节，`i`参数表示带PEC模式写入）；`self.fwexe.fwDownload()`/`fwActivate()`（标准NVMe固件下载/激活命令）。

**Pass/Fail 判定：** ①`i2cset`写入后读回的`updateFlagAfterSet`跟预期不一致→`CaseFail`（说明写权限本身有问题）；②锁定态下固件下载没有返回预期的`OPERATION_DENIED`错误码→`checkPass=False`的校验失败会抛异常；③解锁态下固件下载/激活/版本校验(`checkFWInfo`)任一步失败→`CaseFail`。

**如果它 fail 了：**
- 先确认`i2cset`命令有没有执行成功（返回非0会直接抛异常），如果连写命令都失败，检查PEC校验字节是否跟当前总线模式匹配，可尝试去掉末尾的`i`参数用非PEC模式重试：`i2cset -y 1 0x6a 0x5a 0x04 0x7f 0x00 0x00 0x00`
- 如果写入后`i2cdump -y 1 0x6a`读回来的字节没有变化，确认寄存器地址`0x5a`和写入长度是否符合该型号盘的SMD写接口规范，不同固件版本对"哪个寄存器可写"可能有差异
- 如果锁定态下固件升级没有被拒绝（反而升级成功了），这是需要高度重视的问题——说明该权限开关没有真正约束到固件升级路径，应立即升级为严重Bug
- 脚本会在Step 5尝试恢复原始标志位，若中途异常退出导致标志位停留在非预期状态，要记得手动用`i2cset`改回`updateFlagBeforeSet`对应的值，避免影响后续测试或线上盘的升级能力

---

## 推荐精读顺序

| 阶段 | 目录 | 建议脚本 | 为什么这么排 |
| --- | --- | --- | --- |
| 1 | `SysSmbus` | `SYS_SMBUS_CheckSmbusAddressByI2Ctool.py` | 最简单的I2C扫描脚本，先建立"盘在总线上占了哪几个地址"的基本认识，`0x53`/`0x6a`这两个地址会在后面反复出现 |
| 2 | `SysSmbus` | `SYS_SMBUS_CheckVPDByI2CtoolWithIO.py` | 认识VPD(即IPMI FRU格式)这块"出厂静态信息"结构，建立"字节级比对"这种校验方式的基本套路 |
| 3 | `SysSmbus` | `SYS_SMBUS_CheckSMDByI2CtoolWithIO.py` | 进阶到SMD这块"动态管理信息"结构，理解它和电源状态/温度阈值这些标准NVMe Feature是怎么联动的 |
| 4 | `SysSmbus` | `SYS_SMBUS_SMDCheckForFirmwareUpdateFlags.py` | 从"只读"进阶到"读写"，理解SMBus通道具备的管理写权限能力及其安全含义 |
| 5 | `SysMI` | `SYS_MI_CheckRedfishInfoAfterResetBMCWithIO.py` | 切换到MI/Redfish/BMC这条完全不同的信道，从"BMC自身重启"这个相对简单的场景入手 |
| 6 | `SysMI` | `SYS_MI_CheckRedfishInfoAfterFwUpdate.py` | 在MI通路下重新审视固件升级场景，和第4步的SMBus版本形成对比 |
| 7 | `SysMI` | `SYS_MI_CheckRedfishInfoAfterPFWithUnalignedIO.py` | 最后读这个概念最重的脚本——"整机断电时依然能查带外信息"，理解BMC独立供电这个核心价值 |

---

## 小结：这个目录教会你什么

读完`SysMI`和`SysSmbus`之后，你应该已经能：
- 说清楚"带外管理"的核心价值——当主机OS/NVMe驱动/PCIe链路不可信时，还有独立信道能确认盘的真实状态，这对存储运维的故障定位至关重要
- 区分MI(MCTP+Redfish，经过独立供电的BMC，即便整机断电也能用)和SMBus/I2C(直连host主板总线，绕开NVMe驱动栈，但依赖host OS本身还活着)这两条带外信道在物理链路、依赖条件、验证侧重点上的本质差异
- 理解VPD(IPMI FRU格式，出厂时写死的静态身份信息)和SMD(Subsystem Management Data，运行时动态更新的健康/电源/权限信息)这两块I2C结构各自存放什么，以及为什么它们分别挂在`0x53`和`0x6a`这两个固定地址上
- 掌握`i2cdetect`/`i2cdump`/`i2cset`这套I2C命令行工具的基本用法，以及`ipmitool`/`redfishtool`这套BMC管理工具的基本用法，这些是排查带外相关问题时的第一手工具
- 认识到带外通道不仅能"读"，还有`Firmware Update Flags`这类可以"写"的管理权限开关，这类开关的正确性(尤其是拒绝路径)直接关系到安全边界，排查时要格外重视
- 知道排查带外类问题时，要学会把"带内(`nvme`命令能不能跑)"和"带外(Redfish/`i2cdump`查到的信息对不对)"两条线分开看，一个正常另一个异常往往能快速定位问题出在哪一层
