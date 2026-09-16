# `Samanea_Scripts/SysOCP/` 学习指南

## 这个目录测的是什么

`SysOCP` 专测 **OCP（Open Compute Project，开放计算项目）Datacenter NVMe SSD Specification** 的合规性要求，19个脚本，命名前缀统一为`SYS_OCP_`。和`SysTCG`、`SysSanitize`这类"NVMe标准规范"目录不同，OCP不是NVMe协议本身的一部分，而是Meta/Microsoft/Google等云计算大厂联合制定的一套**数据中心SSD附加规范**——目的是让不同厂商（三星、SK海力士、ScaleFlux…）生产的企业级SSD，都必须暴露同一套Log Page/字段/行为，这样大厂自己的统一监控/诊断平台就能用同一份采集脚本管理成千上万块来自不同供应商的盘，而不需要为每个厂商单独适配。

具体来说，这套规范主要新增/规定了三块内容，也正好对应本目录三大类脚本：

1. **Telemetry Log（Get Log Page 0x07/0x08）扩展**：在NVMe标准的Telemetry Host/Controller-Initiated Log基础上，OCP规定了Data Area 1里必须包含哪些**统计字段**（如GC Writes、Wear Leveling Writes、Active Namespaces等）和哪些**Debug Event FIFO**（启动、重置、温度等事件历史）。
2. **SMART / Health Information Extended Log（Log ID 0xC0）**：OCP在NVMe标准SMART Log之外新增的一个私有Log Page，暴露一批标准SMART里没有的健康/调试字段（如PCIe链路重训练次数、未对齐IO计数、物理介质写入/读取总量等）。
3. **Latency Monitor Log（Log ID 0xC3）**：一套按延迟区间分桶统计的直方图机制，用于长期观测IO延迟分布，是OCP规范里"性能可观测性"的核心特性。

学习这个目录，本质上是在学习"云计算大客户为了能大规模、标准化地运维SSD，到底要求盘暴露哪些信息，以及ScaleFlux是怎么在自己的固件里实现这套规范并验证的"。

## 前置概念：OCP规范专属术语

