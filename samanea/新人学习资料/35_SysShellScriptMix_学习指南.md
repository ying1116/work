# `Samanea_Scripts/SysShellScriptMix/` 学习指南

> 编号为 `35`（衔接已有 01–17 号系列文档之后的一篇专项补充文档）。目录名 `SysShellScriptMix` 同样以 `Sys` 开头，但和目录里几乎每一个文件的实际内容一样——它并不属于 Samanea 的 Python `TestCase` 体系，这一点是本篇要重点说清楚的地方。

## 这个目录测的是什么

先说清楚一个和之前所有 `Sys*` 目录都不一样的事实：**这个目录里 17 个文件，15 个是纯 Shell 脚本（`.sh`），1 个是无扩展名的纯文字人工测试说明（`SYS_SS_Raid_SecureErase_ManualTest`），只有 1 个是继承了 `TestCase.TestCase` 的 Python 脚本（`SYS_SS_MixSystemPFRebootIO.py`）**。也就是说，这个目录里绝大多数"用例"根本不走 `caseIns.run`、`@TestCase.CatchException`、`self.logger`/`self.systemCmd`、`error_value_check.json`、`weight`/`testLevel` 这一整套框架机制——它们就是可以直接在测试机上 `sudo ./xxx.sh` 跑起来的普通 Shell 脚本，用最朴素的 `nvme`/`fio`/`ipmitool`/`sfx-status` 等命令行工具拼出测试逻辑，靠 `exit 0`/`exit 1` 和 echo 出来的文本日志判定结果。

**为什么会存在这样一个目录？** 代码本身给出了几条比较直接的线索，客观列出（不做过度推测）：

1. **正在被迁移到框架里的痕迹**：目录里同时存在 `SYS_SS_MixSystemPFRebootIO.sh`（作者 Cai Xuemei，历史记录 `<2022-7-28>`）和 `SYS_SS_MixSystemPFRebootIO.py`（作者 Carl Zhou，历史记录 `<2024-12-11>`，继承 `TestCase.TestCase`，见下方第 73 行）——同一个测试意图，先有 Shell 版本，两年多后才被重写成 Python 框架版本，是"Shell 脚本正逐步被迁移进 Samanea 框架，旧版本仍留在原地"的直接证据。
2. **命名和作者信息透露出"外部来源"**：目录里近一半脚本以 `ali_` 为前缀，多个脚本头部注释写着 `This script is used for DC/Reboot with I/O test of Aliflash v3` 和 `Author: AlexLee@ShannonSystems`（`ShannonSystems` 是另一家存储厂商，`Aliflash` 指向客户/项目代号）——说明这批脚本很可能是**从别处（客户环境或另一套代码库）直接搬运/移植过来**的，并非 Samanea 原生设计。
3. **手动测试说明文档的存在**：`SYS_SS_Raid_SecureErase_ManualTest` 干脆没有代码，只是一份中文 checklist，来源注明 `From MYR-10278`（一个具体的 issue 编号）——说明这个目录也承担着"临时性验证需求的落脚点"这个角色。

综合来看，这个目录更像是一个**"历史遗留 + 客户/外部提供 + 快速验证脚本"的混合收纳箱**（目录名里的 `Mix` 也呼应了这一点），而不是像 `SystemPF`、`SysFIO` 那样一开始就按照框架规范统一设计的专项目录。

## 前置概念：Shell测试脚本的运行方式

### 怎么运行

这个目录里的脚本有两种调用方式，读代码时要先分清楚是哪一种：

| 调用方式 | 代表脚本 | 特点 |
| --- | --- | --- |
| **本机直接跑** | `ali_disk_reboot.sh`、`ali_power_reset.sh`、`ali_disk_cycle_V1.2.sh`、`ali_writeAndreadWithVerify.sh`、`ali_ext4WithVerify.sh`、`ali_checkSfxToolInfo.sh`、`ali_sfxCapInfo.sh`、`SYS_SS_RandBSQD4ThreadsWith512SS.sh`、`fwupdowntest-nvmecli.sh` | 就是普通 Shell 脚本，`sudo ./xxx.sh [参数]`，在被测机器本地直接执行 `fio`/`nvme`/`ipmitool` 等命令，没有"主控机"和"被测机"的区分 |
| **远程受控（master 触发）** | `SYS_SS_MixSystemPFRebootIO.sh`、`SYS_SS_Raid_RebootMixDC.sh` | 在一台"master machine"上执行 `./xxx.sh --host <被测机IP>`，脚本内部全部通过 `remote_cmd`（本质是 `ssh $host "..."`）把命令发到被测机上跑；这种写法是因为脚本自己要把被测机断电/重启，master 机器必须留在外面才能在被测机重启后继续发命令、检查状态 |

