# AfterLib-Suchrezepte für die J9-Produktsuche

Alle Rezepte am 07.12.2026 gegen die echte AfterLib-API getestet. Account: Plan
pro, Rechte `library:read`, `collections:write`, `history:access`.

## KORREKTUR vom 07.12.2026, gilt vor allem anderen

Jeannine hat gesagt: "du kannst bei afterlib den filter auf funnelish setzen und
er funktioniert. funnelish ist pflicht, weil gibt es unendlich." Sie hatte recht
und dieses Rezept hatte den Fehler.

**Der Funnelish-Filter funktioniert über alle EU-Märkte.** Selbst gemessen:
`technology funnelish` + 14 EU-Länder + `reach ≥ 10000` + `created` 21 Tage +
`onePer website`, sortiert nach `audience_reach`, **ohne Keywordfilter**:
25 Treffer in einem Durchgang, `hasMore: true`, verteilt über IT, DE, AT, CH,
NL, BE, ES, FR und SE. Darunter lauter Treffer, die alle fünf Sprachsucher
verpasst haben, zum Beispiel:

| Treffer | Markt | Reach | Page |
|---|---|---|---|
| `shop.dasgesundheitsblatt.com/zenso-q/lander` | DE, AT, CH | 43.017, +39.348 in 7 Tagen | "Der Gesundheitsbote", 25 Likes |
| `offer.vitalexperte.com/inhalemax-german-uk/` | DE, AT, CH | 60.065, +31.295 | "Vitalzeit Magazin", 29 Likes |
| `glow-elle.com/MicroPulse/advertorial` | NL, BE | 47.987, Image-Ad | "Claudia Snijder", 28 Likes |
| `meloina.com/SlemFri` | SE | 40.544, +19.382 | "Nordisk Hälsa", 74 Likes |
| `mooinatuurlijk.com/se/.../adv` | SE | 45.700, +20.069 | "Dr. Parker", 39 Likes |
| `de.xn--glna-1ra.com/DermFrost/a2/deg` | DE, AT | 64.715, +24.525 | "Lena Hoffmann", 7 Likes |
| `luganoworld.com/heatglove/lander` | NL, BE | 58.064, Image-Ad | "Michael Rodriguez", 9 Likes |

**Der Fehler war der Keywordfilter.** Funnelish allein liefert reichlich.
Funnelish **zusammen mit** einer Keywordliste lief außerhalb DE leer, und ich
habe daraus falsch geschlossen, Funnelish werde außerhalb DE nicht erkannt.
Jeder Satz in dieser Datei, der das behauptet, ist damit widerlegt.

**Darum gilt ab jetzt:**
1. `technology: funnelish` ist **Pflicht** und steht in jedem Durchgang.
2. **Kein Keywordfilter im Hauptdurchgang.** Sortieren nach `audience_reach`,
   dann die Nische von Hand aussortieren. Das ist Rezept A1 unten.
3. Die Keywordlisten bleiben als **Zusatzdurchgang** nützlich, wenn eine
   bestimmte Nische gesucht wird. Nie als Hauptweg.
4. Die Eskalationsleiter ist damit fast überflüssig. `technology` wird auf
   keiner Stufe mehr weggelassen.

Jeannine hat außerdem gesagt, dass **in der URL kein "funnelish" steht**, der
Filter es aber voraussetzt. Also nie versuchen, Funnelish an der URL abzulesen.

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
  **Zwei Fallen, gemessen am 07.12.2026:**
  1. Der Filter matcht auch **UTM-Parameter**, nicht nur den Pfad. `pullpy.nl`
     kam durch den Pfadfilter, obwohl die URL `/products/...` ist, weil das Wort
     "LANDER" in `utm_campaign` stand. Der Filter taugt also nicht als Beweis
     für den Funnelaufbau, nur als Vorauswahl. Den Aufbau immer selbst auf der
     Seite feststellen.
  2. Die Pfadkonvention ist pro Markt verschieden. **NL-Advertorials liegen
     unter `/pages/<sprechender-slug>`**, etwa
     `/pages/9-redenen-waarom-nederland-massaal-naar-deze-neusstrips-grijpt`
     oder `/pages/eyelifted`. Mit der reinen `/adv`-Liste fand Stufe 5 nur
     2 von mindestens 6 echten Advertorials.
