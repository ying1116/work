# `Samanea_Scripts/T3OEM/` 学习指南

## 这个目录测的是什么

`T3OEM` 是**腾讯（Tencent）OEM整机验收**类的定制脚本集合，命名规律是`0XX_OEM_<场景>.py`/`.sh`（`XX`是三位编号，对应OEM验收清单里的条目号，不代表执行优先级）。目录里一共约12个Python脚本、8个Shell脚本（含1个不带扩展名的公共脚本`OEM_DC_reboot_common`），外加几个固件镜像文件（`NODE53.bin`、`CSDU3RF040B1_04886.bin.signed`）和一份电源设备清单`ip_map`。

和你之前看过的`Sys*`系列目录（测协议特性）、`CustomerTool`目录（测周边软件工具）都不一样，这个目录测的是**"一整台服务器插满多张卡之后，反复断电/重启/热插拔/长时间跑IO，服务器和卡是否都还稳定、盘不丢、速率不掉、数据不错"**——测试对象从"单张盘的某个特性"上升到了"整机+多卡的现场使用场景"，而且很多case直接照抄了OEM客户交付的原始验收文档（脚本`<DESCRIPTION>`里大段中文步骤就是证据），本质上是把客户纸面验收清单转成了可自动化重复执行的脚本。

`T3Case`、`T3JQT`、`T3OEM`三个目录从命名和脚本内容上看都属于"腾讯（T3）相关的定制/项目目录"（这一点在[01_术语表.md](01_术语表.md)里已经提到），但截至目前代码里没有找到三者之间明确的交叉引用或依赖关系，所以这里不做进一步猜测，只客观描述`T3OEM`自身：它是三者里**唯一同时混用Python和Shell、并且强调"整机级、多卡并发、人工介入的电源操作"**的目录。

学这个目录还有一个额外收获：里面同一个测试场景经常存在**两套独立实现**——一套是早期纯Shell、需要"主控机+被测远程机"双机架构的遗留脚本，一套是后来迁移到Samanea框架、单机跑的Python脚本。读懂这两套实现的差异，能帮你理解自动化测试框架从"纯脚本堆砌"演进到"统一框架"的常见路径，这在你以后接触老项目遗留代码时会很有用。

---

## 前置概念：编号与体系

