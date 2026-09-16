# `Samanea_Scripts/SysSanitize/` 学习指南

## 这个目录测的是什么

`SysSanitize` 专测 NVMe **Sanitize（数据清除）命令**，只有 7 个脚本，命名前缀`SYS_ST_`（ST = Sanitize Test）。Sanitize是NVMe规范里"彻底、不可恢复地清除用户数据"的标准命令——和普通的Format（格式化，通常只是清空逻辑映射表，物理介质上的旧数据理论上仍可能被特殊手段恢复）不同，Sanitize要求**物理层面**让旧数据变得不可恢复，常用于设备报废、更换用途、合规审计（比如企业客户按安全规范要求"退役硬盘前必须做完整的数据销毁并可验证"）等场景。

这个目录体量虽小，但测试思路很集中：**验证Sanitize命令本身能正确完成、清除后的数据确实变成了可预期的模式（通常是全0）、以及Sanitize执行期间/前后和其它操作（断电、FW升级、Admin命令、文件系统）叠加时行为正确**。

## 前置概念：Sanitize命令关键参数

| 术语 | 含义 |
| --- | --- |
| **SANACT（Sanitize Action，清除方式）** | Sanitize命令的核心参数，决定用什么方式清除数据。规范定义的取值：`1`=Exit Failure Mode（退出失败模式，不清数据）；`2`=**Block Erase**（块擦除，对NAND介质直接执行底层Erase操作，速度快）；`3`=**Overwrite**（覆写，用指定模式反复写盘覆盖旧数据，最慢但最直观）；`4`=**Crypto Erase**（加密擦除，直接销毁/更换内部加密密钥，让所有旧数据瞬间变成"用错误密钥加密的乱码"，速度最快）。脚本里`self.supportedSanitizeType`通常取`[2, 4]`（该产品支持的两种清除方式），`SANACT=3`需要额外参数所以代码里单独分支处理 |
| **AUSE（Allow Unrestricted Sanitize Exit）** | 是否允许Sanitize过程被"无限制退出"（比如中途发起Exit Failure Mode）。测试里`self.auseList = [0, 1]`会随机覆盖两种取值组合测试 |
| **OWPASS / OIPBP / OVRPAT（仅SANACT=3覆写模式使用）** | `OWPASS`=覆写遍数（1~16遍，遍数越多越彻底但越慢）；`OIPBP`（Overwrite Invert Pattern Between Passes）=是否在相邻两遍覆写之间对写入模式取反；`OVRPAT`=具体的覆写模式（比如全0或`0xFFFFFFFF`）。这几个参数只有全部取"简单确定值"（`oipbp=0`且`ovrpat=0`）时，最终盘上的数据才**可预测**（全0），所以脚本里有一行关键逻辑：`verifyFlag = 1 if oipbp == 0 and ovrpat == 0 else 0`——**只有这种组合下才会去做"读出来必须是全0"的校验**，其它随机组合的覆写模式因为最终数据不确定，直接跳过验证 |
| **Sanitize Progress（清除进度，Get Log Page）** | Sanitize是一个耗时较长的异步操作，命令发出后返回成功只表示"已受理"，需要轮询专门的Sanitize Status Log Page（`SpecStruct.SanitizeStatus`）里的`sanitize_progress`字段，其值达到`0xFFFF`表示清除彻底完成。脚本里普遍用一个while循环+超时（`self.sanitizeTimeout`，通常5分钟）来等待这个进度到位，超时未完成判`CaseFail` |
| **verifyZeros（清除后校验）** | `self.fioexe.verifyZeros(fnOffsetSizeList=...)`——Sanitize完成后专门读取指定区域并断言其内容为全0，这是判断"数据真的被清干净了"的直接手段，只在上面提到的"可预测覆写模式"或Block/Crypto Erase场景下调用 |
| **Sanitize期间的行为约束** | 按NVMe规范，Sanitize执行期间，控制器应该：①**立刻中止所有正在进行的后台IO**（背景FIO会被abort，这是预期行为不是Bug）；②**拒绝绝大部分其它Admin命令**，返回特定的"Sanitize In Progress"错误状态；只有极少数命令（比如查询Sanitize进度本身）允许放行。`SYS_ST_AdminCommandsDuringSanitize.py`就是专门验证这条规则 |
| **Crypto Erase的特殊性（SANACT=4）** | 因为Crypto Erase是"瞬间销毁密钥"，正在进行的IO不一定会被强制abort（读代码时注意`if self.devSanitizeTypes[index] == 4: skip the sanitize zeros verify ... because fio not aborted`这一行特殊处理），这是和Block Erase/Overwrite行为不同的地方，读代码时要留意 |

