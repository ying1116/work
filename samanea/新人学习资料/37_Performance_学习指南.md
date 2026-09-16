# `Samanea_Scripts/Performance/` 与 `PVPerformance/` 学习指南（导航版）

## 这两个目录是什么

`Performance`（约44个脚本）和`PVPerformance`（约200多个脚本/文件夹）都是**性能基准测试（Performance Benchmark）**目录，测的是盘"跑得多快、跑得多稳"——采集**IOPS/吞吐量(Bandwidth)/延迟(Latency)**这些数值型指标，而不是像[03_SysFIO_学习指南.md](03_SysFIO_学习指南.md)里那样，通过写入CRC/固定Pattern再读回来做**数据正确性校验**。

这是理解这两个目录最关键的一点区别：
- **SysFIO等功能测试**关心的是"数据对不对"——用`Buffer`模块生成带CRC/Pattern的数据写进去，之后无论经历什么异常（断电、GC、Reset），读出来的数据必须和写进去的**完全一致**，一旦校验失败就是明确的Fail。
- **Performance/PVPerformance性能测试**关心的是"跑得快不快、稳不稳"——大多数场景下IO用的是随机压缩比数据（`buffer_compress_percentage`），并不逐字节校验数据内容，而是通过FIO自带的统计功能（`--group_reporting`、`--percentile_list`等）拿到IOPS/BW/延迟百分位数值，再和**基线值（自身历史基线，或竞品/Spec规格）**比较是否有明显劣化。

正因为性能测试的判定基准不是"对/错"这种二元关系，而是"和预期差多少"，所以你会发现本目录很多脚本的`<PASS_CRITERIA>`里写的是模糊的"参考值"甚至"暂无明确判定标准"（后面的代表脚本速览会具体展示），这和功能测试目录里判定逻辑非常明确的风格完全不同，也是新人第一次读这两个目录时最容易产生"这到底怎么算通过"疑惑的地方。

## 前置概念：性能测试专属术语

