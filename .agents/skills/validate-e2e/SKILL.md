---
name: validate-e2e
description: "Bereitet den Systemverbund aus vorhandenen Systemständen vor, prüft durchgängige Szenarien und führt zur menschlichen Gruppenabnahme."
---

# validate-e2e

## 1 Auftrag und Stand aufnehmen

Der Aufruf allein beauftragt Vorbereitung und E2E-Prüfung der vereinbarten Ausbaustufe im bisherigen E2E-Planungschat. Lies README/AGENTS, Prototype Brief, Solution Architecture, Verträge, E2E-Szenarien, Testdaten, solution.json sowie erreichbare Systemanleitungen, Prüfnachweise und relevante Issues. Ermittle aktuelle Phase, Zielumgebung und vorgesehene Systemstände. Vorhandene Entscheidungen übernehmen; nur fehlende fachliche Auswahl, Zugriffe oder nicht ableitbare Angaben gezielt klären. Keine erneute Gesamtplanung oder zusätzliche Promptvorlage verlangen.

## 2 Verbund vorbereiten und starten

Folge docs/MULTI-REPO.md. Gleiche tatsächlich auf GitHub verfügbare Systemstände mit lokalen Arbeitskopien und vorhandenen Prüfnachweisen ab; halte die gewählte Kombination fest. Erhalte lokale und fremde Arbeit, keine stillen Versionswechsel. Fehlende Integrationsarbeitskopien beziehen und benötigte Einrichtung nach den gespeicherten Systemanleitungen ausführen; laufende Entwicklungsarbeitskopien bei Bedarf durch getrennte Integrationskopien schützen. Keine Systeminitialisierung mit init-project oder neue Systemimplementierung.

Stelle von Anfang an passende ausführbare Vorführstarter für **Windows und macOS** bereit oder verwende vorhandene weiter. Ziel je Plattform: ein Startaufruf, verlässlich bereiter Verbund, alle benötigten URLs und ein klarer Stoppweg; bestehende Daten und fremde Dienste erhalten. Ein gemeinsamer technischer Kern ist möglich. Umsetzung und Prüfgrenzen nach docs/MULTI-REPO.md; keine manuelle Befehlskette als Übergabe.

Führe die E2E-Startkonfiguration anhand echter Repository-Adressen, Pfade, Befehle, Konfiguration, Abhängigkeiten, Testdaten und Bereitschaft nach. Unbekanntes nicht erfinden. Native/externe Dienste samt Start-/Stoppweg und benötigten Deployments ausdrücklich berücksichtigen; ein beendeter Starthelfer ist kein beendeter Dienst. Prüfe, ob der vorhandene Starter diese Betriebsform unterstützt; nutze sonst dokumentierte Systemhelfer und passende E2E-Prüfmittel. Keine stillschweigende Docker-Alternative. Bestehende Dienste zuordnen statt duplizieren oder fremde Prozesse stoppen; keinen Datenreset als normalen Start ausführen.

