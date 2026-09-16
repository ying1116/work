# `Samanea_Scripts/SysExpansionNamespace/` 与 `SysFlexNameSpace/` 学习指南

> 本篇合并讲解两个目录：`SysExpansionNamespace`（12个脚本，全部以 `SYS_ENS_` 开头）和 `SysFlexNameSpace`（8个脚本，全部以 `SYS_FNS_` 开头）。之所以合并成一篇，是因为它们都是在 [11_SysNamespace_学习指南.md](11_SysNamespace_学习指南.md) 讲过的标准NS管理（Create/Delete/Attach/Detach、NSZE/NCAP）基础上，各自延伸出的一个"高级特性"专项：前者延伸"容量"维度（NS创建后能不能长大），后者延伸"分配粒度/拓扑"维度（NS的物理空间能不能碎片化、灵活地拼凑）。读本篇前建议先回顾一遍11篇里NSZE/NCAP和Attach/Detach的基础概念。

## 这个目录测的是什么

**Expansion Namespace（扩容NS，`SysExpansionNamespace`）测的是"一个已经创建好、正在使用中的NS，能不能在不删除重建、不丢数据的前提下把容量变大"。**

标准NVMe规范里，如果要让一个NS变大，通常做法是：先`Delete Namespace`，再用更大的`nsze`/`ncap`重新`Create Namespace`，这个过程里NS原来的数据是不保证保留的（相当于"推倒重建"）。而Samanea项目内的产品支持一个厂商自定义（VU，Vendor Unique）的**Expansion Namespace命令**（`SpecStruct.py`里`NameSpace.ExpansionNS()`，VU opcode `0xD`，`cdw10`selector为`0xE`；用户态等价的CLI是`sudo sfx-nvme sfx expand-cap`），可以直接把一个**已存在**的NS的`nsze`/`ncap`原地改大，不需要先删除，NS上原有的数据完整保留。这就是"扩容"和标准NS重建最本质的区别——**扩容是增量操作，重建是破坏性操作**。

在`Samanea_Lib/SpecStruct.py`的`Capacity.setCapacity()`里可以看到这两条路径是怎么被统一调度的：如果要扩大的目标容量比当前容量大，并且`self.testCaseIns.expansionSupport`（`TestBase.py`里默认`True`）这个开关打开，就走`namespaceInst.ExpansionNS(...)`原地扩容；否则（比如要缩小容量，或者产品线不支持扩容VU命令）就退回到`DeleteNS`+`nsSizeAlign`+`CreateNS`+`AttachNS`的标准重建路径。测试脚本里最常用的入口是`self.setMultiCapacity(devList=..., capacity=...)`（`TestCase.py`），它会自动帮你判断走哪条路径，大多数`SYS_ENS_`脚本并不直接调`ExpansionNS`，而是通过这层封装间接触发。

**Flex Namespace（灵活命名空间，`SysFlexNameSpace`）测的是另一件事：一个NS的物理空间，是不是必须是连续的一大块？**

标准NS分配方式（包括上面讲的扩容）默认假设NS背后对应的物理空间是（或者尽量是）连续的大块区域，这样才能用简单的`nsze`/`ncap`表示。而"NS Flex"特性打开后，盘的最小分配粒度会从整块的`map unit`（4K/8K/16K，参见11篇里的`bigMapFlag`）细化到一个更小的**SGM（Segment，段）**粒度，并允许一个NS的逻辑地址空间由**多段不连续的物理区域（RNG，Range）**拼接而成——即"逻辑上是一整块连续LBA，物理上可能散落在盘的很多个角落"。这让NS的容量分配变得更灵活（可以更精细地把空间切给很多个NS，减少浪费），但代价是可能引入**碎片化（Fragmentation）**，对性能有潜在影响，这也是`SysFlexNameSpace`目录里测试的重点之一。

代码层面，Flex NS特性通过`TestCase.py`里的`ns_flex_flag(dev, flag)`方法开关：`flag=1`发送VU命令`SpecStruct.Mat(dev=dev, discontinue_lba_enable=1)`打开（`discontinue_lba_enable`字面意思就是"允许不连续LBA"），`flag=0`同样发`Mat`命令但`discontinue_lba_enable=0`关闭；开关是否生效通过`getGranularity()`（封装了`nvme id-ns-granularity`命令）读到的分配粒度是否还是默认的`(4096, 4096)`来判断——如果粒度变小了（不再是4096字节），说明Flex NS已经生效。

**两者的关系**：扩容NS和Flex NS是两个相对独立、可以同时存在的特性，都是标准NS管理的"延伸能力"，但延伸的维度不同——扩容解决"容量能不能长大"，Flex NS解决"空间能不能碎片化/灵活拼凑"。两个目录的测试脚本结构也高度相似（都是"创建/操作NS + fio读写校验 + 断电/重启/FW升级等异常场景叠加"这套组合拳），这也是为什么放在一篇文档里对比着讲更容易理解。

## 前置概念：扩容与灵活命名空间专属术语

