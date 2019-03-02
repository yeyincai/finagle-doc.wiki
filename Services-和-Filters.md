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