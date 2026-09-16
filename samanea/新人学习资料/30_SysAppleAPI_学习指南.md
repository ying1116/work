# `Samanea_Scripts/SysAppleAPI/` 等4个小型专项目录 学习指南

## 这个目录测的是什么

这篇文档一次覆盖4个规模都很小（1~7个脚本）但主题各自独立的目录，因为它们都属于"某个特定客户/特定工具链条"的专项验证，单独开一篇篇幅都撑不满，合并读效率更高。

- **`SysAppleAPI`（7个脚本）**：验证 Apple 这个客户专属的一套定制 API——`secure_wipe`/`offline_secure_wipe`/`health_check`/`data_audit`/`get_vendor_log`/`printinfo`/`get_waf`——在真实 IO 负载下（后台写、md5 校验读回）都能正确返回，且返回的内容（比如设备身份信息、WAF 值、事件日志）和框架自己从其它渠道拿到的"真值"一致。这些 API 不是 NVMe 标准命令，而是 ScaleFlux 专门为 Apple 这个客户在固件/工具层做的定制接口，所以这个目录本质上是"客户定制功能的验收测试"。
- **`SysFlexTest`（6个脚本）**：测试范围比较杂，核心是**驱动和块设备层的健壮性**——驱动能不能正常卸载/重载、有 IO 在途时驱动是否正确拒绝被卸载、Trim 之后数据是否依然正确、内存紧张时 IO 还能不能正常跑完、`blockdev` 这一整套 ioctl 查询接口返回的值是否符合逻辑。这些测试大多不依赖 ScaleFlux 私有特性，测的是"这块盘配合标准 Linux 存储栈使用时够不够稳"。
- **`SysDMCToolArtemis`（5个脚本）**：专门用一个内部代号"Artemis"的自研数据校验工具（源码在 `App/dmc_test_tool/`，二进制名 `dmc_test_tool`）去构造 FIO 本身很难模拟的**并发/异步 IO 时序竞争场景**——同一段地址上"刚写完就读"（RAW）、"边读边被写"（WAR）、"两次写互相重叠"（WAW），验证在这些边界时序下不会出现数据不一致（DMC）。
- **`SysEnduranceParameter`（1个脚本）**：只有一个脚本，通过实测 WAF（写放大系数）反推 TBW（总写入量寿命指标）和 DWPD（每日全盘写入次数寿命指标）这两个耐久性宣传参数，产出一份数据报告，供产品/客户评估这块盘"能用多久"。

## 前置概念：专属术语

