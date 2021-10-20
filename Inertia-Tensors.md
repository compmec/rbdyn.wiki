# Tensor inertia

There's a Wikipedia page that explains the [Moment of inertia][momentofinertialink] very well.
For a more precise definition, go there.
Here we get only some of the concepts using tensorial notation

## Definition

If we have a point in the space, with mass ```m``` at position ```p = (x, y, z)``` the **inertia tensor** ```II``` is given by

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\mathbb{II}&space;=&space;m&space;\cdot&space;\begin{bmatrix}&space;y^2&space;&plus;&space;z^2&space;&&space;-xy&space;&&space;-xz&space;\\&space;-xy&space;&&space;x^2&space;&plus;&space;z^2&space;&&space;-yz&space;\\&space;-xz&space;&&space;-yz&space;&&space;x^2&space;&plus;&space;y^2&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\mathbb{II}&space;=&space;m&space;\cdot&space;\begin{bmatrix}&space;y^2&space;&plus;&space;z^2&space;&&space;-xy&space;&&space;-xz&space;\\&space;-xy&space;&&space;x^2&space;&plus;&space;z^2&space;&&space;-yz&space;\\&space;-xz&space;&&space;-yz&space;&&space;x^2&space;&plus;&space;y^2&space;\end{bmatrix}" title="\mathbb{II} = m \cdot \begin{bmatrix} y^2 + z^2 & -xy & -xz \\ -xy & x^2 + z^2 & -yz \\ -xz & -yz & x^2 + y^2 \end{bmatrix}" /></a>
</p>

Now we call the **kinematic inertia tensor** ```IIk``` when we divide the inertia tensor by the mass

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\mathbb{II}_{k}&space;=&space;\begin{bmatrix}&space;y^2&space;&plus;&space;z^2&space;&&space;-xy&space;&&space;-xz&space;\\&space;-xy&space;&&space;x^2&space;&plus;&space;z^2&space;&&space;-yz&space;\\&space;-xz&space;&&space;-yz&space;&&space;x^2&space;&plus;&space;y^2&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\mathbb{II}_{k}&space;=&space;\begin{bmatrix}&space;y^2&space;&plus;&space;z^2&space;&&space;-xy&space;&&space;-xz&space;\\&space;-xy&space;&&space;x^2&space;&plus;&space;z^2&space;&&space;-yz&space;\\&space;-xz&space;&&space;-yz&space;&&space;x^2&space;&plus;&space;y^2&space;\end{bmatrix}" title="\mathbb{II}_{k} = \begin{bmatrix} y^2 + z^2 & -xy & -xz \\ -xy & x^2 + z^2 & -yz \\ -xz & -yz & x^2 + y^2 \end{bmatrix}" /></a>
</p>
<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\mathbb{II}_{k}&space;=&space;(x^2&plus;y^2&plus;z^2)&space;\cdot&space;\begin{bmatrix}&space;1&space;&&space;0&space;&&space;0&space;\\&space;0&space;&&space;1&space;&&space;0&space;\\&space;0&space;&&space;0&space;&&space;1&space;\end{bmatrix}&space;-&space;\begin{bmatrix}&space;x^2&space;&&space;xy&space;&&space;xz&space;\\&space;xy&space;&&space;y^2&space;&&space;yz&space;\\&space;xz&space;&&space;yz&space;&&space;z^2&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\mathbb{II}_{k}&space;=&space;(x^2&plus;y^2&plus;z^2)&space;\cdot&space;\begin{bmatrix}&space;1&space;&&space;0&space;&&space;0&space;\\&space;0&space;&&space;1&space;&&space;0&space;\\&space;0&space;&&space;0&space;&&space;1&space;\end{bmatrix}&space;-&space;\begin{bmatrix}&space;x^2&space;&&space;xy&space;&&space;xz&space;\\&space;xy&space;&&space;y^2&space;&&space;yz&space;\\&space;xz&space;&&space;yz&space;&&space;z^2&space;\end{bmatrix}" title="\mathbb{II}_{k} = (x^2+y^2+z^2) \cdot \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} - \begin{bmatrix} x^2 & xy & xz \\ xy & y^2 & yz \\ xz & yz & z^2 \end{bmatrix}" /></a>
</p>

