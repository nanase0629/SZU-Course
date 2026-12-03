## 分组交换vs电路交换

## 网络结构

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image.png" width="620" alt="image.png"></a>



# 应用层

## 1.客户端/服务器架构

## 2.P2P架构

- 通常没有服务器

- 任意的终端直接通讯

- 终端互相提供服务

- 终端的网络连接是断断续续的，IP也是动态变化的，管理非常复杂

## 3.进程通信

- 主机内的进程通信：进程间通信

- 主机间的进程通信：交换报文

## 4.应用程序对网络服务的需求

|应用|应用层协议|传输层协议|
|-|-|-|
|文件传输|FTP|TCP|
|e-mail|SMTP,IMAP,POP3|TCP|
|Web|HTTP/1.1,HTTP/2,HTTP/3|TCP|
|网络电话|SIP,RIP|TCP/UDP|
|流媒体|HTTP,DASH|TCP/UDP|
|交互式游戏|WOW,FPS|TCP/UDP|

## HTTP

### 1.传输时延和传播时延

- 传输时延：将一个分组的所有比特全部推到（发到）链路上所需的时间 = 分组大小 / 链路带宽

- 传播时延：一旦一个比特被推入链路，传输到目的节点所需要的时间 = 距离 / 传播速率

### 2.非持续HTTP

每个对象的HTTP响应时间= 建立TCP连接所需的RTT+ HTTP请求/响应所需的RTT+ 对象传输时间= 2RTT + 传输时间(每个文件需要两个RTT)

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%201.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%201.png" width="461" alt="image.png"></a>

### 3.持续HTTP

1. 持续HTTP/1.1

    先到先服务导致head-of-line blocking问题：小对象要等排在前面的大对象传输完，响应时间长

    ①每个对象的HTTP**响应时间** = RTT + 传输时间（除第一个对象以外）

    ②HTTP服务端口号80，HTTPS服务端口号443

    <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%202.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%202.png" width="620" alt="image.png"></a>

1. 持续HTTP/2

     根据客户端指定的优先级决定对象的传输顺序将对象分割成小块，交替传输

    <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%203.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%203.png" width="620" alt="image.png"></a>

## Email

- 邮件发送协议SMTP

- 邮件访问协议IMAP/POP3

## DNS

### 域名与URL的区别

如下图域名指：www.server.com，URL是一整段

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/2020040700332932.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/2020040700332932.png" width="336" alt="2020040700332932.png"></a>

### DNS域名解析

- 迭代查询

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%204.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%204.png" width="486" alt="image.png"></a>

- 递归查询

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%205.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%205.png" width="491" alt="image.png"></a>

# 传输层

## TCP与UDP

### 区别

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%206.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%206.png" width="507" alt="image.png"></a>

### TCP

#### 基本内容

1. 识别：由四元组<源IP地址，源端口号，目的IP地址，目的端口号>识别

2. 解决差错问题：校验和计算并在发回时设置ACK=1

3. 解决丢包问题：超时重传、快速重传（收到3个冗余ack）、

4. 信道利用率

    <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%207.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%207.png" width="436" alt="image.png"></a>

1. 滑动窗口

    发送窗口 + 接收窗口 < M

1. 回退n步

    2. 累计确认，收到的最大确认号之前的分组都正确接收

    3. 不缓存失序分组，接收窗口为1

    4. 序号有n比特位，发送窗口大小

    ```math
    2^{n}-1
    ```

1. 选择重传

    2. 逐个确认：对序号为n的分组的确认，表示接收方已正确接收该分组。

    3. 失序分组被缓存，不需要重传

    4. 序号有n比特位，发送窗口大小

    ```math
    2^{n-1}
    ```

#### 报文段结构

1. 选项字段

    2. ACK：确认字段中的值有效

    3. SYN：用于建立连接

    4. FIN：用于拆除连接

5. 数据长度≤MSS（Maximum Segment Size 最大报文段长度）

    <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%208.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%208.png" width="305" alt=""></a>


1. 超时间隔

    - 参数典型取值a=1/8

    ```math
    RTT估计=(1-\alpha)*RTT估计+\alpha*RTT样本
    ```

    RTT偏差

    - 参数典型取值𝛽=0.25

    ```math
    RTT偏差=(1-\beta)*RTT偏差+\beta*|RTT样本-RTT估计|
    ```

    超时间隔

    ```math
    超时间隔=RTT估计+4RTT偏差
    ```

