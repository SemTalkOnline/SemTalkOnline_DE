**Die neue moderne Veröffentlichungsfunktion** ist schlanker und schneller im Vergleich zur vorher Bekannten. SemTalk Online nutzt nun einen speziellen Portalmodus und stellt auch in diesem Modus die Modelle durch MxGraph dar und nicht mehr als SVG. Dadurch fühlt sich das Handling im Leser-Portal mehr an wie die Modellierungsumgebung.

# Wie funktioniert ein SemTalk Online Prozessportal?

SemTalk Online erlaubt es Lesern ohne Account Modelle als konsolidierte Leserversion mit angepassten Menüs und Verhaltensweisen zur Verfügung zu stellen.
Diese Möglichkeit nen sich Portalmodus und ist durch ein entsprechendes Setup der SemTalk Online Umgebung steuerbar.

Ziel ist es die Modelle Personen zur Verfügung zu stellen, die keinerlei Zugang zum Modellierungswerkzeug haben und auch kein Wissen über Modellierung und SemTalk Online benötigen sollen. Diese Personen benötigen ebenfalls keinen Account um auf diese Leserversion zuzugreifen (außer wenn es anders gewollt und eingerichtet wird).

## Inhalt des Prozessportals

**Das Menü** des Portals zeigt nur Funktionalitäten, die Modelle nicht verändern sondern lediglich zur Navigation und Informationsaufnahme dienen. Weiterhin gibt es das Verschiebe- und Zommfenster, den Brotkrumenpfad zum geöffneten Diagramm und, oben rechts, den Dateiname und den Diagrammselektor.

![Portal: Menüs](./images/publishing/PortalMenus.png)


Veröffentlichte Modelldateien werden als einheitliche Prozesslandschaft ausgegeben. D.h. es wird ein **Prozessbaum** errechnet, welche alle Vernüpfungen bzw. Verfeinerungen und Refernenzen der Modelle untereinander in einer explorierbaren Baumstruktur darstellt. Dabei wird die Dateiebene verlassen und es rücken viel mehr die einzelnen Diagramme in den Vordergrund. Denn letztendlich sind die Diagramme die Prozessträger und sie beinhalten auch die Verknüpfungen zu anderen Diagrammen. 
Sobald Porzessmodelle veröffentlicht werden, wird diese Baumstruktur neuberechnet, um ergänzte, geänderte oder entfernte Diagramme oder Verbindungen berücksichtigen zu können.

![Portal: Prozessbaum](./images/publishing/Processtree.png)

Der Prozessbaum zeigt alle veröffentlichten Diagramme (mit Dateiname als Anhängsel) in der entsprechenden Hierarchie an. Durch Klick auf das Diagramm wird es geöffnet.

Desweiteren sind alle Objekte der einzelnen Diagramme und Prozesse in einer gemeinsamen Datenbasis. Dies kann dafür genutzt eine **modellübergreifende Suche** zu starten, um zu einzelnen Objekten alle Stellen zu finden, wo sie im Gesamtprozess eine Rolle spielen. (Im Beispiel ist es z.B. das Vorkommen der Klasse BPMN 2.0)

![Portal: Suche](./images/publishing/PortalSearch.png)



## Portalmodus aktivieren

Der Portalmodus sollte in Regelfall beim Einrichten der SemTalk Online Applikation direkt von einem berechtigten Administrator aktiviert werden, sodass er für alle Zugreifenden automatisch aktiv ist. Dies gilt ebenso für die Detaileinstellungen für Startdatei/diagramm, MongoDB und benutzten BackendEnd Service.

Es ist jeodch ebenso möglich über die SemTalk Online Optionen --> Tab: Leser alles Nötige einzutragen. Dies gilt dann jedoch nur für den Benutzer, der diese Einstellungen bei sich vorgenommen hat.

![Portalmodus aktivieren](./images/publishing/PortalActivate.png)

# Modelle veröffentlichen

![Öffnen Veröffentlichungsdialog](./images/publishing/MenuPublishingNew.png)

Der Veröffentlichungsprozess besteht aus 3 Schritten:

* Wahl des richtigen Veröffentlichungsprofils
* Kopieren der Modelldateien in die Veröffentlichungsdatenbank
* Anstoßen der Vorberechnung der Portalinformationen



# Veröffentlichungsprofile anlegen und verwalten

SemTalk erlaubt verschiedene Profile anzulegen, um mehrere Portale bedienen zu können. Diese Profile müssen initial einmal angelegt und konfiguriert werden.

Veröffentlichungsprofile beinhalten die Modellbibliothek, aus der die Modelle veröffentlicht werden sollen, die MongoDB, in welche die Modelle kopiert werden sollen und welche Vorberechnungen bei der Veröffentlichung durchgeführt werden sollen.

Zum Anlegen und Ändern der Profile muss das Optionsmenü im Portalveröffentlichungsdialog geöffnet werden.

![Veröffentlichungsprofile anzeigen](./images/publishing/PublishOptionsOpen.png)

Es öffnet sich der Übersichtsbildschirm mit den bereits angelegten Profilen.

![Veröffentlichungsprofile Übersicht](./images/publishing/PublishOptions.png)

Mittels des + und des Stift Icons können neue Einträge angelegt oder Bestehende bearbeitet werden.

Veröffentlichungsprofile sollten möglichst von Administratoren oder geschulten Benutzern angelegt werden, da die jeweilig anzugebenen Informationen spezifisch für den konkreten Anwendungsfall und Unternehmenskontext sind.

![Veröffentlichungsprofile Übersicht](./images/publishing/PublishOptionsDetails.png)


# Export Bibliothek verwalten

# Protokolle



# Technische Informationen