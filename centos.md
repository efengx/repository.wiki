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

# 安装kubernetes遇到的问题
- centos 使用GUI(GNOME, KDT)时，不能关闭swap，关闭swap会导致GUI内存错误出现黑屏无法启动。

# 安装 helm
```bash
wget https://kubernetes-helm.storage.googleapis.com/helm-canary-linux-amd64.tar.gz
tar -zxvf helm-canary-linux-amd64.tar.gz
cd linux-amd64/
cp helm /usr/local/bin
```

# 创建软链接
```bash
# 挂载 nfs
ln -s /home/app/data /data

# 挂载 gitlab 文件
ln -s /home/app/srv /srv
# 配置 gitlab 文件权限
```

# 磁盘分区
```bash
磁盘分区模式：GPT
文件系统：传统的fdisk分区不支持2T以上的磁盘分区，而parted分区可以支持，而ext4格式不支持16T以上的磁盘空间分区，必须使用xfs分区；
# 安装 xfs 软件包
yum install xfs*
# 加载 xfs
modprobe xfs
# 查看是否安装成功
[root@k8s-worker-node1 ~]# lsmod | grep xfs
xfs                   997127  3 
libcrc32c              12644  3 xfs,nf_nat,nf_conntrack
# 查看当前分区挂载状态
df -lTh
# 查看硬盘分区状态
fdisk -l
# 用 XFS 来进行格式化

# 添加开机启动自动挂载
vim /etc/fstab
# 查看磁盘使用情况 (fdisk) 分区
parted -l
# 查看磁盘情况
parted -l /dev/sda
```

# 查看linux 系统硬件信息
```bash
# 查找usb设备
lsusb
# 查找pcmcia设备
lspcmcia
# 查找pci设备，列出所有的pcm设备
lspci
# 查看 cpu 信息
cat /proc/cpuinfo
# 查看板卡信息
cat /proc/pci
# 查看pci信息 (相比cat /proc/pci 更直观)
lspci
# 查看内存信息
cat /proc/meminfo
# 查看 USB 设备
cat /proc/bus/usb/devices
# 查看键盘和鼠标
cat /proc/bus/input/devices
# 查看系统正在使用的设备
blkid
```

# 安装挂载 ntfs 磁盘
```bash
# 安装 ntfs-3g 
yum install fuse ntfs-3g -y
# 挂载磁盘
mount -t ntfs-3g /dev/sda1 sda1

# 安装 smartmontools
yum install smartmontools
# 查看磁盘信息
smartctl -i /dev/sda
```

# centos 配置代理
```bash
# 所有用户代理
vi ~/.bash_profile
# 当前用户的代理
vi /etc/profile
# 添加以下内容
alias proxy='export all_proxy=socks5://127.0.0.1:1086;export http_proxy=http://127.0.0.1:1087;export https_proxy=http://127.0.0.1:1087'
alias unproxy='unset all_proxy;unset http_proxy;unset https_proxy'
# 刷新配置文件
source /etc/profile
source ~/.bash_profile
# 开启打理
proxy
# 关闭代理
unproxy
```