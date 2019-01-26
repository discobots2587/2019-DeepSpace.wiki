# Hatch Subsystem
The "Hatch" subsystem will contain all components and functionality for controlling and scoring the Hatch panels. This is placed on the "back" of the robot.

CAD images (must have access to Discobots Slack channel):
* [Hatch CAD (overview)](https://discobots.slack.com/files/U3KRYL5B8/FFHEVDSAU/image.png)
* [Hatch CAD (front)](https://discobots.slack.com/files/U3KRYL5B8/FFKKD67UN/image.png)

## Design and Requirements
There are 2 separate pneumatic actuators for the "Hatch" subsystem:
1. 2 small pneumatic cylinders (likely connected together by Electrical team) at the top of the hatch panels which ejects the hatch panel onto the scoring area. It is expected that both pneumatic cylinders will automatically retract after extending to score the hatch. EDIT: The Electrical team will connect the A and B sides for both pneumatic cylinder to the same double solenoid.
2. 1 small pneumatic cylinder to eject/retract the polycarb "beak" which controls the hatch. The "beak" will be extended at the start of the match and remain extended unless drivers choose to cross to the opponent's side of the field. Driver's are expected to just drive the "beak" into the center of the hatch panel at the HP loading station and passively obtain possession of the hatch panel. EDIT: The Electrical team will use a double solenoid.

For now, we will use the driver's OI to test the "Hatch" commands. Eventually, we will need to consider the optimal button placement relative to the other functions of the robot. Expect all "Hatch" functionality to be controlled by the operator's OI.