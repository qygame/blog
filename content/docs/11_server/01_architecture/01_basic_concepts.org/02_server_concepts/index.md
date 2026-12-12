+++
title = "服务器设计中基础概念"
draft = false
weight = 2
bookCollapseSection = false
+++

## 基础概念 {#基础概念}

1.  `server`: 服务器运行实例 <br/>
    关注部署, 进程, 资源和运行环境 <br/>
    可以有多个service <br/>

---

---


## 代码组织目录 {#代码组织目录}

代码应该在 src/server 中 <br/>

```text
|-- common                  //
|-- service                 //
|-- server                  //
|   |-- gate_server         // gate server
|   `-- room_server         // room server
`-- CMakeLists.txt          //
```

