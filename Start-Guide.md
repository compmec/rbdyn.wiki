To start, please see in the page [RBDyn problem][rbdynproblemlink] what kind of problem we treat.

To begin with, to describe many of the problems, we use three classes

```python
Variable
FrameReference
Object
```


So, to define a simple pendulum

```python
from matplotlib import pyplot as plt
from rbdyn import Variable, FrameReference, Object, Simulation

m = 1  # Pendulum's mass
a = 1  # Rope's lenght or radius
theta = Variable("theta")  # The angle
R0 = FrameReference()  # The Inertial Reference Frame
R1 = FrameReference(R0, rotation=(-pi/2 + theta, "z"))
R2 = FrameReference(R1, translation=(a, 0, 0))
ball = Object(R2, name="ball")  # We put the ball connected to the frame R2
ball.mass = m
E = ball.KineticEnergy(R0)  # We get the kinetic energy

theta0 = pi/3  # Initial position at t = 0
dtheta0 = 0  # Initial velocity at t = 0
Simulation.initialconditions = {theta: (theta0, dtheta0)}
Simulation.totaltime = 10  # We are going to simulate 10 seconds
Simulation.totalenergy = E
Simulation.run()

times = Simulation.results["time"]
thetas = Simulation.results[theta]
plt.plot(times, thetas)
plt.show()
```










[rbdynproblemlink]: https://github.com/compmec/rbdyn/wiki/RBDyn-problem