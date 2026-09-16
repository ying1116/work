# `Samanea_Scripts/SysKVM/` 学习指南

> 说明：编号沿用 `00_学习路线图.md`/`01_术语表.md`/`02_Debug排查手册.md`/`03_SysFIO_学习指南.md` 之后的顺序，本篇为 `04`。后续按 `Sys` 前缀目录继续补充（`SysTCG`/`SysReset`/`SysFileSystem`/`SysNvmeCli`……），非 `Sys` 前缀目录（`CustomerTool`/`A4Case`等）稍后再排期。

## 这个目录测的是什么

`SysKVM` 测的是盘在**虚拟化环境**下的行为：真实盘插在一台物理机（KVM Host）上，物理机上跑若干个虚拟机（VM/Guest），盘要么整卡/整个分区挂给宿主机做存储供 VM 使用，要么通过 **SR-IOV** 技术把盘"切"成多个虚拟功能（VF）分别直通给不同 VM，让每个 VM 都能像访问一块独立的物理盘一样访问它自己的那一份。

和 `SysFIO` 最大的不同：`SysFIO` 只在物理机（Host）上跑 FIO；`SysKVM` 的很多脚本要**同时操作 Host 和多个 Guest**——在 Host 上做直通配置，登录进每个 VM 里跑 FIO，再回 Host 做断电/复位，形成"Host 操作 → Guest 验证"的两层结构。读这个目录前，建议先搞清楚下面几个概念，否则代码里一堆 `virsh`/`VF`/`passthru` 会完全看不懂。

## 前置概念：KVM 虚拟化 & SR-IOV（本目录专属术语）

| 术语 | 含义 |
| --- | --- |
| **KVM（Kernel-based Virtual Machine）** | Linux 内核自带的虚拟化技术，本目录里的 "Host" 特指跑 KVM 的物理机，"Guest"/"VM" 指跑在上面的虚拟机 |
| **virsh** | 管理 KVM 虚拟机的命令行工具，如 `virsh start`/`virsh shutdown`/`virsh dumpxml`（查看VM配置，包括MAC地址）/`virsh pool-list`（存储池） |
| **Storage Pool（存储池）** | KVM 管理虚拟机磁盘镜像（`.qcow2`）的存储区域，脚本里常见的模式是：把 NVMe 盘（或它的一个分区）格式化+挂载后，在挂载点下建一个 Storage Pool，再把 VM 的镜像文件拷进去 |
| **Passthrough（直通）** | 把一个 PCIe 设备（一整张卡、一个分区、或一个 VF）直接"透传"给虚拟机，让虚拟机里能直接看到并操作这个设备，性能远好于虚拟化模拟设备 |
| **SR-IOV（Single Root I/O Virtualization）** | 让一个物理 PCIe 设备（PF，Physical Function）对外表现出多个轻量级的"虚拟设备"（VF，Virtual Function），每个 VF 可以独立直通给不同 VM，相当于"一张卡拆成多张虚拟卡" |
| **PF / VF** | Physical Function（物理功能，即真实的那一个）/ Virtual Function（虚拟功能，SR-IOV 切出来的多个）。脚本里 `enableVF()` 就是设置这张卡要切出几个 VF |
| **`sriov_numvfs`** | Linux 下控制 SR-IOV 切分数量的 sysfs 接口：`echo N > /sys/bus/pci/devices/{PCI地址}/sriov_numvfs`，写 0 表示禁用SR-IOV |
| **VI / VQ** | Virtual Interrupt / Virtual Queue，分配给每个 VF 的中断资源和 IO 队列资源，`configMultiVF()` 负责把这些资源分配给各个 VF |
| **VF Online/Offline** | VF 是否处于"可用"状态，脚本里用厂商自定义命令（`virtualizaManage`）控制，对应 `setVFStatus()` |
| **FLR（Function Level Reset）** | 对某个 VF 做功能级复位，常在断电/异常恢复后用来让 VF 重新可用 |
| **快照（Snapshot）** | KVM 支持给虚拟机存/恢复某一时刻的状态，脚本里 `VM_CreateSnapshot`/`VM_Recovery` 用它保证每次测试从一个干净、已知的 VM 状态开始，避免上一次测试的残留状态干扰这一次 |
| **VM IP 获取** | 因为 VM 是动态获取 IP 的，脚本需要先通过 `virsh dumpxml` 拿 MAC 地址，再查 `arp`/`ping scan` 反查 IP，才能 SSH 进 VM 执行命令——**这一步在现场排查里经常出问题**（VM 没启动完成/网络没配好时拿不到 IP） |