### 和 Python 框架 `caseIns.run` 的本质区别

| 维度 | Python 框架（`TestCase.TestCase`） | 本目录 Shell 脚本 |
| --- | --- | --- |
| 入口 | `caseIns.run`（访问属性触发 `CatchException` 描述符） | 直接执行 `.sh` 文件，Shell 从头跑到尾 |
| 失败判定 | 抛 `SamaneaError.CaseFail`/`DataMisCompare` 等异常，框架统一捕获 | `exit 1` + echo 一行 `log_error`/`echo "...FAIL"`；有的脚本甚至把结果写进一个 `result.log` 文本文件，靠里面有没有 `pass`/`fail` 关键字判定，脚本自身不一定会用非零码退出 |
| 断点续跑（脚本会把自己所在的机器断电/重启） | `self.pcexe.powerCycle(cont={...})` 把状态存进 `cont` 字典，`self.powerCycle` 标记重启前/后分支 | 见下方"自恢复机制"——用 `/etc/rc.local` + 进度文件实现，是本目录最有代表性的写法 |
| 日志/结果留存 | `error_value_check.json`、`drive_info.json`、日志目录规范统一 | 各脚本各写各的：`.log`/`.sum`/`count.txt`/`result.log`，格式不统一，需要读脚本才知道结果存在哪 |
| 环境信息采集 | `infoCheck`、`SpecStruct` 等封装好的接口 | 直接手写 `lspci`/`nvme smart-log`/`sfx-status` 并用 `awk`/`grep` 抠字段 |

### 断点续跑的shell版实现：`/etc/rc.local` + 进度文件

`SystemPF` 系列 Python 脚本靠 `cont` 字典解决"脚本把自己跑的机器断电/重启，进程会被杀死"这个问题；本目录里 `ali_disk_reboot.sh`/`ali_power_reset.sh`/`ali_disk_cycle_V1.2.sh`/`SYS_SS_Raid_RebootMixDC.sh` 这几个"本机自我重启"类脚本，用的是更朴素的 Shell 手段：第一次运行时把"重启后再执行一次自己"这条命令追加进 `/etc/rc.local`（`echo "sh xxx.sh" >> /etc/rc.local`）；用一个 `count.txt` 文件记录当前跑到第几轮（每轮往文件里 `echo` 一行，用 `wc -l` 数行数当计数器）；脚本末尾主动 `reboot`/`ipmitool power cycle`，进程被杀死；机器重启后 `rc-local` 服务自动重新执行脚本，读 `count.txt` 接着跑；跑满预设轮数后用 `sed -i '$d' /etc/rc.local` 把自唤醒那一行删掉，才算真正结束。**读这几个脚本最快的抓手**就是找到 `count.txt`/`/etc/rc.local` 相关的几行，理清"断点续跑"骨架，剩下的都是每轮具体做什么 IO/检查。

### 公共函数库：`sfx-common.sh`

只有 `SYS_SS_` 前缀的两个脚本会 `source` 这个库（`ali_` 前缀脚本都是自己在文件内部重复定义同名的小函数，如 `FIO_disk()`/`PS_FIO()`，这也从侧面印证了它们和 `SYS_SS_` 脚本不是同一批人写的）。目录里看到的 `sfx-common.sh` 其实是一个 **git 符号链接**，真正内容在 `System_Level/Common_Module/sfx-common.sh`，说明它是被多个 Shell 测试目录共享的项目级公共库，不是这个目录专属的。它提供的公共函数大致分几类：

