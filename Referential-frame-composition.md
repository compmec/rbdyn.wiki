
## The bases

The composition of frames of reference is a way to transform vectors and tensors from one referential frame into another.

One referential frame ```R1``` is described by the referential frame ```R0``` using two vectors: ```translation``` and ```rotation```.

The convention that we are using is to apply the rotation before the translation and 
so, ```R1``` is related by ```R0``` like

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\mathfrak{R}_{1}&space;=&space;\text{translation}&space;&plus;&space;\text{rotation}\left(\mathfrak{R}_{0}\right)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\mathfrak{R}_{1}&space;=&space;\text{translation}&space;&plus;&space;\text{rotation}\left(\mathfrak{R}_{0}\right)" title="\mathfrak{R}_{1} = \text{translation} + \text{rotation}\left(\mathfrak{R}_{0}\right)" /></a>
</p>

The translation vector ```t01``` and rotation vectors ```r01``` are the only relation between both frames.

All we need is ```6``` values: 3 for translation and 3 for rotation. 

The translation vector is easy to know and the rotation vector is given by the infinitesimal rotations.

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\vec{r}&space;=&space;\theta&space;\cdot&space;\vec{u}&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\|\vec{u}\|^2&space;=&space;u_x^2&space;&plus;&space;u_y^2&space;&plus;&space;u_z^2&space;=&space;1" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\vec{r}&space;=&space;\theta&space;\cdot&space;\vec{u}&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\|\vec{u}\|^2&space;=&space;u_x^2&space;&plus;&space;u_y^2&space;&plus;&space;u_z^2&space;=&space;1" title="\vec{r} = \theta \cdot \vec{u} \ \ \ \ \ \ \ \ \ \ \ \ \|\vec{u}\|^2 = u_x^2 + u_y^2 + u_z^2 = 1" /></a>
</p>

It's equivalent to a rotation of an angle ```theta``` in the ```u``` direction. 
[The rotation matrix][rotationmatrixlink] ```R01``` can be found using the equation

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\bold{R}&space;=&space;\bold{I}&space;\cdot&space;\cos&space;\theta&space;&plus;&space;\left[\bold{u}\right]_{\times}&space;\cdot&space;\sin&space;\theta&space;&plus;&space;(1-\cos&space;\theta)&space;\cdot&space;\vec{u}&space;\otimes&space;\vec{u}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\bold{R}&space;=&space;\bold{I}&space;\cdot&space;\cos&space;\theta&space;&plus;&space;\left[\bold{u}\right]_{\times}&space;\cdot&space;\sin&space;\theta&space;&plus;&space;(1-\cos&space;\theta)&space;\cdot&space;\vec{u}&space;\otimes&space;\vec{u}" title="\bold{R} = \bold{I} \cdot \cos \theta + \left[\bold{u}\right]_{\times} \cdot \sin \theta + (1-\cos \theta) \cdot \vec{u} \otimes \vec{u}" /></a>
</p>

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\left[\bold{u}\right]_{\times}&space;=&space;\begin{bmatrix}&space;0&space;&&space;-u_z&space;&&space;u_y&space;\\&space;u_z&space;&&space;0&space;&&space;-u_x&space;\\&space;-u_y&space;&&space;u_x&space;&&space;0&space;\end{bmatrix}&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\vec{u}&space;\otimes&space;\vec{u}&space;=&space;\begin{bmatrix}&space;u_{x}^2&space;&&space;u_{x}&space;u_y&space;&&space;u_x&space;u_z&space;\\&space;u_x&space;u_y&space;&&space;u_y^2&space;&&space;u_y&space;u_z&space;\\&space;u_x&space;u_z&space;&&space;u_y&space;u_z&space;&&space;u_z^2&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\left[\bold{u}\right]_{\times}&space;=&space;\begin{bmatrix}&space;0&space;&&space;-u_z&space;&&space;u_y&space;\\&space;u_z&space;&&space;0&space;&&space;-u_x&space;\\&space;-u_y&space;&&space;u_x&space;&&space;0&space;\end{bmatrix}&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\vec{u}&space;\otimes&space;\vec{u}&space;=&space;\begin{bmatrix}&space;u_{x}^2&space;&&space;u_{x}&space;u_y&space;&&space;u_x&space;u_z&space;\\&space;u_x&space;u_y&space;&&space;u_y^2&space;&&space;u_y&space;u_z&space;\\&space;u_x&space;u_z&space;&&space;u_y&space;u_z&space;&&space;u_z^2&space;\end{bmatrix}" title="\left[\bold{u}\right]_{\times} = \begin{bmatrix} 0 & -u_z & u_y \\ u_z & 0 & -u_x \\ -u_y & u_x & 0 \end{bmatrix} \ \ \ \ \ \ \ \ \ \ \vec{u} \otimes \vec{u} = \begin{bmatrix} u_{x}^2 & u_{x} u_y & u_x u_z \\ u_x u_y & u_y^2 & u_y u_z \\ u_x u_z & u_y u_z & u_z^2 \end{bmatrix}" /></a>
</p>

