# 概要
因为GFW因素，最开始采用阿里云修改之后的镜像进行安装。最后发现该版本功能比较欠缺，版本也无法更新。安装minikube的插件最终还是需要去找原始的镜像。  
最终还是选择翻墙去下载官方镜像进行安装。
 
# 安装 hyperkit 轻量级驱动程序
```bash
% brew install docker-machine-driver-hyperkit
# docker-machine-driver-hyperkit need root owner and uid
% sudo chown root:wheel /usr/local/opt/docker-machine-driver-hyperkit/bin/docker-machine-driver-hyperkit
% sudo chmod u+s /usr/local/opt/docker-machine-driver-hyperkit/bin/docker-machine-driver-hyperkit
```
[更多信息](https://github.com/kubernetes/minikube/blob/master/docs/drivers.md#hyperkit-driver)

# setup
```bash
% brew list
% brew cask install minikube
% brew install kubectl
# 中国区安装 minikube 采用阿里云的镜像库快速安装
% curl -Lo minikube http://kubernetes.oss-cn-hangzhou.aliyuncs.com/minikube/releases/v0.25.2/minikube-darwin-amd64 && chmod +x minikube && sudo mv minikube /usr/local/bin/
```

# using
```bash
% minikube version
% minikube start
% minikube stop
% minikube dashboard
% minikube dashboard --url
# 显示列表
% minikube addons list
# 开启ingress
% minikube addons enable ingress
# 开启 metrics-server
% minikube addons enable metrics-server 
# 查看日志
% minikube logs
# 查看状态
% minikube status
```

# 修改默认配置
```bash
% minikube config set vm-driver hyperkit
```

# 在容器内执行
```bash
% minikube ssh 'docker ps'
```

# delete
```bash
% minikube delete
% rm -rf ~/.minikube
```

# minikube docker 配置阿里云镜像加速
[minikube ssh 中配置阿里云镜像加速](https://cr.console.aliyun.com/cn-zhangjiakou/repositories)
```bash
% minikube ssh
```
# 在win中安装minikube
```
# 如果开启了Hyper-V，不支持VirtualBox方式。Docker强制依赖Hyper-V，所以最好采用Hyper-V进行安装。
minikube start --logtostderr --v=10\
 --memory=8192 --cpus=4 --cache-images\
 --vm-driver hyperv\
 --extra-config=apiserver.authorization-mode=RBAC\
 --registry-mirror=https://registry.docker-cn.com\
 --docker-env NO_PROXY=localhost,127.0.0.1,192.168.99.0/24,192.168.64.0/24\
 --docker-env HTTP_PROXY=http://192.168.1.3:1087\
 --docker-env HTTPS_PROXY=http://192.168.1.3:1087
```

# 在linux中安装minikube
```bash
% minikube start --registry-mirror=https://registry.docker-cn.com --vm-driver=none
 --extra-config=kubelet.PodsPerCore=5\
 --vm-driver hyperkit\
 --disk-size 40G
# 使用代理，开启RBAC
% minikube start --logtostderr --v=10\
 --memory=8192 --cpus=4 --cache-images\
 --vm-driver hyperkit\
 --extra-config=apiserver.authorization-mode=RBAC\
 --registry-mirror=https://registry.docker-cn.com\
 --docker-env NO_PROXY=localhost,127.0.0.1,192.168.99.0/24,192.168.64.0/24\
 --docker-env HTTP_PROXY=http://192.168.1.3:1087\
 --docker-env HTTPS_PROXY=http://192.168.1.3:1087
```

# minikube 手动添加代理配置
```
# 创建代理
sudo mkdir -p /etc/systemd/system/docker.service.d
sudo vi /etc/systemd/system/docker.service.d/http-proxy.conf

[Service]
Environment="HTTP_PROXY=http://192.168.206.71:1087" "HTTPS_PROXY=http://192.168.206.71:1087" "NO_PROXY=localhost,127.0.0.1,192.168.99.0/24,192.168.64.0/24"

sudo systemctl daemon-reload
sudo systemctl restart docker
```

# 在阿里云ECS中安装minikube
- 在Ubuntu中成功安装。

## 参考资料
[安装docker-ce](https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-docker-ce-1)  
[在阿里云中拉去minikube镜像](https://yq.aliyun.com/articles/221687)  
[ubuntu 安装 minikube](http://blog.51cto.com/wangpengtai/2131892)  

# 修改minikube 可用端口
```bash
% minikube start --extra-config=apiserver.ServiceNodePortRange=1-32768
% minikube logs | grep ServiceNodePortRange
```

# minikube 集成 Heapster
```bash
# 下载安装文件
% git clone https://github.com/kubernetes/heapster.git
% ls -l heapster/deploy/kube-config/influxdb/
# 修改以上目录中grafana.yaml, heapster.yaml, influxdb.yaml文件的依赖镜像如下：
> gcr.io/google_containers/heapster-amd64:v1.4.0
> gcr.io/google_containers/heapster-influxdb-amd64:v1.3.3
> gcr.io/google_containers/heapster-grafana-amd64:v4.4.3
替换为:
> wanghkkk/heapster-amd64-v1.4.0:v1.4.0
> wanghkkk/heapster-influxdb-amd64-v1.3.3:v1.3.3
> wanghkkk/heapster-grafana-amd64-v4.4.3:v4.4.3

# 执行脚本
% kubectl create -f heapster/deploy/kube-config/influxdb/
% kubectl get pods -n kube-system
(需要等待一段时间收集数据后，才会在 Dashboard 中显示) 
```

# 查看 kube pods 内容
```bash
% kubectl get pods -n kube-system
% kubectl describe pod -n kube-system <dashboard-addon-name>
```

# 启动rbac
```bash
% minikube start --extra-config=apiserver.authorization-mode=RBAC
% kubectl create clusterrolebinding add-on-cluster-admin --clusterrole=cluster-admin --serviceaccount=kube-system:default
# 修复 dashboard 无法创建问题
% kubectl create role access-secrets --verb=get,list,watch,update,create --resource=secrets
% kubectl create rolebinding --role=access-secrets default-to-secrets --serviceaccount=kube-system:default
```

# 查看信息
```bash
% kubectl cluster-info
```

# 更新时区
```base
% minikube ssh -- sudo ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
```

# [delete minikube](https://gist.github.com/robinkraft/a0987b50de8b45e4bdc907d841db8f23)

# 无法启动minikube
```
# 问题出现
minikube start Error dialing TCP: dial tcp 192.168.64.9:22: connect: operation timed out
# 解决方法
% rm -rf ~/.minikube/machines/minikube/hyperkit.pid
```

# minikube 服务列表
```
% minikube service list
```

# 使用k8s api访问集群
```
% kubectl config view
```

# minikube hyperkit dhcp ip地址自动增加
```
cat /var/db/dhcpd_leases
sudo serveradmin stop dhcp
sudo rm -f /var/db/dhcpd_leases
sudo serveradmin start dhcp
```

# minikube 更新proxy配置
```bash
vi ~/.minikube/profiles/minikube/config.json
```

# 参考资料
- [hyperkit](https://blog.arkey.fr/2018/06/18/minikube-with-hyperkit/)