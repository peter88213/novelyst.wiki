# novelyst - Einführung

*novelyst* ist ein Organisationswerkzeug für das Romanschreiben mit *LibreOffice Writer* oder *OpenOffice Writer*. Es ist in Python geschrieben und sollte auf unterschiedlichen Betriebssystemen laufen, für die *Python* verfügbar ist, und zwar mindestens in der Version 3.6. Getestet wurde *novelyst* bisher unter Windows (Vista, 7 und 10), sowie unter Linux (Xubuntu). 

## Warum novelyst?

*LibreOffice Writer* (*) ist als Textverarbeitungssystem durchdacht, ausgereift und überaus leistungsfähig. Man kann, wenn man will, die Benutzeroberfläche anpassen, und es gibt über Makroprogrammierung und Erweiterungen eine enorme Funktionsvielfalt und für viele Probleme eine Lösung. Dazu kommt ein logisch aufgebautes System von Stil- und Dokumentenvorlagen. LibreOffice kann Dokumente drucken, in eine Vielzahl von Dateiformaten exportieren, PDF-Druckvorlagen in guter Qualität erzeugen und E-Books erstellen. 

Der *Navigator* von LibreOffice verschafft uns einen groben Überblick über die Dokumentstruktur auf Teile- und Kapitelebene:

![](https://github.com/peter88213/novelyst/blob/main/docs/Screenshots/w_de_LibreOffice01.png)


Was dem Office-Programm fehlt, ist eine kleinteilige Organisation von Metadaten für den Überblick über den Roman, so wie es spezialisierte Autorensoftware bietet. Was sind Metadaten? Wenn wir unseren Roman in Teile, Kapitel und Abschnitte unterteilen, können wir zum Beispiel für jede dieser Ebenen zusammenfassende Beschreibungen anlegen. Damit erhalten wir Inhaltsangaben auf Teil- Kapitel- und Abschnittsebene. Wir können uns über die Wortanzahl einen Überblick über die Länge von Teilen, Kapiteln und Abschnitten verschaffen. Wir können zu jedem Abschnitt Datum und Zeit der Handlung angeben. Wir können Abschnitte mit Figuren, Handlungsorten oder Gegenständen verknüpfen. Wir können die Handlungsstruktur von Abschnitten planen und erklären. Wir können Abschnitte mit Markierungen zum Grad der Fertigstellung versehen, oder mit Informationen zur Funktion des Abschnitts in der Geschichte, und wir können Abschnitten Notizen anhängen. All das kann uns entweder im Vornhinein bei der Planung, oder im Nachhinein bei der Überarbeitung von umfangreichen Romanen helfen. Und dazu ist *novelyst* gut. 

*novelyst* zeigt uns die Dokumentstruktur bis auf die Ebene der Abschnitte, zusammen mit den Metadaten:

![](https://github.com/peter88213/novelyst/blob/main/docs/Screenshots/w_de_novelyst01.png)

*novelyst* ordnet den Roman in einer Baumstruktur an. Wir können Teile, Kapitel und Abschnitte erzeugen, verschieben und löschen. Teile lassen sich in Kapitel umwandeln und umgekehrt. Einzelne Teile, Kapitel und Abschnitte können als "unbenutzt" markiert, also ausgeblendet werden. Dann tragen sie nicht zur Wortzählung bei und erscheinen nicht im exportierten Manuskript.

## Warum LibreOffice?

In seiner Grundausstattung dient *novelyst* also dazu, die Romanstruktur zu erzeugen, zu verändern und zu beschreiben. Es enthält den kompletten Roman mitsamt den Metadaten und weiteren Daten für die Recherche (z.B. Figuren- und Schauplatzbeschreibungen) in einer einzigen Datei mit der Endung *yw7*. 

Es gibt einen Texteditor als Zubehör ("Plugin"), mit dem sich die Abschnitte bearbeiten lassen. Mit diesem Plugin könnten wir *novelyst* auch als eigenständiges Autorenprogramm einsetzen, wie z.B. *yWriter* oder *Scrivener*. Dazu ist *novelyst* jedoch nicht gedacht, denn der Texteditor ist dazu einfach zu primitiv: Er hat keine Suchfunktion, keine Rechtschreibkontrolle und bietet nur eingeschränkte Bearbeitungsmöglichkeiten. Er ist dazu gedacht, auf die Schnelle mal einen Tippfehler zu korrigieren, oder auch einen "Wordsprint" zu machen, bei dem es nicht auf die Rechtschreibung ankommt. 

Für das komfortable Schreiben, und noch mehr für die ordentliche Gestaltung und die Druckausgabe des Romantexts wollen wir deshalb LibreOffice verwenden. Dazu exportieren wir den Roman zunächst als Manuskript aus *novelyst*. 

![](https://github.com/peter88213/novelyst/blob/main/docs/Screenshots/w_de_novelyst02.png)

Beim Export erzeugt *novelyst* am Beginn jedes Abschnitts einen Kommentar mit dem Abschnittstitel. Auf diese Weise kann man die Abschnitte im Navigator auswählen:

![](https://github.com/peter88213/novelyst/blob/main/docs/Screenshots/w_de_LibreOffice04.png)

Wir schreiben die Kapitel und Abschnitte nach der Bearbeitung wieder in die *yw7*-Projektdatei zurück:

![](https://github.com/peter88213/novelyst/blob/main/docs/Screenshots/w_de_LibreOffice03.png)

Das *odt*-Manuskript wird danach nicht mehr gebraucht. Es kann gelöscht oder beim nächsten Export aus *novelyst* überschrieben werden. 

Dies alles funktioniert deshalb, weil *novelyst* das erzeugte *odt*-Manuskript in *Bereiche* aufteilt, mit deren Hilfe die Teile, Kapitel und Abschnitte beim Zurückschreiben in das *yw7*-Format richtig einsortiert werden können. 

![](https://github.com/peter88213/novelyst/blob/main/docs/Screenshots/w_de_LibreOffice02.png)

Obwohl man diese Bereiche mit LibreOffice bearbeiten könnte, sollte man das auf keinen Fall tun, weil sonst das Zurückschreiben zu *novelyst* eventuell nicht mehr richtig funktioniert. Wir schreiben innerhalb der vorgegebenen Bereiche (die nur sichtbar sind, wenn man *LibreOffice* die Textbegrenzungen anzeigen lässt) an unseren Abschnitten. 

Was aber, wenn wir ein neues Kapitel oder einen neuen Abschnitt brauchen? Können wir die Romanstruktur nur mit *novelyst* erweitern? Nein, es ist möglich, existierende Abschnitte zu teilen, indem wir einfach eine neue Überschrift einfügen (Teil oder Kapitel), oder eine neue Zeile mit einer speziellen Markierung beginnen (`###` für einen neuen Abschnitt). Beim nächsten Export von *LibreOffice Writer* zu *yw7* wird die Romanstruktur dann entsprechend erweitert. Auf diese Weise kann man große Romanpassagen mit der Textverarbeitung schreiben, ohne ständig zu *novelyst* zurückgehen zu müssen. *novelyst* sperrt das Projekt in der Zwischenzeit gegen versehentliche Bearbeitung, damit der Roman nicht versehentlich in zwei unterschiedlichen Programmen zur selben Zeit geändert wird. 



(*) Dasselbe gilt auch für *OpenOffice Writer*. Grundsätzlich kann *novelyst* auch zusammen mit *OpenOffice* verwendet werden, das geht allerdings nur unter dem Betriebssystem *Windows*. Unter anderen Betriebssystemen wie z.B. Linux sollte man LibreOffice nehmen.