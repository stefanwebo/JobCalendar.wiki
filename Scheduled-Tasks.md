# Allgemein
- Geplante Tasks liegen (zumindest bei Win 10, vermutlich ab Vista) im Verzeichnis: C:\Windows\System32\Tasks
- Dort sind sie als XML Dateien abgelegt
- die könnte man einfach einlesen und auswerten, dazu muss man aber das Schema kennen
- Einfacher wirds mit einer fertigen Lösung:

folgende Bibliothek stellt Zugriff auf die Scheduled Taks bereit: http://taskscheduler.codeplex.com/
### Vorteile:
- Provides a single assembly wrapper for the 1.0 and 2.0 versions of Task Scheduler found in all Microsoft operating systems post Windows 98
- It simplifies the coding, aggregates the multiple versions and allows for localization support.

### Ins Projekt einbinden:
- als NuGet Package: "TaskScheduler"