## Describe a point between referential frames

If we have a point ```p``` which is seen by the referential frame ```1``` by the coordinates ```p1 = (x1, y1, z1)```, then the same point ```p``` is seen by the referential frame ```0``` by the coordinates ```p0 = (x0, y0, z0)```.

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\vec{p}_{1}&space;=&space;\vec{t}_{01}&space;&plus;&space;\textbf{R}_{01}&space;\circ&space;\vec{p}_0" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\vec{p}_{1}&space;=&space;\vec{t}_{01}&space;&plus;&space;\textbf{R}_{01}&space;\circ&space;\vec{p}_0" title="\vec{p}_{1} = \vec{t}_{01} + \textbf{R}_{01} \circ \vec{p}_0" /></a>
</p>

For example, if the rotation is ```90 degrees``` in the direction ```z = (0, 0, 1)```(that means, anti-clockwise) and the translation vector is ```(tx, ty, tz)``` we have the relation between the two points:

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\begin{bmatrix}&space;x_1&space;\\&space;y_1&space;\\&space;z_1&space;\end{bmatrix}&space;=&space;\begin{bmatrix}&space;t_x&space;\\&space;t_y&space;\\&space;t_z&space;\end{bmatrix}&space;&plus;&space;\begin{bmatrix}&space;0&space;&&space;-1&space;&&space;0&space;\\&space;1&space;&&space;0&space;&&space;0&space;\\&space;0&space;&&space;0&space;&&space;1&space;\end{bmatrix}&space;\circ&space;\begin{bmatrix}&space;x_0&space;\\&space;y_0&space;\\&space;z_0&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\begin{bmatrix}&space;x_1&space;\\&space;y_1&space;\\&space;z_1&space;\end{bmatrix}&space;=&space;\begin{bmatrix}&space;t_x&space;\\&space;t_y&space;\\&space;t_z&space;\end{bmatrix}&space;&plus;&space;\begin{bmatrix}&space;0&space;&&space;-1&space;&&space;0&space;\\&space;1&space;&&space;0&space;&&space;0&space;\\&space;0&space;&&space;0&space;&&space;1&space;\end{bmatrix}&space;\circ&space;\begin{bmatrix}&space;x_0&space;\\&space;y_0&space;\\&space;z_0&space;\end{bmatrix}" title="\begin{bmatrix} x_1 \\ y_1 \\ z_1 \end{bmatrix} = \begin{bmatrix} t_x \\ t_y \\ t_z \end{bmatrix} + \begin{bmatrix} 0 & -1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix} \circ \begin{bmatrix} x_0 \\ y_0 \\ z_0 \end{bmatrix}" /></a>
</p>

The inverse of this operation, is to describe the referential ```R0``` by the coordinates of ```R1```, that is:

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\vec{p}_{0}&space;=&space;\bold{R}_{01}^T&space;\circ&space;\left(\vec{p}_{1}&space;-&space;\vec{t}_{01}\right)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\vec{p}_{0}&space;=&space;\bold{R}_{01}^T&space;\circ&space;\left(\vec{p}_{1}&space;-&space;\vec{t}_{01}\right)" title="\vec{p}_{0} = \bold{R}_{01}^T \circ \left(\vec{p}_{1} - \vec{t}_{01}\right)" /></a>
</p>


