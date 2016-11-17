`moveit_planners_sbpl` is a (catkin) package containing several plugin libraries extending the [MoveIt!](moveit.ros.org) framework to implement search-based planning algorithms for motion planning in robotic systems.

The package contains four plugin libraries (named according to the `name` attribute found in their corresponding pluginlib manifest xml descriptions):

* `sbpl_interface/SBPLPlanner`
* `collision_detection/CollisionPluginSBPL`
* `sbpl_interface/PlannerFamily`
* `move_group_interface/Move Group Command Panel`