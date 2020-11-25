# Using Catkin

## Description

see [[in this wiki | super_build_and_cmake]] and in the [[ official docuementation | https://catkin-tools.readthedocs.io/en/latest/ ]]

## Compile catkin with python3

To compile your workspace with python3 instead of python2, run

```
catkin build --cmake-args -DPYTHON_EXECUTABLE=`which python3`
```

## Compile dynamic graph with python 2

You will need to use a virtualenv for compiling everything with python two. For this, create a new virtualenv

```
virtualenv --python=/usr/bin/python2.7 python27
source python27/bin/activate
```

Install a few python packages

```
pip install numpy scipy empy pyyaml rospkg catkin_pkg matplotlib vext.pyqt5 enum

```

Then compile your workspace as usual

```
catkin build
```

