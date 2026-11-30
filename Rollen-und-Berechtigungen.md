# Rollen und Berechtigungen

| Aktion | Betrachter | Administrator |
| --- | --- | --- |
| Fachseiten und zulässige Dokumente lesen | Ja | Ja |
| Eigene Berichtsaufträge und freigegebene Ergebnisse abrufen | Ja | Ja |
| Eigene Bankmappen beauftragen und abrufen | Ja | Ja |
| Stammdaten und Finanzen ändern, Dokumente hochladen | – | Ja |
| Vollständigen fachlichen TAR-Export abrufen | – | Ja |

Auch der Administrator benötigt eine gültige faktorbestätigte Sitzung. Bericht und Bankmappe sind an das beauftragende Konto gebunden. Die Rolle ersetzt diese Prüfung nicht. Seiten, Server Actions und Route Handler müssen ihre jeweiligen Berechtigungen vor Datenzugriff oder Mutation prüfen.

Das Rollenmodell trennt Lesende und Schreibende im gemeinsamen Bestand. Eine Mandantengrenze ist daraus nicht ableitbar. Autorisierungsänderungen benötigen gezielte Negativtests.

## Weiterführende Seiten

- [Sicherheitsarchitektur, Authentifizierung und MFA](https://github.com/rogchris/vermietungsverwaltung/wiki/Authentifizierung)
- [Datenschutz, Audit und Sicherheitsrichtlinien](https://github.com/rogchris/vermietungsverwaltung/wiki/Datenschutz-und-Audit)
- [Schnittstellen und Fehlerbehandlung](https://github.com/rogchris/vermietungsverwaltung/wiki/Schnittstellen)

## Repository-Referenzen

- [src/modules/authentication/policy.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/authentication/policy.ts)
- [src/app/api](https://github.com/rogchris/vermietungsverwaltung/tree/main/src/app/api)
- [docs/SECURITY.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/docs/SECURITY.md)
- [src/modules/authentication/AGENTS.md](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/modules/authentication/AGENTS.md)
- [src/app/(stammdaten)/ankauf/[id]/bankmappe/actions.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/app/%28stammdaten%29/ankauf/%5Bid%5D/bankmappe/actions.ts)
- [src/app/(stammdaten)/berichte/actions.ts](https://github.com/rogchris/vermietungsverwaltung/blob/main/src/app/%28stammdaten%29/berichte/actions.ts)
