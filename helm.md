# helm 安装
### 基本用法
```bash
# 安装
helm install gitlab-runner-1 .
# 查看
helm ls --tiller-namespace tiller-world
# 查看全部
helm list -a
# 删除
helm delete gitlab-runner-1 --tiller-namespace tiller-world
helm delete mysql-1 --tiller-namespace tiller-world
# 完全删除
helm del --purge test-gitlab-runner
```
### 权限
```bash
# 创建服务账号
kubectl create serviceaccount --namespace kube-system tiller
# 创建服务角色
kubectl create clusterrolebinding tiller-cluster-rule --clusterrole=cluster-admin --serviceaccount=kube-system:tiller
# 将账号与角色进行绑定
kubectl patch deploy --namespace kube-system tiller-deploy -p '{"spec":{"template":{"spec":{"serviceAccount":"tiller"}}}}'
```

### 安装集群
```bash
# 查看本地 repo
helm search
# 更新本地 repo
helm repo update
# 安装 redis 集群
helm install stable/redis-ha -f stable/redis-ha/redis-ha-values-custom.yaml --name redis-ha --namespace=redis
# 添加 gitlab repo
helm repo add gitlab https://charts.gitlab.io
# 安装 gitlab-runner
helm install gitlab/gitlab-runner -f ./test-values.yaml --name test-gitlab-runner --namespace=test-gitlab-ci
# 更新
helm upgrade gitlab/gitlab-runner -f ./test-values.yaml --name test-gitlab-runner --namespace=test-gitlab-ci
```


## 参考资料
[helm docs](https://helm.sh/docs/)
