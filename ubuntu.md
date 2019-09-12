# ubuntu iptables gui 工具
```bash
sudo snap install helm --classic

sudo apt-get install firestartera
# 安装 ss
sudo apt update
sudo apt install openssh-server
# 查看 ssh 状态
sudo systemctl status ssh

# 系统资源查看命令
sudo snap install htop
sudo apt install htop
# 使用
htop

# 下载软件
sudo apt --purge remove <package name>

# 安装 git
sudo apt install git
# 下载 charts

# snap 用法
snap find
snap list
# 开放 docker 权限
sudo chmod 666 /var/run/docker.sock
```

# kubernetes 故障排查
```bash
# 重启 docker 服务，创建 /var/run/docker.sock
systemctl stop docker
systemctl start docker

# 查看 状态信息
kubectl version
systemctl status docker
systemctl status kubelet

# 查看 6443 端口是否可用
netstat -pnlt | grep 6443
# 查看 iptables 匹配规则
# firewall-cmd --list-all

# 查看 kubelet 日志
journalctl -xeu kubelet --no-pager

# 安装 portainer
docker volume create portainer_data
docker volume ls
docker volume inspect portainer_data
docker volume rm portainer_data
# 安装 portainer (username: feng password: fengxiang )
docker run -d -p 8000:8000 -p 9000:9000 --name portainer-test --restart always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer:1.21.0

# 安装 gitlab


# 重启 kubeadm
kubeadm init --kubernetes-version=v1.14.1 --pod-network-cidr=10.244.0.0/16

# 更新
kubeadm init \
--image-repository registry.aliyuncs.com/google_containers \
--kubernetes-version v1.15.0 \
--pod-network-cidr=10.244.0.0/16

kubeadm init --pod-network-cidr=10.244.0.0/16 --cgroup-driver=systemd

# 
cp -rf /etc/systemd/system/kubelet.service.d/10-kubeadm.conf.dpkg-new /etc/systemd/system/kubelet.service.d/10-kubeadm.conf
vim /etc/systemd/system/kubelet.service.d/10-kubeadm.conf
> Environment="KUBELET_CGROUP_ARGS=--cgroup-driver=systemd"

# 刷新 systemctl 配置文件
systemctl daemon-reload
# 重启 kubelet
systemctl restart kubelet
# 查看 kubelet 状态
systemctl status kubelet

# etcd 删除
etcdctl del "" --prefix
kubeadm reset

# 清楚缓存
echo 3 > /proc/sys/vm/drop_caches
journalctl -fu docker
journalctl -l -u docker

# 添加docker环境变量
export DOCKER_HOST="tcp://0.0.0.0:2375"

# 查看问题
tcpdump -i any port 2379
```

# 内容
```bash
cat > /etc/docker/daemon.json <<EOF
{
  "insecure-registries": ["http://113.125.59.190:5000"],
  "exec-opts": ["native.cgroupdriver=systemd"],
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m"
  },
  "api-enable-cors": true,
  "api-cors-header": "*",
  "hosts": ["unix:///var/run/docker.sock", "tcp://0.0.0.0:2376"]
  "storage-driver": "overlay2"
}
EOF

cat > /var/snap/docker/current/config/daemon.json << EOF
{
  "exec-opts": ["native.cgroupdriver=systemd"],
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m"
  },
  "api-enable-cors": true,
  "api-cors-header": "*",
  "hosts": ["unix:///var/run/docker.sock", "tcp://0.0.0.0:2376"]
  "storage-driver": "overlay2"
}
EOF

# 更新内容
mkdir -p /etc/systemd/system/docker.service.d

# Restart docker.
systemctl daemon-reload
systemctl restart docker

# 禁用 swap
sudo swapoff -a
# 开启 swap
sudo swapon -a

# 设置主机名
172.29.0.7 master-node
192.168.0.104 slave-node

# 设置主机名
hostnamectl set-hostname slave-node

kubeadm init --pod-network-cidr=10.244.0.0/16 --apiserver-advertise-address=172.29.0.7
kubeadm init --ignore-prefligh-errors=all

ufw disable

netstat -lutpn | grep 6443

# 下载
sudo snap install kubelet --channel=1.14/stable --classic
sudo snap info kubelet
sudo snap remove kubeadm
sudo snap list

sudo snap services
sudo snap services docker

# 无效
# sudo vim/etc/systemd/system/snap.docker.dockerd.service
# > [Install] 
# > Alias = docker.service

sudo snap install etcd

# 污点
kubectl get no -o yaml | grep taint -A 5
kubectl taint nodes --all node-role.kubernetes.io/master-

kubectl run hello --image=k8s.gcr.io/echoserver:1.4 --port=8080
systemctl restart docker

# node notready 重启 docker , kube-proxy , kubelet
systemctl restart docker
systemctl restart kube-proxy
systemctl restart kubelet
```

