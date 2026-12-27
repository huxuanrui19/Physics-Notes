# 两体约化质量的解题应用 · Reduced Mass

约化质量 $\mu$ 描述的是两物体相对运动的惯性。为什么两个质量越大，改变相对速度就越难？先看两者只受彼此作用力的情形。

## 1. 约化质量的定义与性质

取 $\mathbf r=\mathbf r_1-\mathbf r_2$，记 2 对 1 的力为 $\mathbf F$。由牛顿运动定律，

$$
\ddot{\mathbf r}=\frac{\mathbf F}{m_1}-\frac{-\mathbf F}{m_2}
=\left(\frac1{m_1}+\frac1{m_2}\right)\mathbf F.
$$

若把相对运动写成 $\mathbf F=\mu\ddot{\mathbf r}$，系数就由下式唯一确定，

$$
\boxed{\frac1\mu=\frac1{m_1}+\frac1{m_2}},\qquad
\mu=\frac{m_1m_2}{m_1+m_2}.
$$

交换两个物体，$\mathbf r$ 和 $\mathbf F$ 同时反向，$\mu$ 不变。设 $0<m_1\le m_2$，则

$$
\mu=\frac{m_1}{1+m_1/m_2},\qquad \frac{m_1}{2}\le\mu<m_1.
$$

两者等重时取下界。固定 $m_1$，让 $m_2$ 趋于无穷大，$\mu$ 趋近 $m_1$。这两个极限分别对应两端同样容易移动、另一端近似固定的情形。

在[质心系](./Center-of-Mass.md)中，同一个系数还出现在动量和动能里。令 $\mathbf u=\dot{\mathbf r}$，则 $\mathbf p_1'=-\mathbf p_2'=\mu\mathbf u$，$K'=\mu u^2/2$。

### 存在外力时

记 $M=m_1+m_2$，$\mathbf f_1,\mathbf f_2$ 为两者各自所受的合外力。先分别写出

$$
m_1\mathbf a_1=\mathbf F+\mathbf f_1,\qquad
m_2\mathbf a_2=-\mathbf F+\mathbf f_2.
$$

方程直接相加得到质心运动。各自除以质量后再相减，得到相对运动，

$$
\begin{aligned}
M\ddot{\mathbf R}&=\mathbf f_1+\mathbf f_2,\\
\mu\ddot{\mathbf r}&=\mathbf F+
\mu\left(\frac{\mathbf f_1}{m_1}-\frac{\mathbf f_2}{m_2}\right).
\end{aligned}
$$

- 两者只受相互作用，或外力单独产生的加速度相同，便有 $\mu\ddot{\mathbf r}=\mathbf F$。同一匀强重力场中的自由落体就是后一种情况。
- 只给 1 施加外力 $\mathbf f$，相对方程中多出 $(m_2/M)\mathbf f$。即使质心在加速，仍能用约化质量。
- 若力还依赖质心位置或速度，相对方程可能无法独立求解，需要联立质心方程。

## 2. 求时间用方程，求极值可用能量

由柯尼希定理的二体形式，

$$
K=\frac12 MV^2+\underbrace{\frac12\mu u^2}_{K_{\mathrm{rel}}}.
$$

将相对运动方程点乘 $\mathrm d\mathbf r$，可得

$$
\Delta K_{\mathrm{rel}}=\int
\left[\mathbf F+\mu\left(\frac{\mathbf f_1}{m_1}-\frac{\mathbf f_2}{m_2}\right)\right]
\cdot\mathrm d\mathbf r.
$$

若外力项抵消，内力又来自只依赖相对位置的势能 $U$，则 $\frac12\mu u^2+U$ 守恒。若有滑动摩擦，可直接用摩擦力乘相对滑动路程计算耗散。

最后若要求各自的对地速度，再还原

$$
\mathbf v_1=\mathbf V+\frac{m_2}{M}\mathbf u,\qquad
\mathbf v_2=\mathbf V-\frac{m_1}{M}\mathbf u.
$$

## 3. 双车弹簧：从接触时间到最大伸长

光滑水平面上，车 1 在右，车 2 在左。两车用劲度系数为 $k$、原长为 $\ell_0$ 的轻弹簧连接。向右为正，取伸长量 $x=x_1-x_2-\ell_0$，压缩时 $x<0$。右车受到的弹簧力为 $-kx$。

### 原长处以相对速率 $u_0$ 靠近

初始 $x=0,\ \dot x=-u_0$，相对运动满足

$$
\mu\ddot x=-kx,\qquad
\omega=\sqrt{\frac{k}{\mu}},\qquad
x(t)=-\frac{u_0}{\omega}\sin\omega t.
$$

