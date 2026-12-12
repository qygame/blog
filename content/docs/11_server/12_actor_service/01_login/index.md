+++
title = "登录模块"
draft = false
weight = 1
bookCollapseSection = false
+++

登陆模块 重点处理: <br/>

1.  重复登陆 <br/>
2.  断线重连 <br/>


## 处理流程 {#处理流程}

在UserManager中查询用户, 并按以下逻辑处理. <br/>

1.  用户不存在: 创建新的User对象, 并插入UserManager <br/>
2.  用户已存在: <br/>
    -   如果User中的 `gate_service` 与新的 `gate_service` 不同, <br/>
        则通知旧玩家下线; 并更新User中的 `gate_service` <br/>
    -   如果User中的 `room_service` 不为空, 则设置断线重连标志 <br/>

