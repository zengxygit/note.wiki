# 问题根因
因为surface机器在某一些wifi通信过程经历了APSD协商，在它开启了节能模式后，导致了上行拥堵，表现是，wireshark在服务端抓包时，都是服务端发给客户端，显示"TCP Retransmission”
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