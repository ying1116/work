## 盘信息（sfx-tools / nvme-cli）

```bash
sudo sfx-status          # 查看盘信息：型号、FW、温度、容量、PCIe 状态等
sudo nvme id-ctrl /dev/nvme0          # 全部 FW slot 信息、当前运行版本
sudo nvme id-ctrl /dev/nvme0 | grep -iE "tnvmcap|unvmcap"   # 总/未预置容量
sudo nvme id-ns /dev/nvme0n1 --namespace-id=1

smartctl -A /dev/nvme0n1 | grep -iE 'Power On|power_on'     # 上电时间

lsmod | grep nvme
```
## 固件相关查询

```bash
# 简单 fw 激活信息（afi、slot1 版本）
nvme fw-log /dev/nvme0n1

# 读取 0xD1 完整固件激活历史日志（测试重点）
nvme get-log /dev/nvme0n1 --log-id=0xd1

# 固件下载（把镜像写到 slot）
nvme fw-download /dev/nvme0n1 --fw=xxx.bin

# 固件 commit 激活，指定 slot 号
nvme fw-activate /dev/nvme0n1 --slot=1 --action=1
```


