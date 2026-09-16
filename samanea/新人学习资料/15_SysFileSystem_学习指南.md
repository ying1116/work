# `Samanea_Scripts/SysFileSystem/` 学习指南

## 这个目录测的是什么

`SysFileSystem` 是**文件系统与上层软件栈综合测试目录**，49个脚本，是目前为止规模最大的`Sys`目录之一。前面学过的目录大多聚焦在"某个具体NVMe特性"（PI/TCG/KPIO/Sanitize等）本身是否正确，而`SysFileSystem`站得更高——它假设底层SSD特性都是正常的，重点验证**SSD在真实使用场景下、叠加各种主机侧软件（RAID/LVM/分布式文件系统/xfstests标准测试套件）时，数据完整性和稳定性是否可靠**。这类脚本更贴近终端客户的实际部署场景：客户很少直接对裸盘做IO，通常都是"分区 + RAID/LVM + 文件系统 + 应用"这样一整套软件栈。

命名前缀统一是`SYS_FS_`，多以`md5`/`crc32`等校验和贯穿写入-读取全流程，这是本目录判定数据是否损坏最核心的手段。

## 前置概念：Linux存储软件栈术语

| 术语 | 含义 |
| --- | --- |
| **mdadm软件RAID（RAID0/1/4/5/6/10）** | Linux下用多块物理盘（或分区）组建RAID的标准工具。**RAID0**（条带，无冗余，追求性能）、**RAID1**（镜像，2份完全相同数据）、**RAID5**（条带+1份分布式校验，允许坏1块盘）、**RAID6**（条带+2份分布式校验，允许坏2块盘）、**RAID10**（先镜像再条带，兼顾性能和冗余）。本目录里`mdadmCreateRaid`是创建RAID的统一封装，参数`level`对应RAID级别，`device`是参与组建的盘/分区列表。注意`devices_handle_discard_safely=Y`这个mdadm/raid456内核模块参数——它明确告知内核"这些盘支持安全地转发discard(trim)命令穿透RAID层"，这是SSD+RAID场景特有的配置项，机械盘不需要 |
| **LVM（Logical Volume Manager，逻辑卷管理）** | 在物理分区之上再抽象一层"逻辑卷"，可以跨多块盘/在线扩容而不用重新分区。`LVMForEXT4`/`LVMForXFS`验证的是"LVM这层抽象加进来后，底层SSD的读写和数据完整性依然正常" |
| **分布式文件系统（ChubaoFS/CubeFS）** | 大规模分布式存储系统，通常把多块本地SSD组织成一个跨机器的存储池，供上层数据库/应用使用（[SysDatabase指南](05_SysDatabase_学习指南.md)里的`SYSDB_MYSQL_CubeFS.py`用的是同一套思路）。`ChubaoBaseXFSWithVerify`系列脚本测的是"以Chubao/CubeFS的典型配置模式使用本地xfs文件系统"这种场景下的稳定性，属于面向大客户实际部署方式的针对性验证 |
| **xfstests（业界标准文件系统测试套件）** | Linux内核社区维护的、覆盖极其全面的通用文件系统一致性测试套件（覆盖ext4/xfs/btrfs等各种文件系统实现细节、边界情况、崩溃恢复等），是文件系统开发者公认的"黄金标准"回归测试集。`SYS_FS_XFSWithXfstest.py`/`EXT4WithXfstest.py`直接把这套业界工具跑在SFX盘上，目的是"借助社区已经写好的海量文件系统正确性用例，间接验证我们的盘在标准文件系统workload下没有隐藏问题"，这比自己写测试用例覆盖面更广。代码里`_extendModule.installXfstest()`负责安装这套工具 |
| **NFS（Network File System）** | 网络文件系统协议，`NFSWriteReadWithRandPara`验证的是"SSD通过NFS共享给其它主机访问"这种网络存储场景下的数据完整性 |
| **discard / fstrim（Trim相关，回顾）** | 已经在[SysDatabase指南](05_SysDatabase_学习指南.md)讲过：`discard`挂载选项是删除文件时实时通知SSD哪些空间已释放；`fstrim`是手动批量执行同样的通知。本目录里`XFSWholeDiskWithVerifyAndDiscard`/`EXT4ForFstrimMixVerify`/`RandWriteAndTrim`/`TrimCompatibilityOnDifferentFS`覆盖了不同文件系统下Trim机制和正常读写数据完整性叠加的场景 |
| **No Disk Space（磁盘写满边界场景）** | `EXT4TrggerNoDiskSpace`/`xfsTrggerNoDiskSpace`故意持续写入直到触发文件系统"磁盘已满"错误（`ENOSPC`），验证：①这个错误能被正确、及时地报告（而不是卡死或者错误地报告成功）；②清理部分文件释放空间后，文件系统能立刻恢复正常读写，不会遗留"假性写满"的状态 |
| **fdtree（小文件海量创建测试工具）** | 一个专门用来创建大量小文件/深层目录树的第三方压测脚本（`fdtree.bash`），用于验证文件系统在**海量小文件元数据操作**（而不是大文件顺序IO）这种workload下的稳定性，这和FIO擅长的"大块顺序/随机IO"场景是互补的 |
| **PCIe Rescan / 反复挂卸载（稳定性压测）** | `RepeatRescanPCIE`/`RepeatRemoveRescanPCIE`/`RepeatUmountMount`/`loopsMKFSrandom`这类脚本核心思路都是"反复执行同一个操作N次（几百次），确认没有累积性问题（内存泄漏、句柄未释放、偶发失败率）"，这是一类专门的**长稳性/重复性压测**，和其它目录里"一次性验证功能对不对"的思路不同，关注点是"重复次数够多后是否会开始出问题" |

