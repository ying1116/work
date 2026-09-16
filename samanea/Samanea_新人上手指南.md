# Samanea 新人上手指南

Samanea 是 ScaleFlux 用 Python 写的 **SSD（NVMe 固态盘）测试框架**。它不是通用的单元测试框架，本质上是一套"用 Python 直接给 NVMe 盘发命令、发 IO、断电、校验数据"的自动化测试平台。

本文假设你有 Python 基础，但没接触过存储测试。

---

## 一、先建立整体印象

一个最小的心智模型：

```
你写的测试脚本 (Samanea_Scripts/xxx/XX_Case.py)
        │  继承
        ▼
TestCase  ──继承──▶  TestBase          (Samanea_Lib/，Python 层框架)
        │  调用
        ▼
saman_interf / saman_dev / linuxapi     (Samanea_Platform/，Cython 编译的 .so)
        │  调用
        ▼
SPDK (用户态 NVMe 驱动)  或  Linux 内核 nvme 驱动
        │
        ▼
真实 SSD 硬件   或   FW 模拟器 (myrtle_fw*.elf)
```

四个关键点：

1. **测试脚本本身很薄**。绝大部分逻辑（发命令、下电、校验、出报告）都在 `Samanea_Lib` 里，脚本只是"编排步骤"。
2. **框架只能跑在 Linux 上**（依赖 `/dev/nvme*`、`dmesg`、`lspci`、SPDK、`sudo`）。当前你在 Windows 上打开的这个仓库只能用来读代码，跑不了。
3. **不需要真盘也能跑**：`--interface 1` 是模拟器模式，配合 FW 模拟器进程即可在本地跑通流程。这是新人最重要的入口。
4. 已编译的 `.so` 是 `cpython-37`，即框架绑定 **Python 3.7**（`install.sh` 装的 Anaconda3-2020.02 正好是 3.7）。

---

## 二、如何在本地跑少量 case

### 2.1 环境准备（一台 Linux 机器，CentOS/Ubuntu 均可）

```bash
git clone http://192.168.39.86:8000/sfxsw/samanea.git
cd samanea
sudo ./install.sh
```

`install.sh` 做的事（读一遍能省很多排错时间）：

| 步骤 | 内容 |
| --- | --- |
| 1 | 装 Anaconda3（Python 3.7），软链到 `/usr/bin/python3` |
| 2 | `git submodule update` 拉取 SPDK 源码到 `Samanea_Platform/spdk` |
| 3 | `pip install -r requirements.txt`（eventlet、paramiko、quarchpy 等） |
| 4 | 编译 SPDK：`./configure --without-isal && make` |
| 5 | 执行 `Samanea_Platform/build.sh`，用 Cython 把 `.pyx` 编译成 `.so` |
| 6 | 检查/安装 fio（要求 >= 3.13）、lsof、xfsprogs、sysstat 等 |

如果 `install.sh` 中途失败，可以单独重跑编译部分：

```bash
cd Samanea_Platform
sudo ./build.sh
```

> 常见坑（README 里有表）：Ubuntu 21.04 报 `No module named 'lsb_release'`；CentOS 8 报 `libaio.h: No such file`（`yum install libaio-devel`）；CentOS 8 的 `pkgdep.sh` 需要把 `PowerTools` 改成小写 `powertools`。

### 2.2 方式 A：模拟器模式跑 case（推荐新人先走这条）

不需要真盘。先另开一个终端把 FW 模拟器跑起来：

```bash
git clone http://192.168.39.86:8000/sfxsw/myrtle_fw.git
cd myrtle_fw
sudo ./x86-64_wout_build.sh      # 编译
sudo ./myrtle_fw*.elf            # 运行，然后在交互界面输入 mat
```

再回到 samanea，跑一个最短的 case：

```bash
cd samanea/Samanea_Scripts/Tool
sudo python3 Tool_WriteReadVerify.py --interface 1
```

`--interface 1` 的效果（见 `Samanea_Lib/TestBase.py:1266-1271`）：跳过真实 PCI 扫描，把设备伪造成 `0000:00:00.0`，`devCnt=1`，`saman_interf.Samanea_PCIe` 也不去校验 `/sys/bus/pci/devices/`。

