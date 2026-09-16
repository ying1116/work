# `Samanea_Scripts/Tool/` 学习指南（导航版）

## 这个目录是什么

`Samanea_Scripts/Tool/` 下有约 **117 个 `.py` 脚本 + 8 个 `.sh` 脚本**，数量上是整个仓库里最大的一个目录，但它和你之前读过的所有 `SysXXX`/`CustomerTool` 目录性质完全不同。

先看两个统计数字：117 个 `.py` 脚本里，**只有 60 个（约一半）真正继承了 `TestCase.TestCase`**，**110 个有独立的 `if __name__ == '__main__':` 入口**。换句话说：

- 这个目录不是"一个专项的系列测试用例"，而是**一批性质各异的基础设施脚本的大杂烩**：有的是被其它测试脚本 `import` 后调用的工具函数库；有的是运维人员现场排查/装机时手动敲命令跑的独立小工具（装驱动、控继电器断电、解析日志、汇总结果）；也有一部分确实是标准的 `TestCase` 测试用例，只是历史上被放进了 `Tool` 目录（可能是某个 feature 早期的验证脚本，或者是从别的目录挪过来忘了搬家）。
- **不是所有 `Samanea_Scripts` 下的脚本都是要跑"Pass/Fail"判定的测试用例。** 这是理解本目录最重要的一点——你在这里会看到大量脚本没有 `<STEPS>`、没有 Pass/Fail 判定逻辑，甚至没有继承 `TestCase.TestCase`，纯粹是"跑一遍某个操作、打印/写文件、结束"，本身不存在"测试通过"这个概念。
- 判断一个脚本是"独立工具"还是"标准测试用例"，最快的两个信号：① 有没有 `class XXX(TestCase.TestCase):`；② 类定义里有没有用 `@TestCase.CatchException` 装饰 `run()` 方法、docstring 里有没有认真写 `<STEPS>`。两者都有，通常就是标准测试用例；两者都没有（哪怕类名和文件名一样以 `Tool_` 开头），基本可以确定是独立工具脚本。

这个目录的价值在于：你以后自己写辅助脚本、或者需要现场装一个继电器驱动、解析一份日志、批量控制断电时，**这里几乎都能找到现成的例子**，不用每次都重新发明轮子。

---

## 前置概念

| 术语 | 含义 |
| --- | --- |
| **UNC（Unrecovered Error，不是Windows的UNC路径）** | 出现在 `Tool_ReadUNC.py`、`checkStatus="UnrecoveredReadError"` 里，是 NVMe 协议里的一个真实状态码（读一个逻辑块时，盘发现介质错误且无法通过内部纠错恢复，返回该状态）。第一次看到"UNC"这个缩写容易联想成 Windows 网络共享路径（`\\server\share`），但在本仓库语境下它和网络路径没有任何关系 |
| **Relay（继电器）断电** | 和 `PowerCycle.py`/`SysXXX` 目录里常见的"NVMe层PF断电"、"PCIe热插拔"不是同一件事：Relay是**物理上真的把供电线路断开再接通**，通常通过一块继电器控制盒 + I2C适配器（`sfx-I2C-PF` 命令）或网络继电器（IP+开关命令）实现，模拟"真实拔电源"这种最粗暴的断电场景。这需要额外的硬件（继电器盒/网络插座），不是所有测试环境都具备 |
| **`/sys/bus/pci/devices/<BDF>/remove` + `rescan`** | Linux下手动移除/重新扫描一个PCIe设备的标准方式：写`remove`让内核"忘掉"这个设备（下次`nvme list`就看不到了），写`/sys/bus/pci/rescan`让内核重新枚举总线上的设备。Relay断电类脚本几乎都会配合这两步——先`remove`避免内核对着一个刚被断电的"僵尸"设备发命令报错，断电重新上电后再`rescan`让设备重新出现 |
| **适配器/继电器映射文件（`.adaptorPort.json`）** | Relay类脚本运行时需要知道"当前这个PCIe插槽对应哪个继电器/哪个I2C设备编号"，这份映射关系存在一个和机器绑定的json文件里（`Config.CONTENT._getRelay()`读取），本质上是"实验室硬件接线表的电子化"。如果这份文件和实际接线不匹配，Relay类脚本大概率会报错或者断错卡 |
| **`parse.cfg` 类"参数中转文件"** | 一些工具脚本（如`Tool_ParseConfig.py`）本身不做任何测试动作，只是读一份json配置（型号/容量/NAND对照表），拼出一段命令行参数字符串，写到当前目录的`parse.cfg`文件里。这类脚本的价值在于**被外部（通常是Jenkins流水线的shell层）读取这个文件，拼到下一个真正测试脚本的启动命令里**，脚本本身既不连接盘也没有Pass/Fail |
| **docstring 头部元数据不完全可信** | 几乎每个脚本开头都有`<SCRIPTNAME>`/`<DESCRIPTION>`/`<AUTHOR>`等标签，但这只是**书写约定，不是强制校验的**。本目录里能找到真实的反例（后面第7个代表脚本会展示）：文件`Tool_SFXRelayDriverInstall.py`内部的`<SCRIPTNAME>`标签写的却是`Tool_IOLTestResult.py`，明显是复制了别的脚本后忘记改头。**读代码时应该以文件名和真实逻辑为准，不要完全信docstring里的自我描述** |
| **无`__main__`保护的"裸执行"脚本** | 标准`TestCase`脚本的套路是文件底部写`if __name__ == '__main__':`再实例化调用；但本目录里像`Tool_SPDKCommand.py`这类底层调试工具，参数解析、设备连接、命令发送都直接写在模块顶层（没有任何`if __name__`判断），意味着这个文件**只要被执行（甚至被误`import`）就会立刻尝试连接硬件、发送命令**，这是和标准测试用例很不一样的编写风格，现场使用时要小心 |

