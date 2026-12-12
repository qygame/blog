+++
title = "TODO 重写: 服务发现模块"
draft = false
weight = 3
bookCollapseSection = false
+++

`服务发现` 模块用来维护服务器列表 `ServerList`. <br/>

ServerList 作用: <br/>

1.  维护当前可用的业务Server 及其连接, 解决目标Server 在哪里、是否可用的问题 <br/>

---


## 流程 {#流程}

GateServer 通过 Service Center 获取和维护Server List. <br/>

1.  GateServer 启动后, 向Service Center 获取当前可用的ServerList, 并主动与各Server 建立连接 <br/>
2.  GateServer 订阅Service Center 的服务变更事件. <br/>
    1.  有新Server 上线, 主动建立连接 <br/>
    2.  有Server 下线, 关闭对应连接 <br/>
    3.  Server 信息变化时, 更新对应信息 <br/>

---


## <span class="org-todo todo TODO">TODO</span> 补充: GateServer 主动连接 vs 业务Server 主动连接 {#补充-gateserver-主动连接-vs-业务server-主动连接}

