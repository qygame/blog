+++
title = "执行流程"
draft = false
weight = 5
bookCollapseSection = false
+++

## 流程图 &amp;&amp; 状态图 {#流程图-and-and-状态图}

1.  先根据 `业务事件` 绘制出 `总的业务流程图` <br/>
    这里的业务事件是指游戏领域中的业务动作, 不等同于 Sub 消息协议 <br/>
    Sub 消息只是触发业务动作的一种外部途径. 业务动作也可能由定时器、系统事件或其他内部逻辑触发 <br/>
2.  根据业务流程图绘制 状态图 <br/>
3.  根据业务事件确定Flow 的 `业务函数` <br/>
    业务函数是对游戏业务动作的封装. <br/>
    业务函数不一定是public <br/>
    业务函数可以包含多个内部函数. <br/>
    复杂业务函数可以有自己的 `二级业务流程图` <br/>
4.  根据状态图确定 GameStatus, 并使用 GameStatus 约束业务函数 <br/>

---


## 编码 {#编码}

1.  通过子游戏模板生成模板代码 <br/>
2.  根据流程图和状态图, 完成_node.cc. 并通过cmake build 生成flow_base <br/>
    flow base 根据_node.cc 自动完成了流程代码 <br/>
    此时除了game_status, 未牵扯到任何data数据 <br/>
3.  设计Data 数据模型( 玩家模型 &amp;&amp; Room 模型) <br/>
4.  完成flow <br/>
5.  设置client 的消息协议, 再次调用cmake build, 生成protobuf 处理文件, 并完成client_handler.cc 与 flow_cmd.cc <br/>
6.  根据状态图设计 Snapshot, 并完成table_sink.cc <br/>

<!--listend-->

```mermaid
flowchart TD
    A[游戏规则] --> B[业务事件梳理]
    B --> C[总业务流程图]
    C --> D[提取业务函数]
    D --> H[二级业务流程图]
    H --> I[细化内部函数]
    I --> J

    C -.-> E[梳理状态图]
    E -.-> F[确定 GameStatus]
    F --> G[约束业务函数]
    G --> J[Flow 实现]
```

