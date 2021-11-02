# **WARNING**: Do not use this on robots other than blmc robots for safety reasons.

# Dynamic Graph Head

This tutorial outlines how to program a robot using dynamic graph manager and what is called dynamic graph head (DGH). With DGH it's possible to write controllers fully in python.

The idea behind DGH is to give the minimal tools for python to talk with the dynamic graph manager control process. Such a minimal example looks like this:

```python
import time
from robot_properties_solo.solo8wrapper import Solo8Config
import dynamic_graph_manager_cpp_bindings

# Create the dgm communication to the control process.
head = dynamic_graph_manager_cpp_bindings.DGMHead(Solo8Config.dgm_yaml_path)

# Get a reference to the joint velocities.
joint_velocities = head.get_sensor('joint_velocities')

D = 0.05
dt = 0.001
next_time = time.time() + dt

# In your control loop:
while (True):
    if time.time() >= next_time:
        next_time += dt

        ###
        # Get the latest measurements from the shared memory.
        head.read()

        ###
        # Compute joint torques using D controller.
        tau = -D * joint_velocities
        head.set_control('ctrl_joint_torques', tau)

        ###
        # Write the results into shared memory again.
        head.write()

    time.sleep(0.0001)
```

## Starting your dgh code

At the point of writing, the blmc main DG application has to be started as root user. Therefore, also the python script needs to be started as root user to get access to the shared memory.

Steps to start a script might look like this then:

1. In a first terminal, start the main dgm program for your robot

2. Run calibration or other setup procedures.

3. **Do not start the DG process.** This is as only one control process should be active at a single time and we intend to use DGH

4. In a new terminal, do the following

```bash
$ sudo -s # Stay root user
$ source ~/workspace/install/setup.bash
$ source /opt/openrobots/setup.bash
$ ipython
# From within ipython, run your script then using `run your_script.py`
```

## Putting the control in a thread

If you want to have an interactive prompt from `ipython`, it's necessary to run the controller off the main thread in a different thread.

For managing different controllers, running the controller on a separate thread and doing data logging, you can use the [`ThreadHead`](https://github.com/machines-in-motion/dynamic_graph_head/blob/main/src/dynamic_graph_head/thread_head.py#L24) implemented in the [`dynamic_graph_head`](https://github.com/machines-in-motion/dynamic_graph_head) repo.



