# Dialoge und Webservices

Agentische Workflows können Menschen, externe Systeme und Datenbanken in den Ablauf einbeziehen.

## Human-in-the-Loop

Eine Benutzeraufgabe ist sinnvoll, wenn ein Mensch Daten eingeben oder bestehende Daten ändern soll.

SemTalk verwendet dafür:

* den Aufgabentyp **Benutzer**,
* eine **Adaptive Card** oder ein anderes Dialogformular,
* Eingabevariablen für die Daten, die dem Formular übergeben werden,
* Ausgabevariablen für die Daten, die der Benutzer zurückgibt.

## Adaptive Card erstellen

Für die Modellierung kann eine Adaptive Card über einen Generator erstellt oder in folgendem Designer entworfen werden:

![Human-in-the-Loop](./images/Agentic-Workflows/16-human-in-the-loop.png)

[Adaptive Cards Designer](https://adaptivecards.microsoft.com/designer)

Die Datenfelder der Eingabe- und Ausgabeobjekte müssen genau zu den Feldnamen der Adaptive Card passen.

## Benutzeraufgabe konfigurieren

1. Fügen Sie eine Aufgabe hinzu.
2. Setzen Sie den Aufgabentyp auf **Benutzer**.
3. Definieren Sie Datenobjekte für Eingaben und Ausgaben.
4. Hinterlegen Sie die Adaptive Card oder das Dialogformular.
5. Prüfen Sie, ob Feldnamen in Card und Variablen gleich geschrieben sind.

Beim Ausführen hält der Workflow an der Benutzeraufgabe und wartet auf eine Eingabe. Nach dem Absenden werden die Werte in die Prozessvariablen übernommen und der Ablauf fortgesetzt.

![Benutzeraufgabe konfigurieren](./images/Agentic-Workflows/17-benutzeraufgabe.png)

## Webservices aufrufen

Eine Aufgabe vom Typ **Service** ruft einen Webservice auf.

![Webservice-Aufgabe konfigurieren](./images/Agentic-Workflows/18-webservices.png)

Konfigurieren Sie:

* Adresse oder URL,
* HTTP-Methode,
* optionalen Header,
* optionalen JSON-Body,
* Eingabe- und Ausgabevariablen.

Im JSON-Body werden Prozessvariablen durch ihre Werte ersetzt. Die genaue Variablenschreibweise muss der Laufzeitkonvention entsprechen.

Beispielhafter Ablauf:

```text
GET    /api/items/{id}
POST   /api/items
PUT    /api/items/{id}
DELETE /api/items/{id}
```

## Service-Konfigurationen und Templates

Eine wiederkehrende Webservice-Konfiguration kann als **Template** angelegt und gespeichert werden. Die Konfiguration enthält dann beispielsweise:

* einen sprechenden Namen,
* die HTTP-Methode,
* die URL,
* Parameter und Header,
* den Request-Body,
* und die Verwendung der gespeicherten Vorgaben.

Templates funktionieren ähnlich wie vorbereitete Anfragen in Tools wie Postman. Sie können die Konfiguration wiederverwenden, statt URL, Methode und Body für jede Aufgabe erneut einzutippen.

![Vordefinierte Webservice-Templates](./images/Agentic-Workflows/26-service-templates.png)

Für Microsoft 365 stehen unter `/api/m365/` vordefinierte Aufrufe zur Verfügung. Beispiele sind:

* `sendMail`: E-Mail senden,
* `listitem`: Microsoft-365- oder SharePoint-Elemente auflisten,
* `createTodoTask`: eine Aufgabe anlegen.

Für MongoDB kann eine Collection über folgende Struktur angesprochen werden:

```text
/api/mongodb/<database>/collections/<collection>/items
```

Der HTTP-Aufruf wird mit der gewählten Methode ausgeführt. Prozessvariablen können im Body oder in Pfad-, Parameter- und Header-Werten verwendet werden.

Webservices können unter anderem verwendet werden für:

* Lesen von Daten,
* Erstellen neuer Datensätze,
* Aktualisieren vorhandener Datensätze,
* Löschen von Datensätzen,
* Aufrufe externer APIs.

## Microsoft 365 und Microsoft Graph

Mit Microsoft Graph können Microsoft-365-Daten im Workflow verwendet werden, zum Beispiel SharePoint-Inhalte.

Für die Anmeldung kann eine M365-Verbindung genutzt werden. Dabei wird der Workflow gegebenenfalls im Namen des angemeldeten Benutzers ausgeführt.

Die Option **Verbindungstoken** versucht, eine M365-Anmeldung zu verwenden und ein On-Behalf-Of-Token für Microsoft Graph zu erzeugen. Diese Option steht nicht für alle Botframework-Ausführungen zur Verfügung.

## Datenbankzugriffe

Die Laufzeit unterstützt je nach Backend-Konfiguration verschiedene Datenbank- und Dienstzugriffe:

* MongoDB über einen Service Task,
* Microsoft Graph über einen M365-Zugriff,
* MCP-basierte Werkzeuge,
* HTTP-Webservices.

Vergeben Sie nur die Berechtigungen, die der jeweilige Workflow tatsächlich benötigt.

---

[← Variablen, Objekte und Entscheidungen](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/Variablen-und-Entscheidungen) | [Tutorialübersicht](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/Tutorial-Agentic-Workflows) | [Nächster Schritt: Workflow testen und debuggen →](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/Agentic-Workflow-debuggen)
