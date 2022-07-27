# springcloud 项目练手

## 一：eureka服务注册

### 原理概念：
  Eureka Server：提供服务注册和发现，多个Eureka Server之间会同步数据，做到状态一致（最终一致性）

  Service Provider：服务提供方，将自身服务注册到Eureka，从而使服务消费方能够找到

  Service Consumer：服务消费方，从Eureka获取注册服务列表，从而能够消费服务

  Zookeeper保证CP： 一致性C(Consistency)  必须等待失去联系的节点恢复过来，在这个过程中，那个节点是不允许对外提供服务的，这时候系统处于不可用状态

  Eureka保证AP：  可用性 A(Availability)  那个失去联系的节点依然可以向系统提供服务，不过它的数据就不能保证是同步的了
<img width="566" alt="企业微信截图_16587092531336" src="https://user-images.githubusercontent.com/109900931/180710307-e9e2d429-b36a-4786-9416-fbec7fd1dc89.png">

### 使用方式：

  注解（区分服务端和客户端）：  @EnableEurekaServer  @EnableEurekaClient  @EnableDiscoveryClient

  yml文件:

服务端

```
eureka:
  instance:
    hostname: eureka7001.com
    prefer-ip-address: true
  client:
    register-with-eureka: false
    fetch-registry: false
    service-url:
      defaultZone: http://eureka7002.com:7002/eureka/
  server:
    enable-self-preservation: false
    eviction-interval-timer-in-ms: 2000
```

服务注册端

```
eureka:
  client:
    register-with-eureka: true
    fetchRegistry: true
    service-url:
      defaultZone: http://eureka7002.com:7002/eureka/,http://eureka7001.com:7001/eureka/
  instance:
    instance-id: payment8001
    prefer-ip-address: true
    # 发送心跳时间间隔
    lease-expiration-duration-in-seconds: 2
    # 等待时间上线`
    lease-renewal-interval-in-seconds: 1
```

  pom文件-----（区分服务端和客户端）: 
```
      <dependency>
       <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
      </dependency>
      <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
      </dependency>
```


## 二：Feign服务调用

### 原理概念：

Feign是一个http请求调用的轻量级框架，可以以Java接口注解的方式调用Http请求。Spring Cloud引入 Feign并且集成了Ribbon实现客户端负载均衡调用。

封装了Http调用流程，更适合面向接口化的变成习惯（没有Feign可以使用restTemplate的方式去调用api）

### 使用方式：
注解：@EnableFeignClients  @FeignClient

yml:

```
eureka:
  client:
    register-with-eureka: false
    service-url:
      defaultZone: http://eureka7002.com:7002/eureka/,http://eureka7001.com:7001/eureka/
ribbon:
  ReadTimeout: 5000
  ConnnectTimeout: 5000
```
pom:

```
      <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-openfeign</artifactId>
      </dependency>
```

示例：

```
@Component
@FeignClient(value = "CLOUD-PAYMENT-SERVICE")
public interface PaymentFeignService {
    @GetMapping(value = "/payment/get/{recordId}")
    CommonResult getPaymentById(@PathVariable("recordId") long recordId);

    @GetMapping(value = "/payment/feign/timeout")
    String timeout();
}
```

## 三： hystrix服务熔断

### 原理概念：

需要一种机制，使得单个服务出现故障时，整个集群可用性不受到影响。Hystrix就是实现这种机制的框架

Hystrix提供的熔断器就有类似功能，应用调用某个服务提供者，当一定时间内请求总数超过配置的阈值，且窗口期内错误率过高，那Hystrix就会对调用请求熔断，后续的请求直接短路，直接进入降级逻辑，执行本地的降级策略。Hystrix具有自我调节的能力，熔断器打开在一定时间后，会尝试通过一个请求，并根据执行结果调整熔断器状态

Hystrix降级逻辑作为兜底的策略，当出现业务执行异常、线程池或信号量已满、执行超时等情况时，会进入降级逻辑。降级逻辑中应从内存或静态逻辑获取通用返回，尽量不依赖依赖网络调用，如果未实现降级方法或降级方法中也出现异常，则业务线程中会引发异常。

### 使用方式：

注解：@EnableCircuitBreaker @DefaultProperties  @HystrixCommand

pom文件：
```
      <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-netflix-hystrix</artifactId>
      </dependency>
```
示例：
```
    @HystrixCommand(fallbackMethod = "paymentInfoTimeOutHandler", commandProperties = {
            @HystrixProperty(name = "execution.isolation.thread.timeoutInMilliseconds", value = "3000")
    })
```

### 可视化管理（实时监管访问峰值）

注解：@EnableHystrixDashboard

pom:
```
      <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-netflix-hystrix-dashboard</artifactId>
      </dependency>
