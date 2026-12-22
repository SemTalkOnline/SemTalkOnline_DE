Der Schablonen Editor ist ein Werkzeug, welches nur für Administratoren zugänglich ist. Mit ihm können die Schablonen der jeweiligen Diagrammtypen innerhalb der geöffneten Datei angepasst werden. Dieses Werkzeug eigntet sich daher zur individuellen Anpassung einzelner Modelle oder um geänderten Schablonen über Vorlagen bereitzustellen.

Sollen neue Shapes in die Schablone eingefügt werden, ist es vorteilhaft wenn Vertrautheit mit Meta-Modellierung in SemTalk vorliegt. Es empfiehlt sich daher die [Wiki Seite: Meta-Modellierung](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/Meta-Modellierung) zu lesen.

# Der Schablonen Editor

Geöffnet wird der Schablonen Editor über die Menüleiste Extras--> Anpassen --> Schablone
![SemTalk Schablonenen Editor Öffnen](./images/schablone/schablonemenue.png)

Der Schablonen Editor listet initial alle Symbole der Schablone auf, die zum aktuell geöffneten Diagrammtyp zugeordnet ist. Über das Auswahlfeld "Diagrammtyp" kann dies jedoch auch innerhalb des Dialoges umgestellt werden.

In der Menüleiste stehen folgende Einträge zur Auswahl:
* Bearbeiten (Stift Symbol): Zum Bearbeiten eines existierenden Eintrages
* Hinzufügen (Plus Symbol): Zu Anlegen eines neuen Eintrages
* Hoch/Runter (Pfeile): Die Reihenfolge, in der die Symbole in der Schablone dargestellt werden, kann über die Pfeile angepasst werden.
* Löschen (Mülleimer Symbol): Zum Löschen von Einträgen
* Schablone (Untermenü):
    * Speichern: Damit wird die Schablone in die Modelldatei übernommen. Die Datei zeigt zukünftig die neue Schablone anstelle der Standardschablone an.
    * Löschen: Die Schablone kann aus der Modelldatei entfernt werden. Danach wird wieder die Standardschablone für die Datei gezeigt.
    * Export: Eine Schablonen-Konfiguration kann als JSON Datei exportiert werden.
    * Import: Eine JSON Schablonen-Konfiguration kann importiert werden.

## Einen Eintrag anlegen oder bearbeiten   

Ein Schablonen Eintrag besteht aus zahlreichen Feldern:

* Name: Der Name des Symbols. Dieser wird angezeigt, wenn bei TextL nichts eingetragen ist.
* Key: Der interne Name des Symbols. Dieser wird benötigt um das Symbol mit der Objektklasse im SemTalk Metamodell zusammenzuführen. Key muss dabei der internen Name der Objektklasse sein.
* Subkey: Zur tieferen Unterscheidung von Symbolen. Ist nur relevant bei speziellen Elementen, wie BPMN Ereignissen oder Gateways. 
* textL: Hier kann aus es übersetzten Begriffen aus SemTalk Online ein Name ausgewählt werden. Dies ist optional.
* Breite: Die Breite in der das Symbol in der Schablone angezeigt wird.
* Höhe: Die Höhe in der das Symbol in der Schablone angezeigt wird.
* Typ: Zur Klassifizierung der Symbole. 
* sticky: Falls es sich um eine Schablone mit mehreren Abschnitten handelt, kann das Symbol an eine der Kategorien angeheftet werden.

![SemTalk Schablonenen Editor Eintrag bearbeiten](./images/schablone/schabloneedit.png)

## Einen Eintrag anlegen oder bearbeiten  (Beispiel)

Die Einträge aus dem vorangestellten Bild werden als Beispieleinträge betrachtet.
Es wird ein neues Symbol namens Anwendungssystemtyp in die Standard BPMN Schablone eingefügt. Als Symbolbild wird ein SVG genutzt, was als Link innerhalb der Semtation Umgebung verfügbar ist.

Nachdem der Eintrag angelegt wurde, taucht das Symbol in der Liste aller Symbole auf.

![SemTalk Schablonenen Editor Öffnen](./images/schablone/schabloneshapeadded.png)

Um die Änderung in die Datei zu übernehmen, muss der Speichern Knopf in der Menüleiste betätigt werden. Danach muss SemTalk Online oder die Schablone einmal neugeladen werden, damit auch die geänderte Schablone angezeigt wird.

Damit das Symbol die typischen SemTalk Eigenschaften bekommt sobald es auf das Zeichenblatt gezogen wurde, muss es mit einer SemTalk Objektklasse verknüpft werden. Dafür muss es im SemTalk Objektmodell die Klasse Anwendungssystemtyp geben.
Wie eine solche Objektklasse angelegt werden sollte, kann auf der [Wiki Seite: Meta-Modellierung](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/Meta-Modellierung) nachgelesen werden.

Es gilt zu beachten dass die Darstellung des Symbols (die URL zum SVG Bild) im Schablonen Editor, nur innerhalb der Schablone gilt. Die graphische Darstellung der Symbole, sobald diese auf das Zeichenblatt gezogen wurden, muss über die dazugehörige SemTalk Objektklasse konfiguriert sein. Siehe hierfür ebenfalls [Wiki Seite: Meta-Modellierung](https://github.com/SemTalkOnline/SemTalkOnline_DE/wiki/Meta-Modellierung). 

