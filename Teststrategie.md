# Teststrategie, Teststufen und GitHub Actions

| Stufe | Inhalt | Befehl |
| --- | --- | --- |
| Unit | Finanzrechnung, Ankauf, Bankmappe, Authentifizierungsregeln und Stammdatenlogik | `npm test` |
| Integration | PostgreSQL, Fachservices, Berichte, private Dateien und Betriebsfunktionen | `npm run test:integration` |
| Ende zu Ende | Anmeldung, Stammdaten, Teilzahlung, Dokumente, PDF und Export im Browser | `npm run test:e2e` |

Lokal zuerst `npm ci` und `npm run db:generate` ausführen. Für Datenbanktests das getrennte `vermietung_test` migrieren und ein separates Testgeheimnis setzen. Die Testumgebung prüft die lokale Datenbank-URL, verwendet synthetische Fixtures und isoliert private Dateien. Browserprüfungen benötigen Chromium und den zuvor erstellten Produktionsbuild. Die drei Ansichtsbreiten betragen 375, 768 und 1440 Pixel.

Die CI läuft bei Pull Requests und Pushes auf `main`. Sie prüft Installation, Client-Generierung, ESLint, TypeScript und Unit-Tests. Der zweite Job migriert PostgreSQL, führt Integrationstests aus und prüft Build und Browserabläufe. Prisma-Validierung und Abhängigkeitsprüfung gehören zusätzlich zur Meilensteinprüfung.

## Weiterführende Seiten

- [Lokale Entwicklungsumgebung und Docker](https://github.com/rogchris/vermietungsverwaltung/wiki/Lokale-Entwicklungsumgebung)
- [Git-Workflow, Release-Prozess und Definition of Done](https://github.com/rogchris/vermietungsverwaltung/wiki/Git-Workflow)
- [Datenbankmigrationen](https://github.com/rogchris/vermietungsverwaltung/wiki/Datenbankmigrationen)

## Repository-Referenzen

- [docs/TESTING.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/TESTING.md)
- [tests/AGENTS.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/tests/AGENTS.md)
- [tests/unit](https://github.com/rogchris/vermietungsverwaltung/tree/main/tests/unit)
- [tests/integration](https://github.com/rogchris/vermietungsverwaltung/tree/main/tests/integration)
- [tests/e2e](https://github.com/rogchris/vermietungsverwaltung/tree/main/tests/e2e)
- [tests/support/load-env.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/tests/support/load-env.ts)
- [.github/workflows/verify.yml](https://github.com/rogchris/vermietungsverwaltung/blob/main/.github/workflows/verify.yml)
- [vitest.config.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/vitest.config.ts)
- [vitest.integration.config.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/vitest.integration.config.ts)
- [playwright.config.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/playwright.config.ts)
