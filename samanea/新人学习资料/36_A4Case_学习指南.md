# `Samanea_Scripts/A4Case/` 学习指南（导航版）

## 这个目录是什么

`A4Case` 是"**A4客户验收测试**"用例合集，存放在 `Samanea_Scripts/A4Case/` 目录下。和之前学过的所有专项目录（`SysFIO`、`SysKVM`、`CustomerTool` 等）不同，这个目录**不是按测试机制分类的专项目录，而是按客户验收大纲整理出来的一大批脚本集合**——数量级在 **200 个左右**（`.py` 约 182 个、`.sh` 约 17 个），命名规律是"**三位数编号 + 类别缩写 + 功能描述**"，例如：

- `093_IO_with_notice_Hot_Plug_SFX.sh`
- `260_Cmd_SfxNvmeLatStatsTrackWithDiffThreshold.py`
- `189_SE_FormatSmartCheck.py`
- `230_CC_ChangeOPVerify.py`
- `043_GLP_SmartTemperatureThreshold.py`

其中编号大体反映了这批用例被建立的历史顺序（不同批次客户验收大纲追加进来的），类别缩写（`IO`/`Cmd`/`SE`/`CC`/`GLP`/`TR`/`DP` 等）则对应验收大纲里的功能分组，但**同一缩写下的脚本覆盖的具体测试点可能相当松散**——因为这些用例是逐年按客户验收大纲增补的，不是一次性按统一测试架构设计出来的。

**因此本篇不是逐脚本精读文档**，200 个脚本逐个读一遍既不现实也没必要。本篇的目标是帮你建立一份"地图"：拿到一个 A4 相关的 fail case 或任务后，能快速定位到该去读哪一类脚本、去哪里找线索，而不是从头到尾翻一遍目录。

**建议的使用方式：**

1. 先查下面的"缩写对照表"，根据任务/报障描述里出现的关键词（如"trim"、"format"、"FW升级"、"DST"）找到对应的类别缩写；
2. 再用文件名里的**编号范围**或**关键词**去检索——比如已知报障脚本类似 `2xx_DP_...`，可以在目录里搜索 `2*_DP_*` 缩小范围；或者直接用关键词模糊搜索文件名（比如搜索 `Trim` 能找到所有 Trim 相关脚本，不用管编号）；
3. 定位到具体脚本后，直接打开脚本头部的 `<DESCRIPTION>`、`<STEPS>`、`<A4Case>`（中文 description/step/criteria）三段——这是最权威、最省时间的"一句话说明"，比猜测缩写含义靠谱得多；
4. 如果脚本是 `.sh` 后缀，大概率会 `source` 同目录下的 `Public_Function_Library_SFX.sh`，遇到失败先看这个公共函数库输出的检查项（见下文）。

## 前置概念：文件名里的缩写体系

下表基于对目录内约 200 个脚本文件名的统计分类，并**抽样打开每个类别下 3～5 个脚本核对 `<DESCRIPTION>` 得出**，标注"（推测，需现场确认）"的类别代表抽样样本内部含义不完全统一、或语义范围较宽，没有把握到 100% 确定：

