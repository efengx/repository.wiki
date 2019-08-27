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
# 安装1
docker run -d -p 8000:8000 -p 9000:9000 --name portainer-test --restart always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer:1.21.0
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
journalctl -ul docker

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


# 查看操作系统版本
locale

# ubuntu 查看历史操作指令
history
history <number>
history 7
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

# 查看 状态



# 



```


# 参考资料
[kubeadm 重启服务节点](https://k8smeetup.github.io/docs/reference/setup-tools/kubeadm/kubeadm-reset/)
[docker volume](https://docs.docker.com/storage/volumes/)
