Let's suppose that we have a pendulum of mass ```m```, which describes a circular route of radius ```a``` that starts at an angle ```theta0``` with speed ```0```.

This same problem is already described in the link [Exemple: Simple Pendulum (Angular parameterization)][exemplesimplependulumangularlink]. But instead of using the angle ```theta``` as parameter, we are going to use the variables ```x``` and ```y``` which describes the cartesian position of the mass.

## Initial conditions

We start at the position ```(x0, y0)``` and without any velocity, so, we have that

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\begin{matrix}&space;x(t=0)&space;=&space;x_0&space;\\&space;y(t=0)&space;=&space;y_0&space;\end{matrix}&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\begin{matrix}&space;\dot{x}(t=0)&space;=&space;0&space;\\&space;\dot{y}(t=0)&space;=&space;0&space;\end{matrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\begin{matrix}&space;x(t=0)&space;=&space;x_0&space;\\&space;y(t=0)&space;=&space;y_0&space;\end{matrix}&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\begin{matrix}&space;\dot{x}(t=0)&space;=&space;0&space;\\&space;\dot{y}(t=0)&space;=&space;0&space;\end{matrix}" title="\begin{matrix} x(t=0) = x_0 \\ y(t=0) = y_0 \end{matrix} \ \ \ \ \ \ \ \ \begin{matrix} \dot{x}(t=0) = 0 \\ \dot{y}(t=0) = 0 \end{matrix}" /></a>
</p>

## System's energy

The kinetic energy is given by the speed how the mass is moving in space. So it's only:

<p align="center">
<img src="https://latex.codecogs.com/gif.image?\dpi{120}&space;\bg_white&space;E_{k}&space;=&space;\dfrac{1}{2}mv^2&space;=&space;\dfrac{1}{2}m\left(\dot{x}^2&space;&plus;&space;\dot{y}^2\right)" title="\bg_white E_{k} = \dfrac{1}{2}mv^2 = \dfrac{1}{2}m\left(\dot{x}^2 + \dot{y}^2\right)" />
</p>

The potential energy is given only by the position of ```y``` and so we have

<p align="center">
<img src="https://latex.codecogs.com/gif.image?\dpi{120}&space;\bg_white&space;E_{p}&space;=&space;mgy" title="\bg_white E_{p} = mgy" />
</p>

So, the total energy is

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;E&space;=&space;\dfrac{1}{2}m\left(\dot{x}^2&space;&plus;&space;\dot{y}^2&space;\right&space;)&space;&plus;&space;mgy" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;E&space;=&space;\dfrac{1}{2}m\left(\dot{x}^2&space;&plus;&space;\dot{y}^2&space;\right&space;)&space;&plus;&space;mgy" title="E = \dfrac{1}{2}m\left(\dot{x}^2 + \dot{y}^2 \right ) + mgy" /></a>
</p>

In a matricial form we have that

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;E&space;=&space;\dfrac{1}{2}&space;\begin{bmatrix}&space;\dot{x}&space;&&space;\dot{y}&space;\end{bmatrix}&space;\begin{bmatrix}&space;m&space;&&space;0&space;\\&space;0&space;&&space;m&space;\end{bmatrix}&space;\begin{bmatrix}&space;\dot{x}&space;\\&space;\dot{y}&space;\end{bmatrix}&space;&plus;&space;\begin{bmatrix}&space;0&space;&&space;mg&space;\end{bmatrix}&space;\begin{bmatrix}x&space;\\&space;y\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;E&space;=&space;\dfrac{1}{2}&space;\begin{bmatrix}&space;\dot{x}&space;&&space;\dot{y}&space;\end{bmatrix}&space;\begin{bmatrix}&space;m&space;&&space;0&space;\\&space;0&space;&&space;m&space;\end{bmatrix}&space;\begin{bmatrix}&space;\dot{x}&space;\\&space;\dot{y}&space;\end{bmatrix}&space;&plus;&space;\begin{bmatrix}&space;0&space;&&space;mg&space;\end{bmatrix}&space;\begin{bmatrix}x&space;\\&space;y\end{bmatrix}" title="E = \dfrac{1}{2} \begin{bmatrix} \dot{x} & \dot{y} \end{bmatrix} \begin{bmatrix} m & 0 \\ 0 & m \end{bmatrix} \begin{bmatrix} \dot{x} \\ \dot{y} \end{bmatrix} + \begin{bmatrix} 0 & mg \end{bmatrix} \begin{bmatrix}x \\ y\end{bmatrix}" /></a></p>


## The lagrangian

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\begin{align*}&space;L_{x}(E)&space;&&space;=&space;\dfrac{d}{dt}\left(\dfrac{\partial&space;E}{\partial&space;\dot{x}}\right)&space;-&space;\dfrac{\partial&space;E}{\partial&space;x}&space;\\&space;&&space;=&space;2m\ddot{x}&space;\end{align*}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\begin{align*}&space;L_{x}(E)&space;&&space;=&space;\dfrac{d}{dt}\left(\dfrac{\partial&space;E}{\partial&space;\dot{x}}\right)&space;-&space;\dfrac{\partial&space;E}{\partial&space;x}&space;\\&space;&&space;=&space;2m\ddot{x}&space;\end{align*}" title="\begin{align*} L_{x}(E) & = \dfrac{d}{dt}\left(\dfrac{\partial E}{\partial \dot{x}}\right) - \dfrac{\partial E}{\partial x} \\ & = 2m\ddot{x} \end{align*}" /></a>
</p>
<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\begin{align*}&space;L_{y}(E)&space;&&space;=&space;\dfrac{d}{dt}\left(\dfrac{\partial&space;E}{\partial&space;\dot{y}}\right)&space;-&space;\dfrac{\partial&space;E}{\partial&space;y}&space;\\&space;&&space;=&space;2m\ddot{y}&space;-&space;mg&space;\end{align*}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\begin{align*}&space;L_{y}(E)&space;&&space;=&space;\dfrac{d}{dt}\left(\dfrac{\partial&space;E}{\partial&space;\dot{y}}\right)&space;-&space;\dfrac{\partial&space;E}{\partial&space;y}&space;\\&space;&&space;=&space;2m\ddot{y}&space;-&space;mg&space;\end{align*}" title="\begin{align*} L_{y}(E) & = \dfrac{d}{dt}\left(\dfrac{\partial E}{\partial \dot{y}}\right) - \dfrac{\partial E}{\partial y} \\ & = 2m\ddot{y} - mg \end{align*}" /></a>
</p>

As we don't have external force:

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\begin{cases}&space;L_{x}&space;=&space;0&space;\\&space;L_{y}&space;=&space;0&space;\end{cases}&space;\Rightarrow&space;\begin{cases}&space;m\ddot{x}&space;=&space;0&space;\\&space;m\ddot{y}&space;-&space;mg&space;=&space;0&space;\end{cases}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\begin{cases}&space;L_{x}&space;=&space;0&space;\\&space;L_{y}&space;=&space;0&space;\end{cases}&space;\Rightarrow&space;\begin{cases}&space;m\ddot{x}&space;=&space;0&space;\\&space;m\ddot{y}&space;-&space;mg&space;=&space;0&space;\end{cases}" title="\begin{cases} L_{x} = 0 \\ L_{y} = 0 \end{cases} \Rightarrow \begin{cases} m\ddot{x} = 0 \\ m\ddot{y} - mg = 0 \end{cases}" /></a>
</p>

In a matrix notation, we have

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;L&space;=&space;\begin{bmatrix}&space;L_{x}&space;\\&space;L_{y}&space;\end{bmatrix}&space;=&space;\begin{bmatrix}&space;m&space;&&space;0&space;\\&space;0&space;&&space;m&space;\end{bmatrix}&space;\begin{bmatrix}&space;\ddot{x}&space;\\&space;\ddot{y}&space;\end{bmatrix}&space;-&space;\begin{bmatrix}&space;0&space;\\&space;mg&space;\end{bmatrix}&space;=&space;\begin{bmatrix}&space;0&space;\\&space;0&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;L&space;=&space;\begin{bmatrix}&space;L_{x}&space;\\&space;L_{y}&space;\end{bmatrix}&space;=&space;\begin{bmatrix}&space;m&space;&&space;0&space;\\&space;0&space;&&space;m&space;\end{bmatrix}&space;\begin{bmatrix}&space;\ddot{x}&space;\\&space;\ddot{y}&space;\end{bmatrix}&space;-&space;\begin{bmatrix}&space;0&space;\\&space;mg&space;\end{bmatrix}&space;=&space;\begin{bmatrix}&space;0&space;\\&space;0&space;\end{bmatrix}" title="L = \begin{bmatrix} L_{x} \\ L_{y} \end{bmatrix} = \begin{bmatrix} m & 0 \\ 0 & m \end{bmatrix} \begin{bmatrix} \ddot{x} \\ \ddot{y} \end{bmatrix} - \begin{bmatrix} 0 \\ mg \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \end{bmatrix}" /></a>
</p>

## Constraint function

As before we had only one degree of freedom for ```theta```, the real problem has only one degree of freedom.
Once we have two variables, and one degree of freedom, we need one contraint function ```g```.

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\text{Degrees&space;Of&space;Freedom}\&space;&plus;&space;\&space;\text{Constraint&space;Function}&space;=&space;\text{Number&space;Variables}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\text{Degrees&space;Of&space;Freedom}\&space;&plus;&space;\&space;\text{Constraint&space;Function}&space;=&space;\text{Number&space;Variables}" title="\text{Degrees Of Freedom}\ + \ \text{Constraint Function} = \text{Number Variables}" /></a>
</p>

So, as the point ```(x, y)``` is in a circle, we add the constraint function ```g``` that keeps the point in the circle:

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;g(x,&space;y)&space;=&space;x^2&space;&plus;&space;y^2&space;-&space;L^2" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;g(x,&space;y)&space;=&space;x^2&space;&plus;&space;y^2&space;-&space;L^2" title="g(x, y) = x^2 + y^2 - L^2" /></a>
</p>

But instead of having ```g=0``` we will use the equation

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\alpha^2&space;g&space;&plus;&space;2\alpha&space;\dot{g}&space;&plus;&space;\ddot{g}&space;=&space;0" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\alpha^2&space;g&space;&plus;&space;2\alpha&space;\dot{g}&space;&plus;&space;\ddot{g}&space;=&space;0" title="\alpha^2 g + 2\alpha \dot{g} + \ddot{g} = 0" /></a>
</p>

Which means

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\alpha^2(x^2&plus;y^2-L^2)&space;&plus;&space;4\alpha&space;(x\dot{x}&space;&plus;&space;y\dot{y})&space;&plus;&space;2(x\ddot{x}&space;&plus;&space;y\ddot{y}&space;&plus;&space;\dot{x}^2&space;&plus;&space;\dot{y}^2)&space;=&space;0" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\alpha^2(x^2&plus;y^2-L^2)&space;&plus;&space;4\alpha&space;(x\dot{x}&space;&plus;&space;y\dot{y})&space;&plus;&space;2(x\ddot{x}&space;&plus;&space;y\ddot{y}&space;&plus;&space;\dot{x}^2&space;&plus;&space;\dot{y}^2)&space;=&space;0" title="\alpha^2(x^2+y^2-L^2) + 4\alpha (x\dot{x} + y\dot{y}) + 2(x\ddot{x} + y\ddot{y} + \dot{x}^2 + \dot{y}^2) = 0" /></a>
</p>

We write it in a matrix notation to get

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\begin{bmatrix}&space;2x&space;&&space;2y&space;\end{bmatrix}&space;\begin{bmatrix}&space;\ddot{x}&space;\\&space;\ddot{y}&space;\end{bmatrix}&space;=&space;-&space;\alpha^2&space;\cdot&space;g&space;-&space;2\alpha&space;\dot{g}&space;-&space;2(\dot{x}^2&space;&plus;&space;\dot{y}^2)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\begin{bmatrix}&space;2x&space;&&space;2y&space;\end{bmatrix}&space;\begin{bmatrix}&space;\ddot{x}&space;\\&space;\ddot{y}&space;\end{bmatrix}&space;=&space;-&space;\alpha^2&space;\cdot&space;g&space;-&space;2\alpha&space;\dot{g}&space;-&space;2(\dot{x}^2&space;&plus;&space;\dot{y}^2)" title="\begin{bmatrix} 2x & 2y \end{bmatrix} \begin{bmatrix} \ddot{x} \\ \ddot{y} \end{bmatrix} = - \alpha^2 \cdot g - 2\alpha \dot{g} - 2(\dot{x}^2 + \dot{y}^2)" /></a></p>

So, our real system equation is

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\begin{bmatrix}&space;m&space;&&space;0&space;&&space;2x&space;\\&space;0&space;&&space;m&space;&&space;2y&space;\\&space;2x&space;&&space;2y&space;&&space;0&space;\end{bmatrix}&space;\begin{bmatrix}&space;\ddot{x}&space;\\&space;\ddot{y}&space;\\&space;\lambda&space;\end{bmatrix}&space;=&space;\begin{bmatrix}&space;0&space;\\&space;0&space;\\&space;-\alpha^2&space;\cdot&space;g&space;-&space;2\alpha&space;\cdot&space;\dot{g}&space;-&space;2(\dot{x}^2&space;&plus;&space;\dot{y}^2)&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\begin{bmatrix}&space;m&space;&&space;0&space;&&space;2x&space;\\&space;0&space;&&space;m&space;&&space;2y&space;\\&space;2x&space;&&space;2y&space;&&space;0&space;\end{bmatrix}&space;\begin{bmatrix}&space;\ddot{x}&space;\\&space;\ddot{y}&space;\\&space;\lambda&space;\end{bmatrix}&space;=&space;\begin{bmatrix}&space;0&space;\\&space;0&space;\\&space;-\alpha^2&space;\cdot&space;g&space;-&space;2\alpha&space;\cdot&space;\dot{g}&space;-&space;2(\dot{x}^2&space;&plus;&space;\dot{y}^2)&space;\end{bmatrix}" title="\begin{bmatrix} m & 0 & 2x \\ 0 & m & 2y \\ 2x & 2y & 0 \end{bmatrix} \begin{bmatrix} \ddot{x} \\ \ddot{y} \\ \lambda \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \\ -\alpha^2 \cdot g - 2\alpha \cdot \dot{g} - 2(\dot{x}^2 + \dot{y}^2) \end{bmatrix}" /></a>
</p>


[exemplesimplependulumangularlink]: https://github.com/compmec/RigidBodyDynamics/wiki/Exemple:-Simple-Pendulum-(Angular-parameterization)