# Geschäftsprozesse mit KI-Agenten ausführen

SemTalk Online ermöglicht externen KI-Agenten, Geschäftsprozesse auf dem SemTalk-Backend zu starten und auszuführen. Der Agent stellt die Gesprächsschnittstelle bereit, während SemTalk den BPMN-Prozess und seinen Zustand verwaltet.

Dadurch muss die Geschäftslogik nicht innerhalb jedes einzelnen Agenten implementiert werden. Bestehende SemTalk-Prozessmodelle können von verschiedenen Agenten und Konversationsschnittstellen wiederverwendet werden.

## 1. Überblick

Ein KI-Agent kann SemTalk-Prozessdienste für folgende Aufgaben verwenden:

- Einen Geschäftsprozess starten.
- Anfangsinformationen an den Prozess übergeben.
- Aufforderungen zur menschlichen Eingabe entgegennehmen.
- Formulare den Benutzern präsentieren und deren Antworten erfassen.
- Einen unterbrochenen Prozess fortsetzen.
- Einen Prozess beenden, wenn er nicht mehr benötigt wird.

Der Prozess selbst wird auf dem SemTalk-Backend ausgeführt. Der Agent koordiniert die Interaktion zwischen Benutzer und Prozess.

### Typischer Ablauf

1. **Der Benutzer stellt eine Anfrage.** Zum Beispiel: "Ich möchte ein neues Mitarbeiterkonto beantragen."
2. **Der Agent identifiziert den Prozess.** Er bestimmt, welcher SemTalk-Geschäftsprozess geeignet ist.
3. **Der Agent startet den Prozess.** Er ruft `processstart` auf und übergibt den Prozessnamen sowie bereits verfügbare Informationen.
4. **SemTalk führt den Prozess aus.** Das Backend verarbeitet den BPMN-Workflow einschließlich automatisierter Aufgaben, Entscheidungen und agentischer Aktivitäten.
5. **Der Prozess kann eine Benutzereingabe anfordern.** Wenn eine menschliche Entscheidung oder zusätzliche Information erforderlich ist, kann der Prozess pausieren und eine Adaptive Card zurückgeben.
6. **Der Agent erfasst die Antwort.** Er präsentiert die Karte dem Benutzer und übermittelt die Antwort mit `processstep`.
7. **Der Prozess wird fortgesetzt.** Der Agent wiederholt diese Interaktion, bis der Prozess abgeschlossen oder beendet wird.

## 2. Verfügbare Prozessoperationen

Der SemTalk-MCP-Server stellt drei Prozessoperationen bereit.

### `processstart` — Einen Prozess starten

Startet einen Geschäftsprozess auf dem SemTalk-Backend.

Ein Prozess kann auf verschiedene Weise identifiziert werden:

- Über seinen Geschäftsprozessnamen (`processName`).
- Über den Modellnamen (`modelName`) und/oder die Diagramm-ID (`diagramId`).
- Durch Bereitstellung einer BPMN-Prozessdefinition (`bpmn` oder `definition`).

Die MCP-Werkzeuge verwenden denselben SemTalk-Prozessmanager und führen BPMN auf dem Backend aus. BPMN wird nicht im externen Agenten ausgeführt.

Mindestens eine Prozessreferenz oder -definition ist erforderlich:

- `processName` oder `name`
- `modelName` und/oder `diagramId`
- `bpmn`
- `definition`

Eine bereitgestellte Definition hat Vorrang vor der Auflösung über Prozessnamen oder Modell.

