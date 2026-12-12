+++
title = "日志模块"
draft = false
weight = 12
bookCollapseSection = false
+++

基于 spdlog 实现统一日志管理, 采用多Logger 架构, 所有Logger 均使用异步模式运行. <br/>

-   异步日志: 所有Logger 均采用异步模式, 避免日志I/O 阻塞业务线程 <br/>
-   多Logger 管理: 支持创建和管理多个独立的Logger, 各Logger 通过唯一名称进行标识 <br/>
-   内置Logger: libqykernel 内部默认使用名称为 kernel 的Logger <br/>
-   对外接口: 提供CreateLogger(logger_name, level) 接口, 供外部模块创建和获取Logger 实例 <br/>

