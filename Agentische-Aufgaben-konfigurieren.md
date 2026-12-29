# Agentische Aufgaben konfigurieren

Eine agentische Aufgabe wird über Eingaben, Ausgaben, einen Prompt und optionalen Kontext an das Sprachmodell übergeben.

![Agentische Eigenschaften](./images/Agentic-Workflows/09-agentische-eigenschaften.png)

## Prompt Template

Das **Prompt Template** enthält die konkrete Aufgabe für das Modell.

Schreiben Sie die Anweisung direkt und handlungsorientiert. Verwenden Sie die Namen der Eingabevariablen und geben Sie das gewünschte Ergebnis klar vor.

Zum Beispiel:

```text
Erstelle einen kurzen Witz zum Thema {thema}.
Berücksichtige die Sprache {zielsprache}.
Gib die Antwort in finalAnswer zurück.
```

Das Prompt Template wird mit einer LangChain `ChatPromptTemplate` gerendert. Platzhalter werden in geschweiften Klammern geschrieben:

* `{thema}` ersetzt eine ausgewählte Eingabevariable.
* `{customer.name}` liest den Wert `name` aus dem Prozessobjekt `customer`.
* Unbekannte Platzhalter bleiben unverändert stehen, zum Beispiel bleibt `{unbekannt}` im gerenderten Text erhalten.

Beispiel:

```text
Hallo {customer.name}, Ihre Bestellung {orderId} hat den Status {status}.
```

Wenn `customer.name` und `orderId` gesetzt sind, `status` aber nicht, wird daraus:

```text
Hallo Ada, Ihre Bestellung 42 hat den Status {status}.
```

Wählen Sie in **Inputs** nur die Variablen aus, die der Platzhalter tatsächlich benötigt. Ein Platzhalter wird nie aus einer Variablen ersetzt, die der Aufgabe nicht als Eingabe zugeordnet ist. Legen Sie zusätzlich fest, wie mit einem erhaltenen unbekannten Platzhalter oder einem leeren Wert umgegangen wird.

## System Prompt

Der **System Prompt** beschreibt Rolle, Persönlichkeit und Verhalten des Agenten.

Ein vorhandener System Prompt der Swimlane kann hier aufgabenspezifisch überschrieben werden. Verwenden Sie ihn beispielsweise für:

* Sprache und Tonfall,
* fachliche Rolle,
* Regeln für die Ausgabe,
* Sicherheitshinweise,
* zu vermeidende Inhalte.

## Empfohlene Promptstruktur

Verwenden Sie für jede agentische Aufgabe eine klare Struktur:

1. Aufgabe in einem Imperativ beschreiben.
2. Namen und Bedeutung aller Eingabevariablen nennen.
3. Gültige Ausgabeformate oder Werte festlegen.
4. Verhalten bei fehlenden Daten festlegen.
5. Eine Ausgabe nur als ein JSON-Objekt mit den definierten Ausgaben verlangen.

Beispiel:

```text
Bewerte den Text in text. Verwende titel für den Kontext.

Erzeuge exakt:
- bewertung: "OK" oder "NICHT_OK"
- begruendung: kurze Begründung

Wenn text leer ist, verwende "NICHT_OK" und begründe das fehlende Eingabedatum.
Antworte ohne Markdown und ohne zusätzlichen Text.
```

## Prüfliste

* Jeder im Prompt genannte Variablenname ist bei **Inputs** vorhanden.
* Jede spätere Prozessvariable ist bei **Outputs** vorhanden.
* Das Ausgabeformat passt zu den Ausgabeobjekten der Aufgabe.
* Fehlende Daten werden behandelt.
* Der Prompt erklärt, was der Agent tun soll, nicht nur wie er sprechen soll.

## Tools

Unter **Tools** wählen Sie Werkzeuge aus, die der Agent bei Bedarf aufrufen darf.

Der Agent entscheidet selbst, ob und wann er ein Werkzeug benötigt. Entscheidend ist eine gute Beschreibung:

* des Agenten,
* der Aufgabe,
* des Werkzeugs,
* und des erwarteten Ergebnisses.

Das **Tools & Model**-Fenster lädt die aktuell verfügbaren Tools sowie Provider und Modelle. Die gewählten Provider benötigen gegebenenfalls Zugangsschlüssel im Backend.

