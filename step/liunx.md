## 设备识别

```bash
# 查看 NVMe 盘的 PCI 设备
lspci | grep Non
# 07:00.0 Non-Volatile memory controller: ScaleFlux Inc. Device 0010

# 只看 ScaleFlux 盘（vendor id cc53）
lspci -d cc53:

# 查看块设备（内核视图：磁盘、分区、LVM、swap），看不到文件内部信息
lsblk
lsblk -o NAME,SIZE,MOUNTPOINT,MODEL
ll /sys/block
ls /sys/bus/pci/devices/0000:c8:00.0/nvme/
ls -l /sys/bus/pci/drivers/nvme 2>/dev/null

lspci -s c8:00.0 -k          # 看 "Kernel driver in use" 是不是 nvme
ls /dev/nvme*
lsmod | grep nvme
journalctl -k -b | grep -iE "nvme|01:00.0"

# df -h：看已经挂载的文件系统占用空间，不显示裸盘、未挂载磁盘
df -h

# 逻辑块大小
sudo blockdev --getss /dev/nvme0n1

# 通过 sysfs 查盘序列号
cat /sys/bus/pci/devices/0000:ca:00.0/nvme*/nvme*/serial
cat /sys/bus/pci/devices/0000:e1:00.0/nvme*/nv*/serial
```

```bash
for d in /sys/class/nvme/nvme*; do echo "$(basename $d) $(basename $(readlink -f $d/device)) $(cat $d/serial) $(cat $d/firmware_rev)"; done
```

## sfx-tools 包查询

```bash
# rpm 系
sudo rpm -qa | grep sfx-tools
rpm -ql sfx-tools
# /opt/scaleflux/lib/sfx_tools_lib.py
# /opt/scaleflux/sfx-nvme.py
# /opt/scaleflux/sfx-recovery.py
# /sbin/sfx-cap-info
# /sbin/sfx-nvme
# /sbin/sfx-recovery
# /sbin/sfx-status

# deb 系
dpkg -l | grep sfx-tool
```


```bash
ls -ltr    # 按时间倒序列出文件（找最新 log）
```

export HISTTIMEFORMAT="%F %T "
history 100

last 


dmesg -T | grep -iE "d0:00\.0|nvme2" | tail -n 50
lspci -s d0:00.0 -vv | grep -E "Control:|Region 0|LnkSta:|Kernel driver"

echo 1 > /sys/bus/pci/devices/0000:d0:00.0/remove; sleep 10
echo 1 > /sys/bus/pci/rescan; sleep 10

ls /sys/bus/pci/devices/0000:d0:00.0/nvme/
ls -l /sys/bus/pci/devices/0000:d0:00.0/driver  OR lspci -nnk -s d0:00.0 | grep "Kernel driver in use"

