# Priority Task List
Listed below are all of the tasks we will have planned this season. Every task will be broken down into smaller sub-tasks, which are expected to be worked on and completed within a few hours each. This will ensure we always make progress and allow people who work remote to contribute, even if they can't fully test the code.

## Programming Priorities
1. Core functions
   * Drive robot - DONE - Yunchao and Dane (Tank drive and arcade drive)
      * DriveTrain Subsystem - DONE - Yunchao
   * Control functions of robot (actuators) - IN PROGRESS
      * Hatch Subsystem - DONE - Yunchao
      * CargoIntake Subsystem - DONE - Rahul
      * Wrist Subsystem - SimpleWrist DONE; SmartWrist needs testing - Rahul & Alaric
      * Lift Subsystem - SimpleLift DONE; SmartLift needs implementation - TBD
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
      * hall-effect sensor for lift - WON'T USE
      * something to know whether things are extended or not (hatch beak, cargo intake) - NOT NEEDED
   * Display simple, periodic diagnostic/state information to Dashboard - DONE BUT NOT MERGED - Case
   * Allow driver/operator to control things as low, medium, high speeds - NOT NEEDED
   * Handle driver/operator OI jitters - DONE - Rahul and Yunchao
     * Deadzone around joystick-axis - DONE - Rahul and Yunchao
     * Simple ramping around joystick-axis - DONE - Rahul and Yunchao
   * Increase reliability of functions on OI button choices (e.g., sometimes require both L&R triggers, placement of buttons on stronger/more comfortable fingers) - DONE - Peter
3. Improve driving/operating ability (60%-effectiveness)
   * Allow driver/operator to control things as fine as practically possible - DONE - Rahul
     * Advanced ramping
   * Automate! (when practical) - TBD
      * Automate using sensors for detecting system state
      * Automate a series (also maybe some in parallel) of commands
   * Use PI closed-loop control to anything that requires any error-adjustment - TBD
   * Use simple vision-processing (e.g., whether target is in front or not) - TBD
   * Enable driver to never take eyes off robot (okay for operator) - TBD
   * Add shifting - DONE - Case
   * Add quick-turns - IN PROGRESS (Yunchao)
4. Prevent brownouts/HW failures - TBD
5. Improve driving/operating ability (90%-effectiveness)
   * Display complex, periodic diagnostic/state information to Dashboard - TBD
   * Use PID closed-loop control to anything that requires any error-adjustment - TBD
   * Use complex vision-processing (e.g., distance, angles, blob-detection) - TBD
   * Stream a 3rd camera feed - TBD