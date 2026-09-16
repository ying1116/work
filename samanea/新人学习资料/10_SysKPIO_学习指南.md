# `Samanea_Scripts/SysKPIO/` 学习指南

> 编号接续 `09_SysDualPort_学习指南.md` 之后，本篇为 `10`。

## 这个目录测的是什么

`SysKPIO` 是**KPIO（Key Per I/O，按IO粒度加密）专项目录**，22个脚本，命名上有两种风格：`SYS_KPIO_xxx`（常规场景）和`KPIO_0xx_xxx`（编号化的功能点验证，多数放在`MultiNS/`子目录下，专测多命名空间场景）。

KPIO是比传统TCG SED（Self-Encrypting Drive，整盘一个密钥）更细粒度的加密特性：**每一次IO都可以指定用哪个密钥（通过一个"KeyTag"编号）**，这样同一块盘上不同租户/不同数据分区可以各用各的密钥加密，互不干扰，密钥泄露或需要销毁数据时也可以"只销毁某一个KeyTag对应的数据"而不影响盘上其它数据——这对多租户云存储、数据合规销毁（Crypto Erase）场景特别重要。本目录验证的就是"KPIO这个按IO加密的机制本身工作正常"以及它和盘的其它机制（Reset/断电/GC/PI/文件系统……）叠加时不出问题。

## 前置概念：KPIO专属术语

| 术语 | 含义 |
| --- | --- |
| **KEK（Key Encryption Key，密钥加密密钥）** | 用来加密"密钥本身"的密钥，不直接加密用户数据。`injectKey`时先要给盘注入KEK，作为后续MEK的"保护层" |
| **MEK（Media Encryption Key，媒体加密密钥）+ KeyTag** | 真正用来加密/解密用户数据的密钥。一块盘可以同时持有多个MEK（脚本里`totalNumberOfKeyTagsSupported`默认支持128个），每个MEK对应一个编号——**KeyTag**。写数据时在NVMe IO命令里带上`keytag=N`参数，控制器就用第N号MEK加密这次写入；读的时候同理，必须用**注入时对应的KeyTag**才能正确解密，用错KeyTag读出来的是乱码或直接报错（`InvalidKeyTag`） |
| **TCG SP（Security Provider）+ ComID + `takeOwnership`/`activate_KPIO_SP`** | KPIO底层是建立在TCG Opal安全架构之上的一个"安全提供者(SP)"扩展，`comid`（Communication ID）是TCG协议里用来区分不同SP会话的标识。所以初始化KPIO要先走一遍TCG标准的"获取所有权(`takeOwnership`)+激活SP"流程，这也是为什么脚本收尾时要调用`sedutilRevertTPer`（**Revert TPer**，即把整个Trusted Peripheral还原到出厂状态）——这个方法名和`SysKPIO`没有直接关系，是复用了TCG SED的标准收尾操作 |
| **KMIP（Key Management Interoperability Protocol）** | 一个业界标准的密钥管理协议，`Samanea_Lib/KMIP.py`封装了通过这个协议向盘注入密钥的命令，说明KPIO的密钥注入接口是遵循行业标准的，不是ScaleFlux自研协议 |
| **AES-XTS / SM4** | 两种可选的对称加密算法：AES-XTS是国际通用标准（AES-XTS256即256位密钥），SM4是中国国密算法。`SpecStruct.Mat(aes_enc_mode=)`用来切换盘的加密算法模式，切换后往往需要`removeRescanPCIe`让盘重新初始化才能生效 |
| **Destroy MEK（销毁密钥）+ `ClearMEK`** | 对应真实场景里的"加密销毁（Crypto Erase）"：不需要物理擦除所有数据，只需要销毁对应的MEK，这个KeyTag加密过的数据就再也无法解密，等同于"数据已删除"。销毁后再用同一个KeyTag读会报`InvalidKeyTag`错误（这是**预期的失败**，不是Bug），重新注入同样的MEK后又能正常读——`KPIO_009_MultiNSMixDestroyMEK.py`专门验证这一整套生命周期 |
| **`/dev/ngXnY` + `ioengine=io_uring_cmd` + fio的`kpio_en=1`/`keytag=N`参数** | 和`SysPI`目录一样，KeyTag是NVMe Passthru层面的参数，标准块设备接口传不了，所以KPIO的fio测试同样要走字符设备+`io_uring_cmd`这条路径，这是Samanea框架里"测vendor扩展字段"的通用套路 |
| **`kpioInst.KPIOWriteReadData()`** | 除了用fio发起IO，部分基础功能脚本（如`KPIO_001`）用这个更底层的封装直接发NVMe读写命令并指定KeyTag，然后用`mode="compare"`比较写入/读出的数据文件是否一致——比fio的验证方式更"原始"，适合验证KPIO最基础的加密/解密正确性 |

