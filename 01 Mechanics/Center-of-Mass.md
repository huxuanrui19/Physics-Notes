# 质心与质心系 · Center of Mass and Center-of-Mass Frame

怎样用一个点表示一群质点的质量分布？先看一根数轴。若在 $x=0$ 处放一个质量为 $m$ 的质点，在 $x=L$ 处放一个质量为 $3m$ 的质点，把后者看成三个重合的 $m$，四个等质量质点的位置平均值就是 $3L/4$。这解释了为什么求平均位置时要按质量加权。

## 1. 质心的定义

设第 $i$ 个质点的质量为 $m_i>0$，相对于原点 $O$ 的位矢为 $\mathbf r_i$，总质量为 $M=\sum_i m_i$。定义**质心** $C$ 的位矢为

$$
\boxed{\mathbf R=\overrightarrow{OC}=\frac{\sum_i m_i\mathbf r_i}{M}}.
$$

沿任一坐标轴投影，就得到该方向的质心坐标。例如 $X=\sum_i m_i x_i/M$。若只关心水平方向的运动，竖直坐标可以完全不求。

把定义中的分母移到左边，再把两边合并，

$$
\boxed{\sum_i m_i(\mathbf r_i-\mathbf R)=0}.
$$

这称为**相对于质心的质量一阶矩为零**。在数轴上看，将每个质点的质量乘以它到质心的距离，分别在左右两侧求和，两边的结果相等。开头的例子中，$m\cdot 3L/4=3m\cdot L/4$。

## 2. 从定义直接得到的性质

### 两质点的内分关系

设 $x_1<x_2$，则 $m_1(X-x_1)=m_2(x_2-X)$，即

$$
\frac{X-x_1}{x_2-X}=\frac{m_2}{m_1}.
$$

质心靠近较重的一端。一般地，$X$ 是各坐标的加权平均，必有 $\min x_i\le X\le\max x_i$。这个结论沿任意方向都成立，故质心在质量分布的凸包内，但质心处可以没有物质，例如均匀圆环的圆心。

### 对称性

若质量分布关于 $y$ 轴对称，每个 $(x,y)$ 处的质量元都有一个等质量的镜像，二者对 $\sum m_i x_i$ 的贡献相消，故 $X=0$。一条对称轴只能确定质心落在这条轴上。若有两条相交的对称轴，交点就是质心。只有外形对称而密度不对称时，仍需检查质量分布。

### 分组与补形

把系统分成两组，质量分别为 $M_A,M_B$，各自质心为 $\mathbf R_A,\mathbf R_B$。将定义中的求和拆成两段，

$$
M\mathbf R=\sum_{i\in A}m_i\mathbf r_i+\sum_{i\in B}m_i\mathbf r_i
=M_A\mathbf R_A+M_B\mathbf R_B.
$$

所以求整体质心时，可以把每一组的质量集中到该组质心。反过来，已知完整物体和挖去部分的质心，就能相减求剩余部分。

例如均匀圆板半径为 $a$、圆心在原点。从右侧挖去半径 $a/2$、圆心在 $(a/2,0)$ 的圆孔。孔占原质量的 $1/4$，剩余部分仍关于 $x$ 轴对称，故

$$
X=\frac{M\cdot0-(M/4)(a/2)}{M-M/4}=-\frac a6,\qquad Y=0.
$$

### 质心与重心

质心的定义与重力无关。在匀强重力场中，各质点的重力对原点的总力矩为

$$
\sum_i\mathbf r_i\times m_i\mathbf g
=\left(\sum_i m_i\mathbf r_i\right)\times\mathbf g
=\mathbf R\times M\mathbf g.
$$

因此可以把重力等效为作用在质心上的 $M\mathbf g$，此时重心与质心重合。若各处的 $\mathbf g$ 不同，上式就不能直接提出公共因子。

## 3. 连续物体的质心

将物体分成越来越小的质量元，求和就变成积分，

$$
\mathbf R=\frac{\int\mathbf r\,\mathrm dm}{\int\mathrm dm}.
$$

细丝取 $\mathrm dm=\lambda\,\mathrm ds$，薄板取 $\mathrm dm=\sigma\,\mathrm dA$，立体取 $\mathrm dm=\rho\,\mathrm dV$。只有相应密度为常量时，才可以把它从分子、分母中约去。

例如长为 $L$ 的细杆沿 $x$ 轴放置，线密度 $\lambda(x)=kx$，其中 $0\le x\le L$、$k>0$。取长为 $\mathrm dx$ 的小段，它的质量为 $kx\,\mathrm dx$，于是

$$
X=\frac{\int_0^L x\cdot kx\,\mathrm dx}{\int_0^L kx\,\mathrm dx}
=\frac{kL^3/3}{kL^2/2}=\frac{2L}{3}.
$$

右端较密，结果应在中点右侧。若换成均匀杆，同样的积分给出 $L/2$。把均匀细丝或薄板的质量一阶矩与旋转曲面、旋转体联系起来，就能推出[巴普斯定理](./Pappus.md)。

## 4. 从位置到运动

