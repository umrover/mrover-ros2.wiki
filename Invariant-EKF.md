# Overview: Extended Kalman Filter

![kalman-filters](https://github.com/user-attachments/assets/5ca4b400-f543-476f-bfe2-b379f7876e5a)

Please read over the Kalman Filter and Sensor Fusion section of the [Localization](Localization) page and view the additional resources before starting here. The Extended Kalman Filter (EKF) is a version of the Kalman filter adapted for nonlinear systems, and is the standard used in navigation systems today. Instead of representing process dynamics through a constant matrix, which is only suitable for linear processes, the EKF uses the Jacobian of the process dynamics model evaluated at the current state. Doing so provides a local linear approximation for an otherwise nonlinear process. This approximation is then used in the regular Kalman filter as matrix $A$. You can think of this as similar to a tangent line approximation you may have done in calculus.

Highly recommend checking out these resources to gain a deeper understanding of how the EKF works:
 * the EKF equations can be found here: https://en.wikipedia.org/wiki/Extended_Kalman_filter