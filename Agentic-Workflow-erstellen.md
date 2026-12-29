# Einen ersten Agentic Workflow erstellen

Diese Seite führt Sie durch die grundlegende Erstellung eines agentischen Workflows in SemTalk Online.

## 1. BPMN-Dokument erstellen

Wählen Sie **Datei -> Neu** und legen Sie ein neues Dokument mit der Notation **BPMN 2.0** an.

![SemTalk-Einstellungen](./images/Agentic-Workflows/03-einstellungen.png)

## 2. Agent-Swimlane erstellen

1. Ziehen Sie eine **Swimlane** aus der Schablone auf das Zeichenblatt.
2. Wählen Sie die Swimlane aus und geben Sie einen sprechenden Namen ein.
3. Öffnen Sie die **Eigenschaften** der Swimlane.
4. Setzen Sie die Klasse auf **AgenticAgent**.

![Agent-Swimlane anlegen](./images/Agentic-Workflows/04-agent-swimlane.png)

Die Swimlane definiert damit den Agenten, der die Aufgaben innerhalb dieses Bereichs ausführt. Die Beschreibung des Agenten ist später besonders wichtig, wenn dieser Agent von einem anderen Agenten als Werkzeug eingesetzt werden soll.

## 3. Start und Ende festlegen

1. Fügen Sie ein **Startereignis** hinzu.
2. Verbinden Sie das Startereignis mit der ersten Prozessaufgabe.
3. Fügen Sie genau ein **End-Ereignis** hinzu.
4. Prüfen Sie, ob jeder ausführbare Pfad zu diesem End-Ereignis führt.

![End-Ereignis prüfen](./images/Agentic-Workflows/07-end-event.png)

Mehrere End-Ereignisse sind möglich, können aber in der ersten einfachen Ausführung verwirrend sein. Legen Sie daher zunächst einen klaren, einzelnen Abschlusspunkt fest.

## 4. Agentische Aufgabe hinzufügen

Erstellen Sie eine Aufgabe mit einer der folgenden Methoden:

* ziehen Sie eine Aufgabe aus der Schnellschablone,
* verwenden Sie **Start -> Schablone**,
* ziehen Sie eine Aufgabe direkt aus der BPMN-Schablone.

Verbinden Sie die Aufgabe mit dem Start sowie mit dem Ende.

![Agentische Aufgabe anlegen](./images/Agentic-Workflows/05-agentische-aufgabe.png)

![BPMN Start](./images/SemTalkBPMNStart.png)

## 5. Aufgabentyp setzen

1. Wählen Sie die Aufgabe aus.
2. Öffnen Sie das Menü oder den Eigenschaften-Dialog.
3. Setzen Sie den Aufgabentyp auf **Agentisch**.

![Aufgabentyp Agentisch einstellen](./images/Agentic-Workflows/06-aufgabentyp.png)

Weitere Aufgabentypen sind:

* **Agentisch**: führt eine LLM-Anweisung aus und kann Tools verwenden.
* **Service**: ruft einen Webservice oder eine Datenbank auf.
* **Benutzer**: zeigt eine Adaptive Card oder einen Dialog an.
* **Skript**: setzt Variablen oder führt Ausdrücke aus.

## 6. Eingabe und Ausgabe definieren

Fügen Sie Datenobjekte hinzu und bestimmen Sie deren Pfeilrichtung:

* Pfeil zur Aufgabe: Eingabevariable
* Pfeil von der Aufgabe: Ausgabevariable

Für Chat-Eingaben und Chat-Ausgaben werden besonders die reservierten Namen empfohlen:

* `userQuery`: Eingabe der Benutzeranfrage
* `finalAnswer`: finale Antwort des Workflows

Die Variablen sollten sprechende Namen erhalten, zum Beispiel `thema`, `entwurf`, `bewertung` oder `kundendaten`.

![Eingaben und Ausgaben konfigurieren](./images/Agentic-Workflows/08-inputs-und-outputs.png)

Die Eingabevariablen werden dem Agenten als benannte Daten mitgegeben. Ausgabevariablen werden zur weiteren Verwendung im Prozess gespeichert.

Im Prompt Template können diese Eingaben mit LangChain-ChatPromptTemplate-Platzhaltern verwendet werden, zum Beispiel `{thema}` oder `{kundendaten.name}`. Ordnen Sie die entsprechende Variable als Eingabe zu. Unbekannte Platzhalter bleiben im gerenderten Prompt erhalten.

## Weiter

Im nächsten Schritt konfigurieren Sie [den Prompt, das Modell und die Tools der agentischen Aufgabe](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/Agentische-Aufgaben-konfigurieren).

---

[← Tutorialübersicht](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/Tutorial-Agentic-Workflows) | [Nächster Schritt: Agentische Aufgaben konfigurieren →](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/Agentische-Aufgaben-konfigurieren)
