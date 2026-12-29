# Variablen, Objekte und Entscheidungen

Im Agentic Workflow sind Prozessvariablen die gemeinsame Datenbasis aller Aufgaben.

![Variablen, Anweisungen und Bedingungen](./images/Agentic-Workflows/13-entscheidungen.png)

## Eingabe- und Ausgabevariablen

Über Datenobjekte definieren Sie, welche Variablen eine Aufgabe erhält und zurückliefert.

* Der Pfeil zum Aufgabensymbol kennzeichnet eine Eingabe.
* Der Pfeil vom Aufgabensymbol kennzeichnet eine Ausgabe.
* Die Variablen werden als Eingangsblock an das LLM übergeben.
* Ausgaben werden in den Prozesszustand übernommen und können von späteren Aufgaben wieder verwendet werden.

Wählen Sie kurze, sprechende Namen. Der richtige Name ist wichtiger als eine lange Beschreibung. Beispiel:

* `userQuery`
* `finalAnswer`
* `bewertung`
* `entwurf`
* `kundendaten`

## Objekte und verschachtelte Daten

Neben einfachen Zeichenketten und Zahlen können Variablen komplexe Objekte sein.

Beispiel:

```text
posting.title
posting.author
posting.text
posting.date
```

Die gemeinsame Objektvariable kann `posting` heißen. Der Zugriff auf Unterwerte erfolgt über Punkte:

```text
posting.author
posting.date
```

Objekte können beliebig verschachtelt werden:

```text
kunde.bestellung.datum
kunde.bestellung.positionen
```

Der Laufzeitwert einer Prozessvariable kann auch eine Liste sein:

```text
farben = ["rot", "grün", "gelb"]
```

Spezielle JavaScript-Werte sind:

* `null`: bewusst kein Wert
* `undefined`: Wert oder Eigenschaft ist nicht definiert

## Skriptaufgaben und Zuweisungen

Eine Aufgabe vom Typ **Skript** kann Variablen initialisieren oder verändern.

Eine Skriptaufgabe enthält Zuweisungsausdrücke mit:

* einer Zielvariable oder einer verschachtelten Eigenschaft wie `kunde.bestellung.datum`,
* einer Operation,
* einem Wert oder einer weiteren Prozessvariable.

Die Laufzeit löst zunächst verschachtelte Prozesspfade auf. Danach werden Werte je nach Form interpretiert:

* Zeichenketten in einfachen oder doppelte Anführungszeichen werden als Text verwendet,
* `true` und `false` werden zu Boolean-Werten,
* `null` und `undefined` werden zu den entsprechenden JavaScript-Werten,
* numerische Zeichenketten werden in Zahlen umgewandelt,
* `[wert1;wert2]` wird zu einem Array,
* `[]` wird zu einem leeren Array,
* ein `{...}`-Objekt wird als JSON geparst,
* der Name einer vorhandenen Prozessvariable wird durch ihren Wert ersetzt.

### Verfügbare Zuweisungsoperationen

| Operation | Bedeutung | Beispiel |
|---|---|---|
| `=` | Setzt die Zielvariable oder Eigenschaft auf den angegebenen Wert. | `bewertung = OK` oder `posting.author = kunde.name` |
| `+=` | Erhöht einen Zahlenwert; unterstützt außerdem Daten, Datums- und Dauerdifferenzen. | `versuche += 1` |
| `-=` | Verringert einen Zahlenwert; unterstützt außerdem Datum, Datum minus Datum und Dauern. | `rest -= 1` |
| ` = new` | Erzeugt ein Objekt mit einer `type`-Eigenschaft. | `ergebnis = new` mit dem Wert `Bericht` erzeugt `{ "type": "Bericht" }` |
| `concat` | Hängt einen Wert an eine bestehende Zeichenkette an. | `name concat "_neu"` |
| `date` | Setzt einen ISO-Datumswert. Bei leerem Wert wird das aktuelle Datum und die aktuelle Uhrzeit verwendet. | `datum date 2026-12-28` |
| `push` | Fügt einen Wert am Ende eines Arrays hinzu. Ist die Zielvariable kein Array, wird ein neues Array erzeugt. | `farben push grün` |
| `pop` | Entfernt das letzte Element eines Arrays. Das Element wird je nach Zielstruktur zurückgegeben beziehungsweise in der angegebenen Zielvariable abgelegt. | `farben pop letzteFarbe` |
| `append` | Fügt einen einzelnen Wert oder alle Elemente eines anderen Arrays an ein Array an. | `farben append weitereFarben` |
| `remove` | Entfernt das erste gefundene Element mit dem angegebenen Wert aus einem Array. | `farben remove rot` |
| `random` | Setzt eine Zufallszahl von `0` bis ausschließlich der angegebenen Obergrenze. | `zufall random 10` erzeugt einen Wert von `0` bis `9` |
| `guid` | Erzeugt eine neue GUID als Zeichenkette. Der angegebenen Wert wird nicht verwendet. | `id guid` |
| `regex` | Wendet einen regulären Ausdruck auf den angegebenen Wert an und speichert den Treffer oder die erste Erfassungsgruppe. | `nummer regex ([0-9]+)` |
| `debug` | Gibt den aktuellen Wert in der Browser-Konsole aus. | `bewertung debug` |

