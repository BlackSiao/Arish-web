---
title: 12_bond怎么做
createTime: 2026/10/10 16:11:34
permalink: /notes/Internet/wn5wkubh/
---
bond是一种网卡的利用方式，有不同的协议,不同协议也有不同的利用价值，比如说如果协议是主备的话，就是增加冗余，同时只有一张网卡在跑业务，主网卡故障就副网卡补上。如果是LACP，那就是两张网卡合起来跑一个业务，比如说一张网卡的链路传输上限是10G，两个一做bond，总带宽就扩展到20G.

bond也不是多么复杂的技术，纯属只是我刚工作的时候AI还没有盛行，所以做Bond的网卡配置我还不会写。。。下面以动态链路聚合为例做演示

## Bond演示

```
auto lo
iface lo inet loopback

auto enp3s0f0
iface enp3s0f0 inet manual

auto enp3s0f1
iface enp3s0f1 inet manual

auto bond0
iface bond0 inet static
    address 1.1.1.2/24
    gateway 1.1.1.1
    bond-mode 802.3ad                     # 这里选bond的协议
    bond-miimon 100             
    bond-lacp-rate 1                      # LACPDU 报文发送速率为每秒 1 次
    bond-slaves enp3s0f0 enp3s0f1         # 这里写bond的从设备
    bond-xmit_hash_policy layer2          # 按二层源/目的 MAC 做发包哈希, 这样两张网卡就会变成同一MAC地址
```

| 模式编号 | 常见配置名称（`bond-mode`） | 核心工作机制 | 是否需要交换机聚合配合 | 典型适用场景 |
| --- | --- | --- | --- | --- |
| 0 | `balance-rr` | 轮询（Round-robin）按包依次在各成员口发送 | 需要（交换机需配置静态聚合/端口组，否则易乱序/丢包） | 追求单流/多流极致吞吐，但对包乱序不敏感的内网场景 |
| 1 | `active-backup` | 主备模式，仅一个成员口处于活跃收发，故障时切换备用口 | 不需要（交换机无需 Port-Channel，独立端口即可） | 最稳妥的高可用/容错场景、接不同交换机或上游不支持 LACP 的链路 |
| 2 | `balance-xor` | 按指定哈希策略（如 `layer2`、`layer3+4`）选择出口成员口发包 | 需要（交换机需配置静态聚合/端口组） | 静态聚合环境，按流/地址做确定性选路 |
| 3 | `broadcast` | 所有报文向所有成员口广播发送 | 需要（交换机需配置静态聚合/端口组） | 极端高冗余要求（如特定容错/工业协议），但带宽利用率低 |
| 4 | `802.3ad` | 动态 LACP 链路聚合，按速率/双工聚合端口并按哈希选路 | 需要（交换机必须配置对应 LACP Port-Channel） | 数据中心服务器与交换机之间的多链路带宽聚合与冗余（你当前所用） |
| 5 | `balance-tlb` | 自适应发送负载均衡：出向按目标负载/速率动态分配，入向走当前主口 | 不需要（交换机无需特殊聚合配置） | 交换机不支持 LACP/聚合，但希望提升服务器出向带宽利用率 |
| 6 | `balance-alb` | 自适应负载均衡（TLB + RLB）：出向动态分配，入向通过 ARP 改写引导多口接收 | 不需要（交换机无需特殊聚合配置） | 同上，且希望连入向流量也尽量分摊到多个网口（部分网关/ARP 过滤环境需实测） |


```启动后可以cat来验证
cat /proc/net/bonding/bond0         # 看整体bond的情况
ip -s link show enp3s0f0            # 看单个网卡的报错情况
--
#用 ethtool -S 查网卡底层芯片（NIC Hardware/PHY）具体报错类型
ethtool -S enp3s0f0 | grep -iE 
'err|drop|crc|miss|fail|fcs|len|fifo' | grep -v ': 0$'
```

## 交换机侧

服务器配好了，交换机上也要配对应的 Port-Channel

```
show port-channel xx detail     ## 交换机上看看对应LACP组是否正常
```