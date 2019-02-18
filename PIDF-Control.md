# PIDF Control
PIDF stands for Proportional-Integral-Derivative-Feedforward, and a PIDF controller is a closed-loop control system to move a system to a setpoint. It takes a sensor value as an input and performs four different operations to calculate an output.
* Proportional - the error (difference between current value and setpoint) is multiplied by a constant **kP**.
* Integral - the error is summed (basically an integral) over time and multiplied by a constant **kI**.
* Derivative - the rate of change of error (derivative, usually represented as difference between current error and last error) is multiplied by a constant **kD**.
* Feedforward - the setpoint value times a constant **kF**. It is not usually necessary for position control, but is common in velocity control.  
  
The output is calculated as the sum of each of the terms:  
`output = error * kP + integral * kI + derivative * kD + setpoint * kF`
  
More info about PID loops can be found at these links:  
* https://docs.google.com/document/d/1D61dinGqP__CHzRfc9yNugnS9K-JTa395_r0qP7L5W8/edit?usp=sharing
* https://www.csimn.com/CSI_pages/PIDforDummies.html
* https://www.youtube.com/watch?v=UR0hOmjaHp0  
  
  
  
## Tuning
There are multiple methods for tuning PID that can be found online but there are two that should work for us.
### Method 1
1. Set all gains to 0.
2. Increase kP until there is some oscillation in the system.
3. Increase kD until the oscillation disappears and the system undershoots the setpoint.
4. Increase kI until the system reaches the setpoint.
### Method 2
1. Set all gains to 0.
2. Increase kP until there is oscillation in the system.
3. Increase kI until the oscillation disappears.
4. Increase kD so that the time to reach the setpoint is minimum (there will usually be some small amount of oscillation at this point).