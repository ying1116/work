# SSD 基础知识

## NAND Flash 层级结构

```
Cell（存储单元）
↓
Page（页） - 最小读/写单位
↓
Block（块） - 最小擦除单位
↓
Plane（平面） - 并行操作单位
↓
Die（芯片） - 独立操作单元
```

控制器到 NAND 的结构树：

```
SSD Controller
 ├─ CH0(通道0)
 │   ├─ CE0（Die0）
 │   │   ├─ Plane0
 │   │   │   ├─ Block0
 │   │   │   │   ├─ Page0
 │   │   │   │   ├─ Page1
 │   │   │   │   └─ ... Page N
 │   │   │   └─ Block1、Block2 ...
 │   │   └─ Plane1
 │   └─ CE1（Die1）
 └─ CH1(通道1)
```

CH / CE 理解：

```
CH 通道总线（共用数据线）
    ↓
 ├─ CE0信号线 → 接到 Die0
 ├─ CE1信号线 → 接到 Die1
 ├─ CE2信号线 → 接到 Die2
 └─ CE3信号线 → 接到 Die3
```

总结：

- Channel 通道是总线
- CE 选 Die（硅裸片）
- Die 里面分 Plane
- Plane 里面很多 Block
- Block 由很多 Page 组成
- Page 读写，Block 擦除

## SLC / MLC / TLC / QLC 对比

典型规格对比（176层3D TLC NAND）：

| 参数 | SLC | MLC | TLC | QLC |
| --- | --- | --- | --- | --- |
| Bits/Cell | 1 | 2 | 3 | 4 |
| Page大小 | 16KB | 16KB | 16KB | 16KB |
| Pages/Block | 256 | 512 | 768 | 1024 |
| Block大小 | 4MB | 8MB | 12MB | 16MB |
| Planes/Die | 2-4 | 2-4 | 2-4 | 4-6 |
| Dies/Package | 1-2 | 2-4 | 4-8 | 8-16 |
| Die容量 | 64GB | 128GB | 256GB | 512GB |

## FTL（闪存转换层）

```
主机OS(Windows/Linux)
    ↓ LBA逻辑地址读写请求
SSD控制器固件 ——→ 【FTL闪存转换层】
    |  1. 查映射表 LBA → 物理地址(CH,CE,Die,Plane,Block,Page)
    |  2. 调度GC垃圾回收 / WL磨损均衡 / 坏块处理
    ↓
NAND Flash硬件(CH/CE/Die/Plane/Block/Page)
```

## 顺序 IO 与随机 IO

- **顺序 IO**：读写地址连续，比如拷贝大文件，SSD 非常擅长。
- **随机 IO**：读写的地址散乱、跳来跳去，没有连续，是 SSD 性能压力最大的场景，也是固态硬盘测试重点。

## 原子写 Atomic Write

- 原子写保证：以 8KB 为例，要么全部落地成功、断电后完整存在；要么一点都不存，就跟没发起过这个写一样，**绝对不会出现一半写成功**。
- **硬件原子写有最大字节大小限制**，比如 NVMe 定义 Atomic Write Unit，例如 4KB / 8KB / 16KB。

## 逻辑块与 PI

- NVMe 读写最小单位是逻辑块（logical block），大小通常是 512B 或 4K（启用 PI 时是 512+8 或 4K+8）。
- LBA 到物理位置的映射过程：

```
主机视角                     SSD 控制器                     NAND 闪存
--------                     -----------                    --------
LBA 100  ——写数据——→  FTL 查表
                       LBA 100 → Die2, Block45, Page12
                       把数据写到这个物理位置 ——→ [实际存储电荷]
```

- PI 是**附加在逻辑块上**的，主机在发 NVMe 命令时携带。SSD 控制器收到后，把数据和 PI 作为一个整体，通过 FTL 映射后写到 NAND 的某个 Page 里。

## NVMe 协议

- NVMe：Non-Volatile Memory Express，**专门为 SSD 设计的协议，跑在 PCIe 总线上，替代老旧的 AHCI（SATA）协议**。规范见 <https://nvmexpress.org/specifications/>
- NVMe 是一套协议规范，分三部分：主机侧、传输链路、SSD 盘侧：
  1. **主机端**：NVMe 驱动，在操作系统内核；
  2. **传输**：PCIe 总线，只传数据包；
  3. **SSD 端**：NVMe 协议由**固件实现**；固件镜像存 SSD 自己的 NAND，上电加载进主控 ASIC 内部 RAM 运行。
- NVMe 是跑在 PCIe 上、专为 SSD 设计的"快递调度系统"。

### 一次写操作的流程

