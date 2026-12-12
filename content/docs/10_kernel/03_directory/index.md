+++
title = "目录说明"
draft = false
weight = 3
bookCollapseSection = false
+++

## 目录说明 {#目录说明}

```text
|-- include                    // 对外提供的 API 头文件
|   `-- qykernel               //
|-- scripts                    //
|   |-- compile.sh             // 编译命令
|   |-- crash_report.sh        // 临终遗言的解析
|   `-- version.sh             // 生成项目的 git 信息，放到库中
|-- src                        //
|   |-- log                    // 封装log
|   |-- net                    // 封装net
|   |-- proto                  //
|   |   |-- command.proto      // 自定义 RPC 使用的主次消息号
|   |   `-- rpc_message.proto  // 自定义 RPC 使用的结果体
|   |-- rpc                    // 封装 RPC
|   |-- tools                  // libqykernel 使用的工具
|   |-- CMakeLists.txt         //
|   |-- kernel.cc              //
|   `-- rpc.cc                 //
|-- tests                      // 测试用例
|-- CMakeLists.txt             //
`-- readme.org                 //
```