> 仓库根目录的 `README.md` 里写的 `sudo python3 Tool_TestSpdkAdminCmds.py --interface 1` 已经过期——这个脚本在当前代码里不存在了，用 `Tool_WriteReadVerify.py` 代替。

### 2.3 方式 B：真盘模式

机器上插了 ScaleFlux 盘时：

```bash
cd samanea/Samanea_Scripts/Tool
sudo python3 Tool_WriteReadVerify.py --interface 0 --driverType 0 --devNum 0
```

注意 `--interface` 和 `--driverType` 是**两个正交的开关**，新人最容易搞混：

| 参数 | 值 | 含义 |
| --- | --- | --- |
| `--interface` | 0（默认） | 真实硬件，用 `lspci` 扫盘 |
| | 1 | 模拟器，伪造 PCI 地址 |
| `--driverType` | 0（默认） | SPDK 用户态驱动，走 `saman_interf` 直接发命令 |
| | 1 | Linux 内核 nvme 驱动，走 `/dev/nvme0n1` + nvme-cli |

SPDK 模式会把盘从内核驱动上摘下来绑到 uio/vfio；跑完想还给系统，用 SPDK 自带的脚本：

```bash
sudo ./setup.sh reset      # 还回内核 nvme 驱动
sudo ./setup.sh status     # 看当前绑定状态
```

### 2.4 "只跑少量" 的几个实用开关

框架里没有 `--loopTime`，循环次数是脚本内部 `self.testLoop = int(N * self.weight)` 算出来的，而 `weight` 由 `--testLevel` 决定（`Samanea_Lib/TestCase.py:415-448`）：

| `--testLevel` | weight | 场景 |
| --- | --- | --- |
| `PreCI` | 0.1 | **新人调试首选，循环次数最少** |
| `Daily` | 0.2 | 日常回归 |
| `PostCI` | 0.4 | 提交后 CI |
| `Default` | 1.0 | 默认 |
| `Stress` | 3.0 | 压力测试 |

所以调试时推荐：

```bash
sudo python3 TR_TestFIOTrim.py --interface 1 --testLevel PreCI --logPath /tmp/mylog/
```

其他常用参数：

- `--logPath`：日志目录，默认 `/samanlog/`
- `--logName`：指定日志文件名
- `--seed`：固定随机种子，用于复现问题
- `--devNum` / `--nsid`：选设备和 namespace（默认 0 / 1）
- `--runType`：默认 `offLine`。**注意**：只要命令行里出现 `--runType`，`SetTestPath.py` 就会去检查 matplotlib 版本并自动安装，本地调试建议不要带。
- `--disableLogger 1`：不落文件日志
- `--infoCheck 0`：关掉设备信息校验，减少启动噪音

完整参数列表见 `Samanea_Lib/TestBase.py` 的 `createOptParser()`（约 1141-1218 行），一共 50 多个，都是 `optparse` 定义的。

---

## 三、目录作用

### 顶层

| 路径 | 作用 |
| --- | --- |
| `Samanea_Scripts/` | **测试用例**。98 个子目录，每个是一个特性域，你写 case 就在这里 |
| `Samanea_Lib/` | **框架核心库**。TestBase/TestCase/IO/FIO/PowerCycle 等，脚本要用的能力都在这 |
| `Samanea_Config/` | 全局配置、常量、数据 pattern 文件 |
| `Samanea_Platform/` | **底层平台层**。Cython 写的 `.pyx` + SPDK 子模块，编译成 `.so` 供 Python 调用 |
| `System_Level/` | 系统级测试（性能测试、文件系统、OS 兼容性等），偏 shell 脚本 |
| `App/` | 第三方工具源码/包：fio、ltp、nvme-cli、sedutil、smartmontools 等 |
| `install.sh` | 一键安装环境 |
| `setup.sh` | SPDK 的驱动绑定脚本（`config` / `reset` / `status` / `cleanup`） |
| `CasesManager.xlsx` | 全部用例的总台账（Excel），由 `Samanea_Lib/CasesManager.py` 自动同步 |
| `generate_script.py` | 从 Excel 测试计划批量生成 case 脚本骨架 |
| `requirements.txt` | Python 依赖 |

