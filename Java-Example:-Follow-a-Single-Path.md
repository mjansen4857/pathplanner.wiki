# Using AutoBuilder
The easiest way to create a command to follow a single path is by using AutoBuilder. You must have previously configured AutoBuilder in order to use this option. 

See [Java Example: Build an Auto](https://github.com/mjansen4857/pathplanner/wiki/Java-Example:-Build-an-Auto)
```Java
public Command getAutonomousCommand(){
    // Load the path you want to follow using its name in the GUI
    PathPlannerPath path = PathPlannerPath.fromPathFile("Example Path");

    // Create a path following command using AutoBuilder. This will also trigger event markers.
    return AutoBuilder.followPathWithEvents(path);
}
```