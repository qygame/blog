+++
title = "编码注意事项"
draft = false
weight = 99
bookCollapseSection = false
+++

## this相关 {#this相关}

<div class="hint">

1.  不要捕获this, 使用shared_ptr代替 <br/>
    this 只是一个地址, 如果对象内存摧毁后, 会变成悬空指针 <br/>
    智能指针可以保证, 只要智能指针还在, 对象的内存就不会被摧毁 <br/>

</div>

---


## 多线程 {#多线程}

<div class="hint">

1.  为了避免线程竞争, 不要传递变量本身, 而是使用副本(tread local) <br/>
2.  为了避免asio io_context 线程竞争, 使用strand, 即使io_context是单线程, 也推荐strand <br/>
3.  为了避免线程之间的数据copy. 使用unique_ptr + std::move 组合 <br/>

</div>

