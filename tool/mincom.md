
## minicom

```bash
ls /dev/tty*
minicom -D /dev/ttyCH343USB0

# 离开 minicom：Ctrl+A + x，或 pkill -9 minicom
# Ctrl+A -> z : help 界面
```

串口常用命令：`smpstate`、`showassertinfo`、`mat`、`$createrfs`

```bash
sudo minicom -D /dev/ttyUSB5 -c on -C /home/tcnsh/43.34_0025H_minicom.log
```