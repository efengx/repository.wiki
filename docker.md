# 查看容器
```bash
docker rmi [image id]
docker rm [container id]
```

# 进入容器
```bash
docker exec -it [container id] /bin/bash
```

# 查看正在下载的docker images
```bash
ps -ef | grep docker
```

# 批量操作
```bash
# 杀掉所有正在运行的容器
% docker kill $(docker ps -a -q)
# 杀掉所有已经关闭的容器
% docker rm $(docker ps -a -q)
# 删掉所有没打标签的镜像
% docker rmi $(docker images -q -f dangling=true)
# 删除所有镜像
% docker rmi $(docker images -q)
```

# 编辑容器
```bash
#  创建nginx容器
% docker run -n nginx -p 18080:80
# 查看容器内容
% docker exec -i -t  nginx /bin/bash
# nginx 网站目录 /usr/share/nginx/html
# nginx 主配置文件目录 /etc/nginx/nginx.conf
# nginx 其他配置文件目录 /etc/nginx/conf.d/*.conf

# 执行dockerfile文件
% docker build -t mynginx:v1.0 .
```

# 文件复制
```bash
# 将容器文件复制到当前目录
% docker cp [OPTIONS] CONTAINER:SRC_PATH DEST_PATH|-
# 将当前目录文件复制到容器
% docker cp [OPTIONS] SRC_PATH|- CONTAINER:DEST_PATH
```

# 使用阿里云镜像加速
![输入图片说明](https://images.gitee.com/uploads/images/2019/0303/175027_79fe5241_4786961.png "87EC9C67-9492-4513-A92C-C955EBD24570.png")

# 给docker配置代理
```bash
% sudo mkdir -p /etc/systemd/system/docker.service.d
% sudo tee /etc/systemd/system/docker.service.d/http-proxy.conf <<-'EOF'
[Service]
Environment="HTTP_PROXY=http://192.168.0.104:1087/" "NO_PROXY=localhost,127.0.0.1,daocloud.io,registry.cn-hangzhou.aliyuncs.com"
EOF
% sudo systemctl daemon-reload
% sudo systemctl restart docker
# 验证代理是否添加成功
% systemctl show --property=Environment docker
```

# 清理docker
```bash
% docker system prune -af --volumes
```

# 查看docker的代理信息
```bash
% docker info  | grep -i proxy
```

# 查看docker网络
```bash
% docker network ls
% docker network inspect bridge
```

# docker 镜像导入/导出命令
```bash
# 保存镜像
docker save gcr.io/kubernetes-helm/tiller:v2.12.3 > export/tiller:v2.12.3
# 压缩本地镜像
7z a -tzip tiller-2.12.3.zip tiller:v2.12.3
# 解压本地镜像
unzip tiller-2_12_3.zip
# 将本地镜像上传到docker
docker load < tiller:v2.12.3
```

# docker 容器 registry 创建
```bash
# 创建容器镜像
docker run -d -p 5000:5000 -p 5001:5001 -v /opt/data/registry:/tmp/registry --name registry registry:2
```

# docker 可视化图形界面工具
```bash
docker volume create portainer_data
docker run -d -p 9000:9000 --name portainer --restart always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer
```

# kubernetes 相关 docker 排查命令
```bash
# 查看docker image的id
docker run --rm -it example-image id
```