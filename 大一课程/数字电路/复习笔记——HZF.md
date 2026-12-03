# 数字电路与逻辑设计

文字和公式按导图节点整理，完整分支关系见[原始思维导图](#原始思维导图)。

## 第一章 逻辑代数基础

- 进制转换

- 代码

  - 8421BCD码

  - 格雷码

    - 相邻两个码只有一位不同

  - ACSCII码

- 逻辑运算与门电路

  - 基本门电路

  - 基本公式

    - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-001.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-001.png" width="284" alt="导图插图"></a>

    - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-002.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-002.png" width="464" alt="导图插图"></a>

    - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-003.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-003.png" width="383" alt="导图插图"></a>

  - 三个规则

    - 代入规则

      - $`\overline{A\cdot(BC)}=\overline{A}+\overline{(BC)}=\overline{A}+\overline{B}+\overline{C}`$

    - 反演规则

      - 将所有“ · ”与“+”替换，“0”与“1”替换，原变量与反变量替换

      - 已知$`Z=A\cdot\overline{B}+\overline{\overline{A\cdot C}+\overline{D}}`$，则$`\overline{Z}=(\overline{A}+B\cdot \overline{\overline{\overline{A}+\overline{C}}\cdot D})`$

    - 对偶规则

      - 将所有“ · ”与“+”替换，“0”与“1”替换

  - 表达式

    - 标准与或表达式

      - 一个与项缺少$`n`$个变量，生成$`2^{n}`$个最小项

    - 标准或与表达式

      - 一个与项缺少$`n`$个变量，生成$`2^{n}`$个最大项

    - 同一函数，最小项的编号与最大项的编号互补

    - 约束项

## 第二章 组合逻辑电路

- 集成门电路

  - TTL门电路

    - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-004.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-004.png" width="581" alt="导图插图"></a>

  - 数字集成电路的性能参数和使用

    - 扇出系数

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-005.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-005.png" width="188" alt="导图插图"></a>

    - 传输延时tp

      - 传输延时越短，工作速度越快，工作频率越高

- 组合逻辑电路

  - 竞争和冒险

    - 代数法

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-006.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-006.png" width="259" alt="导图插图"></a>

    - 卡诺图法

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-007.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-007.png" width="228" alt="导图插图"></a>

    - 消除方法

      - 滤波法

      - 在门电路输出端接上一个滤波电容

      - 方法简单，但会使波形变坏

      - 脉冲选通法

      - 在电路中加入一个选通脉冲，确认电路稳定后才选通

      - 修改设计法

      - 代数法

      - 增加冗杂项

      - 卡诺图法

      - 在相切位置添加一个相连的圈

## 第三章 常用组合逻辑电路及MSI组合逻辑电路模块的应用

- 编码器和译码器

  - 编码器

    - 二进制普通编码器

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-008.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-008.png" width="405" alt="导图插图"></a>

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-009.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-009.png" width="161" alt="导图插图"></a>

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-010.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-010.png" width="252" alt="导图插图"></a>

    - 二进制优先编码器

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-011.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-011.png" width="620" alt="导图插图"></a>

    - 8421BCD普通编码器

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-012.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-012.png" width="620" alt="导图插图"></a>

    - 8421BCD优先编码器

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-013.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-013.png" width="620" alt="导图插图"></a>

    - MSI 74148优先编码器

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-014.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-014.png" width="513" alt="导图插图"></a>

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-015.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-015.png" width="620" alt="导图插图"></a>

  - 译码器

    - 二进制译码器

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-016.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-016.png" width="407" alt="导图插图"></a>

    - 二—十进制译码器

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-017.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-017.png" width="426" alt="导图插图"></a>

    - 显示译码器

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-018.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-018.png" width="276" alt="导图插图"></a>

    - MSI 74138译码器

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-019.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-019.png" width="470" alt="导图插图"></a>

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-020.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-020.png" width="418" alt="导图插图"></a>

      - 可用74138实现组合逻辑函数

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-021.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-021.png" width="298" alt="导图插图"></a>

- 加法器和比较器

  - 加法器

    - 半加器

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-022.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-022.png" width="133" alt="导图插图"></a>

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-023.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-023.png" width="289" alt="导图插图"></a>

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-024.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-024.png" width="278" alt="导图插图"></a>

    - 全加器

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-025.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-025.png" width="342" alt="导图插图"></a>

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-026.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-026.png" width="186" alt="导图插图"></a>

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-027.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-027.png" width="215" alt="导图插图"></a>

    - 多位加法器

      - 串行进位加法器

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-028.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-028.png" width="527" alt="导图插图"></a>

      - 超前进位加法器

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-029.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-029.png" width="517" alt="导图插图"></a>

    - MSI 74283加法器

      - 4位二进制超前进位加法器

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-030.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-030.png" width="489" alt="导图插图"></a>

  - 比较器

    - 一位比较器

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-031.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-031.png" width="318" alt="导图插图"></a>

    - 多位比较器

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-032.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-032.png" width="458" alt="导图插图"></a>

    - MSI 7485比较器

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-033.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-033.png" width="515" alt="导图插图"></a>

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-034.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-034.png" width="620" alt="导图插图"></a>

- 数据选择器和数据分配器

  - 数据选择器

    - MSI 八选一数据选择器74151

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-035.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-035.png" width="439" alt="导图插图"></a>

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-036.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-036.png" width="330" alt="导图插图"></a>

      - 如何改装成四输入？

  - 数据分配器（多路分配器）

    - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-037.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-037.png" width="188" alt="导图插图"></a>

## 第四章 时序逻辑电路

- 触发器

  - 基本RS触发器（置数和保持，RS不能同时为1）

    - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-038.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-038.png" width="233" alt="导图插图"></a>

    - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-039.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-039.png" width="181" alt="导图插图"></a>

    - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-040.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-040.png" width="123" alt="导图插图"></a>

  - 同步RS触发器（置数和保持，RS不能同时为1）

    - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-041.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-041.png" width="271" alt="导图插图"></a>

    - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-042.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-042.png" width="596" alt="导图插图"></a>

    - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-043.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-043.png" width="282" alt="导图插图"></a>

  - 同步D触发器（置数和保持）

    - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-044.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-044.png" width="352" alt="导图插图"></a>

    - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-045.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-045.png" width="357" alt="导图插图"></a>

    - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-046.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-046.png" width="242" alt="导图插图"></a>

  - 主从触发器

    - 主从RS触发器（置数和保持，RS不能同时为1）

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-047.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-047.png" width="443" alt="导图插图"></a>

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-048.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-048.png" width="431" alt="导图插图"></a>

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-049.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-049.png" width="334" alt="导图插图"></a>

    - 主从JK触发器（置数、保持和翻转）

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-050.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-050.png" width="456" alt="导图插图"></a>

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-051.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-051.png" width="522" alt="导图插图"></a>

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-052.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-052.png" width="250" alt="导图插图"></a>

    - 主从T触发器（翻转、保持）

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-053.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-053.png" width="439" alt="导图插图"></a>

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-054.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-054.png" width="288" alt="导图插图"></a>

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-055.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-055.png" width="395" alt="导图插图"></a>

  - 边沿触发器

- 触发器的逻辑功能和分类

  - 描述触发器逻辑功能的常用方式

    - 特征方程

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-056.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-056.png" width="325" alt="导图插图"></a>

    - 特性表

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-057.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-057.png" width="206" alt="导图插图"></a>

    - 驱动表

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-058.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-058.png" width="199" alt="导图插图"></a>

    - 状态转换图

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-059.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-059.png" width="198" alt="导图插图"></a>

    - 时序图

  - 不同逻辑触发器间的转换

    - 公式法

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-060.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-060.png" width="620" alt="导图插图"></a>

    - 图表法

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-061.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-061.png" width="620" alt="导图插图"></a>

- 时序逻辑电路的分析

  - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-062.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-062.png" width="620" alt="导图插图"></a>

- 时序逻辑电路的设计

  - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-063.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-063.png" width="620" alt="导图插图"></a>

## 第五章  常用时序逻辑电路及MSI时序电路模块的应用

- 计数器

  - 同步计数器

    - 同步二进制加法器

      - <a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-064.jpg"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image-064.jpg" width="620" alt="导图插图"></a>

    - 同步二进制减法器

    - 同步二进制加/减可逆计数器

    - 同步十进制加法计数器

    - 同步十进制减法计数器

    - 同步十进制可逆计数器

  - 异步计数器

    - 异步二进制加法计数器

    - 异步二进制减法计数器

    - 异步十进制加法计数器

    - 异步十进制减法计数器

  - MSI计数器模块及应用

    - MSI 74163计数器模块（二进制计数）

      - 部分功能

      - CLK是时钟脉冲输入端——上升沿有效

      - CLR是低电平有效的同步清零输入端

      - LD是低电平有效的同步置数输入端

      - EP和ET是两个使能输入端

      - 四位二进制，模是16

    - MSI 74160计数器模块（十进制计数）

      - 部分功能

      - CLR是低电平有效的异步清零输入端

      - 模是10

## 原始思维导图

[查看原始思维导图（完整尺寸）](%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/%E5%8E%9F%E5%A7%8B%E6%80%9D%E7%BB%B4%E5%AF%BC%E5%9B%BE.png)
