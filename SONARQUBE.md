A SonarQube kódanalizátor eszközt választottuk a projekt statikus kódanalízisének elvégzésére. Használata előtt integrálnunk kellett a mavennel, melyet a maven/conf/settings.xml konfigurációs állományban való új profil felvétele jelentett.
Ezután az analizátor futtatása sikeres volt, felfedett 44 hibát és 192 code smell-t a projektben.

Az így felfedett hibák javítása, és a feladat pontos munkamenete a következő issue alatt követhető: https://github.com/thereallacas/commons-rdf/issues/2
