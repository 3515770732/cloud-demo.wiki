
### 分布式事务demo

基于springboot 2.1.4.RELEASE,txlcn 5.0.2.RELEASE,springcloud(eureka)
集成redis,mybatis完成，
支持mysql,sql server。

## 启动顺序<br>

1:启动cloud

通过 http://localhost:1001/  访问

2:启动redis,启动txlcn-demo-tm

通过http://localhost:7970/admin/index.html#/login  访问,密码:codingapi

3:启动server-a，server-b(通过http://localhost:2001/user/saveUser/1 ,
http://localhost:2002/user/saveUser 访问)
