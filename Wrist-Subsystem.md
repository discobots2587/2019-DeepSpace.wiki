# Wrist Subsystem
The "Wrist" subsystem will contain all components and functionality for controlling the joint that the "CargoIntake" subsystem (and possibly the secondary Hatch Intake subsystem) is connected to. This is placed on the "front" of the robot.

Example command-based, motion magic subsystem control using Y-axis (manual) and Dpad (presets) OI with Limit Switch and Quadrature Encoder:
* https://github.com/TripleHelixProgramming/PowerUp/blob/master/src/org/usfirst/frc/team2363/robot/subsystems/Elevator.java
* https://github.com/TripleHelixProgramming/PowerUp/tree/master/src/org/usfirst/frc/team2363/robot/commands/elevator

CAD images (must have access to Discobots Slack channel):
* [Wrist Down CAD (overview - down)](https://files.slack.com/files-pri/T2QQQEVJ8-FFSNAM0F9/image.png)
* [Wrist Upright CAD (closeup)](https://files.slack.com/files-pri/T2QQQEVJ8-FFWAPLZHS/image.png)
* [Wrist Upright & Elevator extended CAD (overview - upright)](https://files.slack.com/files-pri/T2QQQEVJ8-FFVUMSBS4/image.png)

## HW Design and Requirements
1. 1 motor to control the wrist from the "Down" to the "Upright" position. TalonSRX will be used to control this.
2. 1 quadrature magnetic encoder will be used to control the wrist via TalonSRX's internal PID controller
3. There will be physical backstops (not designed in CAD yet), which stops the wrist from moving past horizontal ("Down") and from moving past vertical ("Upright"). A limit switch will likely be connected to each physical backstop.

## SW Design and Requirements
1. Manual control - The motor will be controlled on the operatorOI's Gamepad in the Y-axis or with the L/R triggers/bumpers
   * If the Y-axis is used, assume positive values will make the wrist go up (conversely for negative values) and a value of 0 (along with deadzone) will maintain the wrist position.
   * If the L/R tiggers/bumpers are used, L will make the wrist go down (negative) and R will make the wrist go up (positive)
   * We will eventually optimize the manual control with appropriate ramping function(s).
   * NOTE: sensors need to considered during manual control for slowing down towards the end positions and for stopping movement at the end positions
2. Motor Burnout Mitigation - Expect a limit switch to be attached to each physical backstop, which will turn off the motors (if they are running). NOTE: We may be able to also use an magnetic encoder to also turn off the motors and use limit switches as 2nd failsafe?
3. SW Presets/Maintaining Wrist position - via motion profiling/PID(F) control
   * The wrist will likely "droop" due to gravity. If so, we need use PID(F) control to maintain the wrist position despite gravity.
   * We will need to use Motion Magic or PID(F) to accurately and quickly move between "Down", "Upright", and likely other presets for scoring at the Cargo Ship or Rocket Ship.

Expect all "Wrist" functionality to be controlled by the operator's OI. Eventually, we will need to consider the optimal button placement relative to the other functions of the robot. 