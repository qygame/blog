+++
title = "Session"
draft = false
weight = 10
bookCollapseSection = false
+++

Session 是对Socket(WebScoket) 的进一步封装, 用于表示一条有效的网络连接. 它屏蔽底层传输协议的差异, 为业务层提供统一的连接抽象和事件接口. <br/>

---


## Session抽象 {#session抽象}

Session 分为业务层接口 和 底层连接抽象两个层次: <br/>

```mermaid
classDiagram
    class SessionInterface {
    +server_name()
    }

    SessionInterface <|-- ISession

    ISession <|-- TcpSession
    ISession <|-- WsSession

    TcpSession <|-- TcpClient
    TcpSession <|-- TcpServerSessionn

    WsSession <|-- WsClient
    WsSession <|-- WsServerSession
```

各层职责如下: <br/>

-   SessionInterface: 面向业务层提供的Session 接口, 业务层通过该接口访问连接对象 <br/>
-   ISession: Session 的核心抽象, 定义不同传输协议下Session 的统一行为 <br/>
-   TcpSession: TCP 传输协议的Session 实现 <br/>
-   WsSession: WebSocket 传输协议的 Session 实现 <br/>
-   TcpClient/TcpServerSession: 分别表示TCP 客户端和服务端的Session <br/>
-   WsClient/WsServerSession: 分表表示WebSocket 客户端和服务端的Session <br/>

通过这种分层设计, 业务层不需要关心底层使用的是TCP 还是 WebSocket, 也不需要区分连接位于客户端还是服务端 <br/>

---

---


## Session 事件 {#session-事件}

Session 的生命周期及数据交互主要涉及三类事件: <br/>

-   连接成功: 网络连接建立成功 <br/>
-   连接断开: 网络连接断开或关闭 <br/>
-   消息到达: 收到来自对端的消息 <br/>

这三类事件统一封装在EventInterface 中, 由业务层实现该接口, 以接受和处理Session 产生的事件. <br/>

```C++
struct Message {
  SessionPtr session;            // 消息所属的Session
  int16_t main;                  // 消息主类型
  int16_t sub;                   // 消息子类型
  std::unique_ptr<char[]> data;  // 消息负载数据
  int32_t data_size;             // 消息负载的字节长度
};

class EventInterface {
 public:
  virtual ~EventInterface()=default;
  virtual bool OnRead(const Message& message) = 0;
  virtual void OnClosed(SessionPtr session) = 0;
  virtual void OnConnected(SessionPtr session) = 0;
};
```

通过 EventInterface, Session 将网络连接管理与业务消息处理解耦, 业务层只需关注连接状态变化和消息处理, 无需直接参与底层网络事件处理. <br/>

---

---


## Session 设计 {#session-设计}

Session 的设计要重点考虑以下几个方面: <br/>

1.  Session 生命周期管理 <br/>
    Session 是对Socket 的进一步封装, 负责管理连接状态及异步读写操作. <br/>
    由于网络I/O 采用异步模式, Socket 关闭并不意味着Session 可以立即销毁. 关闭Socket 只能阻止后续网络I/O 操作, 已经发起的异步操作仍可能处于等待完成状态, 并在后续触发完成回调. <br/>
    因此, Session 的关闭需要同时满足以下条件: <br/>
    1.  Socket 已关闭, 不再接受新的网络I/O 操作 <br/>
    2.  所有已发起的异步操作均已完成, 其对应的完成回调也已得到处理 <br/>
2.  ServerSession 生命周期协同 <br/>
    对于ServerSession, 除了管理自身的连接生命周期, 还需要维护与所属Server 之间的关系. <br/>
    当ServerSession 完成关闭后, 应主动通知所属Server, 以便Server 及时移除该Session, 并释放相关资源. <br/>
    这样既可以保证Server 持有的Session 集合与实际有效连接一致, 避免以及关闭的Session 长期滞留 <br/>

