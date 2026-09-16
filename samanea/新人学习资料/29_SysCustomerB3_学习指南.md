# `Samanea_Scripts/SysCustomerB3/` 与 `SysCustomerIssue/` 学习指南

## 这个目录测的是什么

这篇文档把两个"客户定制"相关的目录放在一起讲，因为它们回答的是同一个问题的两个不同侧面——**"客户到底在意什么、真实出过的问题是什么样"**。

`SysCustomerB3` 共32个脚本，命名前缀`B3_NVMe_FUNC_`（功能，21个）或`B3_NVMe_RELIAB_`（可靠性，11个），编号直接对应大客户"B3"制定的一份正式验收规范文档——每个脚本的docstring里都有一段`<B3>`区块，用中文原样保留了"用例编号/用例名称/测试目的/测试策略/测试步骤/通过标准"，也就是说**这些脚本本质上是把客户的验收条款逐条翻译成了自动化代码**。读这个目录的价值在于：不同大客户往往有不同的验收侧重点（比如B3特别关心热插拔、FW升降级过程中的IO抖动、Trim后数据是否真的归零），这和我们自己内部制定的测试用例（回顾前面各`Sys*`目录）思路未必完全一致，读懂它能让你理解"产品交付给客户前，客户视角最后会验什么"。

`SysCustomerIssue` 共24个脚本，命名前缀`SYS_CI_`（Customer Issue）。这是**全部学习资料里最贴近"真实世界"的一批脚本**——几乎每个脚本的`<DESCRIPTION>`开头都直接写着一个真实的问题单号（例如`Verify bug MYR-4461`、`Customer issue :#12552 (Ali - IO delay to 2ms due to gc free block)`、`Vanda ticket Number #10258`），脚本的每一步都是"把当时那个真实fail case的复现条件、复现步骤、以及判断问题是否修复的检查点"原样固化下来。对新人来说，这批脚本比任何培训文档都更直观地回答了"一个真实bug是怎么被发现、怎么被复现、又是怎么变成一条可以在每次FW发布前自动跑一遍的回归用例"——这正是测试工程师日常工作里最核心的一种能力。

## 前置概念：专属术语