| 术语 | 含义 |
| --- | --- |
| **`OEM_`前缀 + 三位编号** | 每个脚本对应OEM验收清单里的一个条目，编号只是历史顺序，不代表测试优先级或依赖关系；同一个编号下`.py`和`.sh`不一定是同一段逻辑的双语言实现（见下面几条） |
| **`<RESOURCE>Manual;Server;...</RESOURCE>`标签** | `001`/`002`/`003`/`006`等脚本的Resource标签里带`Manual`，意味着脚本执行中会用`input()`暂停等待人工操作（拔插电源线、拔插卡），不能无人值守跑完——这和目录里`008`/`009`/`010`/`011`/`012`这类全自动千次循环脚本形成对比 |
| **`driverType`/`powerType`命令行参数注入** | 几乎每个`.py`开头都有`if "driverType" not in args: sys.argv.append('--driverType=1')`这类代码，在脚本启动时强制注入默认的驱动模式和断电方式参数，这是Samanea框架统一的参数默认值写法，新人不需要改代码，想换断电方式（Reboot/DC/AC）时改的是`--powerType`的值（1=AC、2=DC、4=Reboot，具体映射见`PowerCycle.py`） |
| **`self.weight`与循环次数缩放** | `008`/`009`/`010`/`011`等脚本里`self.loopCnt = int(self.loopBaseCnt * self.weight)`，`loopBaseCnt`通常是1000这样的大数，`weight`是一个可配置的缩放系数——正式验收要跑满千次循环，但日常回归/调试时可以调小`weight`快速跑通流程，不用每次改代码里的循环上限 |
| **续跑机制（`cont`/`getContFlag`）** | 断电/重启会直接杀死正在运行的Python进程，脚本本身没法"跨过一次真实断电继续跑"——`PowerCycle.powerCycle(cont=..., getContFlag=...)`背后是一套"主控机（master）/被测机（slave）"机制：断电前把当前循环号等状态存到主控机，断电重启后被测机上的脚本重新被拉起，通过`getContFlag=True`取回上次保存的状态接着跑下一轮，而不是从第1轮重新开始 |
| **`OEM_DC_reboot_common`（无扩展名的公共Shell脚本）** | `009_OEM_Reboot.sh`/`010_OEM_AC.sh`/`011_OEM_DC.sh`这三个`.sh`文件本身都很薄，只是各自拼出`--reboot`/`--AC`/`--DC`参数去调用这同一个公共脚本——真正的测试逻辑（写盘、比对smart-log、断电、验速率、验BMC日志……）全部封装在`OEM_DC_reboot_common`里，这是Shell时代"共享核心逻辑、用薄命令层区分场景"的典型设计 |
| **`ip_map` + `dli`/`dlipro`/`ipmi`（电源管理设备清单）** | 遗留Shell体系（`OEM_DC_reboot_common`）需要通过`--host`远程SSH到被测机操作，但AC测试要求"真的拉闸断电"而不能只发软件命令，所以脚本会读`ip_map`文件按被测机IP查到对应的IPMI管理地址和PDU电源插座（`dli`/`dlipro`两种品牌）的账号信息，再用`ipmitool`/`curl`去真实控制供电 |
| **压缩比自适应（`compress_percentage`/`buffer_compress_percentage`）** | `005`/`011`（内嵌逻辑）/`012.sh`/`iotest_ssd.sh`等多个脚本里都有一段"先查`nvme id-ns`的`nsze`/`ncap`比值，再按比值挑一个百分比"的逻辑，专门给FIO的`--buffer_compress_percentage`参数用——因为ScaleFlux是压缩盘，如果测试数据全是可压缩或全不可压缩的，测出来的写入量/性能都不代表真实用户场景，所以要按盘的实际压缩能力构造接近真实的测试数据 |
| **非法固件负向校验（`005`脚本核心思路）** | 目录自带两个"坏"固件文件：`NODE53.bin`（其它厂商固件）和`CSDU3RF040B1_04886.bin.signed`（`vanda`/CSS2000厂商固件），配合脚本里随机改4个字节的"篡改后固件"，一共三种非法固件分别去攻击FW升级接口，验证签名/厂商校验能正确拒绝——这也是本目录里少数"协议层负向测试"的代表 |

---

## 子分类

| 分类 | 类型 | 代表脚本 | 核心测试意图 |
| --- | --- | --- | --- |
| 1. 人工AC/DC/Reboot验收 | `.py`（含人工操作步骤） | `001_OEM_ACbyManual.py`、`002_OEM_DCbyManual.py`、`003_OEM_RebootByManual.py` | 人工插拔电源线/按开机键循环5～50次，脚本负责在每次操作前后核对卡数是否丢失、`sfx-status`是否有Critical Warning、跑一次短时FIO验证盘可正常读写 |
| 2. 固件升级/安全 | `.py` | `004_OEM_FWUpgradeAndDowngrade.py`、`005_OEM_FWUpdateSecurityTest.py` | `004`验证正常升降级循环不crash不hang；`005`验证篡改/跨厂商/vanda三种非法固件升级会被正确拒绝，且拒绝后盘状态/固件版本仍保持基线 |
| 3. 热插拔 | `.py` + `.sh` | `006_OEM_HotPlugAndRemove.py`（新，人工引导+断言）、`006_OEM_HotPlugAndRemove.sh`（旧，日志采集工具，支持`--saveLogs`/`--lsblk`两种独立小模式） | 人工逐张拔插12张卡，每张卡拔插5次，核对总线号/PCIe速率带宽是否保持不变，附带BMC日志检查 |
| 4. 性能一致性/稳定性 | `.py`（部分调用`.sh`/客户原始压缩包） | `007_OEM_PerformanceMultipleCards_Server.py`（解压客户`.tar.gz`调用`HDD_Fio_Test_Linux.sh`）、`008_OEM_Linux_Stress.py`（纯Python+FIO长稳）、`012_OEM_PerformanceSingleCardStability.py`（调用同目录`012_OEM_PerformanceSingleCardStability.sh`） | `007`比较多卡间IOPS/BW差异是否<10%；`008`跑12小时4M顺序写+4K随机写检验不失败；`012`单卡走一遍顺序读写/随机读写/延迟的性能基线并记录`iostat` |
| 5. 整机自动化电源循环压力（千次级） | `.py`（框架单机） + `.sh`（遗留双机） | `009_OEM_Reboot.py`/`.sh`、`010_OEM_AC.py`/`.sh`、`011_OEM_DC.py`/`.sh` | 后台FIO+trim运行中随机等待20～30秒后触发Reboot/AC/DC，框架版基于`PowerCycle`续跑机制自动循环1000次；遗留Shell版需要`--host`远程双机+`ip_map`查电源设备，循环500～1000次 |
| 6. 通用FIO压力工具（不属于编号体系） | `.sh` | `iotest_ssd.sh`（fragment/base/stress/文件系统/固定IOPS五种模式的老牌工具）、`press_test.sh`（多卡并发调用`iotest_ssd.sh -f`的壳） | 独立于`OEM_`编号体系之外，是被多个客户项目复用的通用FIO压力测试脚本，不对应某一个具体的验收条目 |