## Time derivatives

We work with dynamics problems, and so we need the derivatives of time. We call

* ```t01``` linear position
* ```v01``` linear speed
* ```a01``` linear acceleration
* ```r01``` angular position
* ```w01``` angular speed
* ```q01``` angular acceleration

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\begin{align*}&space;\vec{v}_{01}&space;&&space;=&space;\dfrac{d}{dt}&space;\vec{t}_{01}&space;&&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\vec{w}_{01}&space;&&space;=&space;\dfrac{d}{dt}&space;\vec{r}_{01}&space;\\&space;\vec{a}_{01}&space;&&space;=&space;\dfrac{d}{dt}&space;\vec{v}_{01}&space;&&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\vec{q}_{01}&space;&&space;=&space;\dfrac{d}{dt}&space;\vec{w}_{01}&space;\end{align*}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\begin{align*}&space;\vec{v}_{01}&space;&&space;=&space;\dfrac{d}{dt}&space;\vec{t}_{01}&space;&&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\vec{w}_{01}&space;&&space;=&space;\dfrac{d}{dt}&space;\vec{r}_{01}&space;\\&space;\vec{a}_{01}&space;&&space;=&space;\dfrac{d}{dt}&space;\vec{v}_{01}&space;&&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\&space;\vec{q}_{01}&space;&&space;=&space;\dfrac{d}{dt}&space;\vec{w}_{01}&space;\end{align*}" title="\begin{align*} \vec{v}_{01} & = \dfrac{d}{dt} \vec{t}_{01} & \ \ \ \ \ \ \ \ \ \ \ \ \vec{w}_{01} & = \dfrac{d}{dt} \vec{r}_{01} \\ \vec{a}_{01} & = \dfrac{d}{dt} \vec{v}_{01} & \ \ \ \ \ \ \ \ \ \ \ \ \vec{q}_{01} & = \dfrac{d}{dt} \vec{w}_{01} \end{align*}" /></a>
</p>

It's interesting to note that ```dR/dt = W * R```


## Referential composition

