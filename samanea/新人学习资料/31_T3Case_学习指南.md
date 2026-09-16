# `Samanea_Scripts/T3Case/` 学习指南

## 这个目录测的是什么

`T3Case` 是一套**标准化编号的验收测试用例集**，目录下共30个case脚本（另有一个空的`__init__.py`包标记文件），编号从`001`到`037`（中间跳过了`019`、`027`~`035`，说明编号本身只是历史创建顺序标记，并不连续，新人不用纠结"缺的号去哪了"）。命名格式是`<三位数字编号>_<领域缩写>_<驼峰功能描述>.py`，比如`003_DNLD_FWUpgradeIODropTimeNotExceed2s.py`；个别脚本（比如`036_MutiNamespaceLogCheck.py`）连缩写前缀都没加，说明这套命名规范执行得并不是100%严格。

和之前读过的`Sys`前缀目录（`SysFIO`/`SysCompatibility`/`SysNvmeCli`……）以及`CustomerTool`最大的不同在于**组织逻辑**：

- `Sys*`系列目录是**按SSD单一特性做地毯式覆盖**——目录名本身就是特性名（比如`SysKPIO`就是"按IO粒度加密"这一个特性的所有维度测试），脚本之间互相独立、各自验证这个特性的一个子场景。
- `T3Case`不是按"特性"分目录，而是**对应一份对外的标准化验收checklist**——几乎每个脚本的docstring里都带一段`<T3Case>`XML块，用中文写明"description / step / criteria"，这本质上就是可以直接拿给客户、审核方看的**验收报告条目**，而不是纯研发内部向的功能穷举测试。这也是为什么脚本里大量出现`Server;Multi-Cards`（要求至少2张卡同测）、`Manual`（需要人工介入判断）这类`<RESOURCE>`标签——验收测试更看重"在真实服务器环境下、覆盖客户会实际用到的操作路径"，而不是刻意构造边界值。
- 目录里同一个功能点常常按"触发方式"（AC上下电/DC上下电/reboot/热插拔/NVMe Reset）横向铺开成好几个相似脚本，而不是像`Sys*`那样按参数矩阵纵向铺开——这是验收类case的典型特征：客户关心的是"每一种常见操作路径都要走一遍"，而不是穷举内部参数组合。
- 另外要提醒一点：`T3Case`里能看到不少**历史遗留代码**的痕迹——比如`005`号脚本里一大段类定义被整段注释掉，改成了纯手写的交互式脚本；`012`号性能脚本里核心的`raise SamaneaError.CompareError(...)`判定语句被注释掉，实际只打日志不真正判fail。读这个目录的代码时，一定要**以实际会执行的代码路径为准**，不要完全信任docstring或函数名——这是这个目录相比`Sys*`系列更需要多留一分警惕的地方。

至于`Samanea_Scripts/`下另一个非`Sys`前缀目录`A4Case`（目前尚未系统精读，初步了解它对应的是协议合规类验收用例），和`T3Case`的关系更像是"两套不同侧重点的标准化验收体系"并行存在，具体差异待后续精读`A4Case`后再补充，这里不展开比较。

---

## 前置概念：编号与缩写体系

`T3Case`脚本名里"数字编号"和"领域缩写"是两套完全独立的信息：**编号只是创建顺序**（同一天甚至同一个作者写的脚本编号也不连续），真正用来按需检索的是**缩写**。下面这张表是逐个读代码、看`import`的模块、看类名和`<MODULES>`标签整理出来的：