# 在线安装 kuberntes
```bash
# 卸载
sudo apt-get remove docker docker-engine docker.io containerd runc

# 
sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common

# GPG key:
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

# 添加lib
sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"

# 安装
sudo apt-get install docker-ce docker-ce-cli containerd.io

# 安装 kubernetes

```


# 离线安装docker
```bash
# 删除 docker
sudo apt-get purge docker-ce
sudo rm -rf /var/lib/docker
sudo rm -rf /usr/lib/docker

# docker 用法
sudo docker container stop <container name>
sudo docker container rm <container name>
sudo docker volume rm <volume name>
sudo docker run -d -p 9000:9000 --name portainer --mount source=portainer_data,target=/data portainer/portainer:1.21.0
# 查看 volume 信息
sudo docker inspect portainer_data


# kubelet
sudo rm -rf /var/lib/kubelet

wget https://download.docker.com/linux/ubuntu/dists/xenial/pool/stable/amd64/docker-ce_18.06.3~ce~3-0~ubuntu_amd64.deb

# 文件目录
root@master-node:~/docs# pwd
/root/docs
root@master-node:~/docs# ls
docker-ce_18.06.3~ce~3-0~ubuntu_amd64.deb

# 安装
sudo dpkg -i docker-ce_18.06.3~ce~3-0~ubuntu_amd64.deb

# 安装
sudo apt-get install docker-ce docker-ce-cli containerd.io

# 验证是否安装成功
docker info


# 查看以安装软件包
dpkg -l


# 删除
dpkg -P


# 添加 ubuntu 源 aliyun
sudo apt-get update && sudo apt-get install -y apt-transport-https
curl https://mirrors.aliyun.com/kubernetes/apt/doc/apt-key.gpg | apt-key add - 
cat <<EOF >/etc/apt/sources.list.d/kubernetes.list
deb https://mirrors.aliyun.com/kubernetes/apt/ kubernetes-xenial main
EOF


# 添加 ubuntu 源 ustc
cat <<EOF > /etc/apt/sources.list.d/kubernetes.list
deb http://mirrors.ustc.edu.cn/kubernetes/apt kubernetes-xenial main
EOF


# 卸载 指定版本的包
apt-get purge kubelet kubeadm kubectl


# 查看指定版本
sudo apt-cache madison kubelet
apt-get install -f kubelet=1.15.0-00 kubeadm=1.15.0-00 kubectl=1.15.0-00

apt-get update
apt-get install -y kubelet kubeadm kubectl
apt-mark hold kubelet kubeadm kubectl

# 查看已安装的软件包
dpkg -l
# 查看与软件包相关联的包
dpkg -l | grep -i 'docker'

# ubuntu 文件目录
ls /var/cache/apt/archives/


# 
echo "export LC_ALL=C" >> /root/.bashrc
# 
echo "export LC_ALL=en_US.UTF-8" >> /root/.bashrc
source /root/.bashrc


# 
sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak


# 查看所需要版本
kubeadm config images list
kubeadm config images list --kunernetes-version v1.15.0


# 下载
docker pull registry.aliyuncs.com/google_containers/kube-apiserver:v1.15.0


# 标签
docker tag registry.aliyuncs.com/google_containers/kube-apiserver:v1.15.0 k8s.gcr.io/kube-apiserver:v1.15.0
docker tag registry.aliyuncs.com/google_containers/kube-controller-manager:v1.15.0 k8s.gcr.io/kube-controller-manager:v1.15.0
docker tag registry.aliyuncs.com/google_containers/kube-scheduler:v1.15.0 k8s.gcr.io/kube-scheduler:v1.15.0
docker tag registry.aliyuncs.com/google_containers/kube-proxy:v1.15.0 k8s.gcr.io/kube-proxy:v1.15.0
docker tag registry.aliyuncs.com/google_containers/pause:3.1 k8s.gcr.io/pause:3.1
docker tag registry.aliyuncs.com/google_containers/etcd:3.3.10 k8s.gcr.io/etcd:3.3.10
docker tag registry.aliyuncs.com/google_containers/coredns:1.3.1 k8s.gcr.io/coredns:1.3.1

docker tag registry.aliyuncs.com/google_containers/tiller:v2.14.3 gcr.io/kubernetes-helm/tiller:v2.14.3

# 查看操作系统版本
locale

# ubuntu 查看历史操作指令
history
history <number>
history 7

# 创建 docker 用户组
sudo groupadd docker
# 把当前用户添加到 docker 用户组
sudo usermod -aG docker $USER
# 重启docker

# kubernetes 生成转发密钥。（如遇到：Permission denied 问题。使用 root 用户进行运行）
# 生成client-certificate-data
grep 'client-certificate-data' ~/.kube/config | head -n 1 | awk '{print $2}' | base64 -d >> kubecfg.crt

# 生成client-key-data
grep 'client-key-data' ~/.kube/config | head -n 1 | awk '{print $2}' | base64 -d >> kubecfg.key

# ssl
# 创建密钥目录
sudo mkdir /etc/nginx/ca
cd /etc/nginx/ca
# 生成私钥（天翼云 kubernetes dashboard）
openssl genrsa -out server.key -des3 -passout pass:123456 2048
# or (公司PC计算机)
sudo openssl genrsa -out server.key -des3 -passout pass:fengxiang 2048

# 生成 csr 请求
openssl req -new -key server.key -out server.csr
> Country Name:(国家) CN
> State or Province Name:(省份) GD
> Locality Name:(城市) GZ
> Organization Name:(公司) CNI
> Organiztional Unit Name:(部门) TED
> Common Name:(网站域名/IP) 192.1.40.135
> Email Address:(选填)
> A challenge password:(选填)
> An optional company name:(选填)

# 生成 CA 证书
openssl req -new -x509 -key server.key -out ca.crt -days 3650
> password for feng: fengxiang
# ---
> Country Name:(国家) CN
> State or Province Name:(省份) GD
> Locality Name:(城市) GZ
> Organization Name:(公司) CNI
> Organiztional Unit Name:(部门) TED
> Common Name:(网站域名/IP) 192.1.40.135
> Email Address:(邮箱)

# 备份密钥文件
cp server.key server.key.org
# 去除文件口令
openssl rsa -in server.key.org -out server.key

# 安装 nginx
apt-get update
apt-get install nginx
# nginx 配置 ssl 代理转发
vim /etc/nginx/conf.d/default.conf
server {
        listen                          8002;
        ssl                             on;

        # ssl_certificate                 /root/kube/ca/113.125.59.190.crt;
        # ssl_certificate_key             /root/kube/ca/113.125.59.190.key;
        ssl_certificate                 ca/ca.crt;
        ssl_certificate_key             ca/server.key;

        ssl_protocols                   TLSv1.1 TLSv1.2;
        ssl_ciphers                     '!aNULL:kECDH+AESGCM:ECDH+AESGCM:RSA+AESGCM:kECDH+AES:ECDH+AES:RSA+AES:';
        ssl_prefer_server_ciphers       on;
        ssl_session_cache               shared:SSL:10m;

        location / {
                # proxy_ssl_trusted_certificate   /etc/kubernetes/pki/ca.crt;     # Kubernetes CA证书
                # proxy_ssl_certificate           /root/kube/ca/kubecfg.crt;      # 客户端证书
                # proxy_ssl_certificate_key       /root/kube/ca/kubecfg.key;

                proxy_ssl_trusted_certificate   /etc/kubernetes/pki/ca.crt;     # Kubernetes CA证书
                proxy_ssl_certificate           ca/kubecfg.crt;      # 客户端证书
                proxy_ssl_certificate_key       ca/kubecfg.key;
                proxy_ssl_session_reuse         on;
                proxy_pass                      https://10.96.238.110;
        }
}
```


