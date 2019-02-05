# CargoIntake Subsystem
The "CargoIntake" subsystem will contain all components and functionality for controlling and scoring the cargo. This is placed on the "front" of the robot.

CAD images (must have access to Discobots Slack channel):
* [Cargo Intake Down CAD (overview - down)](https://files.slack.com/files-pri/T2QQQEVJ8-FFSNAM0F9/image.png)
* [Cargo Intake Upright CAD (overview - upright w/ cargo in possession)](https://files.slack.com/files-pri/T2QQQEVJ8-FFRHA7R7D/image.png)
* [Cargo Intake Rollers CAD (motor)](https://files.slack.com/files-pri/T2QQQEVJ8-FFRHAVBCK/image.png)

## HW Design and Requirements
1. 1 motor to control the intake rollers to obtain and eject the cargo. Use a TalonSRX for this.
2. There will be a physical backstop (not designed in CAD yet), which stops the cargo from moving further upon possession. Expect a limit switch/IR sensor to be attached to the physical backstop, which will turn off the motors (if they are running) when the cargo is detected to be "possessed".

## SW Design and Requirements
1. We want the ability to manually control the feed and ejection of cargo into our intake.
2. We eventually want to utilize sensors to stop feeding upon being possessed.

Expect all "CargoIntake" functionality to be controlled by the operator's OI. Eventually, we will need to consider the optimal button placement relative to the other functions of the robot. 