# `Samanea_Scripts/SysDualPort/` 学习指南

> 编号接续 `08_SysPI_学习指南.md` 之后，本篇为 `09`。

## 这个目录测的是什么

`SysDualPort` 是**双端口（Dual Port）NVMe SSD专项目录**，41个脚本全部以 `SYS_DualPort_` 开头。双端口是一种高端企业级SSD特性：**一块物理SSD同时拥有两个独立的PCIe端口**，可以分别插到两台不同的服务器（或者同一台服务器的两条不同PCIe链路）上，两个端口内部共享同一份存储介质（NAND）。这是为了实现**高可用（HA）**——当一台服务器/一条链路故障时，另一台服务器依然能通过另一个端口继续访问这块盘上的数据，不丢数据、业务不中断。这是企业存储、云存储场景（多路径存储阵列）的核心特性之一。

本目录测的就是"双端口这个特性本身工作正常"：两个端口看到的盘信息要一致、两个端口读写同一份数据要一致、一个端口出问题（Reset/断电）不能影响另一个端口的正常访问、以及Linux原生Multipath/Device Mapper Multipath这类"自动故障切换"机制配合双端口盘能正常工作。

## 前置概念：双端口专属术语

| 术语 | 含义 |
| --- | --- |
| **Port X / Port Y（双端口）** | 同一块物理盘的两个PCIe端口，在OS里各自表现为独立的`/dev/nvmeXnY`设备（有各自独立的Controller，即各有自己的`cntlid`），但因为共享同一份物理存储介质，从Port X写入的数据理论上能从Port Y读出来（如果NS没有做Private隔离）。框架用 `self.getDualPortInfo()` 按序列号（SN）把两个端口的设备路径配对，再用 `self.splitDualPortList()` 拆成"所有Port X列表"和"所有Port Y列表"两组，方便脚本分别操作 |
| **Private NS（私有命名空间）** | 双端口盘可以创建"只属于某一个端口"的私有NS（`privateDev`参数），另一个端口看不到/访问不了这个NS——这是测试"NS级别的端口隔离性"的基础，`AttachAndDetach`等脚本会创建私有NS，再通过Detach/Attach把它在两个端口间"搬家" |
| **NS Attach/Detach（跨端口迁移）** | NVMe标准的Namespace Management命令：`detachNS`把NS从当前Controller上摘下来，`attachNS`把它挂到另一个Controller（即另一个端口）上。本目录大量脚本用这组命令模拟"运维场景下把存储资源从一台服务器迁移到另一台服务器"，并在迁移前后验证数据完整性(md5/crc32) |
| **原生NVMe Multipath（`nvmeCoreMultipath=Y`）| Linux内核`nvme-core`模块自带的多路径功能（开启后不需要额外装`multipath-tools`），能自动发现同一个盘的多条路径并选一条作为Active路径。脚本里通过`sys.argv.append('--nvmeCoreMultipath=Y')`开启，通过`self.setMultiPathIOPolicy("numa")`设置选路策略（比如按NUMA节点亲和性选路），核心API是`self.getActivePCIePath(dev)`——通过`nvme primary-ctrl-caps`拿到当前生效的cntlid，再在`/sys/class/nvme/nvmeX/cntlid`里反查出对应的PCIe地址，从而知道"当前实际在走哪个端口" |
| **DM Multipath（Device Mapper Multipath）** | 传统Linux多路径方案（`multipathd`+`device-mapper`），比原生NVMe Multipath更早出现、更通用（也用于SAS/FC等其它存储协议），脚本名里带`EnableDMMultiPath`的用这套方案做等价测试 |
| **主动路径故障切换（Failover）测试套路** | `*EnableMultiPath`系列脚本的核心逻辑：先起后台IO，用`getActivePCIePath`查出"当前IO实际在走哪个端口"，然后**专门去Reset这个当前活跃的端口**（而不是随便选一个），验证Multipath机制能自动把IO切到另一个端口继续跑，且切换过程中fio不会被直接杀死（允许瞬间IO error，但不允许`signal=9/15`被kill） |
| **2 Machines（跨物理机协同测试）** | 双端口盘的真实使用场景往往是"插在两台不同的物理服务器上"，因此一部分脚本名带`2Machines`：需要`machines.json`里配置好两台机器的IP，测试时**一台机器跑Server脚本、另一台自动通过SSH/远程执行方式跑对应的Client脚本**（`self.getDualPortHostsIP()`+`runDualPortClientScriptThread`），两边通过TCP Socket通信协调节奏（比如"我这边写完了，你去读校验"），这是本目录里概念上最"重"的一类脚本 |
| **`sfx-status`/`smart-log`/`nvme list`双端口信息一致性** | 由于两个端口对应同一块物理介质，很多"状态类"信息（容量、压缩率、Critical Warning、SN等）从两个端口查出来必须完全一致——`CommenInfoCheck`等脚本专门做这种"横向比对"，这也是双端口最基础、最容易被忽视的正确性要求 |