在实验室惯性系中，跟踪同一组质量不变的质点。对 $M\mathbf R=\sum_i m_i\mathbf r_i$ 求一次时间导数，

$$
M\mathbf V=\sum_i m_i\mathbf v_i=\mathbf P,\qquad \mathbf V=\dot{\mathbf R}.
$$

这一步只用了质心定义。再求一次导数，并用牛顿第二定律和内力成对抵消的条件，才得到**质心运动定理**

$$
\boxed{M\mathbf A=\mathbf F_{\mathrm{ext}}},\qquad
\mathbf A=\dot{\mathbf V}.
$$

可以分方向使用。例如人站在浮船上，重力和浮力都沿竖直方向。忽略水平方向的水阻，若人和船原来静止，则无论人怎样走，质心的水平坐标都不变。

**人走了多远？** 设人和船的质量分别为 $m_1,m_2$，人相对船向右走了 $d$。记两者对岸的水平位移为 $\Delta x_1,\Delta x_2$，向右为正。由质心水平坐标不变和相对位移的定义，

$$
m_1\Delta x_1+m_2\Delta x_2=0,\qquad
\Delta x_1-\Delta x_2=d.
$$

所以船向左退了 $m_1d/(m_1+m_2)$，人对岸只向右走了 $m_2d/(m_1+m_2)$。若两者等重，各走一半。

## 5. 质心系的定义与性质

把原点移到质心，坐标轴始终与实验室系平行。用撇号表示这个系中测得的量，

$$
\mathbf r_i'=\mathbf r_i-\mathbf R,\qquad
\mathbf v_i'=\mathbf v_i-\mathbf V,\qquad
\mathbf a_i'=\mathbf a_i-\mathbf A.
$$

代入质心定义，立即得到

$$
\sum_i m_i\mathbf r_i'=0,\qquad
\boxed{\mathbf P'=\sum_i m_i\mathbf v_i'=0}.
$$

**质心系总动量恒为零，能否据此断定它是惯性系？** 不能。前式由坐标定义保证，而质心系是否为惯性系取决于 $\mathbf A$ 是否为零。

例如两球在空中一起下落，忽略空气阻力，质心以 $\mathbf g$ 加速。在质心系中对每个球列方程，要加上平移惯性力 $-m_i\mathbf g$，它恰好抵消重力。若两球间也没有相互作用，它们的相对速度就保持不变。这里坐标轴没有转动，无须加入[科里奥利力](./Rotating-Frames.md)。

## 6. 动能分解 · 柯尼希定理

把 $\mathbf v_i=\mathbf V+\mathbf v_i'$ 代入实验室系动能，

