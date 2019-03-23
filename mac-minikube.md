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
# 查看日志
% minikube logs
# 查看状态
% minikube status
```

# 修改默认配置
```bash
% minikube config set vm-driver hyperkit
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

# 在linux中安装minikube
```bash
% minikube start --registry-mirror=https://registry.docker-cn.com --vm-driver=none
# 使用代理，开启RBAC
% minikube start --memory=4096 --cpus=4\
 --extra-config=apiserver.authorization-mode=RBAC\
 --docker-env NO_PROXY=127.0.0.1/24\
 --registry-mirror=https://registry.docker-cn.com\
 --extra-config=kubelet.PodsPerCore=5\
 --docker-env HTTP_PROXY=http://192.168.0.104:1087\
 --docker-env HTTPS_PROXY=http://192.168.0.104:1087
```

# 在阿里云ECS中安装minikube
- 在Ubuntu中成功安装。
- 在Centos中安装成功，但是外部机器无法访问等于没用。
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
% kubectl describe pod <dashboard-addon-name> -n kube-system
```

# 启动rbac
```bash
% minikube start --extra-config=apiserver.authorization-mode=RBAC
% kubectl create clusterrolebinding add-on-cluster-admin --clusterrole=cluster-admin --serviceaccount=kube-system:default
```

# [delete minikube](https://gist.github.com/robinkraft/a0987b50de8b45e4bdc907d841db8f23)