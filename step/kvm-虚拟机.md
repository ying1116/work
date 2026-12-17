
先把vf清0
echo 0 > /sys/bus/pci/devices/0000:01:00.0/sriov_numvfs
然后删除所有ns，再创建新的ns 最后恢复KVM环境：
virsh list将显示running的os 关闭virsh destroy osname
virsh undefine osname
没有ns 再创建ns 

```bash

[root@localhost SYS_KVM_SRIOVIOMixSupportCmd.py]# for ns in 1 2 3 4 5 6; do echo "== nsid $ns =="; sudo nvme list-ctrl /dev/nvme0 -n $ns; done
== nsid 1 ==
[   0]:0x1
== nsid 2 ==
[   0]:0x2
== nsid 3 ==
[   0]:0x3
== nsid 4 ==
[   0]:0x4
== nsid 5 ==
[   0]:0x5
== nsid 6 ==
[   0]:0x6
[root@localhost SYS_KVM_SRIOVIOMixSupportCmd.py]# sudo nvme detach-ns /dev/nvme0 --namespace-id=1 --controllers=1
detach-ns: Success, nsid:1
[root@localhost SYS_KVM_SRIOVIOMixSupportCmd.py]# sudo nvme detach-ns /dev/nvme0 --namespace-id=2 --controllers=2
detach-ns: Success, nsid:2
[root@localhost SYS_KVM_SRIOVIOMixSupportCmd.py]# sudo nvme detach-ns /dev/nvme0 --namespace-id=3 --controllers=3
detach-ns: Success, nsid:3
[root@localhost SYS_KVM_SRIOVIOMixSupportCmd.py]# sudo nvme detach-ns /dev/nvme0 --namespace-id=4 --controllers=4
detach-ns: Success, nsid:4
[root@localhost SYS_KVM_SRIOVIOMixSupportCmd.py]# sudo nvme detach-ns /dev/nvme0 --namespace-id=5 --controllers=5
detach-ns: Success, nsid:5
[root@localhost SYS_KVM_SRIOVIOMixSupportCmd.py]# sudo nvme detach-ns /dev/nvme0 --namespace-id=6 --controllers=6
detach-ns: Success, nsid:6
[root@localhost SYS_KVM_SRIOVIOMixSupportCmd.py]# sudo virsh list
 Id   Name              State
---------------------------------
 1    CentOS85-snap     running
 2    Ubuntu2004-snap   running
 3    RedHat9-snap      running

[root@localhost SYS_KVM_SRIOVIOMixSupportCmd.py]# sudo virsh destroy CentOS85-snap
Domain CentOS85-snap destroyed

[root@localhost SYS_KVM_SRIOVIOMixSupportCmd.py]# sudo virsh destroy Ubuntu2004-snap
Domain Ubuntu2004-snap destroyed

[root@localhost SYS_KVM_SRIOVIOMixSupportCmd.py]# sudo virsh destroy RedHat9-snap
Domain RedHat9-snap destroyed

[root@localhost SYS_KVM_SRIOVIOMixSupportCmd.py]# sudo virsh undefine CentOS85-snap
Domain CentOS85-snap has been undefined

[root@localhost SYS_KVM_SRIOVIOMixSupportCmd.py]# sudo virsh undefine Ubuntu2004-snap
Domain Ubuntu2004-snap has been undefined

[root@localhost SYS_KVM_SRIOVIOMixSupportCmd.py]# sudo virsh undefine RedHat9-snap
Domain RedHat9-snap has been undefined

[root@localhost SYS_KVM_SRIOVIOMixSupportCmd.py]# ll /home/vm_images
total 168362988
-rw-r--r--. 1 qemu qemu 53695545344 Jul 15 14:06 CentOS85.qcow2
-rw-r--r--. 1 root root   817037312 Oct 20 14:52 CentOS85-snap.qcow2
-rw-------. 1 qemu qemu 53695545344 Jul 15 15:53 RedHat9.qcow2
-rw-r--r--. 1 root root   676331520 Oct 20 14:52 RedHat9-snap.qcow2
-rw-r--r--. 1 qemu qemu 40306212864 Jul 15 14:06 Ubuntu2004.qcow2
-rw-r--r--. 1 root root 16766599168 Oct 20 14:53 Ubuntu2004-snap.qcow2
[root@localhost SYS_KVM_SRIOVIOMixSupportCmd.py]# rm -rf /home/vm_images/CentOS85-snap.qcow2
[root@localhost SYS_KVM_SRIOVIOMixSupportCmd.py]# rm -rf /home/vm_images/RedHat9-snap.qcow2
[root@localhost SYS_KVM_SRIOVIOMixSupportCmd.py]# rm -rf /home/vm_images/Ubuntu2004-snap.qcow2
[root@localhost SYS_KVM_SRIOVIOMixSupportCmd.py]# sudo nvme delete-ns /dev/nvme0 --namespace-id=0xffffffff
delete-ns: Success, deleted nsid:-1
[root@localhost SYS_KVM_SRIOVIOMixSupportCmd.py]# sudo nvme reset /dev/nvme0
[root@localhost SYS_KVM_SRIOVIOMixSupportCmd.py]# sudo nvme create-ns /dev/nvme0 --nsze=3750730326 --ncap=1875366486 -block-size=4096
[root@localhost SYS_KVM_SRIOVIOMixSupportCmd.py]# sudo nvme create-ns /dev/nvme0 --nsze=1875366486 --ncap=1875366486 --block-size=4096
create-ns: Success, created nsid:1
[root@localhost SYS_KVM_SRIOVIOMixSupportCmd.py]# sudo nvme attach-ns /dev/nvme0 --namespace-id=1 --controllers=0
attach-ns: Success, nsid:1
[root@localhost SYS_KVM_SRIOVIOMixSupportCmd.py]# sudo nvme ns-rescan /dev/nvme0
[root@localhost SYS_KVM_SRIOVIOMixSupportCmd.py]# sudo nvme id-ns /dev/nvme0n1 | grep -E "^nsze|^ncap|in use"
nsze    : 0x6fc7d256
ncap    : 0x6fc7d256
lbaf  1 : ms:0   lbads:12 rp:0 (in use)
[root@localhost SYS_KVM_SRIOVIOMixSupportCmd.py]#
create-ns: Success, created nsid:1
```