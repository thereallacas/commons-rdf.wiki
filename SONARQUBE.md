A SonarQube kódanalizátor eszközt választottuk a projekt statikus kódanalízisének elvégzésére. Használata előtt integrálnunk kellett a mavennel, melyet a maven/conf/settings.xml konfigurációs állományban való új profil felvétele jelentett:
<profile>
	<id>sonar</id>
        <activation>
		  <activeByDefault>true</activeByDefault>
        </activation>
	<properties>
		  <sonar.host.url>http://localhost:9000</sonar.host.url>
	 </properties>
</profile>
Ezután az analizátor futtatása sikeres volt, felfedett 44 hibát és 192 code smell-t a projektben.
Az így felfedett hibákból kiválasztottunk kettőt, melyeket kijavítottunk (lásd az issuet: https://github.com/thereallacas/commons-rdf/issues/2).
A SonarQube újrafuttatása után már csak 42 hibát talált, tehát sikeresnek ítélte a változtatásokat.