---

## 子分类

| 分类 | 独立工具 / 标准TestCase | 特征 | 代表脚本 |
| --- | --- | --- | --- |
| 1. 电源控制类（Relay/Power/PF） | 大部分是独立工具（不继承`TestCase`） | 通过继电器I2C/网络插座物理断电，或封装`sfx-I2C-PF`/PCIe remove+rescan | `Tool_RelayPowerOn.py`、`Tool_RelayPowerOff.py`、`Tool_RelayPowerCycle.py`、`Tool_OnlyPower.py`、`Tool_RemotePF.py`、`Tool_RecoverDevices.py`、`Tool_RecoverStep.py` |
| 2. 配置解析/参数生成类 | 独立工具（即使用了`TestCase`外壳，也只是为了复用日志/参数解析能力，没有Pass/Fail语义） | 读json/xlsx配置，拼出命令行参数或写入中转文件，供后续脚本/流水线消费 | `Tool_ParseConfig.py`、`Tool_SFXDriveConfig.py`、`Tool_PerfPatternMatrixConfig.py`、`Tool_ChoiceFeatureCaseList.py`、`Tool_SetGCThd.py`、`Tool_SetWLThrd.py` |
| 3. IO校验工具类（写读验证系列） | 标准TestCase（继承`TestCase.TestCase`，有`<STEPS>`/`CatchException`） | 最基础的顺序/随机/多线程写读校验，常被当作"环境是否能跑通"的第一个验证脚本 | `Tool_WriteReadVerify.py`、`Tool_AsycWriteReadVerify.py`、`Tool_MultiWriteReadVerify.py`、`Tool_SyncSeqWriteReadVerify.py`、`Tool_ReadLba.py`、`Tool_WriteLba.py`、`Tool_ReadUNC.py` |
| 4. SPDK/底层命令调试类 | 独立工具（多数无`__main__`保护，模块级直接执行） | 直接走SPDK用户态驱动或`ctypes`发NVMe Admin命令，绕开`TestCase`框架，给开发/资深工程师现场调试用 | `Tool_SPDKCommand.py`、`Tool_SPDKIO.py`、`Tool_FuseCommand.py`、`Tool_CMBRegisterTest.py`、`Tool_GetSetBlockPE.py` |
| 5. 日志Dump/解析类 | 独立工具 | 导出/解析事件日志（Event Log）、遥测日志（Telemetry）、DDR日志、VU调试信息等 | `Tool_EventLogDump.py`、`Tool_EventLogByNvmeCli.py`、`Tool_EventLogParse.py`、`Tool_TelemetryLogDump.py`、`Tool_DDRLogDump.py`、`Tool_DumpVUInfo.py` |
| 6. 结果解析/统计报表类 | 独立工具（完全不接触盘，纯做数据处理） | 把测试框架产出的json/log结果转成xls报表，或去内部报表服务器查历史Pass/Fail统计 | `Tool_IOLTestResult.py`、`getTestCaseResultInfo.py`、`Tool_GetScriptsInfo.py`、`Tool_PerformanceResultAnalysis.py`、`Tool_GcdaResultCombine.py`系列 |
| 7. 环境安装/固件更新类 | 独立工具 | 装驱动（继电器CH347驱动）、装`sfx-tools`、刷固件/NOR镶像 | `Tool_SFXRelayDriverInstall.py`、`Tool_VerifySfxToolsInstallLogic.py`、`Tool_FwUpdate.py`、`Tool_UpdateNorImg.py`、`Tool_UpdateBL2.py`、`Tool_ForceGoldImage.py` |
| 8. 运维监控/远程管理类 | 独立工具 | 通过SSH远程查询其它测试机的脚本运行状态，不直接操作本机盘 | `Tool_MonitorScriptRunningState.py`、`Tool_MasterSlave.py` |
| 9. 其它标准TestCase测试用例 | 标准TestCase | 具体特性的验证脚本（坏块注入、CRC错误注入、压缩率、TCG PSID恢复、只读模式等），本质和`SysXXX`目录里的用例没区别，只是历史上放进了`Tool`目录 | `Tool_InjecDieWithRandomBlock.py`、`Tool_InjectHWCrcError.py`、`Tool_TCGRevertByPSID.py`、`Tool_EnterReadOnlyMode.py`、`Tool_CompressPercentage.py`、`Tool_MYR2345_PERST.py` |
| 10. Shell脚本工具 | 独立工具 | fio性能扫描、环境检查、编译、批量升级 | `Random_single_job_fio.sh`、`Random_multi_job_fio.sh`、`Seq_single_job_fio.sh`、`CheckEnvBeforeTest.sh`、`build_lib.sh`、`Tool_FWUpgradeByNVMeCli.sh` |

