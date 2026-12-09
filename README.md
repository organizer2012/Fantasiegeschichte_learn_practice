# Fantasiegeschichten – Lernen & Üben

Eine browserbasierte Lern- und Übungsanwendung zum Planen, Schreiben und Überarbeiten von Fantasiegeschichten.

## Funktionen

- Lernübersichten zu Geschichtenaufbau, Spannungsbogen, Wortschatz, wörtlicher Rede, Dialogen und Textüberarbeitung mit Überarbeitungs-Checkliste; Lernkarten lassen sich einzeln oder gesammelt ein- und ausklappen
- 25 interaktive Übungen zu Fantasiegeschichten und wörtlicher Rede, darunter Dialoge, passende Redeverben und Satzzeichen; über ein Dropdown thematisch in Bauplan und Ideen, wörtliche Rede, Präteritum und Lektüre sowie Geschichten filterbar, mit Lösungen, variierenden Beispielen und Fortschrittsanzeige
- Bauplan und Schreibbereich für eine eigene Fantasiegeschichte mit Vorschau
- Schreibvorlage zum strukturierten Verfassen einer Geschichte
- Vier Aufgabenvarianten zu Fantasiegeschichten: Figuren beschreiben, Adjektive ergänzen, wörtliche Rede üben, Bauplan ausfüllen und eine eigene Meinung formulieren; mit Musterlösungen, Fortschrittsanzeige und konkreten Tipps zu den Teilaufgaben
- Thematisch gruppierte PDF-Downloads für Übungen und Lösungen, Lernmaterial, eigene Geschichte und Schreibvorlagen
- Weiterführende Lern- und Übungsangebote, filterbar nach Schreib- und Grammatikportalen, Schreibwerkstätten sowie Wörterbüchern
- Speichert Eingaben lokal im Browser; die Anwendung benötigt kein Konto

## Verwenden

Öffne `index.html` in einem aktuellen Browser. Die Anwendung besteht aus einer einzelnen HTML-Datei; Installation und Build-Schritte sind nicht erforderlich. Gespeicherte Eingaben bleiben im lokalen Browserspeicher dieses Geräts und werden nicht mit anderen Geräten synchronisiert. Beim Wechsel auf eine neue App-Version werden vorhandene Eingaben nicht automatisch übernommen.

## Dokumentation aktuell halten

Wenn eine Änderung an `index.html` auf `main` landet, aktualisiert der Workflow **Keep Fantasiegeschichte documentation in sync** die README und den Changelog und öffnet dafür einen separaten Pull Request. Bei einem automatisch gemergten Drive-Import wird dieser Dokumentationsworkflow nach dem Merge explizit gestartet, da GitHub-Actions-Tokens Push-Ereignisse nicht automatisch weitere Workflows auslösen lassen. Ein vertrauenswürdiger Workflow aus `main` baut den exakten PR-Commit mit demselben Jekyll-Builder wie GitHub Pages. Nach erfolgreichem Build werden automatisch erstellte Dokumentations- und Drive-Import-PRs direkt gemergt und geschlossen, sofern Commit, Branch und geänderte Dateien den Erwartungen entsprechen.

Der Workflow verwendet das Repository-Secret `COPILOT_GITHUB_TOKEN` zur Anmeldung bei Copilot CLI. Der Token muss Copilot Requests erlauben. Für Branch und Pull Request verwendet der Workflow das GitHub-Actions-Token mit den nötigen Repository-Berechtigungen. Fehlt das Secret oder ist der Token ungültig, schlägt der Workflow mit einer Fehlermeldung fehl.

Die Workflow-Implementierungen werden als wiederverwendbare Workflows aus `organizer2012/app-workflow-templates` aufgerufen. Damit GitHub sie laden kann, muss dieses Repository unter **Settings > Actions > General > Access** den Zugriff für `Fantasiegeschichte_learn_practice` erlauben. Das Secret `COPILOT_GITHUB_TOKEN` bleibt in den Actions-Secrets dieses Consumer-Repositories gespeichert und wird an den Dokumentationsworkflow weitergegeben.

### Manuelle Anweisung

```text
Aktualisiere README.md und CHANGELOG.md anhand der aktuellen index.html und der Änderung an index.html.

- Schreibe auf Deutsch und behalte die vorhandene Struktur bei.
- Beschreibe in der README nur Funktionen, die in index.html tatsächlich vorhanden sind.
- Ergänze im Changelog ausschließlich bedeutsame, nutzerseitig sichtbare Änderungen. Halte die Einträge knapp. Jede Überschrift enthält nur die Versionsnummer und einen kurzen passenden Titel, zum Beispiel `## v1.14 — Neue Funktion`; Datum und Commit-Hash gehören nicht in die Überschrift.
- Lass Zeilenzahlen, Formatierungsdetails und andere irrelevante Implementierungsdetails weg.
- Bewahre alle bestehenden Changelog-Einträge. Erfinde keine Funktionen oder Änderungen und füge keinen leeren Eintrag hinzu.
- Prüfe die Änderungen auf Richtigkeit und fasse die geänderten Dateien zusammen.
```