| 术语 | 含义 |
| --- | --- |
| **Telemetry Host/Controller-Initiated Log（Get Log Page 0x07 / 0x08）** | NVMe标准里本来就有的"遥测日志"，Host-Initiated（logid=7，主机主动请求生成）和Controller-Initiated（logid=8，控制器自主生成，通常伴随异常事件）两种触发方式共用同一套数据格式。OCP规范在这个日志的**Data Area 1**里规定了具体必须包含哪些统计字段和事件记录，本目录大部分脚本都是围绕Data Area 1里的内容做验证，封装类是`SpecStruct.TelemetryLog`，代码里通过`hostGenerate`参数区分走0x07还是0x08 |
| **Data Area 1 Statistics（统计字段区）** | Telemetry Log Data Area 1里的一块区域，按"Identifier"编号存放一批实时/累计统计值，例如`Outstanding Admin Commands`、`Host Write Bandwidth`/`GC Write Bandwidth`、`Active Namespaces`、`Internal Write/Read Queue Depth`、`Current NVMe/DSSD Power State`、`GC Writes`/`Wear Leveling Writes`/`Read Disturb Writes`等（完整列表见`SpecStruct.TelemetryLog.stats_ocp_str`）。`getStatistic()`方法负责解析这块区域，返回一个"字段名→数值"的字典 |
| **Data Area 1 Event FIFO（事件调试日志）** | Data Area 1里另一块区域，按fifo编号（fifo1~fifo8）分别记录不同类别的调试事件历史，例如fifo1 Timestamp Debug Event、fifo2 PCIe Debug Event、fifo3 NVMe Debug Event、fifo4 Reset Debug Event、fifo5 Boot Sequence Debug Event、fifo7 Temperature Debug Event等。每个fifo条目最多32条，采用**环形覆盖**方式（超过32条后新事件覆盖最老的），每条记录都包含`EntryNum`（累计计数）、`EvtTime`（事件时间戳）、`Identifier`（具体事件类型编码）三件套，`checkFifo()`方法负责解析出这三组值 |
| **SMART / Health Information Extended Log（Log ID 0xC0）** | OCP新增的一个私有SMART扩展Log Page，在NVMe标准SMART Log之外补充了一批数据中心运维需要的字段，比如`physical_media_units_written`/`physical_media_units_read`（物理介质写入/读取总量）、`unaligned_io`（未对齐IO计数）、`plp_start_count`（PLP断电保护启动次数）、`pcie_link_retraining_count`（PCIe链路重训练次数）、`refresh_counts`（数据刷新计数）、以及一批"应该保持规范固定值"的版本/GUID字段（`dssd_specification_version`、`log_page_version`、`log_page_guid`）。封装类是`SpecStruct.SmartLogExtendedC0` |
| **Latency Monitor Log（Log ID 0xC3）+ Set Feature（FID 0xC5）** | OCP定义的延迟直方图统计机制：分别设置4档延迟阈值（ActiveThrdA~D），控制器持续把IO延迟按落入哪个阈值区间计入对应的"桶"（Bucket）。有**Active Bucket**（当前正在累积的桶）和**Static Bucket**（到达`ActiveBucketTimerThrd`设定的时间后，Active Bucket的数据会转存成Static Bucket，类似"当前窗口"和"上一个窗口"的关系）两组桶，`SpecStruct.LatMonitorForApple`是封装类。可以和[16_SysNvmeCli指南](16_SysNvmeCli_学习指南.md)学过的Slow IO对比理解：**Slow IO是"单次超阈值事件记录"（明细日志），Latency Monitor是"按固定区间做延迟直方图统计"（汇总统计）**，两者解决的是"哪一次IO慢"和"整体延迟分布长什么样"这两个不同粒度的问题 |
| **`ActiveBucketTimerThrd`（Active转Static的时间阈值）** | Latency Monitor的一个配置项，决定Active Bucket多久转存一次成为Static Bucket，脚本里常用类似`self.activeBucketTimerThrd = 48`（表示4小时）这种编码方式，具体的时间单位换算要结合脚本里`time.sleep()`的节奏来读，读代码时要留意这个数值不是直接的"小时数" |
| **`GC Writes`/`Wear Leveling Writes`/`Read Disturb Writes`（三类内部写入统计）** | Data Area 1 Statistics里专门统计SSD控制器**内部自主触发**的写入行为：垃圾回收(GC)搬移写入、磨损均衡(WL)搬移写入、读干扰(Read Disturb)导致的刷新重写。这三个字段和[16_SysNvmeCli指南](16_SysNvmeCli_学习指南.md)里ScaleFlux私有的GC Log是**两套不同的东西**——私有GC Log记录的是"GC/WL何时被触发"的事件历史，而这里的OCP统计字段是"因为GC/WL/读干扰产生了多少写入量"的累计计数器，读代码时不要把两者混为一谈 |
| **`Refresh Counts`（数据刷新计数，与GC Writes配合的交叉校验字段）** | SMART Extended Log(0xC0)里的一个字段，多个Telemetry统计类脚本会同时读取这个字段，用来**交叉验证**——比如触发GC不应该影响Refresh Counts（因为是两种不同的内部维护机制），触发磨损均衡也不应该让它变化，这是一种"用另一个独立字段反向校验当前触发的到底是哪种内部事件"的验证思路 |
| **`unaligned_io`/`plp_start_count`/`pcie_link_retraining_count`（IO对齐/断电保护/链路健康三个扩展字段）** | 都是Log 0xC0里新增的调试字段：`unaligned_io`统计有多少次IO的起始地址没有按NAND的最优写入粒度（`npwg`，Namespace Preferred Write Granularity）对齐；`plp_start_count`统计断电保护电容启动次数，理论上应该和标准SMART里的`unsafe_shutdowns`保持一致；`pcie_link_retraining_count`统计PCIe链路重新训练的次数，一般和HotReset/LinkDown/NSSRC这类会打断链路的操作相关 |
| **`uuid-index`（多重日志/多重Feature的索引参数）** | OCP规范里不少Log Page/Feature都支持带一个`uuid_index`（或叫UUID Index）参数，用于区分"同一个Feature ID/Log ID"背后可能存在的多份数据（常见于支持多命名空间/多重配置场景）。脚本里经常随机在`[0, 1]`之间选一个`uuid_index`去验证"不管用哪个索引，结果都应该一致"这条规则 |

