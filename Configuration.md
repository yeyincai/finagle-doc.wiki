### Clients and Servers
在6.0版之前，ClientBuilder / ServerBuilder API是在Finagle客户端或服务端中配置模块的主要方法。 出于各种原因，我们正在远离这种模式。

现在是使用Finagle 6 API配置Finagle客户端或服务端，这通常通过带前缀的方法提供。 例如，以下代码段创建了一个新的HTTP客户端，该客户端使用两个额外参数进行了更改：标签和传输详细程度。
```java
import com.twitter.finagle.Http

val client = Http.client
  .withLabel("my-http-client")
  .withTransport.verbose
  .newService("localhost:10000,localhost:10001")
```
更高级别的客户端构建是在API MethodBuilder上，提供逻辑成功率指标，应用程序级重试策略，每次尝试超时和总超时。

除了提供易于使用且可安全配置Finagle客户端和服务器参数的带前缀方法之外，还有专业的Stack API。
Stack API可通过Finagle客户端/服务端上的配置方法获取，该客户端/服务器采用堆栈参数：任意类型的值，在该范围内有可用的Stack.Param类型类的隐式实例。 例如，以下代码演示了如何使用.configured来覆盖默认提供的TCP套接字选项。
```java
import com.twitter.finagle.Http
import com.twitter.transport.Transport

val client = Http.client
  .configured(Transport.Options(noDelay = false, reuseAddr = false))
  .newService("localhost:10000,localhost:10001")
```
> 注意
专家级API需要深入了解Finagle内部，除非您确定自己正在做什么或者相应的配置尚未通过带前缀的方法公开，否则建议您避免使用它。