| 术语 | 含义 |
| --- | --- |
| **Expansion Namespace命令（`ExpansionNS()`）** | `SpecStruct.py`里`NameSpace`类的方法，本质是VU Admin命令（opcode`0xD`，selector`0xE`），把一个已存在NS的`nsze`/`ncap`原地改大而不删除NS，原有数据保留；nvme驱动模式下等价CLI是`sudo sfx-nvme sfx expand-cap --namespace-size=... --namespace-cap=...` |
| **`expansionSupport` / `useExpendCap` 开关** | `Capacity.setCapacity()`里的调度开关（`TestBase.py`默认`self.expansionSupport=True`）：目标容量变大且开关打开时走`ExpansionNS`原地扩容；目标容量变小，或开关关闭时，退回`DeleteNS`+`CreateNS`+`AttachNS`的标准重建流程——这是理解"扩容"和"11篇讲的标准NS删建"两条路径分岔点的关键 |
| **`setMultiCapacity(devList, capacity)`** | `TestCase.py`里对多卡场景的封装，测试脚本改容量基本都调这个方法而不直接调`ExpansionNS`，内部会判断当前容量和目标容量的关系自动选择扩容或重建路径 |
| **8T容量阈值 / mapUnit联动扩容（`mapunit_flag`）** | 多个`SYS_ENS_`脚本里能看到`if originCapacity >= 7680 and MaxCap > 7680`这样的分支：当盘的容量跨过约7.68TB（8T盘的物理容量）这个门槛时，盘的`mapUnit`（映射粒度4K/8K/16K，参见11篇`bigMapFlag`）会跟着变化，此时不能直接扩容，需要先扩到一个中间容量、再继续扩，脚本里普遍用`mapunit_flag`标记这种特殊路径 |
| **`checkSetMapSize(expandFlag=True)`** | 扩容前的自检：结合当前`map_unit`和所有已分配NS（除了正在被扩容的最后一个）的`nsze`总和，检查扩容目标是否会超出当前`mapUnit`能支持的最大容量上限，超出则说明这次扩容请求本身不合理 |
| **NS Flex特性开关（`ns_flex_flag(dev, flag)`）** | `TestCase.py`封装：`flag=1`发送VU命令`Mat(discontinue_lba_enable=1)`打开Flex NS，`flag=0`同样发`Mat(discontinue_lba_enable=0)`关闭；通过`getGranularity()`（即`nvme id-ns-granularity`）读到的粒度是否偏离默认`(4096,4096)`来验证开关是否真的生效 |
| **SGM（Segment，段）与SGM粒度** | Flex NS打开后盘的最小空间分配单位；`getGranularity()`返回的`(namespace-size-granularity, namespace-capacity-granularity)`就是SGM粒度（字节），远小于整块`map unit`，创建NS时的`nsze`/`ncap`理论上应该是SGM粒度的整数倍（脚本里的`alignCnt`/`nszeAlign`参数就是干这个的） |
| **RNG（Range，非连续物理区间）与RNG count** | 一个NS的逻辑LBA空间在物理上可能被拆成多段不连续区间，每一段就是一个RNG；`SpecStruct.GetManufacture`（VU命令`showNsRngInfo`，注意`nsid`必须通过`cdw14`传递）能查到某个NS当前的`ns_rng_num`（RNG数量）、`ns_sgm_gran`（SGM粒度）、`ns_sgm_num`（SGM总数）以及每个RNG的起始位置和长度（`ns_rng_arr`），是验证碎片化程度的直接手段 |
| **`createRandCapNs(nvmcap, nsNumber)`** | `TestCase.py`辅助方法：把一块剩余容量`nvmcap`按SGM粒度切分成`nsNumber`份随机大小（且都是粒度整数倍）的容量列表，是Flex NS场景下"随机创建一堆不同大小NS"的标准打法 |
| **碎片化构造技巧（Create 2N + Delete Odd）** | `SYS_FNS_FragmentationPerformanceTest.py`里总结出的通用手法：要让一个NS精确拥有N个RNG，先创建`2N`个连续排列、覆盖整盘的小NS，删除其中奇数编号的N个腾出N段不连续空闲区，再用剩余全部空闲空间创建目标NS——因为可用空闲空间正好是这N个不连续的缺口，固件被迫把新NS映射到恰好N个物理区间上 |
| **扩容/Flex场景下的"数据完整性"校验主线** | 两个目录的脚本几乎都遵循同一个模式：操作前用`fio`+`verify=md5/crc32c`写一遍数据 → 做扩容/增删NS/断电/format等操作 → 再用`fio`+`verify`读回来做校验，确保"容量变化/空间重新分配"这类元数据级别的操作不会波及已经写入的用户数据 |

---

## 子分类

