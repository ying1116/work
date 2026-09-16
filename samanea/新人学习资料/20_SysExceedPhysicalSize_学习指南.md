# `Samanea_Scripts/SysExceedPhysicalSize/` 学习指南

## 这个目录测的是什么

`SysExceedPhysicalSize`（EPS = Exceed Physical Size）专测 ScaleFlux 压缩型 SSD 一个非常核心、也非常容易让新人绕晕的设计：**逻辑容量（Logical Capacity，即 NVMe 规范里的 NSZE）可以被设置得比物理容量（Physical Capacity/Provisioned Capacity）更大**。

这不是 bug，而是故意为之的产品能力——因为盘支持在线压缩（Compression，回顾 [01_术语表.md](01_术语表.md) 里的"在线压缩"概念），同样一份物理闪存空间，理论上能存下比自己"物理大小"更多的逻辑数据，所以厂商可以把逻辑容量标称得更大，本质上和传统存储里的**精简配置（Thin Provisioning）**是同一个思路：先把"可承诺的容量"放大，指望实际数据的压缩收益能补上这个差值。

但这个思路天然带着风险：**压缩率是数据相关的、不可预先保证的**。如果用户实际写入的是随机数据、已经压缩过的数据（比如视频、加密文件），压缩率可能远低于设计预期，物理空间就会先于逻辑空间被写满。如果没有保护机制，继续写下去要么控制器内部因为没地方存数据而出错，要么已经落盘的数据被破坏——这是绝对不能接受的。所以盘固件设计了一套**OOS（Out Of Space，物理空间超限）保护机制**：物理空间快用尽时，主动限制/拒绝写入，把盘"冻住"在一个安全但降级的状态，逼着用户通过删除数据、Trim 释放空间或者格式化来解除这个状态，而不是硬写到炸。

这个目录里的 18 个 Python 脚本 + 2 个 shell 长稳脚本（`nvme_oos_test.sh`、`spdk_oos_test.sh`）就是系统性验证这套 OOS 保护机制本身：**在裸盘、各种文件系统（ext4/xfs）、LVM、多分区等场景下，OOS 能否被正确触发；触发后的写保护行为是否符合预期；断电/PF/固件升级等异常叠加时状态是否稳定；以及通过 Trim/删除文件/`nvme format` 等手段能否把盘恢复到正常可写状态**。读完这个目录，你会对"压缩盘为什么需要额外的容量保护机制、这套机制具体怎么工作"有一个完整认识。

## 前置概念：OOS相关术语

