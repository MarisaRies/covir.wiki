Mithilfe des ETL-Prozesses (Extract-Transform-Load) wird die (teils universelle) Quelldatenbank in ein Problem-spezifisches Stern-Schema des Data-Warehouses umgewandelt. Folgende Schritte sind dabei relevant:

1. Extraktion der benötigten Daten aus Quelldatenbank
2. Transformation der Daten
3. Laden der Daten in das Data Warehouse

![](https://github.com/MarisaRies/covir/blob/main/img/ETL-Prozess.png)


# Extraktion der benötigten Daten aus Quelldatenbank
Als Quellenmaterial wurden CSV-Dateien mit generierten Daten des Synthea-Projekts verwendet. Deren Datenstruktur wird im Abschnitt [Quelldatenmodell](https://github.com/MarisaRies/covir/wiki/Quelldatenmodell) erläutert.

Die Auswahl der benötigten Daten orientiert sich an den zu klärenden Hypothesen (siehe [Startseite](https://github.com/MarisaRies/covir/wiki)).

Während der Extraktion werden nur die Tabellen und die Spalten berücksichtigt, die relevante Daten beinhalten. Alles andere wird weggelassen, damit das Data-Warehouse nicht unnötig groß wird, mit wenig Aufwand synchron mit den den Datenquellen gehalten werden kann und performant auf Anfragen reagiert.

# Transformation der Daten
Um analytische Abfragen im Data-Warehouse zu vereinfachen, wird das relationale Modell der Datenquelle in ein Sternschema transformiert
Das resultierende Stern-Schema wird im Folgenden erläutert.

![ER-Modell des Stern-Schemas im Data-Warehouse](https://github.com/MarisaRies/covir/blob/main/img/ERM-DWH.png)
Vorteile Sternschema....

## Normalisierung der Daten
z.b. auch pseudonymisierung der daten
wird ausgelassen

## Bereinigung der Daten
z.b. wenn Deathdate leer = today (als temporäre spalte)

z.b. Alter bei vorhandenem Deathdate berprüfen

## Anreichern der Daten
z.b. Alter berechnen

# Laden der Daten in das Data Warehouse