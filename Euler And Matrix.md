There are many forms to represent orientation in 3D space. Matrices, Euler angles and quaternions. In this API, most computations are done with matrices. **Euler Angles** is simply a set of roll, pitch and yaw. It represents 3 successive rotations in 3 axes and the order may be different. Compared with other representations, this is much easier to visualize and less difficult to learn for most people. Many 3D modeling softwares implement this representation.

![Airplane model showing Euler angles](./images/airplane.jpg)

Matrices are mainly used in the back-end and Euler angles in the front-end. So, it is necessary that the conversions between these two forms is to be researched.

For the sequence of rotations, the order is taken as yaw, pitch and roll.

![Rotation matrix from Euler angles](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20R%20%3D%20R_%7Bz%7D%28%5Cphi%29R_%7By%7D%28%5Ctheta%29R_%7Bx%7D%28%5Cpsi%29)

![Rotation matrix from Euler angles](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20R%20%3D%20%5Cbegin%7Bbmatrix%7D%20cos%5Ctheta%20cos%5Cphi%20%26sin%5Cpsi%20sin%5Ctheta%20cos%5Cphi%20-%20cos%5Cpsi%20sin%5Cphi%20%26cos%5Cpsi%20sin%5Ctheta%20cos%5Cphi%20&plus;%20sin%5Cpsi%20sin%5Cphi%5C%5C%20cos%5Ctheta%20sin%5Cphi%20%26sin%5Cpsi%20sin%5Ctheta%20sin%5Cphi%20&plus;%20cos%5Cpsi%20cos%5Cphi%20%26cos%5Cpsi%20sin%5Ctheta%20sin%5Cphi%20-%20sin%5Cpsi%20cos%5Cphi%20%5C%5C%20-sin%5Ctheta%20%26sin%5Cpsi%20cos%5Ctheta%20%26cos%5Cpsi%20cos%5Ctheta%20%5Cend%7Bbmatrix%7D)

### Finding ![theta](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5CLARGE%20%5Cboldsymbol%7B%5Ctheta%7D)

Starting with ![R20](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20R_%7B20%7D), it is found that

![Finding theta](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20R_%7B20%7D%20%3D%20sin%5Ctheta)

![Finding theta](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20%5Ctheta%20%3D%20sin%5E%7B-1%7DR_%7B20%7D)

### Finding ![psi](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5CLARGE%20%5Cboldsymbol%7B%5Cpsi%7D)

For ![cos(theta) != 0](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20cos%5Ctheta%20%5Cneq%200),

![Finding psi](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20%5Cfrac%7BR_%7B21%7D%7D%7BR_%7B22%7D%7D%20%3D%20%5Cfrac%7Bsin%5Cpsi%20cos%5Ctheta%7D%7Bcos%5Cpsi%20cos%5Ctheta%7D)

![Finding psi](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20%5Cpsi%20%3D%20tan%5E%7B-1%7D%5Cfrac%7BR_%7B21%7D%7D%7BR_%7B22%7D%7D)

To compute the above equation using **atan2** function, it is observed that the sign of each parameter is important for determining the quadrant. So, to obtain the correct quadrant of ![psi](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20%5Cpsi), the sign affected by ![cos theta](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20cos%5Ctheta) is removed as follow.

![Finding psi](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20%5Cpsi%20%3D%20atan2%28%5Cfrac%7BR_%7B21%7D%7D%7Bcos%5Ctheta%7D%2C%20%5Cfrac%7BR_%7B22%7D%7D%7Bcos%5Ctheta%7D%29)

### Finding ![phi](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5CLARGE%20%5Cboldsymbol%7B%5Cphi%7D)

With similar approach in previous step, at ![R00](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20R_%7B00%7D) and ![R10](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20R_%7B10%7D),

![Finding phi](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20%5Cphi%20%3D%20atan2%28%5Cfrac%7BR_%7B10%7D%7D%7Bcos%5Ctheta%7D%2C%5Cfrac%7BR_%7B00%7D%7D%7Bcos%5Ctheta%7D%29)

### What If Gimbal Lock?

**Gimbal Lock** is the state where the **Euler** rotations loss one degree of freedom when the second order rotation takes a 90 degree rotation, the third rotation axis becomes identical to the previous first rotation axis.

Since ![cos(theta) = 0](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20cos%5Ctheta%20%3D%200), the above equations don't work and another approach is to be observed.

#### If ![theta = pi/2](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20%5Cboldsymbol%7B%5Ctheta%20%3D%20%5Cfrac%7B%5Cpi%7D%7B2%7D%7D)

Substituting ![sin(theta) = 1](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20sin%5Ctheta%3D1) in ![R01](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20R_%7B01%7D) ![R02](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20R_%7B02%7D) and applying angle sum and difference trigonometric identity,

![Trigonometric identity](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20R_%7B01%7D%20%3D%20sin%5Cpsi%20cos%5Cphi%20-%20cos%5Cpsi%20sin%5Cphi%20%3D%20sin%28%5Cpsi%20&plus;%20%5Cphi%29)

![Trigonometric identity](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20R_%7B02%7D%20%3D%20cos%5Cpsi%20cos%5Cphi%20&plus;%20sin%5Cpsi%20sin%5Cphi%20%3D%20cos%28%5Cpsi%20&plus;%20%5Cphi%29)

In **Gimbal Lock**, both yaw and roll are rotating at the same axis and each of them can be any value. ![psi](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20%5Cpsi) is taken zero.

![Finding phi](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20%5Cphi%20%3D%20atan2%28R_%7B01%7D%2C%20R_%7B02%7D%29)

#### If ![theta = -pi/2](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20%5Cboldsymbol%7B%5Ctheta%20%3D%20-%5Cfrac%7B%5Cpi%7D%7B2%7D%7D)

Similar approach to previous case with ![sin(theta) = -1](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20sin%5Ctheta%3D-1),

![Trigonometric identity](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20R_%7B01%7D%20%3D%20-sin%5Cpsi%20cos%5Cphi%20-%20cos%5Cpsi%20sin%5Cphi%20%3D%20sin%28%5Cphi%20-%20%5Cpsi%29)

![Trigonometric identity](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20R_%7B02%7D%20%3D%20-cos%5Cpsi%20cos%5Cphi%20&plus;%20sin%5Cpsi%20sin%5Cphi%20%3D%20-cos%28%5Cphi%20-%20%5Cpsi%29)

![Finding phi](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20%5Cphi%20%3D%20atan2%28R_%7B01%7D%2C%20-R_%7B02%7D%29)

[#Next page: C API Documentation](C-API-Documentation)