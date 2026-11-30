# Self-Hosting, Deployment, Reverse Proxy und TLS

Die Produktionsanleitung verwendet Ubuntu 24.04 LTS mit Docker Engine und Compose. Vor dem Start werden Domain, HTTPS, Geheimnisse, persistente Volumes und getrennte Datenbankrollen vorbereitet. Caddy veröffentlicht HTTPS. Webanwendung, Datenbank und Scanner kommunizieren über interne Netze.

```mermaid
flowchart LR
  N["Browser"] -->|HTTPS| C["Caddy"]
  C --> A["Webanwendung"]
  A --> X["ClamAV"]
  A --> P["PostgreSQL"]
  M["Einmaliger Migrationsdienst"] --> P
  W["Worker"] --> P
  A --> F["Privates Volume"]
  W --> F
```

1. Konfiguriere DNS, TLS und den vorgesehenen Netzwerkzugriff nach dem Betriebsleitfaden. Verwende die Beispielkonfiguration als Ausgangspunkt.
2. Prüfe Compose mit `docker compose --env-file .env.production -f compose.production.yaml config --quiet`. Baue und starte die Dienste erst mit Freigabe und bestätigter Zielumgebung.
3. Prüfe den erfolgreichen Abschluss des Migrationsdienstes, den HTTPS-Healthcheck und die Verfügbarkeit des Scanners. Die Webanwendung startet nach erfolgreichen Migrationen.
4. Richte das erste Administratorkonto mit dem vorgesehenen interaktiven Befehl ein. Prüfe MFA, einen synthetischen Upload und PDF-Erzeugung in der Zielumgebung. Prüfe Backupziel und Restore vor Freigabe.

Caddy setzt den Client-IP-Header selbst. Bei einem Proxywechsel muss der Header an der Vertrauensgrenze überschrieben werden. Historische Konfigurationsprüfungen ersetzen die Abnahme des konkreten Systems nicht.

## Weiterführende Seiten

- [Updates und betriebliche Freigaben](https://github.com/rogchris/vermietungsverwaltung/wiki/Updates-und-Freigaben)
- [Monitoring und Logging](https://github.com/rogchris/vermietungsverwaltung/wiki/Monitoring-und-Logging)
- [Backup und Wiederherstellung](https://github.com/rogchris/vermietungsverwaltung/wiki/Backup-und-Wiederherstellung)

## Repository-Referenzen

- [docs/DEPLOYMENT.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/DEPLOYMENT.md)
- [compose.production.yaml](https://github.com/rogchris/vermietungsverwaltung/blob/main/compose.production.yaml)
- [Dockerfile](https://github.com/rogchris/vermietungsverwaltung/blob/main/Dockerfile)
- [infra/Caddyfile](https://github.com/rogchris/vermietungsverwaltung/blob/main/infra/Caddyfile)
- [infra/postgres/init.sh](https://github.com/rogchris/vermietungsverwaltung/blob/main/infra/postgres/init.sh)
