# Launching the hardware

Clone the required repositories and build them

```bash
$ treep --clone BLMC_ROBOTS
$ cd workspace

$ source /opt/ros/dashing/setup.bash
$ source /opt/openrobots/setup.bash

$ colcon build

$ source install/setup.bash
```

To launch the dgm on solo12 you need to be root. This is as the master-board-sdk requires root access for RAW network traffic. You can switch to root on your terminal using

```
$ sudo -s
$ source /opt/ros/dashing/setup.bash
$ source /opt/openrobots/setup.bash
$ source install/setup.bash
```

From the root terminal, launch dynamic graph manager for solo12 by running

```bash
$ ros2 run dg_blmc_robots dg_main_solo12
```

To start the dynamic graph process, source the `setup.bash` scripts in a different terminal and run

```bash
$ ros2 service call /dynamic_graph_manager/start_dynamic_graph  std_srvs/srv/Empty
```

To run the calibration on the robot, execute in the non-root terminal

```bash
$ ros2 service call /dynamic_graph_manager/calibrate_joint_position mim_msgs/srv/JointCalibration
```

To load a python script on the control process, run

```bash
$ ros2 run dynamic_graph_manager remote_python_client <your_script>.py 
```

Note that the current working directory of the python process is specify by the folder you launched the `dg_main_solo12` application in.