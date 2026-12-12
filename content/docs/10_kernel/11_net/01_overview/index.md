+++
title = "概述"
draft = false
weight = 1
bookCollapseSection = false
+++

网络模块主要由以下两个核心组件构成: <br/>

1.  Session: 负责管理单条网络连接 <br/>
2.  Server: 网络服务器 <br/>


## 网络编程模型 {#网络编程模型}

网络模块采用Procator 网络编程模式, 基于Asio 网络库实现异步网络I/O, 由网络模块统一管理Server 和Session 的生命周期及网络事件 <br/>

---


## 线程模式 {#线程模式}

网络模块采用 One Event Loop, Multi Thread 模型: <br/>

-   网络层: 使用一个Event Loop, 由多个工作线程共同处理异步I/O 事件及相关回调 <br/>
-   业务层: 采用单线程模型, 业务逻辑在同一个线程中串行执行 <br/>

通过这种设计, 将网络I/O 的并发处理与业务逻辑执行分离, 既充分利用多线程处理网络事件, 也避免业务层因多线程并发而引入额外的同步复杂度 <br/>

