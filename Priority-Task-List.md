# Priority Task List
Listed below are all of the tasks we will have planned this season. Every task will be broken down into smaller sub-tasks, which are expected to be worked on and completed within a few hours each. This will ensure we always make progress and allow people who work remote to contribute, even if they can't fully test the code.

## Programming Priorities
1. Core functions
   * Drive robot - DONE - Yunchao and Dane (Tank drive and arcade drive)
      * DriveTrain Subsystem - DONE - Yunchao
   * Control functions of robot (actuators) - IN PROGRESS
      * Hatch Subsystem - MERGED BUT UNTESTED - Yunchao
      * CargoIntake Subsystem - MERGED BUT UNTESTED - Rahul
      * Arm Subsystem - TODO - Rahul
      * Elevator Subsystem - TODO
   * Stream a camera feed to the Dashboard (overhead/hopefully also able to see intake a bit) - DONE - Dane
      * Camera Subsystem - TODO - Dane (code currently exists directly in Robot.java)
2. Improve driving/operating ability (30%-effectiveness)
   * Stream a 2nd camera feed to the Dashboard (overhead/hopefully also able to see intake a bit)
      * Switching - IN PROGRESS - Dane
      * Simultaneous - DONE - Dane
   * Use sensors for detecting system state - IN PROGRESS - Peter (to verify sensors)
      * encoders on drive train
      * limit switches/IR sensors for game object possession
      * hall-effect sensor for lift
      * something to know whether things are extended or not (hatch beak, cargo intake)
   * Display simple, periodic diagnostic/state information to Dashboard - TODO
   * Allow driver/operator to control things as low, medium, high speeds - 
   * Handle driver/operator OI jitters - DONE - Rahul and Yunchao
     * Deadzone around joystick-axis - DONE - Rahul and Yunchao
     * Simple ramping around joystick-axis - DONE - Rahul and Yunchao
   * Increase reliability of functions on OI button choices (e.g., sometimes require both L&R triggers, placement of buttons on stronger/more comfortable fingers) - TODO
3. Improve driving/operating ability (60%-effectiveness)
   * Allow driver/operator to control things as fine as practically possible - DONE - Rahul
     * Advanced ramping
   * Automate! (when practical)
      * Automate using sensors for detecting system state
      * Automate a series (also maybe some in parallel) of commands
   * Use PI closed-loop control to anything that requires any error-adjustment
   * Use simple vision-processing (e.g., whether target is in front or not)
   * Enable driver to never take eyes off robot (okay for operator)
4. Prevent brownouts/HW failures
5. Improve driving/operating ability (90%-effectiveness)
   * Display complex, periodic diagnostic/state information to Dashboard
   * Use PID closed-loop control to anything that requires any error-adjustment
   * Use complex vision-processing (e.g., distance, angles, blob-detection)
   * Stream a 3rd camera feed

## Task List
* deadband - yunchao - DONE
* basic-square function for adjusting speed - yunchao - DONE
* test-making subsystems/commands - operating functions- IN PROGRESS on "Flipside" branch
  * intake subsystem - yunchao
  * arm subsystem - alaric & Ryker
  * catapult subsystem - dane
  * test logic using sensors
* driver station-processed video stream
* advanced ramped - rahul - IN PROGRESS
* 