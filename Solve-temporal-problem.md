## Introduction

Let's suppose that we have a scalar function ```x(t)``` where ```t``` is the time. If ```x(t)``` is the position, so ```v(t)``` is the speed and ```a(t)``` the acceleration

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\begin{align*}&space;v(t)&space;&&space;=&space;\dot{x}(t)&space;=&space;\dfrac{dx}{dt}(t)&space;\\&space;a(t)&space;&&space;=&space;\dot{v}(t)&space;=&space;\ddot{x}(t)&space;=&space;\dfrac{d^2x}{dt^2}(t)&space;\end{align*}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\begin{align*}&space;v(t)&space;&&space;=&space;\dot{x}(t)&space;=&space;\dfrac{dx}{dt}(t)&space;\\&space;a(t)&space;&&space;=&space;\dot{v}(t)&space;=&space;\ddot{x}(t)&space;=&space;\dfrac{d^2x}{dt^2}(t)&space;\end{align*}" title="\begin{align*} v(t) & = \dot{x}(t) = \dfrac{dx}{dt}(t) \\ a(t) & = \dot{v}(t) = \ddot{x}(t) = \dfrac{d^2x}{dt^2}(t) \end{align*}" /></a>
</p>

In dynamics, we have the [Newton's Second Law][newtonlawlink] or called **Fundamental principle of the dynamic**

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;M&space;\cdot&space;\ddot{x}(t)&space;=&space;F(t,&space;\&space;x(t),&space;\&space;\dot{x}(t))" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;M&space;\cdot&space;\ddot{x}(t)&space;=&space;F(t,&space;\&space;x(t),&space;\&space;\dot{x}(t))" title="M \cdot \ddot{x}(t) = F(t, \ x(t), \ \dot{x}(t))" /></a>
</p>

Where ```M``` is the mass and ```F``` is applied force which depends of the time ```t```, the position ```x``` and the speed ```v```  
Once the mass ```M``` is not zero, we rewrite this equation like

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\ddot{x}(t)&space;=&space;f(t,&space;\&space;x(t),&space;\&space;\dot{x}(t))" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\ddot{x}(t)&space;=&space;f(t,&space;\&space;x(t),&space;\&space;\dot{x}(t))" title="\ddot{x}(t) = f(t, \ x(t), \ \dot{x}(t))" /></a>
</p>

Where ```f``` is the force function and it depends only on the time ```t```, the position ```x(t)``` and the speed ```v(t)```.
There are many ways to solve this differential equation and usually they involve the time-discretization like we are going to use here.

In any case, to solve this equation knowing the function ```f```, we need two more information:

* **Initial Value Problem**: When we know the values ```x(t0)``` and ```v(t0)```
* **Bounded Problem**: When we know the values ```x(t0)``` and ```x(tn)```

For our application, we are using only the ```IVP``` (Initial Value Problem).

## Temporal Discretisation

We start our problem knowing the values of ```x(t0) = x0``` and ```v(t0) = v0```, and so we can calculate the acceleration ```a0 = a(t0) = f(t0, x0, v0)```

Now we compute approximations of the values ```x```, ```v``` and ```a``` for many subsequent steps.

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\begin{bmatrix}&space;t_0&space;\\&space;x_0&space;\\&space;v_0&space;\\&space;a_0&space;\end{bmatrix}&space;\&space;\&space;\&space;\Rightarrow&space;\&space;\&space;\&space;\begin{bmatrix}&space;t_1&space;\\&space;x_1&space;\\&space;v_1&space;\\&space;a_1&space;\end{bmatrix}&space;\&space;\&space;\&space;\Rightarrow&space;\&space;\&space;\&space;\cdots&space;\&space;\&space;\&space;\Rightarrow&space;\&space;\&space;\&space;\begin{bmatrix}&space;t_{n-1}&space;\\&space;x_{n-1}&space;\\&space;v_{n-1}&space;\\&space;a_{n-1}&space;\end{bmatrix}&space;\&space;\&space;\&space;\Rightarrow&space;\&space;\&space;\&space;\begin{bmatrix}&space;t_n&space;\\&space;x_n&space;\\&space;v_n&space;\\&space;a_n&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\begin{bmatrix}&space;t_0&space;\\&space;x_0&space;\\&space;v_0&space;\\&space;a_0&space;\end{bmatrix}&space;\&space;\&space;\&space;\Rightarrow&space;\&space;\&space;\&space;\begin{bmatrix}&space;t_1&space;\\&space;x_1&space;\\&space;v_1&space;\\&space;a_1&space;\end{bmatrix}&space;\&space;\&space;\&space;\Rightarrow&space;\&space;\&space;\&space;\cdots&space;\&space;\&space;\&space;\Rightarrow&space;\&space;\&space;\&space;\begin{bmatrix}&space;t_{n-1}&space;\\&space;x_{n-1}&space;\\&space;v_{n-1}&space;\\&space;a_{n-1}&space;\end{bmatrix}&space;\&space;\&space;\&space;\Rightarrow&space;\&space;\&space;\&space;\begin{bmatrix}&space;t_n&space;\\&space;x_n&space;\\&space;v_n&space;\\&space;a_n&space;\end{bmatrix}" title="\begin{bmatrix} t_0 \\ x_0 \\ v_0 \\ a_0 \end{bmatrix} \ \ \ \Rightarrow \ \ \ \begin{bmatrix} t_1 \\ x_1 \\ v_1 \\ a_1 \end{bmatrix} \ \ \ \Rightarrow \ \ \ \cdots \ \ \ \Rightarrow \ \ \ \begin{bmatrix} t_{n-1} \\ x_{n-1} \\ v_{n-1} \\ a_{n-1} \end{bmatrix} \ \ \ \Rightarrow \ \ \ \begin{bmatrix} t_n \\ x_n \\ v_n \\ a_n \end{bmatrix}" /></a>
</p>

To compute the solution we divide them into 2 sections:

* Linear problems, which we can express the equation like ```a + c*v + k*x = f(t)```. We have many [methods of time discretization for linear equations][methodstimediscretisationlink] and to find the values of each step we need just to make matrix multiplications:

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\begin{bmatrix}x_{i&plus;1}&space;\\&space;v_{i&plus;1}&space;\end{bmatrix}&space;=&space;\begin{bmatrix}M\end{bmatrix}&space;\begin{bmatrix}x_{i}&space;\\&space;v_{i}\end{bmatrix}&space;&plus;&space;\begin{bmatrix}F\end{bmatrix}&space;\begin{bmatrix}f(t_{i})&space;\\&space;f(t_{i&plus;1})&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\begin{bmatrix}x_{i&plus;1}&space;\\&space;v_{i&plus;1}&space;\end{bmatrix}&space;=&space;\begin{bmatrix}M\end{bmatrix}&space;\begin{bmatrix}x_{i}&space;\\&space;v_{i}\end{bmatrix}&space;&plus;&space;\begin{bmatrix}F\end{bmatrix}&space;\begin{bmatrix}f(t_{i})&space;\\&space;f(t_{i&plus;1})&space;\end{bmatrix}" title="\begin{bmatrix}x_{i+1} \\ v_{i+1} \end{bmatrix} = \begin{bmatrix}M\end{bmatrix} \begin{bmatrix}x_{i} \\ v_{i}\end{bmatrix} + \begin{bmatrix}F\end{bmatrix} \begin{bmatrix}f(t_{i}) \\ f(t_{i+1}) \end{bmatrix}" /></a>
</p>

* Non-linear problems, which are unfortunately harder to compute and take more time compared to linear problems. For these problems, there are many methods too and the choice of which one we use depends on which problem you are facing. Examples of non-linear solvers are 
    * [Newmark's method][newmarklink]: For equations of ```a + c*v + fint(x) = fext(t)```
    * [Runge Kutta method][rungekuttalink]: For any equation of ```a = f(t, x, v)```




[rungekuttalink]: https://en.wikipedia.org/w/index.php?title=Runge%E2%80%93Kutta_methods&oldid=1045193489
[newmarklink]: https://en.wikipedia.org/w/index.php?title=Newmark-beta_method&oldid=956716525
[methodstimediscretisationlink]: https://github.com/Comp-Mechanics/RigidBodyDynamics/wiki/Methods-of-time-discretisation-for-linear-equation
[newtonlawlink]: https://en.wikipedia.org/w/index.php?title=Newton%27s_laws_of_motion&oldid=1051192757 