| 术语 | 含义 |
| --- | --- |
| **OOS（Out Of Space）/ 物理容量超限** | 当盘的**物理**存储空间即将或已经被写满（无论是因为压缩率不够、还是单纯写入量太大），触发的一套保护状态。脚本里通过读取 Get Log Page（`SpecStruct.Showiospeed`）拿到的`io_speed_mode`字段判断是否已进入 OOS：`0`=Normal（正常）、`1`=64MB/s（限速）、`2`=16MB/s（更严格的限速）、`3`=**Write Reject**（写拒绝，最终态）。从代码里能看到近期的修改记录（如`SYS_EPS_OverWriteWithBlockdevice.py`的 History）明确写着"remove io speed 2 mode check"，说明限速档（1/2）这套老逻辑正在被逐步简化，**现在几乎所有脚本只关心`io_speed_mode == 3`这个 Write Reject 终态**，这是你读代码时应该抓的主线 |
| **Physical Capacity（物理容量）/ Logical Capacity（逻辑容量，NSZE）** | 物理容量通过`self.capacity(physicFlag=True)`获取，对应`sfx-status`里的"Provisioned Capacity"；逻辑容量即 Identify Namespace 里的`nsze`，通过`self.changeCap(devNum, nsze, ncap)`设置。本目录几乎每个脚本第一步都是把`nsze`改成物理容量的 1.2 倍到平台支持的最大容量之间的随机值（`self.randomChangeCapacity()`/手写的`capacity*1.2 ~ MaxCap`逻辑），人为造出"逻辑>物理"的测试前提。这部分容量变更的底层机制（删NS重建NS、`nsSizeAlign`对齐）已经在 [11_SysNamespace_学习指南.md](11_SysNamespace_学习指南.md) 的 NSZE/NCAP 术语里讲过，这里不重复 |
| **Write Reject（写拒绝）/ `exit-write-reject`** | 物理空间耗尽后盘进入的终态保护行为：**拒绝新的写入请求**（FIO 层面表现为报错、`sfx-status`里`IO Speed`字段显示"Write Reject"、Critical Warning 里出现"Exceed physical capacity limitation"这个告警位），但读操作在裸盘/ext4 上通常仍然正常（**xfs 文件系统例外**，多个脚本明确写了"the xfs filetype will get error in exceed physical situation"，触发 Write Reject 后 xfs 挂载点会直接不可访问）。要退出这个状态，官方工具提供了`exit-write-reject`子命令（[17_CustomerTool_学习指南.md](17_CustomerTool_学习指南.md) 提到的`sfx-tools`家族之一），框架里封装成`self.exitOOSCheck(devNum, mode=..., Warning=..., ioSpeed=...)`辅助方法，调用后会去核对退出结果是否符合预期 |
| **OOS1 vs OOS2 / "OOS Extended Capacity"配额阶梯** | 这是本目录最容易被忽略但很关键的一点：**`exit-write-reject`不能无限次使用**。从`SYS_EPS_RecoveryByFormatOnBlockdevice.py`可以读到完整规则：每成功退出一次 Write Reject，会获得 **16 GiB** 的"OOS Extended Capacity"配额（0→16→32→48→64 GiB），最多可以退出 **4 次**；配额用满（64 GiB）后再次触发 Write Reject，就无法再用工具退出了（脚本注释"it reach the OOS2 status"，`self.exitOOSCheck(devNum, mode=2, ...)`此时预期报错、状态仍保持 Write Reject）——这就是所谓的**OOS2（不可逆终态）**，此时唯一的恢复手段是`sudo nvme format`。这套阶梯只在 V7 NAND（`self.aliOnly=0`）上存在；X4 NAND（`self.aliOnly=1`，见下一条）压根不支持用工具退出，直接走 format |
| **`aliOnly`（X4 NAND vs V7 NAND 两种介质分支）** | 框架里`self.aliOnly`标志区分两类硬件：`aliOnly=1`表示当前是客户定制的 X4 NAND 卡（代码注释"curent nand is x4 nand"），这类卡**不支持用`exit-write-reject`工具退出 Write Reject**，脚本里大量`if not self.aliOnly: 用工具退出 / else: 直接 nvme format`的分支，读代码时一定要留意这个分支，否则会看不懂为什么同一段逻辑写了两遍 |
| **恢复手段：Trim / 删文件 / `nvme format`** | 除了`exit-write-reject`工具本身，本目录反复验证三种"腾物理空间"的恢复路径：①**删除文件**（`rm`）+ 等待（`Free Physical Space`回升，脚本常轮询`sfx-status`的这个字段确认空间真的释放了）；②**Trim/`blkdiscard`/`fstrim`**（显式通知盘释放不再使用的逻辑块对应的物理空间，裸盘场景常见`sudo blkdiscard <dev> -o <offset> -l <len>`，文件系统场景常见挂载时带`discard`选项或事后`fstrim`）；③**`nvme format --ses=0/1`**（格式化，最彻底，唯一能解除 OOS2 终态的手段）。`SYS_EPS_RecoveryByTrimOnBlockdevice.py`还验证了一个反直觉的边界情况：**如果盘已经通过 Trim 恢复到 Normal 状态，此时再调用一次`exit-write-reject`工具，预期反而是报错**（因为根本没有 Write Reject 状态可退出），这是脚本 History 里专门记录的"预期行为"，不是 Bug |
| **`sfx-status`/`sfx-cap-info` 与 OOS 的关联** | `self.CheckSfxStatus(Warning=..., ioSpeed=..., devNum=...)`是本目录判定 Pass/Fail 最核心的断言方法，底层就是解析`sfx-status`输出里的 Critical Warning（比对"Exceed physical capacity limitation"字符串）和 IO Speed 字段；部分脚本还会用`sfx-cap-info --dev=<dev> -f`在后台持续跑，实时监控`Free Physical Space`等容量字段的变化。这两个工具的字段口径、多路径一致性验证思路在 [17_CustomerTool_学习指南.md](17_CustomerTool_学习指南.md) 里有更细的讲解，本目录可以看作是这两个工具在"容量耗尽"这一具体场景下的实战应用 |
| **`compressPercentage`（FIO 压缩率参数）与 OOS 触发速度** | FIO 的`compressPercentage`参数控制写入的数据本身有多大比例是"可压缩的"。本目录里大量脚本显式把它设为**`0`**（数据完全不可压缩），这样逻辑写入量几乎等于物理消耗量，能最快、最确定地把物理空间写满触发 OOS；也有脚本（`FS_XFSForRemoveAndWrite.py`等）用`self.getOOSCompressRatio(devNum)`按当前"逻辑容量/物理容量"的比例动态算一个"既能触发 OOS、又不会瞬间打满"的折中压缩率，为的是让触发过程更贴近真实场景的渐进消耗，而不是一步到位 |
| **多线程后台监控模式（`io_speed_mode`轮询 + FIO 后台写）** | 本目录几乎所有触发 OOS 的写循环都是同一套模板：后台/循环跑 FIO 写入 → 每轮结束读一次`SpecStruct.Showiospeed(devInfo=...).io_speed_mode` → 命中`3`就停手进入恢复流程，命中不到就检查是不是"没空间但没进 Write Reject"（`self.checkSatus(fioFile=..., noDiskSpace=True)`，此时说明是文件系统层报的 ENOSPC，不是盘的 OOS，需要先清理文件系统层空间再继续写）。理清这套模板，本目录一半以上的脚本读起来会快很多 |

