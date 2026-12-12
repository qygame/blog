+++
title = "TODO 重写: redis"
draft = false
weight = 0
bookCollapseSection = false
+++

redis <br/>

<!--more-->


## redis old {#redis-old}

---


### 已使用字段 {#已使用字段}

| 含义    | key                       | val                   | val_type_in_redis | 场景                                        | 备注  |
|-------|---------------------------|-----------------------|-------------------|-------------------------------------------|-----|
| 玩家信息 | player_$uid               | tagUserInfo           | string            | 数据库与svr缓存                             | 暂时未使用 |
| 排行榜  | rank_$rankid              | zset&lt;uid,score&gt; | ordered_set       | rank data                                   |       |
| 排行榜过期时间 | rank_$rankid_expire       | int64_t               | string            |                                             | 毫秒  |
| 玩家任务状态 | task_status\_$uid_$taskid | tagTaskstatus         | string            | task data                                   |       |
| uggr索引 | gate_$uid                 | gatesvr_id            | string            | uid在哪个gateSvr                            | 不含机器人 |
|         |                           |                       |                   | 玩家在多个gateSvr重复登陆时候, 校验         | 暂时未使用 |
| uggr索引 | room_$uid                 | roomsvr_id            | string            | uid在哪个roomSvr                            | 不含机器人 |
|         |                           |                       |                   | 只在uid登陆gate时候, gate用来记录map&lt;uid, room&gt; |       |
|         |                           |                       |                   | 后续map&lt;uid, room&gt; 通过roomSvr主动通知gate |       |
| 已用桌子号 | tableid_$tableid          | $severid              | string            | gateSvr用来查询tableid在哪个server上面      |       |

---


### 已使用lock字段 {#已使用lock字段}

| 含义  | key               | 备注 |
|-----|-------------------|----|
| 玩家信息锁 | lock_player\_$uid |    |

---


## <span class="org-todo todo TODO">TODO</span> server--redis {#server-redis}

redis 控制服务 <br/>

1.  初始化redis <br/>
2.  redis中机器人对回收等 <br/>

---


## redis new {#redis-new}

---


### 已使用字段 {#已使用字段}

| 含义  | key              | val      | val_type_in_redis | 场景                          | 备注 |
|-----|------------------|----------|-------------------|-----------------------------|----|
| 已用桌子号 | tableid_$tableid | $severid | string            | gateSvr用来查询tableid在哪个server上面 |    |