```

## 四： gateway网关

###  原理概念：
网关的角色是作为一个 API 架构，用来保护、增强和控制对于 API 服务的访问。API 网关是一个处于应用程序或服务（提供 REST API 接口服务）之前的系统，用来管理授权、访问控制和流量限制等，这样 REST API 接口服务就被 API 网关保护起来，对所有的调用者透明。因此，隐藏在 API 网关后面的业务系统就可以专注于创建和管理服务，而不用去处理这些策略性的基础设施。
![213](https://user-images.githubusercontent.com/109900931/180710260-294632b7-5031-421d-bddc-742f0c41980f.png)

###  代码使用：

yml:
```
spring:
  application:
    name: cloud-gateway
  cloud:
    gateway:
      discovery:
        locator:
          enabled: true #开启利用微服务名进行路由
      routes:
        - id: payment_routh1
          # uri: http://localhost:8001
          uri: lb://cloud-payment-service #在eureka上注册的服务
          predicates:
            - Path=/payment/get/**
        - id: payment_routh2
          # uri: http://localhost:8001
          uri: lb://cloud-payment-service
          predicates:
            - Path=/payment/discovery/**
            - After=2022-07-24T17:05:54.067+08:00[Asia/Shanghai]
#            - Cookie=username,admin
```
pom:

```
      <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-gateway</artifactId>
      </dependency>
```

代码示例：

```
@Component
@Slf4j
public class MyGatewayFilter implements GlobalFilter, Ordered {
    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        log.info("*****************come in my filter*****************");
        String uname = exchange.getRequest().getQueryParams().getFirst("uname");
        if (StrUtil.isEmpty(uname)) {
            log.info("非法用户");
            exchange.getResponse().setStatusCode(HttpStatus.NOT_ACCEPTABLE);
            return chain.filter(exchange);
        }
        return chain.filter(exchange);
    }

    @Override
    public int getOrder() {
        return 0;
    }
}
```
## 五： config配置

###  原理概念：
出现出现多个微服务操作同一个数据库的情况，那么对于每个微服务都需要重复配置数据库信息，而且当数据库信息改动时也难以维护。因此一套集中的、动态的配置管理设施是必不可少。的。SpringCloud Config为微服务架构中的微服务提供集中化的外部配置支持，配置服务器为各个不同微服务应用的所有环境提供了一个中心化的外部配置。SpringCloud Config 具体分为客户端和服务端两部分。
### 使用方法：

注解：@EnableConfigServer

yml:
```
spring:
  application:
    name: cloud-config-service
  datasource:
    type: com.alibaba.druid.pool.DruidDataSource
    driver-class-name: com.mysql.cj.jdbc.Driver
    url: jdbc:mysql://localhost:3306/lilinpo?useUnicode=true&characterEncoding=utf-8&useSSL=false&allowPublicKeyRetrieval=true
    username: root
    password: 123456
  cloud:
    config:
      server:
        git:
          uri: https://github.com/lilinpo/springcloud-config.git #git地址
          search-paths:
            - springcloud-config
      label: main
```
pom:
```
        <!-- SpringConfig Server -->
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-config-server</artifactId>
        </dependency>

```

## 六： bus总线

###  原理概念：  
  config的绝配，实现动态刷新，无需服务重启，能够实现全局通知和定点通知。只支持RabbitMQ和kafka  本次使用消息队列：RabbitMQ来实现服务的通知订阅  安装完后有个sbin目录 访问15672 guest guest
  需要触发一个节点（可以通知config-server  或  某一节点）通知所有（加上参数可实现定点通知）。
  需要在config-server中添加消息总线支持，客户服务端也需要配置，连接到消息总线上：

###  使用方法：

注解：@RefreshScope

yml:（bus刷新配置，RabbitMQ配置）
```
```

pom：
```
```
## 七： springcloud-stream

###  原理概念：  

why：屏蔽底层消息中间件的差异。what：构建消息驱动服务的框架。Binder

https://docs.spring.io/spring-cloud-stream/docs/3.2.5-SNAPSHOT/reference/html/spring-cloud-stream.html

目标绑定器：负责提供与外部消息传递系统集成的组件。

目的地绑定：外部消息系统和最终用户提供的应用程序代码（生产者/消费者）之间的桥梁。

消息：生产者和消费者用来与目标绑定器（以及通过外部消息系统的其他应用程序）进行通信的规范数据结构。

重复消费问题：多个消费服务同时拿到消息去处理，可以通过消息分组的方式去解决这个问题。

消息丢失问题：消费服务重启会丢失消息生产上的数据，也可以通过消息分组的方式避免。

###  使用方法：

注解： EnableBinding(Source.class) 消息推送、 @EnableBinding(Sink.class) @StreamListener(Sink.INPUT)  消息接收
 
yml:

```
spring:
  application:
    name: cloud-stream-provider
  cloud:
    stream:
      binders:
        defaultRabbit:
          type: rabbit
          enviroment:
            rabbitmq:
              host: localhost
              port: 5672
              username: guest
              password: guest
      bindings:
        output:
          destination: studyExchange
          content-type: application/json
          binder: defaultRabbit
```

pom:
```
      <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-stream-rabbit</artifactId>
      </dependency>
```
## 八： cloudalibaba - nacos

###  原理概念：  

Nacos 支持几乎所有主流类型的“服务”的发现、配置和管理。Nacos 提供了一组简单易用的特性集，帮助您快速实现动态服务发现、服务配置、服务元数据及流量管理。

###  使用方法：  

注解： @EnableDiscoveryClient

yml:
```
spring:
  application:
    name: cloud-order-service
  cloud:
    nacos:
      discovery:
        server-addr: localhost:8848
service-url:
  nacos-user-service: http://cloud-payment-service
```
pom：
```
      <dependency>
        <groupId>com.alibaba.cloud</groupId>
        <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
      </dependency>
```