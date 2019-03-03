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

### Feature Toggles
Feature Toggles是用于修改系统行为的常用机制。 有关背景信息，请参阅此主题的详细讨论。 正如在Finagle中实现的那样，它们在库和服务所有者之间提供了良好的控制平衡，使库所有者能够以测量和控制的方式部署功能。

用法

如果切换位于请求路径上，则建议将其存储在成员变量中，以避免在公共路径上产生不必要的开销。 如果仅在启动时使用Toggle，则这是不必要的。
下面是一个示例Filter，它在请求路径上使用了Toggle：
````java
package com.example.service

import com.twitter.finagle.{Service,SimpleFilter}
import com.twitter.finagle.http.{Request,Response}
import com.twitter.finagle.toggle.{Toggle,ToggleMap}
import com.twitter.finagle.util.Rng

class ExampleFilter(
    toggleMap: ToggleMap,
    newBackend: Service[Request, Response])
  extends SimpleFilter[Request, Response] {

  private[this] val useNewBackend: Toggle[Int] = toggleMap("com.example.service.UseNewBackend")

  def apply(req: Request, service: Service[Request, Response]): Future[Response] = {
    if (useNewBackend(Rng.threadLocal.nextInt()))
      newBackend(req)
    else
      service(req)
  }
}
````
> 请注意，我们将ToggleMap传递给构造函数，通常这将是通过StandardToggleMap.apply（“com.example.service”，com.twitter.finagle.stats.DefaultStatsReceiver）创建的实例。 这允许通过使用ToggleMap.On或ToggleMap.Off控制是否启用Toggle来测试代码。 这也可以通过将Toggle传递给构造函数然后在测试中使用Toggle.on或Toggle.off来实现。

### 可调参数
可调参数是服务所有者在运行时动态更改客户端和服务器的配置参数的机制。

概念
可调参数就像一个Function0; 它在应用时产生一个值。 动态配置有助于在运行时跨调用更改此值。

通过TunableMap访问可调参数，其中包含给定id的所有可调参数（id是用于区分TunableMaps的键;每个客户端可能具有用于配置的单独的TunableMap，并且id可能是客户端标签）。

用法
使用StandardTunableMap.apply（“myId”）通过StandardTunableMap访问给定id的TunableMap。 返回的映射组成内存，服务加载的配置和本地文件。

以下是使用Tunable在HTTP客户端上配置TimeoutFilter的示例：
```java
package com.example.service

import com.twitter.finagle.Http
import com.twitter.finagle.tunable.StandardTunableMap
import com.twitter.util.Duration
import com.twitter.util.tunable.{Tunable, TunableMap}

val clientId = "exampleClient"
val timeoutTunableId = "com.example.service.Timeout"

val tunables: TunableMap = StandardTunableMap(clientId)
val timeoutTunable: Tunable[Duration] =
  tunables(TunableMap.Key[Duration](timeoutTunableId))

val client = Http.client
  .withLabel(clientId)
  .withRequestTimeout(timeoutTunable)
  .newService("localhost:10000")
````

组态
给定Tunable的值是按顺序组合内存，服务加载配置和本地文件的结果。如果配置不存在，则使用下一个配置中的值。
