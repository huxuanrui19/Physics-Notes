# 极坐标运动学 · Polar Kinematics

匀速圆周运动中，半径 $r$ 不变，速率 $v$ 也不变。为什么还能测到加速度？

先看一个更简单的问题。质点沿半径为 $R$ 的圆，从 $(R,0)$ 逆时针走到 $(0,R)$。这段运动中

- 径向坐标的变化量为 $\Delta r=0$。
- 位移为 $\Delta\mathbf r=(-R,R)$，大小是 $\sqrt{2}R$。
- 走过四分之一圆的路程是 $\pi R/2$。

这三个量各有用途。要算速度，取极限时分子用的是**位移矢量**。

## 1. 把方向也写进位矢

在固定的直角坐标系中，从 $x$ 轴正向逆时针量取极角 $\theta$，角度用弧度。取 $r>0$，沿半径向外和沿极角增大的方向分别画一个单位矢量。

$$
\mathbf e_r=(\cos\theta,\sin\theta),\qquad
\mathbf e_\theta=(-\sin\theta,\cos\theta).
$$

例如在圆的最右端，$\mathbf e_r$ 向右，$\mathbf e_\theta$ 向上。到达圆的最高点时，前者向上，后者向左。**两个基矢都在转。** 在原点，极角没有唯一取值，经过原点的运动可以改用直角坐标处理。

位矢写成 $\mathbf r=r\mathbf e_r$。任意两时刻之间的位移为

$$
\Delta\mathbf r=r_2\mathbf e_r(\theta_2)-r_1\mathbf e_r(\theta_1).
$$

只有先把两个方向放在同一组基底下，才能直接相减各分量。

## 2. 对基矢求导

用点表示对时间求导。先对 $\theta$ 求导，再乘上 $\dot\theta$，得到

$$
\begin{aligned}
\dot{\mathbf e}_r
&=(-\sin\theta,\cos\theta)\dot\theta
=\dot\theta\,\mathbf e_\theta,\\
\dot{\mathbf e}_\theta
&=(-\cos\theta,-\sin\theta)\dot\theta
=-\dot\theta\,\mathbf e_r.
\end{aligned}
$$

第二行的负号可以在 $\theta=0$ 处检查。若 $\dot\theta>0$，向上的单位矢量接下来向左转，变化量指向 $-\mathbf e_r$。

## 3. 从微小位移到速度

对 $r\mathbf e_r$ 用乘积法则。半径改变贡献一项，方向改变又贡献一项。

$$
\mathrm d\mathbf r=\mathbf e_r\,\mathrm dr+r\mathbf e_\theta\,\mathrm d\theta,
\qquad
\mathrm ds^2=\mathrm dr^2+r^2\mathrm d\theta^2.
$$

第二式用到了两个方向互相垂直。沿轨迹对时间求导，得到

$$
\boxed{\mathbf v=\dot r\,\mathbf e_r+r\dot\theta\,\mathbf e_\theta},
\qquad v^2=\dot r^2+r^2\dot\theta^2.
$$

这里 $r\dot\theta$ 是带符号的横向速度。只要 $\dot r\ne 0$，轨迹的切线就与 $\mathbf e_\theta$ 不平行。

回到开头的圆弧。把微分式里的 $\mathrm d\theta$ 直接换成 $\pi/2$，会漏掉途中 $\mathbf e_\theta$ 的转动。正确的积分为

$$
\Delta\mathbf r=R\int_0^{\pi/2}(-\sin\theta,\cos\theta)\,\mathrm d\theta=(-R,R).
$$

## 4. 加速度里的 2 从哪里来？

将速度拆成两项，分别求导。

$$
\begin{aligned}
\frac{\mathrm d}{\mathrm dt}(\dot r\,\mathbf e_r)
&=\ddot r\,\mathbf e_r+\dot r\dot\theta\,\mathbf e_\theta,\\
\frac{\mathrm d}{\mathrm dt}(r\dot\theta\,\mathbf e_\theta)
&=(\dot r\dot\theta+r\ddot\theta)\mathbf e_\theta
-r\dot\theta^2\,\mathbf e_r.
\end{aligned}
$$

第一行的 $\dot r\dot\theta$ 来自径向基矢转动，第二行的同一项来自横向速度中半径的变化。合并得到

$$
\boxed{\mathbf a=(\ddot r-r\dot\theta^2)\mathbf e_r+
(r\ddot\theta+2\dot r\dot\theta)\mathbf e_\theta}.
$$

**匀速圆周运动**取 $r=R$、$\dot\theta=\omega$ 为常量。速度方向一直在转，所以

$$
\mathbf a=-R\omega^2\mathbf e_r=-\frac{v^2}{R}\mathbf e_r.
$$

**阿基米德螺线**取 $r=bt$、$\theta=\omega t$，其中 $b,\omega>0$ 且 $t>0$。虽然 $\ddot r=\ddot\theta=0$，仍有

$$
\mathbf v=b\mathbf e_r+bt\omega\mathbf e_\theta,\qquad
\mathbf a=-bt\omega^2\mathbf e_r+2b\omega\mathbf e_\theta.
$$

## 5. 已知轨迹时，沿切线和法线分解

自然坐标跟随轨迹。设 $s$ 为弧长，$\mathbf T$ 为单位切向量，$\mathbf N$ 指向曲率中心，$\rho$ 为曲率半径。在速率和曲率都非零的光滑段上，切线转过微小角度的大小为 $\mathrm ds/\rho$，因此

$$
\frac{\mathrm d\mathbf T}{\mathrm ds}=\frac{\mathbf N}{\rho},\qquad
\mathbf a=\frac{\mathrm d}{\mathrm dt}(v\mathbf T)
=\dot v\,\mathbf T+\frac{v^2}{\rho}\mathbf N.
$$

例如小球沿竖直圆轨道内侧通过最低点，法线向上。若只有重力和轨道支持力，沿法线有 $N-mg=mv^2/R$。这里 $mv^2/R$ 是合力的法向分量，列受力图时无需再画一支向心力。

## 自检

设 $r=r_0e^{kt}$、$\theta=\omega t$。若 $k=\omega>0$，半径越来越快地增大，径向合力能否为零？

代入 $\dot r=kr$、$\ddot r=k^2r$，得到 $a_r=(k^2-\omega^2)r$、$a_\theta=2kr\omega$。此时径向合力恰好为零，横向合力仍然存在。判断径向受力要看 $a_r$，单看 $\ddot r$ 会误判。

[力学目录](./README.md) · [转动参考系](./Rotating-Frames.md) · [有心力与轨道](./Central-Forces.md)
