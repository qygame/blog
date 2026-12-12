+++
title = "TODO 重写: 门票"
draft = false
weight = 0
bookCollapseSection = false
+++

## 门票 {#门票}

---


### 背景 {#背景}

| 房间类型 | 相关设置            | 备注 |
|------|-----------------|----|
| 房卡场 | 支付类型, 局数, 人数(房主支付时) |    |
| 金币场 | 正常不需要          |    |
| 比赛场 |                     |    |
| 俱乐部 |                     |    |

---


### 详细说明 {#详细说明}

房卡场 门票: <br/>

1.  房卡场门票 与 局数有对应关系, 而每个游戏门票又都不同. <br/>
    因此可以把 门票与局数 应该有对应关系, 而且每个子游戏可以单独配置 <br/>
2.  房卡场门票 支付类型为房主的时候, 门票与人数就有关系了. <br/>
    当AA时候每人需要支付1 fk, 则变为房主支付的时候, 就变为了1 \* player_count fk <br/>

金币场 门票: <br/>
金币场不需要门票. 当门票检测和扣除是通用的, 因此如果要配置也可以. <br/>

比赛场 门票: <br/>
一般都是可配置的 <br/>

---


### 扣除流程 {#扣除流程}

房卡场 可能在创建房间 或者 一局结束之后 才进行扣除 <br/>
金币场 <br/>
比赛场 在报名的时候扣除 <br/>

---


## <span class="org-todo todo TODO">TODO</span> 门票 与 房间规则 {#门票-与-房间规则}

因为每个房间中的门票可以不同, 因此放在了房间规则中. <br/>

但房间规则应该 与 房间类型无关. (房卡场, 金币场, 比赛场等) <br/>

所以应该由房间类型 相关的结构体 包含门票信息, 而非房间规则. <br/>

---


### 假设独立出来, 不放在RoomRule {#假设独立出来-不放在roomrule}

房间规则: 不负责门票的处理 <br/>
RoomRule <br/>

-   CommonRule <br/>
-   SubRule <br/>

FkTicket <br/>

payment
: player_count <br/>

pay_type <br/>

pay_count
: game_count <br/>

GoldTicket <br/>

-   fee <br/>

MatchTicket <br/>

-   pay_type <br/>
-   pay_count <br/>

那么配置文件要如何改动? <br/>
现在配置文件有个问题就是 校验规则 其实放在了fk.toml中 <br/>
比如gold.toml中其实只是类比client配置了rule value, 还是要去fk.toml中进行校验 获取RoomRule <br/>