---

## 子分类

| 分类 | 特征 | 核心测试意图 | 代表脚本 |
| --- | --- | --- | --- |
| 1. 基础功能 | `BasicDataEraseTest`、`FullDriveSanitizeTest` | 验证Sanitize命令基本流程能正确完成、进度可查询、清除后数据符合预期 | `SYS_ST_BasicDataEraseTest.py` |
| 2. 断电/复位叠加 | `SystemPFDCRebootPowerResetDuringSanitize` | 验证Sanitize执行过程中遇到各种断电/复位场景后，Sanitize能否恢复继续、最终状态是否一致 | `SYS_ST_SystemPFDCRebootPowerResetDuringSanitize.py` |
| 3. 命令交互限制 | `AdminCommandsDuringSanitize` | 验证Sanitize执行期间，后台IO被中止、大部分Admin命令被拒绝，符合NVMe规范约束 | `SYS_ST_AdminCommandsDuringSanitize.py` |
| 4. 固件升级叠加 | `FwUpdateWithSanitize` | 验证Sanitize和固件升级两个都涉及控制器内部状态变更的操作叠加时互不干扰 | `SYS_ST_FwUpdateWithSanitize.py` |
| 5. 文件系统叠加 | `DataEraseWithEXT4XFSOnRandPartitions` | 验证在有文件系统/分区的场景下执行Sanitize，清除效果和分区表状态符合预期 | `SYS_ST_DataEraseWithEXT4XFSOnRandPartitions.py` |

---

## 5 个代表脚本精读

### 1. `SYS_ST_BasicDataEraseTest.py` — Sanitize基础流程（建议第一个读）

**一句话：** 每轮循环先在裸盘上跑一段随机参数的FIO写入制造"脏数据"，然后用随机的`SANACT`（2或4）+随机`AUSE`发起一次Sanitize，轮询进度直到完成，最后按前面讲的规则决定是否要对写过数据的区域做"全0"校验。循环50次（按weight缩放），是理解Sanitize命令基本调用方式最直接的入口。

**关键步骤：**

```128:150:Samanea_Scripts/SysSanitize/SYS_ST_BasicDataEraseTest.py
                sanitizeType = random.choice(self.supportedSanitizeType)
                ause = random.choice(self.auseList)
                oipbp = random.randint(0, 1)
                owpass = random.randint(1, 5)
                ovrpat = 0 if testLoop % 2 == 0 else 0xffffffff
                verifyFlag = 1 if oipbp == 0 and ovrpat == 0 else 0        # 只有确定性覆写模式才校验全0
                self.devSanitizeVerify[devNum] = verifyFlag
                if sanitizeType == 3:
                    SpecStruct.Sanitize(testCase=self, devNum=devNum).sanitize(nsid=None, sanact=sanitizeType, ause=ause, oipbp=oipbp, owpass=owpass, ovrpat=ovrpat)
                else:
                    SpecStruct.Sanitize(testCase=self, devNum=devNum).sanitize(nsid=None, sanact=sanitizeType, ause=ause)
            ...
            while time.time() - startTime < self.sanitizeTimeout:
                if sum(sanitizeProgressList) == self.getDevices() * 0xFFFF:
                    break
                ...
            else:
                raise SamaneaError.CaseFail(f"Sanitize not done in {self.sanitizeTimeout}s!")
```

