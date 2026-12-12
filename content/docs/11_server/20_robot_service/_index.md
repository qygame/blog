+++
title = "RobotService"
draft = false
weight = 20
bookCollapseSection = true
+++

RobotService 是独立的机器人管理服务, 负责机器人的创建、初始化、分配、运行时管理与回收，为各 RoomService 提供统一的机器人资源管理能力 <br/>

<div class="hint">

1.  RobotService 只负责机器人资源管理, 不负责机器人何时进入 Table、需要多少机器人等业务调度决策. <br/>
    这些调度由Table 的机器人调度模块负责 <br/>

2.  RobotService 不负责具体的机器人策略实现. <br/>
    机器人策略由各子游戏模块独立实现 <br/>

</div>

