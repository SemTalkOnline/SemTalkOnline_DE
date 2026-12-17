Das Speicherformat von Prozessdateien in SemTalk Online ist SDX.
Inhalt der Datei ist das SemTalk Objektmodell und die Graphik von MxGraph im JSON Format.
Vorlagendateien haben das Format STX.

Abgelegt werden die Dateien entweder in einer MongoDB oder in einer SharePoint Bibliothek.

## Fehlermeldung: Dateigröße

Wird eine Datei zu groß, kann es zu Beeinträchtigungen der SemTalk Online Funktionalität kommen. Zur Größe der Datei tragen vor allem eingebettete Bild bei. Im Bildermanager gibt es daher auch eine Warnung sobald dieser Größenbereich erreicht ist.

* Ladezeiten: Große Modelle laden langsamer.
* Auto-Speichern im lokalen Speicher: SemTalk Online speichert die Datei nach jeder relevanten Änderung im lokalen Speicher auf dem Gerät des Benutzers ab. Sodass der aktuelle Stand nicht verloren geht, falls die Applikation mal neugestartet oder aktualisiert werden muss. Für dieses Auto-Speichern ist jedoch nur eine maximale Größe von 5mb von den meisten Browsern erlaubt. 
Überschreitet die Datei diese Größe können die Speicherstände nicht mehr abgelegt werden. Der Benutzer muss die Datei in diesem Fall regelmäßig selber aktiv in der DB oder Bibliothek, um keinen Datenverlust zu erleiden.
* Veröffentlichen für das Portal: Ab einer Größe von  7 mb wird die Veröffentlichung in einer evtl. vorhandenen Portaldatenbank kritisch. Ab 10 mb wird das Veröffentlichen fehlschlagen.

Bekommt der Benutzer die Warnmeldung bzgl. der Dateigröße wird empfohlen die Größe zu veringern, wenn es möglich ist.