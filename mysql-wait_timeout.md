```text
# sudo mysql -u root -p
msyql> show global variables like '%timeout%';
msyql> set global wait_timeout=28800;
mysql> set global wait_timeout=1900;
mysql> set global interactive_timeout=1900;  
# 刷新mysql授权表
mysql> flush privileges;
```