---

## 子分类

| 分类 | 特征 | 核心测试意图 | 代表脚本 |
| --- | --- | --- | --- |
| 1. Latency Monitor基础特性 | `latMonitorFeature`、`checkBucketNoInfo`、`checkBucket` | 验证Log 0xC3/Set Feature 0xC5的基本读写、Active/Static Bucket清零与延迟直方图统计 | `SYS_OCP_LatencyMonitorFeatureCheck.py` |
| 2. Latency Monitor长稳/复杂场景 | 30天长稳、FW升级混测、SystemPF混测 | 验证Latency Monitor在长时间运行、FW升级、断电重启等复杂场景组合下依旧稳健 | `SYS_OCP_LatencyMonitorLongTimeCheck.py` |
| 3. Telemetry统计字段-内部维护类 | `GC Writes`/`Wear Leveling Writes`/`Read Disturb Writes` | 验证GC/磨损均衡/读干扰引发的内部写入被正确统计，并用Refresh Counts交叉校验、PF后应清零 | `SYS_OCP_TelemetryLogStatisticForGCWrites.py` |
| 4. Telemetry统计字段-负载/状态类 | `Host/GC Write Bandwidth`、`Active Namespaces`、`Internal Write/Read Queue Depth`、`Outstanding Admin Commands`、`Current NVMe/DSSD Power State` | 验证带宽占比、活跃命名空间数、内部队列深度、未完成admin命令数、电源状态等实时监控字段的正确性 | `SYS_OCP_TelemetryLogStatisticForBandwidth.py` |
| 5. Telemetry Debug Event FIFO | fifo1~fifo7各类Debug Event的`EntryNum`/`EvtTime`/`Identifier` | 验证启动、重置、温度等类别事件被正确记录到对应FIFO，环形覆盖行为符合预期 | `SYS_OCP_TelemetryLogBootSequenceDebug.py` |
| 6. SMART Extended Log(0xC0)扩展字段 | 固定值字段、`unaligned_io`/`plp_start_count`/`pcie_link_retraining_count`、`physical_media_units_written/read` | 验证OCP新增的SMART扩展字段在各类操作（IO/reset/PF/FW升级/format）前后符合预期规则 | `SYS_OCP_SmartCheckForFixedValues.py` |

---

## 5 个代表脚本精读

### 1. `SYS_OCP_LatencyMonitorFeatureCheck.py` — Latency Monitor基础功能（建议第一个读Latency Monitor类）

**一句话：** 打开Latency Monitor Feature（Log 0xC3/FID 0xC5）后确认Active/Static Bucket全部清零，随后依次跑4小时随机写、4小时随机读、4小时随机Trim（每2小时查一次日志），验证不同IO类型确实被计入对应的延迟直方图桶里，最后关闭Feature。

**关键步骤：**

```104:113:Samanea_Scripts/SysOCP/SYS_OCP_LatencyMonitorFeatureCheck.py
        self.stepStart()
        for devNum, latMonitor in enumerate(self.latMonitorInstList):
            latMonitor.getBucketInfo()
            thrdA, thrdB, thrdC, thrdD, = 0x1, 0x2, 0x3, 0x4
            latMonitor.latMonitorFeature(devNum=devNum,LatMonitorFeatureEnable=1, ActiveThrdA=thrdA, ActiveThrdB=thrdB, ActiveThrdC=thrdC, ActiveThrdD=thrdD, ActiveBucketTimerThrd=self.activeBucketTimerThrd)
            startTime = time.time()
            self.logger.info("Check active and static buckets for dev {} should clear to 0")
            latMonitor.showDiff(update=True, cb_log=self.logger.info)
            latMonitor.checkBucketNoInfo(devNum=devNum)
        self.stepEnd()
```