| 分类 | 代表函数 | 作用 |
| --- | --- | --- |
| 日志 | `log_info`/`log_error`/`log_warn`/`log_debug` | 统一带时间戳的 echo 输出 |
| 远程执行 | `remote_cmd`、`remote_cmd_resultCheck` | 通过 `ssh $host` 在被测机上跑命令，后者会额外检查返回码，失败直接 `exit 1` |
| 断电/重启控制 | `remote_reboot`、`remote_powerCycle`、`remote_gsd`、`wait_machine_ready` | 分别对应软重启/继电器或IPMI断电/优雅关机+网络唤醒，`wait_machine_ready` 轮询直到机器能被 SSH 连通（超时30分钟） |
| 设备信息 | `get_name`、`get_bus_info` | 根据卡序号拼出 `/dev/nvmeXn1` 等路径，以及查询对应的 PCIe bus 号 |
| 状态校验 | `check_device_ready`、`check_TCG_statusAndUnlock`、`check_smart_log`、`check_smart_log_add` | 设备就绪轮询、TCG锁定范围自动解锁、SMART/SMART-log-add 前后 diff 校验（内置一份关键字段的合理性规则表） |
| 其它工具 | `get_test_compress_percentage`、`drop_0_for_update`、`compare_io_result`、`verify_logs` | 按压缩比推算 fio 填充百分比、检测固件升级期间 IO 是否掉0、比较多次 fio 结果的带宽差异、扫描内核日志里的 `Call Trace`/`[ERR` 等关键字 |

---

## 子分类

| 分类 | 特征 | 核心测试意图 | 代表脚本 |
| --- | --- | --- | --- |
| 1. 断电/重启混合长稳（本机自恢复） | `ali_disk_reboot.sh`、`ali_power_reset.sh`、`ali_disk_cycle_V1.2.sh`、`dcprepare_disk_V1.2.sh`（配套预处理脚本） | 靠 `/etc/rc.local`+`count.txt` 实现断点续跑，循环上千次 reboot/ipmitool power cycle/power reset，叠加 4K/1M fio 压力，跑完后用 md5 核对数据完整性 | `ali_disk_reboot.sh`（建议第一个读） |
| 2. 断电/重启混合长稳（远程受控） | `SYS_SS_MixSystemPFRebootIO.sh`（及同名 `.py`）、`SYS_SS_Raid_RebootMixDC.sh` | master机通过 `--host` 远程控制被测机，依赖 `sfx-common.sh`，随机在 `reboot`/`ipmitool power cycle`/DC 之间切换，每轮后检查 critical_warning/media_errors | `SYS_SS_MixSystemPFRebootIO.sh` |
| 3. 长稳 FIO 压力 + 数据一致性校验（不断电） | `ali_writeAndreadWithVerify.sh`、`ali_ext4WithVerify.sh`、`SYS_SS_RandBSQD4ThreadsWith512SS.sh` | 靠 fio 自带 `-verify`（md5/crc32等）或输出文件里的 `err= 0` 关键字判定数据完整性，覆盖裸盘/ext4文件系统/512扇区等场景，跑2-5天 | `ali_writeAndreadWithVerify.sh` |
| 4. 客户工具输出正确性校验 | `ali_checkSfxToolInfo.sh`、`ali_sfxCapInfo.sh` | 后台压力IO叠加下，每隔30秒(或5秒)轮询 `sfx-status`/`sfx-cap-info`，逐字段比对是否符合预期值/合理区间 | `ali_checkSfxToolInfo.sh` |
| 5. 固件升级/降级循环 | `fwupdowntest-nvmecli.sh` | 纯用标准 `nvme-cli`（`fw-download`+`fw-commit`）反复升降固件，叠加后台 fio+iostat，最后用 md5 基线核对数据 | `fwupdowntest-nvmecli.sh` |
| 6. 热插拔（人工介入） | `ali_nvme_hot_plug.sh` | 交互式脚本，跑到插拔环节会 `read -p` 停下来等人工物理插拔盘，再继续巡检 SMART/PCIe 链路 | `ali_nvme_hot_plug.sh` |
| 7. 纯人工测试说明（无代码） | `SYS_SS_Raid_SecureErase_ManualTest` | 不是脚本，是一份 RAID 卡+SecureErase 场景的人工执行 checklist | `SYS_SS_Raid_SecureErase_ManualTest` |
| 8. 辅助工具/公共库（非独立用例） | `sfx-common.sh`（符号链接，公共函数库）、`get_data.sh`（把 iostat 日志转成性能趋势数据，被 `fwupdowntest-nvmecli.sh`/`ali_nvme_hot_plug.sh` 调用） | 不单独构成测试场景，是被其它脚本引用的基础设施 | 归入被调用它们的脚本一起读 |