| 术语 | 含义 |
| --- | --- |
| **`<B3>`验收条款 + 用例编号（FUNC/RELIAB）** | `SysCustomerB3`里每个脚本docstring末尾都有一段`<B3>`区块，逐字保留客户方的中文验收文档条款：`用例编号`（如`B3_NVMe_FUNC_00007`，与脚本文件名一一对应）、`用例名称`、`测试目的`、`测试策略`（通常是"新品导入,FW发布前完成"）、`最小样本量要求`（单卡/满配/多盘等硬件规模要求）、`测试步骤`、`通过标准`。读一个陌生的B3脚本，第一步永远是先读这段中文条款，再去对照Python代码里的`stepDescription`确认代码是否严格覆盖了条款里的每一步 |
| **cont续测机制（"loop断点"）** | 像`B3_NVMe_RELIAB_00001/00005`这类要跑1000轮AC/reboot cycle、耗时1天以上的用例，都用`cont = self.pcexe.powerCycle(getContFlag=True)`在每轮开始前读取上一次记录的进度（`testLoop`、`insideStepId`等），一旦中途环境重启或用例被打断，重新执行脚本时会自动从上次的轮次续跑，而不是从第1轮重新开始——这对动辄以"天"为单位的可靠性用例是必需的基础设施 |
| **`powerType`/`driverType`命令行开关** | 几乎每个脚本开头都有`sys.argv.append('--driverType=1')`、`sys.argv.append('--powerType=1')`这类代码，用来指定驱动加载方式和断电注入方式（`powerType=1`为AC掉电、`3`为PF/安全掉电、`4`为reboot），同一套"跑IO+掉电+读校验"的框架代码，靠这个参数区分出AC cycle、reboot cycle、PF等不同的可靠性用例 |
| **IOStat Drop Time（IO掉底时长）** | `B3_NVMe_FUNC_00012_15`（FW升降级带IO）用`self.fioexe.startIOStat(...)`在FW升级/降级操作前后采样IO速率，通过`checkIOStatDropTime`检查IO速率跌到0或严重下降的持续时间是否超过阈值（脚本里设为3秒）——这是验证"在线升级FW不能明显影响正在跑的业务IO"这条客户验收标准的具体实现方式，对应`<B3>`里"升级时间不超过MTFA,对IO影响时间不超过1秒"的条款 |
| **EC（Erase Count）/ Wear Leveling 阈值** | `B3_NVMe_RELIAB_00011`（Wear Leveling Test）通过`SpecStruct.SmartLogAdd`里的`wear_leveling.union.wear_level.Max_PE_Cnt`/`Min_PE_Cnt`字段读取全盘各闪存块的最大/最小编程擦除次数（PE Count，等同于EC），核心验证逻辑是**最大值与最小值之间的差值不能超过厂商设计的磨损均衡阈值**（脚本里用300作为示例阈值），差值越小说明磨损越均衡，寿命利用越充分 |
| **UUID（NS Descriptor）一致性** | 每个NVMe命名空间可以有一个持久化的UUID标识（`nvme ns-descs`命令查询，脚本里封装成`self.nvmecmds.nvmeNSDescs(dev=...)`）。多个`SYS_CI_CheckUUID*`脚本验证的核心规则是：**无论对盘做多少次`nvme format`或`nvme reset`，这个UUID都不应该发生变化**——这是客户用来在系统层面稳定识别一块盘身份的关键字段，一旦漂移会导致上层管理软件"认错盘" |
| **`read_ecc_cnt` 与长时间 Idle 数据保持（Data Retention）** | `SYS_CI_LongIdleFullDriverAndUnalignWrite`系列脚本用`sfx-nvme sfx smart-log-add`里的`read_ecc_cnt`字段（ECC纠错触发次数）作为"数据是否发生了电荷流失、需要读重试纠正"的间接指标——盘写满数据后断电、物理拔出闲置24小时以上再插回读取，如果`read_ecc_cnt`明显增长说明ECC纠错介入变多，属于长时间数据保持能力的正常观测点而非直接判失败依据 |
| **fio `rate` 限速 + GC Free Block（"跑得慢反而更容易踩坑"）** | `SYS_CI_RandRWWithRate6M10M`复现的是一类反直觉的真实问题：host侧故意把IO压得很低（fio `rate=6m,10m`，远低于盘的峰值性能），结果盘的后台GC因为**长期收不到足够的前台IO信号去主动整理free block**，导致free block在某个时刻突然耗尽、集中触发大量GC，反而造成IO延迟骤增甚至瞬间掉0——这提醒我们，可靠性测试不能只测"跑到最快"，也要测"跑得很慢但长期持续"这种客户现场真实存在的负载模式 |
| **DST（Device Self Test）扩展自检 + 异常中断** | NVMe标准命令`nvme device-self-test`可以触发一次"扩展自检"（extend DST），耗时可达几十分钟。`SYS_CI_DeleteNSDuringExtendDST`/`SYS_CI_UninstallNvmeDriveDuringExtendDST`验证的是：**自检正在进行时，如果用户删除了命名空间或拔掉了驱动，自检必须能被正确中止（abort），且盘本身不能因此进入异常状态** |
| **Exceed 保护状态 + Critical Warning / `thermal_throttle_status`** | `SYS_CI_FormatWithIOAfterExceed`里的"Exceed status"指盘因容量耗尽/写入超限而进入的一种保护性状态；`SYS_CI_CheckWaringInfoAndThrottle`则通过`nvme set-feature -f 0x4`（温度阈值Feature）人为把阈值调到极限，配合物理调低风扇转速把盘烤到高温，验证`sfx-status`的`Critical Warning`字段（如`Temperature too high`）和`sfx-nvme sfx smart-log-add`里的`thermal_throttle_status`计数是否被正确触发——这两类脚本共同点是"人为把盘推到某种边界保护状态，再验证保护机制和状态展示是否正确" |

---

## 子分类

