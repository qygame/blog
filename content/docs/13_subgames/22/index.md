+++
title = "保定牌九"
draft = false
weight = 0
bookCollapseSection = false
+++

## 流程图 {#流程图}

```mermaid
flowchart TD
    Start  --> if1{当前局数>4}
    if1 -->|no| 抢庄 --> 下注 --> 发牌 --> 摊牌 --> 结算 --> if2{是否大局结束}
    if1 -->|yes| if3{切锅}

    if3 -->|yes| 结算
    if3 -->|no| 抢庄

    if2 -->|yes| End
    if2 -->|no| 抢庄
```

