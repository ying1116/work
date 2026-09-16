# `Samanea_Scripts/SysLinuxCommand/` 学习指南

## 这个目录测的是什么

`SysLinuxCommand`（脚本前缀`SYS_LC_`）测的不是SSD的某个具体NVMe特性，而是**现场排查和日常运维时天天要用的那些Linux命令/工具本身，在各种压力/异常场景下是否行为正确可靠**。这个目录一共46个脚本，覆盖`fdisk`/`parted`（分区）、`mkfs`（建文件系统）、`dd`（底层块设备读写）、`lsblk`/`df`/`ls`/`find`/`cat`（日常查询命令）、`kill`/`kill -9`/`pkill`/Ctrl-C（进程信号）、`blkdiscard`/`nvme dsm`/`fstrim`（Trim释放空间）、`shred`（安全擦除）等几乎所有工程师会在命令行敲的常用命令。

为什么要专门测试"命令+盘"这种组合？因为这些命令是所有其它目录测试、以及现场同事排查问题时**共同依赖的基础工具**——如果`fdisk -l`在盘处于压力状态下会偶发卡死或返回错误信息、如果`dd`在某种block size下读写会悄悄丢数据、如果`parted`创建分区数量到达上限（比如128个）时会出异常、如果对一个正在跑`mkfs`/`nvme format`的进程发`kill -9`后设备状态没有被正确恢复……这些问题本身可能和SSD固件毫无关系，但一旦发生，会直接**污染我们对其它测试用例结果的判断**：明明是命令工具的Bug，却被误判成SSD的数据完整性问题，或者反过来，SSD真的有问题却被误判成"命令用错了"。所以本目录的核心测试意图是：**先确认这些命令本身在压力、并发、信号中断、掉电重启等场景下是"靠得住的观测手段"，才能放心地在别的目录里用它们去验证SSD**。

命名前缀统一是`SYS_LC_`，很多脚本名字里能直接看出"命令+异常场景"的组合模式，例如`FdiskMixSystemPF`（fdisk叠加断电）、`fioMixKill9`（fio进程叠加kill -9）、`CPMixPkill`（cp拷贝叠加pkill）——这种"XxxMixYyy"的命名规律本身就是这个目录最大的特征，读脚本前先看名字基本就能猜到测试思路的一半。

## 前置概念：专属术语

