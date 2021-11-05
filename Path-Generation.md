<img align="left" width="500" src="https://i.imgur.com/IlFoYQz.png" alt="Path" />

After you are done editing your path, a path file containing all of its information will be automatically saved to your robot code project's deploy directory. When robot code is deployed to the robot, these files can then be loaded with PathPlannerLib in C++ or Java to obtained a generated path that can be followed by autonomous code.

If you would like to use your own generation algorithm, path files use JSON to store every waypoint, and can be easily read using a JSON parser.