A better way to write them is using the tensorial notation and get:

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\mathbb{II}_{k}&space;=&space;\vec{p}&space;\circ&space;\vec{p}&space;\&space;\cdot&space;\bold{I}&space;-&space;\vec{p}&space;\otimes&space;\vec{p}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\mathbb{II}_{k}&space;=&space;\vec{p}&space;\circ&space;\vec{p}&space;\&space;\cdot&space;\bold{I}&space;-&space;\vec{p}&space;\otimes&space;\vec{p}" title="\mathbb{II}_{k} = \vec{p} \circ \vec{p} \ \cdot \bold{I} - \vec{p} \otimes \vec{p}" /></a>
</p>

## Tensor for any object

If we have not only one point but a complete domain we have the inertia tensor ```II``` like

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\mathbb{II}&space;=&space;\int&space;\left(&space;\vec{p}&space;\circ&space;\vec{p}&space;\&space;\cdot&space;\bold{I}&space;-&space;\vec{p}&space;\otimes&space;\vec{p}&space;\right)&space;dm&space;=&space;\int_{\Omega}&space;\rho&space;\left(&space;\vec{p}&space;\circ&space;\vec{p}&space;\&space;\cdot&space;\bold{I}&space;-&space;\vec{p}&space;\otimes&space;\vec{p}&space;\right)&space;dV" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\mathbb{II}&space;=&space;\int&space;\left(&space;\vec{p}&space;\circ&space;\vec{p}&space;\&space;\cdot&space;\bold{I}&space;-&space;\vec{p}&space;\otimes&space;\vec{p}&space;\right)&space;dm&space;=&space;\int_{\Omega}&space;\rho&space;\left(&space;\vec{p}&space;\circ&space;\vec{p}&space;\&space;\cdot&space;\bold{I}&space;-&space;\vec{p}&space;\otimes&space;\vec{p}&space;\right)&space;dV" title="\mathbb{II} = \int \left( \vec{p} \circ \vec{p} \ \cdot \bold{I} - \vec{p} \otimes \vec{p} \right) dm = \int_{\Omega} \rho \left( \vec{p} \circ \vec{p} \ \cdot \bold{I} - \vec{p} \otimes \vec{p} \right) dV" /></a> 
</p>

And as consequence, we have the ```IIk``` defined by

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\mathbb{II}_{k}&space;=&space;\dfrac{1}{\int_{\Omega}&space;\rho&space;\&space;dV}&space;\int_{\Omega}&space;\rho&space;\left(&space;\vec{p}&space;\circ&space;\vec{p}&space;\&space;\cdot&space;\bold{I}&space;-&space;\vec{p}&space;\otimes&space;\vec{p}&space;\right)&space;dV" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\mathbb{II}_{k}&space;=&space;\dfrac{1}{\int_{\Omega}&space;\rho&space;\&space;dV}&space;\int_{\Omega}&space;\rho&space;\left(&space;\vec{p}&space;\circ&space;\vec{p}&space;\&space;\cdot&space;\bold{I}&space;-&space;\vec{p}&space;\otimes&space;\vec{p}&space;\right)&space;dV" title="\mathbb{II}_{k} = \dfrac{1}{\int_{\Omega} \rho \ dV} \int_{\Omega} \rho \left( \vec{p} \circ \vec{p} \ \cdot \bold{I} - \vec{p} \otimes \vec{p} \right) dV" /></a>
</p>

If the density of mass ```rho``` is constant we have only

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\mathbb{II}_{k}&space;=&space;\dfrac{1}{V}&space;\int_{\Omega}&space;\left(&space;\vec{p}&space;\circ&space;\vec{p}&space;\&space;\cdot&space;\bold{I}&space;-&space;\vec{p}&space;\otimes&space;\vec{p}&space;\right)&space;dV" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\mathbb{II}_{k}&space;=&space;\dfrac{1}{V}&space;\int_{\Omega}&space;\left(&space;\vec{p}&space;\circ&space;\vec{p}&space;\&space;\cdot&space;\bold{I}&space;-&space;\vec{p}&space;\otimes&space;\vec{p}&space;\right)&space;dV" title="\mathbb{II}_{k} = \dfrac{1}{V} \int_{\Omega} \left( \vec{p} \circ \vec{p} \ \cdot \bold{I} - \vec{p} \otimes \vec{p} \right) dV" /></a>
</p>

