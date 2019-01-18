# Priority Task List
Listed below are all of the tasks we will have planned this season. Every task will be broken down into smaller sub-tasks, which are expected to be worked on and completed within a few hours each. This will ensure we always make progress and allow people who work remote to contribute, even if they can't fully test the code.

## Programming Priorities
1. Core functions
   * Drive robot
   * Control functions of robot (actuators)
   * Stream a camera feed to the Dashboard (overhead/hopefully also able to see intake a bit)
2. Improve driving/operating ability (30%-effectiveness)
   * Use sensors for detecting system state
   * Display simple, periodic diagnostic/state information to Dashboard
   * Allow driver/operator to control things as low, medium, high speeds
   * Handle driver/operator OI jitters
     * Deadband around joystick-axis
     * Consider button release instead of button press for triggering
   * Increase reliability of functions on OI button choices (e.g., sometimes require both L&R triggers, placement of buttons on stronger/more comfortable fingers)
3. Prevent brownouts/HW failures
4. Improve driving/operating ability (60%-effectiveness)
   * Allow driver/operator to control things as fine as practically possible
     * Ramping (Bezier curve?)
   * Use PI closed-loop control to anything that requires any error-adjustment
   * Use simple vision-processing (e.g., whether target is in front or not)
   * Enable driver to never take eyes off robot (okay for operator)
   * Automate! (when practical)
      * Automate using sensors for detecting system state
      * Automate a series (also maybe some in parallel) of commands
5. Improve driving/operating ability (90%-effectiveness)
   * Display complex, periodic diagnostic/state information to Dashboard
   * Use PID closed-loop control to anything that requires any error-adjustment
   * Use complex vision-processing (e.g., distance, angles, blob-detection)
   * Stream a 2nd camera feed (intakes?)