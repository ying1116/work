# `Samanea_Scripts/SysDatabase/` 学习指南

> 编号接续 `04_SysKVM_学习指南.md` 之后，本篇为 `05`。

## 这个目录测的是什么

`SysDatabase` 测的是盘在**真实数据库负载**下的表现：不再是 fio 那种"人工构造的IO模式"，而是直接在盘上跑 **MySQL** 数据库，用 **sysbench**（或 **TPC-C**）这类数据库压测工具模拟真实业务的增删改查，同时验证：

1. 数据库能不能正常跑起来、压测过程中 IO 不出问题
2. 压测前后数据库里的数据是不是完好的（用 `CHECK TABLE`/`CHECKSUM TABLE` 这类 SQL 命令校验，这是这个目录**区别于 `SysFIO`/`SysKVM` 的核心校验方式**——不再是 fio 的 crc32/pattern verify，而是数据库层面的完整性检查）
3. 数据库不同配置（比如是否开启 InnoDB doublewrite、redo log 放在哪个盘）、不同文件系统特性（discard/trim）叠加时，行为是否正常
4. 少数场景下还结合固件升级（FW Update）、分布式文件系统（CubeFS）等更复杂的组合场景

这个目录脚本数量不多（10个 Python 脚本 + `MySQL_scripts/` 子目录里的配置文件和 shell 脚本），但每个脚本的"环境搭建"部分（装 MySQL、装 sysbench、建库建表、配置 `my.cnf`）占了大篇幅代码，**测试逻辑本身其实很集中**：跑 sysbench/TPC-C，等它跑完，检查数据库和盘的状态。

## 前置概念：数据库压测专属术语

| 术语 | 含义 |
| --- | --- |
| **sysbench** | 开源数据库压测工具，本目录几乎所有脚本都用它，通过 Lua 脚本（如 `oltp_read_write.lua`）定义具体的 SQL 负载模式 |
| **OLTP workload（`oltp_*`）** | sysbench 自带的几种标准负载：`oltp_read_only`（只读）、`oltp_write_only`（只写）、`oltp_read_write`（读写混合）、`oltp_update_index`/`oltp_update_non_index`（更新带索引/不带索引的字段），脚本里 `workload_list` 就是在这几种里选 |
| **`--tables` / `--table-size`** | sysbench 建几张测试表、每张表灌多少行数据，行数通常根据盘的容量动态算出来（`disk_size // tables // 700`这类计算，尽量把盘写满） |
| **`prepare` / `run` / `cleanup`** | sysbench 三个阶段：`prepare` 建表灌数据、`run` 正式压测、`cleanup` 清理测试表，脚本里能看到这三个阶段分别调用 |
| **InnoDB Doublewrite Buffer（双写缓冲）** | MySQL InnoDB 引擎的一种数据保护机制：写数据页之前先写一份"双写缓冲区"，防止写入过程中断电导致页损坏（部分写/torn page）。本目录用 `my.cnf.baselinedwbon`/`baselinedwboff` 对比开启/关闭这个特性时的行为和性能差异 |
| **Redo Log** | InnoDB 的重做日志，记录事务变更，用于故障恢复；`my.cnf.redoiodwbon`/`redoiodwboff` 系列配置把 redo log 目录（`innodb_log_group_home_dir`）单独指向另一块盘/分区，用于测试"日志盘和数据盘分离"场景 |
| **ibdata（共享表空间文件）** | MySQL 存所有表元数据/部分数据的文件 `ibdata1`；`my.cnf.ibdatadwbon`/`ibdatadwboff` 把这个文件（`innodb_data_file_path`）单独指到另一个盘/分区 |
| **`CHECK TABLE`** | MySQL 的 SQL 命令，检查表和索引是否有结构性错误 |
| **`CHECKSUM TABLE`** | MySQL 的 SQL 命令，对表内容算校验和；本目录用"压测前后 checksum 是否一致"来判断数据有没有被意外改坏（这是本目录最核心的"verify"手段，等价于 `SysFIO` 里的 crc32 verify） |
| **TPC-C** | 另一种行业标准数据库压测基准（比 sysbench 更贴近真实电商/订单场景），`tpcc_load`（建数据）+ `tpcc_start`（跑压测）两阶段 |
| **discard / fstrim** | 文件系统层面的 Trim：`discard` 挂载选项是"删除文件时实时通知盘释放空间"，`fstrim` 是"手动/定时批量通知"；本目录部分脚本专门测"数据库场景下产生大量文件删除时，trim 和数据库IO并发是否正常" |
| **CubeFS** | 一种分布式文件系统（类似简化版的 HDFS/Ceph，字节跳动开源），可以把多块盘组织成一个分布式存储集群再在上面跑数据库，比单盘场景更复杂 |
| **iostat** | 几乎每个脚本都会在压测过程中后台跑 `iostat` 记录磁盘的吞吐/延迟数据，用于后续画图分析性能 |

