![img](img/rviz01a.png)

# Beszámoló és egyéb videó RVIZ beállításai

Cél, hogy *egységes* vizuális megjelenése legyen videóinkank, így következő beállításokat kéjük használni beszámoló, youtube videó, előadás, kép, stb esetén.

## A módszer: közös launch file

A [nissan_leaf_ros](https://github.com/szenergy/nissan_leaf_ros) repo tartalmazza a jármű [3D modellt](https://github.com/szenergy/nissan_leaf_ros/tree/master/nissan_bringup/meshes) és az [RVIZ beállításokat](https://github.com/szenergy/nissan_leaf_ros/tree/master/nissan_bringup/param) is. 

Röviden a lépések `catkin_ws` workspace esetén:
```
cd ~/catkin_ws/src
git clone https://github.com/szenergy/nissan_leaf_ros
catkin build nissan_bringup
source ~/.bashrc
roslaunch nissan_bringup 3d_nissan.launch
```
Megjegyzés: feltételezzük, hogy a bashrc-ben van egy `source ~/catkin_ws/devel/setup.bash` sor. 

Ezutáén így indítható:
```
roslaunch nissan_bringup rviz01.launch
```

## B módszer: manuális beállítások

Nem kötelező a fenti rviz config használata, ugyanaez a kinézet elérhető, csak a következő minimum feltételei vannak:
- 3D leaf modell (pl. `roslaunch nissan_bringup 3d_nissan.launch`)
- fehér háttér
- fix LIDAR színezés tehát `Autocompute Intensity Bounds` hamis, Ousternél az Intensity 0-2000 (min-max), Velodyne esetén 0-200, invert rainbow
  - további infó: [wiki.ros.org/rviz/DisplayTypes/PointCloud](http://wiki.ros.org/rviz/DisplayTypes/PointCloud)
- grid valamelyik global (map) frame-be, opcionálisan (kivétel lehet az autóval mozgó grid, ha kifejezetten az autótól való távolságot szeretnénk szemléttetni)


### Egyéb megjegyzések
- Az Eucledian cluster detect távolásgot jelző markere alapból fehér, ezt célszerű átállítani
- A lanelet markerek fehérek, de ezt is könnyen át lehet állítani 

A következőképp kellene nagyjából kinéznie:

![img](img/rviz01b.png)
