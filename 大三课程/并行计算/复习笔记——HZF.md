# 并行计算机结构模型

- 大型并行机系统

    - 单指令流多数据流（SIMD, Single-Instruction Multiple-Data）

    - 并行向量处理机（PVP, Parallel Vector Processor）

    - 对称多处理机（SMP, Symmetric Multiprocessor）

    - 大规模并行处理机（MPP, Massively Parallel Processor）

    - 分布共享存储多处理机（DSM, Distributed Shared Memory）

    - 工作站机群（COW, Cluster of Workstations)

## 单指令流多数据流SIMD

- 由一个控制器和多个运算器组成

- 多个运算器在控制器的控制下，各自对分配来的数据并行地完成同一条指令所规定的操作

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image.png" width="620" alt="image.png"></a>

## 并行向量处理机PVP

- 少量的高性能的定制向量处理器VP

- 专门设计的交叉开关互连

- 共享存储

- 通常不使用高速缓存，配有大量的向量寄存器

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%201.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%201.png" width="277" alt="image.png"></a>

## 对称多处理机SMP

- 结构对称

- 共享存储，处理器通过读/写共享变量通信

- 单地址空间

- 高速缓存及其一致性

- 内存瓶颈限制

- 个人理解：相当于多核计算机





<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%202.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%202.png" width="277" alt="image.png"></a>



<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%203.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%203.png" width="429" alt="image.png"></a>

## 大规模并行处理机MPP

- 大量的商用处理器，可扩放性好

- 物理上**分布的分布式**存储器

- 高带宽低延迟的定制互联网络

- 消息传递方式通信

- 个人理解：相当于很多台电脑（处理器，不是普通PC，专用的高性能处理器）通过一个专用的网线相连，每台电脑都有自己的存储（内存，不是硬盘），所以说物理上是分布的；这个局存的数据其他电脑无法访问只能通过消息传递（显式的发送，需要封装，比如添加数据报）

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%204.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%204.png" width="384" alt="image.png"></a>

## 分布共享存储处理机DSM

- 由各个**局存构成全局**地址空间

- 定制互联网络

- 基于目录DIR的高速缓存一致性

- 系统软/硬件提供单一地址编程空间

- 个人理解：相当于MPP的一个升级，通过DIR目录可以知道各个局存的数据，可以通过共享存储的方式去读取（直接读地址，不需要封装），速度比消息传递快

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%205.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%205.png" width="359" alt="image.png"></a>

## 工作站机群COW

- 每个节点都是一台完整的PC机或工作站（无头工作站）

- 低成本标准商用互连网络

- 分布存储，松散耦合结构

- 易搭建，投资风险小

- 个人理解：真正意义的独立计算机，Bridge上方就是CPU+内存，然后与LD（locak disk，硬盘）相连，通过网卡连接网络，相当于有一个控制的局域网来统一分配电脑计算任务（计算机安全导论：僵尸）

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%206.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%206.png" width="430" alt="image.png"></a>

## 结构总览

|属性|PVP|SMP|MPP|DSM|COW|
|-|-|-|-|-|-|
|结构类型|MIMD|MIMD|MIMD|MIMD|MIMD|
|处理器类型|专用定制|商用|商用|商用|商用|
|互连网络|定制交叉开关|总线、交叉开关|定制网络|定制网络|商用网络（以太、ATM）|
|通信机制|共享变量|共享变量|消息传递|共享变量|消息传递|
|地址空间|单地址空间|单地址空间|多地址空间|单地址空间|多地址空间|
|系统存储器|集中共享|集中共享|分布非共享|分布共享|分布非共享|
|访存模型|UMA|UMA|NORMA|NUMA|NORMA|
|代表机器|Cray C-90, Cray T-90，银河1号|IBM R50, SGI Power Challenge，曙光1号|Intel Paragon， IBM Option White，曙光1000/2000|Stanford DASH, Cray T3D|Berkeley NOW, Alpha Farm|

