# 基本概念

## OpenGL编程与着色器语言

### VAO与VBO

- 先有VBO，再有VAO+VBO

- 作用：将顶点信息放在GPU中，需要时可以直接从GPU缓存中取出，不需要从CPU传到GPU

- VAO是对VBO的封装

    - VAO中有一个属性列表，默认有16个属性(0 - 15)，我们可以为属性指定数据，其中属性可以是顶点位置，颜色，法线，纹理坐标等等我们需要的数据，其中的每一个属性对应的数据其实就是VBO

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image.png" width="620" alt="image.png"></a>

[实验2.2——VAO，VBO的总结_vao vbo-CSDN博客](https://blog.csdn.net/averagePerson/article/details/125632986)

## OpenGL的图元与观察

### 图元

- 几何图元与光栅图元

- 图元的处理流水线

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%201.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%201.png" width="620" alt="image.png"></a>

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/f763192c4dd50867af7f2c7fd4f0c63c.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/f763192c4dd50867af7f2c7fd4f0c63c.png" width="620" alt="f763192c4dd50867af7f2c7fd4f0c63c.png"></a>

## OpenGL的属性与颜色

- 属性

    - 确认对象的外观：颜色、点的大小、线段的宽度以及虚实模式、多边形的模式

- 颜色

    - RGB：变换范围为是0.0-1.0（对应实际的变换范围是0-255）

# 几何对象和变换

### 凸性

仿射和概念推广到n个点

```math
P=\alpha_1P_1+\alpha_2P_2+...+\alpha_nP_n
```

- 当$`\alpha_1+\alpha_2+...+\alpha_n=1`$时，上述有意义，称为{$`{P_1,P_2,...P_n}`$}的仿射和

- 如果$`\alpha_i≥0`$，那么得到{$`{P_1,P_2,...P_n}`$}的凸包

    - 包含这些点的最小凸对象

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%202.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%202.png" width="201" alt="image.png"></a>

## 几何对象表示

### 线性相关性

- 线性相关：每一个向量都可以表示为其它向量的线性组合

- 线性无关：每一个向量都不能表示为其它向量的线性组合

    ```math
    a_1v_1+a_2v_2+…+ a_nv_n=0
    ```

    当且仅当$`a_1=a_2=...=a_n=0`$

- 维数：在向量空间中，最大的线性无关向量组的元素个数是固定的，这个数就称为空间的维数

- 基：在n维空间中，任意n个线性无关的向量构成空间的基

### 坐标系

- 空间由一组线性无关的基组成

- 一组基向量定义了坐标系

- 考虑点与向量

    - 向量 $`v=\alpha_1v_1+\alpha_2v_2+...+\alpha_nv_n`$

    - 点 $`P=P_0+\beta_1v_1+\beta_2v_2+...+\beta_nv_n`$

    它们看起来具有相似的表达，容易混淆，因此引入齐次坐标

    - 向量 $`v=[\alpha_1,\alpha_2,...,\alpha_n,0]^T`$

    - 点 $`P=[\beta_1,\beta_2,...,\beta_n,1]^T`$

- 三维空间的四维齐次坐标的一般形式：

    - 通式 $`P=[x,y,z,w]^T`$

    - $`w = 0`$ 向量

    - $`w=1`$ 点

### 坐标系的变换（重点）

考虑一个向量相对两组不同基的表示（也就是两个坐标系表示）

假设分别是

```math
a=\begin{bmatrix}a_1&a_2&a_3 \end{bmatrix}^T
```

```math
b=\begin{bmatrix}b_1&b_2&b_3 \end{bmatrix}^T
```

其中，向量w可分别表示为：

```math
w=a_1v_1+a_2v_2+a_3v_3=\begin{bmatrix}v_1&v_2&v_3 \end{bmatrix}\begin{bmatrix}a_1&a_2&a_3 \end{bmatrix}^T
```
```math
=b_1u_1+b_2u_2+b_3u_3=\begin{bmatrix}u_1&u_2&u_3 \end{bmatrix}\begin{bmatrix}b_1&b_2&b_3 \end{bmatrix}^T
```

即 $`Va=Ub`$

$`u_1，u_2，u_3`$中每个向量都可以用第一组表示出来

```math
u_1=\gamma_{11}v_1+\gamma_{12}v_2+\gamma_{13}v_3
```

```math
u_2=\gamma_{21}v_1+\gamma_{22}v_2+\gamma_{23}v_3
```

```math
u_3=\gamma_{31}v_1+\gamma_{32}v_2+\gamma_{33}v_3
```

记 $`M=\begin{bmatrix}\gamma_{11}&\gamma_{12}&\gamma_{13} \\ \gamma_{21}&\gamma_{22}&\gamma_{23}\\ \gamma_{31}&\gamma_{32}&\gamma_{33}  \end{bmatrix}`$

代入$`Va=Ub`$

```math
→U^T=MV^T→U=VM^T→a=M^Tb
```

把基的改变方法推广，加入原点坐标变化

```math
Q_0=\gamma_{41}v_1+\gamma_{42}v_2+\gamma_{43}v_3+P_0
```

由此得到4×4矩阵

```math
M=\begin{bmatrix}\gamma_{11}&\gamma_{12}&\gamma_{13}&0 \\ \gamma_{21}&\gamma_{22}&\gamma_{23}&0\\ \gamma_{31}&\gamma_{32}&\gamma_{33}&0\\
\gamma_{41}&\gamma_{42}&\gamma_{43}&1  \end{bmatrix}
```

### OpenGL中的标架

- 模型坐标系

- 世界坐标系

- 相机坐标系

- 裁剪坐标系

- 规范化的设备坐标系

- 屏幕坐标系





<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%203.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%203.png" width="440" alt="image.png"></a>



<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/0ecd9362d00bd8bf963ce92f4a83a605.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/0ecd9362d00bd8bf963ce92f4a83a605.png" width="620" alt="0ecd9362d00bd8bf963ce92f4a83a605.png"></a>

## 仿射变换

- 线性变换

    - $`f (αp + βq) = αf (p) + βf (q)`$

    - 对物体或者空间的变换

    - 可表示为：$`v=Cu`$ , 其中*$`C`$*是4×4的矩阵

- 仿射变换

    - 定义为只有12个自由度的**线性变换**

    ```math
    C=\begin{bmatrix}\alpha_{11}&\alpha_{12}&\alpha_{13}&\alpha_{14} \\\alpha_{21}&\alpha_{22}&\alpha_{23}&\alpha_{24}\\ \alpha_{31}&\alpha_{32}&\alpha_{33}&\alpha_{34}\\
    0&0&0&1 \end{bmatrix}
    ```

### 平移（刚体变换）

```math
M=\begin{bmatrix}1&0&0&d_{x} \\0&1&0&d_{y}\\ 0&0&1&d_{z}\\
0&0&0&1 \end{bmatrix}
```

### 旋转（刚体变换）

考虑绕原点的旋转

#### 绕z轴旋转

在三维空间中绕z轴旋转，点的z坐标不变，等价于在z=常数的平面上进行二维旋转

通过角度变换计算可以得到$`(x',y',z')`$与$`(x,y,z)`$的关系





```math
x'=x cosθ – y sin⁡θ
```



```math
y'=x sin⁡θ+y cos⁡θ
```



```math
z'=z
```

对应的旋转变换矩阵可以写成

```math
R=\begin{bmatrix}cosθ&-sinθ&0&0 \\sinθ&cosθ&0&0\\ 0&0&1&0\\
0&0&0&1 \end{bmatrix}
```

#### 绕x轴旋转

```math
R=\begin{bmatrix}1&0&0&0 \\0&cosθ&-sinθ&0\\ 0&sinθ&cosθ&0\\
0&0&0&1 \end{bmatrix}
```

#### 绕y轴旋转

```math
R=\begin{bmatrix}cosθ&0&sinθ&0 \\0&1&0&0\\ -sinθ&0&cosθ&0\\
0&0&0&1 \end{bmatrix}
```

#### 绕不同于原点的固定点旋转

- 将物体平移到原点

- 利用绕原点的旋转公式进行变换（$`M=RxRyRz`$）

- 将物体平移回原位

假设物体中心为$`p_f`$

```math
M=T(p_f)R(θ)T(-p_f)
```

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%204.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%204.png" width="620" alt="image.png"></a>

#### 绕任意轴旋转

- 使用两个旋转变换$`R_x(θ_x)`$、 $`R_y(θ_y)`$将轴向量u与z轴对齐

- 施加绕z轴的旋转变换$`R_z(θ)`$

- 使用两个逆旋转变换$`R_y(-θ_y)`$ 、$`R_x(-θ_x)`$ 将向量u转至原位

```math
R=R_x(-\theta_x)R_y(-\theta_y)R_z(\theta)R_y(\theta_y)R_x(\theta_x)
```

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/2012080509134458.jpg"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/2012080509134458.jpg" width="588" alt="2012080509134458.jpg"></a>

[绕任意轴旋转 - 翰墨小生 - 博客园](https://www.cnblogs.com/graphics/archive/2012/08/10/2627458.html)

### 缩放（非刚体变换）

```math
S=\begin{bmatrix}s_x&0&0&0 \\0&s_y&0&0\\ 0&0&s_z&0\\
0&0&0&1 \end{bmatrix}
```

### 变换的级联

```math
q=CBAp
```

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%205.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%205.png" width="620" alt="image.png"></a>

**变换顺序：缩放→旋转→平移**

- 缩放变换不改变坐标轴的走向，也不改变原点的位置，所以两个坐标系仍然重合。

- 旋转变换改变坐标轴的走向，但不改变原点的位置，所以两个坐标系坐标轴不再处于相同走向。

- 平移变换不改变坐标轴走向，但改变原点位置，两个坐标系原点不再重合。

# 观察

- 透视投影

    - 优点：同样大小的对象，离视点越远，投影结果就越小，看起来更真实

    - 缺点：在一条直线等距的几点投影后不一定等距；只有在平行于投影面的平面上角度被保持；相对于平行投影而言，更难用手工进行绘制

- 平行投影

    - 正交投影：投影面平行于基准面

    - 轴测投影：投影面相对于对象基准面有一定的夹角；投影线仍垂直于投影平面

    - 斜投影：投影线与投影面之间的关系任意

基准面（基面）的定义：

- 对于规则物体，例如房屋，按照通常的方式可以定义前、后、左、右、顶、底等面

- 许多对象上都有几个面相交于直角，从而可以得到三个正交的方向，称为基准方向

## 视图矩阵的计算

几个重要的参数：

- VRP：视图参考点

- VPN：视图平面法向量n

- VUP：视图竖直向量，不要求VUP向量平行于投影面，可以通过投影的方式得到在投影面上的向上向量v

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/17619392b5647220cfba5af0bcac6e08.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/17619392b5647220cfba5af0bcac6e08.png" width="537" alt="17619392b5647220cfba5af0bcac6e08.png"></a>

视图矩阵计算：

设VRP点 $`p=[x,y,z,1]^T`$，视平面法向 $`n=[nx,ny,nz,0]^T`$，视图竖直向量为 $`v_{up}=[v_{upx},v_{upy},v_{upy},0]^T`$

通过$`n`$和$`v_{up}`$可以计算得到上方向量 $`v=v_{up}-\frac{v_{up}\cdot n}{n\cdot n}\cdot n`$

右向量 $`u=v\times n`$

得到视图矩阵：

```math
M=R\cdot T=\begin{bmatrix}u_{x}&u_{y}&u_{z}&0\\v_{x}&v_{y}&v_{z}&0\\ n_{x}&n_{y}&n_{z}&0\\
0&0&0&1 \end{bmatrix}\cdot \begin{bmatrix}1&0&0&-x\\0&1&0&-y\\0&0&1&-z\\
0&0&0&1 \end{bmatrix}=\begin{bmatrix}u_{x}&u_{y}&u_{z}&-xu_x-yu_y-zu_z\\v_{x}&v_{y}&v_{z}&-xv_x-yv_y-zv_z\\ n_{x}&n_{y}&n_{z}&-xn_x-yn_y-zn_z\\
0&0&0&1 \end{bmatrix}
```

## 投影规范化

先把对象变形，使得变形后的对象的正交投影图与原来想要得到的对象的投影图相同，这样就**把所有的投影都转化为正交投影**

- 适用于图形管线的另外一种处理方式：射影畸变+正交投影

- 不想为每种类型的投影设计不同的投影矩阵，所以把所有的投影转化为具有默认视见体的正交投影：规范视见体 $`x=±1`$ , $`y=±1`$ , $`z=±1`$

- 这种策略可以使我们在流水线中应用标准变换，同样的绘制流水线可以既支持透视投影又支持平行投影

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%206.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%206.png" width="620" alt="image.png"></a>

## 正交投影

正交投影的视见体:

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%207.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%207.png" width="487" alt="image.png"></a>

正交矩阵构造：

- 把中心移到原点，对应的变化为：

    ```math
    T(-\frac{left+right}{2},-\frac{bottom+top}{2},\frac{near+far}{2})
    ```

- 进行放缩从而使视见体的边长为2：

    ```math
    S(\frac{2}{right-left},\frac{2}{top-bottom},-\frac{2}{far-near})
    ```

- 得到正交矩阵如下：

    ```math
    ST=\begin{bmatrix}\frac{2}{right-left}&0&0&-\frac{left+right}{right-left}
    \\
    0&\frac{2}{top-bottom}&0&-\frac{top+bottom}{top-bottom}
    \\
    0&0&-\frac{2}{far-near}&-\frac{far+near}{far-near}
    \\
    0&0&0&1 \end{bmatrix}
    ```

## 透视投影

透视方程：

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%208.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%208.png" width="613" alt="image.png"></a>

- 假设原点 $`q=[x,y,z,1]^T`$，假设投影到$`z=d`$平面

- 根据相似三角形可以分别计算出在x、y上的变化





```math
x_p= \frac{x}{z/d}
```



```math
y_p= \frac{y}{z/d}
```

- 除法不属于线性变换，无法通过齐次坐标和矩阵的线性变换来构造透视投影，因此采用其他方式——**透视除法**

- 构建一个矩阵，在齐次坐标的第四个维度存储深度信息，具体计算如下:

    ```math
    p=Mq=\begin{bmatrix}1&0&0&0 \\0&1&0&0\\ 0&0&1&0\\
    0&0&\frac{1}{d}&0 \end{bmatrix}\cdot
    \begin{bmatrix}
    x\\y\\z\\1
    \end{bmatrix}=
    \begin{bmatrix}
    x\\y\\z\\\frac{z}{d}
    \end{bmatrix}
    ```

- 当齐次坐标的第四个维度w不等于1时，需要将齐次坐标除以w，这就是透视除法

    ```math
    p=\begin{bmatrix}
    x\\y\\z\\\frac{z}{d}
    \end{bmatrix}→p'=
    \begin{bmatrix}
    \frac{x}{z/d}\\\frac{y}{z/d}\\d\\1
    \end{bmatrix}
    ```

透视矩阵的构造有点复杂，此处不细讲过程，具体可参考PPT或课本

有两种表示的矩阵：

- 棱台视见体（不要求棱台是对称的，通过错切变换可以将任意棱台变成对称的）（视见体函数Frustum）

    ```math
    \begin{bmatrix}\frac{2*near}{right-left}&0&\frac{right+left}{right-left}&0
    \\
    0&\frac{2*near}{top-bottom}&0&\frac{top+bottom}{top-bottom}
    \\
    0&0&-\frac{far+near}{far-near}&-\frac{2*far*near}{far-near}
    \\
    0&0&-1&0 \end{bmatrix}
    ```

- 视域视见体（透视函数Perspective）

    ```math
    \begin{bmatrix}\frac{near}{right}&0&0&0
    \\
    0&\frac{near}{top}&0&0\\
    0&0&-\frac{far+near}{far-near}&-\frac{2*far*near}{far-near}
    \\
    0&0&-1&0\end{bmatrix}
    ```

    ```math
    top=near*tan(\frac{fov}{2})
    ```

    ```math
    right=top*aspect
    ```

## 隐藏面消除

### z缓冲区

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/1483999-20181022163641396-257795372.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/1483999-20181022163641396-257795372.png" width="303" alt="1483999-20181022163641396-257795372.png"></a>

比较p1和p 2的z值，将最大的z值存入z缓冲器中，显然p1在p2前面，屏幕上（x,y） 这一点将显示p1点的颜色

## 阴影投影

### 阴影投影矩阵

假设投影中心在$`（x_l,y_l,z_l）`$，投影平面为 $`y=-y_l`$





<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%209.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%209.png" width="584" alt="image.png"></a>



<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2010.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2010.png" width="575" alt="image.png"></a>

# 光源

## 环境光

多个经过复杂的漫反射形成的背景光强

- 理想的点光源向各个方向发射的光线的强度相等

- 由位置和颜色表示

- 在点$`p`$接收的光亮度反比于光源$`p_0`$与点$`p`$的距离的平方

    ```math
    i(p,p_0)=\frac{1}{|p-p_0|^2}I(p_0)
    ```

## Phong反射模型

[Phong光照模型 - straywriter - 博客园](https://www.cnblogs.com/straywriter/articles/15599895.html)





- 四个向量描述曲面上p点的光照效果：

    - 曲面法向量n

    - 视线方向v

    - 入射方向l

    - 反射方向r



<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2011.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2011.png" width="358" alt="image.png"></a>

### 总体模型

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2012.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2012.png" width="591" alt="image.png"></a>

### 环境光

```math
I_a=k_aL_a,0≤k_a≤1
```

### 漫反射

```math
I_d=k_d(l \cdot n)L_d
```

考虑传播过程的衰减：
```math
I_d=\frac{k_d}{a+bd+cd^2}(l \cdot n)L_d
```

衰减因子$`\frac{k_d}{a+bd+cd^2}`$，其中d表示距离，常数与线性项使照明效果更加柔和

### 镜面反射

```math
I_s=k_sI_scos^\alpha\phi
```

可考虑传播过程的衰减

### Phong模型总结

光照模型可以表示为三种光分量的效果叠加

```math
I_s=k_aL_a+\frac{1}{a+bd+cd^2}(k_dL_dmax(l\cdot n,0))+k_sL_s((max(r\cdot v,0))^{\alpha})
```

### Blinn-Phong模型

利用中半角向量，避免求反射角

```math
h=(l+v)/|l+v|
```





$`2\psi=\phi`$，因此可以替换为：

```math
(n\cdot h)^\beta→(r\cdot v)^\alpha
```

可取适当的$`\beta`$匹配明亮



<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2013.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2013.png" width="370" alt="image.png"></a>

## 着色

### 均匀着色

- 在同一平面多边形上，法向n为常向量

- 视点在无穷远，视点方向v是常向量

- 光源在无穷远，入射方向l也是常向量

- 从而对于每个多边形，只需要计算其上一点的颜色，其它点的颜色与它相同，这种明暗绘制方式就叫**均匀着色**

产生Mach带效应，边缘感知增强

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2014.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2014.png" width="252" alt="image.png"></a>

### 光滑着色（Gouraud着色）

在网格中每个顶点处有几个多边形交于该点，每个多边形有一个法向，取这几个法向的平均得到该点的法向：





```math
n=\frac{n_1+n_2+n_3+n_4}{|n_1+n_2+n_3+n_4|}
```



<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2015.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2015.png" width="222" alt="image.png"></a>

对于多边形内的点，光栅化模块可以采用**线性插值**确定颜色

### Phong着色

根据每个顶点的法向，插值出多边形内部各点的**法向**，然后基于光照模型计算出各点的颜色：





```math
n(\alpha,\beta)=(1-\beta)n_C+\beta n_D
```



<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2016.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2016.png" width="264" alt="image.png"></a>

Phong着色在图形管线中通过片元着色器实现

### Gouraud着色与Phong着色对比

<a href="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2017.png"><img src="%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/image%2017.png" width="437" alt="image.png"></a>

- Gouraud着色（左图）

    - 对每个顶点求平均法向量

    - 对每个顶点应用Phong模型

    - 用顶点颜色的线性插值求取每个多边形的**颜色**

- Phong着色（右图）

    - 求取顶点的法向量（方法和Gouraud一样）

    - 用顶点法向量线性插值求取多边形的边上各点的**法向量**

    - 用多边形的边上各点的法向量线性插值求取多边形内部各点的法向量

    - 对每个片元应用Phong模型

# 复习真题

[计算机图形学 期末真题回忆（试做一下）](%E5%A4%8D%E4%B9%A0%E7%AC%94%E8%AE%B0%E9%99%84%E4%BB%B6/%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%9B%BE%E5%BD%A2%E5%AD%A6%2B%E6%9C%9F%E6%9C%AB%E7%9C%9F%E9%A2%98%E5%9B%9E%E5%BF%86%EF%BC%88%E8%AF%95%E5%81%9A%E4%B8%80%E4%B8%8B%EF%BC%89.md)