| 分类 | 所属目录 | 特征 | 核心测试意图 | 代表脚本 |
| --- | --- | --- | --- | --- |
| 1. 基础扩容 + 文件系统 | SysExpansionNamespace | 单NS建`ext4`/`xfs`，扩容后检查文件系统本身（`resize2fs`/`xfs_growfs`）能跟着变大 | 验证`ExpansionNS`底层生效后，操作系统上层的文件系统能感知到新容量并正确扩展、数据不丢 | `SYS_ENS_EXT4ForBasicTest.py`、`SYS_ENS_XFSForBasicTest.py`、`SYS_ENS_MultipleExpansionNSWithFS.py` |
| 2. 多NS + 只扩容其中一个 | SysExpansionNamespace | 先创建2~8个NS均分容量，只对**最后一个NS**调用`ExpansionNS`扩容，其它NS不变 | 验证扩容操作的目标精度——只扩指定的那个NS，其它NS的容量/数据不受影响；同时练习`ExpansionNS()`的直接调用方式 | `SYS_ENS_RandomCreateAndExpansionNSWithIO.py`、`SYS_ENS_RandomCreateAndExpansionNSWithFSMixIO.py` |
| 3. 纯块设备扩容 + IO | SysExpansionNamespace | 不建文件系统，直接对`/dev/nvmeXn1`裸设备做fio全盘写读+md5校验，扩容前后各做一轮 | 最直接的"扩容不丢数据"验证，剥离文件系统这层变量，专注NS本身的容量元数据变化是否安全 | `SYS_ENS_RandomExpansionNSWithIO.py`、`SYS_ENS_RandomExpansionNSWithLongTimeIO.py` |
| 4. 扩容 + Format/Trim | SysExpansionNamespace | 扩容后再发`nvme format`或fio trim，验证擦除类操作和扩容互相不干扰 | 验证扩容之后，容量相关的其它管理命令（格式化、trim）仍然工作正常，不会因为容量刚变化过而产生异常 | `SYS_ENS_MultipleExpansionNSWithFormat.py`、`SYS_ENS_MultipleExpansionNSWithTrim.py` |
| 5. 扩容 + 断电/重启 | SysExpansionNamespace | 扩容+文件系统/裸设备IO，叠加`SystemPF`（断电）或`Reboot`，复用`cont`断点续跑机制 | 验证"扩容"这个容量元数据变更操作，在异常断电/重启场景下依然能正确持久化，不会半途夹生 | `SYS_ENS_RandomExpansionNSWithFSSystemPF.py`、`SYS_ENS_RandomExpansionNSWithFSSystemReboot.py`、`SYS_ENS_RandomExpansionNSWithMixIOSystemPF.py` |
| 6. Flex NS基础：随机创建 + 高频增删 | SysFlexNameSpace | 打开Flex NS后随机创建大量不同容量的NS，一边跑fio一边高频随机删除/新建NS（重复上百轮） | 验证Flex NS打开后，细粒度、随机容量的NS能不能被正常创建/删除，高频增删过程中IO不受影响 | `SYS_FNS_RandomFlexNSWithFio.py` |
| 7. Flex NS + 文件系统/Format | SysFlexNameSpace | 在Flex NS的多个小NS上建文件系统跑fio，或对随机NS发`nvme format`改变sector size | 验证Flex NS场景下文件系统层和format命令依然能正常工作，不会因为底层空间碎片化而出问题 | `SYS_FNS_FlexNsWithFileSystemFioVerify.py`、`SYS_FNS_FlexNSWithFioFormat.py` |
| 8. Flex NS + 管理命令/固件升级/Reset | SysFlexNameSpace | Flex NS状态下叠加`nvme`管理命令风暴、热升级固件、5种Reset方式 | 验证Flex NS这个"常驻状态"和其它异常操作（FW升级、Reset、高频管理命令）叠加时的稳定性，而不仅仅是Flex NS自己的功能 | `SYS_FNS_FlexNsWithFioNvmeCmd.py`、`SYS_FNS_FlexNsFWDownloadWithFio.py`、`SYS_FNS_FlexNSWithFioResetVerify.py` |
| 9. Flex NS + 极限数量/断电 | SysFlexNameSpace | 创建平台最大数量NS，来回删奇偶编号收敛成2个NS，叠加断电/重启，`cont`断点续跑 | 验证Flex NS + 断电这两个"高风险动作"叠加时，平台规格上限（`maxNsNum`）附近的稳定性 | `SYS_FNS_MaxFlexNSWithSystemPFRebootFioVerify.py` |
| 10. Flex NS + 碎片化性能对比 | SysFlexNameSpace | 用"Create 2N+删奇数"技巧精确构造RNG=1/2/4/8/…/128的NS，各跑一遍标准化fio负载，对比IOPS/带宽/时延随碎片化程度的变化 | Flex NS目录里唯一的"性能"专项：量化碎片化程度对读写性能的影响，而不是单纯验证功能对错 | `SYS_FNS_FragmentationPerformanceTest.py` |

---

## 5 个代表脚本精读

### 1. `SYS_ENS_EXT4ForBasicTest.py` — 基础扩容 + 文件系统（建议第一个读）