| 术语 | 含义 |
| --- | --- |
| **Apple 定制 API / `lazarus_scaleflux`** | 一个从内部 `myrtle_fw` 仓库（`utility/scripts/customer_tools/apple_lib/`）编译出来的命令行工具，专门实现 Apple 这个客户要求的一组私有接口。脚本里统一通过 `-n <dev> -o <action>` 调用，`action` 取值就对应 Apple API 的各个函数名（`secure_wipe`/`offline_secure_wipe`/`health_check`/`data_audit`/`get_vendor_log`/`printinfo`/`get_waf`），框架封装成 `ExtendModule.installAPI()`（内部会 `git pull` + `checkout release/rc_4.5.2` + `make lazarus` 现场编译） |
| **secure_wipe vs offline_secure_wipe** | 同一个"安全擦除"能力的两种调用场景：`secure_wipe` 在盘上有后台 FIO 持续写 IO 时调用（验证擦除接口不受正常 IO 干扰）；`offline_secure_wipe` 则是先卸载分区、盘处于空闲状态时调用——两个场景分别验证这个接口在"忙"和"闲"两种典型现场状态下都可靠 |
| **health_check（`ErrorCode = 0x0`）** | Apple API 里的健康检查动作，正常时返回内容必须包含 `ErrorCode = 0x0`，脚本直接按这个字符串判定成败 |
| **data_audit（数据审计）** | 另一个 Apple 定制动作，脚本调用方式和 `secure_wipe` 几乎一样（后台写 md5 → 调用 → 读回校验 md5），差异只在触发的具体 API 动作 |
| **get_vendor_log（私有事件日志）** | 导出一份私有格式的事件日志二进制文件，脚本会额外把这份文件和框架自己用 `sfx-nvme`（回顾 [CustomerTool学习指南](17_CustomerTool_学习指南.md)）导出的 `evt-log-dump` 二进制做**文件大小交叉比对**，间接验证两条导出路径拿到的是同一份日志 |
| **WAF（Write Amplification Factor，写放大系数）** | 已在 [01_术语表.md](01_术语表.md) 提到：NAND 真实写入量 / 主机写入量，越接近 1 越好。本目录里 `get_waf` 这个 Apple API 报出来的 WAF 值，必须和框架自己用 `nand_bytes_written`/`host_bytes_written` 两个原始计数器现算出的"真实 WAF"做交叉验证 |
| **JESD219（WAF 测量工业标准）** | JEDEC 制定的 SSD 耐久测试标准工作负载模型，用一组接近真实主机场景的随机读写混合负载（不同 block size 按比例混合 `bssplit`、`zoned` 分布模拟冷热数据）去测 WAF，比单纯跑固定 block size 更贴近实际使用情况，`SYS_API_getWAF.py` 第一轮测试就是照这个标准构造负载 |
| **TBW（Total Bytes Written，总写入量寿命指标）** | 厂商承诺这块盘在整个生命周期内，主机总共可以写入多少数据而不超出 NAND 的擦写寿命，是耐久性宣传参数之一，单位通常是 PB/TB |
| **DWPD（Drive Writes Per Day，每日全盘写入次数寿命指标）** | 假设每天把整盘容量写满多少次，能撑够厂商承诺的寿命年限（常见 3 年或 5 年），是 TBW 的另一种更直观的表达方式 |
| **`nand_bytes_written` / `host_bytes_written`（SMART Add Log 里的两个原始计数器）** | 分别记录"NAND 实际被写入的字节数"和"主机实际写入的字节数"，两者相除就是 WAF；同样两个字段在 `SYS_API_getWAF.py` 里通过 `Config.CONTENT.dev[devNum].initSmartAddLog` 结构化对象读取，在 `SYS_EP_GetTbwDwpdByWAF.py` 里通过 `sfx-nvme sfx smart-log-add` 命令文本解析读取——是同一份底层数据的两种取法 |
| **Artemis / `dmc_test_tool`（DMC 专用校验工具）** | `SysDMCToolArtemis` 目录里反复调用的自研 C 语言工具，源码在 `App/dmc_test_tool/`，安装后二进制名叫 `dmc_test_tool`（框架封装为 `ExtendModule.installDMCTool()`）。它靠一份 TOML 配置文件驱动，配置里的每个 `[[jobs]]` 定义一段 LBA 范围和运行时长，`[[jobs.cmd]]` 定义这个 job 具体发什么命令（`write`/`read`/`trim`，`verify = 1` 表示这个 `read` 要校验数据） |
| **`submit_mode` / `cmd_mode`（Artemis 的两种 IO 提交方式）** | `installDMCTool()` 会探测内核版本和 `liburing` 库是否可用，据此决定用同步的 `pread`/`pwrite`（`submit_mode=0`），还是异步 `io_uring`（`submit_mode=1`）；`cmd_mode` 进一步区分异步模式下走普通读写系统调用还是 NVMe Passthrough Command——这决定了测试覆盖的是主机侧哪一条 IO 提交路径 |
| **`share_verify_table`（跨 job 共享校验表）** | Artemis 配置里的关键开关：多个并发 `[[jobs]]` 如果设成"共享同一份校验表"，就能互相看到彼此刚写入的数据，从而校验"job A 写完之后，job B 立刻读同一地址，读到的必须是 A 刚写的内容"——**这正是 FIO 自带的 crc32/pattern verify 做不到的地方**，因为 FIO 的校验状态是每个 job 内部私有的，无法验证跨 job/跨线程的时序竞争场景 |
| **RAW / WAR / WAW（三种IO时序竞争场景）** | `SysDMCToolArtemis` 目录的核心测试范式，都是靠 `share_verify_table` 实现：**RAW（Read After Write）**——刚写完立刻按同样地址读回校验，验证"读到的必须是最新写入的内容，不能读到过期数据"；**WAR（Write After Read）**——一次读操作进行的同时另一个 job 对同一地址发起写，验证"读操作不会因为并发的写而读到中间态的脏数据"；**WAW（Write After Write）**——两次写在同一地址上前后重叠，验证"最终落盘的结果是完整的某一次写入内容，不会是两次写混合出来的错误数据" |
| **eatmemory（内存压力注入工具）** | `SysFlexTest` 里用来模拟主机内存紧张的小工具，吃掉系统 80%~90% 的可用内存后再跑 FIO，验证 IO 路径在内存紧张、频繁触发内核回收/换页的情况下依然能正常完成 |
| **`blockdev` ioctls** | Linux `blockdev` 命令封装的一组块设备属性查询接口（`--getsz`/`--getro`/`--getss`/`--getiomin`/`--getioopt`/`--getdiscardzeroes` 等），本质是在查内核块设备层暴露的一组只读属性，`SysFlexTest` 里验证这些属性的值本身合理、以及不同属性之间的换算关系（比如字节数=扇区数×扇区大小）自洽 |

