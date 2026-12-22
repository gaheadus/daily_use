# ifconfig 和 ip
ifconfig 是经典的网络配置工具，但现已**过时**；ip 命令是它的现代替代品，功能更强大、语法更一致，是目前 Linux 网络管理的**标准和未来**。在新脚本或日常管理中，建议优先使用 ip。  

## ifconfig：经典但过时的工具
ifconfig（interface configuration）用于查看和配置网络接口，语法直观，但功能有限，无法管理路由、策略路由或网络命名空间等高级特性。  
**常用操作**  
- **查看接口信息**：ifconfig 或 ifconfig eth0（指定接口）。
- **启用/禁用接口**：ifconfig eth0 up / ifconfig eth0 down。
- **配置 IP 地址**：ifconfig eth0 192.168.1.10 netmask 255.255.255.0。
- **修改 MTU**：ifconfig eth0 mtu 1500。
- **混杂模式**：ifconfig eth0 promisc（接收所有数据包，用于抓包）。

## ip：现代网络管理的标准
ip 命令属于 iproute2 软件包，采用“对象 + 命令”的结构，能统一管理链路、地址、路由等几乎所有网络层面。  
**核心对象**  
最常用的三个对象是：**link**（网络设备/接口）、**addr**（IP 地址）、**route**（路由表）。  
**常用操作与对比**  
- **查看接口**：ip link show 或 ip addr show。比 ifconfig 输出更详细，包含地址范围和标签。  
- **启用/禁用接口**：ip link set eth0 up / down。  
- **配置 IP 地址**：ip addr add 192.168.1.10/24 dev eth0（支持 CIDR，同时适用于 IPv4/IPv6）。  
- **查看路由表**：ip route show（ifconfig 不支持）。  
- **添加默认网关**：ip route add default via 192.168.1.1。  
- **查看 ARP 缓存**：ip neigh show。  

## 总结：为什么推荐使用 ip
- **功能更全面**：ip 覆盖路由、策略路由、隧道、网络命名空间等高级需求，ifconfig 仅限接口基础配置。  
- **语法更一致**：ip 通过统一的对象模型组织命令，ifconfig 的选项风格较为零散。  
- **发展前景**：ifconfig 已被标记为过时，部分新发行版默认不再安装；ip 是当前和未来的标准。  


# ip命令用法详解
### 常用子命令速查
在展开细节前，先建立整体印象：  
| 对象 | 常用命令 | 用途 |
| --- | --- | --- |
| link | show / set / add / del | 查看、启停、创建虚拟接口 |
| addr | show / add / del | 为接口配置或删除 IP 地址 |
| route | show / add / del / get | 管理路由表，查询内核实际选路 |
| rule | show / add / del | 策略路由规则 |
| neigh | show / flush | 查看或清空 ARP/邻居缓存 |
| netns | list / add / exec | 管理网络命名空间 |

**几个通用的高效选项**：-br（简洁表格输出，仅支持 addr、link、neigh 的 show）、-j（JSON 输出，便于脚本解析）、-s（附加统计信息）、-4/-6（限定 IPv4/IPv6）。addr、link、route 等对象名均可简写为 a、l、r。

### ip link：管理网络接口与虚拟设备
link 是二层设备的管理入口。它不仅能控制物理接口的启停和参数，也是创建 VLAN、网桥、veth 对等虚拟设备的核心命令。  

**查看与基础控制**
```
ip link show                     # 查看所有接口
ip -br link show                 # 简洁表格视图
ip link set eth0 up              # 启用接口
ip link set eth0 down            # 禁用接口
ip link set eth0 mtu 9000        # 修改 MTU
ip link set eth0 name lan0       # 重命名接口
```
**创建虚拟接口（部分常见类型）**  
ip link add 支持大量虚拟设备类型，VLAN、veth、网桥最为常用：  
```
# 创建 VLAN 接口
ip link add link eth0 name eth0.100 type vlan id 100
# 创建 veth 对等设备（常用于容器/命名空间互联）
ip link add veth0 type veth peer name veth1
# 创建网桥
ip link add br0 type bridge
```
**将接口移入网络命名空间**：  
```
ip link set veth1 netns <命名空间名>，这是构建隔离网络实验的基础操作。
```

### ip addr：IP 地址管理
addr 负责接口上的三层地址。一条关键规则是：**每一条 add 都是新增，而非覆盖**，同一接口可以绑定多个地址。
```
ip addr show                     # 查看所有接口的地址
ip -br addr show                 # 简洁视图
ip addr show dev eth0            # 只看指定接口
```