| 缩写 | 推断全称/含义 | 出现的编号 | 对应的测试领域 |
| --- | --- | --- | --- |
| **Cmd** | Command（命令） | 001,002,006,009,011,020,023 | NVMe/PCIe基础命令与协议层验证——盘能否被正确识别、`lspci`/`fdisk`/`nvme-cli`各子命令能否正常返回、format/改sector size/secure erase等操作前后日志是否正常 |
| **DNLD** | Download（固件下载） | 003 | FW在线升级本身的过程验证，重点是升级瞬间对在途IO的冲击时长 |
| **DP** | Data Path（数据通路） | 004,010,013,014,016,017 | 长时间（24小时甚至7天级）混合IO压力/数据一致性/写放大测试，部分脚本还叠加了系统级关机/重启操作 |
| **HP** | Hot Plug（热插拔） | 005 | 热插拔前后PCIe速率/宽度协商是否劣化 |
| **PC** | Power Cycle（电源循环） | 007,015,021,022(×3),025 | 各类上下电/断电/重启场景，覆盖AC直接断电、IPMI远程关机、系统`reboot`命令、Quarch工具控制的GSD（正常关机）和PF（意外断电） |
| **ChaCap** | Change Capacity（容量变更） | 008 | 修改盘容量（缩容/扩容）后功能与SMART计数是否正常 |
| **Perf** | Performance（性能） | 012 | 稳态后4K随机、128K顺序读写性能是否不低于产品手册宣称值的70% |
| **Reset** | Reset（复位） | 018 | Controller Reset场景下IO和PCIe速率能否正常恢复 |
| **UF** | Upgrade FW（固件升降级，来自脚本内部`<SCRIPTNAME>`原始命名`UF_LogCheckAfterFWUpgradeandDowngrade.py`） | 024 | FW升降级**完成后**（区别于`DNLD`关注升级过程中的即时冲击）smartlog/dmesg是否有异常残留 |
| **VMD** | VMD（Intel Volume Management Device） | 026 | VMD环境下`ledctl`定位灯/故障灯功能的人工验证 |
| **MT** | 代码里未显式给出全称；结合内容看两个`037`脚本都是"多种OS（Redhat/CentOS/Ubuntu/Windows）× 两种引导模式（BIOS/UEFI）"的人工兼容性验证，推测可能对应"Multi(-OS) Test"一类含义，仅作推测标注 | 037(×2) | 多操作系统/多引导模式下的安装启动兼容性人工测试 |
| *(无前缀)* | `036`号脚本直接用`MutiNamespaceLogCheck`命名，没有缩写前缀 | 036 | 多命名空间创建/删除前后日志一致性 |

**一个实用技巧：** 因为缩写才是真正的分类Key，日常检索可以直接用`ls Samanea_Scripts/T3Case | grep _PC_`这类命令按类别过滤，比通读全部30个脚本效率高得多。

另外，几乎所有脚本docstring里都能看到`<MODULES>`标签写着`T3`或`T3Case`——这个标签本身就是"这个脚本属于T3验收体系"的显式声明，和目录名互相印证。

---

## 子分类

