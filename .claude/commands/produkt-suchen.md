---
description: Sucht über AfterLib neue Dropshipping-Produkte für J9 und lässt sie vom Prüfagenten gegen alle Kriterien prüfen.
---

Suche ein neues Produkt für J9 / KIZORA.

Auftrag von Jeannine: $ARGUMENTS

## Ablauf

1. Lies `knowledge/j9-produkt-kriterien.md` selbst, damit du den Modus und den
   Markt richtig setzt. Modus aus dem Auftrag ableiten:
   - nichts gesagt oder "neues Produkt" → `neu`
   - "Saison", "letztes Jahr", "Dezember 2025" → `saison`
   - "weitere Ads für <Produkt>" → dafür ist `/ads-suchen` zuständig, dorthin
     verweisen und hier abbrechen.

2. Starte den Agenten `produkt-sucher`, **einen pro Sprache, gleichzeitig**.
   Jeannine am 07.12.2026: "mache jede sprache einzeln, es führt zu besseren
   ergebnissen". Keine Sprachgruppen, keine Sammelaufrufe.

   **Nennt Jeannine keinen Markt, wird über ALLE EU-Märkte gesucht**, nicht über
   einen Teil davon. Dann startest du diese Sucher gleichzeitig und fasst sie am
   Ende zusammen:
   **DE (DE/AT/CH), FR (FR), NL (NL), BE (BE), SV (SE), FI (FI), NO (NO),
   DA (DK), IT (IT), ES (ES), PT (PT), PL (PL).**
   Nur DE/AT/CH teilen sich einen Sucher, weil es eine Sprache ist. Jeder
   Sucher setzt intern trotzdem einen Aufruf pro Land ab.

   Einen Markt weglassen ist ein Fehler, auch wenn es schneller geht. Nur wenn
   Jeannine ausdrücklich einen Markt nennt, suchst du nur dort.
   Gib jedem Sucher mit: den Modus, seine Sprache und sein Land, alles was
   Jeannine zusätzlich gesagt hat, den Auftrag von mindestens 5 Kandidaten mit
   Belegen, und dass er zusätzlich zum 10k-Durchgang einen Durchgang ohne
   `reach`-Filter und einen `search_pages`-Durchgang machen muss.

3. Starte danach den Agenten `produkt-pruefer` mit der vollständigen
   Kandidatenliste. Er prüft selbst nach, der Sucher-Report ist nur sein Input.
   Bei mehr als 6 Kandidaten teile sie auf mehrere Prüfer auf, aber nie so, dass
   ein Prüfer seine eigenen Kandidaten prüft.

4. Fasse für Jeannine zusammen, auf Deutsch, in dieser Reihenfolge:
   - **Testen würde ich:** die TESTEN-Kandidaten als Rangliste, je 2 Zeilen,
     mit Funnel-Link, AfterLib-Link, Reach und Painpoint.
   - **Knapp daneben:** die UNKLAR-Fälle mit der einen fehlenden Information.
   - **Aussortiert:** je eine Zeile mit Grund, Brands ausdrücklich als Brand
     benannt.
   - **Was ich nicht prüfen konnte.**
   - Eine Frage am Ende, nur wenn es eine echte Entscheidung für sie ist.

5. Frage, ob die TESTEN-Kandidaten in eine AfterLib-Collection und in das
   Research-Sheet eingetragen werden sollen. Trage nichts ein, bevor sie zusagt.

## Grenzen
- Keine Zahl ohne Quelle, kein erfundener Link.
- Ein Brand-Verdacht wird immer genannt, auch wenn der Kandidat sonst gut ist.
- Nichts in Sheets oder Collections schreiben ohne ausdrückliche Freigabe.
