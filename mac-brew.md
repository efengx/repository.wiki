# 进入brew主目录
```bash
% cd `brew --repo`
```

# 更换镜像
```bash
% git remote set-url origin https://git.coding.net/homebrew/homebrew.git
```

# 测试效果
```bash
% brew update
```

# 查用命令
```bash
# 查看已安装app
% brew list
% brew install [app]
```

# 安装mtr网络检测命令
```bash
% brew install mtr
# 修改权限
% sudo chown root /usr/local/Cellar/mtr/0.92/sbin/mtr
% sudo chmod u+s /usr/local/Cellar/mtr/0.92/sbin/mtr
# 修改 path 路径
% echo 'export PATH=$PATH:/usr/local/sbin' >> ~/.zshrc
% source ~/.zshrc
# 添加权限
% sudo chown root mtr
% sudo chmod u+s mtr
# 使用
% sudo mtr -rw baidu.com
```