---

## 子分类

| 分类 | 来源目录 | 特征 | 核心测试意图 | 代表脚本 |
| --- | --- | --- | --- | --- |
| 1. Apple API 功能正确性 | `SysAppleAPI` | `offlineSecureWipeCheck`/`secureWipeCheck`/`startHealthCheck`/`dataAuditCheck`/`getVendorLog`/`printInfoCheck` | 验证各 Apple 定制 API 在真实 IO 负载下返回正确，md5 校验确认调用过程不破坏数据 | `SYS_API_secureWipeCheck.py` |
| 2. Apple API 耐久参数(WAF) | `SysAppleAPI` | `getWAF` | 验证 `get_waf` 接口报出的 WAF 值不超过用底层原始计数器现算出的真实 WAF | `SYS_API_getWAF.py` |
| 3. 驱动加载/卸载与只读稳定性 | `SysFlexTest` | `DriverLoadAndUnloadWithIO`、`ReadOnlyTest` | 验证驱动无 IO 时能干净卸载重载、有 IO 时正确拒绝卸载；只读模式下写被拒绝、读依然正常 | `SFT_DriverLoadAndUnloadWithIO.py` |
| 4. Trim 正确性与稳定性 | `SysFlexTest` | `TrimCorrectness`、`TrimEraseStabilityWithFileSystem` | 验证 Trim 后再写入/建文件系统，数据完整性和空间管理依然正确 | `SFT_TrimCorrectness.py` |
| 5. 资源受限/块设备 IOCTL 健壮性 | `SysFlexTest` | `RunIOWithMemoryShortage`、`BlockDeviceIOCTLs` | 验证内存紧张时 IO 依然正常完成；`blockdev` 一组 ioctl 返回值合理且自洽 | `SFT_BlockDeviceIOCTLs.py` |
| 6. IO 时序竞争校验（RAW/WAR/WAW） | `SysDMCToolArtemis` | `RAWCheck`、`WARCheck`、`WAWCheck` | 用 Artemis 工具 + 共享校验表，验证读写/写写在同地址重叠时不出现数据不一致 | `SYS_DMCToolArtemis_RAWCheck.py` |
| 7. 综合随机负载 + Trim + 并发 FIO 长稳压力 | `SysDMCToolArtemis` | `RandJobsWithRWTrim`、`Mixfio` | 在随机 LBA 段上叠加 Artemis 写/trim/读校验 + 后台随机 FIO 流量，长时间（16H/48H）混跑找隐藏的数据不一致问题 | `SYS_DMCToolArtemis_Mixfio.py` |
| 8. 耐久参数计算(TBW/DWPD) | `SysEnduranceParameter` | `GetTbwDwpdByWAF` | 通过前后两次 SMART Add Log 计数器差值算出实测 WAF，再推算 TBW/DWPD 并产出报告 | `SYS_EP_GetTbwDwpdByWAF.py` |

---

## 6 个代表脚本精读

### 1. `SYS_API_printInfoCheck.py` — Apple API 基础用法与身份信息交叉核对

**一句话：** 先建随机分区、建文件系统、用 FIO 后台写入并记录 md5，再调用 Apple 定制 API 的 `printinfo` 子命令，把它输出里的 `Dev:`/`Bus`/`Vendor`/`Model`/`Serial`/`Version`/`Controller`/`Numa node`/`PCI Slot address` 等字段，逐个和框架自己从 `Config.CONTENT.dev`（标准 Identify Controller 解析结果）以及现场 `sfx-status | grep 'NUMA Node'` 拿到的"真值"比对，最后再读回文件校验 md5，确认这一串 API 调用没有影响正常 IO 的数据完整性。

**关键步骤：**

```139:172:Samanea_Scripts/SysAppleAPI/SYS_API_printInfoCheck.py
        checkList = ['Dev:', 'Bus', 'Vendor', 'Model', 'Serial', 'Version', 'Controller', 'Numa node', 'PCI Slot address']
        checkDict = {}
        self.logger.info("Step%s: check printInfoCheck is normal" % self.insideTestStep)
        for devNum in range(self.getDevices()):
            devname = self.getDevInfo(devNum=devNum)
            dev = devname.split("/dev/")[-1][:-2]
            output = self.getprintInfoCheck(devname=devname)
            model = Config.CONTENT.dev[devNum].modelNumber.rstrip()
            serial = Config.CONTENT.dev[devNum].sn.rstrip()
            version = Config.CONTENT.dev[devNum].fw
            pciport = Config.CONTENT.dev[devNum].pciInfo
            node = os.popen("sudo sfx-status %s| grep 'NUMA Node'| awk '{print $3}'"%devname).read().strip('\n')
            checkDict = {
                            'Dev:': devname,
                            ...
                            'PCI Slot address': pciport
                        }
            out_list = output.split("\n")[2:]
            for item in out_list:
                for info in checkList:
                    if info in item:
                        ...
                        if value != checkDict[info]:
                            raise Exception(" %s value is not consistency,  value is :%s, info is :%s"%(info, value, checkDict[info]))   # 逐字段比对
```