---

## 8个代表脚本速览

### 1. `Tool_WriteReadVerify.py` —— 标准TestCase，最基础的写读校验（新人上手第一个脚本）

**一句话：** 在指定`slba`写入一段固定/随机pattern的数据，再原样读回并逐字节比对，是[00_学习路线图](00_学习路线图.md)里明确建议新人第一个上手跑的脚本。

```61:69:Samanea_Scripts/Tool/Tool_WriteReadVerify.py
        self.logger.info("####### send write command ########")
        ioexe.samanea_write(slba=slba, elba=slba+cnt-1, txCnt=cnt, writeBufList=writeBuf)
        self.logger.info("####### send write command pass ########")
        
        readBuf = self.buffer.createOneBuf(secCnt=cnt, pattern=0x34343434)
        self.logger.info("=== Dump Read Buffer before read:")
        readBuf.dump_buf(0, 0x60)
        self.logger.info("####### send read command ########")
        ioexe.samanea_read(slba=slba, elba=slba+cnt-1, txCnt=cnt, writeBufList=writeBuf, readBufList=readBuf, dtCompare=True)
```

**工具还是测试用例？** 标准TestCase——继承`TestCase.TestCase`，`run()`被`@TestCase.CatchException`装饰，`dtCompare=True`就是Pass/Fail判定点（写读数据不一致会抛`DataMisCompare`）。**怎么被使用：** 既可以单独跑验证环境是否搭通，也常被其它复杂脚本当作"最小验证单元"参考写法。

---

### 2. `Tool_RelayPowerCycle.py` —— 继电器物理断电控制（独立工具）

**一句话：** 先通过`getPciInfo`定位目标盘的PCIe地址，判断走`sfx-I2C-PF`（本地I2C适配器）还是网络继电器，执行"断电→等待→（如设备还在总线上）remove→再上电→rescan"的完整一套物理断电流程。

```114:122:Samanea_Scripts/Tool/Tool_RelayPowerCycle.py
    def powerByRelay(self, devInfo=None, hostIP=None, pciPort=None):
        self.pwoff(devInfo, hostIP, pciPort)
        time.sleep(1)
        for _pciPort in self.pciPort:
            removePath = "/sys/bus/pci/devices/%s/remove" % _pciPort
            if os.path.exists(removePath):
                self.removePCI(pciPort=_pciPort)
        time.sleep(3)
        self.pwon(devInfo, hostIP, pciPort, rescan=True)
```

**工具还是测试用例？** 独立工具——类定义是`class Tool_RelayPowerCycle(object):`，**没有继承`TestCase.TestCase`**，自己用`optparse`解析`--pciPort`参数，自己写了一个简易`Logger`类。**怎么被使用：** 现场需要"真的拔一次电再插上"（比如验证盘断电后能否正常重新枚举）时手动跑一次，兄弟脚本`Tool_RelayPowerOn.py`/`Tool_RelayPowerOff.py`则是只做单一方向的动作。

