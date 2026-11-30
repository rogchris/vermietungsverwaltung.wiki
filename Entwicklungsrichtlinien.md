# Entwicklungsrichtlinien, AGENTS.md und Coding-Standards

Lies vor Änderungen die zentrale AGENTS.md und die Regeln für die betroffenen Verzeichnisse. Prüfe anschließend Implementierung, Fachreferenzen und vorhandene Tests. Bei bereichsübergreifenden Aufgaben werden die lokalen Regeln für jeden betroffenen Pfad berücksichtigt. Ein KI-gestützter Beitrag unterliegt denselben Prüf- und Freigabegrenzen wie andere Änderungen.

- Halte HTTP und UI im App Router, Fachlogik in Modulen und technische Helfer in `src/lib`. Nutze die bestehenden Fachservices für wiederkehrende Berechnungen.
- Verwende TypeScript Strict und prüfe externe Eingaben mit Zod. Autorisiere jeden geschützten Einstieg serverseitig.
- Erhalte historische Daten, Transaktionsgrenzen und die gemeinsamen Auditvorgänge.
- Begründe neue direkte Abhängigkeiten, setze Versionen exakt und aktualisiere die Lockdatei mit.
- Prüfe bei UI-Änderungen die schmale und breite Darstellung, Beschriftungen, Tastaturbedienung und Fehlermeldungen.

Die verbindlichen Vorgaben bleiben im Repository. Das Wiki beschreibt Abläufe und verweist auf die betroffenen Regeln.

## Weiterführende Seiten

- [Repository-Struktur und Modulübersicht](https://github.com/rogchris/vermietungsverwaltung/wiki/Repository-und-Module)
- [Git-Workflow, Release-Prozess und Definition of Done](https://github.com/rogchris/vermietungsverwaltung/wiki/Git-Workflow)
- [Dokumentationspflege](https://github.com/rogchris/vermietungsverwaltung/wiki/Dokumentationspflege)

## Repository-Referenzen

- [AGENTS.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/AGENTS.md)
- [src/modules/finance/AGENTS.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/finance/AGENTS.md)
- [src/modules/authentication/AGENTS.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/authentication/AGENTS.md)
- [src/modules/acquisition/AGENTS.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/acquisition/AGENTS.md)
- [src/modules/bank-package/AGENTS.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/bank-package/AGENTS.md)
- [prisma/AGENTS.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/prisma/AGENTS.md)
- [worker/AGENTS.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/worker/AGENTS.md)
- [infra/AGENTS.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/infra/AGENTS.md)
- [tests/AGENTS.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/tests/AGENTS.md)
- [tsconfig.json](https://github.com/rogchris/vermietungsverwaltung/blob/main/tsconfig.json)
- [eslint.config.mjs](https://github.com/rogchris/vermietungsverwaltung/blob/main/eslint.config.mjs)
