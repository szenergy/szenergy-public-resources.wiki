

#  Terminál
Terminálban a következő parancsokat kell kiadni:
*  ROS bridge tf és modell gps-el megjelenítéséhez:
```
roslaunch lgsvl_nissanleaf_ros tf_model_bridge.launch
```
**Ugyanez odometriával gps nélkül:**
```
roslaunch lgsvl_nissanleaf_ros tf_odom_model_bridge.launch
```

* /scan topic indításához:
```
roslaunch velodyne_pointcloud VLP16_points.launch
```

* /velodyne topic indításához
```
roslaunch velodyne_pointcloud VLP-32C_points.launch
```
