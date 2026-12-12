+++
title = "RoomManagerService"
draft = false
weight = 13
bookCollapseSection = false
+++

`RoomManagerService` 负责RoomService集群及调度 <br/>

<div class="hint">

不直接参与 Room、Table 和玩家的实际管理 <br/>

</div>

---

职责: <br/>

1.  房间配置管理 <br/>
    负责统一管理所有 Room 配置信息, 并向 Client 提供配置数据. <br/>
    1.  Client 登录成功后, 下发所有Room 配置 <br/>
    2.  支持Client 主动拉取Room 配置 (TODO 暂定) <br/>
    3.  负责 Room 配置的加载、管理及更新 (TODO 暂定, Room 配置后续再处理) <br/>

2.  RoomService 集群管理 <br/>
    负责 RoomService 集群的注册、状态维护及负载管理 <br/>

3.  RoomService 调度 <br/>
    根据 RoomService 的运行状态、负载情况及房间配置, 负责房间请求的调度与路由 <br/>
    1.  创建房间 <br/>
    2.  加入房间 <br/>