| 术语 | 含义 |
| --- | --- |
| **`fdisk` / `parted`（分区工具）** | 都是给磁盘分区的命令行工具。`fdisk`偏传统（MBR为主，也支持GPT交互式菜单操作），`parted`语法更适合脚本化调用、原生支持GPT且能处理超过4个分区/超大容量盘。本目录里`parted`系列常用`mklabel gpt`建GPT分区表、`mkpart primary <start> <end>`按起止地址（单位GB）创建`primary`（主）分区 |
| **GPT（GUID Partition Table）** | 新一代分区表格式，取代传统MBR，支持128个分区和超过2TB容量，是`parted`默认使用的分区表类型，本目录`partedToManagePatitionsMinMaxCnt`测的分区数量上限（128）正好对应GPT规范里的默认最大分区数 |
| **`mkfs`（创建文件系统）** | 在分区/整盘上创建文件系统（`mkfs.ext4`/`mkfs.xfs`等）的统一入口命令，本目录`MkfsMixXxx`系列测的是mkfs执行过程中被信号中断/断电/重启打断后的行为 |
| **`dd`（底层块设备读写工具）** | 最基础的按块拷贝数据的命令，绕过文件系统直接对块设备操作，常配合`bs`（块大小）、`seek`/`skip`（跳过的块数，配合`oflag=seek_bytes`/`iflag=skip_bytes`可以按字节而不是按块跳）、`if`/`of`（输入/输出文件或设备）等参数使用。因为足够底层，`dd`在本目录里既是**被测对象**（验证dd本身读写正确性/性能），也是**验证手段**（用dd直接写读某个LBA来比对customer pattern） |
| **`kill` / `kill -9` / `pkill` / Ctrl-C（进程信号）** | 都是终止进程的手段，但语义不同：`kill`默认发`SIGTERM`（15，礼貌终止，进程可以捕获后做清理）；`kill -9`发`SIGKILL`（9，内核强制杀死，进程无法捕获、无法清理，最"暴力"）；`pkill`按进程名（而不是PID）批量匹配发信号；Ctrl-C在终端里对应`SIGINT`（2）。本目录大量`XxxMixKill`/`XxxMixKill9`/`XxxMixPkill`/`XxxMixFromXtoX`脚本测的就是"命令跑到一半突然被这几种不同粗暴程度的信号打断"，验证设备/进程状态是否都能被正确处理和恢复 |
| **进程状态 R/S/D/T/Z** | Linux进程状态位：`R`运行、`S`可中断睡眠、`D`不可中断睡眠（通常是等待IO，此时发信号是杀不掉的）、`T`已停止（收到`SIGSTOP`后进入）、`Z`僵尸（已结束但父进程未回收）。`SYS_LC_TrimEraseCmdMixSignals.py`专门通过读取`/proc/<pid>/stat`检查进程状态，验证`SIGSTOP`/`SIGCONT`/`SIGKILL`等信号是否让进程进入了预期状态 |
| **`blkdiscard` / `nvme dsm` / `fstrim`（Trim释放空间）** | 三种不同层次触发SSD Trim（通知SSD哪些LBA数据已无效）的手段：`blkdiscard`直接对块设备按offset+length批量丢弹（可用`-v`查看清零效果）；`nvme dsm`是NVMe协议层的Dataset Management命令，可以携带多个range；`fstrim`是文件系统层面的接口，只清理文件系统已知的空闲块。本目录用它们分别叠加信号中断/重启/断电，验证Trim在异常打断下的数据一致性（清理到一半应该保持数据完整，而不是产生"半清零"的脏数据） |
| **`shred`（安全擦除）** | 对指定文件/块设备反复覆写多遍（而不是简单删除），目的是让即使用专业硬件手段也很难恢复原数据。本目录里既有对普通文件反复shred，也有直接对块设备做shred |
| **DMC（Data MisCompare，数据不一致）** | 写进去的pattern和读出来的不一样，是最严重的一类fail。`SYS_LC_DDWriteAndReadWithDMCPattern.py`用的是真实客户遇到问题时使用的特定pattern文件（`allCustomerPattern`），针对性复现客户现场的DMC问题 |
| **`lsblk` / `df`（块设备与磁盘空间查询命令）** | `lsblk`列出块设备及其分区/挂载关系，`df`查看文件系统磁盘空间使用率，两者都支持大量参数（`-a`/`-b`/-f`等），`SYS_LC_MixLinuxCMD.py`把这些查询类命令和`mkfs`/`mount`/`ls`/`find`/`cat`混合循环跑300次，验证的是"最基础的一批命令输出结果始终正确、命令本身不会偶发出错" |
| **信号打断的对象：命令 vs 进程** | 需要区分清楚"打断的是命令本身"还是"打断的是这个命令启动后驱动内核做的底层操作"——比如`kill -9`一个正在跑的`fio`进程，进程本身死了，但如果fio此刻已经把IO提交给驱动，底层的读写未必立刻停止，这也是判定这类脚本Pass/Fail时容易搞混的地方 |

## 子分类

| 分类 | 特征 | 核心测试意图 | 脚本数 | 代表脚本 |
| --- | --- | --- | --- | --- |
| 1. 分区工具类（fdisk） | `FdiskNotAffectFIO`、`FdiskMixSignalFromXtoX`、`FdiskMixSystemPF`、`FdiskMixReboot`、`fdiskToManagePartitions` | 验证fdisk查询/分区功能在并发IO、信号中断、断电、重启下依然正确 | 5 | `SYS_LC_FdiskNotAffectFIO.py` |
| 2. 分区工具类（parted） | `partedToManagePatitionsMinMaxCnt`、`PartedMixSignalFromXtoX`、`PartedMixSystemPF`、`PartedMixReboot`、`partedToManagePatitions` | 验证parted分区管理功能（含最小/最大分区数边界）在各类异常场景下正确 | 5 | `SYS_LC_partedToManagePatitionsMinMaxCnt.py` |
| 3. 文件系统创建类（mkfs） | `MkfsMixSignalFromXtoX`、`MkfsMixReboot`、`MkfsMixSystemPF` | 验证mkfs建文件系统过程被信号/重启/断电打断后设备和数据状态正确 | 3 | `SYS_LC_MkfsMixSystemPF.py` |
| 4. dd命令类 | `DD_SeqReadWriteWithFileSystem`、`DD_SeqReadWriteWith[Small\|Large]Blocksize`、`DD_MixWriteReadWithDiffPattern`、`DD_Repeat[Read\|Write]SmallSizeFileOnSameLba`、`DDWriteAndReadWithDMCPattern`、`DD_WriteZerosMixRebootAndSystemPF` | 验证dd不同blocksize/pattern/重复读写同一LBA下的性能与数据正确性，含真实客户DMC pattern复现 | 9 | `SYS_LC_DDWriteAndReadWithDMCPattern.py` |
| 5. 进程信号类（kill/pkill/Ctrl-C） | `fioMixKill[9]`、`fioMixPkill`、`fioMixFromXtoX`、`NvmeFormatMixKill[9]`、`NvmeFormatMixPkill`、`NvmeFormatMixFromXtoX`、`CPMixKill9`、`CPMixPkill`、`CPMixFromXtoX` | 验证fio/nvme format/cp这几个典型耗时命令被各种粗暴程度的信号打断后，设备状态和后续IO是否正确恢复 | 11 | `SYS_LC_fioMixKill9.py` |
| 6. Trim/Discard/DSM类 | `fstrim[And\|After]IO[With\|Without]DeleteFile`、`fstrimWithOffsetUnalign`、`blkdiscardWithOffset`、`nvmedsmWithOffset`、`TrimEraseCmdMixSignals`、`BlkdiscardMixRebootAndSystemPF`、`NVMeDsmMixRebootAndSystemPF` | 验证fstrim/blkdiscard/nvme dsm三种Trim手段单独使用、非对齐偏移、叠加信号/重启/断电场景下数据一致性 | 10 | `SYS_LC_BlkdiscardMixRebootAndSystemPF.py` |
| 7. 安全擦除类（shred） | `ShredOnBlockDev`、`ShredOverwriteFilesRepeatedly` | 验证shred对文件/块设备反复覆写擦除功能正确 | 2 | `SYS_LC_ShredOnBlockDev.py` |
| 8. 综合命令类 | `MixLinuxCMD` | 混合验证lspci/mkfs/mount/lsblk/df/mkdir/ls/find/cat这批最基础命令输出结果始终正确 | 1 | `SYS_LC_MixLinuxCMD.py` |

---

## 5 个代表脚本精读

### 1. `SYS_LC_FdiskNotAffectFIO.py` — fdisk查询不应受并发IO影响

**一句话：** 先用FIO把盘写满做前置条件，然后开一个后台线程每隔0~3秒执行一次`fdisk -l`并比对本次结果与上次是否完全一致，同时前台反复用随机参数（mode/numjobs/blockSize/iodepth）跑FIO长达12小时，验证"高强度并发IO压力下，fdisk查询结果始终稳定不变、不会因为IO压力导致fdisk卡死或返回异常信息"。

**关键步骤：**

```111:129:Samanea_Scripts/SysLinuxCommand/SYS_LC_FdiskNotAffectFIO.py
    def runBgFdisk(self):
        self.logger.info("Start query fdisk info in the background......")
        self.fdiskInfoList = [0] * len(self.devList)
        while self.runBgFdiskFlag:
            for index, devInfo in enumerate(self.devList):
                self.fdiskQueryStatus, fdiskInfo = self.systemCmd.sendSystemCmd(cmdline=f"sudo fdisk -l {devInfo}",
                                                                                showLog=False, raiseFlag=False,
                                                                                getStatusOutput=True)
                if not self.fdiskInfoList[index]:
                    self.fdiskInfoList[index] = fdiskInfo
                    continue
                if fdiskInfo != self.fdiskInfoList[index]:
                    self.logger.error(f"[{devInfo}]\tfdisk info changed!\nOriginal:\n{self.fdiskInfoList[index]}\n"
                                      f"Current:\n{fdiskInfo}")
                    self.fdiskResFlag = False
                    return False

            time.sleep(self.random.randint(0, 3))
        self.logger.info("Background query fdisk info done.")