---

## 子分类

| 分类 | 特征 | 核心测试意图 | 代表脚本 |
| --- | --- | --- | --- |
| 1. 裸盘（block device）OOS触发/恢复 | `OverWriteWithBlockdevice`、`RecoveryByFormatOnBlockdevice`、`RecoveryByTrimOnBlockdevice` | 不经过文件系统，直接在`/dev/nvmeXn1`上写满物理空间，验证 OOS 触发条件、OOS1→OOS2 配额阶梯、以及 blkdiscard/format 两种恢复路径 | `SYS_EPS_RecoveryByFormatOnBlockdevice.py` |
| 2. 文件系统（ext4/xfs）基础OOS | `FS_EXT4ForMountWithOutDisCard`、`FS_XFSForMountWithDisCard`(`WithOutDisCard`)、`FS_EXT4ForRemoveAndWrite`、`FS_XFSForRemoveAndWrite`、`FS_XFSForWriteRejectAndRecovery`、`WriteTriggerOOSWithTrimRead`、`WriteTriggerOOS2WithSystemPF` | 验证挂载了 ext4/xfs 之后，在文件系统层面反复写满-恢复-再写满，尤其关注 xfs 触发 Write Reject 后挂载点不可访问这一文件系统特有行为 | `SYS_EPS_FS_XFSForWriteRejectAndRecovery.py` |
| 3. LVM / 多分区管理场景 | `FS_LVMForXFS`、`FS_LVMForEXT4`、`FS_EXT4ForMutiplePartitions`、`FS_XFSForMutiplePartitions` | 验证 LVM 逻辑卷管理、或者一块盘切分成多个分区场景下，OOS 触发（盘级资源）和分区/逻辑卷（逻辑层划分）之间的行为是否符合预期 | `SYS_EPS_FS_LVMForXFS.py` |
| 4. 断电/PF叠加 | `FS_RandWriteWithSystemReboot`、`FS_RandWriteWithSystemPF`、`WriteTriggerOOS2WithSystemPF` | 验证 Write Reject/OOS2 状态下遇到系统重启或断电（PF），重启后状态是否保持一致，尤其是"OOS2 状态下重新挂载应该失败"这类边界断言 | `SYS_EPS_FS_RandWriteWithSystemPF.py` |
| 5. GC/WAF交叉验证 | `CheckWAFWithGCTrigger` | 验证 GC（垃圾回收）先被写满触发、紧接着 OOS 也被触发时，二者不冲突，且 WAF（写放大）始终保持在合理范围内 | `SYS_EPS_CheckWAFWithGCTrigger.py` |
| 6. Shell 长稳压测 | `nvme_oos_test.sh`、`spdk_oos_test.sh` | 针对特定客户（Ucloud）场景的长稳复现脚本，用原生`fio`命令（而非 Samanea 框架封装）单线程跑数天，观察限速档位是否按预期依次进入 | `nvme_oos_test.sh` |

---

## 5 个代表脚本精读

### 1. `SYS_EPS_OverWriteWithBlockdevice.py` — 裸盘触发 OOS 的最基础范式（建议第一个读）

**一句话：** 在裸盘（不建文件系统）上，从 10% offset 开始按 10% 步长循环后台写入，每轮结束检查一次`io_speed_mode`，命中`3`（Write Reject）后校验 Critical Warning，再用`blkdiscard`释放一段逻辑空间把盘恢复到 Normal，最后覆写数据、恢复原始容量、跑一次收尾 FIO 确认盘完全正常——是理解本目录"写满→判定→恢复"这套最基础流程的最佳入口。

**关键步骤：**

```140:154:Samanea_Scripts/SysExceedPhysicalSize/SYS_EPS_OverWriteWithBlockdevice.py
            self.logger.info("Step%s: seqwrite full disk in background to trigger exceed physical space" % self.insideTestStep)
            offsetList=[]
            offSet = 10
            while True:
                fioOut = "{}/{}-write".format(self.fioOutDir, self.caseName)
                driveInfo = self.drivePattern.match(self.dev).group()
                currentExceedInfo = SpecStruct.Showiospeed(devInfo=driveInfo)
                self.logger.info("currentExceedInfo %s" % currentExceedInfo.io_speed_mode)
                if currentExceedInfo.io_speed_mode == 3:
                    self.logger.info(f"[{self.dev}]\tOut Of Space triggered!")   
                    self.logger.info("check the value of Critical Warning")
                    self.checkSfxStaus(Warning="Exceed physical capacity limitation", ioSpeed="Write Reject", devNum=self.devNum)
                    self.checkSatus(fioFile=[self.bgFioOutput], noDiskSpace=True, oosFlag=True)
                    offsetList.pop()
                    break
```

随后用`blkdiscard`释放空间恢复正常状态：

