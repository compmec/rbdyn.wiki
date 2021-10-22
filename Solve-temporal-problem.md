## Introduction

Let's suppose that we have a scalar function ```x(t)``` where ```t``` is the time.
We have for exemple the [Newton's Second Law][newtonlawlink] or called **Fundamental principle of the dynamic**

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;m&space;\cdot&space;\ddot{x}(t)&space;=&space;F(t,&space;\&space;x(t),&space;\&space;\dot{x}(t))" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;m&space;\cdot&space;\ddot{x}(t)&space;=&space;F(t,&space;\&space;x(t),&space;\&space;\dot{x}(t))" title="m \cdot \ddot{x}(t) = F(t, \ x(t), \ \dot{x}(t))" /></a>
</p>

Once the mass is not zero, we rewrite this equation like

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\ddot{x}(t)&space;=&space;f(t,&space;\&space;x(t),&space;\&space;\dot{x}(t))" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\ddot{x}(t)&space;=&space;f(t,&space;\&space;x(t),&space;\&space;\dot{x}(t))" title="\ddot{x}(t) = f(t, \ x(t), \ \dot{x}(t))" /></a>
</p>

Where ```f``` is the force function and it depends only on the time ```t```, the position ```x(t)``` and the speed ```v(t)```.
There are many ways to solve this diferential equation and usually they involve the time-discretisation, like we are going to use here.

In any case, to solve this equation knowing the function ```f```, we need two more informations:

* **Initial Value Problem**: When we know the values ```x(t0)``` and ```v(t0)```
* **Bounded Problem**: When we know the values ```x(t0)``` and ```x(tn)```

For our application, we are using only the ```IVP``` (Initial Value Problem).

## Temporal Discretisation

We start our problem knowing the values of ```x(t0) = x0``` and ```v(t0) = v0```, and so we can calculate the acceleration ```a0 = a(t0) = f(t0, x0, v0)```

What we do now is compute the values of ```x```, ```v``` and ```a``` for many subsequent steps.
For exemple, we compute the values of ```x(t1)``` and ```v(t1)``` using the values of ```x0```, ```v0``` and ```a0```, where ```t1 = t0 + Δt``` using a method. 

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\begin{bmatrix}&space;t_0&space;\\&space;x_0&space;\\&space;v_0&space;\\&space;a_0&space;\end{bmatrix}&space;\&space;\&space;\&space;\Rightarrow&space;\&space;\&space;\&space;\begin{bmatrix}&space;t_1&space;\\&space;x_1&space;\\&space;v_1&space;\\&space;a_1&space;\end{bmatrix}&space;\&space;\&space;\&space;\Rightarrow&space;\&space;\&space;\&space;\cdots&space;\&space;\&space;\&space;\Rightarrow&space;\&space;\&space;\&space;\begin{bmatrix}&space;t_{n-1}&space;\\&space;x_{n-1}&space;\\&space;v_{n-1}&space;\\&space;a_{n-1}&space;\end{bmatrix}&space;\&space;\&space;\&space;\Rightarrow&space;\&space;\&space;\&space;\begin{bmatrix}&space;t_n&space;\\&space;x_n&space;\\&space;v_n&space;\\&space;a_n&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\begin{bmatrix}&space;t_0&space;\\&space;x_0&space;\\&space;v_0&space;\\&space;a_0&space;\end{bmatrix}&space;\&space;\&space;\&space;\Rightarrow&space;\&space;\&space;\&space;\begin{bmatrix}&space;t_1&space;\\&space;x_1&space;\\&space;v_1&space;\\&space;a_1&space;\end{bmatrix}&space;\&space;\&space;\&space;\Rightarrow&space;\&space;\&space;\&space;\cdots&space;\&space;\&space;\&space;\Rightarrow&space;\&space;\&space;\&space;\begin{bmatrix}&space;t_{n-1}&space;\\&space;x_{n-1}&space;\\&space;v_{n-1}&space;\\&space;a_{n-1}&space;\end{bmatrix}&space;\&space;\&space;\&space;\Rightarrow&space;\&space;\&space;\&space;\begin{bmatrix}&space;t_n&space;\\&space;x_n&space;\\&space;v_n&space;\\&space;a_n&space;\end{bmatrix}" title="\begin{bmatrix} t_0 \\ x_0 \\ v_0 \\ a_0 \end{bmatrix} \ \ \ \Rightarrow \ \ \ \begin{bmatrix} t_1 \\ x_1 \\ v_1 \\ a_1 \end{bmatrix} \ \ \ \Rightarrow \ \ \ \cdots \ \ \ \Rightarrow \ \ \ \begin{bmatrix} t_{n-1} \\ x_{n-1} \\ v_{n-1} \\ a_{n-1} \end{bmatrix} \ \ \ \Rightarrow \ \ \ \begin{bmatrix} t_n \\ x_n \\ v_n \\ a_n \end{bmatrix}" /></a>
</p>

#### Euler description

We suppose that ```Δt``` is very small and so ```v(t) ≈ v0``` and ```a(t) ≈ a0``` in the interval ```[t_i, t_{i+1}]```. Therefore we have

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\begin{align*}&space;t_{i&plus;1}&space;&&space;=&space;t_i&space;&plus;&space;\Delta&space;t_{i}&space;\\&space;x_{i&plus;1}&space;&&space;=&space;x_{i}&space;&plus;&space;v_{i}&space;\cdot&space;\Delta&space;t_{i}&space;\\&space;v_{i&plus;1}&space;&&space;=&space;v_{i}&space;&plus;&space;a_{i}&space;\cdot&space;\Delta&space;t_i&space;\\&space;a_{i&plus;1}&space;&&space;=&space;f(t_{i&plus;1},&space;x_{i&plus;1},&space;v_{i&plus;1})&space;\end{align*}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\begin{align*}&space;t_{i&plus;1}&space;&&space;=&space;t_i&space;&plus;&space;\Delta&space;t_{i}&space;\\&space;x_{i&plus;1}&space;&&space;=&space;x_{i}&space;&plus;&space;v_{i}&space;\cdot&space;\Delta&space;t_{i}&space;\\&space;v_{i&plus;1}&space;&&space;=&space;v_{i}&space;&plus;&space;a_{i}&space;\cdot&space;\Delta&space;t_i&space;\\&space;a_{i&plus;1}&space;&&space;=&space;f(t_{i&plus;1},&space;x_{i&plus;1},&space;v_{i&plus;1})&space;\end{align*}" title="\begin{align*} t_{i+1} & = t_i + \Delta t_{i} \\ x_{i+1} & = x_{i} + v_{i} \cdot \Delta t_{i} \\ v_{i+1} & = v_{i} + a_{i} \cdot \Delta t_i \\ a_{i+1} & = f(t_{i+1}, x_{i+1}, v_{i+1}) \end{align*}" /></a>
</p>

#### Generalized divided difference

Now we use a new parameter called ```α``` and we define the average values on the interval like

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\begin{align*}&space;x_{i&plus;\alpha}&space;&&space;=&space;\alpha&space;\cdot&space;x_{i}&space;&plus;&space;(1-\alpha)&space;\cdot&space;x_{i&plus;1}&space;\\&space;v_{i&plus;\alpha}&space;&&space;=&space;\alpha&space;\cdot&space;v_{i}&space;&plus;&space;(1-\alpha)&space;\cdot&space;v_{i&plus;1}&space;\end{align*}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\begin{align*}&space;x_{i&plus;\alpha}&space;&&space;=&space;\alpha&space;\cdot&space;x_{i}&space;&plus;&space;(1-\alpha)&space;\cdot&space;x_{i&plus;1}&space;\\&space;v_{i&plus;\alpha}&space;&&space;=&space;\alpha&space;\cdot&space;v_{i}&space;&plus;&space;(1-\alpha)&space;\cdot&space;v_{i&plus;1}&space;\end{align*}" title="\begin{align*} x_{i+\alpha} & = \alpha \cdot x_{i} + (1-\alpha) \cdot x_{i+1} \\ v_{i+\alpha} & = \alpha \cdot v_{i} + (1-\alpha) \cdot v_{i+1} \end{align*}" /></a>
</p>

And therefore, we relate

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\begin{align*}&space;x_{i&plus;1}&space;&&space;=&space;x_{i}&space;&plus;&space;v_{i&plus;\alpha}&space;\cdot&space;\Delta&space;t&space;&plus;&space;\dfrac{1}{2}a_{i&plus;\alpha}&space;\Delta&space;t^2&space;\\&space;v_{i&plus;1}&space;&&space;=&space;v_{i}&space;&plus;&space;a_{i&plus;\alpha}&space;\cdot&space;\Delta&space;t&space;\\&space;f(t_{i&plus;\alpha})&space;&&space;=&space;a_{i&plus;\alpha}&space;&plus;&space;c&space;\cdot&space;v_{i&plus;\alpha}&space;&plus;&space;k&space;\cdot&space;x_{i&plus;\alpha}&space;\end{align*}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\begin{align*}&space;x_{i&plus;1}&space;&&space;=&space;x_{i}&space;&plus;&space;v_{i&plus;\alpha}&space;\cdot&space;\Delta&space;t&space;&plus;&space;\dfrac{1}{2}a_{i&plus;\alpha}&space;\Delta&space;t^2&space;\\&space;v_{i&plus;1}&space;&&space;=&space;v_{i}&space;&plus;&space;a_{i&plus;\alpha}&space;\cdot&space;\Delta&space;t&space;\\&space;f(t_{i&plus;\alpha})&space;&&space;=&space;a_{i&plus;\alpha}&space;&plus;&space;c&space;\cdot&space;v_{i&plus;\alpha}&space;&plus;&space;k&space;\cdot&space;x_{i&plus;\alpha}&space;\end{align*}" title="\begin{align*} x_{i+1} & = x_{i} + v_{i+\alpha} \cdot \Delta t + \dfrac{1}{2}a_{i+\alpha} \Delta t^2 \\ v_{i+1} & = v_{i} + a_{i+\alpha} \cdot \Delta t \\ f(t_{i+\alpha}) & = a_{i+\alpha} + c \cdot v_{i+\alpha} + k \cdot x_{i+\alpha} \end{align*}" /></a></p>

Manipulating we get

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\tiny&space;\begin{bmatrix}&space;1&space;&plus;&space;\frac{\alpha&space;k&space;\Delta&space;t^2}{2}&space;&&space;-\alpha&space;\Delta&space;t\left(&space;1&space;-&space;\frac{c&space;\Delta&space;t}{2}\right)&space;\\&space;\alpha&space;\Delta&space;t&space;\cdot&space;k&&space;1&space;&plus;&space;\alpha&space;c&space;\Delta&space;t&space;\end{bmatrix}&space;\begin{bmatrix}&space;x_{i&plus;1}&space;\\&space;v_{i&plus;1}&space;\end{bmatrix}&space;=&space;\begin{bmatrix}1-\frac{(1-\alpha)&space;k&space;\Delta&space;t^2}{2}&space;&&space;(1-\alpha)\Delta&space;t\left(1&space;-&space;\frac{c\Delta&space;t}{2}&space;\right&space;)&space;\\&space;-(1-\alpha)\Delta&space;t&space;\cdot&space;k&space;&&space;1&space;-&space;(1-\alpha)&space;\Delta&space;t&space;\cdot&space;k&space;\end{bmatrix}&space;\begin{bmatrix}&space;x_{i}&space;\\&space;v_{i}&space;\end{bmatrix}&space;&plus;&space;f(t_{i&plus;\alpha})&space;\begin{bmatrix}&space;\frac{1}{2}\Delta&space;t^2&space;\\&space;\Delta&space;t&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\tiny&space;\begin{bmatrix}&space;1&space;&plus;&space;\frac{\alpha&space;k&space;\Delta&space;t^2}{2}&space;&&space;-\alpha&space;\Delta&space;t\left(&space;1&space;-&space;\frac{c&space;\Delta&space;t}{2}\right)&space;\\&space;\alpha&space;\Delta&space;t&space;\cdot&space;k&&space;1&space;&plus;&space;\alpha&space;c&space;\Delta&space;t&space;\end{bmatrix}&space;\begin{bmatrix}&space;x_{i&plus;1}&space;\\&space;v_{i&plus;1}&space;\end{bmatrix}&space;=&space;\begin{bmatrix}1-\frac{(1-\alpha)&space;k&space;\Delta&space;t^2}{2}&space;&&space;(1-\alpha)\Delta&space;t\left(1&space;-&space;\frac{c\Delta&space;t}{2}&space;\right&space;)&space;\\&space;-(1-\alpha)\Delta&space;t&space;\cdot&space;k&space;&&space;1&space;-&space;(1-\alpha)&space;\Delta&space;t&space;\cdot&space;k&space;\end{bmatrix}&space;\begin{bmatrix}&space;x_{i}&space;\\&space;v_{i}&space;\end{bmatrix}&space;&plus;&space;f(t_{i&plus;\alpha})&space;\begin{bmatrix}&space;\frac{1}{2}\Delta&space;t^2&space;\\&space;\Delta&space;t&space;\end{bmatrix}" title="\tiny \begin{bmatrix} 1 + \frac{\alpha k \Delta t^2}{2} & -\alpha \Delta t\left( 1 - \frac{c \Delta t}{2}\right) \\ \alpha \Delta t \cdot k& 1 + \alpha c \Delta t \end{bmatrix} \begin{bmatrix} x_{i+1} \\ v_{i+1} \end{bmatrix} = \begin{bmatrix}1-\frac{(1-\alpha) k \Delta t^2}{2} & (1-\alpha)\Delta t\left(1 - \frac{c\Delta t}{2} \right ) \\ -(1-\alpha)\Delta t \cdot k & 1 - (1-\alpha) \Delta t \cdot k \end{bmatrix} \begin{bmatrix} x_{i} \\ v_{i} \end{bmatrix} + f(t_{i+\alpha}) \begin{bmatrix} \frac{1}{2}\Delta t^2 \\ \Delta t \end{bmatrix}" /></a>
</p>







[newtonlawlink]: https://en.wikipedia.org/w/index.php?title=Newton%27s_laws_of_motion&oldid=1051192757 