Die Datenverarbeitung und Analyse erfolgt über Python-Skripte welche in ein Jupiter-Notebook eingebettet sind.

Das Jupiter-Notebook steht als Ressource in GitHub zur Verfügung und wird in der Laufzeitumgebung Google Colab ausgeführt.
Das Notebook referenziert ein externes SQL-Skript zur Definition des Datenbank-Schemas der Staging-Datenbank. Diese Entscheidung wurde zu Gunsten der Übersichtlichkeit getroffen.

Alle verwendeten Bibliotheken werden im Abschnitt 'Initialisierung' im Jupiter-Notebook aufgelistet.

Im folgenden wird der Code aus dem Jupiter-Notebook anhand eines Sequenz-Diagramms erläutert. Die 3 involvierten Agenten sind das
* Jupiter-Notebook in der Laufzeitumgebung Google Colab (mitte)
* Google Drive als Speicherort der Quelldaten und Datenbanken
* GitHub als Repository weitere Code-Fragmente

![Sequenz-Diagramm](https://github.com/MarisaRies/covir/blob/main/img/covir_sequence.png)