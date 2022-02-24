While the Java version of PathPlannerLib can function as a drop-in replacement of a WPILib trajectory, this is unfortunately not possible for the C++ version due to how inheritance works in C++. The C++ library is still designed to work very similarly to a WPILib trajectory, so any code that can follow one can easily be modified to run the PathPlanner version. This library fully utilizes the [WPILib Units Library](https://docs.wpilib.org/en/stable/docs/software/basic-programming/cpp-units.html) for any number with an associated unit.

# Examples

## Load a Path
```C++
#include <pathplanner/lib/PathPlanner.h>

using namespace pathplanner;

// This will load the file "Example Path.path" and generate it with a max velocity of 8 m/s and a max acceleration of 5 m/s^2
PathPlannerTrajectory examplePath = PathPlanner::loadPath("Example Path", 8_mps, 5_mps_sq);

// Sample the state of the path at 1.2 seconds
PathPlannerTrajectory::PathPlannerState exampleState = examplePath.sample(1.2_s);
```

# Documentation

# PathPlanner
This class contains methods for easily loading and generating path files from the RoboRIO storage.

---

**`public static PathPlannerTrajectory loadPath(std::string name, units::meters_per_second_t maxVel, units::meters_per_second_squared_t maxAccel, bool reversed)`**

Load a path file from storage

 * **Parameters:**
   * `name` — The name of the path to load
   * `maxVel` — Max velocity of the path (m/s)
   * `maxAccel` — Max acceleration of the path (m/s^2) 
   * `reversed` — Should the robot follow the path reversed
 * **Returns:** The generated path

---

**`public static PathPlannerTrajectory loadPath(std::string name, units::meters_per_second_t maxVel, units::meters_per_second_squared_t maxAccel)`**

Load a path from storage

 * **Parameters:**
   * `name` — The name of the path to load
   * `maxVel` — Max velocity of the path (m/s)
   * `maxAccel` — Max acceleration of the path (m/s^2)
 * **Returns:** The generated path

---

# PathPlannerTrajectory

**`public PathPlannerState sample(units::second_t time)`**

Sample the path at a point in time

 * **Parameters:**
   * `time` — The time to sample
 * **Returns:** The state at the given point in time

---

**`public PathPlannerState *getInitialState()`**

Get the initial state of the path

 * **Returns:** A pointer to the first state in the path

---

**`public PathPlannerState *getEndState()`**

Get the end state of the path

 * **Returns:** A pointer to the last state in the path

---

**`public PathPlannerState *getState(int i)`**

Get a state in the path based on its index.  
In most cases, using sample() is a better method.

 * **Parameters:**
   * `i` — The index of the state to retrieve
 * **Returns:** A pointer to the state at the given index

---

**`public std::vector<PathPlannerState> *getStates()`**

Get a vector of all of the states in the path.

 * **Returns:** A pointer to the vector containing the path's states

---

**`public int numStates()`**

Get the total number of states in the path

 * **Returns:** The number of states in the path

---

**`public units::second_t getTotalTime()`**

Get the total runtime of the path

 * **Returns:** The total runtime in seconds

---

**`public frc::Trajectory asWPILibTrajectory()`**

Convert this PathPlanner trajectory to a WPILib trajectory that can be used with WPILib path followers

 * **Returns:** The PathPlanner trajectory as a WPILib trajectory

---

# PathPlannerState

 * `time` **units::second_t** — The time elapsed since the beginning of the path
* `position` **units::meter_t** — The distance traveled at this point in the path. Forward robot motion will add to this value and reversed motion will subtract from it. Think of this as what the robot's encoder position would be.
 * `velocity` **units::meters_per_second_t** — The speed at this point in the path
 * `acceleration` **units::meters_per_second_squared_t** — The acceleration at this point in the path
 * `pose` **frc::Pose2d** — The pose at this point in the path
 * `curvature` **units::curvature_t** — The curvature at this point in the path
 * `angularVel` **units::radians_per_second_t** — The angular velocity at this point in the path. (Rate of change of robot heading)
 * `angularAccel` **units::radians_per_second_squared_t** — The angular acceleration at this point in the path. (Rate of change of angular velocity)
 * `holonomicRotation` **frc::Rotation2d** — The rotation of the robot if using holonomic mode. The rotation value of the `poseMeters` field will remain the direction of travel.