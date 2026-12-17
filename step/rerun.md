
QL setup cmd
在另一台机器上执行
```bash
cd samanea/Samanea_Scripts/Tool
python3 Tool_AsicCIMaster.py --fwRepo ql_fw_main --branch release/rc_K04 --fwVersion UK040B16  --hostIP 10.35.29.55 --baseDir /home/tcnsh/farm/samanea/Samanea_Scripts/Tool --updateUnion 1 --sectorSize 0xffff --aes 2 --aesEncMode 2 --reboot 1 --updateBL2 1 --readEhFailAssert 1 
```

Aspen setup

```bash
--updateUnion 1 --sectorSize 0xffff --aes 2 --updateBL2 1 --readEhFailAssert 1

 python3 Tool_AsicCIMaster.py --fwRepo aspen_fw --branch personal/xli/aspen --fwVersion UK000A6E --hostIP 10.35.45.179 --baseDir /home/tcnsh/farm/samanea/Samanea_Scripts/Tool --updateUnion 1 --sectorSize 0xffff --aes 2 --updateBL2 1 --readEhFailAssert 1
```

脚本运行：

```bash
python3 ./Samanea_Scripts/CustomerTool/CT_SFXTool_WithStaticNVMe.py --runID asic --runType "Feature Regression"  --product quinceLite --currentFWBranch feature/QLD-6396  --fwRepo ql_fw_main --driverType=1
```

???
```bash
python3 Tool_PrintLogInfo.py --fileName /home/tcnsh/farm/samanea/Samanea_Scripts/SysCompatibility/SYS_CMPT_FWUpgradeWithBakedCard.py --loggerName /samanlog/SYS_CMPT_FWUpgradeWithBakedCard.py_2026-08-05_09-59-00.log --hostIP 10.35.43.14
```