**调用的命令/API：** `SpecStruct.LatMonitorForApple().latMonitorFeature()`（Set Feature，FID 0xC5，设置4档延迟阈值和Active Bucket转Static的时间阈值）；`latMonitorLog()`（Get Log Page，Log ID 0xC3）；`checkBucketNoInfo()`/`checkBucket()`（对读回的bucket数据做断言）。

**Pass/Fail 判定：** Feature刚使能时Active/Static Bucket没有清零，判fail；跑完某种IO模式后，对应类型的Active Bucket没有出现符合预期的延迟分布记录，判fail；后台FIO本身执行失败（`checkFIOProcess`/`checkSatus`），也判fail。

**如果它 fail 了：**
- 先确认失败发生在"使能后没清零"还是"跑IO后桶里数据不对"，前者现场用`latMonitorLog()`手动查一次原始Log，确认Set Feature（0xC5）是否真的生效
- 如果是某种IO模式（写/读/Trim）对应的桶没有变化，先看当时后台FIO是否真的以预期模式跑起来了（结合`checkFIOProcess`的日志），避免把"负载没跑对"误判成"Latency Monitor统计逻辑有Bug"
- 确认`ActiveBucketTimerThrd`的数值换算是否正确——脚本里`self.activeBucketTimerThrd = 48`表示4小时，如果这个换算和脚本里`time.sleep()`的节奏不匹配，Active转Static的时间点会和检查时机错位，导致误判
- 结合[16_SysNvmeCli指南](16_SysNvmeCli_学习指南.md)里学到的Slow IO机制对比：如果怀疑统计结果有问题，先确认自己排查的是"单次超阈值事件"（Slow IO）还是"延迟区间直方图"（Latency Monitor）这两种不同粒度的语义，别搞混排查方向

---

### 2. `SYS_OCP_TelemetryLogStatisticForGCWrites.py` — Telemetry统计字段与Refresh Counts交叉校验

**一句话：** 先记录Telemetry Log里`GC Writes`统计字段和SMART Extended Log的`refresh_counts`字段的初始值，然后用大压力后台FIO把盘写满触发GC，确认GC真正触发（`GetGCInfo().trigState`）后`GC Writes`应该在合理范围内增长、而`refresh_counts`不应该变化，最后发一次系统断电（PF），验证`GC Writes`这类统计字段会恢复到断电前的初值（即被清零重新计数），是"Telemetry统计字段-内部维护类"这一组脚本里最典型的验证套路。

**关键步骤：**

```101:116:Samanea_Scripts/SysOCP/SYS_OCP_TelemetryLogStatisticForGCWrites.py
    def getValue(self,devNum,area=True):
        tempDict = {}
        value = self.telemetryLogInst.getStatistic(devNum=devNum,area=area)
        GcWrites = value['GC Writes']
        tempDict["GC Writes"] = GcWrites
        self.smartExtendC0.smartLogC0(devNum=devNum)
        refreshCounts = int.from_bytes(self.smartExtendC0.refresh_counts, byteorder='little')
        tempDict["refresh_counts"] = refreshCounts
        self.logger.info("GC Writes value is %s,refresh_counts value is %s" % (GcWrites,refreshCounts))
        self.smartlogAdd.updata(devNum=devNum)
        nandByteWritternValue = int.from_bytes(self.smartlogAdd.nand_bytes_written.union.Raw_Value, byteorder="little")
        hostByteWritternValue = int.from_bytes(self.smartlogAdd.host_bytes_written.union.Raw_Value, byteorder="little")
        tempDict["nand_bytes_written"] = nandByteWritternValue
        tempDict["host_bytes_written"] = hostByteWritternValue
        self.logger.info("nand_bytes_written value is %s,host_bytes_written value is %s" % (nandByteWritternValue, hostByteWritternValue))
        return tempDict
```

每一轮采样都会把`GC Writes`（OCP统计字段）、`refresh_counts`（OCP扩展SMART字段）、`nand_bytes_written`/`host_bytes_written`（ScaleFlux私有Log，用作旁路估算GC应该产生多少写入量的参照）三路数据打包在一起，方便后续互相校验。