We have the equations bellow

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\begin{align*}&space;\vec{v}_{1}&space;&&space;=&space;\dfrac{d}{dt}&space;\left(&space;\vec{t}_{01}&space;&plus;&space;\bold{R}_{01}&space;\circ&space;\vec{p}_{0}\right)&space;\\&space;&&space;=&space;\vec{v}_{01}&space;&plus;&space;\dfrac{d\bold{R}_{01}}{dt}&space;\circ&space;\vec{p_0}&space;&plus;&space;\bold{R}_{01}&space;\circ&space;\dfrac{d\vec{p}_{0}}{dt}&space;\\&space;&&space;=&space;\vec{v}_{01}&space;&plus;&space;\bold{W}_{01}&space;\circ&space;\bold{R}_{01}&space;\circ&space;\vec{p}_{0}&space;&plus;&space;\bold{R}_{01}&space;\circ&space;\vec{v}_{0}&space;\end{align*}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\begin{align*}&space;\vec{v}_{1}&space;&&space;=&space;\dfrac{d}{dt}&space;\left(&space;\vec{t}_{01}&space;&plus;&space;\bold{R}_{01}&space;\circ&space;\vec{p}_{0}\right)&space;\\&space;&&space;=&space;\vec{v}_{01}&space;&plus;&space;\dfrac{d\bold{R}_{01}}{dt}&space;\circ&space;\vec{p_0}&space;&plus;&space;\bold{R}_{01}&space;\circ&space;\dfrac{d\vec{p}_{0}}{dt}&space;\\&space;&&space;=&space;\vec{v}_{01}&space;&plus;&space;\bold{W}_{01}&space;\circ&space;\bold{R}_{01}&space;\circ&space;\vec{p}_{0}&space;&plus;&space;\bold{R}_{01}&space;\circ&space;\vec{v}_{0}&space;\end{align*}" title="\begin{align*} \vec{v}_{1} & = \dfrac{d}{dt} \left( \vec{t}_{01} + \bold{R}_{01} \circ \vec{p}_{0}\right) \\ & = \vec{v}_{01} + \dfrac{d\bold{R}_{01}}{dt} \circ \vec{p_0} + \bold{R}_{01} \circ \dfrac{d\vec{p}_{0}}{dt} \\ & = \vec{v}_{01} + \bold{W}_{01} \circ \bold{R}_{01} \circ \vec{p}_{0} + \bold{R}_{01} \circ \vec{v}_{0} \end{align*}" /></a>
</p>

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\begin{align*}&space;\vec{a}_{1}&space;&&space;=&space;\vec{a}_{01}&plus;&space;\bold{R}_{01}&space;\circ&space;\vec{a}_{0}&space;&plus;&space;2&space;\cdot&space;\bold{W}_{01}&space;\circ&space;\bold{R}_{01}&space;\circ&space;\vec{v}_{0}&space;\\&space;&&space;&plus;&space;\bold{W}_{01}&space;\circ&space;\bold{W}_{01}&space;\circ&space;\bold{R}_{01}&space;\circ&space;\vec{p}_{0}&space;&plus;&space;\bold{Q}_{01}&space;\circ&space;\bold{R}_{01}&space;\circ&space;\vec{p_0}&space;\end{align*}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\begin{align*}&space;\vec{a}_{1}&space;&&space;=&space;\vec{a}_{01}&plus;&space;\bold{R}_{01}&space;\circ&space;\vec{a}_{0}&space;&plus;&space;2&space;\cdot&space;\bold{W}_{01}&space;\circ&space;\bold{R}_{01}&space;\circ&space;\vec{v}_{0}&space;\\&space;&&space;&plus;&space;\bold{W}_{01}&space;\circ&space;\bold{W}_{01}&space;\circ&space;\bold{R}_{01}&space;\circ&space;\vec{p}_{0}&space;&plus;&space;\bold{Q}_{01}&space;\circ&space;\bold{R}_{01}&space;\circ&space;\vec{p_0}&space;\end{align*}" title="\begin{align*} \vec{a}_{1} & = \vec{a}_{01}+ \bold{R}_{01} \circ \vec{a}_{0} + 2 \cdot \bold{W}_{01} \circ \bold{R}_{01} \circ \vec{v}_{0} \\ & + \bold{W}_{01} \circ \bold{W}_{01} \circ \bold{R}_{01} \circ \vec{p}_{0} + \bold{Q}_{01} \circ \bold{R}_{01} \circ \vec{p_0} \end{align*}" /></a>
</p>

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\vec{w}_{1}&space;=&space;\vec{w}_{01}&space;&plus;&space;\bold{R}_{01}&space;\circ&space;\vec{w}_{0}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\vec{w}_{1}&space;=&space;\vec{w}_{01}&space;&plus;&space;\bold{R}_{01}&space;\circ&space;\vec{w}_{0}" title="\vec{w}_{1} = \vec{w}_{01} + \bold{R}_{01} \circ \vec{w}_{0}" /></a>
</p>

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\vec{q}_{1}&space;=&space;\vec{q}_{01}&space;&plus;&space;\bold{R}_{01}&space;\circ&space;\vec{q}_{0}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\vec{q}_{1}&space;=&space;\vec{q}_{01}&space;&plus;&space;\bold{R}_{01}&space;\circ&space;\vec{q}_{0}" title="\vec{q}_{1} = \vec{q}_{01} + \bold{R}_{01} \circ \vec{q}_{0}" /></a>
</p>


