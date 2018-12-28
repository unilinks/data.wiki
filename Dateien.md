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

Dabei handelt es sich Liste von Json-Objekten. Diese Objekte repräsentieren jeweils einen Studiengang mit folgenden Elementen:
* `name` Name des Studienganges
* `id` Id des Studienganges
* `files` zugehörige Dateien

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
* `title` `string`
* `entries` `list`

`entries` enthält Json-Objekten mit den oben aufgeführten `string` Elementen. `modul-name` und `modul-id` sind dabei optional.