### `Samanea_Lib/` 关键模块

按你大概率会用到的顺序：

| 文件 | 作用 |
| --- | --- |
| `TestBase.py` | 框架基座：命令行解析、日志、PCI 扫描、SPDK/内核驱动初始化、IO 队列、pattern 选择 |
| `TestCase.py` | 用例生命周期：`CatchException` 装饰器、步骤管理、`Summary()`、SMART 检查、结果上报 |
| `IO.py` | 读写 IO 封装（`samanea_write` / `samanea_read`），带数据校验 |
| `Buffer.py` | 数据 buffer 的创建与 dump（DMA buffer） |
| `FIO.py` | 封装 fio 工具，跑 workload |
| `NvmeCommands.py` / `NvmeCommandsBase.py` | NVMe 命令集封装（155KB，命令大全） |
| `SpecStruct.py` | NVMe 协议数据结构（Identify、Format 等），758KB，查协议字段用 |
| `PowerCycle.py` / `MasterPowerCycle.py` | 掉电测试（安全/非安全断电、IPMI、继电器、Quarch） |
| `Resets.py` | 各种复位（Controller Reset、Subsystem Reset、PCIe Hot Reset…） |
| `GarbageCollection.py` / `WearLeveling.py` / `FoldingFeed.py` | SSD 内部机制相关测试能力 |
| `GetLogPage.py` | SMART / 事件日志读取与解析 |
| `SFXVU.py` | ScaleFlux 厂商自定义命令（Vendor Unique） |
| `Performance.py` | 性能测试与数据分析 |
| `CasesManager.py` | 扫描脚本头部的 XML 标签，同步到 `CasesManager.xlsx` |
| `Common.py` | 通用工具函数 |
| `Config.py`（在 Samanea_Config） | 全局单例 `CONTENT` + `ConfigBase` |

`Samanea_Lib` 下的子目录是**数据文件**，不是代码：

- `FIOConfigs/` — fio 的 `.fio` 配置模板（JESD219、稳态、时延等）
- `FWFile/` — FW 相关辅助脚本（`mat.py`、`vu.py`、assert 解析）
- `TCGUnlockRangeFile/` — TCG 加密测试的解锁配置
- `XScope/` — 芯片寄存器调试工具集（含寄存器 XML 定义、customer_tools）
- `ItemsAnalysis/` — 结果分析用的数据

### `Samanea_Config/`

| 文件 | 作用 |
| --- | --- |
| `Config.py` | `CONTENT` 全局单例（设备信息、logger、测试结果，跨进程共享）、`ConfigBase`（testing/nvme/ftl/featureValue 五组常量）、`createExtendOptParser()`（脚本自定义参数） |
| `pattern/` | 46 个二进制数据 pattern 文件，文件名如 `00ffff00-3`，`-` 后是索引。写盘时用它们填充 buffer，用于压缩率控制和数据校验 |
| `FIO_CompressionRatioMapping.xlsx` | 压缩比与 fio 参数的映射表 |

### `Samanea_Platform/`

| 文件 | 作用 |
| --- | --- |
| `saman_interf.pyx` → `.so` | **最核心**。SPDK 封装：`Samanea_PCIe`（PCI 配置空间/驱动绑定）、`Samanea_Nvme`（admin/IO 队列、发命令、LPT 数据校验）、`SFX_WBT_BUFFER`（DMA buffer）、`Logger` |
| `saman_dev.pyx` → `.so` | 走 ScaleFlux 内核字符设备发 VU 命令 |
| `linuxapi.pyx` → `.so` | Linux 系统调用封装：libaio（`io_submit`/`io_getevents`）、`open`、trim ioctl |
| `sfx_interface.pxd` | Cython 头文件声明 |
| `src/` | C 语言实现层 |
| `spdk/` | SPDK 源码（git submodule） |
| `setup.py` / `build.sh` | Cython 编译入口 |

### `Samanea_Scripts/` 子目录命名规律

