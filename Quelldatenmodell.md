# Synthetische Patientendaten als Quelldaten

## Datenstämme
Bei den im COVIR Projekt genutzten Daten handelt es sich um synthetische Patientendaten, die mit Hilfe des [Synthea-Tools](https://github.com/synthetichealth/synthea) generiert worden sind. Die im Rahmen des Kurses [Datenmanagement und Archivierung im Umfeld der Forschung](https://www.master-bids.hs-mannheim.de/studienangebot/datenmanagement-und-archivierung-im-umfeld-der-forschung.html) bereitgestellten Daten enthielten die folgenden Datenstämme: 

* [Allergie](https://drive.google.com/drive/folders/1JgEbdGT9Zw5J9z1yL-Rvk1JEdIq94Vx9?usp=sharing)
* [Asthma](https://drive.google.com/drive/folders/1l0TOJNVPKEyeOneZ2Qz6zODBKstMoACQ?usp=sharing)
* [Mammakarzinom](https://drive.google.com/drive/folders/1-eU8beTG5fc4BYCmy1uRvLJvtzilXtGe?usp=sharing)
* [Kolonkarzinom](https://drive.google.com/drive/folders/1-eU8beTG5fc4BYCmy1uRvLJvtzilXtGe?usp=sharing)
* [COVID-19](https://drive.google.com/drive/folders/1-eU8beTG5fc4BYCmy1uRvLJvtzilXtGe?usp=sharing)
* [Dermatitis](https://drive.google.com/drive/folders/1-eU8beTG5fc4BYCmy1uRvLJvtzilXtGe?usp=sharing)
* [Lungenkarzinom](https://drive.google.com/drive/folders/1-eU8beTG5fc4BYCmy1uRvLJvtzilXtGe?usp=sharing)
* [Metabolisches Syndrom](https://drive.google.com/drive/folders/1-eU8beTG5fc4BYCmy1uRvLJvtzilXtGe?usp=sharing)


## Datenstruktur der Datenstämme
Die Datenstämme enthalten prinzipiell die folgenden .csv-Dateien: 


## Ausgewählte .csv-Dateien
Für die Projektdurchführung wurde der Datenstamm [COVID-19](https://drive.google.com/drive/folders/1-eU8beTG5fc4BYCmy1uRvLJvtzilXtGe?usp=sharing) ausgewählt. Die folgenden .csv-Dateien wurden zur Analyse hinzugezogen:

* patients.csv (Patientenstammdaten)
* encounters.csv (Ursachen einer Untersuchung, z.b. Ambulant oder Notfall...)
* conditions.csv (Symptome)
* immunizations.csv (Immunisierungen)

### patients.csv
| | Spalte | Datentyp | Pflichtfeld | Beschreibung |
|-|-------------|-----------|-----------|-------------|
| :key: | Id | UUID | :heavy_check_mark: | Eindeutiger Patientenidentifikator. |
| | BirthDate | Date (`YYYY-MM-DD`) | :heavy_check_mark: | Geburtsdatum |
| | DeathDate | Date (`YYYY-MM-DD`) |  | Todesdatum |
| | SSN | String | :heavy_check_mark: | Sozialversicherungsnummer |
| | Drivers | String |  | Führerschein |
| | Passport | String |  | Reisepass |
| | Prefix | String |  | Namenspräfix, z.B. Mr., Mrs., Dr., etc.|
| | First | String | :heavy_check_mark: | Vorname |
| | Last | String | :heavy_check_mark: | Nachname |
| | Suffix | String |  | Namenssuffix |
| | Maiden | String |  | Mädchenname |
| | Marital | String |  | Familienstand |
| | Race | String | :heavy_check_mark: | <span style="color:red"> **TODO: sinnvolle übersetzung** </span> |
| | Ethnicity | String | :heavy_check_mark: | Volkszugehörigkeit |
| | Gender | String | :heavy_check_mark: | Administratives Geschlecht |
| | BirthPlace | String | :heavy_check_mark: | Geburtsort |
| | Address | String | :heavy_check_mark: | Adresse |
| | City | String | :heavy_check_mark: | Stadt |
| | State | String | :heavy_check_mark: | Bundesstaat |
| | County | String |  | Landkreis |
| | Zip | String |  | Postleitzahl |
| | Lat | Numeric |  | Breitengrad des Wohnsitz |
| | Lon | Numeric |  | Längengrad des Wohnsitz |
| | Healthcare_Expenses | Numeric | :heavy_check_mark: | Gesundheitsausgaben des Patienten |
| | Healthcare_Coverage | Numeric | :heavy_check_mark: | Übernahme der Versicherung des Patienten |

### encounters.csv
| | Spalte | Datentyp | Pflichtfeld | Beschreibung |
|-|-------------|-----------|-----------|-------------|
| :key: | Id | UUID | :heavy_check_mark: | ID der Begegnung |
| | Start | iso8601 UTC Date (`yyyy-MM-dd'T'HH:mm'Z'`) | :heavy_check_mark: | Beginn der Begegnung |
| | Stop | iso8601 UTC Date (`yyyy-MM-dd'T'HH:mm'Z'`) |  | Ende der Begegnung |
| :old_key: | Patient | UUID | :heavy_check_mark: | ID des Patienten |
| :old_key: | Organization | UUID | :heavy_check_mark: | ID der Organisation |
| :old_key: | Provider | UUID | :heavy_check_mark: | ID des Versorgers |
| :old_key: | Payer | UUID | :heavy_check_mark: | ID des Kostenträgers|
| | EncounterClass | String | :heavy_check_mark: | Typ der Begegnung, z.B. `ambulant`, `Notfall`, `stationär`, `wellness`, or `dringend` |
| | Code | String | :heavy_check_mark: | Begegnungscode SNOMED-CT |
| | Description | String | :heavy_check_mark: | Beschreibung der Begegnung |
| | Base_Encounter_Cost | Numeric | :heavy_check_mark: | Basiskosten |
| | Total_Claim_Cost | Numeric | :heavy_check_mark: | Gesamtkosten |
| | Payer_Coverage | Numeric | :heavy_check_mark: | Anteil des Kostenträgers |
| | ReasonCode | String |  | Rechtfertigende Diagnose SNOMED-CT |
| | ReasonDescription | String |  | Beschreibung der Begründung |

### conditions.csv
| | Spalte | Datentyp | Pflichtfeld | Beschreibung |
|-|-------------|-----------|-----------|-------------|
| | Start | Date (`YYYY-MM-DD`) | :heavy_check_mark: | Datum der Diagnose |
| | Stop | Date (`YYYY-MM-DD`) |  | Datum der Heilung |
| :old_key: | Patient | UUID | :heavy_check_mark: | PatientenID |
| :old_key: | Encounter | UUID | :heavy_check_mark: | BegegnungsID |
| | Code | String | :heavy_check_mark: | Diagnosecode SNOMED-CT |
| | Description | String | :heavy_check_mark: | Beschreibung der Diagnose |

### immunizations.csv
| | Spalte | Datentyp | Pflichtfeld | Beschreibung |
|-|-------------|-----------|-----------|-------------|
| | Date | iso8601 UTC Date (`yyyy-MM-dd'T'HH:mm'Z'`) | :heavy_check_mark: | Datum der Immunisierung |
| :old_key: | Patient | UUID | :heavy_check_mark: | PatientenID |
| :old_key: | Encounter | UUID | :heavy_check_mark: | BegegnungsID 
| | Code | String | :heavy_check_mark: | Code der Immunisierung CVX |
| | Description | String | :heavy_check_mark: | Beschreibung der Immunisierung |
| | Cost | Numeric | :heavy_check_mark: | Kosten der Immunisierung |

# Implementierung der Staging-Datenbank

## Tabellenerstellung
Das SQL Skript für die Erstellung der Tabellen und deren Beziehungen untereinander kann im [Codebereich in Github](https://github.com/MarisaRies/covir/blob/main/sql/1src_db_create_statements.sql) eingesehen werden. 

## ER-Modell
![ER-Modell der Staging-Datenbank](https://github.com/MarisaRies/covir/blob/main/img/ERM-StageDB.png)