#### 拥塞控制

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%209.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%209.png" width="618" alt=""></a>


<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2010.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2010.png" width="620" alt=""></a>


### UDP

1. 校验和：求和取反

    接收方：求和结果16位全1，则不会发现错误

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2011.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2011.png" width="256" alt="image.png"></a>



# 网络层

## 网络层概述

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2012.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2012.png" width="620" alt=""></a>


- 控制平面：路由选择，管理

- 数据平面：转发



## 数据平面

### IP数据报格式

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2013.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2013.png" width="373" alt="image.png"></a>

- 首部长度：取值*4字节，例：最小值0101→5，5*4=20字节*

- 服务类型：区分不同应用的数据报，以提供不同类型的服务

- TTL：分组寿命，路由器每转发一次IP数据报TTL-1，为0则丢弃

- 上层协议：6表示TCP，17表示UDP



### IP地址

#### **结构：子网部分+主机部分**

### 划分方式

1. 分类编址

    <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2014.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2014.png" width="620" alt="image.png"></a>

    |类别|网络部分长度|网络个数|每个网络的主机个数|
|-|-|-|-|
|A|1字节（首位用于表示类别）|2^7-2=128-2|2^24 – 2 = 16777216 – 2|
|B|2字节（前2位表示类别）|2^14-2=16384-2|2^16 – 2 = 65536 – 2|
|C|3字节（前3位表示类别）|2^21-2=2097152-2|2^8 – 2 = 256 – 2|

    1. A类网络部分全0代表任何地址，全1代表回环测试地址（0.-.-.-和127.-.-.-）

    2. B类网络部分全0和全一都是保留地址（128.0.-.-和191.255.-.-）

    3. C类网络部分全0和全一都是保留地址（192.0.0.-和223.255.255.-）

4. 无类别编址：CIDR

    5. 格式a.b.c.d/x，x表示网络部分的位数（不是子网掩码位数）

    6. 主机号全0：网络地址

    7. 主机号全1：广播地址

### IP地址与子网

1. 路由转发：最长前缀匹配

2. 划分地址块

3. 路由广播

    <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2015.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2015.png" width="620" alt="image.png"></a>

1. 地址聚合

    2. 缩小路由表

    3. 减少路由信息的广播代价

    <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2016.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2016.png" width="620" alt="image.png"></a>



### 获取IP地址

#### 手动配置

#### DHCP自动获取

1. 主机广播“DHCP Discover”报文

2. DHCP服务器以广播方式响应“DHCP Offer”报文

3. 主机广播“DHCP Request”报文

4. DHCP服务器以单播方式响应“DHCP ACK”报文

#### DHCP协议其他用途

- 获取网络掩码、广播地址、DNS服务器、默认网关



### 网络地址转换NAT

1. 替换源地址：用端口号区分私有网络内部的设备（LAN IP地址，端口号）→（WAN IP地址，新端口号）

2. 在NAT转换表中添加条目

3. 替换目的地址（LAN IP地址，端口号）←（WAN IP地址，新端口号）

    <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2017.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2017.png" width="620" alt="image.png"></a>



### IPv6

#### 书写规则

1. 16位段起始0必须压缩，错误示范：2001:0db8::1:0:0:1

2. “::”必须最大程度压缩，不能用于1个16位全0段，如果多个可替换则替换最先出现的最长的段，错误示范：2001:db8:0:0:1::1

3. 必须使用小写字符，错误示范：2001:DB8::1:0:0:1

### 数据报格式

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2018.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2018.png" width="361" alt="image.png"></a>

- 40字节首部

- 流量类型（服务类型）：区分不同服务

- 下一个首部：标识下一个扩展首部或上层协议首部

- 跳限制：类似IPv4的TTL

- 在数据部分前可能还含有扩展首部

### 几个特殊地址

- 站点本地地址：FFC0::/10

- 回环地址：::1/128

- 链路本地地址：FF80::/64

- IPv6因特网地址：2001::/16

- 6to4过渡地址：2002::/16

- 组播地址（广播）：FF00::/8



## 数据平面

### 路由算法分类

- 集中式

    - 每个路由器都有完整的拓扑，链路开销

    - 链路状态算法——Dijkstra算法

- 分布式

    - 每个路由器只知道邻居节点，以及与邻居节点之间的链路开销

    - 迭代地与邻居交换信息，并行计算

    - 距离向量算法——DV算法

### 距离向量路由选择算法