---

## 5 个代表脚本精读

### 1. `001_OEM_ACbyManual.py` — 人工AC/DC/Reboot验收的标准范式（建议第一个读）

**一句话：** 每次人工完成一次真实拔插电源线操作后运行本脚本，脚本自动对比这次检测到的卡数与上一次日志里记录的卡数（不允许变少），然后核对`lsblk`/`nvme list`/`sfx-status`三个视角下盘的存在性和告警位，最后对每张卡跑60秒FIO确认能正常读写——`002`（DC）、`003`（Reboot）的框架和判定逻辑几乎完全一样，只是触发方式不同（`002`用`--powerType=1`即软件断电，本脚本靠人工真实拔插电源）。

**关键步骤：**

```150:163:Samanea_Scripts/T3OEM/001_OEM_ACbyManual.py
        cmdline = "lsblk"
        self.systemCmd.sendSystemCmd(cmdline, showLog=True)
        cmdline = "sudo nvme list"
        self.systemCmd.sendSystemCmd(cmdline, showLog=True)
        cmdline = "sudo sfx-status | grep 'Critical Warning' | grep 0 | wc -l"
        CriticalWn0Cnt = self.systemCmd.sendSystemCmd(cmdline, stdout=True).strip()
        if int(CriticalWn0Cnt) == devCnt:
            self.logger.info("No Critical Warning in sfx-status")
        else:
            cmdline = "sudo sfx-status"
            self.systemCmd.sendSystemCmd(cmdline, showLog=True)
            raise SamaneaError.CaseFail("Find Critical Warning in sfx-status!!! Please check env")
```

**调用的命令/API：** `lsblk`、`sudo nvme list`、`sudo sfx-status`（数Critical Warning为0的卡数是否等于总卡数）、`FIO.runFIO(filename=dev, runTime=60, background=True)`逐卡跑60秒基础IO。

**Pass/Fail 判定：** 本次检测到的卡数少于上一次日志记录的卡数（丢卡）判失败；任意一张卡`sfx-status`里Critical Warning非0判失败；FIO输出里没有`err=0`判失败。

**如果它 fail 了：**
- 先看具体是哪一类失败——丢卡、告警位非0、还是FIO报错，这三类问题的排查方向完全不同，日志里`SamaneaError`的具体消息会直接告诉你
- 如果是丢卡，现场执行`sudo lspci -d cc53:`（ScaleFlux Vendor ID）和`sudo nvme list`交叉核对，确认是PCIe链路没重新识别（检查`lspci -vvv`里的LnkSta）还是驱动没绑定成功
- 如果是Critical Warning非0，现场手动跑一次`sudo sfx-status`看具体是哪一位告警（回顾[CustomerTool学习指南](17_CustomerTool_学习指南.md)里对告警位的详细解释），确认是不是这次断电操作本身对盘造成了异常（比如断电保护电容问题）
- 检查`/tmp`下按`caseName`命名的历史fio文件是否被正确按"1天前"清理，如果堆积了很多天的旧文件，`TestLoop`计数逻辑会算错，日志里显示的"loop N"和你实际做的第几次操作不一致

