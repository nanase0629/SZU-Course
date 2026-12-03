# 计算机系统（1）复习

文字和公式按导图节点整理，完整分支关系见[原始思维导图](#原始思维导图)。

## 第二章

- bit

- 数据类型

  - 整数数据类型

    - 无符号整数

      - $`k`$个$`bit`$数据范围：$`0--2^{k}-1`$

    - 有符号整数

      - $`kbit`$数据范围：$`-2^{k-1}--2^{k-1}-1`$

  - 补码

  - 浮点数

    - 最高位为符号位+8位无符号数（需要-127，作为指数）+剩余23位尾数

- 运算

  - 判断溢出

  - 位运算

    - 正数

      - 左移

      - 高位丢弃，低位补0

      - 右移

      - 补0

    - 负数

      - 左移

      - 原码，补码补0，反码补1

      - 右移

      - 原码补0，反码、补码补1

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-001.jpg"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-001.jpg" width="620" alt="导图插图"></a>

## 第三章

- 组合逻辑电路

  - 译码器

    - $`n`$个输入，$`2^{n}`$输出

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-002.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-002.png" width="620" alt="导图插图"></a>

  - 多路复用器

    - $`2^{n}`$个输入，$`1`$个输出，$`n`$个选择线

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-003.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-003.png" width="456" alt="导图插图"></a>

  - 全加器

    - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-004.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-004.png" width="354" alt="导图插图"></a>

    - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-005.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-005.png" width="590" alt="导图插图"></a>

- 逻辑完备性

  - {AND、OR、NOT}

- 存储单元

  - R-S锁存器

    - 不能同时设置R和S为0

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-006.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-006.png" width="154" alt="导图插图"></a>

  - 门锁D锁存器

    - WE=1可写入，WE=0保持

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-007.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-007.png" width="386" alt="导图插图"></a>

  - 寄存器

    - 多位锁存器（与字长相等）

- 内存的概念

  - 寻址空间

    - 地址的bit数，用来寻找内存位置

  - 寻址能力

    - 每个内存位置存储的bit数

- 时序电路

  - 组合密码锁

- LC-3的数据通路

  - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-008.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-008.png" width="316" alt="导图插图"></a>

## 第四章

- 基本部件

  - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-009.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-009.png" width="463" alt="导图插图"></a>

  - 控制单元

    - 1.指令寄存器

    - 2.PC寄存器

- 指令处理

  - 指令周期

    - 1.取指令

      - 2.译码

      - 3.地址计算

      - 4.取操作数

      - 5.执行

      - 6.存放结果

  - 指令周期的控制

    - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-010.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-010.png" width="371" alt="导图插图"></a>

## 第五章

- 指令集

  - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-011.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-011.png" width="242" alt="导图插图"></a>

- 指令周期

  - 1.FETCH

    - 2.DECODE

      - 3.EVALUATE ADDRESS

      - 4.OPERAND FETCH

      - 5.EXECUTE

      - 6.STORE RESULT

## 第八章

- 输入/输出的基本概念

  - 中断和轮询

- 键盘输入

  - KBDR键盘数据寄存器

    - xFE02

  - KBSR键盘状态寄存器

    - xFE00

- 显示器输出

  - DDR输入数据寄存器

    - xFE06

  - DSR状态寄存器

    - xFE04

## 原始思维导图

[查看原始思维导图（完整尺寸）](%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/%E5%8E%9F%E5%A7%8B%E6%80%9D%E7%BB%B4%E5%AF%BC%E5%9B%BE.png)
