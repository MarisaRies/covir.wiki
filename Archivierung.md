Die Publikation von [Mark D. Wilkinson](https://doi.org/10.1038/sdata.2016.18) beschreibt als erste wissenschaftliche Arbeit den Sinn und den allgemeinen Umgang mit Daten, um eine bessere Reproduzierbarkeit zu gewährleisten. 
Ziel ist es, Forschung und generierte Ergebnisse auf einen Stand zu bringen, auf den jedermann und jede Maschine zugreifen kann. Durch die Weiterverarbeitung der Daten kann neues Wissen effizient generiert und ausgebaut werden. 
Hierzu ist ein Datenspeicherungskonzept von Nöten, dass einer einheitlichen Form folgt und den Fair-Kriterien entspricht. 

_Das Motto lautet „As open as possible, as closed as necessary.“_

FAIR Prinzip:

* Findable (auffindbar), 
* Accessible (zugänglich), 
* Interoperable (interoperabel) und 
* Reusable (wiederverwendbar)


## Findable

* Code und Dokumentation stehen in der GIT-Versionsverwaltung bereit
* Metadaten zu den verwendeten Daten und deren Modelle stehen im Wiki zur Verfügung (z.b. [CSV-Modell Beschreibung](https://github.com/MarisaRies/covir/wiki/Quelldatenmodell), [ER-Modell der Staging-Datenbank](todo), [Stern-Schema des DWH](https://github.com/MarisaRies/covir/wiki/ETL-Prozess#transformation-der-daten))
* Beschreibung der Arbeitsschritte und Code-Segmente im Wiki bzw. als Textbausteine im Google Colab-Notebook
* Externe Referenzen (z.b. SNOMED-CT) werden klar aufgezeigt

## Accessible

* GitHub als Web-basiertes Werkzeug bietet eine einfache (grafische Benutzeroberfläche), strukturierte (Versionsverwaltung) und sichere (https + Zugriffsverwaltung) Möglichkeit, auf Daten, Code und Dokumentation zuzugreifen
* Für GitHub ist keine Anmeldung erforderlich, man kann als anonymer Nutzer zugreifen
* Lediglich ein Google-Konto ist erforderlich, um die Google Colab-Plattform zur Ausführung von Code nutzen zu können
* Zugriffsberechtigungen werden von den Plattformen GitHub und Google bereits zur Verfügung gestellt.
* Es werden ausschließlich Open Source Softwarebibliotheken verwendet, alle Verwender können ohne weitere Einschränkungen auf Code zugreifen und diesen ausführen (keine individuellen Software-Lizenzen nötig)

## Interoperable

* Verwendung standardisierter Entwicklungswerkzeuge, Python + SQL
* Diese können auch unabhängig von der gewählten Präsentationsplattform (hier Google Colab) verwendet werden
* Codierungen für medizinische Fakten aus dem SNOMED-CT Standard übernommen
* ETL-Prozess (Umwandlung von CSV-Daten zu Data-Warehouse) bleibt aus Datenschutzgründen privat, externe Nutzer können aber auf veröffentlichtes Data-Warehouse zugreifen (über Google Drive)

## Reusable

* Code + Daten sind (anonymisiert) freigegeben, damit externe Nutzer die Erkenntnisse nachvollziehen können und die Daten für eigene Analysen weiter verwenden können
* Das COVIR-Projekt ist in GitHub öffentlich verfügbar und kann von jedem kopiert werden. Das Quellprojekt kann entsprechend der Open-Source-Entwicklungsparadigmen von externen Entwicklungen profitieren (Rückspielen externer Entwicklungen aus einer Fork)
* Garantierte Bereitstellung von Code + Doku über GitHub und Daten über Google für min. 10 Jahre
* Beschreibung der verwendeten Software-Bibliotheken und der verwendeten Versionen um Ausführbarkeit zu garantieren
* Detaillierte Beschreibung des Ablaufs des [ETL-Prozesses](https://github.com/MarisaRies/covir/wiki/ETL-Prozess) und Aufbau [(Tabellen-Schema)](https://github.com/MarisaRies/covir/wiki/ETL-Prozess#5-transformation-von-relationalem-modell-in-stern--oder-snowflake-schema) des Date-Warehouses in der Dokumentation [(Projekt-Wiki)](https://github.com/MarisaRies/covir/wiki) um für dritte jederzeit nachvollziehbar zu sein und eigene Abfragen zu ermöglichen