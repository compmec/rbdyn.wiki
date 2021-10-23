Let's suppose that we have a pendulum of mass ```m```, which describes a circular route of radius ```L``` that starts at an angle ```theta0``` with speed ```0```.

## Initial conditions

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\theta&space;(t&space;=&space;0)&space;=&space;\theta_{0}&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\dot{\theta}(t=0)&space;=&space;0" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\theta&space;(t&space;=&space;0)&space;=&space;\theta_{0}&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\dot{\theta}(t=0)&space;=&space;0" title="\theta (t = 0) = \theta_{0} \ \ \ \ \ \ \ \ \dot{\theta}(t=0) = 0" /></a>
</p>

## System's energy

We have that the kinetic energy is given by

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;E_{c}&space;=&space;\dfrac{1}{2}mL^2&space;\cdot&space;\dot{\theta}^2" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;E_{c}&space;=&space;\dfrac{1}{2}mL^2&space;\cdot&space;\dot{\theta}^2" title="E_{c} = \dfrac{1}{2}mL^2 \cdot \dot{\theta}^2" /></a></p>

The potential energy is given by

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;E_{p}&space;=&space;mg(1-\cos&space;\theta)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;E_{p}&space;=&space;mg(1-\cos&space;\theta)" title="E_{p} = mg(1-\cos \theta)" /></a></p>

So, the total energy is

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;E&space;=&space;\dfrac{1}{2}mL^2&space;\cdot&space;\dot{\theta}^2&space;&plus;&space;mg(1-\cos&space;\theta)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;E&space;=&space;\dfrac{1}{2}mL^2&space;\cdot&space;\dot{\theta}^2&space;&plus;&space;mg(1-\cos&space;\theta)" title="E = \dfrac{1}{2}mL^2 \cdot \dot{\theta}^2 + mg(1-\cos \theta)" /></a></p>

## The Lagrangian

Now we compute the lagrangian

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\begin{align*}&space;L_{x}(E)&space;&&space;=&space;\dfrac{d}{dt}\left(\dfrac{\partial&space;E}{\partial&space;\dot{\theta}}\right)&space;-&space;\dfrac{\partial&space;E}{\partial&space;\theta}&space;\\&space;&&space;=&space;\dfrac{d}{dt}\left(mL^2&space;\cdot&space;\dot{\theta}\right)&space;-&space;\dfrac{\partial}{\partial&space;\theta}\left(mL&space;\cdot&space;(1-\cos&space;\theta)\right)&space;\\&space;&&space;=&space;mL^2&space;\cdot&space;\ddot{\theta}&space;-&space;mL&space;\cdot&space;\sin&space;\theta&space;\end{align*}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\begin{align*}&space;L_{x}(E)&space;&&space;=&space;\dfrac{d}{dt}\left(\dfrac{\partial&space;E}{\partial&space;\dot{\theta}}\right)&space;-&space;\dfrac{\partial&space;E}{\partial&space;\theta}&space;\\&space;&&space;=&space;\dfrac{d}{dt}\left(mL^2&space;\cdot&space;\dot{\theta}\right)&space;-&space;\dfrac{\partial}{\partial&space;\theta}\left(mL&space;\cdot&space;(1-\cos&space;\theta)\right)&space;\\&space;&&space;=&space;mL^2&space;\cdot&space;\ddot{\theta}&space;-&space;mL&space;\cdot&space;\sin&space;\theta&space;\end{align*}" title="\begin{align*} L_{x}(E) & = \dfrac{d}{dt}\left(\dfrac{\partial E}{\partial \dot{\theta}}\right) - \dfrac{\partial E}{\partial \theta} \\ & = \dfrac{d}{dt}\left(mL^2 \cdot \dot{\theta}\right) - \dfrac{\partial}{\partial \theta}\left(mL \cdot (1-\cos \theta)\right) \\ & = mL^2 \cdot \ddot{\theta} - mL \cdot \sin \theta \end{align*}" /></a>
</p>

As we don't have external force, our equation is only ```L_x = 0```:

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;mL^2&space;\cdot&space;\ddot{\theta}&space;-&space;mL&space;\cdot&space;\sin&space;\theta&space;=&space;0" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;mL^2&space;\cdot&space;\ddot{\theta}&space;-&space;mL&space;\cdot&space;\sin&space;\theta&space;=&space;0" title="mL^2 \cdot \ddot{\theta} - mL \cdot \sin \theta = 0" /></a></p>

