A disk of inertia ```Id``` is connected to an extremity of a bar with a distance of ```a``` of its center. This bar has length ```b``` and mass ```mb``` and in the other extremity is connected a piston of mass ```mp```.

So, lets call ```(x, y)``` the position of the extremity of the bar connected to the disk, and ```(x+q, 0)``` the position of the piston.


## Constraint functions


To solve this problem we are going to use three variables that we call ```x```, ```y``` and ```q```.
Therefore, our variable vector ```X```  is ```(x, y, q)```.

As this problem has only one degree of freedom, that could be the angle ```theta``` of the disk, we need two constraint functions:

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\bold{g}&space;=&space;\begin{bmatrix}&space;x^2&plus;y^2-a^2&space;\\&space;y^2&plus;q^2-b^2&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\bold{g}&space;=&space;\begin{bmatrix}&space;x^2&plus;y^2-a^2&space;\\&space;y^2&plus;q^2-b^2&space;\end{bmatrix}" title="\bold{g} = \begin{bmatrix} x^2+y^2-a^2 \\ y^2+q^2-b^2 \end{bmatrix}" /></a>
</p>

So, the gradient is

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\nabla&space;\bold{g}&space;=&space;\begin{bmatrix}&space;2x&space;&&space;0&space;\\&space;2y&space;&&space;2y&space;\\&space;0&space;&&space;2q&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\nabla&space;\bold{g}&space;=&space;\begin{bmatrix}&space;2x&space;&&space;0&space;\\&space;2y&space;&&space;2y&space;\\&space;0&space;&&space;2q&space;\end{bmatrix}" title="\nabla \bold{g} = \begin{bmatrix} 2x & 0 \\ 2y & 2y \\ 0 & 2q \end{bmatrix}" /></a>
</p>

## Energy

In this problem, we have three objects and we don't have any potential energy, only kinetic energy.

#### Disk's energy

If it rotates with an angular speed of ```w```, it will have the energy of

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;E_{disk}&space;=&space;\dfrac{1}{2}I_{d}&space;\cdot&space;\omega^2&space;=&space;\dfrac{I_{d}}{2a^2}\cdot&space;\left(\dot{x}^2&plus;\dot{y}^2\right)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;E_{disk}&space;=&space;\dfrac{1}{2}I_{d}&space;\cdot&space;\omega^2&space;=&space;\dfrac{I_{d}}{2a^2}\cdot&space;\left(\dot{x}^2&plus;\dot{y}^2\right)" title="E_{disk} = \dfrac{1}{2}I_{d} \cdot \omega^2 = \dfrac{I_{d}}{2a^2}\cdot \left(\dot{x}^2+\dot{y}^2\right)" /></a>
</p>

#### Bar's energy

After some calculs, we get the energy like

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;E_{bar}&space;=&space;\dfrac{1}{2}m_{b}\cdot&space;\left(\dot{x}^2\&space;&plus;&space;\dfrac{1}{3}\dot{y}^2&plus;\dfrac{1}{3}\dot{q}^2&space;&plus;&space;\dot{x}\dot{q}&space;\right)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;E_{bar}&space;=&space;\dfrac{1}{2}m_{b}\cdot&space;\left(\dot{x}^2\&space;&plus;&space;\dfrac{1}{3}\dot{y}^2&plus;\dfrac{1}{3}\dot{q}^2&space;&plus;&space;\dot{x}\dot{q}&space;\right)" title="E_{bar} = \dfrac{1}{2}m_{b}\cdot \left(\dot{x}^2\ + \dfrac{1}{3}\dot{y}^2+\dfrac{1}{3}\dot{q}^2 + \dot{x}\dot{q} \right)" /></a>
</p>

#### Piston's energy

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;E_{piston}&space;=&space;\dfrac{1}{2}m_{p}&space;\cdot&space;(\dot{x}&plus;\dot{q})^2&space;=&space;\dfrac{1}{2}m_{p}\left(\dot{x}^2&space;&plus;&space;2\dot{x}\dot{q}&plus;\dot{q}^2\right)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;E_{piston}&space;=&space;\dfrac{1}{2}m_{p}&space;\cdot&space;(\dot{x}&plus;\dot{q})^2&space;=&space;\dfrac{1}{2}m_{p}\left(\dot{x}^2&space;&plus;&space;2\dot{x}\dot{q}&plus;\dot{q}^2\right)" title="E_{piston} = \dfrac{1}{2}m_{p} \cdot (\dot{x}+\dot{q})^2 = \dfrac{1}{2}m_{p}\left(\dot{x}^2 + 2\dot{x}\dot{q}+\dot{q}^2\right)" /></a>
</p>

