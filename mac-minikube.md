# setup
```bash
% brew list
% brew cask install minikube
```

# using
```bash
% minikube start --vm-driver=virtualbox
% minikube stop
% minikube delete
% minikube dashboard
# 查看日志
% minikube logs

% minikube start —docke-env HTTP_PROXY=http://192.168.1.102:1087 --docker-env HTTPS_PROXY=http://192.168.1.102:1087 --kubernetes-version v1.12.1
# 启动集群后，还要再特别忽略集群节点的代理
% export no_proxy=192.168.99.100
% export no_proxy=$no_proxy,$(minikube ip)
% export NO_PROXY=$no_proxy,$(minikube ip)
```