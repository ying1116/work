# `Samanea_Scripts/SysStandard/` 学习指南

## 这个目录测的是什么

`SysStandard` 专测 **Linux 标准存储设备身份标识属性**——`UUID`（本目录特指`/dev/disk/by-id/`下由udev生成的、基于Model+Serial号的持久化设备命名）、`WWID`（World Wide Identifier，`/sys/class/block/<dev>/wwid`这个内核sysfs属性文件里的值，以及它在`/dev/disk/by-id/`下对应的`nvme-<wwid>`软链接）、以及`/sys/block/`、`/sys/class/block/`这两套sysfs标准入口下暴露出来的设备属性文件，一共12个脚本。

和测盘"能不能正常读写"的目录不同，这个目录测的是**盘"是谁"这件事在各种操作后是否依然可信**。上层软件——多路径管理（multipath，同一块盘走多条物理链路时靠WWID去重、判断是不是同一块盘）、卷管理（LVM等靠UUID识别底层块设备）、容器/K8s存储插件、各类监控和资产管理系统——几乎都不会直接认`/dev/nvme0n1`这种"可变"的设备节点名（重启、加卡顺序变化都可能导致它变号），而是认UUID/WWID这类"号称永久不变"的身份标识。如果这些属性在**创建/删除命名空间、创建/删除分区、断电（PF）、重启、多卡插拔顺序变化**等操作前后发生了意外变化，上层软件就会"认错设备"——轻则挂载失败，重则多路径软件把两块不同的盘误判成同一块盘，或者监控系统把历史数据错记到了另一块盘头上。这类问题在盘本身IO功能完全正常的情况下也可能发生，而且往往只在特定操作序列下才复现，排查起来很隐蔽，因此这个目录的价值就是**系统性地把每一种"可能让身份标识产生歧义"的操作都跑一遍，确认身份标识始终和物理盘一一对应、且在各类扰动后保持稳定**。

## 前置概念：专属术语

| 术语 | 含义 |
| --- | --- |
| **UUID（本目录语境下：`/dev/disk/by-id/nvme-<Model>_<SerialNumber>`）** | 注意这个目录里"UUID"这个词用的是**udev命名习惯**，不是NVMe协议里严格意义上的`Namespace Identification Descriptor - UUID(Type 3)`。框架里的`self.getnvmeUUID()`方法（`Samanea_Lib/TestCase.py`）实际做的是`ls /dev/disk/by-id | grep 'nvme-<Model>_<SN>'`，也就是用**Identify Controller里的Model Number(MN)+Serial Number(SN)**拼出一个udev持久化命名，再确认这个命名在`/dev/disk/by-id/`下确实存在且能定位到对应的块设备节点——本质测的是"udev能否用盘的型号+序列号稳定生成同一个持久化设备名" |
| **WWID（World Wide Identifier）/ `/sys/class/block/<dev>/wwid`** | Linux内核nvme驱动为每个块设备生成的一个全局唯一标识字符串，通过`cat /sys/class/block/nvme0n1/wwid`可以直接读到，udev也会据此在`/dev/disk/by-id/`下生成一个`nvme-<wwid>`的软链接。多路径管理软件（如`multipath-tools`）主要靠这个值判断"两条不同的链路/不同的设备节点是不是同一块盘"，所以WWID比UUID命名更贴近工业界"World Wide"标识的原始语义 |
| **WWN（World Wide Name）** | 存储行业里更早、更通用的说法，指SCSI/FC/NVMe等协议里"全球唯一设备名"这一类标识的统称，WWID可以理解为Linux内核暴露WWN概念时使用的sysfs属性名。本目录脚本统一调用`wwid`这个sysfs文件名，读代码时不要被"WWN"和"WWID"两个词的细微差异搞混——在这些脚本的语境下可以视为同一件事 |
| **NGUID（Namespace Globally Unique Identifier）** | NVMe协议`Identify Namespace`数据结构里字节104~119的字段（可在`Samanea_Lib/SpecStruct.py`的`IdfyNS`类里看到`("nguid", c_uint8 * 16)`的定义），是NVMe规范里专门为命名空间设计的16字节全局唯一号。Linux内核nvme驱动在生成`wwid`sysfs属性时，会优先取这个字段（如果盘上报了非全零的NGUID）——本目录脚本不会直接去解析这16字节原始值，而是验证它"最终反映在sysfs `wwid`文件和`/dev/disk/by-id`软链接里的结果"是否正确、是否稳定 |
| **EUI64（IEEE Extended Unique Identifier）** | 同样是`Identify Namespace`结构里的字段，字节120~127（`("eui64", c_uint64)`），是IEEE分配的8字节扩展唯一标识，历史上比NGUID更早出现在NVMe规范里。内核在生成`wwid`时的优先级通常是"NS Identification Descriptor里的UUID类型 > NGUID > EUI64 > 兜底方案（用Vendor+Model+Serial+NSID拼出一个标识）"——理解这个优先级链条，有助于判断"为什么某些盘的wwid看起来是一串十六进制数，而另一些盘的wwid里能看到型号和序列号" |
| **`/sys/block/` vs `/sys/class/block/`（两套几乎等价的sysfs入口）** | 这两个目录都能看到系统里所有块设备（包括nvme盘），且都是指向`.../devices/pci.../nvme/nvmeX/nvmeXnY`这同一个真实设备节点的**软链接**——一个是从"设备树"视角（`/sys/block`），一个是从"class子系统"视角（`/sys/class/block`），二者应当互相一致。`SYSSD_SoftLinkOfSysBlockDevice.py`验证的正是这两套入口的软链接目标里携带的PCIe总线地址（`lspci`输出的bus:device.function格式）是否正确、一致 |
| **sysfs（`/sys`虚拟文件系统）** | Linux内核把设备/驱动/总线等内核对象以普通文件的形式暴露给用户空间的一套虚拟文件系统，`cat`一个sysfs文件本质上是触发内核对应的`show()`回调函数返回一段格式化文本，不是真的从磁盘读文件。`SYSSD_NoAffectIOCatSysBlockFiles.py`测试的正是"高频、循环地`cat`这些sysfs文件"这个动作本身，不应该给内核带来额外开销从而拖慢正常IO |
| **Model Number(MN) + Serial Number(SN)（udev命名的原始数据来源）** | 都来自`nvme id-ctrl`能查到的Identify Controller数据结构，`sn`字段是序列号、`mn`字段是型号。udev生成`/dev/disk/by-id/nvme-<MN>_<SN>`这个命名时直接拼接这两个字段（脚本里能看到对空格做`replace(" ", "")`/`replace(" ", "_")`处理，因为MN/SN字段本身可能带尾随空格） |
| **身份标识的"稳定性"验证范式（本目录核心）** | 贯穿本目录几乎所有脚本的统一测试思路：**先确认身份标识（UUID/WWID）能正确对应到物理盘 → 执行一次可能引发身份错乱的操作（创建/删除NS、创建/删除分区、断电PF、重启、多卡场景）→ 再次确认身份标识不变或按预期规则变化 → 用这个标识去挂载、跑FIO写入+md5校验、再挂载读回校验**，形成一个完整的"身份可信+数据可信"闭环验证 |