| 缩写 | 大致含义 | 数量级 | 举例脚本 |
| --- | --- | --- | --- |
| **DP** | 数据完整性/数据模式相关的 IO 综合测试（覆盖 Data Integrity Check、内存泄漏、断电+GC、WAF、Read/Write 内存对齐等，类别本身较杂）（推测，需现场确认） | 34 | `100_DP_DataIntegrityCheckWithIOAlign.py`、`012_DP_StressTestSmallAreaVerify.py` |
| **GLP** | Get Log Page（各类 Log Page 的字段正确性验证，如 SMART/Health、Data Units Written、Temperature Threshold） | 25 | `043_GLP_SmartTemperatureThreshold.py`、`045_GLP_DataUnitsWritten.py` |
| **SE** | Format 命令相关（Format 命令的 `SES`/`LBAF` 参数遍历、格式化前后数据与 SMART 一致性），SE 大概率取自 Format 命令里的 "Secure Erase Settings" 缩写（推测，需现场确认） | 17 | `020_SE_FormatWithValidLBAFAndSesIs0.py`、`032_SE_FormatWithReset.py` |
| **DNLD** | Download（固件升级/降级，FW Upgrade/Downgrade，含升级过程中 IO 中断时间、升级+断电组合等） | 10 | `081_DNLD_FWUpgradeDowngradeAndActiveImmediately.py`、`083_DNLD_VerifyFWUpgradeIOTimeoutDoesNotExceed8s.py` |
| **NC** | NVMe Command 边界值/非法参数测试（SLBA/NLB 越界、非法 NSID 等，期望返回对应错误码）（推测，需现场确认） | 10 | `052_NC_ReadCmdOutOfRange.py`、`057_NC_WriteCmdSLBAOutOfRange.py` |
| **TR** | Trim（Dataset Management / Deallocate 相关，含 Trim 与断电、Format、IO 组合场景） | 9 | `061_TR_DatasetManagementDeallocate.py`、`072_TR_PowerCycleAfterBigRangeTrim.py` |
| **Identify** | Identify 命令（Identify Namespace/Controller 数据结构正确性、非法 CNS 值等） | 7 | `034_Identify_NamespaceDataStructure.py`、`038_Identify_ReservedCNSValue.py` |
| **CC** | Change Capacity（改变 OP 预留空间/校验容量，含大小容量分区写入验证） | 6 | `230_CC_ChangeOPVerify.py`、`216_CC_BigCapacityPartitionWithDataWriteCheck.py` |
| **FID** | Feature ID（Set/Get Feature 命令，按 `SEL` 字段遍历不同 Feature 值） | 6 | `067_FID_SEL000b.py`、`068_FID_SEL001b.py` |
| **PC** | Power Cycle（系统级断电/重启+IO 测试，注意和 `SysReset`/`PowerCycle` 等专项目录的断电测试范式不同，这里更偏"客户验收场景化"组合） | 6 | `097_PC_SystemPowerCycleWithIOTest.py`、`098_PC_SystemRebootWithIOTest.py` |
| **DST** | Device Self Test（Short/Extended 自检命令的功能、被其它命令打断的行为） | 5 | `256_DST_ExtendSelfDeviceTestAborted.py`、`258_DST_SelfDeviceTestFunctionCheck.py` |
| **Cmd / CMD** | ScaleFlux 私有 Vendor 命令相关（`sfx-nvme` 延迟统计追踪、PCI 信息查询等）（推测，需现场确认） | 4 | `250_Cmd_SfxNvmeLatencyTrackCmpWithFIO.py`、`264_CMD_PciMajorInfoCheck.py` |
| **NS** | Namespace（创建/删除/多命名空间功能验证） | 3 | `213_NS_FunctionNamespaceCheck.py`、`251_NS_CreateNameSpaceCommandWithInvalidDPS.py` |
| **LED** | LED 状态检查（人工测试脚本，`input()` 引导观察指示灯） | 3 | `080_LED_AuxiliaryScriptForLEDStatusCheck_Server.py` |
| **AER** | Asynchronous Event Request（异步事件，慢 IO 告警、复位后未完成命令的处理） | 2 | `262_AER_SlowIOAEREvent.py`、`307_AER_OutstandingCommandsAbortedAfterReset.py` |
| **DL** | Download（固件升级相关，与 `DNLD` 语义重叠，可能是不同批次验收大纲留下的历史命名差异）（推测，需现场确认） | 2 | `084_DL_FirmwareUpgradeWithSudenPoweroff.py`、`105_DL_DataIntegrityCheckAfterFWUpgradeFailed.py` |
| **Hot / IO**（`.sh` 脚本） | 热插拔（Hot Plug）与配套的 IO 压力（这批 `.sh` 脚本命名不遵循"编号_缩写_描述"规范，缩写更随意） | 各 2 | `093_IO_with_notice_Hot_Plug_SFX.sh`、`094_Hot_Plug_and_Remove_Without_IO_Test.sh` |
| **其他单次/无规律命名** | 约 19 个缩写各只出现 1 次（如 `RS`/`RSA`/`MI`/`WA`/`CLI`/`WL`/`SYS`/`NVME`/`Trim` 等），多为特定场景一次性用例；另有约 17 个编号脚本干脆没有类别缩写（如 `142_DiskInterfaceSpeedNegotiateTest.py`），以及约 11 个完全没有编号、属于工具/公共脚本（见下节） | ～47 | `154_LinkResetReplacement.py`、`279_SLANVMETest.py` |

> 使用建议：这张表**只能帮你缩小范围**，具体某个脚本测的是什么，最终一定要打开脚本看 `<DESCRIPTION>` 和 `<A4Case>` 段落确认，不要仅凭缩写猜测（尤其 `DP`/`NC`/`Cmd`/`DL` 这几个语义偏宽的类别）。

