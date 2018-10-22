### 常用命令
```bush
# 安装
brew install 软件包名
# 卸载
brew uninstall 软件包名
# 查询软件
brew search /gi*/
#简洁命令帮助
brew --help
#完整命令帮助 
man brew 
#安装软件包(这里是示例安装的Git版本控制)
brew install git 
#卸载软件包
brew uninstall git 
#搜索软件包
brew search git 
#显示已经安装的所有软件包
brew list 
#同步远程最新更新情况，对本机已经安装并有更新的软件用*标明
brew update 
#查看已安装的哪些软件包需要更新
brew outdated 
#更新单个软件包
brew upgrade git 
#查看软件包信息
brew info git
#访问软件包官方站
brew home git 
#清理所有已安装软件包的历史老版本
brew cleanup 
#清理单个已安装软件包的历史版本
brew cleanup git 
```
