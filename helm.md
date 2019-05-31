# helm 安装
```bash
# 安装

# 查看
helm ls --tiller-namespace tiller-world
# 删除
helm delete gitlab-runner-1 --tiller-namespace tiller-world
helm delete mysql-1 --tiller-namespace tiller-world
```

## 参考资料
[helm docs](https://helm.sh/docs/)