**Pass/Fail 判定：**

```183:192:Samanea_Scripts/SysOCP/SYS_OCP_TelemetryLogStatisticForGCWrites.py
                for devNum in range(devCnt):
                    comp=Config.CONTENT.dev[devNum].compressionRatio
                    self.logger.info("Compression for %s is %s" % (self.devList[devNum], comp))
                    gcValueFromSmartLogAdd= (fioGCWriteDict[devNum]["nand_bytes_written"] - gcWriteDict[str(devNum)]["nand_bytes_written"])*comp-(fioGCWriteDict[devNum]["host_bytes_written"] - gcWriteDict[str(devNum)]["host_bytes_written"])
                    gcAddValue=fioGCWriteDict[devNum]["GC Writes"] - gcWriteDict[str(devNum)]["GC Writes"]
                    if  gcAddValue <= 0 or  gcAddValue > gcValueFromSmartLogAdd *32*1024*1024: #unit:32M
                        self.logger.info("Check GC add from smart log add info is %s for %s" %(gcValueFromSmartLogAdd,self.devList[devNum]))
                        raise SamaneaError.CaseFail("Check GC Writes value failed for %s " %self.devList[devNum])
                    if fioGCWriteDict[devNum]["refresh_counts"] != gcWriteDict[str(devNum)]["refresh_counts"]:
                        raise SamaneaError.CaseFail("refresh_counts changed after trigger gc")
```

`GC Writes`没有增长或者增长超出了按压缩率折算的nand写入量上限，判fail；GC期间`refresh_counts`发生变化，判fail；PF后`GC Writes`没有恢复到PF前的初值，或`refresh_counts`前后不一致，同样判fail。

**如果它 fail 了：**
- 先用`GetGCInfo().trigState`确认这一轮GC是否真的被触发了，没触发的话"GC Writes没增长"只是触发条件不够（盘没写满/负载强度不足），而不是统计字段本身的问题
- 如果`GC Writes`增长量超出了`gcValueFromSmartLogAdd`换算出的上限，现场核对`Config.CONTENT.dev[devNum].compressionRatio`这个压缩率配置是否和被测盘的真实压缩率一致，配置错了压缩率会直接导致这个上限公式算错
- 如果`refresh_counts`在GC期间意外变化，注意GC和数据Refresh（刷新/搬移）在固件里是两种不同的内部维护机制，现场用sfx工具查一下这段时间到底触发的是哪一种
- 如果PF后`GC Writes`没有恢复默认值，怀疑固件把这个本应"跨断电清零"的统计字段错误地关联到了持久化存储路径，可以回顾[06_SystemPF指南](06_SystemPF_学习指南.md)确认这次PF是否是一次完整、干净的断电

---

### 3. `SYS_OCP_SmartCheckForFixedValues.py` — SMART扩展Log的固定值一致性检查（建议最先读，最简单）

**一句话：** 验证SMART/Health Information Extended Log(0xC0)里那些"按OCP规范规定必须是某个固定值"的字段（规范版本号、Log Page版本号、Log Page GUID等）在断电前后始终保持不变，是不依赖任何IO负载、纯粹检验"盘上报的规范元信息是否符合OCP要求"的最基础检查，运行时长只有7分钟。

**关键步骤：**

```104:116:Samanea_Scripts/SysOCP/SYS_OCP_SmartCheckForFixedValues.py
    def getFixedValues(self):
        SmartInfoFixedValue = {
            "dssd_specification_version" : [0, 0, 0, 2],
            "reserved" : 0,
            "reserved2" : 0,
            "nvme_errata_version" : 0,
            "reserved3" : 0,
            "security_version_number" : 0,
            "reserved4" : 0,
            "log_page_version" : 3,
            "log_page_guid" : 233721280104791642383937574454470684613,
            }
        return SmartInfoFixedValue
```

**调用的命令/API：** `SpecStruct.SmartLogExtendedC0().smartLogC0()`（Get Log Page，Log ID 0xC0）；`checkSmartFixesValue()`把读回的每个字段逐一和上面这份期望值字典比对。

