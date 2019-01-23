# Command-based Programming 101
The 2019-DeepSpace project will utilize the Command-based Robot template, provided by the WPILib APIs, to program our 2019 robot. Understanding the following information will help with creating/editing `subsystems` and `commands`, which is the bulk of FRC programming.

## How are things structured?
The file (and subdirectory) structure organizes the code into logical areas to help us find and edit the parts we are interested in, whether it be to add a new command or to tune our PID constants. The file structure will resemble something like below:
```
<toplevel>/
    commands/
        TankDrive.java
        IntakeSet.java
        ...
    lib/
        LogitechController.java
        ...
    subsystems/
        DriveTrain.java
        Intake.java
        ...
    util/
        ...
        Constants.java
    Main.java
    OI.java
    Robot.java
    RobotMap.java
```
### Summary about top-level files
These files are the foundation of how the code runs.
1. `Main.java` - Starts the robot code
2. `OI.java` - Contains any code relating to the Operator Interface
   * driverOI and operatorOI initialization
   * buttons and axis mapping
   * button-to-command mapping
3. `Robot.java` - Contains the code relating to the robot SW lifecycle
   * subsystem initialization
   * misc initialization (e.g., camera(s), dashboard, other processors like pigeon-board.)
   * general periodic function (e.g., dashboard and other processor updates)
   * auton (init and periodic functions)
   * teleop (init and periodic functions)
       * generally will run commands from the scheduler
   * test (init and periodic functions)
   NOTE: We may further abstract out the code into two more top-level files, `Teleop.java` and `Auton.java`.
4. `RobotMap.java` - Contains the port numbering for various components (PWM, CAN, PCM12v, PCM24v, DIO, Analog)

### Summary of subdirectories
1. `subsystem/` - Each subsystem maps to a major physical subsystem on the robot
   * component(s) initialization with proper `RobotMap.java` port numbering - should be "Private" in scope
   * initialDefaultCommand() setup (if necessary - mainly only `DriveTrain.java` expected to use this)
   * low-level functions which operate on component(s) and exposes this functionality to `commands/` - should be "Public" in scope
2. `commands/` - Each command is a single function which operates on a single subsystem (typically named <SubSystem><Action> like `IntakeSet.java`)
   * `initialize()` - Setup the command (if any) and it runs only once per command object instantiation
   * `execute()` - Called on every command call (typically on OI-mapped button `.pressed()` or `.released()`)
   * `isFinished()` - Called after every `execute()` and a return of `False` will return the command back into the queue
   * `end()` - Called after an `isFinished()` call returns True
   * `interrupted()` - Called when another command which requires 1+ of the same subsystem is scheduled to run (if any)
3. `util/` - All utilities used by all other code are located here
   * Constants.java - All "magic numbers" will be stored here (to minimize hardcoded values directly in code for better readability)
4. `lib/` - All libraries used by all other code are located here (e.g., all our OI port-mapping to buttons for different controllers)

## How are things run?
To put simplistically, most of the code is run as a First-In-First-Out (FIFO) queue where only commands are added to the queue. When the robot starts (via `Main.java`), it runs various initialization and periodic functions (via `Robot.java`) based on the "phase" given by FMS. Periodic functions are called every ~20ms and typically, the scheduler is run in these periodic functions via `Scheduler.getInstance().run();`. When buttons (mapped to commands in `OI.java`) are triggered, it'll add those commands to the scheduler's command queue to be executed next.

It's important that the scheduler's command queue become empty on each phases's initialization function.
## What else should I know?
Ping Peter Vu on [Slack](https://discobots.slack.com) and he'll add any common questions to this section for others to read.