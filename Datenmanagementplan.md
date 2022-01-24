# 1. Administrative Daten

<table>
  <tr>
   <td>
Projekt ID
   </td>
   <td>WS21-22-TeamB
   </td>
  </tr>
  <tr>
   <td>Projektname
   </td>
   <td>COVIR
   </td>
  </tr>
  <tr>
   <td>Projekttitel
   </td>
   <td>Covid-19 Increased Risk Facts
   </td>
  </tr>
  <tr>
   <td>Projektbeschreibung mit Datensatzbeschreibung
   </td>
   <td>
<em>Warum werden Daten erhoben ?</em><p>
<em>Für wen nützlich ?</em><p>
COVIR unterstützt Mediziner im ambulanten und klinischen Bereich dabei, anhand von ML ermittelten Faktoren, Covid-19 erkrankte Patienten schnell und möglichst eindeutig zu identifizieren.<p>
Die Analyse basiert auf generierten Daten des Synthea-Projekts. Diese Datengrundlage bietet einige Vereinfachungen in der Herangehensweise. Es wird weder das Einverständnis der Patienten benötigt, noch ein Votum der Ethik-Kommission.<p>
Folgende Hypothesen sollen überprüft werden:<p>
1. Geriatrische Patienten (65+) erkranken häufiger an Covid-19.<p>
2. Kardial vorerkrankte Patienten erleiden häufiger einen schweren Verlauf mit Covid-19.<p>
3. Patienten mit Fieber, Hypoxämie und Tachycardi haben eine hohe Wahrscheinlichkeit an Covid-19 erkrankt zu sein.<p>
4. Influenza-immunisierte Patienten erkranken weniger häufig an Covid-19.<p>
<p>
"Schwere Verläufe" werden dabei folglich definiert:<p>
- Behandlungsdauer > 6 Tage (siehe careplans)<p>
- Intubation erfolgt (siehe code 371908008 + reason code 389087006 aus procedures)<p>
- Art der Aufnahme (stationär + emergency aus encounters)<p>
   </td>
  </tr>
  <tr>
   <td>Projektlaufzeit (Beginn/Ende)
   </td>
   <td>04.01.2022 - 14.02.2022
   </td>
  </tr>
  <tr>
   <td>Forschungsförderer und –programm bzw. Eigenfinanzierung
   </td>
   <td>Die Forschung erfolgt in Eigenfinanzierung.
   </td>
  </tr>
  <tr>
   <td>Projektleiter
   </td>
   <td>Maximilian Fünfgeld
   </td>
  </tr>
  <tr>
   <td>Studienleiter (Principal Investigator), falls bekannt ORCID
   </td>
   <td>n.a.
   </td>
  </tr>
  <tr>
   <td>Zuständige Ethikkommission, \ Votum
   </td>
   <td>n.a.
   </td>
  </tr>
  <tr>
   <td>Relevante Policies (falls vorhanden)
   </td>
   <td>
<em>Research Data Policy:</em><p>
<em>Richtlinien für das Management von Forschungsdaten</em><p>
<em>Z.B. DIZ Geschäftsordnung/Nutzungsordnung</em><p>
<p>
?<p>
   </td>
  </tr>
  <tr>
   <td>Zu beachtende Vorgaben von Dritten, optional
   </td>
   <td>n.a.
   </td>
  </tr>
  <tr>
   <td>Geplantes Publikationsdatum / Zeitraum der Datenpublikation
   </td>
   <td>14.02.2022
   </td>
  </tr>
  <tr>
   <td>Geplante Kosten (falls Kosten nicht durch Dritte getragen werden, z.B. für Datenmanagement (FAIRe Daten), Archivierung)
   </td>
   <td>keine
   </td>
  </tr>
  <tr>
   <td>Datum der Erstellung/Änderung DMP, Version
   </td>
   <td>
<em>&lt;18-01-2022, Version 1.0, Tanja Lüthi></em><p>
<em>&lt;22-01-2022, Version 1.1, Marisa Ries></em><p>
   </td>
  </tr>
</table>




## 2. Verantwortlichkeiten (Kontaktdaten)

<table>
  <tr>
   <td>
Rolle
   </td>
   <td>Name / Kontaktdaten
   </td>
   <td>Kommentar
   </td>
  </tr>
  <tr>
   <td>Arzt
   </td>
   <td>
Marisa Ries<p>
Arcus Sportklinik Pforzheim<p>
Rastatter Str. 17-19<p>
75179 Pforzheim<p>
marisa.ries@master-bids.de
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>
<em>DIZ, optional?</em><P>
<em>Datenmanager?</em><P>
   </td>
   <td>Tanja Lüthi
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>
<em>DIZ, optional?</em><P>
<em>Datenmanager?</em><P>
   </td>
   <td>Lukas ?
   </td>
   <td>Organisation des Datenmanagements und der sicheren Speicherung und Langzeitarchivierung der generierten digitalen Forschungsdaten
   </td>
  </tr>
</table>



## 3. Datenmanagement

### 3.1 Datenerhebung (Daten generieren und bearbeiten)

#### Beschreibung der zu erhebenden Forschungsdaten
Die Analyse basiert auf generierten Daten des Synthea-Projekts. Übliche Regelungen zur Verarbeitung von Gesundheitsdaten (nach DSGVO) entfallen daher bei diesem Projekt. Ebenso sind Einwilligungen von Patienten zur Verwendung von Daten nicht notwendig.

