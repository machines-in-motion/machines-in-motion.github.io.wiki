# Installing dependencies 
Make sure you have setup the official Ubuntu image and installed the realtime rt-preempt kernel as instructed [here](https://github.com/machines-in-motion/machines-in-motion.github.io/wiki/ubuntu_rt_preempt_installation).
Additionally, you will need to install Cereal and Doxygen

```bash
$ sudo apt update
$ sudo apt install libcereal-dev doxygen
```

# Launching the hardware

Clone the required repositories:

```bash
$ git clone git@github.com:machines-in-motion/treep_machines_in_motion.git
$ treep --clone DG_NYU_FINGER
$ cd workspace
```

__[NOTE__: At the point of writing you have to checkout the devel branch for the `dynamic_graph_manager` repo manually:

```bash
$ cd src/dynamic_graph_manager
$ git fetch
$ git checkout devel
$ cd ../..
```
__].__

and build them:

```bash
$ source /opt/ros/dashing/setup.bash
$ source /opt/openrobots/setup.bash

$ colcon build --cmake-args -DCMAKE_BUILD_TYPE=Release

$ source install/setup.bash
```

To launch the hardware process for nyu_finger you need to be root. This is as the master-board-sdk requires root access for RAW network traffic. You can switch to root on your terminal using

```bash
# Making shell a root-shell
$ sudo -s
$ source /opt/ros/dashing/setup.bash
$ source /opt/openrobots/setup.bash
$ source install/setup.bash
```

From the root terminal, launch the hardware process for nyu_finger by running the following commands:

```bash
$ cd src/nyu_finger/demos/
$ ipython
# From within ipython execute the following command.
$ run nyu_finger_hwp.py
```

This runs the file `src/nyu_finger/demos/nyu_finger_hwp.py`, which 1) creates a hardware process for the nyu_finger using the `dgm_parameters_nyu_finger.yaml` file and 2) runs the calibration procedure after pressing the enter key at startup.

To start a controller, create a new shell (while keeping the previous one running) and make it a root shell (see above). Then from within the new root-shell, you can run dynamic graph head control code. For instance, to run the example PD to hold the position, run

```bash
# Making shell a root-shell
$ sudo -s
$ source /opt/ros/dashing/setup.bash
$ source /opt/openrobots/setup.bash
$ source install/setup.bash

$ cd src/nyu_finger/demos/
# Launch the ipython terminal and pin it to CPU 4
$ taskset 0x10 ipython
# From within ipython execute the following command.
$ run nyu_finger_dgh.py
```

This runs a PD controller on the PC side. The micro driver cards provide a PD controller build on the cards. You can run the PD controller on the cards by following this example:

```bash
# Assuming you are on a root shell

$ cd src/nyu_finger/demos/
# Launch the ipython terminal and pin it to CPU 4
$ taskset 0x10 ipython
# From within ipython execute the following command.
$ run nyu_finger_dgh.py
```

# Configuration of the setup

The joint offsets used in the calibration step and the name of the network interface to connect with the robot are specified in the package `robot_properties_nyu_finger`. More specifically, you have to edit the file

```
workspace/src/robot_properties_nyu_finger/src/robot_properties_nyu_finger/resources/dynamic_graph_manager/dgm_parameters_nyu_finger.yaml
```

The interface name for communicating with the robot is specified in `hardware_communication/network_id`. The calibration offsets are specified in `hardware_communication/calibration/index_to_zero_angle`.

You can list the interfaces on your computer using `ifconfig -s`.

Whenever you change the configuration file, make sure to rebuild your workspace.

# Calibrating the nyu_finger robot

TODO.
