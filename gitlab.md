# gitlab
## docker 安装 gitlab
```bash
# 下载镜像
docker pull gitlab/gitlab-ce:rc
# 启动
sudo docker run --detach \
  --hostname gitlab.example.com \
  --publish 443:443 --publish 8088:80 --publish 2222:22 \
  --name gitlab \
  --restart always \
  --volume /srv/gitlab/config:/etc/gitlab \
  --volume /srv/gitlab/logs:/var/log/gitlab \
  --volume /srv/gitlab/data:/var/opt/gitlab \
  gitlab/gitlab-ce:rc
```

## gitlab port修改
```bash
# 修改 /srv/gitlab/config/gitlab.rb
# http
external_url 'http://10.0.2.15:8088'
## 修改对应的 nginx
nginx['listen_port'] = 80

# https
gitlab_rails['gitlab_ssh_host'] = '10.0.2.15'
gitlab_rails['gitlab_shell_ssh_port'] = 2222
## 修改对应的 nginx
nginx['listen_https'] = 443
```

## docker registry 配置
```bash
# 更新配置信息

```

## docker 修改 ssh 端口
```bash
vi /etc/ssh/sshd_config
# 修改
port: 26
# 重启 ssh 服务
systemctl restart sshd
```

## gitlab-runner
```bash
# 创建命名空间
kubectl create namespace gitlab-ci
# 初始化
helm repo add gitlab https://charts.gitlab.io
helm init 
# 安装
helm install --namespace gitlab-ci --name java-runner .
# gitlab/gitlab-runner
# 更新
helm upgrade --namespace gitlab-ci java-runner .
# gitlab/gitlab-runner

# 查询 list
helm list
# 删除
helm delete java-runner
helm del --purge java-runner
```

## 参考资料
[docker setup gitlab](https://docs.gitlab.com/omnibus/docker/)
[gitlab配置文档](https://docs.gitlab.com/ee/user/project/clusters/index.html#security-implications)  
[kubernetes rbac文档](https://kubernetes.io/docs/reference/access-authn-authz/rbac/#user-facing-roles)  

## Prolem
## No.1
> Platform kubernetes api url is blocked: Requests to the local network are not allowed
> is blocked: Requests to the local network are not allowed

**Solution:**  
Admin area -> Settings -> Network -> Outbound requests 

