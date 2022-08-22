You can find supplementary code for this tutorial [here](https://github.com/machines-in-motion/nyu_finger_tutorial).

# Setup the PC
Before starting this tutorial, make sure you have setup your PC according to the following tutorials

- [Install official Ubuntu image and patch the kernel with preempt-rt](https://github.com/machines-in-motion/machines-in-motion.github.io/wiki/ubuntu_rt_preempt_installation)
- [Install the software stack for NYU Finger](https://github.com/machines-in-motion/machines-in-motion.github.io/wiki/nyu_finger_setup)

# Connect your robot
TODO

# Fast prototyping 
We provide a simple wrapper around the hardware communication APIs for the sole purpose of fast prototyping. This wrapper is not real-time safe and can have undefined behaviors in the face of packet loss, which may damage the robot. **We thus strongly discourage you from using it for any serious experiments.** However, it is an easy way to check if the robots are correctly connected and functioning.
To initialize the robot, run 
```python
from nyu_finger import NYUFingerReal
robot = NYUFingerReal()
robot.initialize('eth3', [1,2,0]) # ethernet port and motor numbers
```
Note that you need to create a separate wrapper for each NYU Finger robot. To initialize the robot, you need to know the Ethernet port the robot is connected to and the motor numbers. The motor numbers depend on the wiring but they are usually written on the robot if it is built by us. Finding the Ethernet port is a bit trickier as you may need to do a bit trial-and-error: first, open a terminal window and type
```bash
netstat -i
```
This will list all of your network interfaces. The ```Kernel``` column shows the interface name and the ```RX-OK/ERR/DRP/OVR``` columns give statistics about the packets that have been received by the interface. ```OK``` stands for packets correctly received. The interface that the robot is connected to should behave as such: 1) when the robot is turned off, the number of the received packets does not change 2) when the robot is switched on, the number of the received packets increases. This way, you can find the Ethernet port connected to the robot. We recommend doing this for one robot at a time.

Once the robot is successfully initialized, the LED light should turn to green from red. Now you can perform some basic operations such as reading joint measurements and sending control torques
```python
q, dq = robot.get_state()
robot.send_joint_torque(tau)
``` 

For more information, refer to this [Jupyter notebook](https://github.com/machines-in-motion/nyu_finger_tutorial/blob/6121efcbb65683241b3d5f51628849037c93cbc9/trifinger_prototyping_wrapper.ipynb)

# Dynamic Graph Manager (DGM) and Dynamic Graph Head (DGH)

To properly communicate with the robot and use advanced functionalities, we use DGM and DGH. A general tutorial for DGH can be found [here](https://github.com/machines-in-motion/machines-in-motion.github.io/wiki/dgm_head). We provide a gentle introduction using the NYU TriFinger robot as an example.

## Calibration
DGM implements a [calibration process](https://github.com/open-dynamic-robot-initiative/open_robot_actuator_hardware/blob/master/mechanics/general/robot_calibration.md#robot-calibration) for the robot by finding the closest encoder index for each joint. However, to do this you will need to find the index offsets first and update the configuration YAML files accordingly (you only need to do this once.)
## Simple PD control
## Multithreading with ThreadHead
## Seamless simulation with SimHead