- **无前缀**：设备级/协议级用例。如 `Trim/`、`GarbageCollection/`、`PowerCycle/`、`Identify/`、`NameSpace/`、`Sanitize/`、`Compression/`、`WearLeveling/`
- **`Sys` 前缀**：系统级用例，跑在真实 OS 上。如 `SysFIO/`、`SysFileSystem/`、`SysKVM/`、`SysNvmeCli/`、`SysTCG/`
- **`Tool/` / `ToolBatch/`**：调试小工具，不是正式用例。**新人从这里开始读**
- **客户定制**：`AliCase/`、`TencentCase/`、`TencentOEM/`、`SysAppleAPI/`

---

## 四、一个 case 从启动到结束的完整调用链

以 `Samanea_Scripts/Tool/Tool_WriteReadVerify.py` 为例（写 8 个 LBA，读回来比对数据），这是最短的完整流程。

### 4.1 脚本源码

```45:80:Samanea_Scripts/Tool/Tool_WriteReadVerify.py
class Tool_WriteReadVerify(TestCase.TestCase):
    def __init__(self):
        super(Tool_WriteReadVerify, self).__init__()
        self.buffer = Buffer.Buffer(testCase=self)

    @TestCase.CatchException
    def run(self):
        ioexe = IO.IO(testCase=self)
        slba = options.slba
        cnt = options.cnt
        pattern = self.random.choice(self.patternList)
        writeBuf = self.buffer.createOneBuf(secCnt=cnt, pattern=pattern)
        ...
        ioexe.samanea_write(slba=slba, elba=slba+cnt-1, txCnt=cnt, writeBufList=writeBuf)
        readBuf = self.buffer.createOneBuf(secCnt=cnt, pattern=0x34343434)
        ioexe.samanea_read(slba=slba, elba=slba+cnt-1, txCnt=cnt,
                           writeBufList=writeBuf, readBufList=readBuf, dtCompare=True)

if __name__ == '__main__':
    caseIns = Tool_WriteReadVerify()
    caseIns.run
```

### 4.2 调用顺序

**阶段 0：路径引导（import 期）**

```python
sys.path.insert(0, re.search('.*Samanea_Scripts', os.path.dirname(os.path.realpath(__file__))).group())
import SetTestPath
```

`import SetTestPath` 不是普通 import，`Samanea_Scripts/SetTestPath.py` 的模块级代码会立刻执行：

1. 如果命令行带 `--runType`，检查并安装 matplotlib >= 3.2.1
2. 比对 `Samanea_Platform/platformversion` 里记录的 git commit 和 `.so` 时间戳 → **判断是否需要重新编译 Cython**
3. 检查 SPDK submodule 是否完整 → 需要就 `git submodule update` + `make`
4. 需要重编时执行 `Samanea_Platform/build.sh`
5. 最后 `setTestPath()` 把 `Samanea_Platform`、`Samanea_Lib`、`Samanea_Config`、`Samanea_Scripts` 都加进 `sys.path`

> 这就是为什么第一次运行会卡很久去编译——它在自动保证 `.so` 和源码同步。

然后：

```python
from Samanea_Lib import *      # 按 Samanea_Lib/__init__.py 的 __all__ 导入 50+ 个模块
from Samanea_Config import *   # 导入 Config
from Samanea_Platform import * # 导入 linuxapi / saman_interf / saman_dev
```

**阶段 1：自定义参数注册（模块级）**

```python
args_dict = {'slba': ['slba', 'int', '0', 'pass start lba'], ...}
options = Config.createExtendOptParser(args_dict=args_dict)
```

`Samanea_Config/Config.py:61-79` 用 `exec` 动态往 optparse 里加 `--slba`、`--cnt` 等脚本专属参数。

**阶段 2：`__init__` → 环境全部就绪**

`Tool_WriteReadVerify()` → `TestCase.__init__` → `TestBase.__init__`，`TestBase` 里按顺序做：

