# helm 安装
### 常规操作
```bash
# 查看
helm ls --tiller-namespace tiller-world
# 删除
helm delete gitlab-runner-1 --tiller-namespace tiller-world
helm delete mysql-1 --tiller-namespace tiller-world
```
### 权限
```bash
# 创建权限
kubectl create serviceaccount --namespace kube-system tiller
# 
kubectl create clusterrolebinding tiller-cluster-rule --clusterrole=cluster-admin --serviceaccount=kube-system:tiller
# 
kubectl patch deploy --namespace kube-system tiller-deploy -p '{"spec":{"template":{"spec":{"serviceAccount":"tiller"}}}}'
```


## 参考资料
[helm docs](https://helm.sh/docs/)
