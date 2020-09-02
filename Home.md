# Welcome to the machines-in-motion.github.io wiki!

# Catkin

## Compile catkin with python3

To compile your workspace with python3 instead of python3, run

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
pip install numpy scipy empy pyyaml rospkg catkin_pkg
```

Then compile your workspace as usual

```
catkin build
```

## Fixing eigen-quadprog

At the point of writing (28 August 2020) the `.pc` file for eigen-quadprog is broken. Therefore

- edit the `.pc` file at `/opt/openrobots/lib/pkgconfig/eigen-quadprog.pc` and add on the lines `Libs:` the string `-leigen-quadprog`
- force catkin recompile with cmake: `catkin build --force-cmake`

# Notes on running software stack on macOS

This installation assumes you are running python3. In addition, it's assumed you have Homebrew installed.

## Install the LAAS packages

```
brew tap gepetto/gepetto
brew install pinocchio gepetto-viewer-corba-python3
````

A few followup steps:

* Fix issues with https://github.com/Gepetto/gepetto-viewer-corba/issues/124#issuecomment-600235430
* If starting `gepetto-gui` displays an error like `"omniorbserver.so" :  "The shared library was not found."` run `ln -s /usr/local/Cellar/gepetto-viewer-corba-python3/5.3.2/lib/gepetto-gui-plugins/omniorbserver.so /usr/local/lib`

## Error "`Python.h` file not found"

In case compiling the workspace fails with the error message

```
`Python.h` file not found
```

you have to export the Python header file. For this, first find the installation folder of `Python.h` from your homebrew distribution:

```
$ brew ls -v python3 | grep Python.h
# Example output
# /usr/local/Cellar/python/3.7.7/Frameworks/Python.framework/Versions/3.7/include/python3.7m/Python.h
```

and then export the folder in the terminal you are calling `catkin build` from, like:

```
$ export CPLUS_INCLUDE_PATH=<folder from last command>
$ catkin build
```