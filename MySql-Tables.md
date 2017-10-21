### Table: Firms
| Spalte | Description |
| --- | --- |
| id | Eindeutige ID der Firma |
| name | Name der Firma |
| rechtsform | Rechtsform der Firma (zb. GmbH) |
| inhaber | UUID des Inhabers |
| firmensitz | Firmensitz als String (Loc2Str) |
| art | Art des angemeldeten Betriebes ('Vorgefertigt' / Custom) |
| firmenkonto | Konto der Firma |
| auszahlungszeit | Auszahlungszeit (Täglich / Monatlich) |
| lastpayout | Letze Auszahlung |
| telefon | Telefonnummer (Später) |
| email | Emailadresse (Später/Optional) |
| website | Webadresse/Link zur Firmenseite (Optional) |


### Table: Firms_Mitarbeiter
| Spalte | Description |
| --- | --- |
| firm | Eindeutige ID der Firma |
| mitarbeiter | UUID des Mitarbeiters |
| rang | Rang im Unternehmen |
| bereich | Arbeitsbereich |
| gehalt | Gehalt pro Auszahlungszeit |



