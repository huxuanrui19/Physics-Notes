# 有心力与轨道 · Central Forces and Orbits

已知质点的位置和速度，能否直接判断它会离中心多远？先用角动量消去角速度，再用能量找出径向运动的边界。若还想知道轨道形状，就把极角当作自变量。

## 1. 横向方程给出角动量

设固定中心为原点，质点质量为 $m$，受力 $\mathbf F=F(r)\mathbf e_r$，向外为正。由[极坐标加速度](./Polar-Kinematics.md)的横向分量，

$$
0=mr a_\theta=m(r^2\ddot\theta+2r\dot r\dot\theta)
=\frac{\mathrm d}{\mathrm dt}(mr^2\dot\theta).
$$

所以垂直于轨道平面的角动量分量 $L=mr^2\dot\theta$ 守恒。位矢单位时间扫过的面积为 $r^2|\dot\theta|/2=|L|/(2m)$。靠近中心时，角速度的大小按 $1/r^2$ 增长。

## 2. 用有效势能找转折点

设 $F(r)=-U'(r)$。把 $\dot\theta=L/(mr^2)$ 代入动能，得

$$
E=\frac12m\dot r^2+U_{\mathrm{eff}}(r),\qquad
U_{\mathrm{eff}}(r)=U(r)+\frac{L^2}{2mr^2}.
$$

这里多出的正项是横向动能。与[匀速转动系](./Rotating-Frames.md)中固定 $\omega$ 时的负离心势能不同，这里固定的是 $L$。

- $E\ge U_{\mathrm{eff}}$ 给出允许的半径。若有多个分离区间，取初始位置所在的区间。
- $E=U_{\mathrm{eff}}$ 时 $\dot r=0$。普通单根对应径向转折点，此时仍可有横向速度。
- 若还满足 $U_{\mathrm{eff}}'(r_c)=0$ 且 $L\ne0$，则可做圆周运动。

由 $m\ddot r=-U_{\mathrm{eff}}'(r)$，令 $r=r_c+\delta r$，保留一阶项，

$$
m\,\delta\ddot r=-U_{\mathrm{eff}}''(r_c)\,\delta r.
$$

二阶导数为正时，小扰动引起振动，圆轨道稳定。为负时扰动可指数增长。为零时需要继续分析高阶项。

## 3. 比耐方程 · Binet equation

当 $L\ne0$ 时，极角随时间单调变化。令 $u=1/r$，以下 $u'$ 和 $u''$ 都对 $\theta$ 求导。先算

$$
\dot\theta=\frac{L}{m}u^2,\qquad
\dot r=-\frac{u'}{u^2}\dot\theta=-\frac{L}{m}u'.
$$

两个 $u^2$ 正好约掉。再求一次时间导数，

$$
\ddot r=-\frac{L^2}{m^2}u^2u'',\qquad
r\dot\theta^2=\frac{L^2}{m^2}u^3.
$$

代入 $m(\ddot r-r\dot\theta^2)=F(r)$，得到

$$
\boxed{u''+u=-\frac{mF(1/u)}{L^2u^2}}.
$$

若 $L=0$，质点沿径向运动，直接用径向方程即可。

## 4. 平方反比引力

取 $F(r)=-k/r^2$、$U(r)=-k/r$，其中 $k>0$，势能零点在无穷远。比耐方程化为 $u''+u=mk/L^2$。选近心点方向为极轴，通解可写成

$$
r=\frac{p}{1+e\cos\theta},\qquad p=\frac{L^2}{mk}.
$$

将 $u=(1+e\cos\theta)/p$ 代入 $E=L^2[(u')^2+u^2]/(2m)-ku$，角度项抵消，得到

$$
e^2=1+\frac{2EL^2}{mk^2}.
$$

对这里的非零角动量轨道，$E<0$ 对应椭圆（含圆），$E=0$ 对应抛物线，$E>0$ 对应双曲线。换用其他势能时，要重新检查无穷远处的势能和允许区间。

## 5. 例题：从初速度求远近心距

质量为 $m$ 的小球在距固定中心 $R$ 处沿垂直于半径的方向出发，初速为 $v_0=\sqrt{3k/(2mR)}$，受上述平方反比引力。出发点是近心点还是远心点？

**先看初始趋势。** 初始 $\dot r=0$，由径向方程，

$$
\ddot r(0)=\frac{v_0^2}{R}-\frac{k}{mR^2}=\frac{k}{2mR^2}>0.
$$

半径从这里开始增大，出发点是近心点。注意此时合力仍指向中心。

**再求另一端。** 初始条件给出

$$
L^2=m^2R^2v_0^2=\frac32mkR,\qquad
E=\frac12mv_0^2-\frac{k}{R}=-\frac{k}{4R}.
$$

由 $E<0$ 知轨道束缚。在转折点令 $\dot r=0$，

$$
-\frac{k}{4R}=-\frac{k}{r}+\frac{3kR}{4r^2}
\quad\Longrightarrow\quad (r-R)(r-3R)=0.
$$

所以近心距为 $R$，远心距为 $3R$。用轨道方程验算，$p=3R/2$、$e=1/2$，代入 $\theta=0,\pi$ 恰好得到这两个半径。

[力学目录](./README.md) · [极坐标运动学](./Polar-Kinematics.md) · [转动参考系](./Rotating-Frames.md) · [质心系](./Center-of-Mass.md)
