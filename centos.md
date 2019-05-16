# 配置阿里云yum
```bash
cd /etc/yum.repos.d/
mkdir repo_bak
mv *.repo repo_bak/
ls
# 
wget -O /etc/yum.repos.d/CentOS-Base.repo http://mirrors.aliyun.com/repo/Centos-7.repo
yum clean all
yum makecache
yum update
```

# 安装kubernetes是的问题
- centos 使用GUI(GNOME, KDT)时，不能关闭swap，关闭swap会导致GUI内存错误出现黑屏无法启动。
```bash
# 设置swap大小为1G

```