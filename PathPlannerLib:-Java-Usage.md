The Java version of PathPlannerLib is designed as an extension of the WPILib trajectory library. This means that a path generated with PathPlanner should function as a drop-in replacement for a WPILib trajectory in any code that can that uses one, such as WPILib's included path followers. For custom path followers, each state in the path can be casted to the PathPlanner specific version to unlock added functionality such as holonomic mode.

# Examples

## Load Path as WPILib Trajectory
```Java
// Since a PathPlannerTrajectory extends the WPILib Trajectory, it can be referenced as one
// This will load the file "Test Path.path" and generate it with a max velocity of 8 m/s and a max acceleration of 5 m/s^2

Trajectory examplePath = PathPlanner.loadPath("Example Path", 8, 5);

// This trajectory can then be passed to a path follower such as a RamseteCommand 
// Or the path can be sampled at a given point in time for custom path following

// Sample the state of the path at 1.2 seconds
Trajectory.State exampleState = examplePath.sample(1.2);
```

## Load Path as PathPlanner Trajectory and Access Holonomic Info
```Java
// This will load the file "Test Path.path" and generate it with a max velocity of 8 m/s and a max acceleration of 5 m/s^2
PathPlannerTrajectory examplePath = PathPlanner.loadPath("Example Path", 8, 5);

// Sample the state of the path at 1.2 seconds
// To access PathPlanner specific information, such as holonomic rotation, the state must be cast to a PathPlannerState
PathPlannerState exampleState = (PathPlannerState) examplePath.sample(1.2);

// Print the holonomic rotation at the sampled time
System.out.println(exampleState.holonomicRotation.getDegrees());
```

# Documentation

## PathPlanner
This class contains methods for easily loading and generating path files from the RoboRIO storage.

---

**`public static PathPlannerTrajectory loadPath(String name, double maxVel, double maxAccel, boolean reversed)`**

Load a path file from storage

 * **Parameters:**
   * `name` — The name of the path to load
   * `maxVel` — Max velocity of the path
   * `maxAccel` — Max velocity of the path
   * `reversed` — Should the robot follow the path reversed
 * **Returns:** The generated path

---

**`public static PathPlannerTrajectory loadPath(String name, double maxVel, double maxAccel)`**

Load a path from storage

 * **Parameters:**
   * `name` — The name of the path to load
   * `maxVel` — Max velocity of the path
   * `maxAccel` — Max velocity of the path
 * **Returns:** The generated path

---

## PathPlannerTrajectory


## PathPlannerState