# 并行计算机访存模型

- 均匀存储访问UMA（Uniform Memory Access）

- 非均匀存储访问NUMA（Non-Uniform Memory Access）

- 全高速缓存存储访问COMA（Cache-Only Memory Architecture）

- 高速缓存一致性非均匀存储访问CC-NUMA（Cache-Coherent Non-Uniform Memory Access）

- 非远程存储访问NORMA（No-Remote Memory Access）

## 均匀存储访问UMA

- 物理存储器被所有处理器均匀共享

- 所有处理器访问任何存储字取相同的时间

- 每台处理器可带私有高速缓存

- 外围设备也可以一定形式共享

- 例子：PVP、SMP

- 个人理解：存储空间比如硬盘是在一个外部的空间，处理器都需要通过总线或其他连接方式去访问，理论上的访问时间都是一致的

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%207.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%207.png" width="617" alt="image.png"></a>

## 非均匀存储访问NUMA

- 共享存储器在物理上分布在所有**处理器**中，所有本地存储器的集合组成了全局地址空间

- 处理器访问存储器的时间是不一样的

    - 访问本地存储器或群内共享存储器较快

    - 访问外地存储器或全局共享存储器较慢

- 每台处理器可带私有高速缓存，外设也可以某种形式共享

- GSM（可能的解释）：Global Shared Memory 全局共享存储

- CSM（可能的解释）：Cluster Shared Memory 群内共享存储

- CIN：Converged interconn Network 群内互连网络

- 例子：DSM 分布共享存储器

- 个人理解：存储空间不再只有全局（GSM），局部的集群有自己的CSM，通过CIN来内部通信，速度会比全局互联要快





<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%208.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%208.png" width="364" alt="image.png"></a>



<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%209.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%209.png" width="386" alt="image.png"></a>

## 全高速缓存存储访问COMA

- 各处理器节点中**没有存储层次**结构，全部**高速缓存（Cache）**组成了全局地址空间

- 利用分布的**高速缓存目录D**进行远程高速缓存的访问

- COMA中的高速缓存容量一般大于2级高速缓存容量

- 使用COMA时，数据开始时可任意分配，因为在运行时他最终会被迁移到要用的地方（高速缓存一致性）

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2010.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2010.png" width="230" alt="image.png"></a>

## 高速缓存一致性非均匀存储访问CC-NUMA

- 大多数使用基于目录的高速缓存一致性协议

- 保留SMP结构易于编程的优点，也改善常规SMP的可扩放性

- 实际上是一个DSM系统

- 最显著的优点是程序员无需明确地在节点上分配数据

    - 系统的软硬件开始时自动在各节点分配数据

    - 运行期间，高速缓存一致性硬件会自动将数据迁移到要用它的地方

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2011.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2011.png" width="587" alt="image.png"></a>

## 非远程存储访问NORMA

- 所有存储器是私有的

- 绝大数NORMA都不支持远程存储器的访问

- 在DSM中，NORMA就消失了（因为DSM通过Dir将局部内存变成全局，因此不可避免出现远程存储访问）

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2012.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2012.png" width="317" alt="image.png"></a>

## 总结存储访问

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2013.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2013.png" width="546" alt="image.png"></a>

## 高速缓存一致性

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2014.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2014.png" width="539" alt="image.png"></a>

- 各个处理器的高速缓存（L1）中的数据副本保持一致

- 高速缓存写策略

    - 写直达：CPU执行写操作时，把数据同时写入Cache与主存

    - 写回：CPU数据只写入Cache，仅当替换时，才把修改过的Cache行写回贮存

- 高速缓存不一致的原因

    - 共存可写数据

    - 进程迁移

    - 绕过高速缓存的I/O操作

## MESI协议

每个缓存行状态用2bit进行存储

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2015.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2015.png" width="620" alt="image.png"></a>

- 状态变化例题

    <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2016.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2016.png" width="498" alt="image.png"></a>

    <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2017.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2017.png" width="495" alt="image.png"></a>

