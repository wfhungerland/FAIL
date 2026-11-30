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
