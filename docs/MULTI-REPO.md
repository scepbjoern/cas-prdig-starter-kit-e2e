# Mehrere Systeme gemeinsam vorbereiten, starten und prüfen

Die Gruppe vereinbart System-IDs und feste Ports früh in der Solution Architecture. Das E2E-Projekt enthält solution.json; die Agents tragen echte Repository-Adressen, lokale Pfade, Startbefehle, Abhängigkeiten und Health-Pfade ein. Jeder Health-Endpunkt gibt JSON mit seiner systemId zurück.

## Werkzeuge und getrennte Vorgänge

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
Das mitgelieferte Werkzeug tools/solution.mjs führt kein git pull, keine Installation, Migration oder Datenlöschung aus. Ein projektspezifischer Starter kann dokumentierte Vorbereitungsschritte bewusst orchestrieren; Änderungen an bestehenden Beständen bleiben getrennt und auftragsgebunden. Startbefehle sind Programm plus Argumente, ohne Shell. Beim Webprofil wird Node direkt verwendet. Vertrauliche Umgebungswerte gehören nicht ins Manifest, sondern in zulässige lokale Konfiguration.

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

## Projektspezifischer Starter für Vorführung und Abnahme

Sobald ein Verbund aus vorhandenen Systemständen vorbereitet wird, stellt der E2E-Agent **passende ausführbare Starter für Windows und macOS im E2E-Repository** bereit oder verwendet vorhandene weiter. Je Betriebssystem erhält die Gruppe **einen Startaufruf**, keine Folge einzeln einzufügender Shellbefehle. Beide Einstiege dürfen einen gemeinsamen plattformübergreifenden Kern verwenden; Start, URL-Anzeige, Datenmodi und Stopp müssen auf beiden Plattformen abgedeckt sein. Keine pauschale Pflicht, die gesamte Logik doppelt zu schreiben. Die folgenden Punkte sind Umsetzungshilfe für den Agenten, keine technische Checkliste für Studierende. Der Starter bündelt die tatsächlichen Projektanforderungen; `solution.json` und `tools/solution.mjs` sind dafür Bausteine, kein fertiger Starter für jede Systemkombination. Vorhandene Helfer verwenden, keinen zweiten konkurrierenden Startweg pflegen.

1. **Pfade und Vorprüfung:** Projekt-/Repo-/Konfigurationspfade vom Speicherort der Starter-Datei ableiten, nie vom aktuellen Terminalverzeichnis. Pfade mit Leerzeichen unterstützen. Vor Änderungen Systemstände, tatsächlich gewählte Laufzeiten/Versionen, Hilfsprogramme, Konfiguration, Voraussetzungen und Ports prüfen. Bei erster Abweichung früh mit konkreter Ursache und Abhilfe abbrechen. Fehlgeschlagene externe Programme ebenfalls am Exitcode erkennen; keine nachfolgenden Befehle weiterlaufen lassen.
2. **Passende Benutzerumgebung:** Betriebssystem und Shell explizit festlegen und dort prüfen. Unter Windows entweder mit Windows PowerShell 5.1 kompatibel bleiben oder über einen dort funktionierenden Einstieg die erforderliche vorhandene PowerShell 7 aufrufen; fehlt diese, verständlich abbrechen. `$PSScriptRoot` und explizite Programmpfade nutzen. `$ErrorActionPreference = 'Stop'` ersetzt in PowerShell 5.1 keine Prüfung von `$LASTEXITCODE`. Unter macOS/Linux gleichwertige Skript-/Modulpfade und Fehlerbehandlung verwenden. Ein Test aus dem Benutzerordner muss ohne vorheriges `cd` funktionieren. Blockiert eine Ausführungsrichtlinie den gewählten Skripttyp, einen unterstützten Einstieg oder die nötige administrative Klärung nennen; keine pauschale Lockerung der Richtlinie.
3. **Vorführdaten:** Gewählten Fall und zusammenpassende Datenrevision vorbereiten. Frischen Lauf ausdrücklich vom Wiederanlauf mit vorhandenem Bestand unterscheiden, etwa durch klar benannte Modi. Ein frischer Lauf erzeugt einen neuen isolierten Testbestand; vorhandene Bestände erhalten. Beim Wiederanlauf Daten und nötige lokale Dienstgeheimnisse wiederverwenden. Kein stiller Reset oder Austausch eines laufenden Bestands. Nicht isolierbare Änderungen erst klären.
4. **Dienststart:** Vorhandene Systemhelfer und bestätigte Startreihenfolge nutzen. Nur wenn Camunda beteiligt ist: dessen native Laufzeit starten, Bereitschaft prüfen, passendes BPMN bereitstellen beziehungsweise den vorhandenen passenden Deploymentstand verifizieren, dann die Anwendungsdienste starten. Lokale Dienstgeheimnisse aus der Prozessumgebung beziehen oder für eine frische Probe passend erzeugen und allen Beteiligten konsistent übergeben. Nicht ausgeben oder committen; beim Wiederanlauf keine unbemerkte Rotation. Der lokale Verbund bleibt über Loopback erreichbar und benötigt keine eingehende Firewallfreigabe. Camunda-/Java-Prüfungen gelten nur für diesen Stack.
5. **Bereitschaft und URLs:** Erst nach erfolgreicher Identitäts-/Bereitschaftsprüfung den Verbund als bereit melden. Alle für Vorführung und Diagnose benötigten URLs gesammelt mit verständlichem Namen anzeigen, einschliesslich separater Oberflächen nativer Dienste. Bei einem Portal-/ERP-/Workflow-Verbund mit Camunda beispielsweise Portal, ERP-Mock, Workflow-Health sowie **Tasklist und Operate als getrennte Links**. Andere Kombinationen nur mit ihren tatsächlich vorhandenen Diensten aufführen.
6. **Stopp und Fehlerfall:** Einen eindeutigen Stoppaufruf oder geprüften Tastaturweg angeben. Eigene gestartete Prozesse und native Dienste nachvollziehbar zuordnen; beim Stoppen/Fehlerabbruch nur diese beenden, in passender Reihenfolge. Bereits vorher laufende Dienste nicht still übernehmen oder stoppen. Für einen separaten Stoppaufruf lokale Zustandsdaten verwenden und die Prozessidentität erneut prüfen, nicht blind alte PIDs beenden. Native Dienste ausdrücklich über ihre Helfer einbeziehen; das Ende des Launchers oder Strg+C im Node-Starter beendet sie nicht automatisch.

