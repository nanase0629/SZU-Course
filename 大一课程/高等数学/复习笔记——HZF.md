# 高数复习

文字和公式按导图节点整理，完整分支关系见[原始思维导图](#原始思维导图)。

## 第七章

- 微分方程

  - 分离变量法

  - 换元法

    - ` 形如\frac{\text{d}y}{\text{d}x}，可直接视为整体（\frac{\text{d}x}{\text{d}y}也可以） `

    - 可降阶的高阶微分方程

      - 不显含

        - 不显含x

          - ` 令y'=p，y''=\frac{\text{d}p}{\text{d}x} `

        - 不显含y

          - ` 令y'=p,y''=p\frac{\text{d}p}{\text{d}y} `

      - 逐次积分法

  - 常数变异法（一般用公式法直接得答案）

    - ` 公式：y = (\int {Q(x){e^{\int {P(x)dx} }}dx + C){e^{ - \int {P(x)dx} }}} `

    - 伯努利方程

  - 特征方程特征根法

    - 先解特征方程：r²+pr+q=0，判断单根、重根、虚根

  - 待定系数法

- 高阶线性微分方程的结构

  - 特解&通解相关定理

    - 两个特解相加也是特解（不一定为通解，y1和y2可能线性相关）

    - y1与y2线性无关，则通解y=Ay1+By2

    - 若y1、y2是非齐次D.E.的特解则，y=C（y1-y2）是齐次D.E.的通解

    - 非齐次D.E.的通解y=齐次通解+非齐次特解

    - y1、y2都是非齐次D.E.的特解，则y3=y1+y2也是非齐次的特解

  - 齐次线性微分方程

  - 非齐次线性微分方程

## 第八章

- 空间解析几何

  - 向量

    - 向量的点乘

      - 投影

        - ` \overrightarrow{a}在\overrightarrow{b}上的投影=\frac{|\overrightarrow{a}|\cdot|\overrightarrow{b}|}{|\overrightarrow{b}|} `

      - 方向角

        - ` \cos²\alpha+\cos²\beta+\cos²\gamma=1 `

    - 向量的叉乘

      - 叉乘的大小

        - ` |\overrightarrow{a}\times\overrightarrow{b}|=|\overrightarrow{a}||\overrightarrow{b}|\sin\theta `

      - 叉乘的方向

        - ` 方向垂直于\overrightarrow{a}，\overrightarrow{b}确定的平面，\overrightarrow{a}\times\overrightarrow{b}符合右手法则 `

      - 运算性质

        - ` N.B:\overrightarrow{a}\times\overrightarrow{b}=-\overrightarrow{b}\times\overrightarrow{a} `

  - 平面

    - 平面方程

      - 点法式

      - 一般式

        - Ax+By+Cz+D=0

          - D=0,Π过原点

          - A=0，Π平行于x轴

          - A=B=0，Π平行与xoy面

          - A=0，D=0，Π过x轴

      - 截距式

    - 位置关系

      - 点面关系

      - 线面关系

      - 面面关系

  - 直线

    - 直线方程

      - 一般式

      - 点向式

        - 两点式

    - 位置关系

      - 点线关系

        - 取线上一点M，然后用向量的叉乘

      - 线线关系

      - 线面关系

    - 平面束

      - 过一直线的所有平面

  - 曲面&曲线

    - 曲面

      - 特殊曲面

        - 球面

          - x²+y²+z²=r²

        - 旋转曲面

          - 特点;有两个字母系数相等

            - ` 绕y轴：f（y，\pm\sqrt{x²+z²}）=0 `

        - 柱面

          - 特点：缺字母

          - 缺z则平行于z轴：F（x，y)=0

      - 二次曲面

        - 椭球面

        - 双曲面

          - 单叶双曲面：一个负号

          - 双叶双曲面：两个负号

        - 抛物面

          - 椭圆抛物面

          - 双曲抛物面(马鞍面)

        - 锥面

          - 圆锥面

          - 椭圆锥面

    - 曲线及其方程

      - 方程

        - 由两个曲面相交得到

      - 投影曲线：空间曲线在坐标面上的投影，一个曲线

        - 投在哪个面就消去谁

      - 投影：一个面

