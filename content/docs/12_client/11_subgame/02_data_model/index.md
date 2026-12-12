+++
title = "数据模型"
draft = false
weight = 2
bookCollapseSection = false
+++

子游戏（SubGame）必须严格遵循以下架构模型进行设计与编码. 各模块应保持明确的职责边界, 通过信号（Signal）和接口调用进行通信, 避免模块之间产生不必要的耦合 <br/>


## 模块概述 {#模块概述}

子游戏由以下五个核心模块组成： <br/>

-   SubGame: 子游戏入口, 负责模块组织与外部交互 <br/>
-   Data: 数据层, 负责维护子游戏的数据状态, 通过信号通知数据变化 <br/>
-   Flow: 逻辑层, 负责业务逻辑 <br/>
-   UI: 表现层, 负责界面展示与用户交互 <br/>
-   MessageHandler: 负责Sub消息协议分发与处理 <br/>

<!--listend-->

```text
                     外部系统
                        │
                        ▼
                    SubGame11
                        │
      ┌─────────────────┼─────────────────┬─────────────────┐
      │                 │                 │                 │
      ▼                 │                 │                 │
MessageHandler   ───►  Flow   ───►       Data              UI
                                          │                 ▲
                                          │                 │
                                          ▼                 │
                                        Signal ─────────────┘
```

---

---


## 数据模型设计 {#数据模型设计}

---


### SubGame {#subgame}

职责： <br/>

-   持有并管理 Data、UI、Flow 三个模块 <br/>
-   负责处理外部系统与子游戏之间的交互 <br/>
-   作为子游戏的统一入口，管理各模块的初始化与生命周期 <br/>

设计约束: <br/>

1.  除了模块之外, 不应该持有任何数据 <br/>

---

---


### Data {#data}

Data 是子游戏数据的唯一权威来源，负责维护: <br/>

-   table数据: 游戏状态, 棋盘, 当前行动方等 <br/>
-   玩家数据: 玩家在游戏过程中产生的数据(不维护玩家信息UserInfo) <br/>

设计约束： <br/>

1.  所有内部数据字段均为私有字段, 使用下划线前缀表达内部访问约定 <br/>
2.  所有数据写入均通过私有setter <br/>
3.  Setter负责校验数据、判断是否发生变化, 只有数据发生实际变化时, 才更新数据并发送信号 <br/>
    并且信号只能在对应 setter 中发送 <br/>
4.  对外提供只读查询接口, 必要时返回副本, 避免外部直接修改内部数据 <br/>
5.  先更新完全部数据, 后发送信号 <br/>
6.  Data 不负责UI展示, 也不执行需要由Flow编排的业务操作 <br/>

<!--listend-->

```text
# 例如，修改当前行动方时：
signal turn_chair_changed(chair: int)

var _turn_chair: int = -1

func _set_turn_chair(chair: int) -> void:
    if _turn_chair == chair:
        return
    _turn_chair = chair
    turn_chair_changed.emit(chair)

func get_turn_chair() -> int:
    return _turn_chair

```

---

---


### Flow {#flow}

Flow 负责处理子游戏流程逻辑 <br/>

设计约束： <br/>

1.  Flow 持有 Data, 不自行维护第二份对局状态 <br/>
2.  Flow 可以拥有自己的数据, 但仅限于流程状态数据. 例如: <br/>
    玩家点击了"悔棋", client向server进行发送悔棋请求. <br/>
    此时Flow可以记录 悔棋正在请求的状态. <br/>
    可以避免重复发送悔棋数据给server <br/>
3.  所有业务操作先进行必要的合法性校验，再调用 Data 更新状态 <br/>
4.  UI 需要查询业务相关信息时，可以调用 Flow 提供的查询接口，由 Flow 转发给 Data <br/>
    但应该尽量减少这部分查询接口 <br/>

---

---


### UI {#ui}

UI 负责显示游戏状态，并接收用户输入 <br/>

设计约束： <br/>

