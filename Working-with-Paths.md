<img align="right" width="400" src="https://i.imgur.com/Npi0nYA.png" alt="Point Configuration" />

Paths consist of two types of points: anchor and control points. Anchor points are points that *anchor* the path. They are points that the path will pass directly through. Control points are points that are attached to each anchor point. Control points can be used to fine-tune the curve of a path by pulling the path towards it. 

Anchor points, as well as their corresponding control points, can be added by double-clicking anywhere on the field. They can be removed by selecting the waypoint and clicking the delete button. Any point on the path can be moved by dragging it around. If a waypoint is selected when you add a new waypoint, it will be inserted in the path after the selected waypoint. If no waypoint is selected, it will be added to the end of the path.

You can select a waypoint to enter a position, change the heading (in degrees), override the maximum velocity at that point, change the holonomic rotation, or mark the point as a reversal point. Overriding the velocity lets you slow down your robot at certain points in the path, which will prevent issues where the generation algorithm does not slow the robot down enough to accurately follow a tight curve, or it can just allow the robot to go slow in some areas while maintaining a high speed during the rest of the path. Reversal points will cause the robot to stop and reverse direction in the middle of the path (i.e. bounce path in the 2021 challenges).

Waypoints can be locked by clicking the lock point button in the point configuration menu. This will prevent the anchor point from being dragged and locks the angle of the control points.

When a change is made to a path, the path file will be auto saved to the deploy directory of the current robot project. The path can then be loaded in robot code using the provided [vendor dependency](https://github.com/mjansen4857/pathplanner/wiki#pathplannerlib).