#### Total energy

Summing all the energies we get

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\begin{align*}&space;2E&space;&&space;=&space;\left(\dfrac{I_{d}}{a^2}&plus;m_{b}&plus;m_{p}\right)\dot{x}^2&space;&plus;&space;\left(\dfrac{I_{d}}{a^2}&space;&plus;&space;\dfrac{1}{3}m_{b}\right)\dot{y}^2&space;&plus;&space;\left(\dfrac{1}{3}m_{b}&plus;m_{p}\right)\cdot&space;\dot{q}^2&space;\\&space;&&space;&plus;&space;\left(0\right)&space;\cdot&space;\dot{x}\dot{y}&space;&plus;&space;\left(m_{b}&plus;2m_{p}\right)&space;\dot{x}\dot{q}&space;&plus;&space;\left(0\right)\cdot&space;\dot{y}\dot{q}&space;\end{align*}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\begin{align*}&space;2E&space;&&space;=&space;\left(\dfrac{I_{d}}{a^2}&plus;m_{b}&plus;m_{p}\right)\dot{x}^2&space;&plus;&space;\left(\dfrac{I_{d}}{a^2}&space;&plus;&space;\dfrac{1}{3}m_{b}\right)\dot{y}^2&space;&plus;&space;\left(\dfrac{1}{3}m_{b}&plus;m_{p}\right)\cdot&space;\dot{q}^2&space;\\&space;&&space;&plus;&space;\left(0\right)&space;\cdot&space;\dot{x}\dot{y}&space;&plus;&space;\left(m_{b}&plus;2m_{p}\right)&space;\dot{x}\dot{q}&space;&plus;&space;\left(0\right)\cdot&space;\dot{y}\dot{q}&space;\end{align*}" title="\begin{align*} 2E & = \left(\dfrac{I_{d}}{a^2}+m_{b}+m_{p}\right)\dot{x}^2 + \left(\dfrac{I_{d}}{a^2} + \dfrac{1}{3}m_{b}\right)\dot{y}^2 + \left(\dfrac{1}{3}m_{b}+m_{p}\right)\cdot \dot{q}^2 \\ & + \left(0\right) \cdot \dot{x}\dot{y} + \left(m_{b}+2m_{p}\right) \dot{x}\dot{q} + \left(0\right)\cdot \dot{y}\dot{q} \end{align*}" /></a>
</p>

