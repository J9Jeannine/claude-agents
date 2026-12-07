# AfterLib-Suchrezepte für die J9-Produktsuche

Alle Rezepte am 07.12.2026 gegen die echte AfterLib-API getestet. Account: Plan
pro, Rechte `library:read`, `collections:write`, `history:access`.

## Grundlagen, die beim Testen rausgekommen sind

- `reach` ist **euReach**, kumulierter EU+UK-Reach. Außerhalb der EU ist er
  `null`. Darum suchen wir in EU-Märkten.
- `pageLikes ≤ 10000` + `pageFollowers ≤ 5000` ist der **beste maschinelle
  Brand-Filter**, den AfterLib hat. Er zieht genau die Fake-Persona- und
  Fake-Magazin-Pages, die unser Modell nutzt (Beispiele aus dem Test:
  "Lea Walter" 29 Likes, "KerngesundMagazin" 5 Likes, "Dr. Martina Wiegand"
  140 Likes). Er ersetzt aber **nicht** den Prüfer.
- `link contains` zerlegt an `/` und `-` und matcht Tokens. `"/adv"` findet
  `/pages/adv`, `/adv-cl-invaders` und `/advertorial-personal-story`.
- **Ohne Keyword-Filter kommt Müll**: im Test Taschen, Spiegel, Kissen,
  Entfetter, Hundefutter. Der `adText`-Keywordfilter ist Pflicht.
- `performance` und `trend` sind bei **inaktiven Ads `null`**. Im Saison-Modus
  darum **nie** auf `performance` filtern, sondern nach `audience_reach`
  sortieren.
- Harte Filter drücken die erreichbare `performance` nach unten (im Test max.
  65). Also `performance` **nicht** als Mindestschwelle setzen, nur als Sortierung.
- `onePer: "website"` ist Pflicht, sonst kommen 10 Ads derselben Domain.
- Standard-`limit` ist 7. Wir nehmen 15 bis 25.
- Laut AfterLib: `country` und `language` **nicht kombinieren**. Wir filtern über
  `country` und nutzen die Keywordliste der jeweiligen Sprache.

## Keywordlisten pro Sprache (max. 20 Terme pro Filter)

Eine Suche pro Sprache. Alle Sprachgruppen abarbeiten, nie nur eine:
**DE, FR, NL, SV, FI, NO, DA, ES/PT, IT, PL.**

**DE (DE, AT, CH)**
Hämorrhoiden, Prostata, Tinnitus, Blutzucker, Gelenke, Kollagen, Haarausfall,
Nagelpilz, Krampfadern, Darm, Wechseljahre, Cholesterin, Schnarchen, Zahnfleisch,
Augenlider, Falten, Cortisol, Durchblutung, Potenz, Abnehmen

**FR (FR, BE, CH)**
hémorroïdes, prostate, acouphènes, glycémie, articulations, collagène,
perte de cheveux, mycose, varices, intestin, ménopause, cholestérol,
ronflement, gencives, paupières, rides, cortisol, circulation, libido, minceur

**NL (NL, BE)**
aambeien, prostaat, tinnitus, bloedsuiker, gewrichten, collageen, haaruitval,
kalknagel, spataderen, darmen, overgang, cholesterol, snurken, tandvlees,
oogleden, rimpels, cortisol, bloedsomloop, erectie, afvallen

**SV (SE)**
hemorrojder, prostata, tinnitus, blodsocker, leder, kollagen, håravfall,
nagelsvamp, åderbråck, tarm, klimakteriet, kolesterol, snarkning, tandkött,
ögonlock, rynkor, kortisol, blodcirkulation, potens, viktminskning

**FI (FI)**
peräpukamat, prostata, tinnitus, verensokeri, nivelet, kollageeni,
hiustenlähtö, kynsisieni, suonikohjut, suolisto, vaihdevuodet, kolesteroli,
kuorsaus, ikenet, silmäluomet, ryppyjä, kortisoli, verenkierto, potenssi,
painonpudotus

**ES/PT (ES, PT)**
hemorroides, próstata, tinnitus, azúcar en sangre, articulaciones, colágeno,
caída del cabello, hongos en las uñas, varices, intestino, menopausia,
colesterol, ronquidos, encías, párpados, arrugas, cortisol, circulación,
potencia, adelgazar

**NO (NO)**
hemoroider, prostata, tinnitus, blodsukker, ledd, kollagen, hårtap, neglesopp,
åreknuter, tarm, overgangsalder, kolesterol, snorking, tannkjøtt, øyelokk,
rynker, kortisol, blodsirkulasjon, potens, vektnedgang

**DA (DK)**
hæmorroider, prostata, tinnitus, blodsukker, led, kollagen, hårtab, naglesvamp,
åreknuder, tarm, overgangsalder, kolesterol, snorken, tandkød, øjenlåg,
rynker, kortisol, blodcirkulation, potens, vægttab