Where the matrix ```W``` and ```Q``` are obtained from the vectors ```w``` and ```q``` 

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\bold{W}&space;=&space;\left[\bold{w}\right]_{\times}&space;=&space;\begin{bmatrix}0&space;&&space;-w_{z}&space;&&space;w_{y}&space;\\&space;w_{z}&space;&&space;0&space;&&space;-w_{x}&space;\\&space;w_y&space;&&space;w_{x}&space;&&space;0&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\bold{W}&space;=&space;\left[\bold{w}\right]_{\times}&space;=&space;\begin{bmatrix}0&space;&&space;-w_{z}&space;&&space;w_{y}&space;\\&space;w_{z}&space;&&space;0&space;&&space;-w_{x}&space;\\&space;w_y&space;&&space;w_{x}&space;&&space;0&space;\end{bmatrix}" title="\bold{W} = \left[\bold{w}\right]_{\times} = \begin{bmatrix}0 & -w_{z} & w_{y} \\ w_{z} & 0 & -w_{x} \\ w_y & w_{x} & 0 \end{bmatrix}" /></a>
</p>

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\bold{Q}&space;=&space;\left[\bold{q}\right]_{\times}&space;=&space;\begin{bmatrix}0&space;&&space;-q_{z}&space;&&space;q_{y}&space;\\&space;q_{z}&space;&&space;0&space;&&space;-q_{x}&space;\\&space;q_y&space;&&space;q_{x}&space;&&space;0&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\bold{Q}&space;=&space;\left[\bold{q}\right]_{\times}&space;=&space;\begin{bmatrix}0&space;&&space;-q_{z}&space;&&space;q_{y}&space;\\&space;q_{z}&space;&&space;0&space;&&space;-q_{x}&space;\\&space;q_y&space;&&space;q_{x}&space;&&space;0&space;\end{bmatrix}" title="\bold{Q} = \left[\bold{q}\right]_{\times} = \begin{bmatrix}0 & -q_{z} & q_{y} \\ q_{z} & 0 & -q_{x} \\ q_y & q_{x} & 0 \end{bmatrix}" /></a>
</p>

The inverse are

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\vec{v}_{0}&space;=&space;\bold{R}_{01}^T&space;\left(&space;(\vec{v}_{1}&space;-&space;\vec{v}_{01})&space;-&space;\bold{W}_{01}&space;\circ&space;\left(\vec{p}_1-\vec{t}_{01}\right)\right)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\vec{v}_{0}&space;=&space;\bold{R}_{01}^T&space;\left(&space;(\vec{v}_{1}&space;-&space;\vec{v}_{01})&space;-&space;\bold{W}_{01}&space;\circ&space;\left(\vec{p}_1-\vec{t}_{01}\right)\right)" title="\vec{v}_{0} = \bold{R}_{01}^T \left( (\vec{v}_{1} - \vec{v}_{01}) - \bold{W}_{01} \circ \left(\vec{p}_1-\vec{t}_{01}\right)\right)" /></a>
</p>

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\begin{align*}&space;\vec{a}_{0}&space;&&space;=&space;\bold{R}_{01}^T&space;[&space;(\vec{a}_{1}&space;-&space;\vec{a}_{01})&space;-&space;\bold{Q}_{01}&space;\circ&space;\left(\vec{p}_1-\vec{t}_{01}\right)&space;\\&space;&&space;&plus;&space;\bold{W}_{01}&space;\circ&space;\bold{W}_{01}&space;\circ&space;\left(\vec{p}_1-\vec{t}_{01}\right)&space;-2&space;\cdot&space;\bold{W}_{01}&space;\circ&space;(\vec{v}_{1}&space;-&space;\vec{v}_{01})&space;]&space;\end{align*}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\begin{align*}&space;\vec{a}_{0}&space;&&space;=&space;\bold{R}_{01}^T&space;[&space;(\vec{a}_{1}&space;-&space;\vec{a}_{01})&space;-&space;\bold{Q}_{01}&space;\circ&space;\left(\vec{p}_1-\vec{t}_{01}\right)&space;\\&space;&&space;&plus;&space;\bold{W}_{01}&space;\circ&space;\bold{W}_{01}&space;\circ&space;\left(\vec{p}_1-\vec{t}_{01}\right)&space;-2&space;\cdot&space;\bold{W}_{01}&space;\circ&space;(\vec{v}_{1}&space;-&space;\vec{v}_{01})&space;]&space;\end{align*}" title="\begin{align*} \vec{a}_{0} & = \bold{R}_{01}^T [ (\vec{a}_{1} - \vec{a}_{01}) - \bold{Q}_{01} \circ \left(\vec{p}_1-\vec{t}_{01}\right) \\ & + \bold{W}_{01} \circ \bold{W}_{01} \circ \left(\vec{p}_1-\vec{t}_{01}\right) -2 \cdot \bold{W}_{01} \circ (\vec{v}_{1} - \vec{v}_{01}) ] \end{align*}" /></a>
</p>

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\vec{w}_{0}&space;=&space;\bold{R}_{01}^T&space;\left(&space;\vec{w}_{1}-\vec{w}_{01}\right)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\vec{w}_{0}&space;=&space;\bold{R}_{01}^T&space;\left(&space;\vec{w}_{1}-\vec{w}_{01}\right)" title="\vec{w}_{0} = \bold{R}_{01}^T \left( \vec{w}_{1}-\vec{w}_{01}\right)" /></a>
</p>

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\vec{q}_{0}&space;=&space;\bold{R}_{01}^T&space;\left(&space;\vec{q}_{1}-\vec{q}_{01}\right)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\vec{q}_{0}&space;=&space;\bold{R}_{01}^T&space;\left(&space;\vec{q}_{1}-\vec{q}_{01}\right)" title="\vec{q}_{0} = \bold{R}_{01}^T \left( \vec{q}_{1}-\vec{q}_{01}\right)" /></a>
</p>