---

### 2. `005_OEM_FWUpdateSecurityTest.py` — 固件升级安全负向测试

**一句话：** 先正常降级再升级FW验证功能正常，然后随机篡改一份正确固件文件的4个字节，尝试用这份"坏"固件升级——升级必须失败且盘的固件版本保持在原基线版本不变；接着分别用"其它厂商固件"（`NODE53.bin`）和"vanda/CSS2000厂商固件"（`CSDU3RF040B1_04886.bin.signed`）重复同样的攻击，每种非法固件都要被正确拒绝。

**关键步骤：**

```211:224:Samanea_Scripts/T3OEM/005_OEM_FWUpdateSecurityTest.py
                    # Step 4: Modify correct FW version bin file
                    self.stepStart()
                    self.stepEnd(result=self.modifyFwBin(newFWImg))

                    # Step 5: Upgrade FW with modified FW version, check whether FW upgrade failed and the FW version is base version
                    self.stepStart()
                    self.logger.info("Download invalid fw image %s, Check FW upgrade fail " % self.newFWPath)
                    self.fwexe.fwLog(devNum=devNum)
                    self.fwexe.fwDownload(devNum=devNum, fwFile=self.newFWPath)
                    cmdline = f"sudo nvme fw-activate --action=3 --slot={startSlot} {devInfo}"
                    self.logger.info("send fw active command: %s" % cmdline)
                    ret = os.system(cmdline)
                    print("**********",ret)
                    fwver = baseFWVer if ret else newFWVer
```

**关键设计点：** `modifyFwBin()`在正确固件文件里随机选一个偏移量、写入4个随机字节来"制造"一份非法固件，这种"基于合法数据小范围篡改"的构造方式比完全随机生成一份文件更贴近真实场景（比如传输过程中的位翻转），也更能测出校验逻辑是不是真的在校验内容而不是只校验文件大小/文件名。

**调用的命令/API：** `SpecStruct.FWDownloadCommit.fwDownload()`/`fwActivate()`（下载+激活固件的Admin命令封装）、`sudo nvme fw-activate --action=3 --slot=<N>`、`SpecStruct.FwActivationHistory`（FW激活历史日志，验证失败记录本身也被正确写入）。

**Pass/Fail 判定：** 非法固件（篡改/其它厂商/vanda）激活命令的返回值必须非0（即失败）；`checkFWInfo()`确认激活失败后盘的当前固件版本/槽位仍是升级前的基线版本，如果非法固件"成功"生效或盘固件版本被改变，判失败。

**如果它 fail 了：**
- 这类失败优先级很高——说明固件签名/厂商校验机制本身有漏洞，理论上意味着现场有可能被錯误固件刷坏盘
- 先确认是哪一种非法固件导致的失败（篡改4字节/其它厂商/vanda），不同厂商固件走的可能是不同的校验分支，缩小问题范围
- 现场手动重新下载同一份非法固件文件（注意`self.modifiedFwPath`每次运行都带时间戳，篡改结果不可复现，如果要复现问题需要保留失败当次生成的具体文件），手动跑一遍`fw-download`+`fw-activate`，观察NVMe返回的具体Status Code，和`self.fwexe.fwDownload(checkCode=...)`里预期的错误码比对
- 检查`Config.CONTENT.featureValue.baseReleaseFW`里配置的基线固件版本是否和当前实际测试环境一致，固件兼容性矩阵配置错了也会导致这类脚本报出"看似安全问题"但实际是环境配置问题的失败

---

### 3. `006_OEM_HotPlugAndRemove.py` — 人工引导的热插拔验收

**一句话：** 脚本先记录所有卡当前的PCIe总线号（slot）、链路速率（Speed）、链路宽度（Width），然后循环用`input()`引导人工逐张卡拔出→确认10秒内从`nvme list`/`lspci`消失→插回→确认30秒内重新出现且速率带宽都和拔之前完全一致，每张卡重复5次，12张卡全部测完后再检查一次BMC日志（`ipmitool sel elist`）里有无error/fail。