| 来源 | 分类 | 覆盖编号/命名 | 核心测试意图 | 代表脚本 |
| --- | --- | --- | --- | --- |
| B3-FUNC | 带内/带外信息核对 | `00001`~`00004`、`00003_1` | 无IO/有IO/带外(BMC-Redfish)/带内带外同时查询下，`nvme list`/`smart-log`/`smartctl`/`smart-log-add`等信息是否与规格书一致 | `B3_NVMe_FUNC_00001.py` |
| B3-FUNC | 热插拔 | `00006`~`00009` | Surprise(暴力)/Noticed(正常通知)两种插拔方式，各自带IO/不带IO场景下数据完整性与识别正常性 | `B3_NVMe_FUNC_00007.py` |
| B3-FUNC | 固件升降级 | `00011_14`、`00012_15`、`00013` | 带IO/不带IO下FW升降级功能正确性，以及升级过程中异常掉电的恢复能力 | `B3_NVMe_FUNC_00012_15.py` |
| B3-FUNC | 格式化 / Trim / 裸盘操作 | `00020`、`00021`、`00033` | 文件系统格式化分区、裸盘格式化、多NS并发Trim、Trim与写冲突/掉电叠加场景 | `B3_NVMe_FUNC_00033.py` |
| B3-FUNC | 特性与外围功能 | `00017`、`00019`、`00022`、`00024`、`00025`、`00035` | 指示灯、boot流程、Telemetry日志抓取对IO的影响、Feature功能、数据摇摆等周边功能点 | `B3_NVMe_FUNC_00022.py` |
| B3-RELIAB | 电源循环可靠性 | `00001`~`00006` | reboot/AC/DC三种掉电方式，各自带IO（业务负载中掉电）/不带IO（Idle状态掉电）场景下的1000轮循环稳定性 | `B3_NVMe_RELIAB_00005.py` |
| B3-RELIAB | 介质可靠性 | `00010`、`00011`、`00013` | Read Disturb（读干扰）、Wear Leveling（磨损均衡）、Data Integrity（多workload组合下的数据一致性） | `B3_NVMe_RELIAB_00011.py` |
| B3-RELIAB | 长稳压力测试 | `00017`、`00021` | 满配多盘环境下持续7~28天的多workload组合压力测试，观察性能曲线是否稳定收敛 | `B3_NVMe_RELIAB_00021.py` |
| CustomerIssue | UUID一致性 | `CheckUUIDAfterFormatAndReset`、`CheckUUIDWithPartitionAndSystemPF`、`MultiCardsCheckUUIDAfterFormatAndReset` | 反复执行format/reset/分区/PF后，命名空间UUID绝对不能漂移（Vanda工单`#10258`） | `SYS_CI_CheckUUIDAfterFormatAndReset.py` |
| CustomerIssue | 长时间Idle / 数据保持 | `LongIdle*AndUnalignWrite*`、`IdleRetention*PerfCheck*`、`Idle7day/14dayFullDriver*` | 全盘写满后物理拔盘闲置数日至一个月，插回后验证数据完整性和读性能不明显下降（`MYR-4461`等） | `SYS_CI_LongIdleFullDriverAndUnalignWrite.py` |
| CustomerIssue | 异常写入模式 / 限速IO | `RandRWWithRate6M10M[WithLiveTime]`、`StessReadSmallSizePerfCheck` | 长时间恒定低速率IO下GC/free block耗尽引发的延迟异常（Ali`#12552`、JD`#11036`） | `SYS_CI_RandRWWithRate6M10M.py` |
| CustomerIssue | DST扩展自检中断 | `DeleteNSDuringExtendDST`、`UninstallNvmeDriveDuringExtendDST` | 扩展自检运行期间删NS/拔驱动，自检必须被正确abort（`MYR-5463`、`MYR-5478`） | `SYS_CI_DeleteNSDuringExtendDST.py` |
| CustomerIssue | 电源信号异常注入 | `IOWithQuarchDataSignal`、`GCWithQuarchDataSignal` | 用Quarch工具（替代早期medusa工具）在IO/GC期间注入异常电源信号（`MYR-8865`） | `SYS_CI_GCWithQuarchDataSignal.py` |
| CustomerIssue | 容量耗尽保护（Exceed）+ Format | `FormatWithIOAfterExceed`、`FormatWithoutIOAfterExceed` | 盘进入Exceed保护状态后反复Format，验证保护状态与Format功能互不冲突（`MYR-4554`） | `SYS_CI_FormatWithIOAfterExceed.py` |
| CustomerIssue | 告警 / 温度节流 | `CheckWaringInfoAndThrottle` | 人为推高温度，验证Critical Warning告警位与`thermal_throttle_status`计数正确触发（`MYR-3725`） | `SYS_CI_CheckWaringInfoAndThrottle.py` |
| CustomerIssue | 事件日志信息一致性 | `CheckDriveInfoFromEvtLog` | Reset后从Event Log里读出的SN/MN信息必须与`sfx-status`一致（`MYR-4322`） | `SYS_CI_CheckDriveInfoFromEvtLog.py` |

---

## 5 个代表脚本精读

### 1. `B3_NVMe_FUNC_00007.py` — Surprise 热插拔测试-带IO（B3-FUNC 代表）

**一句话：** 先在Area1（0~20%区域）顺序写100GB带crc32c校验的数据，再在Area2（30%~80%区域）用随机bs/qd顺序写、随机写各100GB，最后对Area2持续跑10分钟随机写的同时人工提示"请拔出所有SSD"、确认后再提示"请插入所有SSD"，插回后检查设备节点是否恢复、Area1/Area2数据是否完整，最后核对链路速率宽度和`sfx-status`。

**关键步骤：**