**添加与删除地址**
```
# 添加主地址（CIDR 写法）
ip addr add 192.168.1.10/24 dev eth0
# 添加带标签的辅助地址（类似旧式别名）
ip addr add 192.168.1.11/24 dev eth0 label eth0:0
# 删除指定地址
ip addr del 192.168.1.10/24 dev eth0
# 清空接口上的所有地址
ip addr flush dev eth0
```
label 参数用于在接口上区分同一网段的多个地址，在部分场景（如虚拟主机多 IP）中便于识别。  

### ip route：路由表管理
route 操作内核路由表。没有 table 参数时，默认操作 main 表；配合 rule 可以实现策略路由。  
```
ip route show                    # 查看主路由表
ip route show table all          # 查看所有路由表
```

**添加与删除路由**
```
# 添加默认网关
ip route add default via 192.168.1.1
# 添加静态路由
ip route add 10.0.0.0/8 via 192.168.1.254 dev eth0
# 在自定义表中添加路由
ip route add default via 10.0.0.2 table 100
# 删除路由
ip route del 10.0.0.0/8 via 192.168.1.254
```

**ip route get：排障利器**。它不修改路由，而是询问内核“**如果现在要访问这个目标，实际会怎么走**”，返回所选出口和下一跳：  
```
ip route get 8.8.8.8
# 输出示例：8.8.8.8 via 192.168.1.1 dev eth0 src 192.168.1.10
```

### ip rule：策略路由
策略路由的核心是：**先由 rule 决定查哪张表，再由那张表决定怎么走**。规则的 priority 数值越小越优先，默认主表规则的优先级通常为 32766，因此自定义规则应使用更小的数值。  
```
ip rule show                     # 查看当前策略规则
```
**典型场景：指定源 IP 的流量走独立路由表**  
假设要让 192.168.0.4 的流量优先通过远程网关 192.168.2.254 发出：  
```
# 1. 在自定义表（例如表 100）中添加默认路由
ip route add default via 192.168.2.254 table 100
# 2. 添加规则：来自 192.168.0.4 的流量查表 100
ip rule add from 192.168.0.4 lookup 100 priority 100
```
表编号可以自定，只要不与现有表冲突；规则生效后，可用 ip route show table 100 核对表内容。  

### ip neigh：ARP / 邻居缓存
neigh 对应 IPv4 的 ARP 缓存和 IPv6 的 NDP 缓存。邻居项会经历 REACHABLE、STALE、DELAY、FAILED 等状态变化，查看时关注状态有助于判断二层可达性。  
```
ip neigh show                    # 查看邻居缓存（等同于 ip neigh）
ip neigh show dev eth0           # 只看指定接口
ip neigh flush dev eth0          # 清空指定接口的邻居缓存（常用于实验排障）
```
清空缓存后重新发起访问，便于观察完整的 ARP 请求过程。  

### ip netns：网络命名空间
网络命名空间让一台机器拥有多套**完全隔离的网络栈**（独立接口、地址、路由、ARP 缓存）。它是容器网络和网络实验的基础。  
```
ip netns list                    # 列出命名空间
ip netns add myns                # 创建命名空间
ip netns exec myns ip addr show  # 在指定命名空间内执行命令
ip netns del myns                # 删除命名空间
```
创建命名空间后，默认只有 lo，需要手动启用：ip netns exec myns ip link set lo up。  
更简便的写法是使用全局选项 -n，例如 ip -n myns addr show，等价于 ip netns exec myns ip addr show。  

### 关键提醒：运行时生效，非持久化
**ip 命令所做的所有修改都是运行时生效，重启后会丢失**。这一点必须明确，否则容易误以为配置已经永久保存。  
如果需要持久化，应通过系统实际使用的网络管理器配置，而不是依赖 ip 命令本身：  
- **Ubuntu**：netplan（YAML）
- **RHEL / CentOS / Fedora**：NetworkManager（nmcli 或配置文件）
- **systemd-networkd**：/etc/systemd/network/*.network
- **传统 ifupdown**：/etc/network/interfaces
ip 命令适合**即时操作、排障验证和临时调整**；需要重启后仍然生效的配置，应落到对应的网络管理器或脚本中。  

深度思考
智能搜索
内容由 AI 生成，请仔细甄别
