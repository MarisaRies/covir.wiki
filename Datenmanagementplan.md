# Projekttitel: Covid-19 Increased Risk Facts

# 1. Administrative Daten

<table>
  <tr>
   <td>
Projekt ID
   </td>
   <td>WS21-22-RIES
   </td>
  </tr>
  <tr>
   <td>Projektname
   </td>
   <td>COVIR
   </td>
  </tr>
</table>

## Projektbeschreibung mit Datensatzbeschreibung:
COVIR unterstützt Mediziner im ambulanten und klinischen Bereich dabei, anhand von einer sekundären Datenanalyse ermittelte Faktoren, Covid-19 erkrankte Patienten schnell und möglichst eindeutig zu identifizieren.

<table>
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
   <td>n.a.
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
<em>&lt;18-01-2022, Version 1.0, Marisa Ries></em><p>
<em>&lt;22-01-2022, Version 1.1, Marisa Ries></em><p>
   </td>
  </tr>
</table>

# 2. Verantwortlichkeiten (Kontaktdaten)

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
</table>



# 3. Datenmanagement

## 3.1 Datenerhebung (Daten generieren und bearbeiten)

### Beschreibung der zu erhebenden Forschungsdaten
Die Analyse basiert auf generierten Daten des Synthea-Projekts. Übliche Regelungen zur Verarbeitung von Gesundheitsdaten (nach DSGVO) entfallen daher bei diesem Projekt. Ebenso sind Einwilligungen von Patienten zur Verwendung von Daten nicht notwendig.

### Folgende Variablen werden erhoben:

Zur Klärung der aufgestellten Hypothesen werden folgende Daten erhoben:
* Patientenstammdaten
* Daten zu medizinischen Untersuchungen (z.b. Grund/Art der Untersuchung, festgestellte Symptome, verabreichte Impfungen etc..)

