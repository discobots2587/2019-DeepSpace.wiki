# PIDF Control
PIDF stands for Proportional-Integral-Derivative-Feedforward, and a PIDF controller is a closed-loop control system to move a system to a setpoint. It takes a sensor value as an input and performs four different operations to calculate an output.
* Proportional - the error (difference between current value and setpoint) is multiplied by a constant **kP**.
* Integral - the error is summed (basically an integral) over time and multiplied by a constant **kI**.
* Derivative - the rate of change of error (derivative, usually represented as difference between current error and last error) is multiplied by a constant **kD**.
* Feedforward - the setpoint value times a constant **kF**. It is not always necessary for position control, but is common in velocity control.  
  
The output is calculated as the sum of each of the terms:  
`output = error * kP + integral * kI + derivative * kD + setpoint * kF`
  
More info about PID loops can be found at these links:  
* https://www.csimn.com/CSI_pages/PIDforDummies.html
* https://www.youtube.com/watch?v=UR0hOmjaHp0  