**调用的命令/API：** `sudo ./lazarus_scaleflux -n <dev> -o printinfo`（通过 `ExtendModule.installAPI()` 从内部仓库现场编译得到）；`Config.CONTENT.dev[devNum]`（框架自己解析出的设备身份信息）；`sfx-status`。

**Pass/Fail 判定：** 任意一个字段的值和 `checkDict` 里的预期不一致，或 "Device vendor library version" 不等于脚本硬编码的 `self.libverion`("SFX09100")，或 API 输出为空/含 "Error"/"command not found"，均判失败。

**如果它 fail 了：**
- 先确认 `lazarus_scaleflux` 是否成功编译到最新版本——`installAPI()` 每次都会 `git pull` + `checkout release/rc_4.5.2` + `make lazarus`，如果内部仓库该分支有改动导致编译失败或输出格式变化，这里最容易先出问题
- 现场直接手动执行同一条 `sudo ./lazarus_scaleflux -n <dev> -o printinfo`，把输出和脚本的 `checkDict` 逐项对比，确认差异出现在哪个具体字段——Serial/Version 这类"身份类"字段最常见的问题是固件升级后没有同步更新
- 如果只是 "Device vendor library version" 不匹配，检查是不是 apple_lib 库版本升级了但脚本里硬编码的 `self.libverion` 没跟着更新，这类问题不代表产品有 Bug，只是脚本维护滞后
- 如果连最后的 md5 校验都失败，说明问题不只在这个 API 本身，前面的 IO 可能本身就有数据问题，要先按 [SysFIO学习指南](03_SysFIO_学习指南.md) 里 DMC 类问题的排查思路走一遍

---

### 2. `SYS_API_getWAF.py` — WAF 双重验证：Apple API vs 底层原始计数器

**一句话：** 先用 JESD219 工业标准的随机读写负载（`bssplit` 覆盖 512B~64K 多种块大小、`zoned` 分布模拟真实主机的冷热数据访问模式）连续跑 2 小时，再用 128K 顺序写负载预处理一次，每种负载结束后都调用 Apple API 的 `get_waf` 拿到盘自己报告的 WAF，同时用 SMART Add Log 里 `nand_bytes_written`/`host_bytes_written` 两个原始计数器现算一遍"真实 WAF"，二者必须满足**真实 WAF ≤ API 报告的 WAF**才算通过。

**关键步骤：**

```103:122:Samanea_Scripts/SysAppleAPI/SYS_API_getWAF.py
    @staticmethod
    def getDevNandHostBytesWritten(devNum):
        Config.CONTENT.dev[devNum].initSmartAddLog.updata()
        nandBytesWritten = int.from_bytes(Config.CONTENT.dev[devNum].initSmartAddLog.nand_bytes_written.union.Raw_Value,
                                          byteorder="little")
        hostBytesWritten = int.from_bytes(Config.CONTENT.dev[devNum].initSmartAddLog.host_bytes_written.union.Raw_Value,
                                          byteorder="little")
        return nandBytesWritten, hostBytesWritten
    
    def checkWafvalue(self, wafValue, devNum):
        result = True
        nandBytesWritten, hostBytesWritten = self.getDevNandHostBytesWritten(devNum=devNum)
        realWAF = round(nandBytesWritten / hostBytesWritten, 2)
        if realWAF > float(wafValue):
            self.logger.error(f"Real WAF value [{realWAF}] of device [ {devNum} ] is higher than "
                                f"criteria {wafValue}.")
            result = False
        else:
            self.logger.info(f"[ {devNum} ]\tReal WAF value check passed!\t{realWAF}<={wafValue}")
        return result
```

**调用的命令/API：** `sudo ./lazarus_scaleflux -n <dev> -o get_waf --i-have-qualfied-this-command-on-test-system -p temp.waf`；`Config.CONTENT.dev[devNum].initSmartAddLog`（对应 `sfx-nvme sfx smart-log-add` 解析出的结构化对象）。

**Pass/Fail 判定：** `get_waf` 输出为空/含 "Invalid"/"command not found" 直接判失败；输出正常但解析出的 `realWAF > wafValue`（真实 WAF 比 API 报告的还高，说明 API 把 WAF 报"低"了）判失败。

