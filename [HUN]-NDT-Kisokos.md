# Autoware NDT térkép készítés
Autoware.ai 1.13 verzióhoz. Az angolnyelvű leírás itt érhető el:

https://autowarefoundation.gitlab.io/autoware.auto/AutowareAuto/ndt-review.html

A térképet rosbag fájlból lehet készíteni a **runtime manager** segítségével.
A térkép készítésének menete:
1. A _simulation_ fülön töltsük be a rosbaget, indítsuk el majd nyomjunk rá a Pause-gombra mikor a playing 0-1%-on áll.
1. A _setup_ fülön nyomjunk rá a TF gombra és a Vehicle Model-re ( csak a _robot_description_ paramétert adja meg)
1. Az ndt_mapping bemenetként node csak a _/points_raw_ topicot fogadja el. Ha egyesített pontfelhőt használunk a _points_concat_ node kimenete legyen ez. Egyébként használjuk a topic_tools relay -t a topic átnevezéséhez.
1. A paraméterek beállítása után pipáljuk ki az _ndt_mapping_ checkboxot a _computing_ fülön.
1. Indítsuk el újra a _simulation_ fülön a rosbaget, majd nyomjunk rá a Pause-ra mielőtt a playing elérné a 100%-ot 
1. **Várjuk meg amíg a térkép elkészül**. A térképet .pcd fájlként menteni tudjuk. A mentést az ndt_mapping pararméterei alatt található PCD OUTPUT gombal tudjuk elvégezni.

**A térkép betöltése:**
1. A runtime manager _map_ fülén, a ref gomb segítségével válaszuk ki a .pcd fájlt, majd nyomjuk meg a Point Cloud gombot.
1. A betöltés után a térkép a _/points_map_ topicon lesz elérhető.

### NDT_mapping paraméterek:
* **Resulution**: A térkép felbontása [m], alap érték 1 méter
* **Step Size**: Az iterációk közötti érték növekedés [m], alap érték 0.1 méter
* **Transformation Epsilon**: Konvergencia határérték [m], alap érték 0.01 méter
* **Maximum Iterations**: Iterációk számának maximuma [db], alap érték 30
* **Leaf Size**: Voxel szűrő mérete [m^3], alap érték 1 m^3
* **Minimum Scan Range**
* **Maximum Scan Range**

**megjegyzés**: A térképezéshez a _pcl_generic_ módszer volt a leghatékonyabb
   

# Autoware NDT lokalizáció (Nissan Leaf)
Az NDT egy illesztési eljárás, ami egy referencia pontfelhőhöz igazítja az aktuálisan mérhető pontfelhőt, aminek eredménye egy homogén transzformáció.

Esetünkben Nissan Leaf járművön a következő lépésekre van szükség a lokalizáció előállításához:
1. Pontfelhő egyesítése
1. Meglévő pontfelhő alapján referencia pontfelhő előállítása (ndt_mapping). Ez előállhat akár egy ROSBAG fájl alapján is.
1. Referencia pontfelhő felhasználása transzformáció illesztésére futásidőben.
1. Szűrés Kálmán szűrő segítségével.

Megjegyzendő, hogy a transzformációs fa, másképp fog alakulni ebben az esetben:
- A szenzorok statikus transzformációi maradnak a korábban megszokott módon.
- A __map__ koordinátapont jelöli az UTM koordinátarendszerben az elhelyezkedést.
- A __map->base_link__ transzformációt a választott lokalizációs eljárás, esetünkben az NDT matching vagy a Kálmán-szűrő fogja előállítani.
- A GPS direkt szenzoros forrás, tehát ebből nem célszerű a base_link transzformációt levezetni (bármennyire is pontos, mint például Novatel). A GPS szenzor egy külön transzformációt a __map->gps__ transzformációt fogja előállítani.
- A __current_pose__ topik vagy az NDT, vagy a Kálmán-szűrő kimenete. A GNSS kimenete a _gnss_pose_.

## Pontfelhők egyesítése
Cél a két Ouster LIDAR pontfelhőjének egyesítése, ami a következő topikokat takarja:
- /left_os1/os1_cloud_node/points 
- /right_os1/os1_cloud_node/points

A választott __localizer_frame__: _base_link_

A kimeneti topic:
- _/points_concat_

A launch fájl, ami elindítja a konkatenálást runtime manager használata nélkül:
```bash
roslaunch nissan_autoware_launch points_concat_all.launch
```

