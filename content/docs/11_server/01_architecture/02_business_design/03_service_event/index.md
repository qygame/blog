+++
title = "Service 感知"
draft = false
weight = 3
bookCollapseSection = false
+++

Service 除了对外提供调用接口外, 还需要感知运行环境中的外部事件, 并根据事件执行相应的处理逻辑 <br/>
从事件来源来看, Service 需要感知的事件主要分为两类: <br/>

1.  Server Event: 由 Server 运行时产生的事件 <br/>
2.  Service Event: 由 其他Service 生命周期变化产生的事件 <br/>

---


## Server 事件 {#server-事件}

Server Event 是由 Server 运行时产生的事件, 主要反映网络连接和 Session 状态的变化 <br/>
Service 可以根据自身业务需求, 选择关注和处理相应的事件 <br/>

| 事件               | 处理函数           | 说明      |
|------------------|----------------|---------|
| Event::OnRead      | OnSessonMessage    | 网络消息  |
| Event::OnConnected | OnSessionConnected | session连接 |
| Event::OnClosed    | OnSessionClosed    | session关闭 |

<div class="hint">

Service 不需要处理所有 Server Event, 只需要注册并处理自身业务所关注的事件 <br/>

</div>

---

---


## Service 事件 {#service-事件}

Service Event 用于感知 其他Service 的生命周期变化, 主要包括 Service 上线和下线 <br/>

| 事件       | 处理函数             | 说明         |
|----------|------------------|------------|
| Service 上线 | OnServiceAvailable   | 有新的Service可用 |
| Service 下线 | OnServiceUnavailable | Service不再可用 |

Service 在初始化阶段, 会自动获取当前已经存在的所有 Service, 并针对每个已有的 Service 调用 OnServiceAvailable <br/>

<div class="hint">

Service 不需要主动查询其他 Service 的状态. 框架会在初始化阶段同步已有的 Service, 并在运行期间通知 Service 的上线和下线事件 <br/>

</div>