- 监听机制

    - 每个CPU都可以感知其他CPU的行为，比如读、写某个缓存行，这就是监听机制。所有的缓存行（除了Invalid状态）都需要监听自己和其他CPU对相应的缓存行的读写操作，也称触发事件，从而根据触发事件和自身状态，进行状态的转换





<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2018.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2018.png" width="589" alt="image.png"></a>



<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2019.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2019.png" width="553" alt="image.png"></a>

## 基于目录的协议

- 适用于多级互连网络连接的多处理机系统

- 使用一个目录来记录共享数据的所用高速缓存行的位置和状态

- M：内存 D：目录 C：Cache（缓存行） P：处理器

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2020.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2020.png" width="582" alt="image.png"></a>

# 互连网络

常规定义：

- 节点度

    - 射入或射出一个节点的边数

    - 在单向网络中，入射和出射边之和（入度+出度）

- 网络直径：网络中任何两个节点之间的**最长距离**，即最大路径数

- 对剖宽度：对半分网络所必须移去的**最少边数**

- 对称：从任一节点观看网络都一样

## 静态互连网络

### 一维线性阵列

- 最简单、最基本的互连方式

- 每个节点只与其**左、右近邻**相连，也叫**二近邻连接**

- N个节点用N-1条边串接

    - 内节点度为2（除去首尾）

    - 网络直径N-1

    - 对剖宽度1

    - 链路数N-1

- 当首、尾节点相连时可构成循环移位器，在拓扑结构上等同于环

    - 单向的或双向的

    - 节点度恒为2

    - 直径：⌊N/2⌋(双向环)或为N-1(单向环)

    - 对剖宽度为2

    - 链路数N

### 二维网孔

#### 2-D网孔

- 每个节点只与其上、下、左、右的近邻相连（边界节点除外）

    - 节点度为4

    - 网络直径$`2(\sqrt{N}-1)`$

    - 对剖宽度$`\sqrt{N}`$

    - 链路数$`2(N-\sqrt{N})`$

#### Illiac网孔

- 在垂直方向向上带环绕，水平方向呈蛇状，就变成了Illiac网孔

    - 节点度为4

    - 网络直径$`\sqrt{N}-1`$

    - 对剖宽度$`2\sqrt{N}`$

    - 链路数2N

#### 2-D环绕网孔

- 垂直和水平方向均带环绕，则变成2-D环绕

    - 节点度为4

    - 网络直径$`2\lfloor\sqrt{N}/2\rfloor`$

    - 对剖宽度$`2\sqrt{N}`$

    - 链路数2N

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2021.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2021.png" width="620" alt="image.png"></a>

### 树

#### 二叉树

- 除了根、叶节点，每个内节点只与其父节点和两个子节点相连

    - 节点度为3（非根、叶节点）

    - 网络直径$`2(\lceil \log_{}{N}\rceil-1)`$（仅在满二叉树或左右子树高度一致的情况正确）

    - 对剖宽度为1

    - 链路数N-1

#### 星形网络

- N-1个点连接一个中心点

    - (最大)节点度为N-1

    - 网络直径2

    - 对剖宽度$`\lfloor N/2 \rfloor`$

    - 链路数N-1

#### 胖树（非标准答案，仅供参考）