Zusätzlich sind in der Laufzeit-Konfiguration die Namen `delete`, `alert` und `log` definiert. Diese werden derzeit in der Skript-Ausführung nicht ausgewertet und verändern deshalb keine Variable.

### Zahlen, Daten und Dauern

Bei `+=` und `-=` unterscheidet die Laufzeit verschiedene Formen:

* Zahl plus Zahl bzw. Zahl minus Zahl,
* Datum plus Dauer,
* Datum minus Datum,
* Dauer plus Dauer,
* Dauer minus Dauer.

Dauern können unter anderem in diesen Formen verwendet werden:

* ISO-8601-Dauer wie `PT1H30M` oder `P2DT4H`,
* kompakte Dauer wie `45m`, `1h 30m` oder `2d 4h`,
* deutsche Angabe wie `45 Minuten`, `2 Tage 4 Stunden` oder `30 Sekunden`.

Die unterstützten Einheiten sind Tage (`d`), Stunden (`h`), Minuten (`m`) und Sekunden (`s`). ISO-Daten werden als Werte wie `2026-12-28T12:00:00.000Z` gespeichert.

### Verschachtelte Variablen

Operationen können auf verschachtelte Eigenschaften angewendet werden:

```text
kunde.bestellung.datum = 2026-12-28
kunde.bestellung.positionen push position
```

Fehlende Zwischenobjekte werden beim Setzen einer verschachtelten Eigenschaft angelegt. Bei anderen Operationen muss die Zielstruktur bereits vorhanden sein.

Ein Versuchszähler kann zum Beispiel bei jedem Durchlauf erhöht werden:

```text
versuche += 1
```

Bei Erreichen eines festgelegten Maximums kann eine Skriptaufgabe zusätzlich einen Aufgeben-Pfad setzen.

## Entscheidung nach einer Bewertung

Für eine Schleife oder Alternative wird häufig folgender Ablauf verwendet:

1. Eine Aufgabe erzeugt eine Bewertung.
2. Eine Gateway-Verzweigung prüft die Bewertung.
3. Eine Bedingung führt zum nächsten Pfad.

Beispiel:

* Alternative 1: `bewertung == "OK"`
* Alternative 2: `bewertung != "OK"`

Die Bedingung wird auf der ausgehenden Kante im Reiter **Bedingung** eingetragen.

Der Workflow kann dann zum Beispiel einen neuen Witz erzeugen, die Bewertung erneut prüfen und bei `OK` enden.

![Entscheidung und Bewertung](./images/Agentic-Workflows/13-entscheidungen.png)

## Bedingungen in Kanten und Schleifen

Bedingungen bestehen aus mehreren Ausdrücken. Die Ausdrücke werden in ihrer Reihenfolge geprüft und müssen zusammen erfüllt sein. Der erste nicht erfüllte Ausdruck endet die Prüfung.

Jeder Ausdruck enthält:

* `var`: ersten Wert oder Prozessvariablennamen,
* `op`: Operator,
* `val`: zweiten Wert oder Prozessvariablennamen.

Verschachtelte Prozesswerte werden über Punktpfade aufgelöst, zum Beispiel `kunde.bestellung.datum`. Zahlenwerte werden dabei als Zahlen konvertiert, wenn eine automatische Konvertierung möglich ist. `true`, `false`, `null` und `undefined` werden ebenfalls in die entsprechenden Werte umgewandelt.

### Ausgewertete Bedingungsoperatoren