**一句话：** 在单个NS上建ext4文件系统，写入数据校验md5，然后调`setMultiCapacity`触发一次容量扩大（`ExpansionNS`原地扩容），扩容后用`resize2fs`让文件系统跟着扩容，校验容量确实变大、数据完整保留，最后恢复原始容量，循环10轮。这是理解"扩容"落到操作系统层面长什么样的最直接入口。

**关键步骤：**

```127:134:Samanea_Scripts/SysExpansionNamespace/SYS_ENS_EXT4ForBasicTest.py
            # Step4: Expansion namespace randomly
            self.logger.info("Step%s: Expansion namespace randomly" % self.insideTestStep)
            if mapunit_flag:
                capacity = random.randint(capacity, MaxCap)
            else:
                capacity = random.randint(int(originCapacity), int(originCapacity*2))
            capacityList =[capacity for _ in range(self.getDevices())]
            self.setMultiCapacity(devList=self.devList, capacity=capacityList, recover=True)
```

```137:151:Samanea_Scripts/SysExpansionNamespace/SYS_ENS_EXT4ForBasicTest.py
            self.logger.info("Step%s: Check ext4 filesystem has been expanded" % self.insideTestStep)
            for dev in self.devList:
                devname = dev.split("/")[-1]
                cmdline = "lsblk |grep %s | awk '{print $4}'"%devname
                size = self.systemCmd.sendSystemCmd(cmdline, stdout=True, showLog=True).strip()
                self.logger.info("lsblk size %s" % size)
                self.systemCmd.sendSystemCmd("sudo resize2fs {}".format(dev), showLog=True)
                currentDF = self.df_mountInfo(dev)
                self.logger.info("current size %s" % currentDF['Size'])
                currentDF['Size'] = float(currentDF['Size'].split("T")[0])
                size = float(size.split("T")[0])
                if size - currentDF['Size'] <= size * 0.05:
                    self.logger.info("Check ext4 filesystem has been expanded success")
                else:
                     raise SamaneaError.CaseFail("After expanded ns, ext4 filesystem has not been expanded!")
```

**调用的命令/API：** `SpecStruct.Capacity().setCapacity()`（经由`TestCase.setMultiCapacity`调用，内部按需选择`ExpansionNS`原地扩容或删建重来）；`self.mkfsOnDevices`/`self.mountDevices`；`sudo resize2fs`；`FIO.FIO().writeFilesOnMultiMountPoints/readFilesOnMultiMountPoints`。

**Pass/Fail 判定：** `lsblk`看到的块设备新容量和`resize2fs`后文件系统实际可用容量（`df`）之差必须在5%以内（判定文件系统确实跟着扩容了）；扩容前后写入的数据md5校验必须一致，任一项不满足判`CaseFail`。

**如果它 fail 了：**
- 先区分是"块设备层"还是"文件系统层"出的问题：`lsblk`看到的容量没变大，说明`ExpansionNS`本身没生效，要去查`Capacity.setCapacity()`里到底走的是扩容分支还是重建分支（现场看日志里有没有"Send Nvme Expansion Namespace command"或`sfx-nvme sfx expand-cap`相关的输出）；如果块设备容量变大了但`resize2fs`之后`df`看到的还是旧值，问题在文件系统扩展这一步，属于常规文件系统问题（参考[Debug排查手册](02_Debug排查手册.md)）
- 如果是数据校验（md5）失败，要确认失败的文件是"扩容前写的"还是"扩容后写的"——前者说明扩容操作本身破坏了已有数据（严重问题），后者更可能是普通的fio/文件系统问题
- 遇到7.68TB附近（`mapunit_flag`分支）的失败要格外注意，这是`mapUnit`联动变化的边界，现场确认盘当前的`map_unit`和期望值是否一致，必要时看是否触发了"先format换map unit再扩容"这条特殊路径但执行有问题
- 收尾"恢复原始容量"失败会让后续循环基于错误的容量基准继续跑，如果发现某一轮之后容量相关的断言持续报错，要往前翻找到第一次恢复失败的位置

---

### 2. `SYS_ENS_RandomExpansionNSWithIO.py` — 裸设备扩容的数据完整性（核心场景）

**一句话：** 不经过文件系统，直接对整块盘做fio全盘写入（md5校验），随机触发一次容量扩大，然后**先重新读回原容量范围内的数据校验md5**，确认扩容操作完全没有破坏已有数据，之后再对新增出来的容量空间写入、读取新数据做二次校验。这是"扩容不丢数据"最纯粹、最直接的验证方式。

**关键步骤：**

```125:132:Samanea_Scripts/SysExpansionNamespace/SYS_ENS_RandomExpansionNSWithIO.py
            # Step2: Expansion namespace randomly
            if mapunit_flag:
                capacity = random.randint(capacity, MaxCap)
            else:
                capacity = random.randint(int(self.originCapacity), int(self.originCapacity*2))
            self.logger.info("Step%s: Expansion namespace randomly to %s" % (self.insideTestStep, capacity))
            capacityList =[capacity for _ in range(self.getDevices())]
            self.setMultiCapacity(devList=self.devList, capacity=capacityList, recover=True)
```

