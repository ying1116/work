PI

PI type 是 namespace 格式化时定下的规则，pi_act 和 pi_chk 是每条读写命令上的选项。

背景：每个 LBA 带 8 字节 PI
```bash
Guard（2 字节）：数据的 CRC16，防数据被改坏。
Application Tag（2 字节）：主机自定义的标记，盘只做比较不解释。fio 默认填 0x1234。
Reference Tag（4 字节）：把数据块和它的 LBA 绑定，防写错位置或读错位置。
```
PI type：format 时定，决定 ref tag 的语义

对应 nvme format --pi=，脚本里是 dps。
```bash
Type 0：不启用 PI。
Type 1：ref tag 必须等于该块 LBA 的低 32 位。
Type 2：ref tag 的起始值由主机在命令里给出，之后逐块加 1；通常也用 LBA。
Type 3：ref tag 没有定义的含义，盘不校验它，只有 guard 和 app tag 有意义。
```
另外有个"免检"约定：Type 1/2 下 app tag 为 0xFFFF 的块不做校验；Type 3 下要 app tag 为 0xFFFF 且 ref tag 为 0xFFFFFFFF。按协议，format 后未写过或被 trim 的块，盘会返回全 FF 的 PI，读它们不会报错。

```bash
pi_act：PI 由谁生成（命令里的 PRACT 位）
pi_act=1：盘负责。写时盘自己生成 PI，读时盘校验后剥掉。主机只收发纯数据，块大小是 4096。
pi_act=0：主机负责。写时主机把 PI 和数据一起发下去，盘校验后原样存；读时盘校验后连 PI 一起返回。这才是真正的端到端保护。脚本用的是扩展 LBA（ms=1），PI 紧跟在数据后面，所以块大小是 4096+8=4104 的倍数。
```
pi_chk：这条命令校验哪些字段（命令里的 PRCHK 位）
可选 GUARD、APPTAG、REFTAG，任意组合。它有两层作用：
```bash
对盘：只校验列出的字段，没列的不看。
对 fio（pi_act=0 时）：写的时候只填列出的字段，读回来也只校验这些。没列的字段 fio 不碰，在扩展 LBA 下就是 buffer 里的随机数据。
```

三者的关系
```bash
PI type 决定 pi_chk 该选什么：Type 1/2 三项都有意义，应写 GUARD,APPTAG,REFTAG；Type 3 只能写 GUARD,APPTAG。
pi_act 决定 pi_chk 没列的字段会怎样：pi_act=1 时盘会自己生成合法的 PI；pi_act=0 时没列的字段就是垃圾值。
所以 pi_act=0 加 Type 1/2 时，pi_chk 必须带 REFTAG，否则盘上存的 ref tag 不合法。
```

对应到这个脚本
脚本固定用 pi_act=0 和 pi_chk="GUARD,APPTAG"，而 PI type 从 1/2/3 随机：

随机到 Type 3：没问题，ref tag 本来就不校验。
随机到 Type 1/2：fio 自己读写都不查 ref tag，所以它的结果正常。但盘上的 ref tag 是随机值，之后内核经块设备读这些块时会校验 guard 和 ref tag，就会报 Reference Tag Check Error。这就是上一条我推断 media_errors 上涨的来源。
```

SYS_FNS_RandomFlexNSWithFio.py：
 问题：

选 5 个跑 fio：随机选，不是连续的
randFioNsIdList = random.sample(randAllNsIdList, 5)
random.sample(列表, k) 的意思是：从列表里随机抽 k 个，不重复。相当于把 200 个 nsid 写在纸条上放进箱子，摸出 5 张。

结果可能是 [17, 3, 188, 64, 120]，不连续，也不按顺序。

2. 剩下的是空闲列表
idleNSIdList = [id for id in randAllNsIdList if id not in set(randFioNsIdList)]
就是 200 个里去掉上面 5 个，剩 195 个 nsid。只有这 195 个可以被删。

3. 算出要删几个
deleteCnt = random.randint(1, len(namespaceMap)) - len(randFioNsIdList)
分两步算：

先 random.randint(1, 200)，得到一个 1~200 之间的数，记作 r。
再 deleteCnt = r - 5。
r 和 deleteCnt 的对应关系：

r = 1、2、3、4 → deleteCnt = -4、-3、-2、-1
r = 5 → deleteCnt = 0
r = 6 → deleteCnt = 1
r = 100 → deleteCnt = 95
r = 200 → deleteCnt = 195
我上一条说的"1~4"指的是 r，不是删除个数。r 落在 1~4 时删除个数是负数，这是 bug。


在create 时：
random.randint(len(namespaceMap), self.nsNumber-len(namespaceMap)) 没动。比如 200 个删掉 30 个剩 170 个，这一行就是 random.randint(170, 86)，照样报 empty range。


空闲列表：在 while 循环里每次重新计算，并排除正在跑 fio 的 namespace，包括 Step2 的 5 个和循环里新建后发了 fio 的那些。空闲列表为空时跳过删除。