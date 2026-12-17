# Git 常用操作

## 跳过 SSL 校验（公司自签证书环境）

```bash
# 临时跳过
git -c http.sslVerify=false ls-remote origin refs/heads/feature/ql_mp
git -c http.sslVerify=false fetch origin --prune

# 拉取并重置本地分支
git checkout -B feature/ql_mp remotes/origin/feature/ql_mp
git pull origin feature/ql_mp
```

## 凭据保存

```bash
git config --global credential.helper store
```

## 日常分支操作

```bash
# 基于远程分支新建本地分支
git clone -b feature/ql_mp_tool ssh://git@10.35.20.166:23/jiujun/samanea.git ./samanea_fix
git checkout -b feature/ql_mp origin/feature/ql_mp

git fetch origin
git pull origin feature/ql_mp
git push origin feature/ql_mp_tool

# 1. 切到别的分支，不能在 feature/ql_mp_tool 内部删自己
git checkout main
# 或者随便一个存在分支，比如 git checkout develop

# 2. 删除本地分支 feature/ql_mp_tool
git branch -D feature/ql_mp_tool

# 3. 删除本地缓存的远程跟踪分支 origin/feature/ql_mp_tool（关键，清旧缓存）
git branch -r -d origin/feature/ql_mp_tool

# 4. 拉取远端分支，重建本地分支，关联上游
git fetch origin feature/ql_mp_tool:feature/ql_mp_tool

# 5. 切回去
git checkout feature/ql_mp_tool

# 6. 切换到新分支
git switch feature/ql_ocp26_pv
```



## git rebase

```bash
git rebase -i HEAD~2
git push --force-with-lease origin personal/ying
```



## 改代码的流程

fork -> personal ying/branch -> merge to（主仓库）

## 文件同步与格式转换

```bash
# 拷贝 CustomerTool 到测试机
scp CustomerTool/* root@192.168.180.14:/home/ying/samanea/Samanea_Scripts/CustomerTool/

# windows 文件转 linux 格式（去 \r）
dos2unix *.py

file Samanea_Scripts/SysFileSystem/SYS_FS_NFSWriteReadWithRandPara.py
```

```bash
git commit --amend --no-edit
```

# 先获取远程最新分支信息
git fetch origin

# 基于远程分支创建并切换到本地分支
git checkout -b feature/aspen origin/feature/aspen



cd /home/tcnsh/farm/samanea
git remote set-branches origin '*'
git fetch origin