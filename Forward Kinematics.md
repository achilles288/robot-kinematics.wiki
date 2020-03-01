To calculate the position and orientation of an end-effector of a mechanism from  joint variables (eg: the angles rotated by each motor), forward kinematics is used.

![Kinematic links showing DH parameters](./images/DHParameter.png)

For each link, the transform of one joint to another is expressed in **DH** parameters. In this expression, the axis for joint variable (eg: motor shaft axis) is the **z-axis**. The **x-axis** is the head representing the orientation of the link.

![Transform matrix expression](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20T%20%3D%20%5Cbegin%7Bbmatrix%7D%20%26%20%26%20%26%20%5C%5C%20%26R%20%26%20%26T%20%5C%5C%20%26%20%26%20%26%20%5C%5C%200%20%260%20%260%20%261%20%5Cend%7Bbmatrix%7D)

In the computation of forward kinematics, successive multiplication of matrices are done and resultant matrices for each link is obtained. It is noted that the matrices here are partitioned into 2 parts, rotation and translation. For the resultant matrix, the rotation part is the orientation of the body and the translation part is the position vector of the body.

There are 4 parameters in **DH** each of which has its own transform operation.

![Translation by "d" parameter](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20T_%7Bd%7D%20%3D%20%5Cbegin%7Bbmatrix%7D%201%20%260%20%260%20%260%20%5C%5C%200%20%261%20%260%20%260%20%5C%5C%200%20%260%20%261%20%26d%20%5C%5C%200%20%260%20%260%20%261%20%5Cend%7Bbmatrix%7D)

Translation along the **z-axis**.

![Rotation by "theta" parameter](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20R_%7B%5Ctheta%20%7D%20%3D%20%5Cbegin%7Bbmatrix%7D%20cos%5Ctheta%20%26-sin%5Ctheta%20%260%20%260%20%5C%5C%20sin%5Ctheta%20%26cos%5Ctheta%20%260%20%260%20%5C%5C%200%20%260%20%261%20%260%20%5C%5C%200%20%260%20%260%20%261%20%5Cend%7Bbmatrix%7D)

Rotates about the **z-axis**, the rotor axis. The value is the **DH** parameter plus joint variable.

![Translation by "a" parameter](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20T_%7Ba%7D%20%3D%20%5Cbegin%7Bbmatrix%7D%201%20%260%20%260%20%26a%20%5C%5C%200%20%261%20%260%20%260%20%5C%5C%200%20%260%20%261%20%260%20%5C%5C%200%20%260%20%260%20%261%20%5Cend%7Bbmatrix%7D)

Translates along the rotated **x-axis**.

![Rotation by "alpha" parameter](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20R_%7B%5Calpha%7D%20%3D%20%5Cbegin%7Bbmatrix%7D%201%20%260%20%260%20%260%20%5C%5C%200%20%26cos%5Calpha%20%26-sin%5Calpha%20%260%20%5C%5C%200%20%26sin%5Calpha%20%26cos%5Calpha%20%260%20%5C%5C%200%20%260%20%260%20%261%20%5Cend%7Bbmatrix%7D)

Rotates the next joint's rotor axis about the **x-axis**.

Putting all these together,

![Transform matrix from all 4 DH parameters](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20T%20%3D%20T_%7Bd%7DR_%7B%5Ctheta%7DT_%7Ba%7DR_%7B%5Calpha%7D%20%3D%20%5Cbegin%7Bbmatrix%7D%20cos%5Ctheta%20%26-sin%5Ctheta%20cos%5Calpha%20%26sin%5Ctheta%20sin%5Calpha%20%26a.cos%5Ctheta%20%5C%5C%20sin%5Ctheta%20%26cos%5Ctheta%20cos%5Calpha%20%26-cos%5Ctheta%20sin%5Calpha%20%26a.sin%5Ctheta%20%5C%5C%200%26%20sin%5Calpha%26%20cos%5Calpha%20%26d%5C%5C%200%26%200%26%200%26%201%20%5Cend%7Bbmatrix%7D)

[#Next page: Euler And Matrix](Euler-And-Matrix)