- Bellman-Ford公式

    <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2019.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2019.png" width="391" alt="image.png"></a>

### 可扩展的路由选择

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2020.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2020.png" width="620" alt="image.png"></a>

- AS内路由选择协议

    - OSPF：链路状态路由算法

        - 利用链路状态算法

            - 需要广播链路状态分组

            - 每个节点构建网络拓扑

            - 利用Dijkstra算法计算路由

        - 路由器向AS内的所有其他路由器广播链路状态信息

        <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2021.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2021.png" width="620" alt="image.png"></a>

    - RIP：距离向量路由算法

- AS间路由选择协议

    - BGP：边界网关协议

### ICMP

- 主机和路由器用来沟通网络层的信息

    - 差错报告

    - Ping程序：回显请求/应答

    - Traceroute程序

- ICMP的报文由IP承载

    - IP的上层协议号为1



# 链路层

## 链路层概述

- 节点：主机、路由器、交换机、AP

- 链路：连接相邻节点的通信信道

    - 有线/无线链路

    - 广播/点对点链路

- 所有节点都有链路层协议

- 不同链路可能使用不同协议

    - 以太网协议

    - 点到点协议

    - 4G/5G的链路层协议

    - WiFi的链路层协议

## 差错检验

### 奇偶校验

- 奇校验：添加一个EDC位，使得D+EDC中1总共出现奇数个1

- 偶校验：添加一个EDC位，使得D+EDC中1总共出现偶数个1

在连续差错的情况下，使用单比特奇偶校验时，未检测出差错的概率是50%

### 循环冗余校验

- 给定D

- 给定r，和一个r+1位的生成多项式G

- 求一个r位的校验码R，使得加上校验位以后的数据D*2r ⊕ R能被G整除

- 在接收方，如果收到的数据不能被G整除，即检测出了差错；否则，没有检测出差错

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2022.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2022.png" width="433" alt="image.png"></a>

## 多路访问

### 多路访问的三类方法思想

- 信道划分协议

    - 将信道划分为小片

    - 将信道分给节点独享

- 随机接入协议

    - 不划分信道，允许碰撞

    - 能从碰撞中恢复

- 轮流协议

    - 大家商量着轮流地单独使用

#### 信道划分呢协议

- TDMA (Time Division Multiple Access)

    - 节点轮换着使用信道，每次使用的时间很短

    - 假如有N个节点共享信道，就将时间帧划分成N个时隙，

    - 分给N个节点每个节点只在分配给它的时隙内，独享信道

- FDMA (Frequency Division Multiple Access)

    - 将R bps信道划分成不同的频段，每个信道的带宽为R/N

    - 将频段分配给N个节点

优点：不会发生碰撞

缺点：分配给某个节点的时隙/频段，别的节点不可以使用，节点的传输速率被限制在R/N bps

- CDMA (Code Division Multiple Access)

    - 为每个节点分配一种不同的编码，编码之间相互正交

    - 类似于每个人用一种不同的语言

#### 随机接入协议

- 载波监听多路访问CSMA

- 碰撞检测CD

1. NIC收到来自网络层的数据报，封装成帧

2. 如果NIC检测到信道空闲，则发送帧；否则，等待直到信道空闲，然后发送（载波监听CS）

3. 如果NIC在发送过程中没有检测到冲突，则传输成功；否则，停止传输（冲突检验CD）

4. 中止后，NIC进入二进制指数退避过程

    5. 在该帧经历了一连串m次碰撞后，节点随机地从{0,1,2,…, 2^m-1}中选择一个K值，NIC等待K·512比特时间之后，回到步骤2

- CSMA/CD效率

    - t_prop = 两个节点之间传播时延的最大值

    - t_trans = 最大长度帧的传输时间

    ```math
    efficiency=\frac{1}{1+5t_{prop}/t_{trans}}
    ```

- **传播时延 <= 传输时延 / 2**

#### 轮流协议

- 蓝牙协议

## MAC地址

- 主机和路由器的每个接口有IP地址，也有MAC地址

- **交换机接口没有IP地址，也没有MAC地址**

### 地址解析协议（ARP）



# 物理层

## Nyquist定理

- 采样率>信号最高频率的两倍

- 无噪信道

- 信道的最大数据速率

```math
Max= 2Blog_2V bits/sec
```

## Shannon

- 有噪信道

- 信道的最大数据速率

```math
Max=Blog_2(1+\frac{S}{N})bits/sec
```
