# 导入大文件，将文件放入phpmyadmin目录
- 修改 config.inc.php，有的版本可能只有config.sample.inc.php，可以复制一份重命名为 config.inc.php
```hash
$cfg['UploadDir'] = 'ImportFile';
```
- 在phpMyAdmin 下新建立一个目录名称为 ImportFile，并将 SQL文件放到这个目录