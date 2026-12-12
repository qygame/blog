+++
title = "桌子游戏流程"
draft = false
weight = 1
bookCollapseSection = false
+++

## 总流程 {#总流程}

```mermaid
flowchart TD
    subgraph Table
        A[游戏开始]
        B[小局结束]
        C[大局结束]
        if1{大局结束检测}
    end

    subgraph 子游戏
        D[游戏开始]
        E[小局结束]
        F[大局结束]
    end

    A --> D --> E --> B
    B --> if1
    if1 -->|yes| C --> F
    if1 -->|no| A
```

---

---


## Table游戏开始 {#table游戏开始}

```mermaid
flowchart TD
    游戏开始 --> 桌子状态校验 --> 开始录像 --> 设置玩家状态kPlaying --> 扣除门票 --> 通知子游戏
```

---

---


## Table小局结束 {#table小局结束}

```mermaid
flowchart TD
    小局结束 --> 桌子状态校验 --> 写入小局游戏记录 --> 写入录像 --> 通知ActorService --> if1{子游戏通知大局结束}
    if1 -->|yes| 大局结束
    if1 -->|no| if2{大局结束局数检测}
    if2 -->|yes| 大局结束
    if2 -->|no| 设置玩家状态kReady --> 玩家离开检测 --> 玩家资格检测 --> if3{大局结束玩家检测}
    if3 -->|yes| 大局结束
    if3 -->|no| Try游戏开始
```

---

---


## Table大局结束 {#table大局结束}

```mermaid
flowchart TD
    大局结束 --> 通知子游戏大局结束 --> 写入大局游戏记录 --> 清空桌子所有定时器 --> 通知TableManager删除桌子
```