1.  UI 不持有Data <br/>
    Data发送信号的时候, 应该携带足够的数据给UI模块 <br/>
    如果UI确实需要Data数据, 应该通过Flow函数间接调用 <br/>
2.  UI 可以持有临时的表现状态. 例如动画播放状态、悬停预览位置和弹窗显示状态, <br/>
    但不能将这些状态作为对局数据的权威来源 <br/>
3.  UI 通过信号对应的处理函数更新界面 <br/>

---


#### UI 模型 {#ui-模型}

UI 模块可以分拆为 <br/>

```text
ui.gd                        // ui 管理gd
|-- ui_state.gd              // 游戏界面元素
|-- ui_player_action.gd      // 玩家动作
|-- ui_tools.gd              // ui 工具
|-- ui_tools_animation.gd    // ui 动画
```

各模块功能为: <br/>

-   ui.gd: UI 模块的统一管理入口, 负责信号绑定与事件分发, 将 UI 信号映射到 ui_state 或 ui_player_action 对应的处理逻辑 <br/>
-   ui_state: 负责游戏界面元素及其状态管理, 包括界面元素的显示、隐藏、更新等操作 <br/>
-   ui_player_action: 负责玩家交互动作的管理与处理, 包括玩家输入及对应的 UI 交互逻辑 <br/>
-   ui_tools: 提供 UI 模块通用工具函数, 封装可复用的 UI 操作逻辑 <br/>
-   ui_animation: 负责 UI 动画效果，封装动画创建、播放及控制等逻辑 <br/>

<div class="hint">

TODO 继续优化: UI 模块的拆分 <br/>

</div>

---

---


### MessageHandler {#messagehandler}

MessageHandler 负责消息协议的分发与处理 <br/>

设计约束: <br/>

1.  MessageHandler 持有Flow的引用 <br/>
2.  MessageHandler 不持有任何自己的数据 <br/>

<div class="hint">

MessageHandler 的主要作用是解耦 消息协议与Flow. 让Flow可以专注游戏流程本身 <br/>

</div>

---

---


## 文件与节点绑定关系 {#文件与节点绑定关系}

各模块必须按照以下文件命名、类命名及节点绑定关系组织 <br/>

| 模型           | 文件名             | class name       | 绑定节点           |
|--------------|-----------------|------------------|----------------|
| SubGame        | 11.gd              | 不需要           | 子游戏场景根节点下的 11 Node |
| Data           | data.gd            | Data11           | 不需要             |
| Flow           | flow.gd            | Flow11           | 不需要             |
| UI             | ui.gd              | UI11             | 子游戏场景根节点   |
| MessageHandler | message_handler.gd | MessageHandler11 | 不需要             |

---

---


## 核心设计：数据、信号与 UI 操作的映射 {#核心设计-数据-信号与-ui-操作的映射}

`Data 数据模型 -> 信号 -> UI操作` <br/>
这是整个架构中最需要仔细设计的部分. <br/>

设计原则: <br/>

1.  信号的设计应以UI层为主, Data只是实现信号发送 <br/>
    因此, Data中的一个字段变化时, 可能发送多个信号 <br/>
2.  一个信号表达一种清晰的数据变化. 不要让一个信号同时承担多个不相关字段的更新 <br/>
3.  信号参数携带 UI 更新所需的最小信息 <br/>
4.  只发送真实变化 <br/>
5.  批量变更需要明确语义. 比如重置棋盘时使用 \`board_reset\`，而不是逐格发送大量清空信号 <br/>
6.  信号顺序必须明确. 当一次业务操作修改多个字段时, 应定义信号的发送顺序, 避免 UI 暂时显示不一致的状态 <br/>
7.  初始化与增量更新分离. 信号用于通知变化，快照查询用于初始化和恢复界面 <br/>

<div class="hint">

信号的设计应以UI层为主, Data只是实现信号发送. <br/>

把UI的显示变化, 想象成一种特殊类型的数据. 根据特殊数据来设计信号 <br/>

</div>