## Exemples of inertia tensor with constant density

#### Bar

For a bar with length ```L```, centered in the middle and its axis in the ```x``` direction

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\mathbb{II}_{k}&space;=&space;\dfrac{L^2}{12}&space;\begin{bmatrix}&space;0&space;&&space;0&space;&&space;0&space;\\&space;0&space;&&space;1&space;&&space;0&space;\\&space;0&space;&&space;0&space;&&space;1&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\mathbb{II}_{k}&space;=&space;\dfrac{L^2}{12}&space;\begin{bmatrix}&space;0&space;&&space;0&space;&&space;0&space;\\&space;0&space;&&space;1&space;&&space;0&space;\\&space;0&space;&&space;0&space;&&space;1&space;\end{bmatrix}" title="\mathbb{II}_{k} = \dfrac{L^2}{12} \begin{bmatrix} 0 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}" /></a>
</p>

#### Disk

For a disk of radius ```R``` and its axis in the ```z``` direction

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\mathbb{II}_{k}&space;=&space;\dfrac{R^2}{4}&space;\begin{bmatrix}&space;1&space;&&space;0&space;&&space;0&space;\\&space;0&space;&&space;1&space;&&space;0&space;\\&space;0&space;&&space;0&space;&&space;2&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\mathbb{II}_{k}&space;=&space;\dfrac{R^2}{4}&space;\begin{bmatrix}&space;1&space;&&space;0&space;&&space;0&space;\\&space;0&space;&&space;1&space;&&space;0&space;\\&space;0&space;&&space;0&space;&&space;2&space;\end{bmatrix}" title="\mathbb{II}_{k} = \dfrac{R^2}{4} \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 2 \end{bmatrix}" /></a>
</p>

#### Ring

For a ring of radius ```R``` and its axis in the ```z``` direction

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\mathbb{II}_{k}&space;=&space;\dfrac{R^2}{2}&space;\begin{bmatrix}&space;1&space;&&space;0&space;&&space;0&space;\\&space;0&space;&&space;1&space;&&space;0&space;\\&space;0&space;&&space;0&space;&&space;2&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\mathbb{II}_{k}&space;=&space;\dfrac{R^2}{2}&space;\begin{bmatrix}&space;1&space;&&space;0&space;&&space;0&space;\\&space;0&space;&&space;1&space;&&space;0&space;\\&space;0&space;&&space;0&space;&&space;2&space;\end{bmatrix}" title="\mathbb{II}_{k} = \dfrac{R^2}{2} \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 2 \end{bmatrix}" /></a>
</p>

#### Solid cylinder

For a cylinder of radius ```R``` and height ```h```  centered in the origin, with axis in ```z``` direction

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\mathbb{II}_{k}&space;=&space;\dfrac{1}{12}&space;\begin{bmatrix}&space;3R^2&space;&plus;h^2&space;&&space;0&space;&&space;0&space;\\&space;0&space;&&space;3R^2&plus;h^2&space;&&space;0&space;\\&space;0&space;&&space;0&space;&&space;6R^2&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\mathbb{II}_{k}&space;=&space;\dfrac{1}{12}&space;\begin{bmatrix}&space;3R^2&space;&plus;h^2&space;&&space;0&space;&&space;0&space;\\&space;0&space;&&space;3R^2&plus;h^2&space;&&space;0&space;\\&space;0&space;&&space;0&space;&&space;6R^2&space;\end{bmatrix}" title="\mathbb{II}_{k} = \dfrac{1}{12} \begin{bmatrix} 3R^2 +h^2 & 0 & 0 \\ 0 & 3R^2+h^2 & 0 \\ 0 & 0 & 6R^2 \end{bmatrix}" /></a>
</p>

#### hollowed cylinder