```184:197:Samanea_Scripts/SysCustomerB3/B3_NVMe_FUNC_00007.py
            while True:
                self.logger.info(f"Please unplug all SSDs, After completion, please enter 'yes': ")
                y = input("After completion, please enter 'yes': ")
                if y != 'yes':
                    continue
                self.logger.info(f"Please insert all SSDs, After completion, please enter 'yes': ")
                y = input("After completion, please enter 'yes': ")
                if y == 'yes':
                    break
            # Check the disk ready
            for devNum in range(len(self.devList)):
                devInfo = self.getDevInfo(devNum=devNum)
                self.checkBlkDeviceReady(dev=devInfo.split("/")[-1],timeout=20)
            self.stepEnd()
```

**关键设计点：** 这是"Surprise"（暴力，不等IO停止直接拔）热插拔用例，用`input()`引导人工完成物理插拔动作，脚本本身负责编排"插拔前跑什么IO、插拔后怎么校验"。Area2的校验逻辑里有一处细节很值得注意——它会比较fio的blockSize和这块NS的`atomicWriteSize`（由`nawun`字段算出）：如果IO块大小小于原子写入大小，理论上一次热插拔造成的数据不一致最多影响1个块，脚本里显式允许`fioVerifyErrCnt <= 1`，超过1个才判失败，这不是bug容忍，而是协议本身对"非原子写入跨越掉电边界"的合理预期。

**调用的命令/API：** `self.fioexe.runBgFIOByMultipleThreads(...)`（多盘并发起fio）；`input()`人工触发热插拔；`self.checkBlkDeviceReady(dev=..., timeout=20)`（插回后等待块设备节点重新出现）；`self.checkSpeedAndWidth()`；`self.checkDevsSfxStatus()`。

**Pass/Fail 判定：** Area1数据回读fio校验失败（`self.fioexe.fioResultList`非空）判失败；Area2校验错误块数超过1个判失败；插回后20秒内设备节点未就绪、链路速率/宽度异常、`sfx-status`异常均判失败。

**如果它 fail 了：**
- 先区分是Area1（纯顺序写、无边界问题）还是Area2（随机写+atomic write size边界）出错，前者出错说明问题更基础、优先级更高
- 查`checkBlkDeviceReady`的超时日志，确认插回后设备节点/`nvme list`用了多久才恢复，长期不恢复更像是链路重新枚举（PCIe enumeration）问题而不是数据问题
- 核对`checkSpeedAndWidth`的结果，确认插拔后PCIe link速率/宽度是否发生了降级，这类问题常见于连接器、背板接触不良
- 如果Area2校验错误数刚好是1，属于设计上允许的正常现象；只有大于1时才需要真正当作数据不一致的bug处理

---

### 2. `B3_NVMe_FUNC_00033.py` — Trim 功能测试（B3-FUNC 代表）

**一句话：** 分三个子测试覆盖客户对Trim功能的验收要求：①创建8个命名空间（sector size覆盖512B和4K），随机写满后并发对全部NS执行Trim，验证区域全部归零；②在2G/5G/10G/100G/500G等多个区域长时间随机写的同时并发对超出写入范围的区域执行Trim，制造"写-Trim并发但不冲突"的场景，验证数据仍为0；③在Trim与随机写并发进行时插入一次PF（Power Fail）断电，验证掉电后盘状态正常、能继续正常写入。

**关键步骤：**

```211:229:Samanea_Scripts/SysCustomerB3/B3_NVMe_FUNC_00033.py
    def trimWithPF(self):
        testLoop = 1
        while testLoop <= self.loopCnt:
            self.logger.info("Start test loop {} / {}".format(testLoop, self.loopCnt).center(100, "-")) 
            threadList = []
            self.outputList = []
            # start FIO jop for 
            for index, filename in enumerate(self.devList):
                threadList.append(TestBase.SamaneaThread(target=self.runFioPattern, kwargs={"filename": filename,"bs": "128k",  "qd": 256, "numjobs": 1, "size":"50G","loop": testLoop, "runtime": 500 } ))
                threadList.append(TestBase.SamaneaThread(target=self.runTrimPattern, kwargs={"filename": filename,"size":"50G", "offset": "0", "loop": testLoop,"runtime": 500}))
            for thread in threadList:
                thread.setDaemon(False)
                thread.start()
            sleepTime = random.randint(30, 360)
            self.logger.info(f"All jobs are submit, random sleep {sleepTime}s")
            time.sleep(sleepTime)
            for index, filename in enumerate(self.devList):
                self.pcexe.sendPFCmd(devNum=index)
            self.waitAllThreadDone(threadList=threadList,report=False)
```

