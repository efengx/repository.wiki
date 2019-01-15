# setup
```bash
% brew list
% brew cask install minikube
# 中国区安装 minikube
% curl -Lo minikube http://kubernetes.oss-cn-hangzhou.aliyuncs.com/minikube/releases/v0.25.2/minikube-darwin-amd64 && chmod +x minikube && sudo mv minikube /usr/local/bin/
```

# using
```bash
% minikube stop
% minikube delete
% minikube dashboard
# 查看日志
% minikube logs

% minikube start --vm-driver=virtualbox
```