框架里专门有一个 `Samanea_Lib/KVMHost.py`（对应 `self.KVM = KVMHost.KVMHost(testCase=self)`）封装了所有 KVM/VM 操作，脚本里几乎所有 `self.KVM.xxx()` 调用都来自这里；SR-IOV 相关的 `enableVF`/`configMultiVF`/`setVFStatus`/`checkVFState` 则封装在 `Samanea_Lib/TestCase.py`（4584~4732 行附近）里，是所有 SR-IOV 用例的公共基础操作。

---

## 子分类

`SysKVM` 下约 30 个顶层脚本 + `BaiduCase/` 子目录（14个百度客户定制的 SR-IOV 性能用例），按测试意图分：

| 分类 | 命名特征 | 核心测试意图 | 代表脚本 |
| --- | --- | --- | --- |
| 1. VM 基础生命周期 | `VmOperations` | 挂起/恢复/关机/开机/销毁等 VM 操作本身是否正常，不涉及 SR-IOV | `SYS_KVM_VmOperations.py` |
| 2. 整卡/分区直通做宿主存储 | `CardPartitionAsHostStorage*`、`CardNameSpaceAsHostStorage*`、`*LVM*`、`*VirtioScsi*`、`*VirtIOblk*` | 把整张卡或分区挂给 Host 做存储（给 VM 提供磁盘镜像所在的存储池），不涉及 SR-IOV 直通 | `SYS_KVM_CardPartitionAsHostStorage.py` |
| 3. SR-IOV 单 VF 直通基础功能 | `Passthru1VFwith*`、`PassthruVFwithSharedNStoVM`、`PassthruCardBusToGuest`、`PassthruMultiVFBusToVM` | 把一个或多个 VF 直通给 VM，验证 VM 内能正常读写 | `SYS_KVM_PassthruVFwithSharedNStoVM.py` |
| 4. SR-IOV + 断电/复位交叉 | `*WithHostSystemPF`、`*withVMsystemPF`、`*withPF`、`SRIOVMixReset` | Host 或 VM 断电/复位后，VF 直通关系和数据是否还正常 | `SYS_KVM_Passthru1VFToVMwithHostSystemPF.py` |
| 5. SR-IOV 固件升级/最大规格 | `SRIOVfwUpgrade`、`SRIOVWithMaxVF`、`MaxPFAttachNsWithFio` | 大量 VF 场景下的固件升级、最大 VF 数量规格验证 | `SYS_KVM_SRIOVfwUpgrade.py` |
| 6. SR-IOV 长稳压力 | `SRIOVMixStressIO`、`StreeIOTest`、`RandonPFAttachNsWithFileSystemFioVerify` | 多 VF 场景下长时间（几天级别）跑压力/断电交叉 | `SYS_KVM_SRIOVMixStressIO.py`（调用 `SYS_KVM_StreeIOTest.py` 在 VM 内跑） |
| 7. 命令级验证 | `SRIOVIOMixSupportCmd`、`IOMixCommand` | IO 和特定管理命令并发时的兼容性 | `SYS_KVM_SRIOVIOMixSupportCmd.py` |
| 8. 客户定制性能基准 | `BaiduCase/SYS_KVM_SRIOVperfBaiduCase*` | 百度定制的一系列固定 fio 参数组合性能基准测试，**注意部分脚本名带"SRIOV"但实际不启用SR-IOV**（见脚本5解读） | `BaiduCase/SYS_KVM_SRIOVperfBaiduCase1.py` |

**环境依赖提醒：** 这个目录的用例几乎都标注 `<RESOURCE>KVM</RESOURCE>` 或 `<RESOURCE>Manual</RESOURCE>`，说明需要专门搭建好的 KVM 虚拟化测试环境（宿主机需开启 `intel_iommu=on`，装好 `qemu-kvm`/`virt-manager`，配好桥接网络，见目录下的 [`ReadMe`](../../Samanea_Scripts/SysKVM/ReadMe) 文件），以及提前准备好的 VM 镜像（`/home/vm_images/*.qcow2`，MAC 地址等信息在 [`KVMHost_Config.json`](../../Samanea_Scripts/SysKVM/KVMHost_Config.json) 里按 Host IP 分组配置）。如果你在没有这套环境的机器上跑，会在最开始就失败（找不到镜像/VM），这属于环境问题，不是产品 bug。