Einmalige Installation und Einrichtung führt der Agent vor der Übergabe aus oder lässt den Starter fehlende Voraussetzungen verständlich melden. Keine ungeprüften Installations-, Firewall- oder globalen Umgebungsänderungen bei jedem Start verstecken. Der E2E-Agent darf diese Orchestrierung im E2E-Repo erstellen; fehlende Systemfunktionen übergibt er an die zuständigen Systemchats.

## Starter prüfen und kurz übergeben

Für Windows und macOS jeweils den tatsächlich dokumentierten Aufruf aus einem beliebigen anderen Arbeitsverzeichnis in der vorgesehenen Benutzerumgebung prüfen, einschliesslich korrekter Laufzeitauflösung und Fehlerabbruch. Ist eine Plattform nicht verfügbar, den passenden Einstieg trotzdem vorbereiten und ihre noch offene praktische Prüfung deutlich benennen; keinen Erfolg vom anderen Betriebssystem übertragen. Nachweise getrennt ausweisen:

| Prüfstufe | Aussage |
| --- | --- |
| Vorprüfung | Pfade, Versionen, Systemstände und Voraussetzungen geprüft; noch kein laufender Verbund nachgewiesen |
| Gemeinsamer Start und Stopp | Alle vorgesehenen Dienste bereit, URLs geprüft und eigene Dienste gezielt beendet; noch keine fachliche Abnahme |
| Fachlicher Durchstich | Vereinbartes Szenario tatsächlich durchgespielt, Ergebnisse und Grenzen belegt; menschliche Abnahme separat |

Die studentische Kurzanleitung nennt den **einen projektspezifischen Startaufruf**, die fachlichen Schritte mit Rollen/Testdaten/erwarteten Ergebnissen und den **Stoppweg**. Sie erklärt kurz die Wahl zwischen frischem Lauf und Wiederanlauf. Agenten übernehmen die technischen Einzelschritte. Vorführung und spätere Wiederaufnahme mit derselben Datei ermöglichen; keine nur im Chat vorhandene Befehlskette als Startanleitung.

## Gemeinsamer Stand auf mehreren Geräten

Zuerst einen Durchstich in einer geeigneten Umgebung erreichen. Danach idealerweise denselben gesicherten Gesamtstand mit derselben dokumentierten Vorgehensweise auf allen Gruppencomputern prüfen, insbesondere für den Pitch. Betriebssystemvarianten in der Anleitung berücksichtigen; private Konfiguration und lokale Daten pro Gerät vorbereiten. Vergleichbar sind System-/Vertrags-/Testdatenrevisionen und Szenarien, nicht identische absolute Pfade. Pro Gerät tatsächliche Umgebung, Ergebnisse und Grenzen dokumentieren. Ein Erfolg auf einem Gerät belegt keine anderen Geräte. Entwicklungsgeräte müssen dafür nicht als verteilte Laufzeit miteinander verbunden werden.
