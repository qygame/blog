+++
title = "数据模型"
draft = false
weight = 2
bookCollapseSection = false
+++

子游戏SubGame 必须严格遵循以下架构模型进行设计与编码, 各模块应保持明确的职责边界. <br/>


## 模型概述 {#模型概述}

子游戏由以下四个核心模块组成： <br/>

-   TableSink: 子游戏入口, 负责模块组织与外部交互 <br/>
-   Data: 数据层, 负责维护子游戏的数据状态 <br/>
-   Flow: 逻辑层, 负责业务逻辑 <br/>
-   MessageHandler: 负责Sub消息协议分发与处理 <br/>

<!--listend-->

```text
                   room::Table
                        │
                        ▼
                    TableSink
                        │
      ┌─────────────────┼─────────────────┬
      │                 │                 │
      ▼                 │                 │
MessageHandler   ───►  Flow   ───►       Data
```

---


## 数据模型设计 {#数据模型设计}

---


### TableSink {#tablesink}

继承ITableSink, 是子游戏桌子的入口. 持有并管理 Data, Flow, MessageHandler 三个模块 <br/>

设计约束: <br/>

1.  除了模块之外, 不应该持有任何数据 <br/>

---


### Data {#data}

Data 是子游戏数据的唯一权威来源, 负责维护: <br/>

-   table数据: 游戏状态, 棋盘, 当前行动方等 <br/>
-   玩家数据: 玩家在游戏过程中产生的数据(不维护玩家信息UserInfo) <br/>

设计约束： <br/>

1.  所有内部数据字段均为私有字段 <br/>
2.  所有数据修改均通过Setter, 并由Settler 校验数据合法性 <br/>
3.  对外提供只读查询接口, 必要时返回副本, 避免外部直接修改内部数据 <br/>
    例如, 修改当前行动方时: <br/>
    ```C++
    // public:
    void set_turn_chair(int chair) {
      if (chair > 100) return;
      turn_chair_ = chair;
    }
    
    void turn_chair() {
      return turn_chair_;
    }
    
    // private:
    int turn_chair_  = -1
    ```

---

---


### Flow {#flow}

Flow 负责实现子游戏的完整业务流程, 是游戏业务逻辑的唯一执行入口 <br/>
Flow 的设计应以业务流程图为依据 <br/>

设计约束： <br/>

1.  Flow 持有 Data 的引用, 不自行维护第二份对局状态 <br/>
2.  所有业务操作先进行必要的合法性校验 <br/>

<div class="hint">

Flow 实际包含两部分逻辑: <br/>

1.  流程逻辑, 比如GameStart() -&gt; Deal() -&gt; Play() <br/>
    这部分逻辑不包含业务的具体实现, 而是流程的梳理 <br/>
2.  具体业务逻辑, 比如Deal() 中真正处理发牌的逻辑 <br/>

</div>

---

---


### MessageHandler {#messagehandler}

MessageHandler 负责消息协议的分发与处理, 继承子游戏消息协议中的 sub_handler <br/>

设计约束: <br/>

1.  MessageHandler 持有Flow的引用 <br/>
2.  MessageHandler 不持有任何自己的数据 <br/>

<div class="hint">

MessageHandler 的主要作用是解耦 `消息协议` 与 `Flow`. 让Flow 可以专注游戏流程本身 <br/>

</div>

---


## 模型文件 {#模型文件}

| 模型           | 文件名                    | 说明                     |
|--------------|------------------------|------------------------|
| TableSink      | table_sink.h              | 自动生成                 |
|                | table_sink.cc             | Sanpshot 逻辑            |
| Data           | data.h                    |                          |
|                | data.cc                   |                          |
| Flow           | flow_base.h, flow_base.cc | 自动生成, 完成Flow 的流程逻辑 |
|                | flow.h                    | 继承flow_base, 完成Flow 业务逻辑 |
|                | flow.cc                   | 实现Flow 业务逻辑        |
|                | flow_cmd.cc               | 实现消息协议中的Cmd 发送函数 |
| MessageHandler | client_handler.h          | 自动生成                 |
|                | client_handler.cc         |                          |

---


## 核心设计: flow {#核心设计-flow}

Flow 的设计以游戏业务流程为依据, 通过状态图和业务流程图共同描述游戏逻辑. <br/>

1.  状态图: 描述游戏的生命周期、游戏状态以及状态转换条件 <br/>
2.  业务流程图: 描述业务事件触发后, Flow 的执行步骤、判断分支、数据变更以及流程结束条件 <br/>