---

## 5 个代表脚本精读

### 1. `SYS_KVM_VmOperations.py` — VM 基础生命周期操作

**一句话：** 把一个 NVMe 分区格式化后作为 KVM 的 Storage Pool，导入几个不同系统（CentOS7.4/8.5、Ubuntu20.04、Windows10）的 VM 镜像，反复对每个 VM 做"启动→挂起→恢复→关机→再启动→销毁"，验证这些基础 VM 操作在这张盘上跑都不出问题。**建议本目录第一个读**，不涉及 SR-IOV，最容易上手。

**关键步骤：**

```110:158:Samanea_Scripts/SysKVM/SYS_KVM_VmOperations.py
    def run(self):
        self.dev = self.getDevInfo()
        ...
        self.stepStart()
        self.mkfsFS(devNum=self.dev,fileTpye="ext4")
        self.mountDevice(dev=self.dev, mountPoint="/mnt")
        ...
        self.KVM.create_storage_pool(pool_name=self.vm_pool_name,target=f"/mnt/{self.vm_pool_name}")
        for vm_imge in self.image_path_list:
            cmdline = f"sudo cp {vm_imge} /mnt/{self.vm_pool_name}/"
            self.systemCmd.sendSystemCmd(cmdline, showLog=True)
        self.stepEnd()

        self.stepStart()
        for i in range(len(self.vm_name_list)):
            self.KVM.start_guest_with_imported_img(vm_name=self.vm_name_list[i], ...)
            self.KVM.shutdown_guest(vm_name=self.vm_name_list[i])
        self.stepEnd()

        self.stepStart()
        for loop in range(1, self.loops +1):
            ...
            for i in range(len(self.vm_name_list)):
                VMoperation = threading.Thread(target=self.VM_operations,args=(self.vm_name_list[i],))
                ...
            if not self.resultFlag:
                raise SamaneaError.CaseFail("Case failed!")
```

1. 把整张盘格式化成 ext4 并挂到 `/mnt`，在上面建 Storage Pool
2. 把每个 VM 的镜像文件拷进 Storage Pool，逐个导入启动一次再关机（确认镜像本身能正常起）
3. 循环 `self.loops` 次（默认 100，按 `weight` 缩放），每轮给所有 VM **并发**起线程做 `boot→suspend→resume→shutdown→boot→destroy` 全套操作
4. 任何一个 VM 的操作抛异常，`VM_operations()` 内部会捕获并把 `self.resultFlag` 置 False（第90-100行），主流程检测到后统一 `raise SamaneaError.CaseFail`

**调用的命令/API：** `self.KVM.boot_guest/suspend_guest/resume_guest/shutdown_guest/destroy_guest`（底层是 `virsh start/suspend/resume/shutdown/destroy`）。

**Pass/Fail 判定：** 任意一个 VM 在任意一轮操作里抛异常 → `CaseFail("Case failed!")`；具体是哪个 VM、哪个操作失败，要看 `VM_operations()` 里 `except` 块打印的 `self.logger.error(f"Case failed!\n{E}")`，异常信息会带出原始报错。

**如果它 fail 了：**
- 先看日志里 `Case failed!` 后面跟的原始异常，确定是哪个 VM、哪个操作（suspend/resume/shutdown/boot/destroy）失败
- 到 Host 上手动执行 `virsh list --all` 看这个 VM 当前状态和预期是否一致，`virsh domstate {vm_name}` 也能看
- 常见现场问题：VM 镜像拷贝未完成/存储池容量不足导致 `boot_guest` 失败；某个 VM 处于异常中间状态（比如上次测试没清理干净）导致这次操作被拒绝——这时候先 `virsh destroy {vm_name}` 强制停掉再重试
- 这类"操作失败"较少是产品（NVMe盘）本身的问题，更可能是 KVM 环境/VM 镜像状态问题，除非你发现失败集中在**某张特定盘**上才需要怀疑盘

---

### 2. `SYS_KVM_CardPartitionAsHostStorage.py` — 分区直通做宿主存储 + 客户机内跑 FIO

**一句话：** 把盘分成4个区，第1个区做 Storage Pool（放 VM 镜像），另外3个区分别作为3台 VM 的"第二块盘"，在每台 VM 内部对这块盘跑不同的 FIO 组合（短时高QD扫描、大IO量测试、bssplit混合块大小），验证"分区直通给VM"这种用法下 IO 正常。

**关键步骤：**