**调用的命令/API：** `SpecStruct.Sanitize().sanitize(sanact=, ause=, oipbp=, owpass=, ovrpat=)`（对应`nvme sanitize`命令）；`SpecStruct.SanitizeStatus().updata()`轮询进度（对应`nvme sanitize-log`）；`FIO.FIO().verifyZeros()`。

**Pass/Fail 判定：** Sanitize进度在`self.sanitizeTimeout`（5分钟）内未达到`0xFFFF`→判`CaseFail`；应验证全0的区域读出非0数据→FIO verify失败。

**如果它 fail 了：**
- 先看是"超时未完成"还是"数据校验不对"：超时问题现场执行`nvme sanitize-log <dev>`查看`sanitize_progress`卡在什么值、`sanitize_status`字段显示的具体状态（是否报告了失败），确认是不是控制器内部清除进度真的卡住了
- 如果是数据校验不对，先确认当时选中的`sanact`/`oipbp`/`ovrpat`组合是否确实落在"应该全0"的分支（脚本逻辑是`oipbp==0 and ovrpat==0`才校验），如果日志显示确实进入了这个分支但读出来非0，说明清除操作没有达到预期效果，需要重点关注
- 记录清楚具体的`sanact`取值（2块擦除还是4加密擦除），两种机制的失败排查方向不同：块擦除类问题偏向底层NAND介质操作，加密擦除类问题偏向密钥管理模块

---

### 2. `SYS_ST_SystemPFDCRebootPowerResetDuringSanitize.py` — 清除过程中断电

**一句话：** 和基础版流程相同，但在Sanitize命令发出后**立刻**（而不是等它跑完）发起断电/DC/Reboot/Reset（通过`getPowerType`轮换`self.powerTypeList = [1, 2, 4, 6]`覆盖不同触发方式），验证控制器重新上电后Sanitize进度状态可查询、最终结果一致，同时用`self.pcexe.powerCycle(getContFlag=True)`支持断点续跑（这个`cont`机制在[SysDatabase](05_SysDatabase_学习指南.md)和[SystemPF指南](06_SystemPF_学习指南.md)里已经详细讲过）。

**关键设计点：** Sanitize本身是一个耗时的、状态机驱动的异步操作，"清除过程中掉电"这个场景直接考验控制器**能否在异常中断后依然保证数据清除的正确性/一致性**——不能因为掉电就让清除"半途而废"却仍然报告成功，也不能让掉电导致设备进入无法恢复的异常状态。这类问题一旦出现优先级都很高，因为它涉及"安全承诺是否真的可靠"。

**Pass/Fail 判定：** 断电恢复后Sanitize Log的状态可正常查询（不应该报硬件错误/无法通信）；如果Sanitize最终报告"已完成"，则数据必须确实符合清除后的预期模式；否则应该能查到"未完成"或明确的失败状态，供后续重试。

**如果它 fail 了：**
- 先确认断电类型（`powerType`：1=电源开关，2=`ipmitool power cycle`，4=`reboot`，6=`ipmitool chassis power reset`，详见[SystemPF指南](06_SystemPF_学习指南.md)的PowerCycle机制表），不同断电方式对控制器的冲击程度不同，优先复现问题的具体断电方式
- 现场重新上电后第一时间执行`nvme sanitize-log <dev>`，确认清除进度和状态字段的实际内容，和脚本预期比对
- 如果卡在某个特定的断电时机（比如清除刚发起、清除接近完成），记录清楚"发起Sanitize后经过了多长时间才断电"，这类时机相关的问题往往和控制器内部某个具体清除阶段的状态保存逻辑有关

---

### 3. `SYS_ST_AdminCommandsDuringSanitize.py` — 命令交互约束验证

