# `Samanea_Scripts/SysTCG/` 学习指南

> 编号接续 `12_SysReset_学习指南.md` 之后，本篇为 `13`。

## 这个目录测的是什么

`SysTCG` 是**TCG Opal 自加密盘（SED，Self-Encrypting Drive）专项目录**，15个脚本，命名前缀`SYS_TCG_`（常规场景）和`SYS_TCGCL_`（专测TCG Configuration Log，即"TCG CL"）。TCG Opal是SED领域的国际标准（Trusted Computing Group制定），核心思想是**整盘硬件级加密**：盘上电后默认锁定（Locked），必须用管理员密码（SID/Admin1）解锁才能访问数据，即使盘被物理拿走插到别的机器上，没有密码也读不到任何数据——这和 [`SysKPIO`](10_SysKPIO_学习指南.md) "按IO粒度选密钥"的思路不同，TCG SED是更传统的"整盘/整个Locking Range一把锁"的加密方案，两者可以对比阅读。

本目录验证的是"TCG Opal这套锁定/解锁机制本身工作正常"，以及它和文件系统、断电、Reset、GC/WL、多命名空间等场景叠加时的稳定性，还有一部分脚本专门盯着**TCG Configuration Log**这个"审计日志"——每一次TCG相关操作（激活、Revert、认证失败次数等）都应该被准确记录，这对企业客户做安全合规审计很重要。

## 前置概念：TCG Opal专属术语

| 术语 | 含义 |
| --- | --- |
| **SID / Admin1（密码角色）** | TCG Opal里的两个关键管理密码：**SID**（Security ID，最高权限，出厂时和盘的Physical SID相关）用于Take Ownership等最高权限操作；**Admin1**是Locking SP下的管理员密码，用于日常的锁定范围（Locking Range）管理。脚本里`self.sedutil.SIDPasswd`贯穿几乎所有操作 |
| **Locking Range（锁定范围）+ Global/Non-Global** | TCG Opal把盘的LBA空间划分成若干个"锁定范围"，每个范围可以独立设置Read Lock/Write Lock状态。**Range 0（Global Range）**代表整盘；**Range 1~8（Non-Global Range）**是把LBA空间切成若干段分别独立加锁——这类似于"给硬盘分区，但锁是在协议层面按范围管理，不是文件系统层面的权限"。`sedutilSetupLockingRange`/`sedutilEnableLockingRange`是创建和启用锁定范围的标准API |
| **CNL（Configurable Namespace Locking）** | 一种更细粒度的锁定范围分配方式：把Non-Global Locking Range和**具体的NS（命名空间）绑定**，而不是简单按LBA地址切分——即"每个NS各自有自己独立的加密锁定范围"，脚本名带`WithCNL`的（`FSMixPFWithCNL`/`MixWLAndRDDWithCNL`/`RandIOMixResetWithCNL`/`DynamicLOWithCNL`等）都是在验证这种"NS级别"锁定范围分配方式下的各种叠加场景 |
| **CLR（对照的经典分配方式）** | 与CNL相对的传统方式——直接按LBA区间划分Locking Range，不和NS绑定（`RandIOMixIdleAndPFWithCLR`），两种分配方式的测试思路类似，读代码时对照CNL理解即可 |
| **MBR Shadowing（`sedutilSetMBREnable`）** | 这里的"MBR"不是磁盘分区MBR，而是TCG Opal规范里的**MBR影子表**——一种预启动认证机制：盘锁定时，操作系统实际读到的是控制器伪造的一段"影子MBR/启动镜像"（通常用于引导一个预启动认证程序），只有认证通过后才切换到真正的用户数据区。测试里`sedutilSetMBREnable(setState='off')`通常是关闭这个特性以简化其它测试场景 |
| **AES / SM4切换 + `GetEncryptMode`/`SetEncryptMode`** | 盘底层实际做加密运算的算法可以在AES和国密SM4之间切换，这一层和TCG锁定机制是分开的两个维度："TCG管的是锁不锁"，"AES/SM4管的是锁定时具体用什么算法加密"，两者需要组合测试 |
| **TCG Configuration Log（`SpecStruct.TCGConfigurationLog`）** | 一个专门记录TCG相关操作历史的Log Page，包含`LockingSPActivationCount`（Locking SP激活次数）、`TperRevertCount`（TPer被Revert次数）、`NumberOfLockingObjects`（当前锁定对象数）、`SIDAuthenticatiOnTryCount`/`TryLimit`（SID密码尝试次数/上限）、`ProgrammatICTCGResetCount`（程序化TCG复位次数）、`TCGErrorCount`等字段。`checkFieldValue`/`checkValueIncreased`是核心校验方法——**很多操作明确要求这些计数器"不应该增加"**（比如仅仅是切换AES/SM4模式不应该触发`LockingSPActivationCount`增长），读这类脚本要先看清楚每个字段的预期变化量是0还是应该+1 |
| **Rekey（密钥重生成）** | 更换TCG/AES加密状态时，控制器内部会重新生成实际加密数据的密钥（Rekey），这个操作是**破坏性**的——用旧密钥加密的数据在Rekey后无法再被正确解密（等同于数据被清空）。`SYS_TCG_ReadAfterTriggerRekey.py`专门验证"触发Rekey后，之前写的数据读出来必须是清空/无法识别的状态"，这是**预期行为**，不是Bug（对照[SysKPIO的销毁密钥](10_SysKPIO_学习指南.md)概念一起理解） |
| **Revert TPer（`sedutilRevertTPer`）+ 收尾还原** | 几乎每个脚本收尾都要"Revert TPer"——把整个Trusted Peripheral（可以理解为TCG的安全子系统）还原到出厂状态，之后通常还要`sedutilInitialSetup`重新做一次初始化、`sedutilSetMBREnable`恢复MBR设置，这是TCG相关脚本的标准三步收尾 |
| **PEL（Persistent Event Log）相关校验（当前多处TODO）** | 代码里大量`# self.sedutil.verifyNewPELTCGEvents()`被注释掉并标注"等待fw适配"——说明"TCG操作应该在持久化事件日志里留痕"这个校验点是**规划中但尚未启用**的检查项，读代码时看到这些TODO不要误以为是遗留的死代码，它们代表即将补全的检查点 |