```154:246:Samanea_Scripts/SysKVM/SYS_KVM_CardPartitionAsHostStorage.py
    def run(self):
        ...
        # Step 1: 建4个分区，第1个区当Storage Pool
        self.mkPart(devNum=self.dev, cnt=4)
        self.mkfsFS(devNum=f"{self.dev}p1",fileTpye="ext4")
        self.mountDevice(dev=f"{self.dev}p1", mountPoint="/mnt")
        self.KVM.create_storage_pool(pool_name=self.vm_pool_name,target=f"/mnt/{self.vm_pool_name}")
        ...
        # Step 2: 每台VM用一个分区(p2/p3/p4)作为第二块盘启动，拿到VM IP
        for i in range(len(self.vm_name_list)):
            self.vm_ip = self.KVM.start_guest_with_imported_img(..., disks=[f"{self.dev}p{i+2}"])
            if not self.vm_ip:
                raise SamaneaError.CaseFail(f"cannot get IP for VM:{self.vm_name}")
        ...
        # Step 3: 每台VM并发跑一批FIO用例(短时高QD + 大IO量 + bssplit混合块大小)
        for i in range(len(self.vm_name_list)):
            VMoperation = threading.Thread(target=self.KVM.VM_fioTest,args=(vm_name,vm_ip,...,totalTestnameList,totalFioParamsList))
        ...
        if not self.resultFlag:
            raise SamaneaError.CaseFail("Case failed!")
```

1. `self.mkPart(cnt=4)` 分4个区，第1区挂载做 Storage Pool 存镜像
2. 每个 VM 用 `disks=[f"{self.dev}p{i+2}"]` 参数把对应分区当"第二块盘"传给 `start_guest_with_imported_img`，本质是配了一段 libvirt 磁盘 XML 把这个分区设备文件映射进 VM
3. `CreateShortTimeTestNameList`/`CreateIOsizeTestNameList`/`CreateBsslitTestNameList` 三个方法批量生成不同参数组合的 FIO 测试名（block size × queue depth × 读写模式的排列组合），拼成一大批测试用例名称
4. 用多线程并发对3个 VM 分别跑各自的整批 FIO 用例，`self.KVM.VM_fioTest` 内部会 SSH 进 VM 执行 fio，再把结果日志拷回 Host

**Pass/Fail 判定：**
- 拿不到某个 VM 的 IP（VM 没启动成功/网络问题）→ 直接 `CaseFail`
- `VM_fioTest` 内部：任何一个 FIO 用例执行失败或结果里没有 `err=0`（见 `Samanea_Lib/KVMHost.py:856` 的检查逻辑），会 `raise SamaneaError.CaseFail` 并把 `self.testCaseIns.resultFlag` 置 False，最终主流程统一报错

**产物：** VM 内部的 FIO 日志会被 `copyFioLog()` 拷回 Host 的 `/samanlog/{caseName}/{vm_name}/` 下，**这是 SysKVM 类用例排查的关键位置**——出问题优先去这里找具体是哪个 FIO 参数组合失败。

**如果它 fail 了：**
- 先确认是"拿不到 VM IP"这类环境问题，还是"某个 FIO 用例失败"这类实质性问题——日志里 `cannot get IP` 和 `CaseFail` 的具体用例名能区分
- FIO 用例失败 → 去 `/samanlog/{caseName}/{vm_name}/` 找对应用例名的日志，和排查 `SysFIO` 里的 FIO 失败方法一致（看 `err=` 字段、verify 是否失败）
- 如果只在**某个特定分区**上失败、其他分区正常 → 值得怀疑该分区对应的 LBA 范围是否有介质问题，可以在 Host 上直接对这个 LBA 范围手动跑 `nvme smart-log` 检查
- 如果所有 VM 都拿不到 IP → 先检查 Host 的桥接网络配置（`ReadMe` 里第4步配置的 `virbr0`）是否正常，这是环境问题而不是盘的问题

---

### 3. `SYS_KVM_PassthruVFwithSharedNStoVM.py` — SR-IOV 共享命名空间直通

**一句话：** 给盘切出若干个 VF，创建一个"共享命名空间"（Shared Namespace，多个 VF 都能访问同一个 Namespace），把 3 个 VF 分别直通给 3 台 VM，各自在里面分区并对同一个共享 Namespace 跑带校验的写入/读取，验证多个 VF 共享同一份数据时读写和校验都正常。

**关键步骤：**

