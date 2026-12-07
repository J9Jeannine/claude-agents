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

2. Starte den Agenten `produkt-sucher`. Gib ihm im Prompt mit: den Modus, die
   Märkte und Sprachen, alles was Jeannine zusätzlich gesagt hat, und den
   Auftrag, mindestens 5 Kandidaten mit Belegen zu liefern.
   Sind mehrere Märkte oder Sprachen im Spiel, starte pro Sprachgruppe einen
   eigenen `produkt-sucher` gleichzeitig (DE, FR, NL, SV, FI, ES/PT).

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
