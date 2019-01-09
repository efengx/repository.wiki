# 年度计划：
|1.为了达到测试目的需要对项目进行全方位监控||
|----|----|
|prometheus + Grafana|spring boot、Hikaridb监控|
|zipkin + ELK|全局日志链路监听|
|Kubernetes dashboar|监听节点资源|

|2. 压力测试指标||
|----|----|
|业务指标|并发用户数、TPS(每秒处理请求数)、成功率、响应时间|
|资源指标|CPU资源利用率、内存利用率、I/O、内核参数(信号量、打开文件数)等|
|应用指标|空闲线程数、数据库连接数、GC/FULL GC次数、函数耗时等|
|前端指标|页面加载时间、网络时间(DNS、连接时间、传输时间等)|

|3. 系统优化||
|----|----|
|系统优化|负载均衡优化、CDN加速|
|应用优化|db优化、缓存优化|

# 文档
- 压力测试计划[模版](http://39.104.174.240:8099/backend/spring-cloud-basic-component/wikis/%E5%8E%8B%E5%8A%9B%E6%B5%8B%E8%AF%95%E8%AE%A1%E5%88%92)
- 压力测试报告[模版](http://39.104.174.240:8099/backend/spring-cloud-basic-component/wikis/%E5%8E%8B%E5%8A%9B%E6%B5%8B%E8%AF%95%E6%8A%A5%E5%91%8A)

# 参考资料
- 压力测试计划[详情](https://help.aliyun.com/document_detail/29337.html?spm=5176.7946858.1212657.5.f6fc572dBIJURB)
- 全链路压力测试[详情](http://jm.taobao.org/2017/03/30/20170330/?spm=a2c4g.11186623.2.61.56fc1476zKJp4K)


