# sysbench 对 mysql 进行压力测试  
-[安装说明](https://github.com/akopytov/sysbench?spm=a2c4g.11186623.2.13.626d6919HL7fIK)
```bash
# lue 脚本路径
% cd /usr/share/sysbench
# 查看帮助信息
% sysbench oltp_common.lua help
```

# 命令
```bash
# prepare 准备阶段（装载数据）
# prepare 准备阶段（装载数据）
% sysbench oltp_common.lua --mysql-host='127.0.0.1' --mysql-port=3306 --mysql-db=test_sbtest --mysql-user=root --mysql-password='password' --tables=10 --table_size=100000 prepare

# cleanup 收尾阶段，清除之前测试的数据
% sysbench oltp_common.lua --mysql-host='127.0.0.1' --mysql-port=3306 --mysql-db=test_sbtest --mysql-user=root --mysql-password='password' --tables=10 cleanup

# run 实际测试阶段
sysbench oltp_read_write.lua --mysql-host='127.0.0.1' --mysql-port=3306 --mysql-db=test_sbtest --mysql-user=root --mysql-password='password' --report-interval=5 --tables=10 --table_size=100000 run
```