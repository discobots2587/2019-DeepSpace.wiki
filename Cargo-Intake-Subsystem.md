# Cargo Intake Subsystem
The "CargoIntake" subsystem will contain all components and functionality for controlling and scoring the cargo. This is placed on the "front" of the robot.

CAD images (must have access to Discobots Slack channel):
* [Cargo Intake Down CAD (overview - down)](https://files.slack.com/files-pri/T2QQQEVJ8-FFSNAM0F9/image.png)
* [Cargo Intake Upright CAD (overview - upright w/ cargo in possession)](https://files.slack.com/files-pri/T2QQQEVJ8-FFRHA7R7D/image.png)
* [Cargo Intake Rollers CAD (motor)](https://files.slack.com/files-pri/T2QQQEVJ8-FFRHAVBCK/image.png)

## Design and Requirements
The "Cargo Intake" subsystem consists of 2 primary functionalities:
1. 1 motor to control the intake rollers to obtain and eject the cargo. There will be a physical backstop (not designed in CAD yet), which stops the cargo from moving further upon possession. Expect a limit switch to be attached to the physical backstop, which will turn off the motors (if they are running) when the cargo is detected to be "possessed".
2. 1 motor to control the arm from the "Down" to the "Upright" position. There will be physical backstops (not designed in CAD yet), which stops the arm from moving past horizontal ("Down") and from moving past vertical ("Upright"). Expect a limit switch to be attached to each physical backstop, which will turn off the motors (if they are running). This motor will be controlled on the operatorOI's Gamepad in the Y-axis and limit switches need to considered during manual control. Assume positive values will make the arm go up (conversely for negative values) and a value of 0 (along with deadzone) will maintain the arm position. An encoder will be attached to the motor for PID control/motion profiling.
   * For now it's okay to assume the arm won't "droop" due to gravity. Eventually, we need use PID control to maintain the arm position despite gravity.
   * We will eventually optimize the manual control with appropriate ramping function(s).
   * We will eventually use PID to accurately move between "Down", "Upright", and likely other presets for scoring at the Cargo Ship or Rocket Ship.

Expect all "Cargo Intake" functionality to be controlled by the operator's OI. Eventually, we will need to consider the optimal button placement relative to the other functions of the robot. 