$$
\begin{aligned}
K&=\frac12\sum_i m_i|\mathbf V+\mathbf v_i'|^2\\
&=\frac12MV^2+\mathbf V\cdot\underbrace{\sum_i m_i\mathbf v_i'}_{=0}
+\frac12\sum_i m_i v_i'^2.
\end{aligned}
$$

交叉项消失的原因正是质心系总动量为零。于是得到适用于任意质点系的**柯尼希动能定理**

$$
\boxed{K=\frac12 MV^2+K'},\qquad K'=\frac12\sum_i m_i v_i'^2.
$$

若换到相对实验室以速度 $\mathbf w$ 平移的参考系，各质点与质心的速度都减去 $\mathbf w$，相对质心的速度不变。因此新系中总动能为 $K'+M|\mathbf V-\mathbf w|^2/2$。在同一时刻，取 $\mathbf w=\mathbf V$ 时总动能最小。

## 7. 二体特例与约化质量

令 $M=m_1+m_2$，始终取 1 相对 2 的速度 $\mathbf u=\mathbf v_1-\mathbf v_2$。两个速度都减去同一个 $\mathbf V$，差值不变。于是

$$
m_1\mathbf v_1'+m_2\mathbf v_2'=0,\qquad
\mathbf v_1'-\mathbf v_2'=\mathbf u.
$$

这和人船问题的两条方程完全同形。解得

$$
\boxed{\mathbf v_1'=\frac{m_2}{M}\mathbf u,\qquad
\mathbf v_2'=-\frac{m_1}{M}\mathbf u}.
$$

两者动量大小相等、方向相反。较轻的物体速率更大。定义**约化质量**（reduced mass）

$$
\mu=\frac{m_1m_2}{m_1+m_2},\qquad
\frac1\mu=\frac1{m_1}+\frac1{m_2},
$$

便有 $\mathbf p_1'=\mu\mathbf u$、$\mathbf p_2'=-\mu\mathbf u$。回到实验室系时，给两个速度各加一次 $\mathbf V$。

将两质点的速度代入柯尼希定理，质心系动能为

$$
K'=\frac12\left[m_1\left(\frac{m_2}{M}\right)^2+
m_2\left(\frac{m_1}{M}\right)^2\right]u^2
=\frac12\mu u^2.
$$

因而

$$
\boxed{K=\frac{P^2}{2M}+\frac12\mu u^2}.
$$

这个分解在每一瞬间都成立。若系统总动量不变，第一项就固定了。两物体同速时，第二项为零，实验室系动能达到给定总动量下的最小值。

上面的方框公式是**柯尼希动能定理的二体特例**。若系统受到合外力，质心动能可能变化，详见[两体约化质量的解题应用](./Reduced-Mass.md)。

## 8. 应用一 · 小车与弹簧

光滑水平面上，质量为 $1\,\mathrm{kg}$ 的小车以 $8\,\mathrm{m/s}$ 的速度追上静止的 $3\,\mathrm{kg}$ 小车。两车之间装有轻弹簧。初动能有 $32\,\mathrm J$，弹簧最多能储存多少能量？

弹簧压得最紧时，两车的间距暂时不变，所以它们**速度相同**。但系统初动量向右，两车还得一起向右走。要算能存进弹簧的那部分动能，最方便的办法是跟着质心走。

设两车沿同一直线运动，弹簧起初处于原长，劲度系数 $k=300\,\mathrm{N/m}$，忽略一切耗散。向右为正。先算

$$
V=\frac{1\times8+3\times0}{1+3}=2\,\mathrm{m/s},\qquad
\mu=\frac{1\times3}{1+3}\,\mathrm{kg}=0.75\,\mathrm{kg}.
$$

刚接触时，质心系中两车的速度分别为 $+6$ 和 $-2\,\mathrm{m/s}$。压缩过程中，质心一直以 $2\,\mathrm{m/s}$ 向右运动。压缩量最大时，两车在质心系中同时静止，初始的相对运动动能全部转化为弹性势能，

$$
\frac12 kx_{\max}^2=\frac12\mu u_0^2
=\frac12\times0.75\times8^2\,\mathrm J
=24\,\mathrm J.
$$

得到 $x_{\max}=0.40\,\mathrm m$。剩下的 $8\,\mathrm J$ 正好是两车整体平动的动能 $MV^2/2$。

## 9. 应用二 · 一维碰撞

仍用上面两辆车的初始数据。碰撞期间忽略外冲量，质心速度不变。设 1 从左侧追上 2，碰前 $u_0=v_{10}-v_{20}>0$。恢复系数（coefficient of restitution）为分离速率与接近速率之比，

$$
e=\frac{v_{2f}-v_{1f}}{v_{10}-v_{20}},\qquad u_f=-e u_0.
$$

由于质心系中两个速度都正比于 $u$，碰后只需将各自的质心系速度乘以 $-e$，再加回 $V$。本题即 $v_{1f}=2-6e$、$v_{2f}=2+2e$，速度单位为 $\mathrm{m/s}$。

| 碰撞情形 | $e$ | 碰后质心系速度 $(v_{1f}',v_{2f}')$ | 碰后实验室系速度 $(v_{1f},v_{2f})$ | 动能损失 |
| --- | --- | --- | --- | --- |
| 完全弹性 | $1$ | $(-6,2)$ | $(-4,4)$ | $0$ |
| 部分弹性 | $1/2$ | $(-3,1)$ | $(-1,3)$ | $18\,\mathrm J$ |
| 完全非弹性 | $0$ | $(0,0)$ | $(2,2)$ | $24\,\mathrm J$ |

三行都满足 $m_1v_{1f}+m_2v_{2f}=8\,\mathrm{kg\,m/s}$。动能损失统一写成

$$
K_0-K_f=\frac12\mu(1-e^2)u_0^2.
$$

弹簧压缩最紧时和两车粘在一起时，速度恰好一样。区别在于前者的 $24\,\mathrm J$ 还能由弹簧释放，使两车重新分开。

**斜碰时要分方向。** 对光滑球，碰撞冲量沿接触法线，恢复系数只约束相对速度的法向分量，切向分量保持不变。即使 $e=1$，也不能把整个速度矢量直接反向。

## 10. 应用三 · 有心力问题

若两质点只受彼此的引力，两个天体都会运动。取 $\mathbf r=\mathbf r_1-\mathbf r_2$，设 2 对 1 的力为 $\mathbf F$。将两者的加速度相减，

$$
\ddot{\mathbf r}=\frac{\mathbf F}{m_1}-\frac{-\mathbf F}{m_2}
=\frac{\mathbf F}{\mu}.
$$

所以相对运动满足 $\mu\ddot{\mathbf r}=\mathbf F$。对万有引力，

$$
\ddot{\mathbf r}=-\frac{G(m_1+m_2)}{r^3}\mathbf r.
$$

现在可以沿用[有心力与轨道](./Central-Forces.md)的推导，取 $m=\mu$、$k=Gm_1m_2$。求出的 $r$ 是**两天体的间距**。要画各自在质心系中的轨道，再用

$$
\mathbf r_1'=\frac{m_2}{M}\mathbf r,\qquad
\mathbf r_2'=-\frac{m_1}{M}\mathbf r.
$$

例如等质量双星做圆周运动，若星间距为 $r$，每颗星的轨道半径都是 $r/2$，计算引力时分母仍为 $r^2$。

[力学目录](./README.md) · [转动参考系](./Rotating-Frames.md) · [有心力与轨道](./Central-Forces.md)
