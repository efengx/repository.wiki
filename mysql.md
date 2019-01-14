# 重置密码
```bash
mysql -u root -p
> set password = password('new password');
> quit;
```

# mysql 8.0 + phpmyadmin
```bash
mysql -u root -p
ALTER USER root IDENTIFIED WITH mysql_native_password BY 'NewPassword';
ALTER USER 'root'@'localhost' IDENTIFIED BY 'NewPassword';
flush privileges;
exit;
```