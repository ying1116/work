# `Samanea_Scripts/SysKernelCoverage/` 学习指南

## 这个目录测的是什么

`SysKernelCoverage` 测的是**SSD驱动在不同Linux发行版/不同内核版本下的兼容性覆盖**。前面学过的大多数`Sys`目录都是"固定一套环境（一个内核、一个发行版），验证SSD的某个具体特性对不对"；这个目录反过来——**假设特性本身是对的，重点验证"换一套操作系统/换一个内核版本，驱动还能不能正常编译、加载、跑起来、数据还完不完整"**。

这类测试的现实背景是：客户使用的Linux发行版和内核版本差异极大——同一个大版本（比如RHEL/CentOS 7）内部就有几十个补丁内核（`3.10.0-xxx.el7`），不同大版本之间（el6/el7/el8/el9）内核API、编译工具链差异更大，还有大量客户用Ubuntu/Debian/openEuler/AlmaLinux等非RHEL系发行版。而Samanea的驱动是以**源码（src rpm）形式**随目标内核在本机重新编译成内核模块再安装的（不是分发预编译好的二进制），这意味着**换一个内核版本就要重新编译一次驱动**，内核头文件、编译器（gcc）版本的任何差异都可能导致编译失败、加载失败，或者编译成功却在某个内核特有的代码路径上跑出异常。`SysKernelCoverage`就是把"尽量多的内核版本"逐一装好、逐一跑一遍基础IO+数据完整性验证，提前暴露这类兼容性问题。

目录规模不大：4个Python入口 + `kernelCoverageTest/`子目录下5个Shell脚本（`kernelCoverage_test.sh`/`fio_test.sh`/`fs_test.sh`/`switch_kernel.sh`/`log_monitor.sh`）+ 1份JSON配置 + 1份初始化数据文件，但读懂它需要先理清一个不太直观的设计：**4个Python "脚本"其实是同一份代码**，下面详细展开。

## 前置概念：专属术语

| 术语 | 含义 |
| --- | --- |
| **el6/el7/el8/el9（Enterprise Linux 主版本代号）** | RHEL/CentOS/AlmaLinux版本号在RPM包名里的缩写（如内核包名`xxx.el7.x86_64`），业界习惯用`el7`/`el8`泛指"RHEL/CentOS 7系/8系"发行版。本目录4个测试入口里的`el7`/`el8`就是照这套代号命名的，`others`指Ubuntu/Debian/openEuler等非RHEL系发行版，`update`对应专门跟踪某个独立OS镜像池、持续补充新内核补丁版本的场景（配置文件里单独有一份`update_OS`数据源，和el7/el8/others的Datastore是分开的） |
| **SRCRPM（源码RPM环境）** | Python脚本docstring里"Run on SRCRPM env"指驱动以"源码RPM包"形式安装：驱动源代码随目标内核在本机重新编译成内核模块再安装，而不是分发预编译好的二进制驱动。这意味着"换一个内核版本"就必须"重新编译一次驱动"——编译器（gcc）版本、内核头文件版本的任何差异都可能导致编译失败或编译出来的模块行为异常，这正是本目录要覆盖尽量多内核版本的核心原因 |
| **KVM Host / Guest / Datastore（虚拟化矩阵，回顾[04_SysKVM指南](04_SysKVM_学习指南.md)）** | 真实SSD插在一台物理机（KVM Host）上，通过PCIe直通给同一台物理机上的一个虚拟机（Guest/VM）使用；`Datastore`是这台Host上存放各种预装好特定发行版+多个历史内核版本的`.qcow2`镜像的目录（如`/datastore/OSStore/multi/el7`），换挂载不同镜像就等于换了一整套操作系统环境 |
| **CamphorTree 4个测试用例 = 1份代码 + 4台机器** | `SKC_KernelCoverageTest_el7/el8/others/update.py`在git里`el8`/`others`/`update`三个文件其实是**symlink**，内容全部指向唯一的实体文件`SKC_KernelCoverageTest_el7.py`。真正决定"这次跑的是el7还是el8覆盖矩阵"的，是执行这份代码的物理机IP在`kernelCoverageTest_config.json`的`KVMhosts`里查到的`DATASTORE`路径，而不是脚本文件名或代码里的if/else分支——这是"用部署拓扑+配置代替代码分支"的设计方式 |
| **GRUB多内核启动项与内核轮转（`switch_kernel.sh`）** | 一台VM镜像里通常预装了同一个发行版下的多个历史内核版本，全部注册成GRUB的多个启动项。`switch_kernel.sh`按发行版调用`do_switch_centos`/`do_switch_ubuntu`，把GRUB默认启动项序号`+1`（对内核总数取模，循环），重新生成grub配置，下一次重启就会自动跑进"下一个"内核，由此在几天时间里把镜像里所有内核轮完一遍 |
| **skip_kernels_name / skip_kernels_expr（内核跳过名单）** | 配置文件`kernelCoverageTest_config.json`里`Kernel_Skip`字段，允许按"精确内核名"或"正则表达式"跳过某些已知有问题/不需要测的内核版本，命中跳过名单时结果记为`SKIP`而不是`FAILED`，读结果日志时要分清这两者 |
| **gcc版本一致性检查（`check_gcc_version`）** | 因为驱动是以源码形式编译安装（见上面SRCRPM），这个函数专门对比"当前运行内核编译时用的gcc版本"（从`/proc/version`里解析）和"当前系统上安装的gcc版本"，不一致会直接判这颗内核`FAILED`——这是一类"环境兼容性问题"而不是SSD本身的问题，但同样会拖垮整个覆盖矩阵的通过率 |
| **dmesg关键字监控（`log_monitor.sh`）** | 全程后台跑`dmesg`+`egrep`盯着一组关键字（`ERR｜FTL assert｜soft lockup｜data loss｜crc32 are mismatched...`），命中就把上下文写进`kernelCoveragetest.dmesg.err`；这是本目录判定"这一轮内核下驱动/固件有没有出异常"的第二道判据（第一道是下面FIO/md5这些显式的IO和数据校验） |
| **ONE_OFF模式（`-o`/`--oneoff`）** | 关掉内核切换，只在当前这一个内核上跑一遍，常用于本地调试/复现某个特定内核下的问题，而不是完整的多内核覆盖矩阵 |

