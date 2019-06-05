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
% kubectl apply -f [file] -n [namespace]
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
# 对操作系统进行内存碎片化处理
echo 1 > /proc/sys/vm/drop_caches
# 用来确定系统开始回收内存的阀值，控制系统的空闲内存。值越高，内核越早开始回收内存，空闲内存越高。
/proc/sys/vm/min_free_kbytes
echo 4194304 > /proc/sys/vm/min_free_kbytes
# 查看内存碎片
cat /proc/buddyinfo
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