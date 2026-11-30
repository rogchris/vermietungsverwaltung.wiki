# Umgebungsvariablen

Verwende die zur Umgebung passende Beispielkonfiguration. Produktive Werte gehören in geschützte lokale Konfigurationsdateien beziehungsweise in die vorgesehene Geheimnisverwaltung.

| Variable | Verwendung |
| --- | --- |
| `DATABASE_URL` | Verbindung der Anwendung und des Workers. Prisma verwendet sie bei Datenbankbefehlen. |
| `DATABASE_MIGRATION_URL` | Produktionsverbindung des separaten Migrationsdienstes. Compose reicht sie dort als `DATABASE_URL` weiter. |
| `BETTER_AUTH_URL` | Basis-URL der Anmeldung und Origin-Prüfung beim Upload. In Produktion aus `APP_DOMAIN` abgeleitet. |
| `BETTER_AUTH_SECRET` | Anwendungsgeheimnis, auch für die Wiederherstellung verschlüsselter MFA-Daten erforderlich |
| `APP_DATA_DIR` | Wurzel für private Dokumente und Berichte |
| `CLAMAV_HOST`, `REQUIRE_MALWARE_SCAN` | Scanner-Ziel und verpflichtende Prüfung |
| `AUTH_CLIENT_IP_HEADER` | Optionaler Header eines vertrauenswürdigen Proxys |
| `CHROMIUM_SANDBOX` | Aktivierung erst nach geeigneter Systemkonfiguration und erfolgreicher Startprobe |
| `TEST_DATABASE_URL` | URL der separaten lokalen Testdatenbank |
| `RESTIC_REPOSITORY`, `RESTIC_PASSWORD_FILE`, `VERMIETUNG_PROJECT_DIR` | Einstellungen des Backup-Skripts, außerhalb des Repositorys verwaltet |

Die übrigen Compose-Einstellungen und Test- oder Restore-spezifische Variablen stehen in den verlinkten Dateien. Verwende voneinander unabhängige Geheimnisse und kodiere URI-Sonderzeichen in Verbindungs-URLs.

## Weiterführende Seiten

- [Lokale Entwicklungsumgebung und Docker](https://github.com/rogchris/vermietungsverwaltung/wiki/Lokale-Entwicklungsumgebung)
- [Self-Hosting, Deployment, Reverse Proxy und TLS](https://github.com/rogchris/vermietungsverwaltung/wiki/Deployment)
- [Backup und Wiederherstellung](https://github.com/rogchris/vermietungsverwaltung/wiki/Backup-und-Wiederherstellung)

## Repository-Referenzen

- [.env.example](https://github.com/rogchris/vermietungsverwaltung/blob/main/.env.example)
- [.env.production.example](https://github.com/rogchris/vermietungsverwaltung/blob/main/.env.production.example)
- [compose.production.yaml](https://github.com/rogchris/vermietungsverwaltung/blob/main/compose.production.yaml)
- [tests/support/load-env.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/tests/support/load-env.ts)
- [docs/BACKUP_RESTORE.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/BACKUP_RESTORE.md)