| 术语 | 含义（基于真实代码） |
| --- | --- |
| **IOPS（每秒IO操作数）** | FIO跑随机小块（如4K）IO时最常用的核心指标，代码里通过FIO自带的`--minimal`输出或`.json`结果解析获得，各`PerformanceCommon.runFIO()`调用后由`fioResultAnalysisToCSV()`统一汇总进CSV |
| **吞吐量/带宽（Throughput / Bandwidth，简称BW）** | 大块顺序IO更常用的指标，单位MiB/s或KiB/s。例如`Perf_PerformanceEmptyDriveSeq4K.py`里直接从FIO输出文本正则匹配`BW=(\d*.\d*)MiB/s`得到`writeSpeed`/`readSpeed`变量 |
| **延迟（Latency，含百分位 avg/p99/p999/…）** | 很多PVPerformance的FIO命令都带了`--percentile_list=10:20:...:99.9999999`这种一路到"7个9"的百分位参数（参见`NVME_SSD_Random_IO_Stability_Test_PShell.sh`），`Perf_10003_TestScriptForDevOnlyQD1Latency.py`的判定标准里出现"latency/4(9)s/6(9)s/Max latency"字样，即行业常说的"4个9延迟"（P99.99）、"6个9延迟"（P99.9999）——盘在QD1场景下的长尾延迟表现，是客户非常关注的QoS指标 |
| **Steady State（稳态/稳定状态）** | 盘从FOB（全新未写状态）经过大量写入后，GC（垃圾回收）介入使性能趋于一个相对稳定的区间，这才是评估"长期真实使用性能"的正确状态。代码里能直接看到这个概念的两处体现：①`Samanea_Lib/PerformanceCommon.py`里`saveHostInfoBackground`/`saveDriveInfoBackground`方法的`testPhase`参数就有`"init"`、`"pre_condition"`、`"steady_state"`三个取值；②`Perf_TrimSeqBlocksWithRandRWTiggerGC.py`的`<STEPS>`里明确写"rest blocks randwrite ... run 8H **to steady status**"，即先跑8小时压满GC负载让盘进入稳态，再开始真正采集数据。这与业界SNIA性能测试方法学（先Purge再Precondition到稳态再测试）的思路是一致的，但代码里没有出现"SNIA"这个词，具体是否严格遵循SNIA标准需现场确认 |
| **FOB（Fresh Out of Box，全新盘状态）** | 与Steady State相对的另一端——盘刚Format完、还没积累任何GC负担时的性能表现，通常远高于稳态性能。`Perf_313_FOBBasicReadWriteTest.py`的`<MODULES>`标签直接写的就是`FOB`，`<DESCRIPTION>`里写"main to cover the seq/random_read/write/mix pattern **under empty trays**"（空盘场景）；`Perf_483/484_A4TrimTestInFOBRate*`这组用例名里的"FOB"同样指这个状态。FOB性能和稳态性能的差异本身就是很多客户关心的对比点（参见`Perf_313`的`<PASS_CRITERIA>`第2条） |
| **Consistency（一致性/达标率）** | 反复出现在各脚本`<PASS_CRITERIA>`里的量化指标，例如`Perf_313`要求"Consistency >90%"、`Perf_016`要求"低于均值80/85/90%的监控点数量不能超过总数千分之一"。本质上是：把FIO秒级性能监控数据（iostat或FIO自身的`--write_bw_log`/`--write_iops_log`）去掉开头结尾各60秒的爬坡区间后，统计"达到平均值某个百分比以上"的采样点占比——占比越高说明性能曲线越平稳，没有大幅抖动或跌零。需要注意的是，`Samanea_Lib/ResultAnalysis/PerformanceResultAnalysis.py`里名为`perfConsistencyValueCheck`/`perfResultCheck`的自动化判定函数目前整段被注释掉了，说明"一致性"这个指标在不少脚本里目前更多是**画图后人工/半自动比对**，而不是全自动Fail（需现场确认当前实际执行方式） |
| **PatternMatrix / 客户Workload复刻** | `PVPerformance/PatternMatrix/`目录下有`FullWorkloadsFromCustomers.xlsx`和按客户命名的`*_Pattern_Matrix_samsung.json.bak`文件，配合`Perf_731_FullSeqWorkloadsTestFromCustomers.py`/`Perf_732_FullRandomWorkloadsTestFromCustomers.py`使用，用于把真实客户环境采集到的IO压力模式（不同块大小/队列深度/读写比例的组合矩阵）搬到测试环境里复刻跑一遍 |
| **目录名里的"PV"** | 大量脚本的`<STEPS>`注释里出现`[PV add]`/`[PV delete]`标记（例如`Perf_016`第28行、`Perf_355`、`Perf_720`等），像是某个角色或团队对测试步骤变更的追踪标签，但仓库内没有找到"PV"全称的正式定义，**具体含义需现场确认**（不排除是"Performance Validation"一类团队/角色缩写，但这只是推测，不作为结论） |
| **"A4" / "Ali" 等前缀** | PVPerformance里大量用例名带`A4`前缀（如`Perf_016_A4SingleNVMeSSDRandomIOStability`），对应的Shell脚本很多以`Ali`开头命名（如`AliTrimTestInFOBRate20MB_PShell.sh`），且`Common/hz-perf-common.sh`的`copy_related_scripts`函数里能看到脚本来源路径包含`Ali_Data_RW_tests.sh`，指向这批用例最初是为某个客户（推测与阿里相关）的机型/测试基线定制或迁移而来。"A4"具体代表哪一代服务器机型或产品线，**需现场向老同事/文档确认**，不要凭猜测下结论 |

## 组织方式与目录结构说明

