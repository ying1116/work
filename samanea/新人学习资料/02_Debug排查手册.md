# Debug 排查手册

写给：拿到一个 fail 的 case，不知道从哪下手的场景。本手册讲的是**通用排查方法论**，不针对具体某个脚本；具体到某个测试目录/脚本的"这个脚本 fail 了该查什么"，请看对应的 `0x_xxx_学习指南.md`（如 [03_SysFIO_学习指南.md](03_SysFIO_学习指南.md)）。

## 总体排查流程

```mermaid
flowchart TD
    Start["case 报 Fail"] --> Step0["Step0: 打开 error_value_check.json"]
    Step0 --> Step1["Step1: 看异常类型\n定位问题大类"]
    Step1 --> Step2["Step2: 看主日志\n定位到具体哪一步Step报错"]
    Step2 --> Step3["Step3: 对照脚本源码\n看这一步在做什么"]
    Step3 --> Branch{"属于哪类失败？"}
    Branch -->|"FIO IO失败"| BranchFio["查FIO日志/输出文件"]
    Branch -->|"数据不一致DMC"| BranchDmc["查verify dump+复现参数"]
    Branch -->|"断电/PF恢复失败"| BranchPf["查dmesg+PCIe链路+PowerCycle日志"]
    Branch -->|"infoCheck报错"| BranchInfo["查SMART/sfx-status前后对比"]
    Branch -->|"环境/安装类"| BranchEnv["查sfx-tools版本/依赖安装日志"]
    BranchFio --> Cmd["Step4: 到现场机器执行命令验证"]
    BranchDmc --> Cmd
    BranchPf --> Cmd
    BranchInfo --> Cmd
    BranchEnv --> Cmd
    Cmd --> Conclude["Step5: 得出root cause初步结论"]
```

---

## Step 0：先打开两个自动生成的文件

不管哪个 case fail，框架都会自动生成这两个文件，**永远先看这两个**，比翻长长的日志快得多。

### 0.1 `error_value_check.json`

位置：**脚本所在目录**（和 `.py` 文件同级），文件名固定。每次运行（Pass 或 Fail）都会写。

字段含义：

| 字段 | 正常值 | 异常时代表什么 |
| --- | --- | --- |
| `DMC` | `None` | `True` — 发生了数据不一致（Data MisCompare），是最严重的一类问题，说明写进去的数据和读出来的不一样 |
| `CommandTimeout` | `None` | `True` — 有 NVMe 命令超时未响应，通常意味着盘卡住/固件异常/链路问题 |
| `CFS` | `None`/空 | 有值 — Controller Fatal Status 寄存器非零，说明控制器进入了致命错误状态 |
| `EventFile` | `[]` | 有内容 — 记录了事件日志 dump 文件的路径，通常在断电/异常场景下会生成，值得打开看 |
| `TelemetryFile` | `[]` | 有内容 — telemetry 数据 dump 文件路径，问题更复杂、需要深入分析时才会用到 |

看到 `DMC=True` 或 `CommandTimeout=True`，基本可以确定问题方向，不用再猜。

### 0.2 主日志文件

位置：`/samanlog/{脚本名}_{pci}_{时间戳}.log`（除非用了 `--logPath` 改过路径）。**Fail 的 case 这个日志会被完整保留**（Pass 的话调试日志会被自动删除，所以复现问题要趁 Fail 状态赶紧拷走）。

打开后建议直接搜索关键字定位，而不是从头读：

```bash
grep -n -iE "error|fail|exception|traceback|timeout" /samanlog/{case}_*.log
```

重点看：
- 最后一次出现的 `Step%s:` 或 `stepStart/stepEnd` 附近的日志，就是失败发生的那一步
- Python 的 `Traceback (most recent call last):` 块，从下往上看抛出的是哪个异常类

---

## Step 1：认异常类型，判断问题大类

`Samanea_Lib/SamaneaError.py` 定义了以下异常类，脚本抛出哪个异常，就基本说明了问题属于哪一类：