**关键步骤：**

```242:254:Samanea_Scripts/T3OEM/006_OEM_HotPlugAndRemove.py
                for loop in range(1,self.testCntForEachCard+1):
                    self.logger.info(f"this is the {loop} time to hotunplug/insert card {removedDev}")
                    nvmeList = self.getNvmeList()
                    lspciInfo = self.getLspciInfoDetail()
                    lspciList = self.getLspciList()
                    checkSlot = removedSlot[5:]

                    cmdLine = f"echo 'nvme list after remove in the loop {loop} :\n{nvmeList}' >> {devLogFile}"
                    self.systemCmd.sendSystemCmd(cmdline=cmdLine)
                    cmdLine = f"echo 'lspci after remove in the loop {loop}:\n{lspciInfo}' >> {devLogFile}"
                    self.systemCmd.sendSystemCmd(cmdline=cmdLine)
                    if removedDev in nvmeList or removedSlot.split(':')[1:] in lspciList:
                        raise SamaneaError.CaseFail(f"Have removed card {removedDev}: [{removedSlot}], it should not appear in nvme list output or lspci list")
```

**关键设计点：** 脚本内置`checkCardNumberChanged()`不只是简单地"等N秒后查一次卡数"，还会持续检测"卡数变化后要保持稳定`keepTime`秒才算数"，并单独设了`self.pciJitterFlag`标志——如果检测到卡数变化后又抖动回去（PCIe link抖动/flapping），会记录警告但不立即失败，等所有卡测完后统一在最后判失败。这提醒我们：热插拔类测试要格外小心区分"操作确实生效了"和"检测时机凑巧抓到了一个不稳定的中间状态"。

**调用的命令/API：** `sudo lspci -d <VendorID>:`、`sudo nvme list`、`lspci -vvv -s <slot> | grep LnkSta`（查当前速率/带宽）、`sudo ipmitool sel clear`/`sel elist`（BMC日志清理与查询）。对应的老版本`006_OEM_HotPlugAndRemove.sh`则是一个更早期的日志采集小工具，`--saveLogs`模式负责测试前后保存所有卡的smart-log/smart-log-add，`--lsblk`模式负责每2秒打印一次热插拔过程中的速率信息，本身不做自动判定，需要人工看日志判断。

**Pass/Fail 判定：** 拔出后10秒内卡仍出现在`nvme list`/`lspci`里判失败；插回后30秒内卡未重新出现，或速率/带宽和拔之前不一致判失败；测试全程出现过PCIe link抖动（`pciJitterFlag`）判失败；测完后BMC日志里有error/fail关键字判失败。

**如果它 fail 了：**
- 先确认失败发生在"拔出后没消失"还是"插回后没识别/速率对不上"，前者通常是硬件槽位接触问题或系统缓存了旧的PCIe拓扑，后者更可能是PCIe链路训练（link training）没能重新协商到原有的速率/带宽
- 如果是速率/带宽不一致，现场执行`lspci -vvv -s <slot>`完整输出对比`LnkCap`（硬件能力上限）和`LnkSta`（当前实际状态），确认是插槽本身限制了速率还是卡端协商出了问题
- 如果BMC日志有error，用`ipmitool sel elist`拿到完整条目，确认时间戳是否落在这次热插拔操作窗口内，排除掉和本次测试无关的历史告警
- 检查是不是把同一张卡重复拔插了（脚本靠`self.testDevList`记录已测试过的卡，如果人工操作和脚本引导的卡不对应，会提示"please insert it back and remove another one"，这种情况不算真实失败，是操作和脚本预期不一致）

---

### 4. `011_OEM_DC.py` / `011_OEM_DC.sh` — 两代实现对比：整机自动化电源循环压力