Bei nativem Camunda unter Windows vor dem Erststart PROFILE.md und FIREWALL.md unter profiles/camunda-8-run/ im Workflow-System lesen (Kursquelle: https://github.com/scepbjoern/cas-prdig-starter-kit-system/tree/main/profiles/camunda-8-run). Zentrale Regel auch auf vorhandene abweichende Startanleitungen anwenden: lokaler Gesamtverbund pro Gerät, Hinweis zur verweigerten Windows-Netzwerkfreigabe unmittelbar vor dem Start; bestehende Freigaben nur lesend prüfen und separat administrativ klären. Keine Regeländerung aus dem E2E-Testauftrag ableiten.

Starte den vereinbarten Verbund tatsächlich und prüfe Identität, Version und Bereitschaft aller beteiligten Dienste. Änderungen an E2E-Konfiguration/Prüfmitteln liegen in dieser Rolle. Fachliche Vertragskonflikte mit update-solution-architecture klären; Systemkorrekturen gemäss Abschnitt 3 übergeben. Bereits beauftragte Vorbereitung ohne erneutes «weiter» ausführen.

## 3 Durchstich, Nachtests und Befunde

Beim ersten Durchlauf mit dem vereinbarten zentralen fachlichen Szenario beginnen; bei unklarer Auswahl gezielt klären. Nach Erfolg die weiteren vereinbarten Normal- und relevanten Fehlerfälle prüfen. Bei Wiederaufnahme passende Nachtests statt unverändertem Pflichtneustart. Nutze API-/Vertragstests, Playwright oder Computer Use passend zum Ablauf; Bereitschaft allein ist kein fachlicher Nachweis.

Dokumentiere erwartete/beobachtete Ergebnisse, tatsächlich geprüfte Commits, Vertrags-/Testdatenstand, Umgebung und Belege in evidence/ nach TEST-EVIDENCE.md. Bewusst geplante Mocks von vorübergehenden Partnerersatzdiensten unterscheiden; damit nicht geprüfte echte Übergänge offen ausweisen. Nicht ausgeführte Prüfungen und Blockaden ehrlich benennen.

Korrigiere E2E-Unterlagen und Prüfmittel im Auftrag. Systemfehler mit verständlichem Titel, erklärter Befund-ID und Link zum Prüfnachweis übergeben; Szenario, Erwartung, Beobachtung und Revision nennen. Der kopierbare Auftrag benennt Zielrepository und Zielchat: beim Gesamtbau dessen Implementierungschat, beim Feature-Weg das betroffene Feature und dessen Implementierungschat. Bekannte Chattitel verwenden, sonst Rolle/Feature/Repo nennen statt Titel zu erfinden. Bei unklarer Zuordnung oder mehreren Features koordiniert der System-Planungschat einen führenden Korrekturauftrag. Neuer Korrekturchat nur bei fehlendem Zugang, unübersichtlichem Kontext oder bewusst separatem Auftrag, mit gespeichertem Nachweis und aktuellen Grundlagen. Rückmeldung mit geprüftem, gepushtem Commit, Prüfergebnis und Grenzen an E2E verlangen; dort Nachtests. Keine automatische Synchronisation fremder Chats behaupten.

Bei gemeinsamem Format-/Vertragsproblem zuerst den gültigen Vertrag prüfen: eindeutige Festlegung direkt anwenden, nur abweichende Implementierung korrigieren lassen. Ist sie offen/widersprüchlich, führt der zuständige E2E-Planungschat mit update-solution-architecture eine gemeinsame Entscheidung; benötigtes technisches Feedback der Systemchats gezielt über die Menschen einholen. Danach konkrete Systemaufträge mit derselben verbindlichen Revision, keine zwei unabhängigen Abstimmungsaufträge. Keine Systemplanung oder Systemcode hier übernehmen.

## 4 Menschliche Prüfung und Wiederholung auf weiteren Geräten

Prüfe den dokumentierten einen Startaufruf aus einem fremden Arbeitsverzeichnis in der vorgesehenen Benutzer-Shell, mit deren tatsächlichen Laufzeiten; weise Vorprüfung, gemeinsamen Start/Stopp und fachlichen Durchstich getrennt als ausgeführt oder offen aus. Übergib eine kurze Anleitung mit Startaufruf, gebündelten URLs, Rollen/Testdaten, fachlichen Prüfschritten und eindeutigem Stoppweg. Betrieb mit laufenden Diensten nur bewusst übergeben; ansonsten eigene Prüfdienste wieder beenden. Erkläre, was funktioniert und was jetzt vom Menschen gebraucht wird: Ablauf selbst ausprobieren, fachliche Entscheidung oder einen konkreten Fehlerauftrag übergeben. Keine fachliche Abnahme erfinden; vorhandene Zustimmung nur für den tatsächlich bestätigten Umfang/Stand übernehmen.

Empfiehl, denselben gesicherten Gesamtstand mit derselben dokumentierten Vorgehensweise auf allen vorgesehenen Gruppencomputern zu prüfen, insbesondere als Pitch-Reserve. Betriebssystemspezifische Befehle und lokale Konfiguration berücksichtigen, getrennte lokale Testdaten verwenden. Pro Gerät Umgebung/Ergebnis und offene Grenzen festhalten; keinen Erfolg auf unerreichbaren Geräten behaupten. Fehlender Zweitgerätetest bleibt ein benannter offener Nachweis, keine pauschale Blockade des ersten lokalen Durchstichs.

## 5 Sichern und übergeben

Eigene Ergebnisänderungen passend prüfen, gezielt committen und auf den vorgesehenen GitHub-Branch pushen; Remote prüfen (Skill commit). Eigene Nebenressourcen/Systemänderungen nach docs/course/LOCAL-RESOURCES.md erfassen und entbehrliche Reste bereinigen; bewusst laufende Dienste mit gezieltem Stoppweg übergeben.

Nutze die Kapitelzuordnung in docs/course/PIV-WORKFLOW.md: Kapitel 8.3 bei Fehlerübergabe, 8.4 zur menschlichen Prüfung und Gerätewiederholung; erst bei passendem Prüf-/Abnahmestand und Auftrag 8.5 mit finish-release. Noch kein automatischer Releaseabschluss. Bleibt ein Schritt blockiert, nenne konkrete fehlende Voraussetzung und Zuständigkeit statt nur «Integration offen».