```184:191:Samanea_Scripts/SysExceedPhysicalSize/SYS_EPS_OverWriteWithBlockdevice.py
            self.logger.info("Step%s: blkdiscard 100G to exit write reject mode and overwrite files" % self.insideTestStep)
            logicalCap = self.capacity(devNum=devNum, physicFlag=False)  # GB
            logicalCap10 = int(logicalCap * 0.1)
            cmd = "sudo blkdiscard %s -o %dG -l 100G" % (devList[self.devNum], logicalCap10)
            self.systemCmd.sendSystemCmd(cmd)
            time.sleep(120)
            self.checkSfxStaus(Warning="0", ioSpeed="Normal", devNum=devNum)
```

**调用的命令/API：** `SpecStruct.Showiospeed(devInfo=...)`轮询`io_speed_mode`；`self.CheckSfxStatus(Warning=, ioSpeed=)`（底层解析`sfx-status`）；`self.checkSatus(fioFile=, noDiskSpace=True, oosFlag=True)`确认 FIO 是因为"物理空间耗尽/写拒绝"而失败，不是别的原因；`sudo blkdiscard`释放逻辑空间。

**Pass/Fail 判定：** 一直写不到 Write Reject（比如物理空间异常大，怎么写都不触发）会导致循环空转直至上层超时；触发后 Critical Warning/IO Speed 字段不是预期值；`blkdiscard`+等待 120 秒后状态没有回到 Normal，均判失败。

**如果它 fail 了：**
- 先确认容量是否真的按预期改成了"逻辑>物理"（现场`sfx-status <dev>`看 Provisioned Capacity，`nvme id-ns <dev>`看 nsze/ncap），如果容量没改对，可能怎么写都写不到物理上限
- 如果卡在触发后的 Critical Warning 校验，现场手动执行`sfx-status <dev>`，逐字核对`Critical Warning`字段的实际文案是否还是"Exceed physical capacity limitation"（固件版本升级后措辞可能会变，这类问题优先确认是不是纯文本不匹配）
- 如果`blkdiscard`之后状态迟迟不恢复 Normal，现场执行`sudo sfx-status <dev> | grep 'Free Physical Space'`持续观察这个值是否真的在增长，如果长时间不动，问题更可能在盘固件的空间回收逻辑，而不是脚本本身

---

### 2. `SYS_EPS_RecoveryByFormatOnBlockdevice.py` — OOS1→OOS2 配额阶梯（本目录最核心的概念脚本）

**一句话：** 完整走一遍"写满→Write Reject→用工具退出（+16 GiB 配额）"的循环整整 4 次，验证配额从 0 GiB 一路涨到 64 GiB；配额用满后第 5 次触发 Write Reject 就再也无法用工具退出（**OOS2**），此时即使发一次系统 PF 命令，状态也应该原地不变，最终只能靠`nvme format`彻底恢复——是唯一把"OOS1 能退出、OOS2 不能退出"这条核心规则讲全的脚本。

**关键步骤（V7 NAND，第一次 OOS1→退出，配额 0→16 GiB）：**

```197:213:Samanea_Scripts/SysExceedPhysicalSize/SYS_EPS_RecoveryByFormatOnBlockdevice.py
                    self.logger.info("Current is V7 NAND, OOS1 to OOS2")
                    self.logger.info("Normal to OOS1, check io speed is Write Reject,check OOS Extended Capacity is 0 GiB, use sfx tool to exit write reject mode,check OOS Extended Capacity is 16 GiB")
                    driveInfo = self.drivePattern.match(devList[devNum]).group()
                    try:
                        self.fioexe.runFIO(mode="randwrite", numjobs=1, blockSize="128k", iodepth=32, size="100%", direct=1, norandommap=1,randrepeat=0,log_avg_msec=1000, group_reporting=True, compressPercentage=compress,
                                        background=False)
                    except Exception as e:
                        currentExceedInfo = SpecStruct.Showiospeed(devInfo=driveInfo)
                        if currentExceedInfo.io_speed_mode == 3:
                            self.CheckSfxStatus(Warning="Exceed physical capacity limitation", ioSpeed="Write Reject", devNum=devNum, OOSExtendedCapacity="0 GiB")
                        else:
                            raise SamaneaError.CaseFail(f"Current io speed is wrong in {driveInfo}, please Check!")
                        self.checkFIOProcess(jobKeyWord=devList[devNum], timeout=self.fioRunTime, driveInfo=driveInfo, exceedFlag=True)

                    self.logger.info("Use sfx tool to exit write reject mode, check io speed is Normal, check OOS Extended Capacity is 16 GiB")
                    self.exitOOSCheck(devNum,timeout=20,mode=1, Warning="Exceed physical capacity limitation", ioSpeed="Normal")
                    self.CheckSfxStatus(Warning="Exceed physical capacity limitation", ioSpeed="Normal", devNum=devNum, OOSExtendedCapacity="16 GiB")
```

这样重复到配额 64 GiB 后，第 5 次触发就再也退不出来，紧接着验证 PF 命令期间状态也保持不变：