---

## 子分类

| 分类 | 特征 | 核心测试意图 | 代表脚本 |
| --- | --- | --- | --- |
| 1. UUID单卡基础一致性 | `SYSSD_UUID_SingleCardRandPartitionMount`、`SYSSD_UUID_SingleCardWithPFValidate` | 验证UUID能正确对应Model+SN，且在随机分区挂载、断电（PF）后依然稳定，配合FIO+md5校验数据完整性 | `SYSSD_UUID_SingleCardWithPFValidate.py` |
| 2. UUID多命名空间场景 | `SYSSD_UUID_SingleCardWithMultiNSValidate` | 验证反复创建/删除随机数量命名空间时，UUID软链接始终只指向"当前最大NSID"的命名空间，且每个NS挂载后数据读写正确 | `SYSSD_UUID_SingleCardWithMultiNSValidate.py` |
| 3. UUID多卡/重启/断电场景 | `SYSSD_UUID_MultiCardWithRebootValidate`、`SYSSD_UUID_MultiCardRandPartWithPFValidate` | 验证多张卡同时存在时各自UUID不串号，且重启/断电后所有卡的UUID都能正确恢复 | `SYSSD_UUID_MultiCardWithRebootValidate.py` |
| 4. WWID单卡基础一致性 | `SYSSD_WWID_SingleCardRandPartitionMount`、`SYSSD_WWID_SingleCardWithPFValidate` | 验证`/sys/class/block/.../wwid`与`/dev/disk/by-id/`下的WWID软链接互相对应，随机分区挂载和断电后依然稳定 | `SYSSD_WWID_SingleCardWithPFValidate.py` |
| 5. WWID多命名空间场景 | `SYSSD_WWID_SingleCardWithMultiNSValidate` | 与UUID多命名空间场景思路一致，验证每个命名空间各自的`wwid`sysfs值和对应软链接在NS反复创建删除后正确 | `SYSSD_WWID_SingleCardWithMultiNSValidate.py` |
| 6. WWID多卡/重启/断电场景 | `SYSSD_WWID_MultiCardWithRebootValidate`、`SYSSD_WWID_MultiCardRandPartWithPFValidate` | 验证多卡场景下各卡WWID互不干扰，且断电/重启后能正确恢复挂载与数据校验 | `SYSSD_WWID_MultiCardWithRebootValidate.py` |
| 7. sysfs属性健壮性/软链接正确性 | `SYSSD_NoAffectIOCatSysBlockFiles`、`SYSSD_SoftLinkOfSysBlockDevice` | 验证高频读取sysfs属性文件不影响后台正常IO性能，`/sys/block`与`/sys/class/block`两套软链接携带的PCIe总线信息正确一致 | `SYSSD_SoftLinkOfSysBlockDevice.py` |