---

### 3. `Tool_ParseConfig.py` —— 配置解析类，生成参数中转文件（独立工具/伪TestCase）

**一句话：** 读取一份json配置（型号NAND类型 × 容量 → 该配置对应的`capacityChange`/`compression`/`sectorSize`参数），拼成一段命令行参数字符串写入当前目录的`parse.cfg`文件，供外层脚本（一般是Jenkins流水线）读取后拼进下一个真正测试脚本的启动命令。

```65:77:Samanea_Scripts/Tool/Tool_ParseConfig.py
                content = self.parseconfig()
                self.logger.info("Current Nand Info %s, Current Capacity %s"%(nandType, capacity_name))
                for cardinfo  in content['cards']:
                    if nandType in cardinfo["name"] and capacity_name in cardinfo["physical_capacity"]:
                        if cardinfo["xcapacity"]:
                            parser_str += " --capacityChange=%s"%cardinfo["xcapacity"]
                        if cardinfo["compression"]:
                            parser_str += " --compression=%s"%cardinfo["compression"]
                        if cardinfo["sector_size"]:
                            parser_str += " --sectorSize=%s"%cardinfo["sector_size"]
                        break
            print(parser_str)
            f.write(parser_str)
```

**工具还是测试用例？** 表面继承了`TestCase.TestCase`（为了复用`self.logger`/`self.options`等基础设施），但`run()`里从头到尾没有任何Pass/Fail判定，纯粹是"读配置→算参数→写文件"，本质是配置解析工具，不是测试用例。**怎么被使用：** 在真正的性能/容量类用例跑之前先执行一次，把`parse.cfg`的内容读出来拼进下一条命令。

---

### 4. `Tool_SPDKCommand.py` —— SPDK底层命令调试工具（独立工具，无`__main__`保护）

**一句话：** 命令行直接指定`opcode`/`cdw10~cdw15`等NVMe Admin命令字段，绕开`TestCase`框架直连SPDK接口发送一条自定义Admin命令并`dump`返回buffer，是给熟悉NVMe协议的工程师现场手动验证某个VU/Admin命令行为用的"瑞士军刀"。

```39:47:Samanea_Scripts/Tool/Tool_SPDKCommand.py
def spdkAdminRes(nvme0, opcode, nsid, buf_addr=0, buf_size=0, cdw10=0, cdw11=0, cdw12=0,
                 cdw13=0, cdw14=0, cdw15=0, fuse=0, psdt=0, cid=0, wait_complete=1,
                 checkPass=True, checkStatus=None, timeoutTime=60):

    stime = time.time()
    try:
        ret = nvme0.send_admin_cmd(opcode=opcode, fuse=fuse, psdt=psdt, cid=cid, nsid=nsid, buf_addr=buf_addr, buf_size=buf_size,
                                    cdw10=cdw10, cdw11=cdw11, cdw12=cdw12, cdw13=cdw13, cdw14=cdw14, cdw15=cdw15, wait_complete=wait_complete,
                                    waitTime=timeoutTime)
```

**工具还是测试用例？** 独立工具——整个文件没有一个类继承`TestCase.TestCase`，也**没有`if __name__ == '__main__':`保护**，参数解析和命令发送代码直接写在模块顶层，文件一执行就会立刻尝试连接设备发命令。**怎么被使用：** 现场手动敲一行`python3 Tool_SPDKCommand.py --opcode=0xC0 --cdw10=... `验证某个具体命令的返回，不追求自动化。

---

### 5. `Tool_IOLTestResult.py` —— 结果解析/报表类（独立工具，完全不碰盘）

**一句话：** 读入框架自动生成的测试结果json（结构类似`{'tests': {'1.1.1': {'result': 'PASSED', 'time': '...'}}}`），转成一份`.xls`报表，方便人工/邮件汇报查看。

```41:59:Samanea_Scripts/Tool/Tool_IOLTestResult.py
with open(options.file, 'r', encoding='utf-8', errors='ignore') as f:
   rows = json.load(f)['tests']

# >>> rows['tests']
# {'1.1.1': {'result': 'PASSED', 'time': '0:00:10.161494'}, '1.1.2': {'result': 'FAILED', 'time': '0:00:04.450616'}}

header = tuple(['scripts', 'result', 'time'])

data = []
for row in rows.keys():
    body = [row]
    body.append(rows[row]['result'])
    body.append(rows[row]['time'])
    data.append(tuple(body))

data = tablib.Dataset(*data,headers=header)

resultxls = options.file.split('.json')[0]+'.xls'
open(resultxls, 'wb').write(data.xls)
```

