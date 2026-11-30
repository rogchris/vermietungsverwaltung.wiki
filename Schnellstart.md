# Systemvoraussetzungen und Schnellstart

Für die lokale Anwendung werden Node.js 24 gemäß Versionsdatei, npm 11 und PostgreSQL 17 benötigt. Docker Compose ist eine Möglichkeit, PostgreSQL lokal zu starten. Die PDF-Erstellung benötigt Chromium passend zur im Projekt installierten Playwright-Version.

1. Kopiere die lokale Beispielkonfiguration nach `.env`. Setze ein eigenes lokales Datenbankpasswort, die zugehörige PostgreSQL-URL und ein zufälliges Authentifizierungsgeheimnis mit mindestens 32 Zeichen.
2. Starte die lokale Datenbank mit `docker compose up -d --wait postgres` oder verbinde eine eigene lokale PostgreSQL-Instanz.
3. Installiere die festgelegten Abhängigkeiten und wende die Migrationen auf die bestätigte lokale Datenbank an.
4. Lege über den Administratorbefehl das erste lokale Konto an. Starte die Webanwendung und richte nach der Anmeldung den zweiten Faktor ein.

```bash
npm ci
npm run db:generate
npm run db:deploy
npm run admin:create
npm run dev -- --hostname 127.0.0.1
```

Stimme den im Browser verwendeten Hostnamen mit `BETTER_AUTH_URL` ab. Für PDF-Berichte installiere Chromium mit `npx playwright install chromium` und starte in einem zweiten Terminal `npm run worker`. Verwende für Übungen synthetische Daten und für automatisierte Tests das separate Testsetup.

## Weiterführende Seiten

- [Anmeldung und Benutzerkonto](https://github.com/rogchris/vermietungsverwaltung/wiki/Anmeldung-und-Benutzerkonto)
- [Lokale Entwicklungsumgebung und Docker](https://github.com/rogchris/vermietungsverwaltung/wiki/Lokale-Entwicklungsumgebung)

## Repository-Referenzen

- [README.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/README.md)
- [.node-version](https://github.com/rogchris/vermietungsverwaltung/blob/main/.node-version)
- [package.json](https://github.com/rogchris/vermietungsverwaltung/blob/main/package.json)
- [.env.example](https://github.com/rogchris/vermietungsverwaltung/blob/main/.env.example)
- [docs/TESTING.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/TESTING.md)
