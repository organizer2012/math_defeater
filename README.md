# Math Defeater

Ein neues, zunächst leeres HTML-App-Projekt. Die Anwendung wird in `index.html` ergänzt und über GitHub Pages veröffentlicht.

## Projektstart

- `index.html` ist der Einstiegspunkt der Anwendung.
- GitHub Pages veröffentlicht den Inhalt von `main` aus dem Repository-Wurzelverzeichnis.
- `CHANGELOG.md` hält nutzerseitige Änderungen fest.

## Wiederverwendbare GitHub Actions

Die Workflows unter `.github/workflows/` rufen die zentralen Vorlagen aus [`organizer2012/app-workflow-templates`](https://github.com/organizer2012/app-workflow-templates) auf:

- Änderungen an `index.html` auf `main` starten die Aktualisierung von README und Changelog.
- Pull Requests werden mit dem GitHub-Pages-Jekyll-Builder geprüft.
- Automatisches Mergen ist auf die ausdrücklich konfigurierten Dokumentations- und `drive-import-*`-Branch-/Dateiregeln beschränkt.

Für die Dokumentationsautomation muss im Repository unter **Settings → Secrets and variables → Actions** das Secret `COPILOT_GITHUB_TOKEN` hinterlegt sein. Secret-Werte werden nicht aus anderen Repositories kopiert. Die Aufrufer benötigen die in den Workflows ausgewiesenen Actions-, Contents- und Pull-Request-Berechtigungen.

## Google-Drive-Import

Ein Apps-Script-Scanner ist nicht Teil dieses Repository-Grundgerüsts. Für Drive-Importe müssen ein eigenes Apps-Script-Projekt, die Drive-Ordner-ID und ein dafür berechtigtes GitHub-Token separat eingerichtet werden.