**Pass/Fail 判定：** 任意字段和`getFixedValues()`里的期望值不一致（比如`log_page_version`不是3，或者`log_page_guid`不是这个规范规定的固定数值），判fail；断电（PF）前后只要有一次比对不通过，同样判fail。

**如果它 fail 了：**
- 先确认是"从来就不对"还是"PF后才变了"——前者说明固件对OCP规范里这几个固定字段的实现本身有问题，后者说明这些本应是"写死不变"的字段被意外放到了易失性的存储/计算路径上
- `log_page_guid`是一个128位的规范规定值，如果这个字段不对，重点检查固件里存放这个GUID常量的字节序有没有搞反（小端序解析问题在这类多字节常量字段上很常见）
- 对照ScaleFlux当前遵循的OCP Datacenter NVMe SSD Specification版本里这个Log Page的"Fixed Value"字段定义，确认脚本里`getFixedValues()`用的期望值本身是不是也需要跟随规范版本更新，避免"脚本期望值过时"造成的误报

---

### 4. `SYS_OCP_TelemetryLogBootSequenceDebug.py` — Debug Event FIFO三件套验证

**一句话：** 验证Telemetry Log Data Area 1里的三个Debug Event FIFO——fifo1（Timestamp Debug Event）、fifo4（NVMe Debug Event）、fifo5（Reset Debug Event）——在一次完整的系统断电重启（PF）后，各自的`EntryNum`（环形计数）、`EvtTime`（事件时间戳）、`Identifier`（事件类型编码）都按预期更新，是"Debug Event FIFO"这一大类脚本里最基础的入口。

**关键步骤：**

```190:201:Samanea_Scripts/SysOCP/SYS_OCP_TelemetryLogBootSequenceDebug.py
                    self.logger.info("Check fifo 5 Reset Debug Event for %s " % self.devList[devNum])
                    if fifo5EntryNum <32 and (fifo5EntryNumPF <= fifo5EntryNum):
                        raise SamaneaError.CaseFail(f"fifo 5 entry num is not increase, pls check!")
                    else:
                        if fifo5EvtTime == fifo5EvtTimePF:
                            raise SamaneaError.CaseFail(f"fifo 5 entry num 32 not update,pls check!")

                    fifo5Identifier = fifoInfoAfterPF[2][4]
                    fifo5IdValue = [value for i, value in enumerate(fifo5Identifier) if i % 2]
                    if fifo5IdValue[-1] != 0 or fifo5IdValue[-2] != 3 or fifo5IdValue[-3] != 2 or fifo5IdValue[-4] != 1:
                        raise SamaneaError.CaseFail(f"fifo 5 identifier is not correctly, pls check!")
                    self.logger.info("Check fifo 5 Reset Debug Event for %s pass" % self.devList[devNum])
```

这段代码是这个大类脚本的典型判定模式：先看`EntryNum`是不是还没到32条环形缓冲上限（没到上限就应该严格递增），到了上限之后就转而看`EvtTime`是否还在更新（因为条目数不再变化，只能靠时间戳判断FIFO是否还在覆盖写入），最后再核对`Identifier`记录的具体事件类型序列是否符合预期（这里预期是PF触发的一串Reset事件类型编码1→2→3→0）。

**Pass/Fail 判定：** 某个fifo的`EntryNum`未到32条上限但没有递增，或者到达上限后`EvtTime`没有变化，判fail；`Identifier`记录的事件类型序列和预期不符，判fail。

**如果它 fail 了：**
- 先确认自己踩中的是"计数递增判定"还是"到上限后靠时间戳判定"这两套不同逻辑中的哪一种，两者对应的排查方向不同
- 如果是`Identifier`序列不对，把`fifoInfoAfterPF`的原始字节dump出来，对照`SpecStruct.TelemetryLog`里`reset_ocp`/`boot_ocp`这几个OCP定义的事件类型编码表手动核对，确认是脚本解析代码的问题还是固件上报的事件类型确实不对
- 确认这次触发的断电重启是否是一次完整、干净的PF（`sudo sync`是否真的落盘、`PowerCycle`用的`powerType`是否符合预期），电源开关动作本身有问题的话，所有依赖PF触发的Debug Event都会连带受影响，不要一开始就怀疑到固件的Debug Event记录逻辑上

