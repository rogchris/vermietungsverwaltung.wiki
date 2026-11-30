# Datenbankmigrationen

Neue Migrationen werden auf einer Entwicklungsdatenbank mit `npx prisma migrate dev` erstellt. Prüfe Schema, SQL und Datenverträglichkeit gemeinsam. Angewandte Migrationen bleiben unverändert. Mietvertragsüberschneidungen werden über einen PostgreSQL-Constraint abgesichert, der `btree_gist` benötigt.

- `npm run db:generate` erzeugt den Prisma-Client.
- `npm run db:validate` prüft das Prisma-Schema.
- `npm run db:status` vergleicht den Migrationsstand mit dem bestätigten Ziel.
- `npm run db:deploy` wendet eingecheckte Migrationen an. In Produktion übernimmt dies der separate Dienst mit Migrationsrolle.

Prüfe vor jedem Datenbankbefehl das Verbindungsziel. Bei inkompatiblen Änderungen müssen Altversion, Datenübernahme und Wiederherstellung vor dem Update geklärt sein. Produktive Migrationen benötigen ausdrückliche Freigabe.

## Weiterführende Seiten

- [Datenbankarchitektur und Datenmodell](https://github.com/rogchris/vermietungsverwaltung/wiki/Datenbankarchitektur)
- [Updates und betriebliche Freigaben](https://github.com/rogchris/vermietungsverwaltung/wiki/Updates-und-Freigaben)
- [Teststrategie, Teststufen und GitHub Actions](https://github.com/rogchris/vermietungsverwaltung/wiki/Teststrategie)

## Repository-Referenzen

- [docs/DATABASE.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/DATABASE.md)
- [prisma.config.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/prisma.config.ts)
- [prisma/migrations](https://github.com/rogchris/vermietungsverwaltung/tree/main/prisma/migrations)
- [prisma/AGENTS.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/prisma/AGENTS.md)
- [docs/DEPLOYMENT.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/DEPLOYMENT.md)
