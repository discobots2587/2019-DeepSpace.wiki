# Camera Subsystem
The "Camera" subsystem will contain all components and functionality for integrating one or more camera(s) for better driver/operator control.

## Design and Requirements
There will be 2 cameras, which face the front and back sides of the robot.
1. 1 camera will be attached to the Hatch subsystem near the "beak". This camera only provides a 1st-person, front-facing view through the center of the Hatch panel. It should provide a view to:
   * determine the alignment with the Hatch HP station or the Hatch lvl1 scoring areas
   * determine if we have possession of a Hatch panel
   * determine the outcome after attempting to score a Hatch panel
2. 1 camera attached to the top of the Elevator subsystem. This camera provides a 3rd-person, downward angled view which provides full view of field surrounding the back of the robot and the CargoIntake and CargoArm subsystems. It should provide a view to:
   * find Cargo on the field
   * determine if we have possession of Cargo in CargoIntake
   * determine the robot alignment for obtaining cargo or scoring in the Cargo Ship/Rocket Ship
   * determine the outcome after attempting to score a Cargo
3. Other details for camera
   * Stream camera feed(s) to a Dashboard in near-real-time
   * Toggle between either camera feed by OI button
       * Also with same OI button toggle, toggle between the drivetrain orientation from front-back to back-front so camera feed always faces "front"
   * Add vision to tell if robot is aligned to see 2 reflective tape
       * Notify driver/operator that robot is aligned (e.g., state text, LED, adjusting camera feed surrounding pixels, OI vibrate, etc.)

## Tasks (TBD)
1. Stream both cameras to SmartDashboard - COMPLETE
2. Switch between camera feeds
   * Attach OI button to switching functionality
   * Setup state(s) to determine which camera to stream
   * EXTRA: Switch drivetrain too