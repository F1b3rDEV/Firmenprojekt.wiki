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
| id | Firmeninterne ID des Mitarbeiters |
| mitarbeiter | UUID des Mitarbeiters |
| rang | Rang im Unternehmen |
| bereich | Arbeitsbereich |
| gehalt | Gehalt pro Auszahlungszeit |
| eingecheckt | Arbeitet gerade? |


### Table: Firms_Arbeitszeiten
| Spalte | Description |
| --- | --- |
| firm | Eindeutige ID der Firma |
| mitarbeiter | ID des Mitarbeiters |
| checkin | Eingecheckt (Timestamp) |
| checkout | Ausgecheckt (Timestamp) |


### Table: Firms_Ränge
| Spalte | Description |
| --- | --- |
| firm | Eindeutige ID der Firma |
| rang | Name des Rangs (zB. Bereichsleiter) |
| bezeichnung | Genaue Bezeichnung (zb. Bereichsleiter Müllentsorgung SC West) |
| gehalt | Standartgehalt des Ranges |
| permissions | Permissions als Array['SF.1', 'SF.2'] |
| inherit | Untergeordneter Rang | 