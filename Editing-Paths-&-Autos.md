# Paths

![image](https://github.com/mjansen4857/pathplanner/assets/9343077/7c96684b-4260-42a1-b067-304a85cd12e3)

In PathPlanner, paths are used to create one continuous motion from some start point to an end point. In other words, each path describes a singular segment of an autonomous routine. For instance, driving from the start point to pick up a game piece, driving from the game piece to a scoring position, and driving from the scoring position to an end position are all separate paths. Paths defined this way can be chained together and reused in the modular auto system.

## Waypoints

Within paths, waypoints are the positions on the field the define the shape of the spline that the robot will follow. Each waypoint consists of two types of points: anchor points and control points. Anchor points define the exact position that the spline will pass through, and control points are used to define the heading, or tangent, of the spline as well as to fine-tune the shape of the spline via the control point's distance from its associated anchor point.

Waypoints can be added to a path by double-clicking on the field within the path preview. A new waypoint will be added to the end of the path at the clicked location. Waypoints can be edited by click and drag in the path preview, or via the waypoints tree.

<img width="400" align="right" alt="image" src="https://github.com/mjansen4857/pathplanner/assets/9343077/ceedb6f6-69e0-4c7e-94c1-3b2129730f55">

<u>**Waypoints Tree:**</u>
* **Lock Button:** Locks the waypoint to prevent it from being changed by dragging it around in the path preview. This will still allow the control point lengths to be changed via click and drag.
* **Delete Button:** Delete the waypoint from the path.
* **X Position:** X Position of the waypoint's anchor point on the field in meters.
* **Y Position:** Y Position of the waypoint's anchor point on the field in meters.
* **Heading:** The heading, or direction of travel, of the robot while passing through this point in degrees.
* **Previous Control Length:** The distance between the anchor point and the previous control point in meters.
* **Next Control Length:** The distance between the anchor point and the next control point in meters.
* **Insert New Waypoint After Button:** Inserts a new waypoint after the selected waypoint.