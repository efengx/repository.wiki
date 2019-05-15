# 替换源
```bash
echo 'export HOMEBREW_BOTTLE_DOMAIN=https://mirrors.ustc.edu.cn/homebrew-bottles' >> ~/.bash_profile
source ~/.bash_profile
# 更新
brew update
```

# 查看
``` bash
# 搜索
% brew search mysql
# 查看包信息(版本，依赖，安装事项)
% brew info mysql
# 查看 brew 列表
% brew list
# 查看 brew 帮助
% brew -help
```

# 安装/卸载/升级
```bash
# 安装
% brew install mysql
# 卸载
% brew uninstall mysql
# 升级全部
% brew upgrade
# 升级指定
% brew upgrade mysql
```

# 清理
```bash
# 查看需要清理
% brew outdated
% brew outdated mysql
# 清理
% brew cleanup
% brew cleanup mysql
```

# 二进制安装/卸载
```bash
% brew cask install google-chrome
% brew cask uninstall google-chrome
```

# nvm 安装 node
```bash
# 列出所有远程版本
% nvm ls-remote
# 列出所有的安装版本
% nvm ls 
% nvm install 8
% nvm use v8.15.0
# 显示当前版本
% nvm current
```
# 安装 kubernetes
```bash
brew install kubernetes-cli
```

# 安装 helm
```bash
% brew install kubernetes-helm
% helm init
# 查看tiller 是否部署
% kubectl -n kube-system get po

# 重新安装tiller镜像
% docker pull fishead/gcr.io.kubernetes-helm.tiller:v2.11.0
% docker tag fishead/gcr.io.kubernetes-helm.tiller:v2.11.0 gcr.io/kubernetes-helm/tiller:v2.11.0
# 编辑development配置文件, 修改 imagePullPolicy:Never
% kubectl edit deployment tiller-deploy -n kube-system
# 升级tiller到当前版本
% helm reset -f
% helm init --service-account tiller --tiller-image gcr.io/kubernetes-helm/tiller:v2.11.0 --skip-refresh

% helm package .
% helm install --namespace epihero-system --name gitlab-runner *.tgz
```

# 查看插件列表
```bash
% minikube addons list
# 插件名称
% minikube addons enabled <addons-name>
```