```

**关键设计点：** 这里判定"fdisk是否正常"的方式很有意思——不是检查`fdisk -l`的输出内容本身是否符合某个预期格式，而是检查**同一块盘连续多次查询的结果是否保持一致**（盘没有实际分区变更的情况下，`fdisk -l`理应每次都返回相同内容）。这种"用自我一致性代替绝对正确性"的判定思路，在无法预知具体输出格式、但知道"不应该变化"的场景里很实用。

**调用的命令/API：** `self.systemCmd.sendSystemCmd(cmdline="sudo fdisk -l ...")`；`self.fioexe.runBgFIOByMultipleThreads()`（多线程后台跑FIO）。

**Pass/Fail 判定：** 后台FIO预处理阶段任意一路失败判`CaseFail`；后台fdisk线程异常退出（`threadIns.is_alive()`为`False`）判失败；`fdiskQueryStatus`非0（命令执行本身出错）或`fdiskResFlag`变为`False`（前后两次查询结果不一致）判失败；测试阶段任意一轮FIO结果异常判失败。

**如果它 fail 了：**
- 先看是`fdiskQueryStatus`非0（fdisk命令执行本身报错/超时）还是`fdiskResFlag`变`False`（结果内容变化），前者更像是系统资源/命令本身的问题，后者要重点比对日志里打印的`Original`/`Current`两段内容具体差在哪
- 如果只是分区表信息里的时间戳/UUID之类无关字段变化，需要确认这是不是脚本判定逻辑过于严格导致的误报，而不是真的数据异常
- 检查故障发生时是否恰好是FIO某个高压力阶段（比如切换到大iodepth/多numjobs），确认是否和具体IO压力参数相关
- 现场手动反复执行`fdisk -l`观察响应时间和输出，确认fdisk是否存在偶发卡顿

---

### 2. `SYS_LC_partedToManagePatitionsMinMaxCnt.py` — parted分区数量边界（最小1个/最大128个）

**一句话：** 对每块盘分别测试分区数量的两个边界值——只分1个分区（占满全盘）和分128个分区（GPT规范下的默认上限），每种情况下都完整走一遍"建GPT分区表→按容量均分创建N个分区→随机文件系统格式化并挂载→打lvm标记→跑FIO→摘掉lvm标记→卸载→用parted删除所有分区"的全流程，验证parted在分区数量走到两端极限时依然稳定可靠。

**关键步骤：**

```138:165:Samanea_Scripts/SysLinuxCommand/SYS_LC_partedToManagePatitionsMinMaxCnt.py
                self.logger.info("2、Create a GPT partition table")
                Cmdline = "sudo parted  %s -s mklabel gpt " % devInfo
                self.systemCmd.sendSystemCmd(cmdline=Cmdline)

                # ... 按partSize计算每个分区的起止地址(GB) ...

                self.logger.info("4、Create partitions")
                for idex in range(partNum):
                    start, end = startList[idex], endList[idex]
                    cmdline = "sudo parted  %s -s  mkpart %s %sG %sG" % (devInfo, self.parttype, start, end)
                    self.systemCmd.sendSystemCmd(cmdline=cmdline)
                    # add partition check WA for fix parted fail
                    partitionName = "%sp%i" % (devInfo, idex+1)
                    partitionName =  partitionName.split("/")[-1]
                    if not self.checkPartitionReady(partName=partitionName, timeout=10):
                        raise SamaneaError.CaseFail("timeout to wait partition created successfully")