---

## 子分类

| 分类 | 特征 | 核心测试意图 | 代表脚本 |
| --- | --- | --- | --- |
| 1. Locking Range基础功能 | `XFSWithSetupLockingRange`、`EXT4WithSetupLockingRange`、`TrimMixSetupLockingRangeWithFS`、`FormatMixSetupLockingRangeWithFS` | 验证设置Locking Range后,分区+文件系统能正常工作,数据完整性不受影响 | `SYS_TCG_XFSWithSetupLockingRange.py` |
| 2. TCG Configuration Log审计 | `SYS_TCGCL_AESandSM4`、`SYS_TCGCL_NvmeReset`、`SYS_TCGCL_PFCheck` | 验证AES/SM4切换、Reset、断电这些操作前后,TCG审计日志里的各项计数器变化量符合预期(该增的增,不该增的不增) | `SYS_TCGCL_AESandSM4.py` |
| 3. CNL(NS级锁定范围)叠加场景 | `FSMixPFWithCNL`、`MixWLAndRDDWithCNL`、`RandIOMixResetWithCNL`、`RandIOMixIdleAndPFWithCNL`、`DynamicLOWithCNL` | 验证NS绑定的细粒度锁定范围和文件系统/WL/Reset/断电/动态NS创建删除等场景组合的稳定性 | `SYS_TCG_RandIOMixResetWithCNL.py` |
| 4. CLR(经典锁定范围)叠加场景 | `RandIOMixIdleAndPFWithCLR` | 传统LBA区间锁定方式的等价叠加验证,可与CNL对比阅读 | 归入类别3对比阅读 |
| 5. 加密算法/密钥变更 | `ReadAfterTriggerRekey` | 验证AES/TCG状态切换触发Rekey后,旧数据按预期变得不可读(这是安全特性,不是Bug) | `SYS_TCG_ReadAfterTriggerRekey.py` |
| 6. 跨服务器迁移 | `CardSwitchServer` | 验证已锁定的TCG盘拔到另一台服务器后,锁定状态和数据保护依然有效 | `SYS_TCG_CardSwitchServer.py` |

---

## 5 个代表脚本精读

### 1. `SYS_TCG_XFSWithSetupLockingRange.py` — Locking Range基础功能（建议第一个读）