**如果它 fail 了：**
- 先确认失败发生在哪一轮负载（JESD219 混合负载还是 128K 顺序写），两种负载对 GC/WL 的压力完全不同，能帮助缩小问题范围
- 现场手动执行 `sfx-nvme sfx smart-log-add <dev>`，分别记录 `nand_bytes_written`/`host_bytes_written`，用同样公式手算一遍 `realWAF`，和 API 报的 `wafValue` 对比，确认是 API 计算逻辑的问题还是脚本这边取数时机不对（两次取值中间如果又有其它后台 IO 插进来，会导致比对基准不一致）
- 检查测试开始前是否已经把盘格式化成 512 字节扇区（脚本要求 `originalBS != "512"` 时会先 `formatDevs(lbaf=0)`），扇区大小不一致会影响这类计数器的统计口径

---

### 3. `SFT_DriverLoadAndUnloadWithIO.py` — 驱动卸载在"有/无 IO"两种场景下的正确行为

**一句话：** 先在**无 IO** 的情况下反复 `modprobe -r nvme` 再重新加载 100 次，确认驱动能干净卸载、重载后设备正常回到 `live` 状态；再在盘上跑着后台 FIO randwrite 的情况下反复尝试卸载 100 次——这次**预期结果反过来**：卸载必须失败（驱动正确拒绝在有 IO 在途时被卸载），最后等背景 FIO 自然跑完，确认这一串反复的卸载尝试没有影响 IO 本身的正常完成。

**关键步骤：**

```231:249:Samanea_Scripts/SysFlexTest/SFT_DriverLoadAndUnloadWithIO.py
        fioexe.runFIO(mode=self.mode, blockSize=self.blockSize, testName=self.testname, iodepth=self.iodepth, fillSize=self.size,
                        filename=self.dev, randrepeat=self.randrepeat, runTime=self.runtime, output=self.fioOut, background=True)
        checkBackgroudFIOResultList += [self.fioOut+".sum"]
        time.sleep(10)
        ...
        # unload nvme driver for 10 times, expected result is failed to unload driver when nvme in use
        for loop in range (self.loops):
            self.logger.info("Unload driver with IO in loop {}".format(loop))
            ...
            cmdline = f"sudo modprobe -r {self.driverName}"
            self.systemCmd.sendSystemCmd(cmdline, checkPass=False, checkCode=1)   # 期望这条命令以退出码1失败
            ...
        self.logger.info("Expected result is failed to unload nvme driver when fio running on nvme card")
        self.stepEnd(result=self.checkDriver())
```

**调用的命令/API：** `sudo modprobe -r nvme` / `sudo modprobe nvme`；`FIO.FIO.runFIO(..., background=True)`；`SystemCmd.sendSystemCmd(cmdline, checkPass=False, checkCode=1)`（框架封装，显式要求这条命令必须以退出码 1 失败，如果命令意外返回 0，框架会自己先抛异常）。

**Pass/Fail 判定：** Step1 无 IO 时卸载/重载必须成功（`checkDriver()` 确认驱动重新出现在 `lsmod` 里）；Step2 有 IO 时 `modprobe -r` 必须失败且驱动全程保持存在；Step3 背景 FIO 必须在超时时间内正常结束。任意一步不满足判失败。

**如果它 fail 了：**
- 如果 Step2 里"有 IO 时卸载居然成功了"，这正是脚本历史（2026-07-20）新增的一整套 `dumpNvmeUnloadDebug` 调试代码想抓的场景——现场重点看当时 FIO 进程是不是真的还在跑（`ps -ef | grep fio`）、`/sys/module/nvme/refcnt` 引用计数是不是提前掉到了 0，这属于驱动层的疑似竞态，优先级较高，建议连同脚本自带的调试 dump 日志一起提给开发
- 如果是 Step1 卸载/重载本身失败，现场执行 `sudo lsof | grep nvme` 看是否有残留进程占用；脚本里已经有 `kill_nvme_cmd` 兜底清理逻辑，如果清理后还是不行，说明环境里有额外的占用源（比如监控/日志采集进程一直在读盘）
- 如果是 Step3 背景 FIO 超时未结束，先看 `.sum` 结果文件是否生成、内容是否正常，可能是 IO 本身在反复的卸载尝试期间被拖慢，而不是 FIO 真的挂死
- 脚本头部注释写明不能在 Tencent OS 上跑，如果在这类环境上失败，先确认是不是环境本身不支持

---

### 4. `SFT_TrimCorrectness.py` — Trim 之后重新写入的数据完整性

