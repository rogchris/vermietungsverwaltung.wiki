# Implementierungsstand, Roadmap und bekannte Grenzen

| Status | Einordnung |
| --- | --- |
| Implementiert | Bestand und Verträge, Finanzbuchungen, private Dokumente, PDF-Berichte, Kaufprojekte und Bankmappen |
| Bekannte Funktionsgrenzen | Kein eigenständiges Aufgaben- oder Terminmodul im geprüften Stand. Keine automatische Index- oder Staffelmietanpassung. Die Bankmappe unterstützt Planung und Prüfung. |
| Für die Zielumgebung zu verifizieren | Produktivstart, HTTPS, ClamAV, Chromium im Zielcontainer, externes Backup und Restore im vorgesehenen Zielsetup |
| Belegte Roadmap | Der aktuelle Projektstand nennt keine verbindlich terminierten nächsten Funktionen. Die Zielumgebungsprüfungen sind offene Abnahmepunkte. |
| Technische Schulden | Im geprüften Stand ist kein eigener zentraler Katalog vorhanden. Erfasste Befunde sollten mit reproduzierbarer Auswirkung und Referenz nachverfolgt werden. |

### Änderungsverlauf

Der geprüfte Hauptbranch enthält deutsch- und englischsprachige Projektleitfäden, CI für fachliche und Browserprüfungen sowie hierarchische AGENTS.md-Regeln. Die Versionshistorie bleibt bei Git-Tags, Releases und einem gepflegten CHANGELOG, sobald dieser im Repository vorhanden ist. Im geprüften Stand war keine CHANGELOG-Datei, kein Git-Tag und kein veröffentlichtes GitHub-Release vorhanden. Für konkrete Änderungen ist der Git-Verlauf die Referenz. Bei der Bestandsaufnahme waren keine offenen GitHub-Issues sichtbar. Das schließt weitere, außerhalb des Repositorys geführte Aufgaben nicht aus.

## Weiterführende Seiten

- [Projektübersicht und Funktionsumfang](https://github.com/rogchris/vermietungsverwaltung/wiki/Projektuebersicht)
- [Dokumentationspflege](https://github.com/rogchris/vermietungsverwaltung/wiki/Dokumentationspflege)
- [Updates und betriebliche Freigaben](https://github.com/rogchris/vermietungsverwaltung/wiki/Updates-und-Freigaben)

## Repository-Referenzen

- [docs/IMPLEMENTATION_STATUS.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/IMPLEMENTATION_STATUS.md)
- [docs/DEPLOYMENT.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/DEPLOYMENT.md)
- [docs/DATABASE.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/DATABASE.md)
- [docs/BANK_PACKAGE.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/BANK_PACKAGE.md)
- [README.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/README.md)
- [README.en.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/README.en.md)
- [.github/workflows/verify.yml](https://github.com/rogchris/vermietungsverwaltung/blob/main/.github/workflows/verify.yml)