| 分类 | 特征（代表脚本关键词） | 核心测试意图 | 代表脚本 |
| --- | --- | --- | --- |
| 1. Cmd基础命令/协议层 | `IdentifyBlockDevice`、`PCIHostSpeedAndLinkEqual`、`FormatFunctionWithDataCheck`、`SfxNvmeErrorLog`、`NvmeCliCmdVerify`、`LogCheckAfterSecureErase`、`LogCheckAfterChangeSectorSize` | 验证盘被系统正确识别、常用`nvme-cli`/`lspci`命令能正常执行且返回预期结果，多为低循环次数的基础回归 | `001_Cmd_IdentifyBlockDevice.py` |
| 2. DNLD固件下载升级 | `FWUpgradeIODropTimeNotExceed2s` | 验证FW升降级过程本身对在途IO的影响时长可控（<2秒） | `003_DNLD_FWUpgradeIODropTimeNotExceed2s.py` |
| 3. DP数据通路压力 | `FIOTestWithMD5Verify`、`TencentWAF`、`FIOSeqRWWith7030Mix128KB24Hours`、`FIORandRWWith7030Mix4KB24Hours`、`FioMixWithSysCmd(Reboot)` | 长时间大压力混合IO+数据一致性/写放大验证，部分叠加系统关机/重启操作 | `013_DP_FIOSeqRWWith7030Mix128KB24Hours.py` |
| 4. HP热插拔 | `PCISpeedAndWidthCheckAfterHotPlug_xPCS_Server` | 热插拔前后PCIe速率/宽度协商不劣化 | `005_HP_PCISpeedAndWidthCheckAfterHotPlug_xPCS_Server.py` |
| 5. PC上下电/断电 | `PowerOnAndOffIndependent`、`FioMixWithPowerOff`、`LogCheckAfterPC`、`LogCheckForNoticedHotPlug`/`HotPlugNormal`/`HotPlugAbnormal`、`LogCheckAfterReboot` | 各类上下电/GSD/PF/reboot场景下盘能否正常恢复，smartlog/dmesg等日志不能出现异常新增项 | `022_PC_LogCheckForHotPlugNormal.py` |
| 6. ChaCap容量变更 | `CapacityChangeVerifyNormal` | 修改容量后盘功能与SMART错误计数保持正常 | `008_ChaCap_CapacityChangeVerifyNormal.py` |
| 7. Perf性能基线 | `ProductionPerformanceTest` | 稳态后4K随机IOPS/128K顺序带宽不低于宣称值70% | `012_Perf_ProductionPerformanceTest.py` |
| 8. Reset复位回归 | `FioMixWithNvmeReset` | Controller Reset场景下设备不掉盘、IO和速率恢复正常 | `018_Reset_FioMixWithNvmeReset.py` |
| 9. UF固件升降级后日志 | `LogCheckAfterFWUpgradeDowngrade` | 升降级完成后smartlog/dmesg无异常残留（区别于DNLD关注过程本身） | `024_UF_LogCheckAfterFWUpgradeDowngrade.py` |
| 10. VMD定位灯（人工） | `VMD_LED_check` | Intel VMD环境下`ledctl`定位/故障灯功能人工确认 | `026_VMD_LED_check.py` |
| 11. 命名空间（无前缀） | `MutiNamespaceLogCheck` | 创建/删除多命名空间前后smartlog/dmesg一致 | `036_MutiNamespaceLogCheck.py` |
| 12. MT多OS/多引导模式（人工） | `OSFileSystemTestBootByBIOS`/`BootByUEFI` | 不同OS+BIOS/UEFI引导组合下能否正常装机、启动并跑通基础IO | `037_MT_OSFileSystemTestBootByBIOS.py` |

---

## 5 个代表脚本精读

### 1. `001_Cmd_IdentifyBlockDevice.py` — 基础识别与sector size变更回归（建议第一个读）

**一句话：** 先用`lspci`确认盘被系统正常识别，再用`fdisk -l`解析出容量/LBA数量/sector size三个字段和期望值逐一比对；然后主动把sector size从512改成4096（或反过来），用同样的方式再核对一遍这三个字段随之变化后是否符合预期，最后把sector size改回原值——这是本目录里"改配置→核对系统层面展示是否同步变化"这套模式的最简单入门样例。

**关键步骤：**

```130:149:Samanea_Scripts/T3Case/001_Cmd_IdentifyBlockDevice.py
    def run(self):
        deviceCount = self.getDevices()
        devList = [self.getDevInfo(i) for i in range(deviceCount)]

        for devNum in range(deviceCount):
            self.capacityInst= SpecStruct.IdfyNS(testCase=self, devNum=devNum)
            originSectorSize = int(os.popen("sudo blockdev --getss %s" % devList[devNum]).read().strip('\n'))
            originCapacity = self.capacityInst.ncap *originSectorSize
            currentCapacity = self.capacityInst.nsze *originSectorSize
            expectLBACount = self.capacityInst.nsze
            self.checkDiskInfo(devNum=devNum, expectCapacity=currentCapacity, expectSectorSize=originSectorSize, expectLBACount=expectLBACount)

            self.logger.info("Step%s: Change sector size and check capacity, LBA count and sector size" % self.testStep)
            expectSize = 4096 if originSectorSize == 512 else 512
            self.changeSectorSize(expectSize=expectSize, devNum=devNum)
            self.capacityInst= SpecStruct.IdfyNS(testCase=self, devNum=devNum)
            expectLBACount = self.capacityInst.nsze
            self.checkDiskInfo(devNum=devNum, expectCapacity=currentCapacity, expectSectorSize=expectSize, expectLBACount=expectLBACount)
            self.logger.info("Step%s: Recover sector size" % self.testStep)
            self.changeSectorSize(expectSize=originSectorSize, devNum=devNum)
```