**一句话：** 两个文件测的是同一个场景（多卡持续跑IO的同时反复DC断电1000次，验证不丢盘、不crash、速率不掉），但实现方式完全不同——`.py`是Samanea框架下的单机版本，靠框架内置的`PowerCycle`续跑机制自动循环；`.sh`是不带任何测试逻辑的薄命令层，实际逐字节透传参数给同目录下的公共脚本`OEM_DC_reboot_common`，后者才是需要"主控机+被测远程机"双机架构、通过SSH远程操作的完整测试逻辑。

**关键步骤（Python框架版，靠`cont`续跑）：**

```117:121:Samanea_Scripts/T3OEM/011_OEM_DC.py
                self.logger.info("Step4: Randomly wait 20-30s to send DC")
                time.sleep(random.randint(20, 30))
                cont = {"testLoop": testLoop}
                self.systemCmd.sendSystemCmd("sudo sync", showLog=True)
                self.pcexe.powerCycle(cont=cont)
```

**关键步骤（Shell遗留版，薄命令层→委托给公共脚本）：**

```52:59:Samanea_Scripts/T3OEM/011_OEM_DC.sh
cmd="./OEM_DC_reboot_common --host ${serverip} --DC "
if [[ $set_loops -eq 1 ]]; then
    cmd+=" --loops ${loops} "
fi
if [[ $debug -eq 1 ]]; then
    cmd+=" --debug "
fi
$cmd
```

**关键步骤（`OEM_DC_reboot_common`内部按`--DC`/`--reboot`/`--AC`分发出真正的断电命令）：**

```796:804:Samanea_Scripts/T3OEM/OEM_DC_reboot_common
	if [[ $DC -eq 1 ]]; then
		cmd="sudo ipmitool power cycle"
	elif [[ $reboot -eq 1 ]]; then
		cmd="sudo reboot"
	elif [[ $AC -eq 1 ]]; then
		cmd="sudo poweroff"
	fi
	log_debug "Send cmd:$cmd, please wait..."
	remote_cmd "$cmd"
```

**调用的命令/API：** Python版靠`FIO.runBgFIOByMultipleThreads()`后台跑IO+trim，`PowerCycle.powerCycle()`发起断电并处理续跑；Shell遗留版靠`ssh $serverip "..."`远程执行`sudo ipmitool power cycle`、`sudo lspci -vvv -s <slot>`核对速率带宽、`diff_content()`逐行比对断电前后的smart-log差异。

**Pass/Fail 判定：** Python版——`checkFIOrunning()`确认IO确实在跑、断电续跑后FIO/trim结果无报错；Shell遗留版——断电重启后`lspci`卡数量对不上（`lspci_verify_num -ne card_num`）、`/var/crash`下崩溃日志数量增加、`sfx-status`的Critical Warning非0、`smart-log`里`num_err_log_entries`发生变化，任一条件触发都判失败。

**如果它 fail 了：**
- 先确认跑的是哪个版本——如果是`.py`版失败，优先看是IO本身失败还是断电续跑机制没能正确恢复循环状态（检查日志里"Continue to run case ... Loop: N"这一行是否出现、续跑后的`testLoop`数值是否连续）
- 如果是`.sh`遗留版失败，现场先确认`ip_map`里对应`--host`这台机器的IPMI/PDU信息是否还有效（这类脚本经常因为测试机器换了IP或PDU插座重新分配而"假失败"），再看是不是`OEM_DC_reboot_common`真的检测到了卡丢失/crash
- 两个版本都失败且现象一致时，说明问题很可能出在盘或平台本身，而不是脚本实现差异；只有一个版本失败时，先怀疑对应版本的脚本环境配置（比如Python版的`weight`循环数配置、Shell版的`ip_map`/SSH免密登录）
- 记录清楚断电类型是DC（`ipmitool power cycle`，只重启不断主电源）还是真的走到了AC（拉闸断主电），两者对断电保护电容的考验程度不同，混淆会导致排查方向错误

---

### 5. `012_OEM_PerformanceSingleCardStability.py` / `012_OEM_PerformanceSingleCardStability.sh` — Python调用Shell的性能稳定性测试

