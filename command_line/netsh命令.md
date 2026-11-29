# netsh概述  

netsh(Network Shell) 是一个windows系统本身提供的功能强大的网络配置命令行工具。  

Netsh 是命令行脚本实用工具，可让你显示或修改当前正在运行的计算机的网络配置。 可以通过在 netsh 提示符下键入命令来运行 Netsh 命令，并且可以在批处理文件或脚本中使用 Netsh 命令。 可以使用 netsh 命令来配置远程计算机和本地计算机。  

Netsh 还提供脚本功能，可让你在批处理模式下对指定的计算机运行一组命令。 你可以使用 Netsh 将配置脚本保存在文本文件中，以便存档或者帮助你配置其他计算机。  

# netsh官网  

https://docs.microsoft.com/zh-cn/windows-server/networking/technologies/netsh/netsh  

# \*应用  

1、切换网卡上网  

windows11有时需要用有线连接网络、有时需要用WiFi连接网络，有什么方法可以快速实现有线、无线的快速切换？  

1. 禁用/启用有线网络（假设你的有线网卡名称为“以太网”）：  

- 禁用命令：netsh interface set interface "以太网" disable  
- 启用命令：netsh interface set interface "以太网" enable  

2. 禁用/启用无线网络（假设你的无线网卡名称为“Wi-Fi”）：  

- 禁用命令：netsh interface set interface "Wi-Fi" disable  
- 启用命令：netsh interface set interface "Wi-Fi" enable4  

# netsh命令  

## 命令帮助  

C:\Windows\system32> **netsh /?**  

用法: netsh [-a AliasFile] [-c Context] [-r RemoteMachine] [-u [DomainName\]UserName] [-p Password | \*] [Command | -f ScriptFile]  

下列指令有效:  

此上下文中的命令:  

?              - 显示命令列表。  

add            - 在项目列表上添加一个配置项目。  