---

## 子分类

| 分类 | 文件 | 核心作用 |
| --- | --- | --- |
| 1. 测试入口（CamphorTree用例） | `SKC_KernelCoverageTest_el7.py`（实体）、`_el8.py`/`_others.py`/`_update.py`（symlink） | 4个测试用例名对应4台不同Datastore的执行机，实际是同一份Python逻辑 |
| 2. 配置数据 | `kernelCoverageTest_config.json` | 声明每台KVM Host对应的Datastore/VM信息，以及要跳过的内核名单 |
| 3. 编排/调度脚本 | `kernelCoverage_test.sh` | Host → OS镜像 → 内核三层循环调度，汇总结果到`result.log` |
| 4. 内核切换机制 | `switch_kernel.sh` | 按发行版识别当前OS，轮转GRUB默认启动内核 |
| 5. 块设备IO验证 | `fio_test.sh` | 在裸分区上做FIO读写/不同压缩比/Trim矩阵 |
| 6. 文件系统层验证 | `fs_test.sh` | 建ext4/xfs文件系统 + md5数据完整性校验 + 调用`fio_test.sh`在文件系统内测 |
| 7. 异常监控 | `log_monitor.sh` | 全程监控dmesg关键字（ERR/assert/soft lockup等） |
| 8. 校验基准数据 | `init.data` | `fs_test.sh`用作md5校验的基准文件（仓库里是占位小文件，实际使用时会替换成几GB的大文件） |

---

## 4个代表脚本精读

### 1. `SKC_KernelCoverageTest_el7.py` — 唯一的实体Python脚本（建议第一个读）

**一句话：** 读取自己所在机器的IP地址，去`kernelCoverageTest_config.json`里查这台机器对应的KVM Host/Datastore信息，拼出一条对`kernelCoverage_test.sh`的调用命令并执行，最后读`kernelCoveragetest.result.log`判定Pass/Fail——测的是el7还是el8/others/update，完全取决于**执行这份代码的机器**，代码本身没有任何el7专属分支。

**关键步骤：**

```132:143:Samanea_Scripts/SysKernelCoverage/SKC_KernelCoverageTest_el7.py
        with open(self.jsonFileName, "r", encoding='utf-8') as f:
            kernelCoverConf = json.load(f)
            KVMhostDict = kernelCoverConf['KVMhosts']
            if not KVMhostDict[f'{serverIP}']:
                raise SamaneaError.CaseFail(f"not found the server ip {serverIP} in configure file {self.jsonFileName} !")

            paramsDict = KVMhostDict[f'{serverIP}']
            userName = paramsDict['USER_NAME']
            datastore = paramsDict['DATASTORE']
            vmName = paramsDict['VM_NAME']
            vmIP = paramsDict['VM_IP']
```

