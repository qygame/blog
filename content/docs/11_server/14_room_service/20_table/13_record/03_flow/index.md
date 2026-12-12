+++
title = "内部实现流程"
draft = false
weight = 3
bookCollapseSection = false
+++

## 对外接口 {#对外接口}

游戏记录模块 `SubRecord` 对外提供的接口有: <br/>

1.  XjRecord(), 小局游戏记录 <br/>
2.  DjRecord(), 大局游戏记录 <br/>

---

---


## 小局游戏记录 {#小局游戏记录}

```mermaid
flowchart TD
    if1{第一局游戏}
    if1 -->|yes| TableDjRecord --> PlayerGameRecord --> TableXjRecord
    if1 -->|no| TableXjRecord

    TableXjRecord --> TableXjRecord.players
```

<div class="hint">

这里的 TableDjRecord 只是记录了桌子数据, 没有记录 TableDjRecord.players <br/>

</div>

---


## 大局游戏记录 {#大局游戏记录}

1.  写入TableDjRecord.players <br/>