## 公共函数库

目录下有一个 `Public_Function_Library_SFX.sh`，是**所有 `.sh` 后缀用例共用的基础函数库**（`.py` 用例走的是 `Samanea_Lib` 框架，不用这个库）。脚本头部用中文注释列出了完整的函数清单：

```11:20:Samanea_Scripts/A4Case/Public_Function_Library_SFX.sh
###############函数调用关系表###################
##1-----Information_get 盘片的各种信息获取和日志的头部信息记录
##2-----Check 通用结果检测，包含协商速率，smart信息，CRC等结果检测
##3-----Log 检测结果日志记录
##4-----Upgrade 升级用例
##5-----All_size_w_fio 全盘顺序写IO
##6-----Check_iostat 后台循环检测iostat进程是否存在
##7-----Delete_data 对临时数据data进行删除操作，避免计算无效数据
##8-----W_s_check 检测性能波动的W/s值不能超过5%
##9-----Check_Lbaf 检测盘片是否支持LBA模式
```

调用方式很特别：这些用例脚本会用 `source Public_Function_Library_SFX.sh <数字参数>` 的方式调用，库脚本末尾靠一个 `case` 语句按数字分发到对应函数：

```801:818:Samanea_Scripts/A4Case/Public_Function_Library_SFX.sh
case $1 in
    1)
    Information_get $2
    ;;
    2)
    Check $2
    ;;
    3)
    Log
    ;;
    4)
    Upgrade
    ;;
    5)
    All_size_w_fio
    ;;
```

其中 **`Check`（对应参数 `2`）是排查失败时最值得关注的函数**——它一次性检查了 PCIe 协商速率/宽度、SMART 关键字段（`power_cycles`、`controller_busy_time` 等）是否单调不减、以及 PCIe 链路状态位（`CESta`/`UESta`/`DevSta`）是否正常，任何一项不符合预期都会把全局变量 `Ret` 置 1，最终由调用方检查 `$Ret` 决定用例是否判失败。也就是说：**这批 `.sh` 用例失败时，第一步应该去找日志里 `Check` 阶段打印的哪一项报了 "please check xxx"，而不是从脚本主逻辑开始排查**。

## 6-8 个代表脚本速览

以下挑选了横跨不同类别的代表脚本做简要精读，比逐脚本精读的深度浅一些，重点是让你认识每个类别典型的测试写法。

**`100_DP_DataIntegrityCheckWithIOAlign.py`（DP）**
不同 blockSize（4K～256K）× 不同 QD（1～64）组合下跑 30 分钟写 IO，同时切换扇区格式在 512 字节和 4096 字节之间遍历，每种配置都要检查 PCIe 速率/链路正常、系统消息里没有 IO error。

```117:121:Samanea_Scripts/A4Case/100_DP_DataIntegrityCheckWithIOAlign.py
                    self.logger.info("Step%s.%s: Check speed normal and no IO error in message log" % ((devNum + 1), self.testStep))
                    os.system("sudo lspci -vvv -d cc53: -s 0000:04:00.0 | grep LnkSta: | sed -r 's#.*(Speed).*([0-9\.]+).*(GT/s).*(Width x)([0-9\.]+).*#\1 \2\3, \4\5#g'")
                    ret = os.popen('dmesg').read()
                    if 'io error' in ret:
                        self.logger.error("system message have io error")
```

Pass/Fail：`dmesg` 里出现 "io error"、或 `checkTotalErrCInfo` 检出的 SMART 错误计数增加，判失败。

**`043_GLP_SmartTemperatureThreshold.py`（GLP）**
先记录当前温度阈值，用 Set Feature（Feature ID 0x4）把阈值设得比当前温度还低，触发温度告警后核对 `sfx-status` 与 `nvme smart-log` 的 Critical Warning 是否一致体现"温度过高"，最后恢复阈值并确认告警清除。

```96:97:Samanea_Scripts/A4Case/043_GLP_SmartTemperatureThreshold.py
        if smartWarning != "0x2" and statusWarning != "Temperature too high":
            raise SamaneaError.CaseFail(f" smart log current critical_warning: {smartWarning}, expect: 0x2. sfx-status current Critical Warning: {statusWarning}, expect: Temperature too high")
```

Pass/Fail：注入高温后 Critical Warning 位未按预期置位（`0x2`/"Temperature too high"），判失败。

