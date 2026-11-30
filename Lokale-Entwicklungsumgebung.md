# Lokale Entwicklungsumgebung und Docker

Der Schnellstart richtet die Webanwendung lokal ein. `compose.yaml` stellt PostgreSQL für die Entwicklung bereit. Die getrennte Produktionsdatei startet weitere Dienste und dient der Einrichtung einer eigenen Instanz.

```bash
docker compose up -d --wait postgres
npm ci
npm run db:generate
```

Wende Migrationen mit der lokalen `DATABASE_URL` an. Für Änderungen am Schema folge der Migrationsanleitung. Starte die App mit `npm run dev` und bei Bedarf den Worker separat. Bei Änderungen der Node.js-Version gelten die Versionsdatei und Paketvorgaben.

Automatisierte Integrations- und Browsertests benötigen `vermietung_test`, ein eigenes Testgeheimnis und isolierten Dateispeicher. Lokale Ersteinrichtung und Test-Fixtures sind getrennte Abläufe. Der Produktionsbuild ist Voraussetzung für die Browserabnahme.

## Weiterführende Seiten

- [Systemvoraussetzungen und Schnellstart](https://github.com/rogchris/vermietungsverwaltung/wiki/Schnellstart)
- [Umgebungsvariablen](https://github.com/rogchris/vermietungsverwaltung/wiki/Umgebungsvariablen)
- [Datenbankmigrationen](https://github.com/rogchris/vermietungsverwaltung/wiki/Datenbankmigrationen)
- [Teststrategie, Teststufen und GitHub Actions](https://github.com/rogchris/vermietungsverwaltung/wiki/Teststrategie)

## Repository-Referenzen

- [README.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/README.md)
- [compose.yaml](https://github.com/rogchris/vermietungsverwaltung/blob/main/compose.yaml)
- [.node-version](https://github.com/rogchris/vermietungsverwaltung/blob/main/.node-version)
- [docs/TESTING.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/TESTING.md)
- [package.json](https://github.com/rogchris/vermietungsverwaltung/blob/main/package.json)
