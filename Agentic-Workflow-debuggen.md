# Agentic Workflows testen und debuggen

Verwenden Sie den Workflow-Debugger, um einen agentischen Prozess schrittweise zu prüfen.

![Prozess ausführen und testen](./images/Agentic-Workflows/10-prozess-ausfuehren.png)

## Prozess ausführen

1. Öffnen Sie das Modell in der BPMN-Ansicht.
2. Wählen Sie **Prozess -> Workflow**.
3. Aktivieren Sie in den Debugger-Einstellungen den **Debugger-Stepper**.
4. Starten Sie die Ausführung mit **Chat** oder mit **Start**.

Bei **Chat** können Sie eine Eingabe in `userQuery` setzen. Beim Start über die Start-Einstellung gibt es kein Eingabefeld. Sie können dann Initialwerte im Einstellungsbereich als Umgebungs-JSON übergeben.

Beim ersten Start kann die Initialisierung etwas länger dauern.

## Einzelschritte

Im Stepper-Modus hält der Ablauf nach jedem Schritt.

Über **Weiter** erreichen Sie den nächsten Prozessschritt. Beobachten Sie dabei im Bereich **Status** die aktuellen Werte aller Prozessvariablen.

![Einzelschritte und Status](./images/Agentic-Workflows/11-einzelschritte.png)

Objekte werden im Statusbereich zunächst als Text dargestellt. Wenn Sie mit der Maus über den Wert fahren, wird die Struktur angezeigt.

![Status und Prozessvariablen](./images/Agentic-Workflows/20-debugger-status.png)

## Chat

Der Bereich **Chat** zeigt bisherige Benutzereingaben und Agentenantworten.

![Chat im Workflow-Debugger](./images/Agentic-Workflows/19-debugger-chat.png)

Damit der Chat zwischen mehreren Schritten die bisherigen Werte behält, muss die Einstellung **Status beibehalten** aktiviert sein. Dann werden die bisherigen Sitzungsvariablen in den nächsten Schritt übernommen.

## Verlauf

Der Bereich **Verlauf** zeigt alle bisher durchlaufenen Schritte.

Wenn Sie einen Eintrag auswählen, springt der Debugger zum entsprechenden Element im Prozessmodell.

![Verlauf im Workflow-Debugger](./images/Agentic-Workflows/21-debugger-verlauf.png)

## Ereignisse

**Ereignisse** zeigt aufgerufene Agenten, Tools, Webservices und Dialoge sowie deren Dauer.

Mit der Maus auf den Details können Sie Informationen zur Antwort eines LLM, eines Services oder eines Dialogs sehen.

![Ereignisse im Workflow-Debugger](./images/Agentic-Workflows/22-debugger-ereignisse.png)

## Haltepunkte

Im Debugger-Stepper hält der Workflow nach jedem Schritt.

Ist der Stepper deaktiviert, läuft der Prozess zunächst automatisch. Ein Haltepunkt an einem Modellobjekt hält den Ablauf an dieser Stelle an und wechselt in den Stepper-Modus.

Mit **Ausführen** setzen Sie den Ablauf bis zum nächsten Haltepunkt oder bis zum Ende fort.

![Haltepunkte im Debugger](./images/Agentic-Workflows/23-debugger-haltepunkte.png)

Mit **Stoppen** beenden Sie die Prozesssitzung.

## Visualisierung

Die **Visualisierung** zeigt:

![Visualisierung des Workflowverlaufs](./images/Agentic-Workflows/24-debugger-visualisierung.png)

* den bisher durchlaufenen Pfad,
* die Aufrufhierarchie von Agenten,
* aufgerufene Tools,
* eine Begründung für Toolaufrufe,
* den aktuellen Graphen und die resultierenden Zustandsübergänge.

## LLM-Informationen

Die LLM-Ansicht zeigt Informationen über bisher verwendete Modelle und Aufrufe.

Die angezeigten Kosten sind Schätzungen.

![LLM-Informationen](./images/Agentic-Workflows/25-debugger-llm.png)

## Dialoge im Debugger

Benutzeraufgaben werden während der Ausführung auch im Debugger dargestellt.

Sie können Eingaben im Dialog vornehmen und den Prozess fortsetzen, als würden Sie den späteren WebChat oder Teams-Bot verwenden.

![Dialoge im Debugger](./images/Agentic-Workflows/26-debugger-dialoge.png)

## Prozesssitzungen

Der Prozessmanager zeigt laufende und gespeicherte Prozesssitzungen.

Über den Prozessmanager können Sitzungen:

![Prozesssitzungen verwalten](./images/Agentic-Workflows/27-prozesssitzungen.png)

* geladen,
* gelöscht,
* angehalten,
* fortgesetzt,
* oder gestoppt werden.

## Einstellungen

Die wichtigsten Debugger-Einstellungen sind:

![Debugger-Einstellungen](./images/Agentic-Workflows/28-debugger-einstellungen.png)

* **Debugger-Stepper**: hält den Ablauf nach dem nächsten Schritt an.
* **Status beibehalten**: übernimmt die bisherigen Sitzungsvariablen in den nächsten Prozessschritt.
* **Verbindungstoken**: versucht eine M365-Anmeldung und verwendet ein On-Behalf-Of-Token für Microsoft Graph.
* **Initiales Umgebungs-JSON**: enthält Namen und Werte für die Prozessinitialisierung.
* **Eingangs-Moderator**: prüft Eingaben mit OpenAI Content Moderation.
* **Eingangs-Red Flags**: Stopworte oder Muster für Eingaben.
* **Ausgangs-Moderator**: prüft Ausgaben mit OpenAI Content Moderation.
* **Ausgangs-Red Flags**: Stopworte oder Muster für Ausgaben.

## Typische Fehlersuche

Wenn ein Agent unerwartete Ergebnisse liefert:

1. Prüfen Sie die Eingabevariablen im Bereich **Status**.
2. Prüfen Sie, ob der Prompt exakt die erwarteten Variablen nennt.
3. Prüfen Sie, ob alle Eingaben bei **Inputs** der Aufgabe ausgewählt sind.
4. Prüfen Sie, ob alle benötigten Ausgaben bei **Outputs** definiert sind.
5. Prüfen Sie im Bereich **Ereignisse**, ob ein Tool oder ein Kontext falsch aufgerufen wurde.
6. Prüfen Sie Gateway-Bedingungen und Schleifenbedingungen.

---

[← Dialoge und Webservices](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/Dialoge-und-Webservices) | [Tutorialübersicht](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/Tutorial-Agentic-Workflows) | [Nächster Schritt: Agentic Participants und Unterprozesse →](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/Agentic-Participants)