**关键设计点：** 三个子测试的"冲突构造思路"层层递进——第一个测试是最简单的"trim所有数据后应归零"；第二个测试引入了"写和trim同时跑、但各自作用在不同区域"，验证并发场景下的隔离性；第三个测试则在此基础上叠加断电，这是唯一一个专门验证"trim映射表本身是否被正确持久化"的子测试。读这类脚本要留意`sleepTime = random.randint(30, 360)`——PF发生的时间点是随机的，意味着这个测试实际上覆盖了"trim刚提交""trim执行中""trim刚完成"等多个不同的内部状态窗口，而不是只测一个固定时机。

**调用的命令/API：** `self.fioexe.runFIO(mode="randtrim", ...)`（下发Trim/Deallocate命令）；`self.fioexe.verifyZeros(fnOffsetSizeList=...)`（校验区域数据是否全为0x00）；`self.pcexe.sendPFCmd(devNum=index)`（对指定设备发起一次Power Fail）；`self.NS.createNSUpdata`/`attachNS`/`delNS`（多NS环境搭建与还原）。

**Pass/Fail 判定：** `verifyZeros`发现区域内存在非0数据判失败；PF后`checkSatus(fioFile=...)`发现IO错误判失败；两个子测试之间的`devsInfoCheck`发现盘状态异常也会在最后统一判失败。

**如果它 fail 了：**
- 先确定是哪个子测试（`multiNStrimTest`/`trimWhenWriteOverlap`/`trimWithPF`）出的错，三者构造的并发/冲突条件完全不同，混在一起排查容易找错方向
- 若是`verifyZeros`报数据非0，先人工在故障区域单独执行一次trim+读回，缩小是"trim命令本身没生效"还是"trim和写并发时出现的竞态问题"
- 若是`trimWithPF`失败，重点记录PF实际发生的时间点（相对于trim/写任务提交后经过了多久），结合当时trim映射表可能所处的内部状态判断问题范围
- 检查失败是否只出现在特定sector size（512B或4096B）下，能帮助进一步把问题缩小到具体的地址映射逻辑

---

### 3. `B3_NVMe_RELIAB_00005.py` — AC cycle 测试-带IO（B3-RELIAB 代表）

**一句话：** 先用128k、iodepth 32顺序写满90%offset区域并做crc32c校验作为基线数据，随后进入1000轮循环：每轮先用4K随机读写（7:3读写比，8个job、64队列深度）跑120秒IO，再随机sleep 10~30秒后通过IPMI远程给服务器下电（模拟AC cycle），全部循环结束后对90%offset区域做一次完整读校验，确认数据、盘序、SMART的"Unexpectedly Power Loss"计数均正常。

**关键步骤：**

```158:167:Samanea_Scripts/SysCustomerB3/B3_NVMe_RELIAB_00005.py
            # Step 3: random sleep 10-30 seconds then send power reset during fio
            self.stepStart()
            time.sleep(random.randint(10, 30))
            if not all([threadIns.is_alive() for threadIns in self.fioexe.bgFioThreadList]):
                raise SamaneaError("Fio process not alive!")
            cont = {"testLoop": testLoop, "insideStepId": self.insideStepId,
                    "output": self.outputList, "startTime": self.startTime.strftime("%Y-%m-%d %H:%M:%S.%f")}
            self.systemCmd.sendSystemCmd("sudo sync", showLog=True)
            self.pcexe.powerCycle(cont=cont, cb_func="pfByIPMI", cb_body=self.funcBody, cb_param=(), cb_position=1)
            self.stepEnd()
```

**关键设计点：** 断电前先执行`sudo sync`把文件系统缓存刷盘，这是为了避免把"host侧缓存没落盘导致的数据丢失"错当成"盘的问题"来排查——这是所有断电类用例的通用注意点。另外`cont`字典在每一轮都被重新组装并传给`self.pcexe.powerCycle`，这就是前面术语表提到的续测机制：一旦某一轮下电后环境异常（比如服务器上电后没能正常进OS），下次重跑脚本会从`cont`记录的`testLoop`直接续跑，而不必重新执行已经验证过的前面几百轮。

**调用的命令/API：** `self.pcexe.powerCycle(cont=cont, cb_func="pfByIPMI", cb_body=self.funcBody, ...)`（框架封装的掉电动作，`cb_body`是一段动态生成的Python代码，内部通过`ipmitool -I lanplus -H <ip> -U <user> -P <password> chassis power off`远程下电）；`self.pcexe.powerCycle(getContFlag=True)`（用例开头读取续测断点）。

**Pass/Fail 判定：** 下电前检测到fio进程已提前退出（`not all(...is_alive())`）判失败；1000轮循环全部完成后，对基线区域的最终读校验（128k、qd32、crc32c）出现verify错误判失败。

