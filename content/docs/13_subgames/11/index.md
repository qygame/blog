+++
title = "五子棋"
draft = false
weight = 0
bookCollapseSection = false
+++

## 流程图 {#流程图}

```mermaid
flowchart TD
    游戏开始  --> 设置黑白身份 --> 落子 --> if1{游戏结束}
    if1 -->|yes| 小局结束
    if1 -->|no| 落子

    小局结束 --> Table通知游戏开始 --> 游戏开始
    小局结束 --> Table通知大局结束 --> 大局结束
```

---


## 状态图 {#状态图}

```C++
enum GameStatus {
  kFree       = 0; // 空闲，等待首局开始
  kPreparing  = 1; // 游戏初始化
  kInProgress = 2; // 游戏中
  kXjEnd      = 3; // 小局结束
  kDjEnd      = 4; // 大局结束
}
```

```mermaid
flowchart TD
    kFree -->|游戏开始| kPreparing
    kPreparing -->|初始化完成| kInProgress
    kInProgress -->|小局结束| kXjEnd
    kXjEnd -->|游戏开始| kPreparing
    kXjEnd -->|大局结束| kDjEnd
```