**`Performance/`（约44个脚本，扁平结构）：**
所有脚本直接平铺在目录下，没有子文件夹，命名统一是`Perf_<描述>.py`（没有数字编号）。从内容上看，这个目录里有相当一部分是"**隔离变量对照组**"风格的用例——脚本名直译就是它的意图，例如`Perf_GetLogNotAffectRandWRPerformance.py`（验证执行`get-log`命令不会拖累随机读写性能）、`Perf_BMCResetNotAffectRandWRPerformance.py`（验证BMC重启不影响性能）。这类用例的通用套路是：先起一个长跑的FIO压力，再并发地反复执行某个"嫌疑操作"，检查FIO的性能数据在此期间没有出现异常下跌。

**`PVPerformance/`（约200多个脚本，"编号+主题"混合组织）：**

- **数字编号命名**：几乎所有用例名都带三位数（如`Perf_487_`）甚至四五位数（如`Perf_10004_`）的编号前缀，编号本身看不出明显的分段规律（不像"1开头必是XX类"），更像是历史累计分配的用例ID，读的时候建议按主题（见下一节"子分类"）而不是按编号顺序理解。

- **两种物理组织形式并存**：约130多个用例是**单文件**（编号目录下没有独立文件夹，直接是`Perf_487_TrimCmdImpactPerfIORate.py`这样的单个`.py`），另外约40多个用例是**"编号文件夹+同名脚本"**模式，例如`Perf_016_A4SingleNVMeSSDRandomIOStability/`文件夹内放着`Perf_016_A4SingleNVMeSSDRandomIOStability.py`（这是一个很薄的Python壳，负责传参、起后台Shell脚本、等待完成、画图、上传结果）和真正干活的`NVME_SSD_Random_IO_Stability_Test_PShell.sh`（老式Shell脚本，直接拼FIO命令行）。

  这种"文件夹+脚本"模式主要集中在偏"A4/Ali定制"、历史较久的稳定性/压力用例上，看起来是**早期遗留的Shell测试脚本被套了一层Python壳接入Samanea框架**，而不是从头用Samanea框架写的（`Common/hz-perf-common.sh`里`copy_related_scripts`函数引用的`/home/tcn/samanea/System_Level/Performance_Test/`路径也印证了这一点——这批脚本的"老家"是一套更早期的System_Level测试体系）。也正因为这层历史原因，同一个"文件夹+脚本"用例内，有的Python壳只是单纯起Shell脚本再画图（如`Perf_016`），有的干脆连Python壳都没有、只有纯Shell脚本（如`Perf_484`文件夹下的`AliTrimTestInFOBRate20MB_PShell.sh`），读的时候要先看清楚这个用例到底有没有Python壳、判定逻辑写在哪一层。

- **`Common/`目录**：存放跨用例共享的Shell函数库，例如`hz-perf-common.sh`（`check_fio_error_shell`检查FIO错误、`get_drive_cpu_bind_cores_by_jobs`处理CPU绑核）、`sfx-common.sh`、`collect_cpu_usage_info.sh`，被各"文件夹+脚本"模式的用例`source`调用。

- **`PatternMatrix/`目录**：存放客户真实workload的模式配置文件（见上一节），配合少数几个专门的"客户workload复刻"用例使用。

- **纯`.py`用例的内部结构**：这部分是原生用Samanea框架写的（继承`TestCase.TestCase`），普遍会实例化`PerformanceCommon`（封装`runFIO`/`runFIOPreconditionTime`等核心调用）、`PerformanceResultAnalysis`（结果比对分析）、`PerformancePlot`（画性能曲线图）几个`Samanea_Lib`模块，跑完之后调用`uploadPerformanceResultToDataServer()`把结果上传到数据服务器（用于跟历史基线/其它固件版本的结果比对），这套"起压力→采集→画图→上传"的固定流程贯穿几乎所有性能用例。

## 子分类