```

**关键设计点：** 注意`# add partition check WA for fix parted fail`这条注释——每创建完一个分区就立刻调用`checkPartitionReady`轮询等待设备节点（`/dev/nvmeXnYpZ`）真正出现，而不是假设`parted mkpart`命令返回就代表分区已经在`/dev`下就位。这是一个典型的"命令返回成功 ≠ 系统状态已经完全生效"的真实案例——分区节点的创建涉及内核异步事件，`parted`命令行工具本身返回码为0时，`udev`可能还没来得及把设备节点建出来，如果不加这个等待，紧接着的`mkfs`/`mount`就可能因为设备节点还不存在而失败。读这类脚本时要特别留意这种"WA（Workaround）"注释，它们往往是踩过坑之后加上的防御性代码。

**调用的命令/API：** `parted <dev> -s mklabel gpt`；`parted <dev> -s mkpart primary <start>G <end>G`；`self.checkPartitionReady()`；`self.mkfsFS()`/`self.mountDevice()`；`parted <dev> set <N> lvm on/off`（打lvm标记，供后续LVM识别用）；`self.rmPart()`（删除全部分区）。

**Pass/Fail 判定：** 分区数量超过`self.maxLba * self.sectorSize`换算出的容量上限判`InputParameterError`；分区创建后设备节点在10秒内未就位（`checkPartitionReady`超时）判`CaseFail`；FIO写入后校验文件不存在判失败。

