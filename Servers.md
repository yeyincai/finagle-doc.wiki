### Finagle服务端实现了一个简单的接口：
```java
def serve(
  addr: SocketAddress,
  factory: ServiceFactory[Req, Rep]
): ListeningServer
```
当给定SocketAddress和ServiceFactory时，服务器返回ListeningServer。 ListeningServer允许管理服务器资源。 该界面带有变体，可以提供简单的服务。 典型用法采用Protocol.serve（...）形式，例如：
```java
import com.twitter.finagle.Service
import com.twitter.finagle.Http
import com.twitter.finagle.http.{Request, Response}
import com.twitter.util.{Await, Future}

val service: Service[Request, Response] = new Service[Request, Response] {
  def apply(req: Request): Future[Response] = Future.value(Response())
}

val server = Http.server.serve(":8080", service)
Await.ready(server) // waits until the server resources are released
```
### Server Modules
Finagle服务端很简单; 它们旨在快速处理请求。 因此，Finagle最低限度地为服务器提供了额外的行为。 更复杂的行为存在于客户中。
![](https://twitter.github.io/finagle/guide/_images/serverstack.svg)