## MCP Tools verwalten

MCP-Tools werden in einer separaten Werkzeugliste im Workflow-Tool verwaltet. Dort können Sie Werkzeuge anlegen und auswählen, die der Agent während der Ausführung verwenden darf.

Für ein Tool werden unter anderem Name, URL, Signatur und Beschreibung angezeigt. Die Beschreibung sollte eindeutig erklären, welche Daten das Tool benötigt und welche Aufgabe es erfüllt.

![MCP-Tools verwalten](./images/Agentic-Workflows/09-mcp-tools.png)

## Provider und Modell

Wählen Sie einen Provider und ein Modell aus dem Repository aus. Wenn nichts ausgewählt wird, verwendet die Laufzeit derzeit standardmäßig:

* Provider: `openai`
* Modell: `gpt-5.4-nano`

Ein stärkeres oder teureres Modell kann bessere Ergebnisse liefern. Prüfen Sie bei produktiven Workflows auch Kosten, Datensouveränität und Verfügbarkeit.

Optional können Sie die **Agentic Temperature** festlegen. Niedrigere Werte führen für gleichartige Eingaben eher zu vorhersehbaren Antworten. Höhere Werte erhöhen die Variation der Ausgabe.

## Agentic Key

Mit **Agentic Key** können Sie einen API-Schlüssel für diese einzelne Aufgabe hinterlegen. Verwenden Sie diese Option nur, wenn die Aufgabe einen eigenen Zugang benötigt.

Prüfen Sie, ob der Schlüssel für die Berechtigung für das gewünschte Modell oder den gewünschten Dienst ausreicht.

![Agentic Key konfigurieren](./images/Agentic-Workflows/09-agentic-key.png)

## RAG

Mit **RAG** bestimmen Sie, welche Wissensquelle als Kontext verwendet wird.

Mögliche Quellen sind:

* Vector Search mit einem Dokumentkontext,
* ein SemTalk-Modell als Kontext.

Die gefundenen Informationen werden als zusätzlicher Kontextblock an die Agentenanweisung angefügt.

![RAG-Kontext einer Aufgabe](./images/Agentic-Workflows/09-rag-quellen.png)

Für einen RAG-Eintrag wählen Sie den Typ, das SemTalk-Modell oder die Datenquelle und den zu verwendenden Kontextwert. VectorSearch kann beispielsweise die Prozessvariable `userQuery` als Suchtext verwenden.

Die kontextbezogene Zuordnung wird unter der RAG-Konfiguration angezeigt.

![RAG-Mapping konfigurieren](./images/Agentic-Workflows/09-rag-kontext.png)

## Knowledge Graph und Business Process

Im Eigenschaftenbereich können SemTalk-Modelle als Kontext gewählt werden:

* **Knowledge Graph**: liefert Daten aus einem Wissensmodell.
* **Business Process**: liefert Daten oder Struktur aus einem BPMN-Prozessmodell.

Der Wert kann auf den Namen eines SemTalk-Modells oder auf eine Prozessvariable verweisen. Damit kann ein vorheriges Ergebnis bestimmen, welcher Kontext geladen wird.

## RAG-Datenquellen verwalten

Im Bereich **RAG Tools** verwalten Sie die Datenquellen für die semantische Suche.

![RAG-Datenquellen verwalten](./images/Agentic-Workflows/09-rag-verwaltung.png)

Für SharePoint-Ordner wird eine MongoDB-Collection mit einem semantischen Suchindex verwendet. Mit **Upsert** werden Dokumente in den Index geladen.

Mit **Website** können Sie eine Website oder ein Video erfassen. Daraus wird eine Markdown-Datei in einer SharePoint-Liste erzeugt und für die semantische Suche bereitgestellt.

Über **TestDrive** testen Sie eine Suchanfrage und prüfen, ob die Datenquelle die erwarteten Inhalte findet.

---

[← Erster Agentic Workflow](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/Agentic-Workflow-erstellen) | [Tutorialübersicht](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/Tutorial-Agentic-Workflows) | [Nächster Schritt: Variablen, Objekte und Entscheidungen →](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/Variablen-und-Entscheidungen)