- **Ohne Keyword-Filter kommt KEIN Müll, solange der `technology`-Filter steht.**
  Gemessen am 07.12.2026: mit `funnelish` + 10k Reach + Brand-Filter ist das
  Ergebnis auch ohne Keywords sauber **und vollständiger**. Erst wenn auf
  Stufe 5 `technology` wegfällt, kommt der Müll (Taschen, Pfannen, Gartenhaus,
  Vogelfutter). Regel: **mit `technology`-Filter zusätzlich einen Durchgang
  ohne Keywords fahren, ohne `technology`-Filter ist der Keywordfilter Pflicht.**
- `format` kennt neben `image` und `video` auch **`dco`** und `carousel`. Ein
  Filter auf `["image"]` allein schneidet `dco` weg, und darunter lagen im Test
  echte Treffer (gesundheitspiegel.ch, marien-apotheken.de, hauchklar.de).
  Darum immer `["image","dco","carousel"]`.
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

Alle Sprachgruppen abarbeiten, nie nur eine:
**DE, FR, NL, SV, FI, NO, DA, ES/PT, IT, PL.**
Pro Sprache **drei Durchgänge**, weil ein Filter nur 20 Terme hält:
Liste 1 (Diagnosen), Liste 2 (weitere Diagnosen), Liste 3 (Schmerz- und
Symptombegriffe, siehe unten). Nie mehrere Listen in einen Filter mischen.

**DE (DE, AT, CH)** – Liste 1
Hämorrhoiden, Prostata, Tinnitus, Blutzucker, Gelenke, Kollagen, Haarausfall,
Nagelpilz, Krampfadern, Darm, Wechseljahre, Cholesterin, Schnarchen, Zahnfleisch,
Augenlider, Falten, Durchblutung, Potenz, Abnehmen, Sodbrennen

**DE (DE, AT, CH)** – Liste 2, zweiter Durchgang
Reflux, Mundgeruch, Wassereinlagerungen, Blasen, Räuspern, Lymphe, Cortisol,
Stoffwechsel, Blähungen, Verstopfung, Rückenschmerzen, Knieschmerzen,
Schlafstörungen, Trockene Augen, Rosacea, Schuppenflechte, Libido,
Beckenboden, Fußpilz, Hallux

Gemessen am 07.12.2026: mit Liste 1 allein wären **4 von 6 DE-Kandidaten nicht
gefunden worden** (Sodbrennen, Reflux, Mundgeruch, Wassereinlagerungen, Blasen
fehlten). 20 Terme sind das Maximum pro Filter, darum zwei Listen und zwei
Durchgänge pro Sprache.

**FR (FR, BE, CH)**
hémorroïdes, prostate, acouphènes, glycémie, articulations, collagène,
chute de cheveux, mycose, varices, intestin, ménopause, cholestérol,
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

### Schmerz- und Symptombegriffe, Liste 3 pro Sprache

Zweimal unabhängig belegt am 07.12.2026: die Listen oben nennen Körperteile und
Diagnosen, aber **nicht die Worte, mit denen die Ads werben**. Dadurch gingen
die stärksten Treffer durch. DE fand `norveda` nur über "Durchblutung" und
verlor vier Kandidaten; IT verlor `Rotafix` (271.639 Reach), weil die Liste
"articolazioni" kennt, aber nicht "dolore alla spalla". Darum ist dies ein
**dritter Pflichtdurchgang pro Sprache.**

**DE:** Schmerzen, Schulterschmerzen, Rückenschmerzen, Knieschmerzen,
Nackenschmerzen, Gelenkschmerzen, Schwellung, Entzündung, Steifheit, Verspannung

**FR:** douleur, douleur à l'épaule, mal de dos, douleur au genou,
douleur cervicale, douleurs articulaires, gonflement, inflammation, raideur,
tension

**NL:** pijn, schouderpijn, rugpijn, kniepijn, nekpijn, gewrichtspijn,
zwelling, ontsteking, stijfheid, spanning