第一次压缩最紧时 $\dot x=0$，经历四分之一周期。再过四分之一周期，弹簧恢复原长。

$$
\boxed{T=2\pi\sqrt{\frac{\mu}{k}},\qquad
|x|_{\max}=u_0\sqrt{\frac{\mu}{k}}}.
$$

若弹簧只固定在一辆车上，另一辆车与弹簧接触但不粘连，则恢复原长时分离，接触时间为 $T/2$。代入[小车例题](./Center-of-Mass.md)的 $\mu=0.75\,\mathrm{kg}$、$k=300\,\mathrm{N/m}$、$u_0=8\,\mathrm{m/s}$，得到最大压缩量 $0.40\,\mathrm m$，接触时间 $\pi/20\,\mathrm s$。

### 改为两车静止，从原长开始恒力拉右车

从 $t=0$ 起给右车施加向右的恒力 $F_0$。质心加速度为 $F_0/M$，相对方程为

$$
\mu\ddot x=-kx+\frac{m_2}{M}F_0=-k(x-x_*),\qquad
x_*=\frac{m_2F_0}{Mk}.
$$

$x_*$ 是两车加速度相等时的伸长量。此时弹簧恰好以 $kx_*=m_2F_0/M$ 的力带动左车。相对运动从 $x=0$ 静止出发，绕 $x_*$ 振动，振幅为 $x_*$，所以

$$
x(t)=x_*(1-\cos\omega t),\qquad
\boxed{x_{\max}=2x_*=\frac{2m_2F_0}{Mk}}.
$$

**为什么不能列 $F_0x_{\max}=kx_{\max}^2/2$？** 拉力作用点走的是右车的对地位移 $\Delta x_1=\Delta X+(m_2/M)x_{\max}$。其中 $F_0\Delta X$ 转化为质心动能，只有余下的功在最大伸长时储存在弹簧中。两车等重时，答案是 $F_0/k$，可用来检查系数。

## 4. 木块滑上木板：板至少要多长？

质量 $m_1$ 的小木块以速度 $v_0$ 从左端滑上静止的长木板，板的质量为 $m_2$。地面光滑，块与板间的动摩擦因数为 $\eta$。忽略木块尺寸，求木块恰好不滑出的最小板长。

板长限制的是木块**相对木板**的位移。取向右为正，滑动时摩擦力大小 $f=\eta m_1g$，木块减速、木板加速，故

$$
\mu\dot u=-f,\qquad
t_{\text{共速}}=\frac{\mu v_0}{f}.
$$

共速时相对动能降为零。由相对运动的功与能，

$$
fL_{\min}=\frac12\mu v_0^2
\quad\Longrightarrow\quad
\boxed{L_{\min}=\frac{m_2}{m_1+m_2}\frac{v_0^2}{2\eta g}}.
$$

为什么一对摩擦力只算一次 $fL$？对地看，摩擦力对木块做功 $-f\Delta x_1$，对板做功 $+f\Delta x_2$，总和恰为 $-f(\Delta x_1-\Delta x_2)$。若还要求共速时板对地移动了多远，可用 $\Delta x_2=ft_{\text{共速}}^2/(2m_2)$。

当板很重时，结果回到固定地面上的制动距离。两者等重时，板长只需该距离的一半。

## 5. 两星逃逸：最近时相对速度为零吗？

两颗星只受彼此引力，初始间距为 $r_0$，初始相对速度与连线垂直。要让间距最终趋于无穷大，初始相对速率至少是多少？

无穷远处势能取零。临界逃逸时相对速率趋于零，质心仍可运动。只对相对运动列能量方程，

$$
\frac12\mu u_{\min}^2-\frac{Gm_1m_2}{r_0}=0
\quad\Longrightarrow\quad
\boxed{u_{\min}=\sqrt{\frac{2G(m_1+m_2)}{r_0}}}.
$$

若在质心系中观察两颗等质量星，每颗星的临界速率都是 $u_{\min}/2$。

这里初始时刻就是临界轨道的近心点。与一维弹簧题不同，距离取极值只要求 $\dot r=0$。由[极坐标运动学](./Polar-Kinematics.md)，

$$
u^2=\dot r^2+r^2\dot\theta^2.
$$

切向速度仍可非零。求一般轨道的最近距离时，要保留角动量 $L=\mu r^2\dot\theta$ 对应的动能 $L^2/(2\mu r^2)$，再用[有效势能](./Central-Forces.md)求转折点。

[力学目录](./README.md) · [质心系](./Center-of-Mass.md) · [巴普斯定理与质心](./Pappus.md)