---

## 5 个代表脚本精读

### 1. `SYSSD_UUID_SingleCardWithPFValidate.py` — UUID基础一致性 + 断电稳定性（建议第一个读）

**一句话：** 先确认盘的UUID（`/dev/disk/by-id/nvme-<Model>_<SN>`）能正确解析出来，用它挂载文件系统、跑一次FIO写入+md5校验，然后发起一次断电（PF），断电恢复后重新用**同一个UUID**挂载、跑读校验，确认UUID在断电前后没有变化、且数据完整——这是理解本目录"身份标识稳定性验证范式"最直接的入口。

**关键步骤：**

```146:154:Samanea_Scripts/SysStandard/SYSSD_UUID_SingleCardWithPFValidate.py
            # Step 1: Check nvme card UUID is corresponding with Model-SN number
            self.stepStart()
            self.nvmeUUID = self.getnvmeUUID(self.uuidRoot, self.nvmeModel, self.nvmeSN)
            if self.nvmeUUID is None:
                raise SamaneaError.CompareError("nvme UUID check failed!")
            else:
                self.logger.info("nvme card UUID {} is corresponding with Model {} + SN number {}".format(self.nvmeUUID, self.nvmeModel, self.nvmeSN))
            self.stepEnd()

            # Step 2: Mount with UUID
```

断电前后的上下文（`cont`字典）会把当前的`nvmeUUID`一起保存下来，断电恢复后取回并继续用它去重新挂载：

```184:208:Samanea_Scripts/SysStandard/SYSSD_UUID_SingleCardWithPFValidate.py
            # Step 4: PF the system
            self.stepStart()
            if self.powerCycle == 1:
                label.begin
                print("start label begin")
                goto.end
                label.end
            if self.powerCycle != 1:
                cont = {
                    "loop": testLoop,
                    "insideStepId": self.insideStepId,
                    "nvmeUUID": self.nvmeUUID,
                    "startTime": self.startTime.strftime("%Y-%m-%d %H:%M:%S.%f")
                }
                self.systemCmd.sendSystemCmd("sudo sync", showLog=True)
                self.pcexe.powerCycle(cont=cont)
            else:
                cont = self.pcexe.powerCycle(getContFlag=self.powerCycle)
                testLoop = cont["loop"]
                self.powerCycle = None
                self.insideStepId, self.nvmeUUID, self.startTime = \
                    cont["insideStepId"], cont["nvmeUUID"], \
                    datetime.datetime.strptime(cont["startTime"], "%Y-%m-%d %H:%M:%S.%f")
                self.logger.info("Continue to run case {}.py after system PF. Loop: {}".format(
                    self.__class__.__name__, testLoop))
```

**关键设计点：** 这里的`goto`/`label`结构和`cont`字典的用法，是断电测试框架的标准写法（回顾[SystemPF学习指南](06_SystemPF_学习指南.md)），断电后脚本进程会重新启动，靠`cont`把断电前记录的`nvmeUUID`带回来，而不是重新计算——这本身就隐含了一个假设："断电不应该改变UUID"，如果这个假设不成立，后面重新挂载这一步就会直接失败，等价于提前暴露了问题。

**调用的命令/API：** `self.getnvmeUUID()`（内部`ls /dev/disk/by-id | grep 'nvme-<Model>_<SN>'`）；`self.mountDevice()`（挂载）；`self.fioexe.runFIO(verify="md5")`；`self.pcexe.powerCycle()`（断电/恢复，回顾[SystemPF学习指南](06_SystemPF_学习指南.md)）。

**Pass/Fail 判定：** UUID解析为空（`nvmeUUID is None`）判失败；断电恢复后60秒内UUID对应的设备节点在`/dev/disk/by-id/`下未重新出现判失败（`CaseFail("After 60s the ... still not appear")`）；FIO读校验md5不一致判失败。

