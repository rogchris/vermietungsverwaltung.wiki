# Sicherheitsarchitektur, Authentifizierung und MFA

Better Auth verwendet den Prisma-Adapter, persistente widerrufbare Datenbanksitzungen und datenbankgestützte Ratenbegrenzung. Die öffentliche Registrierung ist deaktiviert. Für den Arbeitsbereich sind aktivierte MFA und eine faktorbestätigte Sitzung erforderlich. Passwortsitzungen erhalten diesen Zugriff nicht allein durch spätere Aktivierung von MFA.

```mermaid
sequenceDiagram
  actor N as Nutzer
  participant A as Anwendung und Better Auth
  participant D as PostgreSQL
  N->>A: E-Mail und Passwort
  A->>D: Zugangsdaten prüfen
  alt MFA noch nicht eingerichtet
    A-->>N: Einrichtung für das Konto
    N->>A: TOTP-Einrichtung bestätigen
    A-->>N: Erneut anmelden
  else MFA aktiv
    A-->>N: Faktor abfragen
    N->>A: TOTP oder Wiederherstellungscode
    A->>D: Faktorbestätigte Sitzung speichern
    A-->>N: Arbeitsbereich freigeben
  end
```

Wiederherstellungscodes sind verschlüsselt gespeichert und einmalig verwendbar. Die Anwendung verwendet bei HTTPS sichere Cookies und deaktiviert Sitzungskopien im Cookie-Cache. Ein Client-IP-Header darf nur von einem vertrauenswürdigen Proxy übernommen werden. Details und Betriebsprüfungen stehen in der Sicherheitsreferenz.

## Weiterführende Seiten

- [Anmeldung und Benutzerkonto](https://github.com/rogchris/vermietungsverwaltung/wiki/Anmeldung-und-Benutzerkonto)
- [Rollen und Berechtigungen](https://github.com/rogchris/vermietungsverwaltung/wiki/Rollen-und-Berechtigungen)
- [Self-Hosting, Deployment, Reverse Proxy und TLS](https://github.com/rogchris/vermietungsverwaltung/wiki/Deployment)

## Repository-Referenzen

- [docs/SECURITY.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/SECURITY.md)
- [src/modules/authentication/auth.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/authentication/auth.ts)
- [src/modules/authentication/access.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/authentication/access.ts)
- [src/modules/authentication/policy.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/authentication/policy.ts)
- [tests/e2e/authentication.spec.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/tests/e2e/authentication.spec.ts)
