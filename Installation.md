The moveit_planners_sbpl package is developed for ROS Indigo. Follow the instructions at http://wiki.ros.org/indigo/Installation to install ROS Indigo.

After you have setup a catkin workspace for building ROS packages, place this package under the `src` directory of your catkin workspace.

moveit_planners_sbpl depends on the upstream version of SBPL. Follow the instructions for installing an up-to-date version of SBPL at https://github.com/sbpl/sbpl.

moveit_planners_sbpl depends on some additional unreleased ROS packages. Clone the following repositories containing the ROS packages into your catkin workspace:

* https://github.com/aurone/leatherman.git
* https://github.com/aurone/sbpl_manipulation.git
* https://github.com/sbpl/sbpl_geometry_utils.git

Once SBPL is installed and all the source dependencies are within your catkin workspace, you're ready to rebuild the workspace via `catkin_make`.

The libraries available in `moveit_planners_sbpl` are implemented as plugins. [Configuration] details the necessary configuration.