**调用的命令/API：** `lspci -vvv |grep 'Non-Volatile'`、`fdisk -l <dev>`（自己写正则解析`Disk /dev/nvmeXn1: ... bytes, ... sectors`和`Sector size`两行文本）、`SpecStruct.IdfyNS`（走Identify Namespace命令拿`nsze`/`ncap`）、`SpecStruct.Format(...).format(lbaf=...)`（用`nvme format`切换LBA Format实现sector size切换）。

**Pass/Fail 判定：** `checkDiskInfo`里对`fdiskLbaCount`/`fdiskSectorSize`/`fdiskCapacity`三个从`fdisk`输出解析出来的字段逐一和期望值比较，任何一个不match就`raise SamaneaError.CompareError`。

**如果它 fail 了：**
- 先看报的是哪一个字段（LBA count / sector size / capacity），现场手动跑一遍`fdisk -l <dev>`，人眼核对输出格式有没有变化——`fdisk`不同版本的输出格式可能有细微差异，脚本用的是固定位置的字符串切分，格式变了解析就会出错，这类问题往往不是盘的问题而是解析脆弱
- 如果确实是数值不对，用`nvme id-ns <dev>`直接查Identify Namespace返回的`nsze`/`ncap`/`flbas`原始字段，和`fdisk`展示的值对比，确认是"底层Identify信息本身错了"还是"OS/`fdisk`这一层展示错了"
- 如果是sector size切换后的这一轮check失败，确认`nvme format`命令本身是否报错、返回码是否正常，format失败但脚本继续往下走的话后续所有check都会连带失败

---

### 2. `003_DNLD_FWUpgradeIODropTimeNotExceed2s.py` — 固件升降级过程中的IO冲击

**一句话：** 后台跑满盘IO并开`iostat`采样，在IO进行中触发一次FW降级（`updateFW`），停止采样后先确认SMART/Error Log没有新增错误，再检查`iostat`日志里IO速率是否出现了超过2秒的"掉底"；同样的流程再对升级方向跑一遍；如此反复100个Loop，任何一次升级或降级触发的IO掉底超过2秒都会记入`dropList`，最终统一判fail。

**关键步骤：**

```110:127:Samanea_Scripts/T3Case/003_DNLD_FWUpgradeIODropTimeNotExceed2s.py
            self.logger.info("Step%s: Downgrade FW to %s" % (self.insideTestStep, fwInfoList[Config.CONTENT.devNum][2]))
            for devNum in range(deviceCount):
                fwexeList[devNum].updateFW(devNum=devNum, fwFile=fwInfoList[devNum][2], commitAction=3,
                                           fwVersion=fwInfoList[devNum][3])
            time.sleep(5)
            self.logger.info("Step%s: Kill all background thread" % self.insideTestStep)
            self.fio.stopIOStat()

            self.logger.info("Step%s: Check no err info" % self.insideTestStep)
            for devNum in range(deviceCount):
                self.checkTotalErrCInfo(devNum=devNum)


            self.logger.info("Step%s: Check IO drop time" % self.insideTestStep)
            for devNum in range(deviceCount):
                if not self.fio.checkIOStatDropTime(devNum=devNum, logPath=iostatLog, raiseFlag=False, useSiostat=True, interval=self.sampleInterval):
                    dropCnt += 1
                    dropList.append("downgrade_loop{}".format(loop))
```

**关键设计点：** 注意`checkIOStatDropTime`调用时传了`raiseFlag=False`——单次掉底超过2秒**不会**立刻让这一轮Loop失败，而是先累加到`dropCnt`/`dropList`里，等**100个Loop全部跑完**后才统一判定（`if dropCnt > 0: raise SamaneaError.CaseFail(...)`，位于文件153~155行）。这是验收类case常见的写法：允许先把整轮测试跑完、拿到完整的数据分布，而不是一次异常就中断，方便最后一次性看清楚"到底是偶发还是稳定复现"。