**如果它 fail 了：**
- 先确认是第几轮（`testLoop`）出的问题——脚本本身就有续测机制，可以直接从日志定位到具体轮次，无需从第1轮开始重放
- 检查下电的具体时机：`time.sleep(random.randint(10, 30))`是在fio刚起后不久，如果下电发生在fio还没真正把IO队列填满之前，属于测试时序设计层面需要留意的边界，不一定是盘的问题
- 核对IPMI下电指令本身是否真正生效（检查`ipmitool`命令的返回值和实际断电动作），避免"脚本认为做了一次AC cycle，但IPMI命令实际没有切断电源"这种假阳性
- 关注SMART里的"Unexpectedly Power Loss"计数是否与实际发生的AC cycle次数吻合，如果计数偏差，可能说明断电保护电路（电容）没能在每次断电时都被正确触发识别

---

### 4. `SYS_CI_RandRWWithRate6M10M.py` — 真实客户问题：Ali `#12552` GC来不及导致IO延迟飙升到2ms（CustomerIssue 代表 1）

**一句话：** 这个脚本是阿里巴巴（Ali）客户现场真实问题`#12552`（"IO delay to 2ms due to gc free block"）的直接复现：先格式化并跑一轮顺序全盘写+8小时随机写的precondition让盘进入稳定态，然后用fio的`rate=6m,10m`参数把读写速率死死限制在一个远低于盘峰值性能的恒定小流量上持续跑48小时——**这个"故意跑得很慢"的负载模式正是问题复现的关键**，每6小时用iostat抽查一次，验证吞吐既没有跌到0（说明GC/后台任务把前台IO完全挤停了），也没有偏离目标限速值超过5%（说明GC没有让延迟异常抬升进而拖慢限速IO的实际执行速率）。

**关键步骤：**

```157:178:Samanea_Scripts/SysCustomerIssue/SYS_CI_RandRWWithRate6M10M.py
                for iostatOut in iostatLogList:
                    reDict={"read": self.fioexe.getIostatReadColumn() + 1, "write":self.fioexe.getIostatWriteColumn() + 1}
                    for rw,checkColumn in reDict.items():
                        checkIostatCmd = "cat %s  | awk '{line[NR]=$0} END {for(i=%s ;i<=%s;i++) if (i in line) print i " \
                                         "line[i]}' | awk '$%s<=0.00'" % (iostatOut,startLine,endLine, checkColumn)
                        result = self.systemCmd.sendSystemCmd(checkIostatCmd, stdout=True)
                        if " 0.00" in result:
                            os.system("sudo pkill -9 fio")
                            raise SamaneaError.CaseFail(f"There are 0w/s in {iostatOut} {rw} column")
                        if rw == "read":
                            targetValue = self.read
                            toleranceValue = round(self.read * self.tolerancePercentage,2)
                        else:
                            targetValue = self.write
                            toleranceValue = round(self.write * self.tolerancePercentage,2)
                        checkIostatCmd = "cat %s  | awk '{line[NR]=$0} END {for(i=%s ;i<=%s;i++) if (i in line) print i " \
                                         "line[i]}' | awk 'sqrt(($%s-%s)*($%s-%s))>%s'" % (iostatOut,startLine,endLine, checkColumn,targetValue,checkColumn,targetValue,toleranceValue)
                        result = self.systemCmd.sendSystemCmd(checkIostatCmd, stdout=True)
                        if result and not (self.options.runOnHaps or self.options.asicSimulator):
                            os.system("sudo pkill -9 fio")
                            raise SamaneaError.CaseFail(f"There are greater than 0.1 w/s in {iostatOut} {rw} column")
```

**关键设计点：** 这段代码用两条awk命令分别检查同一个6小时窗口内的iostat数据：第一条专门找"某一时刻速率恰好等于0"（对应客户反馈的IO几乎卡死的现象），第二条用`sqrt((x-target)^2) > tolerance`的写法检查实际速率是否偏离目标限速值超过5%的容差。之所以要同时检查"是否掉0"和"是否偏离目标值"两件事，是因为客户反馈的现象是"延迟从正常升到2ms"，而"限速IO却没能按照设定速率执行"正是延迟升高在iostat层面留下的直接证据。

**调用的命令/API：** `self.fioexe.runBgFIOByMultipleThreads(...rate="6m,10m"...)`（fio限速跑IO）；`self.fioexe.randPrecondition(...)`（进入稳定态的precondition）；`self.checkDevsFreeBlkCntByEvtLog(startLabelStr=...)`（从FW事件日志核对free block数量变化）。