---

## 子分类

| 分类 | 特征 | 核心测试意图 | 代表脚本 |
| --- | --- | --- | --- |
| 1. 软件RAID | `RAID0`/`RAID1`/`RAID4`/`RAID5`/`RAID6`/`RAID10` | 验证mdadm软件RAID各级别下，SSD数据完整性和discard穿透正常 | `SYS_FS_RAID5.py` |
| 2. LVM/分布式存储 | `LVMForEXT4`/`LVMForXFS`、`ChubaoBaseXFSWithVerify`/`ChubaoBaseXFSWithMixMode` | 验证在LVM逻辑卷、分布式存储典型配置下使用SSD的稳定性 | `SYS_FS_ChubaoBaseXFSWithVerify.py` |
| 3. 业界标准测试套件 | `XFSWithXfstest`、`EXT4WithXfstest` | 借助Linux内核社区xfstests黄金标准测试集做通用一致性验证 | `SYS_FS_XFSWithXfstest.py` |
| 4. 边界/极限场景 | `EXT4TrggerNoDiskSpace`/`xfsTrggerNoDiskSpace`、`WholeDiskWithFilesizeAndBigNrfiles`、`Thousands4kFilesVerify`、`fdtreeOnSmallPartitions`、`xfsWithSmallSizeAndStress`/`ext4WithSmallSizeAndStress` | 验证磁盘写满、超大文件数、超小分区、海量小文件等边界条件下行为正确 | `SYS_FS_EXT4TrggerNoDiskSpace.py` |
| 5. 重复操作长稳压测 | `RepeatUmountMount`、`RepeatRescanPCIE`、`RepeatRemoveRescanPCIE`、`loopsMKFSrandom`、`NvmeFormatWithFilesystemAndPartitions` | 反复执行挂卸载/PCIe重扫描/格式化几百次，验证无累积性问题 | `SYS_FS_RepeatRescanPCIE.py` |
| 6. Trim/Discard兼容性 | `XFSWholeDiskWithVerifyAndDiscard`、`EXT4ForFstrimMixVerify`、`RandWriteAndTrim`、`TrimCompatibilityOnDifferentFS`、`RandUnalignWriteAndReadWith512SS` | 验证不同文件系统下Trim机制和数据完整性、非对齐IO+扇区格式叠加场景 | `SYS_FS_TrimCompatibilityOnDifferentFS.py` |
| 7. 压缩率/多任务并发 | `MixedRWWith100CompressRatio`、`MultiJobWithDiffComRatio`、`RandCompressionForDiffFSLongTime` | 验证不同压缩比数据+多文件系统并发写入时的稳定性（压缩相关背景见[SysDatabase指南](05_SysDatabase_学习指南.md)） | `SYS_FS_RandCompressionForDiffFSLongTime.py` |
| 8. 断电/掉电+文件系统 | `xfsWithPFByRelay`、`EXT4WithPFByRelay`、`QuarchOffWithRecoveryAndIOVerify` | 验证Relay/Quarch断电方式下文件系统数据一致性（断电机制回顾[SystemPF指南](06_SystemPF_学习指南.md)） | 归入类别1对比阅读 |
| 9. 多分区并行/覆盖写 | `ParallelRunIOWithRandFsOnMultiPartitions`、`OverlapWriteOnMultiPartitions`、`EXT4MixRead50Write50With4Partitions`、`CopyFilesBetweenDiffFS` | 验证多分区并发IO、同文件重复覆盖写、跨文件系统拷贝等场景数据一致性 | `SYS_FS_OverlapWriteOnMultiPartitions.py` |
| 10. NFS网络存储 | `NFSWriteReadWithRandPara` | 验证网络文件系统场景数据完整性 | 归入类别2对比阅读 |