**Pass/Fail 判定：** 100个升级+降级Loop里，任意一次IO掉底超过2秒计入`dropCnt`；只要`dropCnt > 0`就整体判fail；另外每次FW操作后都会用`checkTotalErrCInfo`确认SMART/Error Log无新增异常，这一步是`raise`即时生效的（不等到最后）。

**如果它 fail 了：**
- 先看日志里`dropList`具体记录的是哪几个Loop、哪个方向（升级还是降级），如果只在某个特定方向持续复现，问题更可能和该方向的固件切换逻辑本身有关，而不是随机的环境抖动
- 现场重跑一次单独的升级/降级+`iostat -dmx 1 <dev>`采样，人工核对掉底时间点前后FW版本是否确实完成了切换——如果FW切换本身耗时就长，2秒的IO冲击可能是正常代价，需要和预期基线比对
- 如果是`checkTotalErrCInfo`报错（而不是IO掉底），说明FW切换过程中出现了SMART异常计数，这个优先级更高，需要先查是不是固件本身有问题，而不是环境问题

---

### 3. `010_DP_TencentWAF.py` — 写放大（WAF）实测值统计

**一句话：** 先用`nvme format`清卡，记录初始的NAND Bytes Written和Host Bytes Written，按JESD219标准跑顺序写+随机读写把盘打入稳态，再连续跑7天随机读写，每隔10分钟（`recordTime=600`）读一次这两个字节数计数器算一次`WAF = NAND写入量差值 / Host写入量差值`并打日志，供人工事后对照厂家宣称的WAF数值。

**关键步骤：**

```81:106:Samanea_Scripts/T3Case/010_DP_TencentWAF.py
    def getNandHostBytesWritten(self, ifcheck=False, nandBef=None, hostBef=None):
        self.logger.info("Step%s: Get NAND Bytes Written and Host Bytes Written" % self.testStep)
        self.smartLogadd.smartLogAdd(rawBin="smartlogadd.bin")
        nandBytesWritten = int.from_bytes(self.smartLogadd.nand_bytes_written.union.Raw_Value, byteorder="little")
        hostBytesWritten = int.from_bytes(self.smartLogadd.host_bytes_written.union.Raw_Value, byteorder="little")
        self.logger.info("NAND Bytes Written is %s" % nandBytesWritten)
        self.logger.info("Host Bytes Written is %s" % hostBytesWritten)
        if ifcheck:
            nandDiff = nandBytesWritten - nandBef
            self.logger.info("NAND difference is %s " % nandDiff)
            hostDiff = hostBytesWritten - hostBef
            self.logger.info("Host difference is %s " % hostDiff)
            return nandBytesWritten, hostBytesWritten, nandDiff, hostDiff
        else:
            return nandBytesWritten, hostBytesWritten
    # ...中间fioThread后台压测线程定义省略...
    def recordThread(self, nandBWbefore=None, hostBWbefore=None):
        stime = time.time()
        while time.time() - stime < 7*24*60*60:
            time.sleep(self.recordTime)
            nandBWbefore, hostBWbefore, nandDiff, hostDiff = self.getNandHostBytesWritten(ifcheck=True, nandBef=nandBWbefore, hostBef=hostBWbefore)
            wafActual = nandDiff / hostDiff
            self.logger.info("WAF is %s" % wafActual)
```

**关键设计点：** `nand_bytes_written`/`host_bytes_written`是走`smart-log-add`（SMART Add Log，回顾之前读过的私有Log Page概念）里的两个字段，通过`rawBin`方式拿原始二进制再用`union.Raw_Value`解出具体数值——这和`CustomerTool`目录里"三路径一致性"用到的rawBin解码是同一套底层机制。**特别需要注意**：这个脚本算出`wafActual`之后**只是打日志，并没有和任何期望阈值做比较、也没有`raise`任何判定**——也就是说这个case本质上是"跑7天收集WAF数据供人工/报表事后核对"，而不是一个会自动Pass/Fail的功能性case，这和docstring里"criteria: 测试的写放大数值和厂家提供的数据吻合"给人的第一印象不完全一致，读代码时要留意这种"验收标准写在文档里、但代码里没有自动化判定"的情况。

