SemTalk Online erlaubt verschiedene Arten Dateien abzulegen.
* Lokal auf dem Rechner
* in SharePoint Bibliotheken
* in einer MongoDB

# Dateien lokal auf dem Rechner speichern
Benutzer haben die Möglichkeit Modelldateien auf dem eigenen Rechner abzulegen und auch von dort wieder zu öffnen. 

Sobald in den SemTalk Online Optionen die Checkboxen für MongoDB und Microsoft Graph deaktiviert sind und auch nicht in einem SharePoint Kontext gearbeitet wird, schaltet SemTalk Online auf den lokalen Modus und legt bei Klick auf "Speichern" oder "Speichern Unter" die aktuelle Modelldatei automatisch im Downloads Ordner des jeweiligen Benutzers ab.
Und der Öffnen-Dialog erlaubt es dem Benutzer auf aus diesem Ordner Datei zum bearbeiten auszuwählen, indem automatisch der Datei-Explorer geöffnet wird.

![Graph und MongoDB sind deaktiviert](./images/GraphMongoDisable.png)

![lokale Datei öffnen](./images/dateioeffnenlokal.png)


Aber auch wenn MongoDB oder Microsoft Graph aktiviert sein sollten, können Dateien lokal abgelegt werden. Dafür stehen im Speichern-Dialog der Button "Herunterladen" und ich Öffnen-Dialog der Button "Durchsuchen" zu Verfügung.

![Dateien Herunterladen oder Durchsuchen](./images/dateidownloaddurchsuchen.png)


# Dateien in SharePoint Bibliotheken ablegen

## Vorteile
Wenn die Benutzer über Zugriff auf einen SharePoint Server verfügen, können sie die Dateien direkt in SharePoint Bibliotheken ablegen. Das hat den Vorteil dass SemTalk Online stark in die bisherige Dateistruktur des Unternehmens integriert werden kann und auch die Benutzer- und Zugriffsverwaltung über die bestehenden Microsoft 365 Accounts und die entsprechenden Berechtigungen in Teams oder SharePoint organisiert werden kann.

Zusätzlich können alle Funtktionalitäten der SharePointdateiverwaltung ebenflalls für die SemTalk Online Dateien genutzt werden, z.B. Versionierung, Metadatenspalten etc.


## Anmeldevorgang
Ist die Verwendung von Microsoft Graph aktiviert oder wird SemTalk Online im Microsoft SharePoint Kontext genutzt, können die Dateien in SharePoint Bibliotheken abgelegt werden. Die Benutzer müssen dann jedoch mit ihrem Office 365 Account eingeloggt sein. Wird SemTalk Online als Teams Tab oder auf sonstige Art in der eigenen Microsoft 365 Umgebung betrieben sind die Benutzer bereits angemeldet und SemTalk Online nutzt den Account des Benutzers um mittels des Genehmigung auf die Dateien über Microsoft Graph zuzugreifen. In Ausnahmefälle kann es notwendig sein sich erneut über den M365 Login Button aus dem Benutzermenü anzumelden.

![Mit dem Microsoft 365 Account anmelden](./images/M365anmelden.png)

Wird mit der SemTalk Online Web Applikation gearbeitet, ist nach Aktivierung von Microsoft Graph ein ANmeldevorgang mit dem Microsoft 365 Account des Benutzers zwingend erforderlich und wird auch bei jeder Nutzung des Tools erneut abgefragt, da sich die Web Applikation außerhalb der Microsoft 365 Umgebung des Benutzers befindet.

## Eine vordefinierte feste Bibliothek nutzen

SemTalk Online kann mit einer fest definierten SharePoint-Bibliothek für alle Benutzer betrieben werden. Dies macht vor allem Sinn wenn mehrere Modellierer längere Zeit gemeinsam und strukturiert an den Modelldateien arbeiten sollen. Dieses Szenario ist möglich wenn SemTalk Online als Tab in einem Team in Microsoft Teams, als SharePoint WebPart oder als Web Applikation mit Zugriff auf einen SharePoint Server genutzt wird. 

In den SemTalk Optionen im Tab Microsoft 365 kann diese Konfiguration eingesehen werden. Im Beispielbild hat diese Bibliothek den Namen "SDX" und befindet sich auf einer Site namens "Modellierung". Ein Order könnte ebenfalls noch angegeben werden. Der Benutzer muss natürlich eine Lese/Schreibberechtigung für die SharePoint Seite besitzen, um Dateien aus der angegeben Bibliothek öffnen und speichern zu können.

![SemTalk Optionen für eine feste Bibliothek](./images/festeBibliothek.png)

Ein Benutzer mit Administrationsrechten kann diese Einstellungen für alle anderen Benutzer ändern und als Standardwert einsetzen.
Wird SemTalk Online als Tab in Microsoft Teams sind Bibliotheksname und SharePoint Seite direkt beim Anlegen in der Tab Konfiguration einzutragen.

## Ohne fest Bibliothek arbeiten

Aber auch ein Modus in dem der Dateispeicherort für jeden Dateispeicher- oder Dateiöffnungsvorgang neu ausgewählt werden kann, ist einstellbar. Dieser kann aktiviert werden, indem "fest eingestellte Bibliothek" in den SemTalk Online Optionen deaktiviert wird. Alle Nutzer können dann frei entscheiden wo sie Dateien ablegen oder von wo diese geöffnet werden. Wird SemTalk Online als persönliche App genutzt, muss dieser Modus zwangsläufig genutzt werden, da es dann keine Möglichkeit gibt vordefiniert Einstellungsinformationen abzulegen da eine persönliche App nicht wie ein Team als SharePoint Struktur existiert und daher keine Bibliotheken oder andere Speicherorte vorhanden sind.

