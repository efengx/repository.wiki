# 手动配置DNS
```bash
# 阿里云DNS
% 223.5.5.5 , 223.6.6.6
% 114.114.114.114
# 谷歌 DNS 在 GFW 下延迟较大
% 8.8.8.8
```

# 探测端口
```bash
% traceroute -n -T -p [port] [ip]
```

# 安装 shadowsocks 控制器
```bash
# 默认加密方式 chacha20-ietf-poly1305
% docker run -d -p 10000:10000/tcp -p 10000:10000/udp -e SSPASSWORD=6cW07GhK4eNE silentyang/shadowsocks
```

# mtr 路由检测
```bash
% sudo mtr -r -c 300 [ip]
```

# jenv jdk管理工具
```bash
% jenv versions
```

# nvm node管理工具
```bash
% nvm ls
# 列出所有包括远程服务器版本
% nvm ls-remote
# 显示当前版本 
% nvm current
# 切换到指定版本
% nvm use <version>
```