| 分类 | 所在目录 | 核心测试意图 | 代表脚本 |
| --- | --- | --- | --- |
| 1. 基础Spec性能基准 | 两目录都有 | 空盘/固定条件下测各典型BS/QD组合的IOPS/BW，作为最基础的规格达标依据 | `Perf_PerformanceEmptyDriveSeq4K.py`、`Perf_140_SpecPerformance.py`、`Perf_10001~10005`系列 |
| 2. FOB（全新盘）性能 | 主要在PVPerformance | 验证空盘状态下各类workload的性能表现，及与稳态性能的差距 | `Perf_313_FOBBasicReadWriteTest.py` |
| 3. 长时稳定性/一致性 | 主要在PVPerformance | 长时间（数十小时）跑固定负载，检查性能曲线是否平稳、有无跌零 | `Perf_016_A4SingleNVMeSSDRandomIOStability/`、`Perf_151_A4MultipleNVMeSSDRandomIOStabilityTest/` |
| 4. Trim对性能的影响 | 两目录都有 | Trim命令与前台IO重叠/不重叠场景下，验证Trim本身及其引发的GC对性能的冲击 | `Perf_480_TrimCmdImpactOnPerf.py`、`Perf_487_TrimCmdImpactPerfIORate.py`、`Perf_TrimSeqBlocksWithRandRWTiggerGC.py` |
| 5. "某操作不影响性能"对照组 | 主要在Performance | 隔离变量法验证`get-log`/`identify`/`get-feature`/`fstrim`/`BMC reset`等辅助操作不拖累主IO性能 | `Perf_GetFeatureNotAffectRandWRPerformance.py`、`Perf_FstrimNotAffectSeqWRPerformanceOnEXT4.py` |
| 6. 多卡/多盘性能 | 两目录都有 | 多块盘同时跑IO时互相是否干扰，某张盘Format/只读等操作是否影响其它盘性能 | `Perf_MultiCardFormatNotAffectPerformance.py`、`Perf_139_A4MultipleNVMeSSDRandomIOPerformanceTest/` |
| 7. 多命名空间(NS)性能 | 两目录都有 | 创建不同数量/大小的NS后，性能相较单NS基线的差距 | `Perf_RandWRPerformanceGapWithMaxCreateNS.py`、`Perf_262_BasicPerformanceTestWithFlexMultiNS.py` |
| 8. 文件系统层性能(EXT4/XFS) | 两目录都有 | 挂载文件系统后跑IO，文件系统开销/discard挂载选项对性能的影响 | `Perf_FileSystemXfsStabilityTest.py`、`Perf_182_SpecPerformanceInEXT4.py` |
| 9. 极限延迟/QoS/百分位 | 主要在PVPerformance | 关注长尾延迟（P99.99/P99.9999/Max）而非单纯IOPS/BW均值，QD1小队列深度场景尤其敏感 | `Perf_10003_TestScriptForDevOnlyQD1Latency.py`、`Perf_330_BasicQoSTestForSeqAndRandom.py` |
| 10. FDP多流特性性能 | 仅PVPerformance | Flexible Data Placement（多Reclaim Unit Handle）场景下，验证开启FDP后性能/WAF符合预期 | `Perf_507_FDP_BasicPerfWithOneRUH.py`、`Perf_517_FDP_MetaOCPFullDriveWith4Writers.py` |
| 11. 读干扰/NAND底层机制 | 仅PVPerformance | Read Disturb（读干扰触发数据搬移）、NAND Prefetch等底层机制在不同负载下对性能的影响 | `Perf_160_HeavyIOStressInGCAndReadDisturb.py`、`Perf_710_NANDPrefetchLoopsDifferentArea.py` |
| 12. 厂商定制性能案例(A4/Ali等) | 仅PVPerformance | 面向特定客户机型/负载模式定制的用例，很多沿用"文件夹+Shell脚本"老组织方式 | `Perf_016_A4SingleNVMeSSDRandomIOStability/`、`AliTrimTestInFOBRate20MB_PShell.sh` |

## 6-8个代表脚本速览

### 1. `Perf_PerformanceEmptyDriveSeq4K.py`（Performance目录）

**一句话：** 空盘状态下跑4K随机写1小时、再跑4K随机读1小时，直接从FIO输出解析出BW，与预先写死的基准值（区分x86驱动/ASIC驱动两套基准）比较。

