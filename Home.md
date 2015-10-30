# dojo-base 
## webjar om het builden van projecten met dojo te versnellen

### Probleem
De standaard dojo webjar is erg groot en bevat veel wat niet wordt gebruikt in onze projecten (bijvoorbeeld (digit en dojox). Dit veroorzaakt een aanzienlijk vertraging bij het builden van de project met dojo.

### Oplossing
Een eigen IDgis webjar (nl.idgis.webjars.dojo-base) met hierin enkel en alleen de dojo-core (dojo.js) en een selectie van overige dojo directories/files. 

### Realisatie 
Een maven project die mbv org.codehaus.mojo wagon-maven-plugin de complete dojo.zip download die vervolgens met de maven-antrun-plugin wordt ge-unzipt. De benodigde files worden naar een destination directory gekopieerd ${project.build.outputDirectory}/META-INF/resources/webjars/${project.artifactId}/${upstream.version}.
Alle files die op de /META-INF/resources/webjars directory tercht komen worden automatisch ingepakt als web jar.

### Versie nummering
Het versie nummer van het project is als volgt opgebouwd {dojo-versie}-{idgis nummertje 1 t/m....}

### Deploy locatie
De webjar wordt gedeployed in de nl.idgis.webjars package