| Parameter | Typ | Erforderlich | Beschreibung |
|---|---|---:|---|
| `processName` | string | Nein* | Aufzulösender Geschäftsprozessname. |
| `name` | string | Nein* | Alias für `processName`. |
| `modelName` | string | Nein* | Modell, das den Prozess enthält. |
| `diagramId` | string | Nein* | BPMN-Diagrammkennung. |
| `bpmn` | object | Nein* | BPMN-Prozess-JSON-Definition. |
| `definition` | object | Nein* | Vollständiges Laufzeitobjekt; kann `bpmn` enthalten. |
| `sessionId` | string | Nein | Vom Aufrufer bereitgestellte Prozess-/Sitzungskennung. |
| `userQuery` | string | Nein | Anfangsanweisung oder Benutzereingabe. |
| `env` | object | Nein | Anfangswerte der Prozessvariablen. |
| `language` | string | Nein | Laufzeitsprache; Standard ist `english`. |
| `recordHistory` | boolean | Nein | Ob der Prozessverlauf aufgezeichnet wird; Standard ist `true`. |
| `keepsession` | boolean | Nein | Ob die Prozesssitzung erhalten bleibt; Standard ist `true`. |

Der Agent kann Anfangsinformationen über `env` und eine anfängliche Anweisung über `userQuery` übergeben.

**Beispiel:**

```json
{
  "processName": "Employee Onboarding",
  "userQuery": "Start onboarding for John Smith.",
  "env": {
    "employeeName": "John Smith",
    "department": "Sales",
    "startDate": "2027-02-01"
  }
}
```

Die Antwort enthält eine Prozess-ID (`processId`). Der Agent muss diese ID speichern, um den Prozess fortsetzen oder beenden zu können.

Wenn eine Benutzerinteraktion erforderlich ist, kann der Prozess eine Adaptive Card zurückgeben. Der Agent sollte die Antwort prüfen und jede zurückgegebene Interaktion behandeln, bevor er versucht, den Prozess fortzusetzen.

Für den Start aus einer BPMN-Definition muss ein nicht leeres Array `bpmn.processes` bereitgestellt werden:

```json
{
  "bpmn": {
    "processes": [
      {
        "id": "employee-onboarding",
        "name": "Employee Onboarding",
        "lanes": [],
        "elements": []
      }
    ]
  },
  "env": {
    "employeeName": "John Smith"
  }
}
```

Wissensgraphen, Ontologien oder andere Nicht-BPMN-Modelle dürfen nicht als Prozessdefinitionen übergeben werden. `definition` kann stattdessen das vollständige Laufzeitobjekt enthalten, zum Beispiel `{ "definition": { "bpmn": { "processes": [] } } }`; das illustrative leere Process-Array muss durch die vollständige Prozessdefinition ersetzt werden.

Wenn `sessionId` fehlt, erzeugt der Server eine UUID. Verwenden Sie die zurückgegebene `processId` für alle folgenden Aufrufe. Eine vom Aufrufer bereitgestellte `sessionId` sollte nur wiederverwendet werden, wenn gezielt dieselbe Ausführung fortgesetzt oder wieder aufgenommen werden soll.

### `processstep` — Einen Prozess fortsetzen

Setzt einen zuvor gestarteten Prozess fort.

Der erforderliche Parameter ist `processId`, den `processstart` zurückgegeben hat. Der Agent kann einen Prozess fortsetzen, indem er Folgendes übermittelt:

- Eine Antwort auf eine Adaptive Card (`adaptiveCardResponse` oder `cardResponse`).
- Eine explizite Fortsetzungsnutzlast (`resume`).
- Aktualisierte Prozessvariablen (`env`).
- Eine Folgeanweisung (`userQuery`).

| Parameter | Typ | Erforderlich | Beschreibung |
|---|---|---:|---|
| `processId` | string | Ja* | Von `processstart` zurückgegebene Kennung. |
| `sessionId` | string | Ja* | Alias für `processId`. |
| `adaptiveCardResponse` | object | Nein | Übermittelte Daten einer Adaptive Card. |
| `cardResponse` | object | Nein | Alias für `adaptiveCardResponse`. |
| `resume` | object | Nein | Explizite Nutzlast zur Fortsetzung des Prozesses. |
| `env` | object | Nein | Aktualisierte Prozessvariablen. |
| `userQuery` | string | Nein | Folgeanweisung oder Benutzereingabe. |
| `taskId` | string | Nein | Unterbrochene BPMN-Aufgabenkennung. |
| `currentNode` | string | Nein | Aktueller unterbrochener Prozessknoten. |
| `parentThreadId` | string | Nein | Kanonische Prozess-Thread-Kennung, falls bereitgestellt. |