**一句话：** 随机选2~8个Locking Range，均分LBA空间给它们设置好并启用，按Range边界对齐创建对应的磘分区、建xfs文件系统、写入带md5校验的数据，验证"划分了多个独立加密范围"这个操作本身不影响正常的分区/文件系统/数据完整性使用。这是理解Locking Range最直接的入门脚本。

**关键步骤：**

```140:157:Samanea_Scripts/SysTCG/SYS_TCG_XFSWithSetupLockingRange.py
                for key, value in rangeInfoDic.items():
                    self.sedutil.sedutilSetupLockingRange(rangeNum=key, rangeStart=value[0], rangeLen=value[1],
                                                          passwd=self.sedutil.SIDPasswd, devNum=devNum)     # 设置某个Range的起止LBA
                    self.sedutil.sedutilEnableLockingRange(rangeNum=key, passwd=self.sedutil.SIDPasswd, devNum=devNum)  # 启用该Range的锁定
                self.sedutil.sedutilListLockingRanges(passwd=self.sedutil.SIDPasswd, devNum=devNum)          # 列出当前所有Range状态,便于日志排查
```

**调用的命令/API：** `TCGSedutil.TCGSedutil().sedutilSetupLockingRange/sedutilEnableLockingRange/sedutilListLockingRanges/sedutilRevertTPer/sedutilInitialSetup/sedutilSetMBREnable`；`FIO.FIO().runFIO(verify="md5")`。

**Pass/Fail 判定：** 分区创建超时（`checkPartitionReady`）、文件系统读写md5校验失败均判`CaseFail`；收尾Revert TPer失败也会导致后续脚本运行在异常状态下。

**如果它 fail 了：**
- 先确认失败在"设置Locking Range阶段"还是"文件系统读写阶段"：前者现场用`sedutil-cli --listspace <dev>`（或`sedutilListLockingRanges`同名命令行工具）确认Range的起止LBA是否和脚本计算值一致，Locking Range的LBA计算涉及按`alignmentGranularity`对齐，容易出现边界计算错误
- 如果是文件系统读写失败，重点确认分区起止边界是否精确落在对应Locking Range内——如果分区跨越了两个Range的边界，可能导致IO命中了"不该被这次操作解锁"的区域从而报错，这类问题往往是分区计算的LBA和Range的LBA换算单位（字节/GB/LBA数）不一致导致的
- 收尾Revert失败要格外注意，确认现场执行`sedutilRevertTPer`后盘是否真的回到未加锁状态（`sedutilListLockingRanges`应该显示无自定义Range），否则会影响后续其它TCG脚本的初始状态假设

---

### 2. `SYS_TCGCL_AESandSM4.py` — TCG审计日志：计数器"不该增加"的验证

**一句话：** 记录初始TCG/AES/加密模式状态，开启TCG+AES，然后在AES和SM4之间来回切换加密模式，每次切换后拿"切换前"和"切换后"两份TCG Configuration Log做比对——**核心断言是这一长串计数器字段（`LockingSPActivationCount`/`TperRevertCount`/`NumberOfLockingObjects`等）切换前后增量必须全部是0**，即"仅仅切换加密算法，不应该触发任何TCG安全对象的激活/撤销/计数变化"。

**关键步骤：**

```213:236:Samanea_Scripts/SysTCG/SYS_TCGCL_AESandSM4.py
                pre_log_reader = SpecStruct.TCGConfigurationLog(testCase=self, devNum=devNum)
                _, pre_log = pre_log_reader.tcgConfigurationLog(devNum=devNum, showLog=False)     # 切换前先拍一次快照
                SpecStruct.SetEncryptMode(mode=enc_mode, dev=devNum)                                # 执行切换(0=AES,1=SM4)
                ...
                post_log_reader = SpecStruct.TCGConfigurationLog(testCase=self, devNum=devNum)
                _, post_log = post_log_reader.tcgConfigurationLog(devNum=devNum, showLog=False)     # 切换后再拍一次
                fields_to_check = ["LockingSPActivationCount", "TperRevertCount", ..., "TCGErrorCount", "LogVersion"]
                increase_amounts = [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]   # 全部预期增量为0
                post_log_reader.checkValueIncreased(pre_log, post_log, fields_to_check, increase_amounts)
```

**关键设计点：** 这是一个很好的"负向断言"（Negative Assertion）测试范式——大多数功能测试关注"操作成功后某个值应该变成什么"，而这个脚本关注"某个操作**不应该**产生的副作用"。读这类脚本时要先弄清楚"哪些字段预期不变、哪些字段预期按固定量增加"，不能凭直觉判断，要以脚本里`fields_to_check`+`increase_amounts`的配对关系为准。