Putting it in a matricial form we get:

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;2E&space;=&space;\begin{bmatrix}&space;\dot{x}&space;&&space;\dot{y}&space;&&space;\dot{q}&space;\end{bmatrix}&space;\begin{bmatrix}&space;\frac{I_{d}}{a^2}&plus;m_{b}&plus;m_{p}&space;&&space;0&space;&&space;\frac{1}{2}m_{b}&plus;m_{p}&space;\\&space;0&space;&&space;\frac{I_{d}}{a^2}&space;&plus;&space;\frac{1}{3}m_{b}&space;&&space;0&space;\\&space;\frac{1}{2}m_{b}&plus;m_{p}&space;&&space;0&space;&&space;\frac{1}{3}m_{b}&plus;m_{p}&space;\end{bmatrix}&space;\begin{bmatrix}&space;\dot{x}&space;\\&space;\dot{y}&space;\\&space;\dot{q}&space;\end{bmatrix}&space;=&space;\left[\bold{\dot{X}}\right]^{T}&space;\left[M\right]&space;\left[\bold{\dot{X}}\right]" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;2E&space;=&space;\begin{bmatrix}&space;\dot{x}&space;&&space;\dot{y}&space;&&space;\dot{q}&space;\end{bmatrix}&space;\begin{bmatrix}&space;\frac{I_{d}}{a^2}&plus;m_{b}&plus;m_{p}&space;&&space;0&space;&&space;\frac{1}{2}m_{b}&plus;m_{p}&space;\\&space;0&space;&&space;\frac{I_{d}}{a^2}&space;&plus;&space;\frac{1}{3}m_{b}&space;&&space;0&space;\\&space;\frac{1}{2}m_{b}&plus;m_{p}&space;&&space;0&space;&&space;\frac{1}{3}m_{b}&plus;m_{p}&space;\end{bmatrix}&space;\begin{bmatrix}&space;\dot{x}&space;\\&space;\dot{y}&space;\\&space;\dot{q}&space;\end{bmatrix}&space;=&space;\left[\bold{\dot{X}}\right]^{T}&space;\left[M\right]&space;\left[\bold{\dot{X}}\right]" title="2E = \begin{bmatrix} \dot{x} & \dot{y} & \dot{q} \end{bmatrix} \begin{bmatrix} \frac{I_{d}}{a^2}+m_{b}+m_{p} & 0 & \frac{1}{2}m_{b}+m_{p} \\ 0 & \frac{I_{d}}{a^2} + \frac{1}{3}m_{b} & 0 \\ \frac{1}{2}m_{b}+m_{p} & 0 & \frac{1}{3}m_{b}+m_{p} \end{bmatrix} \begin{bmatrix} \dot{x} \\ \dot{y} \\ \dot{q} \end{bmatrix} = \left[\bold{\dot{X}}\right]^{T} \left[M\right] \left[\bold{\dot{X}}\right]" /></a>
</p>

## Lagrangian

