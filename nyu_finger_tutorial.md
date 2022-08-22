You can find supplementary code for this tutorial [here](https://github.com/machines-in-motion/nyu_finger_tutorial).

# Setup the PC
Before starting this tutorial, make sure you have setup your PC according the following tutorials

- [Install official Ubuntu image and patch the kernel with preempt-rt](https://github.com/machines-in-motion/machines-in-motion.github.io/wiki/ubuntu_rt_preempt_installation)
- [Install the software stack for NYU Finger](https://github.com/machines-in-motion/machines-in-motion.github.io/wiki/nyu_finger_setup)

# Fast prototyping 
We provide a simple wrapper around the hardware communication APIs for the sole purpose of fast prototyping. This wrapper is not real-time safe and can have undefined behaviors in the face of package loss. **We strongly discourage you from using it for any serious experiments.** However, it is an easy way to check if the robots are correctly connected and functioning.
To initialize the robot, run 
```python
from nyu_finger import NYUFingerReal
robot = NYUFingerReal()
robot.initialize('eth3', [1,2,0]) # ethernet port and motor numbers
```

# Dynamic graph head
## Calibration
## Simple PD control
## Multithreading with ThreadHead
## Seamless simulation with SimHead