```140:142:Samanea_Scripts/Performance/Perf_PerformanceEmptyDriveSeq4K.py
			writeBW = self.x86WriteBW if self.options.interface == 1 else self.asicWriteBW       
			if ((abs(writeSpeed-writeBW)/writeBW > 0.3) & (writeSpeed<writeBW)):
				raise SamaneaError.CompareError("write speed lower than 30%")
```

**Pass/Fail判定：** 有明确的自动化阈值判定——实测BW低于基准值30%以上就抛`SamaneaError.CompareError`直接Fail，这是本次抽样里少数**判定逻辑完全写在代码里、不依赖人工看图**的性能用例。

### 2. `Perf_480_TrimCmdImpactOnPerf.py`（PVPerformance目录）

**一句话：** 分别在Trim与IO"重叠"和"不重叠"两种场景下，跑4k/1024k等多种BS的随机混合读写，同时后台每5秒发一次Trim，对比前15分钟和后15分钟的性能差异，观察Trim对IO的冲击有多大。

```33:36:Samanea_Scripts/PVPerformance/Perf_480_TrimCmdImpactOnPerf.py
    1. In step 3, 5 for each workload, diff the performance on the first 15min and the last 15min, check trim impact on performance(no clear pass criteria now, maybe <10%(referent Ali's criteria))
    2. In step 3, 5, 10, the trim time spent is acceptable(no clear pass criteria now)
</PASS_CRITERIA>
```

**Pass/Fail判定：** 注意`<PASS_CRITERIA>`原文写的是**"no clear pass criteria now"（目前没有明确判定标准）**——这类用例本质上是"采集数据供人工/后续分析比对"，代码里也确实只是画图、存CSV、上传结果，不会自动抛Fail，这正是本文开头强调的"性能测试很多时候不是二元判定"的典型例子。

### 3. `Perf_487_TrimCmdImpactPerfIORate.py`（PVPerformance目录）

**一句话：** 用物理容量使用率（`sfx-status`的Physical Used Ratio）做阈值触发器——写盘写到80%才开始后台Trim，降到75%就停，动态模拟真实场景里"容量紧张才需要Trim"的节奏，同时跑随机写/混合/读三组测试。

```25:27:Samanea_Scripts/PVPerformance/Perf_487_TrimCmdImpactPerfIORate.py
<PASS_CRITERIA>
    1. For each workload, the consistency can reach 90%
</PASS_CRITERIA>
```

**Pass/Fail判定：** 判定标准是"consistency达到90%"——即前面术语表里解释的"性能达标点占比"概念，具体自动化检查目前主要由`performanceIOStatDataPlot()`画图辅助人工判断（需现场确认是否有配套的自动化consistency计算脚本在实际跑）。

### 4. `Perf_016_A4SingleNVMeSSDRandomIOStability/`（PVPerformance目录，"文件夹+脚本"模式）

**一句话：** 单卡长达69小时的随机IO稳定性测试，Python壳负责起后台Shell脚本、等待完成、画图上传，真正的FIO压力（4K/16K/128K/1024K全组合的随机写/混合/读，各跑2小时）写在`NVME_SSD_Random_IO_Stability_Test_PShell.sh`里。

```40:47:Samanea_Scripts/PVPerformance/Perf_016_A4SingleNVMeSSDRandomIOStability/Perf_016_A4SingleNVMeSSDRandomIOStability.py
<PASS_CRITERIA>
    1. 除1024kB block size之外的所有测试结果中，去除测试开始之后和结束之前60秒内的数据，不同测试项目的秒级性能监控数据中，低于对应测试项目带宽或者IOPS平均值80%的监控点数量不能超过总数量的千分之一（平均值从.csv文件中获取）。
      [Gloria-20250103] 由于QUC-7751问题是内部221 case, 原标准是80%, 但QUC-7751中Ali报的是85%要求, 因此决定统一将Ali case中原本低于85%的要求提升到至少85%, 部分common pattern依然先按照90% check;
      [Gloria-20250103] 该case按照90%来check(其中1024K random write/1024k random mix满足80%即可)
    2. 待测试SSD，去除测试开始之后和结束之前60秒内的数据，不同测试项目的秒级性能监控数据中，不允许出现IO跌0的点。
    3. 测试完毕之后，包含critical_warning，media_errors，num_err_log_entries，Warning Temperature Time、crc_error_count等信息在内的SSD SMART信息无新增计数，FIO输出无报错，BMC，系统message没有诸如controller reset，io cancel，io error等异常log打印。pcie信息中CESta的信息为：RxErr- BadTLP- BadDLLP- Rollover- Timeout-，DevSta中信息为UncorrErr- FatalErr-
    4. kingkong自检无报错。
    5. 第10步reboot服务器重启之后盘片状态正常。
</PASS_CRITERIA>
```