# ubuntu 离线安装 kubernetes
```bash
# 安装依赖包
sudo apt install ebtables
sudo apt install ethtool
sudo apt install socat

# docker 镜像下载



# 启动 kubelet
systemctl start snap.kube-apiserver.daemon
systemctl status snap.kube-apiserver.daemon

# 安装 kubeadm 
kubeadm init --ignore-preflight-errors=all
mkdir /var/lib/kubelet/pods

# 


```

# 阿里云安装 kubernetes
```bash
# 确保关闭交换空间
sudo swapoff -a
# 永久关闭需要编辑 `/etc/fstab` 注释掉 `swap` 所在行

# 获取最新 Kubernetes 版本号
KUBERNETES_RELEASE_VERSION="$(curl -sSL https://dl.k8s.io/release/stable.txt)"

# 可以用下面的命令列出 kubeadm 需要的 images
kubeadm config images list --kubernetes-version=${KUBERNETES_RELEASE_VERSION}

# 集群初始化（init.yml文件中配置了使用阿里的镜像仓库）
sudo kubeadm init --config init.yml
# 或者执行(忽略Docker版本检查)
sudo kubeadm init --config init.yml --ignore-preflight-errors=SystemVerification

# Master Isolation (if single-machine Kubernetes cluster )
$ kubectl taint nodes --all node-role.kubernetes.io/master-

# 安装 flannel
wget https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml
kubectl apply  -f kube-flannel.yml
# or (可以提前先执行 docker pull quay.io/coreos/flannel:v0.11.0-amd64 )
kubectl apply -f wget https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml

# 安装 kubernetes dashboard
kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/master/aio/deploy/recommended.yaml

# 获取 kubectl 登陆ip (天翼云 user)
kubectl -n kube-system describe secret $(kubectl -n kube-system get secret | grep admin-user | awk '{print $1}')
# or (公司PC电脑)
kubectl -n kubernetes-dashboard describe secret $(kubectl -n kubernetes-dashboard get secret | grep kubernetes-dashboard-admin | awk '{print $1}')


# 安装 phpmyadmin
docker run --name phpmyadmin -d -e PMA_ARBITRARY=1 -p 8080:80 phpmyadmin/phpmyadmin
```