**`020_SE_FormatWithValidLBAFAndSesIs0.py`（SE）**
先写入一段带 pattern 的数据并确认能读回，再用 `ses=0`、`nsid=0xFFFFFFFF` 发送 Format 命令，之后确认刚才写入的数据被清空（读回全 0）。

```111:115:Samanea_Scripts/A4Case/020_SE_FormatWithValidLBAFAndSesIs0.py
            self.logger.info("Step%s: Send Nvme Format with ses=0, nsid=0xFFFFFFFF" % (self.testStep))
            for devNum in range(self.getDevices()):
                self.formatexe.format(ses=0, nsid=0xFFFFFFFF, devNum=devNum)

            self.logger.info("Step%s: Check smart log difference" % (self.testStep))
```

Pass/Fail：Format 之后原本写入的数据仍能读到非零 pattern（说明擦除未生效），判失败。

**`052_NC_ReadCmdOutOfRange.py`（NC）**
把 SLBA 设置为超出盘容量的值，发送 Read 命令，期望盘正确返回 "LBA Out Of Range" 错误码。

```94:95:Samanea_Scripts/A4Case/052_NC_ReadCmdOutOfRange.py
		nvmeRet = self.nvmeCmd.nvmeRead(dev=self.getDevInfo(), slba=slba+addLbaCnt, count=count, size=4096)
		self.checkStatusCode(cmdResponse=nvmeRet, expStatusName="LbaOutOfRange")
```

Pass/Fail：命令返回的状态码不是 `LbaOutOfRange`（比如误报成功、或返回了别的错误码），判失败——这类边界值脚本代码都很短，读起来最快，适合入门。

**`072_TR_PowerCycleAfterBigRangeTrim.py`（TR）**
循环 100 次：对一段随机大范围 LBA 发 Trim，Trim 完成后立刻发 PF（Power Fail）断电指令，上电后读该范围数据并检查 SMART 无新增错误。

```99:106:Samanea_Scripts/A4Case/072_TR_PowerCycleAfterBigRangeTrim.py
                self.logger.info("Step%s.%s: After trim cmd done, send PF cmd" % (loopNum, self.insideTestStep))
                pcexe.sendPFCmd()

                self.logger.info("Step%s.%s: read and check data integrity" % (loopNum, self.insideTestStep))
                ioexe.samanea_read(slba=slba, txCnt=self.maxXferLbaCnt, elba=slba+lbaCnt-1, writeBufList=emptyBuffer)

                self.logger.info("Step%s.%s: Check smart log, should be without errors" % (loopNum, self.insideTestStep))
                self.checkTotalErrCInfo(devNum=self.devNum)
```

Pass/Fail：断电重启后出现读错误、或 `checkTotalErrCInfo` 检出 Media Error 等异常增长，判失败。

**`083_DNLD_VerifyFWUpgradeIOTimeoutDoesNotExceed8s.py`（DNLD）**
后台跑 4K 随机读写 FIO，同时不带 Reset 直接激活新固件，用 `iostat` 采样记录 IO 吞吐跌零到恢复之间的时长。

```144:146:Samanea_Scripts/A4Case/083_DNLD_VerifyFWUpgradeIOTimeoutDoesNotExceed8s.py
            self.fwexe.updateFW(fwFile=newFWImg, fwVersion=newFWVer)
            time.sleep(2)
            fioexe.stopIOStat()
```

Pass/Fail：`checkIOStatDropTime` 检测到 IO 中断时长超过预设阈值（脚本里设为 3 秒），判失败；FW 激活后版本号不正确也判失败。

**`256_DST_ExtendSelfDeviceTestAborted.py`（DST）**
连续用 Format/Reset/Abort/Delete NS 等命令去"打断"正在进行的 Extended DST（设备自检），核对每种打断方式下 DST Log 里记录的 `DeviceSelfTestOperation` 结果码是否符合预期（比如被 Format 打断应该是 `4`）。

```190:199:Samanea_Scripts/A4Case/256_DST_ExtendSelfDeviceTestAborted.py
            self.logger.info("Step%s: send extend DST while dst in progress send format cmd" % (self.insideTestStep))
            self.stexe.extendDST()

            self.stLog.update()
            dstStatus = self.stLog.CurrentDeviceSelfTestOperation.CurrentDSTOperation
            dstProgress = self.stLog.CurrentDeviceSelfTestCompletion.CurrentDSTCompletion
            self.logger.info("dst status: %s, dst progress: %s" % (dstStatus, dstProgress))

            if dstStatus == 2:
                self.cmdexe.spdkNvmeFormat(ses=1)
```