框架里有专门的 `Samanea_Lib/Mysql.py`（`Mysql`/`Sysbench` 两个类）封装了较新脚本（如 `SysbenchWithXfsWithDiscard`/`CubeFS`）用的数据库操作；较早的脚本（如 `SysbenchTest`）还是用 `self.sbTest = Sysbench.Sysbench(...)`（`Samanea_Lib/Sysbench.py`）这个更早期的封装，加上大量 `os.system`/`self.systemCmd.sendSystemCmd` 直接敲 shell 命令——**同一个目录里新老两种写法混用，是这个目录读代码时要留意的一点**。

---

## 子分类

| 分类 | 命名特征 | 核心测试意图 | 代表脚本 |
| --- | --- | --- | --- |
| 1. 基础OLTP/TPC-C压测 | `SysbenchTest`、`TPCCTest` | 最基础的"装库建表跑压测"，对比开/关doublewrite等基线配置 | `SYSDB_MYSQL_SysbenchTest.py` |
| 2. 数据库配置对比 | `SysbenchDiffMyconf` | 对比 redo log/ibdata 是否与数据分离到不同盘/分区时的行为 | `SYSDB_MYSQL_SysbenchDiffMyconf.py` |
| 3. 数据完整性校验 | `CheckTablesMixFwUpdate`、`SysbenchTestCheckSum`、`SysbenchTestCheckTables`、`SysbenchTestWithBigTableCheckData` | 用 `CHECK TABLE`/`CHECKSUM TABLE` 验证压测前后数据没被改坏，部分叠加固件升级场景 | `SYSDB_MYSQL_CheckTablesMixFwUpdate.py` |
| 4. 文件系统Trim交叉 | `SysbenchWithEXT4WithFstrim`、`SysbenchWithXfsWithDiscard` | 数据库负载 + 大文件删除触发的discard/fstrim并发时是否正常 | `SYSDB_MYSQL_SysbenchWithXfsWithDiscard.py` |
| 5. 分布式文件系统 | `CubeFS` | 多盘组成CubeFS集群，在其上跑MySQL，是本目录最复杂的场景 | `SYSDB_MYSQL_CubeFS.py` |

**环境依赖提醒：** 几乎所有脚本头部都标 `<RESOURCE>Stress; Manual;</RESOURCE>`，意味着需要提前手动装好 MySQL/sysbench（脚本里有自动安装逻辑作为兜底，但走自动安装通常说明环境不是标准环境，容易在装依赖这一步就出问题）。`CubeFS` 脚本额外要求至少 4 张卡（`prepare_test_disks` 里 `if self.getDevices() < 4: raise EnvError`），资源要求更高。

---

## 5 个代表脚本精读

### 1. `SYSDB_MYSQL_SysbenchTest.py` — 基础 OLTP 压测（本目录入门脚本）

**一句话：** 把整张盘格式化成 ext4 装上 MySQL，在 doublewrite 开/关两种配置下，依次跑 5 种 sysbench 标准负载（更新索引字段/更新非索引字段/读写混合/只写/只读），验证数据库压测全程 IO 正常。**建议本目录第一个读**。

**关键步骤：**

