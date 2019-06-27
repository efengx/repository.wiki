### 将本地代码发送到服务器
```text
# 删除remote
git remote rm origin 
git remote add origin 远程分支url
# 查看本地链接
git remote -v

# 第一次提交
git push --set-upstream origin master
# 本地库强行覆盖远程库
git push -f --set-upstream origin master
# 强制提交覆盖远程
git push origin master --force
```

### 查看远程分支
```text
git branch -r
git branch
# 创建本地分支
git branch 本地分支
# 删除本地分支
git branch -d 本地分支
# 删除远程分支
git push origin :远程分支
```

### 拉取远程分支
```text
git fetch origin 远程分支:本地分支
```

### 本地分支关联远程分支
```text
git branch --set-upstream-to=origin/<branch> <本地分支>
```

### 切换本地分支
```text
git checkout 本地分支
```

### 合并本地分支到远程分支
```text
git add .
git commit -m 'code commit'
git push origin 本地分支:远程分支
```

### 将当前分支合并到远程master分支
```text
git merge master
```

### 解决冲突
```text
# 查看冲突文件
git status
```

### 删除remote git 中的文件，保留local文件
```text
git rm -r --cache .idea
git commit -m 'delete remote git .idea dir'
git push
```

### 回滚到指定分支
```text
git reset --hard [version id]
# 强行将本地代码push到指定分支
git push -f
# 删除本地分支（强制）
git branch -D [branchName]
# 删除本地分支
git branch -d [branchName]
# 删除远程分支
git push origin :br  (origin 后面有空格)
```


### 将本地编译后的文件push到github指定的分支
```bush
# 创建并切换到test_01分支
git checkout -b test_01
# 构建项目
yarn run build
# 将需要push的文件加入add
git add -f dist
git add index.html
# 查看暂存区内容
git status
# 将暂村区内容提交到git 分支
git push origin test_01:test_01

```

### 保存工作状态
```bush
git stash
git stash list
git stash pop --index
git stash pop stash@{1}
git stash pop

git stash apply [–index] [stash_id]
git stash drop [stash_id]
git stash clear
git stash save '描述信息'
```

### 本地分支
```bush
# 将远程分支合并到当前本地分支
git pull origin 远程分支:本地分支
```

### 自动构建
```bush
# 给本地代码设置版本发布到远端服务器
% git tag -a release-v1.1.0 -m "Update ...."
```

### 自动清理 git 历史记录
```bash
% git gc --auto
# 查看大小
% du -hs .git/objects
```

### 更新单个文件
```bash
% git log <fileName>
% git reset <fileName_tag>
% git checkout <fileName>
``` 


# 常见问题
- 阿里云 ubunt 无法解析github.com
```bash
fatal: unable to access 'https://github.com/efengx/spring-cloud.git/': Could not resolve host: github.com

# 解决方法：
% sudo vim /etc/resolv.conf
- 在文件末尾添加以下内容
> nameserver 8.8.8.8
```

# 内容
```bash
% yarn global add hexo-cli
```