**如果它 fail 了：**
- 现场执行`ls /dev/disk/by-id/ | grep nvme`，人眼确认盘的UUID条目是否存在、命名是否符合`nvme-<Model>_<SN>`的格式，再执行`nvme id-ctrl <dev> | grep -E 'mn |sn '`核对型号和序列号是否与预期一致——常见问题是SN/MN字段里有额外空格没被正确trim
- 如果断电前UUID正常、断电后消失，先执行`nvme list`确认设备节点本身是否正常枚举回来了，如果连`/dev/nvme0n1`都没有，问题在驱动枚举层面，需要结合[SystemPF学习指南](06_SystemPF_学习指南.md)排查，不是UUID本身的问题
- 如果设备节点枚举正常但UUID条目没生成，检查udev服务是否正常运行（`systemctl status udev`/`udevadm trigger`手动触发一次），也可能是udev规则文件缺失或损坏
- 确认是否是文件系统层面的问题：`mount | grep nvme`看挂载点状态，`dmesg | tail -50`看是否有文件系统损坏相关的报错，这类问题会导致UUID本身没问题但挂载失败

---

### 2. `SYSSD_UUID_SingleCardWithMultiNSValidate.py` — 多命名空间场景下的UUID归属规则

**一句话：** 先删除盘上原有命名空间，随机创建1~5个新命名空间，验证**只有当前最大NSID对应的命名空间**会在`/dev/disk/by-id/`下拿到不带后缀的UUID条目；然后从最大NSID往1开始逐个挂载写入+校验+detach，再全部attach回来复测一遍读校验，最后清理并恢复到原始单命名空间状态——这是"身份标识在多命名空间场景下该归属给哪个NS"这一反直觉规则的最直接体现。

**关键步骤：**

```164:196:Samanea_Scripts/SysStandard/SYSSD_UUID_SingleCardWithMultiNSValidate.py
            # Step 4: Create random namespaces for nvme card, Only the largest-id namespace uuid shown in dev/disk/by-id
            self.stepStart()
            namespaceCnt = random.randint(1,5)
            self.logger.info("Create %i namespaces in Loop %i"%(namespaceCnt, testLoop))
            if int(origSS) == 512:
                flbas = 0
                nsze = ((int(origNsze) // namespaceCnt)// 8) * 8  # requre 4k align, and original nsze id is in 512-Byte sector
                ncap = ((int(origNcap) // namespaceCnt)// 8) * 8
            else:
                flbas = 1
                nsze = (int(origNsze) // namespaceCnt)  # requre 4k align, and original nsze id is in 512-Byte sector
                ncap = (int(origNcap) // namespaceCnt)

            nsze,ncap = self.NS.nsSizeAlign(beforeSize=nsze, beforeCap=ncap)
            for i in range(1, namespaceCnt+1):
                self.NS.createNSUpdata(devNum=nvmeDev, nsze=nsze, ncap=ncap, flbas=flbas, dps=0, nmic=0)
                self.NS.attachNS(devNum=nvmeDev, nsid=i)
                # cmd = f"sudo nvme create-ns /dev/nvme{self.devNum} -s {nsze} -c {ncap} -b {origSS} -d 0 -m 0"

                # self.systemCmd.sendSystemCmd(cmd, showLog=True)
                # cmd = f"sudo nvme attach-ns /dev/nvme{self.devNum} --namespace-id={i} --controllers={ctrlID}"

                # self.systemCmd.sendSystemCmd(cmd, showLog=True)
            cmd = f"sudo nvme reset {nvmeDev}"
            self.systemCmd.sendSystemCmd(cmd, showLog=True)
            time.sleep(5)
            # Check all namespaces are shown in nvme list output
            self.logger.info(f"{namespaceCnt} namespaces are created, use nvme list to check result")

            cmd = "sudo nvme list 2>/dev/null | grep %s | wc -l" %nvmeDev
            listNSnumber = self.systemCmd.sendSystemCmd(cmd, stdout=True).strip()
            self.logger.info(f"{listNSnumber} namespaces are shown with nvme list ")
            if int(listNSnumber) !=namespaceCnt:
                 raise SamaneaError.CompareError("nvme namespaces are not created as design")          
```

**关键设计点：** 注意`self.NS.createNSUpdata()`/`self.NS.attachNS()`/`self.NS.delNS()`这几个命名空间操作方法已经在[SysNamespace学习指南](11_SysNamespace_学习指南.md)里详细精读过，这里是把它们和身份标识测试结合起来的一个具体应用——每次创建/attach一个新NS之后都跟一次`nvme reset`，这是因为NVMe驱动通常需要一次控制器复位才会重新扫描并暴露新的命名空间块设备节点，如果漏了这一步，后面找UUID会直接找不到，容易被误判成"UUID功能有问题"而不是"忘了reset"。

**调用的命令/API：** `self.NS.createNSUpdata()`/`self.NS.attachNS()`/`self.NS.delNS()`（回顾[SysNamespace学习指南](11_SysNamespace_学习指南.md)）；`sudo nvme reset <ctrl>`；`sudo nvme list | grep <dev> | wc -l`；`self.getnvmeUUID()`；`self.fioexe.runFIO(verify="md5")`。