#### Folgende Variablen werden erhoben:
Zur Klärung der aufgestellten Hypothesen werden folgende Daten erhoben:
* Patientenstammdaten
* Daten zu medizinischen Untersuchungen (z.b. Grund/Art der Untersuchung, festgestellte Symptome, etc..)
* Laborwerte von Patienten, die im Nachgang zu einer Untersuchung erhoben und festgestellt werden
* Angewandte medizinische Behandlungsmethoden
* Medikamentengaben und Impfungen
* Implantierte medizinische Geräte (z.b. Stents, Herzschrittmacher, etc.)

Eine detaillierte Dokumentation der Datenstruktur und Datentypen wird auf der Seite [Quelldatenmodell](https://github.com/Fuenfgeld/DMA2022TeamB/wiki/Quelldatenmodell) bereitgestellt.

#### Verarbeitungsschritte der Rohdaten und Datenanalyse
Üblicherweise müssen Rohdaten aufwendig aufbereitet werden, damit diese im Rahmen einer wissenschaftlichen Untersuchung konsistente und unverfälschte Ergebnisse liefern. Dazu zählt
* Transformation in einheitliches Datenformat
* Bereinigung von Daten (eventuell Füllen von Lücken, korrigieren von Datenfehlern, etc.)
* Normierung von Daten (falls Werte in verschiedenen Maßeinheiten vorliegen oder unterschiedliche Skalen verwendet wurden).
* Anonymisierung oder Pseudonymisierung von Daten zum Schutz der originären Patienten

Die Verwendung von synthetisch erzeugten Daten, welche nach einheitlichen Regeln generiert werden, machen die oben beschriebenen Maßnahmen zur Sicherung der Datenqualität überflüssig.

Die statistische Analyse erfolgt mit …<TODO>

#### Maßnahmen zur Qualitätssicherung
Qualitätssicherung muss unter den Aspekten Struktur und Semantik betrieben werden.
Strukturelle Qualitätssicherung wurde im obigen Absatz beschrieben. Da die verwendeten Daten generiert sind, werden keine Schritte notwendig.
Semantische Qualitätssicherung dient der Klärung, ob die erhobenen Daten zur Analyse der aufgestellten Hypothesen taugen oder nicht. Hier ist vor allem eine ausreichende Datenvarianz sowie notwendige Attribute zu berücksichtigen. Die semantische Qualität der Daten wurde Stichprobenhaft mittels SQL Anfragen geprüft und für gut befunden. 

### 3.2. Datenspeicherung und Datenzugriff


#### Datenorganisation inklusive Versionierung

Die Ordnerstruktur ist hierarchisch klar organisiert.
Dateien sind eindeutig identifiziebar und versioniert gemäß der Namenskonvention:
<Projektname>_<Datensatzname>_ID_Version

Die Daten werden mit den Formaten xy,generiert, xy aufbewahrt und xy verfügbar gemacht.



#### Datenerhaltung (inkl. Speicherung und Backup)

Speicherung und Backup werden während der Projektlaufzeit durch den Studienleiter/Projektleiter in Kooperation mit dem HLZ sichergestellt.
Das Backup erfolgt 1mal wöchentlich.


#### Zugriffssicherheit

Technische und organisatorische Schutzmaßnahmen der Daten (Verschlüsselung, Passwortschutz, Firewall, …), auch während des Transfers
Beschreibung des Rechtemanagements (Beratung IT?)

### 3.3. Datendokumentation und Metadaten erstellen
Eine Dokumentation der Forschungsdaten und damit verbundenen Metadaten für die (Roh-) Datensätze, die Transformationen sowie der Ergebnisse wird angefertigt und gespeichert in… in Zusammenarbeit mit …
Eine zusätzliche Dokumentation der Forschungsdaten erfolgt über Schlagwörter nach fachspezifischen Thesauri xy
Folgende Dateien werden erstellt unter Beschreibung der benutzten Datenelemente und Formate und Metadaten:
Auflistung aller generierten relevanten (Roh-) Datensätze 
Auflistung aller relevanten Methoden, Programme, log-files
Auflistung der Ergebnisdateien
Metadaten werden in einem XML Schema zur Verfügung gestellt.


### 3.4. Data Sharing

#### Publikation, Verfügbarmachung der Daten

Alle Daten werden verfügbar gemacht. Aber es wird verschiedene Zugriffslevel geben. Anonymisierte Daten sind offen verfügbar. Sensitive Daten sind nicht öffentlich zugänglich aufgrund des Datenschutzgesetzes. Zugang kann beantragt werden über …

Die Verfügbarmachung und Bereitstellung der Daten erfolgt über das Repositorium xx.
Lizenztyp: Creative Commons CC BY Lizenz.
Urheberrechte: ?


#### Langzeitarchivierung

Wie in den Regeln zur guten wissenschaftlichen Praxis der DFG vorgesehen, werden die Forschungsdaten für mind. 10 Jahre archiviert. Die Langzeitarchivierung erfolgt über das HLU in der heiCloud der Universität Heidelberg. Zusätzlich werden die Projektergebnisse und alle relevanten Forschungsdaten für xx Jahre wo abgelegt.
Die zu erwartende Gesamtgröße beträgt maximal xx GB.
Zusätzlich werden alle Daten intern abgelegt unter ….