```134:141:Samanea_Scripts/SysExpansionNamespace/SYS_ENS_RandomExpansionNSWithIO.py
            # Step3: fio read originCapacity with verify md5
            self.logger.info("Step%s: fio read originCapacity with verify md5" % self.insideTestStep)
            self.fioexe.runBgFIOByMultipleThreads(kwargsList=self.readList, initFlag=True,
                                                waitThreadFinishTimeout=0)
            fioReadOutput = [f"{fioArgs['output']}.sum" for fioArgs in self.readList]
            if any(self.fioexe.fioResultList):
                self.logger.info(f"FIO failed! Please check fio output: {fioReadOutput}")
                raise SamaneaError.CaseFail("Background FIO read run failed!")
```

**关键设计点：** 扩容动作（Step2）和"读回原容量数据校验"（Step3）紧紧相邻——这不是巧合，而是这个脚本测试思路的核心：**扩容操作本身理论上只应该在NS末尾"追加"新的地址空间，绝对不应该影响NS前面已经写过数据的那部分地址**。所以Step3特意只读`originCapacity`范围（写入时的旧容量），而不是立刻去读扩容后的新容量，这样能最精确地定位"如果数据丢了，是扩容操作本身的问题，而不是新增空间本身有没有问题"。

**调用的命令/API：** `SpecStruct.Capacity().setMultiCapacity`（内部`ExpansionNS`）；`FIO.FIO().runBgFIOByMultipleThreads`（`verify="md5"`）。

**Pass/Fail 判定：** 扩容前写入、扩容后读回的原容量范围数据md5必须一致；扩容后新写入并读回的新增容量范围数据md5也必须一致；任一环节fio结果异常判`CaseFail`。

**如果它 fail 了：**
- 先确认是"扩容前数据（originCapacity范围）"还是"扩容后新写数据（新增容量范围）"校验失败——前者是**扩容破坏已有数据**的严重问题，应该优先分析固件在处理`ExpansionNS`命令时是否有把已分配LBA的映射关系搞乱；后者更可能是新增空间本身的映射表初始化或边界计算有问题
- 现场用`nvme id-ns <dev>`确认扩容后的`nsze`/`ncap`是否和脚本期望的`capacity`一致，如果数值本身就不对，说明`ExpansionNS`命令参数计算（`calculateLba`等）有偏差
- 这个脚本要求在4T以上的盘运行（`<COMMENT>`里的`need run on 4T`），如果在小容量盘上跑，`capacity = random.randint(int(self.originCapacity), int(self.originCapacity*2))`这类计算可能超出盘的物理容量上限，要先排除这种环境不匹配的问题

---

### 3. `SYS_ENS_RandomCreateAndExpansionNSWithIO.py` — 多NS共存下只扩容目标NS

**一句话：** 先创建2~8个均分容量的NS并写满做基线，然后**只对最后一个NS**直接调用`self.exns.ExpansionNS(nsze=..., ncap=..., nsid=self.nsNumber, ...)`把它的容量单独扩大，其它NS容量不变；读回所有NS的原有数据校验、再写读新数据做二次校验，最后删除所有NS恢复原始单一NS状态。这是本目录里少数**直接调用`ExpansionNS()` API**（而不是通过`setMultiCapacity`间接调用）的脚本，最适合用来看清这个VU命令本身的参数含义。

**关键步骤：**

```147:157:Samanea_Scripts/SysExpansionNamespace/SYS_ENS_RandomCreateAndExpansionNSWithIO.py
            # adapt for bigmapunit
            MaxCap = self.getCurrentMaxCapacity()
            self.logger.info("MaxCap=%s" % MaxCap)
            if self.originCapacity >= 7680 and MaxCap > 7680:
                capacity = random.randint(int(self.originCapacity*1.1), MaxCap)
                nsze = self.exns.getNsze(int(self.originCapacity*1.1))
                nsze = nsze - sum([sizeList[i][1] for i in range(len(sizeList) - 1)])
                self.logger.info("expansion last ns to %s" % int(self.originCapacity*1.1))
                self.exns.ExpansionNS(nsze=nsze, ncap=self.ncap, nsid=self.nsNumber, adminPassthruVU=True)
            else:
                capacity = random.randint(int(self.originCapacity), int(self.originCapacity*2))
```

```168:172:Samanea_Scripts/SysExpansionNamespace/SYS_ENS_RandomCreateAndExpansionNSWithIO.py
            # Step3: expansion last ns 
            self.logger.info("Step%s: expansion last ns " % self.insideTestStep)
            nsze = self.exns.getNsze(capacity)
            nsze = nsze - sum([sizeList[i][1] for i in range(len(sizeList) - 1)])
            self.exns.ExpansionNS(nsze=nsze, ncap=self.ncap, nsid=self.nsNumber, adminPassthruVU=True)
```

