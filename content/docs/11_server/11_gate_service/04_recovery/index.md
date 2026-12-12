+++
title = "数据恢复"
draft = false
weight = 4
bookCollapseSection = false
+++

状态数据: <br/>

1.  UserSession <br/>

---

GateService 挂掉后造成的影响: <br/>

1.  与该GateService 关联的Client 全部掉线 <br/>

---

拉起新实例后的流程: <br/>

1.  Client 掉线后, 需要重新登录验证, 并分配GateService <br/>
2.  新的GateService 创建新的UserSession: <br/>
    1.  uid, client_session_ 不需要恢复 <br/>
    2.  actor_service_id 不需要恢复, 通过一致性Hash 获取 <br/>
    3.  room_service_id 需要恢复, GateService 需要知道玩家在哪 <br/>

---

结论: <br/>

1.  GateService 数据恢复比较简单, 只需要恢复UserSession.room_service_id. <br/>
    恢复流程: <br/>
    1.  GateService 通知ActorService 有玩家登录 <br/>
    2.  ActorService 中如果User.room_service_id 不为空, 则通知GateService <br/>
    3.  GateService 更新UserSession.room_service_id <br/>

