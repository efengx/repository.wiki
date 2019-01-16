# setup
```bash
% brew list
% brew cask install minikube
# 中国区安装 minikube 采用阿里云的镜像库快速安装
% curl -Lo minikube http://kubernetes.oss-cn-hangzhou.aliyuncs.com/minikube/releases/v0.25.2/minikube-darwin-amd64 && chmod +x minikube && sudo mv minikube /usr/local/bin/
```

# using
```bash
# 配置中国区镜像
% minikube start --registry-mirror=https://registry.docker-cn.com
# minikube 配置代理
% minikube start --docker-env HTTP_PROXY=http://192.168.1.102:1087 --docker-env HTTPS_PROXY=http://192.168.1.102:1087 --docker-env NO_PROXY=192.168.99.0/24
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
```bash
% minikube ssh
% minikube stop
% minikube start
```