**关键设计点：** `nsze`的计算方式很值得注意——`self.exns.getNsze(capacity)`算出的是"盘总容量对应的nsze"，再减去除最后一个NS之外**其它所有NS已占用的nsze总和**，剩下的才是最后一个NS应该扩到的目标值。这是因为多个NS共享同一块物理盘的地址空间，扩容其中一个NS时必须保证不会和其它NS的地址范围重叠。`nsid=self.nsNumber`明确指定了只扩最后一个NS，`adminPassthruVU=True`表示这次走VU Admin Passthru的方式发送命令。

**调用的命令/API：** `SpecStruct.NameSpace().ExpansionNS()`直接调用；`self.exns.getNsze()`辅助计算；`FIO.FIO().runBgFIOByMultipleThreads`。

**Pass/Fail 判定：** 被扩容的最后一个NS上，扩容前写入的数据在扩容后必须能完整读回（md5一致）；其它未被扩容的NS不受影响（隐含前提，虽然本脚本没有专门对其它NS再做一轮读校验，但如果扩容计算的地址范围出错导致地址重叠，会在后续fio里直接体现为数据错误）；任一fio环节异常判`CaseFail`。

**如果它 fail 了：**
- 先确认`nsze`的计算是否正确——现场用`nvme id-ns`分别查一下各个NS当前的`nsze`，手工验算一下"除最后一个NS外其它NS的nsze总和 + 期望扩容后最后一个NS的nsze"是否真的等于盘总容量对应的nsze，如果对不上，说明是脚本参数计算错误而不是固件问题
- 如果怀疑地址空间重叠（最容易表现为：本该独立的两个NS互相踩了对方的数据），现场逐个对未被扩容的NS也做一轮读校验，确认问题范围是只影响被扩容的NS还是波及了其它NS
- 这个脚本同样要求4T以上的盘（`need run on 4T`），且专门处理了7.68TB以上mapUnit变化的分支，小容量盘上跑很容易在容量计算阶段就出问题，需要先排除环境不匹配

---

### 4. `SYS_FNS_RandomFlexNSWithFio.py` — Flex NS基础：随机容量创建 + 高频增删（建议作为Flex NS的入门脚本）

**一句话：** 先打开NS Flex特性，随机创建10~`maxNsNum`个容量各不相同（且都是SGM粒度整数倍）的NS并写入随机fio负载，然后在fio跑的过程中反复随机删除一批NS、再随机创建一批新容量的NS顶上，循环500轮，最后对所有NS做一次全盘随机fio收尾校验、关闭Flex特性、恢复成单一NS。这是理解"Flex NS允许怎样的随机、细粒度NS操作"最直接的入口。

**关键步骤：**

```88:94:Samanea_Scripts/SysFlexNameSpace/SYS_FNS_RandomFlexNSWithFio.py
        self.ns_flex_flag(dev=self.nvmeDevice, flag=1)
        # 盘片初始化阶段
        tnvmCap = int.from_bytes(self.idfyCtrlInst.tnvmcap, byteorder='little')
        sectorSize = self.sectorSize
        nszeAlign = self.getGranularity()[0] // sectorSize
        nsze = ncap = tnvmCap // sectorSize
        flbas = 0 if self.sectorSize == 512 else 1
```

```104:108:Samanea_Scripts/SysFlexNameSpace/SYS_FNS_RandomFlexNSWithFio.py
        randNsNumber = random.randint(10, self.nsNumber)
        nsCap = self.createRandCapNs(nvmcap=tnvmCap, nsNumber=randNsNumber, devNum=self.nvmeDevice)
        for x in range(0, randNsNumber):
            nsid = self.NS.createNSUpdata(devNum=self.nvmeDevice, nsze=int(nsCap[x]//sectorSize), ncap=int(nsCap[x]//sectorSize), flbas=flbas, dps=0, nmic=0, retNsid=True, alignCnt=nszeAlign)
            self.NS.attachNS(devNum=self.nvmeDevice, nsid=nsid)
```

**关键设计点：** `nszeAlign = self.getGranularity()[0] // sectorSize`把字节单位的SGM粒度换算成扇区数，作为`createNSUpdata(..., alignCnt=nszeAlign)`的对齐基准——这保证了即使是Flex NS允许的"随机、细碎"容量，每个NS的`nsze`依然是SGM粒度的整数倍，不会因为容量数值不对齐而创建失败。`createRandCapNs`则负责把总容量切分成一堆随机但都合法对齐的容量值，这是Flex NS场景下"随机创建很多不同大小NS"的标准打法，后续读其它`SYS_FNS_`脚本时会反复见到同样的组合。

**调用的命令/API：** `TestCase.ns_flex_flag()`（VU `Mat`命令）；`TestCase.createRandCapNs()`；`SpecStruct.MultiNameSpace().createNSUpdata(alignCnt=...)`/`attachNS`/`delNS`；`FIO.FIO().runBgFIOByMultipleThreads`。

**Pass/Fail 判定：** 每一轮被选中跑fio的NS，其fio结果必须正确（`self.checkSatus`）；Step5全盘收尾随机fio同样必须全部正确；任一环节异常判`CaseFail`。

