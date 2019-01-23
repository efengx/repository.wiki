# 查看容器
```bash
docker rmi [image id]
docker rm [container id]
```

# 进入容器
```bash
docker exec -it [container id] /bin/bash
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
