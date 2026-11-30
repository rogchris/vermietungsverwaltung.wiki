# Dateispeicherung und Schutz sensibler Dokumente

Dateien liegen in privaten Verzeichnissen außerhalb öffentlicher Webressourcen. PostgreSQL speichert Zuordnung, Typ, Größe und SHA-256 der Dokumente. Die Anwendung vergibt interne Speichernamen und stellt Dateien erst nach serverseitiger Prüfung über autorisierte Routen bereit. Cache-Header verhindern die gemeinsame Zwischenspeicherung.

Beim Upload prüft die Anwendung Berechtigung, Anfragegröße, Format, Dateisignatur und fachliche Zuordnung. In Produktion ist ClamAV vorgeschrieben. Beim Bankmappen-Download und bei der Zusammenführung werden Größe und SHA-256 gegen den Snapshot verglichen.

Bei Betrieb und Wiederherstellung gehören private Dateien und Datenbank zusammen. Mit der Speicherprüfung lassen sich Dokumenthashes und fertige PDF-Artefakte in einer isolierten Restore-Instanz kontrollieren.

## Weiterführende Seiten

- [Dokumentenverwaltung](https://github.com/rogchris/vermietungsverwaltung/wiki/Dokumentenverwaltung)
- [Backup und Wiederherstellung](https://github.com/rogchris/vermietungsverwaltung/wiki/Backup-und-Wiederherstellung)
- [Datenschutz, Audit und Sicherheitsrichtlinien](https://github.com/rogchris/vermietungsverwaltung/wiki/Datenschutz-und-Audit)

## Repository-Referenzen

- [src/lib/private-storage.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/lib/private-storage.ts)
- [src/modules/documents/inspection.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/documents/inspection.ts)
- [src/modules/documents/service.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/documents/service.ts)
- [scripts/check-storage.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/scripts/check-storage.ts)
- [docs/SECURITY.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/SECURITY.md)