Eine detaillierte Dokumentation der Datenstruktur und Datentypen wird auf der Seite [Quelldatenmodell](https://github.com/Fuenfgeld/DMA2022TeamB/wiki/Quelldatenmodell) bereitgestellt.

Im Rahmen der [Datenschutzfolgeabschätzung](https://github.com/MarisaRies/covir/wiki/Datenschutzfolgeabsch%C3%A4tzung) wird weiterhin erläutert, welche Ursachen der Datenselektion zu Grunde liegen, welche Risiken mit den gewählten Daten zusammenhängen und welche Sicherungsmaßnahmen ergriffen wurden.

### Verarbeitungsschritte der Rohdaten

Dem Projekt lagen verschiedene CSV-Dateien zu Grunde, welche anhand eines [ETL-Prozesses](https://github.com/MarisaRies/covir/wiki/ETL-Prozess) in ein Data-Warehouse überführt wurden.

Üblicherweise müssen Rohdaten aufwendig aufbereitet werden, damit diese im Rahmen einer wissenschaftlichen Untersuchung konsistente und unverfälschte Ergebnisse liefern. Dazu zählt
* Auswahl relevanter Datenquellen
* Transformation in einheitliches Datenformat
* Bereinigung von Daten (eventuell Füllen von Lücken, korrigieren von Datenfehlern, etc.)
* Normierung von Daten (falls Werte in verschiedenen Maßeinheiten vorliegen oder unterschiedliche Skalen verwendet wurden).
* Anonymisierung oder Pseudonymisierung von Daten im Sinne des Datenschutzes

Die Verwendung von synthetisch erzeugten Daten, welche nach einheitlichen Regeln generiert werden, machen die oben beschriebenen Maßnahmen zur Sicherung der Datenqualität überflüssig. Exemplarisch wurden Prüfungen zur Qualitätssicherung durchgeführt und im Rahmen des [ETL-Prozesses](https://github.com/MarisaRies/covir/wiki/ETL-Prozess) dokumentiert.

Eine Transformation des OLTP-konformen relationalen Schemas der Quelldaten in ein OLAP-konformes Modell des Data-Warehouses wurde ebenso durchgeführt und dokumentiert. Dies beinhaltet neben einer Konvertierung in ein Stern-Schema auch die Anreichung der Daten durch Aggregate (z.b. Berechnung Patientenalter).

### Schritte zur Datenanalyse

Die deskriptive Analyse erfolgt mit Pandas Data Frames, welche mit Daten aus dem Data-Warehouse befüllt werden. Pandas bietet hierfür verschieden Funktionen um den Datensatz statistisch auszuwerten, zum Beispiel Aufschlüsselung der Werteverteilung, Anzeige der Null-Referenzen, Analyse der Datentypen und Dimensionen (Spalten).

Im Rahmen der explorativen Analyse wurden Ideen für potentielle Hypothesen verfolgt. Pandas bietet dabei viele Funktionen wie Aggregation, Identifikation oder Ersetzung von Werten. Die Bibliotheken Seaborn und Matplotlib helfen bei der grafischen Auswertung der DataFrames mittels einer Vielzahl von Diagrammen.

Zusätzlich wurden spezifische SQL Anfragen formuliert, um Relation-übergreifende Auswertungen zu machen.

Mit wachsendem Verständnis über den Datensatz ließen sich dann interessante Hypothesen ableiten.

### Maßnahmen zur Qualitätssicherung
Qualitätssicherung muss unter den Aspekten Struktur und Semantik betrieben werden.
Strukturelle Qualitätssicherung wurde im obigen Absatz beschrieben. Da die verwendeten Daten generiert sind, werden keine Schritte notwendig.
Semantische Qualitätssicherung dient der Klärung, ob die erhobenen Daten zur Analyse der aufgestellten Hypothesen taugen oder nicht [("Fitness for use")](https://www.youtube.com/watch?v=Ep16j0jjWro&t=2437s). Hier ist vor allem eine ausreichende Datenvarianz sowie notwendige Attribute zu berücksichtigen. Die semantische Qualität der Daten wurde Stichprobenhaft mittels SQL Anfragen geprüft und für gut befunden. Eine generische Qualitätsüberprüfung, nach der Sinnhaftigkeit der (Mess-)Werte wurde nicht durchgeführt.

## 3.2. Datenspeicherung und Datenzugriff

### Datenorganisation inklusive Versionierung

Im Projekt werden 6 hauptsächliche Entitäten von Daten verwendet
* Quelldaten als CSV Dateien
* Staging-Datenbank als Zwischenspeicher für die Transformation
* Data-Warehouse als Arbeits-Datenbank
* Jupiter-Notebook als ausführbarer Code
* Projektdokumentation
* Projektorganisation

Quelldaten (CSV), Staging-Datenbank sowie Data-Warehouse (je eine SQLlite-Datenbank) werden aufgrund ihrer Größe im Google Drive gespeichert. Das Data-Warehouse wird zusätzlich öffentlich mit anderen Nutzern geteilt. Diese Daten sind nicht versioniert, liegen also stets nur in ihrer aktuellsten Form vor.

Das Jupiter-Notebook wird auf der Platform Google Colab ausgeführt und in GitHub gespeichert und versioniert. Das Notebook greift auf ein SQL-Skript zu welches im GitHub Projekt im Ordner /sql gespeichert und versioniert ist.

Die Projektdokumentation erfolgt über die Wiki-Funktion von GitHub. Im Wiki sind verschiedene Abbildungen eingebettet, die im Ordner /img abgelegt und versioniert sind.

Die Projektorganisation erfolgt über ein Kanban-Board von GitHub.

Da das GitHub-Projekt öffentlich ist, sind Jupiter-Notebook, Wiki und Kanban-Board öffentlich zugänglich.

Die Datenorganisation und Archivierung folgt den FAIR-Prinzipien und wird unter [Archivierung](https://github.com/MarisaRies/covir/wiki/Archivierung) näher erläutert.

### Datenerhaltung (inkl. Speicherung und Backup)

Die Datenbanken und CSV-Daten auf Google Drive unterliegen den standardmäßigen Sicherungsmaßnahmen des Betreibers, welche auch eine redundante Speicherung in einer verteilten Datenbank vorsehen.

Die Inhalte auf GitHub unterliegen ebenso Sicherungsmaßnahmen des Betreibers.

Zusätzliche Backups werden nicht durchgeführt.

### Zugriffssicherheit

Technische und organisatorische Schutzmaßnahmen der Daten (Verschlüsselung, Passwortschutz, Firewall, …), auch während des Transfers werden von den jeweiligen Plattformen (Google, GitHub) zur Verfügung gestellt und genutzt.

Es werden 2 verschiedene Rollen definiert
* Projektmitarbeiter (intern)
* Projektnutzer (extern)

Die Projektmitarbeiter haben vollen Zugriff auf das GitHub Repository um Änderungen einzupflegen. Zusätzlich haben sie über ein Google-Konto Zugriff auf private Daten (CSV + Staging-Datenbank).

Die Projektnutzer können vollumfänglich lesend auf das GitHub Repository zugreifen sowie auf das öffentlich geteilte Data-Warehouse über Google Drive. Die entsprechenden Pfade sind im Jupiter-Notebook gepflegt.

## 3.3. Datendokumentation und Metadaten erstellen

Eine Dokumentation der Forschungsdaten und damit verbundenen Metadaten für die (Roh-) Datensätze, die Transformationen sowie der Ergebnisse werden im Wiki zur Verfügung gestellt
* Das [Quelldatenmodell](https://github.com/MarisaRies/covir/wiki/Quelldatenmodell) wird umfangreich mit Herkunft und allen verfügbaren Metadaten beschrieben
* Das Schema der Staging-Datenbank sowie des Data-Warehouses werden im Rahmen des [ETL-Prozesses](https://github.com/MarisaRies/covir/wiki/ETL-Prozess) beschrieben


wird angefertigt und gespeichert in… in Zusammenarbeit mit …
Eine zusätzliche Dokumentation der Forschungsdaten erfolgt über Schlagwörter nach fachspezifischen Thesauri xy

Folgende Dateien werden erstellt unter Beschreibung der benutzten Datenelemente und Formate und Metadaten:
Auflistung aller generierten relevanten (Roh-) Datensätze 
Auflistung aller relevanten Methoden, Programme, log-files
Auflistung der Ergebnisdateien
Metadaten werden in einem XML Schema zur Verfügung gestellt.


## 3.4. Data Sharing

### Publikation, Verfügbarmachung der Daten

Alle Daten werden verfügbar gemacht. Aber es wird verschiedene Zugriffslevel geben. Anonymisierte Daten sind offen verfügbar. Sensitive Daten sind nicht öffentlich zugänglich aufgrund des Datenschutzgesetzes. Zugang kann beantragt werden über …

Die Verfügbarmachung und Bereitstellung der Daten erfolgt über das Repositorium xx.
Lizenztyp: Creative Commons CC BY Lizenz.
Urheberrechte: ?


### Langzeitarchivierung

Wie in den Regeln zur guten wissenschaftlichen Praxis der DFG vorgesehen, werden die Forschungsdaten für mind. 10 Jahre archiviert. Die Langzeitarchivierung erfolgt über das HLU in der heiCloud der Universität Heidelberg. Zusätzlich werden die Projektergebnisse und alle relevanten Forschungsdaten für xx Jahre wo abgelegt.
Die zu erwartende Gesamtgröße beträgt maximal xx GB.
Zusätzlich werden alle Daten intern abgelegt unter ….
