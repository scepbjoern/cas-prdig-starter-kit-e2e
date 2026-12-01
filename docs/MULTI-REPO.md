# Mehrere Systeme gemeinsam vorbereiten, starten und prüfen

Die Gruppe vereinbart System-IDs und feste Ports früh in der Solution Architecture. Das E2E-Projekt enthält solution.json; die Agents tragen echte Repository-Adressen, lokale Pfade, Startbefehle, Abhängigkeiten und Health-Pfade ein. Jeder Health-Endpunkt gibt JSON mit seiner systemId zurück.

## Getrennte Vorgänge

| Vorgang | Wirkung |
| --- | --- |
| node tools/solution.mjs prepare solution.json | Zeigt fehlende Downloads; verändert nichts |
| prepare solution.json --apply | Klont nur fehlende Repositories und checkt den angegebenen unveränderlichen Commit aus |
| Einrichtung je System | Abhängigkeiten bewusst installieren, beispielsweise npm ci; benötigte Konfiguration und Testdaten nach Systemanleitung vorbereiten |
| check solution.json | Prüft Manifest, Abhängigkeiten und vorhandene Checkouts |
| start solution.json | Prüft Ports, startet in Abhängigkeitsreihenfolge und wartet je System auf passende Systemidentität |
| Strg+C im Startfenster | Beendet nur die vom Starter selbst gestarteten Prozesse samt Prozessbaum |
| Datenreset | Nur ausdrücklich und separat nach Systemanleitung; niemals beim normalen Start |

Vorhandene Checkouts werden beim Download nicht verändert. Ein falscher Commit wird bei check/start gemeldet; der Agent klärt den gewünschten Stand und erhält lokale Arbeit. Ein Downloadfehler lässt den unvollständigen Checkout zur Diagnose stehen, statt ihn automatisch zu löschen.
Der Starter führt kein git pull, keine Installation, Migration oder Datenlöschung aus. Startbefehle sind Programm plus Argumente, ohne Shell. Beim Webprofil wird Node direkt verwendet. Vertrauliche Umgebungswerte gehören nicht ins Manifest, sondern in zulässige lokale Konfiguration.

## Entwicklung und gemeinsame Ausbaustufen

In development darf ref null sein. Für einen gemeinsamen geprüften Stand mode auf release setzen und alle System-Commits als vollständige 40-stellige Hashes, Vertragsrevision, Testdatenstand und Nachweise festhalten. Release-Checkouts müssen unverändert sein. Tags können ergänzend benannt werden, ersetzen im Manifest aber nicht den konkreten Commit.
Gleiche Milestone-Namen allein belegen keine Kompatibilität. validate-e2e prüft fachliche Abläufe; eine erfolgreiche Bereitschaftsprüfung ist noch kein E2E-Test und keine Abnahme.

Parallel arbeitende Agents nutzen andere Ports und isolierte veränderliche Testdaten. Die festen Ports des gemeinsamen Verbunds bleiben davon unabhängig.

Die Starter-Werkzeuge sind mit synthetischen Systemen geprüft. Den tatsächlichen Praxisstand und offene Plattform-/Verbundprüfungen nennt VALIDATION.md; keine generelle Kompatibilität beliebiger Dienste daraus ableiten.

## Von der Architektur zur ausführbaren Startkonfiguration

Die erste Solution Architecture enthält bereits den konkreten gemeinsamen Startplan für alle Systeme und den Einstieg in die E2E-Szenarien. Der E2E-Planungsagent erstellt dazu solution.json. Noch unbekannte echte Repositories oder Befehle bleiben ausdrücklich offene Entwurfswerte mit Zuständigkeit; keine fiktiven Angaben als ausführbar ausgeben. Ein unvollständiges Manifest kann die technische Prüfung noch nicht bestehen.

