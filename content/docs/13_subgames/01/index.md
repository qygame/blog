+++
title = "斗地主"
draft = false
weight = 0
bookCollapseSection = false
+++

## 流程图 {#流程图}

```mermaid
flowchart TD
    游戏开始 --> 发牌 --> 指定地主 --> if1{有地主}
    if1 -->|no| 发牌
    if1 -->|yes| 出牌 --> if2{游戏结束}
    if2 -->|no| 出牌
    if2 -->|yes| 小局结束

    小局结束 --> Table通知游戏开始 --> 游戏开始
    小局结束 --> Table通知大局结束 --> 大局结束
```

指定地主方式这里采用抢地主模式: <br/>

-   某位玩家叫地主之后, 其他玩家依次获得抢地主机会 <br/>
-   每位玩家只有一次抢地主机会 <br/>
-   有过不叫地主操作的玩家, 不能参与抢地主 <br/>
-   有过叫地主操作的玩家, 不能参与抢地主 <br/>

---


## 状态图 {#状态图}

```C++
enum GameStatus {
  kFree = 0;                // 空闲，等待首局开始
  kGameStart = 1;           // 游戏开始
  kDeal = 2;                // 发牌
  kAssignLandlord = 3;      // 指定地主
  kPlay = 4;                // 出牌
  kXjGameEnd = 5;           // 小局结束
  kDjGameEnd = 6;           // 大局结束
}
```

```mermaid
flowchart TD
    kFree -->|游戏开始| kGameStart
    kGameStart -->|发牌| kDeal
    kDeal -->|发牌结束| kAssignLandlord
    kAssignLandlord -->|指定地主失败| kDeal
    kAssignLandlord -->|指定地主成功| kPlay
    kPlay -->|游戏结束| kXjEnd

    kXjEnd -->|游戏开始| kGameStart
    kXjEnd -->|大局结束| kDjEnd
```

