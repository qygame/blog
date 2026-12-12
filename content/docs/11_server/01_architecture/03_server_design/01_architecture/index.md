+++
title = "服务器架构图"
draft = false
weight = 1
bookCollapseSection = false
+++

## 服务器架构图 {#服务器架构图}

```mermaid
flowchart TB
    Client["Client"]
    subgraph Access["接入层"]
        LB["LoadBalancer 集群"]
        Login["LoginServer 集群"]
        Gate["GateServer 集群"]
    end
    subgraph Business["业务层"]
        Actor["ActorServer 集群"]
        Room["RoomServer 集群"]
        Rank["RankServer 集群"]
        Task["TaskServer 集群"]
    end
    subgraph Infrastructure["基础设施"]
        Redis[("Redis")]
        DB[("Database")]
    end

    Client --> LB
    Client <-->|长连接| Gate

    LB --> Login --> Infrastructure

    Gate <-->|内部服务通信| Business

    Business --> Infrastructure
```

接入层: 负责客户端接入、登录认证、连接管理 <br/>
业务层: 负责不同领域的业务逻辑 <br/>
基础设施: 提供缓存、状态存储和持久化能力 <br/>

---


## 设计思想 {#设计思想}

1.  `分层、集群` 是对资源的妥协, 是出于 `部署` 需求, 才引入的设计手段, 而不是架构设计的最终目的 <br/>
    分层用于拆分部署单元, 集群用于扩展计算能力 <br/>
    如果计算资源是无限的, 就不再需要分层、集群 <br/>

2.  对于服务器设计, 最重要的不是分层、集群, 而是 `故障恢复` <br/>
    服务器不可避免地会发生错误、崩溃甚至机器故障 <br/>
    架构设计需要重点考虑故障发生后, 如何重新拉起服务、恢复运行状态, 以及恢复服务之间的协作关系 <br/>