Nach Einrichtung und Planung der Systeme bringt die Gruppe die tatsächlichen Repository-Adressen und gespeicherten Systemarchitekturen zurück in den E2E-Planungschat. Dort gleicht der Agent Ports, Startbefehle, Abhängigkeiten, Konfiguration und Bereitschaft ab und führt solution.json nach. Nach Bootstrap prüft er die tatsächlich vorhandenen Befehle; erst startbare Systeme erlauben die gemeinsame Integrationsprobe. Keine automatische Synchronisation zwischen Chats voraussetzen. Fachlich bestätigte Architektur, technisch startbarer Verbund und bestandene E2E-Szenarien getrennt dokumentieren.


## Erster Durchstich und Wiederaufnahme

Im bisherigen E2E-Planungschat genügt `@validate-e2e`. Der Skill umfasst Vorbereitung aus vorhandenen Systemständen, tatsächlichen Start und fachliche Prüfung; bei Wiederaufnahme führt er passende Nachtests aus. Systemagents sichern vorgesehene Stände und aktuelle Anleitungen zuerst auf GitHub. Der E2E-Agent ermittelt erreichbare Repositories/Revisionen, ergänzt reale Startangaben und bereitet die Integrationsumgebung nach diesen Anleitungen vor. Bestehende Arbeitskopien nicht unter laufenden Agents umschalten; bei Bedarf getrennte Integrationskopien mit eigenen Ports/Daten nutzen. Dies ist Einrichtung einer Testumgebung aus gebauter Software, kein neues init-project, System-PRD oder Systembau.

Ein Entwurfsmanifest mit fehlenden Startbefehlen wird zunächst anhand der Systemunterlagen vervollständigt; auch prepare lädt und validiert das Manifest, es repariert keine Entwurfswerte. Bestätigte Betriebsform erhalten, fehlende fachliche Angaben gezielt klären. Nach dem ersten zentralen Szenario folgen die übrigen vereinbarten Fälle. Systemfehler mit reproduzierbarem Befund an den zuständigen Systemchat, nach gesicherter Korrektur erneut prüfen. E2E-Konfiguration und Prüfmittel darf die E2E-Rolle bearbeiten.

## Native und separat verwaltete Dienste

Der mitgelieferte Starter verwaltet die Einträge in systems: je ein Programm mit weiterlaufendem Prozess und ein HTTP-JSON-Endpunkt mit passender systemId. Zusätzliche Felder wie externalServices steuern ihn nicht. Ein nativer Dienst wie Camunda 8 Run, dessen Starthelfer sich nach dem Start beendet, erfüllt diesen Prozessvertrag nicht automatisch; auch ein erfolgreicher Health-Aufruf ersetzt keinen Versions-/Deploymentnachweis.

Nutze für solche Dienste die vorhandenen dokumentierten Systemhelfer. Halte im E2E-Startablauf Vorbereitung, tatsächliche Dienstbereitschaft, benötigtes BPMN-Deployment, nachfolgende Systemstarts und gezieltes Stoppen fest. Prüfe bereits laufende Dienste und deren Zuordnung. Behaupte nicht, Strg+C im Kursstarter beende separat gestartete Dienste. Erforderliche E2E-Orchestrierung darf im E2E-Repo ergänzt werden; neue Systemadapter oder Systemcode gehören zum zuständigen Systemchat. Kein verdeckter Wechsel auf Docker, keine Firewalländerung oder Datenrücksetzung als ungefragter Ersatz.

## Gemeinsamer Stand auf mehreren Geräten

Zuerst einen Durchstich in einer geeigneten Umgebung erreichen. Danach idealerweise denselben gesicherten Gesamtstand mit derselben dokumentierten Vorgehensweise auf allen Gruppencomputern prüfen, insbesondere für den Pitch. Betriebssystemvarianten in der Anleitung berücksichtigen; private Konfiguration und lokale Daten pro Gerät vorbereiten. Vergleichbar sind System-/Vertrags-/Testdatenrevisionen und Szenarien, nicht identische absolute Pfade. Pro Gerät tatsächliche Umgebung, Ergebnisse und Grenzen dokumentieren. Ein Erfolg auf einem Gerät belegt keine anderen Geräte. Entwicklungsgeräte müssen dafür nicht als verteilte Laufzeit miteinander verbunden werden.
