# Codebook: legal index of failure institutions, EU-27 (Directive (EU) 2019/1023)

Unit: member state. Two points in time: the law in force the day before the key transposing act (`pre`) and the law in force after it (`post`, as of 30.11.2026). Key acts and dates: `data/key_acts.csv`.

Every coded value needs: the provision (article/section), a verbatim quote in the original language, the URL of an official source (national gazette or official consolidated-law portal), and a status: `verified` (quote read in the official text), `secondary` (only from a secondary source, e.g. Commission, INSOL Europe, law-firm note), `unknown`.

## Variables

1. `disc_years` (pre, post): maximum period, in years, after which an honest insolvent entrepreneur (natural person carrying on a trade, business, craft or profession) obtains full discharge of debts. Use the general rule, not exceptions for bad faith or repeat discharge. If discharge depends on a repayment plan, code the plan's maximum length. If no discharge exists, code `none`.
2. `disc_start` (post): event from which the period runs (opening of proceedings, confirmation of plan, other), with quote.
3. `disc_auto` (post): 1 if discharge follows at the end of the period without a further application or court assessment of conduct beyond the bad-faith exceptions, 0 otherwise.
4. `disq_auto` (post): 1 if insolvency or bankruptcy alone (without a criminal conviction or court finding of misconduct) disqualifies a person from acting as director or from carrying on a business; 0 otherwise. `disq_years`: length if 1.
5. `register_months` (post): how long the public insolvency register shows the discharge or the closed proceedings, in months. `unknown` if not regulated by statute.
6. `prev_restr` (post): 1 if a preventive restructuring procedure exists in which the debtor keeps control of assets and day-to-day operation (debtor in possession), 0 otherwise.
7. `cramdown` (post): 1 if a plan can be confirmed against a dissenting class of creditors (cross-class cram-down), 0 otherwise.

## Rules

- Code from the statute, not from summaries. Secondary sources may guide the search but give status `secondary` only.
- Quote in the original language; add an English gloss.
- Note transitional rules (e.g. Art. 103k EGInsO in Germany) in `note`.

## Entscheidungen zur Kodierung (30.11.2026, mit dem Autor abgestimmt)

1. **Stichtag:** das Datum, ab dem neue Verfahren unter das neue Recht fallen (Anwendung auf neue Fälle); fehlt eine Übergangsregel, das Inkrafttreten. Veröffentlichung und Inkrafttreten stehen zusätzlich in `key_acts.csv`.
2. **Frist:** zwei Variablen. `disc_years_rule` ist die Regelfrist für den gewöhnlichen Weg; `disc_years_max` die längste Dauer, wenn die Befreiung an einen Zahlungsplan gebunden ist. Die Auswertung nutzt die Regelfrist, die Höchstdauer dient der Robustheit.
3. **Verbote:** zwei Variablen. `disq_director` (Verbot, Geschäftsführer oder Organmitglied zu sein) und `disq_trade` (Verbot, ein Gewerbe auszuüben), je 1, wenn die Insolvenz allein ohne Verurteilung oder gerichtliche Feststellung von Fehlverhalten genügt. Länge in `disq_director_years` und `disq_trade_years`; „solange das Verfahren läuft“ als eigener Wert.
4. **Ohne feste Frist:** gibt das Gesetz keine Jahreszahl vor (Befreiung erst mit Abschluss des Verfahrens), wird `nofix` kodiert. Für Rangvergleiche gilt die Skala 0 bis 3 Jahre, 4 bis 5 Jahre, 6 Jahre und mehr, `nofix` als höchste Stufe.
5. **Automatisch:** `disc_auto` = 1, wenn der Schuldner am Ende keinen neuen Antrag stellen muss; eine förmliche Gerichtsentscheidung ändert daran nichts.
6. **Befreiung ohne Wartezeit (geändert am 30.11.2026):**
   - mit der Eröffnung des Verfahrens: `disc_years_rule` = 0 (etwa SK);
   - mit dem Abschluss des Verfahrens, für dessen Dauer das Gesetz eine Höchstgrenze setzt: diese Höchstgrenze (etwa FR, vereinfachte Liquidation, 1 Jahr);
   - mit dem Abschluss des Verfahrens ohne gesetzliche Höchstdauer: `nofix` (etwa BE, RO, ES bei Liquidation, IT vor der Reform).
7. **Register:** nennt das Gesetz keine Löschfrist, wird `register_months` = `nolimit` kodiert, nicht `unknown`.
8. **Unternehmer zuerst:** gibt es einen eigenen Weg für Unternehmer, zählt dieser; die allgemeine Regel steht in `note`.

## Umkodierung offen

Die Werte aus dem ersten Durchgang (`data/legal_index.csv`) werden nach diesen Regeln umkodiert, sobald die Ergebnisse der Deep Research für die übrigen 13 Länder vorliegen. Betroffen sind vor allem: ES, AT, SK (Höchstdauer des Plans), AT und SK (Gewerbeverbot statt Geschäftsführerverbot), SE und FI (Organverbot nur während des Konkurses), DK (Unternehmerweg), IT (alte Rechtslage `nofix`), DK, EE, LV (`register_months` = `nolimit`), LV und FI (Stichtag nach Anwendung).

9. **Eigener Stichtag für die Befreiung:** `disc_apply_date` ist das Datum, ab dem die geänderte Frist für neue Verfahren gilt. Es kann vom Umsetzungsgesetz abweichen (etwa NL 1.7.2023 nach dem Gesetz vom 10.2.2023; CZ 1.10.2024 nach Zákon č. 252/2024 Sb.).
10. **Status `deep_research`:** Werte aus den Recherchen in claude.ai (30.11.2026). Unterstufen nach der Angabe der Recherche: `dr_official` (amtliche Quelle), `dr_mirror` (wörtlicher Text auf einer Spiegelseite), `dr_secondary` (Kanzlei, Fachaufsatz). Zitate werden aus den hochgeladenen Berichten übernommen, nicht abgeschrieben.