---

## 5 个代表脚本精读

### 1. `SYS_FS_RAID0.py` — RAID基础（建议第一个读）

**一句话：** 检查`mdadm`工具就位后，用2块卡（不足2块则在1块卡上切2个分区代替）组建RAID0，在其上建文件系统、挂载，持续写入随机大小/参数的文件直到写够磁盘容量一半、边写边算校验和，最后读回验证——是理解mdadm RAID测试标准流程最直接的入口。

**关键步骤：**

```121:139:Samanea_Scripts/SysFileSystem/SYS_FS_RAID0.py
        self.mdadmCreateRaid(array=self.raidDeviceName, level=0, deviceNum=2, device=random.sample(cardsList, 2))  # 用2块卡组RAID0
        self.mkfsFS(fileTpye=random.sample(self.testFS, 1)[0], devNum=self.raidDeviceName, extended=True)          # 在RAID设备上建文件系统
        self.mountDevice(dev=self.raidDeviceName, mountPoint=self.mountPoint)
```

**调用的命令/API：** `mdadmCreateRaid`（对应`mdadm --create`）；`mkfsFS`（对应`mkfs.ext4`/`mkfs.xfs`）；`FIO.FIO().runFIO(verify="md5"/"crc32", directory=...)`。

**Pass/Fail 判定：** `mdadm`未安装直接判`CaseFail`；机器上物理卡不足2块又未开启`disableMultiCard`选项时判`CaseFail`（RAID测试的硬性前提）；FIO写入/读取校验和不匹配判失败。

**如果它 fail 了：**
- 先确认RAID组建本身是否成功：现场执行`cat /proc/mdstat`看RAID设备状态是否为`active`且没有降级（RAID0没有冗余，任何一块盘异常都会导致整个阵列不可用，这是RAID0"性能优先、无容错"的特点，读代码时要理解这不是Bug而是RAID0的固有特性）
- 如果文件系统层读写校验失败，先排查是不是RAID层本身有问题（用`dd`直接对RAID设备做读写测试，绕开文件系统），缩小问题范围到"RAID层"还是"文件系统层"
- 记录清楚具体是哪块物理盘参与了这次RAID（`random.sample(cardsList, 2)`是随机选的），确认问题是否只在特定盘组合下出现

---

### 2. `SYS_FS_XFSWithXfstest.py` — 业界标准测试套件

**一句话：** 在SFX盘上创建xfs分区、安装并运行Linux内核社区维护的`xfstests`标准测试套件（`/home/tools/xfstests-master`），跑满24小时（按weight缩放），这是"借助业界现成的海量文件系统正确性用例"来间接验证盘在标准workload下无隐藏问题的思路，和其它目录"自己写脚本模拟场景"的思路互补。

**关键步骤：**

```76:82:Samanea_Scripts/SysFileSystem/SYS_FS_XFSWithXfstest.py
    @TestCase.CatchException
    def run(self):
        self._extendModule.installXfstest()               # 安装xfstests工具
        cmd_path = "/home/tools/xfstests-master"
        startTime = time.time()
        while True:
            if time.time() - startTime > self.fioRunTime:  # 循环运行满预设时长(默认24h)
                break
```

**关键设计点：** 因为xfstests本身是一个庞大的黄金标准测试框架（包含成百上千个测试用例，覆盖各种极端边界场景），这里的角色是"运行环境+被测硬件"，测试用例本身的对错判定逻辑来自xfstests自身，脚本负责的是"跑起来、跑够时长、汇总结果"。读这类脚本时不需要去追踪具体每个xfstests用例的实现，重点是理解"为什么要跑业界标准套件"这个测试设计思路。

**Pass/Fail 判定：** xfstests套件自身报告的用例失败数（xfstests有自己的通过/失败/跳过统计输出），脚本负责汇总并按此判定。

**如果它 fail 了：**
- 现场找到xfstests的运行结果日志（通常在`xfstests-master/results/`目录下），确认具体是哪个测试用例编号（如`generic/xxx`、`xfs/xxx`）失败，先去查阅该用例本身测的是什么场景（xfstests每个用例文件都有清晰的场景描述）
- 如果是新出现的失败用例，先确认在其它类型的盘（比如普通NVMe盘）上跑同一个用例是否也失败，帮助判断是"我们盘的问题"还是"环境/xfstests版本兼容性问题"
- 记录具体的内核版本、xfstests版本、文件系统类型（xfs），这类底层兼容性问题往往和特定的内核/工具版本组合有关

