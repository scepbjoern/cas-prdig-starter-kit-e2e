# CAS PRDIG – E2E Starter-Kit

Ein gemeinsames Repository pro Gruppe für den durchgängigen Prototyp. Pro gebautem oder gemocktem System kommt ein eigenes [System-Repository](https://github.com/scepbjoern/cas-prdig-starter-kit-system) hinzu.

Startet im Agenten mit: «Richte mit init-project unser E2E-Projekt ein.» Danach übergebt ihr euren vorhandenen Bericht für define-prototype. Wählt im Dialog den Umfang; der Agent baut keine Lösung auf eigene Annahmen über euer Unternehmen.

## Ablage

- docs/prototype-brief.md: tatsächlicher Bauauftrag.
- docs/solution-architecture.md und contracts/: Systemzusammenhang und führende Verträge.
- docs/e2e-scenarios.md und evidence/: fachliche Szenarien, ausgeführte Prüfungen und Abnahmen.
- solution.json: gemeinsam gestartete Systeme, Ports, Abhängigkeiten und konkrete Stände; aus solution.example.json ableiten.
- report/: gesonderter Abweichungsnachweis für den Bericht.
- templates/: ausfüllbare Vorlagen. Eigene Unterlagen entstehen erst im Dialog.

Die Agents nutzen GitHub Issues für gemeinsame Aufgaben. [Workflow](docs/course/PIV-WORKFLOW.md), [Darstellungen](docs/course/DIAGRAMS.md), [Glossar](docs/course/GLOSSARY.md) und [Zusammenarbeit](docs/course/COLLABORATION.md) sind mitgeliefert.

## Gemeinsam starten

Im bisherigen E2E-Planungschat genügt **@validate-e2e**: vorhandene Systemstände zusammenführen, Startkonfiguration vervollständigen, Verbund vorbereiten und fachlich prüfen lassen. Anschliessend selbst ausprobieren; nach Möglichkeit auf allen Gruppencomputern wiederholen. Siehe [Multi-Repo-Anleitung](docs/MULTI-REPO.md). tools/solution.mjs prüft das Manifest, kann fehlende festgelegte Repositories herunterladen und startet den Verbund mit Bereitschaftsprüfung. Start installiert nichts, zieht keinen neuen main-Stand und setzt keine Daten zurück.

Dies ist eine erste Kursfassung. Den tatsächlich erprobten Umfang und die noch ausstehende Erprobung vor dem Hackathon nennt [VALIDATION.md](VALIDATION.md).

[Modellwahl und Denkstufen](docs/course/MODEL-POLICY.md) · [Werkzeuge und Übergaben](docs/course/TOOLS.md). Für neue GitHub-Aufträge steht eine passende Issue-Vorlage bereit.

Die [Moodle-Anleitung](https://moodle.zhaw.ch/mod/page/view.php?id=2193026) führt durch die Arbeitsschritte. Lest vor dem nächsten Schritt das vom Agenten genannte Kapitel und beachtet den Zielchat. Die Kapitelzuordnung steht im [PIV-Workflow](docs/course/PIV-WORKFLOW.md).

Für Vorführung und Gruppenabnahme erstellt validate-e2e passende projektspezifische ausführbare Starter für Windows und macOS mit je einem Startaufruf, den benötigten URLs und gezieltem Stoppweg; siehe [Multi-Repo-Anleitung](docs/MULTI-REPO.md).

[Lokale Ressourcen und abschliessende Bereinigung](docs/course/LOCAL-RESOURCES.md): Die Agents führen ein gemeinsames unversioniertes Register pro Projekt und Gerät. Nach Abschluss mit cleanup-project konkrete lokale Bestände prüfen und nach Bestätigung entfernen; GitHub bleibt erhalten.