| 异常类 | 语义 | 该往哪个方向想 |
| --- | --- | --- |
| `DataMisCompare` | 数据不一致（读出的数据 ≠ 写入的数据） | 数据完整性问题，优先级最高。检查 verify pattern、LBA 范围、是否叠加了断电/GC 场景 |
| `CaseFail` | 通用用例失败，**最常见** | 具体原因要看抛出位置的上下文日志，语义比较宽泛 |
| `CompareError` | 通用比较失败（如两次 SMART 值对不上、FIO 输出不符合预期） | 看比较的是哪两个值，通常是"预期 vs 实际"不符 |
| `GetValueError` | 从设备/命令获取的值不符合预期（如寄存器状态、继电器状态） | 设备状态问题，可能是硬件本身或命令执行链路有问题 |
| `TimeoutFail` | 操作超时 | 命令没在预期时间内完成，检查盘是否卡住、系统负载是否过高 |
| `WRError` | 某个 LBA 的读/写操作失败 | 精确到具体 LBA，可结合 `DataMisCompare` 一起看 |
| `VUFail` | Vendor Unique（厂商自定义）命令失败 | 通常是测试注入类操作没成功，比如故障注入没生效 |
| `SystemCmd` | 系统命令执行失败（如 `os.system` 返回非零） | 先看命令本身能不能在现场手动跑通，很多时候是环境/权限问题 |
| `ProcessReturn` | 子进程返回值异常 | 一般出现在脚本调用了别的脚本/进程的场景 |
| `EnvError` | 环境不满足要求 | 消息会带 "Please check the environment!" 前缀，优先检查环境搭建、依赖版本 |
| `InputParameterError` / `BufferSize` / `ConfigError` | 入参/Buffer/配置类问题 | 通常是调用方式或参数传错，较少是产品本身的 bug |
| `ExceptError` | 未归类的异常 | 兜底类型，具体看抛出点的上下文 |

**记忆技巧：** 看到 `DataMisCompare`/`WRError` → 往"数据完整性"想；看到 `TimeoutFail`/`CommandTimeout` → 往"盘卡住/链路问题"想；看到 `EnvError`/`SystemCmd` → 往"环境搭建/权限"想；剩下大部分 `CaseFail`/`CompareError`/`GetValueError` 都需要结合脚本上下文具体分析。

---

## Step 2：结合日志层级，定位到具体现场

框架会在案例日志目录下（`createCaseLogHierarchy()` 建的目录结构）自动收集这些子日志，按需去查：

```
{logPath}/{脚本名}_{时间戳}/
├── FIOLog/                  fio相关日志
├── SystemMessage/           dmesg / /var/log/messages 的初始快照+实时抓取
├── TopCPULog/                top命令周期采样
├── MemLog/                   内存使用周期采样
└── {设备序列号}/
    ├── IOStatLog/            iostat周期采样
    ├── PCIeLog/              lspci -vvv 周期采样（链路速率/宽度）
    ├── SFXStatusLog/         sfx-status周期采样
    ├── SmartLog/             nvme smart-log周期采样
    └── SmartLogAdd/          sfx-nvme smart-log-add周期采样
```

这些日志通常是**"初始快照 + 周期采样"**的模式（需要 `--dataCollectionInterval` 参数开启），价值在于**前后对比**：例如 `SmartLog/` 里初始和最新两份 SMART，对比 Critical Warning、温度、错误计数是否发生了变化。

---

## Step 3：对照脚本源码，理解这一步在做什么

拿到大致的失败位置后，回到脚本源码找到对应的 Step，理解它当时在调用什么命令/API。一个脚本通常会这样写：

```python
self.stepStart()
self.logger.info("Step%s: xxx" % self.insideTestStep)
... 具体操作 ...
self.stepEnd()
```

日志里的 `Step%s:` 文本和源码里的 `self.stepDescription` 字典是对应的，从日志反查源码很直接。

---

## Step 4：按失败类型分支，到现场机器执行命令验证

### 4.1 FIO 相关失败（IO 跑挂/verify 失败）

- 先看 FIO 的输出：脚本运行目录下的 `output_*.sum` 或指定的 `output=` 文件，搜索 `err=` 字段是否非 0
- `verify failed` / `Expected CRC` 等字样代表数据校验不过，属于 DMC 类问题
- 现场复现：拿到脚本用的 `mode`/`blockSize`/`iodepth`/`offset` 等参数，手动跑一次同样的 `sudo fio ...` 命令观察

### 4.2 数据不一致（DMC / verify fail）

- 记录下失败时的 LBA/offset、pattern、seed（框架支持 `--seed` 固定随机种子复现）
- 检查这次运行是否叠加了特殊场景（断电、GC 触发、FW 升级中），DMC 往往不是孤立发生的
- 查看 `SmartLog/` 里 Critical Warning 是否变为 Media Error

### 4.3 断电（PF）恢复失败