**Pass/Fail 判定：** ①`GetEncryptMode`读回的模式和刚设置的不一致→`CompareError`；②任一TCG Log字段的增量不等于预期值（本例全部是0）→`checkValueIncreased`内部抛异常；③每次切换后紧跟一次`nvme format`，格式化失败也会中断。

**如果它 fail 了：**
- 先确认是"加密模式设置本身失败"（`GetEncryptMode`读回值不对）还是"TCG审计日志计数器意外变化"，后者说明控制器内部实现里"切换加密算法"这个操作耦合触碰到了本不该触碰的TCG安全状态机，属于需要开发关注的实现问题
- 如果是某个具体字段（比如`TCGErrorCount`）意外增加了，现场执行一次同样的`nvme` Get Log Page命令获取原始TCG Configuration Log，确认是否是解析脚本本身的字段映射有误，还是控制器确实报告了增量
- 记录清楚是AES→SM4方向失败还是SM4→AES方向失败，两个方向的底层处理路径可能不完全对称

---

### 3. `SYS_TCG_RandIOMixResetWithCNL.py` — CNL(命名空间级锁定) + 随机复位

**一句话：** 随机创建若干NS，给它们分配尽量多的Non-Global Locking Range（NS级别的细粒度加密隔离），后台跑随机IO模式的同时触发各种Reset命令，验证复位后设备状态和锁定范围配置依然正确、IO能恢复正常。逻辑结构上和 [`SysReset`目录](12_SysReset_学习指南.md) 讲过的"Reset+特性叠加"标准套路一致，只是叠加的特性换成了"NS级锁定范围"。

**关键设计点：** 相比全局Locking Range，CNL把加密隔离粒度做到了NS级别——每个NS可以有自己独立的锁定状态，这意味着Reset这类会重置控制器内部状态的操作，需要正确地把**多个NS各自独立的锁定状态**都恢复完整，比单一全局Range的场景复杂得多，也更容易暴露"状态恢复不全"类的问题（比如复位后N个NS里只有部分NS的锁定状态被正确恢复）。

**Pass/Fail 判定：** 与`SysReset`目录讲过的通用套路一致（IO是否按预期被打断/恢复），额外增加"复位后各个NS的Locking Range状态是否与复位前一致"这一层校验。

**如果它 fail 了：**
- 先排查思路参照[SysReset指南](12_SysReset_学习指南.md)——确认Reset类型、IO是否按预期恢复
- CNL特有的排查点：如果只是"部分NS"的锁定状态在复位后出问题，记录清楚具体哪几个NS、当时分配的锁定范围参数，这类"多对象状态恢复不完整"的问题往往和NS数量、锁定范围数量的某个边界值有关（比如刚好触发了内部某张状态表的容量上限）

---

### 4. `SYS_TCG_ReadAfterTriggerRekey.py` — Rekey：数据应该被清空（正向验证"应该失败/应该变化"）

**一句话：** 先写入一批数据做基线，然后执行会触发内部Rekey的操作（改变AES/TCG加密状态），触发后重新读取之前写的数据——**验证读出来的内容必须和原始数据不同（被清空/无法识别）**，这是本目录里和[SysKPIO的销毁密钥测试](10_SysKPIO_学习指南.md)思路完全一致的"预期数据失效"验证：**如果Rekey之后旧数据居然还能被正确读出，这是严重的安全问题**，而不是"测试通过"。

**关键设计点：** 参考脚本背景`CUS-70`（客户问题单号），说明这个验证点来自真实的客户/安全审计需求——加密盘换密钥后旧密文必须变得不可用，这是SED类产品的基本安全承诺，如果做不到，相当于换锁却没把旧钥匙作废。

**Pass/Fail 判定：** Rekey后读出的数据如果和原始写入内容一致（即数据没有被正确清空）→判定`CaseFail`（安全问题，优先级很高）；如果数据确实变成了不可读/不一致的状态→符合预期，测试通过。