**一句话：** 先跑后台FIO，等一会后发起Sanitize，然后**立刻在另一个线程里持续发送各种Admin命令**（`self.sendBgNVMeCmd`），验证①后台FIO被正确中止（除了Crypto Erase场景IO可能不受影响）；②发出的Admin命令按规范应该被拒绝、返回"Sanitize In Progress"这类特定错误，不应该被误执行成功。这是本目录里最直接体现NVMe规范"命令互斥规则"的脚本。

**关键步骤：**

```233:246:Samanea_Scripts/SysSanitize/SYS_ST_AdminCommandsDuringSanitize.py
            # Step 4: Randomly send admin commands
            self.stepStart()
            threadIns = TestBase.SamaneaThread(target=self.sendBgNVMeCmd)     # 独立线程持续发Admin命令
            threadIns.setDaemon(True)
            threadIns.start()
            self.stepEnd(result=threadIns.is_alive())

            # Step 5: Check sanitize log
            self.stepStart()
            while time.time() - startTime < self.sanitizeTimeout:
                if sum(self.sanitizeProgressList) == self.getDevices() * 0xFFFF:
                    break
                ...
```

**关键设计点：** 注意Step2背景FIO和Step4背景Admin命令是**两条独立并发的后台线程**，同时叠加在Sanitize主流程上——这是典型的"多线程并发压力+行为规范"验证模式，读这类代码要先分别理清楚每条并发线程各自负责什么，再看主流程如何汇总它们的结果（`self.bgCmdResult`、`self.fioexe.fioResultList`）。

**Pass/Fail 判定：** 后台FIO没有被正确中止（对非Crypto Erase场景）→异常；后台Admin命令在Sanitize期间被**误执行成功**（而不是被规范要求地拒绝）→`self.bgCmdResult`置`False`导致失败。

**如果它 fail 了：**
- 如果失败点是"某个Admin命令在Sanitize期间被执行成功了"，记录清楚具体是哪个命令（Get/Set Feature、Format、Identify等），现场手动在Sanitize进行中重发同一条命令，确认返回的NVMe状态码，和规范要求的"Sanitize In Progress"错误码比对
- 如果失败点是"后台FIO没有被中止"，先确认当时的`sanact`是不是4（Crypto Erase），如果是4则IO不被中止属于脚本已知的预期行为，不应该判为Bug；如果是2（Block Erase）却没被中止，这才是真正的问题
- 并发场景的问题较难稳定复现，记录清楚发送Admin命令线程和Sanitize发起时间的先后关系（是否严格在Sanitize生效之后才开始发），有助于开发定位具体的时序窗口

---

### 4. `SYS_ST_FwUpdateWithSanitize.py` — 固件升级与清除叠加

**一句话：** 循环执行"跑一段FIO → 随机下载/激活固件 → 发起Sanitize → 检查清除日志 → 检查固件版本号最终正确"，验证这两个都会触碰控制器底层持久化状态的重量级操作叠加使用时互不干扰、各自的结果都准确无误。可以结合[SysCompatibility固件升级指南](07_SysCompatibility_学习指南.md)里讲过的固件升级基础流程一起理解。

**关键设计点：** 固件升级涉及的是"控制器程序/固件镶像"的更新，Sanitize涉及的是"用户数据"的清除，两者理论上应该是完全独立的两套机制，这个脚本用交叉执行的方式验证它们互相不越界——固件升级不应该影响正在进行/刚完成的Sanitize结果，Sanitize也不应该影响固件版本信息的持久化。

**Pass/Fail 判定：** 清除日志异常、固件版本号最终和预期的升级目标版本不一致，均判失败。

**如果它 fail 了：**
- 先确认两个操作各自单独执行时是否正常（分别对照[SysCompatibility指南](07_SysCompatibility_学习指南.md)和本文档第1节的排查思路），确定问题是否确实和"叠加"有关
- 如果固件版本号不对，现场执行`nvme id-ctrl <dev> | grep fr`（或对应的sfx工具）确认实际生效的固件版本，和脚本记录的期望升级目标比对，排查是升级步骤本身失败还是仅仅是版本号查询/校验逻辑的问题