## The rotation position

Using finite rotations, we can describe the resultant rotation.
Although, with frame composition, we can't apply the same idea for translations.
We know for angular velocity and angular acceleration we don't have this problem because the angular velocity resultant is gotten only by summing the individual vectors.

For example, if we have three referential frames ```R0```, ```R1``` and ```R2```, we know the position of ```p2``` applying the equation:

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\begin{align*}&space;\vec{p}_{2}&space;&&space;=&space;\vec{t}_{12}&space;&plus;&space;\bold{R}_{12}&space;\circ&space;\vec{p}_{1}&space;\\&space;&&space;=&space;\vec{t}_{12}&space;&plus;&space;\bold{R}_{12}&space;\circ&space;\left(\vec{t}_{01}&space;&plus;&space;\bold{R}_{01}&space;\circ&space;\vec{p}_{0}&space;\right)&space;\\&space;&&space;=&space;\underbrace{\left(&space;\vec{t}_{12}&space;&plus;&space;\bold{R}_{12}&space;\circ&space;\vec{t}_{01}\right)}_{\vec{t}_{res}}&space;&plus;&space;\underbrace{\left(&space;\bold{R}_{12}&space;\circ&space;\bold{R}_{01}\right)}_{\bold{R}_{res}}&space;\circ&space;\vec{p}_{0}&space;\\&space;\end{align*}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\begin{align*}&space;\vec{p}_{2}&space;&&space;=&space;\vec{t}_{12}&space;&plus;&space;\bold{R}_{12}&space;\circ&space;\vec{p}_{1}&space;\\&space;&&space;=&space;\vec{t}_{12}&space;&plus;&space;\bold{R}_{12}&space;\circ&space;\left(\vec{t}_{01}&space;&plus;&space;\bold{R}_{01}&space;\circ&space;\vec{p}_{0}&space;\right)&space;\\&space;&&space;=&space;\underbrace{\left(&space;\vec{t}_{12}&space;&plus;&space;\bold{R}_{12}&space;\circ&space;\vec{t}_{01}\right)}_{\vec{t}_{res}}&space;&plus;&space;\underbrace{\left(&space;\bold{R}_{12}&space;\circ&space;\bold{R}_{01}\right)}_{\bold{R}_{res}}&space;\circ&space;\vec{p}_{0}&space;\\&space;\end{align*}" title="\begin{align*} \vec{p}_{2} & = \vec{t}_{12} + \bold{R}_{12} \circ \vec{p}_{1} \\ & = \vec{t}_{12} + \bold{R}_{12} \circ \left(\vec{t}_{01} + \bold{R}_{01} \circ \vec{p}_{0} \right) \\ & = \underbrace{\left( \vec{t}_{12} + \bold{R}_{12} \circ \vec{t}_{01}\right)}_{\vec{t}_{res}} + \underbrace{\left( \bold{R}_{12} \circ \bold{R}_{01}\right)}_{\bold{R}_{res}} \circ \vec{p}_{0} \\ \end{align*}" /></a></p>

We have that ```tres``` is only a translation vector and doesn't contribute for the rotation of ```p0```.
And so, the objective is find ```r``` such it gives the correct ```R```.