---

## 4 个代表脚本精读

### 1. `ali_disk_reboot.sh` — Shell 版"断点续跑"标准范式（建议第一个读）

**一句话：** 在本机上循环 reboot + FIO 压力测试，用 `/etc/rc.local` 自唤醒 + `count.txt` 记录进度，实现"机器被自己重启杀死进程后，能自动重新拉起脚本接着跑"，跑满1000轮后用 md5 核对数据完整性。这是理解本目录"断点续跑"最直接的入口。

**关键步骤：**

```23:35:Samanea_Scripts/SysShellScriptMix/ali_disk_reboot.sh
if [ ! -e ${Cur_dir}/count.txt ]
then
	touch ${Cur_dir}/count.txt
	echo 0 >> ${Cur_dir}/count.txt
fi
COUNT=`cat ${Cur_dir}/count.txt | wc -l`
if [ "$COUNT" -eq 1 ]
then
	#echo "sh ${Cur_dir}/ali_disk_reboot.sh" >> /root/.bashrc
	echo "sh ${Cur_dir}/ali_disk_reboot.sh" >> /etc/rc.local
	sh ${Cur_dir}/dcprepare_disk_V1.2.sh
fi
sleep 10
```

第一次跑（`count.txt` 只有初始那一行）时，把自己注册进 `/etc/rc.local`，并调用 `dcprepare_disk_V1.2.sh` 做分区/建文件系统/写测试文件+生成 md5 基线。之后每一轮结束都会 `echo "$COUNT" >> count.txt` 把行数往上加一当作循环计数；跑到第1000轮时用 `sed -i '$d' /etc/rc.local` 把自唤醒那一行删掉（避免重启后再被无限拉起），转去做最终的 md5 核对；没到1000轮的每一轮末尾则是下面这三行：

```224:227:Samanea_Scripts/SysShellScriptMix/ali_disk_reboot.sh
sleep 30
PS_FIO
echo "Now reboot."
reboot
```

确认 fio 还在跑（`PS_FIO`，没跑就 `exit 1`），然后直接 `reboot`，把自己所在的机器重启掉——下一次被拉起来时又会回到本文件开头那段 `count.txt` 判断逻辑，形成完整的循环。

**调用的命令：** `dcprepare_disk_V1.2.sh`（分区/mkfs.ext4/fio写100G文件/md5sum 生成基线）、`fio`（4K或1M randrw，按 `$COUNT` 是否超过500切换块大小）、`nvme smart-log`/`lspci -vvvv`（`NVME_DATA()` 里巡检PCIe链路速率和UE/CE计数）、`md5sum -c`（`NVME_MD5_checksum()`）、`reboot`。

**Pass/Fail 判定：** 全程靠 `exit 1`——PCIe link speed/width不匹配预期、UE/CE计数比基线有变化、`nvme list` 数量和基线不一致、`FIO is not running` 都会直接退出；跑满1000轮后 md5 核对结果写进 `nvme/nvme_checksum.log`，**但脚本本身不检查这个校验的返回码**，最后只打印 `"Test complete, please check the log file."` 就 `exit 0`——也就是说 md5 是否真的一致，需要人工去看这个日志文件。

**如果它 fail 了：**
- 先定位是在哪个检查点触发了 `exit 1`：链路速率/宽度不对、UE/CE计数变化、`nvme list` 数量不对，这几个都在 `NVME_DATA()` 里，说明是重启后设备状态或PCIe链路出了问题，现场重新执行对应的 `lspci -vvvv`/`nvme list` 核对
- 如果是 `FIO is not running, please check!` 触发的，说明上一轮 reboot 后没能重新提交上 fio，检查是不是设备节点漂移导致 `/dev/${slotnum}p2` 这类分区路径在重启后不存在了
- 测试中途被人为中断或想重新跑一次完整测试前，记得检查 `/etc/rc.local` 里是否残留自唤醒那一行、并手动删除 `count.txt`（脚本没有自动清零逻辑），否则会跳过 precondition/md5 基线生成，或者下次开机意外继续跑

---

### 2. `SYS_SS_MixSystemPFRebootIO.sh` — 远程受控 + 依赖公共库的代表

