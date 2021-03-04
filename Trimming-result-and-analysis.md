# This page illustrates the trimming results and analysis
## Basic trimming

In basic trimming, we don't consider the propeller and any other redundant control variables. The trimmed variables are:
- $\theta_0$
- $\theta_{diff}$
- $\theta_{1c}$ : longitidunal cyclic pitch
- $\theta_{1s}$ : lateral cyclic pitch
- $\theta$
- $\phi$
- $v_{i1}$
- $v_{i2}$

Eight equations are used, among which 3 are force equilibrium, 3 are moment equilibrium, other 2 are for induced velocity calculation.
The Algorithm used to solve the problem is the Levenberg-Marquardt algorithm. (A variation of gradient descent)

Without the propeller, the CCH is nothing but a classical helicopter. So we can predict that the flight envelope cannot be too large. Although CCH can reach the speed of 150 m/s, considering the mathematical model is the modification based on the conventional helicopter, I finally limit the maximum trimming speed to 130 m/s. Actually, if one continues to trim beyond 130 m/s, the solution is going to be unrealistic, for instance, a cyclic pitch of 90 degrees, implicating that the linear aerodynamic model is not valid, so the solution is also meaningless. 

**Trimmed control variables:**
![U-control](https://tva1.sinaimg.cn/large/e6c9d24ely1go7u4ifut1j21g20t0mys.jpg)
<img src="https://tva1.sinaimg.cn/large/e6c9d24ely1go7u4ifut1j21g20t0mys.jpg" style="zoom:50%" />

The red dash line is for a speed of 100m/s, which is the maximum speed for classical helicopters. Note that there is a slight decrease of the collective pitch as the speed increases from 0 to 50m/s, due to the forward flight velocity increase the relative speed of the advanced blade.  After 50 m/s, the rotor needs more thrust to provide the X direction forces for forwarding flight. Still, at the maximum speed of 130 m/s, the collective pitch is about 27 degrees. Technically speaking, linear aerodynamic modeling is not valid. Here 100 m/s limitation is like a model separation point, before which the model provides a high fidelity. We can find out that in the latter section after we add the propeller, the solution can be limited to a well-considered range where the linearization method works.

Lateral cyclic pitch is in a small range of variation, however, longitudinal cyclic pitch gradually increases to resist the longitudinal flapping and forces the rotor plane to turn forward to provide forwarding flight power.

The value of differential cyclic pitch mainly due to the different induced velocities of the upper rotor and lower rotor. At high speed, differential pitch converges to 0 so the corresponding induced velocity tends to be the same. This can be verified by the figure of induced velocity:

![U-v0](https://tva1.sinaimg.cn/large/008eGmZEly1go7vagtnydj30v40nc3z7.jpg)

Compared to the results in[], the above results show good consistency. 

**Trimmed state variables:**
![U-theta-phi](https://tva1.sinaimg.cn/large/008eGmZEly1go7uukerqnj31k20tet9x.jpg)

The results show good consistency with real-life situations. The helicopter tends to be 'nose down' as it accelerates. The roll angle shows a little variation (within 1 degree) because CCH has no tail rotor so little side force. 

**Trimmed required power:**
![U-power](https://tva1.sinaimg.cn/large/008eGmZEly1go7v07jvhsj313v0u0t9z.jpg)

Maybe the most important thing about the global performance of trimmed states is the required power. This figure illustrates a good tendency of the power required for different flight speeds. The helicopter needs more power to hover than forwarding flight(>0 - 60m/s) because when in hover states, the rotor needs more power to accelerate the flow, while in forwarding flight, more inflow is produced by the wind so the rotor needs to accelerate less flow. In other words, the induced velocity decreases as the speed increase. 

At high speed, the required power increases and this is mainly due to the resistance proportional to the square of the velocity, as well as the retreating blade stalls so more power and collective pitch are needed for the advancing blade.