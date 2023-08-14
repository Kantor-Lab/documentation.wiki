xArm motion uses [xarm_ros](https://github.com/Kantor-Lab/xarm_ros) packages. This application uses the [xarm6_server](https://github.com/Kantor-Lab/xarm_ros/blob/0b87474e95ca8492aac1e4e5fdf1d8cf26269604/xarm_bringup/launch/xarm6_server.launch)

```bash
roslaunch xarm_bringup xarm6_server.launch robot_ip:=192.168.1.213
```

Next, using the teaching mode any other mode operation, the arm can be moved to desired waypoint poses.

To record the waypoint poses, use the [amiga_xarm](https://github.com/Kantor-Lab/amiga_xarm) package node
```bash
rosrun amiga_xarm waypoint_logger_node.py
```
This creates the following services:
1. `/kl/add_waypoint` -- adds current pose to waypoint list
2. `/kl/remove_last_waypoint` -- removes the last waypoint added
3. `/kl/remove_all_waypoint` -- clears all waypoints from list
4. `/kl/show_all_waypoints` -- prints all waypoints to the terminal
5. `/kl/save_waypoints_csv` -- saves current list to `amiga_xarm/traj/trajectory_X.csv`

To run the Xth trajectory saved:
```bash
rosrun amiga_xarm camera_scanning_node.py X
```