**关键设计点：** 文件开头（76~82行）还有一段给框架公共命令行参数打默认值的逻辑（`driverType=1`/`infoCheck=1`/`smpStateCheck=0`），和内核覆盖逻辑本身无关，但注释里点出了一个值得记住的KVM环境细节——**KVM必须开`iommu=on`，导致`nvme admin-passthru`命令返回值异常，所以这里默认跳过`smpStateCheck`**，可以和[04_SysKVM指南](04_SysKVM_学习指南.md)里的KVM/直通概念对照理解。

**调用的命令/API：** `self.getDevInfo()`获取被测盘；`self.systemCmd.sendSystemCmd()`执行`ifconfig`拿本机IP；`self.run_shell()`（内部是`subprocess.Popen`）以`su {userName} -c 'sh kernelCoverage_test.sh ...'`的形式拉起真正的Shell测试流程。

**Pass/Fail 判定：** 当前机器IP在json里查不到对应配置，判`CaseFail`；`run_shell()`返回非0（即`kernelCoverage_test.sh`整体执行失败），判`CaseFail`；Shell跑完后找不到`kernelCoveragetest.result.log`，判`CaseFail`；**只要`result.log`里出现过"Failed"字样，就判整个用例Fail**（不管矩阵里有多少个OS+内核组合，一个失败就拖垮整体）。

**如果它 fail 了：**
- 先确认执行机器的IP是否在`kernelCoverageTest_config.json`的`KVMhosts`里配置了——这决定了这次到底测的是el7/el8/others/update里的哪一套矩阵，配置缺失或写错IP是最容易踩的坑
- 直接去看`kernelCoveragetest.result.log`具体是哪一行"OS镜像+内核版本"组合被标了`Failed`，再顺着下面第2~4个脚本的思路继续排查该阶段
- 确认`su {userName}`切换用户这一步有没有权限问题（sudo免密、ssh免密登录是否配置好），这类环境问题在这个脚本层面表现为"直接判Fail但看不出具体是哪个内核的问题"
- 这是一个**Duration: 3 days**的长稳用例，中途机器意外重启、网络中断都可能导致`kernelCoverage_test.sh`子进程提前退出，检查`kernelCoveragetest.master.log`确认整个流程有没有跑满预期时长

---

### 2. `kernelCoverage_test.sh` — Host/OS/内核三层调度主循环

**一句话：** 在VM模式下（脚本传了`-v`参数），先按`test_os_expr`过滤挂载每一个OS镜像并启动VM，再对该镜像里的每一个内核依次做gcc版本一致性检查、跑`fio_test.sh`块设备测试（可选再跑`fs_test.sh`文件系统测试），把每一次"OS镜像+具体内核"的结果（`PASSED`/`SKIP`/`FAILED`）追加写进`kernelCoveragetest.result.log`，这份结果日志正是上面`SKC_KernelCoverageTest_el7.py`用来判定整体Pass/Fail的依据。

**关键步骤：**

```297:320:Samanea_Scripts/SysKernelCoverage/kernelCoverageTest/kernelCoverage_test.sh
         kernel_name=`ssh $TEST_USER@$TEST_HOST "uname -r"`
         skip_flag=false

         echo $kernel_name |grep -E $skip_kernels_expr
         if [[ $? = 0 ]]; then
            skip_flag=true
            result="SKIP"
            pecho "Base on skip_kernels_expr, skip kernel: $kernel_name"
         fi

         for skip in $skip_kernels_name
         do
            if [[ $kernel_name = $skip ]]; then
               skip_flag=true
               result="SKIP"
               pecho "Base on skip_kernels_name, skip kernel: $kernel_name"
            fi
         done

         # check gcc version
         check_gcc_version

         if [[ $? -ne 0 ]]; then
            result="FAILED"
```

紧接着（323~334行）是`if [[ $skip_flag = "false" ]]`才会真正跑`fio_test.sh`，以及`INIT_CARD`开关打开时才会跑`fs_test.sh`（`fs_test.sh`返回非0同样把`result`置为`FAILED`），最后（343~344行）用`printf`把`OS镜像名 + 内核版本 + result`格式化写进`result.log`一行。

**调用的命令/API：** `ssh`远程执行`uname -r`拿内核版本；`check_gcc_version`（对比`/proc/version`里的gcc版本和本机`gcc --version`）；`run_remote_cmd`封装的`fio_test.sh`/`fs_test.sh`/`log_monitor.sh`远程调用；`virsh attach-disk`/`virsh start`挂载并启动VM镜像。