1. The first way is to diagonalize the matrix ```R``` and the vector ```u``` will be the ```eigen vector``` correspondent to the ```eigen value``` equals to ```1```.

2. The second way is to use the transformation

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\bold{R}&space;=&space;\begin{bmatrix}&space;a&space;&&space;b&space;&&space;c&space;\\&space;d&space;&&space;e&space;&&space;f&space;\\&space;g&space;&&space;h&space;&&space;i&space;\end{bmatrix}&space;\Longrightarrow&space;\vec{v}&space;=&space;\begin{bmatrix}&space;h&space;-&space;f&space;\\&space;c&space;-&space;g&space;\\&space;d&space;-&space;b&space;\end{bmatrix}&space;=&space;2&space;\cdot&space;\sin&space;\theta&space;\cdot&space;\vec{u}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\bold{R}&space;=&space;\begin{bmatrix}&space;a&space;&&space;b&space;&&space;c&space;\\&space;d&space;&&space;e&space;&&space;f&space;\\&space;g&space;&&space;h&space;&&space;i&space;\end{bmatrix}&space;\Longrightarrow&space;\vec{v}&space;=&space;\begin{bmatrix}&space;h&space;-&space;f&space;\\&space;c&space;-&space;g&space;\\&space;d&space;-&space;b&space;\end{bmatrix}&space;=&space;2&space;\cdot&space;\sin&space;\theta&space;\cdot&space;\vec{u}" title="\bold{R} = \begin{bmatrix} a & b & c \\ d & e & f \\ g & h & i \end{bmatrix} \Longrightarrow \vec{v} = \begin{bmatrix} h - f \\ c - g \\ d - b \end{bmatrix} = 2 \cdot \sin \theta \cdot \vec{u}" /></a></p>

As we can see, doing a rotation of ```theta``` with the direction ```u``` has the same result of doing a rotation of ```-theta``` in the direction ```-u```. So, to make the transformation we define

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\theta&space;=&space;\arcsin&space;\dfrac{\|\vec{v}\|}{2}&space;\&space;\&space;\Leftrightarrow&space;\theta&space;\in&space;\left[-\dfrac{\pi}{2},&space;\&space;\dfrac{\pi}{2}\right]" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\theta&space;=&space;\arcsin&space;\dfrac{\|\vec{v}\|}{2}&space;\&space;\&space;\Leftrightarrow&space;\theta&space;\in&space;\left[-\dfrac{\pi}{2},&space;\&space;\dfrac{\pi}{2}\right]" title="\theta = \arcsin \dfrac{\|\vec{v}\|}{2} \ \ \Leftrightarrow \theta \in \left[-\dfrac{\pi}{2}, \ \dfrac{\pi}{2}\right]" /></a></p>
 
3. We use the item (2) to find the vector ```u``` and we compute ```theta``` like

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\theta&space;=&space;\arccos&space;\left(&space;\dfrac{\text{trace}(R)-1}{2}\right)&space;\&space;\&space;\Leftrightarrow&space;\theta&space;\in&space;\left[0,&space;\&space;\pi\right]" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\theta&space;=&space;\arccos&space;\left(&space;\dfrac{\text{trace}(R)-1}{2}\right)&space;\&space;\&space;\Leftrightarrow&space;\theta&space;\in&space;\left[0,&space;\&space;\pi\right]" title="\theta = \arccos \left( \dfrac{\text{trace}(R)-1}{2}\right) \ \ \Leftrightarrow \theta \in \left[0, \ \pi\right]" /></a></p>

As we can see, the value of ```theta``` can jump from one value to another depending of the result of ```arcsin``` or ```arccos```.
If the frame rotates with constant angular velocity ```w```, the value of ```theta``` would be [monotonic][monotoniclink] (that means, it only increases or it only decreases), but computing using the rotation matrix ```R``` it will often reset.






[rotationmatrixlink]: https://en.wikipedia.org/w/index.php?title=Rotation_matrix&oldid=1045754338
[monotoniclink]: https://en.wikipedia.org/w/index.php?title=Monotonic_function&oldid=1050735361