**一句话：** `.py`文件本身只是一层薄封装——创建日志目录后用`os.system("sudo sh -x ...")`直接把执行权交给同名的`.sh`脚本，真正的测试逻辑（顺序写1小时→顺序读1小时→随机写precondition10小时→随机写1小时→随机读1小时→随机读延迟1小时→随机写延迟1小时，每阶段都用`iostat`记录系统层面的IO统计）全部在Shell脚本里，`.py`只负责准备环境、调用、以及把Shell的退出码转换成Samanea框架认可的`CaseFail`。

**关键步骤（`.py`——调用即测试）：**

```95:104:Samanea_Scripts/T3OEM/012_OEM_PerformanceSingleCardStability.py
        self.logger.info("Create log path: {}".format(self.testLogPath))
        if os.system("sudo mkdir -p {}".format(self.testLogPath)):
            raise SamaneaError.CaseFail("Case Fail! Create log folder failed!")
        time.sleep(1)

        self.logger.info("*" * 100)
        self.logger.info("Start run test by call shell script [ {} ]".format(self.shellScriptNamePath).center(100, "-"))
        cmdLine = "sudo sh -x {} {}".format(self.shellScriptNamePath, self.testLogPath)
        if os.system(cmdLine):
            self.logger.error("Test failed! CMD: {}\nPlease find log in current path or [{}]".format(cmdLine,
```

**关键步骤（`.sh`——顺序写阶段的完整套路：precondition→跑iostat→跑fio→杀iostat→判返回值）：**

```83:99:Samanea_Scripts/T3OEM/012_OEM_PerformanceSingleCardStability.sh
# Script of precondition:128K Seq write 2 loops
echo "`date`:INFO: Precondition 128k 2 loops"
sudo fio --ioengine=libaio --direct=1 --thread --norandommap --buffer_compress_percentage=${compress_percentage} --buffer_compress_chunk=4k --filename=${dev} --name=init_seq --output="$default_log_path/init_seq.log" --rw=write --bs=128k --numjobs=1 --iodepth=128 --loops=2

# 128k Seq Write 1h
iostat_path="$default_log_path/iostat_seq_write_128KB_1job_QD128.log"
if [[ -e $iostat_path ]]; then
    sudo rm -rf "$iostat_path"
fi
echo "`date`:INFO:record iostat to [ $iostat_path ]"
sudo iostat -cmxtd 1 $dev >> "$iostat_path" &
echo "`date`:INFO: 128K Seq write for 1h"
sudo fio --ioengine=libaio --randrepeat=0 --norandommap --buffer_compress_percentage=${compress_percentage} --buffer_compress_chunk=4k --thread --direct=1 --stonewall --group_reporting --name=mytest --ramp_time=60 --runtime=3600 --time_based --numjobs=1 --iodepth=128 --filename=${dev} --rw=write --bs=128k --output="$default_log_path/128K_seqW.log" --log_avg_msec=1000 --write_bw_log="$default_log_path/128K_seqW_bw.log"
if [[ $? -ne 0 ]]; then
    echo "ERROR:fio failed"
    exit 1
fi
sudo pkill -9 iostat
```

**关键设计点：** 这种"Python只负责调度和日志目录，真实逻辑留在Shell里"的写法在这个目录里不止一处（对比`007`调用客户原始`.tar.gz`里的`HDD_Fio_Test_Linux.sh`），说明目录里相当一部分脚本是"把原来能独立运行的Shell测试工具，套一层Python壳接入Samanea框架的日志/报告体系"，而不是重写成纯Python逻辑——读这类`.py`文件时，如果发现`run()`里没几行就调了一个`os.system`，一定要去同名或者被解压出来的`.sh`文件里才能看到真正的测试步骤。

**调用的命令/API：** `sudo nvme id-ns`（取压缩比配置）、`sudo fio`（顺序写/顺序读/随机写/随机读/固定线程延迟测试，共7个阶段）、`sudo iostat -cmxtd 1`（每阶段都后台记录一次系统IO统计）、`sudo nvme smart-log`/`sudo nvme sfx smart-log-add`（测试前后各记录一次）。

**Pass/Fail 判定：** 任意一个`fio`阶段返回非0（`$?`非0）判失败并直接`exit 1`；Python层看到`.sh`的整体退出码非0就抛`CaseFail`。

