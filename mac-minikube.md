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

% minikube start --vm-driver=virtualbox —docke-env HTTP_PROXY=http://192.168.1.102:1087 —docker-env https://192.168.1.102:1087
```