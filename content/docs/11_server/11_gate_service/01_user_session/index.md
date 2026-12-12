+++
title = "玩家接入管理"
draft = false
weight = 1
bookCollapseSection = false
+++

玩家管理 `user_manager` 通过管理 `UserSession` 完成对玩家的管理. <br/>

UserSession 是玩家在GateService 中的数据抽象, 主要用来: <br/>

1.  维护用户与各 Service 之间的关联关系 <br/>