**Pass/Fail判定：** 这是本次抽样里判定标准写得**最详细**的一份——不仅有量化的百分比阈值（80/85/90%，历史上还随QUC问题单调整过标准，注意`STEPS`第28行的`[PV add]`标记就是一处步骤变更记录），还叠加了"不能跌零"和"SMART/PCIe错误计数不能新增"两条**功能正确性兜底检查**，说明纯性能用例里也常常混入功能层面的健康检查，不能只盯着性能数字看。

### 5. `Perf_313_FOBBasicReadWriteTest.py`（PVPerformance目录）

**一句话：** 覆盖FOB（全新盘）状态下seq/random读/写/混合的151种模式组合，每种模式跑10分钟，写场景每跑完一个模式就重新Format保证"始终全新"。

```30:36:Samanea_Scripts/PVPerformance/Perf_313_FOBBasicReadWriteTest.py
<PASS_CRITERIA>
    Compared with competitor(such as: PS1010) or our self baseline:
    1. Avg BW > competitor;
    2. Compare with performance under stable state, the FOB max performance can meet expectations, such as:
        1) FOB 4K rand-write should close to 128k seq-write performance;
    3. Consistency >90%.
</PASS_CRITERIA>
```

**Pass/Fail判定：** 判定基准是"和竞品（如PS1010）或自身历史基线比较"，而不是一个写死的绝对数值——这提醒我们性能测试的基准本身会随时间、随对比对象变化，同一份代码在不同阶段跑出来的"合格线"可能不一样，需要结合当时的基线文档一起看。

### 6. `Perf_10003_TestScriptForDevOnlyQD1Latency.py`（PVPerformance目录）

**一句话：** 专门在QD1（队列深度为1，最能体现单请求真实延迟的场景）下测顺序/随机读写延迟，覆盖不同容量规格（3.84T/7.68T）的差异化耗时预估。

```36:39:Samanea_Scripts/PVPerformance/Perf_10003_TestScriptForDevOnlyQD1Latency.py
    1. For each workload, the BW/IOPS can reach benchmark(gap <3%)
    2. For each workload, the consistency can reach 90%
    3. For 1qd workload, the latency/4(9)s/6(9)s/Max latency can reach benchmark(gap <3%)
    4. For 32qd/128qd workload, the latency/4(9)s/6(9)s/Max latency can reach benchmark(gap <20%)
```

**Pass/Fail判定：** 这是本次抽样里**延迟百分位判定标准最完整**的一份——不仅看BW/IOPS，还专门对"4个9"、"6个9"、Max延迟设置了与基准值的容差（QD1场景容差3%，高QD场景放宽到20%，因为高并发下延迟本身波动更大）。

### 7. `Perf_507_FDP_BasicPerfWithOneRUH.py`（PVPerformance目录）

**一句话：** 开启FDP（Flexible Data Placement）特性、创建1个NS并关联1个RUH（Reclaim Unit Handle），跑一套和Spec基准一致的读写模式组合，验证FDP在最基础的单RUH场景下不会带来兼容性/性能问题。