| Operator | Bedeutung | Beispiel |
|---|---|---|
| `==` oder `===` | Strenge Gleichheit. Beide Operatoren werden durch dieselbe strenge Prüfung `===` ausgewertet. | `bewertung == OK` |
| `!=` oder `!==` | Strenge Ungleichheit. Beide Operatoren werden durch dieselbe strenge Prüfung `!==` ausgewertet. | `bewertung != OK` |
| `>` | Der erste Wert ist größer als der zweite Wert. | `versuche > 3` |
| `<` | Der erste Wert ist kleiner als der zweite Wert. | `versuche < 3` |
| `>=` | Der erste Wert ist größer oder gleich dem zweiten Wert. | `versuche >= 3` |
| `<=` | Der erste Wert ist kleiner oder gleich dem zweiten Wert. | `versuche <= 3` |
| `contains` | Der erste Wert enthält den zweiten Wert als Zeichenkette. | `text contains Witz` |
| `notcontains` | Der erste Wert enthält den zweiten Wert nicht als Zeichenkette. | `text notcontains Fehler` |
| `in` | Der erste Wert ist in einer durch Semikolons getrennten Liste enthalten. | `status in neu;offen;pruefung` |
| `not in` | Der erste Wert ist nicht in einer durch Semikolons getrennten Liste enthalten. | `status not in erledigt;abgebrochen` |
| `and` | Beide Werte müssen wahrheitsgemäß erfüllt sein. | `freigabe and berechtigt` |
| `or` | Mindestens einer der beiden Werte muss wahrheitsgemäß erfüllt sein. | `admin or freigabe` |
| `not` | Prüft die strikte Negation des zweiten Wertes gegen den ersten Wert. | `aktiv not true` |

Bei `and` und `or` wird die JavaScript-Wahrheitswertung verwendet. Bei `not` wird der zweite Wert negiert und das Ergebnis strikt gegen den ersten Wert verglichen.

Bei `in` und `not in` wird der zweite Wert als Liste mit Semikolon-Trennzeichen interpretiert. Beispiel: `a;b;c`.

### Operatornamen, die nicht ausgewertet werden

Die Laufzeitkonfiguration kennt zusätzlich folgende Namen: `like`, `not like`, `startswith` und `endswith`. Diese Namen sind derzeit nicht als Auswertungszweige in `gatewayConditions.ts` implementiert und sollten deshalb in aktiven Gateway-Bedingungen nicht verwendet werden.

Die Operatoren `is` und `is not` sind für SemTalk-Objekte vorgesehen. Da es beim SemTalk-Workflow keine Laufzeitinstanzen klassischer SemTalk-Typen gibt, vergleichen sie den Wert der Objekt-Eigenschaft `type` mit dem Vergleichswert:

* `objekt is Bericht` prüft `objekt.type == "Bericht"`.
* `objekt is not Bericht` prüft `objekt.type != "Bericht"`.

`is` und `is not` sind daher in der Laufzeit noch zu implementieren und sollten bis dahin nicht in aktiven Gateway-Bedingungen verwendet werden.

Ein Default- oder bedingungsloser Pfad kann verwendet werden, falls keine Bedingung zutrifft.

## Beispiel für einen begrenzten Wiederholungsablauf

Für einen Ablauf, der nicht endlos laufen darf:

1. Eine Skriptaufgabe setzt `versuche = 0`.
2. Der Agent erstellt einen Entwurf.
3. Eine Bewertung setzt `bewertung`.
4. Bei `bewertung == "OK"` führt der Pfad zum Ende.
5. Bei `bewertung != "OK"` erhöht ein Skript `versuche`.
6. Bei Erreichen des Maximums führt ein Skript zum Aufgeben-Pfad.

So werden Schleifen zwar flexibel, bleiben aber kontrollierbar.

![Versuchszähler und Skriptaufgaben](./images/Agentic-Workflows/14-versuch-zaehler.png)

![Objekte und Listen](./images/Agentic-Workflows/15-objekte.png)

## Unterprozesse und Schleifen

Eine Aufgabe kann als Unterprozess ausgeführt werden. Wie bei einer BPMN-Verfeinerung kann der Ablauf dann in ein separates Prozessdiagramm ausgelagert werden.

Für einen Unterprozess können Sie festlegen, ob die Daten:

* **sequenziell** verarbeitet werden,
* **parallel** verarbeitet werden,
* oder als **Schleife** über mehrere Elemente ausgeführt werden.

Die Eingabe muss für die Listenverarbeitung ein Array sein:

```text
elems = ["Element 1", "Element 2", "Element 3"]
```

Die Liste wird über die Eingabevariable `elems` übergeben. In der Schleife enthält die Laufvariable, zum Beispiel `zz`, jeweils das aktuell verarbeitete Element.

Bei Schleifen sollte zusätzlich eine Abbruchbedingung angegeben werden. Dadurch endet die Schleife auch dann kontrolliert, wenn kein weiteres Element verarbeitet werden soll oder ein Fehlerfall auftritt.

![Unterprozesse und Schleifen konfigurieren](./images/Agentic-Workflows/21-unterprozesse.png)

---

[← Agentische Aufgaben konfigurieren](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/Agentische-Aufgaben-konfigurieren) | [Tutorialübersicht](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/Tutorial-Agentic-Workflows) | [Nächster Schritt: Dialoge und Webservices →](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/Dialoge-und-Webservices)
