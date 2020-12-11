# RAI

## Installation (Ubuntu18.04 Python3)

### From source

```
git clone git@gitlab.is.tue.mpg.de:robotics/treep_robotics.git
treep --clone amd-robot-plotting-framework
cd workspace
colcon build
```
you need to source your workspace to use it.

### From pip (under developement)

Ongoing development but theoretically:
```
pip3 install robotics_analysis_interface
```

## Installation (Ubuntu18.04 Python2)

Download it:
```
git clone git@gitlab.is.tue.mpg.de:amd-clmc/amd-robot-plotting-framework.git
```
Create a [[python2 virual environment|python_virtual_environment]].
The RAI dependencies should already be install in the Python2 virtual environment if follow the above tutorial.
Therefore just execute:
```
source python27/bin/activate
rai
```
This executable explore the current folder for data and therefore fails if it does not find any, please read the Warning/Error message attentively.

Install RAI and dependencies at your virtualenv.
The python3 being the default it causes trouble for now with RAI so the following helps before you run `rai`.

## TODO

- point to the documentation
- Add some screenshots here
- Explain