## Solving the problem

This is a non-linear equation


# Changing parameterization

Using a different parameterization, using the variables ```x``` and ```y``` which describes the position of the mass.

So, we have the following conversion between ```x``` and ```y```

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\begin{cases}&space;x&space;=&space;L&space;\cdot&space;\sin&space;\theta&space;\\&space;y&space;=&space;-L&space;&plus;&space;L&space;\cdot&space;\cos&space;\theta&space;\end{cases}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\begin{cases}&space;x&space;=&space;L&space;\cdot&space;\sin&space;\theta&space;\\&space;y&space;=&space;-L&space;&plus;&space;L&space;\cdot&space;\cos&space;\theta&space;\end{cases}" title="\begin{cases} x = L \cdot \sin \theta \\ y = -L + L \cdot \cos \theta \end{cases}" /></a></p>

## Initial conditions

As we start at an angle ```theta0``` and speed ```0```, we have that convert that information into the initial conditions for ```x``` and ```y```.

The position:

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\begin{cases}&space;x_{0}&space;=&space;L&space;\cdot&space;\sin&space;\theta_{0}&space;\\&space;y_{0}&space;=&space;-L&space;&plus;&space;L&space;\cdot&space;\cos&space;\theta_{0}&space;\end{cases}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\begin{cases}&space;x_{0}&space;=&space;L&space;\cdot&space;\sin&space;\theta_{0}&space;\\&space;y_{0}&space;=&space;-L&space;&plus;&space;L&space;\cdot&space;\cos&space;\theta_{0}&space;\end{cases}" title="\begin{cases} x_{0} = L \cdot \sin \theta_{0} \\ y_{0} = -L + L \cdot \cos \theta_{0} \end{cases}" /></a></p>

And the speed:

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\begin{cases}&space;\dot{x}&space;=&space;\dot{\theta}&space;\cdot&space;L&space;\cdot&space;\cos&space;\theta&space;\\&space;\dot{y}&space;=&space;-&space;\dot{\theta}&space;\cdot&space;L&space;\cdot&space;\sin&space;\theta_{0}&space;\end{cases}&space;\Rightarrow&space;\begin{cases}&space;\dot{x}_0&space;=&space;\cancel{\dot{\theta}}_{0}&space;\cdot&space;L&space;\cdot&space;\cos&space;\theta_0&space;\\&space;\dot{y}_0&space;=&space;-\cancel{\dot{\theta}}_{0}&space;\cdot&space;L&space;\cdot&space;\sin&space;\theta_0&space;\end{cases}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\begin{cases}&space;\dot{x}&space;=&space;\dot{\theta}&space;\cdot&space;L&space;\cdot&space;\cos&space;\theta&space;\\&space;\dot{y}&space;=&space;-&space;\dot{\theta}&space;\cdot&space;L&space;\cdot&space;\sin&space;\theta_{0}&space;\end{cases}&space;\Rightarrow&space;\begin{cases}&space;\dot{x}_0&space;=&space;\cancel{\dot{\theta}}_{0}&space;\cdot&space;L&space;\cdot&space;\cos&space;\theta_0&space;\\&space;\dot{y}_0&space;=&space;-\cancel{\dot{\theta}}_{0}&space;\cdot&space;L&space;\cdot&space;\sin&space;\theta_0&space;\end{cases}" title="\begin{cases} \dot{x} = \dot{\theta} \cdot L \cdot \cos \theta \\ \dot{y} = - \dot{\theta} \cdot L \cdot \sin \theta_{0} \end{cases} \Rightarrow \begin{cases} \dot{x}_0 = \cancel{\dot{\theta}}_{0} \cdot L \cdot \cos \theta_0 \\ \dot{y}_0 = -\cancel{\dot{\theta}}_{0} \cdot L \cdot \sin \theta_0 \end{cases}" /></a></p>


## System's energy

The kinetic energy is given by the speed how the mass is moving in space. So it's only:

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;E_{c}&space;=&space;\dfrac{1}{2}m\left(\dot{x}^2&space;&plus;&space;\dot{y}^2\right)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;E_{c}&space;=&space;\dfrac{1}{2}m\left(\dot{x}^2&space;&plus;&space;\dot{y}^2\right)" title="E_{c} = \dfrac{1}{2}m\left(\dot{x}^2 + \dot{y}^2\right)" /></a></p>