Pass/Fail：某种打断方式发生后，DST Log 里的结果码与预期值不符（如该被 abort 却显示仍在进行/正常完成），判失败。

**`093_IO_with_notice_Hot_Plug_SFX.sh`（`.sh` / Hot Plug）**
循环 100 次：跑后台随机写 FIO，随机延时后先通过 `/sys/bus/pci/slots/<slot>/power` 做"通知式"下电、再调用 `control_quarch_power.py` 做真实掉电，之后重新上电、核对盘是否被系统重新识别，最后挂载分区做 md5 校验确认数据未损坏。

```98:100:Samanea_Scripts/A4Case/093_IO_with_notice_Hot_Plug_SFX.sh
        echo "start notice hot plug ..."
        echo 0 > /sys/bus/pci/slots/${slotnum}/power  ###通知式热插拔
        sleep 1s
```

Pass/Fail：热插拔后盘未被系统重新识别（`nvme list` 里找不到）、md5 校验不一致、或 `Public_Function_Library_SFX.sh` 的 `Check` 函数报错，判失败。

## 现场排查通用建议

1. **靠关键词而不是靠死记缩写去检索脚本。** 200 个脚本不可能全记住缩写含义，报障描述里出现"trim"、"format"、"FW升级"、"DST"、"热插拔"这类关键词时，直接在目录里搜文件名关键词（不区分大小写），比反查缩写表更快。
2. **`.py` 用例先看框架自带的 SMART/日志比对方法，`.sh` 用例先看 `Public_Function_Library_SFX.sh` 的 `Check` 输出。** 两类脚本的失败排查入口不一样，`.py` 用例大多调用 `self.checkTotalErrCInfo()` 之类框架方法，`.sh` 用例则统一靠公共函数库里的 `Check`（速率/宽度、SMART 单调性、链路 `CESta`/`UESta`/`DevSta`）。
3. **同一缩写下的脚本语义可能不完全一致，务必打开 `<DESCRIPTION>`/`<A4Case>` 段确认。** 尤其 `DP`（数据+IO综合场景）、`NC`（命令边界值）、`Cmd`（私有厂商命令）、`DL`/`DNLD`（历史命名重叠）这几类，光凭前缀判断很容易理解错测试点。
4. **涉及断电/复位/固件升级组合场景的脚本，优先结合已学过的专项目录知识排查。** 比如 `072_TR_PowerCycleAfterBigRangeTrim.py` 里的 PF 断电逻辑、`083_DNLD_...` 里的固件激活流程，本质上和之前学过的断电、固件升级机制（参见 [SysCompatibility 固件升级指南](07_SysCompatibility_学习指南.md)）是同一套东西，A4Case 只是把它们组合成了"客户验收视角"的场景，不需要重新学一遍原理。
5. **无编号的辅助脚本（`RebootHost.py`、`control_quarch_power.py`、`sfxpd.sh` 等）是被其它用例调用的工具，不是独立测试用例。** 排查时如果发现某个用例调了这些脚本报错，问题大概率出在"外部下电设备/主机重启动作本身失败了"，而不是被测盘的功能异常。

## 小结

- `A4Case` 是 A4 客户验收测试用例合集，规模约 200 个脚本，命名规律是"编号 + 类别缩写 + 功能描述"，但缩写体系不像其它专项目录那样严格统一，需要结合脚本内 `<DESCRIPTION>` 确认。
- 本文档给出的缩写对照表覆盖了约 18 个有一定规模的类别（`DP`/`GLP`/`SE`/`DNLD`/`NC`/`TR`/`Identify`/`CC`/`FID`/`PC`/`DST`/`Cmd`/`NS`/`LED`/`AER`/`DL`/`Hot`/`IO` 等），作用是帮你快速定位大类，不是精确释义。
- `Public_Function_Library_SFX.sh` 是所有 `.sh` 后缀用例共用的基础函数库，提供链路/SMART 检查、日志记录、FIO 辅助等约 25 个公共函数，排查 `.sh` 用例失败时应优先看它的 `Check` 阶段输出。
- 8 个代表脚本覆盖了这个目录里最常见的几种测试范式：Log Page 字段校验、Format/Trim 与断电组合、命令边界值校验、固件升级 IO 中断时长、设备自检被打断、热插拔数据一致性。
- 面对这个目录最重要的心态是"导航优先"：先用缩写和关键词定位范围，再打开具体脚本确认细节，不要试图把 200 个脚本都精读一遍。
