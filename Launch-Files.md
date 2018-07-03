There are currently 2 launch files for the [fetch robot](https://fetchrobotics.com) and 3 launch files for the [PR2](http://www.willowgarage.com/pages/pr2/overview).

## Fetch Launch Files
[**fetch_full_launch**](https://github.com/hcrlab/access_teleop/blob/master/launch/fetch_full_launch.launch)

Fetch full is used to launch the teleop for a simulated fetch. It launches the same nodes that the standard does, and it also launches Gazebo to create a simulated robot. Fetch full will also start the nodes needed to use the front end. This is a quick way to try out the teleop interfaces. After `roslaunch`ing this file, serve the front end files (one option is to navigate to the `frontend` directory and run`python -m SimpleHTTPServer 8082 .`) and then you can begin using the teleop interfaces. 
     
***
[**fetch_standard**](https://github.com/hcrlab/access_teleop/blob/master/launch/fetch_standard.launch)

Fetch standard is simpler than fetch full, and only starts 3 nodes. It does not start any nodes needed to connect the front end and the back end, so if you are using fetch standard, then this will need to be done manually. The 3 nodes started by fetch standard are rviz, the pointcloud saver used to freeze a point cloud, and the fetch access teleop. To learn more about fetch access teleop, see the [wiki page for the back end](https://github.com/hcrlab/access_teleop/wiki/Back-End)

## PR2 Launch Files
[**pr2_empty_world**](https://github.com/hcrlab/access_teleop/blob/master/launch/pr2_empty_world.launch)

This launch file simply launches an empty gazebo world and spawns a pr2 model in that empty world. 
***

[**pr2_full_launch**](https://github.com/hcrlab/access_teleop/blob/master/launch/pr2_full_launch.launch) 

PR2 full launch is used to launch the teleop for a simulated pr2. It launches the same nodes that the standard does, and it also launches Gazebo to create a simulated robot. PR2 full will also start the nodes needed to use the front end. This is a quick way to try out the teleop interfaces. After `roslaunch`ing this file, serve the front end files (one option is to navigate to the `frontend` directory and run`python -m SimpleHTTPServer 8082 .`) and then you can begin using the teleop interfaces. 
