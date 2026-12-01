---
name: update-solution-architecture
description: "Ändert die gemeinsame Architektur und Verträge nach einer geklärten Änderung konsistent über die betroffenen Systeme hinweg."
---

# update-solution-architecture


Lies aktuelle Architektur, Verträge, relevante E2E-/System-Issues und bestätigten Änderungsgrund. Ermittle Auswirkungen auf Systeme, PRDs, Pläne, Testdaten, Ports und E2E-Szenarien.
Prüfe zuerst, ob der gültige Vertrag bereits eindeutig ist; dann genügt ein gezielter Korrekturauftrag an die abweichende Implementierung, keine neue Vertragsfassung. Bei offenen/widersprüchlichen Festlegungen führe eine gemeinsame Entscheidung im zuständigen E2E-Planungschat. Hole nur nötiges technisches Feedback aus den betroffenen Systemchats über die Menschen ein; keine automatische Chatabstimmung behaupten. Stimme fachliche Vertragsänderungen mit den betroffenen Verantwortlichen ab. Ändere führende Dateien im E2E-Projekt, kennzeichne Revision und notwendige Folgearbeit. Ein Kommentar allein ersetzt keine neue Vereinbarung.
Prüfe die betroffenen Szenarien und lasse wesentliche Architekturänderungen gezielt unabhängig reviewen. Bestehende Release-Manifeste als historische Nachweise nicht nachträglich umschreiben.

Beauftragte eigene Ergebnisänderungen gemäss den gemeinsamen Sicherungsregeln und Skill commit passend prüfen, gezielt committen und auf den vorgesehenen GitHub-Branch pushen; Remote-Stand prüfen. Offene fachliche Klärung und rein lesende Arbeit erzeugen keinen automatischen Speicherauftrag.

System-PRDs, Design, interne Systemarchitektur und Anwendung nicht hier ändern. Auswirkungen mit Dokument-/Vertragsrevisionen als konkrete Aufträge an die zuständigen System-Planungschats übergeben; diese lesen die aktualisierten E2E-Quellen. Zum passenden Moodle-Schritt gemäss Kapitelzuordnung führen.
