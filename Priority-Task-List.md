# Priority Task List
Listed below are all of the tasks we will have planned this season. Every task will be broken down into smaller sub-tasks, which are expected to be worked on and completed within a few hours each. This will ensure we always make progress and allow people who work remote to contribute, even if they can't fully test the code.

## Programming Priorities
1. Core functions
   * Drive robot - DONE - Yunchao and Dane (Tank drive and arcade drive)
      * DriveTrain Subsystem - DONE - Yunchao
   * Control functions of robot (actuators) - IN PROGRESS
      * Hatch Subsystem - MERGED BUT FAILED TESTING; FIXES IN PROGRESS - Yunchao
      * CargoIntake Subsystem - MERGED BUT UNTESTED; UPDATES IN PROGRESS - Rahul
      * Wrist Subsystem - MERGED BUT FAILED TESTING; DEBUGGING IN PROGRESS - Rahul
      * Elevator Subsystem - TODO - Alaric?/Rahul?
   * Stream a camera feed to the Dashboard (overhead/hopefully also able to see intake a bit) - DONE - Case and Yunchao
      * Camera Subsystem - Done - Case and Yunchao
2. Improve driving/operating ability (30%-effectiveness)
   * Stream a 2nd camera feed to the Dashboard (overhead/hopefully also able to see intake a bit)
      * Switching - DONE - Case and Yunchao
      * Simultaneous - DONE - Dane
   * Use sensors for detecting system state
      * encoders on drive train - TBD
      * encoder on wrist - DONE - Rahul/Peter
      * pigeon on drive train - IN PROGRESS - Case
      * limit switches/IR sensors for game object possession - DONE - Rahul
      * hall-effect sensor for lift - TBD
      * something to know whether things are extended or not (hatch beak, cargo intake) - NOT NEEDED
   * Display simple, periodic diagnostic/state information to Dashboard - DONE BUT NOT MERGED - Case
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
   * Add shifting
   * Add quick-turns
4. Prevent brownouts/HW failures
5. Improve driving/operating ability (90%-effectiveness)
   * Display complex, periodic diagnostic/state information to Dashboard
   * Use PID closed-loop control to anything that requires any error-adjustment
   * Use complex vision-processing (e.g., distance, angles, blob-detection)
   * Stream a 3rd camera feed

## Task List (1 week and 1 weekend1 left!)
1. Setup OI controls for driver and operator
2. Setup Arcade Drive + Drive/Camera Toggle using TalonSRX
3. Setup and Test each Subsystem
   1. Hatch (Auto-disable launcher)
   2. CargoIntake (IR sensor)
   3. Wrist (Motion Magic and PIDF, limit switches)
4. Setup Dashboard with debug info, variables, and camera stream