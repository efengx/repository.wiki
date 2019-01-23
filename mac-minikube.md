# setup
```bash
% brew list
% brew cask install minikube
# 中国区安装 minikube 采用阿里云的镜像库快速安装
% curl -Lo minikube http://kubernetes.oss-cn-hangzhou.aliyuncs.com/minikube/releases/v0.25.2/minikube-darwin-amd64 && chmod +x minikube && sudo mv minikube /usr/local/bin/
```

# using
```bash
% minikube start
% minikube stop
% minikube dashboard
% minikube dashboard --url
# 查看日志
% minikube logs
# 查看状态
% minikube status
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
[参考资料](https://blog.csdn.net/wangshuminjava/article/details/81222384)