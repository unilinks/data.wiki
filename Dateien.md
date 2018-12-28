Der Einstiegspunkt der Daten ist die `index.json` die folgenden Aufbau hat:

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
Dabei handelt es sich um eine Liste von Studiengängen die durch den Namen, einer eindeutigen ID sowie einer Liste an zugehörigen Dateien repräsentiert wird. In der Regel gibt es **3** Dateien zu jedem Studiengang, wobei diese Liste beliebig erweitert werden kann. Jede Datei wird durch folgeden Aufbau repräsentiert:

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
Die Einträge der Liste bestehen aus Json-Objekten die jeweils aus `title` vom Typ `string` und aus `entries` vom Typ `list` besteht. Die `entries` repräsentiert wieder eine Liste von Json-Objekten die jeweils aus den oben aufgeführten `string` Elementen bestehen. Die Elemente `modul-name` und `modul-id` sind dabei optional.