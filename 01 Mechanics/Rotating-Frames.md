# 转动参考系 · Rotating Frames

[极坐标运动学](./Polar-Kinematics.md)中，基矢跟着质点的极角转。现在把坐标轴画在转盘上，坐标轴跟着转盘转。即使质点相对盘面静止，在地面看来，它的位矢也可能在变。

## 1. 同一个矢量，两种时间导数

先让惯性系和转动系共用一个固定原点。记两系中的求导算符为 $D$ 和 $D'$，转动系相对惯性系的角速度为 $\boldsymbol\Omega$。

取固连在盘上的正交单位基矢 $\mathbf e_i'$。在极短时间内，它们跟着转盘转过 $\boldsymbol\Omega\,\mathrm dt$，因此 $D\mathbf e_i'=\boldsymbol\Omega\times\mathbf e_i'$。将任意矢量展开为 $\mathbf A=\sum_i A_i'\mathbf e_i'$，得

$$
D\mathbf A=\sum_i\dot A_i'\mathbf e_i'+\sum_i A_i'D\mathbf e_i'
=D'\mathbf A+\boldsymbol\Omega\times\mathbf A.
$$

第一项记录盘上观察者看见的分量变化，第二项记录坐标轴本身的转动。

## 2. 连用两次求导公式

令 $\mathbf v'=D'\mathbf r$、$\mathbf a'=D'\mathbf v'$。第一次求导得

$$
\mathbf v=\mathbf v'+\boldsymbol\Omega\times\mathbf r.
$$

第二次求导时，两项都要用惯性系的导数。

$$
\begin{aligned}
D\mathbf v'&=\mathbf a'+\boldsymbol\Omega\times\mathbf v',\\
D(\boldsymbol\Omega\times\mathbf r)
&=\dot{\boldsymbol\Omega}\times\mathbf r
+\boldsymbol\Omega\times(\mathbf v'+\boldsymbol\Omega\times\mathbf r).
\end{aligned}
$$

两行各贡献一个 $\boldsymbol\Omega\times\mathbf v'$。将两行相加代入 $m\mathbf a=\mathbf F$，把相对加速度单独留在左侧，就得到转动系的运动方程

$$
m\mathbf a'=\mathbf F
-2m\boldsymbol\Omega\times\mathbf v'
-m\dot{\boldsymbol\Omega}\times\mathbf r
-m\boldsymbol\Omega\times(\boldsymbol\Omega\times\mathbf r).
$$

| 惯性力 | 如何判断方向 |
| --- | --- |
| 科里奥利力 Coriolis force | 按右手定则求 $\boldsymbol\Omega\times\mathbf v'$ 后反向。它与相对速度垂直，因而对相对运动不做功。 |
| 欧拉力 Euler force | 方向与 $\dot{\boldsymbol\Omega}\times\mathbf r$ 相反。即使质点在盘上静止，转盘加速时也可能出现。 |
| 离心力 Centrifugal force | 从转轴垂直向外，大小为 $m\Omega^2\rho$，其中 $\rho$ 是到轴的距离。 |

若转动系原点还有惯性系加速度 $\mathbf a_O$，由绝对位矢 $\mathbf R_O+\mathbf r$ 再求两次导数，右边还需加上 $-m\mathbf a_O$。

## 3. 光滑旋转直杆上的珠子

水平直杆绕竖直轴以恒定角速度 $\omega>0$ 逆时针转动。珠子套在杆上，初始距轴 $r_0>0$，相对杆静止。忽略摩擦，竖直方向受力平衡。

在随杆系中，$\mathbf v'=\dot r\mathbf e_r$，$\mathbf a'=\ddot r\mathbf e_r$。记杆对珠子的水平作用力为 $N_\theta\mathbf e_\theta$。沿杆和垂直杆分别列式

$$
m\ddot r=m\omega^2r,\qquad 0=N_\theta-2m\omega\dot r.
$$

由初始条件得

$$
r(t)=r_0\cosh(\omega t),\qquad N_\theta=2m\omega\dot r.
$$

珠子向外滑时，杆必须沿转动方向推它，才能让它跟上转盘。换到惯性系，代入 $\dot\theta=\omega$，直接得到 $a_r=\ddot r-r\omega^2=0$ 和 $a_\theta=2\omega\dot r$，两系给出同一个杆力。

## 4. 珠子增加的动能来自哪里？

在随杆系中，将径向方程乘 $\dot r$ 并积分，有

$$
\frac12m\dot r^2-\frac12m\omega^2r^2=-\frac12m\omega^2r_0^2.
$$

在地面系中，珠子还有横向速度 $r\omega$。杆力的功率为 $N_\theta r\omega=2m\omega^2r\dot r$，恰好等于地面系动能的变化率。维持杆匀速转动的外部装置提供了能量。

推广到角速度矢量恒定、势能 $U$ 在转动系中不显含时间、其余约束力对相对运动不做功的情形。用 $\mathbf v'$ 点乘运动方程，离心力对应势能 $-m\Omega^2\rho^2/2$，于是

$$
E'=\frac12m v'^2+U-\frac12m\Omega^2\rho^2
=E-\boldsymbol\Omega\cdot\mathbf L=\text{常量}.
$$

最后一个等式可用 $\mathbf v'=\mathbf v-\boldsymbol\Omega\times\mathbf r$ 展开验证。其中 $E$ 和 $\mathbf L$ 是惯性系机械能和对固定原点的角动量。两者可以各自变化。

## 5. 地球上的方向判断

在当地东、北、天坐标中，纬度为 $\lambda$ 时，地球自转角速度为 $(0,\Omega\cos\lambda,\Omega\sin\lambda)$。水平向北运动的物体，科里奥利加速度的东向分量为 $2\Omega v\sin\lambda$。由此可见北半球向右偏、南半球向左偏。竖直下落时则要重新算叉乘，初始向下速度会产生向东的偏转趋势。

对理想小振幅傅科摆，取从上方看逆时针为正，摆面相对地面的进动角速度近似为 $-\Omega\sin\lambda$。方向有正负，周期取正值

$$
T_{\mathrm F}=\frac{2\pi}{\Omega\,|\sin\lambda|}
=\frac{\text{一个恒星日}}{|\sin\lambda|}.
$$

赤道处这一进动效应消失，没有有限的进动周期。

[力学目录](./README.md) · [有心力与轨道](./Central-Forces.md)
