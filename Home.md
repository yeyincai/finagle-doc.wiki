   Finagle是一个基于JVM可扩展的RPC系统，用于构建高性能服务。Finagle为多个协议实现统一的客户端和服务端API，意旨实现高性能高并发。Finagle大多数代码都是与协议无关的，简化了新协议的实现。

   Finagle 使用起来干净、简单、安全并发模型，基于异步编程Futures，这也导致了其是安全、模块化的程序，也容易推理理解。

   Finagle 暴露了服务端和客户端监控和诊断信息，它也可以通过类似Dappers机制进行追踪（另一个Twitter开源项目Zipkin提供跟踪聚合和可视化）。

   Finagle 部分遵循Futures，解释Finagle中使用的并发编程模型背后的重要思想。
   
   Finagle 包含的内容有：
* 并发编程与Futures
* 服务与过滤器
* 配置
* 服务端
* 客户端
* 上下文
* Finagle中的名称和命名
* 协议
* 失败的响应