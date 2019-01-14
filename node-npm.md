# find
```bash
# versions
% node -v
% npm -v

% npm ls
% npm ls -g
% npm ls cnpm
```

# reset
```bash
% rm -fr node_modules
% rm -fr package-lock.json
% npm cache clean --force
% npm install
```

# update
```bash
% npm outdated
% npm -g outdated
```

# npm 代理配置
```bash
% npm config set proxy http://server:port [--global]
% npm config set https-proxy http://server:port [--global]
# optional
% npm config set registry=http://registry.npmjs.org

% npm config list 
% npm config edit
% npm config delete proxy
```