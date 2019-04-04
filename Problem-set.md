1, kubernetes time zone is inconsistent
```
% minikube ssh 'sudo ln -s /usr/share/zoneinfo/Asia/Shanghai /etc/localtime'
% date
```