This page summarizes the version handling processes for all Autonomous function development.
The version handling tool is Github. The process includes the following subprocesses:
1. Repository handling strategy
2. Branching strategy
3. Master repo - subrepo strategy
4. Release concept
5. Tagging concept

Initial state of repositories:
different ROS nodes exist, mostly in separate repositories. Each repository contains given type of software functionality, mostly developed by separate persons. In certain cases, one repository contains the work of multiple persons.
The developed functionalities / ROS node means a software component, which cannot be used on its own. Therefore it is necessary to know which function we shall use the given component (component = e.g. sensing, function = e.g. parking mission).

Repository handling strategy
We must develop a given component in its own repository. E.g. lane edge detection which takes inputs from sensing and returns outputs to planner is a separate ROS node, which is included in the szenergy_parking_challenge repository. The developer(s) of this component must work in this repository.
If we want to develop / integrate a functionality (e.g. parking mission) we must establish a master repository (parking_master_repo) with the naming convention of xxx_master_repo. This repository is not a developer repository, therefore it shall not directly contain code under development. It can only contain documentation (or other description file) which is valid for the entire functionality. The master_repo must include submodules /subrepos 