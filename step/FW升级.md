# FW 升级

## 参考
- [盘片升级基础](https://scaleflux.atlassian.net/wiki/spaces/SFXPV/pages/2231894052)

## 升级原理（nvme 标准流程）

关键流程：`fw-download → fw-activate(commit) → 需要控制器复位 reset → SSD 重启，新固件才运行`

- 做完 `fw-download` 之后，执行 `fw-log`：afi 不会变，download 只是写入槽位，不改变 afi。
- 执行完 `fw-activate/commit`，afi 的高 4 位会更新为目标 slot；此时还没重启，盘还跑旧固件。
- SSD 复位重启完成后，afi 的低 4 位也更新，代表真正切到新固件运行。
- 升级掉电异常后，优先看两处：
  - `nvme fw-log` 看 afi 槽位状态
  - `0xD1 log page`（`nvme get-log /dev/nvme0n1 --log-id=0xd1`）看升级事件是成功还是失败
  - 例如输出 afi:0x11：当前运行 Slot1，下次启动也走 Slot1，没有 pending 待激活固件；Slot1 固件版本 U6525451。
- `nvme id-ctrl` 里 `frmw`：静态能力位 Firmware update capability，2 字节字段，eg: frmw = 0x18，`0000 0000 0001 1000`。
- **冷热升级**：热升级不需要重启（需要 IO 正常跑着激活，如 `fw-activate -a 3`）；冷升级需要重启（`fw-activate -a 1`，需要掉电）。


串口执行进入FDL模式
```bash
setbootoption 0
```

## union 固件更新（sfx-recovery）

```bash
# 找到镜像（按产品名/分支过滤）
find -iname '_ql_uild._kk_' | grep union | grep enc | grep -v 'gcov' | grep -v 'evb' | grep .signed.bin

# 更新 union 镜像（image=255）
sfx-recovery --cmd 'updateNorImg /dev/nvme0 file=ql_fw.asic.union.pack.release_build.csdkk_vU.K.09@7140bd_0BEF.strip.elf.signed.sdb.bin image=255'
```



## 升级 Bl3

```bash
# minicom 串口执行：
$createrfs
#或者
$sfx-recovery --cmd 'rebuildRFS /dev/nvme0'


nvme fw-download /dev/nvme0 --fw=/home/tcnsh/farm/up_temp/ql_fw.asic.bl3.pack.dev_build.csdkk_vU.K.00@74e278_0B4A.strip.elf.enc.signed.bin --xfer=131072 --offset=0
sudo nvme fw-download -f XXX -x 0x20000 /dev/nvme0
sudo nvme fw-activate -a 3 -s 1 /dev/nvme0    # 热升级 
sudo nvme fw-activate -a 1 -s 1 /dev/nvme0    # 冷升级（需要掉电）
```



## 掉电（PF）

```bash
sfx-I2C-PF 0 0
sfx-I2C-PF 0 1

# 然后执行脚本重新扫盘
/home/tcnsh/rescanpcie.sh
```



## 清除 User Safe Mode / FDL Mode

- `safeModeRecovery 3`：当盘的状态是 FDL Mode。（TBD）
- 这种情况可以 **串口执行 mat**，或者机器上执行： `sudo sfx-recovery --cmd 'cleanCard /dev/nvme0'`  或者  `nvme format /dev/nvme0n1`。




## sfx-status 输出确认升级结果

升级完成后用 `sudo sfx-status` 检查盘状态（Firmware Revision、Critical Warning 等），示例：

```
Firmware Revision:                 UK000B4A
Critical Warning:                  Read/Write lock mode
```

完整输出示例见 [常用命令](常用命令.md#盘信息sfx-tools--nvme-cli)。



实战1：
1. 切换到FDL 模式
串口： setbootoption 0， 或者 sfx-recovery --cmd 'setBootOption /dev/nvme0 0'  然后下电上电

1. （可选）升级 Union Image

如果需要同步更新 NOR 中的 BL2、DDR 或 PCIe 配置：

    sfx-recovery：
    sudo sfx-recovery --cmd "updateNorImg /dev/nvme0 file=union.img image=255"

1. 重建 RFS（必需）
sudo sfx-recovery --cmd "rebuildRFS /dev/nvme0"
2. 重新 Download 并使用冷激活（-a 1）
sudo nvme fw-download -f ql_fw.asic.bl3.pack.dev_build.csdkk_vU.K.00@221fc9_0B87.strip.elf.enc.signed.bin -x 0x20000 /dev/nvme0

sudo nvme fw-activate -a 1 -s 1 /dev/nvme0

    注意：此处参数必须是 -a 1（指定在下一次 Reset/PF 时激活生效）。

3. 掉电上电（PF / Power Cycle）

    给盘片做一次下电并重新上电；

    上电后重新扫描 PCIe 设备：
    /home/tcnsh/rescanpcie.sh

    此时执行 sfx-status，FW Rev 会从 G 开头变为 U 开头（如 UK000B87），表明已成功回到 User mode。

4. 清盘（恢复至正常可用状态）

激活回到 User mode 后，必须执行一次清卡操作以初始化介质和 FTL：
sudo sfx-recovery --cmd "cleanCard /dev/nvme0"




盘掉电是否成功检查：
