# Tartalom

- ROS workspace felépítése
- source-olás

# ROS workspace felépítése
Fő forrás: http://wiki.ros.org/catkin/Tutorials/create_a_workspace

Workspace-ek és ROS fájlstruktúra: http://wiki.ros.org/catkin/workspaces

Specifikáció az elnevezésekre (REP 128): https://www.ros.org/reps/rep-0128.html

A workspace (munkaterület) alapvetően az a fájlstruktúra, amelyben a szoftver fejlesztését végezzük. Általánosan elmondható, hogy a következő fájlstruktúrát szeretnénk tartani (mappák elrendezése):
- __src__ : Forrásfájlok, szkriptek és indítófájlok. Amellett, hogy a programok forrásfájljait tartalmazza, jellemzően itt szoktuk tárolni a kiegészítő forrásokat (launch, YAML paraméter fájlok).
  - A csomagok tartalmaznak csomópontokat (futtatható állományok) és (statikus/dinamikus) könyvtárakat. Új csomagokat célszerű a választott toolchain eszközével létrehozni.
- __build__: a fordítás során keletkező köztes fájlok. Ez alapvetően egy nagyon változó mappa, explicit nem szerencsés semmit sem itt egyénileg elhelyezni.
- __devel__ vagy __install__: a lefordított fájlok és az egyéb telepítendő fájlok. Jellemzően válotzó mappa, explicit nem szerencsés itt tárolni saját fájlokat. A lefordított csomópontok (programok), könyvtárak ebben a mappában tárolandók.
  - A könyvtárak a __devel/lib__ mappában.
  - A csomópontok a csomópontot tartalmazó csomag mappájában találhatók.

Az ROS a következő toolchaineket alkalmazza az aktuális munkaterület lefordításához:
- __catkin__ (kifejlett, ROS 1 toolchain). Célszerű a __catkin_tools__ használata a beépített __catkin_make__ helyett (fleixibilisebb fordítás, dependenciák felismerése, stb.)
- __colcon__ (jellemzően ROS 2-höz alkalmazott toolchain).

## Példa: munkaterület létrehozása
Ez gyakorlatilag csak egy új mappa létrehozását jelenti. Például ha a munkaterületünket a _catkin_ws_ mappában szeretnénk elhelyezni (a névválasztás egyéni):
```
mkdir -p ~/catkin_ws/src
```
A munkaterület gyökérmappája a következő paranccsal érhető el:
```
cd ~/catkin_ws
```
A gyökérmappában fordítható újra a munkaterület csomagjai és alapvetően a belépési pontokat is itt tároljuk, határozzuk meg.

## Példa: csomag létrehozása (catkin)
Váltsunk a munkaterület forrásmappájába:
```bash
cd ~/catkin_ws/src
```
Catkin toolchain segítségével hozzuk létre az új csomagot. Szisztematika: csomag elnevezése és a csomag (futás- és fordításidejű) dependenciái. 

Például az __uj_csomag__ csomag dependenciái a __roscpp__ __rospy__ és __std_msgs__:
```
catkin_create_pkg uj_csomag roscpp rospy std_msgs
```
A parancs létrehozza a csomagot az __src__ mappában, minimális esetben egy __package.xml__ és __CMakeLists.txt__ hozzáadásával. Természetesen a csomag dependenciái tovább bővíthetők a package.xml és CMakeLists.txt módosításával.

## Munkaterület (workspace) lefordítása
A munkaterület gyökér mappájában adjuk ki a követekző parancsot:
```
catkin build
```
Megadható az is hogy hány szálon szeretnénk az adott munkaterületet lefordítani. Ez célszerű nagyméretű csomagok esetén - például PCL alapú csomagok. Ha például csak 4 szálon szeretnénk futtatni a fordítást, akkor a --jobs flaget alkalmazzuk:
```
catkin build -j4
```
