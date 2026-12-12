+++
title = "界面椅子号"
draft = false
weight = 3
bookCollapseSection = false
+++

在子游戏中，需要区分两种椅子编号: <br/>

-   正常椅子号 Chair <br/>
    Server 下发的原始椅子编号, 作为游戏逻辑中的统一标识. <br/>
    也是Message Handler, Flow, Data中使用的chair <br/>
-   UI Chair <br/>
    UI 根据本地玩家视角转换后的椅子编号，用于确定玩家在界面上的显示位置 <br/>

无论本地玩家在Server中分配到哪个Chair, 在自己的UI界面中, 始终显示在 player_node_0 <br/>

为了保证不同玩家的界面视角一致，必须进行 Chair 与 UI Chair 之间的转换 <br/>

---

`已知条件` <br/>

1.  Server下发的Chair 从0开始编号 <br/>
2.  UI 按照顺时针方向排列玩家节点 <br/>
    player_node_0, player_node_1, player_node_2 ... 按顺时针方向递增 <br/>
3.  UI中玩家节点的数量为 N <br/>

---

`转换公式` <br/>

```text
ui_chair = (chair - my_chair + N) mod N

chair = (ui_chair + my_chair) mod N
```

