As shown in the [Wikipedia for Lagrangian mechanics][lagrangianmechanicslink], it's another way to describe and solve mechanical problems.

In resume, once we know the energy ```E``` of the system, we can use the [calcul of variations][calculvariationslink] to calculate the motion equations from the derivatives of ```E```.

The lagrangian operator is given by

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;L_{x}(E)&space;=&space;\dfrac{d}{dt}\left(\dfrac{\partial&space;E}{\partial&space;\dot{x}}\right)&space;-&space;\dfrac{\partial&space;E}{\partial&space;dx}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;L_{x}(E)&space;=&space;\dfrac{d}{dt}\left(\dfrac{\partial&space;E}{\partial&space;\dot{x}}\right)&space;-&space;\dfrac{\partial&space;E}{\partial&space;dx}" title="L_{x}(E) = \dfrac{d}{dt}\left(\dfrac{\partial E}{\partial \dot{x}}\right) - \dfrac{\partial E}{\partial dx}" /></a>
</p>

And so, if we have the variables ```x0```, ```x1```, ..., ```xn```, we will have ```n+1``` equations given by setting ```L_xi = 0```.

Now we are going to use an example such that the energy by:

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;E&space;=&space;\dfrac{1}{2}\dot{x}M\dot{x}&plus;&space;\dot{x}Vx&space;-&space;\dfrac{1}{2}xKx-&space;A\dot{x}&space;-&space;Bx&space;&plus;&space;C" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;E&space;=&space;\dfrac{1}{2}\dot{x}M\dot{x}&plus;&space;\dot{x}Vx&space;-&space;\dfrac{1}{2}xKx-&space;A\dot{x}&space;-&space;Bx&space;&plus;&space;C" title="E = \dfrac{1}{2}\dot{x}M\dot{x}+ \dot{x}Vx - \dfrac{1}{2}xKx- A\dot{x} - Bx + C" /></a>
</p>

Where ```M``` and ```K``` are symmetric matrix.

Applying the Lagrange operator we get

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;L_{x}(E)&space;=&space;M\ddot{x}&space;&plus;&space;W\dot{x}&space;&plus;&space;Kx&plus;&space;B" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;L_{x}(E)&space;=&space;M\ddot{x}&space;&plus;&space;W\dot{x}&space;&plus;&space;Kx&plus;&space;B" title="L_{x}(E) = M\ddot{x} + W\dot{x} + Kx+ B" /></a>
</p>

Where ```W``` is a symmetric matrix gotten by ```W = V - V^T```

In this case, where we have a linear matrix equation, we can use the same [methods for linear equations].

So, our matrix interaction become

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\begin{bmatrix}&space;x_{i&plus;1,&space;0}&space;\\&space;\vdots&space;\\&space;x_{i&plus;1,&space;n}&space;\\&space;v_{i&plus;1,&space;0}&space;\\&space;\vdots&space;\\&space;v_{i&plus;1,&space;n}&space;\end{bmatrix}&space;=&space;\begin{bmatrix}&space;M&space;\end{bmatrix}&space;\begin{bmatrix}&space;x_{i,&space;0}&space;\\&space;\vdots&space;\\&space;x_{i,&space;n}&space;\\&space;v_{i,&space;0}&space;\\&space;\vdots&space;\\&space;v_{i,&space;n}&space;\\&space;\end{bmatrix}&space;&plus;&space;\begin{bmatrix}&space;F&space;\end{bmatrix}&space;\begin{bmatrix}&space;f_{0,&space;i}&space;\\&space;\vdots&space;\\&space;f_{n,&space;i}&space;\\&space;f_{0,&space;i&plus;1}&space;\\&space;\vdots&space;\\&space;f_{n,&space;i&plus;1}&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\begin{bmatrix}&space;x_{i&plus;1,&space;0}&space;\\&space;\vdots&space;\\&space;x_{i&plus;1,&space;n}&space;\\&space;v_{i&plus;1,&space;0}&space;\\&space;\vdots&space;\\&space;v_{i&plus;1,&space;n}&space;\end{bmatrix}&space;=&space;\begin{bmatrix}&space;M&space;\end{bmatrix}&space;\begin{bmatrix}&space;x_{i,&space;0}&space;\\&space;\vdots&space;\\&space;x_{i,&space;n}&space;\\&space;v_{i,&space;0}&space;\\&space;\vdots&space;\\&space;v_{i,&space;n}&space;\\&space;\end{bmatrix}&space;&plus;&space;\begin{bmatrix}&space;F&space;\end{bmatrix}&space;\begin{bmatrix}&space;f_{0,&space;i}&space;\\&space;\vdots&space;\\&space;f_{n,&space;i}&space;\\&space;f_{0,&space;i&plus;1}&space;\\&space;\vdots&space;\\&space;f_{n,&space;i&plus;1}&space;\end{bmatrix}" title="\begin{bmatrix} x_{i+1, 0} \\ \vdots \\ x_{i+1, n} \\ v_{i+1, 0} \\ \vdots \\ v_{i+1, n} \end{bmatrix} = \begin{bmatrix} M \end{bmatrix} \begin{bmatrix} x_{i, 0} \\ \vdots \\ x_{i, n} \\ v_{i, 0} \\ \vdots \\ v_{i, n} \\ \end{bmatrix} + \begin{bmatrix} F \end{bmatrix} \begin{bmatrix} f_{0, i} \\ \vdots \\ f_{n, i} \\ f_{0, i+1} \\ \vdots \\ f_{n, i+1} \end{bmatrix}" /></a>
</p>



[methodsforlinearlink]: https://github.com/Comp-Mechanics/RigidBodyDynamics/wiki/Methods-of-time-discretisation-for-linear-equation
[calculvariationslink]: https://en.wikipedia.org/w/index.php?title=Calculus_of_variations&oldid=1044285542
[lagrangianmechanicslink]: https://en.wikipedia.org/w/index.php?title=Lagrangian_mechanics&oldid=1049811703