## 第九章

- 多元函数

  - 多元函数的极限与连续

    - 预备知识

      - 点集

        - 点集及其边界上的所有点都是内点

      - 区域

    - 极限

      - 极限是否存在

        - 定义法：从任意方向都要有极限才可以

      - 求极限

        - 等同于一元函数，可以换元

    - 连续

      - 定义：极限值=函数值

  - 偏导数

    - N.B:可导与连续没有关系

  - 微分

    - 全微分

      - dz=Zxdx+Zydy

      - 区别*Δz和dz*

    - 判断可微

      - ` \lim\limits_{\rho \rightarrow 0}\frac{Δz-ZxΔx-ZyΔy}{\rho}=0 `

  - 复合函数求导法则

    - 抽象函数

    - 具体函数

    - 复合

  - 隐函数求导

    - 一个方程

      - 公式法

        - 构造函数F（x，y，z）=0

          - ` \frac{\partial z}{\partial x}=-\frac{Fx}{Fz} `

      - 直接法

        - 对x求偏导

      - 微分法

        - 等式两边分别求微分

    - 多个方程

      - 采用直接法后用克莱姆法则求解

      - 公式法

  - 曲线、曲面与导数的关系

    - 曲线的切线、法平面

    - 曲面的切平面、法线

  - 方向导数与梯度

    - 方向导数

      - 方向导数与偏导数的关系

        - 若函数在p点沿任意方向的方向导数存在，则偏导数不一定存在

        - 若函数的偏导数存在，则p点沿x、y轴正负向的导数均存在

      - 计算方向导数

        - ` \frac{\partial u}{\partial l}=\frac{\partial u}{\partial x}cos\alpha+\frac{\partial u}{\partial y}cos\beta+\frac{\partial u}{\partial z}cos\gamma `

    - 梯度

      - ` def：gradf=(Ux,Uy, Uz) `

## 第十章

- 重积分

  - 二重积分

    - ` 存在性：若f(x,y)在D上连续，则\iint\limits_D {f(x,y)dxdy}存在 `

    - 计算方法

      - 直角坐标系

      - 极坐标系

      - 对称性简化计算

  - 三重积分

    - 计算方法

      - 直角坐标

        - 截面法（只有一个字母）

          - ` \int_{}^{}z\iint\limits dxdy `

      - 柱面坐标

        - ` \int_{}^{} f(x)dz\int_{}^{} d\theta\int_{}^{} rdr `

      - 球面坐标

        - ` \int_{}^{} d\theta\int_{}^{} sin\psi d\psi \int_{}^{}f(x)r^{2}dr `

## 第十一章

