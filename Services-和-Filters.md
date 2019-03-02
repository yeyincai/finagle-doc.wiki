   服务和过滤器构成了使用Finagle网络库构建客户端和服务器的核心抽象。 它们非常简单，但也非常通用。 Finagle的大部分内部都是围绕服务和过滤器构建的。

   一个Services 的核心是一个函数：
```java 
trait Service[Req, Rep] extends (Req => Future[Rep])
```