---

### 3. `SYS_FS_EXT4TrggerNoDiskSpace.py` — 磁盘写满边界场景

**一句话：** 持续用不同参数往ext4文件系统里写文件（后台FIO+`raiseFlag=False`容忍出错），一直写到触发"磁盘已满"（`checkSatus(..., noDiskSpace=True)`专门识别这种错误），然后逐个读回之前写的文件校验md5（**除了触发写满那一刻可能不完整的最后一个文件**，这个文件的校验被跳过），最后清理文件、卸载，验证"写满-恢复"这个边界流程被文件系统正确处理。

**关键步骤：**

```146:172:Samanea_Scripts/SysFileSystem/SYS_FS_EXT4TrggerNoDiskSpace.py
            # ...持续写入直到触发磁盘写满...
            triggerNoDiskSpace = self.checkSatus(checkBackgroudFIOResultList, noDiskSpace=True)  # 识别"磁盘已满"这类特定错误
            ...
            # Skip to verify the last fio filename because it trigger noDiskSpace and may be incomplete
            if filename in file:
                verify = None      # 触发写满的最后一个文件跳过校验(内容本就不完整,是预期行为)
            else:
                verify = "md5"
```

**关键设计点：** 这是一个很好的"如何正确处理预期内的失败"范例——磁盘写满时最后一个文件写入失败/不完整是**完全预期的正常现象**，脚本专门用`filename in file`的判断跳过对它的校验，避免把"预期内的正常边界行为"误判成数据损坏。读这类脚本一定要看清楚哪些"失败"是场景设计里故意触发的、哪些才是真正需要报警的异常。

**Pass/Fail 判定：** "磁盘已满"这个错误没有被正确识别/触发（比如写了很久还没写满、或者报错信息不是预期的ENOSPC类错误）判失败；除最后一个文件外，其它文件md5校验不一致判失败；清理文件释放空间后文件系统未恢复正常可写状态判失败。

**如果它 fail 了：**
- 先确认"磁盘已满"这个错误是否真的被触发、报错信息是否符合预期（现场可以`df -h`查看挂载点使用率是否接近100%，或者手动写入一个大文件确认是否真的报`No space left on device`）
- 如果是"清理后未恢复正常"，现场执行`rm`删除一些文件后立刻尝试写入，确认释放的空间是否被文件系统正确识别，如果长期报"磁盘已满"却实际有空闲空间，可能和文件系统的元数据/inode耗尽（而非数据块耗尽）有关，用`df -i`确认inode使用率
- 记录清楚这次触发写满时具体用了多少种文件大小/数量的组合，边界场景的问题往往和具体的空间碎片化模式相关

---

### 4. `SYS_FS_RepeatRescanPCIE.py` — 反复PCIe重扫描长稳压测

**一句话：** 建好xfs/ext4文件系统并挂载写入数据后，**反复执行500次PCIe设备移除+重新扫描**（模拟设备被拔出总线再重新识别的完整过程），每次重扫后确认设备重新出现、挂载点依然可用，最终读回数据校验完整性——这类"反复N百次同一个破坏性操作"的脚本核心关注点是**累积性问题**，而不是单次操作对不对。

**关键设计点：** PCIe Rescan本质上比[SysReset](12_SysReset_学习指南.md)里的Reset更"底层"——Reset通常还保留设备在总线上的存在（只是控制器内部逻辑重启），而PCIe Remove+Rescan相当于让操作系统"完全忘记这个设备存在过"，再重新走一次完整的PCIe枚举/驱动加载流程，这对驱动和固件的鲁棒性要求更高。重复500次的意义在于——**偶发的、低概率的资源泄漏或状态不一致问题，只有靠大量重复才能被稳定复现**，这是长稳测试的核心价值。

**Pass/Fail 判定：** 任意一次重扫后设备未能重新出现（`/dev/nvmeXnY`节点消失、`nvme list`查不到）判`CaseFail`；挂载点访问异常、数据校验和不匹配判失败；出现"越往后失败率越高"的趋势本身就是重要信号（提示存在累积性资源问题）。

