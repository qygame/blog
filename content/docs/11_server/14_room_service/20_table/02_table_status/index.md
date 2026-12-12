+++
title = "桌子状态与生命周期"
draft = false
weight = 2
bookCollapseSection = false
+++

## 状态定义 {#状态定义}

```C++
enum TableStatus {
  kFree = 0,       // 空闲
  kInProgress = 1, // 游戏中
  kXjEnd = 2,      // 小局结束
  kDjEnd = 3,      // 大局结束
};
```

RoomService 中的Table 负责的流程为 游戏开始 - 小局结束 - 大局结束 <br/>

-   kFree 空闲状态 <br/>
    桌子创建后的默认状态, 等待游戏开始 <br/>
-   kInProgress 游戏中 <br/>
    游戏开始后进入此状态, 表示当前游戏正在进行 <br/>
-   kXjEnd 小局结束状态 <br/>
    当前小局结束后进入此状态 <br/>
-   kDjEnd 大局结束状态 <br/>
    桌子的终态, 表示整个游戏生命周期结束, 桌子等待RoomService 清理和销毁 <br/>

---


## 状态流转 {#状态流转}

`游戏流程` 引发的桌子状态切换 <br/>

```mermaid
flowchart TD
    kFree -->|游戏开始| kInProgress
    kFree -->|超时未开始| kDjEnd

    kInProgress -->|小局结束| kXjEnd

    kXjEnd -->|游戏开始| kInProgress
    kXjEnd -->|大局结束| kDjEnd
```

-   游戏开始 <br/>
    游戏开始条件由具体子游戏决定. 不同游戏的开始条件可以归纳为: <br/>
    1.  人满开始: 桌子达到规定人数后自动开始 <br/>
    2.  全部准备开始: 所有满足条件的玩家准备完成后开始 <br/>
    3.  百人房开始: 不依赖玩家状态, 由子游戏按照自身游戏流程开始 <br/>
-   超时未开始 <br/>
-   小局结束 <br/>
    小局结束条件由具体子游戏决定 <br/>
-   大局结束 <br/>

---

---


## 生命周期 {#生命周期}

1.  创建: UserManager 中创建房间(桌子) <br/>
2.  销毁: 当调用大局结束的时候, 销毁桌子 <br/>

满足任意以下条件, 大局结束: <br/>

1.  子游戏主动判定大局结束 <br/>
2.  当前游戏局数等于 `房间规则` 中的总游戏局数 <br/>
3.  非百人房, 桌子没有在线玩家, 且桌子处于kFree 或kXjEnd 状态 <br/>

<div class="hint">

大局结束条件3中, 受到两个状态影响: 玩家离线状态、桌子kFree/kXjEnd状态. <br/>
所以在设置玩家离线状态、设置桌子kXjEnd 状态的事件(动作)中, 都应该检测是否满足条件 <br/>

</div>

---

---


## 设计约束 {#设计约束}

1.  kDjEnd 是桌子的终态, 不允许再发生其他业务状态切换 <br/>
2.  kDjEnd 状态下禁止玩家执行任何桌子操作 <br/>