---

## 子分类

| 分类 | 特征 | 核心测试意图 | 代表脚本 |
| --- | --- | --- | --- |
| 1. 双端口基础信息一致性 | `CommenInfoCheck` | 两个端口的sfx-status/smart-log/nvme list/电源状态等信息必须一致，格式化后依然一致 | `SYS_DualPort_CommenInfoCheck.py` |
| 2. NS Attach/Detach跨端口迁移 | `AttachAndDetach`、`ResetMixNSManager`、`RandNSMixPF`、`CheckShareNSWith2Machines` | 私有NS在两个端口间搬家(Detach+Attach)时数据完整性、以及NS管理操作和Reset/断电叠加 | `SYS_DualPort_AttachAndDetach.py` |
| 3. 单端口Reset不影响另一端口IO（无Multipath） | `ResetMixIO`、`ResetMixRWWithVerify`、`ResetMixFormatSanitize`、`ResetMixChangeCapacityEnableMultiPath`外的基础版、`FileSystemWithPF`、`SystemPFWithIO` | 两个端口作为独立设备直接暴露给同一台主机，验证一个端口Reset/断电时另一个端口的IO完全不受影响(不依赖任何多路径软件层) | `SYS_DualPort_ResetMixIO.py` |
| 4. 原生NVMe Multipath故障切换 | `IOWithResetEnableMultiPath`、`ResetMixIOEnableMultiPath`、`ResetMixIOEnableMultiPathWithFileSystem/MultiPartitions`、`ResetMixSytemPFWithIOEnableMultipath/WithVerifyEnableMultipath`、`ResetMixFWUpdateEnableMultiPath` | Linux nvme-core原生多路径下,Reset活跃路径能自动failover到另一路径,IO不中断(允许瞬时错误但不能被kill) | `SYS_DualPort_IOWithResetEnableMultiPath.py` |
| 5. DM Multipath故障切换 | `IOWithResetEnableDMMultiPath` | 传统device-mapper多路径方案下的等价failover验证 | 归入类别4对比阅读 |
| 6. 双物理机协同测试(2Machines) | `RWWithVerify2MachinesClient/Server`、`FileSystemVerify2MachinesClient/Server`、`PerformanceDataCollection2MachinesClient/Server`、`ResetMixIO2MachinesClient/Server`、`ResetMixFWUpdate2MachinesClient/Server`、`RandomScriptRun2MachinesWith1Day/10H/3Days`、`IOResetWithSystemPFClient/Server` | 双端口盘真实插在两台不同物理服务器上,两台机器协同(一写一读/一个IO一个Reset)验证跨主机数据一致性和高可用能力 | `SYS_DualPort_RWWithVerify2MachinesServer.py` + Client |
| 7. 多分区/多NS叠加读写校验 | `RWWithMultiPartitions`、`RWWithVerifyMultiNS`、`WriteOverlapAndBothReadWithExt4MultiPartitions` | 两个端口分别挂载多分区/多NS并发读写同一份物理介质,验证overlap写入/跨端口读取的数据一致性 | `SYS_DualPort_WriteOverlapAndBothReadWithExt4MultiPartitions.py` |

**环境依赖提醒：** 几乎所有脚本`<RESOURCE>`都标注`DualPort`（需要双端口盘+两条PCIe链路环境），带`2Machines`的额外标注`DualPort-2`（需要两台物理机，且要维护好`machines.json`里的IP配置和SSH互信）；`ResetMixSytemPF...`系列还需要`PowerSwitch`（断电设备）。如果现场只有单机环境或者没配好`machines.json`，`2Machines`系列脚本会在连接阶段直接失败，这属于环境问题而非产品Bug。

---

## 5 个代表脚本精读

### 1. `SYS_DualPort_CommenInfoCheck.py` — 双端口信息一致性（建议第一个读）

