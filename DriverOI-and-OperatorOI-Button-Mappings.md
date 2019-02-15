# DriverOI and OperatorOI Button Mappings
The goals are to optimize the mappings of various robot features for all subsystems:
* to simplify driving and operating the robot and
* to make it as comfortable as possible.

## DriverOI
The driver will the control the DriveTrain and USBCamera subsystems. Either the Xbox controller or Logitech controller will be used.

### Key Ideas
* Split-Arcade matches FPS controls
* Use L and R when it makes sense (turns)
* Use Buttons over DPAD since we want to control toggle when switching shifting, brake/coast
* When switching what is considered "front", we don't want to control throttle or turning so make this harder to press with Joysticks

### Button Mappings
* Joysticks (Split-Arcade Drive)
  * AxisLY - throttle
  * AxisRX - turn
* Buttons
  * BtnY (top) - set to high gear (no-op if already in high gear)
  * BtnA (bottom) - set to low gear (no-op if already in low gear)
    * Consider combining shifting into a single toggle button
    * However, I think separating shifting into separate buttons intuitive and driver doesn't have to 2nd guess
    * Also toggle between ramped and nonramped only reason to go to high gear is to push through robots since field isn't large enough to drive across the field)
  * BtnX (left) - toggle front-switching (camera, joysticks, Hatch control)
    * Consider moving this to DPAD or the remaining Bumpers/Triggers
  * BtnB (right) - toggle brake/coast
* Bumpers/Triggers
  * BtnLB - quick turn left (90 degrees)
    * May want to use Triggers if this is more comfortable for driver
  * BtnRB - quick turn right (90 degrees)

## OperatorOI
The operator will control the Hatch, CargoIntake, Wrist (simple or smart), and Elevator (simple or smart) subsystems. The FightStick controller will be used [(MoPei Arcade FightStick)](https://www.amazon.com/MoPei-Arcade-Fighting-Joystick-Controller/dp/B077VPCDKV).

### Key Ideas
* Down and Up are intuitive from 2 button-vertical pairs
* Left side (4 buttons) limit to 1 action at time, Right side (4 buttons) limit to 1 action at a time
* Optimize for thumb-pointer or pointer-thumb combos for efficiency and comfort
* Use thumb and pointer fingers more often - strongest fingers
* Allow palm to rest (comfortable) onto FightStick while thumbs/pointers from both hands rest (hovering) over buttons
* Since Wrist and Elevator are connected and the general movements are serial - it's possible to combine into single Joystick/DPAD commands

### Button Mappings
* Joystick/DPAD (Convenience)
  * DpadDown - Elevator & Wrist: down 1 level (if on lowest elevator level, next lower wrist to down position)
    * May want to auto-feed roller while down if SmartIntake feature reliable (CargoIntake)
  * DpadUp - Elevator & Wrist: up 1 level (if on wrist in down position, next wrist in up position, then elevator levels)
  * DpadRight - Wrist: angled position
  * DpadLeft - Elevator & Wrist: reset to up position, next reset to lowest elevator level
* Buttons
  * AxisLT (left thumb) - Wrist: go to down position (0 degrees)
    * May want to auto-feed roller if SmartIntake feature reliable (CargoIntake)
  * BtnL1 (left pointer) - Wrist: go to up position (90 degrees)
  * BtnShare (left middle) - Wrist: angled position (60? degrees - for scoring into cargo ship)
  * BtnOptions (left middle) - Wrist: toggle smart intake (expected to be rarely used)
  * BtnA (left thumb) - CargoIntake: roller eject (LIGHT GRAY)
  * BtnX (left pointer) - CargoIntake: roller feed (YELLOW)
  * BtnB (right thumb) - Hatch: launch (RED)
  * BtnY (right pointer) - Hatch: toggle beak (GREEN)
  * AxisRT (right thumb) - Elevator: go down 1 level
  * BtnR1 (right pointer) - Elevator: go up 1 level
  * BtnR3 (right middle)- Elevator & Wrist: reset to lowest level and wrist reset to up position (90 degrees)