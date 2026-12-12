+++
title = "TODO 后期整理: Gate"
draft = false
weight = 0
bookCollapseSection = false
+++

## server-gate {#server-gate}

---


### <span class="org-todo todo TODO">TODO</span> server--match {#server-match}

---


#### 设计理念 {#设计理念}

matchSvr负责维护 {uid, score} 排行, <br/>
具体的数据是roomSvr通知的matchSvr <br/>

match没有必要把同排行的人放到一个roomSvr, 因此不需要指定roomSvr <br/>

---


#### 组织架构 {#组织架构}

```text
kind1  --  match-type 1  -- match 1 -- {对应一系列桌子}
                         -- ....
                         -- match N
       --  ....
       --  match-type N
....
kind N
```

---


#### 流程 {#流程}

1.  玩家申请加入某个比赛场match_type, 如果没有空的match, 则创建一个match, 放入玩家 <br/>
    设置其tableid为MATCH_TABLE, 防止进入其他桌子 <br/>
    如果玩家取消比赛, tableid重置为INVALID_TABLE <br/>
    玩家掉线的时候, 如果还在比赛排队状态(tableid为MATCH_TABLE), 则按取消比赛处理 <br/>
2.  当match满足触发条件之后, 开始比赛 <br/>
    matchSvr把玩家分组, 并通知roomSvr创建桌子 <br/>
3.  roomSvr进行游戏, 当table大局结束的时候, 把数据(score)返回给matchSvr <br/>
4.  matchSvr进行排序, 重新分组, 继续通知roomSvr开始游戏 <br/>
5.  循环直至比赛结束为止 <br/>

---


#### 依赖关系 {#依赖关系}

依赖GameSvr, 需要GameSvr提供的GetRoomRule()接口 <br/>

---


#### 缺陷 {#缺陷}

有状态的, 需要后期改为无状态服务器 <br/>

---


#### 配置文件 {#配置文件}

配置文件放在subgames/kinid/kindid.match中 <br/>

---


### <span class="org-todo todo TODO">TODO</span> server--rank {#server-rank}

---


#### 对外接口 {#对外接口}

-   PushRank(ranktype, uid, score) <br/>

---


#### 配置文件 {#配置文件}

**配置文件放在database rank表** <br/>

| id | rank_name | rank_desc | type     | sortid | award | valid |
|----|-----------|-----------|----------|--------|-------|-------|
| 自增 | 名字      | 描述      | 类型(唯一标志) | 优先级 | 奖励  | 是否开启 |

---


#### 定时功能的设计 {#定时功能的设计}

自定义定时操作 <br/>
缺点非常明显, 如果Svr挂了, 那么可能会导致数据错乱 <br/>
所以需要额外考虑svr挂掉的情况 <br/>

---


### server--task {#server-task}

---


#### 对外接口 {#对外接口}

-   PushTask(task_type, uid, score) <br/>

---


#### 流程图 {#流程图}

```text
+--------+
| start  |
+--------+
    |
    |
    v
+--------+  否
| 触发   |------------+
+--------+            |
  是|                 |
    |                 |
    v                 |
+--------+  否        |
|  完成  | -----+     |
+--------+      |     |
    |           |     |
 是 |           |     |
    v           |     |
+--------+      |     |
| updata | <----+     |
+--------+            |
    |                 |
+---v----+            |
| end    | <----------+
+--------+
```

1.  触发条件判断 <br/>
    -   时间start - end范围 <br/>
    -   特定kind, 特定room_level下的任务. <br/>
        比如完成斗地主高级场一次 <br/>
    -   用户身份的限定 <br/>
        比如vip才可完成的任务 <br/>
2.  完成条件的判断 <br/>
    1.  需要先根据周期重置来重置任务完成状况 <br/>
    2.  任务完成状况与task配置中的任务step_all比较, 判断是否完成 <br/>
3.  update <br/>
    更新任务完成状况 <br/>

---


#### 配置文件 &amp;&amp; 中间状态 {#配置文件-and-and-中间状态}

**配置文件放到database task表** <br/>

| 名称 | 描述 | 类型 | 优先级   | 开始时间   | 结束时间 | 重置周期     | 其他触发限制 | 总步数   | 奖励配置 |
|----|----|----|-------|--------|------|----------|--------|-------|------|
| name | desc | type | priority | start_time | end_time | reset_period | on_xml | step_all | award |

type解释, <br/>
斗地主初级场1次, 斗地主初级场2次, 斗地主初级场3次 <br/>
那么他们的type可以一致, 并设置priority分别为1,2,3 <br/>
这样就可以认为这三个任务是阶段性任务. 先完成斗地主初级场1次后, 才会显示斗地主初级场2次; <br/>
完成斗地主初级场2次后,才会显示斗地主初级场3次. 形成一个阶段 <br/>

所以type相同, 认为是同一种类型任务(触发流程, 完成流程都一致), 而priority可以区分其阶段. <br/>

**中间状态放到redis task_status\_$uid_$taskid表** <br/>

| uid | 任务id | 当前步数     | 任务完成时间 | 任务状态 |
|-----|------|----------|--------|------|
| uid | taskid | step_current | time   | status |

time应该是任务完成的时间. 昨天完成的时间, 到了今天也会重置 <br/>
status 0 未完成, 1完成未领奖, 2完成已领奖 <br/>

---


#### 任务类的设计 {#任务类的设计}

1.  Task <br/>
    -   tagTask 任务配置的数据结构 <br/>
    -   触发逻辑判断 task::bOn(...) 入参可能较多 <br/>
    -   完成逻辑判断 task::bComplete(tagTaskStatus) <br/>
2.  TaskManager <br/>
    -   map&lt;taskid, Task&gt; <br/>
    -   更新逻辑 TaskManager::updata() <br/>
    -   获取不同mtype(或sub_type)的任务 <br/>
    -   增加, 删除任务 <br/>