```145:172:Samanea_Scripts/SysDatabase/SYSDB_MYSQL_SysbenchTest.py
    def run(self):
        self.dev = self.getDevInfo()
        ...
        self.logger.info("Format nvme card with lbaf=1, ses=1 and set feature")
        SpecStruct.Format(testCase=self).format(nsid=1, lbaf=1, ses=1, force=True)
        formatCmd = "sudo mkfs.ext4 -C 16384 -O bigalloc -F "
        self.systemCmd.sendSystemCmd(formatCmd + self.dev, showLog=True)
        self.mountDevice(dev=self.dev, mountPoint=self.mountPoint, discard=True)
        ...
```

```243:275:Samanea_Scripts/SysDatabase/SYSDB_MYSQL_SysbenchTest.py
        # Step 4:Run run_test.sh to test
        self.sbTest.setCommonFile(self.extendCapRatio)
        for test_item in self.tests:                      # ["baselinedwbon", "baselinedwboff"]
            disk_size = os.popen("lsblk -b | grep %s | awk '{print $4}'" % self.blockDev).read().strip()
            table_size = int(disk_size) // self.tables // 700
            os.system("sudo cp %s/my.cnf.%s /etc/my.cnf" % (self.scriptPath, test_item))   # 切换doublewrite配置
            os.popen(r'iostat -cxmt 5 %s >> csstest/%s"_prepare_io" &' % (self.dev, test_item))
            cmdline = "/usr/local/bin/sysbench ... /usr/local/share/sysbench/oltp_common.lua --tables=%s ... prepare ..."
            self.systemCmd.sendSystemCmd(cmdline, showLog=True)         # 建表灌数据
            for workload in self.workload_list:
                os.popen(r'iostat -cxmt 5 %s >> csstest/%s"_run_io" &' % (self.dev, workload))
                cmdline = "/usr/local/bin/sysbench ... /usr/local/share/sysbench/%s.lua ... run ... --report-interval=5 --percentile=90" % (...)
                self.systemCmd.sendSystemCmd(cmdline, showLog=True)     # 正式压测
            cmdline = "/usr/local/bin/sysbench ... cleanup ..."          # 清理
            self.systemCmd.sendSystemCmd(cmdline, showLog=True)
```

1. 格式化盘（`ses=1` 走 ScaleFlux 扩展容量特性）为 ext4 并挂载，装好 MySQL（如果没装会自动 `yum install`）
2. 对 `["baselinedwbon", "baselinedwboff"]` 两种配置分别：拷对应的 `my.cnf.xxx` 替换 `/etc/my.cnf`（切换 doublewrite 开关）→ `sysbench prepare` 建表灌数据 → 依次跑 5 种 workload 各 120 秒（`self.runtime`）→ `sysbench cleanup` 清表
3. 全程用 `iostat` 记录磁盘状态（`prepare`阶段和`run`阶段分别记录，文件名按 `{test_item}_prepare_io`/`{workload}_run_io` 区分）

**调用的命令/API：** `sysbench --db-driver=mysql ... oltp_common.lua ... prepare/cleanup`；`sysbench ... {workload}.lua ... run`；`iostat -cxmt 5`。

**Pass/Fail 判定：** 这个脚本本身**没有对 sysbench 结果做显式的通过/失败判断**（不像 `SysbenchTestCheckSum` 那样比较校验和），主要靠 `self.systemCmd.sendSystemCmd(cmdline, showLog=True)` 命令本身如果返回非零会被框架统一捕获成异常。**如果 sysbench 跑完但内部有个别 SQL 出错，命令整体返回码可能还是0，光看Pass/Fail不能保证完全没问题**，这一点在排查"疑似有问题但case显示Pass"的场景时要留意。

**如果它 fail 了：**
- 先看是环境搭建阶段失败（装MySQL/装sysbench/格式化挂载）还是压测阶段失败，日志里 `install_mysql`/`install_sysbench`/`Format nvme card` 这些关键字能帮你定位
- 压测阶段失败 → 到现场检查 `mysql -u root -e "show processlist;"` 看数据库当前状态，检查 `/var/log/mysqld.log`（或 `my.cnf` 里配的 `log_error`）里有没有报错
- 如果是 `sysbench prepare` 阶段就失败 → 先确认磁盘空间够不够（`table_size` 是按盘大小算的，如果盘太小可能建表就失败）
- 压测过程中如果盘响应变慢导致 sysbench 超时 → 结合当时的 `iostat` 日志（`csstest/{workload}_run_io`）看延迟是否异常升高

