Mithilfe des ETL-Prozesses (Extract-Transform-Load) werden die (teils universellen) Quelldaten in ein Problem-spezifisches Stern-Schema des Data-Warehouses umgewandelt. Folgende Schritte sind dabei relevant:

1. Extraktion der benötigten Daten aus Datenquelle
2. Transformation der Daten
3. Laden der Daten in das Data Warehouse

Die Folgende Grafik verdeutlicht die einzelnen Schritte im Detail.

![Übersicht zu ETL-Prozess](https://github.com/MarisaRies/covir/blob/main/img/ETL-Prozess.png)


# Extraktion der benötigten Daten aus Datenquelle
Als Quellenmaterial wurden CSV-Dateien mit generierten Daten des Synthea-Projekts verwendet. Deren Datenstruktur wird im Abschnitt [Quelldatenmodell](https://github.com/MarisaRies/covir/wiki/Quelldatenmodell) erläutert.

Die Auswahl der benötigten Daten orientiert sich an den zu klärenden Hypothesen (siehe [Startseite](https://github.com/MarisaRies/covir/wiki)).

Während der Extraktion werden nur die Tabellen und die Spalten berücksichtigt, die relevante Daten beinhalten. Alles andere wird weggelassen, damit das Data-Warehouse nicht unnötig groß wird, mit wenig Aufwand synchron mit den den Datenquellen gehalten werden kann und performant auf Anfragen reagiert.

Das Ergebnis der Datenextraktion wird in eine Datenbank geladen, welche einen Zwischenschritt darstellt und für weiterführende Transformationsschritte verwendet wird. Diese Datenbank wird auch als 'Staging-Datenbank' bezeichnet.

Das SQL Skript für die Erstellung des Tabellen-Schemas kann im [Codebereich in Github](https://github.com/MarisaRies/covir/blob/main/sql/1src_db_create_statements.sql) eingesehen werden. 

Im Folgenden ist zusätzlich das ER-Modell der Staging-Datenbank abgebildet:

![ER-Modell der Staging-Datenbank](https://github.com/MarisaRies/covir/blob/main/img/ERM-StageDB.png)

# Transformation der Daten
Die Transformation ist ein komplexer Vorgang mit vielen Zwischenschritten, diese beinhalten unter anderem Schritte zur Sicherung der Datenqualität:

1. Plausibilitätsprüfungen
2. Normalisierungen von Werten aus verschiedenen Datenquellen
3. Bereinigung von Daten

Sowie Modelltransformationen um analytische Abfragen im Data-Warehouse zu vereinfachen:

4. Anreicherung von Daten
5. Transformation von relationalem Modell in Stern- oder Snowflake-Schema

Diese Transformationsschritte werden ausschließlich im Bereich der Staging-Datenbank vorgenommen. Das fertige Ergebnis wird dann im letzten Schritt in das Data-Warehouse geladen.

## 1. Plausibilitätsprüfungen

Ein wichtiger erster Schritt zur Gewährleistung einer hohen Datenqualität im Data-Warehouse ist die Widerspruchsfreiheit der Daten sowie die Vollständigkeit bestimmter Schlüsselkriterien. Jeder Import von Daten in die Staging-Datenbank muss daher vordefinierte Routinen zur Überprüfung unterlaufen.

Im Rahmen dieser Projektarbeit wurde exemplarisch eine Prüfung implementiert: Für jede Relation wurde geprüft, ob die Fremdschlüssel zu Patient, Encounter und Code für jeden Eintrag vorhanden sind. Diese Informationen sind im Datensatz die wichtigsten Bindeglieder, anhand der man Relation-übergreifende Analysen definieren kann. Mithilfe von Pandas Dataframes wurde der Anteil von NULL-Werten dieser Spalten berechnet und ausgegeben.

## 2. Normalisierungen von Werten aus verschiedenen Datenquellen

Der ETL-Prozess sieht die Zusammenführung von Daten aus unterschiedlichen Quellen in ein gemeinsames Schema vor. Dabei kann es vorkommen, dass Daten unterschiedlich skaliert sind (z.b. verschiedene Währungen, Maßeinheiten oder Datumsformate verwenden). Um einheitliche Analysen über alle Daten zu ermöglichen und die Ergebnisse nicht zu verfälschen, müssen alle Werte auf eine einheitliche Skala transformiert werden.

Im Rahmen dieser Projektarbeit werden nur Daten aus einer Quelle verwendet. Eine Normalisierung ist daher nicht notwendig.

## 3. Bereinigung von Daten
Im Rahmen der Bereinigung sollen alle nicht gewollten Daten entfernt werden oder Lücken gefüllt werden. Hierzu zählt zum Beispiel die Anonymisierung oder Pseudonymisierung der Daten (siehe Details in der [Datenschutzfolgeabstimmung](https://github.com/MarisaRies/covir/wiki/Datenschutzfolgeabsch%C3%A4tzung#gibt-es-eine-anonymisierung-pseudonymisierung-verschl%C3%BCsselung-der-daten))

Auf die Implementierung der Anonymisierung wurde im Rahmen der Projektarbeit verzichtet. Die Daten wurden Vergröbert und Selektiert, dass automatisch eine Anonymisierung erfolgte, ohne die statistischen Analysen zu beeinträchtigen.

Ein weiteres Beispiel wäre das Auffüllen von NULL-Werten mit einem Standard-Wert oder '0' um statistische Berechnungen zu vereinfachen.

## 4. Anreicherung von Daten

In diesem Schritt wird das relationale Modell der Datenquelle um weitere Felder ergänzt. Dazu zählt zum Beispiel das Vorberechnen von Feldern (z.b. Alter oder Umsatz) welche in der späteren Analyse oft (und von vielen Einträgen) verwendet werden. Dadurch können die Abfragen strukturell vereinfacht und die Antwortzeit stark verkürzt werden. Die einstehende Redundanz ist im OLAP-Modell des Data-Warehouse weniger ein Problem als im OLTP-Modell einer transaktionalen Datenbank (siehe auch Punkt 5).

Im Rahmen dieser Projektarbeit wurde das Alter der Patienten vorberechnet und als neues Feld der Relation Patient hinzugefügt.

## 5. Transformation von relationalem Modell in Stern- oder Snowflake-Schema

Um analytische Abfragen im Data-Warehouse zu vereinfachen, wird das relationale Modell der Datenquelle in ein Sternschema transformiert. Dieses Stern-Schema weißt im Vergleich zum Relationalen Modell einer transaktionalen Datenbank eine höhere Redundanz auf, benötigt mehr Speicherplatz und generiert unter Umständen auch längere Antwortzeiten. Vorteilhaft ist allerdings die flache Darstellung von Hierarchien und die damit einhergehende intuitivere Bedienung. Das OLAP-Modell des Data-Warehouses wird überwiegend zu analytischen Zwecken gelesen, weshalb das Stern-Schema Vorteile bietet. Im Gegensatz dazu muss eine transaktionale Datenbank mit einem OLTP-Modell viele Schreibzugriffe verarbeiten. Eine hohe Redundanz würde diese Schreibzugriffe erheblich erschweren.

Das Snowflake-Schema ist ein Art des Stern-Schemas in einer komplexeren Ausführung. Der Forschungsgegenstand dieser Projektarbeit war recht einfach und lässt sich gut in einem Stern-Schema abbilden (siehe unten). Als zentralen Aspekt wurde die Relation Encounter gewählt, da alle anderen Relationen (Condition, Immunization) sich darauf beziehen und weiterführende Aussagen enthalten. Die Encounter-Relation wurde also um die zusätzlichen Aussagen dieser Relationen ergänzt (Action_Code, Action_Desc). Um statistische Unterscheidungen dieser Daten zu ermöglichen, wurde ebenfalls das Feld Action_Src über die Herkunft des jeweiligen Datensatzes eingefügt.

> Die zentrale Relation des Stern-Schemas sollte alle Daten enthalten, die für analytische Abfragen relevant sind. In unserem Fall ist das in der Relation 'Encounter' vor allem das Feld Action_Code. Die Action_Desc ist dazu redundant und wird eigentlich nur für lesbare Ausgaben benötigt. Dieses Feld könnte daher ohne große Komfort-Verluste in eine separate Relation 'Code' ausgelagert werden. Dies würde erheblichen Speicherplatz sparen. Im Rahmen dieser Projektarbeit wurde auf diese Optimierung verzichtet.

Die Relation 'Patient' wird nahezu 1:1 aus der Staging-Datenbank übernommen. Es wird lediglich die Spalte 'Alter' mit dem vorberechneten Patientenalter hinzugefügt. Dieser Wert wird später in der Analyse oft benötigt und soll die Anfragen vereinfachen und beschleunigen.

Im Folgenden wird das ER-Modell des Stern-Schemas gezeigt.

![ER-Modell des Stern-Schemas im Data-Warehouse](https://github.com/MarisaRies/covir/blob/main/img/Sternschema-Covir.png)

# Laden der Daten in das Data Warehouse

Im letzten Schritt werden die aufbereiteten Daten aus der Staging-Datenbank in das Data-Warehouse geladen.