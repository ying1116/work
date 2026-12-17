OCP 2.6 协议原文：


NVMe-AD-23 The device shall support the Format NVM command on a per namespace basis (i.e., bit 0
and bit 1 of the Format NVM Attributes field in Identify Controller shall be cleared to 00b)


NVMe-AD-23
设备应支持按命名空间对NVM进行格式化操作

NVMe-AD-33:
2.7 协议变化，此次也包含了吗？


# sanitize
通道	位置	反映什么	典型值
Sanitize 命令的 CQE	Admin CQ	擦除是否成功启动	0 表示成功启动；失败则有 Invalid Field in Command、Invalid Namespace or Format、Sanitize In Progress 等
Sanitize Status Log（LID 81h）	SPROG、SSTAT	擦除的真实进度和最终结果（唯一权威）	001b 表示成功、010b 表示进行中、011b 表示失败、100b 表示完成但未释放
后续命令的 CQE	任意队列	当前处于哪种禁止状态	Sanitize In Progress、Sanitize Failed



# NUSE

字段	含义	典型关系
NSZE	命名空间标称大小（LBA 0 ~ n-1 总数）	上限
NCAP	任意时刻最大可分配的逻辑块数	NSZE ≥ NCAP
NUSE	当前已分配（写有有效数据、未被 deallocate）的逻辑块数	NUSE ≤ NCAP
变化规律：

Format 之后 NUSE 应为 0；
随写入增长；
只有收到 Deallocate（DSM / TRIM）​ 后才会下降——所以它常被用来验证 TRIM 是否真的释放了空间。


两个关键约束/坑：

Thin provisioning 约束：如果盘不支持 thin provisioning（id-ctrl 的 tnvmcap == 0），规范要求 NUSE 恒等于 NCAP。反过来，只有支持 TP 的盘，NUSE 才可能小于 NCAP。
NUSE 是估算值，有报告粒度：控制器不必对每个 LBA 精确计数，通常按映射单元（indirection unit，比如 4 KiB）对齐上报。所以 dealloc 掉一整个 IU 内的部分 LBA 时，NUSE 可能不降。你们框架里 nuseAfterWrite / nuseAfterDeallocate（NamespaceUtilization.py:128-137）返回的“(精确值, 按 IU 取整值)”二元组，就是在处理这个粒度问题。

sudo nvme id-ns /dev/nvme0n1 | grep -E 'nsze|ncap|nuse'

sanitize overwrite 流程：
先写满非零旧数据
建立“Sanitize 前的数据”，避免盘原本就恰好是目标状态。

发送 Overwrite + NDAS=1
SSD 内部用 OVRPAT=0xA5A5A5A5 覆盖介质。
如果设置两遍且 OIPBP=1，第二遍写取反值 0x5A5A5A5A。

等待 SPROG=FFFFh
只代表设备报告 Sanitize 已完成；SOS 表示完成方式：

001b：正常完成，没有发生 Unexpected Deallocate
100b：完成过程中执行了 Unexpected Deallocate
读 LBA 0
这是快速诊断：

读到预期 pattern：初步证明 Overwrite 生效
读到全 0：怀疑数据被 deallocate
读失败：说明完成后数据仍不可正常访问
它本身不是最终判定，只是留下一个直观样本。

整盘读回
这是正式判定：确认所有 LBA 都能读，并且每个字节都是最后一次 overwrite pass 的 pattern，防止只覆盖部分盘或部分数据异常

1. Unexpected Deallocate 是什么？
主机在发 Sanitize 命令时设置了 NDAS=1（No-Deallocate After Sanitize），意思是告诉 SSD：只擦除物理介质，不要自动把逻辑块标成已释放（TRIM / deallocate）。

但如果物理擦除后，旧的内部校验值（如闪存页上的 CRC / checksum）也一并被擦掉或失效，主机再来读这些没被释放的 LBA 时，SSD 读到的是校验不过的无效数据，没法正常返回。

为了不让主机后续读盘一直报校验错误，OCP NVMe-AD-19 和 NVMe 规范规定：这种情况下，SSD 必须违背主机 NDAS=1 的请求，自己强行把所有用户数据做一次 deallocate（释放映射，使后续读返回确定性的全 0）。


这种“主机要求不释放，但盘为了保证后续可读被迫释放了”的行为，就叫 Unexpected Deallocate（非预期释放）。完成后盘必须做两件事告诉主机：

把 Sanitize Status log 里的 SOS 设为 100b（Sanitize Operation Completed With Unexpected Deallocation），而不是普通的 001b。
若开启了对应异步事件通知，上报 Sanitize Operation Completed With Unexpected Deallocation 的 AEN