```110:225:Samanea_Scripts/SysKVM/SYS_KVM_PassthruVFwithSharedNStoVM.py
    def run(self):
        self.KVM.VM_Recovery()                       # 先把VM恢复到干净快照状态
        self.KVM.VM_CreateSnapshot(vm_name_list=...)  # 记录本次测试开始前的快照
        ...
        vf_num = random.randint(3, 16)
        self.enableVF(enableNum=vf_num)               # 切出vf_num个VF

        # Step1: 创建多个Namespace并attach给多个VF控制器(共享)
        lstVFControl = secondaryValue.getAllVFControl()
        nsidList, sizeList = self.multiNamespace.createNSForVFs(NN=self.namespaceNumber,originLbacnt=self.lbacnt,clinmic=1)
        for i in range(self.vfNumber):
            self.multiNamespace.attachNSForVFs(self.dev, [VFControlList[i]], nsidList)   # 同一个nsidList挂给每个VF
        self.resetInit.reset(devNum=devNum)
        self.configMultiVF(lstControl=VFControlList, maxResFlag=True)

        # Step2: 把VF直通给VM，起VM，分区
        hostdevs = self.KVM.get_host_dev_list(VFonly=True)
        for i in range(vm_num):
            vm_ip = self.KVM.start_guest_with_imported_img(..., host_devs=host_dev)
            if not vm_ip:
                raise SamaneaError.CaseFail(f"cannot get IP for VM:{vm_name}")
        self.setVFStatus(VFControl=onLine_List, VFFlag=1)   # VF设为Online
        self.KVM.VM_CreatePartitions(vm_name=vm1, ...)

        # Step3: 每台VM上对共享Namespace跑write/rw+校验
        ... self.KVM.VM_fioTest(...) ...
        if not self.resultFlag:
            raise SamaneaError.CaseFail("Case failed!")

        # Step4: 再跑read+校验，验证之前写的数据没问题
        ... self.KVM.VM_fioTest(...) ...

        # 收尾：下线VF、detach namespace、恢复VM快照、删NS、恢复原始NS配置
        self.checkVFState(secondaryValue, onLine_List)
        self.setVFStatus(VFControl=onLine_List, VFFlag=0)
        self.multiNamespace.detachNSForVFs(...)
        self.KVM.VM_Recovery()
        ...
```

这个脚本让你看到 SR-IOV 场景的完整生命周期：**enableVF（切VF）→ createNSForVFs+attachNSForVFs（建命名空间并挂给VF）→ configMultiVF（分资源）→ 直通给VM→ setVFStatus上线 → 测试 → 下线/detach/删NS/恢复原始配置**。收尾阶段的"恢复原始配置"非常重要——如果这步没做完整（比如脚本中途异常退出），下一个用例可能会因为"NS配置和预期不一致"而莫名其妙失败，这是排查 SR-IOV 类用例时的一个重要思路。

**Pass/Fail 判定：**
- 拿不到 VM IP → `CaseFail`
- 不支持多 Namespace（`NSCapSupportValue` 为0）→ `CaseFail("not support multi ns, please check!!!")`，这是产品能力检查，不是bug
- 写入或读取校验阶段 FIO 失败 → `CaseFail("Case failed!")`（两处，写阶段和读阶段分别检查）

