# 查看端口命令
```bash
% lsof -nP -iTCP -sTCP:LISTEN
```

# 代理
```bash
% vim ~/.zshrc
alias proxy='export all_proxy=socks5://127.0.0.1:1086'
alias unproxy='unset all_proxy'

$ curl ip.cn
% proxy
% curl cip.cc
% unproxy
% curl cip.cc
```