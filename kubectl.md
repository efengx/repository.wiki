```bash
# 查看所有的命名空间
kubectl get namespace
# 查看所有命名空间中的pod运行情况
kubectl get po --all-namespaces
# 查看当前 test-rabbitmq 命名空间中的所有pod
kubectl get po --namespace=[test-rabbitmq]

# 根据yaml配置文件创建pods
kubectl create -f [./spring-cloud-config.yaml]

```