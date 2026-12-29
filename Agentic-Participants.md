# Agentic Participants

In SemTalk ist ein Agentic Participant ein BPMN-Teilnehmer, der als Agent und als Werkzeug für andere Agenten genutzt werden kann.

![Agentic Participants](./images/Agentic-Workflows/29-agentic-participants.png)

## Teilnehmer als Agent

Eine Swimlane kann als **AgenticAgent** konfiguriert werden.

Ohne Prozessverfeinerung beantwortet der Participant Anfragen entsprechend seinem System Prompt.

Wenn der Participant einen zugeordneten Prozess hat, wird dieser Prozess ausgeführt, sobald der Participant aufgerufen wird.

Der Name und die Beschreibung des Agenten sind für die Auswahl durch andere Agenten entscheidend. Beschreiben Sie darin eindeutig:

* welche Aufgabe der Agent übernimmt,
* welche Informationen er benötigt,
* welches Ergebnis er liefert,
* wann ein anderer Agent ihn einsetzen sollte.

## Teilnehmer als Tool

In einer LangGraph-orientierten Architektur wird jeder Agentic Participant auch als Tool für andere Agenten bereitgestellt.

Hat eine Aufgabe verfügbare Tools, kann der Agent entscheiden:

* welches Tool er aufruft,
* in welcher Reihenfolge Tools aufgerufen werden,
* ob ein Tool für die aktuelle Anfrage relevant ist.

Die Entscheidung erfolgt durch das Sprachmodell und nicht durch eine feste BPMN-Verzweigung.

![Agentic Workflow als Tool-Kette](./images/Agentic-Workflows/30-agentic-workflows.png)

## Agentic Workflow ausführen

Wenn ein aufrufender Agent einen Agentic Participant einsetzt:

1. wird der Prozess des Participants gestartet,
2. werden passende Prozessvariablen an den Participant übergeben,
3. werden die Variablen mit dem Zustand des aufrufenden Agenten kombiniert,
4. werden lokale Aufgaben und Unterprozesse ausgeführt,
5. wird das Ergebnis an den aufrufenden Agent zurückgegeben.

Ein Ergebnis kann aus der letzten LLM-Ausgabe bestehen oder gezielt aus der Variable `finalAnswer` zurückgegeben werden.

## Unterschied zu klassischen Verfeinerungen

Eine klassische Verfeinerung im BPMN-Prozess wird als fest definierter Unterprozess ausgeführt.

Ein Agentic Participant wird dagegen von der KI als Werkzeug ausgewählt. Der aufrufende Agent entscheidet anhand der Agentbeschreibung und der Anfrage, ob und wann der Participant eingesetzt wird.

Damit entsteht eine Mischung aus:

* deterministischer BPMN-Steuerung,
* Variablenzustand,
* Gateway-Entscheidungen,
* KI-gesteuerter Toolauswahl,
* und lane-lokalen oder verfeinerten Unterprozessen.

## Lane-lokaler Prozess

Hat eine Lane einen sinnvollen internen Ablauf, kann die Engine dafür einen lokalen Untergraphen erstellen.

Einfachere Lanes können dagegen als promptgesteuerte Participants ausgeführt werden. Die Laufzeit versucht dann, die Lane mit dem jeweiligen System Prompt und den verfügbaren Tools direkt zu beantworten.

## Variablen beim Aufruf

Wichtig bei Agentic Participants:

* Sprecht miteinander über dieselben Variablennamen.
* Übergeben Sie nur notwendige Eingaben.
* Verwenden Sie `finalAnswer`, wenn das Ergebnis eindeutig als finale Antwort zurückgegeben werden soll.
* Verwenden Sie benannte Ausgabevariablen, wenn der aufrufende Prozess mit strukturierten Daten weiterarbeiten soll.
* Prüfen Sie, ob Objektvariablen oder Listen korrekt zusammengeführt werden.

## Praktisches Beispiel

Ein Hauptagent bearbeitet eine Kundenanfrage.

Mögliche Agentic Participants:

* **Dokumenten-Suche**: findet relevante Informationen über RAG.
* **Datensuche**: ruft einen Service oder eine Datenbank auf.
* **Freigabe-Agent**: führt einen Genehmigungsprozess mit einer Benutzeraufgabe aus.
* **Antwort-Agent**: formuliert die finale Antwort für den Benutzer.

Der Hauptagent entscheidet, welche Participants benötigt werden. Die BPMN-Prozesse innerhalb der Participants liefern die deterministischen Schritte, Datenabrufe und Prüfpunkte.

---

[← Workflow testen und debuggen](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/Agentic-Workflow-debuggen) | [Zurück zur Tutorialübersicht](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/Tutorial-Agentic-Workflows) | [Nächster Schritt: Agentic Workflows mit KI erzeugen →](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/Agentic-Workflow-mit-KI-erstellen)
