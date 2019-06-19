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
traceroute -n -T -p [port] [ip]
traceroute -n -p 22 192.1.80.39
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

# 查看 mac 版本
```bash
% sw_vers
```

# css 缩放页面背数
```
zoom: 1.5
```

# 查看系统状态
```bash
cat /proc/cpuinfo
df -h
free -m
fdisk -l
uname -a
```

# ubuntu 常用命令
```bash
apt-get install p7zip-full
7z a -tzip <file-name>.zip <file-name>/
```

# centos 常用命令
```bash
# 用于查询历史命令
history
```