Es muss entweder `processId` oder `sessionId` übergeben werden. Mehrere Fortsetzungsvarianten sollten vermieden werden. Der MCP-Adapter wählt die Nutzlast in dieser Reihenfolge:

1. `resume`
2. `adaptiveCardResponse` oder `cardResponse`
3. `env`
4. `response`, falls bereitgestellt
5. Verbleibende MCP-Argumente

**Beispiel: aktualisierte Prozessvariablen übermitteln**

```json
{
  "processId": "process-session-id",
  "env": {
    "managerApproved": true,
    "approvalComment": "Approved."
  }
}
```

**Beispiel: eine Adaptive-Card-Antwort übermitteln**

```json
{
  "processId": "process-session-id",
  "adaptiveCardResponse": {
    "employeeName": "John Smith",
    "department": "Sales",
    "confirmed": true
  }
}
```

Die tatsächliche Adaptive-Card-Antwort muss die übermittelten Feldwerte und, sofern von der Karte verlangt, die Aktionsdaten enthalten. Der Agent sollte die vom Benutzer übermittelte Antwort an SemTalk zurückgeben, statt Antworten zu erfinden oder zu rekonstruieren.

Wenn die Adaptive-Card-Antwort keine Aktion enthält und `taskId` oder `currentNode` bereitgestellt wird, erstellt der MCP-Adapter eine `Action.Submit`-Nutzlast für `completeUserTask`.

`resume` wird verwendet, wenn der Prozess oder die Kartendaten eine explizite Fortsetzungsstruktur erfordern:

```json
{
  "processId": "process-session-id",
  "resume": {
    "approved": true,
    "comment": "Approved by the department manager."
  }
}
```

Nach `processstep` sollte der Agent den zurückgegebenen Prozessstatus prüfen. Der Prozess kann abgeschlossen sein, eine weitere Benutzereingabe erfordern oder weiterhin ausgeführt werden.

### `processstop` — Einen Prozess beenden

Beendet eine Prozesssitzung und bereinigt deren Laufzeitressourcen.

Es muss entweder `processId` oder `sessionId` übergeben werden.

**Beispiel:**

```json
{
  "processId": "process-session-id"
}
```

Die Antwort bestätigt die Prozess-ID und zeigt an, dass der Prozess beendet wurde.

Eine Antwort zum Beenden enthält typischerweise:

```json
{
  "processId": "process-session-id",
  "stopped": true,
  "result": {}
}
```

`processstop` darf nur zum Beenden des Prozesses verwendet werden. Es darf nicht aufgerufen werden, nur weil der Prozess auf eine Benutzereingabe wartet.

### Prozessantwort

Die öffentlichen Prozesswerkzeuge geben verfügbare Felder normalisiert zurück:

| Feld | Beschreibung |
|---|---|
| `processId` | Kennung für spätere Aufrufe von `processstep` und `processstop` |
| `sessionId` | Prozesssitzungskennung |
| `status` | Sitzungsstatus, zum Beispiel `running` |
| `interrupted` | Ob die Ausführung pausiert ist |
| `currentNode` | Aktueller oder unterbrochener BPMN-Knoten |
| `next` | Nächste Diagrammknoten |
| `processVariables` | Aktuelle Prozessvariablen |
| `adaptiveCard` | Adaptive Card für eine menschliche Eingabe |
| `result` | Ursprüngliche Antwort der Prozesslaufzeit |

Beispiel einer unterbrochenen Antwort:

```json
{
  "processId": "process-session-id",
  "sessionId": "process-session-id",
  "status": "running",
  "interrupted": true,
  "currentNode": "approval-task",
  "next": ["approval-task"],
  "processVariables": {
    "employeeName": "John Smith"
  },
  "adaptiveCard": {
    "type": "AdaptiveCard",
    "version": "1.5",
    "body": [],
    "actions": []
  },
  "result": {}
}
```

