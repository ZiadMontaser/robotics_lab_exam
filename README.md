# ROS1 Lab Exam Environment

ROS **Noetic** (Ubuntu 20.04, the last ROS1 distro) + Gazebo 11 + TurtleBot3, in a VS Code dev container.
Everything is stored locally, so **it works with no internet** once built.

## Open it
VS Code → `Ctrl+Shift+P` → **Dev Containers: Reopen in Container**.
(First time: builds the image. After that it's cached; don't run `docker system prune`.)

## Layout
- `catkin_ws/` – your catkin workspace (mounted, so files stay on the host)
- `docs/ros_wiki/index.html` – offline ROS wiki beginner tutorials (★ = the TA's list)
- `docs/ROSSimulationTutorial/` – the simulation tutorial repo (README.MD). Its `catkin_ws/src` holds
  Kinetic-era turtlebot3 sources; **don't copy them into your workspace**: TurtleBot3 is already installed via apt.

## Shell shortcuts (in the container)
- `cm` – catkin_make + source the workspace
- `cw` / `cs` – cd to the workspace / `src`
- `TURTLEBOT3_MODEL=waffle_pi` is already set

## Quick tests
```bash
roscore &                                   # or let roslaunch start it
rosrun turtlesim turtlesim_node             # tutorial 5/6
rosrun turtlesim turtle_teleop_key
roslaunch turtlebot3_gazebo turtlebot3_world.launch
roslaunch turtlebot3_teleop turtlebot3_teleop_key.launch
roslaunch turtlebot3_slam turtlebot3_slam.launch slam_methods:=gmapping
```

## Kinetic → Noetic differences from the tutorial
- Package names use `ros-noetic-*` instead of `ros-kinetic-*` (already installed).
- Python is Python 3. `#!/usr/bin/env python` still works (`python-is-python3` is installed).
  For Python nodes, in CMakeLists use `catkin_install_python(PROGRAMS scripts/talker.py ...)` and `chmod +x` the script.

## If GUI windows don't open
On the host: `xhost +local:` and then rebuild/reopen the container. Test with `xeyes` in the container.