advfirewall    - 更改到 \`netsh advfirewall' 上下文。  

branchcache    - 更改到 \`netsh branchcache' 上下文。  

bridge         - 更改到 \`netsh bridge' 上下文。  

delete         - 在项目列表上删除一个配置项目。  

dhcpclient     - 更改到 \`netsh dhcpclient' 上下文。  

dnsclient      - 更改到 \`netsh dnsclient' 上下文。  

dump           - 显示一个配置脚本。  

exec           - 运行一个脚本文件。  

firewall       - 更改到 \`netsh firewall' 上下文。  

help           - 显示命令列表。  

http           - 更改到 \`netsh http' 上下文。  

interface      - 更改到 \`netsh interface' 上下文。  

ipsec          - 更改到 \`netsh ipsec' 上下文。  

lan            - 更改到 \`netsh lan' 上下文。  

mbn            - 更改到 \`netsh mbn' 上下文。  

namespace      - 更改到 \`netsh namespace' 上下文。  

netio          - 更改到 \`netsh netio' 上下文。  

p2p            - 更改到 \`netsh p2p' 上下文。  

ras            - 更改到 \`netsh ras' 上下文。  

rpc            - 更改到 \`netsh rpc' 上下文。  

set            - 更新配置设置。  

show           - 显示信息。  

trace          - 更改到 \`netsh trace' 上下文。  

wcn            - 更改到 \`netsh wcn' 上下文。  

wfp            - 更改到 \`netsh wfp' 上下文。  

winhttp        - 更改到 \`netsh winhttp' 上下文。  

winsock        - 更改到 \`netsh winsock' 上下文。  

wlan           - 更改到 \`netsh wlan' 上下文。  

下列的子上下文可用:  

advfirewall branchcache bridge dhcpclient dnsclient firewall http interface ipsec lan mbn namespace netio p2p ras rpc trace wcn wfp winhttp winsock wlan  

若需要命令的更多帮助信息，请键入命令，接着是空格，后面跟 ?。  

## 网卡和ip地址  

### 网卡名是什么？  

使用netsh interface ip show interfaces命令查看，结果有"名称"一栏。  

C:\Users\dukang> **netsh interface ip show interfaces**  

Idx     Met         MTU          状态                名称  

---  ----------  ----------  ------------  ---------------------------  

1          75  4294967295  connected     Loopback Pseudo-Interface 1  

9          50        1500  connected     WLAN  

2           5        1500  disconnected  以太网  

17          25        1500  disconnected  本地连接\* 1  

14          25        1500  disconnected  本地连接\* 2  

19          35        1500  connected     VMware Network Adapter VMnet1  

12          35        1500  connected     VMware Network Adapter VMnet8  

netsh interface ip show address命令也能看到网卡名：“接口"网卡名称"的配置”。  

C:\Windows\system32>netsh interface ip show address  

接口 "以太网" 的配置  

DHCP 已启用:                          是  

InterfaceMetric:                      5  

接口 "VMware Network Adapter VMnet1" 的配置  

DHCP 已启用:                          是  

IP 地址:                           192.168.65.1  

子网前缀:                        192.168.65.0/24 (掩码 255.255.255.0)  

InterfaceMetric:                      35  

接口 "VMware Network Adapter VMnet8" 的配置  

DHCP 已启用:                          是  

IP 地址:                           192.168.83.1  

子网前缀:                        192.168.83.0/24 (掩码 255.255.255.0)  

InterfaceMetric:                      35  

接口 "WLAN" 的配置  

DHCP 已启用:                          是  

IP 地址:                           192.168.1.11  

子网前缀:                        192.168.1.0/24 (掩码 255.255.255.0)  

默认网关:                         192.168.1.1  

网关跃点数:                       0  

InterfaceMetric:                      50  

### 查看网卡状态  
C:\Users\dukang> `netsh interface ip show interfaces`  
```
Idx     Met         MTU          状态                名称  
---  ----------  ----------  ------------  ---------------------------  
1          75  4294967295  connected     Loopback Pseudo-Interface 1  
9          50        1500  connected     WLAN  
2           5        1500  disconnected  以太网  
17          25        1500  disconnected  本地连接\* 1  
14          25        1500  disconnected  本地连接\* 2  
19          35        1500  connected     VMware Network Adapter VMnet1  
12          35        1500  connected     VMware Network Adapter VMnet8  
```

查看所有网卡的ip地址  
C:\Users\dukang> `netsh interface ip show address`  

查看指定网卡的ip地址  
C:\Users\dukang> `netsh interface ip show address wlan`  
```
接口 "WLAN" 的配置  
DHCP 已启用:                          是  
IP 地址:                           192.168.1.11  
子网前缀:                        192.168.1.0/24 (掩码 255.255.255.0)  
默认网关:                         192.168.1.1  
网关跃点数:                       0  
InterfaceMetric:                      50  
```

网卡名字可以使用中文。  
C:\Users\dukang> `netsh interface ip show address 以太网`  
C:\Users\dukang> `netsh interface ip show address "以太网"`  

如果网卡名有空格，那么需要加双引号：  
C:\Users\dukang> `netsh interface ip show address "VMware Network Adapter VMnet8"`  
中文网卡名可以加双引号、也可以不加，只在名称有空格的时候必须加。  


### 启用/禁用网卡  

以管理员身份身份运行以下命令  

禁用无线网卡：netsh interface set interface wlan disabled  

启用无线网卡：netsh interface set interface wlan enabled  

禁用有线网卡：netsh interface set interface "本地连接3" disabled  //以管理员身份运行  

启用有线网卡：netsh interface set interface "本地连接3" enable  

有线网卡操作需要以管理员身份执行，无线网卡操作不需要。  

### 修改ip地址  

设置为静态ip：  

>netsh interface ip set address name="本地连接" source=static addr=192.168.0.106 mask=255.255.255.0  

设置为dhcp：  

>netsh interface ip set address name="本地连接" source=dhcp  

接口名称见“网络连接”中的名称，支持中文，但引号要用英文版。  

修改IP地址addr和子网掩码mask：  

>netsh interface ip set address name="本地连接" source=static addr=192.168.0.106 mask=255.255.255.0  

修改默认网关gateway  

>netsh interface ip set address name="本地连接" gateway=192.168.0.1 gwmetric=0  

修改首选(PRIMARY)的DNS  

>netsh interface ip set dns name="本地连接" source=static addr=202.96.128.66 register=PRIMARY  

### 设置静态ip/dhcp  

netsh interface ip set address "以太网" static 192.168.1.100 255.255.255.0 192.168.1.1  

netsh interface ip set address "以太网" dhcp  

### 重置网络配置(需在管理员命令行运行)  

netsh winsock reset  

netsh int ip reset  

### 管理Windows防火墙  

netsh advfirewall show allprofiles  

netsh advfirewall firewall add rule name="允许端口8080" dir=in action=allow protocol=TCP localport=8080  

### netsh interface ip set address /?  

C:\Windows\system32> netsh interface ip set address /?  

用法: set address [name=]<字符串>  

[[source=]dhcp|static]  

[[address=]<IPv4 地址>[/<整数>] [[mask=]<IPv4 掩码>]  

[[gateway=]<IPv4 地址>|none [gwmetric=]<整数>]  

[[type=]unicast|anycast]  

[[subinterface=]<字符串>]  

[[store=]active|persistent]  

参数:  

标记            值  

name         - 接口名称或索引。  

source       - 下列值之一:  

dhcp: 启用 DHCP，以便为指定的接口配置 IP 地址。  

static: 禁用 DHCP，以便为指定的接口配置 IP 地址。如果配置了  

地址或网关，则必须指定该值。  

address      - 要添加或修改的 IPv4 地址，后边也可以加上子网前缀长度。  

mask         - 指定的 IP 地址的 IP 子网掩码。  

gateway      - 下列值之一:  

<IPv4 address>: 正在设置的静态 IP 地址的特定默认网关。  

none: 未设置任何默认网关。此为默认值。  

gwmetric     - 默认网关的跃点数。仅在指定了网关时才应设置该字段。  

type         - 下列值之一:  

unicast: 将地址标记为单播地址。此为默认值。  

anycast: 将地址标记为任意广播地址。  

subinterface - 默认网关存在于其上的子接口的 LUID。此参数仅用于带有多个子接口的接口。  

store        - 下列值之一:  

active: 设置仅持续到下一次启动。  

persistent: 设置永久有效。此为默认值。  

备注: 用来启用或禁用 IP 地址配置的DHCP。  

同时删除所有以前的静态IP地址和默认网关，  

并可以添加新的静态IP地址和默认网关。  

示例:  

set address name="Wired Ethernet Connection" source=dhcp  

set address "Wired Ethernet Connection" static 10.0.0.9 255.0.0.0 10.0.0.1 1  

## netsh wlan  

### netsh wlan命令  

netsh wlan show wirelesscapabilities //显示系统的无线功能  

netsh wlan show drivers //显示系统上的 802.11 无线局域网接口和驱动程序信息  

netsh wlan show profile //显示本机保存的profile,配置文件是以wifi的ssid命名的  

netsh wlan show profile interface="name" //查看指定网卡的profile  

netsh wlan show profile name="profile" //查看指定profile的内容，profile写对应网络的ssid  

netsh wlan show profile name="profile" key=clear //查看指定profile的内容，查看保存的无线网络密码 -- 实用  

netsh wlan show interfaces //查看无线网口  

netsh wlan show interface name="name" //查看指定无线网口  

netsh wlan show networks //显示计算机上可见的网络列表  

netsh wlan show networks | findstr /i ssid  

netsh wlan show wlanreport //生成无线网络报告，很详细，可用于bug定位  

netsh wlan connect name="profile" //连接到无线网络  

netsh wlan connect "profile" //不需要写name=  

netsh wlan connect ssid=ssid name="profile"  

netsh wlan connect ssid=ssid name="profile" interface="interface" //电脑中存在多个网卡则指定interface  

netsh wlan disconnect //断开连接  

netsh interface set interface "interface"enabled //开启无线接口  

netsh interface set interface "interface"disabled //关闭无线接口  

netsh wlan set profileparameter name="profile" connectionmode=manual //禁用自动连接  

netsh wlan set profileparameter name="profile" connectionmode=auto  

netsh wlan delete profile name="profile" //删除配置文件  

netsh wlan delete profile profile //不需要写name=  

netsh wlan export profile key=clear folder="C:\Users\username\wireless-backup" //导出配置文件到指定目录  

netsh wlan export profile name="name" key=clear folder="C:\Users\username\wireless-backup" //导出指定profile  

netsh wlan add profile filename="C:\Users\username\wireless-backup\Wi-Fi-tsunami.xml" //导入profile  

netsh wlan add profile filename="C:\Users\username\wireless-backup\Wi-Fi-tsunami.xml" interface="name" user=current //导入指定网卡的profile  

例子  

C:\Users\dukang> netsh wlan show profile  

接口 WLAN 上的配置文件:  

组策略配置文件(只读)  

\---------------------------------  

<无>  

用户配置文件  

\-------------  

所有用户配置文件 : sgkap  

所有用户配置文件 : 3003  

所有用户配置文件 : 3003-1  

C:\Users\dukang> netsh wlan connect name=sgkap  

已成功完成连接请求。  

C:\Users\dukang> netsh wlan connect name=3003  

已成功完成连接请求。  

一个脚本  

@netsh wlan show interfaces | find "car-test" > nul && (netsh wlan disconnect & netsh wlan connect car ) || (netsh wlan disconnect & netsh wlan connect car-test )  

参考  

[https://www.cnblogs.com/mq0036/p/14662033.html](https://www.cnblogs.com/mq0036/p/14662033.html)  

[https://www.windowscentral.com/how-manage-wireless-networks-using-command-prompt-windows-10](https://www.windowscentral.com/how-manage-wireless-networks-using-command-prompt-windows-10)  



### 查看可用网络
`netsh wlan show networks`  
`netsh wlan show networks mode=bssid`  

`netsh wlan show networks [mode=<BSSID|SSID>]`  
无参数：默认以 SSID 模式列出所有检测到的无线网络名称、信号强度、加密类型等基本信息。  
mode=BSSID：显示更详细的信息，包括每个接入点（AP）的 BSSID（MAC地址）、频道、信号强度百分比、无线电类型等。  
mode=SSID：与默认行为相同，但会强制按 SSID 分组输出。  
常用示例  
查看所有可见 Wi-Fi 网络（默认模式）  
`netsh wlan show networks`  
输出示例：  
```
接口名称 : Wi-Fi
当前连接了以下网络：
SSID 1 : HomeWiFi
     Network type            : Infrastructure
     Authentication          : WPA2-Personal
     Encryption              : CCMP