---

### 2. `SYSDB_MYSQL_CheckTablesMixFwUpdate.py` — 数据库压测 + 固件升级交叉

**一句话：** 在数据库跑 `oltp_read_only` 压测的同时，把盘的固件从基线版本升级到新版本（或反向降级），压测过程中并发执行 `CHECK TABLE` 校验，循环多轮（不同基线固件×多个循环），验证"固件升级"这个最容易被忽视的场景下数据库数据依然完好。这是本目录里和 [Debug手册](02_Debug排查手册.md) 中"固件相关"排查思路结合最紧密的一个脚本。

**关键步骤：**

```158:168:Samanea_Scripts/SysDatabase/SYSDB_MYSQL_CheckTablesMixFwUpdate.py
                # Step1: Downgrade FW to base FW image
                self.fwexe.updateFW(fwFile=baseFWImg, commitAction=3, commitSlot=startSlot, fwVersion=baseFWVer)
                # 之后重新格式化、挂载、装库（因为降级固件后盘的状态被视为"新的"）
```

```249:272:Samanea_Scripts/SysDatabase/SYSDB_MYSQL_CheckTablesMixFwUpdate.py
                # Step 4: Run sysbench tool to test and check database tables
                self.sbTest.setCommonFile(self.extendCapRatio)
                for test_item in self.tests:
                    ...
                    self.sbTest.sysbenchPrep(...)
                    for workloadItem in self.workload_list:                # ["oltp_read_only"]
                        processList = []
                        processList.append(TestBase.SamaneaProcess(target=self.runSysbenchTest, kwargs={"tableSize": table_size,"workload":workloadItem}))
                        processList.append(TestBase.SamaneaProcess(target=self.CheckDatabaseTables))   # 并发跑CHECK TABLE
                        for processIns in processList:
                            processIns.start()
                        self.waitAllThreadDone(threadList=processList)
                    self.sbTest.sysbenchClean(...)
                # Step 5: Upgrade FW to new FW image
                self.fwexe.updateFW(fwFile=newFWImg, commitAction=3, commitSlot=startSlot, fwVersion=newFWVer)
```

```114:125:Samanea_Scripts/SysDatabase/SYSDB_MYSQL_CheckTablesMixFwUpdate.py
    def CheckDatabaseTables(self):
        sbTableList = [f"sbtest{i}" for i in range(1,self.tables+1)]
        cmdline = """mysql -u root -e "use sbtest;CHECK TABLE %s;" """ % (",".join(sbTableList))
        while True:
            self.systemCmd.sendSystemCmd(cmdline=cmdline, showLog=True)
            time.sleep(5)
            if os.system("ps -ef | grep sysbench | grep -v grep"):   # sysbench进程消失说明压测跑完了
                break
```

关键设计：`runSysbenchTest`（跑压测）和 `CheckDatabaseTables`（每5秒跑一次`CHECK TABLE`）用两个**独立进程**（`SamaneaProcess`，不是线程）并发跑，`CheckDatabaseTables` 用"sysbench进程是否还存在"作为循环退出条件——也就是说 `CHECK TABLE` 是在压测**进行中**反复执行的，不是等压测跑完再检查一次。

**Pass/Fail 判定：** `CHECK TABLE` 本身如果发现表损坏会在 MySQL 返回结果里体现（如 `status: Corrupt` ），但要注意这里的代码**只是把命令结果打到日志里（`showLog=True`），并没有对返回内容做正则匹配去主动 `raise`**——这意味着**"表损坏"这类问题目前依赖人工看日志发现，而不是脚本自动判定失败**。读这个脚本时应该留意这一点：case 显示 Pass，不代表你不需要去日志里确认一下 `CHECK TABLE` 的输出。