In den SemTalk Optionen kann deaktiviert werden dass eine feste SharePoint Bibliothek genutzt werden soll.

![SemTalk Optionen: feste Bibliothek deaktivieren](./images/ohnefestebibliothek.png)

Im Öffnen- sowie im Speichern-Dialog muss dann immer eine SharePoint Seite ausgewählt werden. Diese geschieht indem im Suchfenster des Dialogs der Name oder ein Teils des Namens einer SharePoint Seite, auf der der Benutzer Mitglied ist, angegeben wird und dann eine Suche gestartet wird. SemTalk Online zeigt alle passenden SharePoint Seiten des Benutzers an und erlaubt es in den gefunden Seiten zu navigieren und eine spezifische Bibliothek zum abspeichern zu wählen.

![SemTalk Optionen: feste Bibliothek deaktivieren](./images/ohnefestebibliothekoeffnen.png)


# Dateien in einer MongoDB ablegen

## Vorteile
Eine MongoDB eignet sich sehr gut als Datenbank für SemTalk Online, da sie eine flexible, dokumentenorientierte Struktur bietet. Modellinformationen, Metadaten und Benutzerinteraktionen können direkt als JSON-ähnliche Dokumente gespeichert werden, ohne dass ein starres Schema vorgegeben werden muss. Dies erleichtert die Verwaltung komplexer und variabler Modellinhalte. MongoDBs können in der Cloud als auch auf eigenen Servers gehostet werden und sind somit flexibel und schnell aufsetzbar.

MongoDB wurde daher als Datenbanksystem für SemTalk Online ausgewählt, was außerhalb der Microsoft Umgebung betrieben werden kann.

Wird SemTalk Online mit MongoDB betrieben, müssen sich alle Benutzer einen Account auf deiser Datenbank anlegen und auch immer einloggen bevor auf der Datenbank geabreitet werden kann.

## Eine MongoDB anlegen und einrichten

Auf Anfrage unterstützt die Semtation GmbH neue Kunden beim Erstellen eines MongoDB Server, aber jeder Kunde hat die Möglichkeit sich eigenständig darum zu kümmern und den Server selber zu betrieben und zu verwalten.

Eine MongoDB kann in der Cloud z.B. über https://account.mongodb.com/ gebucht werden. Aber auch direkt in Microsoft Azure können MongoDB Instanzen anglegt und betrieben werden.
Hat Ihre Organisation eine eigenen Server Infrastruktur kann eine MongoDB auch lokal installiert werden: https://www.mongodb.com/docs/manual/installation/

Nachdem der MongoDB Server eingerichtet wurde, muss die Verbindungszeichenkette des Servers in einen verschlüsselten Token umgewandelt werden, die in SemTalk Online hinterlegt werden muss.

In den Optionen von SemTalk Online im Tab MongoDB gibt es Hilfen zur finalen Einrichtung der eigenen Datenbank.

![SemTalk Optionen: Neue Datenbank einrichten](./images/copydb.png)

- Datenbank oder Repository kopieren anwählen
- die Verbindungszeichenkette des Servers bei "MongoDB Server" einfügen
- Encode klicken und den so erzeugten Verbindungstoken an einem anderen Ort socher ablegen (dieser Token kann zukünftig im Feld "MongoDB Verbindung" eingetragen werden um sich mit der eigenen DB zu verbinden)
- im Feld Typ "Bibliothek" wählen
- bei "Quelle" den Wert "empty" auswählen. Es handelt sich dabei um eine leere DB, die als Kopiervorlage für die neue Datenbank genutzt werden kann
- bei "Ziel" den Namen der neuen Datenbank-Collection eingeben, z.B. semtalkonline. Diese Collection wird dann auf dem Server während des Kopiervorgangs angelegt und mit den entsprechenden Datenbanktabellen gefüllt.
- zum Abschluss "Kopieren" drücken. Die neue Datenbank wird nun mit den Grundinformationen befüllt.

## MongoDB Verbindungstoken hinterlegen
Wie der MongoDB Token in SemTalk Online abgelegt werden kann, kommt auf die Art der SemTalk Online Applikation an.

In der Web-Anwendung kann der Token zum einen in den Optionen im Tab "MongoDB" ins Feld "MongoDB Verbindung" eingefüht werden, aber vor allem über die SemTalk Online Startseite. Dort muss der Buttion "Verbindung" genutzt werden um den Token zu hinterlegen. Beim initialen Starten der SemTalk Online Applikation lädt SemTalk Online dann direkt den zugehörigen neuen MongoDB Server.

![SemTalk Optionen: Neue Datenbank einrichten](./images/MongoDBToken.png)

![SemTalk Optionen: Neue Datenbank einrichten](./images/MongoDBToken2.png)

![SemTalk Optionen: Neue Datenbank einrichten](./images/MongoDBToken3.png)

Soll eine MongoDB eingerichtet werden obwohl SemTalk Online in einer Microsoft 365 Umgebung gehostet, schauen Sie bitte in den entsprechenden Wiki Seiten für mehr Informationen.







