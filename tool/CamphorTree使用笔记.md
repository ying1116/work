# Camphor Tree 使用笔记

> 相关文档（Confluence）：
>
> - [How To Start Release Test On Camphor Tree](https://scaleflux.atlassian.net/wiki/spaces/SFXPV/pages/496927366/How+To+Start+Release+Test+On+Camphor+Tree)
> - [Camphor Tree Instructions](https://scaleflux.atlassian.net/wiki/spaces/VAL/pages/697630816/Camphor+Tree+Instructions)
> - [https://scaleflux.atlassian.net/wiki/spaces/SFXPV/pages/1730609184/How+to+start+personal+test+for+FW+debug](https://scaleflux.atlassian.net/wiki/spaces/SFXPV/pages/1730609184/How+to+start+personal+test+for+FW+debug)
> - [https://scaleflux.atlassian.net/wiki/spaces/SFXPV/pages/496927366/How+To+Start+Release+Test+On+Camphor+Tree](https://scaleflux.atlassian.net/wiki/spaces/SFXPV/pages/496927366/How+To+Start+Release+Test+On+Camphor+Tree)



## TestSuite 创建

创建 suite 需要：branch name（从哪里来）、run type。

页面字段示例：Product=QuinceLite，Workspace=SFX，Run Type=Daily Regression，Branch Name=Aspen-Daily-PV，Suite Name=ying-fake-test。

### testsuit upload

upload file → testsuite csv：

- 可以从上次 test result 中下载，筛选 case，比如 test fail 可以不跑，有些 fail 可能也不用跑，或者调整一下优先级。



### schedule

crontab：更新运行 time。

### testschedule

- 点一下 Name（蓝色），全选，删除 node，然后 back，upload node csv；**是否需要检查 node 的状态**
- 如果没有 schedule，需要自己填写每一个配置。



### periodicTask

- 若采用 FW commit & PR ID 来 trigger 测试，Enable 需要改成 No，启动后记得改回去，避免每天被 trigger。

**Test 开始后，去 Farm 下检查是否机器正常 setup。**

## Debug Workflow

- **scenario1**：caseA 需要换一台机器 rerun。方法：mp 中找到 pass 状态的机器，然后改成 case 需要的 DUT 即可。
- **scenario2**：caseB 需要 rerun，用原机器即可。先检查该机器的状态，并且检查没有 python 进程，可以在 Jenkins 上点 rebuild（机器掉电后，需要等几分钟，虽然 ssh 能连接上）。case 状态和机器状态都会变成 running。
- **scenario3**：case debug 完，不需要再跑。除了更新 case 的状态，还需要释放机器，可以手动执行恢复命令，然后在 mp 上更新状态为 pass；或者 setup 环境。
- **scenario4**：可以从 mp 选一些 pass 的机器，自己 debug 用，可以加 comment，并且改成 case 没有的 dut，比如 asic。
- **scenario5**：（待补充）



## MP workflow

机器显示 offline，可以在 Jenkins 上（Dashboard → Nodes → [IP]）：restart。如果没反应，可以点击 configure：Host Key Verification Strategy → Non verifying...，然后 restart，等 log 显示 successfully，在 mp 上 update status to pass。

在 Jenkins 上 Rerun case 并且想更换 node，需要把机器对应的 mp_id 一起修改，不然 camphor 上无法同步状态。

## debug 常用操作

- 更新机器状态：machinepool
- 恢复现场：Farm-Version。eg: QL→R3：找到 version，点进去，点 Machinepool → server，更新为 pass
- 如果不想被 farm 选中，需要 release
- perf debug：性能差别不大时，考虑换一张盘试试，在 mp 里面选择一个 pass 的、盘不一样的，jenkins 上 rerun 更新 node 的配置即可



## 机器掉电 / power cycle

- system info → 拿 Power Switch cmd，jenkins 需要权限：[http://192.168.39.4:8080/job/send-SystemPF/](http://192.168.39.4:8080/job/send-SystemPF/)
- 或者登录 private ip：admin/1234，控制 → 继电器控制，重启，点设置：确定
- PowerSwitch info：`curl http://admin:1234@10.35.47.148/script.cgi?run=power_cycle_outlet7`



## Farm 相关

- 设置开发分支：`--currentFWBranch`
- Farm--Version：registry，里面可以写 FW version
- Schedule-testSchedule：daily 拿最新的 release
- 起一版测试，有一些机器 passed，如何更改 DUT 去给 queueing 的 case、如何看机器是否满足条件？（待研究）



## 在测试机上找 log

- 打开 Jenkins 的 log，找到最下面，log dir 形如：
`/home/tcnsh/farm/10.35.47.102/log/UK040B16/SYS_PI_FS_MultiNSWithSystemPF.py`
- 还可以在 `/var/log` 或者 `/samanlog` 下 → `ls -ltr` 倒序排列



## case list 管理

- 如何确认 case list：Release/hotfix/Smoke/Daily/Feature？参考 [case list 文档（SharePoint）](https://netorg243736-my.sharepoint.com/:w:/g/personal/helena_li_scaleflux_com/IQDtNMEJHAGsT5SIDT192WiHAY94ABlNtWDW9Yn28yYVuaM?e=jEAQgj)
- 如何设计 case？feature 测试会不会设计 regression test？（待思考）
- 每次润之前挑选 caselist，是否需要花很长时间挑选？挑选出来的 case 是否过多导致 run 时间很长？（AI 工具可否帮忙）

