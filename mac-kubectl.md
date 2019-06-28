# create
```bash
# 创建命名空间
% kubectl create namespace my-namespace
% kubectl create [-f] {path} -n my-namespace
```

# delete
```bash
% kubectl delete po [name] -n [namespace]
% kubectl delete namespace <kubectl get namespace>
% kubectl delete clusterroles <kubectl get clusterroles>
```

# find
```bash
% kubectl get ingress
% kubectl get po -n [namespace]
% kubectl get namespace
% kubectl get secrets -n [namespace]
# 查看集群
% kubectl cluster-info
```

# using
```bash
# 根据yaml配置文件创建pods
% kubectl create -f [./spring-cloud-config.yaml]

# 查看pods日志流
% kubectl logs -f [spring-cloud-demo-xxx] -n [test-spring-cloud]

# 查看可访问集群列表
% kubectl config get-contexts
# 设置当前 kubectl 集群为 minikube 
% kubectl config use-context minikube
# 进入容器
% kubectl exec -it [name] -n [namespace] -- /bin/bash
```

# apply
```bash
# 根据yml文件进行创建操作
kubectl apply -f [file] -n [namespace]
# 根据yml文件进行删除操作
kubectl delete -f [file.yml] -n [namespace]
```

# 常用
```bush
% kubectl get po --all-namespaces -o wide
% kubectl get po --all-namespaces
% kubectl get services kubernetes-dashboard -n kube-system
% kubectl get nodes
% kubectl config view --flatten
# 查询pod信息
% kubectl describe -n kube-system po kubernetes-dashboard-7b7c7bd496-x6rjk
```

# 进入pods
```bash
% kubectl exec -ti <your-pod-name> -n <your-namespace>  -- /bin/sh
```

# 代理访问 k8s api
```bash
% kubectl proxy --port=18080 &
```

# rbac 操作
```bash
% kubectl describe clusterrolebindings
% kubectl describe roles
```

# 查看sa
```bash
% kubectl get sa --all-namespaces
```

# minikube ingress
```bash
# minikube默认安装了ingress但是需要手动开启
% minikube addons enable ingress
% kubectl get pods -n kube-system

% kubectl get ing -n epihero-system
```

# 问题
- XFS: 5(28833) possible memory Allocation Deadlock in kmem_alloc (mode:0x8250 )
```bash
内存碎片化比较严重
# 解决问题的方法（清除缓存），不是解决方案
sync && echo 3 > /proc/sys/vm/drop_caches
# 对操作系统进行内存碎片化处理
echo 1 > /proc/sys/vm/drop_caches
# 用来确定系统开始回收内存的阀值，控制系统的空闲内存。值越高，内核越早开始回收内存，空闲内存越高。
/proc/sys/vm/min_free_kbytes
# 设置内存小于4G时执行内存回收（默认90M）
echo 4194304 > /proc/sys/vm/min_free_kbytes
# 查看内存碎片
cat /proc/buddyinfo
# linux 内存碎片化 - master
## 清理前 
[root@k8s-master ~]# cat /proc/buddyinfo
Node 0, zone      DMA      1      0      1      1      1      0      0      0      0      1      3 
Node 0, zone    DMA32   3619    442     96     31      9      7      4      2      2     17    144 
Node 0, zone   Normal  33005   2557    528     54     15      4      1      0      2   1449   2628 
Node 1, zone   Normal 114285  58953  18771   6512   1702    647    324    238    181   1761   3910
[root@k8s-master ~]# free -m
              total        used        free      shared  buff/cache   available
Mem:          64147        5448       35277        3221       23422       50912
Swap:             0           0           0
## 清理后
[root@k8s-master ~]# cat /proc/buddyinfo
Node 0, zone      DMA      1      0      1      1      1      0      0      0      0      1      3 
Node 0, zone    DMA32  47841  28632  11995   3797   1128    460    326    180    122     85    180 
Node 0, zone   Normal 404119 228447  87553  22262   6361   3509   2372   1251    628   1711   3005 
Node 1, zone   Normal 254070 149023  71061  22176   7643   4170   2580   1596    848   2110   4377
[root@k8s-master ~]# free -m
              total        used        free      shared  buff/cache   available
Mem:          64147        5457       54569        3221        4119       54598
Swap:             0           0           0

# linux 内存碎片化 - worker
## 清理前
[root@k8s-worker-node1 ~]# cat /proc/buddyinfo
Node 0, zone      DMA      0      1      1      1      0      1      1      0      1      1      3 
Node 0, zone    DMA32   2946   4434   1335    203     25      9      6    792   1115      0      0 
Node 0, zone   Normal  20951  55410  15854   3437   1009    360    246    449   2239   1196   2916 
Node 1, zone   Normal   4017   1066    211     74     63    633    361    215    519   1125   5620
[root@k8s-worker-node1 ~]# free -m
              total        used        free      shared  buff/cache   available
Mem:          64148        3061       44725        3245       16362       55735
Swap:             0           0           0
### 清理后
[root@k8s-worker-node1 ~]# cat /proc/buddyinfo
Node 0, zone      DMA      0      1      1      1      0      1      1      0      1      1      3 
Node 0, zone    DMA32  30035  21580   9466   2786   1129    649    411    854   1137      0      1 
Node 0, zone   Normal 333008 200667  81718  23104   6638   2885   2681   1760   3120   1269   3002 
Node 1, zone   Normal  31355  55403  23491  16782   9802   5062   1880    825    782   1204   5634
[root@k8s-worker-node1 ~]# sync && echo 3 > /proc/sys/vm/drop_caches
[root@k8s-worker-node1 ~]# free -m
              total        used        free      shared  buff/cache   available
Mem:          64148        3080       56833        3253        4234       56857
Swap:             0           0           0
```

# pv挂载权限问题
```bash
# 注意观察 node 机器位置
chmod -R 777 /data/mysql-1-pv
chmod -R 777 /data/redis-1-pv
# 配置 security 配置选项 [详细文档](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/)
```

# 将pod分配给指定节点
```bash
# 列出节点
% kubectl get nodes
# 给节点添加tag
% kubectl label nodes <docker-name> disktype=public
# 查看所有的节点标签情况
% kubectl get -n test-public  po --output=wide
% kubectl get po --all-namespaces -o wide
# view the tag under the po
% kubectl get pods -n <namespaces-name> --show-labels
# view the pod under the node
# kubectl get pods -o wide --all-namespaces | grep <YOUR-NODE>
```

