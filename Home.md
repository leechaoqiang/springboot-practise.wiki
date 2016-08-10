#Welcome to the springboot-practise wiki!
##springboot-practise是一个spring boot的小实践。

目前有 
1. HelloWorldController,入门学习。<br/>
2. 定时任务CronJobPractise,和api 查看doc的ui工具springfox swagger， 可在demo运行http://localhost:8088/swagger-ui.html后得到展示restful的api doc的界面,具体的页面如下图：
![springfox swagger](http://7xsqa7.com1.z0.glb.clouddn.com/%20spring-boot-003.png)

##什么是spring boot
Spring Boot是由Pivotal团队提供的全新框架，其设计目的是用来简化新Spring应用的初始搭建以及开发过程。该框架使用了特定的方式来进行配置，从而使开发人员不再需要定义样板化的配置。用我的话来理解，就是spring boot其实不是什么新的框架，它默认配置了很多框架的使用方式，就像maven整合了所有的jar包，spring boot整合了所有的框架（不知道这样比喻是否合适）。

 

##使用spring boot有什么好处
其实就是简单、快速、方便！平时如果我们需要搭建一个spring web项目的时候需要怎么做呢？

1）配置web.xml，加载spring和spring mvc

2）配置数据库连接、配置spring事务

3）配置加载配置文件的读取，开启注解

4）配置日志文件

...

配置完成之后部署tomcat 调试

...<br/>
非常简单，我们只需要非常少的几个配置就可以迅速方便的搭建起来一套web项目或者是构建一个微服务！