| # | 动作 | 涉及目录 |
| --- | --- | --- |
| 1 | `dmesg -C` 清内核 ring buffer | 系统 |
| 2 | `self.config = Config.ConfigBase()` 加载常量 | `Samanea_Config/Config.py` |
| 3 | `createOptParser()` + `parse_args()` 解析 50+ 个参数 | `Samanea_Lib/TestBase.py` |
| 4 | 把 options 拷成 `self.logPath`、`self.devNum` 等属性 | — |
| 5 | `updatePciInfo()`：`lspci` 扫盘，或 `--interface 1` 时伪造 | 系统 / `Config.CONTENT` |
| 6 | `createLog()` → `saman_interf.Logger` | `Samanea_Platform/*.so` |
| 7 | `setRandomSeed()` 设随机种子 | `Samanea_Lib/RandomDistribution.py` |
| 8 | **驱动初始化**：`driverType=0` 时绑定 PCI → `saman_interf.Samanea_PCIe` → `Samanea_Nvme` → 建 IO 队列 → `idfyCtrl()` 读设备能力；`driverType=1` 时 PCI reset + 等 `/dev/nvme*` 就绪 | `Samanea_Platform` + SPDK |
| 9 | 分配 VU buffer、读 DDR ECC 基线 | `Samanea_Platform` |
| 10 | `getOption()` 填充 `Config.CONTENT` 元信息，打印 `### Start Test Case: xxx ###` | `Samanea_Config` |

`TestCase.__init__` 再补上：起始时间、`bpass=True`、`insideStepId=0`、根据 `--compression` 和盘的压缩率从 `Samanea_Config/pattern/` 选出 `self.patternList`、`self.weight = getRunWeight()`、SMART 快照、`caseInitialization()`（向 Camphor Tree 数据库报 "Running"）。

**阶段 3：`caseIns.run` —— 注意没有括号**

```python
caseIns.run    # 不是 caseIns.run()
```

`CatchException` 是一个**描述符类**，不是普通装饰器函数。访问 `caseIns.run` 属性就会触发 `CatchException.__get__`（`Samanea_Lib/TestCase.py:125-164`），它内部才真正调用 `self.func(instance)`。所以写成 `caseIns.run()` 反而是错的（会执行两次或报错）。这是全框架最容易踩的坑。

`__get__` 的完整行为：

```
try:
    执行 run() 函数体
except:
    logger.error(traceback)
    instance.SetFail()
    instance.__del__()
    写 error_value_check.json
    raise
else:
    写 error_value_check.json
finally:
    logger.info(...) ; sync
最后: instance.Summary()      # 无论如何都会调用
```

**阶段 4：`run()` 里的业务动作**

| 代码 | 落到哪里 |
| --- | --- |
| `IO.IO(testCase=self)` | `Samanea_Lib/IO.py` |
| `self.buffer.createOneBuf(secCnt, pattern)` | `Samanea_Lib/Buffer.py` → `saman_interf.SFX_WBT_BUFFER`（分配 DMA 内存）→ 读 `Samanea_Config/pattern/xxx` 填充 |
| `ioexe.samanea_write(...)` | `IO.py` → `TestBase` 的命令封装 → `saman_interf.Samanea_Nvme` 提交 NVMe Write 到 IO 队列 → SPDK → 盘/模拟器 |
| `ioexe.samanea_read(..., dtCompare=True)` | 同上发 Read，回来后在 `.so` 层用 LPT（逻辑页表）比对读到的数据和写入 pattern，不一致就报 DMC（Data Miscompare） |
| `self.logger.info(...)` | `saman_interf.Logger` → 写文件 + stdout |

**阶段 5：`Summary()` 收尾**

`Samanea_Lib/TestCase.py:1903-1960`：

1. `checkSpeedAndWidth()` 检查 PCIe 链路速率/宽度（仅 `interface=0`）
2. `checkHWError()` 检查硬件错误
3. `recoverENV()` 恢复驱动绑定等环境
4. 打印 Test Summary 块（用例名、耗时、种子、结果）
5. `bpass` 且 dmesg 无 IO timeout → `Pass`，并删掉 debug 日志；否则 `Fail`
6. `recoverEnvSys()` + `__del__()` → SMART 差异对比、失败时 dump 事件日志、`writeResultToDataBase()` 上报 Camphor Tree（`10.35.20.186:9898`）