**一句话：** 分别对两个端口执行`sfx-status`/`nvme smart-log`/`sfx-nvme sfx smart-log-add`/`nvme list`/Get Power Feature，逐字段比对两边的值必须一致（`PCIe Link Status`例外，只要求都是"Width x2"），然后跑一轮fio、格式化一个端口，再重复比对，验证"共享介质的状态类信息不会因为从哪个端口查而产生偏差"。这是理解双端口"同一份介质、两个入口"这个核心概念最直接的入门脚本。

**关键步骤：**

```111:151:Samanea_Scripts/SysDualPort/SYS_DualPort_CommenInfoCheck.py
    def dualPortSFXCompare(self):
        sfxDict = {}
        for sn in self.devDPInfo:                              # 按SN分组,同一SN下有两个端口的设备路径
            for devInfo in self.devDPInfo[sn]:
                cmdLine="sudo sfx-status %s" %devInfo
                out = self.systemCmd.sendSystemCmd(cmdLine, ...).split("\n")
                ...(解析出sfxStatusCheckList里定义的各个字段)
        for snKey in sfxDict.keys():
            for key in self.sfxStatusCheckList:
                if key == "PCIe Link Status":
                    if not ("Width x2" in ... and "Width x2" in ...):
                        raise SamaneaError.CaseFail(...)          # 链路宽度只要求都是x2,不要求数值完全一样
                else:
                    if sfxDict[snKey][0][key] != sfxDict[snKey][1][key]:
                        raise SamaneaError.CaseFail(...)          # 其它字段要求两端口完全相等
```

**调用的命令/API：** `self.getDualPortInfo()`（按SN配对双端口设备）；`sfx-status`/`nvme smart-log`/`sfx-nvme sfx smart-log-add`/`nvme list`；`SpecStruct.Feature().setFeature/getFeature(featureId=0x2)`（Power Management Feature，双端口下从一个端口Set，另一个端口Get应该看到同一个值，因为电源状态是整块盘共享的）。

**Pass/Fail 判定：** 任意一个受检字段两端口数值不一致，或`PCIe Link Status`任一端口不是"Width x2"，即判 `CaseFail`。

**如果它 fail 了：**
- 先确认失败的具体字段，分成两类处理：一类是"应该完全共享"的字段（容量、压缩率、SN、Critical Warning等）——不一致说明控制器在双端口场景下状态同步出了问题，属于比较严重的产品Bug；另一类是链路宽度问题——现场用`lspci -vvv`检查两个端口各自的PCIe插槽/线缆连接是否正常
- Power Feature（Set/Get）不一致时，现场分别在两个端口执行`nvme get-feature <dev> -f 0x2`确认实际生效值，确认是"设置没同步"还是"查询本身读错了"
- 如果是格式化后（Step 4）才出现不一致，重点看是否是格式化这个操作本身在双端口场景下有特殊的状态清空/同步逻辑没处理好

---

### 2. `SYS_DualPort_AttachAndDetach.py` — 私有NS跨端口"搬家"

**一句话：** 在Port X上创建若干私有NS，写入数据（fio md5/crc32校验），然后把这些NS从Port X的Controller上Detach，再Attach到Port Y的Controller上，从Port Y读出数据验证一致，然后反向操作把NS再搬回Port X验证一次——这是验证"数据跟着NS走、不跟着端口走"这一核心特性的关键脚本。

**关键步骤：**

```184:200:Samanea_Scripts/SysDualPort/SYS_DualPort_AttachAndDetach.py
            for portXDevNvme in detachDict:
                ...
                self.idfyCtrlInstPortX.idfyCtrl(devNum=portXDevNvme)     # 拿到Port X当前的Controller ID(cntlid)
                self.idfyCtrlInstPortY.idfyCtrl(devNum=portYDevNvme)     # 拿到Port Y当前的Controller ID
                for nsid in nsidList:
                    self.NS.detachNS(devNum=portXDevNvme, ctrlID=self.idfyCtrlInstPortX.cntlid, nsid=nsid)  # 从X摘下来
                    self.NS.attachNS(devNum=portYDevNvme, ctrlID=self.idfyCtrlInstPortY.cntlid, nsid=nsid)  # 挂到Y上
                for devNvme in [portXDevNvme, portYDevNvme]:
                    self.NS.reset(devNum=devNvme)                        # 让OS重新扫描,识别新的NS归属
```

