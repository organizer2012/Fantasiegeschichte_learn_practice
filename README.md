# Fantasiegeschichten – Lernen & Üben

Eine browserbasierte Lern- und Übungsanwendung zum Planen, Schreiben und Überarbeiten von Fantasiegeschichten.

## Funktionen

- Lernübersichten zu Geschichtenaufbau, Spannungsbogen, Wortschatz, wörtlicher Rede und Textüberarbeitung
- Interaktive Übungen mit Lösungen und Fortschrittsanzeige, darunter Begleitsatzstellungen, passende Redeverben, lebendigere Dialoge, Zwei-Figuren-Minidialoge und Fehlersuche
- Bauplan und Schreibbereich für eine eigene Fantasiegeschichte mit Vorschau
- Schreibvorlage zum strukturierten Verfassen einer Geschichte
- PDF-Downloads für Arbeitsblätter, Lernübersicht, Geschichte und Schreibvorlagen
- Speichert Eingaben lokal im Browser; die Anwendung benötigt kein Konto

## Verwenden

Öffne `index.html` in einem aktuellen Browser. Die Anwendung besteht aus einer einzelnen HTML-Datei; Installation und Build-Schritte sind nicht erforderlich. Gespeicherte Eingaben bleiben im lokalen Browserspeicher dieses Geräts und werden nicht mit anderen Geräten synchronisiert. Beim Wechsel auf eine neue App-Version werden vorhandene Eingaben nicht automatisch übernommen.

## Dokumentation aktuell halten

Wenn eine Änderung an `index.html` auf `main` landet, aktualisiert der Workflow **Keep Fantasiegeschichte documentation in sync** die README und den Changelog und öffnet dafür einen separaten Pull Request. Prüfe diesen PR auf inhaltliche Richtigkeit und merge ihn bei Bedarf selbst; der Workflow merged nicht automatisch.

Der Workflow verwendet das Repository-Secret `COPILOT_GITHUB_TOKEN` zur Anmeldung bei Copilot CLI. Der Token muss Copilot Requests erlauben. Für Branch und Pull Request verwendet der Workflow das GitHub-Actions-Token mit den nötigen Repository-Berechtigungen. Fehlt das Secret oder ist der Token ungültig, schlägt der Workflow mit einer Fehlermeldung fehl.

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
