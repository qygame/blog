+++
title = "Service 模型"
draft = false
weight = 2
bookCollapseSection = false
+++

## 模型 {#模型}

Service 可以被视为一个黑盒, 它接收外部输入, 根据内部业务逻辑进行处理, 并产生相应的输出 <br/>

```mermaid
flowchart LR
    A["Input"] --> B["Service<br/>(Black Box)"]
    B --> C["Output"]
    style B fill:#333,stroke:#666,color:#fff,stroke-width:2px
```

从外部视角来看, Service 不需要暴露内部实现细节, 只需要定义清晰的输入接口和输出语义 <br/>

---

---


## 输入来源 {#输入来源}

Service 的输入主要分为两类: <br/>

1.  Client Message: 来自Client 的请求消息 <br/>
2.  Other Services: 来自其他Service 的API 调用 <br/>

两类输入在调用方式上有所不同: <br/>

| 输入来源      | 调用方式    | 说明                     |
|-----------|---------|------------------------|
| Client        | Remote Call | Client 始终通过网络与Service 通信 |
| Other Service | Local Call  | 同进程内, 通过内存直接调用 |
| Other Service | Remote Call | 跨进程, 通过网络进行RPC 调用 |

---

---


## Client 输入处理 {#client-输入处理}

service 收到的Client 消息, 都是Routed 之后的. <br/>
Service 通过 `HandleRoutedClientMessage()` 接收Routed Client Message,  并交给 `ClientHandler` 处理 <br/>

<div class="hint">

Routed: 在client原始消息之上, 拼接路由信息 <br/>

</div>

---

---


## API 输入处理 {#api-输入处理}

最理想的模型, 是所有的API调用(本地调用, 远程调用) 都通过一个接口函数处理. 比如 <br/>

```mermaid
flowchart TD
    LocalCaller --> Dispatch --> functions
    RemoteCaller --> Dispatch --> functions
```

理论上可以, 但由于使用了protobuf service. 所以还需要满足protobuf service 的约束. <br/>
prtotobuf service 只提供了具体函数, 没有Dispatch(). 所以修改模型为: <br/>

```mermaid
flowchart TD
    LocalCaller --> Dispatch --> LocalFunctions
    REmoteCaller --> RemoteFunctions -->LocalFunctions
```

<div class="hint">

虽然需要额外处理RemoteFunctions 以及 RemoteFunctions -&gt; LocalFunctions 的映射 <br/>
但好消息是这些动作(代码) 可以自动实现, 不需要手动处理 <br/>

</div>

---

Service 通过 `ApiRemote` 处理 API 远程调用 <br/>
Service 通过 `HandleLocalApi` 接受 API 本地掉用, 并交给 `ApiLocal` 处理 <br/>