# Voxel szűrés
A két LIDAR hatalmas adatmennyiségben állít elő adatot, ami nem feltétlenül szükséges egy transzformáció előállításához. Esetünkben a következő paraméterezése a szűrésnek megfelelő az NDT működtetéséhez:
- **bemenet**: Az egyesített pontfelhő topicja, alapesetben _/points_concat_
- Voxel levél méret [méterben]:
  - valós online teszten a megfelelő érték 2.5 volt 
  - 3.15 és 4.15 is tesztelve lett, ezek kicsit pontatlanabb eredményt adnak.
  - 5m felett nem működőképes.
- Measurement Range (mérési hatótáv) : 200 m

A szűrt pontfelhő a __filtered_points__ topikon elérhető.

A launch fájl, ami elindítja a voxel szűrést runtime manager használata nélkül:
```bash
roslaunch nissan_autoware_launch nissan_voxel_filter.launch
```

# NDT lokalizáció (ndt_matching)
Runtime manager segítségével indítsuk el az __ndt_matching__ programot:

- **Kezdeti érték:**
**Ha a kezdeti érték nem megfelelő, kicsi az esély a megfelelő a lokalizációra!**
A kezdeti érték 2 módon adható meg:
  - A map frame-ben való koordináták megadásával
  - Megfelelő GNSS forrás esetén beállítható a GNSS alapján történő póz beállítás, 
    - A gnss csak akkor működik megfelelően ha a .pcd térkép UTM koordináta rendszerben van.
      A térkép középppontját eltolni ezzel a node-al tudjuk, ahol az értékek a gnss_pose kezdeti értéke:
```bash
 $ pcl_transform_point_cloud input.pcd output.pcd -trans dx,dy,dz -quat w,x,y,z
```

- Iterációk max száma: 50
  - 30-40 mellett referencia ROSBAG-en működött.
- Odometria segítségével stabilizálható a becslés (_Use odometry_ checkbox). Ez olyankor probléma, ha olyan helyen vezetünk, ahol a LIDAR alacsony intenzitású mértékeket mér (pl. üvegfalak). A bemeneti sebesség előállítható saját kinematikai modell, vagy a __can2odom__ Autoware node segítségével.
- **Error Threshold**: Tűréshatár, minél nagyobb az érték annál pontatlanabb a lokalizáció, de a túl kicsi érték is megátolhatja a lokalizáció létrejöttét. alap érték: 1
* **Resulution**: A térkép felbontása [m], alap érték 1 méter
* **Step Size**: Az iterációk közötti érték növekedés [m], alap érték 0.1 méter
* **Transformation Epsilon**: Konvergencia határérték [m], alap érték 0.01 méter

A Lokalizációhoz a _pcl_anh_ vagy a _pcl_anh_gpu_ módszer ajánlott

### Bemenetek
Az __ndt_matching__ a következő topikokon vár üzeneteket:
- __filtered_points__: szűrt pontok (pl.: __voxel_grid_filter__), pontfelhő
- __points_map__: referencia pontfelhő (__ndt_mapping__ eredménye).

Opcionális:
- __gnss_pose__: GNSS szenzor által előállított referencia póz.
- __vehicle/odom__: jármű kinematikai modell alapján számolt odometria.
- __imu_raw__: állítható, IMU bemenet (elég sok IMU forrás rendelkezésre áll)

### Kimeneti topikok (a lista nem teljes):
- __ndt_pose__: az NDT eljárás által megbecsült póz.

Ellenőrizzük az _ndt_pose_ topik kimenetét! Ha közel a GPS-hez hasonló értéket kapunk, rendben vagyunk!

Ellenőrzés a __pose_eval.py__ script segítségével (NDT és Kálmán-szűrő által előállított póz is ellenőrizhető).

# GPS vs NDT
 
-  A rosbagből utólag előállított NDT (gnss kezdeti pozíció használatával):  
A 3 görbe egymáshoz közel van viszont az ndt nincs tökéletesen paraméterezve 
![ndt_nova_gnss_good](https://user-images.githubusercontent.com/51919446/82920315-6f923980-9f77-11ea-9b65-a23e14ab150f.png)

- Az online mérésből készült NDT:
**Megjegyzés:**: Az NDT alpvetően a map .pcd koordináta rendszerbe lokalizál az origo [0,0,0,0,0,0] vektor. A gps el való összevetéshez az origót az _/gnss_pose_ kezdeti értékébe toltuk. Az ndt elcsúszását  eltérését ez okozza.
![ndt_gnss_nova3](https://user-images.githubusercontent.com/51919446/82911318-078a2600-9f6c-11ea-82d8-05384ded00d3.png)


# Összegzés
Launch fájlok kezeléséhez a következő repót kezeljük: https://github.com/szenergy/nissan_leaf_ros

A wiki oldalt @umiklos mérései alapján, @kyberszittya és @umiklos állította össze.

Utolsó módosítás: 2020.05.26