**如果它 fail 了：**
- 先确认失败发生在哪个阶段：如果是Step1创建阶段就报错，大概率是容量对齐或者`randNsNumber`超出了`maxNsNum`平台上限，现场核对`self.nsNumber`（即`maxNsNum`）和实际请求创建的数量
- 如果是"高频增删NS期间"的fio失败，参考[11篇](11_SysNamespace_学习指南.md)里讲过的"IO隔离性"排查思路——先确认失败的是"正在被增删"的NS还是"稳定跑IO"的NS，前者可能是预期内的（NS被删了IO自然会中断），后者才是真正的隔离性问题
- 由于测试循环高达500轮（按权重折算），如果是运行到中后段才开始失败，要留意是否有资源泄漏类问题（比如`namespaceMap`没有及时刷新导致用了过期的设备节点名），可以对比失败前后日志里`getNvmeNamespaceMap`打印的映射关系变化

---

### 5. `SYS_FNS_FragmentationPerformanceTest.py` — 碎片化程度对性能的量化影响

**一句话：** 打开NS Flex后，用"先创建`2N`个连续小NS覆盖全盘、再删除奇数编号的N个腾出N段不连续空闲区、最后用剩余全部空闲空间创建目标NS"这套手法，精确构造出RNG（不连续物理区间数）为1、2、4、8……128的单个NS，分别在每种碎片化程度下跑一遍标准化的fio负载（顺序读写、随机读写、混合读写、trim），对比不同RNG数量下IOPS/带宽/时延的变化，最终生成CSV对比报表。这是本目录里唯一一个"测性能而不是测功能对错"的脚本，也最能体现"碎片化"这个概念的实际影响。

**关键步骤：**

```164:178:Samanea_Scripts/SysFlexNameSpace/SYS_FNS_FragmentationPerformanceTest.py
        for i in range(1, slotCount + 1):
            thisSgm = sgmPerSlot + (remainderSgm if i == slotCount else 0)
            thisNsze = thisSgm * sgmGranBytes // sectorSize
            self.NS.createNSUpdata(
                devNum=self.nvmeDevice, nsze=int(thisNsze), ncap=int(thisNsze),
                flbas=flbas, dps=0, nmic=0, alignCnt=nszeAlign
            )
            self.NS.attachNS(devNum=self.nvmeDevice, nsid=i)
        time.sleep(3)
        self.NS.reset(sleepTime=30, refreshNs=False)

        oddNsids = list(range(1, slotCount + 1, 2))
        self.logger.info(f"Deleting {len(oddNsids)} odd-numbered NSes to create free gaps: {oddNsids}")
        for nsid in oddNsids:
            self.NS.delNS(devNum=self.nvmeDevice, nsid=nsid)
```

```206:218:Samanea_Scripts/SysFlexNameSpace/SYS_FNS_FragmentationPerformanceTest.py
    def getRngInfo(self, nsid):
        """
        Query RNG information for a given NS via the showNsRngInfo VU command.

        The target ns_id MUST be passed through cdw14 (cdw14=nsid); otherwise the
        firmware returns an all-zero buffer. Verified by runtime probing: only
        cdw14=nsid yields data (cdw11/cdw13 are irrelevant).
        Returns (rng_count, sgm_gran, sgm_num, rng_details_list).
        """
        rngInfo = SpecStruct.GetManufacture(dev=self.nvmeDevice, nsid=nsid, cdw14=nsid, test_case=self)
        rngCount = rngInfo.ns_rng_num
        sgmGran = rngInfo.ns_sgm_gran
        sgmNum = rngInfo.ns_sgm_num
        details = []
```

**关键设计点：** 这个脚本的精妙之处在于用纯粹的Create/Delete组合"人工构造"出确定数量的碎片，而不是靠随机操作撞运气凑出碎片化场景——`2N`个slot覆盖全盘、删掉一半（奇数编号），剩下的唯一自由空间就是这N个不连续的缺口，因此新建的目标NS**别无选择**只能被固件映射到恰好N个物理区间上。构造完成后立刻用`getRngInfo`（本质是VU命令`showNsRngInfo`）读回**实际**的RNG数量做二次确认（`actualRng != rngCount`时会打警告并以实测值为准），这是"预期怎么构造"和"实际验证结果"两条线互相印证的严谨写法，值得在写类似受控实验脚本时借鉴。

**调用的命令/API：** `TestCase.ns_flex_flag()`；`SpecStruct.MultiNameSpace().createNSUpdata/attachNS/delNS`；`SpecStruct.GetManufacture`（VU `showNsRngInfo`，`cdw14=nsid`）；`FIO.FIO().runFIO()`（`--output-format=json`，脚本自行解析`iops`/`bw`/`clat_ns`）。

**Pass/Fail 判定：** 这个脚本主要目的是采集数据而非严格的通过/失败判定，"失败"更多体现在：`buildFragmentedNS`因为空闲空间不够而报`CaseFail`（比如请求的RNG级别超过了`maxNsNum`或总SGM数能支持的上限）、`actualRng`和预期偏差过大、或者不同RNG级别之间NS容量偏差超过`capDeviationTolerance`（5%）导致性能对比失去意义。