**如果它 fail 了：**
- 先确认是1分区场景还是128分区场景失败——128个分区更容易暴露"分区表项过多导致的性能/稳定性问题"，1个分区场景更偏向验证基础流程
- 如果是`checkPartitionReady`超时，现场执行`ls /dev/nvme*` + `sudo partprobe`，确认设备节点是否真的没有生成，还是`udev`规则处理延迟只是比10秒稍长
- 检查是不是恰好在128这个边界值触发了`parted`或者GPT分区表本身的实现限制（比如分区表项存储空间不足），这类边界值失败往往和规范里的"默认最大值"直接相关
- 记录清楚具体在哪一步失败（建分区表/建分区/格式化/挂载/删除分区），本脚本步骤链条较长，缩小范围有助于定位

---

### 3. `SYS_LC_DDWriteAndReadWithDMCPattern.py` — 用真实客户DMC pattern复现问题

**一句话：** 持续24小时循环遍历`allCustomerPattern`（真实客户现场遇到DMC问题时使用的pattern文件集合），对每块盘随机选一个LBA地址，用`dd`把pattern文件精确写入该LBA、再用`dd`从同一地址读回一个临时文件，最后用`cmp`逐字节比较两者是否完全一致——这是本目录里少有的"直接照抄客户复现步骤"的针对性验证脚本。

**关键步骤：**

```84:104:Samanea_Scripts/SysLinuxCommand/SYS_LC_DDWriteAndReadWithDMCPattern.py
        print("Writing data to %s with file %s, lpa is %s..." %(nvme_device, input_file, lpa))
        write_command = f"dd if={input_file} of=/dev/{nvme_device} bs=4K seek={lpa} count=1 oflag=seek_bytes"
        write_ret = os.system(write_command)
        if write_ret:
            self.logger.error("write data fail, please check env")
            raise SamaneaError.CaseFail("write data fail!")

        print(f"Reading data from {nvme_device}...")
        read_command = f"dd if=/dev/{nvme_device} of={temp_read_file} bs=4K skip={lpa} count=1 iflag=skip_bytes"

        read_ret = os.system(read_command)
        if read_ret:
            self.logger.error("read data fail, please check env")
            raise SamaneaError.CaseFail("read data fail!")

        print("Comparing data...")
        compare_command = f"cmp {input_file} {temp_read_file}"
        cmp_ret = os.system(compare_command)
        if cmp_ret:
            self.logger.error("Data mismatch. Exiting.")
            raise SamaneaError.CaseFail("Data mismatch! Pls check with fw!")
        else:
            print("Data comparison successful. All steps completed without errors.")
```

**关键设计点：** 注意`oflag=seek_bytes`/`iflag=skip_bytes`这两个参数——没有它们，`seek`/`skip`的单位是`bs`指定的块大小（这里是`bs=4K`，即以4K为单位跳转，只能跳到4K整数倍的位置）；加上这两个flag后，`seek`/`skip`的单位变成**字节**，配合`lpa`是随机生成的一个数值，这样才能精确命中客户复现问题时用到的那个具体LBA字节偏移，而不是被4K块大小"对齐"到别处。读这类脚本时一定要注意dd参数单位换算是否符合预期，这是最容易踩坑的细节。

**调用的命令/API：** `nvme id-ns /dev/<dev> | grep nsze`（取最大LBA数）；`dd if=... of=... bs=4K seek=<lpa> count=1 oflag=seek_bytes`（写）；`dd if=... of=... bs=4K skip=<lpa> count=1 iflag=skip_bytes`（读）；`cmp`（逐字节比较两个文件）。