### 4.3 产物在哪

| 产物 | 位置 |
| --- | --- |
| 主日志 | `/samanlog/{脚本名}_{pci}_{时间戳}.log`（可用 `--logPath` 改） |
| debug 日志 | `/samanlog/{caseName}*_debug.log`，**Pass 时会被自动删除** |
| 错误信息 JSON | 脚本同目录下的 `error_value_check.json` |
| 性能数据 | `{logPath}/{caseName}_{时间戳}/` |
| 远端报告 | Camphor Tree 数据库（HTTP 上报） |

### 4.4 一图总结

```
python3 Tool_WriteReadVerify.py --interface 1
   │
   ├─ import SetTestPath ──▶ 检查/编译 .so、SPDK，设置 sys.path
   ├─ from Samanea_Lib/Config/Platform import *
   ├─ Config.createExtendOptParser() ──▶ 注册 --slba/--cnt
   │
   ├─ Tool_WriteReadVerify()
   │     └─ TestCase.__init__ ──▶ TestBase.__init__
   │            ├─ ConfigBase()              [Samanea_Config]
   │            ├─ createOptParser/parse     [TestBase]
   │            ├─ updatePciInfo()           [lspci 或伪造]
   │            ├─ createLog()               [saman_interf.Logger]
   │            └─ Samanea_PCIe/Samanea_Nvme [Samanea_Platform → SPDK]
   │
   ├─ caseIns.run  ──▶ CatchException.__get__
   │     ├─ run(): Buffer → IO.samanea_write → IO.samanea_read(dtCompare)
   │     │                        └─▶ saman_interf → SPDK → 盘/模拟器
   │     ├─ 写 error_value_check.json
   │     └─ Summary() ──▶ 硬件检查 / 环境恢复 / Pass-Fail / 上报数据库
   │
   └─ 退出（Fail 时 exit 1）
```

---

## 五、除了 Python，你还需要补哪些专业知识

按"上手必须"到"进阶"排序。

### 5.1 必须补（不补看不懂脚本在干什么）

**1. NVMe 协议基础** —— 权重最高