**如果它 fail 了：**
- 这类失败要立刻提高优先级关注，因为它意味着"换密钥应该让旧数据失效"这一基本安全承诺没有被满足
- 现场确认触发Rekey的具体操作（AES开关切换/TCG状态切换）是否真的执行成功（现场查询当前的加密模式/TCG状态确认切换生效），如果切换操作本身没生效，那么"读出旧数据"是预期内的（因为密钥根本没变），这种情况下失败原因其实是"切换操作没生效"而不是"Rekey没有清空数据"，两者需要先区分清楚

---

### 5. `SYS_TCG_CardSwitchServer.py` — 跨服务器迁移的锁定持久性

**一句话：** 验证一块已经设置了TCG锁定的盘，从一台服务器上拔下来（先断电）后插到另一台服务器上，锁定状态和加密保护依然有效——这是SED"物理盘丢失/被盗后数据依然安全"这个核心价值主张最直接的验证场景（虽然测试环境里是主动"切换服务器"，但验证的本质和"盘被盗后插到攻击者的机器上"是同一件事）。

**关键设计点：** 这类"跨物理环境迁移"的验证思路，在本文档系列里和[SysDualPort的跨物理机测试](09_SysDualPort_学习指南.md)有相似之处（都涉及"同一块硬件在不同宿主环境下的行为一致性"），但关注点不同：DualPort关注的是"数据能否被两台机器正常访问"，本脚本关注的恰恰相反——"没有密码的情况下，换了机器也不能被访问"。

**Pass/Fail 判定：** 迁移到新服务器后，未经密码认证不能读到有效数据（仍处于Locked状态）；用正确密码认证后能正常访问，数据完整。

**如果它 fail 了：**
- 如果迁移后发现盘"意外解锁"（没有密码就能读到数据）——**这是最高优先级的安全问题**，需要立即上报，不要继续按常规流程排查
- 如果是"用正确密码依然无法解锁"，检查密码/凭证在跨服务器迁移场景下是否有被环境相关的因素（比如MBR Shadowing状态、之前的认证会话缓存）影响，现场用`sedutil-cli`直接尝试解锁确认实际报错信息

---

## 推荐精读顺序

| 阶段 | 类别 | 建议脚本 | 为什么这么排 |
| --- | --- | --- | --- |
| 1 | 基础功能 | `SYS_TCG_XFSWithSetupLockingRange.py` | 先吃透Locking Range的设置/启用流程和SID/Admin1密码体系 |
| 2 | 审计日志 | `SYS_TCGCL_AESandSM4.py` | 学习"负向断言"（哪些计数器不该变化）这类测试范式，这是本目录`TCGCL`系列脚本的核心思路 |
| 3 | CNL叠加 | `SYS_TCG_RandIOMixResetWithCNL.py` | 结合[SysReset指南](12_SysReset_学习指南.md)复习Reset叠加套路，同时理解NS级细粒度锁定的额外复杂度 |
| 4 | 密钥失效 | `SYS_TCG_ReadAfterTriggerRekey.py` | 对照[SysKPIO的密钥销毁测试](10_SysKPIO_学习指南.md)，巩固"预期数据失效"这类安全测试的判定思维 |
| 5 | 跨环境迁移 | `SYS_TCG_CardSwitchServer.py` | 理解SED"物理盘丢失后数据依然安全"这个核心价值主张的验证方式 |

---

## 小结：这个目录教会你什么

读完 `SysTCG` 之后，你应该已经能：
- 理解TCG Opal SED"整盘/整个Range一把锁"的加密模型，及其与[SysKPIO按IO粒度加密](10_SysKPIO_学习指南.md)的本质区别——两者是同一个"数据加密保护"大主题下的两种不同粒度方案，可以对比记忆
- 看懂Locking Range（Global/Non-Global）、CNL（NS级绑定）、SID/Admin1密码体系这些TCG Opal的核心概念
- 掌握"负向断言"这类测试范式——很多安全特性测试的关键判定点是"某些状态/计数器不应该发生变化"，而不是"操作是否成功"，读TCGCL系列脚本时要先弄清楚每个字段的预期增量
- 巩固"预期数据失效"的判定思维（Rekey后旧数据应该不可读、销毁密钥后应该报错）——这在安全特性测试里反复出现，一定要先看`<PASS_CRITERIA>`/`<DESCRIPTION>`搞清楚每一步该成功还是该失败，再判断是否是Bug
- 认识到SED的核心价值在于"物理盘脱离原环境后依然能保护数据"，这类跨环境迁移测试的失败往往涉及安全问题，需要优先级最高地对待