**Pass/Fail 判定：** dd写命令返回非0判`CaseFail("write data fail!")`；dd读命令返回非0判`CaseFail("read data fail!")`；`cmp`返回非0（两文件内容不一致）判`CaseFail("Data mismatch! Pls check with fw!")`，这就是最严重的DMC（Data MisCompare）问题。

**如果它 fail 了：**
- **这是DMC问题，优先级最高**，第一步要记录清楚失败时用的具体pattern文件名和LPA地址，这两个信息是复现问题的关键
- 现场对同一个LPA反复执行同样的写读比较（多测几次），确认是稳定复现还是偶发——如果稳定复现在特定pattern+特定LBA，很可能和固件内部某种数据编码/映射逻辑有关
- 检查失败前后`error_value_check.json`里的`DMC`字段和事件日志（Event Log），DMC类问题通常需要固件团队介入分析
- 排除环境因素：确认写入/读取过程中没有其它进程同时对同一设备做写操作（比如后台监控脚本），避免误判为DMC

---

### 4. `SYS_LC_fioMixKill9.py` — kill -9强制打断FIO进程

**一句话：** 用`multiprocessing.Process`拉起一个跑`fio`（`randrw`+`md5`校验）的子进程，运行10秒后通过`ps`过滤出fio的PID并循环发送`kill -9`直到进程彻底消失，再重新跑一次同样参数的FIO确认盘状态正常——如此循环50次，验证被`SIGKILL`强制打断的FIO进程不会让设备状态异常。

**关键步骤：**

```89:101:Samanea_Scripts/SysLinuxCommand/SYS_LC_fioMixKill9.py
            p = Process(target=self.runfiocommand)
            p.start()
            time.sleep(10)
            self.logger.info("After 10s trigger Kill -9 signal to interrupt threading")
            fioPID = self.systemCmd.sendSystemCmd("ps -ef | grep root | grep 'fio -filename' | grep -v grep | awk '{print $2}' | head -1", stdout=True)
            while fioPID:
                os.popen("sudo kill -9 %s " % fioPID)
                fioPID = self.systemCmd.sendSystemCmd("ps -ef | grep root | grep 'fio -filename' | grep -v grep | awk '{print $2}' | head -1", stdout=True)
            p.kill()
            time.sleep(5)

            self.logger.info("run FIO command to make sure disk status is fine")
            self.fioexe.runFIO(filename=self.dev, mode=self.mode, numjobs=self.numjobs, blockSize=self.blocksize, iodepth=self.iodepth,runTime=self.runtime, verify=self.verify)
```

**关键设计点：** 这里`kill -9`是发给**实际执行`fio`二进制的那个进程**（通过`ps -ef | grep 'fio -filename'`精确匹配定位），而不是发给Python侧`multiprocessing.Process`拉起的`p`——`p.kill()`只是清理Python这一层的子进程对象，真正被测的"命令被暴力打断"发生在`fio`可执行程序这一层。`while fioPID`这个循环还处理了`fio`可能派生出多个进程/一次kill不够彻底的情况，反复查找直到确认fio相关进程全部消失。**脚本名字/DESCRIPTION里写的是"nvme format command"，但实际代码测的是`fio`命令**——读源码时要以实际代码逻辑为准，不要完全依赖注释/命名。

**调用的命令/API：** `self.fioexe.runFIO(mode="randrw", verify="md5", ...)`；`ps -ef | grep 'fio -filename'`（定位fio真实进程）；`kill -9 <pid>`。

**Pass/Fail 判定：** 打断后重新执行的`runFIO(verify="md5")`如果校验和不匹配或者执行报错，判失败（说明`kill -9`打断导致了数据损坏或设备处于异常状态）。

**如果它 fail 了：**
- 先确认失败是"设备完全无法响应IO"还是"能响应但数据校验不一致"，前者更像是驱动/固件对异常终止的处理有问题，后者要重点排查是不是被kill那一刻正在写的数据没有被正确回滚/落盘
- 现场执行`nvme list`/`lsblk`确认设备节点是否还存在、状态是否正常，如果设备"丢失"要检查`dmesg`里`kill -9`那个时间点附近是否有驱动异常日志
- 记录被kill时FIO具体运行到第几秒、是在写阶段还是读阶段，`SIGKILL`打断写操作和打断读操作对应的排查方向完全不同
- 尝试用`kill`（不带`-9`，即`SIGTERM`）复现同样的场景做对比——如果只有`-9`会出问题而`SIGTERM`没事，说明问题和"进程没有机会做清理"这件事直接相关，帮助缩小是驱动层还是应用层的问题