- 节点的通路自叶向根逐渐变宽

    - (最大）节点度$`2(\lceil \log_{}{N}\rceil-1)`$

    - 网络直径$`2(\lceil \log_{}{N}\rceil-1)`$

    - 对剖宽度$`\lceil \log_{}{N}\rceil-1`$

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2022.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2022.png" width="567" alt="image.png"></a>

### 超立方

#### 立方

- 一个n-立方由 $`N=2^n`$ 个顶点组成

    - 节点度为n

    - 网络直径n

    - 对剖宽度N/2

    - 链路数nN/2

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2023.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2023.png" width="326" alt="image.png"></a>

#### 立方环

- 将n-立方的每个顶点代之以一个环

    - 节点度n

    - 网络直径$`2n-1+\lfloor n/2 \rfloor`$

    - 对剖宽度$`N/2n`$

    - 链路数3N/2

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2024.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2024.png" width="385" alt="image.png"></a>

### 嵌入

- 将网络中的各节点映射到另一个网络中去

- 膨胀系数

    - 描述嵌入的质量

    - 被嵌入网络中的一条链路在所要嵌入的网络中对应所需的最大链路数

- 完美嵌入

    - 膨胀系数系数为1

    - 环网可完美嵌入到2-D环绕网中

    - 超立方网可完美嵌入到2-D环绕网中





<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2025.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2025.png" width="446" alt="image.png"></a>



<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2026.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2026.png" width="612" alt="image.png"></a>

### 静态互联网络总结

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2027.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2027.png" width="620" alt="image.png"></a>

## 动态互连网络

[【体系结构系列】动态互连网络_staran网络-CSDN博客](https://blog.csdn.net/weixin_43934607/article/details/111680075)


### 总线系统

PPT里啥都没讲

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2028.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2028.png" width="549" alt="image.png"></a>

### 交叉开关

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2029.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2029.png" width="354" alt="image.png"></a>

### 多级互连网络

- 由单级交叉开关级联起立形成

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2030.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2030.png" width="284" alt="image.png"></a>

#### Ω网络

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2031.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2031.png" width="620" alt="image.png"></a>

指向记忆：每一轮都是一样的，记第一轮，二进制值循环左移1位，例如：001(1)→010(2)，011(3)→110(6)（区别Batcher（根据双调序列画图判断）、蝶式FFT（输入间隔$`2^{\log n - k}`$））

### 动态互连网络总结

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2032.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2032.png" width="620" alt="image.png"></a>

# 选路方法

## X-Y选路法

- 算法: 二维网孔上的X-Y选路算法

- 总结：先x走完再走y

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2033.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2033.png" width="425" alt="image.png"></a>

## E-立方选路法

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2034.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2034.png" width="620" alt="image.png"></a>

- 例题：

    <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2035.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2035.png" width="620" alt="image.png"></a>

# 开关技术

## 信包传输

性能参数

- 启动时间$`t_s`$

    - 包括打包、执行选路算法和奖励通信界面的时间

- 节点延迟时间$`t_h`$

    - 包头穿越网络中**两直接相连的处理器**所需时间

- 字传输时间$`t_w`$

    - 传输每个字的时间，带宽的倒数

- 链路长度$`l`$

- 信包长度$`m`$

### 存储转发（SF）选路

- 在传输过程中，中间节点必须收齐且存储在缓冲器中，它才可能传向一下节点

- 总通信时间

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2036.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2036.png" width="620" alt="image.png"></a>

### 切通（CT）选路

- 中间节点只备有很小的片缓冲器，一旦收到包头就传至下一节点

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2037.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2037.png" width="365" alt="image.png"></a>

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2038.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2038.png" width="291" alt="image.png"></a>

## 单一信包一到一传输

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2039.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2039.png" width="570" alt="image.png"></a>

## 一到多播送

### SF

#### 环

约定环是双向的，且每个处理器一次只能发送一条信包

```math
t_{one-to-all}(SF)=(t_s+mt_w)⌈𝑝/2⌉
```

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2040.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2040.png" width="408" alt="image.png"></a>

#### 环绕网孔

- 先完成一行中的播送

- 再同时进行各列中的播送

- 理解：和环基本一致，可以看成先是行内的环，然后同时进行列的各个环

```math
t_{one-to-all}(SF)=2(t_s+mt_w)⌈𝑝/2⌉
```

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2041.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2041.png" width="411" alt="image.png"></a>

#### 超立方

- 从高维到低维，依次进行播送

```math
t_{one-to-all}(SF)=(t_s+mt_w)logp
```

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2042.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2042.png" width="460" alt="image.png"></a>

### CT

#### 环

- 将超立方上的播送算法直接映射到环上

    - 首先发送信包至p/2远的处理器

    - 其次已收到信包的处理器将它发送至p/4远的处理器

```math
t_{one-to-all}(CT)=\sum\limits_{i=1}^{\log p}(𝑡_𝑠+𝑚𝑡_𝑤+t_h \frac{p}{2^i})=t_slogp+mt_wlogp+t_h(p-1)
\approx(t_s+mt_w)logp
```

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2043.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2043.png" width="316" alt="image.png"></a>

#### 环绕网孔

- 先完成一行中$`\sqrt{p}`$个处理器间的播送

- 再同时进行各列中$`\sqrt{p}`$个处理器间的播送

- 理解：还是环×2

```math
t_{one-to-all}(CT)=(t_s+mt_w)\log p+2t_h (\sqrt{p}-1)
```

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2044.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2044.png" width="462" alt="image.png"></a>

#### 超立方

- 从高维到低维，依次进行播送

```math
t_{one-to-all}(CT)=(t_s+mt_w)logp
```

## 多到多播送

### SF

#### 环

- 一系列以流水线方式工作的p个处理器将各自的信包依次同向传递

```math
t_{all-to-all}(SF)=(t_s+mt_w)(p-1)
```

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2045.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2045.png" width="396" alt="image.png"></a>

#### 环绕网孔

- 先按行进行多到多播送

- 再进列进行多到多播送

- 注意：此时的列播送的数据量和行不一样，因此不再是简单的乘2

```math
t_{all-to-all}(SF)=2t_s(\sqrt{p}-1)+mt_w(p-1)
```

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2046.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2046.png" width="559" alt="image.png"></a>

#### 超立方

- 按超立方的维**成对**处理器交换数据（此处的处理方式不一样了，不再是一个方向）

- 各处理器中的信包大小每次加倍

```math
t_{all-to-all}(SF)
=\sum\limits_{i=1}^{\log p} (t_s+2^{i-1}mt_w)=t_s\log p+mt_w(p-1)
```

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2047.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2047.png" width="523" alt="image.png"></a>

# 并行计算性能评测

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2048.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2048.png" width="620" alt="image.png"></a>

## Amdahl定律

**固定负载的加速公式**

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2049.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2049.png" width="385" alt="image.png"></a>

公式理解：要计算的东西就这么多（固定负债），能并行的部分越多（串行越少），加速比越大

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2050.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2050.png" width="620" alt="image.png"></a>

- 参数解释

n: 并行系统中处理器数
W: 问题规模(计算负载、工作负载，定义为给定问题的总计算量)
Ws: 应用程序中的串行分量
Wp: W中可并行化部分
Ws+Wp=W
f: 串行分量比例
f =Ws/W
Ts: 串行分量的执行时间
Tp: 并行分量的执行时间
S: 加速比
E: 效率

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2051.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2051.png" width="614" alt="image.png"></a>

结合图表可以看到，随着串行占比上升加速比越来越低

- Wo为额外开销

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2052.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2052.png" width="498" alt="image.png"></a>

此处为什么Wo·n/W，这是因为实际代入f的时候是Ws/W=f，因为前面的式子不影响因此不写，但此处这一项消不掉

## Gustafson定律

**固定计算时间的加速公式**

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2053.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2053.png" width="605" alt="image.png"></a>

公式理解：计算相同的时间，并行的处理器数目越多，加速比越大

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2054.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2054.png" width="620" alt="image.png"></a>

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2055.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2055.png" width="592" alt="image.png"></a>

- Wo为额外开销

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2056.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2056.png" width="268" alt="image.png"></a>

# PRAM模型

- 不允许同时读和同时写（PRAM-EREW）

    - 不允许两个处理器在同一时间访问同一存储单元，但允许访问不同的存储单元

- 允许同时读不允许同时写（PRAM-CREW）

- 允许同时读和同时写(PRAM-CRCW)，需解决写冲突

    - 公共: 只允许所有的处理器同时写相同的值

    - 优先: 只允许最优先的处理器先写

    - 任意: 允许任意处理器自由写

## PRAM上的求和算法

运行时间t(n)=O(logn)

处理器数p(n)=n/2

成本c(n)=O(nlogn)=t(n)*p(n)

总运算量W(n)=n-1

加速比S(n)=O(n/log⁡n )



- 优点

    - 适合于并行算法的表达、分析和比较

    - 使用简单，隐含了通信和同步等细节

    - 易于设计算法，稍加修改便可运行在不同的并行计算机上

    - 可推广，加入一些诸如同步和通信等需要考虑的问题

- 缺点

    - 所有的指令均按锁步方式操作，很费时

    - 共享单一存储器的假定不适合于分布存储的MIMD机器

    - 假设每个处理器均可在单位时间内访问任何存储单元而略去存取竞争和有限带宽等是不现实的



## 归约

- 用途：求总和、最大值、计数等

- 串行算法时间复杂度：O(n)





- 并行算法

    - 处理器数：n/2

    - 运行时间：O(logn)

    - 处理器数为p时



<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2057.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2057.png" width="242" alt="image.png"></a>

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2058.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2058.png" width="489" alt="image.png"></a>

## 扫描

- 用途：求前缀和等

- 串行算法时间复杂度：O(n)





- 并行算法1

    - 处理器数：n/2

    - 运行时间：O(logn)

    - 处理器数为p时



<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2059.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2059.png" width="213" alt="image.png"></a>

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2060.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2060.png" width="461" alt="image.png"></a>

- 左子树前缀和=父亲前缀和-右子树和

- 右子树前缀和=父亲前缀和

- 注意：实际输入数据的位置为a[8]-a[15]，最终前缀和会存回自身，a[1]-a[7]为中间数据







- 并行算法2

    - 处理器数：n

    - 运行时间：O(logn)



<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2061.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2061.png" width="194" alt="image.png"></a>

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2062.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2062.png" width="620" alt="image.png"></a>

## 矩阵乘法

- 串行算法时间复杂度：O(n3)





- 并行算法1

    - 处理器数：$`n^2`$

    - 运行时间：O(n)

    - 理解：i、j两层并行



<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2063.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2063.png" width="237" alt="image.png"></a>





- 并行算法2

    - 处理器数：$`n^3`$

    - 运行时间：O(logn)

    - 理解：全并行，可以得到每个点的全部所需的值，但是需要logn的复杂度进行归约求和



<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2064.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2064.png" width="242" alt="image.png"></a>

## 串匹配

- [m]是否在a[n]中出现？

- 简单串行算法时间复杂度：O(mn)

- KMP算法时间复杂度：O(m+n)







- 并行算法1

    - 处理器数：n

    - 运行时间：O(m)

    - 理解：主串每一位开始的子串同时进行匹配



<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2065.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2065.png" width="199" alt="image.png"></a>





- 并行算法2

    - 处理器数：mn

    - 运行时间：O(1)

    - 理解：同时处理每个子串的每一位，只要有一位不相等则子串不相等



<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2066.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2066.png" width="208" alt="image.png"></a>

## 数组的秩

### 无序数组的秩

求无序数组总小于x的元素个数

- 串行算法时间复杂度：O(n)





- 并行算法

    - 处理器数：n

    - 运行时间：O(logn)

    - 处理器数为p时

    - 理解：并行计算数组每一位是否小于，是则置为1，采用**归约求和**即可

### 有序数组的秩

求有序数组a[n]中小于x的元素个数

哑元：a[0]=-∞, a[n+1]=+∞



<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2067.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2067.png" width="238" alt="image.png"></a>

- 串行算法时间复杂度：O(logn)





- 并行算法1

    - 处理器数：n

    - 运行时间：O(1)

    - 处理器数为p时

    - 理解：同时处理所有区间



<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2068.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2068.png" width="204" alt="image.png"></a>

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2069.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2069.png" width="445" alt="image.png"></a>





- 并行算法2

    - 处理器数：$`\sqrt{n}`$

    - 运行时间：O(1)

    - 理解：本质逻辑与上方一致，通过两轮并行减少处理器使用



<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2070.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2070.png" width="225" alt="image.png"></a>

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2071.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2071.png" width="620" alt="image.png"></a>

## 归并

将有序数组a[m]和b[n]归并为有序数组c[m+n]

哨兵：a[m]=+∞, b[n]=+∞

- 串行算法时间复杂度：O(m+n)

    - 默认a、b都是单调的，且单调性一致

### Batcher定理

   任意一个长为2n的双调序列A从中间切成两半，分成等长的两个序列X和Y，然后X和Y相同位置的元素xi与yi比较，小的放到Min序列，大的放到Max序列。由此得到的Max序列和Min序列也是双调序列。且Min序列的每个元素小于或等于Max序列的每个元素。





- 并行算法1

    - 处理器数：m+n

    - 运行时间：O(log(m+n))



<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2072.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2072.png" width="280" alt="image.png"></a>

- 例题

    利用归并排序，画出能排序8个数的基于Batcher比较器的双调排序网络。假设输入为2,4,7,3,6,5,8,1，标出每个Batcher比较器的输入和输出。

    注意这里是任意序列输入，因此需要先调整为双调，调整双调过程中是将段调整为单调（增），如果两个单调的合并，将后一个反转即可

    <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2073.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2073.png" width="564" alt="image.png"></a>





- 并行算法2

    - 处理器数：p(常数)

    - 平均运行时间：O(n/p)

    - 理解：u分段，v查找分段位置，然后就会得到p个段，在段内归并



<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2074.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2074.png" width="343" alt="image.png"></a>

## 排序

### 插入排序





- 串行算法时间复杂度：O(n2)

    - 处理器数：n

    - 运行时间：O(n)

    - 理解：先并行找插入位置（求秩），复杂度为1，然后将插入之后的数据后移



<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2075.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2075.png" width="295" alt="image.png"></a>

### 选择排序





- 串行算法时间复杂度：O(n2)

    - 处理器数：n2

    - 运行时间：O(logn)



<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2076.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2076.png" width="318" alt="image.png"></a>

### 快速排序

二叉排序树法

主要步骤

- 竞争成为根节点（谁都可以，根据题目要求，比如要完全二叉树，这时候答案应该唯一）

- 根节点的左子节点小于根，右子节点大于根（还是竞争，根据题目要求）

- **竞争失败的节点需要将父节点指向胜利者**

- 例题

    给定序列(3, 9, 5, 8, 0, 1, 4)，若运行PRAM-CRCW模型上的快速排序算法后得到了一颗完全二叉树，写出执行过程中数组*f*、*LC*、*RC*的变化。

    <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2077.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2077.png" width="312" alt="image.png"></a>

## PSRS

算法描述

- 均匀划分: n个元素均匀地划分成p段，每台处理器有n/p个元素

- 局部排序: 各处理器利用**串行排序**算法，排序n/p个数

- 正则采样: 每台处理器各从自己的有序段中选取p个样本元素(各段的第0、$`n/p^2`$、$`2n/p^2`$、…个元素)

- 样本排序: 用一台处理器将所有$`p^2`$个样本元素用**串行排序**算法排序之

- 选择主元: 用一台处理器从$`p^2`$个样本元素中选取p-1个主元(第p、2p、…个元素)

- 主元划分: 各处理器按主元将各自的有序段划分成p段

- 归并排序: 各处理器对各段施行**归并排序**

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2078.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2078.png" width="620" alt="image.png"></a>

时间复杂度分析：

- 均匀划分:1

- 局部排序: $`\frac{n}{p}\log \frac{n}{p}`$ （串行快排）

- 正则采样:p（每个处理器内取p个）

- 样本排序: $`p^2 \log p^2`$（串行快排）

- 选择主元: p-1（单处理器取p-1个）

- 主元划分: $`(p-1)\log \frac{n}{p}`$ （有p-1个值要插入，每个值相当于在串行找有序数组的秩（二分搜索））

- 归并排序: 各处理器对各段施行归并排序（串行p路归并，维护一个最小堆$`\log p`$，排序$`\frac{n}{p}`$个数（平均每个处理器是这么多））

# 矩阵乘法

## 简单并行分块乘法

分块

- A, B, C分成 $`p=\sqrt{p}×\sqrt{p}`$ 的方块阵$`A_{i,j}`$, $`B_{i,j}`$, $`C_{i,j}`$，大小均为$`\frac{n}{\sqrt{p}}×\frac{n}{\sqrt{p}}`$

- 通信（多到多播送）：

    - 每行处理器进行A矩阵块的多到多播送

    - 每列处理器进行B矩阵块的多到多播送

- 计算时间：

    - $`P_{i,j}`$做 $`C_{i,j}=\sum\limits_{k=0}^{\sqrt{p}-1}A_{i,k}\cdot B_{k,j}`$

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2079.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2079.png" width="445" alt="image.png"></a>

- 缺点是对处理器的存储要求过大

    - 要$`O(n^2/\sqrt{p})`$，p个处理器共需要$`O(n^2 \sqrt{p})`$

    - 是串行算法的$`\sqrt{p}`$ 倍

    - 每个处理器有$`2\sqrt{p}`$个块（A、B都要存），每块大小为$`n^2/p`$

## Cannon算法

核心：多到多播送，A和B矩阵分别播送

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2080.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2080.png" width="488" alt="image.png"></a>

## Fox算法

核心：一到多播送

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2081.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2081.png" width="566" alt="image.png"></a>

## DNS

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2082.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2082.png" width="433" alt="image.png"></a>

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2083.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2083.png" width="619" alt="image.png"></a>

# 三对角方程组的求解

## 奇偶求解法

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2084.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2084.png" width="620" alt="image.png"></a>

分奇偶的时候一侧只留奇数项，一侧只留偶数项，数据不变的是中间项（比如a⑥+b⑦+c⑧，b一定为1，而a的系数就是⑥和⑦对应x的比值。中间是几代表这项留的就是x几，⑥⑦⑧留的是⑦，⑦对应回去是②③④，那就是x3）

# 稠密线性方程组

## 有回代的高斯消去法

算法实现：

1. 选主元（第一步选x1，第二步选x2......，选的时候注意选系数最大的，增加算法的数值稳定性）

2. 主元消去，消去其他行中主元项（例如第一步选了②的x1，那么其他式子中消去x1项，注意：消去的时候不处理已经被**选过为（包括当前）**主元的行）

3. 最后必然有一行可以得到x的解（应该是xn），将得到的解逐步回代得到其他解





<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2085.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2085.png" width="296" alt="image.png"></a>



<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2086.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2086.png" width="389" alt="image.png"></a>







<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2087.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2087.png" width="389" alt="image.png"></a>



<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2088.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2088.png" width="389" alt="image.png"></a>

## 无回代的高斯-约旦法

算法实现：

1. 选主元，与上面的做法类似

2. 主元消去，消去的是除了自身以外的行（与有回代不同，选过的主元行也要被消去）

3. 最后每行只剩下一个x，即为对应的解





<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2089.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2089.png" width="613" alt="image.png"></a>



<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2090.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2090.png" width="613" alt="image.png"></a>





<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2091.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2091.png" width="613" alt="image.png"></a>



<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2092.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2092.png" width="401" alt="image.png"></a>

# 离散傅氏变换的蝶式计算

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2093.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2093.png" width="364" alt="image.png"></a>

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2094.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2094.png" width="620" alt="image.png"></a>

# 串行FFT递归算法
