# 配置多数据库
- 修改config.inc.php文件，找到 First server 注释部分，将其修改为以下内容
```php
$hosts = array(
'1'=>array('host'=>'localhost','user'=>'root','password'=>'123456'),
'2'=>array('host'=>'192.168.0.1','user'=>'ciray','password'=>'123456')
);
//$hosts数组下标从1开始，host的值为服务器ip地址，user是对应的MySql登陆用户名，password的值为MySql的登陆密码，请修改成你自己的
//$hosts数组配置了两台服务器，如果你有多台服务器，请按数组下标递增的顺序添加配置信息
/*
 * First server
 */
for($i=1;$i<=count($hosts);$i++){
	/* Authentication type */
	$cfg['Servers'][$i]['auth_type'] = 'cookie';
	/* Server parameters */
	$cfg['Servers'][$i]['host'] = $hosts[$i]['host'];   //修改host
	$cfg['Servers'][$i]['connect_type'] = 'tcp';
	$cfg['Servers'][$i]['compress'] = false;
	/* Select mysqli if your server has it */
	$cfg['Servers'][$i]['extension'] = 'mysql';
	$cfg['Servers'][$i]['AllowNoPassword'] = true;
	$cfg['Servers'][$i]['user'] = $hosts[$i]['user'];  //修改用户名
	$cfg['Servers'][$i]['password'] = $hosts[$i]['password']; //密码
	/* rajk – for blobstreaming */
	$cfg['Servers'][$i]['bs_garbage_threshold'] = 50;
	$cfg['Servers'][$i]['bs_repository_threshold'] = '32M';
	$cfg['Servers'][$i]['bs_temp_blob_timeout'] = 600;
	$cfg['Servers'][$i]['bs_temp_log_threshold'] = '32M';
}
```

# 导入大文件，将文件放入phpmyadmin目录
- 修改 config.inc.php，有的版本可能只有config.sample.inc.php，可以复制一份重命名为 config.inc.php
```hash
$cfg['UploadDir'] = 'ImportFile';
# 修改超时时间 0 为不限制，默认为300秒
$cfg['ExecTimeLimit'] = 0;
```
- 在phpMyAdmin 下新建立一个目录名称为 ImportFile，并将 SQL文件放到这个目录