**如果它 fail 了：**
- 先确认失败发生在哪个阶段：FW降级/升级、格式化挂载、装库、压测本身
- FW 升级/降级失败 → 参考固件升级类脚本的通用排查思路：检查 `self.fwexe.fwLog()` 打出的固件日志，确认目标固件文件是否存在、槠位（slot）参数是否正确
- 如果怀疑数据被固件升级过程影响，**去主日志里搜索 `CHECK TABLE` 的输出**，看有没有 `Corrupt`/`error` 字样（这一步框架不会帮你自动判断，需要人工确认）
- 这个脚本要跑多轮（`testLoop`，默认按10轮×`weight`缩放，且按配置的多个基线固件分摊轮次），一次失败后建议先看是不是所有轮次都失败还是偶发的某一轮，偶发问题要留意当时是不是刚好叠加了升级过程中的某个时间窗口

---

### 3. `SYSDB_MYSQL_SysbenchTestCheckSum.py` — 用 CHECKSUM TABLE 做显式数据完整性判定

**一句话：** 和脚本1（`SysbenchTest`）流程很像，但换成了 `oltp_read_only` 只读负载，并且在压测前后分别对所有表算一次 `CHECKSUM TABLE`，**两次结果不一致就直接判 Fail**——这是本目录里"显式自动判定数据完整性"写法的典范，值得和脚本2对比着看（脚本2是"记录但不判定"，这个脚本是"记录并判定"）。

**关键步骤：**

```113:124:Samanea_Scripts/SysDatabase/SYSDB_MYSQL_SysbenchTestCheckSum.py
    def checkTableSumSaveDict(self):
        tableSumDict = {}
        sbTableList = [f"sbtest{i}" for i in range(1,self.tables+1)]
        cmdline = """mysql -u root -e "use sbtest;checksum table %s;" """ % (",".join(sbTableList))
        ret = self.systemCmd.sendSystemCmd(cmdline=cmdline, showLog=True, stdout=True)
        for tableItem in sbTableList:
            tableSum = re.search(f"{tableItem}\t(\d+)", ret).group(1)   # 用正则从命令输出里抠出每张表的checksum数值
            tableSumDict[tableItem] = tableSum
        return tableSumDict
```

```238:246:Samanea_Scripts/SysDatabase/SYSDB_MYSQL_SysbenchTestCheckSum.py
            self.sbTest.sysbenchPrep(...)
            beforeTestDict = self.checkTableSumSaveDict()          # 压测前算一遍checksum
            self.sbTest.sysbenchRun(...)                            # 只读压测(oltp_read_only)，理论上不应该改数据
            afterTestDict = self.checkTableSumSaveDict()            # 压测后再算一遍
            if beforeTestDict != afterTestDict:
                self.logger.info("data base tables check sums after test changed")
                raise SamaneaError.CaseFail("Case Fail!")            # 只读负载下checksum变了，说明有问题
```

因为跑的是 `oltp_read_only`（只读负载，理论上不会修改任何数据），所以"前后checksum必须完全一致"是一个非常明确、干净的判定条件——这个设计思路值得学习：**用一个理论上不应该改变数据的场景，配合前后对比，能非常干净地暴露出数据完整性问题**，不需要像 `SysFIO` 里的 crc32 verify 那样在fio层面做，而是直接在数据库应用层做端到端校验。

**Pass/Fail 判定：** `beforeTestDict != afterTestDict` → `CaseFail("Case Fail!")`；除此之外的失败模式和脚本1一致（环境/命令执行失败）。