**Pass/Fail 判定：** 代码层面没有自动判定逻辑（唯一会中断整个case的是后台FIO线程本身异常退出）；实际的"Pass/Fail"依赖人工从日志里摘出`WAF is %s`这一行，和产品手册宣称值人工比对。

**如果它 fail 了（或者说：人工核对WAF不达标时）：**
- 先确认盘是否真的进入了稳态——docstring和代码都强调要先跑顺序写+随机读写"把盘打入稳态"，如果稳态没跑够时间就开始记录，WAF数值会明显偏高，需要先排除这个因素
- 检查测试用的IO模型（block size、压缩率`compressPercentage`）和厂家宣称WAF对应的测试条件是否一致——WAF对压缩率极其敏感，条件不对齐比较没有意义
- 如果怀疑`smart-log-add`读出来的NAND/Host字节数本身不准，可以对照`CustomerTool`目录里"多路径一致性"的思路，换一种方式（比如直接查Log Page原始Buffer）交叉验证这两个计数器的准确性

---

### 4. `022_PC_LogCheckForHotPlugAbnormal.py` — 连续异常断电后的一次性收尾检查

**一句话：** 第一个Loop先跑一遍FIO确认卡状态健康，然后连续对同一块盘做**30次**"异常"惊喜断电（`sendPFCmd(onlyPower=True)`——只做纯粹的断电/上电动作，跳过每次断电后常规的状态机检查），中间29次Loop完全不做log check，只有**最后一次**Loop等待盘重新ready、手动`echo 1 > /sys/bus/pci/rescan`把盘扫回来之后，才统一做一次`checkTotalErrCInfo`和`checkDmesgLog`。

**关键步骤：**

```133:149:Samanea_Scripts/T3Case/022_PC_LogCheckForHotPlugAbnormal.py
            # Step 3: Send abnormal surprise hot-plug(PF by quarch) for 30 loops.
            self.stepStart()
            self.pcexe.sendPFCmd(onlyPower=True)
            self.stepEnd()

            # Step 4: Check smartlog and dmesg is correct.
            self.stepStart()
            if testLoop == self.loopCnt:
                self.logger.info("Waiting {}s for card ready......".format(rescanTime))
                time.sleep(rescanTime)
                self.logger.info("Final loop [{}] rescan pcie......".format(testLoop))
                self.systemCmd.sendSystemCmd(cmdline="echo 1 > /sys/bus/pci/rescan")
                time.sleep(10)
                # self.sendCmds[devNum].rescan(skipWait=False, driverType=self.driverType)
                self.checkTotalErrCInfo(devNum=devNum, cb_log=self.logger.info)
                if not self.checkDmesgLog(exclusionWords="I/O error"):
                    raise SamaneaError.CaseFail("Dmesg log check failed!")
```

**关键设计点：** 这个脚本和它的两个"兄弟脚本"`022_PC_LogCheckForHotPlugNormal.py`（每轮都完整check）、`022_PC_LogCheckForNoticedHotPlug.py`（用`sendGSDCmd`正常关机代替`sendPFCmd`意外断电）放在一起对比读，能看清T3Case里"同一个功能点按触发方式横向铺开"的典型手法——三个脚本几乎共享同一套`run()`骨架，唯一的差异就是"用PF还是GSD触发"、"每轮都check还是只在最后check"。`onlyPower=True`这个参数是理解本脚本设计意图的关键：它让`PowerCycle`模块跳过断电后常规会做的`SMP State`（控制器状态机）检查，只做最原始的拉电/上电，这样才能真正做到"连续30次断电、中间不受任何check逻辑拖慢或掩盖问题"，模拟的是比常规PF更极端的连续冲击场景。