The potential energy

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;E_{p}&space;=&space;mg(L-y)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;E_{p}&space;=&space;mg(L-y)" title="E_{p} = mg(L-y)" /></a></p>

So, the total energy is

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;E&space;=&space;m\left(\dot{x}^2&space;&plus;&space;\dot{y}^2&space;\right&space;)&space;&plus;&space;mg(L-y)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;E&space;=&space;m\left(\dot{x}^2&space;&plus;&space;\dot{y}^2&space;\right&space;)&space;&plus;&space;mg(L-y)" title="E = m\left(\dot{x}^2 + \dot{y}^2 \right ) + mg(L-y)" /></a>
</p>

## The lagrangian

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\begin{align*}&space;L_{x}(E)&space;&&space;=&space;\dfrac{d}{dt}\left(\dfrac{\partial&space;E}{\partial&space;\dot{x}}\right)&space;-&space;\dfrac{\partial&space;E}{\partial&space;x}&space;\\&space;&&space;=&space;2m\ddot{x}&space;\end{align*}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\begin{align*}&space;L_{x}(E)&space;&&space;=&space;\dfrac{d}{dt}\left(\dfrac{\partial&space;E}{\partial&space;\dot{x}}\right)&space;-&space;\dfrac{\partial&space;E}{\partial&space;x}&space;\\&space;&&space;=&space;2m\ddot{x}&space;\end{align*}" title="\begin{align*} L_{x}(E) & = \dfrac{d}{dt}\left(\dfrac{\partial E}{\partial \dot{x}}\right) - \dfrac{\partial E}{\partial x} \\ & = 2m\ddot{x} \end{align*}" /></a>
</p>
<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\begin{align*}&space;L_{y}(E)&space;&&space;=&space;\dfrac{d}{dt}\left(\dfrac{\partial&space;E}{\partial&space;\dot{y}}\right)&space;-&space;\dfrac{\partial&space;E}{\partial&space;y}&space;\\&space;&&space;=&space;2m\ddot{y}&space;&plus;&space;mg&space;\end{align*}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\begin{align*}&space;L_{y}(E)&space;&&space;=&space;\dfrac{d}{dt}\left(\dfrac{\partial&space;E}{\partial&space;\dot{y}}\right)&space;-&space;\dfrac{\partial&space;E}{\partial&space;y}&space;\\&space;&&space;=&space;2m\ddot{y}&space;&plus;&space;mg&space;\end{align*}" title="\begin{align*} L_{y}(E) & = \dfrac{d}{dt}\left(\dfrac{\partial E}{\partial \dot{y}}\right) - \dfrac{\partial E}{\partial y} \\ & = 2m\ddot{y} + mg \end{align*}" /></a>
</p>

So, the equations we have are:

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;L&space;=&space;\begin{bmatrix}&space;L_{x}&space;\\&space;L_{y}&space;\end{bmatrix}&space;=&space;\begin{bmatrix}&space;2m\ddot{x}&space;\\&space;2m\ddot{y}&space;&plus;&space;mg&space;\end{bmatrix}&space;=&space;\begin{bmatrix}&space;0&space;\\&space;0&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;L&space;=&space;\begin{bmatrix}&space;L_{x}&space;\\&space;L_{y}&space;\end{bmatrix}&space;=&space;\begin{bmatrix}&space;2m\ddot{x}&space;\\&space;2m\ddot{y}&space;&plus;&space;mg&space;\end{bmatrix}&space;=&space;\begin{bmatrix}&space;0&space;\\&space;0&space;\end{bmatrix}" title="L = \begin{bmatrix} L_{x} \\ L_{y} \end{bmatrix} = \begin{bmatrix} 2m\ddot{x} \\ 2m\ddot{y} + mg \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \end{bmatrix}" /></a></p>

As before we had only one degree of freedom.
We add the constraint function that keeps the point in the circle:

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;g(x,&space;y)&space;=&space;x^2&space;&plus;&space;y^2&space;-&space;L^2" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;g(x,&space;y)&space;=&space;x^2&space;&plus;&space;y^2&space;-&space;L^2" title="g(x, y) = x^2 + y^2 - L^2" /></a>
</p>