**Pass/Fail 判定：** 任意一次6小时检查窗口内，iostat某一列出现`0.00`判失败；实际速率与目标速率（6m或10m）偏差超过`tolerancePercentage`（5%）判失败；结尾的free block数量核对异常也判失败。

**如果它 fail 了：**
- 这类问题的本质是"host侧IO速率太低，SSD后台GC长期收不到足够的前台IO信号去主动整理free block，导致free block在某个时间点耗尽后集中触发大量GC，造成IO延迟瞬间飙升甚至短暂掉0"——排查第一步就是看free block count随时间变化的曲线（结合事件日志），确认故障时间点附近是否出现骤降
- 记录清楚具体是第几个6小时窗口（`loop`）失败，对照当时的iostat原始日志，区分"完全掉0"还是"只是速率有小幅偏差"，这两种严重程度完全不同，报告优先级也不同
- 如果是刚开始的头一两个检查窗口就失败，先确认precondition（顺序写满+8小时随机写）是否真的完整跑完了再进入限速阶段，precondition没跑够就限速测试没有意义
- 同样的负载在不同固件版本上重复对比，这类问题的根因通常是GC调度算法层面的固件逻辑，问题是否已修复要以具体的修复版本为准，不能只看现象是否消失

---

### 5. `SYS_CI_CheckUUIDAfterFormatAndReset.py` — 真实客户问题：Vanda工单`#10258` UUID在format/reset后跑飞（CustomerIssue 代表 2）

**一句话：** 这个脚本复现的是Vanda客户工单`#10258`反馈的问题——先在测试开始前记录一次盘的原始UUID（Namespace Descriptor里的UUID字段），之后循环上百轮，每一轮都先执行一次`nvme reset`并立刻重新查询UUID、再执行一次`nvme format`并再次查询UUID，只要任意一次查到的UUID和最开始记录的原始值不一致，就立即判用例失败；全部循环结束后再跑一次fio读写确认盘的基本读写功能仍然正常。

**关键步骤：**

```95:111:Samanea_Scripts/SysCustomerIssue/SYS_CI_CheckUUIDAfterFormatAndReset.py
        while testLoop < self.loops:
            testLoop += 1
            self.logger.info("Start test loop {}".format(testLoop).center(100, "-"))
            self.logger.info("run reset command to disk %s " % self.dev)
            device = self.getDevInfo(devNum=0, nsid=None)
            self.nvmecmds.nvmeReset(dev=device)
            time.sleep(0.5)
            self.uuidafterreset = self.nvmecmds.nvmeNSDescs(dev=self.dev)
            if self.uuidafterreset != self.uuid:
                self.logger.error("uuid after run nvme reset command is not same with origin uuid")
                raise SamaneaError.CaseFail("uuid after run nvme reset command is not same with origin uuid")

            self.logger.info("run format command to disk %s " % self.dev)
            self.nvmecmds.nvmeFormat(dev=self.dev)
            self.uuidafterformat = self.nvmecmds.nvmeNSDescs(dev=self.dev)
            if self.uuidafterformat != self.uuid:
                raise SamaneaError.CaseFail("uuid after run nvme format command is not same with origin uuid")
```

**关键设计点：** 这个脚本的结构非常简洁，恰恰说明了"真实bug转化为回归用例"往往不需要复杂的测试设计——核心只是"反复执行两个最基础的管理命令（reset、format），每次都立刻核对一个本应恒定不变的标识字段"。`reset`之后只`sleep(0.5)`秒就立刻查询，这个短暂等待也是复现条件的一部分：如果盘在reset刚完成、内部状态还没完全稳定时就被查询UUID，更容易暴露"UUID生成/持久化时序"上的问题。循环上百轮而不是只测一次，是因为这类问题在客户现场往往是低概率偶发的，单次测试很可能测不出来。

**调用的命令/API：** `self.nvmecmds.nvmeReset(dev=device)`（对应`nvme reset`）；`self.nvmecmds.nvmeFormat(dev=self.dev)`（对应`nvme format`）；`self.nvmecmds.nvmeNSDescs(dev=self.dev)`（对应`nvme ns-descs`，读取命名空间的UUID描述符）。

**Pass/Fail 判定：** 循环中任意一次reset后或format后查到的UUID与循环开始前记录的原始UUID不一致，立即抛出`SamaneaError.CaseFail`并终止用例；循环结束后的功能性fio读写校验（4K随机读写、md5校验）出错也判失败。

