BMC 是什么
BMC(Baseboard Management Controller,基板管理控制器) 是服务器主板上一颗独立的小型管理芯片(常见厂商有 ASPEED AST2500/AST2600),它自带 CPU、内存、固件和独立网口,和主机的 CPU、操作系统互不依赖。

特点	说明
独立供电
服务器插上电源、没有开机时,BMC 就已经在运行
独立网口
有专用管理网口(IPMI/iDRAC/iLO 口),通过网络远程管理
与系统无关
主机宕机、没装系统时也能访问
BMC 主要做什么
监控硬件:读取温度、风扇转速、电源电压、PSU 状态、硬盘状态。
远程控制:远程开关机、重启、挂载 ISO、KVM(远程看屏幕)。
日志与告警:记录事件日志(SEL),异常时发告警。
盘管理:通过 SMBus/I2C 读取 NVMe SSD 的温度和健康状态(NVMe-MI),也可以点亮故障灯。
常见协议和工具有 IPMI(ipmitool)、Redfish、Web 界面。

查看机器型号 cmd ：
dmidecode -t system