---

## 子分类

| 分类 | 特征 | 核心测试意图 | 代表脚本 |
| --- | --- | --- | --- |
| 1. 基础加密功能 | `KPIO_001_BasicFunctionEncryptAESOrSM4`、`KPIO_005_IOBasicTestWithMultiNS`、`SYS_KPIO_IOWithDataVerify` | 验证AES-XTS/SM4两种算法下,用正确KeyTag写入的数据能被正确读出解密,这是KPIO最基础的正确性验证 | `KPIO_001_BasicFunctionEncryptAESOrSM4.py` |
| 2. 密钥生命周期管理 | `KPIO_021_StressHighFrequencyInjectKEK`、`KPIO_009_MultiNSMixDestroyMEK`、`KPIO_007_IOMixRevertKPIO` | 验证高频注入密钥、销毁密钥(Crypto Erase)、Revert整个KPIO配置这些密钥管理操作的正确性,包括"用错/已销毁的KeyTag应该正确报错"这类负向验证 | `KPIO_009_MultiNSMixDestroyMEK.py` |
| 3. KPIO IO + 其它特性叠加 | `IOMixGCOrWL`、`IOMixPI`、`IOMixTrimOverlap`、`IOMixReadPrefetch`、`IOMixReadDisTurb`、`MixIOWithIdle`、`MultipleThreadsIOMixMode`、`MultiNS/IOMixMultiNS` | 验证KPIO加密逻辑不会和盘的核心存储机制(GC/WL)、其它vendor特性(PI)、多线程/多KeyTag混合访问相互干扰 | `SYS_KPIO_IOMixGCOrWL.py` |
| 4. KPIO + Reset/断电/格式化/固件 | `IOMixReset`、`IOMixSystemPFOrReboot`、`KPIO_011_IOWithSystemPFOrReboot`、`IOMixFormat`、`KPIO_020_KPIOMixFormatOrFWUpdate` | 验证控制器复位/系统断电/格式化/固件升级这类会重置控制器状态的操作后,KPIO配置和已加密数据依然完好 | `SYS_KPIO_IOMixReset.py` |
| 5. 性能/压力 | `SYS_KPIO_BasicPerformance`、`SYS_KPIO_StressIOTest` | 验证开启KPIO加密后的性能表现符合预期规格,以及长时间(3天级)压力下的稳定性 | `SYS_KPIO_StressIOTest.py` |

**环境依赖提醒：** KPIO以及底层的TCG SP初始化流程相对"重"（涉及Take Ownership等一次性操作），脚本收尾都会调用`sedutilRevertTPer`还原现场，如果某次运行中途被杀掉没走到收尾步骤，可能导致后续脚本在初始化阶段（`checkKPIOStatus`发现盘已经处于KPIO激活但状态不明的状态）报错，现场排查时优先确认盘当前的KPIO/Opal状态是否处于一个"半配置"的中间态。

---

## 5 个代表脚本精读

### 1. `KPIO_001_BasicFunctionEncryptAESOrSM4.py` — 最基础的KPIO加密验证（建议第一个读）

**一句话：** 随机选AES或SM4加密模式，初始化KPIO（Take Ownership+激活KPIO SP），注入KEK/多个MEK，然后循环24小时不断用随机挑选的KeyTag写入一段数据、用同样的KeyTag读出、再和原始数据比较（`mode="compare"`），全程验证"用哪个KeyTag写的，必须用同一个KeyTag才能正确读出解密"这条核心规则。

**关键步骤：**

```117:130:Samanea_Scripts/SysKPIO/KPIO_001_BasicFunctionEncryptAESOrSM4.py
            EncMode = random.randint(0, 1)
            if EncMode != originMode:
                SpecStruct.Mat(dev=dev, aes_enc_mode=EncMode, test_case=self)   # 切换AES/SM4加密算法
                self.reset.removeRescanPCIe(pciPort=pcieInfo)                   # 切换后需要remove/rescan生效
            self.kpioInst.enableKPIO(devNum=devNum)                             # 检查并启用KPIO(TCG SP流程)
        self.kpioInst.injectKey(devNum=devCnt, keyNum=mekCount)                 # 注入KEK+多个MEK,每个对应一个KeyTag
```

