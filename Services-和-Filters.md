### Services    
服务和过滤器构成了使用Finagle网络库构建客户端和服务器的核心抽象。 它们非常简单，但也非常通用。 Finagle的大部分内部都是围绕服务和过滤器构建的。

   一个Services 的核心是一个函数：
```java 
trait Service[Req, Rep] extends (Req => Future[Rep])
```
   换句话说，Services 需要一些Req类型的请求，并返回一个Future，表示Rep类型的最终结果（或失败）。

   Services 用于表示服务端和客户端。通过客户端使用Services 实例; 服务端实现Services 。
```java
#要使用客户端
import com.twitter.finagle.Service
import com.twitter.finagle.http

val httpService: Service[http.Request, http.Response] = ???
httpService(Request("/foo/bar")).onSuccess { response: http.Response =>
  println("received response " + response.contentString)
}

#或者服务端
import com.twitter.finagle.Service
import com.twitter.finagle.http
import com.twitter.util.Future

val httpService = new Service[http.Request, http.Response] {
  def apply(req: http.Request): Future[http.Response] =
    Future.value(Response()) // HTTP 200
}
```

Services实现应用逻辑。 例如，您可以定义Service[http.Request，http.Response]来实现应用程序的外部API。

### Filters
定义与应用程序无关的行为通常也很有用。 一个常见的例子是实现超时：如果请求在一定时间内未能完成，则超时机制会因超时异常而失败。

像Services一样，Filters也是一个简单的函数:
```java
abstract class Filter[-ReqIn, +RepOut, +ReqOut, -RepIn]
  extends ((ReqIn, Service[ReqOut, RepIn]) => Future[RepOut])
```
在大多数常见情况下，ReqIn等于ReqOut，而RepIn等于RepOut  - 这实际上足以保证其自己的别名：
```java
trait SimpleFilter[Req, Rep] extends Filter[Req, Rep, Req, Rep]
```
这是一个超时过滤器的完整定义：
```java
import com.twitter.finagle.{Service, SimpleFilter}
import com.twitter.util.{Duration, Future, Timer}

class TimeoutFilter[Req, Rep](timeout: Duration, timer: Timer)
  extends SimpleFilter[Req, Rep] {

  def apply(request: Req, service: Service[Req, Rep]): Future[Rep] = {
    val res = service(request)
    res.within(timer, timeout)
  }
}
```
Filter将获得一个请求以及过滤器链中的下一个服务。 然后它调度此请求，对返回的Future应用超时 -  within是Future上的一个方法，它应用给定的超时，如果未能在给定的截止日期内完成，则会因超时异常而失败。