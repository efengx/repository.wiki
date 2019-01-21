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
```

