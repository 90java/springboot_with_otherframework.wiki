* https://spring.io/guides/gs/serving-web-content/
* @SpringBootApplication 注解包含：
1. @Configuration
  表示该类是一个可以定义上下文的地方，类似xml中的<beans/>
2. @EnableAutoConfiguration
  开启自动配置，告诉springboot可以类路径设置，其他bean和各种属性设置自动添加bean。
3. @ComponentScan
  扫描当前目录下所有类
***
* 添加home页面
springboot 静态资源在/static
index.html资源是一个特殊的，如果存在，它被作为欢迎页。直接访问http://localhost:9000/ 跳转到该页面 不需要建立什么controller

code:com.nojava._01startspringboot.thymeleaf.GreetingController