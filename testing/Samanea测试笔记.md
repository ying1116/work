# Samanea 测试笔记

## 跑单条测试脚本（Run testfile）

```bash
python3 <tstfile> -h

# 示例
python3 xxx.py --testLevel=0.1 --currentFWBranch active-dev --fwRepo aspen_fw
```

常用参数：

| 参数 | 含义 |
| --- | --- |
| `--pciPort` | 指定跑哪张卡，如：02:00.0,04:00.0 |
| `--testLevel` | 权重，默认 100%。比如脚本是 10 个 loop，传 `--testLevel=0.2` 后跑 2 个 loop |
| `--infoCheck` | 默认是 1，会做 infocheck；如果传 0，则 skip infocheck |
| `--logpath` | script log 路径，默认是 `/samanlog/` |
| `--seed` | 指定随机 SEED |

## Rerun（Jenkins / Camphor Tree）

```
****** Random Seed is 269183 ******
python3 ./Samanea_Scripts/SysCompatibility/SYS_CMPT_FWUpgradeWithLongTimeIO.py --currentFWBranch release/rc_K05 --fwRepo ql_fw_main --seed 269183
```

说明：这是升级类脚本，需要添加 `--currentFWBranch release/rc_K05 --fwRepo ql_fw_main`；如果普通 IO 脚本，不需要。

run type 示例：`--runType "Daily Regression"`

## 用 tmux + minicom 后台记录串口 log

```bash
sudo tmux new-session -d -s quincelite_session 'sudo minicom -w -D /dev/ttyCH343USB0 -C /home/tcnsh/farm/10.35.40.87/log/UK000B65/SYS_TCG_TrimMixSetupLockingRangeWithFS.py/minicom.log'
sudo tmux send-keys -t quincelite_session C-A N
sudo tmux attach -t quincelite_session
```

详细 tmux/minicom 用法见 [ssd/常用命令](../ssd/常用命令.md)。

## 压力 case 设计思路：RMW + TRIM + GC 交织

见 [ssd/常见问题记录](../ssd/常见问题记录.md#rmw--trim--gc-交织压力case-设计思路)。

## 工具与链接

- pynvme：<https://github.com/pynvme/pynvme>
- LVM（Logical Volume Manager，逻辑卷管理器）基础知识见 [ssd/SSD基础知识](../ssd/SSD基础知识.md#lvm-接管-ssdpvvs-直接分区格式化-fio-读写)
- Debug case 示例：SPF_lvmSwapAutoMount.py
- 收集 evtlog：`Tool/Tool_EventLogDump.py`（见 [ssd/常见问题记录](../ssd/常见问题记录.md#取-evtlog-命令)）

## 待办 / TODO

- fio 命令参数：熟练掌握每个 flag 的含义
- case debug + root cause 理解
- 梳理 testrun 的 workflow
- 使用 setup 脚本刷自己的机器：TODO
- R3 daily test：熟悉整个流程操作
- Aspen daily test 选中的 customer case 很少：可否单独开一版关于 tool 的（开之前将脚本 review，除了 customer tool 下，是否包含其他脚本）
- AI 查看 tool 支持的 flag，然后 review 测试脚本，确认是否覆盖，可否行？

## 事件 log 文件命名

dump 出来的 log 形如：

```
nvme0_nand_eventLogDump2026-08-27_11-29-58-27.779.949426651001.log
```

分为 evtlog / norlog 等（dump 命令见 [ssd/常见问题记录](../ssd/常见问题记录.md#取-evtlog-命令)）。