**IT (IT)**
emorroidi, prostata, tinnito, glicemia, articolazioni, collagene,
caduta dei capelli, micosi, vene varicose, intestino, menopausa, colesterolo,
russare, gengive, palpebre, rughe, cortisolo, circolazione, potenza, dimagrire

**PL (PL)**
hemoroidy, prostata, szumy uszne, cukier we krwi, stawy, kolagen,
wypadanie włosów, grzybica paznokci, żylaki, jelita, menopauza, cholesterol,
chrapanie, dziąsła, powieki, zmarszczki, kortyzol, krążenie, potencja,
odchudzanie

**Saisonal/Gadget (sprachübergreifend, Dezember)**
Verwende die Marktsprache: Thermo, Wärme, kalte Füße, Rücken, Nacken,
Haltung, Schnarchen, trockene Haut, Heizkosten, Geschenk.
Gadgets nur mit Painpoint-Begriff kombinieren, nie allein.

## Rezept A – Neues Produkt, frisch (Standard)

Zwei Durchgänge. A1 zuerst, A2 nur wenn A1 zu wenig liefert.

**A1 – Image, Funnelish, 1 bis 3 Wochen**
```json
{
  "filters": [
    {"field":"technology","op":"in","values":["funnelish"]},
    {"field":"reach","op":"range","min":{"value":10000,"inclusive":true}},
    {"field":"created","op":"within","days":21},
    {"field":"lastSeen","op":"within","days":7},
    {"field":"format","op":"in","values":["image"]},
    {"field":"pageLikes","op":"range","max":{"value":10000,"inclusive":true}},
    {"field":"pageFollowers","op":"range","max":{"value":5000,"inclusive":true}},
    {"field":"country","op":"in","values":["DE","AT","CH","FR","NL","BE","ES","PT","NO","SE","FI","DK","IT","PL"]},
    {"field":"adText","op":"contains","values":["<KEYWORDS DER SPRACHE>"]}
  ],
  "sortBy": "audience_reach",
  "sortDirection": "desc",
  "onePer": "website",
  "limit": 20
}
```

**A2 – wie A1, aber Video.** `format` auf `["video"]` setzen. Jeder Treffer wird
mit "Video: Text/Sprache noch zu prüfen" markiert. Textlose Videos dürfen auch
direkt auf eine Sales-Page führen, deshalb entfällt bei A2 die Funnel-Pfad-Prüfung
als Ausschlussgrund, sie wird nur notiert.

**A3 – Funnel-Pfad-Variante.** Liefern A1/A2 zu wenig, denselben Filtersatz mit
zusätzlich:
```json
{"field":"link","op":"contains","values":["/adv","/advertorial","/article","/artikel","/lander","/lp","/sp","/bericht"]}
```
Das erhöht die Trefferqualität, verringert aber die Menge. Alternativ ohne
`technology`-Filter und dafür mit diesem `link`-Filter, dann aber Funnelish im
Prüfer verifizieren.

## Gemessen am 07.12.2026: A1 allein reicht nicht

Der strenge Satz (Funnelish + 10k Reach + 21 Tage + aktiv in 7 Tagen) über ALLE
EU-Märkte brachte zusammen nur **10 Ads**:
DE/AT/CH 5, FR/NL/BE/ES/PT/IT 4, SE/FI/NO/DK/PL 1. `hasMore` war überall `false`.

Grund: AfterLib erkennt `funnelish` nur bei einem Teil der Seiten, und drei
harte Filter gleichzeitig schneiden fast alles weg. Darum **immer die Leiter
hochgehen**, bis genug Kandidaten da sind, und im Suchprotokoll notieren, auf
welcher Stufe gesucht wurde.

### Eskalationsleiter (in dieser Reihenfolge)

| Stufe | Änderung gegenüber A1 | Wann |
|---|---|---|
| 1 | A1 unverändert, `format: image` | immer zuerst |
| 2 | `format: video` statt image | nach Stufe 1 |
| 3 | `lastSeen`-Filter weglassen | unter 5 Kandidaten |
| 4 | `created` auf 45 Tage | unter 5 Kandidaten |
| 5 | `technology` weglassen, dafür den `link`-Pfadfilter setzen | unter 5 Kandidaten |
| 6 | `pageFollowers`-Grenze auf 20000 | nur als letzte Stufe |

Nie mehrere Stufen auf einmal überspringen und **nie** das 10k-Reach-Minimum,
die EU-Märkte oder den Brand-Filter `pageLikes ≤ 10000` anfassen. Wird auf
Stufe 5 ohne `technology` gesucht, muss Funnelish im Prüfer über `get_ad`
(`view: "full"`) verifiziert werden.

