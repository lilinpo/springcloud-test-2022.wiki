# springcloud 项目练手

## 一：eureka服务注册

### 原理概念：
  Eureka Server：提供服务注册和发现，多个Eureka Server之间会同步数据，做到状态一致（最终一致性）

  Service Provider：服务提供方，将自身服务注册到Eureka，从而使服务消费方能够找到

  Service Consumer：服务消费方，从Eureka获取注册服务列表，从而能够消费服务

  Zookeeper保证CP： 一致性C(Consistency)  必须等待失去联系的节点恢复过来，在这个过程中，那个节点是不允许对外提供服务的，这时候系统处于不可用状态

  Eureka保证AP：  可用性 A(Availability)  那个失去联系的节点依然可以向系统提供服务，不过它的数据就不能保证是同步的了

### 使用方式：

  注解（区分服务端和客户端）：  @EnableEurekaServer

  yml文件:

`eureka:`

  `instance:`

    `hostname: eureka7001.com`

    `prefer-ip-address: true`

  `client:`

    `register-with-eureka: false`

    `fetch-registry: false`

    `service-url:`

      `defaultZone: http://eureka7002.com:7002/eureka/`

  `server:`

    `enable-self-preservation: false`

    `eviction-interval-timer-in-ms: 2000`

  pom文件-----（区分服务端和客户端）: 

`      <dependency>`

        `<groupId>org.springframework.cloud</groupId>`

        `<artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>`

      `</dependency>`

## 二：Feign服务调用

### 使用方式：

@FeignClient
## 三： hystrix服务熔断
## 四： gateway网关
## 五： config配置