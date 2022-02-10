_COVIR - COVID-19 Increased Risk Facts_

_Ein Projekt von Marisa Ries im Modul Datenmanagement und Archivierung im Umfeld der Forschung im berufsbegleitenden Masterprogramm Biomedizinische Informatik und Data Science._

# Vorbereitung

In der Vorbereitungsphase wurden die von Synthea (Data Management Projekt mit synthetisch erzeugten Patientendaten) bereitgestellten Quelldaten gesichtet. Die Inhalte der Quelldatenbank wurden zur Entwicklung der Forschungsfragen mittels Pandas Data Frames und problemspezifischen SQL-Anfragen analysiert und ausgewertet. Die fünf entstandenen Forschungsfragen geben den methodischen Verlauf der Arbeit vor. Ziel ist es, die wissenschaftliche Fragestellung an Hand des Datenpools mittels Datenanalyse und Abfrage zu beantworten und zu illustrieren. 
Die hierfür benötigte IT-Infrastruktur beinhaltet folgende Systeme:

* CSV-Quelldaten werden über Google Drive bereitgestellt
* Die Projektdokumentation und Integration erfolgt über GitHub
* Die Codeentwicklung läuft über Google-Colab und ist über das GitHub-Repository verlinkt

Im Projekt werden folgende Bibliotheken genutzt:

* Pandas (zur Analyse von Datensätzen)
* Matplotlib und Seaborn (zur grafischen Darstellung von Daten)
* SQLite (als relationale Datenbank)
* Math und DateTime (zur Unterstützung von Berechnungen)

Die Einhaltung des Datenschutzes, nach dem Datenschutzgesetzt § 1 Absatz 1 BDSG, spielt in unserem Beispielprojekt aufgrund der Verwendung generierter Daten keine Rolle, ist aber ein wichtiger Planungsschritt im Umgang mit echten (Patienten-)Daten und muss in jedem Fall vorab geplant werden um die Einhaltung sicher zu stellen. Hier ist ein Leitlinien-gerechtes Vorgehen dringend zu empfehlen, ein Konzept über den ethisch korrekten und nachhaltigen Umgang mit den Daten und deren „Aufbewahrung“ wird durch den [Datenmanagmentplan](https://github.com/MarisaRies/covir/wiki/Datenmanagementplan) geregelt und nach den FAIR-Kriterien organisiert. 

# Durchführung 

Die Datenintegration und -zusammenführung zur Beantwortung der Forschungsfragen folgt dem ETL-Prozess. 

![](https://github.com/MarisaRies/covir/blob/main/img/ETL-Prozess.png)

## E-Extraktion: 

Die Extraktion der Daten zur Erstellung des Datawarehouse erfolgt auf Basis deren Relevanz zur Beantwortung der Forschungsfragen. In unserem Beispiel müssen die Daten nicht aus verschiedenen IT-Systemen der Patientenversorgung in einer Datenbank verschmolzen werden, wodurch ggf. Integrationsprobleme wegfallen und im Folgenden die Transformation punktuell vereinfacht wird.

## T-Transformation:

Ziel der Transformation ist es, eine hohe Qualität und Nutzbarkeit der Daten zu gewährleisten. Das säubern, aufbereiten und ggf. ändern und neuanordnen der Daten erfolgt in diesem Schritt. Es werden einzelne Tabellen ausgewählt und deren Inhalte auf die ausschlaggebenden Spalten und Zeilen reduziert. Es erfolgt eine neue Anordnung und Verknüpfung in Form eines Sternschemas. Weiterhin werden Schritte zur Sicherung der Datenqualität unternommen. Im konkreten Beispiel mit generierten Daten ist dies zwar nicht erforderlich, wird aber dennoch exemplarisch demonstriert.

## L-Laden:

Sind die Daten nun „sauber“ werden Sie in das Datawarehouse geladen. Hier können nun spezifische Datamarts zugewiesen werden und an- und abfragen über das OLAP gestellt werden 

## Durchführung der Explorativen Analyse:

Die Tabellen werden hinsichtlich Ihrer enthaltenen Datensätze analysiert und für die Forschungsfragen wichtige Details illustriert, so ist z.B. der Datensatz auf die Altersverteilung und Gesamtzahl der Patienten zu prüfen, es werden die Covid-19 positiv getesteten Patienten untersucht und Altersklassen zugewiesen. Die verschiedenen Datentabellen werden herangezogen, verglichen und auf Übereinstimmung geprüft. Die Diversitäten und der Umfang des Datensatz sind den Schaubildern zu entnehmen. Es fällt eine sehr homogene Verteilung der an Covid-19 positiv getesteten Patienten im Datensatz auf. Das genaue Vorgehen zur Beantwortung der Forschungsfragen ist dem Colabook zu entnehmen und nachzuvollziehen. Es werden entsprechend die Datenliefernden Tabellen miteinander gejond (verbunden) und die Anfrageparameter auf das wesentliche selektiert. Exakte Werte werden auf Basis der relationalen Algebra ermittelt. Der Datensatz befindet sich in einem normalisierten Zustand wird über Primärschlüssel verbunden, Abhängigkeiten der Attribute untereinander wurden aufgelöst. 

## Erläuterungen der Hypothesen

...

# Abschluss

Es erfolgt die Publikation und Vorstellung des Projektes. Die Arbeit wird im GitHub der Öffentlichkeit zur Verfügung gestellt und kann jederzeit weiterbearbeitet und fortgeführt werden. Die Langzeit Archivierung erfolgt nach dem FAIR-Prinzip. 