**Pass/Fail 判定：** 创建后`nvme list`里实际显示的命名空间数量与预期`namespaceCnt`不一致判失败；任一命名空间挂载后FIO读写校验失败判失败；60秒内预期的UUID/命名空间设备节点未出现判失败。

**如果它 fail 了：**
- 先执行`sudo nvme list-ns <ctrl_dev>`确认控制器视角下实际存在哪些NSID，和脚本预期创建的数量核对，如果数量不对，问题出在命名空间创建/attach这一步，不是身份标识层面的问题
- 执行`sudo nvme list`和`ls /dev/nvme*`，确认块设备节点`nvmeXnY`是否都已经枚举出来——如果NS已创建但设备节点没出现，通常是`nvme reset`没有触发成功或还没扫描完，可以再手动`sudo nvme reset <ctrl_dev>`后重试
- 执行`ls /dev/disk/by-id/ | grep nvme`，确认当前到底哪个NSID拿到了UUID条目，和脚本注释里"Only the largest-id namespace uuid shown"这条规则对比，如果归属的NSID不对，值得先确认这是不是udev版本差异导致的命名规则变化
- 如果是md5校验失败而不是UUID本身缺失，现场检查对应NS的`nsze`/`ncap`容量对齐计算是否正确（`sudo nvme id-ns <ctrl_dev> -n <nsid>`核对`nsze`/`ncap`字段），容量算错可能导致写入越界或FIO文件填不满预期大小

---

### 3. `SYSSD_WWID_MultiCardWithRebootValidate.py` — 多卡场景下WWID的重启稳定性

**一句话：** 先对每一张卡分别核对`/sys/class/block/<dev>/wwid`的值和`/dev/disk/by-id/`下对应软链接是否一致，再给每张卡各自创建10个分区并用WWID分别挂载、跑FIO写入+md5校验，然后整机重启，重启恢复后依次重新挂载每个分区、跑读校验，确认多卡同时存在时WWID互不串号、且重启前后保持不变。

**关键步骤：**

```152:164:Samanea_Scripts/SysStandard/SYSSD_WWID_MultiCardWithRebootValidate.py
                # Step 1: Check all nvme cards WWID are corresponding between /dev/disk/by-id/ and /sys/class/block/[dev_name]/wwid
                self.stepStart()
                WWIDList = []
                for dev in self.devList:                
                    devWWID=self.getWWID(dev=dev.split("/")[-1])
                    cmdline = "ls %s | grep 'nvme-%s'"%(self.wwidRoot, devWWID)
                    nvmeWWID = self.systemCmd.sendSystemCmd(cmdline, stdout=True).rstrip()
                    WWIDList.append(nvmeWWID)
                    if nvmeWWID is None:
                        raise SamaneaError.CompareError("nvme WWID check failed!")
                    else:
                        self.logger.info("{} is corresponding with device {}".format(nvmeWWID, dev))
                self.stepEnd()
```

重启前，脚本把当前所有挂载点列表存进`cont`字典，重启后进程重新启动时靠这份`cont`恢复现场（这段整机重启的实现同样遵循[SystemPF学习指南](06_SystemPF_学习指南.md)里介绍的"powerType=4即Reboot模式"的标准范式）：

```202:210:Samanea_Scripts/SysStandard/SYSSD_WWID_MultiCardWithRebootValidate.py
                # Step 4: Reboot the system
                self.stepStart()
                cont = {
                    "loop": testLoop,
                    "startTime": self.startTime.strftime("%Y-%m-%d %H:%M:%S.%f"),
                    "mountPointList": " ".join(mountPointList)
                }
                self.systemCmd.sendSystemCmd("sudo sync", showLog=True)
                self.pcexe.powerCycle(cont=cont)
```

**关键设计点：** 这里`WWIDList`是按`self.devList`的顺序依次收集的，配合脚本头部`<RESOURCE> Multi-Cards</RESOURCE>`、`<COMMENT>At least 2 pics</COMMENT>`可以看出这个脚本要求测试环境至少插2张卡——多卡场景下最容易暴露的问题是**WWID/UUID"串号"**：比如两张卡的WWID解析出来是同一个值，或者重启后设备节点重新枚举时顺序变了导致`devList`里第i个元素对应的物理卡和上一轮不是同一张，这类问题单卡场景是测不出来的。

**调用的命令/API：** `cat /sys/class/block/<dev>/wwid`（`self.getWWID()`封装）；`ls /dev/disk/by-id | grep nvme-<wwid>`；`self.mkPart()`/`self.mountDevice()`（回顾[SysFileSystem学习指南](15_SysFileSystem_学习指南.md)）；`self.pcexe.powerCycle()`（Reboot模式）。

**Pass/Fail 判定：** 任一张卡的WWID在`/dev/disk/by-id/`下找不到对应软链接（`nvmeWWID is None`）判失败；重启后60秒内某个分区对应的WWID条目未重新出现判失败；FIO读校验md5不一致判失败。