---

### 5. `SYS_OCP_SmartLogExtendedPhysicalMediaUnitsWritenRead.py` — 物理介质写入/读取量的全场景压力验证

**一句话：** 这是SMART Extended Log(0xC0)里覆盖操作场景最多的一个脚本——反复验证`physical_media_units_written`/`physical_media_units_read`（盘物理介质层面实际写入/读取的总量）这两个字段，在format、fio写、fio读、FW升级、5种reset、随机Reboot/SystemPF等一连串操作前后，始终符合"只增不减"（对format/FW升级/reset/PF这类不直接写数据的操作）或"确实按压缩率折算后增长了预期量"（对fio写/读）这两类规则，是理解这类"生命周期累计字段"该如何被验证的好例子。

**关键步骤：**

```126:134:Samanea_Scripts/SysOCP/SYS_OCP_SmartLogExtendedPhysicalMediaUnitsWritenRead.py
    def getExtendedSmartLogInfo(self):
        dictWriteRead = {}
        for devNum in range(self.devCnt):
            self.smartExtendC0.smartLogC0(devNum=devNum)
            physicalMediaUnitsWritten=int.from_bytes(self.smartExtendC0.physical_media_units_written, byteorder='little')
            physicalMediaUnitsRead = int.from_bytes(self.smartExtendC0.physical_media_units_read, byteorder='little')
            dictWriteRead[str(devNum)]=physicalMediaUnitsWritten,physicalMediaUnitsRead
            self.logger.info("Physical Media Units Written value is %s,Physical Media Units Read value is %s" % (physicalMediaUnitsWritten, physicalMediaUnitsRead))
        return dictWriteRead
```

```154:160:Samanea_Scripts/SysOCP/SYS_OCP_SmartLogExtendedPhysicalMediaUnitsWritenRead.py
        for devNum in getValueBefore:
            comp = Config.CONTENT.dev[int(devNum)].compressionRatio
            self.logger.info("Compression for %s is %s" % (self.devList[int(devNum)], comp))
            if checkType == "write":
                if abs(getValueAfter[devNum][0] - getValueBefore[devNum][0]) <self.fileSize*1024*1024/comp or getValueAfter[devNum][0]==getValueBefore[devNum][0]:
                    self.logger.error("Check Physical Media Units Writen fail for %s,the after value %s should not less than or equal to the before value: %s" % (self.devList[int(devNum)], getValueAfter[devNum][0], getValueBefore[devNum][0]))
                    result += 1
```

**调用的命令/API：** `SpecStruct.SmartLogExtendedC0().smartLogC0()`（Get Log Page 0xC0）；配合`SpecStruct.Format().format()`、FIO、`SpecStruct.FWDownloadCommit()`、`Resets.Resets()`、`PowerCycle.PowerCycle()`轮番触发各种操作后重新采样对比。

**Pass/Fail 判定：** format/FW升级/reset/PF这类操作后数值发生减少，判fail；fio写入后`written`值的增长量小于`fileSize/压缩率`这个理论下限，判fail；fio读取后`read`值同理判定。

**如果它 fail 了：**
- 先确定失败发生在哪一步操作（format/写/读/FW升级/reset/PF），`checkResult()`里不同`checkType`对应不同判定公式，把范围缩小到具体哪个操作触发的问题
- 如果是fio写入后增长量不够，现场核对`Config.CONTENT.dev[devNum].compressionRatio`这个压缩率配置是否和被测盘的真实压缩率一致——这个字段的语义就是要能反映压缩效果，压缩率配置错了会导致大量误报
- 如果是format/reset/PF后数值反而"减少"了，这是更严重的问题——说明这个本应"生命周期内单调递增、跨断电重启保持不变"的字段被意外重置了，现场立刻记录清楚是哪个操作导致的，因为这类字段通常也是客户用来做SSD寿命/健康度审计的关键依据，不能轻易放过

---

## 推荐精读顺序

