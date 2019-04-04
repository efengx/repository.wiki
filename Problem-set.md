1, kubernetes time zone is inconsistent
```
% ~/.wakeup
> PATH=$PATH:/usr/local/bin

% minikube ssh -- docker run -it --rm --privileged --pid=host alpine nsenter -t 1 -m -u -n -i date -u $(date -u +%m%d%H%M%Y)
% sudo systemsetup -gettimezone
% minikube ssh -- sudo ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
```