**Pass/Fail 判定：** 只在最后一个Loop（第31轮，`testLoop == self.loopCnt`）判定——`checkTotalErrCInfo`内部比对SMART/Error Log计数是否有异常增长（该方法内部即时`raise`），以及`checkDmesgLog`排除已知的`"I/O error"`关键字后，`dmesg`里不能再出现`Call Trace`等异常日志，否则显式`raise SamaneaError.CaseFail`。

**如果它 fail 了：**
- 先确认是卡在"盘没能重新被扫描识别出来"（`rescan`之后盘仍然消失），还是"盘识别出来了但smartlog/dmesg有异常"——前者优先级更高，说明连续断电冲击下盘的枚举链路本身有问题
- 如果是`checkDmesgLog`报的`Call Trace`，把完整的dmesg日志摘出来，重点看时间戳是集中在最后一次断电附近还是分散在30次断电过程中，前者更像是"扫描/枚举时序问题"，后者更像是"某次具体断电触发了固件异常"
- 对照`HotPlugNormal`脚本（每轮都check）重跑一次同样的断电次数但改成每轮都check，看问题是第几轮开始出现的——`Abnormal`版本为了省时间牺牲了"哪一轮开始出问题"这个信息，定位时可以用`Normal`版本的逐轮check方式补回来

---

### 5. `026_VMD_LED_check.py` — 定位灯/故障灯人工验收

**一句话：** 这是一个纯交互式脚本——先确认VMD（Intel Volume Management Device）功能已启用，然后打印一个菜单让人工选择要测试的LED场景（单卡定位灯/多卡定位灯/插卡后灯常亮/蓝红灯切换……），对选中的盘执行对应的`ledctl locate=`/`ledctl failure=`等命令点亮或熄灭指示灯，最后**由人眼观察实际硬件上的灯是否符合预期**，通过命令行输入`y`/`n`把人工判断结果转换成脚本的Pass/Fail。

**关键步骤：**

```144:160:Samanea_Scripts/T3Case/026_VMD_LED_check.py
            if test_item == "1":
                light_on_cmd = "sudo ledctl locate=%s" % disk_dict[int(dev_index)]
                turn_off_cmd = "sudo ledctl locate_off=%s" % disk_dict[int(dev_index)]
            elif test_item == "5":
                light_on_cmd = "sudo ledctl failure=%s" % disk_dict[int(dev_index)]
                turn_off_cmd = "sudo ledctl normal=%s" % disk_dict[int(dev_index)]
            self.logger.info("Light on your choose LED")
            self.systemCmd.sendSystemCmd(cmdline=light_on_cmd, showLog=True)
            time.sleep(self.lightontime)
            self.logger.info("Turn off your choose LED")
            self.systemCmd.sendSystemCmd(cmdline=turn_off_cmd, showLog=True)
            self.logger.info("=====================================================\n")
            self.logger.info("==================CMD Send Finish====================\n")
            self.logger.info("=====================================================\n")
            check_result = input("Check if the result is expected, N to raise fail, others continue:\n")
            if check_result.strip().lower() == "n":
                raise SamaneaError.CaseFail("Test {} Fail!".format(self.testdict[int(test_item)]))
```

**关键设计点：** 这是本目录里少数几个真正的**人工测试**（`<RESOURCE>`标签里带`Manual`），Pass/Fail的判定权完全交给了执行case的人：脚本只负责"发送正确的命令、给出足够的观察窗口时间（`self.lightontime=10`秒）"，真正的判定标准（"灯是否真的按预期颜色/状态亮起"）无法被自动化，靠现场人眼确认后手动输入`n`才会让脚本`raise`失败。读这类脚本时不要期待在代码里找到"判定逻辑"，它的价值在于**标准化了一套"该发什么命令、该等多久、该问什么问题"的操作流程**，减少人工测试时的遗漏和随意性。

**Pass/Fail 判定：** 完全依赖执行人在`input()`里的回答——输入`n`即判定`SamaneaError.CaseFail`，其他任意输入都视为通过并继续下一个测试项。

