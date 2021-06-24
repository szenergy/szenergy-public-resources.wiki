Ebben a wiki bejegyzésben az egyszerű elekerüléses feladat LIDAR detektálójának kimeneti topicjait írjuk le.

# Topicok

![img](img/scene01.gif)

A LIDAR alapú detektálásnál a klaszterező (eucledian_cluster_detect) két fontos topicot hírdet:
- `/detection/lidar_detector/objects` topic, melynek típusa: `autoware_msgs/DetectedObjectArray`
- `/detection/lidar_detector/objects_markers` topic, melynek típusa: ` visualization_msgs/MarkerArray`: ebben a topicban külön namespace-el szerepelnek a objektumok középpontjai (kék gömb az animáción), meg a lidartól való távolságuk (fehér text az animáción), illetve a befoglaló poligon (zöld poligonok az animáción)

## Üzenetek felépítése

### `rosmsg show autoware_msgs/DetectedObjectArray`
``` r

```
### `rosmsg show visualization_msgs/MarkerArray`
``` r

```
## Példa a topicok tartalmára
