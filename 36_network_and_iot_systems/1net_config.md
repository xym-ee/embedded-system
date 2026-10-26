# 网络拓扑

```mermaid
flowchart TD
    Internet((互联网))
    ONT["电信光猫<br/>负责拨号上网"]
    Router["路由器<br/>WAN：电口<br/>LAN：光口"]
    Core["三层交换机<br/>核心交换"]

    Internet -->|"电信光纤"| ONT
    ONT -->|"电口 → WAN 口"| Router
    Router -->|"光口 → 光口"| Core

    Core -->|"光口 1"| Access1["二层交换机 1"]
    Core -->|"光口 2"| Access2["二层交换机 2"]
    Core -->|"光口 3"| Access3["二层交换机 3"]
```

当前网络采用“运营商接入—出口路由—三层核心—二层接入”的分层结构。电信光猫负责拨号上网，路由器通过 WAN 电口连接光猫，再通过 LAN 光口连接三层交换机；三层交换机通过三个光口分别连接三台二层交换机。
