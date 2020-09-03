# LAAS

## Clone LAAS Packages
Go to your workspace.

```
# rename your workspace folder
mv workspace workspace_cp
# clone the LAAS repositories in workspace_laas/
treep --clone ALL_LAAS
mv workspace workspace_laas
# source only ros
source /opt/ros/melodic/setup.bash
# build
cd workspace_laas
catkin config --install -DINSTALL_DOCUMENTATION=OFF -DCMAKE_BUILD_TYPE=Release -DPYTHON_EXECUTABLE=/usr/bin/python2
catkin build
cd -
# mv back your own workspace
mv workspace_cp workspace
# source the laas worskpace
source workspace_laas/install/setup.sh
# build your workspace
```

## Troubleshooting section:
```
# fix the installation
cd workspace_laas/install/lib/python2.7/dist-packages/dynamic_graph/sot
cp core/admittance_control_op_point/__init__.py tools
cd -
# fix dynamic graph data storage bug
cd workspace_laas/not_catkin/third_party/laas/dynamic-graph
wget https://raw.githubusercontent.com/machines-in-motion/machines-in-motion.github.io/master/small_patches/trace.patch
git apply trace.patch
#fix sot-dynamic-pinocchio
cd workspace_laas/src/not_catkin/third_party/laas/sot-dynamic-pinocchio/
git checkout devel
git pull origin devel
```

# RAI
Install RAI and dependencies at your virtualevn.
```
export PYTHONPATH=/usr/lib/python2.7/dist-packages:$PYTHONPATH
```