SSID 2 : Office_Guest
     Network type            : Infrastructure
     Authentication          : Open
     Encryption              : None
```
查看详细接入点信息（包含 BSSID、信号质量）  
`netsh wlan show networks mode=BSSID`  
输出会增加每台 AP 的具体参数，例如：  
```
SSID 1 : HomeWiFi
     BSSID 1                 : 00:11:22:33:44:55
          Signal             : 85%
          Radio type         : 802.11ac
          Channel            : 6
          Basic rates        : 1, 2, 5.5, 11
          Other rates        : 6, 9, 12, 18, 24, 36, 48, 54
```




### 开启WiFi热点  

使用 netsh wlan命令开启 WiFi 热点(即“承载网络”)的步骤如下。请确保您的无线网卡支持此功能。  

**核心步骤**  

**第一步：以管理员身份运行命令提示符**  

这是所有操作的前提。  

**第二步：检查无线网卡是否支持承载网络**  

netsh wlan show drivers  

查看输出结果中 **“支持的承载网络”** ​ 一行，如果显示 **“是”**，则可以继续。  

**第三步：设置热点(一次性配置)**  

netsh wlan set hostednetwork mode=allow ssid=您的网络名称 key=您的密码  

- ssid=后面是热点的名称(可自定义)。  
- key=后面是热点的密码(至少8位字符)。  
- 此命令会创建一个名为“本地连接\* X”的虚拟网卡。  

**第四步：启动热点**  

netsh wlan start hostednetwork  

执行后，您的 WiFi 热点就已开启，其他设备可以搜索并连接。  

**第五步：共享互联网连接(关键)**  

1. 打开 **“控制面板 > 网络和 Internet > 网络连接”**。  
2. 找到您**已连接到互联网**的那个连接(如“以太网”或另一个WiFi)。  
3. 右键点击它，选择 **“属性” > “共享”** ​ 选项卡。  
4. 勾选 **“允许其他网络用户通过此计算机的 Internet 连接来连接”**。  
5. 在下方下拉菜单中选择第3步创建的虚拟网卡(通常名为 *“本地连接”*\*​ 并带有您设置的SSID)。  
6. 点击 **“确定”**。  

**常用管理命令**  

- **查看热点状态**：netsh wlan show hostednetwork  
- **停止热点**：netsh wlan stop hostednetwork  
- **修改热点设置**：重新执行第3步 set hostednetwork命令即可。  

**重要提示**  

- 每次重启电脑后，只需再次执行 **start hostednetwork**​ 命令即可开启热点，无需重复设置。  
- 如果遇到“无法启动承载网络”等错误，请尝试更新无线网卡驱动程序，或在设备管理器中禁用再启用无线网卡。  
- 关闭热点后，建议回到第5步取消勾选“共享”，以恢复网络设置。  

### netsh wlan帮助  

C:\Windows\system32> **netsh wlan /?**  

下列指令有效:  

此上下文中的命令:  

?              - 显示命令列表。  

add            - 在一个表格中添加一个配置项。  

connect        - 连接到无线网络。  

delete         - 从一个表格中删除一个配置项。  

disconnect     - 从无线网络断开连接。  

dump           - 显示一个配置脚本。  

export         - 将 WLAN 配置文件保存为 XML 文件。  

help           - 显示命令列表。  

IHV            - 用于 IHV 记录的命令。  

refresh        - 刷新承载网络设置。  

reportissues    - 生成 WLAN 智能跟踪报告。  

set            - 设置配置信息。  

show           - 显示信息。  

start           - 启动承载网络。  

stop           - 停止承载网络。  

若需要命令的更多帮助信息，请键入命令，接着是空格，后面跟 ?。  

C:\Windows\system32>**netsh wlan connect /?**  

用法:  connect [name=]<string> [[ssid=]<string>] [[interface=]<string>]  

参数:  

标记            值  

ssid          - 无线网络的 SSID。  

name         - 连接尝试所使用的配置文件的名称。  

interface     - 尝试连接的接口名称。  

注释:  

连接到由使用指定配置文件的ssid给定的无线网络。从指定接口试图连接，除非系统仅有一个可用的接口，在这种情况下，该接口参数可省略。  

参数profile name是必需的，而ssid是可选的。如果只有一个SSID存在，那么该SSID用于连接。如果在配置文件中有多个SSID，那么参数ssid是必需的。  

如果在系统上有两个或多个接口可用，参数interface是必需的。当指定interface时，该interface不能是通配名称。  

如果指定接口已经连接到无线网络时，该命令将首先从当前连接的网络断开，然后尝试连接到新的网络。如果在该命令中两个网络相同，该命令仅简单返回成功。  

示例:  

connect name=Profile1 ssid=SSID1  

connect name=Profile2 ssid=SSID2 interface="Wireless Network Connection"  

C:\Windows\system32>**netsh wlan show /?**  

下列指令有效:  

此上下文中的命令:  

show all       - 显示完整的无线设备和网络信息。  

show allowexplicitcreds - 显示允许共享用户凭据设置。  

show autoconfig - 显示是否启用或禁用自动配置逻辑。  

show blockednetworks - 显示阻止的网络显示设置。  

show createalluserprofile - 显示是否允许所有人创建所有用户配置文件。  

show drivers   - 显示系统上无线 LAN 驱动程序的属性。  

show filters   - 显示允许和阻止的网络列表。  

show hostednetwork - 显示承载网络的属性和状态。  

show interfaces - 显示系统上的无线局域网接口的列表。  

show networks  - 显示计算机上可见的网络列表。  

show onlyUseGPProfilesforAllowedNetworks - 显示在配置 GP 的网络设置上仅使用 GP 配置文件。  

show profiles  - 显示计算机上配置的配置文件列表。  

show randomization - 显示 MAC 随机化是已启用还是已禁用。  

show settings  - 显示无线 LAN 的全局设置。  

show tracing   - 显示是否启用或禁用无线局域网跟踪。  

show wirelesscapabilities - 显示系统的无线功能  

show wlanreport - 生成一个报告，显示最新的无线会话信息。  

## netsh lan  

\$ netsh lan show interfaces //报错  

有线自动配置服务(dot3svc)没有运行。  

解决：以管理员身份打开cmd，执行net start dot3svc。  

netsh lan show interfaces  

netsh interface ip show address  

netsh interface ip show address 本地连接3  

netsh interface set interface 本地连接3 disabled  //以管理员身份运行  

netsh interface set interface 本地连接3 enable  

有线网卡操作需要以管理员身份执行，无线网卡操作不需要。  

## 更多  

**MTU的查看和修改**  

windows 查询和设置MTU：  

> netsh interface ipv4 show subinterfaces  

> netsh interface ipv4 set subinterface "本地连接" mtu=1480 store=persistent  

linux 查询和设备MTU：  

\$ cat /sys/class/net/eth0/mtu  

\$ echo1400 > /sys/class/net/eth0/mtu  

> netsh interface ipv4 show subinterfaces  

MTU  MediaSenseState   传入字节  传出字节      接口  

------  ---------------  ---------  ---------  -------------  

4294967295                1          0     341811  Loopback Pseudo-Interface 1  

1500                1  289783349   96336204  WLAN  

1500                5          0          0  以太网  

1500                5          0          0  本地连接\* 1  

1500                5          0          0  本地连接\* 2  

1500                1       1312      31606  VMware Network Adapter VMnet1  

1500                1       1312      31686  VMware Network Adapter VMnet8  

# 网上资料  

# netsh命令详解与使用方法  

[http://blog.sina.com.cn/s/blog\_4b44e1c00100bdyb.html](http://blog.sina.com.cn/s/blog_4b44e1c00100bdyb.html)  

Netsh是一种命令行实用程序，可用来显示与修改当前正在运行的计算机的网络配置（如：IP地址、网关、DNS和MAC地址等）。Netsh还提供脚本功能，可以对特定的计算机以批处理方式运行一组命令。Netsh使用帮助程序提供称为上下文(Context)的广泛功能集。上下文（Context）是特定于网络组件一组命令，它们通过为一个或多个服务、实用程序或协议提供配置和监视支持来扩展Netsh的功能。要运行Netsh命令，必须从命令提示符(cmd.exe)启动Netsh并更改到包含要使用的命令的上下文(Context)。可以使用的上下文(Context)取决于用户安装的网络组件。  

比如，可以调用以下命令修改本地计算机的网络设置。  

1、修改IP地址addr和子网掩码mask：  

\>netsh interface ip set address name="本地连接" source=static addr=192.168.0.106 mask=255.255.255.0  

2、修改默认网关gateway  

\>netsh interface ip set address name="本地连接" gateway=192.168.0.1 gwmetric=0  

3、修改首选(PRIMARY)的DNS  

\>netsh interface ip set dns name="本地连接" source=static addr=202.96.128.66 register=PRIMARY  

如果在VC++程序中，可以调用函数WinExec来执行netsh.exe命令，简单代码如下：  

//cmd命令行  

CString str\_cmd("");  

str\_cmd = "netsh interface ip set address name=\"本地连接\" source=static addr=192.168.0.106 mask=255.255.255.0"  

//修改IP地址和子网掩码  

::WinExec(str\_cmd,SW\_HIDE);  

下面从网络转载一篇文章介绍如何使用Netsh命令及Netsh提供的脚本功能：  

文章来自：[stone's blog](http://www.cnitblog.com/crazystone/)  

转载地址：[http://www.cnitblog.com/crazystone/archive/2006/10/11/17878.aspx](http://www.cnitblog.com/crazystone/archive/2006/10/11/17878.aspx)  

![](images/1dec0a62ab0382f4d96243b834eb257c398e5bdb61c210d9ff105394c2a4c642.jpg)  

![](images/b8d784597ea10a15c83d71a926de50c6084cf2cd9466423636c0c781728873a3.png)  

![](images/56ff01f75c12baf3a851ba3a4d08608d0a327d165ff94b807ab5af99583b397d.jpg)  

![](images/05e587489a9540e9e1d15dab08c44f862aebc655fdf520f08eb3eb563230152d.jpg)  

有朋友问我，“能不能在命令行下直接修改Windows2000的IP地址？”。  
呵呵，当然是可以的了。不仅可以修改IP地址，和相关的每个细节都可以用命令行方式进行配置。  
只不过一般大家不太习惯罢了。  
    方法就是使用系统中提供的一个很牛B的命令行工具“netsh”：  
    首先，察看自己现在的ip地址：  
    look:  

呵呵，列出了两块网卡，其中接口名为“本地连接”的这块网卡配置情况：  
使用了固定IP，其中ip地址为192.168.0.4，其他信息略（自己不会看啊）  
好了，我们来修改这个IP  
呵呵，改成什么呢，稍微改一点点吧：  

呵呵，现在ip就是192.168.0.5了。  
其实刚才改IP的时候并没有把命令写完整，完整的看这个：  

呵呵，一堆命令吧，呵呵，现在的IP地址已经修改成10.0.0.13了。  
呵呵  
当然，命令行下修改IP也可以只用1条命令  

到这里，netsh的最最最简单的功能，命令行下修改IP地址  
已经说完了  

![](images/e6b5e7ad74cf07cfa7bd56e0ecf65fc42f0b68c391209647724b0d083ef6eb64.jpg)  

![](images/a9a035dd8e6f428879e97a2784c5e01f05e73c3431965e0cd5a34d8f925030f9.jpg)  

![](images/7c85c4032c9d1a869d9e6302ae3c4b066e4000c9111b74a4943c407d2ff35233.jpg)  

![](images/6d627751d41bcace2da402e8705bc7d7c13606dd79d58842250fb91299c5106a.jpg)  

![](images/9f0f021b4c5b16853dd0bdac33db7331e9a5d428f8e27b0428b542bcd6e098ae.jpg)  

看到一个朋友是做网管的，管理着公司几个不同的，每次都要抱着笔记本修改成不同的ip地址、不同的  
子网掩码，其实，只要能够充分的发挥Netsh脚本的功能，就可以最快捷的修改自身的配置。  
OK，开始  
首先，显示一个配置脚本  
look：  

我们进入Netsh环境，切换到interface ip环境  
通过dump命令将当前配置情况显示了出来。  
第二步，导出一个配置脚本  
look：  

这样，我们就把刚才显示的配置脚本保存成了一个文件c:interface.txt  
第三步，复制一个脚本拷贝interface2.txt并修改它  
呵呵，原因？简单嘛，为了更方便的切换环境啊  

注意哦，我们已经把所需要修改的ip地址、子网掩码、网关和dns做了修改。  
最后，再把新的配置文件直接导入系统。  

到这里，已经把配置部分修改了  

总结：  
通过Netsh里面的dump命令可以直接显示配置脚本。  
而通过netsh -c interface ip dump >c:interface.txt的方式可以导出配置脚本(生成txt文件)。  
然后再netsh -f c:interface.txt的方式又可以把导出的配置脚本再导回去(从txt文件读取内容)。  
一来一去间，就可以轻松的实现方便的修改配置。  
Netsh里面还有很多很多命令，诸如可以进入netsh环境后，在根级目录用exec命令  
也可以加载一个配置脚本。  
另外还有对wins、路由、ras等服务的配置也可以通过Netsh的内置命令直接操作。  
Windows的帮助里面都有相关的介绍。  

# netsh网络配置命令行工具  

[2018-10-18](https://hexingxing.cn/netsh/)• [系统运维](https://hexingxing.cn/op/) • [暂无评论](https://hexingxing.cn/netsh/)  

netsh (Network Shell) 是一个 windows 系统本身提供的功能强大的网络配置命令行工具。  

导出配置脚本：netsh -c interface ip dump > c:\interface.txt  
导入配置脚本：netsh -f c:\interface.txt。  

netsh interface ip show address - 显示 IP 地址  
netsh interface ip show config - 显示更多详情  
netsh interface ip show ipaddress - 显示 IP 地址类型  
netsh interface ip show ipnet - 显示网络到媒体项目  
netsh interface ip show route - 显示当前路由信息  

netsh interface ip show interface - 显示接口信息  
netsh interface ip set address "以太网" dhcp - 通过 DHCP 设置 IP 地址  
netsh interface ip set address "以太网" static 10.1.2.10 255.255.255.0 10.1.2.254 - 设置以太网 IP 地址  

netsh interface ip show dns - 显示 DNS 地址  
netsh interface ip set dns "以太网" dhcp - 通过 DHCP 设置 DNS 地址  
netsh interface ip set dns "以太网" static 10.0.12.8 - 设置以太网 DNS 地址，清除原有 DNS 设置  
netsh interface ip add dns "以太网" 114.114.114.114 index=2 - 添加以太网 DNS 地址，index 为自定义排序  
netsh interface ip add dns "以太网" 8.8.8.8 index=3 - 添加以太网 DNS 地址，index 为自定义排序  
netsh interface ip add dns "以太网" 1.1.1.1 index=4 - 添加以太网 DNS 地址，index 为自定义排序  
netsh interface ip add dns "以太网" 223.5.5.5 index=5 - 添加以太网 DNS 地址，index 为自定义排序  

netsh -c interface dump > d:\1.txt 导出配置到 D 盘并命名为 1.txt  
netsh -f d:\2.txt 导入在 D 盘命名为 2.txt 的配置文件  

## C:\Users\Administrator>netsh  
abort – 丢弃在脱机模式下所做的更改。    
add – 在项目列表上添加一个配置项目。    
advfirewall – 更改到 \`netsh advfirewall’ 上下文。    
alias – 添加一个别名    
branchcache – 更改到 \`netsh branchcache’ 上下文。    
bridge – 更改到 \`netsh bridge’ 上下文。    
bye – 退出程序。    
commit – 提交在脱机模式中所做的更改。    
delete – 在项目列表上删除一个配置项目。    
dhcpclient – 更改到 \`netsh dhcpclient’ 上下文。    
dnsclient – 更改到 \`netsh dnsclient’ 上下文。    
dump – 显示一个配置脚本。    
exec – 运行一个脚本文件。    
exit – 退出程序。    
firewall – 更改到 \`netsh firewall’ 上下文。    
help – 显示命令列表。    
http – 更改到 \`netsh http’ 上下文。    
interface – 更改到 \`netsh interface’ 上下文。    
ipsec – 更改到 \`netsh ipsec’ 上下文。    
lan – 更改到 \`netsh lan’ 上下文。    
mbn – 更改到 \`netsh mbn’ 上下文。    
namespace – 更改到 \`netsh namespace’ 上下文。    
netio – 更改到 \`netsh netio’ 上下文。    
offline – 将当前模式设置成脱机。    
online – 将当前模式设置成联机。    
p2p – 更改到 \`netsh p2p’ 上下文。    
popd – 从堆栈上打开一个上下文。    
pushd – 将当前上下文放入堆栈。    
quit – 退出程序。    
ras – 更改到 \`netsh ras’ 上下文。    
rpc – 更改到 \`netsh rpc’ 上下文。    
set – 更新配置设置。    
show – 显示信息。    
trace – 更改到 \`netsh trace’ 上下文。    
unalias – 删除一个别名。    
wcn – 更改到 \`netsh wcn’ 上下文。    
wfp – 更改到 \`netsh wfp’ 上下文。    
winhttp – 更改到 \`netsh winhttp’ 上下文。    
winsock – 更改到 \`netsh winsock’ 上下文。    
wlan – 更改到 \`netsh wlan’ 上下文。    

## >netsh winsock  
audit – 显示已经安装和删除的 Winsock LSP 列表。    
dump – 显示一个配置脚本。    
help – 显示命令列表。    
remove – 从系统中删除 Winsock LSP。    
reset – 重置 Winsock 目录为清除状态。    
set – 设置 Winsock 选项。    
show – 显示信息。    

## >netsh interface    

6to4 – 更改到 \`netsh interface 6to4′ 上下文。    
? – 显示命令列表。    
dump – 显示一个配置脚本。    
help – 显示命令列表。    
httpstunnel – 更改到 \`netsh interface httpstunnel’ 上下文。  
ipv4 – 更改到 \`netsh interface ipv4′ 上下文。  
ipv6 – 更改到 \`netsh interface ipv6′ 上下文。  
isatap – 更改到 \`netsh interface isatap’ 上下文。  
portproxy – 更改到 \`netsh interface portproxy’ 上下文。  
set – 设置配置信息。  
show – 显示信息。  
tcp – 更改到 \`netsh interface tcp’ 上下文。  
teredo – 更改到 \`netsh interface teredo’ 上下文。  

## >netsh interface ipv4  

add – 在一个表格中添加一个配置项。  
delete – 从一个表格中删除一个配置项。  
dump – 显示一个配置脚本。  
help – 显示命令列表。  
install – 安装 IP 协议。  
reset – 重置 IP 配置。  
set – 设置配置信息。  
show – 显示信息。  
uninstall – 卸载 IP 协议。  

## >netsh interface ipv4 set  

set address – 设定通向接口的 IP 地址或默认网关。  
set compartment – 修改分段配置参数。  
set dnsservers – 设置 DNS 服务器模式和地址。  
set dynamicportrange – 修更改态端口分配所使用端口的范围。  
set global – 修改全局配置常规参数。  
set interface – 修改 IP 的接口配置参数。  
set neighbors – 设置邻居地址。  
set route – 修改路由参数。  
set subinterface – 修改子接口配置参数。  
set winsservers – 设置 WINS 服务器模式和地址。  

## >netsh interface ipv4 show  

show addresses – 显示 IP 地址配置。  
show compartments – 显示分段参数。  
show config – 显示 IP 地址和其他信息。  
show destinationcache – 显示目标缓存项目。  
show dnsservers – 显示 DNS 服务器地址。  
show dynamicportrange – 显示动态端口范围配置参数。  
show excludedportrange – 显示所有排除的端口范围。  
show global – 显示全局配置普通参数。  
show icmpstats – 显示 ICMP 统计。  
show interfaces – 显示接口参数。  
show ipaddresses – 显示当前 IP 地址。  
show ipnettomedia – 显示 IP 的网络到媒体的映射。  
show ipstats – 显示 IP 统计。  
show joins – 显示加入的多播组。  
show neighbors – 显示邻居缓存项。  
show offload – 显示卸载信息。  
show route – 显示路由表项目。  
show subinterfaces – 显示子接口参数。  
show tcpconnections – 显示 TCP 连接。  
show tcpstats – 显示 TCP 统计。  
show udpconnections – 显示 UDP 连接。  
show udpstats – 显示 UDP 统计。  
show winsservers – 显示 WINS 服务器地址。  

## >netsh interface ipv4 add  

add address – 将静态 IP 地址或默认网关添加到指定接口。  
add dnsservers – 添加一个静态 DNS 服务器地址。  
add excludedportrange – 为连续的端口块添加排除。  
add neighbors – 添加邻居地址。  
add route – 在接口上添加路由。  
add winsservers – 添加一个静态 WINS 服务器地址。  

# 在Windows中使用netsh命令进行端口转发  

**参数**  

listenaddress – 等待连接的本地IP地址  

listenport – 本地侦听TCP端口  

connectaddress – 将传入连接重定向到本地或远程IP地址（或DNS名称）  

**创建端口转发**  

netsh interface portproxy add v4tov4 listenaddress=127.0.0.1 listenport=29999 connectaddress=192.168.64.200 connectport=80  

**删除端口转发**  

netsh interface portproxy delete v4tov4 listenaddress=127.0.0.1 listenport=29999  

**显示系统中的转发规则列表**  

netsh interface portproxy show all  

以上就是本文的全部内容，希望对大家的学习有所帮助，也希望大家多多支持我们。  

**时间：** 2019-09-27  

# 其他  

ncpa.cpl命令，打开网络连接  