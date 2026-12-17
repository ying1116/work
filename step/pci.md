恢复pcie 方法

## 让 pciehp 重新给槽位上电(首选)
echo 1 > /sys/bus/pci/slots/103/power
dmesg | tail -20
cat /sys/bus/pci/slots/103/power      # 期望变成 1
lspci -s 49:00.0                      # 期望能看到 20a8:0030
ls /sys/bus/pci/devices/0000:49:00.0/nvme/   # 确认盘符

echo 0 > /sys/bus/pci/slots/28/power
cat /sys/bus/pci/slots/28/power      # 预期仍是 1
lspci -s 0000:21:00.0                # 预期查不到盘
echo 1 > /sys/bus/pci/slots/28/power # 恢复


lspci -s 0000:4e:00.0 -v | grep 'Physical Slot'
# Physical Slot: 50

lspci -s 0000:4b:06.0 -vvv | grep 'Slot #'
# Slot #50, PowerLimit 25W; ...

grep -H . /sys/bus/pci/slots/*/address
# /sys/bus/pci/slots/50/address:0000:4e:00

查能力
看内核启动日志（最直接，这台机器的 messages 里就有）：

dmesg | grep 'pciehp: Slot #'
这台机器的输出是 Slot #50 AttnBtn+ PwrCtrl+ ... HotPlug+ Surprise+ ...。

用 lspci 看上游端口（需要 root，且盘在位时才能这样找端口）：

port=$(basename $(dirname $(readlink -f /sys/bus/pci/devices/0000:4e:00.0)))
lspci -s $port -vvv | grep -A2 SltCap
看内核是否接管了这个槽位：

ls /sys/bus/pci/slots/50/power
有 power 文件，说明热插拔驱动接管了该槽位，可以通过它上下电；没有就说明内核不管这个槽位。