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