```273:284:Samanea_Scripts/SysExceedPhysicalSize/SYS_EPS_RecoveryByFormatOnBlockdevice.py
                    self.exitOOSCheck(devNum,timeout=20,mode=2, Warning="Exceed physical capacity limitation", ioSpeed="Write Reject")
                    self.CheckSfxStatus(Warning="Exceed physical capacity limitation", ioSpeed="Write Reject", devNum=devNum, OOSExtendedCapacity="64 GiB")
                    self.logger.info("it reach the OOS2 status")
                self.stepEnd()


                # Step6: send PF command after OOS2 write reject, check the status still in OOS2 write reject mode
                self.stepStart()
                self.logger.info("Send PF command and wait 60s")
                self.pcExe.sendPFCmd(devNum=devNum)
                time.sleep(60) 
                self.CheckSfxStatus(Warning="Exceed physical capacity limitation", ioSpeed="Write Reject", devNum=devNum)
```

**调用的命令/API：** `self.exitOOSCheck(devNum, mode=, Warning=, ioSpeed=, OOSExtendedCapacity=)`（封装了`exit-write-reject`工具调用+结果校验，`mode=1`表示预期成功退出、`mode=2`表示预期退出失败仍保持 Write Reject）；`self.pcExe.sendPFCmd()`发送断电命令；`sudo nvme format --ses=0/1`最终恢复。

**Pass/Fail 判定：** 任意一级配额（0/16/32/48/64 GiB）校验值不对；本应能退出（OOS1，配额<64 GiB）却退出失败，或本应退出失败（OOS2，配额=64 GiB）却意外退出成功，均判失败；PF 命令后状态发生了变化（不再是 Write Reject）判失败。

**如果它 fail 了：**
- 先定位是卡在第几次循环（对照配额值 0/16/32/48/64 GiB 中的哪一级），配额计算逻辑和"是否已到 OOS2"的判断逻辑是两个独立环节，混在一起排查容易找错方向
- 如果是"该成功退出却失败"，现场手动执行一次`exit-write-reject`对应的 sfx 工具命令，看返回的具体错误信息，同时用`sfx-status <dev>`确认当前 OOS Extended Capacity 是不是脚本预期的那个值——配额记录错了也会导致退出被拒绝
- 如果是"该失败（OOS2）却退出成功了"，这是高优先级问题：意味着"配额用满后不可逆"这条核心承诺被打破了，需要立刻确认固件版本和配额计数逻辑
- PF 后状态漂移的问题，现场重点看断电前后`sfx-status`里 Critical Warning/IO Speed 两个字段有没有被意外重置，这类问题往往和断电恢复流程里状态持久化的实现有关

---

### 3. `SYS_EPS_RecoveryByTrimOnBlockdevice.py` — Trim 恢复 + "正常状态下退出会报错"边界

**一句话：** 用`randwrite`写满触发 Write Reject 后先验证读正常，再用`blkdiscard`腾出 100G 空间、继续写触发第二次 Write Reject，这次改用`fio trim`（而不是`blkdiscard`命令行）释放大块空间恢复 Normal，最后专门验证一个容易被忽视的边界：**已经是 Normal 状态时再调用一次`exit-write-reject`工具，预期是报错**，而不是"什么都不做地成功"。

**关键步骤：**

```192:205:Samanea_Scripts/SysExceedPhysicalSize/SYS_EPS_RecoveryByTrimOnBlockdevice.py
                # Step5: fio trim to recovery out of space
                self.logger.info("Step%s: fio trim to recovery out of space" % self.insideTestStep)
                self.fioexe.runFIO(mode="trim", numjobs=1, blockSize="1024k", iodepth=32, fillSize="500G")
                if self.aliOnly:
                    time.sleep(2)
                
                # Step6: check Critical Warning is normal 
                self.logger.info("Step%s: check Critical Warning is normal" % self.insideTestStep)
                self.checkSfxStaus(devNum=devNum)

                # Step7: use sfx tool to recovery from normal state 
                self.logger.info("Step%s: use sfx tool to recovery from normal state " % self.insideTestStep)
              
                self.exitOOSCheck(devNum,timeout=20,mode=0, Warning="0", ioSpeed="Normal")
```

**调用的命令/API：** `self.fioexe.runFIO(mode="trim", ...)`（FIO 的 Trim/DSM 模式，直接对底层 LBA 发 Deallocate）；`self.exitOOSCheck(devNum, mode=0, Warning="0", ioSpeed="Normal")`——注意这里`mode=0`对应的正是"设备当前不在 Write Reject、预期调用会报错，但状态应保持 Normal 不变"这一分支，脚本 History 里专门写了"use sfx tool to recovery from normal state will cause error, this is expected"来说明这不是 Bug。

**Pass/Fail 判定：** `fio trim`后 Critical Warning/IO Speed 未恢复 Normal 判失败；Step7 在 Normal 状态下调用退出工具却没有报预期的错误（即被误判为"允许在非 Write Reject 状态下也能成功执行退出"）判失败。

