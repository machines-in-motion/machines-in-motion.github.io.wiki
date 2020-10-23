# What is a CMake module?

## catkin

## ament_cmake and ament_package

# What is a super build?

## catkin-tools

## colcon

### Description

### Usage

In order to build you workspace using colcon you need to go to your workspace root and perform:
```bash
colcon build
```
See `colcon build -h` for how to build just a package selection.

To build and run the unit-tests:
```bash
colcon test 
```
with verbose output:
```bash
colcon test --event-handlers console_direct+
```
for selected package(s):
```bash
colcon test --packages-select package_name --event-handlers console_direct+
```