Die genauen Felder in `result` und `processVariables` hängen vom Prozess ab. Der Agent sollte `interrupted`, `adaptiveCard`, `status` und `result` prüfen, statt anzunehmen, dass jeder Aufruf den Workflow abgeschlossen hat.

## 3. Prozesssitzungen und Kennungen

Jede Prozessausführung besitzt eine eindeutige Kennung (`processId`).

Der Agent sollte:

- Die von `processstart` zurückgegebene `processId` speichern.
- Dieselbe Kennung für jeden nachfolgenden `processstep`-Aufruf verwenden.
- Die Kennung beim Aufruf von `processstop` verwenden.
- Kennungen getrennt verwalten, wenn mehrere Prozesse aktiv sind.

Eine Prozesskennung verweist auf eine konkrete Ausführung und nicht nur auf das BPMN-Modell. Das erneute Starten desselben Prozessmodells erzeugt separate Prozesssitzungen, sofern keine bestehende Sitzungskennung ausdrücklich angegeben wird.

## 4. Prozessinformationen bereitstellen

Agenten können Informationen als Prozessvariablen an einen Prozess übergeben.

Anfangswerte werden über `env` in `processstart` bereitgestellt. Zusätzliche oder aktualisierte Werte können über `env` in `processstep` übergeben werden.

Zum Beispiel:

```json
{
  "env": {
    "customer": {
      "name": "Ada Lovelace",
      "email": "ada@example.com"
    },
    "requestType": "New account",
    "priority": "Normal"
  }
}
```

Diese Werte werden entsprechend der Prozessdefinition für den Prozess und seine Aufgaben verfügbar gemacht.

Informationen können schrittweise erfasst werden. Der Agent muss beim Start nicht jeden Wert kennen. Er kann weitere Informationen bereitstellen, wenn der Prozess danach fragt oder neue Informationen verfügbar werden.

Die Namen und die Struktur der Prozessvariablen sollten den Konventionen des jeweiligen Prozessmodells folgen.

## 5. Menschliche Interaktion und Adaptive Cards

Ein BPMN-Prozess kann Aufgaben enthalten, die eine Interaktion mit einer Person erfordern, zum Beispiel:

- Einen Antrag genehmigen oder ablehnen.
- Zusätzliche geschäftliche Informationen bereitstellen.
- Eine vorgeschlagene Aktion bestätigen.
- Zwischen Alternativen auswählen.
- Ein strukturiertes Formular ausfüllen.

Wenn der Prozess eine Aktivität erreicht, die eine Benutzerinteraktion erfordert, kann SemTalk eine Adaptive Card zurückgeben.

Der Agent fungiert als Schnittstelle zwischen Prozess und Benutzer:

1. Die Prozessantwort lesen und die zurückgegebene Karte sowie zugehörige Aufgabeninformationen identifizieren.
2. Die Adaptive Card im Interface des Agenten dem Benutzer präsentieren.
3. Die vom Benutzer übermittelten Werte erfassen.
4. Die Antwort mit `processstep` an SemTalk senden.
5. Die nächste Prozessantwort prüfen und den Vorgang wiederholen, falls eine weitere Interaktion erforderlich ist.

Der Agent sollte relevante Kartendaten einschließlich Aktionsdaten und Aufgabenkennungen beim Übermitteln der Antwort beibehalten. Je nach Antwort und Integration können zusätzlich aufgabenbezogene Informationen wie `taskId`, `currentNode` oder `parentThreadId` erforderlich sein.

Das Prozessmodell bleibt dafür verantwortlich, festzulegen, was nach der Antwort des Benutzers geschieht. Der Agent sollte BPMN-Entscheidungen oder Geschäftsregeln nicht durch eigene Annahmen ersetzen.

## 6. Verantwortlichkeiten von Agent und SemTalk