**工具还是测试用例？** 独立工具——纯数据处理脚本，不`import`任何`Samanea_Lib`设备相关模块，甚至连`TestCase`都没引用。**怎么被使用：** 拿一批case跑完后生成的汇总json文件作为`--file`参数手动跑一次，得到可以直接发邮件的Excel报表。

---

### 6. `Tool_MonitorScriptRunningState.py` —— 运维监控类（独立工具，纯SSH远程操作）

**一句话：** 通过SSH登录几台指定IP的测试机，抓取正在跑的脚本名和最新日志里的循环进度（`Start test loop | loopNum`关键字），汇总打印各台机器当前跑到哪一步，本身完全不连接任何NVMe盘。

```31:39:Samanea_Scripts/Tool/Tool_MonitorScriptRunningState.py
    def send_cmd_by_ssh(remote_ip, cmd_line, print_info=False):
        query_cmd = "sshpass -p 'scaleflux' ssh -tt -o ConnectTimeout=10 -o ConnectionAttempts=3 " \
                    "root@{} \"{}\"".format(remote_ip, cmd_line)
        if print_info:
            print(f"[{remote_ip}]\t{query_cmd}")
        res = os.popen(query_cmd).read().strip()
        if print_info:
            print(f"[{remote_ip}]\tResult:\n{res}")
        return res
```

**工具还是测试用例？** 独立工具——一个普通Python类，不继承`TestCase.TestCase`，也不`import` `Samanea_Lib`里任何设备相关模块，本质是一个SSH巡检脚本。**怎么被使用：** 同时压测多台机器时，不想一台台登录看进度，跑一次这个脚本集中查看所有机器的运行状态。

---

### 7. `Tool_SFXRelayDriverInstall.py` —— 环境安装类，附docstring不可信的真实案例

**一句话：** 编译安装继电器I2C适配器所需的CH347 USB驱动（`ch34x_pis`内核模块）、编译出`sfx-I2C-PF`/`sfx-adapt-SN`两个可执行文件并链接到`/usr/bin/`，是使用Relay断电（分类1）前必须先跑一次的环境准备脚本。

```49:63:Samanea_Scripts/Tool/Tool_SFXRelayDriverInstall.py
# make install CH347 driver
print("Log----------Install sfxRelay driver!!!")
pwd = os.getcwd()
if not options.driverPath:
    path = pwd.split("Samanea_Scripts")[0]
    ch347_path = os.path.join(path, 'App/')
else:
    if os.path.isdir(options.driverPath):
        ch347_path = options.driverPath
    else:
        raise Exception("You need give a path!!!")

print(f"Log----------Make install CH347 driver: cd {ch347_path}; sudo rm -rf /usr/local/CH347PAR* {exeSNPath} {exePath} /etc/ld.so.conf.d/ch347.conf; sudo tar -xf CH347PAR* -C /usr/local/; cd /usr/local/CH347PAR*/driver/; sudo make install")
ret = os.system(f"cd {ch347_path}; sudo rm -rf /usr/local/CH347PAR* {exePath} /etc/ld.so.conf.d/ch347.conf; sudo tar -xf CH347PAR_LINUX_V2.0.tar.gz -C /usr/local/; cd /usr/local/CH347PAR*/driver/; sudo make install")
if ret != 0:
```

**工具还是测试用例？** 独立工具——顶层直接执行系统命令，无`TestCase`、无Pass/Fail。**特别提醒：** 这个文件docstring里的`<SCRIPTNAME>`标签实际写的是`Tool_IOLTestResult.py`（明显是复制粘贴后忘记改），是本目录"docstring头部元数据不可信"这条前置概念的真实出处，读代码时一定要以文件名和实际逻辑为准。**怎么被使用：** 新搭一台断电测试机时先跑一次，把继电器驱动和控制程序装好，后续Relay类脚本才能正常调用`sfx-I2C-PF`。

---

### 8. `Tool_VerifySfxToolsInstallLogic.py` —— 用"Stub对象"复用框架逻辑的验证工具

**一句话：** 不初始化任何真实测试用例，只是伪造一个具备`logger`和`options.fwRepo`两个属性的最小"替身对象"（`StubTestCase`），传给`ExtendModule.installPackage()`，观察打印日志确认"该装sfx-tools还是该跳过"这条安装判断逻辑是否符合预期，是[02_Debug排查手册](02_Debug排查手册.md)提到过的、SysFIO之外用于验证基础设施逻辑本身的例子。