```178:186:Samanea_Scripts/SysKPIO/KPIO_001_BasicFunctionEncryptAESOrSM4.py
                    write_kwargs = {"dev": filename, "mode":"write", "dataFile":dataFile, "startlba":startlba,
                                     "count":count, "dataSize":size, "keytag":keytag}
                    read_kwargs = {"dev": filename, "mode":"read", ..., "keytag":keytag}          # 用同一个keytag读
                    compare_kwargs = {"dev": filename, "mode":"compare", "dataFile":dataFile, ...}   # 比较原始文件和读出内容
```

**调用的命令/API：** `SpecStruct.Mat(aes_enc_mode=)`（切换加密算法）；`KPIO.KPIOCommand().enableKPIO/injectKey/KPIOWriteReadData`；`TCGSedutil.sedutilRevertTPer(encryptionStatus=2)`（收尾还原）。

**Pass/Fail 判定：** `KPIOWriteReadData(mode="compare")`发现读出内容和原始写入文件不一致即失败（说明用同一个KeyTag加解密的结果不对称，或者数据本身被损坏）；任何一步KEK/MEK注入失败也会直接中断。

**如果它 fail 了：**
- 先确认失败发生在哪个KeyTag上，以及当时的加密模式（AES还是SM4）——如果只在切换到某一种算法后才出问题，问题范围可以缩小到该算法的硬件实现
- 如果是切换加密模式后的第一轮就失败，检查`removeRescanPCIe`是否真的让盘完成了重新初始化（现场`lspci`确认设备重新出现），加密模式切换需要盘重新走一遍初始化流程，没rescan成功会导致后续操作全部建立在"旧模式"的错误状态上
- compare失败但write/read本身命令都返回成功→这是最需要关注的数据完整性问题，记录具体的`startlba`/`count`/`keytag`/`dataFile`组合，方便复现

---

### 2. `KPIO_009_MultiNSMixDestroyMEK.py` — 密钥销毁生命周期（含"预期失败"验证）

**一句话：** 创建2个NS，各自注入KEK和2个MEK（KeyTag 1/2），分别用两个KeyTag写入并读取验证正常，然后**销毁所有MEK**，此时再用KeyTag 1/2读取应该**必须失败**并报`InvalidKeyTag`（这是判定通过的一部分，不是失败！），接着重新注入同样的MEK，验证又能正常读取——完整覆盖了"密钥销毁=数据不可读，重新注入同密钥=数据恢复可读"这个加密销毁的核心生命周期。

**关键步骤（对照Steps/Pass Criteria）：**

```7:33:Samanea_Scripts/SysKPIO/MultiNS/KPIO_009_MultiNSMixDestroyMEK.py
<STEPS>
    1.Create 2 NS;
    2.NS1/NS2 inject KEK, Inject MEK 1, 2 with key tag 1, 2;
    3.NS1/NS2 write data, read use key tag 1;
    4.NS1/NS2 write data, read use key tag 2;
    5.destroy All MEK;
    6.NS1/NS2 read use key tag 1,2;                 # 这一步应该失败!
    7.NS1/NS2 Inject same MEK again
    8.NS1/NS2 read data use key tag 1,2;             # 重新注入后应该恢复正常
</STEPS>
<PASS_CRITERIA>
    check 5: NS destroy MEK success;
    check 5: NS read data use key tag 1,2 shall fail with 'InvalidKeyTag';   # 明确写在PASS_CRITERIA里的"应该失败"
    check 6: NS inject same MEK again success;
    check 7: NS read data use key tag 1,2 success;
</PASS_CRITERIA>
```

**关键设计点：** 这是本目录里一个很好的"正向/负向验证结合"的例子——**如果销毁密钥后用原KeyTag居然还能正常读出数据，这反而是严重的安全Bug**（意味着加密销毁没有真正生效，数据泄露风险）。读这类脚本时一定要先看`<PASS_CRITERIA>`，搞清楚"哪一步应该成功、哪一步应该失败"，不能简单地认为"报错=测试失败"。

**Pass/Fail 判定：** ①销毁MEK前的写读验证失败→`CaseFail`；②销毁MEK**后**用原KeyTag读取居然**没有**报`InvalidKeyTag`→这才是`CaseFail`（安全问题）；③重新注入同一个MEK后读取依然失败→`CaseFail`（密钥恢复机制有问题）。