Der Agent und das SemTalk-Backend haben unterschiedliche, sich ergänzende Aufgaben.

| KI-Agent | SemTalk-Backend |
|---|---|
| Versteht die Anfrage des Benutzers | Führt BPMN-Prozesse aus |
| Identifiziert den geeigneten Prozess | Verwaltet Prozesssitzungen und Zustand |
| Startet einen Prozess | Führt Prozessaktivitäten aus |
| Stellt Formulare für Benutzer bereit | Stellt Adaptive Cards für Benutzeraufgaben bereit |
| Erfasst Benutzerantworten | Wertet Prozessentscheidungen aus |
| Übermittelt Informationen und setzt den Prozess fort | Ermittelt den nächsten Prozessschritt |
| Kommuniziert Ergebnisse an den Benutzer | Verwaltet Informationen zur Prozessausführung |

Diese Trennung ermöglicht es, denselben Geschäftsprozess durch verschiedene Agenten wiederzuverwenden, ohne die Implementierung zu duplizieren.

## 7. SemTalk-Prozesse mit verschiedenen KI-Agenten verwenden

Die Prozessoperationen werden über das Model Context Protocol (MCP) bereitgestellt. Jeder MCP-kompatible Agent kann sie verwenden, sofern er auf den SemTalk-MCP-Server und die erforderlichen Berechtigungen zugreifen kann.

Mögliche Integrationen sind:

- Microsoft-Copilot-Studio-Agenten.
- Benutzerdefinierte Agenten auf Basis von LangGraph oder LangChain.
- Agenten auf Basis des Microsoft Agent Framework.
- Andere MCP-kompatible KI-Plattformen.

Der externe Agent muss keine eigene BPMN-Ausführungsengine implementieren. Er ruft die SemTalk-Prozessoperationen auf, während der Prozess auf dem SemTalk-Backend bleibt.

## 8. Hinweise für Agentendesigner

Beim Konfigurieren eines Agenten für SemTalk-Prozesswerkzeuge sollten Anweisungen den vollständigen Lebenszyklus abdecken.

Der Agent sollte:

1. Die Absicht des Benutzers erkennen und den passenden Geschäftsprozess auswählen.
2. Informationen erfassen, die bereits aus der Unterhaltung verfügbar sind.
3. Den Prozess mit `processstart` starten.
4. Die zurückgegebene `processId` speichern.
5. Jede Prozessantwort auf Status und erforderliche Benutzerinteraktion prüfen.
6. Eine zurückgegebene Adaptive Card dem Benutzer präsentieren und die tatsächliche Antwort mit `processstep` übermitteln.
7. Weitere angeforderte Informationen erfassen und den Prozess fortsetzen.
8. Fortfahren, bis der Prozess einen Abschluss, einen Fehler oder einen anderen zustandsbezogenen Hinweis meldet.
9. `processstop` verwenden, wenn der Prozess beendet werden soll.

Der Agent darf nicht behaupten, dass ein Geschäftsvorgang abgeschlossen wurde, nur weil ein Prozess gestartet wurde. Er sollte einen Abschluss erst melden, wenn die Prozessantwort einen erfolgreichen Abschluss bestätigt.

Die folgende Ablaufsteuerung ist empfohlen:

```text
1. Die Anfrage des Benutzers verstehen.
2. Einen geeigneten BPMN-Prozess identifizieren.
3. Verfügbare Anfangsinformationen erfassen.
4. processstart aufrufen.
5. Die zurückgegebene processId speichern.

6. Wiederholen:
   a. interrupted, adaptiveCard, status und result prüfen.
   b. Bei Abschluss das Prozessergebnis melden und stoppen.
   c. Bei Unterbrechung adaptiveCard dem Benutzer präsentieren.
   d. Die tatsächlichen Kartendaten mit processstep übermitteln.
   e. Bei weiter laufendem Prozess gemäß Prozesszustand fortfahren.
   f. Bei Fehler melden oder eskalieren.

7. processstop nur aufrufen, wenn der Prozess beendet werden muss.
```

