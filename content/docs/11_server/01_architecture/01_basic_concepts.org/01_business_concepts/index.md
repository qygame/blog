+++
title = "业务设计中基础概念"
draft = false
weight = 1
bookCollapseSection = false
+++

## 基础概念 {#基础概念}

1.  `module`: 独立的业务单元 <br/>
    拥有清晰的业务边界, 负责业务规则, 状态管理和领域逻辑 <br/>
2.  `service`: 业务请求处理对象 <br/>
    负责接受请求, 协议适配, 参数校验, 调用业务模块, 组织响应 <br/>
    依赖一个或多个 `module` <br/>
3.  `Endpoint`: Service 的访问入口 <br/>
    负责把请求分发到对应的Service <br/>
4.  `executor`: 负责消息队列管理, 任务调度 <br/>

---

---


## 代码组织目录 {#代码组织目录}

代码应该按照 service - module 的层级进行设计. 例如src 目录应该为: <br/>

```text
|-- common                  //
|   |-- runtime             // runtime基础设施
|   |   |-- service_manager //
|   |   |-- endpoint        //
|   |   |-- executor        //
|-- service                 //
|   |-- room                // room service
|   |   |-- module          //
|   |   |   |-- config      // config module
|   |   |   `-- table       // table module
|   |   `-- tools           //
|   `-- actor               // actor service
`-- CMakeLists.txt          //
```

