* springboot 提供了一个用于监控管理自身应用信息的模块，他就是spring-boot-starter-actuator。
添加maven依赖就行。
`        <dependency>`
            `<groupId>org.springframework.boot</groupId>`
            `<artifactId>spring-boot-starter-actuator</artifactId>`
        `</dependency>`
* 测试：

http://localhost:port/actuator/health

* 下面一些配置：

1. 默认情况下，启用除关闭(shutdown)以外的所有终结点。
2. 想要开启端点操作：
management.endpoint.<id>.enabled=true/false  true 打开 false 关闭
management.endpoints.enabled-by-default=false 关闭所有的端点
3. 端点默认是部分暴露，部分没暴露，访问url是访问不到的。
4. 暴露端点设置
#暴露所有端点
management.endpoints.web.exposure.include=*
#暴露部分
management.endpoints.web.exposure.include=info, health
#排除这个端点
management.endpoints.web.exposure.exclude=health
#健康信息详情显示出来
management.endpoint.health.show-details=always
等等。。。
--------
* 扩展端点
com.nojava._01startspringboot.actuator.MyHealthIndicator
* 自定义端点
com.nojava._01startspringboot.actuator.UserEndpoint
--

直接访问这些短点不能直观展示信息，都是json格式，springboot admin 可以页面直观展示信息。