As we know, we have the lagrangian operator:

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\bold{L}&space;=&space;\dfrac{d}{dt}\left(\dfrac{\partial&space;E}{\partial&space;\bold{\dot{X}}}\right)&space;-&space;\dfrac{\partial&space;E}{\partial&space;\bold{X}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\bold{L}&space;=&space;\dfrac{d}{dt}\left(\dfrac{\partial&space;E}{\partial&space;\bold{\dot{X}}}\right)&space;-&space;\dfrac{\partial&space;E}{\partial&space;\bold{X}}" title="\bold{L} = \dfrac{d}{dt}\left(\dfrac{\partial E}{\partial \bold{\dot{X}}}\right) - \dfrac{\partial E}{\partial \bold{X}}" /></a>
</p>

Which, with the matricial notation of energy we get only:

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\bold{L}&space;=&space;\left[M\right]&space;\cdot&space;\left[\bold{\ddot{X}}\right]" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\bold{L}&space;=&space;\left[M\right]&space;\cdot&space;\left[\bold{\ddot{X}}\right]" title="\bold{L} = \left[M\right] \cdot \left[\bold{\ddot{X}}\right]" /></a>
</p>

## Lagrange multipliers

Once we get the lagrangian, and knowing that there is no external force, we have:

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\left[\bold{L}\right]&space;&plus;&space;\left[\nabla&space;\bold{g}\right]&space;\cdot&space;\left[\lambda\right]&space;=&space;\left[0\right]" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\left[\bold{L}\right]&space;&plus;&space;\left[\nabla&space;\bold{g}\right]&space;\cdot&space;\left[\lambda\right]&space;=&space;\left[0\right]" title="\left[\bold{L}\right] + \left[\nabla \bold{g}\right] \cdot \left[\lambda\right] = \left[0\right]" /></a>
</p>

Which gives us

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\begin{bmatrix}\left[M\right]&space;&&space;\left[\nabla&space;\bold{g}\right]&space;\end{bmatrix}&space;\cdot&space;\begin{bmatrix}&space;\bold{\ddot{X}}\\&space;\left[\lambda\right]&space;\end{bmatrix}&space;=&space;\left[0\right]" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\begin{bmatrix}\left[M\right]&space;&&space;\left[\nabla&space;\bold{g}\right]&space;\end{bmatrix}&space;\cdot&space;\begin{bmatrix}&space;\bold{\ddot{X}}\\&space;\left[\lambda\right]&space;\end{bmatrix}&space;=&space;\left[0\right]" title="\begin{bmatrix}\left[M\right] & \left[\nabla \bold{g}\right] \end{bmatrix} \cdot \begin{bmatrix} \bold{\ddot{X}}\\ \left[\lambda\right] \end{bmatrix} = \left[0\right]" /></a>
</p>

Adding the constraint functions we get

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\begin{bmatrix}&space;\left[M\right]&space;&&space;\left[\nabla&space;\bold{g}\right]&space;\\&space;\left[\nabla&space;\bold{g}\right]^{T}&space;&&space;\left[0\right]&space;\end{bmatrix}&space;\cdot&space;\begin{bmatrix}&space;\bold{\ddot{X}}\\&space;\left[\lambda\right]&space;\end{bmatrix}&space;=&space;\begin{bmatrix}&space;\left[0\right]&space;\\&space;-\alpha^2&space;\cdot&space;\bold{g}&space;-&space;2\alpha&space;\cdot&space;\nabla&space;\bold{g}&space;\cdot&space;\bold{\dot{X}}&space;-&space;\nabla&space;\nabla&space;\bold{g}:\bold{\dot{X}}\bold{\dot{X}}&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\begin{bmatrix}&space;\left[M\right]&space;&&space;\left[\nabla&space;\bold{g}\right]&space;\\&space;\left[\nabla&space;\bold{g}\right]^{T}&space;&&space;\left[0\right]&space;\end{bmatrix}&space;\cdot&space;\begin{bmatrix}&space;\bold{\ddot{X}}\\&space;\left[\lambda\right]&space;\end{bmatrix}&space;=&space;\begin{bmatrix}&space;\left[0\right]&space;\\&space;-\alpha^2&space;\cdot&space;\bold{g}&space;-&space;2\alpha&space;\cdot&space;\nabla&space;\bold{g}&space;\cdot&space;\bold{\dot{X}}&space;-&space;\nabla&space;\nabla&space;\bold{g}:\bold{\dot{X}}\bold{\dot{X}}&space;\end{bmatrix}" title="\begin{bmatrix} \left[M\right] & \left[\nabla \bold{g}\right] \\ \left[\nabla \bold{g}\right]^{T} & \left[0\right] \end{bmatrix} \cdot \begin{bmatrix} \bold{\ddot{X}}\\ \left[\lambda\right] \end{bmatrix} = \begin{bmatrix} \left[0\right] \\ -\alpha^2 \cdot \bold{g} - 2\alpha \cdot \nabla \bold{g} \cdot \bold{\dot{X}} - \nabla \nabla \bold{g}:\bold{\dot{X}}\bold{\dot{X}} \end{bmatrix}" /></a>
</p>

Which gives, in our case

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\begin{bmatrix}&space;M_{11}&&space;0&space;&&space;M_{13}&space;&&space;2x&space;&&space;0&space;\\&space;0&space;&&space;M_{22}&space;&&space;0&space;&&space;2y&space;&&space;2y&space;\\&space;M_{13}&&space;0&space;&&space;M_{33}&space;&&space;0&space;&&space;2q&space;\\&space;2x&space;&&space;2y&space;&&space;0&space;&&space;0&space;&&space;0&space;\\&space;0&space;&&space;2y&space;&&space;2q&space;&&space;0&space;&&space;0&space;\end{bmatrix}&space;\cdot&space;\begin{bmatrix}&space;\ddot{x}&space;\\&space;\ddot{y}&space;\\&space;\ddot{q}&space;\\&space;\lambda_{1}&space;\\&space;\lambda_{2}&space;\end{bmatrix}&space;=&space;\begin{bmatrix}&space;0&space;\\&space;0&space;\\&space;0&space;\\&space;-\alpha^2&space;\left(x^2&plus;y^2-a^2\right)&space;-&space;4\alpha&space;\left(x\dot{x}&plus;y\dot{y}\right)&space;-&space;2\left(\dot{x}^2&plus;\dot{y}^2\right)&space;\\&space;-\alpha^2&space;\left(y^2&plus;q^2-b^2\right)&space;-&space;4\alpha&space;\left(y\dot{y}&plus;q\dot{q}\right)&space;-&space;2\left(\dot{y}^2&plus;\dot{q}^2\right)&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\begin{bmatrix}&space;M_{11}&&space;0&space;&&space;M_{13}&space;&&space;2x&space;&&space;0&space;\\&space;0&space;&&space;M_{22}&space;&&space;0&space;&&space;2y&space;&&space;2y&space;\\&space;M_{13}&&space;0&space;&&space;M_{33}&space;&&space;0&space;&&space;2q&space;\\&space;2x&space;&&space;2y&space;&&space;0&space;&&space;0&space;&&space;0&space;\\&space;0&space;&&space;2y&space;&&space;2q&space;&&space;0&space;&&space;0&space;\end{bmatrix}&space;\cdot&space;\begin{bmatrix}&space;\ddot{x}&space;\\&space;\ddot{y}&space;\\&space;\ddot{q}&space;\\&space;\lambda_{1}&space;\\&space;\lambda_{2}&space;\end{bmatrix}&space;=&space;\begin{bmatrix}&space;0&space;\\&space;0&space;\\&space;0&space;\\&space;-\alpha^2&space;\left(x^2&plus;y^2-a^2\right)&space;-&space;4\alpha&space;\left(x\dot{x}&plus;y\dot{y}\right)&space;-&space;2\left(\dot{x}^2&plus;\dot{y}^2\right)&space;\\&space;-\alpha^2&space;\left(y^2&plus;q^2-b^2\right)&space;-&space;4\alpha&space;\left(y\dot{y}&plus;q\dot{q}\right)&space;-&space;2\left(\dot{y}^2&plus;\dot{q}^2\right)&space;\end{bmatrix}" title="\begin{bmatrix} M_{11}& 0 & M_{13} & 2x & 0 \\ 0 & M_{22} & 0 & 2y & 2y \\ M_{13}& 0 & M_{33} & 0 & 2q \\ 2x & 2y & 0 & 0 & 0 \\ 0 & 2y & 2q & 0 & 0 \end{bmatrix} \cdot \begin{bmatrix} \ddot{x} \\ \ddot{y} \\ \ddot{q} \\ \lambda_{1} \\ \lambda_{2} \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \\ 0 \\ -\alpha^2 \left(x^2+y^2-a^2\right) - 4\alpha \left(x\dot{x}+y\dot{y}\right) - 2\left(\dot{x}^2+\dot{y}^2\right) \\ -\alpha^2 \left(y^2+q^2-b^2\right) - 4\alpha \left(y\dot{y}+q\dot{q}\right) - 2\left(\dot{y}^2+\dot{q}^2\right) \end{bmatrix}" /></a>
</p>

## Solving numerically

We could use this matrix, with the initial conditions.
But we are going to inverse the matrix ```Mexp``` to show that we can make the solution faster.

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\left[&space;M&space;\right]^{-1}&space;=&space;\dfrac{1}{M_{11}M_{33}-M_{13}^2}&space;\begin{bmatrix}&space;M_{33}&space;&&space;0&space;&&space;-M_{13}&space;\\&space;0&space;&&space;\dfrac{M_{11}M_{33}-M_{13}^2}{M_{22}}&space;&&space;0&space;\\&space;-M_{13}&space;&&space;0&space;&&space;M_{11}&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\left[&space;M&space;\right]^{-1}&space;=&space;\dfrac{1}{M_{11}M_{33}-M_{13}^2}&space;\begin{bmatrix}&space;M_{33}&space;&&space;0&space;&&space;-M_{13}&space;\\&space;0&space;&&space;\dfrac{M_{11}M_{33}-M_{13}^2}{M_{22}}&space;&&space;0&space;\\&space;-M_{13}&space;&&space;0&space;&&space;M_{11}&space;\end{bmatrix}" title="\left[ M \right]^{-1} = \dfrac{1}{M_{11}M_{33}-M_{13}^2} \begin{bmatrix} M_{33} & 0 & -M_{13} \\ 0 & \dfrac{M_{11}M_{33}-M_{13}^2}{M_{22}} & 0 \\ -M_{13} & 0 & M_{11} \end{bmatrix}" /></a>
</p>

So, as show in [this link][inverseblockmatrixlink], we can find the inverse of ```Mexp``` using the inverse of ```M``` and the gradient of ```g```.

## TODO 

* Finish and show inverse of ```Mexp```

[inverseblockmatrixlink]: https://mathoverflow.net/questions/365524/solve-linear-system-with-bordered-positive-definite-matrix