**一句话：** 在 master 机上通过 `--host` 远程控制被测机，跑通"长时间随机读写IO(12小时)→随机送 `reboot` 或 `ipmitool power cycle`(重复20次)→检查 critical_warning/media_errors 归零"这套流程，外层再循环10大轮，是本目录里对 `sfx-common.sh` 依赖最深、结构最接近 Samanea `SystemPF` 系列脚本思路的一个（可与 [SystemPF学习指南](06_SystemPF_学习指南.md) 对照阅读）。

**关键步骤：**

```49:53:Samanea_Scripts/SysShellScriptMix/SYS_SS_MixSystemPFRebootIO.sh
source $current_path/sfx-common.sh
if [[ $? -ne 0 ]]; then
	echo "Need sfx-common.sh!!"
	exit 1
fi
```

脚本一开始就 `source` 公共库，找不到直接退出——这也是判断一个脚本是不是"`SYS_SS_` 一派"写法的最快方式。长时间IO跑完后，进入一个 `loopcntForRebootPF`（20）次的小循环，每次都随机选软重启还是硬件层的DC电源循环：

```546:550:Samanea_Scripts/SysShellScriptMix/SYS_SS_MixSystemPFRebootIO.sh
		tmpCnt=$((RANDOM%2))
		if [[ $tmpCnt -eq 0 ]]; then
			cmd="sudo reboot"
		else
			cmd="sudo ipmitool power cycle"
		fi
```

重启后立即检查最关键的健康指标：

```561:572:Samanea_Scripts/SysShellScriptMix/SYS_SS_MixSystemPFRebootIO.sh
			output=`remote_cmd "sudo nvme smart-log ${card_sfd}"`
			if [[ $? -ne 0 ]]; then
				log_error "get smart-log failed:${card_sfd}"
				exit 1
			fi
			echo "${output}"
			criticalWar=`echo "${output}" | grep critical_warning | awk '{print $3}'`
			if [[ $criticalWar == "0" ]]; then
				log_info "SUCCESSFUL:critical_warning:0:${card_sfd}"
			else
				log_error "critical_warning not 0:${card_sfd}"
				exit 1
			fi
```

紧接着还用同样的写法再检查一次 `media_errors` 字段是否为0，不为0同样 `exit 1`。

**调用的命令：** `source sfx-common.sh`；`remote_cmd`（内部是 `ssh $host`）执行 `fio`（`bssplit` 按 sector size 是否为512动态切换）、`nvme smart-log`、`sudo sfx-nvme sfx smart-log-add`、`sudo sfx-status`；`sudo reboot` 或 `sudo ipmitool power cycle`；`wait_machine_ready`（轮询直到 SSH 能连通）。

**Pass/Fail 判定：** 全部靠 `exit 1`——PCIe link speed/width 不对、`nvme list` 数量不对、fio 任务没提交成功、fio 输出文件里没有 `err= 0`、`critical_warning`/`media_errors` 不为0，都会直接退出；跑完所有 loops 后打印固定字符串 `"Test Result: [Passed]"`。

**如果它 fail 了：**
- 先看日志里 `Start running ###loops $h` 和 `send ${cmd} this time, $z/$loopcntForRebootPF` 这两行，能直接定位到是第几大轮、第几次 reboot/PF 时出的问题
- 如果是 `critical_warning not 0`——这是本脚本里优先级最高的一类失败，说明重启后盘自己上报了异常，现场执行 `sudo nvme smart-log <dev>` 确认具体是哪一位（参考[术语表](01_术语表.md)里 Critical Warning 的解释）
- 如果日志里出现 `bus_info and card number is not match` 的 warning（不会让脚本直接失败，只是计入 `keep_disk_mapping` 计数）——说明重启后 PCIe 枚举顺序发生了变化，是多卡断电测试的常见现象
- 如果卡在 `wait_machine_ready`（超时30分钟）——机器没能正常起来，这是最严重的一类问题，需要现场通过 IPMI console 或物理检查确认机器状态；同目录下的 `.py` 版本（`class SYS_SS_MixSystemPFRebootIO(TestCase.TestCase):`，第73行）是这个脚本迁移进框架后的重写版，可对照着看两种实现的差异

---

### 3. `ali_writeAndreadWithVerify.sh` — 最朴素的数据完整性判定范式

