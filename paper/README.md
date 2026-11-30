# Fachartikel (EJLE): Umsetzung der Richtlinie (EU) 2019/1023

Schritt 1: Umsetzung je Mitgliedstaat.

- `data/nim_eurlex_2026-11-30.txt`: Text der EUR-Lex-Seite „National transposition measures“ zu CELEX 32019L1023, vom Nutzer am 30.11.2026 als PDF gespeichert (alle Einträge ausgeklappt).
- `data/nim_measures.csv`: alle 408 gemeldeten Maßnahmen, maschinell aus dieser Seite gelesen (Land, Frist, Titel, Amtsblatt, Nummer, Datum). Das Datum 1001-01-01 ist ein Platzhalter von EUR-Lex.
- `data/key_acts.csv`: je Land das tragende Umsetzungsgesetz zur ersten Frist, von Hand aus der Liste bestimmt. Spalte `date_basis` sagt, woher das Datum stammt; `note` nennt offene Prüfungen.

Erste Frist 17.07.2021 heißt: keine Verlängerung nach Art. 34 Abs. 2 (AT, EL, PT). 17.07.2022 heißt: Verlängerung genutzt (24 Länder).

Schritt 2 (Stand 30.11.2026): `data/legal_index.csv`, Rechtsindex nach `codebook.md`, je Land, Merkmal und Zeitpunkt mit Fundstelle, Zitat, Link und Status (verified, secondary, unknown). 117 von 243 Werten am Gesetzestext belegt, 28 nur über Sekundärquellen, 98 offen (Portale gesperrt).
