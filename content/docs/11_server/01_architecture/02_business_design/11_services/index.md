+++
title = "Service 组成"
draft = false
weight = 11
bookCollapseSection = false
+++

| Service | 职责             | 状态 | 状态数据                 |
|---------|----------------|----|----------------------|
| Login   | 账号认证、登录验证 | 无 |                          |
| Gate    | 客户端连接管理、消息路由与转发 | 有 | UserSessions, ServerList |
| Actor   | 用户数据管理     | 有 | Users                    |
| Room    | 桌子管理         | 有 | Tables                   |
| Rank    | 排行榜数据管理与查询 | 无 |                          |
| Task    | 任务管理、任务进度处理与奖励结算 | 无 |                          |

---

<div class="hint">

有状态与无状态设计, 会直接影响故障恢复(Disaster Recovery)的复杂度 <br/>

1.  无状态 <br/>
    Service不持有必须依赖 `本地运行时状态` 才能恢复的业务数据. <br/>
    发生故障时, 直接启动新的实例即可恢复服务, 通常不需要恢复原实例的运行状态 <br/>

2.  有状态 <br/>
    Service实例持有运行时状态, 例如客户端连接、用户会话、房间状态等 <br/>
    发生故障时, 除了启动新的实例, 还需要考虑状态恢复, 包括从持久化存储恢复数据、重建运行时状态, 以及处理客户端重连和请求重新路由等问题 <br/>

</div>

