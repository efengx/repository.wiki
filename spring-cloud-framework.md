# 基于spring cloud微服务架构
![spring-cloud-framework](https://github.com/efengx/repository/blob/master/img/diagram-distributed-systems.svg)

* API Gateway(cloud-server-zuul)
API使用者（浏览器，设备，其他API）的单一入口点及路由。与各种Netflix OSS组件集成(Eureka, Hystrix, Zuul, Archaius)

* Service registry(cloud-server-eureka)
一个动态目录，支持客户端负载平衡和智能路由

* Configuration Server(cloud-server-config)
由git存储库支持的集中式外部配置管理。配置自愿直接映射到Spring, Environment 如果需要，可以由非Spring应用程序使用。

* OAuth2(cloud-server-security)
支持单点登录，令牌中继和令牌交换

* Distributed Tracing
分布式系统的自动化应用程序检测和操作可见性

* Consumer-Driven Contracts(feign)
服务演进模式，以支持基于HTTP和基于消息的API

* Circuit Breaker(Turbine,hystrix.stream)
控制器具有监控仪表板的容错功能

# Spring Cloud Config配置
[config](http://cloud.spring.io/spring-cloud-static/spring-cloud-config/2.1.0.M2/single/spring-cloud-config.html)  


# Spring Cloud Netflix
[Netflix](https://cloud.spring.io/spring-cloud-netflix/single/spring-cloud-netflix.html)  
* 服务发现(Eureka): 注册Eureka实例，客户端可以使用Spring管理的bean实例
* 短路器: Hystrix客户端可以使用简单的注释驱动方法装饰器构建
* 声明性REST客户端: Feign创建使用JAX-RS或Spring MVC注释修饰的接口的动态实现
* 客户端负载均衡器: Ribbon
* 路由器和过滤器：Zuul过滤器的自动注册，以及反向代理创建的配置方法的简单约定 

# Spring Cloud Zuul 超时
[zuul超时](http://cloud.spring.io/spring-cloud-static/Edgware.SR3/single/spring-cloud.html#_zuul_timeouts)
![超时机制](https://github.com/efengx/repository/blob/master/img/zuul.png)
```text
默认的 Hystrix 超时时间 =（ribbon.ConnectTimeout + ribbon.ReadTimeout）*（ribbon.MaxAutoRetries + 1）*（ribbon.MaxAutoRetriesNextServer + 1）
```
* 配置
```yaml
#hystrix:
#  command:
#    default:
#      execution:
#        timeout:
#          enable: true
#        isolation:
#          thread:
#            timeoutInMilliseconds: 1000
# default hystrix timeout =（ribbon.ConnectTimeout + ribbon.ReadTimeout）*（ribbon.MaxAutoRetries + 1）*（ribbon.MaxAutoRetriesNextServer + 1）

ribbon:
  ConnectTimeout: 1000
  ReadTimeout: 10500
#  对当前实例的重试次数
  MaxAutoRetries: 3
#  切换实例的重试次数
  MaxAutoRetriesNextServer: 1
#  对所有的操作都进行重试(设置为true时，需要额外注意请求的幂等性)
  OkToRetryOnAllOperations: false

zuul:
#  开启zuul重试
  retryable: true
```

# Spring Cloud Sleuth
[sleuth](https://cloud.spring.io/spring-cloud-sleuth/single/spring-cloud-sleuth.html)  
![Trace](https://github.com/efengx/repository/blob/master/img/trace-id.png)
Spring Cloud Sleuth为Spring Cloud实施分布式跟踪解决方案，大量借用Dapper，Zipkin和HTrace。对于大多数用户来说，侦探应该是隐形的，并且所有与外部系统的交互都应该自动进行检测。您可以简单地在日志中捕获数据，也可以将数据发送到远程收集器服务。

# Spring Cloud feign
在fallback中接收异常信息,继承FallbackFactory接口
```java
@FeignClient(
        name = "cloud-server-security",
        path = "/login",
        fallbackFactory = SecurityHystrix.class
)
public interface SecurityService {

    @GetMapping("/auth/user")
    JwtUser getUser();

}

@Slf4j
@Component
public class SecurityHystrix implements FallbackFactory<SecurityService> {

    @Override
    public SecurityService create(Throwable cause) {
        String msg = cause == null ? "":cause.getMessage();
        if (!StringUtils.isEmpty(msg)) {
            log.error(msg);
        }

        return new SecurityService () {
            @Override
            public JwtUser getUser() {
                System.out.println(msg);
                return null;
            }
        };
    }
}
```