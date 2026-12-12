+++
title = "消息路由模块"
draft = false
weight = 2
bookCollapseSection = false
+++

## 总览 {#总览}

```mermaid
flowchart TD
    Client <--> GateService

    GateService <-->|Actor消息| ActorService
    GateService <-->|Room消息| RoomService
    GateService <-->|Rank消息| RankService集群
    GateService <-->|Task消息| TaskService集群
```

1.  Client -&gt; Service: GateService根据 `路由策略` 选择Service <br/>
2.  Service -&gt; Client: 消息携带uid. GateService 查询 `UserSession` 找到对应的client session <br/>

---

---


## 路由策略 {#路由策略}

路由策略用来指导GateService 如何选择其他Service. <br/>
业务Service 不同, 使用的策略也不一样, 策略一般依赖 `UserSession` 和 `ServiceList` <br/>

1.  不持有玩家数据的Service, 如RankService, TaskService 等, <br/>
    可以根据ServiceInfo 来选择合适的策略. <br/>
    比如可以使用轮询, 服务器负载等 <br/>
2.  持有玩家数据的Service, 比如 RoomService, <br/>
    应该根据 `UserSession` 中的 room_server_id 来找Service <br/>
3.  ActorService 是比较特殊的一种, 需要根据uid通过一致性Hash 来选择 <br/>