**关键设计点：** Attach/Detach操作对象是"NS + 目标Controller的cntlid"这一对组合，不是简单的"设备路径"——因为同一个NS理论上可以被多个Controller共享/独占访问，NVMe规范用`cntlid`精确指定"这个NS现在归哪个Controller管"。搬家之后必须发送`reset`让操作系统重新识别新的`/dev/nvmeXnY`映射关系，否则OS看到的设备树和实际的NS归属会不同步。

**Pass/Fail 判定：** 每一轮写入(`checkSatus(fioFile=...)`)、以及从另一端口读出后md5/crc32的verify结果，任一失败即`CaseFail`。

**如果它 fail 了：**
- 先确认是"Detach/Attach操作本身失败"（现场用`nvme list-ns <dev>`/`nvme id-ctrl <dev>`确认NS当前实际归属的Controller）还是"数据校验失败"（说明NS搬家成功了，但数据本身在搬家过程中损坏或读错了位置）
- 如果是数据校验失败，重点检查搬家后`self.getDevInfo(devNum=, nsid=)`解析出来的设备路径是否真的对应正确的NS——同一个nsid在两个端口上映射到的`/dev/nvmeXnY`编号可能不同，脚本里专门维护了`nsidIOInfo`/`devNvmeIOMap`这类映射表，如果映射逻辑本身有问题会读到错误的NS
- `reset`之后如果`/dev/nvme*`没有正确更新（现场跑`sudo ls /dev/nvme*`确认），可能是OS重新扫描超时，需要多等几秒或手动`nvme reset`重试

---

### 3. `SYS_DualPort_IOWithResetEnableMultiPath.py` — 原生Multipath故障切换（核心场景）

**一句话：** 开启Linux原生NVMe Multipath（`nvmeCoreMultipath=Y`）并设置NUMA选路策略，起后台IO后先探测"当前IO实际走的是哪个PCIe端口"（活跃路径），然后**专门对这个活跃端口发Reset**，验证Multipath机制能在几十秒内自动切换到另一个端口继续提供服务，且fio进程全程不会被直接kill掉（只允许出现瞬时IO error）。这是双端口"高可用"这个核心价值主张最直接的验证脚本。

**关键步骤：**

```100:171:Samanea_Scripts/SysDualPort/SYS_DualPort_IOWithResetEnableMultiPath.py
    def getActivePCIePath(self, dev):
        # 1. nvme primary-ctrl-caps 拿到当前主控制器的cntlid(避免设备名漂移问题)
        cmdline = f"sudo nvme primary-ctrl-caps {dev} ... | grep cntlid ..."
        # 2. 在 /sys/class/nvme/nvme*/cntlid 里反查出对应的nvme控制器名
        # 3. 读该控制器的 /sys/class/nvme/nvmeX/address 拿到真实PCIe地址
        # 4. nvme list -v 用PCIe地址反查出命名空间名(nvmeXcYnZ格式)
        return cntlid, pciAddr, namespaceName
```

```296:322:Samanea_Scripts/SysDualPort/SYS_DualPort_IOWithResetEnableMultiPath.py
        cntlid, activePciAddr, namespaceName = self.getActivePCIePath(testDev)   # 先查出当前活跃路径
        resetType = random.choice(self.resetexe.pcieResetListEnableMultiPath)
        resetInfo = self.resetexe.resetEnableMultiPath(portAddr=activePciAddr, resetType=resetType, restore=False)  # 专门Reset活跃路径
        time.sleep(sleepTime)
        self.resetexe.resetEnableMultiPath(portAddr=activePciAddr, resetType=resetType, resetInfo=resetInfo)         # 恢复该路径
```

```326:337:Samanea_Scripts/SysDualPort/SYS_DualPort_IOWithResetEnableMultiPath.py
        self.fioexe.waitBgFioFinish(timeout=600, checkFioResult=True)
        self.logger.info("FIO returned 0 after reset; IO errors in summary files are expected")
        self.checkFioNotKilled(fioFileList=tmpFileList)      # 只要求"没被kill",不要求"零错误"
```

**关键设计点：** 判定标准不是"IO过程中零错误"，而是"IO没有被信号杀死"（`checkFioNotKilled`专门检查`got signal=9|signal 15`），因为故障切换瞬间必然会有短暂的IO超时/错误，这是**预期内**的正常现象，测试真正要验证的是"切换后能自愈、进程不会被异常终止"——这个宽松而合理的判定标准是理解本类脚本的关键。

