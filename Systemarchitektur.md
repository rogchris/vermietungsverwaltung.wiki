# Systemarchitektur und Technologie-Stack

Die Anwendung läuft als modularer Monolith im Next.js App Router. Ein separater Worker übernimmt wiederholbare Hintergrundaufgaben. Webanwendung und Worker verwenden dieselbe PostgreSQL-Datenbank und denselben privaten Speicher. Die Webanwendung autorisiert Zugriffe und beauftragt Berichte. Der Worker verarbeitet diese Aufträge getrennt vom Browseraufruf.

```mermaid
flowchart LR
  B["Browser"] --> A["Next.js: Seiten, Server Actions und HTTP-Routen"]
  A --> S["Better Auth und fachliche Services"]
  S --> D["PostgreSQL über Prisma"]
  S --> F["Privater Dateispeicher"]
  W["PDF-Worker und Forderungslauf"] --> D
  W --> F
```

| Ebene | Technik |
| --- | --- |
| Oberfläche und Server | Next.js, React, TypeScript Strict, Tailwind CSS |
| Validierung und Sitzungen | Zod, Better Auth mit Prisma-Adapter |
| Persistenz | PostgreSQL und Prisma mit PostgreSQL-Adapter |
| PDF | Chromium über Playwright und pdf-lib für Bankanlagen |
| Qualität und Betrieb | Vitest, Playwright, GitHub Actions, Docker Compose, Caddy, ClamAV und Restic |

Für Versionsstände gelten Paketmanifest, Lockdatei und Node-Versionsdatei. Die Architekturentscheidung für Better Auth beruht auf Datenbanksitzungen, Passwortanmeldung und verfügbaren MFA-Funktionen.

## Weiterführende Seiten

- [Repository-Struktur und Modulübersicht](https://github.com/rogchris/vermietungsverwaltung/wiki/Repository-und-Module)
- [Datenbankarchitektur und Datenmodell](https://github.com/rogchris/vermietungsverwaltung/wiki/Datenbankarchitektur)
- [Hintergrundprozesse und Worker](https://github.com/rogchris/vermietungsverwaltung/wiki/Hintergrundprozesse)
- [Self-Hosting, Deployment, Reverse Proxy und TLS](https://github.com/rogchris/vermietungsverwaltung/wiki/Deployment)

## Repository-Referenzen

- [docs/ARCHITECTURE.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/ARCHITECTURE.md)
- [package.json](https://github.com/rogchris/vermietungsverwaltung/blob/main/package.json)
- [package-lock.json](https://github.com/rogchris/vermietungsverwaltung/blob/main/package-lock.json)
- [.node-version](https://github.com/rogchris/vermietungsverwaltung/blob/main/.node-version)
- [tsconfig.json](https://github.com/rogchris/vermietungsverwaltung/blob/main/tsconfig.json)
