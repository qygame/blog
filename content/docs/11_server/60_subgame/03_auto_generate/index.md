+++
title = "代码生成"
draft = false
weight = 3
bookCollapseSection = false
+++

子游戏相关的代码生成有以下三个部分: <br/>

1.  Proto自动生成: 具体参考[Proto自动生成]({{< relref "03_proto_auto_generate#client-message" >}}) <br/>
2.  子游戏模板: 提供所有子游戏通用的基础代码模板, 统一子游戏的代码结构和实现规范 <br/>
3.  FlowBase 自动生成: 根据流程节点定义(_node.cc) 自动生成FlowBase, 避免手动维护Flow 流程逻辑 <br/>


## 子游戏模板 {#子游戏模板}

子游戏模板是所有子游戏通用的基础代码实现, 基于子游戏模型提供统一的代码结构和基础功能. <br/>
主要作用: <br/>

1.  减少重复编码: 提供通用的基础代码, 开发者只需关注具体游戏业务逻辑 <br/>
2.  统一代码规范: 通过固定的目录结构和代码模板, 规范子游戏的实现方式, 保证各子游戏遵循统一的开发约定. <br/>

---


### 模板生成 {#模板生成}

在src/subgame/CMakeLists.txt中添加子游戏目标后, 执行CMake Configure, 即可自动生成对应的子游戏模版. <br/>
例如, 添加子游戏11后, 会自动生成以下目录结构: <br/>

```text
|-- auto_generated           // 自动生成的文件, 每次编译都重新生成
|   |-- client_handler.h     // 子游戏桌子
|   |-- cmd_sender.h         //
|   |-- logger.h             //
|   `-- table_sink.h         //
|-- conf                     // 配置文件
|   |-- fk.toml              //
|   `-- gold.1.toml          //
|-- proto                    //
|   |-- constant.proto       // 与client 约定的常量定义
|   |-- msg.proto            // 与client 约定的消息协议
|   `-- sub_room_rule.proto  // 子游戏房间规则
|-- client_handler.cc        //
|-- constant.h               // server 自身使用的常量定义
|-- data.cc                  // 数据模型
|-- data.h                   //
|-- flow.cc                  // 流程模型
|-- flow.h                   //
|-- flow_cmd.cc              // 流程模型中Cmd消息协议发送函数
`-- table_sink.cc            //
```

---


### 文件生成规则 {#文件生成规则}

-   auto_generated 目录下的文件属于自动生成文件, 每次编译都会重新生成, 不应手动修改 <br/>
-   其他目录和文件属于基础模板, 仅在文件不存在时生成. 生成后根据具体游戏需求进行修改 <br/>

---


## FlowBase 自动生成 {#flowbase-自动生成}

FlowBase 根据子游戏的流程节点定义自动生成. 当子游戏目录下存在 \_node.cc 文件时, 构建系统会根据该文件自动生成对应的FlowBase 实现. <br/>
主要作用: <br/>

1.  减少重复编码: 将流程逻辑的通用实现交给生成器处理, 避免人为维护重复的流程判断、状态切换和定时器逻辑 <br/>
2.  统一代码规范: 通过统一的节点定义和代码生成规则, 规范流程函数的命名及实现方式 <br/>
3.  降低维护成本: 流程调整只需修改节点定义, 不需要手动同步维护FlowBase 中的通用逻辑 <br/>

---


### 流程节点定义 {#流程节点定义}

\_node.cc 使用C++ 描述流程图中的业务节点及节点之间的关系. <br/>
考虑到子游戏的流程逻辑通常比较简单, 因此Node 采用轻量级设计, 只描述流程生成所需的基本信息. 当出现新的业务需求时, 再扩展Node 的定义. <br/>

```C++
struct Node {
  std::string function;                         // 节点对应的函数名
  std::vector<std::string> require_game_status; // 允许进入该节点的前置GameStatus
  bool cmd_function = false;                    // 是否发送对应的Cmd 消息给client
  bool wait_timer = false;                      // 是否等待定时器后进入下一个节点
};
```

---


### 节点定义示例 {#节点定义示例}

以斗地主为例, \_node.cc 定义如下: <br/>

```C++
int kindid = 1;
FlowNodes flow_nodes = {
  {"GameStart", {"kFree", "kXjGameEnd"}, true, true},
  {"Deal", {"kGameStart", "kAssignLandlord"}, true, true},
  {"AssignLandlord", {"kDeal"}, true, false},
  {"Play", {"kAssignLandlord"}, true, false},
  {"XjGameEnd", {"kPlay"}, true, true},
  {"DjGameEnd", {"kXjGameEnd"}, true, false},
};
```

---


### 生成代码示例 {#生成代码示例}

生成器根据 \_node.cc 中的节点定义, 自动生成FlowBase 的流程函数. <br/>
例如, GameStart 节点会生成以下代码: <br/>

```C++
void FlowBase::GameStart() {
  auto status = data_.game_status();
  if(status != proto::GameStatus::kFree && status != proto::GameStatus::kXjGameEnd) {
    ERROR("GameStart game_status mismatch, expected=[kFree, kXjGameEnd], actual={}", proto::GameStatus_Name(status));
    return;
  }
  data_.set_game_status(proto::GameStatus::kGameStart);

  data_.RoundReset();
  CmdGameStart();
  game_start_wait_timer_->Start(-1, proto::Timer::kGameStartWaitTime, [this]() {
    if (data_.game_status() != proto::GameStatus::kGameStart) return;
    Deal();
  });
}
```

---


## 后续计划 {#后续计划}

1.  Snapshot 数据定义自动生成: 根据数据模型自动生成Snapshot 相关的数据定义 <br/>

