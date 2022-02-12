# Über COVIR - Covid-19 Increased Risk Facts
COVIR unterstützt Mediziner im ambulanten und klinischen Bereich dabei, anhand von ML ermittelten Faktoren, Covid-19 erkrankte Patienten schnell und möglichst eindeutig zu identifizieren. Unter der Annahme, dass noch keine Antigen- oder PCR-Tests verfügbar sind, sollen die Erkenntnisse zu COVID-19-positiven Patienten alleinig von Patientenstammdaten sowie Befunden abhängig gemacht werden.

# Hypothesen
1. Geriatrische Patienten (65+) erkranken häufiger an Covid-19.
2. Kardial vorerkrankte Patienten erleiden häufiger einen schweren Verlauf mit Covid-19.
3. Patienten mit Fieber, Hypoxämie und Tachykardie haben eine hohe Wahrscheinlichkeit an Covid-19 erkrankt zu sein.
4. Influenza-immunisierte Patienten erkranken weniger häufig an Covid-19.
5. Die Mortalität von Covid-19 ist geringer als 5%

Definition "schwerer Verlauf":
* Behandlungsdauer > 6 Tage (siehe careplans)
* Intubation erfolgt (siehe code 371908008 + reason code 389087006 aus procedures)
* Art der Aufnahme (stationär + emergency aus encounters)

# Annahmen und Einschränkungen
Folgende Annahmen wurden hierbei getroffen:
* Die Patientendaten sind generiert und damit fiktiv, auf eine üblicherweise erforderliche Anonymisierung wurde im technischen Teil verzichtet
* Es wurden lediglich die Hypothesen 1, 3 und 5 umgesetzt