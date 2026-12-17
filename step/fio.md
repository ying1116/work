# 对比libaio 和 nfs 随机、顺序读写的工作原理

libaio 裸盘 顺序和随机写验证实际写入数据
```bash
sudo fio -filename=/dev/nvme0n1 -size=20k -iodepth=128 -rw=randwrite -bs=3k  -numjobs=1 -name=test -direct=1 -ioengine=libaio -group_reporting  -do_verify=0 -verify_interval=512 -verify=crc32  -verify_state_save=1 -buffer_compress_chunk=4k -buffer_compress_percentage=0

dd if=/dev/nvme0n1  of=output.bin  bs=3k count=1 skip=6

hexdump -C output.bin
```

libaio + 文件系统 顺序和随机写验证实际写入数据
```bash
#准备
sudo mkfs -t ext4  -F /dev/nvme0n1
sudo mkdir -p /mnt/nvme0n1
sudo mount /dev/nvme0n1 /mnt/nvme0n1

sudo fio -filename=/mnt/nvme0n1/test -size=20k -iodepth=128 -rw=randwrite -bs=3k  -numjobs=1 -name=test -direct=1 -ioengine=nfs -group_reporting  -do_verify=1 -verify_interval=512 -verify=crc32  -verify_state_save=1  -buffer_compress_chunk=4k -buffer_compress_percentage=0
 
dd if=/mnt/nvme0n1/test  of=output.bin  bs=3k count=1 skip=6
hexdump -C output.bin

#恢复
sudo umount -l /mnt/nvme0n1
sudo mount | grep -w '/mnt/nvme2n1'
lsof -t '/mnt/nvme2n1'
```

nfs  顺序和随机写验证实际写入数据
```bash
# 准备
sudo mkfs -t ext4  -F /dev/nvme0n1
sudo blkid -s UUID -o value /dev/nvme0n1
sudo blkid -U <>
sudo mount /dev/nvme0n1 /mnt/nvme0n1
echo "/mnt/nvme0n1 *(rw,sync,no_root_squash)" >> /etc/exports
systemctl restart nfs-server.service

sudo fio -filename=randwrite_1 -size=20k -iodepth=1 -rw=randwrite -bs=3k -numjobs=1 -name=fiotest -direct=1 -ioengine=nfs -group_reporting -do_verify=1 -verify=md5 -verify_dump=1 -output=fioTestWrite-disk0-file_6G_14_32K_randwrite_1.sum -nfs_url=nfs://localhost//mnt/nvme0n1 -scramble_buffers=0 -buffer_compress_chunk=4k -buffer_compress_percentage=1-13

 # 恢复

```

```text
[2026-11-01T12:20:55.206Z] 2026-11-01 20:25:36,798 - INFO - the system cmd is 'sudo blkid -s UUID -o value /dev/nvme0n1' and return 0
[2026-11-01T12:20:55.206Z] 2026-11-01 20:25:36,799 - INFO - Recorded fs UUID: /dev/nvme0n1 -> 004e9c6a-75fe-43cb-b98b-66a13db8c95a
[2026-11-01T12:20:55.206Z] 2026-11-01 20:25:36,809 - INFO - the system cmd is 'sudo blkid -U 004e9c6a-75fe-43cb-b98b-66a13db8c95a' and return 0
[2026-11-01T12:20:55.464Z] 2026-11-01 20:25:36,907 - INFO - the system cmd is 'sudo mount /dev/nvme0n1 /mnt/nvme0n1' and return 0
[2026-11-01T12:20:55.464Z] 2026-11-01 20:25:36,907 - INFO - the command print log 
[2026-11-01T12:20:55.464Z]  
[2026-11-01T12:20:55.464Z] 2026-11-01 20:25:36,914 - INFO - the system cmd is 'echo "/mnt/nvme0n1 *(rw,sync,no_root_squash)" >> /etc/exports' and return 0
[2026-11-01T12:20:55.464Z] 2026-11-01 20:25:36,914 - INFO - the command print log 
[2026-11-01T12:20:55.464Z]  
[2026-11-01T12:20:55.722Z] 2026-11-01 20:25:37,103 - INFO - the system cmd is 'systemctl restart nfs-server.service' and return 0


[2026-11-02T12:25:01.115Z] 2026-11-02 20:29:41,600 - INFO - the system cmd is 'systemctl stop nfs-server.service' and return 0
[2026-11-02T12:25:01.115Z] 2026-11-02 20:29:41,600 - INFO - the command print log 
[2026-11-02T12:25:01.115Z]  
[2026-11-02T12:25:01.115Z] 2026-11-02 20:29:41,604 - INFO - the system cmd is 'rm -rf /etc/exports' and return 0
[2026-11-02T12:25:01.115Z] 2026-11-02 20:29:41,604 - INFO - the command print log 
[2026-11-02T12:25:01.115Z]  
[2026-11-02T12:25:19.196Z] 2026-11-02 20:29:59,474 - INFO - the system cmd is 'sudo rm -rf /mnt/nvme0n1/*' and return 0
[2026-11-02T12:25:19.196Z] 2026-11-02 20:29:59,474 - INFO - the command print log 
[2026-11-02T12:25:19.196Z]  
[2026-11-02T12:25:19.196Z] 2026-11-02 20:29:59,476 - INFO - Start to umount mount points: ['/mnt/nvme0n1']
[2026-11-02T12:25:19.196Z] 2026-11-02 20:29:59,477 - INFO - *************************Start umount [ /mnt/nvme0n1 ]**************************
[2026-11-02T12:25:19.196Z] 2026-11-02 20:29:59,671 - INFO - the system cmd is 'sudo umount -l /mnt/nvme0n1' and return 0
[2026-11-02T12:25:19.196Z] 2026-11-02 20:29:59,671 - INFO - the command print log 
[2026-11-02T12:25:19.196Z]  
[2026-11-02T12:25:20.574Z] 2026-11-02 20:30:00,686 - INFO - the system cmd is 'sudo mount | grep -w '/mnt/nvme0n1'' and return 1
[2026-11-02T12:25:20.574Z] 2026-11-02 20:30:00,686 - INFO - the command print log 
[2026-11-02T12:25:20.574Z]  
[2026-11-02T12:25:20.574Z] 2026-11-02 20:30:00,686 - INFO - the command print log 
[2026-11-02T12:25:20.574Z]  
[2026-11-02T12:25:20.574Z] 2026-11-02 20:30:00,765 - INFO - the system cmd is 'lsof -t '/mnt/nvme0n1'' and return 1
[2026-11-02T12:25:20.574Z] 2026-11-02 20:30:00,765 - INFO - the command print log 
[2026-11-02T12:25:20.574Z]  
[2026-11-02T12:25:20.575Z] 2026-11-02 20:30:00,765 - INFO - the command print log 
[2026-11-02T12:25:20.575Z]  
```