**如果它 fail 了：**
- 先看是在哪个阶段失败：切VF/建NS阶段 vs 直通起VM阶段 vs 写测试阶段 vs 读校验阶段，日志里 `stepStart`/`stepEnd` 能帮你定位
- **读校验阶段失败**（写的时候没问题，读回来校验失败）是本脚本最需要重视的场景——说明"多VF共享同一份数据"这个场景下数据完整性出了问题，需要保留现场详细分析（DMC类问题，参考 [Debug手册](02_Debug排查手册.md#42-数据不一致dmc--verify-fail)）
- 切VF/建NS阶段失败 → 先在 Host 上手动执行 `sudo lspci -vvs {pci} | grep 'Total VFs'` 确认 SR-IOV 使能是否正常，以及用 `nvme list-ns` 之类的命令确认 Namespace 状态
- 如果这个脚本因为异常提前退出（没走到收尾的 detach/恢复逻辑），**下一次运行前建议先手动检查/清理 VF 和 Namespace 状态**，否则容易带着"脏状态"影响下一次测试的判断

---

### 4. `SYS_KVM_Passthru1VFToVMwithHostSystemPF.py` — SR-IOV 直通 + Host 断电恢复（本目录最复杂场景）

**一句话：** 把多个 VF 分别直通给多台 VM，各 VM 内先写入数据（带校验），然后对**物理机 Host** 做断电/重启，等 Host 恢复后重新配置好 VF 和直通关系、重新启动 VM，再在 VM 里读出数据校验，验证"物理机断电"这种最严重的场景下，SR-IOV 直通关系和数据完整性都能正确恢复。

**关键步骤（结合断电续跑机制）：**

```120:180:Samanea_Scripts/SysKVM/SYS_KVM_Passthru1VFToVMwithHostSystemPF.py
    def run(self):
        cont = self.pcexe.powerCycle(getContFlag=True)   # 断电重启后，读取上次保存的续跑上下文
        testLoop = cont.get("loop") if cont else 0
        while testLoop < self.loopCnt or self.powerCycle:
            if not self.powerCycle:      # 正常路径：本轮还没触发断电
                ...                      # Step1~3: 切VF/建NS/直通给VM/VM内写入+校验
                ...
                # Step4: 记录当前所有关键状态到cont字典，断电前sync，然后触发断电
                cont = {"loop": testLoop, "VFControlList": VFControlList, "nsidList": nsidList, ...}
                self.systemCmd.sendSystemCmd("sudo sync", showLog=True)
                self.pcexe.powerCycle(cont=cont)          # 触发Host断电，脚本进程会中断
            else:                        # Host重启后，脚本被自动重新拉起，走恢复路径
                # 从cont字典还原上次保存的状态(VFControlList/nsidList/压缩率等)
                ...
                # 重新使能VF、重新配置VI/VQ、发FLR让VF重新在线、VM重新扫描PCIe总线
                cmdline = "sudo echo %s | sudo tee /sys/bus/pci/devices/%s/sriov_numvfs" % (vf_num, self.pcie_Info.strip())
                self.KVM.boot_guest(vm_name=vm_name)
                self.configMultiVF(lstControl=VFControlList, maxResFlag=True)
                self.KVM.VM_FLR(self.flr_pciList)
                self.setVFStatus(VFControl=onLine_List, VFFlag=1)
                self.KVM.VM_rescanPcie(...)
                # Step5: VM内跑read+校验，验证断电前写的数据完好
                ...
                if not self.resultFlag:
                    raise SamaneaError.CaseFail("Case failed!")
                self.stepEnd()
                self.powerCycle = None    # 清掉标记，继续下一轮循环
```

这个脚本是理解 Samanea 框架"**断电续跑**"机制的最佳样本：断电前把所有关键状态（VF列表、Namespace ID列表、压缩率等）存进 `cont` 字典（对应 [Debug手册](02_Debug排查手册.md) 里 `error_value_check.json`/`PowerCycle` 机制的实际应用），断电触发后进程会中断，Host 重启后框架会**自动重新拉起同一个脚本**，此时 `self.powerCycle` 为真，代码走 `else` 分支，从 `cont` 字典里恢复上下文，继续做"重新使能VF→重新配资源→发FLR让VF上线→VM重新扫描PCIe→读校验"这一整套恢复流程。

**调用的命令/API（恢复路径新出现的）：**
- `sudo echo {vf_num} > /sys/bus/pci/devices/{pci}/sriov_numvfs` — 断电后手动重新使能 SR-IOV（因为断电会导致 VF 全部消失，需要重新切）
- `self.KVM.VM_FLR(pciList)` — 对 VF 做功能级复位，让 VM 侧能重新识别到设备
- `self.KVM.VM_rescanPcie()` — 在 VM 内部执行 PCIe 总线重新扫描（类似 `echo 1 > /sys/bus/pci/rescan`），因为断电后 VM 里原来的设备句柄可能失效

**Pass/Fail 判定：**
- 断电前写入/校验阶段失败 → `CaseFail("Case failed!")`（第一次出现）
- 断电恢复后读取/校验阶段失败 → `CaseFail("Case failed!")`（第二次出现，在 `else` 分支里）——**这是本脚本最重要的判定点**，代表断电保护和数据完整性是否可靠
- 不支持多Namespace的能力检查同脚本3

**如果它 fail 了：**
- 首先区分是"断电前"还是"断电后恢复"阶段失败——如果断电前就失败，说明和断电本身无关，按普通 SR-IOV 直通问题排查（参考脚本3）
- **断电恢复后失败**是重点场景：
  - 先确认 Host 侧 VF 是否重新切出来了：`sudo lspci -vvs {pci} | grep 'Total VFs'`
  - 确认 VM 是否能正常启动、`get_guest_ip` 能不能拿到 IP（如果 VM 网络配置在断电中受影响，会在这一步先挂）
  - 确认 VM 里能不能看到直通进来的 NVMe 设备（`lsblk`/`nvme list`），拿不到设备说明 FLR/直通关系恢复失败，属于虚拟化配置层面问题
  - 如果设备都正常但读校验失败（DMC）→ 这是最严重的情况，说明断电保护没能保住 VF 场景下的数据完整性，按 [Debug手册 4.3](02_Debug排查手册.md#43-断电pf恢复失败) 和 4.2 一起排查，需要保留 `error_value_check.json` 里的 `EventFile`
- 这个脚本要求 `Relay;KVM` 两种硬件资源（脚本头部 `<RESOURCE>Relay;KVM</RESOURCE>`），断电靠 Relay（继电器）控制，如果台架没有配置好断电设备，会在断电这一步直接超时/失败，需要先排除这类环境因素

---

### 5. `BaiduCase/SYS_KVM_SRIOVperfBaiduCase1.py` — 客户定制性能基准（注意脚本名的"坑"）

**一句话：** 按百度指定的一整套固定 FIO 参数组合（高QD顺序读写+随机读写混合、1QD小块随机读写）跑性能基准测试，全程用 `iostat` 记录磁盘状态，最后把每个用例的延迟/IOPS/带宽汇总打印。

**这个脚本最值得学的一点：** 文件名和所在目录都带 "SRIOV"，但读一遍代码会发现它**完全没有调用任何 VF/SR-IOV 相关的 API**（没有 `enableVF`、没有 `KVM.start_guest_with_imported_img`），脚本描述里也明确写着 `Test the card performance on Servers without VFs`。也就是说这是"**在 SR-IOV 项目里、但测试内容其实是不开VF时的整卡基准性能**"，作为其他 VF 性能用例（`BaiduCase2~11`，通常会对比"开VF后性能有没有明显下降"）的性能基线对照。

**给你的启示：** 光看脚本名字/所在目录判断测试内容是不够的，**一定要打开脚本读 `<DESCRIPTION>`/`<STEPS>` 或者实际代码**，尤其是客户定制类（`BaiduCase`/`AliCase`/`T3Case`等）脚本，命名规则可能不如公司内部脚本规范。

**关键步骤：**

```128:200:Samanea_Scripts/SysKVM/BaiduCase/SYS_KVM_SRIOVperfBaiduCase1.py
    def run(self):
        fioexe = FIO.FIO(testCase=self)
        self.dev = self.getDevInfo()
        # Step1: 起一个全程iostat记录
        fioexe.startIOStat(logPath=iostatOut, filtrate=False)

        # Step2: 顺序写2圈做precondition，让盘进入稳定状态
        fioexe.runFIO(mode="write", blockSize="128k", numjobs="1", iodepth="128", fillSize="100%",loops=2, ...)

        # Step3: 高QD场景——顺序读/写 + 4种随机读写混合比例，都记录iops/bw/latency曲线
        for caseName in self.highQDcaseList:
            mode, bs, qd, jobNum, runtime, ramptime, refillBuffer = caseName.split("_")
            fioexe.runFIO(mode=mode, ..., iopsLog=..., bwLog=..., latencyLog=...)

        # Step4: 1QD场景——小块随机读写(psync引擎，模拟单线程同步IO)
        for caseName in self.QD1caseList:
            fioexe.runFIO(mode=mode, ioengine=self.QD1ioEngine, ...)
        fioexe.stopIOStat()

        # Step5: 汇总每个用例的延迟/IOPS/带宽，打印到主日志
        for case in allCaseList:
            latency = self.systemCmd.sendSystemCmd(f"cat {self.logPath}/{case}.sum | grep ' lat ('", stdout=True)
            iopsAndBw = self.systemCmd.sendSystemCmd(f"cat {self.logPath}/{case}.sum | grep 'IOPS='", stdout=True)
```

`highQDcaseList`/`QD1caseList` 用一种"下划线拼接参数"的字符串编码方式定义每个测试用例（如 `"randrw50_4k_32_16_1200_60_1"` = 模式randrw50/块大小4k/QD32/16个job/跑1200秒/ramp60秒/开启refill_buffers），跑的时候再 `split("_")` 解析回参数——这是一种常见的"用简短字符串描述一整套 fio 参数组合"的写法，遇到类似风格的脚本时，理解这套编码规则就能看懂它到底测了哪些组合。

**Pass/Fail 判定：** 这个脚本本身**没有做性能达标与否的判定**（第201-233行的对比逻辑大段被注释掉了），它更像是一个"跑一遍、把数据记录下来"的性能基准采集脚本，真正的"是否达标"判断可能是人工看报告或者在更外层的脚本里做。**这提醒你：不是所有脚本 Pass 都代表"性能没问题"，要看它到底判断了什么。**

**如果它 fail 了：**
- 性能类脚本本身很少因为"判定不通过"而 Fail（因为很多判定逻辑被注释掉了），更多是 FIO 本身跑挂（`err≠0`）或者环境问题（`iostat`/`mkdir` 权限问题）
- 想看性能数据本身有没有问题，要去它生成的日志目录 `/tmp/{caseName}-{时间戳}/` 下人工看 `{case}.sum` 文件里的 IOPS/带宽/延迟，以及 `iostat-*.log`，而不是等它抛异常——**这类脚本 "Pass" 不代表性能达标，需要人工看数据**
- 如果要精确对比"开VF vs 不开VF"的性能差异，需要找到对应的 `BaiduCase2~11` 脚本，看它们是否复用了这里的 `highQDcaseList`/`QD1caseList` 定义做基线对比

---

## 推荐精读顺序

| 阶段 | 类别 | 建议脚本 | 为什么这么排 |
| --- | --- | --- | --- |
| 1 | VM基础操作 | `VmOperations` | 不涉及SR-IOV，先搞懂virsh基本操作和VM生命周期 |
| 2 | 整卡/分区直通 | `CardPartitionAsHostStorage`、`CardNameSpaceAsHostStorage`、`CardPartitionLVMAsHostStorage` | 理解"盘作为宿主存储"这条链路，还不涉及VF概念 |
| 3 | SR-IOV基础直通 | `Passthru1VFwith1nsToVM`、`PassthruCardBusToGuest`、`PassthruMultiVFBusToVM` | 引入VF概念，从最简单的"1个VF对1个VM"开始 |
| 4 | SR-IOV+共享/多NS | `PassthruVFwithSharedNStoVM`、`Passthru1VFwithMultiNsToVM` | 理解多VF共享Namespace、单VF挂多个NS的场景 |
| 5 | SR-IOV+断电/复位 | `Passthru1VFToVMwithHostSystemPF`、`Passthru1VFwithVMsystemPF`、`SRIOVMixReset` | 需要先补 [SystemPF相关概念](02_Debug排查手册.md)，是本目录最复杂的场景 |
| 6 | SR-IOV规格/升级 | `SRIOVWithMaxVF`、`SRIOVfwUpgrade`、`MaxPFAttachNsWithFio` | 大规格/固件升级场景，建议前面场景都理解后再看 |
| 7 | 长稳压力 | `SRIOVMixStressIO`（+ 它调用的 `StreeIOTest`）、`RandonPFAttachNsWithFileSystemFioVerify` | 综合场景，涉及多线程调度多VM跑多个子用例 |
| 8 | 客户定制性能基准 | `BaiduCase/SYS_KVM_SRIOVperfBaiduCase1` → 其余 `BaiduCase2~11` | 最后读，注意脚本名和实际测试内容可能不完全一致，需对比着看 |

---

## 小结：这个目录教会你什么

读完 `SysKVM` 之后，你应该已经能：
- 理解 SR-IOV 的基本概念（PF/VF、VI/VQ资源分配、VF Online/Offline）以及它们在框架里对应的 API（`enableVF`/`configMultiVF`/`setVFStatus`/`checkVFState`）
- 理解"直通"和"宿主存储"两种把盘给 VM 用的方式的区别
- 看懂"Host操作 + 登录VM验证"这种两层结构的测试脚本，知道 VM 内部的日志会被拷回 Host 的 `/samanlog/{caseName}/{vm_name}/`
- 理解 Samanea 框架的"断电续跑"机制（`cont` 字典 + `self.powerCycle` 标记）在更复杂场景下是怎么应用的
- 知道遇到"拿不到VM IP"、"VF切不出来"这类问题时，大概率是虚拟化环境配置问题而非产品bug，学会用 `virsh`/`lspci -vvs | grep VFs` 这类命令快速判断是哪一层出的问题
- 建立"光看脚本名不能完全信任，要读 `<DESCRIPTION>`/实际代码"的习惯，尤其是客户定制类脚本