**一句话：** 用 `nvme format -s 1` 清零格式化后，在 `write`/`read`/`randwrite`/`randread`/`rw`/`randrw` 六种 fio 模式间循环，每种都带 `-verify=md5`，靠 fio 自身的 verify 机制做数据一致性校验，用一个 `result.log` 文件写入 `case run pass`/`case run fail` 字符串作为最终判定标志，默认跑5天。

**关键步骤：**

```165:178:Samanea_Scripts/SysShellScriptMix/ali_writeAndreadWithVerify.sh
        for device in ${sfx_device[@]}
        do
            echo "==========`date`: Test $device==========="
            blk_dev=${device##*/}
            fillSize=${fileSize_dict[$device]}
            qd=`seq 1 64 | shuf -n 1`
            output_file="output_${blk_dev}_${mode}_${bs}_${qd}_${loop}.sum"
            output_list+=("${output_file}")
            echo "bs is $bs, mode is $mode,qd is $qd, output is $output_file, filesize is $fillSize"
            cmd="fio -filename=$device -iodepth=$qd -rw=$mode -bs=$bs -numjobs=1 -name=fiotest -direct=1 -ioengine=libaio -size=$fillSize -verify=$verify -verify_dump=1 -group_reporting -output=$output_file -buffer_compress_chunk=4k -buffer_compress_percentage=64 -experimental_verify=1"
            echo "run commnd :$cmd"
            nohup $cmd &
        done
```

```186:204:Samanea_Scripts/SysShellScriptMix/ali_writeAndreadWithVerify.sh
        for pid in ${output_list[*]}; do
            output=`cat ${output_list[index]} | grep 'err= 0'`
            if [[ $output != "" ]]; then
                echo "`date`: check ${output_list[index]} PASS"
                rm -rf ${output_list[index]}
            else
                echo "`date`: check ${output_list[index]} FAIL"
                cat ${output_list[y]}
                exit_code=1
            fi
            ((index++))
        done	
        if [[ $exit_code -eq 1 ]] ;then
            echo "check fio output file FAIL!"
            echo "case run fail" >${Cur_dir}/result.log
            exit $exit_code
        fi
        echo "case run pass" >${Cur_dir}/result.log
```

**调用的命令：** `nvme id-ctrl`（按 `ssvid == 0xcc53` 筛选出 ScaleFlux 自己的盘）、`nvme format -s 1`、`nvme id-ns`（算压缩比调整 `fillsize`）、`fio -verify=md5 -verify_dump=1`。

**Pass/Fail 判定：** 靠 `grep 'err= 0'` 检查每个 fio 输出文件，任何一个没有这个关键字就把 `exit_code` 置1，往 `result.log` 写 `"case run fail"` 然后 `exit`；全部通过才会写 `"case run pass"` 并进入下一个mode。脚本头部注释里写明的官方判定标准就是**看 `result.log` 里的 pass/fail 关键字**，而不是脚本自身最终的退出码（因为它是死循环+`ioruntime`超时才正常退出，中途失败会提前 `exit`）。

**如果它 fail 了：**
- 先看是哪个 mode（write/read/randwrite/randread/rw/randrw）、哪个 device 触发的 FAIL——日志里 `check ${output_list[index]} FAIL` 那一行前面紧跟着完整的 fio 命令行，可以直接复制出来复现
- 因为用了 `-verify=md5 -verify_dump=1`，fio 会把校验不一致的block单独转储成文件，找到对应的 verify dump 文件能直接看到具体是哪个 offset/pattern 不一致，是排查数据不一致（DMC）问题最直接的现场证据
- 检查失败前是否刚做过 `checkCapacity()` 里的命名空间重建操作（`nvme delete-ns`+`create-ns`），确认命名空间切换后没有和上一轮遗留的数据产生冲突；这个脚本不涉及断电/reboot，想复现某个 mode 的问题可以直接摘出对应fio命令单独跑，不需要重跑5天

---

### 4. `fwupdowntest-nvmecli.sh` — 判定方式最不完整的典型案例

**一句话：** 不依赖任何 ScaleFlux 私有工具，纯用标准 `nvme-cli` 命令（`nvme fw-download` + `nvme fw-commit`）在两个固件镶像之间反复升级/降级（默认100次），同时后台跑 fio+iostat 记录性能数据，最后靠预先生成的 md5 基线文件核对数据完整性，是本目录里最"轻量"、也最贴近客户真实操作手册的固件升降级测试。