---

### 5. `SYS_LC_BlkdiscardMixRebootAndSystemPF.py` — blkdiscard叠加Reboot/断电

**一句话：** 用FIO随机参数写入一段数据并做md5/crc32/crc64校验，然后在写入区域内部随机截取一段做`blkdiscard`（相当于告诉SSD"这段LBA��据已失效"），并以30%概率在`blkdiscard`命令**执行过程中**（命令后台加`&`立刻发起断电/重启）、70%概率在**执行完成后**发起Reboot或SystemPF，最后验证：被discard的区域应该读出全零，discard范围之外原来写入的数据应该保持完好。

**关键步骤：**

```169:194:Samanea_Scripts/SysLinuxCommand/SYS_LC_BlkdiscardMixRebootAndSystemPF.py
                if random.random() < self.duringBlkdiscardRatio:
                    self.logger.info(f"This loop({testLoop}) send Reboot/SystemPF command during blkdiscard.")
                    cmdList = [f"sudo blkdiscard -o {info['offset']} -l {info['fillSize']} -v {info['filename']} &"
                               for info in blkdiscardInfoList]
                    blkdiscardInfoList = []
                else:
                    self.logger.info(f"This loop({testLoop}) send Reboot/SystemPF command after blkdiscard.")
                    cmdList = [f"sudo blkdiscard -o {info['offset']} -l {info['fillSize']} -v {info['filename']}"
                               for info in blkdiscardInfoList]
                for cmdline in cmdList:
                    self.systemCmd.sendSystemCmd(cmdline=cmdline)
                cont = {"testLoop": testLoop, "insideStepID": self.insideStepId, "readKwargsList": readKwargsList,
                        "blkdiscardInfoList": blkdiscardInfoList, "nextPowerType": random.choice(self.powerTypeList)}
                self.pcexe.powerCycle(cont=cont)
            else:
                ...
                if blkdiscardInfoList:
                    self.logger.info(f"Verify the blkdiscard data. Blkdiscard info list: {blkdiscardInfoList}")
                    self.fioexe.verifyZeros(fnOffsetSizeList=blkdiscardInfoList)
                else:
                    self.logger.info("Power cycle during blkdiscard, skip blkdiscard data integrity check!")
```

**关键设计点：** 留意"命令执行过程中断电"这种场景是怎么实现的——`blkdiscard ... &`加个`&`让命令在后台立刻返回，紧接着就发起断电/重启，这样断电这一刻`blkdiscard`大概率还没跑完。同时代码把`blkdiscardInfoList`清空（`blkdiscardInfoList = []`），意味着**这种情况下脚本主动放弃验证discard区域是否清零**——因为命令都没跑完，discard到底生效了多少完全不确定，此时"跳过验证"是正确的设计，而不是Bug（可以对照[SysFileSystem指南](15_SysFileSystem_学习指南.md)里"区分预期内触发的失败和真正异常"的思路一起理解，这里是同一类"知道什么时候不该校验"的设计）。

**调用的命令/API：** `self.fioexe.runBgFIOByMultipleThreads(verify=...)`；`blkdiscard -o <offset> -l <length> -v <dev>`；`self.pcexe.powerCycle(cont=...)`（[SystemPF指南](06_SystemPF_学习指南.md)里讲过的断电/重启统一封装，`cont`参数用于断电后恢复现场继续跑）；`self.fioexe.verifyZeros(fnOffsetSizeList=...)`（校验指定区域读出的数据是否全为0）。

**Pass/Fail 判定：** discard**之后**（非discard过程中）发生断电/重启的场景，discard区域读出不全为0判失败；discard区域之外原来正常写入的数据校验（md5/crc32/crc64）不一致判失败；断电恢复超时/设备未正常重新识别判失败。

