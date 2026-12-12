+++
title = "玩家状态与生命周期"
draft = false
weight = 1
bookCollapseSection = false
+++

## 状态定义 {#状态定义}

```C++
// 用户游戏状态
enum UserGameStatus {
  kFree       = 0,   // 空闲
  kSit        = 1,   // 坐下
  kStandUp    = 2,   // 站立(旁观)
  kReady      = 3,   // 准备状态
  kPlaying    = 4,   // 游戏中
}
```

-   kFree 空闲状态 <br/>
    玩家创建后的默认状态, 等待加入桌子 <br/>
-   kSit 坐下状态 <br/>
    玩家坐在了桌子的椅子上 <br/>
-   kStandUp 站立状态/旁观状态 <br/>
    玩家站在桌子旁边 <br/>
-   kReady 准备状态 <br/>
-   kPlaying 游戏状态, 玩家正在进行某一小局 <br/>

---

---


## 状态流转 {#状态流转}

`玩家动作` 和 `游戏流程` 引发的玩家状态切换 <br/>

```mermaid
flowchart TD
    kFree -->|Enter| kStandUp
    kFree -->|Sit| kSit

    kStandUp -->|Sit| kSit
    kSit -->|StandUp| kStandUp

    kSit -->|Ready| kReady
    kReady -->|CancelReady| kSit

    kReady -->|游戏开始| kPlaying

    kPlaying -->|小局结束| kReady

    kStandUp -->|Leave| 销毁
    kSit -->|Leave| 销毁
    kReady -->|Leave| 销毁
```

---

---


## 生命周期 {#生命周期}

1.  创建: 加入桌子时候创建玩家 <br/>
2.  销毁: 满足任意以下条件销毁玩家 <br/>
    1.  玩家离开桌子 <br/>
    2.  桌子销毁的时候, 销毁桌子上所有玩家 <br/>

满足任意以下条件, 玩家离开桌子: <br/>

1.  client主动调用离开桌子 <br/>
2.  玩家离线状态, 且桌子处于kFree 或kXjEnd, 且是百人房 <br/>

<div class="hint">

离开桌子条件2中, 受到两个状态影响: 玩家离线状态、桌子kFree/kXjEnd状态. <br/>
所以在设置玩家离线状态、设置桌子kXjEnd 状态的事件(动作)中, 都应该检测是否满足条件 <br/>

</div>

---

---


## 设计约束 {#设计约束}

1.  玩家对象的生命周期依附于所属桌子. 桌子销毁的时候, 桌子上的所有玩家也会被销毁 <br/>