**关键步骤：**

```128:139:Samanea_Scripts/SysShellScriptMix/fwupdowntest-nvmecli.sh
					if [ `expr $j % 2` -eq 0 ];then
						echo "-----------------------------Loop${j}_up------------------------------" |tee -a ./updatefw.log
						yes | nvme fw-download --xfer=0x1000 --fw=$current_fw /dev/$testssd >> ./updatefw.log 2>&1
						sleep 3
					else
						echo "-----------------------------Loop${j}_down------------------------------" |tee -a ./updatefw.log
						yes | nvme fw-download --xfer=0x1000 --fw=$updown_fw /dev/$testssd >> ./updatefw.log 2>&1
						sleep 3
					fi
					sleep 3
					yes | nvme fw-commit -s 1 -a 3 /dev/$testssd >> ./updatefw.log 2>&1
					sleep 3
```

这段代码在 `updown_time`（默认100）次循环里，奇数轮下载 `current_fw`、偶数轮下载 `updown_fw`，各自等待后统一执行 `fw-commit -s 1 -a 3`（slot 1，立即激活并复位），循环末尾把 `nvme list` 的固件版本号追加进 `updatefw.log`。

```150:165:Samanea_Scripts/SysShellScriptMix/fwupdowntest-nvmecli.sh
function endcheck(){
	echo "Stop all fio..."
	killall -9 fio
	killall -9 iostat
	for testssd in ${NvmeList[*]};do
		./get_data.sh ./${testssd}_iostat/${testssd}_iostat.log rw ${testssd}
		mv ./${testssd}_Read_data.log ${testssd}_Write_data.log ./${testssd}_iostat
		# Check md5sum
		echo "Now start mount ${testssd}"
		mount /dev/${testssd}p1 ./${testssd}
		echo "Now start check md5"
		md5sum -c ./${testssd}.md5 >> ./checksum.log
		sleep 2
```

**调用的命令：** `nvme fw-download --xfer=0x1000 --fw=<镶像>`、`nvme fw-commit -s 1 -a 3`、`nvme list`（确认固件版本号是否按预期切换）、`fio`（前置阶段顺序写100G文件生成md5基线，后台跑 `randrw` 5小时压力）、`iostat`+`get_data.sh`（把 iostat 采样转成性能趋势数据）、`md5sum -c`。

**Pass/Fail 判定：** 这个脚本的判定方式明显比前面几个"弱"——只有 `initcheck()`（没传固件参数）和 `startfio()`（fio 没启动成功）这两处会显式 `exit 1`；固件升降级循环本身 `nvme fw-download`/`fw-commit` 是否失败，全被 `>> ./updatefw.log 2>&1` 重定向掉且**没有检查返回码**；最终的数据完整性核对 `md5sum -c ... >> ./checksum.log` 同样**没有检查退出码**——脚本跑完只会打印 `"Alll work done!"`，**必须人工去看 `checksum.log` 里有没有 `FAILED` 关键字（`md5sum -c` 的标准失败输出格式）才能真正确认数据是否完整**。

**如果它 fail 了：**
- 先看 `updatefw.log`——里面每一轮循环末尾都追加了一次 `nvme list` 的固件版本号输出，从头比对能看出是从哪一轮开始固件版本没有按预期切换
- 重点检查 `checksum.log` 里是否出现 `FAILED` 字符串，因为脚本本身不会主动报错，这一步很容易被忽略，一定要主动去看
- 如果怀疑某一轮 `fw-commit` 实际执行失败了但脚本没停下来（没检查返回码），可能导致后续循环在旧固件上"空转"，建议现场单独执行一次 `nvme fw-download`+`fw-commit`+`nvme list` 确认命令本身是否正常；`get_data.sh` 转出的性能数据也值得看一眼是否有IO掉0的异常

---

## 推荐精读顺序

