# This page illustrates the trimming results and analysis
## Basic trimming

Basic trimming means that we don't consider the propeller and any other redundant control variables. The trimmed variables are:
- $\theta_0$
- $\theta_{diff}$
- $\theta_{1c}$ : longitidunal cyclic pitch
- $\theta_{1s}$ : lateral cyclic pitch
- $\theta$
- $\phi$
- $v_{i1}$
- $v_{i2}$

Eight equations are used, among which 3 are force equilibrium, 3 are moment equilibrium, other 2 are for induced velocity calculation.


Without the propeller, the CCH is nothing but a classical helicopter. So we can predict that the flight envelope cannot be too large. Although CCH can reach the speed of 150 m/s, considering the mathematical model is the modification based on the conventional helicopter, I finally limit the maximum trimming speed to 130 m/s. Actually, if one continues to trim beyond 130 m/s, the solution is going to be unrealistic, for instance, a cyclic pitch of 90 degrees, implicating that the linear aerodynamic model is not valid, so the solution is also meaningless. 

**Trimmed control variables:**
![U-control](https://tva1.sinaimg.cn/large/e6c9d24ely1go7u4ifut1j21g20t0mys.jpg)

The red dash line is for a speed of 100m/s, which is the maximum speed for the classical helicopters. Note that there is a slight decrease of the collective pitch as the speed increases from 0 to 50m/s, due to the forward flight velocity increase the relative speed of the advanced blade.  After 50 m/s, the rotor needs more thrust to provide the X direction forces for forwarding flight. Still, at the maximum speed of 130 m/s, the collective pitch is about 27 degrees. Technically speaking, linear aerodynamic modeling is not valid. Here 100 m/s limitation is like a model separation point, before which the model provides a high fidelity. We can find out that in the latter section after we add the propeller, the solution can be limited to a well-considered range where the linearization method works.

Lateral cyclic pitch is in a small range of variation, however, longitudinal cyclic pitch gradually increases to resist the longitudinal flapping and forces the rotor plane to turn forward to provide forwarding flight power.

The value of differential cyclic pitch mainly due to the different induced velocities of the upper rotor and lower rotor. At high speed, differential pitch converges to 0 so the corresponding induced velocity tends to be the same. This can be verified by the figure of induced velocity.