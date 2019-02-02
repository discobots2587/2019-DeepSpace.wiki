# Elevator Subsystem
The Elevator subsystem will contain all components and functionality for lifting and lowering Cargo. It will be on the back of the robot.

CAD Images:


## Potential Design and Requirements
* There will be at least one motor to power the elevator's movement. The movement will be directly vertical along a rail, lifting the entire Cargo Intake subsystem. 
* There may be several Hall effect sensors at preset points along the elevator rail in order to have present points to which to move. 
  * There may also be limit switches at the top and bottom to detect when the elevator must stop.  
  * Suggested presets: bottom, lower, upper, top

The Elevator could be controlled using the Operator's DPad, where pressing up goes to the next higher preset and pressing down goes to the next lower one. A check would be needed that doesn't allow the elevator to move past the highest and lowest presets.