**一句话：** `write`/`randwrite`/`randrw` 三种 FIO 模式各自遵循同一套流程——先整盘 `blkdiscard` 做 Trim，再在同样区域用开启 `crc32c-intel` 校验的 FIO 把盘写满并读回校验，循环 10 遍——验证 Trim 过的区域被重新写入后，数据完整性和没做过 Trim 时完全一样，不会因为 Trim 导致后续读写出现数据错乱。

**关键步骤：**

```102:108:Samanea_Scripts/SysFlexTest/SFT_TrimCorrectness.py
    def __trimWholeDisk(self):
        self.stepStart()
        cmdLine = "sudo blkdiscard {}".format(self.dev)
        self.systemCmd.sendSystemCmd(cmdline=cmdLine)
        self.systemCmd.sendSystemCmd(cmdline="sudo sync")
        time.sleep(self.trimWaitTime)
        self.stepEnd()
```

**调用的命令/API：** `sudo blkdiscard <dev>`（整盘 Trim）；`FIO.FIO.runFIO(..., verify="crc32c-intel", verify_interval=4096, unlink=True)`。

**Pass/Fail 判定：** `blkdiscard` 本身执行失败，或 FIO 内部 crc32c 校验发现数据不一致（`DataMisCompare`/`CompareError`），或 FIO 整体报错，均判失败。

**如果它 fail 了：**
- 先确认是在哪种 mode（write/randwrite/randrw）下失败，三种 mode 分别对应顺序覆盖写、随机覆盖写、随机读写混合，能帮助缩小问题范围
- 如果是 crc32 校验不过（DMC），可以先怀疑 `trimWaitTime`（120秒）是否不够——Trim 命令下发后盘完成内部处理理论上不该需要主机等待才能保证正确性（这属于协议层该保证的语义），但如果怀疑是时序问题，现场可以先手动加长等待时间验证是否还能稳定复现
- 确认 `unlink=True`（每轮结束清理 FIO 校验状态文件）是否生效，如果上一轮的校验状态文件残留，可能导致误判为数据不一致

---

### 5. `SYS_DMCToolArtemis_RAWCheck.py` — Artemis 工具验证 RAW（Read After Write）时序竞争

**一句话：** 先用 Artemis（`dmc_test_tool`）后台跑两组不带校验的写/读 job（模拟持续的 IO 压力），再单独起一组"共享同一份校验表"（`share_verify_table=1`）的写+读 job，在同一段随机 100G LBA 区间上反复"刚写完 8K~128K 数据，立刻按相同地址读回校验"——即 RAW（Read After Write），验证并发/异步提交场景下不会读到过期或错误的数据。

**关键步骤：**

```103:118:Samanea_Scripts/SysDMCToolArtemis/SYS_DMCToolArtemis_RAWCheck.py
        self.toolPath,flag = self._extendModule.installDMCTool(force=True)
        self.logger.info("Print the flag %s" %flag)
        if flag ==0:
            self.submit_mode = 0
            self.cmd_mode = 0
            queue_depth = 1

        elif flag ==1:
            self.submit_mode = 1
            self.cmd_mode = 1
            queue_depth = 256
        else:
            self.submit_mode = 1
            self.cmd_mode = 0
            queue_depth = 1
        self.stepEnd()
```

```229:259:Samanea_Scripts/SysDMCToolArtemis/SYS_DMCToolArtemis_RAWCheck.py
            self.cfgFile2 = f"""device = "{dev}"
submit_mode = {self.submit_mode}   # 0: sync, 1: async
#sector_size = 4096
#global_verify = 1
interval = 10
#all jobs (limited to the same lba_range) share the same verify table
share_verify_table = 1
# rand_seed used for all internal random generate logic
rand_seed = 233

    [[jobs]]
    id = 1
    lba_range = ["{offset}G","{offset+100}G"]
    runtime =  {self.toolRunTime}
    loops = 0
    loop_interval = 0
    lba_step = "128k"

        [[jobs.cmd]]
        idx = 1
        type = "write"
        offset = 0
        length = ["8k","128k"]
        
        [[jobs.cmd]]
        idx = 2
        type = "read"
        offset = 0
        length = ["8k","128k"]
        verify = 1
    """
```

**调用的命令/API：** `ExtendModule.installDMCTool()`（探测内核/`liburing` 能力，决定走同步 `pread`/`pwrite` 还是异步 `io_uring` + NVMe Passthrough Command）；`sudo dmc_test_tool <config.toml>`（按 TOML 定义的 jobs/jobs.cmd 规则跑 IO 并做校验）。

**Pass/Fail 判定：** `dmc_test_tool` 进程返回非 0（`self.raiseFlag=True`）即判失败（`SamaneaError.CaseFail("Run dmc tool fail")`），失败原因通常是工具内部检测到读回的数据和它自己维护的"最近一次写入内容"记录不一致。

