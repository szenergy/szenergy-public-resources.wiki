![img](img/pcd_example01.png)


https://github.com/lucasw/transform_point_cloud

`transform_point_cloud_py.py`

``` python
self.sub = rospy.Subscriber("left_os1/os1_cloud_node/points", PointCloud2, self.point_cloud_callback, queue_size=10)
```

``` xml
<?xml version="1.0"?>
<launch>

  <node name="transform_point_cloudpy" pkg="transform_point_cloud"
      type="transform_point_cloud_py.py"
      output="screen" >
    <!--<param name="target_frame" value="map_gyor_0" /> -->
    <param name="target_frame" value="map_zala_0" />
    <param name="source_frame" value="left_os1/os1_sensor" />
    <param name="offset_lookup_time" value="0.0" />
  </node>

  <node name="rviz" pkg="rviz" type="rviz"
      args="-d $(find transform_point_cloud)/config/pc3.rviz"
      required="true"
      output="screen">
  </node>

  <node name="rqt" pkg="rqt_gui" type="rqt_gui"
      args="--perspective-file $(find transform_point_cloud)/config/lookup.perspective"
      required="true"
      output="screen">
  </node>

</launch>
```



```
pcl_concatenate_points_pcd *pcd
```


``` 
pcl_voxel_grid output.pcd filtered01.pcd -leaf 0.01
``` 

```
rosrun pcl_ros pcd_to_pointcloud 1601641897667842.pcd _frame_id:=map_zala_0 _interval:=2.0
```


``` xml
<launch>
    <node pkg="pcl_ros" type="pcd_to_pointcloud" name="spawn_pcd_to_pcl" output="screen" args ="/mnt/c/bag/pcd_zala/filtered01.pcd 2.0" >
    <param name="frame_id" value="/map_zala_0" />
    <!--<remap from="cloud_pcd" to="cloud_in" />-->
    </node>
</launch>
```