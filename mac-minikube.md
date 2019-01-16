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

# minikube 配置阿里云镜像
[minikube ssh 中配置阿里云镜像加速](https://cr.console.aliyun.com/cn-zhangjiakou/repositories)
```bash
% minikube ssh
% minikube stop
% minikube start
```