**如果它 fail 了：**
- 先现场对每张卡分别执行`cat /sys/class/block/nvme0n1/wwid`、`cat /sys/class/block/nvme1n1/wwid`……逐一记录，确认是否有两张卡的WWID值完全相同（"串号"），如果相同，这是需要立即上报的严重问题，说明WWID生成逻辑本身出了故障
- 执行`ls /dev/disk/by-id/ | grep nvme`把所有卡的by-id条目列出来，和脚本记录的`WWIDList`逐一核对顺序、内容是否吻合
- 如果是重启后找不到设备，先执行`nvme list`确认重启后所有卡是否都正常枚举、PCIe总线号是否和重启前一致（可结合`lspci | grep -i nvme`），重启后总线号发生变化是多卡环境里比较常见的一类环境问题，不一定是WWID本身的bug
- 记录清楚具体是哪一张卡（哪个PCIe地址）、第几次重启循环开始出现问题，多卡场景的问题往往具有偶发性，需要结合循环次数判断是否和某种资源累积（如未完全释放的挂载点）有关

---

### 4. `SYSSD_NoAffectIOCatSysBlockFiles.py` — sysfs属性读取不应拖累正常IO

**一句话：** 后台先跑一个长时间的混合读写FIO任务，前台循环遍历`/sys/class/block/<dev>/`目录下所有文件和子目录并逐个`cat`（跳过软链接），每轮之间休眠60秒，重复100轮，最后确认后台FIO任务全程正常跑完、没有因为前台频繁读sysfs而受影响或报错。

**关键步骤：**

```108:137:Samanea_Scripts/SysStandard/SYSSD_NoAffectIOCatSysBlockFiles.py
        checkBackgroudFIOResultList = []
        for mode in self.modeList:
            fioOutput = "fioTest-%s"%mode
            checkBackgroudFIOResultList += [fioOutput+".sum"]
            fioexe.runFIO(mode=mode, numjobs=self.numjobs, blockSize=self.bs, iodepth=qd, fillSize=self.filesize, rwmixread=self.rwmixread,
                                output=fioOutput, background=True, runTime=self.runtime)

        #cat all sysfile
        for x in range(1, self.testLoops + 1):
            self.logger.info("running read sys block files loops: #{}".format(x))
            y = self.systemCmd.sendSystemCmd("ls %s "%self.sysBlockFilePath, stdout=True, showLog=True).strip().split('\n')
            for z in y:
                path_z = "%s/%s"%(self.sysBlockFilePath, z)
                if os.path.islink(path_z):
                    self.logger.info("********folder {} is softlink, skip".format(path_z))
                elif os.path.isdir(path_z):
                    self.logger.info("***********is folder {}".format(path_z))
                    tmp_n = self.systemCmd.sendSystemCmd("ls %s "%path_z, stdout=True, showLog=True).strip().split('\n')                   
                    for a in tmp_n:
                        path_a = "%s/%s"%(path_z, a)
                        if os.path.isfile(path_a):
                            cmdline = "cat %s"%path_a
                            self.systemCmd.sendSystemCmd(cmdline, showLog=True, raiseFlag=False)
                elif os.path.isfile(path_z):
                    self.logger.info("is file {}".format(path_z))
                    cmdline = "cat %s"%path_z
                    self.systemCmd.sendSystemCmd(cmdline, showLog=True, raiseFlag=False)
            time.sleep(self.sleepTime)

        self.checkFIOProcess()
```

**关键设计点：** 遍历逻辑只下潜一层子目录（`path_z`是一级子项，`path_a`是二级子项，二级子项如果还是目录就不再往下递归了），且遇到软链接直接跳过不`cat`——因为`/sys/class/block/<dev>/`下有些子目录本身是指向别处（如`device`）的软链接，`cat`一个目录或者跟着软链接走会有不可预期的行为，脚本这里选择用`raiseFlag=False`让单个`cat`失败不中断整个循环（因为sysfs里也存在"只写"或权限受限的属性文件，`cat`会正常报错，这不代表bug）。**这个"允许单点失败但不中断整体循环"的写法值得注意**：本脚本的重点是"读sysfs是否拖累IO"，不是"每个sysfs文件是否都能被cat"，读代码时不要把这里的"没有对cat失败做硬性判断"误认为是脚本的疏漏。

**调用的命令/API：** `self.fioexe.runFIO(background=True)`（后台混合读写，回顾[SysFIO学习指南](03_SysFIO_学习指南.md)）；`ls`/`cat` 遍历`/sys/class/block/<dev>/`下的所有属性文件；`self.checkFIOProcess()`（轮询确认后台FIO进程结束）；`self.checkSatus()`（校验FIO Sum文件里记录的结果无错误）。

