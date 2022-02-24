The Java version of PathPlannerLib is designed as an extension of the WPILib trajectory library. This means that a path generated with PathPlanner should function as a drop-in replacement for a WPILib trajectory in any code that can that uses one, such as WPILib's included path followers. For custom path followers, each state in the path can be casted to the PathPlanner specific version to unlock added functionality such as holonomic mode.

# Examples

## Load Path as WPILib Trajectory
```Java
// Since a PathPlannerTrajectory extends the WPILib Trajectory, it can be referenced as one
// This will load the file "Example Path.path" and generate it with a max velocity of 8 m/s and a max acceleration of 5 m/s^2

Trajectory examplePath = PathPlanner.loadPath("Example Path", 8, 5);

// This trajectory can then be passed to a path follower such as a RamseteCommand 
// Or the path can be sampled at a given point in time for custom path following

// Sample the state of the path at 1.2 seconds
Trajectory.State exampleState = examplePath.sample(1.2);

// Print the velocity at the sampled time
System.out.println(exampleState.velocityMetersPerSecond);
```

## Load Path as PathPlanner Trajectory and Access Holonomic Info
```Java
// This will load the file "Example Path.path" and generate it with a max velocity of 8 m/s and a max acceleration of 5 m/s^2
PathPlannerTrajectory examplePath = PathPlanner.loadPath("Example Path", 8, 5);

// Sample the state of the path at 1.2 seconds
// To access PathPlanner specific information, such as holonomic rotation, the state must be cast to a PathPlannerState
PathPlannerState exampleState = (PathPlannerState) examplePath.sample(1.2);

// Print the holonomic rotation at the sampled time
System.out.println(exampleState.holonomicRotation.getDegrees());
```

## Create a PPSwerveControllerCommand with a PathPlannerTrajectory
```Java
// This will load the file "Example Path.path" and generate it with a max velocity of 8 m/s and a max acceleration of 5 m/s^2
PathPlannerTrajectory examplePath = PathPlanner.loadPath("Example Path", 8, 5);

// Create a PPSwerveControllerCommand. This is almost identical to WPILib's SwerveControllerCommand, but it uses the holonomic rotation
// from the PathPlannerTrajectory to control the robot's rotation.
// See the WPILib SwerveControllerCommand for more info on what you need to pass to the command
PPSwerveControllerCommand command = new PPSwerveControllerCommand(
    examplePath,
    poseSupplier,
    kinematics,
    xController,
    yController,
    thetaController,
    outputModuleStates,
    requirements
);
```

# Documentation

# PathPlanner
This class contains methods for easily loading and generating path files from the RoboRIO storage.

---

**`public static PathPlannerTrajectory loadPath(String name, double maxVel, double maxAccel, boolean reversed)`**

Load a path file from storage

 * **Parameters:**
   * `name` — The name of the path to load
   * `maxVel` — Max velocity of the path (m/s)
   * `maxAccel` — Max acceleration of the path (m/s^2) 
   * `reversed` — Should the robot follow the path reversed
 * **Returns:** The generated path

---

**`public static PathPlannerTrajectory loadPath(String name, double maxVel, double maxAccel)`**

Load a path from storage

 * **Parameters:**
   * `name` — The name of the path to load
   * `maxVel` — Max velocity of the path (m/s)
   * `maxAccel` — Max acceleration of the path (m/s^2)
 * **Returns:** The generated path

---

# PathPlannerTrajectory

**`public State sample(double time)`**

Sample the path at a point in time

 * **Parameters:**
   * `time` — The time to sample
 * **Returns:** The state at the given point in time

---

**`public PathPlannerState getInitialState()`**

Get the initial state of the path

 * **Returns:** The first state in the path

---

**`public PathPlannerState getEndState()`**

Get the end state of the path

 * **Returns:** The last state in the path

---

**`public PathPlannerState getState(int i)`**

Get a state in the path based on its index.  
In most cases, using sample() is a better method.

 * **Parameters:**
   * `i` — The index of the state to retrieve
 * **Returns:** The state at the given index

---

# PathPlannerState

**Data inherited from WPILib Trajectory.State:**

 * `timeSeconds` **double** — The time elapsed since the beginning of the path
 * `velocityMetersPerSecond` **double** — The speed at this point in the path
 * `accelerationMetersPerSecondSq` **double** — The acceleration at this point in the path
 * `poseMeters` **Pose2d** — The pose at this point in the path
 * `curvatureRadPerMeter` **double** — The curvature at this point in the path

**Data specific to PathPlannerState:**  
WPILib states returned from the sample() method must be cast to PathPlannerState to access this data

 * `positionMeters` **double** — The distance traveled at this point in the path. Forward robot motion will add to this value and reversed motion will subtract from it. Think of this as what the robot's encoder position would be.
 * `angularVelocity` **Rotation2d** — The angular velocity at this point in the path. (Rate of change of robot heading)
 * `angularAcceleration` **Rotation2d** — The angular acceleration at this point in the path. (Rate of change of angular velocity)
 * `holonomicRotation` **Rotation2d** — The rotation of the robot if using holonomic mode. The rotation value of the `poseMeters` field will remain the direction of travel.

---

# PPSwerveControllerCommand

Command for following a PathPlannerTrajectory with a swerve drivetrain. This is a slightly modified version of
WPILib's SwerveControllerCommand, so check WPILib's documentation for more info.

 * **Parameters:**
   * `trajectory` — The trajectory to follow.
   * `pose` — A function that supplies the robot pose - use one of the odometry classes to provide this.
   * `kinematics` — The kinematics for the robot drivetrain.
   * `xController` — The Trajectory Tracker PID controller for the robot's x position.
   * `yController` — The Trajectory Tracker PID controller for the robot's y position.
   * `thetaController` — The Trajectory Tracker PID controller for angle for the robot.
   * `outputModuleStates` — The raw output module states from the position controllers.
   * `requirements` — The subsystems to require.

---

# PPMecanumControllerCommand

Command for following a PathPlannerTrajectory with a mecanum drivetrain. This is a slightly modified version of
WPILib's MecanumControllerCommand, so check WPILib's documentation for more info.

 * **Parameters:**
   * `trajectory` — The trajectory to follow.
   * `pose` — A function that supplies the robot pose - use one of the odometry classes to provide this.
   * `kinematics` — The kinematics for the robot drivetrain.
   * `xController` — The Trajectory Tracker PID controller for the robot's x position.
   * `yController` — The Trajectory Tracker PID controller for the robot's y position.
   * `thetaController` — The Trajectory Tracker PID controller for angle for the robot.
   * `maxWheelVelocityMetersPerSecond` - The maximum velocity of a drivetrain wheel.
   * `outputWheelSpeeds` — A MecanumDriveWheelSpeeds object containing the output wheel speeds.
   * `requirements` — The subsystems to require.