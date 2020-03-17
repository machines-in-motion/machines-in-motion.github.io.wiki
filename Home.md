Welcome to the machines-in-motion.github.io wiki!

## Catkin

# Compile catkin with python3

To compile your workspace with python3 instead of python3, run

```
catkin build --cmake-args -DPYTHON_EXECUTABLE=`which python3`
```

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