**如果它 fail 了：**
- 先确认这次失败具体属于"discard过程中断电"还是"discard完成后断电"这两种场景中的哪一种——前者本来就不校验discard区域，如果在这种场景下报了discard区域校验失败，要先怀疑是脚本逻辑判断错了触发时机，而不是盘真的有问题
- 如果是discard完成后断电、区域未清零，现场对同一offset/length手动执行`blkdiscard -v`后立刻`dd`读取确认，缩小问题范围到"discard是否真的生效"还是"断电恢复过程中丢失了discard状态"
- 检查discard范围之外的数据校验失败时，具体是紧邻discard边界的数据、还是完全不相关区域的数据出错——前者更像是discard边界计算偏差影响了相邻LBA，后者更像是普通的断电数据完整性问题（参考[SystemPF指南](06_SystemPF_学习指南.md)排查思路）
- 记录这次触发的是`powerType`哪一种（脚本里`powerTypeList=[1, 4]`），不同断电方式对应的底层机制不同，排查方向也不同

---

## 推荐精读顺序

| 阶段 | 类别 | 建议脚本 | 为什么这么排 |
| --- | --- | --- | --- |
| 1 | 综合命令类 | `SYS_LC_MixLinuxCMD.py` | 最基础、最直观，把`lsblk`/`df`/`mkfs`/`ls`/`find`/`cat`这批日常命令过一遍，建立"命令输出应该始终一致、正确"这个最朴素的判定标准 |
| 2 | 分区工具类 | `SYS_LC_partedToManagePatitionsMinMaxCnt.py`（之后可扩展看`fdiskToManagePartitions.py`） | 理解GPT分区表、parted分区数量边界值测试，以及`checkPartitionReady`这类"命令返回成功≠系统状态已生效"的防御性设计 |
| 3 | 进程信号类 | `SYS_LC_fioMixKill9.py`（之后可对比看`fioMixPkill.py`/`fioMixFromXtoX.py`） | 吃透`kill`/`kill -9`/`pkill`/Ctrl-C这几种信号语义差异，理解"打断命令进程"和"打断底层IO"是两件不完全同步的事 |
| 4 | Trim/Discard/DSM类 | `SYS_LC_BlkdiscardMixRebootAndSystemPF.py` | 学习"discard过程中断电"和"discard完成后断电"两种场景该如何区分校验策略，这个判定思维能迁移到很多"操作+断电"组合的脚本 |
| 5 | dd命令类 | `SYS_LC_DDWriteAndReadWithDMCPattern.py` | 理解dd的`seek`/`skip`+`oflag=seek_bytes`/`iflag=skip_bytes`参数单位换算细节，以及"用真实客户pattern复现DMC问题"这类针对性验证脚本的设计思路 |

---

## 小结：这个目录教会你什么

读完 `SysLinuxCommand` 之后，你应该已经能：
- 理解为什么要专门测试"常用Linux命令本身"——这些命令是所有其它测试和现场排查共同依赖的基础工具，命令本身的问题会直接污染对SSD问题的判断
- 分清`kill`/`kill -9`/`pkill`/Ctrl-C（SIGINT）这几种进程终止信号的语义差异，以及`SIGSTOP`/`SIGCONT`对进程状态（R/S/D/T/Z）的影响
- 理解`fdisk`/`parted`两种分区工具的定位差异，以及GPT分区表128分区上限、`checkPartitionReady`这类"命令返回≠状态已生效"的防御性设计思路
- 掌握`blkdiscard`/`nvme dsm`/`fstrim`三种不同层次触发Trim的手段，以及"操作执行过程中断电"和"操作完成后断电"需要用不同校验策略去区分的判定思维
- 掌握`dd`的`bs`/`seek`/`skip`/`oflag=seek_bytes`/`iflag=skip_bytes`这几个容易踩坑的参数细节，理解它们如何影响实际操作的LBA字节偏移
- 认识到DMC（Data MisCompare）是最严重的一类fail，`SYS_LC_DDWriteAndReadWithDMCPattern.py`这类"直接照抄客户复现步骤"的脚本在排查真实客户问题时价值很高
- 学会读源码时以实际代码逻辑为准而不是完全依赖脚本命名/`DESCRIPTION`注释（如`fioMixKill9`实际测的是fio而不是DESCRIPTION里写的nvme format），这是理解本目录部分历史遗留脚本时必须具备的习惯