**Pass/Fail 判定：** 每一个"OS镜像+内核"组合独立判定一次：命中skip名单记`SKIP`；gcc版本不一致或`fs_test.sh`失败记`FAILED`；`fio_test.sh`执行失败或`check_log_monitor`发现dmesg异常关键字会导致`run_remote_cmd`直接`exit -1`终止整轮测试（不会体现为某一行`FAILED`，而是整个Shell脚本提前退出）。

**如果它 fail 了：**
- 先看`result.log`里`SKIP`和`FAILED`分开看——`SKIP`是命中了`skip_kernels_name`/`skip_kernels_expr`配置的预期行为，不是Bug，要检查的是这个跳过名单是否被误配置
- 如果是gcc版本不一致导致`FAILED`，登录到对应内核环境手动执行`cat /proc/version`和`gcc --version`核对，这类问题通常是该OS镜像没装对应版本的gcc/devtoolset，导致驱动源码编译或加载失败
- 如果脚本整体提前`exit -1`（result.log没写完就停了），大概率是`check_log_monitor`检测到了`kernelCoveragetest.dmesg.err`非空（说明dmesg里命中了`ERR`/`soft lockup`等关键字），去远端机器上看这份dmesg错误日志的具体内容
- 确认VM镜像本身是否正常（`virsh list --all`看状态、`virsh domblklist`看镜像是否挂载成功），VM没起来会导致后续所有`ssh`/`run_remote_cmd`大面积失败，容易被误判成"驱动兼容性问题"

---

### 3. `switch_kernel.sh` — GRUB多内核循环切换机制

**一句话：** 每次准备切到下一个内核时被调用一次，先用`get_OS_info`识别当前跑的是哪个发行版/主版本，再用对应的`do_switch_centos`/`do_switch_ubuntu`把GRUB默认启动项序号往前推一位（对内核总数取模，循环），重新生成grub配置——下一次`kernelCoverage_test.sh`执行`sudo shutdown -r +0`重启后，就会自动跑进"下一个"内核。

**关键步骤：**

```142:161:Samanea_Scripts/SysKernelCoverage/kernelCoverageTest/switch_kernel.sh
   case $OS in
      "CentOS9")
         do_switch_centos GRUB_DEFAULT /etc/default/grub el9 True;;
      "CentOS8")
         do_switch_centos GRUB_DEFAULT /etc/default/grub el8 True;;
      "CentOS7")
         do_switch_centos GRUB_DEFAULT /etc/default/grub el7 True;;
      "CentOS6")
         do_switch_centos "default" /boot/grub/grub.conf el6;;
      "Ubuntu")
         do_switch_ubuntu "generic";;
      "Debian")
         do_switch_ubuntu "amd";;
      "openEuler")
         do_switch_centos GRUB_DEFAULT /etc/default/grub oe True;;
      "almalinux")
         do_switch_centos GRUB_DEFAULT /etc/default/grub el9 True;;
      "Unknow")
         echo "Unknow OS type"; exit -1;;
   esac
```

**调用的命令/API：** `do_switch_centos`内部用`sed`改写`/etc/default/grub`（或老版本`/boot/grub/grub.conf`）里的`GRUB_DEFAULT`字段，再跑`grub2-mkconfig`重新生成配置；`do_switch_ubuntu`同理改`/etc/default/grub`后跑`update-grub`。

**Pass/Fail 判定：** 脚本本身没有显式的verify步骤，"成功"是隐式的——`kernel_cnt=$(ls /lib/modules|wc -l)`统计出内核总数，`next_entry`按取模计算出下一个GRUB启动项序号并写回配置；真正的验证要等到下一轮`kernelCoverage_test.sh`里`ssh`回来执行`uname -r`，看内核版本是否确实变成了预期的下一个。命中`"Unknow"`分支会直接`exit -1`，让上层`run_remote_cmd`判定这条远程命令失败，从而终止整轮测试。