## 9. Zugriff, Sicherheit und Betrieb

- **MCP-Zugriff:** Der Agent muss für die Verbindung mit dem passenden SemTalk-MCP-Server konfiguriert sein.
- **Berechtigungen:** Der Zugriff auf den MCP-Server sowie auf die zugrunde liegenden Prozessmodelle und Unternehmensressourcen muss passend konfiguriert sein.
- **Prozessauswahl:** Der Agent sollte den beabsichtigten Prozess auswählen und keinen Prozess bei unsicherer Zuordnung starten.
- **Sitzungsverwaltung:** Der Agent muss für jeden aktiven Prozess die richtige `processId` behalten.
- **Benutzerantworten:** Der Agent sollte ausschließlich die tatsächlich vom Benutzer bereitgestellten Werte übermitteln und darf keine Genehmigungen oder anderen Entscheidungen erfinden.
- **Lang laufende Prozesse:** Der Agent oder seine Hostanwendung muss die Prozesskennung und alle für die spätere Fortsetzung benötigten Kontextinformationen speichern.
- **Beenden:** Sitzungen, die nicht mehr benötigt werden, sollten gegebenenfalls mit `processstop` beendet werden.

Authentifizierungsdetails, verfügbare Prozessmodelle und der Zugriff auf verbundene Unternehmenssysteme hängen von der jeweiligen SemTalk-Bereitstellung und MCP-Konfiguration ab.

Authentifizierung und Autorisierung müssen am MCP-Endpunkt und am Prozessrepository konfiguriert werden. Zu prüfen sind:

- Konnektivität und Transport des MCP-Endpunkts.
- Aufruferidentität und Zugriff auf Prozessmodelle.
- Berechtigungen für Unternehmensressourcen.
- Microsoft-365- oder SharePoint-Berechtigungen, soweit erforderlich.
- Datenschutz und Mandantentrennung.
- Sichere Aufbewahrung von Prozess-IDs im Gesprächs- oder Sitzungsstore.
- Fehlerbehandlung bei nicht verfügbaren Diensten und ungültigen Prozessreferenzen.

### Fehlerbehebung

| Situation | Prüfung |
|---|---|
| Prozess nicht gefunden | Prozessname, Modellname, Diagramm-ID, Repository und BPMN-Verfügbarkeit |
| `processId` fehlt | Antwort von `processstart` und Verarbeitung der Prozess-/Sitzungskennung |
| `processstep` lehnt den Aufruf ab | `processId` oder `sessionId` bereitstellen |
| Prozess wird nicht fortgesetzt | Adaptive-Card-Daten, `taskId`, `currentNode` und Fortsetzungsnutzlast |
| Benutzeraufgabe kann nicht abgeschlossen werden | Aufgaben-/Aktionsmetadaten und erwartete Ausgabvariablen |
| Variablen fehlen | Struktur von `env` und Variablennamen des Prozessmodells |
| Prozess meldet einen Fehler | Ursprüngliches `result`, Backendfehler, Berechtigungen und Dienstverfügbarkeit |
| Abschluss wird zu früh gemeldet | Backend-`status`, `interrupted` und finales `result` |

## 10. Zusammenfassung

SemTalk stellt ausführbare BPMN-Geschäftsprozesse externen KI-Agenten zur Verfügung.

Der Agent bietet die natürliche Sprachschnittstelle und koordiniert die Benutzerinteraktion. SemTalk übernimmt Prozessausführung, Zustandsverwaltung, Geschäftsregeln und den Ablauf des Workflows.

Dieser Ansatz trennt Konversationsintelligenz von kontrollierter Geschäftsausführung. Gleichzeitig können bestehende Prozessmodelle über verschiedene KI-Agenten und Plattformen hinweg wiederverwendet werden.

---

[Zurück zur Tutorialübersicht](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/Tutorial-Agentic-Workflows) | [English version](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/Running-Business-Processes-with-AI-Agents)