**如果它 fail 了：**
- 看到 `data base tables check sums after test changed` → 这是**高优先级**的数据完整性问题（本质上和 `SysFIO` 里的 DMC 是同一类问题，只是发现手段是数据库层而不是fio层），需要按 [Debug手册 4.2](02_Debug排查手册.md#42-数据不一致dmc--verify-fail) 的思路排查，重点关注 `dmesg`/`SmartLog` 里有没有断电、IO异常、GC相关的信号
- 想进一步定位是哪张表/哪些数据出问题 → 对比 `beforeTestDict`/`afterTestDict` 具体是哪个 `sbtest{i}` 的值变了，日志里两次 `self.logger.info(tableSumDict)` 打印的内容可以直接比较
- 如果只是偶发一次不一致、其它轮次都正常 → 也不能轻易当作误报，checksum 不一致这种问题本身就有"低概率复现"的特点，建议记录当时的时间点，和同一时间段的 `dmesg`/固件事件日志对照

---

### 4. `SYSDB_MYSQL_SysbenchWithXfsWithDiscard.py` — 数据库负载 + Discard/Trim 并发

**一句话：** 在 xfs 文件系统（挂载时带 `discard` 选项）上跑 MySQL，先并发用 fio 写一个 64G 大文件占用空间，同时跑 `sysbench prepare`；正式压测阶段（`oltp_read_write` 跑2小时）进行到一半时，把这个 64G 文件删除（触发大量 discard/trim 请求），验证"数据库正常读写 + 突发大量trim请求"并发时不出问题。

**关键步骤：**

```123:158:Samanea_Scripts/SysDatabase/SYSDB_MYSQL_SysbenchWithXfsWithDiscard.py
    def run(self):
        # Step1: xfs格式化+挂载(带discard选项)，启动mysql
        self.formatDevs(ses=0)
        self.mkfsFS(fileTpye="xfs")
        self.mountDevice(dev=self.dev, mountPoint=self.mountPoint, discard=True)
        self.mysql.setup(datadir=f"{self.mountPoint}/mysql_dir")

        # Step2: 后台fio写64G大文件占空间，同时sysbench prepare建表灌数据
        self.fio.runBgFIOByMultipleThreads([dict(filename=self.deleteFile, filesize="64G", blockSize="128k", numjobs=1, mode="randwrite")])
        self.sysbench.prepare()
        self.sysbench.prewarm("oltp_read_write")
        self.fio.waitBgFioFinish(timeout=10 * 3600)

        # Step3: 后台记iostat，正式压测2小时(后台运行,不阻塞主流程)
        iostat.start()
        self.sysbench.run("oltp_read_write", time=self.runtime, validate="on", report_interval=1, background=True)

        # Step4: 压测进行到30分钟时，把discard单次最大字节数改小(更细粒度)，然后删除64G大文件，触发大量discard
        time.sleep(30 * 60)
        self.cmd.sendSystemCmd(f"echo 4096 >/sys/block/{self.blockDev}/queue/discard_max_bytes", ...)
        self.cmd.sendSystemCmd(f"rm -rf {self.deleteFile}")

        # Step5: 等sysbench压测和trim都结束，落地iostat/延迟数据用于画图分析
        self.sysbench.wait_finish(timeout=95*60)
```

值得注意 `discard_max_bytes` 这个 sysfs 参数：把它改小（改成4096字节）会让文件系统在做 trim 时拆成很多个小的 discard 请求发给盘，而不是几个大请求——这是**故意构造"高频次、小粒度trim"这种对盘压力更大的场景**，比默认配置更容易暴露 trim 处理逻辑上的问题。

**Pass/Fail 判定：** 这个脚本本身也没有显式的 `raise SamaneaError`，主要靠 `sysbench.run(..., validate="on", ...)` 内部的数据校验参数和框架对命令执行结果的默认检查。**产物**：`{类名}_Iostat.log`/`{类名}nvme*_iostat.csv`（IO吞吐延迟）、`{类名}_Sysbench.csv`（sysbench延迟数据），都在脚本运行目录下，用于后续画图分析性能是否在trim期间出现异常抖动。

**如果它 fail 了：**
- 先确认失败在哪个阶段：格式化挂载、fio写大文件、sysbench prepare/prewarm、正式压测、还是最后等待收尾阶段超时（`wait_finish(timeout=95*60)`——如果sysbench在95分钟内没跑完会被认为超时失败）
- 如果是删除大文件触发discard后出现IO异常/超时 → 重点看当时的 `dmesg`，discard/trim 处理不当在部分固件版本上可能引发IO短暂卡顿甚至超时
- 想确认是不是trim导致的性能异常 → 对着时间轴看 `iostat.log`/`csv`，删文件那个时间点（脚本sleep 30分钟之后）前后的延迟/吞吐变化最值得关注
- 如果只是 sysbench 压测本身报错（不是trim相关）→ 和脚本1排查思路一致，先看MySQL错误日志

---

### 5. `SYSDB_MYSQL_CubeFS.py` — 分布式文件系统 + 数据库（本目录最复杂场景）

**一句话：** 用4张盘搭建一个 CubeFS 分布式文件系统集群，把 MySQL 数据目录放在 CubeFS 提供的文件系统上，压测过程中额外用多个后台线程往固定pattern文件里做 `dd` 写入并做哈希校验，跑6轮（每轮建一个新的测试库、表数递增），验证"数据库 + 分布式存储"这种更贴近云原生部署方式的场景下数据完整性和CubeFS自身日志都正常。

**关键步骤：**

```236:248:Samanea_Scripts/SysDatabase/SYSDB_MYSQL_CubeFS.py
    def run(self):
        self.logStep("1. Setup cubeFS and mysql")
        self.setup_cubefs()     # 4张盘: 1张装cubefs管理程序+3张(实际用4张)做数据盘,起master/data节点
        self.setup_mysql()      # mysql datadir指向cubefs挂载的文件系统
```

```250:288:Samanea_Scripts/SysDatabase/SYSDB_MYSQL_CubeFS.py
        for i in range(6):                                    # 跑6轮
            # 后台多线程用dd把已知pattern文件反复写入cubefs文件系统
            for pattern_file in pattern_files:
                threadIns = SamaneaThread(target=self.dd_file, kwargs={"input": pattern_file, ...})
                threadIns.start()

            self.test_db = f"testdb{i + 1}"                    # 每轮新建一个数据库
            sysbench_eng = Sysbench(testdb=self.test_db, tables=50 + 50 * i, table_size=10000000, threads=32)  # 表数逐轮递增
            sysbench_eng.prepare()
            iostat = self.run_iostat(self.devList[1:5], iostat_log, self.runtime)   # 监控4张数据盘的iostat
            sysbench_eng.run("oltp_read_write", time=self.runtime, validate="on", ...)

            self.event.set()                                   # 通知dd后台线程停止
            self.clean_cache()                                  # 清页缓存,确保后面读到的是真落盘的数据
            self.mysql.read_all_binlog(self.mysql_data_path)    # 读一遍binlog,确认没有异常
            self.check_hash()                                   # 校验dd写入的pattern文件哈希值有没有变
            self.check_cube_log(skip_contents=[...])            # 扫CubeFS自身的master日志,排除已知良性告警后不能有其它error/critical
```

```180:200:Samanea_Scripts/SysDatabase/SYSDB_MYSQL_CubeFS.py
    def check_cube_log(self, skip_contents=None):
        for i in range(1, 4):
            log_dir = os.path.join(self.cubefs_install_path, f"master{i}/logs/master")
            for item in os.listdir(log_dir):
                if "critical" in item or "error" in item:
                    ...
                    for line in lines:
                        for skip_cont in skip_contents:
                            if re.search(skip_cont, line):
                                break
                        else:
                            raise Exception(f"cubefs log {item_path} find some unexpect error, such as {line}!")
```

这个脚本把**三种独立的校验手段叠在一起**：① `sysbench(validate="on")` 数据库层校验、② `check_hash()` 对照已知pattern文件的哈希值（这是fio/dd类脚本常见的数据完整性校验思路，用在这里是为了验证CubeFS文件系统本身存取数据没问题，和数据库无关）、③ `check_cube_log()` 扫CubeFS自身组件（master节点）的日志找错误——分别对应"数据库数据"、"文件系统数据"、"分布式系统自身健康状态"三个不同层面,这是排查这类多组件系统问题时一个很好的分层思路参照。

**Pass/Fail 判定：**
- `check_cubefs()`/`prepare_test_disks()` 里的环境检查不满足 → `EnvError`（如卡数不足4张、cubefs客户端没挂载）
- `check_hash()` 目前只 `self.logger.error(...)`打日志，**没有 `raise`**（和脚本2的`CheckDatabaseTables`类似的"只记录不判定"写法），意味着哈希不一致目前也要靠人工翻日志发现
- `check_cube_log()` 发现未在白名单里的 error/critical 日志 → 直接 `raise Exception`，这是本脚本唯一会主动让 case 判 Fail 的数据完整性/健康检查点

**如果它 fail 了：**
- 环境类错误（卡数不够/cubefs未挂载）→ 检查物理环境是否满足至少4张卡、`mount -t fuse.cubefs` 是否正常挂载
- `check_cube_log` 报错 → 打开对应 `master{i}/logs/master/master_critical.log`/`master_error.log` 看具体是哪条日志、涉及哪个 `partitionid`/`fms`，这一层排查更偏向"分布式存储系统本身健不健康"而不是单张盘的问题，需要结合CubeFS自己的运维知识
- 怀疑数据完整性有问题但case没报错 → 记得主动去看日志里 `check_hash()` 打印的 `sha256 is incorrect` 之类的 error（框架当前不会自动把这个变成失败），和 `mysql.read_all_binlog` 的输出
- 这是本目录里对环境要求最高、最复杂的脚本，建议放在这个目录里**最后读**，且没有CubeFS环境基础知识的情况下，先聚焦在"哪一层报错"上定位问题范围，不需要一开始就深入CubeFS内部机制

---

## 推荐精读顺序

| 阶段 | 类别 | 建议脚本 | 为什么这么排 |
| --- | --- | --- | --- |
| 1 | 基础OLTP压测 | `SysbenchTest` | 建库建表跑压测的最基础流程，先熟悉sysbench的prepare/run/cleanup三阶段 |
| 2 | TPC-C对照 | `TPCCTest` | 换一种压测工具（TPC-C）但整体结构和脚本1高度相似,用来巩固理解 |
| 3 | 配置对比 | `SysbenchDiffMyconf` | 理解redo log/ibdata分盘这类数据库配置维度的测试变量 |
| 4 | 数据完整性校验（不判定） | `CheckTablesMixFwUpdate`、`SysbenchTestCheckTables`、`SysbenchTestWithBigTableCheckData` | 引入`CHECK TABLE`并发校验的写法，注意这类脚本目前多数"只记录不自动判定" |
| 5 | 数据完整性校验（判定） | `SysbenchTestCheckSum` | 对比阶段4，学习"用只读负载+前后checksum对比"这种更干净的自动判定写法 |
| 6 | 文件系统Trim交叉 | `SysbenchWithEXT4WithFstrim`、`SysbenchWithXfsWithDiscard` | 引入discard/fstrim与数据库IO并发的场景，需要先理解[术语表](01_术语表.md)里的Trim概念 |
| 7 | 分布式文件系统 | `CubeFS` | 综合场景，环境依赖最重，建议最后读 |

---

## 小结：这个目录教会你什么

读完 `SysDatabase` 之后，你应该已经能：
- 理解"用真实数据库负载测盘"和"用fio人工构造IO模式测盘"是两种互补的测试思路，各自的数据完整性校验手段不同（数据库层的`CHECK TABLE`/`CHECKSUM TABLE` vs fio层的crc32/pattern verify）
- 看懂 sysbench 的 `prepare`/`run`/`cleanup` 三阶段和常见OLTP负载类型
- 理解InnoDB doublewrite、redo log分离等数据库配置维度是怎么通过切换`my.cnf`文件来测试的
- 知道discard/fstrim这类文件系统trim行为，在数据库场景下要重点关注"大量文件删除触发trim"这类突发场景
- 建立一个重要的排查习惯：**这个目录里不少脚本对数据完整性问题"只记录不自动判定"**（`CheckDatabaseTables`、`check_hash`都是这样），意味着 case 显示 Pass 不代表你不需要去日志里确认关键校验的输出内容——这和 [Debug手册](02_Debug排查手册.md) 里"不要只看Pass/Fail就下结论"的提醒是一致的
- 对"数据库+分布式文件系统"这种多组件叠加场景，学会按"数据库层/文件系统层/分布式系统自身健康"分层排查的思路
