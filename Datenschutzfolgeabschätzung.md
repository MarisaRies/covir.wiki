Für das Project COVIR - COVID-19 Increased Risk Facts

# Kurzbeschreibung des Projektes (Zweckbestimmung)
## Systematische Beschreibung der geplanten Verarbeitungsvorgänge und der Zwecke der Verarbeitung ggf. einschließlich der von dem Verantwortlichen verfolgten berechtigten Interessen- z. B. Prüfung der Regelbeispiele des [Art. 35 Abs. 3 DS-GVO](https://dsgvo-gesetz.de/art-35-dsgvo/):

Synthea dient der elektronischen Speicherung von fiktiven Patientendaten. Um dem Prinzip der Datensparsamkeit zu entsprechen, werden im Rahmen des [ETL-Prozesses](https://github.com/MarisaRies/covir/wiki/ETL-Prozess) nur relevante Informationen aus den Quelldaten extrahiert und in das [Stern-Schema](https://github.com/MarisaRies/covir/wiki/ETL-Prozess#5-transformation-von-relationalem-modell-in-stern--oder-snowflake-schema) des Data-Warehouses transformiert. Relevante Informationen sind diese, die der Beantwortung der aufgestellten Hypothesen dienen und folglich einen Projektbezogenen Mehrwert bieten. Es werden keine Daten ohne direkte Zweckbindung erhoben und verwendet, was den Bestimmungen des [DS-GVO](https://dsgvo-gesetz.de/) entspricht.


Eine Patienteneinwilligung ist bei diesen synthetisch erstellten Daten nicht von nöten. Die Echtheit der Daten hat im Verlauf keine relevanz auf ihren Umgang mit Sicherungsverfahren.


Der Zweck der Analyse dient dem Lernfortschritt anhand einer konkret gestellten Aufgabe in Form von selbst-gewählten Hypothesen. Wären die Daten mit echten Patientendaten vergleichbar, könnten sie der allgemeinen Gesundheitsförderung, der frühzeitigen Identifizierung sowie dem Umgang mit Covid-19 infizierten Patienten und dem Schutz gefährdeter Gruppen dienen. Das Allgemeinwohl der Bevölkerung und der Schutz der Gesundheit der einzelnen Person sind Hintergrund der Hypothesen. 

_1. Dient die Verarbeitung der Bewertung konkreter Persönlichkeitsaspekte zur Vorbereitung von Entscheidungen, die natürliche Personen erheblich beeinträchtigen können? Bejahendenfalls: DSFA notwendig._

Das Patientenalter sowie einzelne individuell festgestellte Symptome werden in die Analyse einbezogen, ob ein erhöhtes Risiko für eine COVID-19 Erkrankung vorliegt. Es ergeben sich allerdings nur Auswirkungen auf fiktive Patienten.

**Daher NICHT ZUTREFFEND**

_2. Werden umfangreich personenbezogene Daten verarbeitet, aus denen sich die rassische oder ethnische Herkunft, politische Meinungen, religiöse oder weltanschauliche Überzeugungen, Gewerkschaftszugehörig­keiten, genetische Informationen oder biometrische Daten zur eindeutigen Identifizierung einer natürlichen Person, Gesundheitsdaten oder Daten zum Sexualleben oder sexuellen Orientierung, strafrechtliche Verurteilungen, Straftaten oder damit zusammenhängende Sicherungs­maßregeln ergeben? Bejahendenfalls: DSFA notwendig._

Es werden Gesundheitsdaten (z.b. Symptome von Patienten) verarbeitet

**Daher ZUTREFFEND**

# Personenbezogene Daten

### Welche Personenbezogene Daten werden erfasst?
Das Quelldatenmaterial (CSV-Daten) bietet sehr umfangreiche personenbezogene Daten, beginnend von Patientenstammdaten (Name, Alter, Geschlecht, Herkunft) über individuell erhobene Gesundheitsparameter (Symptome, Immunisierungen etc…).
Die aufgestellten Hypothesen erfordern die Speicherung und Verarbeitung eines Teils dieser Informationen. Die Daten-Extraktion und -Analyse sowie Speicherung im [Stern-Schema des Data-Warehouses](https://github.com/MarisaRies/covir/wiki/ETL-Prozess#5-transformation-von-relationalem-modell-in-stern--oder-snowflake-schema) wird auf diese Daten reduziert.

Patientenstammdaten (Identifikatoren und demografische Daten)
* [Patientenreferenz](https://github.com/MarisaRies/covir/wiki/Quelldatenmodell#patientscsv) (anonymisiert)
* [Geburtstag, Todestag](https://github.com/MarisaRies/covir/wiki/Quelldatenmodell#patientscsv) (optional)
* [Alter](https://github.com/MarisaRies/covir/wiki/Quelldatenmodell#patientscsv) (errechnet)

Gesundheitsparameter
* Festgestellte Symptome (z.b. Fieber, Husten, COVID-19-Positivität,...)
* Durchgeführte Immunisierungen (z.b. Influenza) 

Weitere Informationen und Metadaten zu den gespeicherten Daten ergeben sich aus dem ER-Modell des [Stern-Schemas](https://github.com/MarisaRies/covir/wiki/ETL-Prozess).

## Gibt es eine Anonymisierung/ Pseudonymisierung/ Verschlüsselung der Daten?

Die Verarbeitung personenbezogener Daten zu Analysezwecken im [Data-Warehouse](https://github.com/MarisaRies/covir/wiki/ETL-Prozess#laden-der-daten-in-das-data-warehouse) erfordert zwingend eine Anonymisierung oder Pseudonymisierung sowie eine Verschlüsselung der Zugriffswege.

Anonymisierung wird gewählt, wenn die Daten nicht mehr auf reale Patienten zurückgeführt werden können. Die realen Patienten-Identifikatoren (Id, Name, Adresse, etc.) werden durch neue generierte Identifikatoren ersetzt (für Primär- und Fremdschlüssel-Verwendungen).Zusätzlich muss für bestimmte Stammdatenattribute eine Vergröberung eingesetzt werden, damit der Patient nicht anhand sekundäre Informationen (wie eine konkrete Adresse) identifiziert werden kann. Eine Vergröberung könnte die Adresse alleinig auf Postleitzahlengebiete reduzieren. Bestenfalls werden Attribute wie Name und Adresse nicht verwendet, wenn sich nicht zwingend für die statistische Analyse benötigt werden.

Ist es erforderlich, eventuelle Erkenntnisse aus den Analyse-Prozessen im Data-Warehouse zur Behandlung konkreter realer Patienten zu verwenden, muss statt einer Anonymisierung eine Pseudonymisierung angewandt werden. Hier werden die Daten ebenfalls zunächst anonymisiert und vergröbert. Allerdings gibt es zusätzlich eine Zuordnungstabelle, welche die generierten Patientenidentifikatoren auf die realen Identifikatoren abbildet. Diese Tabelle wird gesondert und geschützt gespeichert. Das bedeutet eine Speicherung in einem separaten System außerhalb des Data-Warehouse und unter Anwendung des “Segregation of Duties”-Prinzips (Ein Nutzer darf kein Zugriff auf beide Systeme haben sowie generelle Einschränkung des Nutzerkreises für sensible Informationen).

Im Anwendungsfall COVIR ist keine Rückübertragung der gewonnen Erkentnisse auf die Patienten notwendig. Zum Einen sind die Erkenntnisse aus der Beantwortung der Hypothesen generischer Natur, zum Anderen sind die Patientendaten fiktiv. Dementsprechend ist eine Anonymisierung der Daten ausreichend.

Einer Anonymisierung oder Pseudonymisierung sollte immer eine Plausibilitätsprüfung der relevanten Daten vorausgehen, um eventuelle Dopplungen oder Lücken bei den Identifikatoren auszuschließen und die Konsistenz und Nützlichkeit der Daten zu erhalten.

Weiterhin sollte eine Anonymisierung oder Pseudonymisierung mit einer Verschlüsselung des Zugriffs verbunden werden. Dies beinhaltet eine Verschlüsselung von Systemen, auf welchen die Prozesse zur Abstraktion durchgeführt werden sowie eine Verschlüsselung der Zugriffsprotokolle.

Anonymisierung und Pseudonymisierung basiert auf dem Einsatz fiktiver Ersatz-Identifikatoren. Die verwendeten Werkzeuge sollten hierbei ein hohes Maß an Zufälligkeit bei der Generierung gewährleisten, damit die generierten Ersatz-Identifikatoren weder vorhersagbar noch erratbar sind._** Die Verwendung von Standard-Hash-Funktionen wird aufgrund ihrer Robustheit und Erprobtheit weitläufig empfohlen.**_

## Wer hat Zugriff?

Die Quelldaten, welche sensible Daten enthalten, müssen einem möglichst kleinen Nutzerkreis zugänglich sein. Im Fall dieser Projektarbeit ist der Zugriff auf die einzige Projektmitarbeiterin Marisa Ries beschränkt.

Das [Data-Warehouse](https://github.com/MarisaRies/covir/wiki/ETL-Prozess#laden-der-daten-in-das-data-warehouse), in welchem sensible Daten anonymisiert wurden, kann hingegen öffentlich genutzt werden. Eine hohe Zugänglichkeit (nach dem FAIR-Prinzip) erhöht die Relevanz der Arbeit und der Ergebnisse durch potentiell vielfältige Wiederverwendung durch Dritte. Dennoch sollte mindestens eine Identifikation und Registrierung der Nutzer erfolgen. Diese Anforderung leitet sich aus der DS-GVO ab, welche von Nutzern sensibler Daten das Aufweisen eines legitimen Interesses verlangt. Zusätzlich sollten Protokollierungsregeln für Zwecke der aus [Art. 5 Abs. 2 DS-GVO](https://dsgvo-gesetz.de/art-5-dsgvo/) resultierenden Rechenschaftspflicht vom Administrator vorgegeben und eingehalten werden, um eine Nachverfolgbarkeit der Datenzugriffe zu gewährleisten.

# Risiken 

## Mögliches Risiko: 

Die Beeinträchtigung der Rechte und Freiheiten von Personen deren Daten zur Analyse herangezogen werden spielt im vorliegenden Fall keine Rolle, da es sich um fiktiv generierte Daten handelt.

Die Definition des Risikos findet sich in [Art. 24 Abs. 1 S. 1 DS-GVO](https://dsgvo-gesetz.de/art-24-dsgvo/) wie folgt: „Der Verantwortliche setzt unter Berücksichtigung der Art, des Umfangs, der Umstände und der Zwecke der Verarbeitung sowie der unterschiedlichen Eintrittswahrscheinlichkeit und Schwere der Risiken für die Rechte und Freiheiten natürlicher Personen geeignete technische und organisatorische Maßnahmen um“. 
Das Risiko ist also in Abhängigkeit zur Eintrittswahrscheinlichkeit zu sehen, was eine Definition bzw Berechnung dieser Wahrscheinlichkeit voraussetzt. Das Ergebnis wird dabei verschiedener Grade eines Risikos zugeschrieben. 

Durch die Verwendung der synthetischen Daten ist eine Übereinstimmung mit realen Patienten unwahrscheinlich. Sollten parallelen gefunden werden ist dies reiner Zufall. Eventuelle Ableitungen von Diagnose- oder Therapieempfehlungen für reale Patienten oder Risiken der Diskriminierung von Patienten durch Erkrankungen entfällt somit.

## Datenverlust: 

Datenverlust kann die angewandten Methoden zur Auswertung beeinflussen (falsche Ergebnisse) oder gar verhindern (SQL-Anfragen funktionieren syntaktisch nicht mehr). Üblicherweise wird ein Mehrstufiges Sicherungs-System nach dem Generationenprinzip verwendet, um verschiedene Versionen für eine Wiederherstellung zur Verfügung zu stellen.

Im vorliegenden Forschungsprojekt ist das Risiko des Datenverlustes sehr gering. Sollten die exemplarischen Quelldaten verloren gehen, können jederzeit neue Daten generiert werden. Falls sich die Regeln für die Generierung dabei nicht ändern, sind ebenfalls vergleichbare Auswertungsergebnisse aus den Daten zu erwarten. Es besteht daher keine Notwendigkeit, im vorliegenden Fall eine aufwendige Absicherung gegen Datenverlust bereit zu stellen.

## Datenmissbrauch:

Sollten die Daten zu Missbrauchszwecken außerhalb des hier vorliegenden Kontextes verwendet oder verändert werden, wird hierfür keine Haftung übernommen. Ein Schaden in diesem Fall ist als gering einzuschätzen. Das Interesse an synthetisch erstellten Daten dürfte für kriminelle Verwendungen extrem gering sein.

## Missbrauch durch Kombination mit Zusatzwissen von Dritten:

Auch in Kombination mit Zusatzwissen besteht kein Risiko des Datenmissbrauchs der hier verwendeten synthetischen Daten.

## anderes Risiko:

Die Studienergebnisse werden nach Abschluß der Arbeit nicht mehr weiterentwickelt oder gepflegt. Gleiches gilt für die IT-Infrastruktur und der verwendeten externen Abhängigkeiten zu Softwarebibliotheken.
Zugrundeliegende Infratstrukturdienste wie Google Drive, Google Colab oder GIT Hub können vom Betreiber eingestellt werden.
Die technische Umsetzung der Studie basierend auf weit verbreiteten Standards reduziert dieses Risiko weitestgehend. Weitere Details zu dieser Mitigation sind im Punkt Archivierung <<LINK>> beschrieben.

## Grad des Risikos laut Risikoanalyse:

(siehe https://www.lda.bayern.de/de/thema_dsfa.html)
In unserem Projekt ist ein geringes Risiko anzunehmen, da die Wahrscheinlichkeit und die Schwere des Schadens als gering einzustufen sind.

# Schutzmaßnahmen 

## Welche Schutzmaßnahmen werden ergriffen um die Risiken zu neutralisieren?

Die potentiell sensiblen [Quelldaten](https://github.com/MarisaRies/covir/wiki/Quelldatenmodell) sollten einem möglichst kleinem Personenkreis zugänglich sein. Im vorliegenden Projekt stellen die CSV-Quelldaten solche sensiblen Daten dar. Diese sind nur lokal in einem Google Drive vorhanden und können nur von den Projektmitarbeitern verwendet werden.

Die Verarbeitung erfolgt ausschließlich für festgelegte, eindeutige und legitime Zwecke.  
Die Datenverarbeitung ist dem Zweck angemessen sowie auf das notwendige Maß beschränkt.
Eine begrenzte Speicherfrist liegt für 10 Jahre vor und richtet sich nach den gesetzlichen Vorgaben  [§ 630f BGB](https://www.gesetze-im-internet.de/bgb/__630f.html).
Fällt die Risikobewertung hoch aus kann eine Speicherung von bis zu 30 Jahren erfolgen (§ 199 Abs. 2 BGB) um im Falle eines Zivilprozesses die Möglichkeit des Nachweises anbringen zu können.

Höchste Priorität hat der Schutz personenbezogener Daten, Ziel der DS-GVO ist es die Daten nach einem risikoorientierten Ansatz zu schützen
[Art. 32 DS-GVO](https://dsgvo-gesetz.de/art-32-dsgvo/) schreibt vor, dass unter Berücksichtigung
* des Stands der Technik,
* der Implementierungskosten,
* der Art, des Umfangs, der Umstände und der Zwecke der Verarbeitung sowie
* der unterschiedlichen Eintrittswahrscheinlichkeit und Schwere des Risikos für die persönlichen Rechte und Freiheiten

die Daten geschützt werden.

Laut [Art. 32 DS-GVO](https://dsgvo-gesetz.de/art-32-dsgvo/) ist der Datenverarbeitende auch für die Gewährleistung des Schutzes zuständig.
Es muss gewährleistet sein das die Sicherheit auch bei einem Physischen oder technischen Zwischenfall eingehalten wird und die Daten reproduzierbar sind.
Der gesamte Datenverarbeitenden Prozess (Erhebung, Auslesung, Änderung, Speicherung, Löschung) unterliegt den vorgeschriebenen Gesetzen.