**如果它 fail 了：**
- 先看`get_OS_info`（8~53行）依次读取的`/etc/redhat-release`、`/etc/lsb-release`、`/etc/issue`等文件，确认目标OS镜像到底落进了哪个分支——如果是没覆盖到的新发行版/变种系统，会命中`"Unknow"`直接失败
- 对比切换前后的`/etc/default/grub`（或`grub.conf`）内容，确认`sed`替换是否真的生效——不同发行版/grub2版本里字段命名可能有细微差异，替换关键字对不上会导致改写"看起来成功但没生效"
- 重启后立刻`ssh`执行`uname -r`确认内核确实变了；代码里`grub2-mkconfig`/`update-grub`的输出被`>/dev/null`吞掉，即使这一步本身失败也不会被脚本发现，容易表现为"同一个内核被反复测了好几轮，其它内核却漏测了"
- 核对`/lib/modules`下的内核数量（`kernel_cnt`）和这套OS镜像里实际预装的内核数是否一致，数量统计错了会导致取模轮换算出的"下一个entry"和预期不符

---

### 4. `fio_test.sh` + `fs_test.sh` — 块设备层与文件系统层的IO/数据完整性验证

**一句话：** `fio_test.sh`在裸分区（块设备）上跑一套"小/中/大块大小 × 顺序/随机 × 不同压缩比"的读写矩阵，外加4路并发的`trim`/`trimwrite`/`randtrim`（SSD特有的Discard验证）；`fs_test.sh`在ext4和xfs两个分区上分别建文件系统、把`init.data`拷进去并计算md5，每次重新mount回来都先对比md5是否变化，再调用`fio_test.sh`对文件系统内的普通文件跑同一套IO矩阵——两者结构对称，都是在"当前这颗内核"下反复验证驱动兼容性问题有没有破坏IO和数据完整性，分别覆盖客户"直接裸盘IO"和"文件系统之上应用IO"两种真实使用姿态。

**关键步骤（`fio_test.sh`的Trim矩阵，SSD特有）：**

```76:88:Samanea_Scripts/SysKernelCoverage/kernelCoverageTest/fio_test.sh
   if [[ "$SFXDEV" =~ "/dev/nvme0n1" ]]; then
      fiocmd="sudo fio --readwrite=trim --bs=128K --ioengine=libaio --direct=1 --iodepth=32 --runtime=120 --numjobs=4 --name=trim --filename=$SFXDEV"
      run_cmd "$fiocmd" &

      fiocmd="sudo fio --readwrite=trimwrite --bs=4K --ioengine=libaio --direct=1 --iodepth=32 --runtime=120 --numjobs=4 --name=trim --filename=$SFXDEV"
      run_cmd "$fiocmd" &

      fiocmd="sudo fio --readwrite=randtrim --bs=4K --ioengine=libaio --direct=1 --iodepth=32 --runtime=120 --numjobs=4 --name=trim --filename=$SFXDEV"
      run_cmd "$fiocmd" &

      fiocmd="sudo fio --readwrite=randtrim --bs=4k --ioengine=libaio --direct=1 --iodepth=32 --runtime=120 --numjobs=4 --name=trim --filename=$SFXDEV"
      run_cmd "$fiocmd" &
   fi
```

在此之前（58~74行）还有6组`rw`/`randrw`按不同`bs`（4K/128K）、不同`size`（64M/2G/20G）、随机压缩比（`buffer_compress_percentage`）组合的普通读写测试，结构类似，只是没有并发。

**关键步骤（`fs_test.sh`的md5一致性校验）：**

```45:56:Samanea_Scripts/SysKernelCoverage/kernelCoverageTest/fs_test.sh
check_md5sum()
{
   pecho "Checking $1 md5sum ..."
   new_sum=`sudo md5sum $1 |awk '{print $1}'`
   old_sum=`sudo cat $2 |awk '{print $1}'`
   if [[ "$new_sum" != "$old_sum" ]]; then
      pecho "Failed: detech change in $1 md5sum"
      pecho "New: $new_sum Old: $old_sum"
      exit -1
   fi
   pecho "Passed $1 md5sum check."
}
```

**调用的命令/API：** `fio`（各种`readwrite`模式：`rw`/`randrw`/`trim`/`trimwrite`/`randtrim`）；`mkfs.ext4`/`mkfs.xfs`建文件系统；`mount`/`umount`；`md5sum`计算/比对校验和；`fdisk`按`n\np\n...`交互式脚本创建分区。

**Pass/Fail 判定：** `fio_test.sh`里`run_cmd()`检查每条`fio`命令的返回码，非0就直接`exit -1`（整体失败，不区分具体是哪一种bs/size/压缩比组合出的问题）；`fs_test.sh`里`check_md5sum()`一旦发现拷贝进文件系统的`init.data`前后md5不一致就判失败；`mkfs`/`mount`/拷贝任何一步失败也会`exit -1`。这些非0返回码会被`kernelCoverage_test.sh`捕获，最终体现为该内核那一行的`result=FAILED`。