---

### 5. `SYS_ST_DataEraseWithEXT4XFSOnRandPartitions.py` — 文件系统场景下的清除

**一句话：** 每轮随机切分分区、随机建ext4/xfs文件系统并挂载、写入一些文件，卸载后对**整盘**发起Sanitize（Sanitize命令本身是盘级操作，与之前的分区/文件系统无关），验证清除后原来的分区表/文件系统痕迹被彻底清空，重新分区不受历史状态干扰。

**关键设计点：** 这个脚本提醒一个重要事实——**Sanitize清除的是整个物理介质的数据，不区分之前上面有没有分区表、有没有文件系统**。所以即使测试前建了复杂的分区和文件系统，Sanitize执行完之后，理论上连分区表本身的痕迹都应该被清空（下次`fdisk`/`parted`看到的应该是一片"空白"介质）。

**Pass/Fail 判定：** Sanitize执行超时、清除日志异常均判失败；额外隐含校验点——清除完成后重新对盘操作（比如下一轮循环重新分区）不应该因为残留的旧分区表信息报错。

**如果它 fail 了：**
- 排查思路参照第1节的基础流程排查，额外确认清除完成后现场执行`sudo parted <dev> print`或`sudo fdisk -l <dev>`，确认分区表信息确实已被清空，而不是残留了旧的分区表结构导致下一轮分区操作异常

---

## 推荐精读顺序

| 阶段 | 类别 | 建议脚本 | 为什么这么排 |
| --- | --- | --- | --- |
| 1 | 基础功能 | `SYS_ST_BasicDataEraseTest.py` | 先吃透`sanact`/`ause`/`owpass`/`oipbp`/`ovrpat`参数含义和"何时该校验全0"的判定逻辑 |
| 2 | 命令交互限制 | `SYS_ST_AdminCommandsDuringSanitize.py` | 理解Sanitize执行期间的命令互斥规则，这是NVMe规范对Sanitize行为约束的核心体现 |
| 3 | 断电叠加 | `SYS_ST_SystemPFDCRebootPowerResetDuringSanitize.py` | 结合[SystemPF](06_SystemPF_学习指南.md)已学的断点续跑机制，理解"清除中断电"这类高优先级安全场景 |
| 4 | 固件升级叠加 | `SYS_ST_FwUpdateWithSanitize.py` | 结合[SysCompatibility](07_SysCompatibility_学习指南.md)复习固件升级基础，理解两个重量级操作互不干扰的验证思路 |
| 5 | 文件系统场景 | `SYS_ST_DataEraseWithEXT4XFSOnRandPartitions.py` | 收尾，理解Sanitize"盘级、不区分上层文件系统"这一关键特性 |

---

## 小结：这个目录教会你什么

读完 `SysSanitize` 之后，你应该已经能：
- 理解Sanitize三种清除方式（Block Erase/Overwrite/Crypto Erase）的区别，以及为什么只有确定性的覆写参数组合才能对"清除后数据"做预测性校验
- 掌握Sanitize进度轮询（Sanitize Status Log Page）和超时判定的标准写法，这个模式和之前学过的固件升级、GC/WL等"异步耗时操作+轮询状态"的套路是一致的
- 理解NVMe规范里"Sanitize In Progress"这类命令互斥约束——清除期间大部分命令应该被拒绝，这是判断相关脚本Pass/Fail的关键依据
- 认识到"数据清除中断电"这类场景的高优先级——它直接关系到产品最基本的数据安全承诺是否可靠，遇到这类失败要优先复现和上报
- 结合已学的固件升级、断电恢复、文件系统等知识，理解"重量级持久化操作叠加"这一类测试设计思路在整个测试体系里反复出现（本目录、[SysCompatibility](07_SysCompatibility_学习指南.md)、[SystemPF](06_SystemPF_学习指南.md)都有体现）