**Pass/Fail 判定：** ①`getActivePCIePath`失败拿不到活跃路径直接`CaseFail`（连测都测不了）；②故障切换后fio进程被signal 9/15杀死→`CaseFail`；③其余瞬时IO error视为预期行为，不判失败。

**如果它 fail 了：**
- 先看是"探测活跃路径失败"还是"切换后fio被kill"，前者是脚本/环境适配问题（比如`nvme primary-ctrl-caps`命令在当前nvme-cli版本上输出格式变了），后者才是真正的故障切换能力问题
- fio被kill → 现场检查`dmesg`，确认切换耗时是否超过了fio的IO超时阈值（默认IO超时后内核多路径层应该自动重试到另一路径而不是让请求一直挂到被上层杀掉）
- 如果切换后IO能继续但性能长时间没有恢复 → 用`multipath -ll`或`nvme list -v`确认切换后的路径状态是否正确标记为Live，是否卡在了"正在恢复中"的中间状态

---

### 4. `SYS_DualPort_RWWithVerify2MachinesServer.py`（配对 `...Client.py`）— 双物理机协同验证

**一句话：** 这是一对脚本，需要在两台不同物理服务器上分别启动（`machines.json`里配置好双方IP）。Server端先通过SSH远程在另一台机器上启动Client脚本，然后双方通过TCP Socket"轮流"进行"一方写入(md5/crc32校验)→通知另一方从它自己那侧的端口把刚才写的数据读出来验证"，反复循环，验证从物理机A写入的数据，能从物理机B（通过盘的另一个端口）正确读出——这是双端口"两台服务器共享同一块盘"这个使用场景最直接、最贴近真实部署的验证方式。

**关键步骤（Server端）：**

```130:190:Samanea_Scripts/SysDualPort/SYS_DualPort_RWWithVerify2MachinesServer.py
        localIP, remoteIP = self.getDualPortHostsIP()                    # 从machines.json解析出本机/对端IP
        threadScriptIns = TestBase.SamaneaThread(target=self.runDualPortClientScriptThread,
                                                  args=(remoteIP, remotePath, self.clienRunScript, args))
        threadScriptIns.start()                                          # 远程启动对端机器上的Client脚本
        conn, addr = tcpS.accept()                                       # 等待Client连接
        while testLoop < self.loopCnt:
            self.kwargsListTest = conn.recv(BUFSIZ).decode(COD)          # 收到Client刚写完数据的fio参数
            self.runFioThread(testLoop=testLoop, readFlag=True)          # 本机(通过另一个端口)读取并校验Client写的数据
            self.runFioThread(testLoop=testLoop)                        # 本机写入新数据
            conn.send(json.dumps(self.kwargsListTest).encode(COD))       # 把写入参数发给Client,让它去读校验
```

**关键设计点：** 双方交替扮演"写入者"和"验证者"的角色，且**验证方读取用的设备路径是自己本机看到的对端端口**（`devDPInfo[sn][0]`按SN配对），并不是通过网络传输实际数据内容——传输的只是"这次写了什么fio参数/文件名"这种元信息，真正的数据校验（md5/crc32）是双方各自在本机独立计算的，这样才能真正验证"物理介质层面数据的一致性"而不是"网络传输的可靠性"。

**Pass/Fail 判定：** 任一方`runFioThread`内部fio写入或md5/crc32校验失败，会把`self.retCode`设为非零，通过socket通知对端后双方一起结束并`CaseFail`。

**如果它 fail 了：**
- 先确认是哪一方（Server所在机器还是Client所在机器）报的错，日志里"Receive the data from client/server"附近能看到对方发来的状态
- 如果是连接阶段就失败（`tcpS.accept()`一直卡住）→ 检查`machines.json`里IP是否正确、对端机器上Client脚本是否成功启动（现场登录对端机器直接查进程）、`firewalld`是否真的被关闭（脚本会尝试`stop firewalld.service`，但如果权限不足可能没生效，端口21566被防火墙拦截会导致连不上）
- 如果连接正常但某一轮校验失败→这就是真正的数据一致性问题，记录清楚是哪台机器、哪个端口、什么时间点写入的数据在另一侧读取校验失败，这类问题复现需要两台机器同时保留现场，比单机测试的排查更麻烦，一定要第一时间保存两边的日志