### Was auf Stufe 1 tatsächlich kam (Qualitätsmaßstab)

Treffer, die unserem Modell entsprechen:
- `norveda.shop/nv/gummies/v1/seite` – Potenz, Page "Mann Gesundheit" mit
  **33 Likes**, 126.107 Reach, 202 aktive Unique Ads. Lehrbuchfall.
- `magengesund.de/sodbrennen-weg-mg` – Sodbrennen, 34.300 Reach, 2+1 gratis.
- `gesundheitspiegel.ch/fettverbrennung` – Fake-Magazin, Fettverbrennung,
  Page "SabineVogler.de" mit 69 Likes.

Treffer, die der Prüfer aussortieren muss:
- `tryasuno.com/lander/female-up` – Tanning Gummies. **Haben wir schon**
  (TanLux FI, TanLuxa NLBE). Zeigt, warum die Dedupe-Prüfung Pflicht ist.
- `rootscosmetics.nl/products/...` – Zahnpasta-Marke, Produktseite ohne
  Advertorial. Kein Funnelaufbau, raus.
- `zachtethee.nl/products/...` – Tee, Produktseite, kein Painpoint.
- `solovea.com/` – Landingpage ist die nackte Startseite, Ad-Text ist
  "Give a like and comment". Kein Funnel, raus.

## Rezept B – Weitere Ads zu einem bestehenden Produkt

Alter ist egal, nur Reach zählt. Zwei Wege:

**B1 – über die Nische/den Angle**
```json
{
  "filters": [
    {"field":"reach","op":"range","min":{"value":10000,"inclusive":true}},
    {"field":"adText","op":"contains","values":["<2 bis 5 Angle-Begriffe des Produkts>"]},
    {"field":"country","op":"in","values":["<Quellmärkte>"]},
    {"field":"pageLikes","op":"range","max":{"value":10000,"inclusive":true}}
  ],
  "sortBy": "audience_reach",
  "sortDirection": "desc",
  "onePer": "page",
  "limit": 25
}
```
Kein Datumsfilter. Wenn nichts Aktuelles kommt, ist eine Ad von vor einem Jahr
in Ordnung. Je höher der Reach, desto besser.

**B2 – über die Competitor-Page des Produkts**
`search_ads` mit `pageId` der Quell-Page aus dem Funnel Sheet, `sortBy`
`audience_reach`, kein Datumsfilter. Liefert alle Creatives dieses Advertisers.
Dazu `get_page_ad_history` für den Verlauf.

## Rezept C – Saison-Rückblick (vor genau einem Jahr)

Inaktive Ads sind hier erlaubt und erwartet. **Kein** `lastSeen`-Filter, **kein**
`performance`-Filter.
```json
{
  "filters": [
    {"field":"technology","op":"in","values":["funnelish"]},
    {"field":"reach","op":"range","min":{"value":10000,"inclusive":true}},
    {"field":"created","op":"after","date":"2025-10-25"},
    {"field":"created","op":"before","date":"2026-01-10"},
    {"field":"pageLikes","op":"range","max":{"value":10000,"inclusive":true}},
    {"field":"pageFollowers","op":"range","max":{"value":5000,"inclusive":true}},
    {"field":"country","op":"in","values":["DE","AT","CH","FR","NL","BE","ES","PT","NO","SE","FI","DK","IT","PL"]},
    {"field":"adText","op":"contains","values":["<KEYWORDS DER SPRACHE>"]}
  ],
  "sortBy": "audience_reach",
  "sortDirection": "desc",
  "onePer": "website",
  "limit": 20
}
```
Beide `created`-Filter stehen gleichzeitig drin, Filter werden mit UND verknüpft.
Für andere Saisons nur die beiden Datumsgrenzen verschieben.

## Nachprüfung pro Kandidat (immer)

1. `get_ad` mit `view: "full"` für die vollständige Copy, alle Medien und die
   erkannten Website-Technologien.
2. `search_ads` mit `pageId` des Kandidaten, `sortBy: "audience_reach"`:
   **zählen, wie viele Ads über 10.000 Reach** liegen. Unter 3 ist ein Minus.
3. `get_page` für Likes, Follower, Page-Erstelldatum, Anzahl Unique Ads.
4. `get_ad_reach_history` / `get_page_reach_history` für die Kurve: steigt der
   Reach noch oder ist es ausgelaufen.
5. Landingpage selbst öffnen (WebFetch oder `web-fetch`-Agent) und den Aufbau
   feststellen: Advertorial mit Text, Lander mit Text, oder direkte Sales-Page.

## Kosten
`search_ads` und `search_pages` kosten Credits pro Ergebnis, `get_account`,
Collections und Presets sind frei. Am 07.12.2026 waren 181.453 Credits übrig.
Vor mehr als 100 gelesenen Ads in einem Auftrag kurz Bescheid geben.