**如果它 fail 了：**
- 如果 Trim 后一直不能恢复 Normal，现场执行`sudo blkdiscard <dev> --dry-run`或直接对比`fio trim`和`blkdiscard`两种方式的效果差异，确认问题是不是"某些区域 Trim 没有真正生效"
- 如果 Step7 的边界校验失败（工具在 Normal 状态下也执行"成功"了），需要重点确认这是工具本身没做状态检查、还是脚本对返回值的解读有误——现场直接手动在 Normal 状态下跑一次同样的命令，看真实返回内容
- 这类"本该报错却没报错"的问题优先级通常不高（不影响数据安全），但值得记录清楚复现步骤反馈给开发，避免掩盖真正的状态机漏洞

---

### 4. `SYS_EPS_FS_XFSForWriteRejectAndRecovery.py` — 文件系统层高压力写入触发（真实缺陷 QUI-1485 的回归测试）

**一句话：** 这是专门为修复 QUI-1485（xfs 文件系统下用高压力 FIO 写入触发 Write Reject 有几率导致系统异常）而写的回归脚本：多设备并发、用 128k~2M 随机块大小、QD128 的高压力写入把 xfs 文件系统写到物理空间耗尽，验证**触发 Write Reject 过程中系统不会 crash**，退出后能正常重新挂载、读回数据、删除文件释放空间。

**关键步骤（多线程后台写入中捕获 Write Reject，而不是让异常冒泡）：**

```213:229:Samanea_Scripts/SysExceedPhysicalSize/SYS_EPS_FS_XFSForWriteRejectAndRecovery.py
            except Exception as e:
                # Check if device entered write reject during FIO execution
                currentExceedInfo = SpecStruct.Showiospeed(devInfo=driveInfo)
                if currentExceedInfo.io_speed_mode == 3:
                    self.logger.info(f"Device {devNum}: FIO failed but device is in write reject state, this is expected")
                    self.CheckSfxStatus(Warning="Exceed physical capacity limitation", ioSpeed="Write Reject", devNum=devNum)
                    # Still add the file to list for cleanup later (even if partially written)
                    self.deviceStates[devNum]["fioTmpRecords"][mountPoint]["writeFileList"].append({
                        "filename": os.path.basename(fioFilename),
                        "bs": bs,
                        "qd": qd,
                        "size": f"{batchSize}G"
                    })
                    break
                else:
                    # If not in write reject, re-raise the exception
                    raise SamaneaError.CaseFail(f"Device {devNum}: FIO failed but device is not in write reject state: {str(e)}")
```

退出并恢复（同样区分 V7/X4 两种介质）：

```315:325:Samanea_Scripts/SysExceedPhysicalSize/SYS_EPS_FS_XFSForWriteRejectAndRecovery.py
                if not self.aliOnly:
                    self.logger.info("Current nand is V7 NAND, exit write reject mode with sfx tool")
                    self.exitOOSCheck(devNum, timeout=20, mode=1, Warning="Exceed physical capacity limitation", ioSpeed="Normal")
                    self.CheckSfxStatus(Warning="Exceed physical capacity limitation", ioSpeed="Normal", devNum=devNum, OOSExtendedCapacity="16 GiB")
                else:
                    self.logger.info("Current nand is X4 NAND, format disk to normal state")  
                    self.systemCmd.sendSystemCmd(f"sudo nvme format --ses=1 {self.devList[devNum]}")
                    time.sleep(60)
                    self.CheckSfxStatus(Warning="0", ioSpeed="Normal", devNum=devNum)
```

**调用的命令/API：** `TestBase.SamaneaThread`多设备并发写线程；`self.fioExe.runFIO(mode="write", ...)`（高 QD 大块写）；`SpecStruct.Showiospeed`；`self.exitOOSCheck`/`nvme format`两条恢复路径。

**Pass/Fail 判定：** FIO 失败但设备并未进入 Write Reject（说明是别的原因失败，不能被当作"预期的 OOS"放过）判失败；退出 Write Reject 后设备状态不是 Normal，或者 xfs 无法正常重新挂载/读取此前写入的数据，判失败。

**如果它 fail 了：**
- 这是回归测试脚本，如果失败首先要高度警惕是不是 QUI-1485 那个老问题复现——记录清楚当时的并发设备数、块大小、QD，看是否命中某个特定组合
- 检查系统本身在触发瞬间有没有出现 dmesg 报错/挂死（这类问题的原始现象就是"系统异常"而不只是脚本断言失败），现场执行`dmesg -T | tail -100`是第一步
- 如果卡在恢复阶段（`exit-write-reject`失败或 xfs 挂载失败），可以结合前两个脚本讲过的 OOS1/OOS2 配额规则，先确认是不是配额已经用满进入了 OOS2（此时用工具退出本就应该失败，需要走 format）
- xfs 相比 ext4 在 Write Reject 期间的挂载点行为差异较大（脚本里多处标注"xfs the mount point can't access"），排查前先确认当前测的是 xfs 还是 ext4，避免套错预期行为

