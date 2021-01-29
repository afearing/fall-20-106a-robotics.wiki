Welcome to the fall-20-106a-robotics wiki!

Project page: https://yogaposerobot.godaddysites.com/

## Gazebo worlds and launch
1. Follow this tutorial make a `.launch` file that will spawn things in the world
   - http://gazebosim.org/tutorials?tut=ros_roslaunch
1. create a package for the world launch
   - `catkin_create_pkg arucobaxter_gazebo rospy roscpp std_msgs geometry_msgs gazebo_ros`
1. Setup the Baxter URDF file
   - There are a couple ways to do this with varying effectiveness
   1. Use the xacro included in the `~/rethink_ws/src/baxter_common/baxter_description/urdf`. This is done in arucobaxter_xacro.launch. It puts Baxter in the world, but on its side a few meters from the origin.
   1. Convert the xacro to a URDF using the `.sh` file in `~/rethink_ws/src/baxter_common/baxter_description/urdf`. This doesn't seem to work. Some error with legacy something. `arucobaxter_lab5urdf.launch`
   1. Use lab 5's URDF for Baxter. Can use the one in `~/rethink_ws/src/baxter_common/baxter_description/urdf` or use the one in the package so that it's portable. `arucobaxter_lab5urdf.launch` and `arucobaxter_lab5port.launch` respectively.
1. `roslaunch arucobaxter_gazebo arucobaxter_lab5port.launch`
1. next: figure out how to put the tag in the gazebo sim
  - There might be a way to use Blender to make the tag a .urdf https://github.com/dfki-ric/phobos

1. Follow this guide for how to start Gazebo with a custom world file. IDK how to do gazebo_ros though
   - http://gazebosim.org/tutorials/?tut=import_mesh

## trying out gazebo worlds
1. create a package for the world launch `catkin_create_pkg arucobaxter_gazebo rospy roscpp std_msgs geometry_msgs gazebo_ros`
`roslaunch arucobaxter_gazebo arucobaxter.launch`
- `roslaunch turtlebot_gazebo turtlebot_world.launchworld_file:=$./worlds/room.world` this doesn't seem to work
```rosrun gazebo_ros spawn_model -file `rospack find aruco_planning`/src/baxter.urdf -urdf -z 1 -model baxter```
- https://answers.ros.org/question/40627/how-do-i-set-the-inital-pose-of-a-robot-in-gazebo/ commands for spawn location
# Sample code
- https://sites.google.com/berkeley.edu/ee106afinalprojectgroup20/home
  - https://github.com/lucio183/ee106aJengaBot
- http://wiki.ros.org/Robots/TIAGo/Tutorials/MoveIt/Pick_place
- http://patilnabhi.github.io/baxter_two/

## Baxter head
nodding doesn't seem to work in the simulation. The camera is pointed pretty much straight down, but ros thinks it's aligned with the head.
- https://sdk.rethinkrobotics.com/wiki/Head
- https://sdk.rethinkrobotics.com/wiki/API_Reference#head-joints

`catkin_create_pkg [whatever] rospy roscpp std_msgs moveit_msgs geometry_msgs tf2_ros baxter_tools intera_interface fiducial_msgs`


# to do
- figure out roslaunch `.launch` vs `.world`
- What is a URDF? Xacro is newer. Supposed to be more reusable
- how to use ros with gazebo and add the tag?
- install aruco ros package
- setup worlds with tags, baxter, and humanoid
- http://gazebosim.org/tutorials/?tut=ros_depth_camera
- inverse kinematics: http://wiki.ros.org/trac_ik. is supposed to be more accurate than moveit.