| 阶段 | 建议脚本/文件 | 为什么这么排 |
| --- | --- | --- |
| 1 | `sfx-common.sh`（`System_Level/Common_Module/sfx-common.sh`） | 先搞懂这个跨目录共享的公共函数库提供了什么能力，后面读依赖它的 `SYS_SS_` 脚本才不会一头雾水 |
| 2 | `ali_disk_reboot.sh`（对照 `dcprepare_disk_V1.2.sh`） | 吃透 Shell 世界里"断点续跑"的核心手段：`/etc/rc.local` 自唤醒 + `count.txt` 记录进度，这是和 Python `cont` 机制对照理解的关键 |
| 3 | `SYS_SS_MixSystemPFRebootIO.sh`（对照同目录 `.py` 版本） | 学习依赖 `sfx-common.sh`、通过 `--host` 远程控制被测机的写法，并直接对比同一测试意图在 Shell 和 Python 框架下的两种实现差异 |
| 4 | `ali_writeAndreadWithVerify.sh` / `ali_ext4WithVerify.sh` | 理解本目录最朴素的数据完整性判定方式：靠 fio 自带 `-verify` + grep 输出文件里的 `err= 0` |
| 5 | `ali_checkSfxToolInfo.sh` / `ali_sfxCapInfo.sh` | 学习"验证客户工具输出正确性"这一测试意图的 Shell 写法，可与 [CustomerTool学习指南](17_CustomerTool_学习指南.md) 对照 |
| 6 | `fwupdowntest-nvmecli.sh` | 放在靠后读：这个脚本的 Pass/Fail 判定最不完整（部分步骤不检查退出码），前面几个脚本建立起"应该怎么判定"的认知后，才更容易看出它的判定缺口在哪 |
| 7 | `SYS_SS_Raid_SecureErase_ManualTest` / `ali_nvme_hot_plug.sh` | 最后看两个"人工介入"的极端例子——一个完全没有代码只有 checklist 文字，一个是需要人在中间手动插拔盘的交互式脚本，帮助建立"不是所有测试场景都必须/能够自动化"的认知边界 |

---

## 小结：这个目录教会你什么

读完 `SysShellScriptMix` 之后，你应该已经能：

- 认清这个目录和其它所有 `Sys*` 目录的根本区别：这里几乎没有代码走 Samanea 的 `TestCase`/`caseIns.run` 体系，看不到 `self.logger`/`self.systemCmd`/`error_value_check.json`，判定方式退化成最原始的 Shell `exit 0`/`exit 1` + echo文本 + 人工看日志/结果文件，读这类脚本时第一件事永远是先搞清楚"这次到底是靠什么被判定为 fail 的"
- 掌握 Shell 世界里"断点续跑"的实现方式——`/etc/rc.local` 自唤醒脚本 + `count.txt` 记录当前循环数，这是工程师们在没有 Python `cont` 字典机制的情况下，用最朴素的手段解决"测试脚本把自己所在的机器重启掉、进程被杀死"这个共性问题
- 理解为什么会存在这样一个目录：`SYS_SS_MixSystemPFRebootIO.sh` 和它的 `.py` 版本同时存在，说明这类脚本正处于"从纯 Shell 向 Samanea 框架迁移"的过程中；`ali_` 前缀脚本的作者/来源信息（如 `AlexLee@ShannonSystems`）也提示这批脚本很可能源自客户直接提供或从另一套代码库移植而来，并非 Samanea 原生设计
- 学会 `sfx-common.sh` 这个跨目录共享的公共函数库提供的能力（远程 SSH 执行、等待机器重启后恢复、SMART 日志前后 diff、TCG 自动解锁等），读懂它之后再看任何依赖它的 `SYS_SS_` 脚本都会快很多
- 建立"Pass/Fail 判定方式在这个目录里并不统一"这个认知：有的脚本严格靠 `exit 1` + 关键字段比对，有的靠一个 `result.log` 文本文件里的 `pass`/`fail` 关键字，甚至有的关键步骤（固件命令、md5校验）完全不检查退出码——排查前必须先读代码确认判定标准，不能想当然
- 排查这类脚本问题的通用思路和 Python 框架下相通：先定位失败发生在哪个函数/哪一轮循环，再区分"IO/reboot本身失败"还是"数据校验失败"还是"客户工具输出字段不对"（参考 [Debug排查手册](02_Debug排查手册.md)）；同时认识到这个目录里也存在完全无法/无需自动化的极端情况（纯文字 checklist、需要人工插拔盘的交互脚本），不是所有测试场景都必须塞进自动化框架