**如果它 fail 了：**
- 这是 DMC 类失败里最严重的一类，优先级最高——先确认是在同步（`submit_mode=0`）还是异步（`submit_mode=1`，io_uring）模式下出现的，两种提交路径底层实现完全不同，问题范围可以先按这个维度切开
- 现场查 `dmc_test_tool` 的详细输出（脚本用 `showLog=True` 把完整 stdout 记进主日志），定位到具体是哪个 job、哪个 LBA 读到了不匹配的数据
- 和 FIO 自己的 crc32/pattern verify 不同，Artemis 这里比对的是"共享校验表里记录的期望内容"，如果怀疑是工具本身维护校验表有 Bug（而不是盘真的返错数据），可以先降低 `queue_depth`/并发度重跑，观察问题是否和并发度强相关——越高并发越容易复现，说明更可能是 IO 时序竞争问题而不是固件问题
- 检查当时是否有其它进程（监控/日志采集等）意外对同一设备发起了 IO，干扰了 Artemis 自己维护的地址-数据映射假设

---

### 6. `SYS_EP_GetTbwDwpdByWAF.py` — 用实测 WAF 反推 TBW/DWPD 耐久参数

**一句话：** 先跑固定的顺序/随机写 precondition，记录一次 `nand_bytes_written`/`host_bytes_written`（通过 `sfx-nvme sfx smart-log-add`），再持续跑 36 小时指定的 workload，收工后再记录一次同样两个计数器，用"这段时间 NAND 侵入写入量的增量 ÷ 主机写入量的增量"算出这段时间的实测 WAF，再结合盘的物理容量和 NAND 的 PE Count 寿命，反推出这个 workload 对应的 TBW 和 DWPD，写入 CSV 留档——它不做 Pass/Fail 判定，产出的是一份供产品/客户查阅的耐久能力报告。

**关键步骤：**

```105:114:Samanea_Scripts/SysEnduranceParameter/SYS_EP_GetTbwDwpdByWAF.py
    def getNandData(self):
        getNandBytesWrittenCmd = "sfx-nvme sfx smart-log-add /dev/nvme0n1 | grep nand_bytes_written | awk -F ':' '{print $3}'"
        getHostBytesWrittenCmd = "sfx-nvme sfx smart-log-add /dev/nvme0n1 | grep host_bytes_written | awk -F ':' '{print $3}'"
        getPECountInfoCmd = "sfx-nvme sfx smart-log-add /dev/nvme0n1 | grep  wear_leveling | awk -F ':' '{print $5}'"
        deleteSpaceCmd = "sed 's/^[ \t]*//g' | sed 's/[ \t]*$//g'"
        nandBytesWrittenResult = self.shellCommand.shellGetOutput(cmd=getNandBytesWrittenCmd, extendCmd=deleteSpaceCmd)
        hostBytesWrittenResult = self.shellCommand.shellGetOutput(cmd=getHostBytesWrittenCmd, extendCmd=deleteSpaceCmd)
        peCountResult = self.shellCommand.shellGetOutput(cmd=getPECountInfoCmd, extendCmd=deleteSpaceCmd)

        return nandBytesWrittenResult, hostBytesWrittenResult, peCountResult
```

```173:180:Samanea_Scripts/SysEnduranceParameter/SYS_EP_GetTbwDwpdByWAF.py
            # calculate the waf, tbw, dwdp
            hostBytesWrittenDiff = int(afterHostBytesWrittenResult - beforeHostBytesWrittenResult)
            nandBytesWrittenDiff = int(afterNandBytesWrittenResult - beforeNandBytesWrittenResult)
            waf = round(nandBytesWrittenDiff/hostBytesWrittenDiff, 2)
            tbwGBytes = round(physicalCapacity * totalPECount/waf, 2)
            tbwPBytes = round(tbwGBytes / 1000 / 1000, 2)
            dwpdThreeYears = round(tbwGBytes/365/3/logicalCapacity, 2)
            dwpdLifeYears = round(tbwGBytes/365/totalDriveLife/logicalCapacity, 2)
```

**调用的命令/API：** `sfx-nvme sfx smart-log-add <dev>`（用 `grep`+`awk` 现场解析文本，和 `SYS_API_getWAF.py` 里 `Config.CONTENT.dev[devNum].initSmartAddLog` 是同一份底层数据的两种不同取法，和 [CustomerTool学习指南](17_CustomerTool_学习指南.md) 里的 `sfx-nvme` 是同一个命令族）；`sfx-status | grep 'Compression Ratio'`。

**Pass/Fail 判定：** 脚本没有显式的 Pass/Fail 判定（`stepEnd()` 不带 `result=`），本质是一个数据采集/计算脚本，只要执行过程不抛异常就算跑完，结果是否合理需要人工核对 CSV 里的 WAF/TBW/DWPD 数值。