- 曲线和曲面积分

  - 曲线积分

    - 第一类

      - 代入法

        - ` ds=\sqrt{Xt^{2}+Yt^{2}}  dt `

          - ` ds=\sqrt{1+Yx^{2}}dx `

    - 第二类

      - 格林公式及其应用

        - ` \oint_LPdx+Qdy = \iint\limits_D(\frac{\partial Q}{\partial y}-\frac{\partial P}{\partial x})d\sigma `

        - 条件

          - 1.分段光滑的封闭曲线L围成平面区域D

          - 2.P、Q属于D

          - 3.L取正向（逆时针）

        - 四个等价命题

          - ` ①积分\int_LPdx+Qdy在G内与路径无关（充分必要条件:封闭曲线积分为0） `

          - ②Pdx+Qdy是恰当微分（du=Pdx+Qdy）

            - ` ③\frac{\partial Q}{\partial y}=\frac{\partial P}{\partial x} `

              - ` ④\oint_LPdx+Qdy=0 `

        - 求全微分

          - 先判断Pdx+Qdy是不是全微分再通过公式计算

    - 两类线积分的关系

      - ` \int_{L}^{}P(x,y)dx+Q(x.y)dy=\int_{l}[P(x,y)cos\alpha+Q(x,y)cos\beta]ds `

  - 曲面积分

    - 第一类

      - 代入法

        - ` ds=\sqrt{Xt^{2}+Yt^{2}+Zt^{2}}dt `

          - ` ds=\sqrt{1+Zx^{2}+Zy^{2}}dxdy `

    - 第二类

      - 高斯公式

        - 两类面积分的关系

          - $\\iiint \_ { \\Omega } \\left( \\frac { \\partial {P} } { \\partial {x} } + \\frac { \\partial {Q} } { \\partial {y} } + \\frac { \\partial {R} }{ \\partial {z} } \\right) \\mathrm { d } V = \\oint \_ { \\partial \\Omega } ( P \\cos \\alpha + Q \\cos \\beta + R \\cos \\gamma ) \\mathrm{ d} S$

        - $\\iint\\limits\_\\xi Pdx+Qdy+Rdz=\\iiint \_ { \\Omega } \\left( \\frac { \\partial {P} } { \\partial {x} } + \\frac { \\partial {Q} } { \\partial {y} } + \\frac { \\partial {R} }{ \\partial {z} } \\right) \\mathrm { d } V $

        - 条件

          - ①曲面封闭

          - ②PQR在域内

          - ③沿曲面外侧

## 第十二章

