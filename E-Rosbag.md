# How to open rosbag files

The log data is in .bag format, the standard logging format for ROS. To simply view and play the data Foxglove Studio is the easiest solution. It works on Windows, Linux and Mac. Another popular option is MATLAB. The data can be imported, viewed and edited in MATLAB. If you are familiar with ROS C++ or python can be a good option too. Python also offers possibilities top open the rosbags without ROS, similarly to MATLAB. The postprocessed 3D pointcloud data is in .pcd (Point Cloud Data) file format, it is a common format used inside Point Cloud Library (PCL). Also pcd can be imported easily to MATLAB / python.

Here are some example rosbags: https://github.com/szenergy/szenergy-utility-programs/tree/master/bag_scripts

![img1](https://raw.githubusercontent.com/szenergy/szenergy-public-resources/master/img/dataset-animation01.gif)

# MATLAB
- https://www.mathworks.com/help/ros/ref/rosbag.html
- https://github.com/szenergy/szenergy-utility-programs/blob/master/bag_scripts/rosbagdisplay.m
- https://github.com/szenergy/szenergy-utility-programs/blob/master/bag_scripts/rosbagcamandlidar.m
- https://github.com/szenergy/szenergy-utility-programs/blob/master/bag_scripts/rosbagxyvp.m

# C++
- http://wiki.ros.org/ROSNodeTutorialC%2B%2B

# Python
- https://github.com/jmscslgroup/bagpy
- http://wiki.ros.org/rosbag/Code%20API
- https://github.com/szenergy/szenergy-utility-programs/blob/master/bag_scripts/rosbaginfobagpy.py
- https://github.com/szenergy/szenergy-utility-programs/blob/master/bag_scripts/rosbaginfoimagedisplay.py
- https://github.com/szenergy/szenergy-utility-programs/blob/master/bag_scripts/changetimestamp.py
- https://github.com/szenergy/szenergy-utility-programs/blob/master/bag_scripts/changetopics.py
- https://github.com/szenergy/szenergy-utility-programs/blob/master/bag_scripts/gpshistogram.py

# Foxglove Studio
- https://foxglove.dev/download
- https://foxglove.dev

# Plotjuggler
- https://github.com/facontidavide/PlotJuggler
- https://www.plotjuggler.io/