**如果它 fail 了：**
- 如果是脚本执行异常（比如 `smart-log-add` 解析出来的是空字符串导致后面除法报错），现场手动执行同一条 `sfx-nvme sfx smart-log-add` 确认输出格式没变——这类脚本对 CLI 输出的文本格式（`grep`+`awk` 按列切）非常敏感，工具输出格式一改就容易解析出错
- 如果脚本跑完了但 CSV 里的 WAF/TBW/DWPD 数值明显不合理（比如 WAF 小于 1，或 DWPD 远超预期），先确认 `physicalCapacity`/`logicalCapacity`/`totalPECount`/`SN`/`fwVersion` 这几个脚本里手工写死的值，是否对应当前测试的这块盘——换一块盘测试前要记得同步更新这些值
- 确认 36 小时的 workload 是否真的跑满了 `patternRunTime`，如果中途被打断，前后两次计数器记录之间的时间窗口和预期不一致，算出来的 WAF 会失真

---

## 推荐精读顺序

| 阶段 | 类别 | 建议脚本 | 为什么这么排 |
| --- | --- | --- | --- |
| 1 | Apple API 基础用法 | `SYS_API_printInfoCheck.py` | 先吃透"调用 Apple 定制 API → 和框架自己拿到的真值交叉比对"这套本目录最基础的范式 |
| 2 | Apple API 耐久参数 | `SYS_API_getWAF.py` | 引出 WAF 概念和双重验证思路，为后面 `SysEnduranceParameter` 目录做铺垫 |
| 3 | 驱动稳定性 | `SFT_DriverLoadAndUnloadWithIO.py` | 学习"有 IO 时预期结果反过来"这种容易被忽略的测试设计，同时熟悉驱动加载/卸载相关排查手段 |
| 4 | Trim 正确性 | `SFT_TrimCorrectness.py` | 巩固 Trim + crc32 verify 这套组合，篇幅短、逻辑直接，适合快速上手 |
| 5 | IO 时序竞争 | `SYS_DMCToolArtemis_RAWCheck.py` | 理解 Artemis 工具的 TOML 配置结构和 `share_verify_table` 机制，这是本目录最有技术含量的部分 |
| 6 | 耐久参数计算 | `SYS_EP_GetTbwDwpdByWAF.py` | 收尾，把 WAF 落到 TBW/DWPD 这两个更贴近产品宣传的指标上，完整走一遍"测 WAF → 算耐久"的产业逻辑 |

---

## 小结：这个目录教会你什么

读完这4个目录之后，你应该已经能：
- 理解"客户定制 API"（Apple 这套 `lazarus_scaleflux` 工具）和 NVMe 标准命令、ScaleFlux 自己的 `sfx-*` 工具族是三套不同的东西，但测试思路是共通的——调用接口，再和其它渠道拿到的"真值"交叉比对
- 认识到测试设计里"预期结果可能是反过来的"——`SFT_DriverLoadAndUnloadWithIO.py` 里有 IO 时卸载驱动**必须失败**才算 Pass，读脚本时不能想当然套用"成功=通过"的直觉
- 理解 WAF/TBW/DWPD 三个耐久性指标之间的换算关系：WAF 是瞬时/区间的写放大比值，TBW 是全生命周期总写入量，DWPD 是 TBW 换算成"每天写几遍全盘"的直观表达，三者由同一组 `nand_bytes_written`/`host_bytes_written` 原始计数器算出
- 掌握 Artemis（`dmc_test_tool`）这个专用工具的核心机制——`share_verify_table` 让多个并发 job 共享同一份"最近写入记录"，从而能验证 FIO 自带 verify 机制覆盖不到的**跨 job/跨线程 IO 时序竞争场景**（RAW/WAR/WAW）
- 巩固"多路径交叉验证"这一在 [CustomerTool学习指南](17_CustomerTool_学习指南.md) 里也反复出现的核心测试范式：同一份数据（WAF、事件日志、设备身份信息）从两条不同渠道拿到，必须一致
- 认识到并不是所有脚本都有明确的 Pass/Fail 判定——`SYS_EP_GetTbwDwpdByWAF.py` 这类"数据报告类"脚本，交付物是一份 CSV 而不是简单的通过/失败，排查思路也要从"哪一步抛异常"切换成"哪个数值不合理"
- 学会区分"环境/脚本维护问题"和"产品真实 Bug"——版本号硬编码没同步更新、CLI 输出文本格式解析对不上，这类问题在这几个小目录里出现频率不低，遇到失败先排除这类可能性再往下深挖