---

### 5. `SYS_EPS_CheckWAFWithGCTrigger.py` — GC 与 OOS 叠加，附加 WAF 长稳校验

**一句话：** 先用大块顺序写+小块随机写把盘写到触发 GC（垃圾回收，回顾 [01_术语表.md](01_术语表.md) 里的 GC/OP 概念），确认 GC 确实在跑；然后继续写直到同时触发 OOS，验证两个"盘内部都要抢占资源做的后台工作"叠加时不冲突；最后在长达 8 小时的窗口内每 30 分钟计算一次 WAF（Write Amplification Factor，写放大），要求始终 ≤ 8，顺带检查设备日志没有被刷屏。

**关键步骤（继续写入直到 GC 之后同时命中 OOS）：**

```187:208:Samanea_Scripts/SysExceedPhysicalSize/SYS_EPS_CheckWAFWithGCTrigger.py
        # Step4: Run fio to trigger oos
        self.stepStart()
        self.kwargsListPre = [{"filename": filename, "mode": "write", "numjobs": 1, "blockSize": "128k",
                               "iodepth": 128, "fillSize": "100%", "compressPercentage": 0, "runTime": self.fioRunTime,
                               "testName": f"randwrite_full_disk_{index}_4K_128qd"}
                              for index, filename in enumerate(self.devList)]
        self.fioexe.runBgFIOByMultipleThreads(kwargsList=self.kwargsListPre, initFlag=True)
        self.logger.info("Sleep 600s to wait trigger OOS")
        time.sleep(600)
        while True:
            if all(self.oosStatus.values()):
                self.logger.info("All disks trigger oos")
                break
            for blkDev in list(self.oosStatus.keys()):
                if self.oosStatus[blkDev] == 0:
                    currentExceedInfo = SpecStruct.Showiospeed(devInfo=blkDev)
                    self.logger.info("currentExceedInfo %s for %s" % (currentExceedInfo.io_speed_mode,blkDev))
                    if currentExceedInfo.io_speed_mode == 2 or currentExceedInfo.io_speed_mode == 3:
                        self.logger.info(f"[{blkDev}]\tOut Of Space triggered!")
                        self.oosStatus[blkDev] =1
            time.sleep(60)
        self.stepEnd()
```

WAF 长稳校验循环：

```210:231:Samanea_Scripts/SysExceedPhysicalSize/SYS_EPS_CheckWAFWithGCTrigger.py
        # Step5: Calculate the WAF every 30 minutes and the WAF should <=8 is normal
        self.stepStart()
        wafStartTime = time.time()
        self.initBytesWrittenList = [self.getDevNandHostBytesWritten(devNum=devNum) for devNum in range(self.devCnt)]
        testLoop =0
        while True:
            testLoop = testLoop +1
            self.logger.info(f"Start test the loop{testLoop}")
            self.setDevsFWLogLabel(keyWord="check_log_loop%s" % testLoop)
            wafEndTime = time.time()
            if wafEndTime - wafStartTime >8*3600:
                if not os.system('ps -ef | grep -w fio | grep -v grep  2>&1 >/dev/null'):
                    self.systemCmd.sendSystemCmd("pkill fio", showLog=True)
                break
            self.logger.info("Sleep 1800s")
            time.sleep(1800)
            ret = os.system('ps -ef | grep -w fio | grep -v grep  2>&1 >/dev/null')
            if not ret:
                self.lastBytesWrittenList = [self.getDevNandHostBytesWritten(devNum=devNum) for devNum in range(self.devCnt)]
                ret =self.checkDevsWAFValue()
                if ret == False:
                    raise SamaneaError.CaseFail("Check WAF fail, WAF>8!")
```

**调用的命令/API：** `SpecStruct.GetGCInfo(devInfo=)`获取 GC 触发状态（`trigState`）；`SpecStruct.Showiospeed`；`self.getDevNandHostBytesWritten()`读取 SMART 扩展日志里的`nand_bytes_written`/`host_bytes_written`计算 WAF；`self.getInfoFromTelemetryLog()`检查设备内部日志。

**Pass/Fail 判定：** GC 长时间不触发（判 case 挂起，需要人工确认是否是环境写入压力不够）；WAF 计算值超过 8 判失败；设备日志条目数和实际循环次数不一致（说明日志被异常刷屏或者丢失）判失败。

**如果它 fail 了：**
- 如果是 WAF 超标，先看失败时 GC 和 OOS 是否都已经真正触发（分别查`self.gcStatus`/`self.oosStatus`两个字典的记录，或者现场重新查一次 GC 触发状态和`io_speed_mode`），确认问题窗口是否确实是"两者叠加"的阶段，而不是单纯写入压力过大导致的正常高 WAF
- 记录清楚 WAF 超标出现在哪一个 30 分钟窗口（第几个`testLoop`），结合当时的`nand_bytes_written`/`host_bytes_written`增量数据，判断是持续走高还是某个窗口突然飙升——持续走高更像是 GC 效率问题，突然飙升更像是某次操作触发了额外的搬移
- 日志刷屏问题（Step7 校验）现场直接执行设备的日志导出命令人工检查内容，确认是不是同一条日志被异常重复打印

