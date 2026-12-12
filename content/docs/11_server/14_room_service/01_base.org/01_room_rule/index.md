+++
title = "房间规则"
draft = false
weight = 1
bookCollapseSection = false
+++

## 房间规则 {#房间规则}

```text
游戏规则
├── 静态规则
│   └── 写死在游戏代码里的规则
│       例如：斗地主必须有地主、发牌方式、牌型定义等
│
└── 动态规则 = RoomRule
    ├── RoomRuleCommon
    │   └── 所有游戏/房间通用
    │       例如：人数、局数、房间类型等
    │
    └── SubRoomRule
        └── 子游戏自己的可配置规则
            例如：斗地主是否允许某种玩法、几人斗地主
```

<div class="hint">

静态规则与动态规则只是大约分类, 根据运营随时切换. <br/>

</div>

