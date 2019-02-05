# Elevator Subsystem
The Elevator subsystem will contain all components and functionality for lifting and lowering Cargo. It will be on the back of the robot.

Example command-based, motion magic subsystem control using Y-axis (manual) and Dpad (presets) OI with Limit Switch and Quadrature Encoder:
* https://github.com/TripleHelixProgramming/PowerUp/blob/master/src/org/usfirst/frc/team2363/robot/subsystems/Elevator.java
* https://github.com/TripleHelixProgramming/PowerUp/tree/master/src/org/usfirst/frc/team2363/robot/commands/elevator


CAD Images:


## Potential Design and Requirements
* There will be at least one motor to power the elevator's movement. The movement will be directly vertical along a rail, lifting the entire Cargo Intake subsystem. 
* There may be several Hall effect sensors at preset points along the elevator rail in order to have present points to which to move. 
  * There may also be limit switches at the top and bottom to detect when the elevator must stop.  
  * Suggested presets: bottom, lower, upper, top

The Elevator could be controlled using the Operator's DPad, where pressing up goes to the next higher preset and pressing down goes to the next lower one. A check would be needed that doesn't allow the elevator to move past the highest and lowest presets.