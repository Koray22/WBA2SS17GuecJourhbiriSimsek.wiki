Wir haben uns dabei auf die Schichtenarchitektur von Informationssystemen konzentriert und die Abbildung der Anwendungslogik darauf aufgebaut. Dabei kommen folgende Schichten in Frage : 

*Oberflächenschicht*

*Applikationsschicht*

*Geschäftslogikschicht*

*Datenbank*

Dabei sollten die jewiligen Schichten von unten nach oben mit den benachbarten Schichten über Schnittstellen miteinander kommunizieren.

Im folgenden sieht man die unterschiedlichen Realisierungen in den jeewiligen Schichten.

## Oberflächenschicht

-Allgemeine Webanwendung

-Desktopanwendung

-mobile Anwendung

## Applikationsschicht

-System zur Anmeldung für Studenten(Bewertende)

-System zur Anmeldung für Administratoren(Verwaltung/Instandhaltung)

-Zugriff aufs Bewertungssystem für Studierende

-Zugriiff auf gesamte Hirarchien von Hochschulen und Universitäten

## Geschäftslogikschicht

-Unterscheidung/Aufteilung von Hochschulen

-Unterscheidung/Aufteilung von Fakultäten

-Unterscheindung/Aufteiling von Studiengängen

-Unterscheidung/Aufteilung von Abschlüssen in den einzelnen Studiengängen

-Bereitstellung von Formularen für die Bewertung eines Professors/Wissenschaftlichen Mitarbeiters/Tutors

## Datenbank

-Beinhaltet alle Informationen aus der Geschäftslogikschicht

-Alle Bewertungen sowie dazugehörige Kommentare