**如果它 fail 了：**
- **第一步记录清楚失败发生在第几次循环**——如果是稳定复现在某个具体次数附近，这是判断"是否存在资源泄漏"的关键线索；如果是随机某次偶然失败，则更像是时序竞争问题
- 现场执行`dmesg | tail -100`查看PCIe相关的内核日志，重点看Remove/Rescan操作附近是否有PCIe总线错误、驱动加载失败的报错
- 检查主机侧内存/句柄占用是否随着循环次数递增（`free -h`、`lsof`），如果确实存在缓慢增长的资源占用，说明问题更可能出在驱动或系统侧而非SSD本身

---

### 5. `SYS_FS_ChubaoBaseXFSWithVerify.py` — 分布式存储典型配置场景

**一句话：** 按照Chubao/CubeFS这类分布式存储系统实际使用本地SSD的典型配置模式（特定的分区/文件系统/挂载参数组合），建立xfs文件系统，用多线程并发写入并全程用md5校验，模拟大规模分布式存储部署场景下SSD的真实使用方式。可以和[SysDatabase指南里的CubeFS脚本](05_SysDatabase_学习指南.md)对照阅读——两者验证的是同一类分布式存储系统的不同层面：`SysDatabase`那边关注的是"跑在CubeFS之上的MySQL数据完整性"，这里关注的是"CubeFS本身依赖的本地xfs文件系统层的稳定性"。

**关键设计点：** 这类"照抄大客户真实部署配置"的测试脚本，往往是从真实的客户案例/问题单反推出来的针对性验证——遇到这类脚本时，如果对配置参数的选取感到困惑（比如为什么用某个特定的挂载选项组合），可以理解为"这是某个真实大客户的实际用法"，而不是随意的参数组合。

**Pass/Fail 判定：** 多线程并发写入过程中任一线程失败、md5校验不一致，均判失败。

**如果它 fail 了：**
- 先确认失败是否和"并发"有关——如果单线程跑同样的IO没问题、多线程才出问题，重点排查是否存在并发场景下的竞争问题
- 现场核对使用的挂载参数/文件系统创建参数是否和脚本里指定的完全一致（这类脚本的参数通常是特意精确匹配某个客户配置的，任何偏差都可能导致无法复现或误判）

---

## 推荐精读顺序

| 阶段 | 类别 | 建议脚本 | 为什么这么排 |
| --- | --- | --- | --- |
| 1 | 软件RAID | `SYS_FS_RAID0.py`（之后可扩展看`RAID5`/`RAID10`） | 先吃透mdadm软件RAID的组建流程，这是理解本目录"软件栈叠加SSD"思路的基础 |
| 2 | 边界场景 | `SYS_FS_EXT4TrggerNoDiskSpace.py` | 学习"如何正确区分预期内触发的失败和真正的异常"，这个判定思维在读很多脚本时都用得上 |
| 3 | 业界标准套件 | `SYS_FS_XFSWithXfstest.py` | 理解"借助社区黄金标准测试集"这种测试设计思路，遇到失败时知道去哪里查找具体用例信息 |
| 4 | 长稳压测 | `SYS_FS_RepeatRescanPCIE.py` | 理解"重复N百次揭示累积性问题"的测试价值，学习记录失败发生的具体次数这一关键排查线索 |
| 5 | 分布式存储场景 | `SYS_FS_ChubaoBaseXFSWithVerify.py` | 结合[SysDatabase的CubeFS脚本](05_SysDatabase_学习指南.md)对照阅读，理解真实大客户部署场景的针对性验证思路 |

---

## 小结：这个目录教会你什么

读完 `SysFileSystem` 之后，你应该已经能：
- 理解Linux存储软件栈的层次关系：物理盘/分区 → mdadm RAID/LVM → 文件系统（ext4/xfs） → 应用/分布式存储系统，以及每一层测试关注的重点不同
- 掌握mdadm软件RAID各级别（RAID0/1/5/6/10）的基本特性差异，以及`devices_handle_discard_safely`这类SSD+RAID特有配置项
- 理解"借助业界标准测试套件（xfstests）"和"自己写场景化脚本"这两种互补的测试思路，遇到xfstests失败时知道去查具体的用例日志
- 学会区分"测试场景故意触发的预期失败"（如磁盘写满）和"真正需要报警的异常"，这是判定很多边界场景脚本Pass/Fail时最容易搞混的地方
- 理解"反复执行N百次"这类长稳压测的核心价值——揭示累积性/低概率问题，排查时要重点记录"第几次开始出问题"这个关键信息
- 认识到部分脚本（如ChubaoBase系列）是针对真实大客户部署场景的定向验证，可以结合[SysDatabase指南](05_SysDatabase_学习指南.md)里的对应内容一起理解
