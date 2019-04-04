1, kubernetes time zone is inconsistent
```
% minikube ssh 'sudo cp /usr/share/zoneinfo/Asia/Shanghai /etc/localtime'
% minikube ssh 'w'
% date
```