1. 主机程序要写一批数据；
2. NVMe 驱动把任务填写到 SQ 提交队列
   （任务单写明：NSID：操作几号 Namespace、Opcode：写/读、NLB：写多大、SLBA：写到哪个逻辑地址、PRP：数据在Host内存位置）；
   一条 64 Byte 命令只是一张"任务单"，真正的 4KB 用户数据在 Host 内存中；
3. 按门铃 Doorbell，通知 SSD 站长（Controller）；
4. Controller 拿到任务，FTL 转换地址，命令 NAND 闪存写入数据；
5. 写入完成，Controller 往 CQ 完成队列填写完成回执；
6. SSD 给主机发中断，主机读取回执，本次 IO 完成。

### Namespace

- 一块 NVMe 物理 SSD 控制器，可以划分多个 Namespace（NSID）。
- 一个 Namespace 对外呈现为一块独立磁盘设备 `/dev/nvme0n1`、`nvme0n2`。
- 物理控制器 1 个，可以虚拟出多个逻辑磁盘。
- 可以设置每个 namespace 独立容量、NAWUN/NAWUPF 原子写单元。

## ASIC vs Firmware

- ASIC：硬件电路，固定死，提供各种各样硬件加速模块。
- Firmware：软件，告诉硬件什么时候、怎么去用这些模块。固件就是 SSD 主控 ASIC 芯片里面跑的"内置小程序"，硬件芯片（ASIC）是身体，固件是它的大脑软件。
- 固件**存在 SSD 自己的 Flash 里面**，不在主机电脑上。
- 固件可以升级：通过 NVMe admin 命令给 SSD 刷新版本固件。硬件 ASIC 本身不能改，固件升级相当于给机器人更新程序。

## IO 路径：文件系统写入 vs 字符设备直写

```
┌───────────────────────────────────────────────────┐
│              应用程序（fio）                        │
├─────────────────────────┬─────────────────────────┤
│  路径A: 文件系统写入      │  路径B: 字符设备直接写入  │
│  /mnt/nvme0n7/file      │  /dev/ng0n2             │
├─────────────────────────┤                         │
│  虚拟文件系统层（VFS）    │                         │
├─────────────────────────┤                         │
│  ext4 / xfs 文件系统     │                         │
├─────────────────────────┤                         │
│  块层（Block Layer）     │                         │
│ （IO调度、合并、分片）    │                         │
├─────────────────────────┴─────────────────────────┤
│           NVMe 驱动（nvme-core / nvme-pci）         │
├───────────────────────────────────────────────────┤
│                    PCIe 总线                       │
├───────────────────────────────────────────────────┤
│            SSD 控制器 + FTL + NAND                  │
└───────────────────────────────────────────────────┘
```

| 路径 | 经过的层 | 设备节点 |
| --- | --- | --- |
| A：文件系统 | VFS → ext4/xfs → 块层 → NVMe 驱动 → SSD | /dev/nvme0n7 + 挂载点 |
| B：字符设备 | **跳过** VFS / 文件系统 / 块层 → NVMe 驱动 → SSD | /dev/ng0n2 |

## FIO

FIO：Flexible I/O Tester 测试工具（用法见 [testing/Samanea测试笔记](../testing/Samanea测试笔记.md)）。

## LVM 接管 SSD（PV）vs 直接分区格式化 fio 读写

1. SSD → LVM：物理盘做 **PV 物理卷** → VG 卷组 → LV 逻辑卷 → mkfs 文件系统 → mount → fio 读写
2. 直接裸盘流程：SSD（或分区）→ mkfs 文件系统 → mount → fio 读写

层次栈不同，对比如下：

| 维度 | LVM(PV→VG→LV) | 直接 mkfs mount 裸盘 |
| --- | --- | --- |
| 磁盘聚合 | ✅多块 SSD 打包成一个大存储池 VG；可以跨多块盘做一个 LV | ❌每块磁盘独立，不能把多块盘合并成单一卷（要合并只能用 RAID） |
| 在线扩容缩容 | ✅LV 可以在线扩容，不用重新格式化；可以快照、镜像 | ❌扩容麻烦，分区大小改完要调整文件系统，无原生快照 |
| 底层映射 | 逻辑卷 LV 是逻辑设备，IO 经过 LVM 映射层，会有极小 CPU 开销 | IO 直接下发到块设备，路径更短 |
| 故障风险 | 一块 SSD 坏，如果没有 LVM 镜像，整个 VG 损坏 | 单盘故障只影响本盘数据 |

其他方式：SSD → mdadm 创建 RAID0/RAID1/RAID5/RAID6 → /dev/md0 → mkfs.xfs → mount → fio（其他需要再做研究）。

mount 核心作用：把**已经建好文件系统的块设备**，关联到目录树的某个目录（挂载点），让这个目录下可以读写文件。只做"接入目录树"。
