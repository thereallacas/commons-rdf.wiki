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

## Complexity Trends

Miután azonosítottuk a hotpsotokat a kódban, hasznos információ lehet, hogy az egyes hotspotok hogyan fejlődnek. A Complexity Trends grafikon megmutatja, hogyan változik a hotspot komplexitása a commitok függvényében. A grafikon alapján könnyen megállapíthatjuk, hogy eredményes volt-e egy refaktorálás, illetve ha romlik a kódminőség, akkor az milyen gyorsan fog például sárga hotspotból pirosba váltani.

### Kiértékelés

Minden egyes historikus commitra kiszámítódik a komplexitása, ezt mutatják a grafikonok.

### Példa
[Itt](https://codescene.io/projects/1172/jobs/2423/results/code/hotspots/complexity-trend?name=commons-rdf/api/src/test/java/org/apache/commons/rdf/api/AbstractGraphTest.java) elérhető a projekt legnagyobb hotspotjának a grafikonja. Látjuk, hogy sokkal gyorsabban nő a kód komplexitása, mint a kód hossza. A következő grafikonról azt is leolvashatjuk, hogy a komplexitás és a kódhossz aránya 3.5, szinte a projekt kezdete óta. Mivel piros hotspotról van szó(tehát gyakran fejlesztik), megalapozottan állíthatjuk, hogy nagyon hamar karbantarthatatlanná fog válni a fájl.

## Knowledge Distribution

A csapaton belüli tudáseloszlásról is kaphatunk hasznos adatot. Az eszköz megállapítja, hogy melyik fájlhoz ki ért a leginkább a csapaton belül. Ezt két dolog miatt is nehéz megállapítani:
* A legutolsó pillanatkép a kódról nem elégséges, hiszen lehet, hogy csak változó átnevezés vagy egyéb automatizált műveletet hajtott végre az utolsó comitter
* Amikor teljesen újraírunk egy valaki más által szerkesztett fájlt, az algoritmusnak hiba lenne teljesen elvenni a nyilvántartott tudást az előző fejlesztőtől, hiszen a probléma domain-nel neki is rengeteg tapasztalata maradt

### Felhasználhatóság

Ezek az információk nagyon hasznosak lehetnek, ha egy kolléga távozik a csapatból, mert kiindulópontot ad a csapatnak, hogy a kód melyik részével érdemes kezdeni a knowledge-transfert.


### Példa
A commons-rdf projekt [tudás eloszlásán](https://codescene.io/projects/1172/jobs/2423/results/social/knowledge/by-author) jól látszik, hogy Stian Soiland-Reyes távozása esetén rengeteg tudást kellene átadnia az utódjának és a csapatnak. Természetesen ez azért lehet így mert open-source projektről van szó, ipari projekten az ilyen szintű unikális tudást javallott elkerülni.