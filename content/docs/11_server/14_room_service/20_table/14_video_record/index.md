+++
title = "录像记录模块"
draft = false
weight = 14
bookCollapseSection = false
+++

## 职责 {#职责}

录像记录模块 `SubVideoRecord` 负责记录每一小局的游戏录像, 录像可在client 中回放. <br/>

---

---


## 设计说明 {#设计说明}

录像采用 Server -&gt; Client 消息录制 的方式, 只记录服务器下发的消息 <br/>
原因是客户端请求经过服务器处理后, 最终都会转化为服务器下发的广播或通知消息. 因此, 只需要记录服务器下发的数据, 即可还原整局游戏的过程 <br/>

```C++
message TableVideo {
  message User {
    int32 chair      = 1;
    int32 uid        = 2;
    string name      = 3;
    string head_url  = 4;
    int64 score      = 5;
  }

  message Data {
    int32 chair    = 1;
    int32 subcmd   = 2;
    bytes data     = 3;
  }

  int32 kindid          = 1;
  int32 tableid         = 2;
  TableMode table_mode  = 3;
  int32 chair_count     = 4;
  bytes subgame_rule    = 5;
  repeated User user    = 6;
  repeated Data data    = 7;
}
```

<div class="hint">

子游戏消息协议变更, 会导致之前的录像数据失效. 因此, 也应该在录像数据中, 记录子游戏消息协议的版本. <br/>

</div>

---

---


## 录像数据保存 {#录像数据保存}

录像数据通常较大, 不建议直接保存在数据库. <br/>
建议采用 `文件存储` + `数据库索引` 的方式 <br/>

录像文件可以部署在 MinIO <br/>
数据库只保存录像的索引信息和文件存储位置, 通过 table_record_id 与对应的小局记录建立关联 <br/>

<div class="hint">

在初期, 更推荐直接把录像数据存在数据库中 <br/>

</div>

