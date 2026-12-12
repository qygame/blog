+++
title = "目录结构"
draft = false
weight = 1
bookCollapseSection = false
+++

## 目录结构 {#目录结构}

子游戏统一存放在项目目录下的src/subgames目录中, <br/>
每个子游戏使用对应的 kindid 作为目录名称, 实现子游戏之间的目录隔离 <br/>

```text
|-- cmake                   //
|-- proto                   //
|-- proto_code_generator    //
|-- scripts                 //
|-- src                     //
|   |-- client              //
|   |-- common              //
|   |-- server              //
|   |-- service             //
|   |-- subgame             // 子游戏所在目录
|   |   |-- 11              //
|   |   |-- 22              //
|   |   `-- CMakeLists.txt  //
|   `-- CMakeLists.txt      //
|-- tests                   //
|-- CMakeLists.txt          //
`-- readme.org              //
```

每个子游戏独立管理自身的conf配置文件、Protocol Buffer 定义及cc文件 <br/>
子游戏之间保持目录隔离，避免资源和业务逻辑相互耦合 <br/>

