# Spring boot for prometheus grafana


## 引入相关依赖

```bash
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

## 在 spring boot 中配置开启监控

```bash
#启用监控
management:
  endpoints:
    web:
      exposure:
        include: 
        - "*"  # 开放所有端点health，info，metrics，通过actuator/+端点名就可以获取相应的信息。默认打开health和info
  endpoint:
    health:
      show-details: always  #未开启actuator/health时，我们获取到的信息是{"status":"UP"}，status的值还有可能是 DOWN。开启后打印详细信息
```

## 在 grafana 中搜索面板

https://grafana.com/grafana/dashboards

```bash
# 指标 SLS 
https://grafana.com/grafana/dashboards/12856
```