# kubelet gc 回收
```bash
# 查看 磁盘使用 情况
df -lh /var

```

# 问题处理
> E: Could not get lock /var/lib/dpkg/lock-frontend - open (11: Resource temporarily unavailable)
> E: Unable to acquire the dpkg frontend lock (/var/lib/dpkg/lock-frontend), is another process using it?
```bash
# 删除引用
cd /var/lib/dpkg/updates
rm -r ./*

# 重新更新
sudo apt-get update

# 修改时区
tzselect
ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
# 更改时区
sudo timedatectl set-timezone 'Asia/Shanghai'

# 查询硬件的时间
sudo hwclock
sudo hwclock -w

# 查看大文件(安装文件大小进行排序)
find / -type f -size +100M -print0 | xargs -0 du -h | sort -nr

# 清除大日志文件
echo " " > /var/log/kern.log
echo " " > /var/log/syslog

# 自动清除日志文件（每三分钟覆盖一次）
*/3 * * * * echo " " > /var/log/kern.log
*/3 * * * * echo " " > /var/log/syslog
```

# 参考资料
[kubeadm 重启服务节点](https://k8smeetup.github.io/docs/reference/setup-tools/kubeadm/kubeadm-reset/)
[docker volume](https://docs.docker.com/storage/volumes/)
[frp 内网穿透](https://blog.csdn.net/u013144287/article/details/78589643)
[nginx 转发 kubernetes dashboard 请求](https://blog.csdn.net/ygqygq2/article/details/81563377)
[nginx 配置ssl 证书](https://blog.csdn.net/Holmofy/article/details/79261123)
[ubuntu 时区修改](https://ivanzz1001.github.io/records/post/linuxops/2018/02/06/linux-timezone)
[ubuntu 时间设置](https://blog.gtwang.org/linux/howto-set-date-time-from-linux-command-prompt/)
[ubuntu 时间设置](https://www.cnblogs.com/keithtt/p/7339929.html)
[kubernetes for aliyun](https://github.com/maguowei/gotok8s)
[kubernetes 动态卷配置](https://kubernetes.io/docs/concepts/storage/dynamic-provisioning/)
[nacos k8s 安装配置](https://nacos.io/zh-cn/docs/use-nacos-with-kubernetes.html)
