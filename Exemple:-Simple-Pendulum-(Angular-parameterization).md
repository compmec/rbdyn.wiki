Let's suppose that we have a pendulum of mass ```m```, which describes a circular route of radius ```a``` that starts at an angle ```theta0``` with speed ```0```.

## Initial conditions

As we start with an angle ```theta0``` and ```0``` as speed, we have

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\theta&space;(t&space;=&space;0)&space;=&space;\theta_{0}&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\dot{\theta}(t=0)&space;=&space;0" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\theta&space;(t&space;=&space;0)&space;=&space;\theta_{0}&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\dot{\theta}(t=0)&space;=&space;0" title="\theta (t = 0) = \theta_{0} \ \ \ \ \ \ \ \ \dot{\theta}(t=0) = 0" /></a>
</p>

## System's energy

We have that the kinetic energy is given by

<p align="center">
<img src="https://latex.codecogs.com/gif.image?\dpi{120}&space;\bg_white&space;E_{k}&space;=&space;\dfrac{1}{2}mL^2&space;\cdot&space;\dot{\theta}^2" title="\bg_white E_{k} = \dfrac{1}{2}mL^2 \cdot \dot{\theta}^2" />
</p>

The potential energy is given by

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;E_{p}&space;=&space;-mgL(1-\cos&space;\theta)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;E_{p}&space;=&space;-mgL(1-\cos&space;\theta)" title="E_{p} = -mgL(1-\cos \theta)" /></a>
</p>

So, the total energy is

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;E&space;=&space;\dfrac{1}{2}mL^2&space;\cdot&space;\dot{\theta}^2&space;-&space;mgL(1-\cos&space;\theta)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;E&space;=&space;\dfrac{1}{2}mL^2&space;\cdot&space;\dot{\theta}^2&space;-&space;mgL(1-\cos&space;\theta)" title="E = \dfrac{1}{2}mL^2 \cdot \dot{\theta}^2 - mgL(1-\cos \theta)" /></a>
</p>

In a matricial form we get the total energy just like

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;E&space;=&space;\dfrac{1}{2}&space;\cdot&space;\left[\dot{\theta}\right]^T&space;\cdot&space;\underbrace{&space;\left[mL^2\right]}_{\left[M\right]}\cdot&space;\left[\dot{\theta}\right]&space;&plus;&space;\underbrace{\left[mgL(-1&plus;\cos&space;\theta)\right]}_{\left[C&space;\right&space;]}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;E&space;=&space;\dfrac{1}{2}&space;\cdot&space;\left[\dot{\theta}\right]^T&space;\cdot&space;\underbrace{&space;\left[mL^2\right]}_{\left[M\right]}\cdot&space;\left[\dot{\theta}\right]&space;&plus;&space;\underbrace{\left[mgL(-1&plus;\cos&space;\theta)\right]}_{\left[C&space;\right&space;]}" title="E = \dfrac{1}{2} \cdot \left[\dot{\theta}\right]^T \cdot \underbrace{ \left[mL^2\right]}_{\left[M\right]}\cdot \left[\dot{\theta}\right] + \underbrace{\left[mgL(-1+\cos \theta)\right]}_{\left[C \right ]}" /></a>
</p>

## The Lagrangian

Now we compute the lagrangian

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\begin{align*}&space;L_{\theta}&space;&&space;=&space;\dfrac{d}{dt}\left(\dfrac{\partial&space;E}{\partial&space;\dot{\theta}}\right)&space;-&space;\dfrac{\partial&space;E}{\partial&space;\theta}&space;\\&space;&&space;=&space;\dfrac{d}{dt}\left(mL^2&space;\cdot&space;\dot{\theta}\right)&space;-&space;\dfrac{\partial}{\partial&space;\theta}\left(-mgL&space;\cdot&space;(1-\cos&space;\theta)\right)&space;\\&space;&&space;=&space;mL^2&space;\cdot&space;\ddot{\theta}&space;&plus;&space;mgL&space;\cdot&space;\sin&space;\theta&space;\end{align*}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\begin{align*}&space;L_{\theta}&space;&&space;=&space;\dfrac{d}{dt}\left(\dfrac{\partial&space;E}{\partial&space;\dot{\theta}}\right)&space;-&space;\dfrac{\partial&space;E}{\partial&space;\theta}&space;\\&space;&&space;=&space;\dfrac{d}{dt}\left(mL^2&space;\cdot&space;\dot{\theta}\right)&space;-&space;\dfrac{\partial}{\partial&space;\theta}\left(-mgL&space;\cdot&space;(1-\cos&space;\theta)\right)&space;\\&space;&&space;=&space;mL^2&space;\cdot&space;\ddot{\theta}&space;&plus;&space;mgL&space;\cdot&space;\sin&space;\theta&space;\end{align*}" title="\begin{align*} L_{\theta} & = \dfrac{d}{dt}\left(\dfrac{\partial E}{\partial \dot{\theta}}\right) - \dfrac{\partial E}{\partial \theta} \\ & = \dfrac{d}{dt}\left(mL^2 \cdot \dot{\theta}\right) - \dfrac{\partial}{\partial \theta}\left(-mgL \cdot (1-\cos \theta)\right) \\ & = mL^2 \cdot \ddot{\theta} + mgL \cdot \sin \theta \end{align*}" /></a>
</p>

As we don't have external force, our equation is only ```L_theta = 0```:

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;mL^2&space;\cdot&space;\ddot{\theta}&space;&plus;&space;mgL&space;\cdot&space;\sin&space;\theta&space;=&space;0" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;mL^2&space;\cdot&space;\ddot{\theta}&space;&plus;&space;mgL&space;\cdot&space;\sin&space;\theta&space;=&space;0" title="mL^2 \cdot \ddot{\theta} + mgL \cdot \sin \theta = 0" /></a>
</p>

In a matricial form we get:

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\left[mL^2&space;\right]&space;\cdot&space;\left[\ddot{\theta}\right]&space;&plus;&space;\left[&space;mgL&space;\cdot&space;\sin&space;\theta\right]&space;=&space;0" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\left[mL^2&space;\right]&space;\cdot&space;\left[\ddot{\theta}\right]&space;&plus;&space;\left[&space;mgL&space;\cdot&space;\sin&space;\theta\right]&space;=&space;0" title="\left[mL^2 \right] \cdot \left[\ddot{\theta}\right] + \left[ mgL \cdot \sin \theta\right] = 0" /></a>
</p>