**IT:** dolore, dolore alla spalla, mal di schiena, dolore al ginocchio,
dolore cervicale, dolore articolare, gonfiore, infiammazione, rigidità, tensione

**ES:** dolor, dolor de hombro, dolor de espalda, dolor de rodilla,
dolor cervical, dolor articular, hinchazón, inflamación, rigidez, tensión

**SV:** smärta, axelsmärta, ryggsmärta, knäsmärta, nacksmärta, ledsmärta,
svullnad, inflammation, stelhet, spänning

**FI:** kipu, hartiakipu, selkäkipu, polvikipu, niskakipu, nivelkipu,
turvotus, tulehdus, jäykkyys, jännitys

**NO:** smerte, skuldersmerter, ryggsmerter, knesmerter, nakkesmerter,
leddsmerter, hevelse, betennelse, stivhet, spenning

**DA:** smerte, skuldersmerter, rygsmerter, knæsmerter, nakkesmerter,
ledsmerter, hævelse, betændelse, stivhed, spænding

**PL:** ból, ból barku, ból pleców, ból kolana, ból szyi, ból stawów,
obrzęk, stan zapalny, sztywność, napięcie

**Saisonal/Gadget (sprachübergreifend, Dezember)**
Verwende die Marktsprache: Thermo, Wärme, kalte Füße, Rücken, Nacken,
Haltung, Schnarchen, trockene Haut, Heizkosten, Geschenk.
Gadgets nur mit Painpoint-Begriff kombinieren, nie allein.

## Rezept A1: der Hauptdurchgang für Modus `neu`

Ein Aufruf deckt alle EU-Märkte ab. **Kein Keywordfilter.**

```json
{
  "filters": [
    { "field": "technology", "op": "in", "values": ["funnelish"] },
    { "field": "country", "op": "in",
      "values": ["DE","AT","CH","FR","BE","NL","SE","FI","NO","DK","IT","ES","PT","PL"] },
    { "field": "reach", "op": "range", "min": { "value": 10000, "inclusive": true } },
    { "field": "created", "op": "within", "days": 21 }
  ],
  "onePer": "website",
  "sortBy": "audience_reach",
  "limit": 25
}
```

Dann mit `nextCursor` weiterblättern, solange `hasMore` true ist und das
Leselimit von 100 Ads es zulässt.

**Bewusst NICHT im Filter, jeweils mit Grund:**

| Weggelassen | Warum |
|---|---|
| Keywordfilter | Der Fehler, der diese Datei lange falsch gemacht hat. Siehe Korrektur am Anfang |
| `pageLikes` | Kostet Treffer. Brands fliegen beim Durchsehen und im Prüfer raus. Als **zweiter** Durchgang mit `pageLikes ≤ 10000` sinnvoll, nie als einziger |
| `format` | `image` und `video` übersehen `dco`, darunter liegen echte Treffer. Format erst beim Durchsehen bewerten |
| `lastSeen` | `created` 21 Tage reicht. `active` steht im Ergebnis, und pro Kandidat wird ohnehin `get_page_ad_history` geprüft |
| `performance` | Harte Filter drücken die erreichbare `performance`. Nur sortieren, nie filtern |

**Danach von Hand aussortieren**, bevor ein Kandidat in den Bericht kommt:
Tierbedarf, Auto, Werkzeug, Mode, Deko, Spielzeug, Parfum, Möbel, Garten,
Dienstleistungen und Abos. Dann bleibt die Gesundheits- und Beauty-Nische plus
Gadgets mit Painpoint übrig.

### Zusatzdurchgänge, wenn A1 nicht genug liefert

In dieser Reihenfolge, **`technology: funnelish` bleibt immer stehen**:

| Stufe | Änderung |
|---|---|
| 1 | A1 unverändert, alle Seiten durchblättern |
| 2 | `pageLikes ≤ 10000` ergänzen, um die Liste auf unser Modell zu verengen |
| 3 | `created` auf 45 Tage |
| 4 | Keywordliste der Zielsprache ergänzen, wenn eine **bestimmte** Nische gesucht wird |
| 5 | Rezept D, über `pageName`-Muster statt über Ads |

Nie anfassen: das 10k-Reach-Minimum, die EU-Märkte und `technology: funnelish`.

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
