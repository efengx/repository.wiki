# create
```bash
# 创建命名空间
% kubectl create namespace my-namespace
% kubectl create [-f] {path} --namespace=my-namespace
```

# using
```bash
# 查看所有的命名空间
% kubectl get namespace
# 查看所有命名空间中的pod运行情况
% kubectl get po --all-namespaces
# 查看当前 test-rabbitmq 命名空间中的所有pod
% kubectl get po --namespace=[test-rabbitmq]

# 根据yaml配置文件创建pods
% kubectl create -f [./spring-cloud-config.yaml]

# 查看pods日志流
% kubectl logs -f [spring-cloud-demo-xxx] --namespace=[test-spring-cloud]

# 查看可访问集群列表
% kubectl config get-contexts
# 设置当前集群为 minikube 
% kubectl config use-context minikube
```

# delete
```bash
% kubectl delete po [name] --namespace=[namespace]
% kubectl delete namespace [namespace]
```

# find
```bash
% kubectl get po
% kubectl get namespace
% kubectl get secrets --namespace=[namespace]
```