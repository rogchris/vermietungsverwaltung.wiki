# Anmeldung und Benutzerkonto

Das erste Administratorkonto wird bei der Einrichtung über den vorgesehenen Terminalbefehl angelegt. Melde dich anschließend mit E-Mail-Adresse und Passwort an.

1. Folge bei der ersten Anmeldung der Anleitung unter **Zwei-Faktor-Schutz einrichten**. Hinterlege den TOTP-Schlüssel in einer Authenticator-App und bestätige den angezeigten Code.
2. Bewahre die Wiederherstellungscodes getrennt und sicher auf. Ein Code kann einmal verwendet werden. Neu erzeugte Codes ersetzen die bisherigen.
3. Für den Arbeitsbereich ist eine faktorbestätigte Sitzung erforderlich. Melde dich erneut an, wenn die Oberfläche nach Einrichtung oder Passwortänderung dazu auffordert.

Unter **Kontosicherheit** stehen Passwortänderung, Widerruf anderer Sitzungen und neue Wiederherstellungscodes zur Verfügung. Beim Passwortwechsel werden andere Sitzungen widerrufen. TOTP-Schlüssel, Codes und Zugangsdaten gehören weder in Supportanfragen noch in Bildschirmaufnahmen.

## Weiterführende Seiten

- [Sicherheitsarchitektur, Authentifizierung und MFA](https://github.com/rogchris/vermietungsverwaltung/wiki/Authentifizierung)
- [Rollen und Berechtigungen](https://github.com/rogchris/vermietungsverwaltung/wiki/Rollen-und-Berechtigungen)

## Repository-Referenzen

- [docs/SECURITY.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/SECURITY.md)
- [scripts/create-admin.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/scripts/create-admin.ts)
- [src/components/auth/forms.tsx](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/components/auth/forms.tsx)
- [src/modules/authentication/auth.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/authentication/auth.ts)
