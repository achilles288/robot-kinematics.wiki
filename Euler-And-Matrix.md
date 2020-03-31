There are many forms to represent orientation in 3D space. Matrices, Euler angles and quaternions. In this API, most computations are done with matrices. **Euler Angles** is simply a set of roll, pitch and yaw. It represents 3 successive rotations in 3 axes and the order may be different. Compared with other representations, this is much easier to visualize and less difficult to learn for most people. Many 3D modeling softwares implement this representation.

![Airplane model showing Euler angles](./images/airplane.jpg)

Matrices are mainly used in the back-end and Euler angles in the front-end. So, it is necessary that the conversions between these two forms is to be researched.

For the sequence of rotations, the order is taken as yaw, pitch and roll.

![Rotation matrix from Euler angles](latex/euler-transform.svg)

![Rotation matrix from Euler angles](latex/euler-transform-matrix.svg)

### Finding ![theta](latex/theta-h.svg)

Starting with ![R20](latex/r20.svg), it is found that

![Finding theta](latex/euler-theta-eq1.svg)

![Finding theta](latex/euler-theta-eq2.svg)

### Finding ![psi](latex/psi-h.svg)

For ![cos(theta) != 0](latex/cost-neq-0.svg),

![Finding psi](latex/euler-psi-eq1.svg)

![Finding psi](latex/euler-psi-eq2.svg)

To compute the above equation using **atan2** function, it is observed that the sign of each parameter is important for determining the quadrant. So, to obtain the correct quadrant of ![psi](latex/psi.svg), the sign affected by ![cos theta](latex/cost.svg) is removed as follow.

![Finding psi](latex/euler-psi-eq3.svg)

### Finding ![phi](latex/phi-h.svg)

With similar approach in previous step, at ![R00](latex/r00.svg) and ![R10](latex/r10.svg),

![Finding phi](latex/euler-phi-eq1.svg)

### What If Gimbal Lock?

**Gimbal Lock** is the state where the **Euler** rotations loss one degree of freedom. When the second order rotation takes a 90 degree rotation, the third rotation axis becomes identical to the previous first rotation axis.

Since ![cos(theta) = 0](latex/cost-eq-0.svg), the above equations don't work and another approach is to be observed.

#### If ![theta = pi/2](latex/t-eq-piby2-h.svg),

Substituting ![sin(theta) = 1](latex/sint-eq-1.svg) in ![R01](latex/r01.svg) ![R02](latex/r02.svg) and applying angle sum and difference trigonometric identity,

![Trigonometric identity](latex/euler-glock-eq1.svg)

![Trigonometric identity](latex/euler-glock-eq2.svg)

In **Gimbal Lock**, both yaw and roll are rotating at the same axis and one of them can be any value. Here, ![psi](latex/psi.svg) is taken zero.

![Finding phi](latex/euler-glock-eq3.svg)

#### If ![theta = -pi/2](latex/t-eq-mpiby2-h.svg),

Similar approach to previous case with ![sin(theta) = -1](latex/sint-eq-m1.svg),

![Trigonometric identity](latex/euler-glock-eq4.svg)

![Trigonometric identity](latex/euler-glock-eq5.svg)

![Finding phi](latex/euler-glock-eq6.svg)

[#Next page: C API Documentation](https://khantkyawkhaung.github.io/robot-kinematics/api/)