Welcome to the spring-boot-test wiki!

项目特色：
1.  servlet、listener、interceptor、filter配置

2.  mybatis配置集成，多数据源 RouingDataSource

3.  集成jmx监控 MBean

4.  定时任务配置 Scheduled

5.  aop配置

6.  ftp服务 FTPTranport

7.  测试 SpringBootTest

8.  Metrics监控

9.  参数验证 javax.validation hibernate.validator

   a)  测试：/hellox?name=

10. 跨域处理 Cors

11. 权限控制 shiro权限框架

   a)  测试用户：userName: admin passwd: admin

   b)  验证码：/login/checkcode

   c)  登录：/login?userName=&passwd=&code=

   d)  测试：/hellox?name=

12. 导出Excel SXSSFWorkBook 海量数据导出

   a)  测试：/export

13. Consul服务注册与发现；

   a) 服务启动注册到consul；

   b) 测试获取redis服务，初始化redis资源；

   c) consul 监控redis服务；

   d) 注意consul客户端和consul程序版本问题

14. reids分布式锁

   a) lua脚本 获取redis分布式锁

15. SPI机制：org/windwant/spring/core/spi

   a) 运行时配置：META-INF/services/org.windwant.spring.core.spi.Calc

16. static资源，“/”映射