```76:81:Samanea_Scripts/Tool/Tool_VerifySfxToolsInstallLogic.py
class StubTestCase(object):
    """ExtendModule only needs logger and options.fwRepo from the test case instance"""

    def __init__(self, fwRepo=None):
        self.logger = VerifyLogger()
        self.options = argparse.Namespace(fwRepo=fwRepo)
```

**工具还是测试用例？** 独立工具——docstring里明确写了"This tool does not init a test case"，`main()`里直接`argparse`收参数、调用`ExtendModule.installPackage()`，没有Pass/Fail判定，靠人眼看日志判断行为对不对。**怎么被使用：** 怀疑"某次跑case时sfx-tools该装/该跳过的逻辑"有问题时，不用跑一个完整的真实case，用这个工具单独复现`installPackage`那一段逻辑，缩小排查范围。

---

## 现场排查通用建议

1. **先判断这是不是"测试用例"再决定排查思路。** 看到脚本报错，第一步先确认它有没有继承`TestCase.TestCase`、有没有`<STEPS>`。如果没有（本目录一半都是这种），说明它压根不存在"Pass/Fail"这回事，[02_Debug排查手册](02_Debug排查手册.md)里`DMC`/`CommandTimeout`那套异常分类对它不适用，报错大多是**参数没传对、依赖没装、环境和脚本假设不一致**（比如`Tool_ParseConfig.py`报"Can't find config fig"，就是`--inputConfig`路径给错了，不是产品有bug）。
2. **脚本里的`os.system`/`os.popen`调用很多不检查返回码，出问题要拿真实命令去现场手动跑。** 比如`Tool_RelayPowerOn.py`执行`os.system("echo 1 > /sys/bus/pci/rescan")`后完全没判断返回值就直接`sleep(60)`，如果rescan实际失败了，脚本本身不会报错，现场会看到"设备迟迟没回来"这种现象——遇到这类"脚本没报错但结果不对"的情况，把日志里打印出来的实际命令原样拷到shell里跑一遍，往往比看Python代码更快定位问题。
3. **不要完全相信docstring头部的自我描述，以文件名和真实代码逻辑为准。** `Tool_SFXRelayDriverInstall.py`的`<SCRIPTNAME>`写的是别的文件名就是活生生的例子，说明这批脚本的文档头质量参差不齐，遇到"docstring说的和代码做的不一样"时不用惊讶，直接信代码。
4. **涉及Relay/继电器的脚本报错，先查硬件接线和映射文件，别急着看代码。** `.adaptorPort.json`记录的是"哪个PCIe插槽对应哪个继电器/I2C设备编号"，这是和物理机器绑定的配置。如果实验室换了台机器、换了个插槽但没更新这份映射文件，Relay类脚本会报"relay not exists"或者干脆断错了另一块盘，这类问题几乎都是环境/接线没同步，而不是脚本逻辑错了。

---

## 小结

- `Samanea_Scripts/Tool/` 是一个约117个脚本的大杂烩目录，**不能假设里面的脚本都是"要看Pass/Fail"的标准测试用例**——统计下来只有约一半（60/117）真正继承了`TestCase.TestCase`，其余是被复用的工具函数/独立运维脚本。
- 快速判断一个脚本性质的方法：看**是否继承`TestCase.TestCase`** + **是否有`<STEPS>`/Pass-Fail判定逻辑**；两者都有是标准测试用例，都没有基本就是独立工具。
- 本目录常见的独立工具子类型包括：电源控制（Relay物理断电）、配置解析（生成`parse.cfg`供流水线消费）、SPDK底层命令调试（无`__main__`保护、裸执行）、日志Dump/解析、结果统计报表、环境安装（装驱动/装sfx-tools/刷固件）、运维监控（SSH远程巡检）。
- 遇到本目录脚本报错，第一步先判定它是不是标准测试用例——不是的话，`02_Debug排查手册`里那套"看`error_value_check.json`、认异常类型"的方法论大多用不上，应该按"运维脚本调试"的思路查参数、查环境、查依赖，把日志里的实际命令拿到现场手动复现。
- 别轻信脚本docstring头部的`<SCRIPTNAME>`等元数据标签，本目录里就有真实的复制粘贴遗留案例，一切以文件名和代码实际逻辑为准。
- 涉及Relay继电器断电的脚本额外依赖硬件接线和`.adaptorPort.json`映射文件，排查这类问题优先确认环境配置和物理接线是否匹配，而不是死磕代码逻辑。