- Admin 命令 vs IO 命令的区别；SQ/CQ（提交队列/完成队列）、Queue Depth 是什么
- 核心命令：Identify、Get/Set Features、Get Log Page、Format NVM、Write / Read / Write Zeroes / Dataset Management(Trim)、Flush、Sanitize
- 概念：LBA（逻辑块地址）、Namespace / NSID、Sector Size（512 vs 4096）、Controller vs Namespace
- SMART / Health Log 里的关键字段
- 学习路径：先读 [NVM Express Base Specification](https://nvmexpress.org/specifications/) 的目录和命令章节，然后对照 `Samanea_Lib/SpecStruct.py` 里的结构体定义看。不用全背，会查就行。

**2. SSD 内部工作原理**

- NAND 的基本单位：Page / Block / Plane / Die，为什么"不能覆盖写，只能先擦后写"
- FTL（Flash Translation Layer）、L2P/LPT 映射表
- **GC（垃圾回收）**、**Wear Leveling（磨损均衡）**、**WAF（写放大）**、**OP（预留空间）**
- Read Disturb、Data Retention、Program/Erase Cycle
- ScaleFlux 特有：**在线压缩**（这就是为什么框架里到处是 `compression` / `patternList` / 压缩率映射表）
- 这些名字直接对应 `Samanea_Scripts/` 的目录名：`GarbageCollection`、`WearLeveling`、`ReadDisturb`、`Folding`、`L2P`、`Compression`

**3. Linux 系统与命令行**

- `lspci`、`dmesg`、`lsblk`、`fdisk`、设备文件 `/dev/nvme0n1`
- `sudo` / 权限 / 内核驱动绑定与解绑（`/sys/bus/pci/drivers/`）
- 基本 shell 脚本读写能力（`install.sh`、`setup.sh`、`System_Level/` 大量是 shell）
- systemd / rc.local 自启动（`Samanea_Lib/Auto.py` 用它实现断电后自动续跑）

**4. `nvme-cli` 工具**

`nvme id-ctrl`、`nvme smart-log`、`nvme format`、`nvme list`。这是手工验证盘状态最快的方式，调试时你会一直用。

**5. fio**

存储测试的事实标准工具。要会看 `.fio` 配置里的 `rw`、`bs`、`iodepth`、`numjobs`、`ioengine`、`runtime`，会读 fio 输出的 IOPS / 带宽 / 延迟。参考 `Samanea_Lib/FIOConfigs/*.fio`。

### 5.2 Python 侧需要补的（框架用了一些不常见的用法）

| 主题 | 为什么需要 | 在哪出现 |
| --- | --- | --- |
| **描述符协议**（`__get__`） | 不懂就看不懂 `caseIns.run` 为什么不加括号 | `TestCase.CatchException` |
| `optparse`（老库，非 argparse） | 所有命令行参数 | `TestBase.createOptParser()` |
| 多线程 / 多进程 | 并发 IO、后台压测 | `SamaneaThread` / `SamaneaProcess` |
| `ctypes` / 字节序 / `struct` | 解析 NVMe 返回的二进制数据 | `SpecStruct.py`、`StructureBase.py` |
| 十六进制与位运算 | 命令字段几乎全是位域 | 到处都是 |
| `os.system` / `subprocess` | 框架大量调外部命令 | 全局 |
| **Cython 基础**（读懂即可） | `.pyx` 是 Python 调 C 的桥梁 | `Samanea_Platform/*.pyx` |

### 5.3 进阶（做到一定深度再补）

- **SPDK**：用户态 NVMe 驱动的原理、hugepage、uio/vfio、轮询模式
- **PCIe**：链路速率（Gen3/4/5）、Lane 宽度、配置空间、AER、Hot Reset
- **C 语言**：改 `Samanea_Platform/src/` 或调 SPDK 时需要
- **TCG Opal / 加密**：`Samanea_Scripts/TCG/`、`sedutil`
- **性能测试方法论**：JESD219 workload、稳态（Steady State）、QoS/尾延迟
- **虚拟化**：SR-IOV、KVM（`SysKVM/`）、VMware（`SysVMware/`）
- **Jenkins / CI**：框架有 `--jenkinsInfo`、`--runType`、Camphor Tree 上报，回归都是 CI 触发的

### 5.4 建议的学习路线（约 2-3 周）

| 阶段 | 做什么 |
| --- | --- |
| 第 1-3 天 | 装环境，用 `--interface 1` 把 `Tool_WriteReadVerify.py` 跑通，读懂它每一行；同时补 NVMe 基本命令概念 |
| 第 4-7 天 | 读 `TestBase.createOptParser()` 和 `TestBase.__init__`，搞清楚参数和初始化顺序；读 `CatchException` + `Summary()`，搞清楚 Pass/Fail 判定 |
| 第 2 周 | 读 `IO.py` / `Buffer.py` / `FIO.py`，理解一次读写在框架里怎么流转；补 SSD 内部原理（GC/WAF/FTL） |
| 第 3 周 | 挑一个特性目录（建议 `Trim/`，用例短且概念清晰）通读 5-10 个 case；然后照着 `generate_script.py` 生成骨架，自己写一个新 case |

### 5.5 新人常见坑清单

1. `caseIns.run` **不能加括号**
2. 几乎所有脚本都要 `sudo`
3. 调试时用 `--testLevel PreCI` 减少循环，用 `--seed` 固定随机数以便复现
4. 本地调试**不要带 `--runType`**，它会触发 matplotlib 自动安装
5. SPDK 模式跑完盘会"消失"（被绑到 uio），用 `sudo ./setup.sh reset` 还回内核
6. **Pass 的用例 debug 日志会被自动删掉**，想留证据先手工拷走
7. 第一次运行会长时间无输出，那是 `SetTestPath` 在编译 SPDK 和 Cython
8. 新写的 case 记得补齐文件头的 `<SCRIPTNAME>` / `<DESCRIPTION>` / `<STEPS>` / `<MODULES>` / `<LEVEL>` 标签，`CasesManager.py` 靠它同步 `CasesManager.xlsx`，CI 靠它调度
