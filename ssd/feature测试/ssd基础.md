[root@localhost ~]# nvme id-ns /dev/nvme0n1 -H | grep -A3 "LBA Format"
  [6:5] : 0     Most significant 2 bits of Current LBA Format Selected
  [4:4] : 0     Metadata Transferred in Separate Contiguous Buffer
  [3:0] : 0x1   Least significant 4 bits of Current LBA Format Selected

mc      : 0x1
  [1:1] : 0     Metadata Pointer Not Supported
--
LBA Format  0 : Metadata Size: 0   bytes - Data Size: 512 bytes - Relative Performance: 0 Best
LBA Format  1 : Metadata Size: 0   bytes - Data Size: 4096 bytes - Relative Performance: 0 Best (in use)
LBA Format  2 : Metadata Size: 8   bytes - Data Size: 512 bytes - Relative Performance: 0 Best
LBA Format  3 : Metadata Size: 8   bytes - Data Size: 4096 bytes - Relative Performance: 0 Best
LBA Format  4 : Metadata Size: 16  bytes - Data Size: 4096 bytes - Relative Performance: 0 Best
LBA Format  5 : Metadata Size: 32  bytes - Data Size: 4096 bytes - Relative Performance: 0 Best
LBA Format  6 : Metadata Size: 64  bytes - Data Size: 4096 bytes - Relative Performance: 0 Best
LBA Format  7 : Metadata Size: 16  bytes - Data Size: 4096 bytes - Relative Performance: 0 Best
LBA Format  8 : Metadata Size: 16  bytes - Data Size: 4096 bytes - Relative Performance: 0 Best
LBA Format  9 : Metadata Size: 32  bytes - Data Size: 4096 bytes - Relative Performance: 0 Best
LBA Format 10 : Metadata Size: 32  bytes - Data Size: 4096 bytes - Relative Performance: 0 Best
LBA Format 11 : Metadata Size: 64  bytes - Data Size: 4096 bytes - Relative Performance: 0 Best
LBA Format 12 : Metadata Size: 64  bytes - Data Size: 4096 bytes - Relative Performance: 0 Best
[root@localhost ~]# blockdev --getss   /dev/nvme0n1
4096

