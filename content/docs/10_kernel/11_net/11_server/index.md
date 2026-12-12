+++
title = "Server"
draft = false
weight = 11
bookCollapseSection = false
+++

Server 是对Socket(WebSocket) 服务端能力的进一步封装, 用于表示一个网络服务器. <br/>

Server 负责监听网络连接、接收客户端连接请求, 并创建对应的 ServerSession. 它屏蔽底层传输协议的差异, 为上层提供统一的服务接口 <br/>

---


## Server 抽象 {#server-抽象}

Server 采用接口与具体协议实现分离的设计 <br/>

```mermaid
classDiagram
    IServer <|-- TcpServer
    IServer <|-- WsServer
```

各类职责如下: <br/>

-   IServer: 服务器的统一抽象, 定义服务器的基本行为和操作接口 <br/>
-   TcpServer: 基于TCP 协议的服务器实现 <br/>
-   WsServer: 基于WebSocket 协议的服务器实现 <br/>

通过这种设计, 上层业务无需关系底层传输协议, 只需通过IServer 接口管理服务器的生命周期和连接. <br/>

---

---


## Server 设计 {#server-设计}

Server 的设计要重点考虑以下几个方面: <br/>

1.  Server 生命周期管理 <br/>
    Server 是对Socket Acceptor 的进一步封装, 负责管理连接状态及Accept异步操作. <br/>
    同时Server 还负责管理所有自身创建的ServerSession. <br/>
    因此, Server 的关闭需要同时满足以下条件: <br/>
    1.  Socket Acceptor 已关闭 <br/>
    2.  Accept 异步操作已完成, 其对应的回调也已得到处理 <br/>
    3.  所有ServerSession 均已关闭 <br/>

