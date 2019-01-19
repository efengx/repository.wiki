# create
```bash
# 创建命名空间
% kubectl create namespace my-namespace
% kubectl create [-f] {path} --namespace=my-namespace
```

# delete
```bash
% kubectl delete po [name] --namespace=[namespace]
% kubectl delete namespace [namespace]
```

# find
```bash
% kubectl get po --namespace=[namespace]
% kubectl get namespace
% kubectl get secrets --namespace=[namespace]
# 查看集群
% kubectl cluster-info
```

# using
```bash
# 根据yaml配置文件创建pods
% kubectl create -f [./spring-cloud-config.yaml]

# 查看pods日志流
% kubectl logs -f [spring-cloud-demo-xxx] --namespace=[test-spring-cloud]

# 查看可访问集群列表
% kubectl config get-contexts
# 设置当前 kubectl 集群为 minikube 
% kubectl config use-context minikube
# 进入容器
% kubectl exec -it [name] --namespace=[namespace] -- /bin/bash
```

# apply
```bash
% kubectl apply -f [file] --namespace=[namespace]
```

# 常用
```bush
% kubectl get po --all-namespaces
% kubectl get services kubernetes-dashboard -n kube-system
% kubectl get nodes
% kubectl config view --flatten
# 查询pod信息
% kubectl describe --namespace=kube-system pod kubernetes-dashboard-7b7c7bd496-x6rjk
```