```38:42:Samanea_Scripts/PVPerformance/Perf_507_FDP_BasicPerfWithOneRUH.py
<PASS_CRITERIA>
    1. In step 3, the BW/IOPS gap between FDP enabled and disabled can't lower than 10%
    2. In step 3, the latency/QoS gap between FDP enabled and disabled can't lower than 20%
    3. In step 3, the consistency >90%
</PASS_CRITERIA>
```

**Pass/Fail判定：** 判定基准是"开启FDP前后的性能差距"，而不是绝对数值——这是一类很常见的"特性开关对照"判定方式：新特性只要不明显拖累原有性能就算过关。

### 8. `AliTrimTestInFOBRate20MB_PShell.sh`（`Perf_484_A4TrimTestInFOBRate20MB/`文件夹内，PVPerformance目录）

**一句话：** 纯Shell实现的老式用例，空盘状态下写入超过30%容量后开始限速20MB/s的后台Trim，分别在随机写、随机混合读写、随机读三种前台负载下观察Trim的性能冲击，是"厂商定制(Ali)性能案例"这一分类的典型代表。

```10:19:Samanea_Scripts/PVPerformance/Perf_484_A4TrimTestInFOBRate20MB/AliTrimTestInFOBRate20MB_PShell.sh
#描述：空盘情况下写入容量超过 30%时开始做 Trim(限速 20MB/s)，验证对随机写/随机混合读写/随机读的影响。
#
#测试步骤：
#1、清盘（Format）；
#2、对盘片 100% size 进行随机写测试（16K random write 1job 128qd），限制写速率为600MB/s，运行 48h，并监控物理空间使用率，当物理空间使用率>30%时开始下发 Trim 命令，并限制 Trim 速度为 20MB/s；
#3、对盘片 100% size 进行随机混合读写测试（16K random mix 70-30 1job 128qd），分别限制读和写的速率为 420MB/s和180MB/s，运行 12h，并下发 Trim 命令，并限制 Trim 速度为 20MB/s；
#4、对盘片 100% size 进行随机读测试（16K random read 1job 128qd），限制读速率为600MB/s，运行 12h，并下发 Trim 命令，并限制 Trim 速度为 20MB/s；
#5、验证以上步骤 2、3、4 过程中下发 Trim 对性能的影响。
#
#关于Trim：实际业务下发 trim 时，都是单笔 128K 下发，每秒下发（10MB/128K）个 cmd（不一定连续），尽可能模拟实际 trim 场景；无法实现时支持测试每笔 10MB or 20MB/s trim 测试。
```

**Pass/Fail判定：** 这份纯Shell脚本本身**不包含任何自动判定逻辑**，只负责按顺序拼接执行FIO命令、落原始日志——它没有像`Perf_016`那样有配套的Python壳去调用`performanceIOStatDataPlot()`画图（该文件夹内没有找到对应的`.py`壳），Pass/Fail完全靠后续人工翻FIO/iostat原始log来判断，这是"文件夹+纯Shell"这类最老式用例的典型特征，读到这类脚本时不要指望在代码里找到判定逻辑。

## 现场排查通用建议

性能测试的Fail排查思路和功能测试差异很大——不是去找"哪个字段错了"，而是要先确认"这次测量本身是否可信"，再看数据。以下几条是从这两个目录代码里能直接印证的常见坑：

1. **环境噪音/其它进程占用IO/CPU**：性能数字对环境极其敏感，现场先确认没有其它FIO/iostat残留进程在跑（`Perf_487`里专门写了`_kill_trim_fio_processes()`这类清理函数，各用例结束/异常时也会调用`linuxProcess.clearTestEnvProcess()`），CPU绑核配置（`drive_bind_core_1job_parameter`）是否按预期生效，宿主机上有没有其它租户/进程抢CPU或PCIe带宽。同时留意宿主机是否插了多张卡在同时跑其它用例——多卡类用例（如`Perf_MultiCardFormatNotAffectPerformance.py`）本身就是验证"一张卡的操作不干扰别卡"，如果所有卡的性能同时下滑，大概率是host侧CPU/内存/PCIe带宽整体吃紧，而不是某张具体的盘出了问题。

