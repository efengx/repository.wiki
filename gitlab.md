# 在kubernetes添加现有集群
[gitlab配置文档](https://docs.gitlab.com/ee/user/project/clusters/index.html#security-implications)  
[kubernetes rbac文档](https://kubernetes.io/docs/reference/access-authn-authz/rbac/#user-facing-roles)  

# Prolem
### No.1
```
Platform kubernetes api url is blocked: Requests to the local network are not allowed
```
and
```
is blocked: Requests to the local network are not allowed
```
**Solution:**  
Admin area -> Settings -> Network -> Outbound requests 