**Pass/Fail 判定：** 后台FIO任务在预期时间内没有正常结束（`checkFIOProcess`里超时10小时未退出）判失败；`self.checkSatus()`解析FIO Sum文件发现有错误（IO Error/校验失败等）判失败。

**如果它 fail 了：**
- 先看后台FIO的`.sum`文件和日志，确认失败的具体性质是"IO本身出错"还是"FIO进程卡住没退出"——如果是IO出错，说明问题很可能和"高频读sysfs是否影响了正常数据通路"直接相关，属于高优先级问题
- 现场手动开一个后台FIO压力，另开一个终端循环执行`cat /sys/class/block/<dev>/queue/*`、`cat /sys/class/block/<dev>/stat`等高频属性文件，观察FIO的延迟/吞吐是否有明显抖动，复现问题的同时也能定位是哪个具体的sysfs属性文件读取开销异常大
- 用`ls /sys/class/block/<dev>/`列出当前实际的属性文件清单，和脚本运行时的日志输出对比，确认是不是某个新增的sysfs文件本身有性能问题（例如某些统计类属性内部实现复杂，读取会加锁或触发额外的硬件查询）
- 如果是脚本进程本身长时间无响应（而非FIO卡住），检查是不是某个`cat`命令因为对应内核对象状态异常而"hang"住了，可以用`ps -ef | grep cat`结合`cat /proc/<pid>/stack`（如果权限允许）看具体卡在哪个系统调用上

---

### 5. `SYSSD_SoftLinkOfSysBlockDevice.py` — `/sys/block`与`/sys/class/block`软链接的PCIe信息一致性

**一句话：** 先用`lspci`按ScaleFlux的Vendor ID枚举出机器上所有卡的PCIe总线地址，再分别检查`/sys/block/`和`/sys/class/block/`下每张卡对应的软链接，确认软链接指向的真实路径里包含的PCIe总线地址（`ls -l`输出路径里的倒数第4段）确实和`lspci`枚举出来的地址匹配——这是本目录里代码量最小、但逻辑上最"底层"的一个脚本，验证的是sysfs最基础的软链接拓扑关系。

**关键步骤：**

```99:114:Samanea_Scripts/SysStandard/SYSSD_SoftLinkOfSysBlockDevice.py
        for file in self.sysBlock:
            for devInfo in self.devList:
                devInfo=devInfo.split("/")[-1]
                cmdline = "ls -l {} | grep {}".format(file, devInfo)
                sysBlockList = self.systemCmd.sendSystemCmd(cmdline, stdout=True, showLog=True).strip()
                self.logger.info("sysBlockList:{}".format(sysBlockList))
                tmp = sysBlockList.split('/')
                self.logger.info("get pcie bus info from softlink of {} is {}".format(file, tmp[-4]))
                for pcieInfo in pcieList:
                    if pcieInfo in tmp[-4]:
                        self.logger.info("bus info from lspci is {}".format(pcieInfo))
                        self.logger.info("softlink is correct and including pcie bus information")
                        break
                else:
                    self.logger.error("NOT match from {} softlink".format(file))
                    raise SamaneaError.CaseFail("Case Fail!")
```

**关键设计点：** 脚本头部注释里直接贴了`ls /sys/block/ -l`和`ls /sys/class/block -l`两条命令的真实输出样例（`nvme0n1 -> ../devices/pci0000:00/.../0000:05:00.0/nvme/nvme0/nvme0n1`），这提示我们读这类"验证sysfs拓扑"的脚本时，**先在真实机器上手动跑一遍脚本要检查的命令、把输出格式吃透**，比单纯看解析代码（`tmp[-4]`这种按固定下标切字符串的写法）更容易理解脚本到底在验证什么，也更容易判断这份解析逻辑在不同内核版本/不同PCIe拓扑深度下是否还适用。

**调用的命令/API：** `sudo lspci -d <VendorID>: | awk '{print $1}'`（枚举PCIe总线地址）；`ls -l /sys/block | grep <dev>`；`ls -l /sys/class/block | grep <dev>`（`self.getDevInfo()`/`self.getDevices()`获取当前测试设备列表）。

**Pass/Fail 判定：** 机器上一张卡都没枚举到（`cardNum == 0`）判失败；`/sys/block`或`/sys/class/block`任一软链接路径里的PCIe总线地址段和`lspci`枚举出来的地址都不匹配（`for...else`分支触发）判失败。