For a hollowed cylinder with internal radius ```Ri```, external radius ```Re```, height ```h``` with axis in ```z``` direction

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\mathbb{II}_{k}&space;=&space;\dfrac{1}{12}&space;\begin{bmatrix}&space;3(R_i^2&plus;R_{e}^2)&space;&plus;h^2&space;&&space;0&space;&&space;0&space;\\&space;0&space;&&space;3(R_i^2&plus;R_{e}^2)&plus;h^2&space;&&space;0&space;\\&space;0&space;&&space;0&space;&&space;6(R_i^2&plus;R_{e}^2)&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\mathbb{II}_{k}&space;=&space;\dfrac{1}{12}&space;\begin{bmatrix}&space;3(R_i^2&plus;R_{e}^2)&space;&plus;h^2&space;&&space;0&space;&&space;0&space;\\&space;0&space;&&space;3(R_i^2&plus;R_{e}^2)&plus;h^2&space;&&space;0&space;\\&space;0&space;&&space;0&space;&&space;6(R_i^2&plus;R_{e}^2)&space;\end{bmatrix}" title="\mathbb{II}_{k} = \dfrac{1}{12} \begin{bmatrix} 3(R_i^2+R_{e}^2) +h^2 & 0 & 0 \\ 0 & 3(R_i^2+R_{e}^2)+h^2 & 0 \\ 0 & 0 & 6(R_i^2+R_{e}^2) \end{bmatrix}" /></a>
</p>

The bar, disk, ring and solid cylinder are specific cases of the hollowed cylinder with different values of ```Ri```, ```Re``` and ```h```

#### Solid sphere

A solid sphere of radius ```R``` centered in the origin

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\mathbb{II}_{k}&space;=&space;\dfrac{2}{5}&space;\begin{bmatrix}&space;1&space;&&space;0&space;&&space;0&space;\\&space;0&space;&&space;1&space;&&space;0&space;\\&space;0&space;&&space;0&space;&&space;1&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\mathbb{II}_{k}&space;=&space;\dfrac{2}{5}&space;\begin{bmatrix}&space;1&space;&&space;0&space;&&space;0&space;\\&space;0&space;&&space;1&space;&&space;0&space;\\&space;0&space;&&space;0&space;&&space;1&space;\end{bmatrix}" title="\mathbb{II}_{k} = \dfrac{2}{5} \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}" /></a>
</p>


#### Hollowed sphere

A hollowed sphere of internal radius ```Ri``` and external radius ```Re``` centered in the origin

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\mathbb{II}_{k}&space;=&space;\dfrac{2}{5}&space;\cdot&space;\dfrac{R_e^5-R_i^5}{R_e^3&space;-&space;R_e^3}&space;\begin{bmatrix}&space;1&space;&&space;0&space;&&space;0&space;\\&space;0&space;&&space;1&space;&&space;0&space;\\&space;0&space;&&space;0&space;&&space;1&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\mathbb{II}_{k}&space;=&space;\dfrac{2}{5}&space;\cdot&space;\dfrac{R_e^5-R_i^5}{R_e^3&space;-&space;R_e^3}&space;\begin{bmatrix}&space;1&space;&&space;0&space;&&space;0&space;\\&space;0&space;&&space;1&space;&&space;0&space;\\&space;0&space;&&space;0&space;&&space;1&space;\end{bmatrix}" title="\mathbb{II}_{k} = \dfrac{2}{5} \cdot \dfrac{R_e^5-R_i^5}{R_e^3 - R_e^3} \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}" /></a>
</p>

#### Retangular plate

A planar plate of size ```a``` in the direction ```x```, size ```b``` in the direction ```y``` and size ```c``` in direction ```z```, with its center in the origin

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\mathbb{II}_{k}&space;=&space;\dfrac{1}{12}&space;\begin{bmatrix}&space;b^2&space;&plus;&space;c^2&space;&&space;0&space;&&space;0&space;\\&space;0&space;&&space;a^2&space;&plus;&space;c^2&space;&&space;0&space;\\&space;0&space;&&space;0&space;&&space;a^2&space;&plus;&space;b^2&space;\end{bmatrix}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\mathbb{II}_{k}&space;=&space;\dfrac{1}{12}&space;\begin{bmatrix}&space;b^2&space;&plus;&space;c^2&space;&&space;0&space;&&space;0&space;\\&space;0&space;&&space;a^2&space;&plus;&space;c^2&space;&&space;0&space;\\&space;0&space;&&space;0&space;&&space;a^2&space;&plus;&space;b^2&space;\end{bmatrix}" title="\mathbb{II}_{k} = \dfrac{1}{12} \begin{bmatrix} b^2 + c^2 & 0 & 0 \\ 0 & a^2 + c^2 & 0 \\ 0 & 0 & a^2 + b^2 \end{bmatrix}" /></a>
</p>