**如果它 fail 了：**
- 如果是`buildFragmentedNS`阶段报"Cannot build RNG=N"，说明当前盘的`maxNsNum`或总容量不足以支撑这个碎片化级别（每级别需要`2N`个NS和`2N`个SGM），需要现场核实`self.maxNsNum`和`totalSgm`是否符合预期，或者调整`rngLevelList`只测低碎片化级别
- 如果`actualRng`持续和`expectedRng`不一致，现场用`getRngInfo`手工查一下固件到底是怎么合并/拆分这些空闲区间的——有可能固件在NS创建时做了"相邻空闲区自动合并"之类的优化，导致实际RNG数比构造时预期的更少，这本身不是bug而是需要更新构造逻辑的预期认知
- 性能数据异常（比如RNG越大性能反而更好，违反直觉）要先排除"NS容量偏差"这个干扰变量——检查日志里`capDeviationTolerance`相关的警告，确认各级别用于对比的NS容量是否真的接近一致
- 由于该脚本会反复全量删建NS（覆盖整盘），如果中途某一级别构造失败，要检查现场盘上NS的实际状态（`nvme list-ns`）是否处于半成品状态，避免影响后续手工调试

---

## 推荐精读顺序

| 阶段 | 类别 | 建议脚本 | 为什么这么排 |
| --- | --- | --- | --- |
| 1 | 扩容基础 | `SYS_ENS_EXT4ForBasicTest.py` | 先在文件系统这个熟悉的视角下理解"扩容"整体流程：写数据→扩容→文件系统跟着长大→数据校验 |
| 2 | 扩容核心验证 | `SYS_ENS_RandomExpansionNSWithIO.py` | 剥离文件系统这层，直接在裸设备上验证"扩容不丢已有数据"这条最核心的主线 |
| 3 | 扩容API与多NS | `SYS_ENS_RandomCreateAndExpansionNSWithIO.py` | 看清`ExpansionNS()`直接调用的参数含义，理解多NS共存时如何计算安全的扩容目标值 |
| 4 | Flex NS入门 | `SYS_FNS_RandomFlexNSWithFio.py` | 通过`ns_flex_flag`开关、`getGranularity`粒度查询、`createRandCapNs`随机容量分配，建立Flex NS的基本操作心智模型 |
| 5 | Flex NS进阶 | `SYS_FNS_FragmentationPerformanceTest.py` | 理解"碎片化"这个Flex NS特有概念的精确构造方法（Create 2N+删奇数）和量化验证手段（RNG count查询） |
| 6 | 扩容异常场景 | `SYS_ENS_RandomExpansionNSWithFSSystemPF.py` | 在前面基础上叠加断电，复习[SystemPF目录](06_SystemPF_学习指南.md)的`cont`断点续跑机制在扩容场景下的应用 |
| 7 | Flex NS异常场景 | `SYS_FNS_MaxFlexNSWithSystemPFRebootFioVerify.py` | 理解Flex NS + 平台最大NS数量 + 断电三者叠加的极限压力场景 |

---

## 小结：这个目录教会你什么

读完 `SysExpansionNamespace` 和 `SysFlexNameSpace` 之后，你应该已经能：
- 分清"扩容"（`ExpansionNS`原地改大`nsze`/`ncap`，数据保留）和"标准NS重建"（删除+更大容量重新创建，数据不保证保留）这两条完全不同的容量变更路径，以及`Capacity.setCapacity()`里`expansionSupport`开关是怎么在两条路径间调度的
- 理解"Flex NS"打开后盘的最小分配粒度从`map unit`细化到`SGM`，NS的物理空间可以由多个不连续的`RNG`拼接而成，这是标准NS管理里"一个NS对应一段连续物理空间"假设的一次重要延伸
- 掌握"扩容前写数据、扩容后先读原容量校验、再读新容量校验"这套贯穿`SysExpansionNamespace`目录的标准验证套路，知道为什么要把"扩容有没有破坏旧数据"和"新增空间本身是否可用"分开验证
- 学会`createRandCapNs`+`alignCnt`这套"按粒度随机切分容量"的标准手法，理解为什么Flex NS场景下创建NS必须做粒度对齐
- 认识"Create 2N个NS再删除奇数编号"这个构造精确碎片化程度（RNG count）的通用技巧，以及用`GetManufacture`（`showNsRngInfo`）实测验证构造是否符合预期的严谨思路
- 知道7.68TB容量门槛附近`mapUnit`会联动变化，扩容/容量相关脚本里大量出现的`mapunit_flag`分支就是为了处理这类边界情况
- 复习并巩固`cont`断点续跑机制（[06_SystemPF_学习指南.md](06_SystemPF_学习指南.md)）在扩容、Flex NS这两类新场景下的具体应用，理解容量元数据变更类操作在断电场景下"半成品状态"的排查思路