---

## 推荐精读顺序

| 阶段 | 类别 | 建议脚本 | 为什么这么排 |
| --- | --- | --- | --- |
| 1 | 裸盘基础触发/恢复 | `SYS_EPS_OverWriteWithBlockdevice.py` | 先脱离文件系统这一层干扰，吃透"后台写→轮询`io_speed_mode`→命中 3 判 Write Reject→blkdiscard 恢复"这套最基础的模板，这是本目录一半以上脚本的骨架 |
| 2 | OOS1/OOS2 核心规则 | `SYS_EPS_RecoveryByFormatOnBlockdevice.py` | 把"配额阶梯 0→16→32→48→64 GiB"和"OOS2 不可逆、只能 format"这条本目录最核心的规则一次性吃透，后面看到`exitOOSCheck`的`mode`参数就知道每个数字对应什么预期 |
| 3 | 恢复路径边界情况 | `SYS_EPS_RecoveryByTrimOnBlockdevice.py` | 补充 Trim 这条恢复路径，并理解"Normal 状态下调用退出工具应该报错"这个容易被误判为 Bug 的边界行为 |
| 4 | 文件系统层+高压力回归 | `SYS_EPS_FS_XFSForWriteRejectAndRecovery.py` | 进入文件系统场景，结合真实缺陷 QUI-1485 理解"高压力写入触发 OOS 不能引发系统异常"这一更高优先级的稳定性诉求，同时学习多设备并发写线程的写法 |
| 5 | 其它文件系统/LVM/多分区场景 | `SYS_EPS_FS_EXT4ForRemoveAndWrite.py`、`SYS_EPS_FS_LVMForXFS.py`、`SYS_EPS_FS_EXT4ForMutiplePartitions.py` | 在已经理解核心机制的基础上，横向扫一遍 ext4 反复写满恢复、LVM 逻辑卷管理、多分区场景，这几个脚本结构高度相似，可以快速对比着读 |
| 6 | 断电/PF叠加 | `SYS_EPS_WriteTriggerOOS2WithSystemPF.py`、`SYS_EPS_FS_RandWriteWithSystemPF.py` | 结合 [SystemPF学习指南](06_SystemPF_学习指南.md) 里的`cont`断点续跑机制，理解"OOS2 状态下断电重启，重新挂载应该失败"这类叠加场景断言 |
| 7 | GC/WAF交叉，收尾 | `SYS_EPS_CheckWAFWithGCTrigger.py` | 收尾，理解 GC 和 OOS 两种"盘内部后台工作"叠加时互不冲突，并学习 WAF 长稳校验的计算方式 |

---

## 小结：这个目录教会你什么

读完 `SysExceedPhysicalSize` 之后，你应该已经能：
- 理解压缩型 SSD"逻辑容量可以大于物理容量"这一设计思路的本质（类似精简配置 Thin Provisioning），以及为什么必须配一套 OOS 保护机制兜底——压缩率是数据相关、不可预先保证的
- 掌握`SpecStruct.Showiospeed().io_speed_mode`这个判定 OOS 状态的核心字段，知道现在的脚本基本只关心`0`（Normal）和`3`（Write Reject）两个值，限速档（1/2）正在被逐步简化掉
- 记住 OOS1→OOS2 的配额阶梯规则（每次成功退出 +16 GiB，最多 4 次共 64 GiB）以及 OOS2 之后唯一的恢复手段是`nvme format`，这是本目录最容易考到、也最容易被新人误解的一条规则
- 理解 Trim/删文件/`nvme format`三种恢复手段的适用范围和边界情况（比如"已经 Normal 时调用退出工具反而应该报错"这类反直觉但明确写在脚本 History 里的预期行为）
- 认识到 xfs 和 ext4 在 Write Reject 期间的行为差异（xfs 挂载点直接不可访问），排查文件系统相关失败前先确认当前测的是哪种文件系统
- 理解`aliOnly`（X4 NAND）和 V7 NAND 两类硬件在 OOS 恢复能力上的差异——X4 NAND 不支持用工具退出 Write Reject，只能走 format，这是贯穿本目录大量`if not self.aliOnly / else`分支的原因
- 结合已学的 [SysNamespace](11_SysNamespace_学习指南.md)（NSZE/NCAP 容量变更机制）、[SystemPF](06_SystemPF_学习指南.md)（断点续跑）、[CustomerTool](17_CustomerTool_学习指南.md)（`sfx-status`/`sfx-cap-info`字段口径），理解本目录是如何把这些已学知识组合起来验证"压缩盘容量超限保护"这一个具体但很关键的产品特性