- 无穷级数

  - 常数项级数

    - 常数项级数基本知识

      - 判断：部分和极限为S,则级数收敛于S。部分和极限不存在，则级数发散

      - 几何级数

        - ` 当\mid q\mid<1,\sum\limits_{n=1}^{\infty}aq^{2}=\frac{a}{1-q}。当\mid q\mid\geq1，发散 `

      - 收敛级数的性质

        - ` ①u_n收敛于S，ku_n收敛于kS `

        - ②收敛级数相加还是收敛级数

          - ` ③级数u_n去掉前面有限项或加上有限项所得级数的收敛限相同 `

        - ④收敛级数加括号后所成新级数仍然收敛于原来的和

          - 逆否命题：加括号后发散，原级数发散

      - 调和级数

        - ` \sum\limits_{n=1}^{\infty}\frac{1}{n}发散 `

      - 级数收敛的必要条件

        - ` 若\sum\limits_{n=1}^{\infty}u_n收敛，则\lim\limits_{n \rightarrow \infty}u_n=0。 `

          - ` 逆否：若\lim\limits_{n \rightarrow \infty}u_n\neq0，则\sum\limits_{n=1}^{\infty}u_n发散 `

    - 常数项级数的审敛法

      - 正项级数

        - 收敛的充要条件——部分和序列Sn有界

      - 审敛法

        - 比较判别法

          - 极限形式（常用）

            - 取级数Vn相比取极限，结果为常数，则二者审敛性相同

          - 大收小收，大发小发

          - p级数

            - ` \sum\limits_{n=1}^{\infty}\frac{1}{n^p},0<p\leq1发散，P>1收敛 `

        - 比值判别法

          - ` \lim\limits_{n\rightarrow \infty}\frac{u_{n+1}}{u_n}=\rho `

            - ` \rho<1,收敛；\rho >1,发散；\rho =1，失效 `

        - 根值判别法

          - ` \lim\limits_{n \rightarrow  \infty}\sqrt[n]{u_n}=\rho `

            - ` \rho<1,收敛；\rho >1,发散；\rho =1，失效 `

  - 交错级数

    - ` 形如\lim\limits_{n \rightarrow  \infty}(-1)^{n+1}u_n   (u_n>0) `

    - 判别：Leibniz定理

      - ` 条件：①u_{n+1}>u_n②\lim\limits_{n \rightarrow  \infty}u_n=0,满足则收敛 `

  - 任意项级数

    - 定义

      - ` ①\sum\limits u_n收敛，且\sum\limits |u_n|也收敛，则绝对收敛 `

        - ` ①\sum\limits u_n收敛，且\sum\limits  |u_n|发散，则条件收敛 `

    - 定理

      - ` ①若\sum\limits |u_n|收敛，则\sum\limits u_n收敛 `

        - ` ②若\sum\limits |u_n|发散，（比值、根值法\lim\limits u_n\neq\infty），原级数发散 `

  - 幂级数

    - 函数项级数

      - ` Def：形如\sum\limits_{n=0}^{\infty}a_nx^n=a_0+a_1x+...+a_nx^n+... `

      - Able定理

        - ` ①在x=x_0处收敛，则满足|x|<|x_0|的一切x，使\sum\limits_{n=0}^{\infty}a_nx^n绝对收敛 `

          - ` ②在x=x_0处发散，则满足|x|>|x_0|的一切x，使\sum\limits_{n=0}^{\infty}a_nx^n发散 `

      - 收敛半径，收敛区间，收敛域

        - ` R=\frac{1}{\rho} `

        - 连续项

          - 系数绝对值相除取极限

            - ` \lim\limits_{n \rightarrow  \infty}|\frac{a_{n+1}}{a_n}|=\rho `

        - 非连续项

          - ` \lim\limits_{n \rightarrow  \infty}|\frac{u_{n+1}}{u_n}|=\rho,\rho 是含有x的表达式，分别讨论<1（收敛）,>1（发散）,=1（边界判断） `

      - 和函数

        - ` \sum\limits_{n=0}^{\infty}x^n=\frac{1}{1-x}(|x|<1) `

        - 求收敛半径——收敛区间——收敛域——积分或求导得到和函数

  - f(x)的幂级数展开式

    - Taylor级数

      - ` 带有（x-x_0）^n `

    - 麦克劳林级数

      - ` x_0=0 `

    - 常用函数展开式

      - ` e^x=\sum\limits_{n=0}^{\infty}\frac{1}{n!}x^n,x\in R `

        - ` sinx=\sum\limits_{n=0}^{\infty}\frac{(-1)^n}{(2n+1)!}x^{2n+1},x\in R `

          - ` cosx=\sum\limits_{n=0}^{\infty}\frac{(-1)^n}{(2n)!}x^{2n},x\in R `

            - ` \frac{1}{1-x}=\sum\limits_{n=0}^{\infty}x^n,|x|<1 `

              - ` \frac{1}{1+x}=\sum\limits_{n=0}^{\infty}(-1)^nx^n,|x|<1 `

                - ` ln(1+x)=\sum\limits_{n=1}^{\infty}\frac{(-1)^{n-1}}{n}x^{n},|x|<1 `

                  - ` (1+x)^m=1+mx+\sum\limits_{n=2}^{\infty}\frac{m(m-1)...(m-n+1)}{n!}x^n,|x|<1 `

  - 傅立叶级数

    - ` f(x) = {{{a_0}} \over 2} + \sum\limits_{n = 1}^\infty {({a_n}\cos {nx} + {b_n}\sin {nx})} `

      - ` a_n=\frac{1}{\pi}\int_{-\pi}^{\pi}f(x)cosnxdx `

        - ` b_n=\frac{1}{\pi}\int_{-\pi}^{\pi}f(x)sinnxdx `

    - 狄利克雷定理

      - ` s(x)=\begin{cases}f(x) & 连续点\\\frac{f(x-0)+f(x+0)}{2} &间断点\end{cases} `

    - 展开为傅立叶级数

      - 周期延拓

        - 奇延拓

          - ` a_n=0 `

        - 偶延拓

          - ` b_n=0 `

  - 一般傅立叶级数

    - ` a_n=\frac{2}{l}\int_{0}^{l}f(x)cos\frac{n\pi}{l}xdx `

      - ` b_n=\frac{2}{l}\int_{0}^{l}f(x)sin\frac{n\pi}{l}xdx `

## 原始思维导图

![原始思维导图](%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/%E5%8E%9F%E5%A7%8B%E6%80%9D%E7%BB%B4%E5%AF%BC%E5%9B%BE.png)
