Follow these instructions to setup the NYU finger on a new PC.

## Setting up the PC

1. Install Ubuntu on the PC. rt kernel is not necessary for the finger. 
2. Clone the ubuntu_installation_scripts package from following link and run the script to install everything (all option) : https://github.com/machines-in-motion/ubuntu_installation_scripts
3. Install these two packages after the installation script finishes. 
```
pip3 install breathe
sudo apt install libcereal-dev libedit-dev doxygen
```

## Installing software for the Robot

4. Create a devel directory (mkdir devel)
5. Clone treep package inside the devel - https://github.com/machines-in-motion/treep_machines_in_motion/
6. Run ```treep --clone-https DG_NYU_FINGER```
7. Inside the CMAKE file of dynamic_graph_manager turn off ros compilation option. 
8. Compile the code. Note : Incase the compile fails the first time, source the workspace and rerun the below command 
```colcon build --cmake-args -DCMAKE_BUILD_TYPE=Release -DPYBIND11_TEST=OFF -DBUILD_TESTING=OFF```
9. Run this command to give jupyter notebook power to communicate with the robot (change python accordingly)
```sudo setcap cap_net_admin,cap_net_raw+ep /usr/bin/python3.8```
10. run a demo to see if everything is fine. 