# Datenbankarchitektur und Datenmodell

PostgreSQL speichert Fach-, Authentifizierungs- und Auftragsdaten. Prisma bildet das relationale Modell ab. Die SQL-Migrationen ergänzen Schutzregeln, darunter den Ausschluss überlappender Verträge, einen partiellen eindeutigen Index für aktive Forderungsrevisionen und den Schutz unveränderlicher Bankmappen-Snapshots.

```mermaid
erDiagram
  PROPERTY ||--o{ RENTAL_UNIT : enthaelt
  RENTAL_UNIT ||--o{ LEASE : hat
  LEASE ||--o{ LEASE_TENANT : verbindet
  TENANT ||--o{ LEASE_TENANT : beteiligt
  LEASE ||--o{ RENT_CONDITION : historisiert
  LEASE ||--o{ RENT_RECEIVABLE : begruendet
  PAYMENT ||--o{ ALLOCATION : verteilt
  RENT_RECEIVABLE ||--o{ ALLOCATION : verrechnet
  ACQUISITION_PROJECT ||--o{ ACQUISITION_SCENARIO : vergleicht
  ACQUISITION_PROJECT ||--o{ BANK_SNAPSHOT : versioniert
  REPORT_JOB ||--o| BANK_SNAPSHOT : nutzt
```

Das Diagramm zeigt ausgewählte Beziehungen. Geldfelder sind mit Decimal abgebildet. Reine Kalendertage verwenden PostgreSQL `date` und werden fachlich nach Europe/Berlin ausgewertet. Versionsfelder erkennen konkurrierende Bearbeitung. Zusammengehörige Änderungen und Auditereignisse werden gemeinsam festgeschrieben. Dokumentmetadaten und Auftragsstatus liegen in der Datenbank, die Dateien im privaten Speicher.

## Weiterführende Seiten

- [Datenbankmigrationen](https://github.com/rogchris/vermietungsverwaltung/wiki/Datenbankmigrationen)
- [Dateispeicherung und Schutz sensibler Dokumente](https://github.com/rogchris/vermietungsverwaltung/wiki/Privater-Dateispeicher)
- [Datenschutz, Audit und Sicherheitsrichtlinien](https://github.com/rogchris/vermietungsverwaltung/wiki/Datenschutz-und-Audit)

## Repository-Referenzen

- [prisma/schema.prisma](https://github.com/rogchris/vermietungsverwaltung/blob/main/prisma/schema.prisma)
- [prisma/migrations](https://github.com/rogchris/vermietungsverwaltung/tree/main/prisma/migrations)
- [docs/DATABASE.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/DATABASE.md)
- [prisma/AGENTS.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/prisma/AGENTS.md)
