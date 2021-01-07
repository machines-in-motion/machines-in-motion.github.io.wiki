# How to chain two ROS 1/2 workspaces?

## Requirements

This tutorial assume you know about [[colcon | use_colcon]] and [[what it is | super_build_and_cmake]].

## What is a workspace?

A workspace folder is defined like so:

```bash
workspace
├── build
├── install
├── log
└── src
```
This way the workspace look for the source in `src`, build them in `build` and install the binaries in `install`.
This all pretty trivial.
Now in the install folder on will see a `setup.bash`.
This file will define a series of environment variables such as:
```bash

```

## Chaining workspaces

## Avantages vs disadvantages

