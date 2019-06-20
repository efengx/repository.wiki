# 进入brew主目录
```bash
% cd `brew --repo`
```

# 清理brew
```bash
% brew cleanup -s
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

# 安装 mtr 诊断路由
```bash
% brew install mtr
# 修改权限
% sudo chown root /usr/local/Cellar/mtr/0.92/sbin/mtr
% sudo chmod u+s /usr/local/Cellar/mtr/0.92/sbin/mtr
# 修改 path 路径
% echo 'export PATH=$PATH:/usr/local/sbin' >> ~/.zshrc
% source ~/.zshrc
# 使用
% sudo mtr -rw baidu.com
```


# 安装 maven
```bash
% brew search maven
% brew info maven
% brew install maven
% mvn -version
% mvn -v
# 使用阿里云中国源
% vim ~/.m2/settings.xml
# 在文件中修改以下内容
<mirrors>
    <mirror>  
      <id>alimaven</id>  
      <name>aliyun maven</name>  
      <url>http://maven.aliyun.com/nexus/content/groups/public/</url>  
      <mirrorOf>central</mirrorOf>          
    </mirror>
   </mirrors>
</mirrors>
```


# jenv jdk管理工具
```bash
% jenv versions
```

# nvm node管理工具
```bash
% nvm ls
# 列出所有包括远程服务器版本
% nvm ls-remote
# 显示当前版本 
% nvm current
# 切换到指定版本
% nvm use <version>
# 安装最新版本
nvm install stable
# 设置默认的 npm 版本
nvm alias default <version>
```

# 安装基本工具
```bash
brew install wget
```

# 重新安装python3
```bash
% brew remove python3
% brew cleanup && brew prune
% brew install python3
```