# Dokumentationspflege

Aktualisiere das Wiki im selben Änderungsvorgang, wenn Bedienung, Berechtigungen, Fachregeln, Konfiguration, Betriebswege oder verifizierbarer Projektstand betroffen sind.

| Quelle | Aufgabe |
| --- | --- |
| README | Projekteinstieg und Verweise |
| AGENTS.md | Verbindliche Arbeitsregeln für Agenten |
| `docs/` | Fachliche und technische Referenz |
| Wiki | Vernetzte Anleitung und Orientierung nach Zielgruppe |
| Quellcode, Migrationen und Tests | Implementierung und überprüfbares Verhalten |
| CHANGELOG, sobald vorhanden | Versionsbezogene Änderungen |

1. Ermittle betroffene Wiki-Seiten über ihre Repository-Referenzen und die Navigation. Pflege geänderte Referenzregeln zuerst an der zuständigen Stelle im Code-Repository.
2. Beschreibe bei neuen Modulen Zweck, Einstieg, Zugriffsgrenzen, Tests und bekannte Einschränkungen. Ergänze einen vorhandenen Abschnitt, wenn der Inhalt dort auffindbar bleibt.
3. Überprüfe bei jeder Wiki-Änderung interne Ziele gegen die Markdown-Dateien und Repository-Ziele gegen den vorgesehenen Hauptbranch. Prüfe Mermaid-Blöcke mit einem Parser sowie später in der GitHub-Vorschau. Halte die Dateinamen stabil und aktualisiere bei Umbenennungen alle eingehenden Links und die Seitenleiste.
4. Vergleiche Projektstatus mit Implementierungsstand, Git-Verlauf und den tatsächlichen Abnahmen. Führe geplante Funktionen nur mit Beleg und ohne unbelegte Termine. Kennzeichne offene Zielumgebungsprüfungen.
5. Prüfe vor Freigabe Sichtbarkeit und Inhalt auf Geheimnisse, echte Personen- und Bankdaten, produktive Werte und schützenswerte Betriebsdetails. Der Wiki-Verlauf bleibt sichtbar. Übertrage nur freigegebene Inhalte.

Die drei Navigationsdateien und die Fachseiten gehören in die Wurzel des separaten Wiki-Repositorys. Vor einer Übertragung ist der vorhandene Wiki-Stand zu prüfen und die Veröffentlichung ausdrücklich freizugeben.

## Weiterführende Seiten

- [Implementierungsstand, Roadmap und bekannte Grenzen](https://github.com/rogchris/vermietungsverwaltung/wiki/Implementierungsstand)
- [Entwicklungsrichtlinien, AGENTS.md und Coding-Standards](https://github.com/rogchris/vermietungsverwaltung/wiki/Entwicklungsrichtlinien)

## Repository-Referenzen

- [README.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/README.md)
- [AGENTS.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/AGENTS.md)
- [docs](https://github.com/rogchris/vermietungsverwaltung/tree/main/docs)
- [docs/IMPLEMENTATION_STATUS.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/IMPLEMENTATION_STATUS.md)
