Download: 

https://e5.onthehub.com/WebStore/OfferingsOfMajorVersionList.aspx?pmv=1db8b5dc-f371-e111-a407-f04da23e67f6&cmi_mnuMain=bdba23cf-e05e-e011-971f-0030487d8897&ws=8293a751-8a9b-e011-969d-0030487d8897&vsro=8

Installationshinweise:

Bei der Frage der Authentifizierung, beide Varianten wählen: Windowsauthentifizierung und SQL Server Authentifizierung (gebt Passwort an für user 'sa').

Arbeiten und Verwenden von MS SQL Server:

Nach der erfolgreichen Installation, ist das **Hauptwerkzeug** für das Arbeiten mit dem SQL Server, das Miscrosoft SQL Server Management Studio.
Beim Starten des Studios wird nach der Verbindung gefragt. Wählt SQL Server Authentifizierung und meldet euch als 'sa' an (Passwort habt ihr bei der Installation festgelegt)

Auf der linken Seite im Studio befindet sich der Objektexplorer.

**relevante Register für uns:**
***
Datenbanken: befinden sich bisher nur Systemdatenbanken, das Einbinden 2 Testdatenbanken mit Daten wird später erläutert.
***

Sicherheit: Festlegen von Rollen und Berechtigungen

***
SQL Server-Agent: Der Dienst ist nach der Installation deaktiviert --> Dienst aktivieren!
doppel klicken auf Auftragsaktivitätsmonitor: Übersicht bestehender Aufträge und die Möglichkeit neue Aufträge anzulegen.
***

Testdatenbanken:

MS bietet für MS SQL Server 2000/2005 zwei Datenbanken an: **Northwind** und *pubs*

Download unter: 

https://www.microsoft.com/en-us/download/details.aspx?id=23654
Nach dem Ausführen der msi-Datei liegen die Datenbankdateien unter **C:\SQL Server 2000 Sample Databases**
***
Die Datenbankdateien helfen uns so aber nicht weiter (lassen sich nicht "einhängen"), allerdings werden 2 Skripte mitgeliefert:

instnwnd.sql
instpubs.sql
***
Es handelt sich um sogenannte Create-Skripte. Wählt eine aus und legt sie per Drag & Drop in die Mitte (rechts vom Objektexplorer) des Studios (wenn noch keine neue Abfrage erzeugt ist die Fläche blau)

Führt das Skript aus. Es werden Fehlermeldungen kommen, die aber nicht relevant sind (es werden veraltete Prozeduren von SQL Server 2000 ausgeführt).

Nach der Ausführung im Objektexplorer rechtsklicken auf Datenbanken und aktualisieren. Nun sollte eine neue DB angezeigt werden, die Tabellen beinhalten.

Verfahrt nun genauso mit der 2. Datei
***
Damit der SQL Server vom JDBC Treiber abgefragt werden kann, muss der SQL Server Browser gestartet sein. Das ist er in der Standard-Einstellung nicht.
- SQL Server Konfigurations Manager als Admin ausführen
- SQL Server Browser => rechtsclick => Eigenschaften => Dienst => Startmodus => Automatisch
- SQL Server Browser => rechtsclick => starten

