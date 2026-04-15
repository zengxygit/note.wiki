# # 问题根因
因为surface机器在某一些wifi通信过程经历了APSD协商，在它开启了节能模式后，导致了上行拥堵，表现是，wireshark在服务端抓包时，都是服务端发给客户端，显示"TCP Retransmission”
# 现象
服务端启动后，客户端通过浏览器去下载可以，很流畅，如果客户端主动发起大的body包时，总超时，而且在服务端利用wireshark抓包，得到的都是服务端是发送源的超时重传的消息 
# 链路顺序
```
① Surface 发送大 POST Body（Surface 处于 Active，射频正在发送）
        ↓
② 服务端陆续收到所有 TCP 分段，并发回 ACK（纯ACK，无重传计时器）
        ↓
③ Surface 发完最后一个分段 → 上行数据发完了 → [空档期开始]
        ↓
④ Surface 进入 doze（上下行都静默，没有 U-APSD 触发）
        ↓
⑤ 服务端完成处理，发出 HTTP 响应（这是 TCP 数据段，有重传计时器）
        ↓
⑥ AP 收到响应 → 检测 Surface 在 doze → 缓冲在队列
        ↓
⑦ Surface 没有发 ACK（还在 doze，没收到数据）
        ↓
⑧ 服务端的 RTO 超时（是为⑤这个它自己发出的响应数据触发的）
        ↓
⑨ 服务端重传响应 → AP 再次缓冲 → 循环
```
# 解决方法
1. 先在 Surface 侧关闭省电（5分钟，立竿见影）

设备管理器 → 网络适配器 → WiFi 适配器 → 属性 → 高级
→ Power Saving Mode → 改为 "Highest Performance" 或 5
→ U-APSD → Disabled

 或用ps方式
> 找到 WiFi 适配器名称
```
Get-NetAdapter | Where-Object {$_.PhysicalMediaType -eq 'Native 802.11'}
```

> 设置为高性能电源方案（同时影响网卡省电）
```
powercfg /setactive SCHEME_MIN
```

2.  如果改surface节能模式不好使，就改wifi配置

在 AP 管理界面找 DTIM Interval（也叫 DTIM Period），改成 1，这样 AP 每个 Beacon（100ms）就会通知 Surface 来取数据，不会让它长时间睡着。