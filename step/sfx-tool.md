## 取 evtlog 命令

```bash
sudo sfx-nvme sfx evt-log-dump /dev/nvme0n1 -f nvme0.log -a -b

# 取 norlog 命令
sudo sfx-nvme sfx evt-log-dump /dev/nvme0n1 -f nvme0_nor.log -a -b -s 1

# 也可以执行这个脚本收集 log
Tool/Tool_EventLogDump.py

sudo sfx-nvme sfx evt-log-dump /dev/nvme0n1 --file=nvme0_evtlog --length=100 --storage=0
```



安装命令：
```bash
[root@localhost scripts]# sudo rpm -e sfx-tools
sfx-tools removing...
[root@localhost scripts]# sudo rpm -ivh sfx-tools-0K000BC4-1.noarch.rpm
Verifying...                          ################################# [100%]
Preparing...                          ################################# [100%]
Checking nvme-cli...
Updating / installing...
   1:sfx-tools-0K000BC4-1             ################################# [100%]
Checking python...
Python path:
Python version: 3.7.6
[root@localhost scripts]#

```