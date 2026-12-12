+++
title = "代码生成"
draft = false
weight = 3
bookCollapseSection = false
+++

## 自动生成 {#自动生成}

Proto 文件本质上是Service 接口的协议定义. 根据接口的使用场景, Service 接口分为两类: <br/>

1.  Client Message: Client 与 Service 之间的消息接口 <br/>
2.  Other Service API: Service 和其他Service 之间的API 接口 <br/>

两类接口分别对应独立的Proto 文件, 保持接口定义与协议文件的一一对应关系. <br/>
以Gate Service 为例: <br/>

| Service 接口      | Proto文件          |
|-----------------|------------------|
| Client Message    | gate.proto         |
| Other Service API | gate_service.proto |

---

---


## Client Message {#client-message}

自动生成目标: <br/>

| 文件             | 作用         | 使用对象 |
|----------------|------------|------|
| client_handler.h | Sub 接口的声明 | Service |
| cmd_sender.h     | Cmd 接口的声明和定义 | Service |

设计目的: <br/>

1.  Handler <br/>
    -   自动维护 `消息协议` 与 `处理函数` 之间的映射关系 <br/>
    -   自动解析目标Message, 并将其传递给对应的处理函数 <br/>
2.  Sender <br/>
    -   自动维护 {main_command, sub_command, proto message} 之间的对应关系 <br/>
    -   封装消息构造和发送过程, 简化Cmd 消息的调用流程 <br/>

---

---


## Service API {#service-api}

根据调用方式, 分为Loacl API 和 Remote API, 具体参考[Service调用模型]({{< relref "04_service_call#调用模型" >}}). <br/>
自动生成目标: <br/>

|                    |                                     |         |
|--------------------|-------------------------------------|---------|
| 文件               | 作用                                | 使用对象 |
| api_local.h        | 本地API 接口声明                    | Service |
| api_remote.h       | 远程API 接口声明                    | Service |
| api_remote.cc      | 远程API 接口定义                    | Service |
| service_handler.cc | 绑定本地API 对外接口与ApiLocal      | Service |
|                    | 绑定Client Message 对外接口与ClientHandler | Service |
| endpoint.h         | Service 对外调用入口                | Caller  |
| endpoint_local.h   | LocalEndpoint 的声明和定义          | Caller  |
| endpoint_remote.h  | RemoteEndpoint 的声明和定义         | Caller  |

设计目的: <br/>

1.  api_local, api_remote <br/>
    自动维护 `API 消息协议` 与 `处理函数` 之间的映射 <br/>
2.  service_handler <br/>
    -   自动建立Service `对外接口` 与 `具体实现` 直接的绑定关系 <br/>
    -   统一管理本地API 接口和Client Message 的处理入口 <br/>
3.  endpoint <br/>
    -   解耦Caller 与 Service, Caller 无需关系目标Service 的具体实现 <br/>
    -   提供统一的Service 调用入口 <br/>
    -   在编译期进行API 接口静态检查, 确保调用的API 接口存在(仅适用于Service API) <br/>

---

---


## 设计说明 {#设计说明}

为了保证Proto 接口定义与处理函数之间的一一对应关系, 处理函数采用class 成员函数的方式声明. <br/>
这样可以利用编译和链接阶段的检查机制, 自动发现接口实现问题, 而不必等到运行时才暴露. <br/>
具体解决以下问题: <br/>

1.  缺少实现: Proto 中定义了接口, 但没有对应的处理函数 <br/>
2.  过时实现: Proto 中已经删除接口, 但代码中仍然保留对应的处理函数 <br/>
3.  接口不匹配: 处理函数的声明与Proto 定义的接口不一致 <br/>

通过上述约束, 使Proto 成为Service 接口定义的唯一依据, 减少接口定义与代码实现不一致的问题. <br/>

