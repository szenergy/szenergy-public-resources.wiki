A mérést 2020.03.31-én végeztük

**A különböző NDT-ket utólag az autoware node használatával végeztük.**

# GNSS
A GNSS a duro szenzor használatával készült
 ![Figure_5](https://user-images.githubusercontent.com/51919446/84032988-7cac2100-a998-11ea-980e-36f3034d271a.png)
A piros pont a kezdőpont
# NDT GNSS használatával odometria nélkül
![Figure_2](https://user-images.githubusercontent.com/51919446/84028546-330c0800-a991-11ea-92d0-a47525332666.png)


A GNSS zöld vonallal az NDT piros vonallal

A kettő közötti különbségeket ez a hisztogramm mutatja:
![ndt_gnss_compare](https://user-images.githubusercontent.com/51919446/84027180-ddcef700-a98e-11ea-9198-c1ec9bbf9f97.png)
A legtöbb kiugrás 0.2 méter alatt van de van néhány 1 méter körüli eltérés is

# NDT gnss és odometria használatával
Az NDT a narancs vonal
![ndt_gnss_odom](https://user-images.githubusercontent.com/51919446/84027590-82513900-a98f-11ea-8160-fbe9c3e3896c.png)
A két diagramm közötti különbségeket az alábbi hisztogramm mutatja 
![ndt_gnss_odom_compare](https://user-images.githubusercontent.com/51919446/84028180-8f225c80-a990-11ea-95a3-ce120931b678.png)

# NDT GNSS nélkül Odometriával
![Figure_3](https://user-images.githubusercontent.com/51919446/84029759-356f6180-a993-11ea-8364-3f31253121fc.png)
Ahol a zöld görbe a GNSS, a fekete az NDT, a piros pont az NDT kezdőpontja, a két görbe között jelentős különbsségek vannak.
![Figure_4](https://user-images.githubusercontent.com/51919446/84032409-9436da00-a997-11ea-8f7d-e2bf0128840d.png)
A két görbe között 4-5 méteres különbségek is előfordulnak