- `dmesg -T` 查是否有 `nvme.*timeout`、`nvme.*reset`、PCIe 相关报错
- 查 `PCIeLog/` 前后的链路速率/宽度是否掉速（如 Gen4→Gen1）
- 确认设备恢复后是否重新出现在 `nvme list`/`lsblk` 里，如果设备名变了（PCI 重新编号），要注意脚本/命令是不是还指向旧的 `/dev/nvmeXnY`
- 查 `error_value_check.json` 里的 `EventFile`，里面通常有断电前后的事件记录

### 4.4 `infoCheck` 报错（前后状态对比不一致）

- `infoCheck=1` 会在 case 前后自动跑 dmesg 关键字扫描 + SMART/`sfx-status` 对比，报错信息通常会直接指出哪个字段变化了
- 对照 `SmartLog/`、`SFXStatusLog/` 的前后快照，人工确认变化是否合理

### 4.5 环境/安装类失败（`EnvError`/`SystemCmd`）

- 检查 `sfx-tools` 是否已正确安装：`sudo sfx-status -v`
- 检查脚本依赖的 shell 脚本/工具是否存在、有无执行权限
- 手动执行日志里报错的那条命令，看真实报错信息（框架里很多是 `os.system()` 调用，返回码之外的具体报错要自己跑一遍才能看到）

---

## Step 5：现场排查常用命令速查

拿到一台失败的机器，建议按下面顺序执行（每条命令花不了几秒，先把信息收集全再分析）：

```bash
# 1. 先看框架自动记录的问题摘要（在脚本同目录）
cat error_value_check.json

# 2. 盘的综合状态：Critical Warning、物理空间使用率、压缩率
sudo sfx-status /dev/nvme0n1

# 3. 标准SMART健康信息：介质错误、温度、通电时间
sudo nvme smart-log /dev/nvme0n1

# 4. ScaleFlux扩展SMART：擦写失败计数、磨损均衡等内部计数器
sudo sfx-nvme sfx smart-log-add /dev/nvme0n1

# 5. NVMe错误日志条目
sudo nvme error-log /dev/nvme0n1

# 6. 控制器/命名空间身份信息（型号、固件版本、容量）
sudo nvme id-ctrl /dev/nvme0n1
sudo nvme id-ns /dev/nvme0n1

# 7. 内核日志，看有无IO超时/PCIe异常
dmesg -T | tail -200

# 8. PCIe链路状态（速率/宽度是否正常）
sudo lspci -vvv -s {bus_id}

# 9. 设备是否都还在（断电/复位后确认盘有没有重新枚举出来）
sudo nvme list
lsblk
```

**看数值时的基本判断：**

| 命令/字段 | 正常应该长什么样 | 出问题时长什么样 |
| --- | --- | --- |
| `sfx-status` → Critical Warning | `0` | 非 0，如 `Media error`、`Available spare` 等文字提示 |
| `nvme smart-log` → media_errors | `0` 或长期不增长 | 相对上次快照有明显增长 |
| `nvme smart-log` → temperature | 在产品规格范围内（通常远低于 85°C 告警线） | 接近或超过温度告警阈值 |
| `lspci -vvv` → LnkSta | `Speed 8GT/s (ok), Width x4 (ok)` 类似的 `ok` 状态，速率符合盘规格 | 出现 `downgraded`，或速率/宽度低于预期 |
| `dmesg` | 无 `I/O error`/`Call Trace`/`nvme.*timeout` | 出现上述关键字，说明内核层已经发现异常 |

---

## Step 6：写排查记录的建议格式

排查完之后，建议记录下来（哪怕只是自己的笔记），方便以后遇到类似问题快速复用：

```
Case名称：
异常类型（SamaneaError）：
失败发生的Step：
error_value_check.json关键字段：
dmesg/SMART异常现象：
现场执行过的命令与结果：
初步结论/root cause方向：
是否可复现（用的--seed）：
```

---

## 常见误区提醒

1. **不要只看 Traceback 的最后一行就下结论**——框架的 `CatchException` 会包一层，真正有意义的异常信息往往在 Traceback 中间，是脚本自己 `raise` 的那一行。
2. **Pass 的 case debug 日志会被自动删除**，如果你怀疑某个 case 是"偶发失败"，想留证据分析，记得在它还是 Fail 状态时就把日志拷走。
3. **断电类测试后设备名可能会变**（PCI 重新编号），如果发现"命令找不到设备"，先确认设备是否还在，别急着当成 bug。
4. **DMC 不代表 100% 是产品 bug**，也可能是测试脚本本身的 pattern/校验逻辑有问题，但这种情况优先级依然很高，需要认真复现和确认。
