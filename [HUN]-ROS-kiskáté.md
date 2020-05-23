# Tartalom

- ROS workspace felépítése
- source-olás

# ROS workspace felépítése
Fő forrás: http://wiki.ros.org/catkin/Tutorials/create_a_workspace

Workspace-ek és ROS fájlstruktúra: http://wiki.ros.org/catkin/workspaces

Specifikáció az elnevezésekre (REP 128): https://www.ros.org/reps/rep-0128.html

A workspace (munkaterület) alapvetően az a fájlstruktúra, amelyben a szoftver fejlesztését végezzük. Általánosan elmondható, hogy a következő fájlstruktúrát szeretnénk tartani (mappák elrendezése):
- __src__ : Forrásfájlok, szkriptek és indítófájlok. Amellett, hogy a programok forrásfájljait tartalmazza, jellemzően itt szoktuk tárolni a kiegészítő forrásokat (launch, YAML paraméter fájlok)
- __build__: a fordítás során keletkező köztes fájlok. Ez alapvetően egy nagyon változó mappa, explicit nem szerencsés semmit sem itt egyénileg elhelyezni.
- __devel__ vagy __install__: a lefordított fájlok és az egyéb telepítendő fájlok. Jellemzőenm

Az ROS a következő toolchaineket alkalmazza az aktuális munkaterület lefordításához:
- __catkin__ (kifejlett, ROS 1 toolchain).
- __colcon__ (jellemzően ROS 2-höz alkalmazott toolchain).