**如果它 fail 了：**
- `fio_test.sh`失败时，查看`srcrpmtest.fio.log`里最后一条被执行的`fiocmd`具体是哪一种`bs`/`size`/压缩比组合，单独在目标内核上手动重跑这条命令确认是否稳定复现
- 如果是Trim系列（76~88行，4条命令用`&`并发跑在**同一个块设备**上）失败，先排查是不是并发访问导致的竞争问题，而不是Trim本身不被支持——4路并发本身就是这段代码的测试设计意图
- `fs_test.sh`的md5不一致：先确认是不是发生在"内核切换+重启+重新mount"这个环节前后（对照`kernelCoverage_test.sh`调用它时的`INIT_DONE`状态），如果重启前md5是对的、重启后错了，重点看这颗新内核下驱动加载（`dmesg`/`lsmod`）有没有异常，而不是文件系统本身的问题
- 检查`mkfs.xfs`所需的`xfsprogs`在这套OS镜像上是否缺失——代码里有"没有就临时`yum`/`apt`装一下"的兜底逻辑（77~80行），如果两种包管理器都装不上，`mkfs`阶段会直接失败，这类问题和SSD本身无关，是镜像准备不完整

---

## 推荐精读顺序

| 阶段 | 文件 | 为什么这么排 |
| --- | --- | --- |
| 1 | `SKC_KernelCoverageTest_el7.py` | 先搞懂"一份代码、四个马甲"的入口机制，理解它怎么靠执行机器IP+配置文件决定测哪一套内核矩阵 |
| 2 | `kernelCoverageTest_config.json` | 只有几十行，配合上一步理解`Datastore`路径、跳过名单从哪里来 |
| 3 | `kernelCoverage_test.sh` | 主编排循环，理解Host→OS镜像→内核三层调度，以及gcc检查、结果记录（`result.log`）的完整逻辑 |
| 4 | `switch_kernel.sh` | 理解内核究竟是怎么被"真正切换"到下一个的（GRUB层面） |
| 5 | `fio_test.sh` | 块设备层验证矩阵，重点看SSD特有的Trim并发测试 |
| 6 | `fs_test.sh` | 文件系统层md5数据完整性校验，和上一步对照读，理解裸盘IO与文件系统IO两层验证的区别 |
| 7 | `log_monitor.sh` | 最后看这个全程后台盯着dmesg关键字的兜底异常监控是怎么工作的 |

---

## 小结：这个目录教会你什么

读完 `SysKernelCoverage` 之后，你应该已经能：
- 理解为什么需要多内核/多发行版覆盖测试：客户环境内核版本跨度极大（el6~el9、Ubuntu/Debian/openEuler/AlmaLinux等），驱动以源码（src rpm）形式随内核重新编译，任何一个内核的编译器/API差异都可能导致装不上或运行异常
- 认识到`el7`/`el8`/`others`/`update`四个"测试用例"背后是**同一份Python代码**，差异完全来自执行机器在配置文件里对应的Datastore（内核池），这是"用配置和部署拓扑代替代码分支"的一种设计方式——读代码时不要被四个文件名误导去找"哪里写了el7专属逻辑"
- 理解"Host→OS镜像→内核"三层调度的测试结构：每一层都要靠反复执行N次来覆盖完整矩阵，这是典型的**兼容性矩阵测试**，和其它目录"验证单一功能对不对"的思路不同
- 学会gcc版本一致性这个容易被忽略的兼容性关键点：驱动源码编译依赖的gcc版本必须和目标内核编译时用的gcc一致，`check_gcc_version`把这一层"非SSD本身"的环境问题也纳入了判定
- 理解块设备层（`fio_test.sh`）和文件系统层（`fs_test.sh`）两层验证如何用同一套FIO矩阵叠加md5校验，分别覆盖"裸盘IO"和"文件系统之上应用IO"这两种客户真实使用姿态
- 学会区分"预期内的`SKIP`"（命中`skip_kernels_name`/`skip_kernels_expr`的内核）和"真正的`FAILED`"，以及`log_monitor.sh`这类"全程后台盯着dmesg关键字"的兜底监控方式
- 认识到这类长稳（3天）+矩阵覆盖类脚本，排查时的第一手资料永远是各层日志（`result.log`/`dmesg.err`/`fio.log`）和"具体哪个OS镜像+哪个内核版本"这两个坐标，而不是脚本代码本身