| 阶段 | 类别 | 建议脚本 | 为什么这么排 |
| --- | --- | --- | --- |
| 1 | SMART扩展固定值 | `SYS_OCP_SmartCheckForFixedValues.py` | 运行时长最短（7分钟）、逻辑最简单，先建立"OCP Log Page长什么样、怎么读字段"的直觉 |
| 2 | Latency Monitor基础 | `SYS_OCP_LatencyMonitorFeatureCheck.py` | 学习Active/Static Bucket机制，并和已经学过的Slow IO做对比，理解"单次事件记录"和"直方图统计"两种不同粒度 |
| 3 | Telemetry统计字段 | `SYS_OCP_TelemetryLogStatisticForGCWrites.py` | 学习"多路数据交叉校验"这一验证模式（统计字段+SMART扩展字段+私有Log三方比对），是本目录最具代表性的验证思路 |
| 4 | Debug Event FIFO | `SYS_OCP_TelemetryLogBootSequenceDebug.py` | 掌握`EntryNum`/`EvtTime`/`Identifier`三件套判定模式，理解32条环形缓冲的覆盖逻辑 |
| 5 | SMART扩展综合压力 | `SYS_OCP_SmartLogExtendedPhysicalMediaUnitsWritenRead.py` | 收尾，串联format/IO/FW升级/reset/PF全场景，理解"生命周期累计字段"要如何在各种操作下持续验证 |

剩余脚本可以按上面的子分类表顺藤摸瓜：同一分类下的脚本大多是同一套验证思路换了不同的统计字段或不同的触发场景（比如`ForBandwidth`/`ForActiveNS`/`ForInternalQueueDepth`/`ForOutstandingAdminCommands`/`ForPowerState`都是"Telemetry统计字段-负载/状态类"的同类脚本），读懂一个代表脚本后，其余的对照`stepDescription`和`getValue()`方法基本就能快速上手。

---

## 小结：这个目录教会你什么

读完 `SysOCP` 之后，你应该已经能：
- 理解OCP Datacenter NVMe SSD Specification存在的意义——云计算大客户需要一套跨厂商统一的Log Page/字段规范，才能用同一套监控/诊断工具管理来自不同供应商的海量SSD，这也解释了为什么这个目录里几乎每个脚本都要在"操作前后"反复采样对比同一个字段
- 掌握Telemetry Log（Get Log Page 0x07/0x08）Data Area 1的两大内容——统计字段区（`getStatistic()`）和Debug Event FIFO区（`checkFifo()`），以及它们各自的解析方式和判定套路
- 理解SMART/Health Information Extended Log(0xC0)是OCP在标准SMART之外新增的私有扩展Log，覆盖了介质写入/读取总量、未对齐IO、PLP、PCIe链路健康等一批数据中心运维需要的字段
- 掌握Latency Monitor（Log 0xC3/FID 0xC5）的Active/Static Bucket延迟直方图机制，并能清晰区分它和[16_SysNvmeCli指南](16_SysNvmeCli_学习指南.md)里Slow IO"单次超阈值事件记录"之间的语义差异，避免混淆两种不同粒度的延迟监控手段
- 学会"多路数据交叉校验"这一验证模式——用OCP统计字段、OCP扩展SMART字段、ScaleFlux私有Log三方数据互相佐证，这是排查"控制器内部自主触发的行为（GC/WL/读干扰）是否被正确记录"这类问题的常用思路
- 认识到这个目录里大量脚本都会在断电（PF）/reset/FW升级前后做对比，进一步印证了[06_SystemPF指南](06_SystemPF_学习指南.md)里"哪些状态该清零、哪些状态该持久化"这条规则在OCP规范字段上同样适用，且OCP规范对这一点有更明确、更细粒度的规定
- 具备了"看到一个陌生的OCP字段，先去`SpecStruct.py`里找对应的封装类和Log ID/Feature ID，再回头看脚本里`getValue()`方法取了哪些字段、`checkResult()`/`checkSamrtInfo()`用了什么判定公式"这一套通用的读码方法，可以举一反三应对目录里剩余没有精读过的脚本