**如果它 fail 了：**
- 先确认失败当时选的是哪个`test_item`（单卡/多卡/插拔/切换），对照`self.stepDescription`里的中文描述，明确到底是哪个具体的灯光行为没有符合预期
- 现场重新手动执行脚本里打印出的`ledctl`命令（日志里`showLog=True`会完整记录发出的命令），确认是`ledctl`工具本身没有正确点灯，还是硬件LED本身故障
- 检查VMD功能是否真的正常启用（`lspci -n |grep 8086:201d`），如果VMD配置有问题，`ledctl`相关命令可能"命令执行成功但灯不会亮"，这种情况容易被误判为硬件问题

---

## 推荐精读顺序

| 阶段 | 类别 | 建议脚本 | 为什么这么排 |
| --- | --- | --- | --- |
| 1 | Cmd基础命令 | `001_Cmd_IdentifyBlockDevice.py` | 先吃透"改配置→核对系统层面展示是否同步变化"这套最基础的验证模式，同时熟悉`fdisk`/`Identify Namespace`这类最基础的信息来源 |
| 2 | DNLD固件升级 | `003_DNLD_FWUpgradeIODropTimeNotExceed2s.py` | 学习"先累积异常再统一判定"这种验收类case常见的写法，理解为什么`checkIOStatDropTime`要传`raiseFlag=False` |
| 3 | DP数据通路压力 | `010_DP_TencentWAF.py` | 认识到并非所有case都有自动化Pass/Fail——读代码时要能分辨"这是一个会自动判fail的功能case"还是"这是一份需要人工核对报表数据的性能/可靠性基线case" |
| 4 | PC上下电 | `022_PC_LogCheckForHotPlugAbnormal.py` | 掌握"同一功能点按触发方式横向铺开出多个相似脚本"这一`T3Case`的典型组织手法，并理解`onlyPower`这类"跳过中间检查、只在最后统一验收"的设计取舍 |
| 5 | VMD人工测试 | `026_VMD_LED_check.py` | 收尾，接触"人工测试"这一类无法自动判定、依赖标准化操作流程+人眼确认的验收case，为后续可能遇到的`037_MT_*`等其它人工测试脚本打底 |

---

## 小结：这个目录教会你什么

读完 `T3Case` 之后，你应该已经能：
- 理解`T3Case`和`Sys*`系列的本质区别——这是一套**面向客户/审核方的标准化验收checklist**，按"触发方式/操作路径"横向组织，而不是像`Sys*`那样围绕单一特性做参数矩阵式穷举
- 学会用**领域缩写**（`Cmd`/`DNLD`/`DP`/`HP`/`PC`/`ChaCap`/`Perf`/`Reset`/`UF`/`VMD`/`MT`）而不是数字编号去检索脚本，明白编号只是历史创建顺序，不代表分类
- 认识到这个目录里存在不少**历史遗留/未清理代码**（注释掉的判定语句、注释掉的整段类定义），读代码必须以实际执行路径为准，不能只看docstring或函数名字面意思
- 掌握"先累积异常再统一判定"（`003`）、"只在最后一轮做完整检查"（`022_Abnormal`）这两种验收类case里常见的、为了控制测试总时长而牺牲"逐次定位精度"的设计取舍，理解它们各自的排查代价
- 学会分辨一个case是"会自动`raise`判fail的功能性case"还是"跑长时间收集数据、依赖人工核对报表的基线性case"（`010_DP_TencentWAF.py`就是后者的典型例子）
- 理解`Manual`资源标签对应的**人工测试**脚本的价值所在——它们不提供自动判定逻辑，而是标准化"该发什么命令、该等多久、该问什么确认问题"这套操作流程，本身仍然是有效的测试资产
- 遇到`022`这种同一功能点按"PF/GSD触发方式"+"是否每轮check"两个维度横向铺开的相似脚本组时，学会对比着读、只精读一个再横向扫其余几个的差异点，而不是逐个从头读一遍