**如果它 fail 了：**
- 先看`.sh`是用`sh -x`（开了trace）执行的，日志里能看到每一条实际展开后的命令，先定位到失败发生在7个阶段里的哪一个（顺序写/顺序读/随机写precondition/随机写/随机读/随机读延迟/随机写延迟）
- 如果是`fio`本身报错，现场按脚本里同样的参数手动跑一遍那一阶段的`fio`命令，确认是不是环境问题（比如`iostat`没装、`$dev`路径不对——脚本里`dev`是硬编码的`/dev/nvme0n1`，多卡环境下要注意这个脚本默认只测第一张卡）
- 检查对应阶段的`iostat_*.log`和`fio`自己的`output`文件是否都正常生成且内容合理，如果`iostat`进程没被正确`pkill`导致残留，可能会干扰下一阶段的系统资源统计（但不会导致fio报错，属于日志噪音，注意区分）
- 如果怀疑是压缩比配置问题，现场核对`get_test_compress_percentage`算出来的`compress_percentage`和实际盘的压缩能力（`nvme id-ns`的`nsze`/`ncap`比值）是否匹配

---

## 推荐精读顺序

| 阶段 | 类别 | 建议脚本 | 为什么这么排 |
| --- | --- | --- | --- |
| 1 | 人工电源验收 | `001_OEM_ACbyManual.py` | 先吃透本目录最基础的"操作前后核对卡数/告警位/跑一次FIO"标准范式，同时熟悉`sfx-status`/`nvme list`/`lsblk`三视角核对的思路 |
| 2 | 固件安全 | `005_OEM_FWUpdateSecurityTest.py` | 学习"用篡改/跨厂商非法固件攻击升级接口"这一负向测试思路，理解为什么这类失败优先级很高 |
| 3 | 热插拔 | `006_OEM_HotPlugAndRemove.py` | 理解PCIe链路速率/带宽核对方法，以及"检测时机可能抓到不稳定中间状态"这一类硬件测试特有的坑 |
| 4 | 两代实现对比 | `011_OEM_DC.py` 与 `011_OEM_DC.sh` + `OEM_DC_reboot_common` | 通过对比理解自动化框架的演进路径，学会"Python续跑机制"和"双机SSH远程控制+公共脚本"两种不同的工程实现思路 |
| 5 | Python调用Shell模式 | `012_OEM_PerformanceSingleCardStability.py`/`.sh` | 认识到目录里不少`.py`只是薄封装，真正逻辑要去被调用的`.sh`里看，同时复习FIO+iostat组合验证性能稳定性的常见套路 |

---

## 小结：这个目录教会你什么

读完 `T3OEM` 之后，你应该已经能：
- 理解这个目录的测试对象从"单张盘的某个特性"上升到了"整机+多卡的现场使用场景"，测试思路核心是"反复断电/重启/热插拔之后，卡不丢、速率不掉、数据不错、系统不crash"
- 认识到目录里同一个测试场景可能存在**两套独立实现**——遗留Shell双机版本 vs Samanea框架单机Python版本，读代码前先搞清楚自己面对的是哪一种，排查思路完全不同
- 学会"Python只是薄封装，真正逻辑在被调用的`.sh`里"这一常见模式（`007`/`012`），读这类脚本一定要跟进`os.system`调用的目标文件才能看到全貌
- 理解千次级电源循环压力测试的工程难点——进程会被断电杀死，必须靠`cont`/`getContFlag`这类续跑机制才能让循环"跨过一次真实断电"继续跑下去
- 掌握热插拔/断电类测试里"PCIe链路速率带宽核对"、"BMC日志核对"、"卡数丢失检测要考虑抖动"这几个硬件测试特有的排查要点
- 认识到压缩比自适应（`buffer_compress_percentage`）是ScaleFlux压缩盘测试里反复出现的一个细节，构造测试数据时要考虑盘的真实压缩能力
- 理解本目录部分脚本直接来自客户原始交付的验收文档/脚本包（`<DESCRIPTION>`里的大段中文步骤、`007`解压的客户`.tar.gz`），阅读时要把它当作"客户验收标准的可执行版本"而不是纯粹的内部设计