**如果它 fail 了：**
- 第一步永远是先确认失败发生在哪个Step——如果是"销毁后应该报错却没报错"，这类问题优先级最高（涉及数据安全），需要立即找开发确认；如果是"重新注入同密钥后依然读不出原数据"，说明密钥恢复/绑定机制有问题
- 现场手动执行`ClearMEK`对应的命令后，用`nvme`工具直接尝试读取该KeyTag对应区域，确认控制器返回的具体状态码是否符合`InvalidKeyTag`语义
- 如果多NS场景下只有其中一个NS表现异常（比如NS1的MEK销毁"泄露"影响了NS2），这属于NS级别密钥隔离性的问题，属于比单NS场景更严重的一类Bug

---

### 3. `SYS_KPIO_IOMixReset.py` — KPIO + 5种Reset叠加

**一句话：** 初始化KPIO并注入随机数量（3~128个）的MEK，之后遍历5种Reset类型（`HotReset`/`resetByLinkDown`/`resetByFLR`/`resetByEN`/`resetByNSSRC`），每种Reset下都用固定的KeyTag跑一轮带`kpio_en=1`的fio背景IO并触发Reset，验证Reset不会破坏KPIO的密钥状态或导致加密数据错乱，逻辑结构和`SysPI`目录的`SYS_PI_MixReset.py`几乎一致（先起IO确认线程存活→发Reset→根据Reset类型判断IO该不该被打断→50轮循环结束后做一次最终健康检查）。

**关键步骤：**

```128:151:Samanea_Scripts/SysKPIO/SYS_KPIO_IOMixReset.py
                self.fioList = [{"filename": filename, ..., "ioengine": "io_uring_cmd",
                                  "kpio_en": 1, "keytag": keytag, ...} for filename in self.ngList]
                self.fioexe.runBgFIOByMultipleThreads(kwargsList=self.fioList)
                if not all(threadIns.is_alive() for threadIns in self.fioexe.bgFioThreadList):
                    raise SamaneaError.CaseFail(...)
                for devNum in range(self.getDevices()):
                    self.resetexe.reset(devNum=devNum, resetType=resetType)
                if self.checkFIOrunning():
                    waitFlag = 0
                    if resetType not in self.interruptFIOList:
                        raise SamaneaError.ExceptError("FIO is not running!!!")
```

**关键设计点：** 和`SysPI`的Reset叠加脚本对比阅读会发现这是同一套"Reset+特性叠加"的测试模板（同样的`interruptFIOList`判定逻辑、同样的"最终健康检查"收尾），说明Samanea框架里"某特性 + Reset"这类叠加测试有一套复用度很高的标准写法，读懂一个就能快速理解一整类。

**Pass/Fail 判定：** 与`SYS_PI_MixReset.py`结构相同：IO没起来/不该被打断的Reset却打断了IO/最终健康检查失败，任一条件触发即`CaseFail`。

**如果它 fail 了：**
- 排查思路和[SysPI的Reset叠加脚本](08_SysPI_学习指南.md)完全一致，先确定Reset类型和是否属于"预期会打断IO"的类型
- KPIO特有的额外排查点：如果Reset之后IO恢复了但读出的数据解密不正确，需要额外确认Reset是否影响了控制器内部缓存的密钥状态（现场可以用`checkKPIOStatus`确认Reset后KPIO是否依然处于Enabled状态，MEK是否还能正常被引用）

---

### 4. `KPIO_020_KPIOMixFormatOrFWUpdate.py` — KPIO + 格式化/固件升级

**一句话：** 验证`nvme format`（用户数据擦除操作）以及固件升级这两类"会重置控制器较多内部状态"的操作，执行前后KPIO配置本身（KEK/MEK/KeyTag绑定关系）的正确性——重点关注"格式化到底应不应该清掉KPIO密钥配置"这个边界行为是否符合规范预期。

**关键设计点：** 这类脚本的价值在于明确"哪些操作会影响KPIO配置、哪些不会"的边界：`nvme format`通常被设计为"擦除用户数据"，但如果实现不当可能意外把KPIO的密钥配置也清掉（或者反过来，密钥配置没清掉但用户以为格式化后数据已经不可恢复，这其实是更严重的安全预期不符问题）；固件升级则要确保升级过程不会破坏已经建立好的KPIO密钥体系。

