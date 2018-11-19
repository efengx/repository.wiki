# Based on spring cloud microservice architecture
![spring-cloud-framework](https://github.com/efengx/repository/blob/master/img/diagram-distributed-systems.svg)

* API Gateway(cloud-server-zuul)
API使用者（浏览器，设备，其他API）的单一入口点及路由

* Configuration Server(cloud-server-config)
由git存储库支持的集中式外部配置管理。配置自愿直接映射到Spring, Environment 如果需要，可以由非Spring应用程序使用。

* OAuth2(cloud-server-security)
支持单点登录，令牌中继和令牌交换

* Service registry(cloud-server-eureka)
一个动态目录，支持客户端负载平衡和智能路由

* Distributed Tracing
分布式系统的自动化应用程序检测和操作可见性

* Consumer-Driven Contracts(feign)
服务演进模式，以支持基于HTTP和基于消息的API

* Circuit Breaker(Turbine,hystrix.stream)
控制器具有监控仪表板的容错功能
