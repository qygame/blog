+++
title = "概述"
draft = false
weight = 1
bookCollapseSection = false
+++

## 目标 {#目标}

封装底层库, 对上层模块提供统一接口. 实现上层模块与底层库的分离 <br/>

| 功能  | 封装的库 | 对外接口              |
|-----|------|-------------------|
| 网络模块 | asio   | interface.h, kernel.h |
| 日志模块 | spdlog | log.h                 |
| RPC框架 |        | rpc.h                 |

