Der Einstiegspunkt des Projektes ist die `index.json` mit folgenden Aufbau:

```json
[
	{
		"name": "[Studiengang]",
		"id": " [ID]",
		"files": [
		]
	}
]
```

Dabei handelt es sich um eine Liste von Json-Objekten die jeweils einen Studiengang mit folgenden Elementen als Json-Objekt repräsentieren:
* `name`: Name des Studienganges
* `id`: eindeutige Id des Studienganges
* `files`: verknüpfte Dateien

In der Regel gibt es **3** Dateien zu jedem Studiengang, wobei diese Liste beliebig erweitert werden kann. Jede Datei hat folgenden Aufbau:

```json
[
	{
		"title": "[Abschnittsbezeichner]",
		"entries": [
			{
				"name": "[angezeigter Name]",
				"url": "",
				"modul-name": "",
				"modul-id": ""
			}
		]
	},
	{
		"title": "[Abschnittsbezeichner]",
		"entries": [
			{
				"name": "",
				"url": "",
				"modul-name": "",
				"modul-id": ""
			}
		]
	}
]
```
Die Einträge der Liste bestehen aus Json-Objekten mit diesen Elementen
* `title`: Abschnittsbezeichnung z.B. `1. Semester`
* `entries` Auflistung der Veranstaltungen

`entries` enthält Json-Objekten mit den oben aufgeführten `string` Elementen. `modul-name` und `modul-id` sind dabei optional.