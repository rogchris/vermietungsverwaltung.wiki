# Repository-Struktur und Modulübersicht

Der App Router unter `src/app` bindet Seiten, Server Actions und Downloads an die Fachservices. `src/components` enthält wiederverwendbare Oberflächenbausteine. `src/lib` stellt Datenbankzugriff, HTTP-Helfer und privaten Speicher bereit.

| Verzeichnis | Verantwortung |
| --- | --- |
| `src/modules/authentication` | Sitzungen, MFA und Rollenprüfung |
| `properties`, `rental-units`, `tenants`, `leases`, `stammdaten` | Stammdaten, Verträge und gemeinsame Kalender- und Mutationsregeln |
| `finance`, `dashboard` | Forderungen, Zahlungen und gemeinsam berechnete Finanzkennzahlen |
| `acquisition`, `financing`, `bank-package` | Ankauf, Tilgungspläne und Bankmappen |
| `documents`, `reports`, `administration` | Dateien, PDF-Aufträge und fachlicher Export |
| `prisma`, `worker`, `infra`, `scripts` | Schema, Hintergrundprozesse, Betriebsdateien und Hilfsprogramme |
| `tests`, `docs`, `.github/workflows` | Testabdeckung, Referenztexte und CI |

Ausgewählte direkte Abhängigkeiten der Fachmodule.

```mermaid
flowchart LR
  D["Dashboard"] --> F["Finanzauswertung"]
  R["Berichte"] --> F
  R --> B["Bankmappe"]
  B --> A["Ankaufskalkulation"]
  A --> T["Tilgungsrechnung"]
  R --> P["Privater Speicher"]
  B --> P
```

## Weiterführende Seiten

- [Systemarchitektur und Technologie-Stack](https://github.com/rogchris/vermietungsverwaltung/wiki/Systemarchitektur)
- [Schnittstellen und Fehlerbehandlung](https://github.com/rogchris/vermietungsverwaltung/wiki/Schnittstellen)
- [Entwicklungsrichtlinien, AGENTS.md und Coding-Standards](https://github.com/rogchris/vermietungsverwaltung/wiki/Entwicklungsrichtlinien)

## Repository-Referenzen

- [src/modules](https://github.com/rogchris/vermietungsverwaltung/tree/main/src/modules)
- [src/app](https://github.com/rogchris/vermietungsverwaltung/tree/main/src/app)
- [src/components](https://github.com/rogchris/vermietungsverwaltung/tree/main/src/components)
- [src/lib](https://github.com/rogchris/vermietungsverwaltung/tree/main/src/lib)
- [docs/ARCHITECTURE.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/ARCHITECTURE.md)
- [AGENTS.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/AGENTS.md)
