### apache 配置文件路径
```bash
sudo vim /etc/apache2/httpd.conf
```
### 重启apache
```bash
sudo /usr/sbin/apachectl -k restart
sudo /usr/sbin/apachectl stop
sudo /usr/sbin/apachectl start
AND
sudo apachectl stop
sudo apachectl start
sudo apachectl -k restart
```

### 查看 apache 版本
```bash
sudo apachectl -v
```

### 检查 apache 配置文件
```bash
sudo apachectl configtest
```