**Pass/Fail 判定：** 格式化/固件升级前后，KPIO状态查询结果（是否仍是Enabled、MEK数量是否符合预期）和实际数据可读性是否符合"设计预期"（具体预期取决于产品规格定义，需要对照需求文档，不能凭直觉判断"应该清"还是"应该保留"）。

**如果它 fail 了：**
- 这类脚本的排查第一步是**先确认产品规格对"format/固件升级是否应该清除KPIO配置"的定义**，而不是直接假设某种行为是Bug——不同产品线的设计预期可能不同
- 现场分别在操作前后执行`checkKPIOStatus`，对比状态变化是否符合规格

---

### 5. `SYS_KPIO_StressIOTest.py` — 长时间压力测试（3天级）

**一句话：** 用KPIO跑fio覆盖尽可能多的stress特性组合（多种模式/blocksize/队列深度/多KeyTag），连续运行3天，验证长时间高压力下KPIO加解密不会出现累积性问题（比如密钥状态在极端压力下的稳定性、性能是否随时间劣化）。

**关键设计点：** 长时间压力测试的排查思路和短流程功能测试不同——**失败往往不是"必然复现"，而是"小概率、需要长时间累积才触发"**，因此现场排查时第一步要确认失败发生在整个3天周期里的哪个时间点、当时的具体测试参数组合（KeyTag/blocksize/qd），而不是简单重跑整个用例（重跑3天成本很高，应该先尝试用记录到的具体参数组合做短时间复现）。

**Pass/Fail 判定：** fio结果校验失败、KPIO读写数据比对失败，或者进程/系统在压力下崩溃/hang住。

**如果它 fail 了：**
- 优先查日志里失败发生的准确时间点和当时正在跑的具体fio参数组合，尝试用这组参数单独复现（不需要真的再跑3天）
- 检查系统资源指标（内存、CPU），长时间高压力测试更容易暴露资源泄漏类问题（比如每次密钥切换都分配一点内存但没释放，3天后内存耗尽）
- 结合`dmesg`看是否有NAND介质寿命相关的告警（长时间大量写入本身就会加速介质磨损），确认失败是KPIO相关问题还是纯粹的介质寿命问题

---

## 推荐精读顺序

| 阶段 | 类别 | 建议脚本 | 为什么这么排 |
| --- | --- | --- | --- |
| 1 | 基础加密功能 | `KPIO_001_BasicFunctionEncryptAESOrSM4.py` | 先吃透KEK/MEK/KeyTag三者关系，这是本目录所有脚本的基础 |
| 2 | 密钥生命周期 | `KPIO_009_MultiNSMixDestroyMEK.py` | 学会区分"预期失败"和"真正的Bug"，这是KPIO这类安全特性测试里非常重要的思维方式 |
| 3 | Reset叠加 | `SYS_KPIO_IOMixReset.py` | 对比[SysPI的Reset叠加脚本](08_SysPI_学习指南.md)，理解Samanea框架"特性+Reset"叠加测试的复用模板 |
| 4 | Format/固件叠加 | `KPIO_020_KPIOMixFormatOrFWUpdate.py` | 学习"先搞清楚产品规格预期，再判断是否是Bug"这个排查前提 |
| 5 | 长时间压力 | `SYS_KPIO_StressIOTest.py` | 理解压力测试类失败的排查思路和功能测试完全不同，重点是"定位参数组合再局部复现" |

---

## 小结：这个目录教会你什么

读完 `SysKPIO` 之后，你应该已经能：
- 理解KEK/MEK/KeyTag三者的关系，以及KPIO"按IO粒度选密钥"和TCG SED"整盘一个密钥"的本质区别，知道这个特性对多租户/合规销毁场景的价值
- 知道KPIO建立在TCG Opal SP架构之上（`takeOwnership`/`activate_KPIO_SP`/`sedutilRevertTPer`这些方法名的来源），遇到TCG相关术语可以类比理解
- 学会"预期失败"和"真正的Bug"的区分方法——先看`<PASS_CRITERIA>`搞清楚每一步该成功还是该失败，这个思维方式在其它安全特性（TCG SED本身、Sanitize等）测试里同样适用
- 认识到"特性 + Reset/Format/固件升级"这类叠加测试在Samanea框架里有很强的模板复用性，对比着`SysPI`目录读，能大幅提升阅读效率
- 理解长时间压力测试类失败的排查思路：先定位具体触发时间点和参数组合，再尝试局部复现，而不是盲目重跑整个长周期用例
