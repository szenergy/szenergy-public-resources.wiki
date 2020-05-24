# Tartalomjegyzék
- [ROS Pluginek](#ROS-Gazebo-pluginek)

# Színterek és modellek
A Gazebo egy általános használatú robot szimulátor. A legfontosabb csoportosításai a szimulátor elemeinek:
- __Modell__: a szimulátor berendezett objektumai.
- __Színtér (világ)__: a szimulátorban lévő objektumok összessége, kiegészülve olyan információkkal, mint megvilágítás, földrajzi információk esetleg referencia más világokra.

# ROS Gazebo pluginek
A Gazebo kezdetektől fogva összefonódott az ROS-el, már szinte alapértelmezett szimulátor lett. Szükséges a szimbiózis miatt alapvető dolgok tisztázása:
- A Gazebo külső programokkal való összekötésben a következő lehetőségeket kínálja fel:
  - Plugin alapú, vagyis a szimulátorba beépülő modul. Ezt a szimuláció elindításkor tölti be. A Gazebo hatáskör (scope) szempontjából két csoportot különböztet meg:
    - __Modell plugin__: a betöltött modellhez tartozó plugin.
    - __Világ plugin__: a betöltött színtér 
  - Kliens alapú: a Gazebo komm. interfészét használja fel külső  (ZeroMQ/Protobuf alapú).

- Az ROS pluginek ROS csomagként fordíthatók le. A pluginek ilyenkor a munkakörnyezet __devel/lib__ könyvtárában elérhetők fordítást követően.
  - Ennek megfelelően a munkakörnyezet belépési pontjai és elérési útvonalai elérhetők kell, hogy legyenek Gazebo számára is. Általában a munkakörnyezet beállítása elegendő erre. Emlékeztetőül, ez a következő parancs kiadását jelenti (például a __catkin_ws__ munkakörnyezetben):
```bash
source ~/catkin_ws/devel/setup.bash
```

További információ a Gazebo pluginek-ről:
- Tutorial: http://gazebosim.org/tutorials/?tut=plugins_hello_world
- ROS Gazebo tutorial: http://gazebosim.org/tutorials?tut=ros_gzplugins