**如果它 fail 了：**
- 现场执行`sudo lspci -d <VendorID>: `确认能不能正常枚举出卡，如果这一步就是空的，说明卡本身在PCIe层面没有被系统识别，问题不在sysfs软链接层面，要先排查硬件插槽/BIOS/PCIe链路
- 分别执行`ls -l /sys/block/ | grep nvme`和`ls -l /sys/class/block/ | grep nvme`，人眼比对两条输出里的完整路径，确认PCIe总线地址段（形如`0000:05:00.0`）在两套入口下是否一致，如果不一致这是内核sysfs拓扑本身的异常，比较少见但优先级很高
- 检查`tmp[-4]`这个固定下标切分逻辑是否仍然适用——如果内核版本升级后设备路径深度发生变化（比如多加了一层bridge设备），会导致按固定下标取出来的字符串根本不是总线地址，此时看起来像"不匹配"但实际是脚本解析逻辑需要适配，而不是sysfs本身有问题，可以用`readlink -f /sys/block/<dev>`打印完整真实路径来确认当前路径深度
- 如果是多卡环境下只有部分卡失败，重点检查失败的那几张卡是否插在某个特定的PCIe switch/背板插槽上，这类问题有时和特定硬件拓扑下总线地址的表示方式有关

---

## 推荐精读顺序

| 阶段 | 类别 | 建议脚本 | 为什么这么排 |
| --- | --- | --- | --- |
| 1 | UUID单卡基础 | `SYSSD_UUID_SingleCardWithPFValidate.py` | 先吃透"确认身份标识→执行扰动操作→再次确认标识不变"这套本目录最核心的标准范式，同时熟悉断电测试的`cont`续跑机制 |
| 2 | WWID单卡基础 | `SYSSD_WWID_SingleCardWithPFValidate.py` | 对照第1步，理解UUID和WWID两套身份标识在测试写法上几乎一一对应，同时体会二者概念上的差异（udev命名 vs 内核sysfs属性） |
| 3 | 多命名空间场景 | `SYSSD_UUID_SingleCardWithMultiNSValidate.py` | 学习"身份标识在多命名空间场景下该归属给哪个NS"这条反直觉规则，同时复习[SysNamespace](11_SysNamespace_学习指南.md)里的命名空间操作方法 |
| 4 | 多卡/重启场景 | `SYSSD_WWID_MultiCardWithRebootValidate.py` | 理解多卡场景下特有的"串号"风险，以及Reboot模式测试的标准写法（回顾[SystemPF](06_SystemPF_学习指南.md)） |
| 5 | sysfs健壮性与拓扑 | `SYSSD_NoAffectIOCatSysBlockFiles.py`、`SYSSD_SoftLinkOfSysBlockDevice.py` | 收尾，跳出"身份标识"本身，理解sysfs作为一套通用机制在高频读取下的健壮性要求，以及`/sys/block`与`/sys/class/block`两套入口的底层拓扑关系 |

---

## 小结：这个目录教会你什么

读完 `SysStandard` 之后，你应该已经能：
- 理解为什么UUID/WWID这类标准化身份标识很重要——上层软件（多路径管理、卷管理、监控/资产系统）依赖它们稳定唯一地识别设备，一旦在某些操作后发生意外变化，会导致上层软件"认错设备"，这类问题往往和盘本身的IO功能是否正常无关，排查隐蔽性很高
- 分清本目录里"UUID"（udev基于Model+SN生成的`/dev/disk/by-id`命名）和"WWID"（内核`wwid`sysfs属性及其对应的by-id软链接）这两个概念的具体含义和获取方式，不要和NVMe协议里更底层的NGUID/EUI64/Identification Descriptor UUID三种命名空间标识符混为一谈——本目录测的是Linux暴露出来的"派生结果"，不是直接解析这些协议字段的原始字节
- 掌握"确认身份标识 → 执行一次可能引发身份错乱的操作（创建/删除NS、分区、断电、重启、多卡）→ 再次确认标识稳定 → 用标识挂载并跑FIO+md5校验数据"这套贯穿本目录的标准测试范式
- 认识到多命名空间场景下身份标识的归属规则（比如"只有最大NSID的NS能拿到UUID/WWID条目"）是由udev/内核的具体实现决定的，不能凭直觉猜测，需要以代码里的`<STEPS>`注释和实际sysfs/`by-id`输出为准
- 理解多卡场景下特有的"标识串号"风险——两张不同的物理卡如果被系统误判出相同的UUID/WWID，是需要立即高优上报的严重问题，这是单卡测试完全覆盖不到的一类问题
- 掌握sysfs（`/sys`虚拟文件系统）的基本工作原理，理解"高频读取sysfs属性文件"这个看似无害的动作，也需要专门验证它不会拖累正常IO性能
- 巩固你自己以后现场排查身份标识类问题最常用的一批命令：`ls /dev/disk/by-id/`、`cat /sys/class/block/<dev>/wwid`、`ls -l /sys/block/`、`nvme id-ctrl`/`nvme id-ns`/`nvme list`/`nvme list-ns`，以及`lspci`核对PCIe总线地址
