## Kódanalízis Codescene.io segítségével

A Codescene egy alfa fázisban lévő kódanalizátor, ami (a Sonar-ral szemben) a kódbázis jelenlegi állapota helyett a **kód változása alapján** határoz meg hasznos metrikákat.

## Első benyomás
Miután ráfuttattuk a projektre, rengeteg olyan metrikát kaptunk amiről azelőtt még nem is hallottunk, így nekiálltunk megtanulni a dokumentációból.

## Hotspotok
Az eszköz megtalálja azokat a komplex fájlokat, amikkel gyakran dolgozunk. Ezeket hívjuk hotspotoknak. 

### Priorizálás
Az így megtalált hotspotokat végül a Codescene algoritmusa priorizálja, az alábbi szempontok alapján:
* A hotspotnak szükségszerűen meg kell változnia, ha bizonyos más modulok változnak
* A hotspot változása hány fejlesztőre van hatással, közvetve vagy közvetlenül
* A hotspot változása szűk keresztmetszet-e több fejlesztő összehangolása esetén

### Kategoriák
Az algoritmus a veszélyesebb hotspotokat két kategoriába sorolja:
* A piros kategoriába eső hotspotok komplexitásának csökkentését erősen javasolják, mert a jövőben megtérül 
* A sárga kategoriába olyan hotspotok kerülnek, amikre szintén érdemes odafigyelni, mert valós probléma lehet azokkal is, ám nem olyan súlyosak mint a piros hotspotok

### Felhasználás
**Fejlesztőnek**: A hotspotok segítségével megtalálhatjuk és javíthatjuk a nehezen karbantartható részeket (olyan komplikált kódokat, amikkel sokszor kell dolgoznunk).

**Code Reviewernek**: Mivel egy code review elég költséges művelet, a hotspotok elég jó kiinduló pontok lehetnek a reviewer számára.

**Tesztelőnek**: A hotspotok megmutatják a tesztelőnek a kódnak azon részeit, amin sok fejlesztői tevékenység van, de nem túl stabilak.

