+++
title = "日志规范"
draft = false
weight = 11
bookCollapseSection = false
+++

## 操作日志 {#操作日志}

事件描述 + [具体错误信息] + 上下文字段 <br/>

1.  `:` 用于分隔事件描述和具体错误信息 <br/>
2.  `,` 用于分隔事件描述和字段 <br/>
3.  事件描述格式: 操作 + failed <br/>
4.  上下文字段格式: key=value <br/>
5.  具体错误信息可以没有 <br/>

例子: <br/>

```C++
WARN("Create room failed: user not found, uid={}", uid);
```

---


## 判断日志 {#判断日志}

事件描述 + 预期错误信息 + 上下文字段 <br/>
预期错误信息 + 上下文字段 <br/>

1.  事件描述格式: 操作 + failed <br/>
2.  预期错误信息格式, 只允许下面两种: <br/>
    1.  如果不存在事件描述: Something mismatch <br/>
    2.  如果存在事件描述: 事件描述 + unexpected Something <br/>
3.  上下文字段格式: "expected={}, actual={}" <br/>
    如果expected 中是集合, 则使用 `[]` 包裹 <br/>

例子: <br/>

```C++
ERROR("PlayerStatus mismatch, expected=[kFree, kSit], actual={}", user_status);
ERROR("PlayerSit failed: unexpected player status, expected=kFree, actual={}", user_status);
```

---

---


## 日志原则 {#日志原则}

1.  日志包含完整的上下文信息(字段) <br/>
2.  相关信息, 一条日志, 不要拆分. <br/>
    比如初始化阶段收集日志, 初始化完成后统一输出. <br/>
    ```text
    模块名 initialized successfully:
      资源创建事件
      资源创建事件
    ```