**如果它 fail 了：**
- 先确认UUID是"变成了另一个看起来合法的UUID"还是"变成了空值/全0"，这两种现象背后的固件问题机制完全不同：前者更像是标识生成逻辑本身有错误，后者更像是没有把UUID正确持久化落盘
- 由于循环上百轮，一定要记录清楚具体是第几轮开始出现不一致——是每次都必然复现（说明是稳定的逻辑错误）还是偶发的（更像是`reset`后仅等待0.5秒带来的时序竞争问题）
- 脱离测试框架，在命令行上手动交替执行`nvme reset`、`nvme format`、`nvme ns-descs`，确认问题在框架外也能复现，排除是测试框架本身缓存了旧UUID值导致的误报
- 明确区分是单独`reset`触发的问题还是单独`format`触发的问题（脚本里两次检查是分开进行的），报告问题时说清楚具体是哪个操作导致UUID漂移，这类底层元数据持久化问题一旦确认真实存在，优先级都很高

---

## 推荐精读顺序

| 阶段 | 目录/类别 | 建议脚本 | 为什么这么排 |
| --- | --- | --- | --- |
| 1 | B3-FUNC 信息核对 | 先扫读 `B3_NVMe_FUNC_00001.py` 的 `<B3>` 条款 | 用最简单的用例熟悉"用例编号→中文验收条款→Python代码"这套B3特有的对照阅读方式 |
| 2 | B3-FUNC 热插拔 | `B3_NVMe_FUNC_00007.py` | 学习"人工引导+自动校验"混合模式的用例结构，理解atomic write size边界带来的"允许1个块不一致"这类协议层设计 |
| 3 | B3-FUNC Trim/格式化 | `B3_NVMe_FUNC_00033.py` | 掌握"多子测试层层递进构造并发/冲突场景"的设计思路，这是B3-FUNC里最有代表性的复杂用例 |
| 4 | B3-RELIAB 电源循环 | `B3_NVMe_RELIAB_00005.py` | 理解`cont`续测机制在超长循环可靠性测试里的必要性，以及断电类用例通用的`sync`/IPMI下电套路 |
| 5 | CustomerIssue UUID | `SYS_CI_CheckUUIDAfterFormatAndReset.py` | 从最简单的一类真实bug入门，体会"一句话问题描述→固定检查点循环"的最小转化范式 |
| 6 | CustomerIssue GC/限速 | `SYS_CI_RandRWWithRate6M10M.py` | 收尾，理解一类反直觉、需要长时间持续观测才能复现的真实客户问题，以及"多重检查点组合判定"的设计方式 |
| 7 | 其余 CustomerIssue | 按`子分类`表逐类浏览 | 快速过一遍剩余脚本的`<DESCRIPTION>`开头引用的问题单号，建立"这批bug大致长什么样"的整体印象 |

---

## 小结：这个目录教会你什么

读完 `SysCustomerB3` 和 `SysCustomerIssue` 之后，你应该已经能：
- 理解"客户验收规范"（B3）和"客户问题回归"（CustomerIssue）这两类目录的本质区别——前者是提前约定、可预期的标准化验收条款，后者是被真实fail case倒逼产生的具体回归用例，二者合在一起才是"客户视角"的完整拼图
- 掌握从`<B3>`中文条款读懂一个陌生B3用例的方法：先看"测试目的/测试策略/测试步骤/通过标准"，再对照代码里的`stepDescription`确认代码是否严格覆盖了每一条
- 理解`cont`/`getContFlag`续测机制在动辄跑几天到近一个月的可靠性用例里为什么是必需的基础设施，而不是可选的优化
- 认识到`SysCustomerIssue`里"一句`Verify bug MYR-xxxx`/`Customer issue #xxxx`的注释"到"一段可重复执行、判定标准精确的回归脚本"这个转化过程本身，就是新人理解"真实问题如何变成回归用例"最直接的学习材料
- 体会到真实客户问题往往出在"看似简单的基础功能叠加在一起"（UUID是否漂移、Trim是否真的归零、限速IO长期跑是否会触发GC问题），而不是单一功能本身有明显缺陷，这也是为什么这些问题在常规功能测试里不容易被提前发现
- 巩固几个贯穿两个目录的框架能力：`self.pcexe.powerCycle`（多种掉电注入方式）、`self.fioexe.runBgFIOByMultipleThreads`（多盘并发IO及限速）、`self.fioexe.verifyZeros`（Trim/归零校验）、`self.nvmecmds.nvmeNSDescs`（UUID查询）
- 建立起"以后遇到一个新客户的验收规范，或者拿到一个新的现场fail case，如何把一句话描述转化成可自动化、可重复回归的测试脚本"这一思维框架——这正是测试工程师区别于"只会跑现成用例"的关键能力