---

### 5. `SYS_DualPort_WriteOverlapAndBothReadWithExt4MultiPartitions.py` — 单机场景下的overlap写入一致性

**一句话：** 不涉及网络/多路径软件层，直接在**同一台主机上**把两个端口都当作独立EXT4分区挂载：先在Port X上写满（触发"空间不足"），再在Port Y上对**相同的文件**做"overlap写"（覆盖写同一份逻辑内容），最后把两个端口都挂载起来，从两侧分别读出数据校验一致性——这是不依赖任何多路径抽象、最直接地验证"两个端口看到的是同一份物理数据"这个底层事实的脚本，也是本目录里概念上最简单的一类。

**关键设计点：** 这类"单机双路径同时可见"（不开Multipath）的场景，在真实使用中通常需要应用层自己协调谁写谁读（避免两边同时乱写导致数据竞争），脚本故意构造"先写满/再overlap覆盖"这种确定性的先后顺序，是为了在没有应用层协调机制的前提下，仍然能得到一个可预期、可验证的最终状态。

**Pass/Fail 判定：** 两个端口挂载后分别读取文件做md5/crc32校验，结果必须和"最后一次覆盖写"的内容一致（因为overlap写的语义是后写的覆盖先写的）。

**如果它 fail 了：**
- 先确认overlap写入的时间顺序是否符合预期（日志里两次写入的起止时间），如果"先写的"和"后写的"顺序在日志上就已经模糊不清，可能是测试脚本本身的时序控制问题而非产品Bug
- 如果顺序清楚但读出的数据既不是全部符合"先写"也不是全部符合"后写"（比如出现数据交织/损坏）→ 这是需要重点关注的问题，说明两个端口对同一物理区域的并发写入在控制器内部没有被正确地串行化处理
- 现场检查`fstrim`相关的Checkpoint（脚本Checkpoint里提到"fstrim verify"），确认失败是否发生在trim操作附近，trim和跨端口并发写的组合更容易暴露竟态问题

---

## 推荐精读顺序

| 阶段 | 类别 | 建议脚本 | 为什么这么排 |
| --- | --- | --- | --- |
| 1 | 基础信息一致性 | `SYS_DualPort_CommenInfoCheck.py` | 先建立"同一块盘两个入口"这个最基本的心智模型 |
| 2 | NS跨端口迁移 | `SYS_DualPort_AttachAndDetach.py` | 理解NS Attach/Detach + cntlid机制，这是后续很多脚本的公共操作 |
| 3 | 单机独立路径 | `SYS_DualPort_ResetMixIO.py`、`SYS_DualPort_WriteOverlapAndBothReadWithExt4MultiPartitions.py` | 在不引入Multipath复杂度前，先理解"两个独立设备+共享介质"这个最基础的隔离/一致性关系 |
| 4 | 原生Multipath故障切换 | `SYS_DualPort_IOWithResetEnableMultiPath.py` | 这是双端口"高可用"价值主张最核心的验证场景，务必吃透"允许瞬时错误、不允许被kill"的判定逻辑 |
| 5 | 跨物理机协同 | `SYS_DualPort_RWWithVerify2MachinesServer.py` + `...Client.py` | 概念上最贴近真实部署（两台服务器），也是脚本机制最复杂的一类，放在最后读 |

---

## 小结：这个目录教会你什么

读完 `SysDualPort` 之后，你应该已经能：
- 理解双端口SSD"一份介质、两个独立入口"的核心概念，以及为什么状态类信息（容量/SN/压缩率等）必须双端口一致，而IO/Reset层面两个端口又要能相互独立
- 看懂NS Attach/Detach + cntlid这套NVMe标准命名空间管理机制，这在双端口"资源搬家"场景里是核心操作
- 区分三种不同层次的"双端口+故障"测试：不带任何多路径软件的基础隔离测试、Linux原生NVMe Multipath自动failover测试、DM Multipath等价测试——三者验证的抽象层次不同，排查思路也不同
- 理解为什么故障切换类测试的判定标准是"不能被kill"而不是"零错误"——瞬时IO错误是故障切换过程中的预期现象，这个宽松而合理的判定思路在其它"故障恢复类"测试中也很常见
- 知道跨物理机协同测试（`2Machines`）的基本原理和常见连接失败排查方向（`machines.json`配置、防火墙、SSH远程执行），排查这类失败时要记得两台机器的日志都要看