2. **盘处于非稳态（GC活跃期）**：如果测的是稳态性能却没有充分Precondition到稳态（参考`Perf_TrimSeqBlocksWithRandRWTiggerGC.py`里"跑8小时到steady status"才开始真正测试的做法），性能数据会明显偏离预期且波动大，现场遇到"数据比基线差一截但又没有报错"时，先检查Precondition时长（`seqPreTime`/`randomPreTime`）是不是被意外传成了0或很短的值。

3. **正在进行的后台Trim/容量水位触发的动态行为**：`Perf_487`这类用例的Trim是靠实时监控物理容量使用率（`sfx-status`的Physical Used Ratio）动态触发/停止的，如果现场`sfx-status`命令本身执行异常或权限不足，`_monitor_disk_usage()`拿不到有效数值就会导致Trim该起不起、该停不停，进而影响测出来的性能数据，遇到这类问题先单独手动执行一次`sudo sfx-status <dev>`确认工具本身正常。

4. **基线阈值本身可能已经过时或不适用**：从`Perf_016`的`PASS_CRITERIA`历史修改记录（80%→85%→90%，还按不同BS区分标准）可以看到，很多用例的判定阈值是随着历史Bug单（QUC编号）逐步调整出来的，不是一次定死的。如果一份用例很久没跑过、又是刚好卡在阈值边缘Fail，优先确认阈值本身是否已经和当前产品的实际能力/竞品基线脱节，而不是盲目认定是产品退化。

5. **"没有明确判定标准"的用例本身就需要人工判断**：像`Perf_480`这种`<PASS_CRITERIA>`直接写"no clear pass criteria now"的用例，代码里根本没有自动Fail的逻辑，现场看到"用例跑完了但没有明确Pass/Fail结论"不代表脚本或环境有问题，而是需要你自己把画出来的性能曲线图和历史数据对比后再下结论，这也是为什么这两个目录里几乎每个用例最后都会调用`performanceDataPlot()`和`uploadPerformanceResultToDataServer()`——数据留痕、结论靠人工/后续分析。

## 小结

- `Performance`和`PVPerformance`测的是"跑得多快、多稳"，采集IOPS/吞吐量/延迟等数值和基线比较，通常不做数据CRC/MD5正确性校验，这是它们和SysFIO等功能测试目录最本质的区别。
- `Performance`目录扁平、以"某操作不影响性能"的对照组风格为主；`PVPerformance`目录用数字编号命名、规模大得多，既有原生Samanea框架的`.py`用例，也有大量"编号文件夹+老式Shell脚本"的历史遗留用例，读的时候要按主题而不是按编号顺序切入。
- 性能测试的Pass/Fail判定五花八门：有像`Perf_PerformanceEmptyDriveSeq4K`那样写死30%容差直接抛异常的；有像`Perf_016`那样详细到百分位、还叠加SMART/PCIe错误检查的；也有相当一部分（如`Perf_480`）明确写着"暂无判定标准"，本质是"采集数据供人工/后续比对"——现场排查前务必先搞清楚这份用例到底属于哪一种。
- FOB（全新盘）与Steady State（稳态）是两种截然不同的性能基准状态，同一块盘在这两种状态下的性能可以有天壤之别，混淆这两种状态去比较数据是最容易犯的误判错误。
- "Consistency"（一致性/达标率）是贯穿两个目录的核心量化指标，本质是"去掉爬坡区间后，性能采样点里达到均值某百分比以上的占比"，但目前很多自动化判定代码（如`perfConsistencyValueCheck`）处于注释状态，实际判定更依赖`performanceIOStatDataPlot()`画出来的图人工比对。
- 遇到Fail先排查环境噪音、稳态/非稳态状态、动态Trim触发是否正常这些"测量本身是否可信"的问题，再去看基线阈值是否过时，最后才考虑是不是产品真的退化了——这个排查顺序和功能测试"先假设代码/产品有Bug"的思路是相反的。