## Parallel axis theorem

If we have a kinematic inertia tensor ```IIk``` in the referential frame ```1``` translated by the vector ```c``` relation to the referential ```0```, using the [parallel axis theorem][paralleltheoremlink] the kinematic inertia tensor in the referential frame ```0``` will is

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;^{0}\mathbb{II}_{k}&space;=&space;\&space;^{1}\mathbb{II}_{k}&space;&plus;&space;\vec{c}&space;\circ&space;\vec{c}&space;\cdot&space;\bold{I}&space;-&space;\vec{c}&space;\otimes&space;\vec{c}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;^{0}\mathbb{II}_{k}&space;=&space;\&space;^{1}\mathbb{II}_{k}&space;&plus;&space;\vec{c}&space;\circ&space;\vec{c}&space;\cdot&space;\bold{I}&space;-&space;\vec{c}&space;\otimes&space;\vec{c}" title="^{0}\mathbb{II}_{k} = \ ^{1}\mathbb{II}_{k} + \vec{c} \circ \vec{c} \cdot \bold{I} - \vec{c} \otimes \vec{c}" /></a>
</p>

And if we have a referential rotation of an angle ```theta``` in the direction of the unit vector ```u``` we will have

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;^{0}\mathbb{II}_{k}&space;=&space;\bold{R}_{01}\circ&space;\&space;^{1}\mathbb{II}_{k}&space;\circ&space;\bold{R}_{01}^T" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;^{0}\mathbb{II}_{k}&space;=&space;\bold{R}_{01}\circ&space;\&space;^{1}\mathbb{II}_{k}&space;\circ&space;\bold{R}_{01}^T" title="^{0}\mathbb{II}_{k} = \bold{R}_{01}\circ \ ^{1}\mathbb{II}_{k} \circ \bold{R}_{01}^T" /></a>
</p>

Where ```R01``` is the [rotation matrix][rotationmatrixlink] and it's defined for any ```u```

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\bg_white&space;\bold{R}_{01}&space;=&space;\bold{I}&space;\cdot&space;\cos&space;\theta&space;&plus;&space;\left[\bold{u}\right]_{\times}&space;\cdot&space;\sin&space;\theta&space;&plus;&space;(1-\cos&space;\theta)&space;\cdot&space;\vec{u}&space;\otimes&space;\vec{u}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{120}&space;\bg_white&space;\bold{R}_{01}&space;=&space;\bold{I}&space;\cdot&space;\cos&space;\theta&space;&plus;&space;\left[\bold{u}\right]_{\times}&space;\cdot&space;\sin&space;\theta&space;&plus;&space;(1-\cos&space;\theta)&space;\cdot&space;\vec{u}&space;\otimes&space;\vec{u}" title="\bold{R}_{01} = \bold{I} \cdot \cos \theta + \left[\bold{u}\right]_{\times} \cdot \sin \theta + (1-\cos \theta) \cdot \vec{u} \otimes \vec{u}" /></a>
</p>

Once the tensor ```II``` is a [positive semi-definite matrix][positivesemidefinitelink], all of its ```eigenvalues``` are not negative.

## TODO

* Put the equations to get the center of mass using the inertia tensor
* Show the principal directions of a non-diagonal tensor
* Show that the minimal tensor inertia eigenvalues are gotten when the tensor is calculated in the center of mass




[momentofinertialink]: https://en.wikipedia.org/w/index.php?title=Moment_of_inertia&oldid=1049593379
[paralleltheoremlink]: https://en.wikipedia.org/w/index.php?title=Parallel_axis_theorem&oldid=1027622731
[rotationmatrixlink]: https://en.wikipedia.org/w/index.php?title=Rotation_matrix&oldid=1045754338
[positivesemidefinitelink]: https://en.wikipedia.org/w/index.php?title=Definite_matrix&oldid=1046274473
