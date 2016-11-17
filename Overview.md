`moveit_planners_sbpl` is a (catkin) package containing several plugin libraries extending the [MoveIt!](moveit.ros.org) framework to implement search-based planning algorithms for motion planning in robotic systems.

The package contains four plugin libraries (named according to the `name` attribute found in their corresponding pluginlib manifest XML descriptions):

* `sbpl_interface/SBPLPlanner` - Implements the planning interface defined in MoveIt! to provide search-based planning algorithms
* `collision_detection/CollisionPluginSBPL` - Implements the collision detection interface defined in MoveIt! to provide sphere-hierarchy-based collision detection routines
* `sbpl_interface/PlannerFamily` - Implements the planning interface defined in MoveIt! to provide a way to simultaneously load multiple planner plugins
* `move_group_interface/Move Group Command Panel` - Implements the RViz panel interface to provide a simple GUI widget for sending motion plan requests to the `move_group` ROS node.