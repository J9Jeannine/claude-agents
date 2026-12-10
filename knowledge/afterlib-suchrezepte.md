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
**DE, FR, NL, SV, FI, NO, DA, ES, PT, IT, PL.**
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

**ES (ES)**
hemorroides, próstata, tinnitus, azúcar en sangre, articulaciones, colágeno,
caída del cabello, hongos en las uñas, varices, intestino, menopausia,
colesterol, ronquidos, encías, párpados, arrugas, cortisol, circulación,
potencia, adelgazar

**PT (PT)** – am 07.12.2026 ergänzt, vorher stand hier nur Spanisch unter dem
Etikett "ES/PT", Portugiesisch hatte also faktisch keine Liste
hemorroidas, próstata, zumbido no ouvido, açúcar no sangue, articulações,
colagénio, queda de cabelo, micose nas unhas, varizes, intestino, menopausa,
colesterol, ronco, gengivas, pálpebras, rugas, cortisol, circulação,
potência, emagrecer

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

**Der Hauptdurchgang läuft über `language`, nicht über `country`. Pro Sprache
ein eigener Aufruf. Kein Keywordfilter, kein `reach`-Filter.**

```json
{
  "filters": [
    { "field": "technology", "op": "in", "values": ["funnelish"] },
    { "field": "language", "op": "in", "values": ["deu"] },
    { "field": "created", "op": "within", "days": 21 }
  ],
  "onePer": "website",
  "sortBy": "audience_reach",
  "limit": 25
}
```

Gemessen am 07.12.2026: dieser Aufruf liefert für `deu` **25 Treffer mit
`hasMore: true`**, alle deutschsprachig. Derselbe Aufruf über `country` liefert
fast nur englische EU-Ads, weil die das Land im Feld `countries` mitführen.
Sprachcodes: deu, fra, nld, swe, fin, nor, dan, ita, spa, por, pol.
`country` und `language` nie zusammen in einem Filter.

Den Reach liest du aus dem Ergebnis und sortierst von Hand, statt ihn
wegzufiltern. Das war der zweite Fehler: in DK schnitt `reach ≥ 10000` fünf von
sechs dänischen Funneln weg, in NO alle, weil `euReach` dort `null` ist.

Der Länder-Aufruf bleibt als Ergänzung, für Ads mit falsch erkannter Sprache:

Jeannine am 07.12.2026, nachdem ich genau diesen Fehler gemacht hatte:
"mache jede sprache einzeln, es führt zu besseren ergebnissen".
Das ist die Regel, nicht eine Empfehlung.

```json
{
  "filters": [
    { "field": "technology", "op": "in", "values": ["funnelish"] },
    { "field": "country", "op": "in", "values": ["<GENAU EIN LAND>"] },
    { "field": "reach", "op": "range", "min": { "value": 10000, "inclusive": true } },
    { "field": "created", "op": "within", "days": 21 }
  ],
  "onePer": "website",
  "sortBy": "audience_reach",
  "limit": 50
}
```

Diesen Aufruf einmal pro Land absetzen, für jedes dieser 14 Länder:
`DE, AT, CH, FR, BE, NL, SE, FI, NO, DK, IT, ES, PT, PL`.
Pro Land mit `nextCursor` weiterblättern, solange `hasMore` true ist.

**Warum pro Land, gemessen am 07.12.2026:**

`sortBy: audience_reach` sortiert global. Packt man alle 14 Länder in einen
Aufruf, stehen oben nur noch EU-weite englische Ads mit sechsstelligem Reach,
und die lokalen Funnel der kleinen Märkte fallen aus den ersten Seiten.
Derselbe Filter, nur mit `country: ["DK"]` allein, liefert sofort
`orviene.com/cervaris-dk/advertorial`, dänischer Fibromyalgie-Advertorial,
Image-Ad, 10.986 Reach, Page "Noel Briggs" mit 36 Likes. Im 14-Länder-Lauf
tauchte der über zwei Ergebnisseiten nicht auf. Mit `country: ["FI"]` allein
kommt `journal.bedground.com/fi` mit finnischem Text, 11.120 Reach.

**Zweite Messung pro Land, immer dazu:** derselbe Aufruf **ohne** den
`reach`-Filter. `euReach` ist EU-kumuliert. Ein rein finnisches oder dänisches
Ad braucht viel länger bis 10.000 als ein Ad, das in 20 Ländern läuft. In
kleinen Märkten liegen gute Funnel deshalb unter der Grenze, obwohl sie im
eigenen Markt stark laufen. Beide Zahlen berichten: Treffer mit Grenze und
Treffer ohne Grenze.

**Dritte Messung pro Land:** `search_pages` mit `technology: funnelish` und dem
einen Land. Ads und Pages sind zwei getrennte Bestände, ein Betreiber kann über
Pages auffindbar sein, dessen Ads der Reach-Filter wegschneidet.

**Sprache prüfen, nicht Land:** Das Feld `countries` einer Ad listet alle
Länder, in denen sie läuft. Eine englische EU-weite Ad hat FI, DK, PT und PL
mit drin, ist aber kein lokaler Funnel. Entscheidend ist die Sprache in
`advertiserContent.body`. Nur Ads in der Landessprache zählen als Treffer für
diesen Markt.

### Messung D: der Sprachtest, bevor du einen Markt leer meldest

Der Länderfilter beantwortet nicht, ob es in einer Sprache überhaupt
Funnelish-Funnel gibt, weil jede EU-weite englische Ad das Land mitführt.
Dafür gibt es einen harten Test, **ohne Datums- und ohne Reach-Grenze**:

```json
{
  "filters": [
    { "field": "technology", "op": "in", "values": ["funnelish"] },
    { "field": "language", "op": "in", "values": ["<ein Sprachcode>"] }
  ],
  "onePer": "website",
  "sortBy": "audience_reach",
  "limit": 20
}
```

`country` und `language` **nicht** zusammen in einen Filter, das sagt AfterLib
selbst. Der Sprachtest läuft allein.

Kommt hier 0 heraus, gibt es in dieser Sprache keinen Funnelish-Bestand, und
zwar unabhängig von Alter und Reach. Erst dann darf im Bericht "nichts
gefunden" für diese Sprache stehen, und immer mit dieser Zahl daneben.
Kommt mehr als 0 heraus, war der eigene Filter zu eng, und du suchst weiter.

**Gemessen am 07.12.2026, Polnisch:** `funnelish` + `language: ["pol"]`, keine
weiteren Filter: **0 Treffer**, `hasMore` false. Der Einzelland-Aufruf für PL
liefert 13 Ads in 21 Tagen, alle englisch, alle EU-weit, davon 3 über 10.000
Reach. Polnisch hat also derzeit keinen eigenen Funnelish-Bestand. PL lohnt als
eigener Suchlauf nicht, solange sich das nicht ändert.

**Vorsicht bei `search_pages`:** Die Page-Suche kennt keine Sprache, nur
Länder. 50 Funnelish-Pages mit PL-Reichweite heißt nicht 50 polnische
Betreiber, die Spitze davon waren Dachbrands wie Hume Health und Glov Beauty.
Eine Page-Zahl ist kein Beleg für einen Sprachmarkt.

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
| 1 | A1 pro Land, alle Seiten durchblättern |
| 2 | `reach`-Filter weglassen und von Hand nach Reach sortiert durchsehen. Für FI, NO, DK, PT, PL ist das kein Zusatzdurchgang, sondern Pflicht |
| 3 | `pageLikes ≤ 10000` ergänzen, um die Liste auf unser Modell zu verengen |
| 4 | `created` auf 45 Tage |
| 5 | Keywordliste der Zielsprache ergänzen, wenn eine **bestimmte** Nische gesucht wird |
| 6 | Rezept D, über `pageName`-Muster statt über Ads |

Nie anfassen: `technology: funnelish`, und dass jedes Land seinen eigenen
Aufruf bekommt.

Das 10k-Minimum darf in kleinen Märkten fallen, weil `euReach` EU-kumuliert
ist. Dann aber im Bericht die Zahl nennen und als unter Kriterium markieren,
damit Jeannine es selbst abwägen kann. Nie stillschweigend senken.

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

---

# Pflichtschritte pro Kandidat

Diese vier Abschnitte sind am 07.12.2026 zweimal verloren gegangen, weil ich
beim Umschreiben der Datei Zeilen herausgeschnitten und nicht nachgesehen habe.
Sie stehen jetzt am Ende, wo kein Umschreiben des Rezeptteils sie mehr trifft.
**Alle vier sind Pflicht, nicht optional.**

## P1. Die Hauptdomain öffnen, zuerst und vor allen AfterLib-Zählungen

Die Advertorial-Domain sieht **immer** wie ein Ein-Produkt-Funnel aus, das ist
ihr Zweck. Die Brand steht auf der Domain im Checkout und im Footer.

Belegte Fälle vom 07.12.2026:

| Funnel sah aus wie | Dahinter stand |
|---|---|
| `shop.rotafixitalia.com`, ein Produkt, Funnelish | `rotafixitalia.com`, drei eingetragene Marken |
| `gesundheitspiegel.ch`, Advertorial mit Fake-Persona | `sandhya-natural.com`, acht SKUs, Abo, Apotheken-Vertrieb, vier Sprachen |
| `magengesund.de`, Advertorial mit Quellenliste | `vedanaturals.de`, 17 SKUs, Journal, Dosha-Test |
| `de.xn--glna-1ra.com/DermFrost` | `xn--glna-1ra.com`, Marke Glüna mit fünf ™-SKUs bis 99,95 €, Katalogmenü, Über uns |
| `meloina.com/SlemFri` | `norloina.com`, 17 SKUs, Menüpunkt "Sortiment" |

**Diesen Schritt zuerst machen, nicht zuletzt.** Ein Seitenabruf ist kostenlos,
eine produktbezogene Ad-Zählung kostet sechs Reads. Bei Glüna und Norloina
hätte das je sechs Reads gespart. Gemessen: der Lauf vom 07.12.2026 brauchte
94 von 100 erlaubten Reads, weil er die Brands zu spät erkannt hat.

Vorgehen: `/collections/all` der Checkout-Domain öffnen und das Sortiment
wirklich zählen. Zwei Sucher haben "2 SKUs" gemeldet, wo 15 und 20 standen.

## P2. Ads über 10k pro PRODUKT zählen, nicht pro Page

`search_ads` mit `pageId`, **ohne** `onePer`, dann die Treffer nach
Landingpage-URL dem Kandidaten zuordnen und nur die zählen. Richtwert sind
3 Ads über 10k **für dieses Produkt**.

Dreimal am 07.12.2026 schiefgegangen. Der krasseste Fall: eine Page zeigte
sechs Ads über 10k, davon gehörte **eine** zum Kandidaten, die übrigen zu einem
Unkrautvernichter, einem Sexspielzeug und einem dritten Produkt. Ein anderer
Fall: 38 aktive Unique Ads auf der Page, aber nur 2 Ads über 10k auf dem
Produkt.

## P3. Das Video selbst ansehen

Bis zum 07.12.2026 schrieb jeder Sucher "Text/Sprache noch zu prüfen" und
niemand sah nach. Es geht, mit Bordmitteln:

1. `assetId` aus `get_ad` mit `view: "full"` holen.
2. `mcp__AfterLib__create_ad_media_download` damit aufrufen. Der Link gilt zwei
   Minuten, also sofort herunterladen.
3. `ffmpeg` und `ffprobe` sind installiert. Kontaktbogen aus neun Frames:
   `ffmpeg -i <datei> -vf "fps=1/N,scale=360:-1,tile=3x3" out.png`, wobei N die
   Videolänge geteilt durch 9 ist. Dann das PNG ansehen. Eingebrannter Text
   wird darauf zuverlässig sichtbar.
4. Tonspur: `ffmpeg -i <datei> -af volumedetect -f null -`, dann auf
   `mean_volume` und `max_volume` sehen. Kein Audiostream heißt kein Voiceover.

**Maßstab aus den bisherigen Messungen: kein einziges geprüftes Video war
sprachneutral.** Fünf von sechs NL-Creatives trugen schon im ersten Frame
niederländischen Text. Drei IT- und ES-Videos hatten durchgehend eingebrannte
Untertitel im Wort-für-Wort-Highlight-Stil, eines war ein Mini-Drama mit
sprechenden Schauspielern und damit nicht einmal nachvertonbar. Auch ein Video
mit sprachneutralem Bildmaterial, etwa 3D-Medizinanimation, ist durch seine
Untertitelspur marktgebunden.

Praktische Folge: **wir übernehmen den Funnel, nicht das Creative.** Ein Video
ohne Text ist der Ausnahmefall. Nicht abspielbar heißt "nicht prüfbar", nie
raten.

## P4. `get_page_ad_history` aufrufen

Der kumulierte euReach **sinkt nie**. Eine abgeschaltete Page sieht darüber
weiter gut aus. Belegte Fälle vom 07.12.2026:

| Page | Verlauf aktiver Ads | euReach sah aus wie |
|---|---|---|
| Rotafix Ufficiale | 103 am 03.12., 51 am 04.12., 1 am 06.12. | 892.902, "steigend" |
| Michael Rodriguez (HeatGlove) | 31 am 30.11., 14 am 01.12., 0 ab 03.12. | 58.064, unauffällig |
| Der Gesundheitsbote | 63 am 05.12., 22 am 06.12. | 43.017 mit +39.348 in 7 Tagen |

Also: bei jedem Kandidaten die Zahl der aktiven Ads über die letzten Tage
ansehen, nicht nur `active` der einen Ad.

## P5. Kurvenaussagen müssen die Ebene nennen

`euReachChange7d` ist die **Ad**. `get_page_reach_history` ist die **Page**.
Dreimal am 07.12.2026 verwechselt: ein Sucher meldete "Kurve flach", während
die Page um 441.272 in elf Tagen wuchs und nur die eine Ad ausgelaufen war.

Dazu: `websiteVisits` trägt `websiteVisitsMonth: 2026-10-01`. Der Wert ist aus
Oktober und sagt zu einer Novemberkampagne nichts. Nur mit Monat nennen.

---

# Rezept D: über Page-Namen suchen statt über Ad-Texte

Zusatzweg, wenn A1 eine Sprache nicht abdeckt. Im FR-Lauf vom 07.12.2026 kamen
drei von fünf Kandidaten **ausschließlich** so, weil ihre Advertorials unter
`/products/<artikel-slug>` lagen und die Ad-Texte keinen Suchbegriff enthielten.

Der Gedanke: wir suchen nicht das Produkt, sondern **die Fake-Magazin-Page**,
also unser stärkstes Kein-Brand-Signal.

Schritt 1, `search_pages`:

```json
{
  "pageName": "<Muster, siehe unten>",
  "likes": { "max": 10000 },
  "followers": { "max": 5000 },
  "ads": { "min": 3 },
  "reach": { "min": 10000 }
}
```

Schritt 2: pro gefundener Page `search_ads` mit `pageId` und
`technology funnelish`, dann P1 bis P5.

**Muster FR, gemessen:** santé, magazine, journal, docteur, bien-être, forme,
vital, naturel, conseils, institut, laboratoire, actu, info, quotidien

**Muster der anderen Sprachen, abgeleitet, beim ersten Einsatz prüfen:**

| Sprache | Muster |
|---|---|
| DE | gesundheit, magazin, journal, report, portal, ratgeber, institut, labor, aktuell, info, blatt, bote, leben |
| NL | gezond, magazine, journaal, gids, instituut, nieuws, info, leven, tips |
| IT | salute, magazine, giornale, guida, istituto, notizie, info, benessere, vita |
| ES | salud, revista, diario, guía, instituto, noticias, info, bienestar, vida |
| SV | hälsa, magasin, journal, guide, institut, nyheter, info, liv, nordisk |
| FI | terveys, lehti, journaali, opas, instituutti, uutiset, info, elämä |
| NO | helse, magasin, journal, guide, institutt, nyheter, info, liv |
| DA | sundhed, magasin, journal, guide, institut, nyheder, info, liv |
| PL | zdrowie, magazyn, dziennik, poradnik, instytut, wiadomości, info, życie |

**Vorsicht:** dieser Filter findet auch Betreiber, die eine echte Markenfassade
hinter einem Magazinnamen verstecken. Die drei so gefundenen FR-Kandidaten
waren genau die drei mit Trustpilot-Historie, Presselogos und namentlichen
Ärzten. Kandidaten aus Rezept D brauchen P1 besonders gründlich.

---

# Betreibernetzwerke erkennen, und warum sie ein gutes Zeichen sind

Am 07.12.2026 gefunden: die Pages "Der Gesundheitsbote" und "Vitalzeit Magazin"
bespielen laut `get_page` `websites` **dieselben fünf Domains**
(`vitalexperte.com`, `shop.dasgesundheitsblatt.com`, `novyqentra.com`,
`shop.freudecare.com`, `offer.vitalexperte.com`). Das ist ein Betreiber mit
mehreren Fake-Magazin-Personas, also genau unser eigenes Modell.

**Nicht mit einer Brand verwechseln.** Der Unterschied:

| Betreibernetzwerk, für uns gut | Dachmarke, für uns Nein |
|---|---|
| Mehrere Personas, mehrere Domains, pro Produkt ein eigener Funnel | Eine Marke, ein Shop, viele SKUs darunter |
| Kein Shopmenü, keine Kategorien, kein "Über uns" | Kategorienavigation, "Über uns", Abo, Blog |
| Jedes Produkt mit eigenem ™ auf eigener Landingpage | Produkte als Sortiment einer Marke gelistet |
| Beispiel: `eldito.com` mit sieben ™-Funnels ohne Katalog | Beispiel: `xn--glna-1ra.com` mit fünf Glüna™-SKUs im Katalog |

Beide Muster sehen in AfterLib gleich aus. Entschieden wird es über P1: hat die
Checkout-Domain einen Katalog, ist es eine Marke.

Also `get_page` `websites` bei jedem Kandidaten ansehen. Mehrere Domains bei
wenigen Likes sprechen **für** uns, nicht gegen uns.

---

# WIDERLEGT: die angebliche Lücke bei FI, NO, DK, PT, PL

Ich hatte hier notiert, A1 liefere keine finnischen, norwegischen, dänischen,
portugiesischen und polnischen Ads. Jeannine hat widersprochen, und sie hatte
recht. Die Länder fehlten nicht im Bestand, sie fehlten im Ergebnis, weil alle
14 Länder in einem Aufruf standen und die Reach-Sortierung global greift.
Ein Aufruf pro Land holt sie sofort. Die Regel steht jetzt in Rezept A1.

Lehre für jeden künftigen Durchgang: wenn ein Markt nichts liefert, ist zuerst
die Filterkombination verdächtig, nicht der Markt. Erst messen, dann behaupten.
Das ist derselbe Fehler wie vorher beim Keywordfilter.

# Zwei Fallen bei Keyworddurchgängen, am 07.12.2026 gemessen

**`adText contains` ignoriert Akzente und matcht quer über Sprachen.**
Ein PT-Keyworddurchgang mit 20 portugiesischen Termen lieferte 20 Treffer,
davon keinen einzigen portugiesischen: "próstata" matchte dänisch "prostata",
schwedisch "prostatan" und deutsch "Prostata". Ein Keyworddurchgang ist damit
**kein Beleg** dafür, dass die Treffer in der gesuchten Sprache sind. Immer am
`advertiserContent.body` nachprüfen, bevor ein Treffer als Ad dieser Sprache in
den Bericht geht.

**`advertiserContent.body` ist in der Suchvorschau fast immer
`bodyTruncated: true`.** Für die Sprachfeststellung reicht der Anfang in der
Regel, aber wenn alles an einem Kandidaten hängt, mit `get_ad` view full
nachladen.

# Messungen pro Sprache, Stand 07.12.2026

Jeweils `technology: funnelish`, ein Land oder eine Sprache pro Aufruf,
`onePer: website`, `sortBy: audience_reach`.

| Sprache | Ads in 21 Tagen, Land allein, ohne Reach-Grenze | davon über 10k | davon in der Landessprache | Sprachtest ohne Datums- und Reach-Grenze |
|---|---|---|---|---|
| PL | 13, hasMore false | 3 | **0** | **0 Treffer** |
| PT | 21, hasMore false | 8 | **0** | 0 in 21 Tagen; ohne Datumsgrenze 25, davon 18 eine einzige inaktive Boxhero-Kampagne von 03/2024, eine brasilianische, Rest falsch erkannt |

Für PL und PT gibt es also derzeit keinen Competitor-Funnel in der Landessprache
zum Abschauen. Das ist eine Aussage über den AfterLib-Bestand, nicht über die
Märkte selbst. Beide Sprachen lohnen keinen eigenen Suchlauf, solange sich das
nicht ändert.

Nebenbefund PT, als Hypothese: Portugal wird von den beobachteten Betreibern
nicht als eigener Sprachmarkt bespielt, sondern läuft als Restmarkt in breiten
englischen Ländersets mit. Dasselbe Bild gilt für PL.

Rezept D mit PT-Mustern (saúde, revista, jornal, bem-estar, notícias, vida
saudável, guia, instituto, portugal, mulher) fand nur zwei Pages, "Guia Vavanto"
und "Revista Belleza Latina", beide mit 0 aktiven Ads. Es gibt also auch keine
portugiesische Fake-Magazin-Persona als Hintertür.

# Betreibernetzwerk oder Dachbrand, der Test ist der SKU-Name

Am 07.12.2026 am deutschen Markt geschärft. Bis dahin stand in dieser Datei
"Katalog auf der Hauptdomain = Brand". Das ist zu grob und hätte die zwei
besten deutschen Funnel des Tages weggeworfen.

**Der richtige Test: teilen die SKUs einen Markennamen oder hat jede ihren
eigenen?**

| Dachbrand, Nein | Betreibernetzwerk, unser Modell |
|---|---|
| `xn--glna-1ra.com`: fünf SKUs, alle heißen **Glüna™** | `vitalexperte.com`: 222 SKUs, jede mit eigenem Namen, Microvia™, Lunovia™, InhaleMax™, Prostavia™, quer durch alle Nischen |
| `komforten.se`: 7 SKUs, alle **Komforten**, plus Kategoriemenü und "Om oss" | `dasgesundheitsblatt.com`: 20 SKUs, Eluvia™, Scalpira™, HearEase™, Cervira™, keine zwei gleich |
| Eine Marke mit Produktlinie, Markenbekanntheit, oft Abo oder Apothekenvertrieb | Ein Dropshipper, der pro Produkt einen eigenen ™-Namen und einen eigenen Advertorial-Funnel baut |

Ein Dropshipper mit 222 erfundenen Einzelnamen ist keine Brand, sondern genau
das, was J9 selbst macht. Niemand kauft "Vitalexperte", gekauft wird InhaleMax™
über ein Advertorial. Der Katalog ist nur das Backend.

**Zusatzprüfung, die jetzt dazugehört:** `https://<domain>/products.json?limit=250`
gibt bei Shopify-Shops die Produktliste mit Preisen in einem Aufruf. Damit sind
SKU-Zahl, Namen und Preisband in zehn Sekunden belegt, statt Kategorieseiten zu
zählen.

**Belegtes Betreibernetzwerk DE, am 07.12.2026 gefunden:**
`vitalexperte.com` (222 SKUs) und `dasgesundheitsblatt.com` (20 SKUs) gehören
zusammen. Sie teilen die SKUs Optivara™, Cervira™, Cinnara™ und Evendra™, und
die Page "Der Gesundheitsbote" bewirbt Funnel auf beiden Domains. Preisband
24,95 bis 154,95 €, Schwerpunkt 29,95 €, also unser eigenes Band.
Weitere Produkte derselben Page: PowerMax (Potenz, 38.591 Reach),
VisionPro-Q (Augen, 24.609). Die zwei Domains sind damit auch eine Quelle für
die nächsten Produkte, nicht nur für diese zwei.

**Belegtes Betreibernetzwerk DK:** `orviene.com`, zwölf Produktfunnels in
DE/AT und DK, Domainwurzel 404, kein Katalog. Markttabelle im DK-Teil.

# P6: Funnelish selbst nachzaehlen, AfterLib irrt

Am 07.12.2026 belegt. AfterLib fuehrte `offer.vitalexperte.com` zweifach als
Funnelish, in `get_ad` website.technologies und in `get_page` technologies.
Der ausgelieferte Quelltext sagt das Gegenteil.

**Der Test, schneller als jede AfterLib-Abfrage:** HTML der Advertorial- und
der Lander-Seite laden und die Treffer zaehlen.

```bash
curl -sL -A "Mozilla/5.0" "<URL>" -o f.html
grep -oic funnelish f.html; grep -oic shopify f.html; grep -oic gempages f.html
```

Gemessene Gegenprobe, der Test trennt sauber:

| Funnel | funnelish | shopify | Urteil |
|---|---|---|---|
| `shop.dasgesundheitsblatt.com/zenso-q/adv` | 94 | 0 | echt Funnelish |
| `shop.dasgesundheitsblatt.com/zenso-q/lander` | 424 | 0 | echt Funnelish |
| `offer.vitalexperte.com/inhalemax-german-uk/` | **0** | 297 | Shopify mit GemPages |
| `offer.vitalexperte.com/inhalemax-german-uk/sales/` | **0** | 335 | Shopify mit GemPages |

Der AfterLib-Filter bleibt der Haupteinstieg, aber **das Funnelish-Tag ist eine
Behauptung ueber die Domain, kein Beweis fuer diesen Funnel.** Vor jedem
TESTEN zaehlen. Offen bleibt, ob AfterLib eine aeltere Fassung oder eine
geo-abhaengige Variante gesehen hat.

# P1 erweitert: die Checkout-Domain ist die Hauptdomain, nicht die Landingpage

Zweimal am 07.12.2026 uebersehen, beide Male vom Pruefer gefunden. Die Domain
der Landingpage ist oft nur die Huelle. Gekauft wird woanders.

| Funnel | Landingpage-Domain | echte Checkout-Domain |
|---|---|---|
| Zenso | shop.dasgesundheitsblatt.com | `pureglowde.com`, Bestellbuttons `/cart/<variant-id>:1` |
| InhaleMax | offer.vitalexperte.com | `secureorder.revair.store`, Shop `gzn104-1x.myshopify.com` |

So findest du sie: im HTML des Landers nach `/cart/`, `checkout`, `Shopify.shop`
und nach fremden Domains in den Buttons suchen. Dann **dort** die SKUs zaehlen.
Bei Zenso war das Ergebnis entlastend, `www.pureglowde.com` ist eine geparkte
Funnelish-Domain ohne Shop. Bei InhaleMax lag dort dasselbe Produkt unter einem
dritten Namen, `Revair(tm) Mullein Inhaler Smokers`, 40,00 Euro, vendor
SaffraLabs.

Dasselbe Produkt kann also drei Namen tragen: InhaleMax(tm) im Hub-Shop,
Revair(tm) im Checkout, und im Creative stand bei Zenso sogar
`SUGARFIRM CYLANION WRISTBAND` auf der Verpackung. Der Produktname im
Advertorial ist nur eine Textschicht.

# Betreibernetzwerk DE, vollstaendig, Stand 07.12.2026

Fuenf Domains, zwei Pages, drei Hub-Shops, drei Firmen.

| Domain | SKUs | Rolle |
|---|---|---|
| `vitalexperte.com` | 222 | Hub-Shop, Impressum LOVIATOV LTD, Reg. 16774912, UK |
| `viorita.com` | 191 | Hub-Shop, vendor Viorita UK, liefert Bilder ueber `img.viorita.com` |
| `dasgesundheitsblatt.com` | 20 | Hub-Shop, Impressum AVELION LTD |
| `shop.freudecare.com` | | Funnel-Domain, fuehrte Zenso schon im November 2025 |
| `novyqentra.com`, `nora-trends.com`, `pureglowde.com`, `revair.store` | | Funnel- und Checkout-Domains, Wurzeln geparkt oder 404 |

Geteilte SKU-Namen ueber die Hub-Shops: cervira, cinnara, evendra, optivara,
vitalhair. Die Pages "Der Gesundheitsbote" und "Vitalzeit Magazin" bespielen
beide denselben Domainsatz.

**Die Impressen sind verschieden.** AVELION LTD und LOVIATOV LTD sind nicht
dieselbe Firma. Verbunden ist das Netzwerk ueber geteilte SKUs, geteilte
Bild-CDNs und geteilte Werbe-Pages, nicht ueber das Handelsregister. Eine
Netzwerk-Behauptung also nie am Impressum aufhaengen.

**Der Betreiber startet Produkte saisonal neu.** Zenso lief am 14.11.2025 schon
einmal ueber `shop.freudecare.com/zenso/adv`, 14.912 euReach, DE/AT/CH, Page
"Kit and Min". Dieser Domainsatz ist damit auch die Quelle fuer Modus `saison`.

J9 hat von diesem Netzwerk bereits zweimal lokalisiert, belegt im Funnel Sheet:
`shop.dasgesundheitsblatt.com/respiraer1/adv` (Tab FI, Zeilen 8 und 43) und
`www.vitalexperte.com/optivara/lander` (Tab FI, Zeile 23).

# Rezept C: alle Ads zu einem Produkt, auch von anderen Competitoren

Am 07.12.2026 festgelegt. Jeannines Wortlaut: "wenn du mir ein Produkt findest
und mit einem Ad, das reicht mir nicht" und "Such die Ads bitte direkt."

Ein Kandidat wird nicht mehr mit einer einzelnen Ad gemeldet. Der Sucher sammelt
sie im selben Durchgang ein, nicht erst auf Nachfrage und nicht in einem zweiten
Agenten.

## Die vier Wege, alle gehen, nicht nur einer

1. **Die Page selbst leerräumen.**
   `search_ads` mit `pageId`, `sortBy: audience_reach`, paginieren mit
   `nextCursor` bis zum Ende oder bis 40 Ads. Inaktive mitnehmen, sie zeigen,
   welche Angles schon durch sind.

2. **Produktname als Volltext.**
   `search_ads` mit `adText contains "<Produktname>"`. Trifft oft nur den einen
   Betreiber, weil jeder das Ding umbenennt. Trotzdem machen, kostet einen Call.

3. **Painpoint-Begriffe der Nische, pro Sprache.**
   `search_ads` mit `adText contains "<Begriff>"` plus `language`, niemals
   zusammen mit `country`. Das ist der Weg, der die fremden Competitor findet,
   weil das Produkt überall anders heißt, der Painpoint aber derselbe bleibt.
   Begriffe aus den Keywordlisten weiter oben nehmen.

4. **Domainnetzwerk abklopfen.**
   `search_ads` und `search_pages` auf die Funnel-Domain, die Checkout-Domain
   und die Nachbardomains. Betreiber fahren dasselbe Produkt parallel auf
   mehreren Domains und in mehreren Sprachen.

## Pflicht pro gefundener Competitor-Page

`get_page` für Name und Likes, `search_ads` mit deren `pageId` für die Ads,
`landingPageUrl` für ihren eigenen Funnel-Link. Ohne diese drei Felder wird die
Page nicht gemeldet.

## Gegenprüfung

Jede Ad daraufhin ansehen, ob es wirklich dasselbe Produkt ist, nicht nur
dasselbe Keyword. `adText contains` ist akzentblind und trifft quer durch die
Sprachen, siehe die Fallen weiter oben. Reine Keywordtreffer fliegen raus.

## Schwelle

Mindestens 5 Ad-Links pro Produkt anstreben, Minimum sind 3 aktive Ads über
10.000 Reach. Ein Funnel mit genau einer Ad ist kein Kandidat mehr, sondern
fliegt schon beim groben Aussortieren raus.

## Belegte Betreibernetzwerke, Stand 07.12.2026

Diese Domains fahren viele Produkte unter je eigenem erfundenem ™-Namen. Kein
Dachbrand, also genau unser Muster. Lohnen je einen eigenen Durchgang mit
`link contains <domain>` plus `duplicates min 1` plus `reach min 10000`.

| Domain | Beleg | Produkte mit aktiven Ads ueber 10k |
|---|---|---|
| hebratis.com | 137 SKUs in products.json, jede mit eigenem ™-Namen: Elvarune™, Arterion™, Orelvano™, Zevrano™, Neravia™, Solunea™, Veltrani™, Zevriko™, Tressora™, Vezella™ | Relmora (Beinoedeme, 3 Ads, Spitze 494.455), VitaGuard (Blasenschwaeche, 1), Velodent (Zahnluecken, 2) |
| solovea.com | nur 8 SKUs, davon 3 TurboHeat-Bundles plus Reste eines alten Tests | TurboHeat (5 Ads, NL/SE/DK) |
| stilso.com | Domainwurzel 403 Bot-Sperre, Funnel-Pfade 200, Funnelish 29 Treffer | UraFree (11 Ads allein auf stilso) |
| checkout.ultradries.com | Korrektur 09.12.2026: Ultradries ist die Ursprungsmarke (Dachmarke, 4 SKUs, Markenpage), UraFree die lokalisierte Kopie, nicht umgekehrt. EU-weit englisch | Ultradries (1 Bild-Ad, Rest Video) |

## Warnung: Berichte von Suchagenten nachpruefen

Am 07.12.2026 hat der DK-Sucher `elverina.com/urafree/a1` und
`alvenyra.com/urafree/adv` als "200 OK" gemeldet. Eigener curl in der
Hauptsession: **beide 404**, und beide Shopify (88 bis 93 Treffer im
Quelltext), nicht Funnelish. Die Links waeren so im Sheet gelandet.

Regel: jeden Funnel-Link, den ein Subagent meldet, in der Hauptsession noch
einmal selbst laden, bevor er ins Sheet geht. Ein Agentenbericht ist ein
Hinweis, kein Beleg.

## Rezept F: Frischelauf ueber alle EU-Maerkte, Stand 08.12.2026

Der schnellste Weg zu Produkten, die die 4-Wochen-Regel aus Abschnitt 22 der
Kriterien halten. Ein Aufruf, kein Keyword, keine Sprache. Sortiert nach
Startdatum, nicht nach Reach, weil Reach die Dauerlaeufer nach oben zieht.

```json
{
  "filters": [
    {"field": "technology", "op": "in", "values": ["funnelish"]},
    {"field": "created", "op": "within", "days": 28},
    {"field": "lastSeen", "op": "within", "days": 3},
    {"field": "duplicates", "op": "range", "min": {"value": 1, "inclusive": true}},
    {"field": "reach", "op": "range", "min": {"value": 3000, "inclusive": true}},
    {"field": "country", "op": "in", "values": ["DE","AT","CH","FR","BE","NL","SE","FI","NO","DK","IT","ES","PT"]}
  ],
  "sortBy": "started_at",
  "sortDirection": "desc",
  "limit": 40,
  "onePer": "website"
}
```

Mit `onePer: "website"` ist jede Zeile ein Betreiber. Am 08.12.2026 lieferte das
40 Websites mit `hasMore: true`, davon 12 im Bildformat. Daraus wurden nach
Nachpruefung vier neue Produktzeilen.

Danach pro aussichtsreicher Domain ein zweiter Aufruf **ohne** Reach-Grenze, um
alle frischen Ads des Funnels zu bekommen:

```json
{
  "filters": [
    {"field": "link", "op": "contains", "values": ["derma.elitary.net", "levenoras.com"]},
    {"field": "created", "op": "within", "days": 28},
    {"field": "lastSeen", "op": "within", "days": 3},
    {"field": "duplicates", "op": "range", "min": {"value": 1, "inclusive": true}}
  ],
  "sortBy": "started_at", "sortDirection": "desc", "limit": 100
}
```

Mehrere Domains in einem `link contains` ist erlaubt und spart Credits. Das
Ergebnis ist gross, es landet als Datei im tool-results-Verzeichnis. Auswertung
mit jq, zum Beispiel:

```
jq -r '.items[] | [(.website.domain//"-"), .startedAt[0:10], (.lastSeenAt//"-")[0:10], (.euReach|tostring), (.activeDuplicates|tostring), .format, (.landingPageUrl//"-"), .appUrl] | @tsv' DATEI | sort
```

Achtung: `.hasMore` liegt auf der obersten Ebene, `.items[]` sind die Ads.

## Betreibernetzwerke, belegt am 08.12.2026

| Netzwerk | Muster | SKUs, Beispiele |
|---|---|---|
| `orviene.com` und `elenoura.com` | Fake-Personen-Pages mit unter 40 Likes ("Noel Briggs", "Karen Bell", "Susan Whitt", "Grietje de Haas"), Pfad `/<produkt>-<markt>/advertorial` | rund 25 eigene ™-SKUs: cervaris, breastbarrier-stick, arterion, intimelle, easevia-balm, venostra, ventixa, gumvita, ledara-jointcream, dermevia, tinnivera, pulmiva, optivara. Fast alle inaktiv mit lastSeen 17.08. oder 31.08.2026, Cervaris ist der eine frische Test |
| `castalux.com` und `luvra.it.com` | Domainwurzel gibt eine identische 404-Seite von 180.262 Byte, `products.json` gibt 406. Kein Kategoriemenue im Funnel-HTML | Microvia™, Marivo™ (bei luvra als KeelVrij™), Ozempil™, Maxorien. Microvia™ taucht in beiden Netzwerken auf und zusaetzlich bei `tjdeals.co` (IT) und `vivealthea.com` (NL) |
| `stilso.com` | zwei Fake-Personas, "Emma Larsen" (81 Likes) und "Dr. Nielsen", vier Produkte parallel | UraFree und RenZone und KlarSyn ueber `/‹produkt›/adv`, Lumora ueber eine Shopify-Produktseite |
| `hebratis.com` und `glinterra.de` | 137 bzw. 250 SKUs mit je eigenem ™-Namen, sechs deutsche Betreiberpersonas | Velodent™, UraFree-Vorgaenger |

Wichtig dabei, zweimal belegt: **das Funnelish-Tag von AfterLib gilt fuer die
Domain, nicht fuer den einzelnen Pfad.** Bei `stilso.com` zaehlt
`/renzone/adv` funnelish 5 zu shopify 1, `/products/lumora-led-fyrfadslys`
zaehlt funnelish 0 zu shopify 126. Der curl-Test pro Pfad bleibt Pflicht.

## Dachmarken fuer die Nein-Liste, belegt ueber products.json

| Domain | Beleg |
|---|---|
| `shinyhair.de` | 64 SKUs, alle Vendor "ShinyHair", eigene eBooks, Dermastamp, Growth Elixir™, Maennerlinie. Laeuft unter mindestens drei Advertorial-Fronten: de.apothekenreport.com, apotheken.gesundheits-blatt.de, daily-living-magazin.com |
| `trybello.com` | 29 SKUs, alle TryBello oder Bello, 39,97 bis 119,95 |
| `myvitality.store` | 45 SKUs, alle Vitality™ oder MagicPro, 69,99 bis 287,95, plus Garantie-Upgrade |
| `alexeve.de` | 8 SKUs Vendor "Alex&eve", Starterset und eBooks, 6.494 IG-Follower |
| `relivex.com` | Page 40.401 Likes, 16.875 IG, 854 aktive Ads, EU-Reach 92,9 Mio. |

## Metas Werbebibliothek ist aus dieser Umgebung nicht abrufbar

Dreimal unabhaengig belegt am 08.12.2026: `facebook.com/ads/library/?id=...`
liefert an curl und an WebFetch eine 480 bis 481 Byte grosse Huelle mit
JavaScript-Bot-Challenge (`__rd_verify_...?challenge=3`), HTTP 403 oder 200 ohne
Inhalt. Das ist Metas Bot-Sperre, nicht die Netzsperre dieser Umgebung. Ein
Playwright-Skript waere der Weg, der Start wurde in dieser Session von der
Rechtepruefung abgelehnt.

Konsequenz: **keine Ad als "in Meta geprueft" ausgeben.** Der Aktivitaetsbeleg
sind die drei AfterLib-Felder `startedAt`, `lastSeenAt` und `activeDuplicates`
zusammen, siehe Kriterien Abschnitt 22.2.

## Messungen zum Altersfilter, 08.12.2026

Vier Sucher liefen parallel mit identischem Regelsatz, je eine Sprache:

| Sprache | Funnelish-Websites mit Ad aus 28 Tagen | ausgabefaehige Produkte |
|---|---|---|
| deu, Maerkte DE/AT/CH | rund 65 gesehen | 0 |
| fra, Maerkte FR/BE/CH | 32, `hasMore: false` | 0 |
| dan, Markt DK | 35, `hasMore: false` | 0 |

Begruendung aus allen drei Berichten gleichlautend: frische Tests laufen zurzeit
fast nur als UGC-Video mit eingebrannten Untertiteln, die Bild-Ads eines Produkts
sind meist mehrere Wochen aelter als der Video-Test. Der sprachunabhaengige
Frischelauf (Rezept F) war deshalb produktiver als die Sprachlaeufe.

Ebenfalls belegt: der Sprachbestand ist nicht leer, er ist **alt**. Starkster
franzoesischer Funnelish-Treffer `news-cellsius.com` mit 45,2 Mio. euReach,
gestartet 07/2025. Staerkster daenischer `vitalaura.dk/swellclear`, 1,66 Mio.
euReach, lastSeen 10.09.2026, null aktive Kopien. Fuer DK lohnt der Modus
`saison` mehr als der Modus `neu`.

## Weitere Betreibernetzwerke, belegt am 08.12.2026

| Netzwerk | Beleg | Produkte |
|---|---|---|
| `mooinatuurlijk.com` mit Checkout `caelawellness.com` | Domainwurzel 404, Pages "Dr. Parker", "Mr. Andersen", "Health & Me", "Dr. Carmel", "Dr. Therese", alle 32 bis 82 Likes. `caelawellness.com/products.json` **349 SKUs**, jede mit eigenem erfundenem ™-Namen, vendor durchgaengig "Caela Wellness", Preisband 24,95 bis 79,95, keine Ueber-uns-Seite, kein Abo | Silvaya™ (SE), Elurica™/FloSecure (SE), Revonix™ (SE, Potenz, gesperrt), Intiem-Prestatiespray (NL/BE, gesperrt) |
| `atnoviva.com` | `products.json` 8 SKUs mit je eigenem ™-Namen, Page "Health Research Network" 95 Likes, skaliert von 166 auf 328 aktive Ads in 8 Tagen | KneeRevive, TheraSpine™, NeuroFlow™, RecovaWell |
| `livunea.com` | `products.json` 75 SKUs mit je eigenem Namen, Page "Linda Vermeulen" 81 Likes | Volumizer™ |
| `gromen.nl` | `products.json` 38 SKUs | HeatFlow, LymFlow |
| `levenoras.com` | **reinstes Kein-Brand-Muster bisher**: Domainwurzel 404, gar kein `products.json`, nur Funnelish-CDNs im HTML, zwei Fake-Personas ("Irene Bakker" 486 Likes, "Femke de Boer" 807 Likes) auf einen Funnel | ClearLenz™ |
| `elitary.net` | **Gegenfall, Dachmarken-Verdacht:** nur 3 SKUs, aber alle heissen Elitary, vendor ELITARY, und `elitary.net` selbst ist ein Shopify-Shop (shopify 155, funnelish 0). Nur die Funnel-Subdomain `derma.elitary.net` laeuft auf Funnelish | Elitary Derma® |

**Die www-Variante kann taeuschen.** Belegt an `caelawellness.com`: `www.caelawellness.com` liefert eine geparkte Funnelish-Seite mit HTTP 404, `caelawellness.com` ohne www liefert den echten Shopify-Shop mit HTTP 200. Wer nur die www-Variante prueft, haelt eine Brand-Pruefung fuer erledigt, die nicht stattgefunden hat. Immer beide Varianten pruefen.

**Dritter und vierter Beleg fuer P6** (AfterLibs Funnelish-Tag gilt der Domain, nicht dem Pfad): `tryasuno.com/lan/teeth-whitening-mt-wop` zaehlt funnelish 0 gegen shopify 136, `restup.nl/products/wolk` zaehlt funnelish 0 gegen shopify 241. Beide sind in AfterLib als funnelish getaggt. Ohne den curl-Test waeren beide als Kandidat gemeldet worden.

## Messtabelle Sprachmaerkte, 08.12.2026

Vollstaendiger frischer Funnelish-Bestand je Sprache, gemessen mit
`created within 28` + `lastSeen within 3` + `duplicates min 1` + `reach min 3000`,
ohne `onePer`, bis `hasMore: false`:

| Sprache | Ads | Websites | ausgabefaehige Produkte |
|---|---|---|---|
| nld | **78** | 28 Landingpages | 1 (ClearLenz) |
| swe | **24** | 10 | 2 (Silvaya, Elurica) |
| swe, Gadget-Lauf 08.12. | 49 Bild-Ads frisch, **3 ueber 10k** | 8 Bild-Domains, 4 ueber 10k | 0 |
| nld, Gadget-Lauf 08.12. | 27 Bild-Ads ueber 10k, 17 davon von einer Page | **32 frisch gesamt**, 11 ueber 10k | 0 |
| ita | **30** | 6 | 0, Grenzfall Elitary Derma |
| dan | **26** | 6 | 0 |
| fra | 17 Bild-Ads, 8 davon aktiv | 32 | 0 |
| fra, Gadget-Lauf 08.12. | 5 Websites ueber 10k | 17 frisch gesamt, 11 live ueber 10k ohne Altersgrenze | 0 |
| spa | **20**, nur 2 Websites | 21 | 0 |
| ita, Gadget-Lauf 08.12. | **23** ueber 10k | 5, ohne Reach-Grenze 9 | 0 |
| deu | nicht erschoepfend, rund 65 Websites gesehen | | 0 |
| deu, Gadget-Lauf 08.12. | 19 Websites ueber 10k | 33 frisch, rund 60 ueber DE+AT+CH | 0 |
| fin | **2 Ads** im ganzen frischen Bestand | 3, davon 1 mit aktiven Ads | 0 |
| nor | 8 Ads mit `country exact NO` | 12, davon 7 mit aktiven Ads | 0 |

Diese Zahl im Bericht nennen, damit ein duenner Markt nicht wie ein Suchfehler
aussieht. Zwei Sprachlaeufe haben eigens gegengeprueft, dass die Aktivitaets-
und Reach-Filter nichts Gutes wegschneiden: ohne sie bleiben dieselben Domains.

**Der italienische und der niederlaendische Markt laufen ueberwiegend auf
Shopify, nicht auf Funnelish.** In IT wurden 11 frische Advertorial-Funnel mit
bis zu 2.785.745 euReach gemessen, alle Shopify mit `/pages/<slug>`-Advertorials
(serlinolab.it, getnaila.com, norudia.com, trydepura.com, get-lunora.com,
farcelino.com, noriva.it, orasmile.it, it.prettle.com, nuclever.it, lorenge.eu).
Solange Funnelish Pflicht ist, bleibt IT praktisch leer, obwohl der Markt stark
bespielt wird. Das ist eine Messung, keine Empfehlung die Regel zu aendern.

## Spanien, Messung vom 08.12.2026

Der spanische Funnelish-Bestand ist gross, aber archiviert. 60 Websites ueber
3.000 euReach, **keine einzige in den letzten 28 Tagen gestartet**, 59 von 60
mit `activeDuplicates: 0` und `lastSeenAt` aus 09/2026 oder frueher. Staerkster
spanischer Funnelish-Treffer ueberhaupt: `losbuenosconsejosdepaloma.com`,
2.666.279 euReach, Bild-Ad, gestartet 12.02.2025, zuletzt gesehen 08.06.2026.

Fuer ES lohnt der Modus `saison` deutlich mehr als der Modus `neu`, genau wie
fuer DK. Einstiegsdomains: `losbuenosconsejosdepaloma.com`,
`brico-jardines.com` (2.484.346, dco), `recomendacionesdeana.com` (981.889,
Bild), `norgeroots.com` (584.453, Bild), `zenicx.com` (520.364, Bild).

### Zwei Dinge, die nur fuer ES gelten

1. **Die Advertorial-Pfadkonvention ist anders.** In ES heisst der Pfad
   `/pages/<ganzer-Satz-als-Slug>`, oft "5-razones-por-las-que-...", oder
   `/products/<produkt>-<datumsstempel>-oferta`. Ein Filter auf `/adv`,
   `/lander` oder `/advertorial` findet in Spanien nichts.
2. **Die Page-Namen sind Personennamen, keine Magazinnamen.** Muster:
   "<Vorname> Recomienda", "<Vorname> te recomienda", "<Vorname> te recomenda".
   Die ES-Musterliste fuer Rezept D (salud, revista, diario) fand null solcher
   Pages.

### Betreibernetzwerk ES: vivelaespana.com

`vivelaespana.com` plus `corazoneco.com`, `vivella.org`, `emocioni.es`,
`emocioni.com`. Vier Fake-Personas von 233 bis 3.350 Likes ("Mari Carmen
Recomienda", "Maria Perez te recomenda", "Pablo Perez", "Tiago te recomenda").
`products.json` 250 SKUs, Vendor "Vivella", jeweils eigene ™-Namen. Garantie-
und Preislogik wie unsere ("30 noches de prueba, o te devolvemos cada euro").
Website-Besuche von 8.461 im August auf 52.493 im Oktober 2026.

**Trotzdem raus:** funnelish 0 gegen shopify 142 auf jedem geprueften Pfad, und
46 frische Ads ueber 1.000 euReach, davon **null im Bildformat**. Fuenfter und
sechster Beleg fuer P6. Nischenseitig waeren nur AirMax AC (Heizkosten,
99.375 euReach) und ComfortSleep Original™ (Nacken, Haltung, 24.842) zulaessig,
der Rest ist Haushalt, Garten und Werkzeug.

### products.json beim ersten Treffer sofort auswerten

Zweimal belegt: `vivelaespana.com/products.json` gab beim ersten Abruf HTTP 200
mit vollem Katalog, beim zweiten Abruf HTTP 403 mit "Verifying your
connection"-Bot-Challenge. Wer den Katalog spaeter nochmal holen will, steht vor
einer Sperre. Also beim ersten Erfolg auswerten und das Ergebnis im Bericht
festhalten.


## Finnland und Norwegen, Messung vom 08.12.2026

### Finnland ist derzeit praktisch leer

Harte Zahl: funnelish + `created within 28` + `lastSeen within 3` +
`duplicates`>=1 + `country` **exact** FI gibt **1 Website, 1 Ad**,
`hasMore: false`. Im ganzen finnischen Markt laeuft eine einzige frische aktive
Funnelish-Ad, und die gehoert zu einer Dachmarke.

Ohne `lastSeen` und `duplicates` zeigt `language fin` + `created within 28` drei
Websites: journal.bedground.com, vivluna.com, nordeelabs.com. Die letzten beiden
haben ihre Ads abgeschaltet. Der Bestand ist also nicht leer, er ist alt.
**Fuer FI lohnt Modus `saison` mehr als weitere `neu`-Laeufe.**

Der Laenderfilter taeuscht hier besonders stark: `country FI` gibt 8 Websites,
davon 7 englischsprachige EU-weite Ads bekannter Dachmarken.

### Norwegen, derselbe Befund in schwaecherer Form

`language nor` + `created 28` + `lastSeen 3` + `duplicates`>=1 gibt **7
Websites**, `hasMore: false`: drvitalex.com, mooinatuurlijk.com, alvenyra.com,
journal.bedground.com, vivluna.com, solovea.com, crystals.turixstore.com. Ohne
die Aktivitaetsfilter sind es 12.

`country NO` bringt **keine einzige** zusaetzliche norwegischsprachige Seite,
nur 13 englische EU-weite Ads (groundingwell, trybello, zephta, relivex,
primal-storm, myvitality, boxhero, wellnessnest, skincu, jamesmary-jewelry).
13 Fehlgriffe von 19 Treffern. Das ist der bisher deutlichste Beleg fuer A1.

Fuenf frische norwegische Seiten haben das richtige Muster, nur abgeschaltete
Ads (`activeDuplicates: 0`): komforten.se (Rueckenstuetze), nazarive.com/orelvia
(Zahnblende), shopsunvesa.com (schwere Beine), noravilo.com/fermea (schlaffe
Haut), revuxa.com/elvessa (Glykolsaeure-Stift). Alle mit Advertorial- oder
Article-Pfad und Fake-Personas mit sehr wenigen Likes. **Auch NO gehoert damit
in den Modus `saison`.**

### Betreibernetzwerk `vivluna.com`, Grenzfall und am 08.12. abgelehnt

Selbst geprueft, nicht aus dem Sucher uebernommen:

| Pruefung | Ergebnis |
|---|---|
| `vivluna.com/products.json` | HTTP 200, **6 SKUs, alle vendor "VIVLUNA"** |
| `https://vivluna.com` | HTTP 200, funnelish 0 gegen **shopify 219** |
| `https://www.vivluna.com` | **HTTP 404**, 180.262 Byte, funnelish 60 |
| `www.vivluna.com/eloria--ph-adaptiver-foundation-stick-no` | 200, funnelish 305 gegen shopify 0 |
| `...-se` | 200, funnelish 298 gegen shopify 0 |
| `...-fi` | 200, funnelish 305 gegen shopify 0 |

Die 180.262-Byte-404 auf `www.` ist dieselbe Funnelish-Parkseiten-Signatur wie
bei castalux.com und caelawellness.com. Siebter und achter Beleg fuer P6: die
Technologie haengt am Pfad, nicht an der Domain.

**Urteil Eloria™ pH-adaptiver Foundation-Stick: Nein.** Vier Gruende mit Zahlen:

1. Sechs SKUs unter einem gemeinsamen vendor "VIVLUNA" plus ein Shopify-Shop auf
   der Wurzel. Das ist das Kosmetikmarken-Signal aus Kriterien Abschnitt 5, nicht
   das Betreibernetzwerk-Muster. Die eigenen ™-Namen pro SKU sprechen dagegen,
   reichen aber nicht, solange der vendor geteilt ist.
2. In NO laufen nur **2** frische aktive Bild-Ads. Minimum ist 3.
3. NO hat keinen euReach. Beweisbar ueber 3.000 ist nur eine **SE-Video-Ad mit
   4.103** und eine inzwischen gestoppte FI-Bild-Ad mit 3.419.
4. Massenware: `adText contains "Eloria", "foundation stick", "pH-adaptive"` mit
   `created within 28` gibt **30 Websites, `hasMore: true`**, fast alle Shopify
   mit unter 200 euReach. Kein anderer Betreiber faehrt NO oder FI.

### Zwei neue Dachmarken fuer die Nein-Liste

**`drvitalex.com`**, Dr. Vitalex OrthoFlex™ Pro, Rueckenmassagegeraet. Sieben
frische Ads, alle aktiv, staerkste 7.953 euReach (SE, Video). Trotzdem Nein:
`drvitalex.com/catalog-no` zeigt woertlich "Katalog 4 produkter", alle vier
teilen den Markennamen (OrthoFlex™ Pro, CushionFlex™, NeuroFlex™ Pro,
CerviFlex™ Pro), dazu "© 2025 DR. VITALEX", eine Om-oss-Seite, 1.287 bis 1.295
Bewertungen pro SKU, sechs Laendervarianten (DE, IT, NO, FR, ES, SE), Legal
Entity Skybound Solutions LLC Wyoming, Pages Orthovitalis 3.676 und Orthopedis
6.219 Likes. `products.json` gibt 404, es ist kein Shopify-Katalog.

**`bedground.com`**, Erdungs-Bettlaken. `products.json` gibt 3 SKUs, alle vendor
"Bedground". Funnelish nur auf `journal.bedground.com` (funnelish 77 gegen
shopify 1), die Wurzel leitet auf `/en-ca` mit funnelish 0 gegen **shopify
231**. Die Ads bewerben die Marke statt des Problems, woertlich aus
`advertiserContent.body`: "Yli 10 000 viiden tähden arvostelua" und in der
NO-Fassung "Se opp for kopier: Bedground selges ikke på Amazon". Laeuft in FI,
NO und CA-FR.

### `alvenyra.com` gehoert zum `stilso.com`-Netzwerk

`alvenyra.com/products.json` gibt **20 SKUs**, vendors "Alvenyra" und "Lumora".
UraFree, RenZone, KlarSyn und Lumora laufen in beiden Netzwerken parallel. Dazu
eine eigene Supplement- und Pflegelinie unter dem Hausnamen (Alvenyra Daglig
Multivitamin, Omega-3, Vitamin C Serum, Fuktgivende Ansiktskrem). Das ist nach
Abschnitt 5 ein Brand-Signal, also beide Netzwerke nur als Quelle fuer Angles
nutzen, nicht als Produktzeile.


## Reach-Filter ab 08.12.2026 wieder 10.000

Der Filtersatz fuer Modus `neu` lautet damit:

```json
{"field":"technology","op":"in","values":["funnelish"]},
{"field":"created","op":"within","days":28},
{"field":"lastSeen","op":"within","days":3},
{"field":"duplicates","op":"range","min":{"value":1,"inclusive":true}},
{"field":"reach","op":"range","min":{"value":10000,"inclusive":true}}
```

mit `sortBy: "started_at"`, `sortDirection: "desc"`, `onePer: "website"`.

Die 3.000 aus Rezept F sind damit erledigt. Gemessen am 08.12.2026: von 32
frischen Bild-Ads ueber 3.000 Reach in allen 13 EU-Maerkten bleiben bei 10.000
genau 5 Produkte uebrig (Elitary Derma 10.728, ClearLenz 33.589, Cervaris
10.986, Silvaya 30.605, Elurica 20.983).

Weil `euReach` kumulativ ist, faellt jede Ad durch, die juenger als etwa zwei
Wochen ist. Solche Funde gehoeren auf die Watchlist im Blatt `Hinweise` mit
einem Nachmesstermin rund 7 Tage spaeter, nicht ins Blatt `Produktfunde`.

In NO und CH greift die Grenze gar nicht, dort ist `euReach` null. Diese Maerkte
brauchen eine Parallel-Ad aus einem EU-Land als Reach-Beleg, sonst keine Zeile.

## Italien, Gadget-Messung vom 08.12.2026

Sieben Durchgaenge, jeder bis `hasMore: false`. **Null Gesundheits-Gadgets.**

| Filtersatz | Treffer |
|---|---|
| ita + funnelish + created 28 + lastSeen 3 + duplicates>=1 + reach>=10000, onePer website | **5 Websites** |
| derselbe Satz nach `audience_reach`, ohne onePer | **23 Ads** auf denselben 5 Websites, der Gegenlauf bringt keine neue |
| derselbe Satz ohne Reach-Grenze | **9 Websites**, das ist der ganze frische IT-Bestand |
| country IT statt language | 11 Websites, davon **6 englische EU-weite Ads** |
| ita + lastSeen 7 + 20 Gadget-Keywords (cuscino, cervicale, massaggiatore, ginocchiera, infrarossi, russare, postura, lombare, termico, riscaldante, calore, plantare, tutore, dilatatore nasale, elettrostimolatore, udito, gengive, circolazione, schiena) | **2 Treffer**, beide schon abgelehnt |
| ita + lastSeen 3 + reach>=10000 **ohne** `created`-Grenze | **7 Websites**, der ganze laufende IT-Bestand ueber 10k |

**Der italienische Bestand ist nicht leer, er ist nischenfremd.** Die sieben
laufenden Funnel ueber 10k sind zwei Cremes, ein Haarserum, ein
Kollagen-Supplement, ein Zahnweiss-Pulver, ein Mikrofasertuch und
Esoterik-Kristalle. Kein einziges Geraet.

16 der 23 Treffer ueber 10k kommen von einer einzigen Page, mellow NOIR, die
schon namentlich auf der Ablehnungsliste in Kriterien Abschnitt 5 steht.

### Neues Betreibernetzwerk `secure.curalishealth.com`

Page "Health News", pageId 1261808377026538, 768 Likes, kein Instagram, erstellt
07.10.2026, 161 aktive Unique Ads (+5 in 7 Tagen), euReach 542.603 (+106.647 in
7 Tagen), sechs Laender (BE DE DK FR IT NL) und fuenf Sprachen. Funnelish
zweifach belegt, curl auf `secure.curalishealth.com/ecoheat-IT` gibt HTTP 200,
941.928 Byte, funnelish 86 gegen shopify 26.

Struktur einwandfrei, Produkt aber nicht: EcoHeat ist ein tragbares Heizgeraet,
also Haushalt nach Abschnitt 6, und damit dasselbe Produkt wie Thermio.
Die IT-Ad hat 47 euReach, die staerkste Ad ist franzoesisch mit 37.370, startet
aber am 05.11.2026 und faellt aus der 28-Tage-Grenze. Alle drei frischen Ads
ueber 3.000 Reach sind Video.

`curalishealth.com/products.json` antwortet nur mit Bot-Challenge, der SKU-Test
ist dort nicht moeglich. Siehe Kriterien Abschnitt 21b.

### Warum IT bei 10.000 so hart einbricht

Italienische Ads laufen fast nur in IT, nicht EU-weit, und `euReach` ist
kumulativ. Die Grenze wirkt dort deshalb so scharf wie in SE oder DK. Der
einzige frische Bild-Funnel ueber 10.000 war Elitary Derma mit 10.728, und der
steht schon im Sheet. Dazu laufen frische IT-Tests derzeit durchgaengig als
UGC-Video mit eingebrannten Untertiteln (curalishealth, viarazen, tryasuno).
**Fuer IT lohnt Modus `saison` oder `ads` mehr als Modus `neu`.**

## Frankreich, Gadget-Messung vom 08.12.2026

Sieben Durchgaenge, drei davon bis `hasMore: false`.

| Filtersatz | Treffer |
|---|---|
| fra + funnelish + created 28 + lastSeen 3 + duplicates>=1 + reach>=10000, onePer website | **5 Websites** |
| derselbe Satz nach `audience_reach` | **dieselben 5**, der Gegenlauf bringt nichts Neues |
| derselbe Satz ohne Reach-Grenze | **17 Websites**, der ganze frische fra-Bestand |
| fra + lastSeen 3 + reach>=10000, **ohne** Altersgrenze | **11 Websites**, alles was in FR gerade live ist |
| country FR | 25 Websites, `hasMore: true`, **null** neue franzoesischsprachige Funnel |

Die fuenf ueber 10.000: Microvia (schon im Sheet), Reveline Mascara (Brand,
3.912 Likes plus 10.168 Instagram), Veloren Zahnblende (Grenzfall, siehe unten),
Amazon-Retourenboxen (keine Nische), Turix Kristalle (schon abgelehnt).

Der franzoesische Bestand ist der duennste aller bisher gemessenen
Sprachmaerkte, und es liegt **nicht** an den Aktivitaetsfiltern: auch ohne
Alters- und ohne Reach-Grenze bleiben es dieselben Domains.

### Betreibernetzwerk `castalux.com` reicht weiter als gedacht

Dazu gehoeren jetzt belegt auch `eldito.com` und `stanlime.com`. Am 08.12.2026
selbst nachgemessen, Wurzel ohne Pfad:

| Domain | Status | Byte | md5 (erste 12) |
|---|---|---|---|
| www.eldito.com | 404 | 180.262 | 36c7c4440a38 |
| www.castalux.com | 404 | 180.262 | a659385a29d3 |
| www.stanlime.com | 404 | 180.262 | a659385a29d3 |

**Achtung, hier hat der Sucher sich vertan und behauptet, eldito und castalux
seien pruefsummengleich.** Gemessen ist: castalux und stanlime sind identisch,
eldito weicht ab. Gleich sind bei allen dreien die **180.262 Byte**, und das
ist die bekannte Funnelish-Parkseiten-Signatur. Die md5-Abweichung kommt
vermutlich von einem eingebetteten Domainnamen. Als Netzwerkbeleg zaehlt also
die Bytegroesse, nicht die Pruefsumme. `products.json` gibt bei allen drei 406,
der SKU-Test ist dort nicht durchfuehrbar.

SKUs auf eldito.com und stanlime.com: Veloren™ und Lorevane™, also je ein
eigener erfundener Name, das Betreibernetzwerk-Muster.

### Zahnblenden laufen derzeit in JEDEM Markt nur als untertiteltes Video

Drei unabhaengige Betreiber, drei Maerkte, dreimal dasselbe Ergebnis am
08.12.2026:

| Produkt | Betreiber | Markt | Ads |
|---|---|---|---|
| Velodent | hebratis.com, glinterra.de | DE/AT/CH | nur Video |
| Orelvia | nazarive.com | NO | nur Video |
| Veloren | eldito.com, stanlime.com | FR, CA | 10 Ads, **alle Video** |

Bei Veloren selbst nachgeprueft: `www.eldito.com/velorenV1/advertorial` gibt
HTTP 200, 473.244 Byte, funnelish 367 gegen shopify 0; `www.eldito.com/veloren/
lander` gibt 200, 602.187 Byte, funnelish 455 gegen shopify 0. Der Funnel ist
also einwandfrei, das Advertorial ist echter Fliesstext mit Fake-Redaktion
("Par la rédaction beauté"), Preise 29,95 / 34,95 / 54,95 Euro. Nur eine Ad
liegt ueber 10.000 (31.266), und sie ist Video mit eingebrannten franzoesischen
Untertiteln, per ffprobe und Kontaktbogen belegt.

**Das ist kein Zufall, sondern die Testphase der Nische.** Wenn ein Betreiber
nach dem Video-Test Bild-Ads nachschiebt, ist das sofort eine Zeile. Deshalb
gehoeren alle drei auf die Watchlist statt in die Ablehnung.

## Die 180.262-Byte-404 ist ein Netzwerk-Fingerabdruck, Stand 08.12.2026

Die wichtigste wiederverwendbare Erkenntnis dieses Tages. Ruft man die
**Domainwurzel** eines Funnelish-Funnels ohne Pfad auf und bekommt

**HTTP 404 mit exakt 180.262 Byte** (Titel oft "Parked Domain"),

dann liegt die Domain auf demselben Funnelish-Host wie alle anderen mit dieser
Bytezahl. Das ist kein Zufall und kein Einzelfall. Bis heute belegt:

`castalux.com`, `luvra.it.com`, `eldito.com`, `stanlime.com`, `gezondpunt.nl`,
`atnoviva.com`, `vivluna.com`, `caelawellness.com`, `halsiva.com` (dort die
www-Variante), `luganoworld.com` (dort die www-Variante, ohne www Shopify),
`careteq.co` (dort die www-Variante, ohne www Shopify-Shop "TechTail").

So benutzt du das:

1. **Als Netzwerkbeleg.** Zwei Domains mit dieser 404 und je eigenen
   ™-Produktnamen sind mit hoher Wahrscheinlichkeit derselbe Betreiber. Das
   stuetzt das Urteil "Betreibernetzwerk, keine Dachmarke".
2. **Nicht die md5-Pruefsumme vergleichen, sondern die Bytezahl.** Am 08.12.
   gemessen: castalux und stanlime haben dieselbe Pruefsumme, eldito weicht ab,
   obwohl alle drei 180.262 Byte haben. Vermutlich steckt der Domainname in der
   Seite. Ein Sucher hat an dieser Stelle falsch berichtet, die Bytezahl ist das
   belastbare Merkmal.
3. **Als www-Falle-Warnung.** Diese 404 heisst nicht, dass der Funnel tot ist.
   Sie heisst nur, dass die Wurzel geparkt ist. Der Pfad kann 200 geben.
   Umgekehrt kann die Wurzel ohne www ein echter Shopify-Shop sein.

## Schweden, Gadget-Messung vom 08.12.2026

Acht Durchgaenge. **Die entscheidende Zahl:** im gesamten frischen schwedischen
Funnelish-Bestand gibt es **drei** Bild-Ads ueber 10.000 euReach, und alle drei
gehoeren zu Silvaya (30.605 und 29.710) und Elurica (20.983), also zu zwei
Produkten, die schon im Sheet stehen. Der komplette frische Bild-Bestand sind
49 Ads auf 8 Websites, `hasMore: false`. Formatverteilung im Gesamtbestand:
**72 Video gegen 27 Bild**.

### NeuroNeck Pro, das Produkt, das ihrem Nackenkissen am naechsten kommt

Beheiztes Nackenband mit Vibration gegen Tinnitus und Nackenverspannung, auf
`secure.curalishealth.com/neuroneck-pro/artikel-1782`. Selbst geprueft: HTTP
200, 130.702 Byte, funnelish 69 gegen shopify 0. Painpoint woertlich aus der
Ad-Copy: "Jag hade haft ett konstant pipande ljud i örat i över två år och hade
verkligen provat allt…"

Starke Ad: 15.689 euReach (+7.326 in 7 Tagen), Start 24.11.2026, lastSeen
07.12.2026, activeDuplicates 1. **Aber Video**, mit eingebrannten schwedischen
Untertiteln, per ffprobe und Kontaktbogen belegt. Alle drei frischen SE-Ads sind
Video, **null Bild**.

**Das Entscheidende fuer uns:** NeuroNeck Pro ist kein neues Produkt, sondern
ein Dauerlaeufer. Ueber `link contains neuroneck` ohne Datumsfilter: 60 Ads auf
Seite 1, `hasMore: true`, laeuft seit 25.11.2025 in NL/BE, FR, IT, ES und SE,
staerkste Ad **410.106 euReach**. Formatverteilung dieser 60: 55 Video, 5 Bild.
**Die Bild-Ads existieren also, sie sind nur alt und abgeschaltet:** 62.734 (IT,
02.02.2026), 40.893 (NL, 02.12.2025), 32.808 (NL, 09.02.2026), 23.446 (FR,
16.05.2026), 23.381 (IT, 03.07.2026).

Fuer Modus `neu` faellt das Produkt durch den Altersfilter. Fuer Modus `ads`
oder `saison` ist es ein sehr ergiebiger Fundus. Warnsignal: die Page "Health
Council" (6.042 Likes, erstellt 20.05.2026) **schrumpft**, von 29 auf 21 aktive
Unique Ads in acht Tagen. Der SE-Test wird eher zurueckgefahren als skaliert.

Brand-Test selbst nachgeholt: `curalishealth.com/products.json` gibt HTTP 200
mit **7 SKUs**, Vendor-Strings "Curalis Health", "CuralisHealth" und "ZoviHome":
NeuroNeck Pro 74,95, Nurogel®, NeuroNeck-Pro (Dublette), UV Insect Trap, UV
Mosquito Killer, Portable Cooler, MozzGuard. Die Wurzel ist mit und ohne www ein
Shopify-Shop, HTTP 200, 204.269 Byte, shopify 181 gegen funnelish 0. Das ist
weder sauberes Netzwerk noch klassische Dachmarke: ein kleiner Dropship-Katalog
mit gemischten Kategorien. Grenzfall, nicht entschieden.

### Neues Betreibernetzwerk `halsiva.com`, mit einer Geraeteliste

Wurzel ohne www HTTP 200, **mit www HTTP 404 bei 180.262 Byte**.
`halsiva.com/products.json` gibt **30 SKUs, Vendor durchgehend "Hälsiva"**,
Preise 349 bis 799 SEK. 30 SKUs unter einem Vendor ist nach Abschnitt 5 ein
Dachmarken-Signal, der Betreiber faehrt seine Funnel aber daneben: SmaertFrid
steht gar nicht im Katalog.

**Wertvoll fuer kuenftige Gadget-Laeufe sind die Geraetenamen im Katalog:**
NackLyft 349, VarmVaegg 699, ArtroTerm 349, KopparLind 399, MagneRo 399,
CoreWrap 799. Das sind Nackenstuetze, Waermewand, Waermetherapie fuer Gelenke,
Kupferarmband, Magnetprodukt und Koerperwickel, also genau unsere Gadget-Linie.
Zweite Domain derselben Page: `mypurecosmetica.com`.

## Niederlande und Belgien, Gadget-Messung vom 08.12.2026

Der vollstaendige frische nld-Funnelish-Bestand sind **32 Websites**,
`hasMore: false`. 11 davon haben eine Ad ueber 10.000. Von diesen 11: 6 gesperrt
oder nicht unsere Nische, 2 stehen schon im Sheet, 3 sind Heizgeraete.
**Kein Gesundheits-Gadget mit frischer Bild-Ad ueber 10.000.**

17 der 27 Bild-Ads ueber 10k kommen von mellow NOIR allein, einer Marke, die
schon namentlich auf der Ablehnungsliste steht.

### Der niederlaendische Dezember laeuft auf Heizgeraeten

Fuenf Betreiber fahren dasselbe Geraet unter fuenf Namen: HeatFlow 83.015
(gromen.nl), TurboHeat 64.294 (solovea.com), EcoWarmte 27.014 (brammt.com),
EcoHeat 14.261 (curalishealth.com), WellHeater 7.553 (gezondpunt.nl), dazu
Thermio. Das ist die Produktart, die dort gerade Reichweite erzeugt, und sie
faellt bei uns an Abschnitt 6 durch.

**Offene Frage an Jeannine, am 08.12. gestellt:** ein Heizluefter ist Haushalt.
Ein **Waermeguertel, ein Waermekissen oder eine Heizweste gegen Rueckenschmerz**
waere Gesundheit. Wo genau die Grenze liegt, entscheidet sie, nicht der Sucher.

### Neues Betreibernetzwerk `gezondpunt.nl`

Fake-Persona "Joke de Wit", pageId 240908071156331, **22 Likes**, 80 aktive
Unique Ads. Fake-Zeitung "De Streekkoerier". Vier Produkte parallel unter
Kuerzelpfaden: `/vld299-r2/adv` Velodent, `/wlh349/adv` WellHeater,
`/akk392/adv` Akka Leber, `/tbr405/adv` Darm. Funnel HTTP 200, 271.588 Byte,
funnelish 46 gegen shopify 4 (nur cdn.shopify.com als Bildhoster). Wurzel mit
www 404 bei 180.262 Byte, ohne www 403 Bot-Challenge.

Velodent dort: staerkste frische Bild-Ad 4.602 euReach, fuenf Bild-Ads
insgesamt. Unter der Grenze, aber es ist der einzige frische Gadget-Funnel in
NL/BE mit **mehreren aktiven Bild-Ads**. Watchlist.

### ReliveX gehoert auf die Nein-Liste

Dachmarke. Page 257853604084056, 226 aktive Unique Ads, kumulierter euReach
92.910.983, eigene `.nl`-Seite mit 6.353 Likes, 1.763.352 Website-Besuche im
Monat, Shopify-Produktseiten unter `/products/`.

## Der eine Befund, der ueber alle vier Maerkte gleich ist

**Frische Gesundheits-Gadgets werden derzeit ueberall ausschliesslich als
untertiteltes UGC-Video getestet.** Am 08.12.2026 unabhaengig in vier
Sprachlaeufen gemessen:

| Produkt | Betreiber | Markt | frische Ads |
|---|---|---|---|
| Veloren Zahnblende | eldito.com | FR | 10, alle Video |
| Velodent | hebratis.com, glinterra.de | DE/AT/CH | nur Video |
| Velodent | gezondpunt.nl | NL/BE | 5 Bild, aber staerkste nur 4.602 |
| Orelvia Zahnblende | nazarive.com | NO | nur Video |
| NeuroNeck Pro | curalishealth.com | SE | 3, alle Video |
| KneeRevive | atnoviva.com | NL/BE, SE | 26 von 27 Video, Bild-Ad 1.196 |
| TheraSpine | atnoviva.com | NL/BE, SE | staerkste Bild-Ad 80 |
| Dentelux | wangkart.store | SE | 5, alle Video |

**Das ist kein Zufall, das ist die Testphase der Geraete-Nische.** Die
Betreiber starten mit Video und schieben Bild-Creatives erst nach, wenn das
Produkt traegt. Bei NeuroNeck Pro ist genau das belegt: die alten Bild-Ads aus
NL, IT und FR haben 23.000 bis 62.000 euReach, sind aber laengst abgeschaltet.

**Praktische Folge fuer den Sucher:** ein Gadget mit guter Struktur und nur
Video-Ads ist kein Nein, sondern ein Watchlist-Eintrag mit Nachmesstermin in
rund 7 Tagen. Die Zeile entsteht, sobald der Betreiber Bild-Ads nachschiebt.

## Wichtige Einschraenkung zur 180.262-Byte-Parkseite

Der DE-Lauf vom 08.12.2026 hat fuenf weitere Domains mit dieser Signatur
gefunden: `milaweber.com`, `www.mynuvira.ch`, `www.prodigyberlin.de`,
`schlafkissen-testsieger.de`, `kompressionssocken-testsieger.de`. Bei
prodigyberlin.de zeigt DNS zusaetzlich `funnelish.map.fastly.net`.

**Aber: die Parkseite ist kein Freibrief.** Bei `schlafkissen-testsieger.de` und
`kompressionssocken-testsieger.de` stand sie vor einer lupenreinen Dachmarke.
Beide sind nur Advertorial-Fronten fuer `zyvo.de`. Die Signatur beweist also
"Funnelish-Domain ohne eigenen Shop an dieser Stelle", nicht "kein Brand". Der
`products.json`-Test auf der **Checkout-Domain** bleibt Pflicht, und die findet
man ueber die Links im Funnel-HTML, nicht ueber die Wurzel.

## Deutschland, Oesterreich, Schweiz, Gadget-Messung vom 08.12.2026

Neun Durchgaenge, alle bis `hasMore: false`, rund 60 verschiedene Websites.
**Kein einziges Gesundheitsgeraet mit frischer Bild-Ad ueber 10.000 euReach.**

Der gesamte frische DE-Bestand besteht aus Supplements, Cremes, Serum,
Zahnpflege-Tabletten, Socken, Schmuck, Heizgeraeten und Auto-Notfallhaemmern.

**Der Strukturbefund:** Gesundheitsgeraete laufen in DE, AT und CH derzeit
entweder als **Dachmarke mit Shopify-Katalog** (ZYVO, ReliveX, GroundingWell,
myvitality) oder als **sehr junger CH-Test ohne messbaren Reach** (ZehTape,
SnoreRelief). Der Dropshipper-Typ mit Funnelish-Advertorial und Einzelnamen
faehrt im deutschen Markt gerade fast nur Supplements und Cremes.

### Neue Dachmarke fuer die Nein-Liste: `zyvo.de`

Selbst geprueft: `zyvo.de/products.json` HTTP 200, **14 SKUs, alle vendor
ZYVO®, jeder Titel beginnt mit ZYVO®**. Shopify 229 gegen funnelish 0, mit
Abo-Nachfuellungen und Ersatzbezuegen.

Der Katalog ist genau unsere Gadget-Linie, und das macht ihn lehrreich: Rest
Pillow Kopf- und Nackenstuetzkissen, Pulse Pod, Core Rueckengurt, Comfort
Massagegeraet, Calm Gewichtsdecke, Recovery Kompressionsstruempfe, Base
Kompressionssocken, dazu Barfussschuhe. **Das Nackenstuetzkissen hatte eine
frische Bild-Ad mit 28.229 euReach und +18.836 in sieben Tagen.** Es faellt
trotzdem dreifach durch: Start 04.11.2026 und damit 34 Tage alt, die Page hat
genau 1 aktive Ad, und der Shop ist eine Dachmarke mit Produktlinie.

Die Advertorial-Fronten dazu: `schlafkissen-testsieger.de`,
`kompressionssocken-testsieger.de`, `meingesundheitsmagazin.de`. Namen im
Testsieger-Stil sind also kein Kein-Brand-Signal.

Ebenfalls bestaetigt: `relivex.com/products.json` zeigt **96 SKUs, alle vendor
ReliveX**, Shopify 682 gegen funnelish 0, mit Abo und eBook. `groundingwell.com`
hat 138.270 Likes und 105.181 Instagram-Follower.

### Neues Betreibernetzwerk CH: `milaweber.com`

Selbst geprueft: `shop.milaweber.com/products.json` HTTP 200, **33 SKUs, vendor
einheitlich "Mila Weber", aber jeder Titel ein eigener erfundener ™-Name**:
Curalyn™, Apivena™, ZehTape™, Quitora™, Caldero™, Levia™, Nervara, Violuxe™,
Genurel™, LUNEX™, VELISSE™, Flexora™, Vareoo™, Respirae™, EDELYS™, GumProtect™,
DermaShield™, Velodent™, Venara™ und weitere. Preisband CHF 30 bis 50.

Das ist dasselbe Muster wie `caelawellness.com` mit 349 SKUs unter Vendor
"Caela Wellness": **ein einheitlicher Vendor-String mit lauter eigenen
Produktnamen ist Betreibernetzwerk, keine Dachmarke.** Der Vendor ist hier nur
der Kontoname des Shops. Unterschied zu ZYVO: dort traegt jeder Titel selbst
den Markennamen.

Page "Mila Weber", 59 Likes, erstellt 09.03.2026, 70 aktive Ads mit **+37 in
sieben Tagen**, 51 aktive Unique Ads mit +27. Der Betreiber skaliert gerade,
nur in CH.

### ZehTape™, Hallux-Valgus-Tape, der beste CH-Fund

Vorgeschnittene Kinesio-Tapes gegen Hallux valgus, CHF 35 statt 70, 20 Stueck,
haelt 3 bis 5 Tage. Painpoint woertlich: "Du hast einen Hallux valgus. Und
ungefaehr 20 Paar Schuhe, die du nicht mehr anziehen kannst."

11 frische Ads, Start 02.12. und 07.12.2026, alle lastSeen 07.12.,
activeDuplicates 1 bis 2, davon 2 Bild.

Selbst mit curl geprueft, **mit einer Abweichung zum Sucherbericht**:
`milaweber.com/ZehTape/adv` gibt 200, 47.496 Byte, funnelish 23 gegen shopify 8.
`milaweber.com/ZehTape/sp` gibt 200, 68.894 Byte, funnelish 38 gegen **shopify
41**. Der Sucher hatte fuer die Sales-Seite shopify 0 gemeldet. Die
Shopify-Treffer erklaeren sich durch den Checkout ueber `shop.milaweber.com`,
Funnelish ist auf beiden Seiten vorhanden.

**Woran es scheitert: `euReach` ist bei allen 11 Ads `null`,** die Ads laufen
nur in CH. Nach Abschnitt 24 in der korrigierten Fassung gibt das keine Zeile,
solange keine EU-Parallel-Ad ueber 10.000 existiert. Watchlist mit Nachmessen,
ob der Betreiber nach DE oder AT ausrollt.

### PureBreathe™, der Koenigskerzen-Inhalator endlich auf echtem Funnelish

`prodigyberlin.de/purebreathe/ca`, HTTP 200, 399.540 Byte, funnelish 65 gegen
shopify 3. Das ist derselbe Produkttyp wie InhaleMax, der am 07.12. als UNKLAR
endete, weil `offer.vitalexperte.com` Shopify mit GemPages war (funnelish 0
gegen shopify 297). **Hier laeuft er sauber auf Funnelish.**

76 frische Ads, Start 10.11. bis 07.12.2026, alle lastSeen 07.12., davon 26 Bild
und 50 Video. **Die staerkste frische Bild-Ad hat 44 euReach**, die staerkste
frische Video-Ad 406. Die einzige Ad des Funnels ueber 10.000 hat 63.176, startet
aber am 18.07.2026 und ist damit 143 Tage alt. Sie laeuft noch.

Fake-Autorin "Anna Schneider", Fake-Aerztin "Dr. Lena Hoffmann". Der Brand-Test
ist unvollstaendig: die Sales-Seite unter `/purebreathe/sp` gibt 404, die
Checkout-Domain war nicht auffindbar, `products.json` nicht erreichbar.

Der Koenigskerzen-Inhalator laeuft damit bei **drei** Betreibern gleichzeitig:
PureBreathe, InhaleMax und Revair. Das ist das einzige echte Geraet im
Dropshipper-Muster im deutschen Markt.

### Zweites Netzwerk CH: `mynuvira.ch`

Pages "Wohlzeit Schweiz", "Schweizer Lebensgefuehl", "Swiss Dermatology
Institute" (268 Likes). Produkte SnoreRelief, DentureFit (dasselbe wie
Microvia), LungCare, FreshHome. SnoreRelief hat nur 1 frische Ad, euReach null.

### Ein Fund, der die Pflicht zum products.json-Test beweist

`milaweber.com/Gelenkfit` sah nach einem Gelenk-Gadget aus und hatte 13 frische
Ads. `products.json` sagt woertlich: **"Kollagen-Tropfen fuer Hunde mit
Speckgeschmack"**. Tierbedarf und Supplement, also doppelt raus. Ohne den Test
waere das als Gelenk-Kandidat durchgegangen.

## Das AfterLib-Sprach-Tag haengt nach, gemessen am 09.12.2026 (PL)

Ein Sucher hat fuer `language pol` ueber alle Zeitfenster **0** Treffer mit
`created within 21/28` bekommen, obwohl `country exact PL` frische polnische
Ads zeigt. Die juengste Ad mit Tag `pol` war 09.11.2026 gestartet, waehrend
`country exact PL` + 28 Tage polnische Ads vom 12.11.2026 lieferte. Das
Sprach-Tag scheint rund 30 Tage nachzuhinken oder wird nicht zuverlaessig
vergeben.

**Folge fuer Rezept A1 (Hauptdurchgang mit `language` + `created within
21/28`):** bei einem Markt, der ploetzlich 0 liefert, zusaetzlich mit
`country exact <Land>` + demselben Datumsfilter pruefen und die Sprache am
Ad-Text (`advertiserContent.body`) selbst verifizieren, bevor der Markt als
leer gilt. Ob andere Sprach-Tags dieselbe Verzoegerung haben, ist nicht
gemessen.

**Separat gemessen, unabhaengig vom Tag-Problem: Polen hat aktuell praktisch
keinen polnischsprachigen Funnelish-Bestand.** Ueber alle Zeitfenster und
beide Suchwege (language und country) liegt die staerkste polnische Ad bei
1.456 euReach. Polnische Health-Angebote laufen in AfterLib auf Shopify/eigene
Shops, nicht auf Funnelish-Advertorials. PL fuer das Ziel "20 Produkte" nicht
mehr einplanen, der Ausfall muss ueber einen anderen Markt ausgeglichen werden.

## Netzwerk-Katalog-Mining, gemessen am 09.12.2026

**UK-Ads (country exact GB) haben in AfterLib praktisch keinen messbaren
euReach**, auch bei starken, laufenden Funnelish-Ads (gesehen: 0 bis 4.577
bei reiner GB-Zuordnung). Viele UK-Funnel zeigen `euReach: null`. Betreiber
fahren UK-Produkte sichtbar parallel über eine **IE-Ad** (Irland), die wie
gewohnt gewertet wird. Für UK-Funde ab jetzt zusaetzlich `country exact IE`
suchen und per Link/Page auf die UK-Domain abgleichen, nie allein ueber GB.

**hverdagskomfort.dk / skandilivsstil.dk / elaracare.de**: Das Netzwerk hat
seit ca. September/Oktober 2026 keine frischen oder kuerzlich ausgelaufenen
Ads mehr (Fenster 1 und 2 aus Abschnitt 29.1 leer), nur noch das
Saison-Fenster Nov/Dez 2025 hat Bestand, und nur in DK/Daenisch. products.json
gibt bei hverdagskomfort.dk und skandilivsstil.dk HTTP 406 (SKU-Liste daher
nur ueber Landingpage-Pfade in AfterLib zu ermitteln), bei elaracare.de HTTP
200 mit 186 SKUs, Vendor "Elara Care". Schwester-Domain **voxosa.dk** ueber
die Page "Ella Sørensen" laeuft nur als reine Shopify-Produktseiten ohne
Advertorial.

**serenwell.com**: Shopify-Shop ist seit spaetestens 09.12.2026 abgeschaltet
(`/products.json` gibt HTTP 402 "Unavailable Shop", auch `/collections/all`
und die Sitemap). Die Funnelish-Funnel selbst laufen weiter, aber **nur unter
www** (`www.serenwell.com/...` 200, ohne www 402). Alle Ads mit `link contains
serenwell.com` gehoeren zu den Pages "Serenwell" (zwei Page-IDs) und "Tohtorin
Neuvot" (FI/NO). Die Page "Energibloggen" auf bodynity.com gehoert **nicht**
zu Serenwell, das war eine Fehlzuordnung aus einem frueheren Lauf.

**bodynity.com ist tot**: `www.bodynity.com` liefert ein SSL-Zertifikat fuer
`*.funnelish.com`, das nicht zum Hostnamen passt, die Root-Domain gibt einen
Handshake-Fehler. Kein Funnel dort laedt. Bei Hoegoa/Energibloggen trifft das
dieselbe Beobachtung.

**Hypothese, nicht bestaetigt:** glowyft.com/.co, bodynity.com und serenwell.com
koennten zum selben Betreiberverbund gehoeren (gleiche Ad-Vorlage, derselbe
Produktname Livion™ auf glowyft und bodynity).

**vitalexperte.com**: Betreibernetzwerk mit 222 SKUs. Praktisch der gesamte
Bestand dieser drei Domains (vitalexperte, glowyft, bodynity) ist bei J9
bereits bekannt oder abgelehnt; als Quelle fuer neue Kandidaten weitgehend
abgegrast (Stand 09.12.2026).

## Zwei Fallstricke bei der Abo-Pruefung auf Shopify, gemessen 09.12.2026

"rewards"-Treffer im Shop-HTML sind oft nur die Warenkorb-App UpCart
(rewardsTiers, rewardsBarBackgroundColor), ein Gratisversand-Fortschrittsbalken,
kein Treueprogramm. Ob ein Abo wirklich existiert, zeigt erst
`selling_plan_groups` und `requires_selling_plan` in `/products/<handle>.js`.
Erst dieses Feld als Beleg fuer ein Abo-Signal nach Abschnitt 28 nehmen.

Eine Shopify-Domain kann beim ersten Abruf eine Cloudflare-Bot-Challenge (403,
ca. 12 bis 13 KB) zeigen und wenige Minuten spaeter mit einem Browser-User-Agent
normal laden (200). Das ist nach Abschnitt 21b eine vorübergehende Sperre, kein
Beleg fuer einen toten Shop. Bei Bot-Challenge einmal mit Browser-User-Agent
erneut versuchen, bevor der Funnel als tot gilt.

## Oestliche und suedoestliche EU-Maerkte ohne Funnelish-Bestand, gemessen 09.12.2026

**Polen, Griechenland, Rumaenien, Tschechien und Ungarn haben praktisch
keinen aktiven landessprachigen Funnelish-Bestand.** Fuer jeden Markt einzeln
mit `country exact` UND `language` sowie mit und ohne Reach-/Datumsgrenze
gegengeprueft (nie Laender kombiniert). Lokale Dauerlaeufer in diesen
Nischen existieren, laufen aber auf Shopify/WooCommerce-Produktseiten statt
auf Funnelish, und faellen damit an der Funnelish-Pflicht (Abschnitt 6b).
Fuer Griechisch gibt es in AfterLib ohnehin nur den Sprachcode `ell`, keinen
Code `gre`. Diese fuenf Maerkte fuer das Ziel "20 Produkte" nicht mehr
einplanen, der Ausfall muss ueber andere Maerkte ausgeglichen werden.
**UK/IE bleibt unklar** (reiner UK-Reach misst praktisch nicht, siehe oben);
dort lohnt ein gezielter IE-Lauf, kein genereller Ausschluss.

## Weitere Netzwerke und ein Berichtsfehler, gemessen 09.12.2026

**Sheet-Zeile vs. laufende Nummer:** Mehrere Sucher haben beim Zitieren von
Tabs im Funnel Sheet die laufende Nummer aus Spalte B genannt statt der
echten Sheet-Zeile (z. B. "FI Zeile 74" statt der tatsaechlichen Zeile 78).
**Beim Verweis auf eine Zeile im Funnel Sheet immer die echte Sheet-Zeile
angeben, nicht die Nummer aus einer Inhaltsspalte.**

**voxosa.dk** ist die Checkout-Domain hinter hverdagskomfort.dk und
skandilivsstil.dk: 71 SKUs, Vendor "Voxosa", aber jeder Titel ein eigener
erfundener Name (Nervero, Lungero, Ledara, Liftara, Lymfara, Strømara,
Renhud, ...). Betreibernetzwerk, keine Dachmarke. Mehrere Funnels dieses
Netzwerks tragen deutsche Template-Reste ("Dizzora", "HautKlar™") aus einer
frueheren Lokalisierung, beim Nachbau nicht uebernehmen.

**vita-trends.com** (AT/DE) faehrt mehrere Funnelish-Produkte (HämorFrei,
OptiRoll, MilbenBlock, Nervana, GeoTrack, ElecSave) ueber Personen-Pages mit
sehr wenigen Likes. heilpraktikerzentrum-berlin.de und gesundheit-deals.de
sind Fronts fuer die Brand Veda Naturals (schon abgelehnt).

**hildas-waren.de** ist ein Netzwerk mit ueber 250 SKUs, Checkout ueber
lucylene.com, durchweg eigene TM-Namen je Titel.

**Auffaelliger gemeinsamer Stichtag:** Sehr viele DE/AT/CH-Funnelish-Ads im
Saisonfenster zeigen `lastSeenAt` exakt 10.09.2026. Vermutlich ein
Crawl- oder Abschaltdatum von AfterLib oder der Betreiber, nicht belegt als
Kontosperre.

## Korrektur zu vita-trends.com, gemessen 09.12.2026

vita-trends.com ist **kein** Fall fuer die Bot-Challenge aus Abschnitt 21b.
HTTP 402 heisst dort, der Shopify-Shop ist geschlossen; die www-Variante gibt
Cloudflare-Fehler 1000 ("DNS points to prohibited IP"). Beides ist endgueltig,
kein vorübergehendes Sperrmuster. Das Netzwerk faehrt mehrere Wegwerfdomains
mit Fake-Arzt-Personas: vita-trends.com, pharmalora.com, lutivia.com,
nordfarsk.com, karlundlina.de/meinkarlundlina.de, modernbeautyblog.com,
norivana.com. Bekannte Produkte darauf: HämorFrei, OptiRoll, silkaderm,
nervana, vermutlich dentora.

## Norwegen und das mooinatuurlijk-Netzwerk, gemessen 09.12.2026

NO-only-Ads haben wie CH/UK `euReach: null`. Bei `country exact NO` ohne
Filter erreicht man bei 100 Ads schnell die Lesegrenze (hier: Ads vom
17.11. bis 07.12.2026, Fenster 2 und 3 aus Abschnitt 29.1 damit noch nicht
abgedeckt). Rund 60% des sichtbaren norwegischen Funnelish-Bestands stammt
von einem einzigen Netzwerk: mooinatuurlijk.com (Pages "Dr. Parker", "Dr.
Carmel", "Mr. Andersen", "Dr. Alban"). **Aqeron™** (Hoerspray gegen Tinnitus)
laeuft dort als Pfad `b497hrngspry` und parallel bei **eluricia.com** (DE/CH,
Page "Dr. Rein") unter demselben Pfad-Code. eluricia.com gehoert damit zum
mooinatuurlijk-Netzwerk. Aqeron ist Watchlist (beide Maerkte seit Ende
Oktober/Anfang Dezember 2026 aus, kein euReach ueber 10k).

## rubelena.com komplett abgeschaltet, gemessen 09.12.2026

rubelena.com ist ein DE/AT/CH-Netzwerk mit rund 34 eigenen ™-SKUs (OxiPure,
ArthroFix, PlaqueFree, ClearSpot, NervaCure, CardioFlow, CortiFix,
LymphFlow, VenoFree, EarFree, ThroatFix, CollaFirm, CandiBalance, GumGuard,
DermaFirm, OralFresh, HeelGuard, BreathFresh, UroFree, FlexiFree, migracalm,
DermaLift u.a.) und ueber 29 Fake-Pages. Seit 05. bis 14.09.2026 komplett
aus (0 aktive Ads, passt zum Stichtag 10.09.2026). www-Zertifikat passt
nicht zur Domain (SSL-Fehler wie bodynity.com), ohne www 404 auf allen
Pfaden, products.json gibt eine Bot-Challenge. Als Quelle fuer Modus `neu`
abgegrast, nur noch fuer Modus `ads` (Creative-Archiv) nutzbar.

## castalux-Verbund weiter kartiert, gemessen 09.12.2026

Neue Schwesterdomain **luvaluxe.com** (BE): teilt Pages mit castalux.com,
Wurzel 404 mit 180.262 Byte (bekannte Netzwerk-Parkseite), products.json
406. SKUs: affinera, anaboost, babybobby, DentiFix, dermaunder, diascan,
ecoheat, ecowatt, fueledge, GLPVita, herbapower, oravive, ozempil,
radarguard, respirebien. **elara-essence.com** teilt SKUs mit castalux und
luvra.it.com (ozempil, diabecheck, maxorien, alko/alkostop), Zugehoerigkeit
zum Verbund ist eine Hypothese. **castalux.com ist als Quelle fuer Modus
`neu` abgegrast:** J9 hat daraus schon tinnix, ozempil, joypretty, microvia,
ceylon, nervemag, neurivane und Arterion. Heute laufen dort nur noch
Microvia und Marivo (beide Video oder schon bekannt).

## ceravix/puraglory/kelia-Verbund, gemessen 09.12.2026

**kelia.nl ist tot:** www liefert ein Zertifikat nur fuer `*.funnelish.com`,
ohne www eine Bot-Challenge. **puraglory.com** gehoert zum selben Verbund wie
glowicia.com und ebellita.com (alle drei ueber Page "Audrey Morris"
bespielt), Wurzel 404 mit 180.262 Byte. **AlkoStop™ auf puraglory.com ist
die Quelle unseres eigenen Winners DrankVrij™** (Funnel Sheet NLBE Zeile
122, Code 120).

**Wichtige Zaehl-Lektion:** AfterLib kann dieselbe Meta-Ad (gleiche
`adLibraryId`) unter zwei verschiedenen AfterLib-Ad-IDs fuehren. Beim
Zaehlen auf das 3-Ads-Minimum immer nach `adLibraryId` deduplizieren, sonst
wird ein Pool faelschlich als ausreichend gezaehlt.

## Drei weitere Pruef-Lektionen, gemessen 09.12.2026 (LymphaOff)

1. **Cart-Link vor dem Urteil aufrufen:** Lander-Bestellbuttons zeigen auf
   `/cart/<variant>:1`. Antwortet der Shop dort mit HTTP 410 ("Le lien
   n'existe plus" o.ä.), ist das Produkt aus dem Shop entfernt, auch wenn
   der Funnel selbst noch 200 gibt.
2. **AfterLib-Doppeleintraege** (gleiche `adLibraryId`, zwei Ad-IDs) lassen
   sich hart belegen, indem man die Vorschaubilder herunterlaedt und den
   md5-Hash vergleicht. Byte-identisch heisst: dieselbe Ad, nur einmal zaehlen.
3. **products.json ohne www abfragen**, wenn die www-Variante 403/406 gibt.
   Schon bei caelawellness und jetzt bei puraglory.com war die non-www-Version
   die, die den SKU-Katalog wirklich zeigt.

# ProstaVita/SnoreEase-Lauf (zenicx/orviene/izumax/aestevi), 09.12.2026

Betreibernetzwerk um travkko, welnessafit, viorita, pharmaxtra, zenicx,
sundhedsblog, veloruna. ProstaVita™ (191 SKUs viorita, 250 SKUs pharmaxtra,
55 SKUs zenicx, je eigener TM-Name pro SKU) ist Betreibernetzwerk, keine Brand.

products.json bei bewegungsmeister.de und alluria.de: mit Safari-UA 403, mit
Chrome-UA (Windows) plus Accept text/html,application/json plus
Accept-Language de-DE **ohne** www dann 200, mit www 406. Also beim
products.json-Check UA und Accept-Language zuerst variieren, bevor eine Domain
als unerreichbar gilt (ergaenzt die bestehende www-Falle).

travkko.com ist ueber den Proxy nicht erreichbar (502). zenicx.com/NL-prostavita/artikel,
zenicx.com/NL-snoreease/artikel und zenicx.com/SnurkStop/sp2 sind alle 404.
alluria.de/snoreease/p1 leitet auf bewegungsmeister.de/snoreease/p1 um, beide
Shops gehoeren zusammen (Vendor-Mix Alluria/Bewegungsmeister).

# viorita.com/vitalaura.dk-Mining, 09.12.2026

vitalaura.dk ist komplett NXDOMAIN (mit und ohne www). Jeder Funnel auf dieser
Domain ist tot, die Domain taugt nur noch als Ad-Pool-Quelle fuer andere
Betreiber desselben Produkts.

Weitere tote Betreiber, selbst geprueft: uppercure.com (SSL-Zertifikat von www
passt nicht zum Host, ohne www kommt eine Bot-Challenge 403), saventiq.com und
neviocare.com (NXDOMAIN), nervena.com und eirevita.com (Verbindungsabbruch/Reset).

**Funnelish-Titel-Falle, neu:** bei mehreren Funnelish-Funneln ist der
HTML-Seitentitel ein Template-Rest von einem ganz anderen, frueher auf
derselben URL-Vorlage gebauten Produkt (amoresh.com/DearEar: Titel "Advertorial
VeryCalm l Anti-Stress", Inhalt ist das DearEar-Ohrspray-Advertorial;
wohlseinmarkt.de/slimfast: Titel "Eltern & Kinder", Inhalt ist das
SlimFast-Pflaster-Advertorial). Der reine Titeltest (siehe P1/Dachbrand-Test)
ist bei Funnelish-Templates allein nicht zuverlaessig, den tatsaechlichen
Seiteninhalt immer selbst lesen, nicht nur den Titel.

**Markenrisiko SlimFast:** SlimFast ist eine real existierende, etablierte
Diaet-Marke. Ein Betreiber (myrsta.dk) schreibt explizit "SlimFast®" mit
Markenzeichen am Produkt. Klares Brand-Signal nach Regel 3, bei jedem
Abnehm-Pflaster/-Produkt mit diesem Namen prüfen.

# Dauerlaeufer-Falle im Modus saison, 09.12.2026

Bei NeuroHeal, DearEar und SlimFast (vitalaura/beter-leven/vitasund/amoresh/
wohlseinmarkt-Netzwerk) lagen zwar mehrere Bild-Ads im Fenster von Abschnitt
29.1 Bedingung 3 (Start Nov/Dez 2025), aber das Produkt selbst lief schon
Monate frueher (SlimFast seit 17.03.2025, NeuroHeal seit 21.07.2025, DearEar
seit 29.07.2025, jeweils per get_ad auf eine fruehere Ad belegt). Das sind
Dauerlaeufer mit einer Dezember-Werbewelle, kein echter Saison-Launch.

**Darum vor jedem Saison-Fall pruefen: laeuft die aelteste bekannte Ad dieses
Produkts (Page-Historie, nicht nur die Pool-Ads) schon vor dem Fenster?** Wenn
ja, ist das Produkt kein neuer Fund fuer Modus saison, auch wenn einzelne Ads
zufaellig im Fenster liegen. Offene Frage an Jeannine, ob Bedingung 3 pro Ad
oder pro Produkt gilt, siehe j9-produkt-kriterien.md.

Die Domains beter-leven.com, vitasund.com, amoresh.com und wohlseinmarkt.de
gehoeren zum selben Funnelish-Netzwerk mit der 180.262-Byte-Parkseite
(vitalaura.dk, siehe oben) und sind J9 teilweise schon bekannt (Funnel Sheet
NLBE Zeilen 3, 13, 19, 20, 36, 95).

**Dedupe-Typ "gleiche Ad" und "gleiches Advertorial-Textgeruest":**
NeuroHeal und unser eigenes NeuroSooth teilen exakt dieselbe Bild-Ad
(Illustration, nur Sprache getauscht). DearEar und unser eigenes Audivelle
teilen denselben Advertorial-Text (HNO-Aerztin, Cochlea-Zellen-Story), nur der
Wirkstoff ist ausgetauscht (Arnica statt Ginkgo). Beides zaehlt als "haben wir
schon", auch ohne identische Verpackung.

# NO-Fortsetzung, 09.12.2026: 0 Kandidaten, Bestand erschoepft fuer dieses Fenster

NO-Bedingung 2 aus 29.1 (Start vor dem Stichtag, lastSeen innerhalb 14 Tage):
kompletter Bestand sind **10 Websites, hasMore false**, keine davon Gesundheit
mit EU-Parallel-Ad ueber 10k. Bedingung 3 (Saison) hat 25+ Websites (Seite 2
ungelesen), aber bei allen bisher gepruefte keine EU-Parallel-Ad im Fenster
ueber 10k. Messung D (Sprachtest ohne Grenzen) zeigt 20+ Websites, der
norwegische Funnelish-Bestand ist also nicht leer, sondern durchweg zu alt
oder ohne EU-Reach-Nachweis.

**Effizienzgriff fuer NO (und jeden euReach-null-Markt):** sortBy audience_reach
ist bei rein nationalen Ads wirkungslos (euReach null). Besser: zuerst alle
Domains aus dem Sprachlauf sammeln, dann **eine gebuendelte** link-contains-
Abfrage mit allen Domainnamen plus reach>=10000 fahren, statt jede einzeln zu
pruefen. Spart Reads (hier 12 Domains in 6 statt 12 Aufrufen abgeklaert).

Offen fuer einen Folgelauf: Seite 2 von Bedingung 3 und Seite 2 von Messung D
sind ungelesen.

# Netzwerk-Mining glow-elle/meloina/caelawellness/milaweber/zyvo, 09.12.2026: 0 Kandidaten

Alle fuenf Domains gepruefte Betreibernetzwerke bzw. eine Dachmarke, keiner
lieferte einen neuen Kandidaten im Fenster 29.1.

**caelawellness.com ohne www leitet jetzt auf sophie-wellness.com um**, dort
liegt derselbe Katalog mit mind. 250 eigenen TM-SKUs (mooinatuurlijk-Verbund).
Der b029bell-Produktcode (Bellavren, Bienengift-Falten-Serum) laeuft parallel
auch auf luminor-beauty.com (FI, Page "Dr. Brid") und femilins-uk.com
(GB/US, Page "Dr. Siam") – alle drei gehoeren zum selben Netzwerk. Bellavren
ist dasselbe Produkt wie J9s eigenes HuidVast™ (Funnel Sheet NLBE Z.155),
Dedupe, zusaetzlich Risiko: Ad-Bild zeigt die Verpackung der echten Marke
"bedrop BEAUTY".

milaweber.com (30 SKUs, eigene TM-Namen, Betreibernetzwerk) faehrt alle
aktiven Produkte ausschliesslich in CH, euReach dort durchgehend null, keine
Parallel-Ad in einem anderen Land gefunden (Gegenprobe: link milaweber.com +
lastSeen 14 + country not CH = 0 Treffer). Damit keine Zeile nach Abschnitt 24.
Neue SKUs im Katalog seit dem letzten Blick: NovaDrive™, Curalyn™, Apivena™.

meloina.com fuehrt Hausmerch unter eigenem Namen ("Meloina Mössa/Hoodie/Tee"),
das ist ein Dachmarken-Indiz trotz 45 SKUs mit Einzelnamen. J9 hat den Bestand
ueber den Funnel Sheet Tab FI (12 Produkte) bereits weitgehend abgegrast, als
Quelle fuer Modus neu gilt die Domain als erschoepft.

zyvo.de ist eine echte Dachmarke (jeder Produkttitel beginnt mit "ZYVO®"),
bestaetigt den Befund vom 08.12.2026, sofort ausgeschlossen.

# DE/AT/CH Bedingung-1-Refresh, 09.12.2026: 0 Kandidaten

In den letzten 2 bis 8 Tagen ist in DE, AT, CH keine neue frische Bild-Ad
ueber 10k dazugekommen, die nicht Marke, Haushalt oder gesperrte Nische ist.
Fast alle frischen Bild/dco-Ads sind Marken-Fronten (mellownoir, Sandhya,
Veda Naturals, ShinyHair, Myko). Fast alle frischen Video-Ads sind Tests ohne
Bild-Pendant.

**angebot.mellownoir.de stellt allein ~45 der 50 frischen Bild/dco-Ads in DE.**
Ein Bild-Durchgang in DE braucht ab jetzt sofort `link notContains mellownoir.de`,
sonst ist die erste Ergebnisseite verbraucht.

**Neue Haushalts-Front:** kuechen-check24.de (Messerset, Page "Küchenkompane",
444 Likes aber 34.476 Instagram-Follower), auf die Ausschlussliste.

# FreshHush/DentuLock final geprueft, 09.12.2026: beide NEIN

**FreshHush** (elara-essence.com): Wurzel ist eine Parkseite (404, 180.262
Byte), FreshHush ist aus dem Katalog genommen, alle 5 gefundenen Funnel-Domains
(elara-essence.com, spreach.de, zoharit-shop.com, luminlife.nl, zynvora-shop.com)
geben 404 oder Timeout. Keine Ad seit 10.09.2026 aktiv. Keine der 10 Ads ueber
10k nennt Pilz/Mykose, die Ads zielen auf allgemeinen Intim-Juckreiz/Trockenheit.

**Netzwerk-Verbindung bestaetigt, vorher nur Hypothese:** die Page "Holistic
Health with Dr. Bell" bespielt laut get_page sowohl elara-essence.com als auch
zynvora-shop.com als auch tomanolar.com. tomanolar.com ist J9s eigene Quelle
fuer RoamiFi (Funnel Sheet NLBE Z.7). Damit gehoeren elara/zynvora/tomanolar
zum selben Betreiber-Verbund.

**spreach.de hat keinen Funnelish-Tag** (get_ad meldet nur shopify), obwohl es
zum selben Netzwerk-Fundus gehoert. AfterLib-Technology-Tags sind pro Domain zu
pruefen, nicht pro Netzwerk zu unterstellen.

**DentuLock** (xn--glna-1ra.com/Glüna, norgeroots.com, zenicx.com): inhaltlich
dasselbe Produkt wie J9s eigenes Microvia/Oralhoe/Protara (Produktfunde Z.18,
thermoplastischer zinkfreier Prothesenhaftstreifen, 3-5 Tage Halt, "in einem
Stueck entfernbar"). Alle Bestell-Buttons fuehren auf 404, keine Ad seit
09.09.2026 aktiv. Page "Bloomvita" (17.984 Likes) taucht wiederholt als
Ausschlussgrund auf (schon bei LungClear, Produktfunde Z.8).

**Moeglich verwandt, nicht bestaetigt:** DentiLock™ (andere Schreibweise, ab
02.09.2025 bei lismontano.com in AT/CH/DE) koennte dasselbe Produkt sein wie
DentuLock. Nur als Video gelaufen, euReach 488/242, nicht weiter verfolgt.

**Risiko-Pattern:** DentuLock-Advertorial setzt echte Fremdmarken (Fixodent®,
Poligrip®) mit Gesundheitsschaden-Behauptungen herab ("zinkbedingte
Nervenschaeden, Klagen gegen Pharmakonzerne"). Das ist ein Abmahnrisiko, auch
wenn das eigene Produkt keine Brand ist.

# IT Bedingung-2-Vertiefung, 09.12.2026: 0 Kandidaten, IT fuer Bedingung 1+2 erschoepft

Gesamter live gesehener IT-Funnelish-Bild-Bestand ueber 10k mit lastSeen
innerhalb 14 Tagen sind nur 6 Domains (livebetter.eu, ecolino.it,
rotafixitalia.com, trydepura.it, tryasuno.com, snoli.it), alle schon
abgelehnt oder im Sheet (Elitary Derma). Bedingung 1 und 2 damit erschoepft.

**Italienisches Fake-Arzt-Netzwerk gefunden** (Muster "Nutrizionista"/"Dott.ssa"):
nutrizionistaranieri, jessicabaroni, nadiagreco, elisaferrara, magdaborrelli,
chiaraliguori, silvialocatelli, elisabettamonti, nutrizionistabianchini,
esteticamonteleone. Produkte Notturna, SnellaMed, Folixan, Ambra d'Oliva,
Reach bis 1,6 Mio, aber alle Pages 0 aktive Ads, lastSeen 10.2026. Fast nur
Abnehm-Supplements/Seren, fuer Bedingung 3 nur bedingt brauchbar, noch nicht
einzeln auf das Fenster geprueft.

**Leads fuer einen IT-Saison-Lauf (Bedingung 3), noch nicht geprueft:**
orthotal.com/Orthocintura (Ischias, nur Video, 793.596, Start 05.12.2025,
Page "Beschwerdelos" 7.197 Likes), fioreluxe.com/Elycura (Sehkraft, Bild,
657.732, aber Start 07.2025, vor dem Fenster), ortolex.com (dco, 1.134.508,
Start 09.2025 vor dem Fenster, Page 16.063 Likes, Brand-Verdacht).

# ES-Saison-Vertiefung zenicx/norgeroots/recomendacionesdeana, 09.12.2026: 0 Kandidaten

recomendacionesdeana.com ist NXDOMAIN. norgeroots.com ist bis auf /NicoZen
komplett tot (einheitliche 404-Seite, 96.749 Byte). zenicx.com/lidlyft/adv und
zenicx.com/HerbaflexNL/adv1 leben noch. zenicx.com/products.json gibt eine
Bot-Challenge (403).

**Grenzfall LidLyft** (Creme gegen haengende Augenlider, zenicx.com/lidlyft/adv,
ES): nur 2 Bild-Ads ueber 10k im Fenster (29.690 und 21.641, Start 07.12.2025),
unter dem Minimum von 3. Dauerlaeufer-Verdacht: Advertorial trägt ein Datum
04.08.2025 und einen deutschen Template-Rest im Titel, vermutlich gab es eine
fruehere DE-Fassung. Noch nicht per get_ad bestaetigt (Lesegrenze erreicht).
Fuer einen Folgelauf: link contains lidlyft ohne Datumsgrenze, um Dauerlaeufer
und dritte Ad zu pruefen.

**Lead fuer einen kuenftigen NL-Sucher:** im zenicx-NL-Bestand liegen
ungeprüfte Saison-Bild-Pools: Pulmovita (29.132), Breathease (29.172),
zenic-patches (19.464). Noch nicht einzeln auf Dedupe/Fenster geprueft.

# IT Nutrizionista/Dott.ssa-Netzwerk, 09.12.2026: fuer Bedingung 3 erschoepft

11 Domains (nutrizionistaranieri, jessicabaroni, nadiagreco, elisaferrara,
magdaborrelli, chiaraliguori, silvialocatelli, elisabettamonti,
nutrizionistabianchini, esteticamonteleone, slimpharmacosmetics), alle
Funnelish, Fake-Arzt-Personas mit 403 bis 7.862 Likes. Bild-Bestand im
Saisonfenster (25.10.2025 bis 10.01.2026, Reach ab 10k): nur **3 Ads auf dem
gesamten Netzwerk**, hasMore false. Ambra d'Oliva ist der einzige echte
Saison-Launch (27.10.2025), hat aber nur 1 Bild-Ad im Fenster (Minimum 3
verfehlt). Folixan, Notturna/NotteSnella und SnellaMed sind Dauerlaeufer seit
Mai/August/Oktober 2025, nur mit einer Dezember-Werbewelle (Dauerlaeufer-Falle,
siehe oben).

**Alle Netzwerk-Funnel sind tot:** curl-Fehler 60 ("no alternative certificate
subject name matches") auf allen geprueften Pfaden, gleiches Muster wie
bodynity.com und kelia.nl (SSL-Zertifikatsmismatch als Totsignal).

**Offene Frage an Jeannine, noch nicht entschieden:** zaehlt ein Launch Ende
Oktober (27.10.2025, Ambra d'Oliva) zu "November/Dezember 2025"? Fuer dieses
Produkt aendert die Antwort nichts (scheitert ohnehin am Ad-Minimum und am
toten Funnel), aber die Frage kann bei einem kuenftigen Kandidaten relevant
werden.

# zenicx.com NL/BE Saison-Pool, 09.12.2026: fuer Modus saison erschoepft

Gesamter Fensterbestand (67 Ads, hasMore false, Start 25.10.2025 bis
10.01.2026, Reach ab 10k): alle Produkte sind entweder Dauerlaeufer (Pulmovita,
Breathease, HerbaflexNL, Nicora, NicoZen), haben zu wenig Ads (zenic-patches)
oder sind Dedupe (Thyroherb, Arterion). Die Leads Pulmovita/Breathease/
zenic-patches aus dem vorherigen Eintrag sind damit erledigt.

**Netzwerk-Beleg zenicx/viorita:** Pulmovita laeuft parallel bei ariqora.com,
viorita.com, zenicx.com (404), lonetela.com (GB) und sevenonsix.com (CA).
Nicora laeuft parallel bei uk.buvela.com, lonetela.com, shopbiocure.com
(DE/AT) und zenicx.com.

**Zu pruefen:** moegliche Zeilenzaehlungs-Abweichung im Funnel Sheet Tab FI
(Optivara laut diesem Lauf Zeile 25, Suchrezepte nennen frueher Zeile 23).

# FR/BE-FR Bedingung-1-Refresh, 09.12.2026: 0 Kandidaten

Frischer franzoesischer Bestand (Bedingung 1, Start <=21 Tage, aktiv): 18
Websites, hasMore false, keine einzige franzoesische Bild-Ad ueber 10k. Der
Markt testet frisch fast nur mit Video. Laufender franzoesischer Bild-Bestand
ueber 10k ohne Altersgrenze: 7 Websites (Ahead, holystrom, evolve-paris,
nordicbewell, mecindoc, castalux, reveline), alle Marke, Dauerlaeufer oder
schon bekannt. BE-FR liefert 0 franzoesische Treffer ueber 10k, nur NL/EN.

**Neue Marke:** Cellsius (news-cellsius.com, cellsius-shop.com), 13.976 Likes,
Shopify, Advertorial-Fassade ueber Page "Magazine Vivre Sans Douleurs".

**Lead fuer Bedingung 2/3, noch nicht geprueft:** Oceaura (try.evolve-paris.fr/
oceaura/adv, Hautstraffung), Bild-Ad 263.677, Start 29.04.2026, laeuft noch.
Page "Brigitte Mercier" 8.890 Likes. Brand-Test und P1-P5 fehlen noch.

# SE/FI Bedingung-1-Refresh, 09.12.2026: 0 Kandidaten

SE und FI sind fuer Bedingung 1 (Bild-Funnel, frisch, aktiv) erschoepft.
mooinatuurlijk.com/a193-se-leak/z ist derselbe Funnel wie Elurica/FloSecure
(Produktfunde Z.6), kuenftige Sucher sollen ihn nicht erneut als neu melden.
careteq.co faehrt jetzt zusaetzlich Tryggid (Notfall-ID-Anhaenger, SE) neben
LifeSaver, aber nur 1 Ad ueber 10k (Minimum verfehlt).

**Leads fuer FI Bedingung 2/3, noch nicht geprueft:** healio.se/airflow-FI
(1,31 Mio Reach, inaktiv), orthotal (615.987), sorialy/Healvix (246.337,
Vorsicht: Healvix stand in einem frueheren Lauf auf Research-Team "No",
vor erneuter Pruefung abgleichen), vitalfithealth/LiverLux. Alle zuletzt
gesehen bis 15.10.2026, also inaktiv, kommen nur fuer Modus saison in Frage.

# FI-Saison-Leads final geprueft, 09.12.2026: alle vier NEIN

healio.se/AirFlow: Dauerlaeufer seit 2023, Domain ist heute eine Casino-Seite
(Markenwechsel). orthotal: Dauerlaeufer seit Dez. 2024, Research-Team-Sheet
bestaetigt "Yes" (also schon bekannt/genutzt), nur 1 Bild-Ad ohne Advertorial.
sorialy/Healvix: Dedupe bestaetigt ueber identische adLibraryId (1374883753720665)
mit Research-Team Zeile 39 "No". vitalfithealth/LiverLux: Dauerlaeufer seit
09/2025, Funnel ist eine GoDaddy-Parkseite.

**sorialy.com und vitalfithealth.com gehoeren zur selben Page "Terveysvinkit".**
www.sorialy.com ist die bekannte 180.262-Byte-Parkseite, ohne www ein aktiver
Shopify-Shop. LuminAir (sorialy.com/luminair-news-fi) waere ein echter
Dezember-Launch mit 6 qualifizierenden Bild-Ads gewesen, faellt aber ueber
Research-Team Zeile 59 "No" (uppercure.com/luminair) raus.

**Suchfalle:** `link contains "luminair"` trifft massenhaft Lampenshops
("luminaire"). Mit Pfad suchen (z.B. "luminair-news"), nicht nur mit dem
Produktnamen allein.

# Oceaura/evolve-paris.fr final geprueft, 09.12.2026: erschoepft, J9 hat es schon

Oceaura ist bei J9 schon gebaut (Funnel Sheet FRCA Z.60, Success Z.68), und
die aelteste Ad liegt sowieso erst bei 19.02.2026, also ausserhalb jedes
Fensters aus 29.1. evolve-paris.fr (Betreibernetzwerk, 250+ SKUs, Vendor
"Evolve Paris", eigener TM pro SKU, Mode-Shop-Fassade) ist als Quelle fuer J9
komplett abgegrast: mindestens 16 Produkte stehen schon in J9-Sheets
(oceaura, flexisoin, firmea, calmair, primelabs, nicozen, revida, tinniora,
circulibre, smoothix, regardlift, peauclair, tinnirelief, maxerec u.a.). Seit
28 Tagen keine neue Ad auf der ganzen Domain.

**Suchtrick fuer breite Betreiber-Domains:** `link contains` mit Domain+Pfad
in einem String (z.B. "evolve-paris.fr/flexisoin") gab 0 Treffer, obwohl Ads
existierten. Funktioniert hat die Kombination aus zwei separaten `link`-
Filtern (Domain UND Pfad-Token als getrennte contains-Bedingungen).

# DK Bedingung-1-Refresh, 09.12.2026: 0 Kandidaten, erschoepft wie SE/FI/FR/DE/AT/CH/IT

Frischer aktiver daenischer Bild-Bestand ueber 10k (21 Tage): nur 1 Treffer
(Cervaris, orviene.com), schon im Sheet. Das Fenster ist nicht die Ursache
(auch mit 35 Tagen kommt nur ein Haushaltsgeraet dazu). Der Laenderfilter
bringt sonst nur englische EU-weite Marken-Ads.

**dan-Sprach-Tag haengt nicht nach** (anders als PL): `language dan` und
`country exact DK` liefern im 21-Tage-Fenster dieselben Domains.

Fuer DK bleiben nur noch Bedingung 2 und 3 offen, Seite 2 der Messung D ist
ungelesen (Spitze vitalaura 1,66 Mio., healio, emiliakollektiv, komforten,
vistella, sundhedsblog, hverdagskomfort, alle inaktiv seit 10.09.2026 oder
frueher).

# UK/GB Bedingung-1-Refresh, 09.12.2026: 0 Kandidaten, Reach-Null bestaetigt

Kompletter frischer GB-Bild-Bestand (21 Tage): 40 Websites, hasMore false,
genau 1 davon ueber 10k (ultradries.com, EU-weit kumuliert, schon gezeigt).
Gegenprobe: 60 von 60 rein britischen Bild-Ads haben euReach null,
bestaetigt die euReach-null-Regel fuer UK ohne EU-Parallel-Ad. IE liefert
ebenfalls nur ultradries ueber 10k. UK lohnt fuer Bedingung 1 erst wieder bei
einer neuen IE/EU-Parallelwelle.

checkout.ultradries.com faehrt die Dachmarke Ultradries ueber drei
Personas-Pages mit starkem Video-Pool (Top-Video 86.895, +5.313 in 7
Tagen). Korrektur 09.12.2026: Ultradries ist die Ursprungsmarke der
Inkontinenz-Unterwaesche, UraFree (stilso.com) ist die lokalisierte Kopie,
nicht umgekehrt. Fuer Modus ads zu UraFree ist Ultradries trotzdem als
Quelle brauchbar, aber als Dachmarke nie selbst ein Kandidat.

# NL/BE Bedingung-2-Durchgang, 09.12.2026: 0 Kandidaten, abgegrast

NL/BE ist fuer Bedingung 2 (Bild-Ads ueber 10k, ausgelaufen in letzten 14
Tagen) abgegrast. Nur 4 Domains im nld-Sprachbestand ueberhaupt (zanondo,
beautogy, curalishealth, danerra), alle bei J9 schon vorhanden oder abgelehnt
(HearXtreme, Flexi=FlexiVita, QuietMind zu wenig Ads, PuurSkin Dedupe mit
hautglenz velmira).

**Neue Suchfalle:** menstruatietips.nl, incontinentietips.nl und
vrouwenzorgeloos.nl sind Affiliate-/Fremdmarken-Listicles ("Top 3/4 beste
merken", verlinken Amazon mit Affiliate-Tag), kein lokalisierbarer Funnel.
Per link notContains ausschliessen.

Die grossen NL-Dauerlaeufer endeten fast alle 28.08. bis 11.09.2026 in einer
gemeinsamen Abschaltwelle (metavolex NovaHair, soravie NeckFlow, orthotal,
meetnutura SnurkStopper, zovihome, suprey, healo-us AirPhysio, revuna) -
fuer Bedingung 2 zu alt, als Saisonmaterial nur Hypothese.

# DE/AT/CH Bedingung-2-Durchgang, 09.12.2026: 0 Kandidaten, DE-Bild-Bestand komplett erschoepft

Kompletter DE-Bedingung-2-Bild-Bestand (49 Websites, hasMore false): 0
Kandidaten, Rest Marken/Dachmarken/gesperrte Nischen/Dedupe. AT liefert keine
neuen Domains gegenueber DE. CH hat nur euReach-null-Treffer ohne EU-Parallel-
Ad. Messung D zeigt: der deutschsprachige Funnelish-Bestand selbst ist gross
(hasMore true), nur das 14-Tage-Fenster ist duenn.

**MorgeSkin ist eine Marke** (mehrere Pages bis 17.988 Likes, eigener Shop),
nicht mehr als Kandidat vorschlagen.

**Hyaflexa (hebratis.com) = unser eigenes Hylon/Hygaflexa** (Funnel Sheet FI
Code 37/72, FRCA Code 50), taucht bei DE-Bedingung-2-Suchen wiederholt auf,
gehoert auf die staendige Ausschlussliste.

**Korrektur:** norgeroots.com/hyaflexa/a1 antwortet wieder mit HTTP 200,
entgegen der frueheren Notiz "norgeroots bis auf /NicoZen komplett tot". Die
Domain scheint pfadabhaengig mal 404 mal 200 zu liefern, immer live pruefen,
nicht den alten Befund uebernehmen.

# EL/RO/CZ/HU-Refresh, 09.12.2026: 0 Kandidaten, bestaetigt kein eigener Bestand

Messung D je Sprache: EL (ell) 0 Websites, RO (ron) 6, CZ (ces) 15, HU (hun)
4, alle inaktiv. Keine davon ist ein passender Gesundheit/Beauty/Gadget-Funnel.
Alle vier Maerkte liefern in den Laenderaufrufen nur EU-weite englische/
deutsche/franzoesische/spanische Ads, die das Land nur im countries-Feld
fuehren. Diese vier Maerkte haben zum 09.12.2026 keinen eigenen aktiven
landessprachigen Funnelish-Bestand, lohnen also keinen eigenen Suchlauf, bis
Messung D wieder aktive Ads zeigt.

**09.12.2026 nachgeprueft, beide NEIN:** trysoleva.co ist tot (HTTP 402 "Store
unavailable" auf allen Pfaden inkl. Domainwurzel, alle Ads aus seit
10.09.2026, keine aktive Page-Ad, kein Ersatz-Betreiber mit lebendem Funnel
gefunden trotz Suche). wellnessnest.co ist eine Marke (18 SKUs unter "Wellness
Nest"/"AgeAura", Abo-Reserve-Staffeln 3/6/12 Monate, 12+ Pages, Trustpilot/
Social-Proof-Ads, Shilajit-Nische seit 2023, mehrere Ads mit Potenz/
Testosteron-Angle), die Lead-Ad ist zudem seit 03.09.2026 aus. Fenster aus
29.1 ist bei beiden nach der strengen Lesart nicht erfuellt (Dauerlaeufer).
Beide nicht erneut vorschlagen.

# hebratis.com/norgeroots.com/lismontano.com-Netzwerk-Mining, 09.12.2026: 0 Kandidaten fuer die Tabelle

Alle drei Betreibernetzwerke (Titeltest Abschnitt 28 bestaetigt: keine Dachmarke)
durchsucht fuer Bedingung 1 bis 3. Kein Produkt erfuellt gleichzeitig Fenster,
Bild-Ads ueber 10k, lebender Funnel und Dedupe-Freiheit.

Zwei Grenzfaelle mit starken Bild-Ads im Saisonfenster, aber totem Funnel und
ohne gefundenen Ersatz-Funnel bei anderen Betreibern, deshalb NEIN:
- ZehenFit (hebratis, Hallux-Korrektor, 6 Bild-Ads bis 130.579, Start
  16.12.2025). hebratis.com/zehenfit/adv ist 404, Produktseite lebt aber ohne
  Advertorial. 4 andere Hallux-Betreiber geprueft (doktoreins/orthotal/
  podoback/bergxperten), keiner liefert einen lebenden Funnel im Fenster.
- KurvenLift (hebratis, Anti-Cellulite-Leggings, 4 Bild-Ads bis 200.983, Start
  12.12.2025). Gleiches 404-Muster. Markt ist fast nur direkter Shopify-Sale
  ohne Advertorial, kein Ersatz gefunden. Offene Frage: faellt das unter
  "Mode ohne Painpoint" und damit aus den Kriterien, siehe j9-produkt-
  kriterien.md.

Tote-Funnel-Signatur bei hebratis/norgeroots: 404 mit 96.749 Byte (www) oder
270.293 Byte (ohne www), waehrend die Shopify-Produktseite /products/<handle>
derselben Domain weiter 200 liefert. Gleiche Abschaltwelle lastSeen 07.09.2026
bei allen drei hebratis-Pages (Lebensharmonie, Active Wellness, NaturaFlow).

lismontano.com: nur "STORE 3" und VeloriaVibe, keine Ad ueber 10k, Katalog kann
kuenftig uebersprungen werden. norgeroots.com: 12 SKUs, bis auf Einzelfaelle
tot, NicoZen/Tinniora/HerbaFlex/GlucoEase/Nicora/LungClear bereits bekannt oder
gesperrt.

**Aufgeloest am 09.12.2026 (Welle 33):** VitaGuard (hebratis.com/
vitaguard-de/adv, DE/AT) ist NICHT UrinaFix oder Vatyla, sondern dasselbe
Produkt wie unser eigenes Elurica/FloSecure (Produktfunde Zeile 6, JA,
SE-Funnel mooinatuurlijk.com/a193-se-leak). Beide Advertorials sind
wortgleich uebersetzt (58-jaehrige Schuladministratorin, Enkelin Elsa,
Freundin Annika/Karin-Zufallstreffen in der Apotheke, Creme unterhalb des
Bauchnabels, L-Carnitin plus Magnesium, Wirkung nach 11 Minuten, 60 Tage
Garantie). Die aelteste VitaGuard-Ad startete 21.07.2025 (frueher als der
SE-Text, der auf 02.07.2026 datiert ist), Hypothese: hebratis ist die
Vorlage. Kein neuer Kandidat, nur Ad-Pool-Material fuer Zeile 6:
drei Bild-Ads per get_ad bestaetigt (245.470 aktiv seit 05.11.2025,
173.558 und 77.328 inaktiv seit 29.08.2026), zwei weitere (18.180, 10.734)
noch nicht per get_ad bestaetigt. Zusaetzlich ein lebender DE-Funnel
(hebratis.com/vitaguard-de/adv, HTTP 200) zum selben Produkt, fuer Modus
`ads`/`saison` brauchbar. Achtung: Fake-Claims im Advertorial ("193
deutsche Urologen", "bis zu 97%") beim Nachbau entschaerfen.

# ES Bedingung-2-Durchgang, 09.12.2026: 0 Kandidaten, auch Bedingung 2 erschoepft

country exact ES und language spa, zuletzt gesehen in 14 Tagen, Reach ab 10k:
6 bzw. 7 Websites, hasMore false, alle Video. Spanischsprachige Bild-Ads ueber
10k im Fenster gibt es nur bei MorgeSkin (Marke, bereits bekannt) und beim
nordicbewell-Tee (bereits abgelehnt). Auch mit 30 statt 14 Tagen kommen nur
aquablizz.com (Duschfilter, Reach aber vor 27 Tagen zuletzt gesehen, ausserhalb
des Fensters) und anastasia-madrid.com (Schmuck) dazu.

Falle: `language spa` ohne Reach-Grenze liefert ueberwiegend lateinamerikanische
Ads (Kolumbien, Mexiko, Chile) mit euReach null, fuer ES also immer mit
Reach-Grenze oder ueber `country` arbeiten, nicht ueber `language spa` allein.

Neu fuer die Ausschlussliste: offer.vetnoms.com (Tierbedarf, Page Vetnoms),
entreggaimportaciones.es (Parfum, Netzwerk aus Pages wie "Riley Thomas Tommy").

ES ist damit fuer Bedingung 1 und 2 erschoepft (Bedingung 3 schon vorher
erschoepft, siehe ES-Saison-Vertiefung). ES hat im Auftrag "20 Produkte" aktuell
keinen weiteren Kandidaten zu liefern, bis sich der Bestand aendert.

# UK/GB Bedingung-2-Durchgang, 09.12.2026: 0 Kandidaten, erschoepft

Hauptaufruf GB (funnelish, country exact GB, lastSeen within 14, created
before 18.11.2026, nur Bild-Formate, onePer website): 27 Websites, hasMore
false, das ist der komplette rein britische Bestand fuer Bedingung 2, alle mit
euReach null. Gegenprobe GB+IE mit language eng und Reach ab 10k: 23 Websites,
hasMore false, nur EU-weite Markenware, kein Ein-Produkt-Funnel.

Grenzfall SnoreFree-Armband (allyourvitals.com/snorefree, Page "Dr. Fiona
McAllister"): 12 GB-Bild-Ads, Zeitmuster passt zu Bedingung 2, aber nach
Abschnitt 24 Punkt 4 braucht ein Nicht-EU-Markt eine parallele EU-Ad im
gleichen Fenster. Die FI-Parallel-Ad (mira-andersson.com) lief zuletzt am
10.09.2026, also ausserhalb des 14-Tage-Fensters. Deshalb keine Tabellenzeile.
Nische ohnehin mehrfach belegt (SnoreGone, SnurkStop, SnoreEase).

Neues Netzwerk: allyourvitals.com und london-vitality.com teilen sich dieselbe
Page "Dr. Fiona McAllister" (665966199940442), Verbund mit prodigyberlin/
mira-andersson/philoora/dublin-vitals/prodigy-stockholm (gleiche /ca-Pfade,
gleiche Produkte LiverBoost und SnoreFree). Seit 08.12.2026 0 aktive Ads,
sieht nach Netzwerk-Abschaltung aus.

UK-Listicle-Fronten mit Funnelish-Tag, aber Affiliate fuer Marken, gehoeren auf
link notContains: womenshealthguide.co.uk (verlinkt loeah.co.uk),
wellness-informed.co.uk (verlinkt optimiise.com), healthtrendsmagazine.co.uk
(verlinkt tryswissclear.com).

UK ist damit fuer Bedingung 1 und 2 erschoepft (Bedingung 3 fuer UK noch nicht
gesondert geprueft).

# SE/NO/DK Bedingung-3-Saison, 09.12.2026: 0 Tabellenkandidaten

SE (funnelish, country SE, reach ab 10k, created 01.11. bis 31.12.2025, nur
Bildformate, onePer website): 80 Websites gelesen (2 Seiten), hasMore true,
Seite 3 ungelesen, bleibt als Lead fuer einen Nachlauf. Die meisten Top-
Websites im Fenster sind Dauerlaeufer mit aeltester Ad vor dem 01.11.2025
(OxiPure, serivanna, unamae, sunuris, zynvora, tanvanna/zynvanna, halsiva
SnarkStopp, Roekstopp, Staa fast, ThyroWell/salovio, FirmGlow/alluria,
VertiClear, Glidea, Velvaerelift, Sensavie), Ausschlussliste fuer kuenftige
SE-Saisonlaeufe.

NO: 50 Websites, hasMore true, euReach bei allen null (Abschnitt 24), kein
Produkt hat eine EU-Parallel-Ad ueber 10k, die nicht Dauerlaeufer oder Dedupe
ist. Strukturell 0, solange keine EU-Parallel-Ad existiert.

DK: 21 nicht-englische Websites, hasMore false, Bestand vollstaendig und klein.

Vier Grenzfaelle mit erfuelltem Fenster und Ad-Zahl, aber totem Funnel, keiner
mit Ersatz-Betreiber:
- Vascora (Blutdruck, SE, 4 Ads bis 29.906): revuxa 404, flowwearing Proxy
  502, vitalaura NXDOMAIN.
- Glosella StepFlow (geschwollene Beine, SE, 6 Ads 12.924-43.062): 404
  (funnelish-404-Signatur 96.749 Byte).
- Halsiva Alkostoppa (Alkohol, SE, 6 Ads bis 97.770): 404, zusaetzlich
  Dedupe-Verdacht mit DrankVrij/AlkoStop.
- TheraPulse (Schmerz-Pen, DK, 3 Ads 10.099-28.758 plus eine 45.195 von Jan
  2026, aelteste Ad ceravix 12.11.2025): blisslins/castalux/ceravix alle 404,
  vitalaura.dk NXDOMAIN. Nachsuche ohne diese Domains fand nur andere
  Produkte, alles Video/inaktiv.

Ad-Pool-Hinweise fuer bestehende Zeilen, appUrls noch NICHT per get_ad
bestaetigt, vor Eintrag pruefen:
- Nexiva Nackengeraet (gleiches Geraet wie ReliVia/CerviPulse/NeuroNeck): 4
  SE-Ads 32.146/24.942/20.676/10.168, lebender Funnel ceriluna.com/Nexiva (NO).
- ZeroSmoke (Research-Team Z.14): SE 98.047+18.436+17.212, DK bis 105.273, NL
  48.713, FI 14.548, lebender Funnel virtuousbeauty.net/zerosmoke/adv, aber
  Dauerlaeufer-Verdacht ueber zerofumeit.com (IT) seit Maerz 2025, strenge
  Lesart pruefen bevor Pool erweitert wird.

Weitere tote-Funnel-Signaturen bestaetigt: vitalaura.dk NXDOMAIN, Proxy-502
beim CONNECT heisst Host nicht erreichbar.

Hinweis: "adText contains" fuer Produktnamen ist unzuverlaessig, "TheraPulse"
trifft acht verschiedene Produkte.

# FR/BE-FR Bedingung-2-Durchgang, 09.12.2026: 0 Kandidaten, Bedingung 1+2 erschoepft

language fra + Bedingung-2-Filter (lastSeen 14 Tage, Start vor 18.11., Reach
ab 10k, nur Bild): 9 Websites, hasMore false, das ist der vollstaendige
Bestand. Davon sind nur 2 wirklich ausgelaufen und nicht Dauerlaeufer:
try.morgeskin.com (Marke MorgeSkin) und luvra.it.com/maxorien (maennliches
Intim-Accessoire, Sextoy, keine Nische, Naehe zur Potenz-Sperre). Der Rest
sind Dauerlaeufer (holystrom, evolve-paris/Oceaura, nordicbewell, mecindoc,
castalux/Microvia) oder Brand (ahead-nutrition, reveline.fr).

BE-FR hat keine eigenstaendige Domain, dieselben 5 Websites tauchen bei
country BE wieder auf. Bestaetigt den FR/BE-FR-Bedingung-1-Befund.

Franzoesischer Markt testet ueberwiegend per Video: 14 Video-Websites gegen 9
Bild-Websites im selben Fenster.

Neu fuer die Ausschlussliste: luvra.it.com/maxorien (Sextoy), ahead-
nutrition.com (Marke/Lebensmittel, taucht in jedem fra-Lauf oben auf, kuenftig
per link notContains ausschliessen).

FR/BE-FR damit fuer Bedingung 1 und 2 erschoepft, Bedingung 3 fuer FR noch
offen (nur BE-FR/NL-Seite via zenicx bereits erschoepft).

Lead knapp ausserhalb des Fensters (26 statt 14 Tage): secure.mecindoc.com
Intim-Juckreiz-Creme, 61.669, Start 03.09.2026, zuletzt gesehen 13.11.2026,
Hypothese gleicher Angle wie FreshHush/nordicbewell-Verbund, nicht weiter
verfolgt.

# NL/BE Bedingung-1-Durchgang, 09.12.2026: 0 Kandidaten, auch Bedingung 1 erschoepft

language nld, Start 21 Tage, lastSeen 3 Tage, mindestens 1 aktive Kopie: 37
Websites, hasMore false, vollstaendiger frischer NL-Bestand. Davon 10
Bild-Ads ueber 10k, alle bekannt, gesperrt oder Brand (rootscosmetics.nl,
glow-elle/MicroPulse Blutzucker, levenoras/ClearLenz bereits im Sheet Z.3,
livunea/Nagelpilz, zachtethee Lebensmittel, safetyblog.safe-pro.co Auto,
checkout.ultradries englisch UraFree, angebot.mellownoir.de Brand).

BE country-Aufruf ohne Reach-Grenze: 28 Websites, hasMore false, davon 5 ueber
10k, alle ebenfalls bekannt. Fenster auf 35 Tage erweitert brachte nur
solovea.com (Heizluefter, Haushalt) dazu, sonst nichts Neues. search_pages
nach Wochenzuwachs liefert in NL/BE nur EU-weite englische Marken, als
Suchweg fuer diese Maerkte nicht brauchbar.

Neu fuer die Ausschlussliste: lapomysl.pl (Geruchsentferner), nourifine.com
(Parfum), lovesketcher.com, maicona.com (Robothund-Spielzeug), welnessafit.com/
mycopaws (Tierbedarf).

Ad-Pool-Hinweis: levenoras.com/ClearLenz (Produktfunde Z.3) hat zwei frische
Bild-Ads, 37.210 (+36.100 in 7 Tagen) und 29.611, appUrls noch nicht per
get_ad bestaetigt, vor Pool-Erweiterung pruefen.

NL/BE ist damit fuer alle drei Bedingungen erschoepft (Stand 09.12.2026).

# SE/NO/DK Bedingung-2-Durchgang, 09.12.2026: SE 0, NO 0, DK 1 Kandidat (Silkara)

SE: 9 Websites ueber 10k, 14 darunter, hasMore false, Gegenlauf country exact
SE gibt 0. Alle Treffer sind Dedupe (SmartFrid/halsiva bereits im Success
Sheet Z.226, Silvaya bereits im Sheet), Brand (DefyAge, Nordic Tallow, beide
Teil des Marken-Verbunds varumarkesbyn/merkencollectief/merkevarecollective)
oder keine Nische (Dr. Vitalex Dachmarke).

DK: 2 Websites ueber 10k, 3 gesamt, hasMore false. 1 Kandidat Silkara (siehe
unten), geht an den produkt-pruefer. Zweiter Betreiber SwiftStyle
(farmahaven.com, vitalaura.dk) hat denselben Produkttyp, aber toter Funnel
(404-Signatur 96.749 Byte) und Ads seit Juni/April aus, nicht im Fenster.

NO: 9 Websites gesamt, hasMore false, alle euReach null, keiner mit
EU-Parallel-Ad im Fenster (Abschnitt 24), daher 0.

Neuer Marken-Verbund: se.varumarkesbyn.com, nl.merkencollectief.com,
se.merkevarecollective.com fahren jeweils eine Marken-Page ("DefyAge Sweden/
Netherlands", "Nordic Tallow Sweden"), gehoert auf die Nein-Liste.

stilso.com ist ohne www abrufbar (products.json 200, mit www 406 Not
Acceptable).

Zusatzkriterium fuer echte Bedingung-2-Faelle: Dauerlaeufer, die bis heute
weiterlaufen, muessen per activeDuplicates 0 von echt ausgelaufenen Ads
getrennt werden, sonst taeuscht die reine lastSeen-Filterung.

Candidate Silkara geht an den produkt-pruefer, siehe Pruefer-Lauf.

# DE/AT/CH Bedingung-3-Saison, 09.12.2026: 0 Kandidaten, zwei tote Grenzfaelle

DE country exact: 28 Websites, hasMore false. AT: 9 Websites, hasMore false,
alle Brand/Dachmarke/Dedupe/zu wenig Ads. CH ohne Reach-Grenze: 30 Websites,
hasMore true, hoechster euReach im Fenster nur 9.397, viele euReach null,
damit 0 CH-exklusive Bild-Ads ueber 10k im Fenster, CH ist mit der 10k-Regel
im Saisonfenster strukturell leer.

Zwei Grenzfaelle mit Fenster+Reach bestanden, aber totem Funnel:
- NovaSpine Pro (Lendenkissen, gesundheit-ratgeber.info, aelteste Ad
  08.11.2025, Ads bis 373.691): gesundheit-ratgeber.info 404 (96.749 Byte),
  Wurzel 404 (180.262 Byte Parkseite). Ersatzbetreiber nova-spine.com (CH) hat
  nur 1 Ad mit 121 euReach und leitet per JS auf eine Parkseite um, auch tot.
- lumidam/b085hrtcpsls (Blutdruck, Page EvaCare, aelteste Ad 19.12.2025,
  64.486 euReach): Funnel 404, kein Ersatzbetreiber gesucht (kein
  Produktname bekannt).

Neues Netzwerk: azeluna.com ist ein Multi-SKU-Betreiber (dermaunder,
respiclear, movivra, easybreath), alle DE-Produkte sind Dubletten zu
bekannten J9-Nischen (DermaUnder=Silvaya-Nische/EELHOE, RespiClear=InhaleMax/
PureBreathe, Movivra=SciaRelief-Muster). Fuer Modus neu in DE als abgegrast
markieren. Wichtig: azeluna.com OHNE www liefert 404 (106.666 Byte), MIT www
200, vor einem Tot-Urteil immer beide Varianten pruefen.

Neue Dauerlaeufer-Liste DE (aelteste Ad vor dem Fenster): bewegungsmeister
VitalRing (06.06.2025), GumEase (07.02.2025), GrinEase (13.08.2025), izumax
HertzHeal (20.08.2025), gleane bodylift (01.08.2025), haarausfallhilfe
(30.04.2024).

Technischer Hinweis: link contains matcht ganze Pfad-Tokens, "vitalring"
trifft "vitalring12" nicht, Domain-Filter und Token-Varianten getrennt setzen.

DE/AT/CH ist damit fuer alle drei Bedingungen erschoepft (Stand 09.12.2026).

# stilso.com korrigiert und P6-Zaehlfehler, 09.12.2026 (Pruefer Silkara)

stilso.com (ohne www, mit www 406) hat **452 SKUs** (zwei products.json-Seiten
zu je 250), nicht 250+ mit Limit. Vendoren StilSø 285 und Stilso 160. 0 von
452 Titeln enthalten den Shopnamen, 329 tragen einen eigenen TM-Namen. Kein
Abo (requires_selling_plan bei 0 SKUs), keine "Om os"-Seite. Nach Abschnitt 28
ist das ein Betreibernetzwerk bzw. Gemischtwarenshop, keine Dachmarke. Der
Hinweis "stilso/alvenyra nur als Quelle fuer Angles nutzen, nicht als
Produktzeile" (aeltere Rezept-Notiz) gilt NUR fuer alvenyra.com (eigene
Alvenyra-Hauslinie), nicht fuer stilso.com.

P6-Zaehlfehler: `grep -oic` zaehlt Zeilen, nicht Treffer, das verzerrt das
Ergebnis. Richtig ist `grep -oi … | wc -l`. Ausserdem muessen Shopify-Treffer,
die nur `cdn.shopify.com`-Bild-URLs sind, getrennt von echten Shopify-
Plattform-Treffern ausgewiesen werden: ein Funnel kann Shopify nur als
Bildhoster nutzen und trotzdem vollstaendig auf Funnelish laufen (gleiches
Muster wie in den NL/BE-Rezepten).

Dedupe-Lehre: Sheets nicht nur nach dem gefundenen TM-Namen durchsuchen,
sondern nach dem Produkttyp/Advertorial-Geruest, weil der urspruengliche
Competitor-Name (z.B. "QuickStyle") mit unserem eigenen lokalisierten Namen
(FrizzVrij) nichts gemein hat.

# FI Bedingung-2-Durchgang, 09.12.2026: 0 Kandidaten, FI fuer alle drei Bedingungen erschoepft

country exact FI + lastSeen 14 + created vor 18.11.: 1 Website (vivluna.com/
Eloria, bereits NEIN). language fin: dieselbe 1 Website. country in FI +
Reach ab 10k: 26 Websites, hasMore false, davon nur vivluna.com finnisch, Rest
englische EU-weite Marken. Finnische Wortsuche (Gegenprobe gegen
nachhaengendes Sprach-Tag): 2 Websites, dieselben plus journal.bedground.com
(Marke, zudem Bedingung 1 nicht 2). Page-Suche nach Reach liefert fast nur
abgeschaltete Dauerlaeufer (Beschwerdelos, Vitavix, Norelie Suomi,
Terveysvinkit, Hanna Maekinen, Qartel Europe), fuer Bedingung 2 in FI nicht
brauchbar.

Neu fuer die Ausschlussliste: velora-norden.store (Page Velora, Geschenk-/
Spielzeug-Shop, finnischer Bestand bis 60.353 aber ohne Funnelish-Tag und ohne
Advertorial), joinhercules.se (HERCULES Shilajit, Marke, schwedisch).

FI ist damit fuer alle drei Bedingungen erschoepft (Bedingung 1: SE/FI-
Refresh, Bedingung 3: FI-Saison-Leads final geprueft). Weitere FI-Laeufe
lohnen erst, wenn Messung D wieder aktive finnische Funnelish-Ads zeigt.

# stilso.com/alvenyra.com vollstaendig gemined, 09.12.2026: 0 weitere Kandidaten

link contains stilso.com, alvenyra.com, Reach ab 10k, ohne Datumsgrenze: 98
Ads, hasMore false, alle auf stilso.com, alle DK. alvenyra.com hat 0 Ads ueber
10k (nur NO, euReach null, eigene Page "Alvenyra" 4.366 Likes, Hausmarken-
Signal). Bedingung 1: 39 frische Ads, staerkste nur 7.824. Bedingung 2: nur
Silkara (beim Pruefer), UraFree (Dauerlaeufer, schon gezeigt) und Novair
(Dedupe). Bedingung 3 strenge Lesart: HyggeHeat (Haushalt, Heizluefter raus),
NeckEase Pro und DermalGlow (je nur 1 Ad ueber 10k). Restkatalog (FreshZone,
SmerteDetox, Pote, Uriva, SciatiCalm, PureWhite, SpineGuard, JointFlex,
HairRevive, SkinEase, UroFree, NeuroEase, PureGlow, EyeGlow, LegEase,
MiteShield, CleanAirX, NerviFlo, ToeFlex, HairBloom, EyeVive) seit September
2026 aus, Start vor dem Saisonfenster.

Ad-Pool-Fund fuer bestehende Zeile: Novair (Luftionisator gegen
Hausstaubmilben, DK) ist dasselbe Produkt wie Produktfunde Z.15 Clario (SE).
Funnel nur mit www: www.stilso.com/novair/adv-... (200), ohne www 404. 4
Bild-Ads per get_ad bestaetigt (14.999/13.338/12.553/10.326), alle nur DK,
activeDuplicates 0, zuletzt gesehen 28.11.2026. adText "Novair" + Reach ab 10k
findet exakt diese 4, hasMore false. Vor Eintrag in den Pool nochmal selbst
bestaetigen.

Moeglicher weiterer Pool, NICHT bestaetigt: MiteShield (stilso.com, Page
Valentina Maison), auch gegen Hausstaubmilben, 1 Ad mit 50.432 (Start
26.09.2025). Ob gleiche Hardware wie Clario, nicht geprueft. Advertorial
nennt erfundenen Karolinska-Institut-Bezug, beim Nachbau nicht uebernehmen.

Technischer Hinweis: products.json auf stilso.com/alvenyra.com ohne www gab
an diesem Tag eine Bot-Pruefung (403), die Funnel-Pfade selbst liegen trotzdem
auf www (200 Funnelish), ohne www 404 Shopify. Die fruehere Notiz "ohne www,
products.json 200" galt nur fuer den Moment des ersten Abrufs.

stilso.com/alvenyra.com fuer Modus neu und das kombinierte Fenster damit
abgegrast (ausser Silkara, bereits NEIN).

# azeluna.com/fioraluna.com/veloruna.com vollstaendig gemined, 09.12.2026: 0 Kandidaten

Gesamtbestand azeluna ueber 10k: 72 Ads, hasMore false, vollstaendig. Kein
Produkt erfuellt Bedingung 1 oder 2 (juengstes lastSeen 10.09.2026). Fuer
Bedingung 3: dermaunder/respiclear/movivra bereits Dubletten, freshzone
(Haushalt), radarguard (Auto/Blitzer, rechtlich heikel), booststick (USB-Stick,
kein Koerper-Painpoint), firmglow/verycalm (je unter 3 Ads), luvie/dermaease/
rockthrust (toter Funnel oder Potenz), ozempatch (Dauerlaeufer), clearlenz/
tanluxe (Dubletten zu eigenen Produkten).

fioraluna.com/veloruna.com (Nachbardomains derselben Page "Catherine
Cuvillier"): 39 Bild-Ads ueber 10k, hasMore false, keine im Fenster, keine
aktiv. 0 Kandidaten.

azeluna.com ist Betreibernetzwerk (products.json ohne www 200, 250+ SKUs,
Vendor "Azeluna IL", jeder Titel eigener Name). Katalog enthaelt gesperrte
SKUs (PrimeErect, ErectaBoost, Nailpure/Nailvera, FungiMist) und viele bereits
bekannte (Ozempil, Microvia, PureBreathe, Arterion, JoyPretty, Affinera,
Korsen, Liftara, Nicora, ProstaVita, SnoreEase). Hypothese, nicht belegt:
Verbund mit castalux/luvaluxe (gemeinsame SKUs dermaunder, radarguard,
ozempil, affinera, microvia).

www-Korrektur: OHNE www ist azeluna.com der Shopify-Katalog (Wurzel 200,
products.json 200). MIT www ist es Funnelish (Wurzel 404 mit 180.262 Byte
Netzwerk-Parkseite, Funnel-Pfade 200). Katalog immer ohne www lesen, Funnel
immer mit www pruefen. CTA ist per JavaScript gesteuert, Lander liegt unter
/<sku>/salespage, /sp und /lander geben 404.

Netzwerk fuer alle drei Bedingungen erschoepft, Stand 09.12.2026.

AD-POOL-ERGAENZUNG fuer Produktfunde Zeile 8 (LungClear/Respira): EasyBreath
(azeluna.com) ist dasselbe Produkt, liefert den fehlenden DE-Funnel plus 7
Bild-Ads. Details siehe Sheet-Eintrag.
- Funnel DE: https://www.azeluna.com/easybreath/article (Advertorial, 200),
  https://www.azeluna.com/easybreath/salespage (200)
- Ads, alle per get_ad bestaetigt, AT/DE, Start Dezember 2025, inaktiv:
  019bbd77-fc05 (33.728), 019bbd77-9242 (23.967, nur AT), 019bbce7-c64c-7560
  (22.239), 019bbd77-fb34 (15.935), 019bbd77-9240 (15.294), 019bbce7-5e16
  (12.435), 019bbce7-c64c-75ee (12.278)

# UK/GB Bedingung-3-Saison, 09.12.2026: 0 Kandidaten, UK fuer alle drei Bedingungen erschoepft

GB exact, nur Bildformate, created 01.11. bis 31.12.2025: 112 Websites,
hasMore false, vollstaendig, fast alle euReach null, activeDuplicates 0. GB
mit Reach ab 10k: 20 Websites, hasMore false. IE ohne GB mit Reach ab 10k (der
einzige Weg zu einer EU-Reach-Zahl fuer GB-Saisonlaeufe): 17 Websites, hasMore
false. Kein Produkt erfuellt gleichzeitig Fenster, Nische, lebenden Funnel,
Dedupe-Freiheit und EU-Parallel-Beleg nach Abschnitt 24.

Tote Domains neu: dublicare.com und kamillu.com (NXDOMAIN). dublin-vitals/
allyourvitals-Netzwerk (Dr. Fiona McAllister, siehe UK-Bedingung-2-Fund) auch
hier tot.

Neue Dauerlaeufer: Trimora (seit Oktober 2025), LidLift (seit Oktober 2024),
PelviTone (seit Maerz 2025), SciatiCalm (Brand seit 2022), ClearBreath (seit
September 2025).

AlkoStop Dedupe bestaetigt: Funnel Sheet NLBE Z.120.

UK/GB ist damit fuer alle drei Bedingungen des kombinierten Fensters
erschoepft, Stand 09.12.2026.

# SE-Saisonbestand abgeschlossen, 09.12.2026: 0 weitere Kandidaten, Lead erledigt

Seite 3 (12 Websites, hasMore false) nachgelesen. SE-Saisonbestand mit den
Bedingung-3-Filtern ist damit vollstaendig: 92 Websites (40+40+12). Kein
weiterer Kandidat, Grunde: 4 Brands (Nordic Tallow, reliefsweb, ReliveX,
robertolabs), 2 gesperrte Nischen (ErectoPlus, NeumanSE, beide Potenz), 1
Dedupe (lavirenza/prostavive-se), 2 Dauerlaeufer (Orthovex, se.nordalle/by851)
und 3 mit zu wenig Ads (livunea/VitaBrace, vitazen/aureva, arivanno).

Neue Dauerlaeufer-Liste: Orthovex-Kniebandage (nordfarsk.com seit 12.08.2025,
no.pharmalora.com seit 04.09.2025), se.nordalle.com/by851 (seit 18.09.2025).

Neue Multi-SKU-Betreiber: nordfarsk.com (kratzerweg, haemorfrei, rustfera,
cervanova, elecsave, gumplus, honax, hemorheal, orthovex, alle Mai-Oktober
2025, ausserhalb des Saisonfensters). livunea.com fuehrt neben Volumizer auch
GP90-Tracker, Senzio Miracle Balm, Koriderm, Lunara Comfort, MENSHAPED-Polo,
keines im Fenster mit 3+ Ads.

Der Lead "SE Seite 3 ungelesen" ist damit erledigt, SE ist fuer alle drei
Bedingungen vollstaendig erschoepft.

# prodigyberlin/mira-andersson/Dr.-Fiona-McAllister-Netzwerk vollstaendig gemined, 09.12.2026: 0 Kandidaten

9 Domains gefunden: allyourvitals.com, london-vitality.com, glownord.com
(alle drei derselbe Shopify-Shop, Sitemap leitet auf allyourvitals.com um),
prodigyberlin.de, philoora.com, mira-andersson.com, allurenia.com,
dublin-vitals.com, prodigy-stockholm.com. Alle 9 haben 0 Ads mit
activeDuplicates >= 1, das ganze Netzwerk ist abgeschaltet. Bedingung 2: nur
PureBreathe (Video, raus nach 29.3, zudem Dublette InhaleMax/RespiClear).
Bedingung 3: 23 Ads, hasMore false, vollstaendig. Ausser den bekannten
LiverBoost/SnoreFree: Sensiva (Dauerlaeufer seit 10.04.2025, Funnel tot,
Potenz-Naehe), Lumify (1 Ad, Funnel tot, Nische wie Clario/Novair), Harmoring
(2 Ads, Esoterik-Verdacht), Flexiva (2 Ads, Funnel tot, SciaRelief-Muster),
ClearBreath (1 Ad, Dauerlaeufer seit 09.2025), AirCure (1 Ad, tot), Scalpure
(1 Ad, Pilz-Sperre-Verdacht), FrostAway (Auto), Savrgy (Haushalt), Maxelvus
(Potenz-Sperre). Keines erreicht 3 Ads ueber 10k mit lebendem Funnel.

Netzwerk-Signatur: Pfade /<sku>/ca, /ca2, /ca4, /lp3. Tote-Funnel-404 mit
96.749 Byte, Wurzel-Parkseite mit 180.262 Byte (bestaetigt den bekannten
Fingerprint). philoora.com und mira-andersson.com sind NXDOMAIN/tot,
bestaetigt Abschnitt 21.

Katalog allyourvitals (=london-vitality=glownord): 226 SKUs, Betreibernetzwerk
(nur 9 SKUs mit Vendor ALLYOURVITALS), enthaelt gesperrte SKUs (FungiCare,
FungiFree, ClearNail, NailPure, GlucoFix), Tierbedarf (PawGlide/Glow/Shield),
Auto/Haushalt (FrostAway, FixaTire, FuelSnap, SpyCam, StreamVault, Pestora)
und viele bekannte Nischen (PureBreathe, Sensiva, SciatiCalm, LidLift,
ProstaZen, HemorEase, SmokeFree, SafeChoke, SafePro).

Katalog allurenia.com: 208 SKUs, Vendor "Allurenia" durchgehend, aber kein
Titel enthaelt den Namen. Ueberschneidung mit vielen bekannten Produktnamen
(Tinniora, EaseFlex, SnoreGone, LungClear, LidLift, ZeroSmoke, Microvia,
QuickStyle, TanLuxe, HealBand, OzemPil, SciatiCare, GlucoCheck, ErectaBoost).
Hypothese, nicht belegt: allurenia.com ist ein Sammelshop, der Produktnamen
aus mehreren Netzwerken uebernimmt, nicht weiter verfolgt.

Das ganze Netzwerk gilt fuer alle drei Bedingungen als erschoepft, solange es
abgeschaltet bleibt.

# saventiq.com/chevanti.com und skincu.com gemined, 09.12.2026: 0 Kandidaten

chevanti.com ist die Hauptdomain hinter saventiq.com (Pages Dr. Griffen J,
Emma Snijder, Dr. Erik van Lund). 214 SKUs, Vendor "CHEVANTI", aber 0 Titel
mit dem Shopnamen, jeder eigener TM-Name (Ozempil, EarVinsta, NoxiCare,
Airovine). Betreibernetzwerk nach Abschnitt 28. Seit 05.08. bzw. 10.09.2026
keine Ad mehr aktiv, saventiq.com selbst hat kein DNS mehr. Bedingung 3 (16
Ads, hasMore false, vollstaendig): WartClean (Warzen), SteadyEar (Schwindel),
FormFlex (Bauchfett) sind alle Dauerlaeufer mit aeltester Ad vor dem Fenster
und saventiq-Funnel tot. Fuer alle drei Bedingungen erschoepft.

skincu.com (= secure.skincu.com = skincu.co) ist eine Dachmarke/Brand, kein
Betreibernetzwerk: nur 2 echte Produkte (Anti-Aging Body Oil, Age Reverse
Cream) in vielen Varianten, Abo-Angebot, "Our Story"-Seite, eigene
Marken-Pages "Skincu" (3.718 Likes) und "Skincu Skincare". Persona-Pages
(Korean Beauty Secrets, The Korean Routine, Over 40 & Glowing, Dorothy
Johnson, Mature Queens Magazine, Glowing over 40, Timeless Beauty Secrets)
sind Fronten dieser Marke, alle verweisen auf secure.skincu.com. Kuenftig per
link notContains skincu.com ausschliessen. Die zuvor genannten "35.000 Likes"
liessen sich nicht bestaetigen (hoechster Wert 3.718 bei der Skincu-Page).

# Gadgets-Schwerpunkt-Sweep EU-weit, 09.12.2026: 0 Kandidaten, Lauf unvollstaendig

Dedizierter Gadget-Fokus (Formate statt Painpoint-Woerter) findet in DE, NL
und FR neue Domains gegenueber den Health-Laeufen, aber alle sind Dauerlaeufer
mit Start vor dem Fenster: KneeEase (atnoviva/orthosana.nl seit 24.07.2025),
InfraBeam (zenicx/buyinfrabeam.com seit 24.06.2025), SnurkStop
(trynexio/zenicx seit 14.03.2025, Dedupe mit SnoreGone NLBE Z.118), Santevo
NMES Fussmassage (bienetrefacile.com seit 05.08.2025, Page "Santevo"
Brand-Signal), tryelissor.com Zahnschiene (seit 09.09.2025), OrthoDirect
(neuro-fachwelt.de/ortho-magazin.de, Brand-Verdacht, Dauerlaeufer seit
2023/24). elyma.de faehrt Erevia (Potenz, gesperrt) plus Soberra/Oravive/
Vision Pro, fuer Gadget-Laeufe ignorieren.

NerveBright (larana-life.com/sunuris.com/glamova-shop.com, aelteste Ad
24.10.2025, eine Woche vor dem Fenster) ist ein Grenzfall, Produkttyp unklar,
offene Frage ob Ende Oktober noch zu Bedingung 3 zaehlt (siehe Kriterien).

WICHTIG, LAUF UNVOLLSTAENDIG: Dieser Lauf hat gegen die Ein-Land-Regel
verstossen (SE/FI/DK/NO in einem Aufruf kombiniert, auch wenn hasMore false
war) und mehrere Teile offen gelassen: Seite 2 der Bedingung-3-Suche fuer DE,
NL und ES (jeweils hasMore true bei Seite 1), Bedingung 3 komplett fehlend
fuer FI, DK, NO, SE und UK, sowie search_pages nach Gadget-Shopnamen. Vor
einem Nein-Urteil zum Gadget-Fokus muss das nachgeholt werden.

# Gadgets Bedingung-3 SE/FI/DK/NO/GB einzeln nachgeholt, 09.12.2026: 0 Kandidaten

Alle fuenf Laender einzeln (kein Sammelaufruf): SE 19 Websites hasMore false,
FI 20 hasMore false, DK 25 hasMore false, NO 27 hasMore false (euReach
ueberall null), GB Seite 1 25 Websites **hasMore true, Seite 2 noch offen**
(euReach ueberall null).

Groesster Fund: Livion (Leber-Detox, glowyft.co/LVF1115225/adv2, FI), 8
Bild-Ads im Fenster bis 159.659, aelteste Ad 05.11.2025, Funnel 200. Waere
Kandidat gewesen, aber Dedupe: Research-Team-Sheet Z.54 "Worth testing? No".

Zweiter Grenzfall: 3-in-1-Schultermassagegeraet (chloetown.com, GB-Suche, 4
FR/BE/CH-Ads im Fenster bis 30.281), aber Funnel tot (ca.chloetown.com Proxy
502) und Produkt Dauerlaeufer (Postur seit 23.11.2024, Schulterbliss/podoback
seit 09.05.2025, relieflylab seit 26.01.2025, nur Video dort).

Dritter Grenzfall: Norva-Hausschuh gegen geschwollene Fuesse (trynorva.com,
FI+SE), nur 2 EU-Bild-Ads (27.691/15.533), Funnel nicht erreichbar
(Connection reset).

Neue tote Domain: ca.chloetown.com (Proxy 502). Suchfalle: "anywhere contains
Livion" trifft massenhaft "oblivion", Produktnamen immer ueber den
Link-Pfad-Token suchen (hier LVF1115225).

OFFEN: GB Seite 2 fuer Bedingung 3 noch nicht gelesen, sonst sind SE/FI/DK/NO/
GB jetzt fuer den Gadget-Fokus in Bedingung 3 korrekt einzeln gemessen.

# Gadgets Bedingung-3 DE/NL/ES komplett (Seite 2 nachgeholt), 09.12.2026: 1 Grenzfall an Pruefer

DE 38, NL 48, ES 8 Websites, alle hasMore false, Gadget-Fokus damit in allen
drei Laendern vollstaendig gelesen. Grenzfall Lunei (Augenmassagebrille,
NL/BE) geht an den produkt-pruefer, siehe eigener Pruefer-Lauf.

Neue tote Domains: fitalflex.com (NXDOMAIN), glamova-shop.com (SSL passt nicht
zur Domain). NovaSpine Pro (gesundheit-ratgeber.info) bestaetigt tot, kein
Ersatzbetreiber gefunden trotz eigener Suche. favelins.com/sng ist SnoreGone
(NLBE Z.118). maicona.com: Wurzel ist Shopify-Merch-Dummy, NL-Pfad ReliVia
lebt (Produktfunde Z.10).

Zwei ungeprüfte Leads auf glowyft.co (FI), nicht Teil des Gadget-Fokus,
fuer einen eigenen Lauf vormerken: Reviora (Anti-Aging, 5 Ads ab 04.11.2025,
staerkste 53.578) und Livion (Leber-Supplement, bereits als Dedupe Research-
Team Z.54 "No" bekannt, siehe SE/FI/DK/NO/GB-Lauf von heute).

# Lunei final NEIN, 09.12.2026: lastSeen-Falle und Relaunch-Frage

lastSeenAt von inaktiven Ads kann Monate nach dem echten Ende liegen: bei
Lunei stand bei 3 Ads 25.04.2026, obwohl get_page_ad_history die tatsaechliche
Welle vom 01.12. bis 04.12.2025 zeigt. Fuer Bedingung 2 immer gegen
get_page_ad_history pruefen, nicht nur gegen das lastSeenAt-Feld der Ad.

Neue offene Frage fuer Abschnitt 29.1 (Relaunch-Fall): zaehlt ein Produkt, das
nach einer Pause von ca. 2 Monaten mit neuem Angle und neuem Advertorial
wieder anlaeuft, als Saison-Launch, wenn dieselbe Marke/dasselbe Produkt
vorher schon kurz getestet wurde (hier: Lunei 18.09.2025 testweise, dann
Pause, dann 25.11.2025 neue Welle)? Bei Lunei aendert das am Urteil nichts
(Brand und Preis reichen fuer NEIN), bleibt aber als Praezedenzfall offen.

shop.lunei.co diente vorher als Funnel-Subdomain fuer fremde Produkte
(cervi-guard3 Schnarchen, Yecuce Halscreme, footlift, Bademode). Der Shop
lunei.co selbst ist eine Einzelmarke mit Gruendergeschichte, kein
Betreibernetzwerk.

Offener Dedupe-Rest: Ocularia (FI Winning Products Code 112, ZA Z.3) ist bei
noveliska.com/ocularia-fi/adv nicht mehr abrufbar (404), Verhaeltnis zu Lunei
ungeklaert, nicht weiter verfolgt.

# trynorva.com-Netzwerk gemined, 09.12.2026: 0 Kandidaten, endgueltig tot

trynorva.com und heynorva.com sind abgelaufene Domains (Namecheap-Parkseite,
HTTP 200 mit 4.730 Byte "Domain registration has expired"), getnorva.com hat
kein DNS. Funnel-Subdomains (kopa./butik.trynorva.com) geben HTTPS Connection
reset, weil die Parking-Infrastruktur kein Zertifikat fuer sie hat, nicht
wegen Netzwerksperre. NEUER FINGERABDRUCK "abgelaufene Domain": Wurzel 200 mit
4.730 Byte Namecheap-Text, Subdomains Connection reset per HTTPS, 404 nginx
per HTTP. Erst Wurzel+RDAP pruefen, bevor man das als Bot-Challenge (21b)
statt als toten Funnel (21) einordnet.

Katalog ueber Ad-Pfade rekonstruiert (products.json nicht mehr abrufbar):
Hausschuh gegen geschwollene Fuesse (FI/SE/NO), Inkontinenz-Unterwaesche
(SE/FI/NO, Dedupe mit UraFree stilso/alvenyra), Kinder-Barfussschuh,
Intimbeschwerden Frau 47+, Schilddruese (NO), Hand-Anti-Aging (NO),
Barfuss-Winterschuh (nur Video). Brand-Verdacht: Ad-Copy nennt den Shopnamen
als Produktnamen ("Norva-alusvaatteet ovat upeita"), Pages heissen wie der
Shop. Keine SKU erreicht 3 Bild-Ads ueber 10k im Fenster, Ersatzbetreiber
gesucht (faera.it fuer Inkontinenz-Unterwaesche, gleiche Ad-Vorlage auf
Italienisch, aber ebenfalls tot/kein DNS; bewegungsmeister/orthotal/
ultradries nur Video oder Brand).

Norva-Netzwerk fuer alle drei Bedingungen erschoepft, Stand 09.12.2026. Der
Grenzfall "Norva-Hausschuh" aus dem Gadgets-Lauf ist damit final NEIN.

# glowyft.co/.com vollstaendig gemined, 09.12.2026: 0 Kandidaten

glowyft.co leitet per 301 auf glowyft.com. 16 Shopify-SKUs, Vendor "Glowyft",
kein Titel enthaelt den Shopnamen (PurePath, DentalPulse, ShortStyle,
TrimBelly, GlowSmile, PawGuard, PhysioPro, VitaSkin, CuddlyKoala, Femina,
IonDrops, LuxeLash, LumiWhyte, SleepDoc AirFlow), kein Abo. Betreibernetzwerk
nach Abschnitt 28. Die beworbenen Funnel-Produkte (Reviora, SmokeFree,
HearXtreme, Livion, ClearVision) stehen NICHT im Shopify-Katalog, laufen nur
ueber Funnelish-Codes (Produktkuerzel+Laendercode+Datum, z.B. HXDE1203225 =
HearXtreme DE 03.12.2025). Netzwerk seit 15.09.2026 komplett still
(activeDuplicates 0 ueberall).

Reviora (Anti-Aging): Erststart 16.10.2025 bei tankade.com (SE, Page
BlommaGlow), vor dem Fenster, alle Funnel tot (glowyft .co/.com und tankade
alle 404). Nicht wieder vorschlagen. SmokeFree (Rauchstopp-Spray) laeuft seit
10/2024 bei goobody.com und seit 09/2025 bei vitalicht.com, Nische bei J9
belegt (Smokola/ZeroSmoke/NicoZen). HearXtreme (Ohrspray) laeuft seit
19.09.2025 bei beautogy.com. Beide kein Saison-Launch.

Ad-Pool-Hinweis fuer ClearLenz (Produktfunde Z.3), appUrls NICHT per get_ad
bestaetigt, vor Eintrag pruefen: ClearVision (glowyft.co) ist dasselbe
Produkt, FI-Funnel lebt (www.glowyft.co/CVF11118225/adv2, 200), 5 FI-Ads
(60.774/52.255/50.345/30.454/29.386) und 2 DE-Ads (49.988/29.728), alle
inaktiv.

Suchtipp: glowyft-Produkte ueber das Code-Token im Pfad finden (z.B.
/RVF1113225), "anywhere contains Reviora" mischt die echte Marke reviora.nl
dazu (Rugbrace).

glowyft.co/.com fuer alle drei Bedingungen erschoepft.

## Sheet-Schreibfehler korrigiert, 09.12.2026: Funnel-Links waren reiner Text, nicht klickbar

Jeannine hat es im Sheet gemeldet: "die links sind nicht klickbar im sheet
von den neuen produkten." Pruefung ergab: in allen 10 neuen Zeilen (Z.12-21)
standen die FUNNEL-Links (Spalten G-I) als reiner Text drin, z.B.
`shopmanura.com/clario-air-ionizer-sp/advert-2 SE Advertorial`, ohne
`HYPERLINK()`. Nur die AD-Links (Spalten J-S) waren korrekt als
`=HYPERLINK("https://...";"Ad 1")` geschrieben.

**Pflicht ab jetzt: jeder Funnel-Link in Spalte G, H oder I ist eine
`HYPERLINK()`-Formel**, genauso wie die Ad-Links, nie reiner Text mit der
URL drin. Format: `=HYPERLINK("https://domain.com/pfad";"Sprache Typ")`,
Trennzeichen Semikolon (diese Spreadsheet-Locale nutzt `;`, nicht `,`).

Zusaetzlich gefunden: Zeile 17 (EELHOE) hatte einen Spaltenversatz, die
Beschreibung stand in Spalte I (Funnel 3) statt in Spalte F (Beschreibung).
Immer pruefen, dass F die Beschreibung traegt und G-I nur Funnel-Links oder
leer sind, bevor eine Zeile als fertig gilt.

## Nachtrag 09.12.2026: auch aeltere Zeilen (2-11) betroffen, jetzt komplett geprueft

Jeannine meldete nach der ersten Korrektur: "immer noch nicht alle". Pruefung des
gesamten Blatts (Zeile 2 bis 21, Spalten G-I) ergab zwei weitere betroffene
Zeilen aus der Zeit vor diesem 20-Produkte-Auftrag: Zeile 8 (LungClear/Respira,
alle 3 Funnel-Zellen reiner Text) und Zeile 11 (FlexiVita, alle 3 Funnel-Zellen
reiner Text). Korrigiert, teils nur mit Domain ohne Pfad (zenicx.com, aestevi.com,
zanondo.com, sundhedsblog.com), da der urspruengliche Pfad in der Zelle nicht
vermerkt war und nicht erfunden werden darf (Regel 2).

**Nach jeder Sheet-Korrektur das ganze Blatt pruefen, nicht nur die zuletzt
bearbeiteten Zeilen.** Pruefmethode: `get_spreadsheet` mit `includeGridData`
auf die Spalten G:I, dann per jq/Python auf `userEnteredValue.stringValue`
filtern (jede nicht-leere Zelle ohne `formulaValue` ist ein Fehler). Stand
09.12.2026 nach dieser Korrektur: 37 Funnel-Links in Zeile 2-21, alle als
`HYPERLINK()`-Formel bestaetigt, 0 reine Textzellen uebrig.

## Welle 23 Teil 1, DE/AT/CH (deu) Painpoint-Nachtrag, 09.12.2026: 0 Kandidaten

Neue, bisher nicht abgesuchte Painpoint-Begriffe in beiden Fenstern (Bedingung 1/2
und Saison) liefern zusammen nur 7 Bild-Websites ueber 10.000 Reach, alle bekannt,
Marke oder Dauerlaeufer. DE/AT/CH bleibt damit fuer alle drei Bedingungen erschoepft.

**Grenzfall final NEIN (09.12.2026):** medinelle.com/skin ist SkinSwift™,
Creme gegen Warzen/Hautanhaengsel. Nur 1 Bild-Ad ueber 10k (138.512),
zweitstaerkste nur 9.364. Aelteste bekannte Ad 28.10.2025, vier Tage vor
dem Saisonfenster, also Dauerlaeufer nach strenger Lesart (wie HairRevive,
HoerFrid). Scheitert unabhaengig an 3-Ads-Minimum UND Fenster. Der Funnel
selbst lebt noch (/skin/341/de HTTP 200, 137.753 Byte), kein Ersatzbetreiber
noetig. **Neuer Fingerabdruck:** ein lebender medinelle-Pfad liefert 75 bis
138 KB, ein toter Pfad 96.749 Byte; die 404-Domainwurzel (180.262 Byte)
bedeutet also nicht, dass das ganze Netzwerk tot ist. Erledigt, nicht erneut
pruefen.

**FreshGaze-Netzwerk (Traenensaecke):** Dauerlaeufer seit 07.10.2025, vier
Betreiber (linda-leben.com, larana-life.com, vitalicht.com, hildas-waren.de,
spreach.de), hildas-waren-Funnel tot (404, 96.749 Byte).

**Liste fuer `link notContains` bei kuenftigen DE-Bildlaeufen:**
essentialbeautydeals.de, gesundheits-news.com, morgeskin.com, alexeve.de.

## Welle 23 Teil 2, IT, 09.12.2026: 0 Kandidaten, jetzt vollstaendig erschoepft

Drei Keyword-Durchgaenge (je 20 Begriffe, u.a. Cellulite, Ischias, Tinnitus,
Lipoedem, Fersensporn, Neuropathie, Reflux, Wechseljahre) brachten 18, 18 und
20 Websites, alle `hasMore: false`, keine einzige Ad aktiv (lastSeen 10.09.2026
oder frueher). IT bestaetigt sich damit fuer alle drei Bedingungen aus 29.1
als erschoepft, jetzt auch mit den neuen Painpoint-Begriffen.

**Neues totes Netzwerk:** nuovomedica.com/medinuovo.com/medinovashop.com
(Abnehm-Supplement, IT/ES/FR, Start 02.12.2025, alle Funnel tot: 404 oder
SSL-Zertifikat passt nicht zur Domain). Vermutlich dasselbe Produkt wie
bienetreslim.com (Page "Gezond Leven", FR/BE/ES/IT, Start 17.10.2025,
Dauerlaeufer-Falle, nicht belegt). Weitere tote Domain: orviana.com (SSL
falsch, Pfade /iterpc Tinnitus, /hvx Haemorrhoiden, /clp Pigmentflecken),
thebioedge.co (GoDaddy-Parkseite).

**Suchtipp fuer kuenftige IT-Laeufe:** ein Keyword-Durchgang ohne `created`-
Grenze findet fast nur am 10.09.2026 ausgelaufene Ads. Gleich `lastSeen
within 14` setzen statt ohne Altersgrenze zu suchen, spart Credits.

## Welle 23 Teil 3, ES und NL, 09.12.2026: 0 Kandidaten je Sprache

ES (spa) und NL (nld) sind nach dem Painpoint-Nachtrag und dem Saisonfenster
(Bedingung 3) fuer alle drei Bedingungen aus 29.1 erschoepft.

**ES, VitalCabello final NEIN (09.12.2026):** articulo.cojiline.com, nur
2 Bild/DCO-Ads ueber 10k (23.980/12.892) statt der noetigen 3, Fenster nicht
erfuellt (4-Tage-Testwelle 01.-04.11.2025, aelteste Ad 30.10.2025, vor dem
Saisonfenster), Shop cojiline.com gibt HTTP 402 "Tienda no disponible",
kein Ersatzbetreiber gefunden. Erledigt, nicht erneut pruefen.

**NL, Pool-Hinweis fuer bestehende Sheet-Zeile (KORRIGIERT, siehe Welle 26
Teil 2):** Dieser Hinweis war falsch. elvagrace.com/prostaguard ist NICHT
ProstaVita, sondern unser eigenes NLBE-Produkt "prostaquard" (Funnel Sheet
NLBE lfd. Nr. 84). Nicht fuer Zeile 20 verwenden.

**NL, bereits ausgeschlossen:** DryControl, Dedupe-Ausschluss aus frueherer
Welle, kein neuer Fund.

## Welle 23 Teil 4, FR, 09.12.2026: 0 Kandidaten, jetzt vollstaendig erschoepft

Drei Durchgaenge (Bedingung-1-Refresh mit und ohne Reach/Datum, search_pages
nach Top-Seiten) plus zwei Keyword-Listen (je 20 Begriffe, u.a. cellulite,
varices, jambes lourdes, acouphenes, canal carpien, couperose, fasciite
plantaire) und ein kompletter Saison-Durchgang (Bedingung 3, 58 Websites,
hasMore false) fanden keinen tabellenfaehigen Kandidaten. FR ist damit fuer
alle drei Bedingungen aus 29.1 erschoepft.

**Grenzfaelle, nicht aufgenommen:**
- Magnetfeld-/Magnetarmband gegen Gelenkschmerzen (clevyva.com/heal, Start
  05.11.2025, 8 Bild-Ads bis 315.769): Funnel tot (404), Ersatzbetreiber
  eliovence.com/cacode/adv (CalmCore) hat nur 1 Ad ueber 10k. Nach strenger
  Lesart Dauerlaeufer, da dasselbe Produkt schon ab 03.08.2025 als VitaBrace
  auf try.evolve-paris.fr lief. Laeuft auch als livunea VitaBrace, siehe
  Netzwerk-Hinweis unten.
- Visionel-Katarakt-Augentropfen (biopicklabo.com), nur 1 Bild-Ad ueber 10k,
  scheitert an Mindestzahl.
- HairRevive, Haarausfall in der Menopause (sunuris.com), aelteste Ad vom
  27.10.2025 (SE), liegt vier bis fuenf Tage vor dem Fenster, Dauerlaeufer
  nach strenger Lesart.

**Neue Netzwerk-Erkenntnisse:**
- clevyva.com ist die franzoesische Schwester von medinelle.com (DE, siehe
  Welle 23 Teil 1): gleiches Pfadmuster /<slug>/<nr>/fr bzw. /de, gleiche
  404-Fingerabdruecke (180.262 Byte Wurzel, 96.749 Byte toter Pfad), komplettes
  Netzwerk lastSeen 10.09.2026, also offline.
- Magnetarmband/Magnetfeldgeraet gegen Gelenkschmerzen laeuft unter mehreren
  Namen auf mehreren Domains (VitaBrace auf evolve-paris/livunea, clevyva
  heal, CalmCore auf eliovence): bei Dedupe-Fragen als ein Produkt behandeln.

## Welle 23 Teil 5, SE, 09.12.2026: 0 Kandidaten, 1 Grenzfall (HoerFrid)

Domain-Tiefensuche ueber die bekannten SE-Mehrprodukt-Betreiber (nevygalleria,
ellanza, sundvel, glimmerald, luvanelle, widerra, halsiva) plus zwei
Keyword-Listen und ein Saisondurchgang: rund 85 verschiedene Websites gesehen,
kein tabellenfaehiger Kandidat. SE bestaetigt sich fuer alle drei Bedingungen
als erschoepft.

**Grenzfall, nicht aufgenommen:** HoerFrid, Tinnitus-Geraet (halsiva.com),
5 Bild-Ads ueber 10k per get_ad bestaetigt (36.234/26.775/24.863/17.655/
11.538, Start 28.11. bis 05.12.2025), Funnel https://www.halsiva.com/horfrid/advert
lebt (HTTP 200). Aelteste Ad startete am 28.10.2025, vier Tage vor dem Fenster,
daher nach strenger Lesart ein Dauerlaeufer, nicht sicher entschieden.
Dedupe-Verdacht gegen Tinnoxa (FI) und Audivelle, noch nicht zeilenweise in
Drive geprueft.

**halsiva.com faehrt mindestens 15 Produktpfade (Nov/Dez 2025), tot: klarsyn,
newklarsyn, rokfri, alkostoppa (alle 404, Ersatzbetreiber fehlt). widerra.com
Airelia entspricht Clario (Produktfunde Zeile 15, Ionisator gegen
Hausstaubmilben). ellanza.com ist Multi-SKU-Betreiber (Revida, OceAura,
ErectaBoost, maxipower, Dentahold, wartrelief). Die nordfarsk-Gruppe (siehe
nordfarsk.com-Mining unten) ist seit 10.09.2026 in AfterLib still.**

## nordfarsk.com-Netzwerk-Mining (SE-Zusatzauftrag), 09.12.2026: 0 Kandidaten

Alle 7 Netzwerkdomains (nordfarsk.com, pharmalora.com, lutivia.com,
norivana.com, modernbeautyblog.com, vita-trends.com, karlundlina.de) ab
01.11.2025, Reach ab 10k: 60 Ads gelesen, `hasMore true`. nordfarsk.com selbst
hat nur Haemorrhoiden-Videos und einen Dauerlaeufer (Orthovex, seit 08/2025).
Der Rest des Netzwerks (vita-trends, lutivia) ist der DE/FR-Arm, nicht SE,
und lastSeen liegt ueberall spaetestens am 10.09.2026.

**Hinweis fuer kuenftige DE-Laeufe, noch ungeprueft:** vita-trends.com
OptiRoll (3 Bild-Ads bis 43.289, Start 11.12.2025) und Haemorfrei (14
Bild-Ads bis 372.961, Start ab 21.11.2025, vermutlich Dauerlaeufer, da
nordfarsk haemorfrei schon seit Mai 2025 laeuft). Haemorfrei ist bereits als
HaemorFrei (Produktfunde Zeile 19) im Sheet, dies waere ein Pool-Hinweis.

## Welle 24 Teil 1, PL, 09.12.2026: 0 Kandidaten, Markt ohne Funnelish-Bestand

**PL hat derzeit gar keinen polnischsprachigen Funnelish-Bestand, unabhaengig
von Alter, Reach und Format.** `funnelish + language pol` liefert komplett
ohne Datums- und Reach-Grenze 0 Ads. Auch `country exact PL` hat nur 11
Funnelish-Websites ueber alle Zeiten, keine ueber 1.456 euReach (nordicbewell
Glowly CC-Cream, Make-up, Dachmarken-Tendenz, bereits abgelehnt). Alle drei
Bedingungen aus Abschnitt 29.1 sind damit leer. Das ist keine Tag-Verzoegerung
(fruehere Annahme), sondern tatsaechlich kein Bestand.

**Selbst ohne Funnelish-Pflicht bleibt PL fast leer:** mit language pol,
lastSeen 14 Tage, Reach ab 10k, Bildformate und 20 Painpoint-Begriffen bleibt
genau 1 Website (petformed.com, Tierbedarf, keine Gesundheitsnische). Die
Annahme, polnische Health-Funnel liefen auf Shopify statt Funnelish, ist damit
fuer das aktuelle Fenster nicht belegbar.

**Polnische Painpoint-Keywords als Sprachfilter unbrauchbar:** prostata,
kolagen, cholesterol, menopauza, stawy sind in mehreren Sprachen gleich und
ziehen DK/SE/DE/FR-Ads. Nur Woerter, die es ausschliesslich im Polnischen
gibt (bolu, stawow, kregoslupa, zamow, lysienie, nietrzymanie moczu),
funktionieren als Filter, aber `adText contains` ignoriert Akzente.

**Empfehlung:** PL bei kuenftigen "20 Produkte"-Wellen nicht mehr als eigenen
Sucher starten, hoechstens einmal pro Monat eine einzelne Wachposten-Messung
(funnelish + language pol, ohne weitere Filter).

**Hinweis ausserhalb des PL-Auftrags, nicht geprueft:** hairlossproductreview.com/css-advertorial
(englisch, EU-weit, DCO, 1.001.479 euReach, Start 14.10.2025, Page 682 Likes,
nur 2 aktive Ads auf der Page). Fuer die Tabelle untauglich (kein PL-Funnel,
Start vor dem Saisonfenster, nur 2 Ads), aber relevant falls ein kuenftiger
EN/IE-Lauf ihn noch nicht kennt.

## Welle 24 Teil 2, PT, 09.12.2026: 0 Kandidaten, Markt ohne Funnelish-Bestand

**Das AfterLib-Sprach-Tag `por` ist fuer EU-Ads praktisch tot.** `language por`
+ Reach ab 10k + 60 Tage liefert ueber alle Technologien hinweg 0 Treffer,
obwohl `country exact PT` (ohne Funnelish) zahlreiche portugiesische Brand-Ads
mit hoher Reichweite zeigt (Tous, L'Oreal PT, Yves Rocher PT, Women'secret).
Diese tragen kein `por`-Tag. Verschaerfung des PL-Befunds (Sprach-Tag haengt
nach): fuer PT ist das Sprach-Tag gar nicht mehr aussagekraeftig, belastbarer
Test ist `country exact PT` plus Body-Text-Pruefung auf ã, õ und -ção.

**Den PT-Markt gibt es, aber nicht auf Funnelish.** Gesamter Funnelish-Bestand
mit `country exact PT` ueber alle Zeit: 21 Websites, staerkste 441 euReach.
Alle drei Bedingungen aus 29.1 sind fuer PT damit leer, ueber 8 Suchwege und
rund 450 gelesene Ads/Websites gemessen (Bedingung 1/2/3, mehrere
Painpoint-Keywordlisten inkl. reiner PT-Marker wie voce/nao/entao/-ção,
search_pages mit language por).

**Einziger echter PT-Betreiber im Bestand:** vida-facil.com (CircuFlex™,
ConfortSleep), Page "Maria Perez te recomenda", PT-Ableger des bereits
abgelehnten ES-Netzwerks vivelaespana.com (corazoneco.com, vivella.org,
emocioni.es/.com). Nur 5 Ads, alle Video, Shopify-`/products/`-Seite ohne
Advertorial, alle inaktiv seit 09.09.2026, nur 1 Ad ueber 10k (37.425, Video).
Nicht tabellenfaehig: keine Bild-Ad, kein Advertorial-Funnel.

**Muster wie PL/GR/RO/CZ/HU:** portugiesische Painpoint-Funnel laufen, soweit
sichtbar, nur als Shopify-`/products/`-Seiten oder als EU-weite englische
Ads mit PT in der Laenderliste (Dachmarken/Nein-Liste: groundingwell,
relivex, myvitality, trybello, tryasuno, olavita, Grounding of Sweden,
trysoleva).

**Empfehlung:** PT kuenftig nicht mehr fuer "20 Produkte" einplanen, solange
Funnelish Pflicht ist. Damit gelten DE/AT/CH, FR, NL/BE, SE, IT, ES **und
PT** fuer alle drei Bedingungen aus 29.1 als erschoepft.

## Welle 24 Teil 3, UK/IE (eng), 09.12.2026: 0 Kandidaten, erschoepft bestaetigt

Alle drei Bedingungen aus 29.1 plus zwei Painpoint-Nachtraege (je 20 neue
Begriffe) bestaetigen den Stand vom 09.12.2026: UK/IE ist fuer eng
erschoepft. Bedingung 1 liefert fuer eng nur noch UraFree (schon im Sheet),
Bedingung 2 und 3 bringen den kompletten Bestand ohne neuen Kandidaten.

**Grenzfall, nicht aufgenommen:** Abnehm-Kapsel mit Ozempic-Angle
("no Ozempic, no injections"), Betreiber nationalsante.com/nationalsante-ie.com
(IE, Page "Nationale Sante France"), 6 Bild-Ads ueber 10k (91.010/35.941/
24.273/17.529/10.443, Start Dez. 2025, aelteste Domain-Ad 21.11.2025, also
im Fenster). Ausschlussgrund: Funnel tot und ohne Ersatzbetreiber (SSL-Fehler
auf nationalsante-ie.com, 404 auf allen nationalsante.com-Pfaden), zusaetzlich
Dedupe gegen Ozempa (FI). Nicht per get_ad bestaetigt, da ohnehin ausgefallen.

**nationalsante.com/nationalsante-ie.com ist ein IE-Mehrprodukt-Betreiber**
(Pfadmuster /adv<Nummer>, Pages "Nationale Sante France", "Janko", "Human
Health Plus"): neben der Abnehmkapsel auch Nicora Anti-Nikotin-Spray
(moegliche Netzwerk-Verbindung zu norgeroots.com/Nicora, ES, gleicher
Produktname und gleiches Startfenster, Hypothese nicht belegt) und eine
Blaehbauch-Kapsel. Alle Pfade tot (404 mit 555/564 Byte), seit 17.06. bzw.
25.04.2026 aus.

**Weitere neue tote Domains:** eloirahealth.com (SSL-Fehler, Nische ist
ProstaVita Z.20), discount.eirevita.com (Connection reset), fitmieux.com
(Proxy 502, Arterion-Dauerlaeufer aus orviene-Netz).

**Neue Marke fuer die Nein-Liste:** humehealth.com, laeuft ueber mehrere
Persona-Pages (Matt Evans, The Daily Vital Check, Linda Smith, The Health
Baseline) mit demselben Besucherwert, dominiert GB-Page-Suchen nach
Ad-Zuwachs. Fuer kuenftige GB-Page-Laeufe `link notContains humehealth.com`
setzen.

## Welle 24 Teil 4, NO, 09.12.2026: 0 Kandidaten, strukturell ohne EU-Reach

Reine norwegische Ads haben in AfterLib immer `euReach: null` (Abschnitt 24).
Eine NO-Zeile kann nur entstehen, wenn dasselbe Produkt parallel in einem
EU-Land mind. 3 Bild-Ads ueber 10k im Fenster hat. Bedingung 3 mit `language
nor`, onePer website: 63 Websites, hasMore false, also der komplette
Saisonbestand, aber nur rund 15 Domains haben ueberhaupt EU-Parallel-Ads
ueber 10k, und keine davon erfuellt alle Bedingungen gleichzeitig.

**Grenzfaelle, alle ausgeschlossen:**
- Hoegoa Kopfhaut-Peeling (serenwell.com, FI): 3 Bild-Ads im Fenster bis
  52.748, aber bereits als NEIN in Produktfunde Zeile 14 gefuehrt, laeuft
  nicht in NO.
- Norva Inkontinenz-Unterwaesche/Hausschuh (trynorva.com, heynorva.com):
  SE/FI-Ads bis 50.773 im Fenster, aber alle Funnel tot (Connection reset),
  Dedupe-Verdacht gegen UraFree bei der Unterwaesche.
- Abnehm-Supplement (medinovashop.com, IT): 5 IT-Bild-Ads bis 64.589 im
  Fenster, Funnel tot, Netzwerk seit Welle 23 als tot bekannt.
- revuxa revitafirm (NL/BE) und soberra: 3 bzw. weniger Ads, Funnel 404,
  soberra zusaetzlich Dedupe-Verdacht gegen DrankVrij.

**Neue Mehrprodukt-Betreiber mit NO-Ablegern (alle ohne ausreichenden
EU-Reach oder tot):** beaunelle.com (SE/FI/NO, thyroboost/skinrevive/
nailbiome/chestfit/flexocalm/neuropuls/nervlindra/spotless/UniRo, alle seit
10.09.2026 aus), puresvea.com (NO, wattix/calmanox/novera/nicotex/
nightcalm/jointiva, ohne EU-Reach), kvalios.com (NO/SE/FI, Urafree/
Sleepwell/MiteSeild/Legease/HyggeHeat/seniqo), revuxa.com/no (healvix/
smokequit/wartrelief/drycontrol/dermaunder/soberra/thyrowell/calmderm, NL-
Pfade 404), fleuvia.com (purr-fresh/wart_x/snore--calm/derma--burn).

**Dauerlaeufer (aelteste Ad vor 01.11.2025):** Healvix (vitalaura.dk, ab
17.10.2025, Dedupe HaemorFrei Z.19), CalmDerm (revuxa, 27.10.2025),
GlowReset (fenaline, 19.09.2025), NeumanWave (blisslins, 28.09.2025),
serenwell gastro (05.10.2025), VertiClear/ThyroWell (SE-Dauerlaeuferliste),
doktoreins/medinityrelief drsnooze (15.08.2025), aironica (14.11.2025,
Dedupe Clario Z.15).

**SE-Mehrprodukt-Netzwerke (halsiva, ellanza, glimmerald, nevygalleria,
widerra, luvanelle, sundvel) haben 0 NO-Ads.** Nur die halsiva-Schwester
mypurecosmetica.com fuhr eine NO-Ad (Lenora/Intertrigo, "Sopp"-Nennung,
11. bis 31.08.2026), ausserhalb des Fensters.

**Suchtipp fuer kuenftige NO-Laeufe:** Produktpfad-Token aus den
NO-Landingpages (z.B. healvix, dermaunder, calmderm, nicotex) als
gebuendeltes `link contains` ueber alle Domains fahren, das findet
EU-Parallelbetreiber auf fremden Domains, die eine reine Domain-Suche
nicht findet. Keywordlisten bringen in NO nichts, da `euReach` dort immer
null ist.

**Vertiefung 09.12.2026: alle 5 Mehrprodukt-Betreiber (beaunelle, puresvea,
kvalios, revuxa/no, fleuvia) jetzt vollstaendig ausgeschoepft, 0 neue
Kandidaten.** Jeder Produktpfad einzeln gelistet (12 bis 26 je Domain) und
per gebuendeltem `link contains` (rund 95 Tokens) EU-weit auf Parallel-
Operatoren geprueft. Keine Ad auf diesen 5 Domains hat noch `activeDuplicates`
ueber 0 (letzter lastSeenAt: revuxa NO 11.11.2026, fleuvia/beaunelle
10.09.2026, kvalios 02.09.2026, puresvea 17.06.2026). Staerkster Fund war
**DryControl** (Inkontinenz-Pflaster, revitasana.com, NL/BE, 6 Bild-Ads bis
82.933 im Fenster), aber Dedupe: steht schon im "Product Research-Team J9"
Blad1 Zeile 36. CTA-Pfad 404, Ersatzfunnel cozluxe.com/drycontrol lebt, aber
alle Ads dort unter 10k. Weitere Dauerlaeufer-Ausschluesse: ThyroWell
(salovio.com seit 12.02.2025), Revitafirm (hildas-waren.de seit 11.10.2025),
GastroPure (salovio.com seit 30.01.2025, zusaetzlich Brand-Verdacht
gastropure.eu). Nicotex (shop.dasgesundheitsblatt.com, DE/AT/CH) liegt zwar
im Fenster (aelteste Ad 27.12.2025), aber die Nische ist schon dreifach
belegt (Smokola, NicoZen, SmokeQuit) und alle Ads seit 10.09.2026 inaktiv.
Neue Brand-Funde: Lymphora (lymphora.eu, 2.153 Likes), luminelle-beauty.com
(Verdacht, Luminelle steht schon im Funnel Sheet FI/sunuris).
**Netzwerk-Erkenntnis:** revitasana.com gehoert zum selben Netzwerk wie
revuxa (DryControl, LymphaFlow, NeuroRelease, alle schon im Product-
Research-Team-Sheet erfasst). salovio.com ist der fruehste Betreiber
mehrerer Netzwerkprodukte (ThyroWell, GastroPure), bei neuen Funden aus
diesem Netz zuerst salovio nach dem aeltesten Start fragen, spart die
Dauerlaeufer-Pruefung. **Diese 5 Domains gelten ab 09.12.2026 als komplett
ausgeschoepft, ein erneutes Mining lohnt erst bei neuem activeDuplicates-
Anstieg.**

## Welle 25 Teil 1, EL, 09.12.2026: 0 Kandidaten, Markt ohne Funnelish-Bestand

**Das Sprach-Tag `ell` endet fuer den ganzen AfterLib-Index am 29.06.2026,**
auch ohne Technologiefilter. `language ell` + created 60 Tage liefert 0 Ads
ueber alle Technologien. Gleichzeitig gibt es aktuelle griechische Ads ohne
`ell`-Tag (`country exact GR` zeigt Text vom 12.11. bis 02.12.2026, z.B.
Lacoste GR, cheapchic.gr). Die Verzoegerung liegt bei rund 5 Monaten, deutlich
mehr als die rund 30 Tage bei `pol`. Fuer EL ist das Sprach-Tag also nicht
mehr aussagekraeftig, belastbar ist nur `country exact GR` plus Body-Text-
Pruefung auf griechische Schrift.

**Der Bestand fehlt aber wirklich, das Tag ist nicht die Ursache.** Auch ohne
Sprach-Tag: 0 griechischsprachige Funnelish-Ads in jedem der drei Fenster aus
29.1, und selbst ohne Funnelish-Pflicht keine griechischen Painpoint-Ads seit
Oktober 2025 (nur Mode-/Kosmetikmarken). Ein neuer Painpoint-Nachtrag mit 20
bisher nie benutzten griechischen Begriffen (schmerzen, knie, arthritis,
krampfadern, schnarchen, haemorrhoiden, prostata, tinnitus, haarausfall,
falten, cellulite, blaehbauch, verstopfung, schlaflosigkeit, ischias, nacken,
geschwollene fuesse, gichtzeh, zahnfleisch, cholesterin) brachte ebenfalls 0.

**Einziger echt griechischsprachiger Fund im ganzen Bestand:** ploviva-gr.shop
(Page "Berlin - Schoenheit"), Seifenriegel gegen graue Haare, alle Ads Videos,
Start 25./26.09.2023, staerkste Ad nur 857 euReach, Shopify-`/products/`-
Seite ohne Advertorial. Ein Funnelish-Tag auf Page-Ebene ist kein Beleg auf
Ad-Ebene: diese Page fuehrt funnelish in ihren technologies, ihre Ads selbst
fallen aber durch den ad-seitigen Funnelish-Filter. Mehrlaendertbetreiber
fuer GR/SK/SI/RO (ploviva-gr/sk/si/ro.shop), frueher nachtglanz.de und
calevina.com/.de.

**Empfehlung:** EL kuenftig nicht mehr mit eigenem Sucher einplanen, hoechstens
eine monatliche Wachposten-Messung `funnelish + country exact GR` mit
Body-Text-Pruefung, nicht ueber `language ell`.

## Welle 25 Teil 2, RO, 09.12.2026: 0 Kandidaten, Indexierungsluecke seit 08/2026

**AfterLib nimmt seit Ende August 2026 keine neuen reinen RO-Ads mehr auf.**
Die neueste Ad mit Tag `ron` startete am 01.08.2026, die neueste mit `country
exact RO` am 28.08.2026 (sie wird aber weiter gecrawlt, lastSeenAt aktuell).
Zum Vergleich hat `country exact HU` eine Ad mit Start 08.12.2026. Fuer RO
sind Bedingung 1 und 2 aus 29.1 damit strukturell nicht messbar, "0 frische
Treffer" sagt nichts ueber den echten Markt. Bedingung 3 (Saison) ist aber
vollstaendig gemessen (31 Websites, hasMore false): genau 1 rumaenischer
Funnelish-Treffer (top.ofertemag.ro, Heissluftfritteuse, keine Nische).

**Sonderzeichen-Pruefung braucht ș, ț und ă, nicht â und î** (letztere kommen
auch im Franzoesischen vor und fuehrten im Test zu Fehltreffern wie
qartel.co, castalux.com, veraholm.com).

**Rumaenische adText-Begriffe taugen kaum als Filter** wegen Akzent-Ignoranz:
"reducere" trifft Daenisch, "vedere"/"spate" Italienisch, "varice" Franzoesisch
und Italienisch. Brauchbar nur echte Grammatik (pentru, plata la livrare,
dumneavoastra), bringt aber im Funnelish-Bestand nur 4 bekannte Shop-Domains
ohne Nische (preturiwow.ro, zazza.ro, produstop.ro, pheromoneperfume.co).

**Der rumaenische Markt laeuft sichtbar ueber eigene Shops mit /cumpara/ bzw.
/produs/ ohne Advertorial** (ortopedio.ro, magazinultuturor.ro, ledcorp.ro),
bestaetigt das bekannte Muster oestlicher EU-Maerkte ohne Funnelish-Bestand.

**Empfehlung:** RO erst wieder einplanen, wenn `country exact RO` sortiert
nach started_at wieder Starts nach dem 28.08.2026 zeigt (Kontrollaufruf mit
limit 1 reicht).

## Welle 25 Teil 3, CZ, 09.12.2026: 0 Kandidaten, Bestand ist echt leer

**Anders als bei PL/RO hinkt bei CZ das Sprach-Tag nicht nach.** `country
exact CZ` zeigt frische tschechische Ads bis zum 08.12.2026 (Allegro,
Lancome, Dr. Max, Sephora, GymBeam, Pandora), nur keine einzige auf
Funnelish. Der leere Bestand ist also echt, kein Tag-Fehler. Alle drei
Bedingungen aus 29.1 sind leer, auch mit neuen Painpoint-Begriffen und
Body-Check auf č/ř/š/ž/ů/ě.

**Der gesamte tschechische Funnelish-Bestand ist abgeschlossen und alt:**
15 Websites mit Tag ces, 28 mit country exact CZ, ueber alle Zeiten. Die
letzte tschechische Funnelish-Ad startete am 26.02.2025. Bekannte Betreiber
(MedCare/SafeCare/BeCare CZ und SK-Zwillinge, evinedobreplany) sind alle tot.

**Hinweis fuer einen kuenftigen DE-Lauf, nicht geprueft:** vaerm.de
(elektrische Waermflasche) faehrt in CZ eine Bild-Ad mit 128.406 euReach,
Start 30.11.2026, fuehrt aber auf eine Shopify-/products/-Seite, Funnelish
nicht belegt (vermutlich NEIN), Dachmarken-Verdacht.

**Empfehlung:** CZ kuenftig nicht mehr mit eigenem Sucher einplanen, hoechstens
eine monatliche Wachposten-Messung `funnelish + language ces` ohne weitere
Filter, wie bei PL.

## Welle 25 Teil 4, DK, 09.12.2026: 0 Kandidaten, Netzwerk hverdagskomfort.dk ausgeschoepft

**Das Netzwerk hverdagskomfort.dk/skandilivsstil.dk/voxosa.dk ist jetzt
vollstaendig ausgeschoepft.** Seit dem 18.10.2026 lief dort keine neue Ad
mehr. Alle bekannten Produktpfade sind entweder schon im Sheet (frimod JA),
als Ad-Pool anderer Zeilen vergeben (kontira/UrinaFix, ledara/FlexiVita,
lungero/LungClear, protara+tandprotese/Microvia, naesefri/Nosita FI Z.107,
hovedro/eigenes Produkt FRCA-UK) oder bereits abgelehnt (liftara=Liftala
FI Z.7, nervero=Dedupe SciaRelief, stroemara=Research-Team NEIN) oder haben
zu wenige Ads (intimro, nervefri, klaroje, tidlos, horoklar, synara, rogfri).

**Zwei neue Dedupe-Funde:**
- **Svimro** (hverdagskomfort.dk/svimro, Schwindel-Roll-on hinter dem Ohr,
  5 Bild-Ads bis 33.988, Start Dez. 2025) ist dasselbe Produkt wie SteadyEar
  (schon im Funnel Sheet NLBE, liodall.com/SteadyEar), gleiches Advertorial-
  Geruest. Dauerlaeufer seit 30.07./22.08.2025 bei ebellita, puraglory,
  discount.nervena, kylariblog, hildas-waren (earease), glimmerald
  (SpinFree, NL). Auch kelia.nl/vertigo-dk ist dasselbe Produkt.
- **Hoerofix** (hverdagskomfort.dk/horofix, Hoerverlust/Tinnitus) nutzt
  dasselbe Advertorial-Geruest wie DearEar und Audivelle (HNO-Aerztin,
  Cochlea-Zellen), Dedupe. Nur 2 reine Bild-Ads ueber 10k ohnehin unter dem
  Minimum.

**Weitere Grenzfaelle, alle Dauerlaeufer oder ohne Nische:** Rogfri
(Rauchstopp, Nische schon besetzt), Renhud (aelteste Ad 17.10.2025,
wiserglow/vyensa), GladHud™ (Haarentfernung, laeuft seit 02.05.2025,
salgbutikk.com, kein Painpoint).

**Ganz DK (ausserhalb des Netzwerks): alle drei Bedingungen vollstaendig
gemessen** (B1 8 Websites, B2 6, B3 20, alle hasMore false), kein neuer
Kandidat. Neue Grenzfall-Notiz: nuvia.dk/revalen ist ein Potenz-Angle
("Naturlig funktion", "Piller i natskab"), gesperrte Nische, nicht aufnehmen.

**Empfehlung:** DK ist fuer dan in allen drei Bedingungen erschoepft. Ein
erneuter DK-Lauf lohnt sich erst nach neuen Starts im Netzwerk oder im
Gesamtmarkt.

## Welle 25 Teil 5, DE vita-trends.com-Verifizierung, 09.12.2026

**OptiRoll (vita-trends.com) ist kein Kandidat.** Schon abgelehnt (Research-
Team Z.63 "No", gezeigt.md Z.141) und Dauerlaeufer nach strenger Lesart:
aelteste Ad vom 15.12.2024, seitdem durchgehende Wellen. Die 3 Dezember-2025-
Bild-Ads ueber 10k (43.289/27.582/25.378) sind nur eine weitere Welle, kein
Launch. Alle Ads `activeDuplicates` 0, `lastSeenAt` spaetestens 10.09.2026.

**HaemorFrei (Produktfunde Zeile 19) hat einen bestaetigten Ad-Pool-Zuwachs
erhalten:** 3 weitere per get_ad bestaetigte Bild-Ads (21.122/19.059/16.861,
Start 12.-14.12.2025) in Ad8-Ad10 und Spalte T eingetragen, D19 auf
14.12.2025 aktualisiert. Gesamtbestand vita-trends.com/haemorfrei: 19
Bild-Ads, 14 davon im Saisonfenster, 10 jetzt im Sheet. **Wichtiger Befund:**
Das Produkt laeuft auf vita-trends.com nachweislich seit 01.02.2025 (aelteste
Bild-Ad 07.05.2025) und waere als NEUES Produkt nach strenger Lesart ein
Dauerlaeufer. Fuer Zeile 19 aendert das nichts (Jeannine hat schon JA
gesetzt), aber bei kuenftigen Dedupe-Fragen gegen dieses Produkt beachten.

**Zusatzdurchgang DE/AT/CH (Bedingung 3, Reach ab 30k, unbekannte Domains):**
0 neue Kandidaten. gelenkmagazin.de/reaktive-arthritis (223.227 Bild-Ad,
Start im Fenster) ist eine weitere Veda-Naturals-Front (9x "Veda Naturals®"
im Text, verlinkt heilpraktikerzentrum-berlin.de), nur 2 Bild-Ads ueber 10k,
NEIN. apotheke-franziskus.info und kylariblog.com/vsp-de (Dedupe ClearLenz
Z.3) sind Dauerlaeufer seit 28.09. bzw. 06.08.2025. zelevoria.com/optw2
(OptiWatt Stromsparer) ist Haushalt ohne Painpoint.

**Korrektur:** vita-trends.com-Domainwurzel gibt 402 (Shop geschlossen), die
Funnel-Pfade auf den Subdomains `rabatt.` und `secure.` laden aber weiter
mit HTTP 200. Der bisherige Wissensbasis-Eintrag "Korrektur zu
vita-trends.com" war fuer die Funnel-Pfade zu eng formuliert.

## Welle 26 Teil 1, HU (hun), 09.12.2026: 0 Kandidaten

Kombiniertes Fenster aus 29.1, alle drei Bedingungen, nur HU, kein anderer
Markt im selben Aufruf.

**Das Sprach-Tag `hun` ist seit 27.02.2025 fuer den ganzen Index eingefroren.**
`language hun` ist fuer jede Messung nach diesem Datum wertlos, egal welches
Fenster. Belastbar ist nur `country exact HU` bzw. `country in HU` plus eine
Pruefung des Anzeigentexts. Gegenprobe: ungarischer Text (nicht Funnelish)
ist im Index bis Anfang Dezember 2026 vorhanden, die Tag-Verzoegerung ist
also real und betrifft nur das Tag, nicht den Index.

**Bester tag-unabhaengiger Sprachtest fuer Ungarisch:** `adText contains` mit
Funktionswoertern, die es nur im Ungarischen gibt (hogy, csak, minden,
nagyon, utánvét, rendelje, szállítás). Painpoint-Begriffe wie fájdalom, bőr,
nyak oder térd taugen wegen der Akzent-Ignoranz der Suche NICHT, sie trafen
nur SE-, NO- und DK-Ads. Beim Pruefen eines gefundenen Texts sind ő und ű
eindeutig ungarisch, á, é und ö dagegen mehrdeutig.

**Ergebnis:** Der ungarische Funnelish-Bestand ist echt leer, nicht nur
tag-verzoegert: ueber alle Zeiten nur 4 Websites, die juengste Ad vom
14.02.2025 (lastminutedealzz.com Laufband, zincrc.com Minibohrer,
hu.hairoff.co Haarentfernung, officialpsychicmarie.com/hu Hellseherin, alle
inaktiv, keine davon unsere Nische). Auch mit Bedingung 1/2/3 ueber
`country in HU` plus Pruefung auf ő/ű: 0 ungarische Treffer, nur EU-weite
englische (teils deutsche/spanische) Ads ohne Landessprache. Painpoint-
Nachtrag (20 neue Begriffe, Funnelish-Pflicht fallen gelassen) findet nur
search.zenspotter.com (Suchmaschinen-Arbitrage, kein Funnel) und
plant-immortelle.com/hu-hu (slowenische Shopify-Kosmetikmarke, Video). Damit
gilt fuer HU dasselbe wie fuer CZ: kein Tag-Fehler, sondern kein Bestand.

**HU vs. RO, Kontrollwert:** RO bleibt eingefroren, neuester
`country exact RO`-Start jetzt 29.08.2026 (vorher 28.08.2026, praktisch
unveraendert). HU hat ein anderes Problem als RO: die Erfassung ueber das
Land laeuft normal weiter (Starts bis 08.12.2026), nur das Sprach-Tag `hun`
ist eingefroren. Fuer RO sind Bedingung 1 und 2 strukturell nicht messbar,
fuer HU sind alle drei Bedingungen messbar, aber nur ueber `country`, nie
ueber `language hun`.

**Empfehlung:** HU kuenftig nicht mehr mit einem eigenen Sucher einplanen.
Hoechstens einmal im Monat als Wachposten Funnelish mit
`adText contains [hogy, csak, minden, nagyon]` pruefen, nicht ueber
`language hun`.

## Welle 26 Teil 2, NL/BE (nld) ProstaGuard-Pool-Verifizierung, 09.12.2026: Hinweis aus Welle 23 widerlegt, 0 neue Kandidaten

**ProstaGuard (elvagrace.com/prostaguard) ist NICHT ProstaVita (Produktfunde
Zeile 20).** Beide Advertorials selbst geladen (HTTP 200, nl-NL):
ProstaGuard ist kaltgepresstes Kuerbiskernoel plus Saegepalme, Ich-Erzaehler
"Matthias Chevalier", Angle Inkontinenz/zwei Mechanismen (DHT + Blasenmuskel).
ProstaVita ist Kuerbiskernextrakt, Afrikanische Pflaume, Kupfer, Zink,
Interview-Angle mit erfundener Aerztin "Dr. Anna de Vries", mit Libido-
Anteil. Gemeinsam ist nur die Prostata-Nische, nicht Rezeptur, Story,
Persona oder Produktname. **Wichtiger:** ProstaGuard ist unser eigenes
NLBE-Produkt "prostaquard" (Funnel Sheet NLBE lfd. Nr. 84, 22.01.2026,
Erika). Der fruehere Pool-Hinweis aus Welle 23 Teil 3 war falsch und ist
oben korrigiert. Zusaetzlich sind alle elvagrace.com-Ads laut get_ad seit
06.08.2026 inaktiv (0 activeDuplicates, Page "BeautyFuel" 0 aktive Ads) und
liegen nur ueber Bedingung 3 im Fenster, nicht ueber 1 oder 2.

**elvagrace.com-Netzwerk ausgeschoepft:** nur 3 Pfade ueberhaupt,
`/prostaguard` und `/tanluxe` schon als eigene NLBE-Produkte gebaut
(lfd. Nr. 84 und 83), `/rejuvatex` (Anti-Falten) mit staerkster Ad nur 5.974
euReach, unter der Grenze.

**Zusatzdurchgang NL/BE Bedingung 1/2/3: 0 neue Kandidaten.** Bedingung 1
(28 Tage, onePer website, 40 Websites, hasMore true): alle Bild-Ads ueber
10k bekannt, gesperrt oder Brand (rootscosmetics Brand, luganoworld
HeatGlove Watchlist, glow-elle MicroPulse Blutzucker gesperrt, levenoras
ClearLenz schon Zeile 3, livunea Volumizer schon abgelehnt), Rest Videos.
Bedingung 2 (14 Tage, 30 Websites, hasMore false, Bestand vollstaendig):
Ahead/ReliveX/mellow NOIR Brands, Heizgeraete/vivluna/mooinatuurlijk/PuurSkin
Dedupe, neu aber raus: mannenmind.com (Testo-Listicle, nahe Potenz-Nische,
NEIN), blog.mijngezondehond.nl (Tierbedarf). Bedingung 3 (Saison, 50
Websites, hasMore true): beautefix/cleanfitmagazine/glowfem/trymori sind
Dauerlaeufer (Start Juli bis Sept. 2025, scheitert an strenger Lesart),
femabel.com/AeroFresh und luvaur.com/blitz sind Haushalt/Tierbedarf,
heallure.com/snorelab nur 1 Ad ueber 10k, bellablaine.com/candidarein nur 2
Ads im Fenster und nahe Pilz-Nische, medicarestore.nl/Ozempil ist Dedupe
(NLBE lfd. Nr. 58/155), tijdomloslaten.nl/loslatenboek.nl/lichaamstaalbijbel.nl
sind Buecher.

**Grenzfall Elyra (nativa-glow.com/elyra-adv), kein neues Produkt:** 7
Bild-Ads im Fenster, staerkste 81.482, aelteste Ad 16.12.2025, Funnel lebt.
Dasselbe Produkt laeuft aber schon als eigenes NLBE-Produkt "retinol" auf
bluout.com/elyra (Funnel Sheet NLBE lfd. Nr. 114, 18.02.2026) und zusaetzlich
auf zenicx.com/NL-elyra/artikel (263.782 Reach, Start 08.02.2026). Hoechstens
ein Ad-Pool fuer unser eigenes Elyra, kein neuer Sheet-Kandidat.

**Fazit NL/BE:** Fuer Abschnitt 29.6 bleibt NL/BE duenn und sollte im
Auftrag "20 Produkte" nicht weiter beansprucht werden.

## Ad-Nachsuche Frimod (Produktfunde Zeile 16), 09.12.2026: Soberra/Frimond identifiziert, DrankVrij-Dedupe geklaert

Auf Jeannines Wunsch weitere Ads zu Frimod (hverdagskomfort.dk/frimod,
Pflaster gegen Alkoholverlangen) gesucht. 24 weitere Bild-Ads ueber 10k
gefunden und per get_ad bestaetigt, 6 davon (121.822/101.458/56.096/
43.447/37.138/23.010) als Ad5-Ad10 ins Sheet aufgenommen, 10 weitere als
Reserve in Spalte T.

**Dasselbe Pflaster laeuft EU-weit vor allem als Soberra ueber rund 30
Domains** (elyma.de, bodynity.com, revuxa.com, sorialy.com, elissium.com,
flowwearing.com, tjdeals.co, go.wangkart.store, thriftyoutlet.shop,
veluvia-vital.ch, liodall.com, nuvia.dk, belifier.com, treduce.com u.a.),
dazu ein Nachfolge-Netzwerk **Frimond™** (Pfadmuster `/<LAND>/frimond-20|30`
auf zynvannahalsa.com, ariovala.com, valavana.com, elavenzi.com,
vivealthea.com, altheavive.com, sunvanna.com, biovanna.com). Belege: gleicher
Hook EU-weit uebersetzt, gleiche Wirkstoffe (Kudzu, Magnesium, B-Vitamine,
Mariendistel), identisches White-Label-Packungsdesign "ANTI ALCOHOL PATCH"
nur mit getauschtem Logo, und die eigene Frimod-Bestands-Ad nennt im Bild
selbst "Soberra-plasteret". **Keine Brand:** soberra.com leitet auf einen
Domain-Marktplatz (zum Verkauf), ueber 40 Pages mit 9 bis 900 Likes teilen
den Namen, zwei Ads mit ®/™ sind kein Beleg fuer eine Registrierung.

**DrankVrij-Dedupe geklaert (war in Zeile 16 als offene Frage vermerkt):**
Kein Dedupe. DrankVrij/AlkoStop (puraglory.com, Funnel Sheet NLBE Zeile 122
lfd. Nr. 120, Winning Products Zeile 27) ist eine **Tropfflasche**,
argumentiert mit GABA/Dopamin und Melatonin, hat ein eigenes Advertorial
("7 klare Gruende", Garantie 60 Tage). Frimod/Soberra ist ein **Pflaster**,
transdermal, mit Kudzu/Magnesium/B-Vitaminen/Mariendistel, eigene
Ich-Geschichte, Garantie 30 Tage. Nur die Nische (Alkoholverlangen) ist
gleich, Produkt und Darreichungsform nicht.

**Wichtiger Meta-Risiko-Fund:** Mehrere Ads und sogar die H1 unseres
EIGENEN Frimod-Funnels nennen woertlich einen Todeswunsch ("ønskede at
dø"/"wollte nur noch sterben"). Das steckt also schon im lebenden Funnel,
nicht nur in Competitor-Ads. Bei Nachbau/Relaunch pruefen. Ausgeschlossene
Ads: 2 Motiv-Dopplungen zur Bestands-Ad, 1 fremder Abnehm-Claim (22,5 kg),
2 Ads mit explizitem Todeswunsch im Haupttext (nicht nur linkDescription),
2 Frimond-Ads mit Leber-Umgehungs-Angle und Harvard/McLean-Studien-Claim
(vom Frimod-Funnel nicht gedeckt).

## Welle 27 Teil 2, FI-Refresh, 09.12.2026: Bedingung 1-3 leer, 2 Grenzfaelle ueber Painpoint-Nachtrag (techfibrr.com)

Nur Sprache fin, kein kombinierter Laenderfilter. **Tag-Pruefung:** `fin`-Tag
ist aktuell (Treffer bis 08.12.2026), keine Verzoegerung wie bei HU/EL/PL,
die Funnelish-Leere ist also echt. Bedingung 1 (3 Websites), Bedingung 2
(2 Websites) und Bedingung 3 (22 Websites, hasMore false) ergeben 0
Kandidaten, alles bekannt/Brand/Dauerlaeufer/Dedupe/gesperrt.

**Neues Betreibernetzwerk techfibrr.com, NICHT Funnelish:** Multi-Brand-
Checkout ("Low Prices and Exclusive Brands") mit Dutzenden eigenen TM-Namen
(ApexHeat, EmberHug, AeroLusso, KneeNetic, SpineBuzz u.a.), je Produkt eine
eigene statische Advertorial-Domain (get<produkt>.com/<sprache>/), Pages
alle von Mai 2026 mit unter 15 Likes aber ueber 260 aktiven Ads. Wird von
Funnelish-Filtern nicht erfasst, nur ueber Painpoint-Nachtrag ohne
Funnelish-Pflicht gefunden. Zwei Grenzfaelle daraus (Bedingung 3, aber
Dauerlaeufer-Daten Mai 2026, also nicht im Saisonfenster, trotzdem als
aktuelle/hochreichige Dropshipping-Funde gemeldet):
- **KneeNetic** (Kniebandage, getkneenetic.com/fi, FI+DK+NL/BE+FR/BE),
  8 Bild-Ads ueber 10k (staerkste 74.222), Start 13.-15.05.2026. Brand-
  Verdacht wegen techfibrr.com-Dachmarke, zusaetzlich Dedupe-Hinweis gegen
  Kniebandage (Kriterien Abschnitt 108) und Research-Team Z.162 (orthotal).
- **SpineBuzz** (Vibrations-Haltungstrainer, getspinebuzz.com/fi, FI+SE),
  nur 3 Bild-Ads ueber 10k (17.120/15.781/13.429), Start 26.-27.05.2026,
  kein Puffer. Kein Dedupe-Treffer.

**B12-Grenzfall (aivovitamiini/Hirnnebel), Fenster erfuellt aber alle
Funnel tot:** zynvannahalsa.com/zynvanna.com/serivanna.com/tanvanna.com-
Netzwerk, 13 Bild-Ads ueber 10k im Saisonfenster (aelteste Ad 17.11.2025,
also kein Dauerlaeufer), aber alle 4 Betreiberdomains heute 404/502/
Parkseite. Kein lebender Funnel, daher kein Kandidat trotz erfuelltem
Fenster. Bereits Dedupe-Verdacht gegen B12/vitanerv (Success Sheet Z.81/90,
Funnel Sheet FI Z.91) ohnehin vorhanden.

**Pruefung KneeNetic/SpineBuzz (09.12.2026): beide NEIN, kein Funnelish.**
techfibrr.com gehoert zu Agile Tech, UAB (Vilnius), rund 150 Artikel mit
eigenen TM-Namen, Advertorials als statische Bunny-CDN-Seiten auf
get<produkt>.com, Checkout Next.js, KEIN Funnelish, KEIN Shopify (get_ad,
get_page und Quelltext aller Seiten geprueft, products.json 404). Nach
Abschnitt 6b ist ein Kandidat ohne Funnelish ein Nein, auch wenn Tag und
Seite sich hier einig sind (die UNKLAR-Ausnahme aus Abschnitt 13 gilt nur
bei Widerspruch zwischen Tag und Seite). KneeNetic war sonst der staerkste
Fund der Welle (keine Brand, 8 Bild-Ads ueber 10k, Page waechst), scheitert
aber klar an 6b. SpineBuzz zusaetzlich: nur 3 Ads ohne Puffer, Reach seit
Wochen tot. Dedupe: KneeNetic-Produktart laeuft bereits als KnieSteun™
(Funnel Sheet NLBE Zeile 160, orthotal.com, anderes Design).

**Offene Methodikfrage fuer Jeannine (keine Blockade, nur Vormerkung):**
Der Pruefer wirft erneut die Frage aus Abschnitt 13 auf, ob 6b den
Technologie-Stack des Competitors meint oder nur die Nachbaubarkeit auf
Funnelish (Abschnitt 13 selbst sagt, der Sinn von 6b sei Nachbaubarkeit).
Bei techfibrr.com waeren beide Lesarten gegensaetzlich moeglich, hier aber
nicht blockierend, weil Tag und Seite sich einig sind (NEIN bleibt nach
aktueller Regel bestehen). Nur falls Jeannine 6b kuenftig als
Nachbaubarkeits-Test statt Tech-Stack-Test lesen will, wuerden Netzwerke
wie techfibrr.com (viele TM-Namen, kein Funnelish/Shopify, aber textbasiertes
Advertorial) zu Kandidaten.

**Welle 29 Teil 1, DE/AT/CH frischer Bedingung-1-Refresh (09.12.2026):
0 neue Kandidaten.** B1 (created 28 Tage) 16 Websites, B2 (lastSeen 7 Tage)
18 Websites, je hasMore false, rund 45 verschiedene Domains gesehen.
Gegenprobe gegen nachhaengende Sprach-Tags per `country` DE/AT/CH ergab
nichts Deutschsprachiges zusaetzlich (DE: nur EU-weite EN-Ads wie
joinhercules.se, checkout.ultradries.com; AT: 0; CH: nur bekannte oder
CH-exklusive Ads mit euReach null).

Zwei Grenzfaelle ohne Zeile:
- **VisionPro Q** (Sehkraft/Lipofuszin, vitalexperte.com/visionpro-q/adv,
  Page "Der Gesundheitsbote"): nur 1 Bild-Ad ueber 10k (24.609,
  https://app.afterlib.com/ads/01a19edb-83ff-7e87-8031-21a8718362ca),
  scheitert am 3-Ad-Minimum. Watchlist, Nachmessen 15.12.2026.
- **Flussklar** (Wassereinlagerungen, ayazure-vital.ch/flussklar/adv,
  neue CH-Front seit 07.11.2026, 80 aktive Unique Ads): nur CH, euReach
  null, keine EU-Parallel-Ad gefunden. Watchlist.

Netzwerk-Fund: `vitalexperte.com` (ohne `offer.`-Subdomain) traegt jetzt
laut `get_ad` das Funnelish-Tag, anders als die bisherige Notiz
"vitalexperte = Shopify/GemPages" (die galt fuer `offer.vitalexperte.com`/
InhaleMax, GemPages). Dieselbe Page "Der Gesundheitsbote" faehrt auch
Zenso Q, PowerMax, Arterion, Uronex, Optivara, Endurox, alle unter 10k
ausser Zenso Q und VisionPro Q. Fuer die DE-Ausschlussliste ergaenzt:
heilpraktikerzentrum-berlin.de, gesundheit-deals.de, femdisc.de,
vallera.store, shop2cen.com.

**Welle 29 Teil 2, NL/BE frischer Bedingung-1/2-Refresh (09.12.2026):
0 neue Kandidaten.** B1a (created 28, onePer) 23 Websites, B1b (ohne
onePer, nur Bildformate) 61 Bild-Ads auf 11 Domains, B2 (lastSeen 7) 22
Websites, B2 erweitert (lastSeen 14) 3 Websites, Zusatz `country NL`/`BE`
je 3 bzw. 1 Website, alle Durchgaenge mit hasMore false. elvagrace.com
erscheint in keinem Durchgang mehr, bestaetigt die Welle-26-Teil-2-Erklaerung
(inaktiv seit 06.08.2026, ProstaGuard = eigenes Produkt prostaquard).

Zwei Video-only-Treffer mit genau 0 Bild-Ads ueber 10k fallen nach
Abschnitt 29.3 raus und sind keine Kandidaten: ariavon.com/lymvida,
gezondpunt.nl/syn413. Fuer die Ad-Nachsuche vorgemerkt: levenoras.com
ClearLenz (Produktfunde Zeile 3) hat 3 frische Bild-Ads ueber 10k
(37.210/29.611/10.344), appUrls noch nicht per `get_ad` bestaetigt.

**Fazit beider Teile:** Fuer Bedingung 1/2 ist seit Welle 23 auf den
groessten Maerkten (DE/AT/CH, NL/BE) nichts Neues ueber 10k entstanden.
Stuetzt Abschnitt 29.6 (NL/BE duenn) und zeigt, dass ein taeglicher/
alle-2-Tage-Refresh auf denselben Maerkten keine neuen Treffer mehr bringt,
solange sich das Marktangebot nicht aendert.

**Welle 30 Teil 1, SE/FI frischer Bedingung-1/2-Refresh (09.12.2026):
0 neue Kandidaten.** Bestaetigt Welle 23/27: SE und FI sind fuer
Bedingung 1/2 erschoepft. SE B1 (created 28) nur 2 Websites, B2 (lastSeen
7) 10 Websites. FI B1 nur 1 Website (Bedground), B2 nur 2. Gegenprobe
ueber `country` SE/FI ergab nur bekannte oder englische EU-weite Ads.

Zwei Grenzfaelle ohne Zeile:
- **Tryggid** (Notfall-ID-Anhaenger, careteq.co/tryggid-se, SE): nur 1
  Bild-Ad ueber 10k (20.068, +16.101 in 7 Tagen, waechst schnell), Watchlist,
  nachmessen um den 15.12.2026. careteq.co ist Betreibernetzwerk mit
  Tierbedarf-Dachseite (Page "Global Health Solutions", 101 aktive Ads).
- **Silvaya-Ad-Pool** (mooinatuurlijk.com/se/b504sknfldtrtmnt/adv, ist
  unser eigenes Produkt Silvaya, Produktfunde Zeile 5, JA): 2 frische
  Bild-Ads ueber 10k (33.159 dco unbestaetigt per get_ad, 29.838 dco
  bestaetigt), fuer die Ad-Nachsuche vorgemerkt, kein neuer Kandidat.

Ausgeschlossen (Auswahl): halsiva.com/smartfrid (Dauerlaeufer, Dedupe
SmaertFrid), drvitalex.com OrthoFlex Pro (Dachmarke), se.varumarkesbyn.com
DefyAge und se.merkevarecollective.com Nordic Tallow (Marken-Verbund),
journal.bedground.com/fi (Brand, Erdungslaken-Nische).

**Welle 30 Teil 2, FR/IT frischer Bedingung-1/2-Refresh (09.12.2026):
0 neue Kandidaten.** Bestaetigt Welle 23 Teil 2/4: FR und IT bleiben fuer
Bedingung 1/2 erschoepft. FR B1 (created 28) 4 Websites, B2 (lastSeen 7)
10 Websites. IT B1 5 Websites, B2 6 Websites. FR/BE separat ueber
`country BE` nur NL/EN-Ads, nichts neu Franzoesisches. Alle hasMore false,
rund 90 Ads und 40 Pages gelesen.

Kein Grenzfall mit Zeilenpotenzial. Hinweis ohne Handlungsbedarf: Elitary
Derma (Produktfunde Zeile 2, IT) hat eine neue Bild-Ad (18.205, Start
04.12.2026), ist aber laut Sucher schon als Ad1 eingetragen.

Fuer die Ausschlussliste ergaenzt: bellaviele.com, tuvee.shop,
velora-norden.store, holystrom.com/pages/fr-ocp-adv (neues Supplement
desselben Dauerlaeufer-Betreibers, 451 Reach). Neue Pages bekannter
Betreiber: "Jolie Vie" (luvra.it.com/maxorien), "Rotafix Ufficiale"
(shop.rotafixitalia.com).

Nebenfund fuer einen kuenftigen EN/UK-Sucher (hier nicht weiter geprueft,
da weder FR noch IT): checkout.ultradries.com/10x-reasons-int, englische
EU-weite Bild-Ad 22.091 euReach, Start 19.11.2026, aktiv, Page "Linda
Hartwell" (117 Likes), Funnelish-Tag. Dedupe-Verdacht gegen UraFree/
stilso.com.

**Welle 31 Teil 1, DK frischer Bedingung-1/2-Refresh (09.12.2026): 0 neue
Kandidaten.** Bestaetigt Welle 25 Teil 4: DK bleibt in allen drei
Bedingungen erschoepft. Gesamter frischer dan-Bestand nur 26 Ads auf 6
Domains, hasMore false, genau 1 Bild-Ad ueber 10k (Cervaris, bereits
Produktfunde Zeile 4, JA). Das dan-Sprach-Tag ist bestaetigt zuverlaessig
(Gegenprobe ueber `country DK` liefert dieselben Domains, nichts
Zusaetzliches Dänisches).

Dedupe-Bestaetigung: `checkout.ultradries.com/10x-reasons-int` (aus Welle
30 Teil 2 als Nebenfund vermerkt) ist tatsaechlich UraFree, nicht ein
eigenstaendiges Produkt (Page "Dr. Nielsen" bzw. "Linda Hartwell" sind
Fronten desselben Betreibers stilso.com, UraFree laeuft dort als
Dauerlaeufer seit 12.08.2025).

Fuer die Ad-Nachsuche vorgemerkt: Cervaris hat eine neue Bild-Ad
(13.191 euReach, Start 28.11.2026, +7.453 in 7 Tagen), falls noch nicht
im Ad-Pool.

Nebenfund fuer einen kuenftigen EN-Sucher: allhealthdaily.com/
nine-shoes-tested-2026 (Schuhe gegen Fusschmerz, 29.842 euReach, aktiv),
liegt mit Start 11.07.2026 aber ausserhalb des 28-Tage-Fensters.

**Welle 31 Teil 2, UK/IE (eng) frischer Bedingung-1/2-Refresh (09.12.2026):
0 neue Kandidaten.** Bestaetigt Welle 24 Teil 3: eng bleibt fuer Bedingung
1/2 erschoepft. B1 (created 28, Bildformate, Reach ab 10k) nur 5 Websites,
hasMore false, das ist der komplette frische Bestand. Gegenprobe ueber
`country GB+IE` bestaetigt keine zusaetzliche Domain.

**Wichtige Korrektur, siehe oben bei "Netzwerk-Katalog-Mining" und
"UK/GB Bedingung-1-Refresh":** checkout.ultradries.com ist nicht
Zweitbetreiber zu UraFree, sondern die Ursprungsmarke Ultradries
(Dachmarke, 4 SKUs, Markenpage 1.110 Likes/776 IG). UraFree sowie die
lokalisierten Kopien glevaraa.com (DE), axisheal.com (DK), helsiheal.com
(FI) und numaia.fr (FR) sind woertliche Lokalisierungen der
Ultradries-Copy. Ultradries scheitert zusaetzlich am 3-Ad-Minimum (nur
1 Bild-Ad ueber 10k, Rest Video) und ist als Dachmarke ohnehin kein
Kandidat. Fuer einen spaeteren Modus `saison`/`ads` zu UraFree sind die
vier Kopie-Domains als Quelle vermerkt (alle inaktiv seit 09/2026).

Fuer kuenftige eng-Laeufe auf `link notContains` ergaenzt: ultradries.com,
joinhercules.se, cupids.com, mensperformanceguide.com, groundingwell.com,
treatmedy.com, boxhero.co, cookwarejournal.com, magnilink.co.

**Welle 32 Teil 1, ES voller Bedingung-1/2-Refresh (09.12.2026): 0 neue
Kandidaten.** Bestaetigt Welle 23 und den fruehren ES-Bedingung-2-Durchgang:
ES bleibt erschoepft. B1 (spa, created 28, Bildformate, Reach ab 10k)
0 Treffer. Ohne Reach-Grenze nur 6 frische spa-Websites, alle Video.
B2 (lastSeen 7) nur 2 Websites, beide bekannt (morgeskin, nordicbewell).
`language spa` ohne Reach-Grenze liefert ueberwiegend lateinamerikanische
Ads mit euReach null (CO/MX/EC), keine Zeile moeglich.

Zwei inzwischen tote Grenzfaelle gepruefet, keine Zeile: shopchillvio.com/
metalkneees (Knieschoner, seit 29.10.2026 aus), shop.kaszen.com/lumaeva
(Scheidentrockenheit Wechseljahre, seit 25.10.2026 aus), beide unter dem
3-Ad-Minimum ueber 10k.

Fuer die Ausschlussliste ergaenzt: glucora-lab.com (Blutzucker, Page
"Adriana Medina"), tuvee.shop/velora-norden.store (Geschenk-Shop "Velora"),
laipanofficial.com (Taschen).

**Welle 32 Teil 2, Ultradries/UraFree-Kopie-Netzwerk-Mining ueber
ES/IT/PT/PL/EL/RO/CZ/HU/NL/BE/SE/NO (09.12.2026): 0 neue Kandidaten.**
Die Produktidee "auslaufsichere Inkontinenz-Unterwaesche" ist im
EU-Funnelish-Bestand ausserhalb von Ultradries (Marke) und stilso UraFree
(Dauerlaeufer) seit September 2026 tot, Abschlussdurchgang (Funnelish,
lastSeen 14 Tage, 20 Leak-Begriffe, onePer) ergab hasMore false, also
vollstaendig gesehen. Neue Kopie-Betreiber erst wieder suchen, wenn eine
neue Ultradries-Welle in EU-Sprachen auftaucht.

Netzwerk-Erweiterung: **berlyheal.com (NL/DE) und swedhealth.com (SE)**
gehoeren zum selben Lokalisierungsnetz wie glevaraa/axisheal/helsiheal
(gleiche Pfadcodes, gleiche Personas Kerstin Schneider/Dr. Andrea
Hoffmann). Das ganze Netz ist seit 29.11.2026 ohne Aktivitaet.

Zwei neue Brand-Funde fuer die Ausschlussliste: incontinentietips.nl und
menstruatietips.nl sind Funnelish-Listicle-Fronten der Marke Maysa
(maysaunderwear.nl). Zusaetzlich geprueft und als Marke/kein-Funnelish
ausgeschlossen: vitaldry.nl, liviaflow.nl, nuvuraunderwear.nl.

**Nebenfund fuer eine kuenftige Ad-Nachsuche (kein neuer Kandidat, nicht
verifiziert):** hebratis.com/vitaguard-de/adv (DE/AT, Page
"Lebensharmonie"), Bild-Ad 245.470 euReach, activeDuplicates 3, lastSeen
08.12.2026, Hook woertlich "Blasenschwäche in nur 11 Minuten stoppen!",
derselbe Angle wie Elurica/FloSecure (Produktfunde Zeile 6, JA, SE-Hook
"Stoppa urinläckage på 11 minuter"). Moeglicherweise Ad-Pool-Material fuer
Zeile 6, noch nicht per get_ad gegen das SE-Produkt abgeglichen. Bisherige
hebratis-Mining-Notiz vermutete hier UrinaFix oder Vatyla, das muss bei
einer Verifizierung mitgeprueft werden.

**Welle 33, hebratis.com/castalux.com-Remining + VitaGuard-Dedupe
(09.12.2026): 0 neue Kandidaten.** Dedupe-Ergebnis siehe oben (VitaGuard
= Elurica/FloSecure). hebratis.com Bedingung 1 (aktiv, Reach ab 10k)
liefert nur 11 Ads, hasMore false, kompletter Bestand: Relmora (schon
gezeigt), VitaGuard (Ad-Pool Zeile 6), Velodent (schon NEIN), sowie zwei
NEUE SKUs, beide nur Video: HörVital (Hoerverlust) und GoldGlow
(Braeunungstropfen). Keine Bild-Ad bei beiden, daher nach Abschnitt 29.3
kein Kandidat, Watchlist bis 15.12.2026.

castalux.com/luvaluxe.com/luvra.it.com (lastSeen 14 Tage, Reach ab 10k):
10 Ads, hasMore false. Microvia (fr-mic) ist Dedupe gegen Produktfunde
Zeile 18 (JA), kein neuer Kandidat, aber zwei neue DCO-Ads als Ad-Pool
(17.707 und 11.900, beide get_ad-bestaetigt, Start 28.10.2026). Wichtiger
Pfad-Fund: der FR-Funnel lebt jetzt unter `/fr-mic/adv` (HTTP 200), der
alte in Zeile 18 vermerkte Pfad `/fr-microvia/adv` ist tot. Fuer die
Ad-Nachsuche/Pfad-Korrektur bei Zeile 18 vormerken. Marivo und Maxorien
bestaetigt ausgeschlossen (schon NEIN bzw. Potenz-naehe).

**Welle 34 Teil 1, Bedingung-3-Sweep IT/FR (09.12.2026): 0 neue
Kandidaten.** Hauptfilter: funnelish, startedAt zwischen 31.10. und
01.01.2026, Reach ab 10k, Bildformate, onePer website. IT 19 Websites,
FR 59 Websites, beide hasMore false. Bestaetigt IT-Erschoepfung aus
Welle 23 Teil 2 auch fuer Bedingung 3.

Drei Watchlist-Faelle, keine Zeile:
- **FricDerm** (Intertrigo-Stick, oylani.com/fricderm/adv, FR/BE): 3
  Bild-Ads im Fenster (599.317 und 500.674 Start 02./18.12.2025, plus
  13.985), aber Shop tot (oylani.com 402 "Unavailable Shop", bekannter
  Shop-402-Fingerprint wie bei PelviSafe). Dedupe-Verdacht: gleiche
  Produktart wie Silvaya (Zeile 5, JA), EELHOE (Zeile 17, offen),
  Elitary Derma (Zeile 2, offen). Hoechstens Ad-Pool, kein neues Produkt.
- **Slimora** (Bauchfett, eliovence.com/slmrafb, FR/BE, CalmCore-Betreiber):
  Funnel lebt, aber nur 2 Bild-Ads ueber 10k statt 3.
- **Enodent** (Zahn/Mund, IT): 3 dco-Ads im Fenster (Start 25.12.2025),
  aber Funnel tot (ceravix.com/it/enodent/adv 404). Kein Ersatzbetreiber
  gesucht, waere naechster Schritt nach Regel 5b.

Neuer Dead-Funnel-Fingerprint bestaetigt: 404 mit genau 96.749 Byte bei
ceravix.com und oylani.com (identisch zur bereits dokumentierten
medinelle.com-Signatur). GoDaddy-Parkseiten (vitalyso.com, thebioedge.co)
als weiterer Fingerprint: JS-Redirect auf /lander mit wsimg
parking-lander.

**Welle 34 Teil 2, Bedingung-3-Sweep NL/EN (09.12.2026): 0 neue
Kandidaten, NL noch nicht vollstaendig (Seite 3 offen).** EN: 32 Websites,
hasMore false, kompletter Bestand, nichts Neues (Dauerlaeufer, Brand,
Dedupe oder gesperrt). NL: 2 Seiten (100 Websites) gelesen, hasMore
weiterhin true, Seite 3 mit Ads unter ca. 18.000 Reach noch offen, muss
nachgeholt werden bevor NL fuer Bedingung 3 als erschoepft gilt.

Drei Watchlist-Faelle, keine Zeile:
- **ZuiverOor/NeuroTone** (Tinnitus-Pflaster, vitalicht.com, NL): 5
  Bild/dco-Ads im Fenster, aber Dauerlaeufer (dasselbe Produkt seit
  17.09.2025 auf hildas-waren.de), eigener Funnel tot (404/402). Lebende
  Ersatz-Betreiber: glucane.com/neurotone (NL), vita-weiss.com/PureEar
  (CH), fradallia.com/earzen (EN). Dedupe-Nische mehrfach vorhanden
  (Tinniora, tinnirelief, HearWell, SoundHeal).
- **SlaapStil** (Anti-Schnarch-Mundschutz, olethra.com, NL): aelteste Ad
  10.11.2025 im Fenster, aber nur 2 Bild-Ads ueber 10k, Shop tot (402).
- **ClearSight** (selbstanpassende Brille, findoroshop.com, NL): Dedupe
  mit ClearLenz (Produktfunde Zeile 3), hoechstens Ad-Pool (4 Bild/dco-Ads
  10k-22k, Funnel nicht geprueft).

Dauerlaeufer-Aufloesung KneeEase/atnoviva.com (NL): dieselbe Copy laeuft
seit 24.07.2025 auf orthosana.nl, atnoviva hat es erst ab Dezember 2025
uebernommen. Zusaetzlicher Dedupe-Hinweis: Funnel Sheet NLBE Zeile 158
(orthotal) und KneeNetic (schon NEIN).

Weitere tote Funnel mit dem 96.749-Byte-404-Fingerprint: beautivee
silentear, ceravix orlisse, velunoa soundheal-v2.

**Welle 34 Teil 3, NL Bedingung-3 Seite 3 abgeschlossen (09.12.2026):
0 neue Kandidaten, jetzt vollstaendig.** Restliche 19 Websites (Reach
18.112 bis 10.149) gelesen, hasMore jetzt false. Gesamtbestand NL
Bedingung 3: 119 Websites. **NL ist damit fuer alle drei Bedingungen aus
29.1 erschoepft.**

Zwei Ad-Pool-Hinweise, keine Zeile:
- **Oolhoe** (Intertrigo unter der Brust, velinorax.com/adv-oolhoe-nl):
  2 Bild-Ads im Fenster (17.559/16.331), Funnel 404, Dedupe-Nische zu
  Silvaya/EELHOE/Elitary Derma. velinorax.com ist ein Betreibernetzwerk:
  Oolhoe (Intertrigo), Oralhoe (= Microvia, Zeile 18), BareBliss
  (Inkontinenz) und eine FI-Front zu Nagelpilz (gesperrt).
- **Cervilux** (Nackengeraet Waerme/EMS/TENS, ouvvit.com/cervilux/adv):
  nur 1 Bild-Ad ueber 10k, Dedupe-Hinweis fuer ReliVia (Zeile 10,
  dieselbe Geraeteart wie CerviPulse/NeuroNeck).

AlkoStop-Dedupe bestaetigt: aelteste Ad im Fenster (20.11.2025, nevobi.com/
bioryn.com), aber das IST die Quelle unseres eigenen DrankVrij, kein neuer
Kandidat. Dead-Funnel-Fingerprint 96.749 Byte erneut bestaetigt (luminlife.nl,
beausica.com, store.glavium.com). Neuer Pruefweg: ein Proxy-502 bei CONNECT
bedeutet NXDOMAIN, Gegenprobe ueber dns.google/resolve.

**Welle 36 Teil 1, Beauty-Nischen-Sweep SE/FI/FR (09.12.2026): 0 neue
Kandidaten.** Gezielte Textsuche nach Beauty-Begriffen (Falten, Anti-Aging,
Augenpartie, Haarausfall) statt blinder Sprachfilter. SE/FI/FR liefern fuer
Bedingung 1/2 in der Beauty-Nische nichts, das Saisonfenster zeigt fast nur
Dauerlaeufer/Brands/bereits bekannte J9-Produkte.

Drei Watchlist-Faelle (unter 3-Ad-Minimum, keine Zeile): Retinol-Creme
maicona.com/vellura (SE, 2 Ads, toter Funnel), Retinol trymedora.com/lumevia
(FI, 1 Ad, kein Funnelish gesehen), Juckreiz azaralofficial.com/rdfri (SE,
2 Ads, toter Funnel).

Neues SE-Mehrprodukt-Netzwerk gefunden: **azaralofficial.com** (Pages
"Elisa"/"Neal Norton"): FriktionsFri (Intertrigo-Stick, lebt, aber Dedupe
gegen EELHOE/Silvaya/Elitary Derma, alle Ads inaktiv), rdfri (tot), silkltt
(Haarentfernung), klara/home (Brille), GutShield (Verdauung), glowvera.
Keine Zeile, da entweder Dedupe oder ausserhalb Fenster oder Dauerlaeufer.

**Welle 36 Teil 2, Beauty-Nischen-Sweep DE/NL (09.12.2026): 0 neue
Kandidaten, NL Liste 2 Fenster 3 noch nicht vollstaendig (Seite 2 offen).**
Rund 130 Websites gesehen, nichts erfuellt Fenster + 3-Ad-Minimum +
lebender Funnel + kein Dedupe gleichzeitig.

Grenzfall WartClean (Warzen-Creme, SE/NL/IT): aelteste Bild-Ad 24.11.2025
(im Saisonfenster, widerspricht der bisherigen Dauerlaeufer-Einstufung in
der Wissensbasis), aber ALLE 5 geprueften Betreiber-Funnel tot (saventiq
DNS weg, frostoni/chevanti/mirioly 404, cozluxe Shop 402). Kein Kandidat,
Widerspruch zur alten Notiz ist fuer das Ergebnis irrelevant, aber zur
Kenntnis: Verwandte Nische DermFrost (gezeigt.md).

Neue Intertrigo-Ad-Pool-Funde (noch NICHT per get_ad bestaetigt, vor
Eintrag pruefen): sunuris.com/fr/dermazone/sp (FR/BE, 4 Ads 11k-57k),
vevaro.nl/dermease/adv45 (NL, 3 Ads 14k-99k), zusaetzlich uppercure
ComfortStick, elenoura BreastBarrier, lumonarr DermaUnder (NL). Dedupe-
Ziel: EELHOE (Zeile 17)/Silvaya (Zeile 5)/Elitary Derma (Zeile 2).

**Welle 37 Teil 1, Gadgets-Refresh DE/NL/EN (09.12.2026): 0 neue
Kandidaten.** Seit Welle 20/21 ist in DE, NL und EN kein neues
Gesundheits-Gadget dazugekommen, das Fenster + 3-Ad-Minimum + lebender
Funnel + Dedupe gleichzeitig schafft. Rund 220 Websites gesehen, B1/B2
in allen drei Sprachen hasMore false und nichts Neues gegenueber Welle
29-31, B3-Gadget-Treffer fast alle Dauerlaeufer/Marke/Haushalt.

Zwei Watchlist-Faelle: **HeatGlove** (beheizte Handschuhe, luganoworld.com,
NL/BE/FR) weiter nur 1 Bild-Ad im Fenster (58.064, seit 02.12. aus),
Termin 15.12.2026 bleibt. **PostureToe** (Hallux, ylvis.shop, DE) nur 2
Ads und Funnel tot (404, 96.749-Byte-Fingerprint), faktisch NEIN.

Neue tote Funnel/Domains: ylvis.shop/posturetoe (404-Fingerprint),
medinityrelief.com (Proxy 502/NXDOMAIN-Verdacht).

**Welle 37 Teil 2, Gadgets-Refresh SE/FI/FR/IT (09.12.2026): 0 neue
Kandidaten.** Bestaetigt die Erschoepfung aus Welle 23/27/30/34/36 auch
fuer Gadgets, gleichmaessig ueber alle vier Maerkte, keine Schieflage zu
einem einzelnen Markt (Abschnitt 29.6).

Wichtiger Nischen-Fund: **Hoerverstaerker/Hoergeraet** taucht als
wiederkehrende Near-Miss-Nische in mehreren Maerkten auf, jeweils knapp
am 3-Ad-Minimum oder am Fenster gescheitert: halsiva HoerTydligt (SE,
Dauerlaeufer), luminlife.se HearBoost (SE, 1 Ad, 89.562), fionre mh541
(FI, 1 Ad, 20.978), norevaliss Lysena, hyvlife EaseHear, veloruna
HearXtreme, proditif (alle ausserhalb Fenster). Noch keine Zeile, aber
sobald EIN Betreiber 3+ Bild-Ads ueber 10k im Fenster schafft, sofort
Kandidat. Nachmessen um den 15.12.2026.

Zwei neue Brand-Funde: sofelaofficiel.com (FR, NMES-Fussmassage,
Markenshop seit 11/2023, 5.338 Likes), ortolex.com (IT/CH, Hallux-Schiene
Valgux, 16.063 Likes). CalmiFresh (SE, Juckreiz, svenska-reliving.com)
hatte 4 Bild-Ads im Saisonfenster, aber Funnel tot (404, 96.749-Byte-
Fingerprint), kein Ersatzbetreiber gefunden.

**Welle 38 Teil 1, Hoerverstaerker-Mining UK/DK/NO/PL/CZ/HU/EL
(09.12.2026): 0 neue Kandidaten.** Die Hoergeraete-Nische (echtes Geraet,
keine Sprays/Tinnitus-Mittel) hat aktuell in EN, DK, NO, PL, CZ, HU und
EL keinen frischen Funnelish-Betreiber. PL/CZ/HU/EL bestaetigt: kein
landessprachiger Funnelish-Bestand (passt zur bekannten Tag-Problematik).

Ein Grenzfall: **Audiora** (unsichtbares Hoergeraet, kamillu.com, IE/UK,
Dachmarke-Netzwerk mit vielen Pfaden: sleep-pulse, nexora, prost-end,
hear-xtreme, sensora, eyeglow, mannpulse). 3 Bild-Ads ueber 10k
(81.939/46.266/21.460), aber aelteste Ad vom 07.10.2025, also VOR dem
Saisonfenster (Dauerlaeufer nach strenger Lesart), und alle Ads seit
Juni/September 2026 inaktiv. Scheitert an Bedingung 1/2/3 gleichzeitig.
Claim-Risiko "HSE/NHS approved" vermerkt. Dedupe/Funnel-Status nicht
geprueft, da schon am Fenster gescheitert.

Offene Luecken (nicht kritisch, nachrangige Zusatzsuchen): DK Seite 2 und
die Namensquerpruefung Seite 2 wurden nicht gelesen.

**Welle 38 Teil 2, Hoerverstaerker-Mining DE/NL/ES/PT (09.12.2026): 0
neue Kandidaten.** PT hat keinen Funnelish-Bestand fuer Hoerprodukte
(0 Treffer). DE/NL/ES liefern nur Dauerlaeufer, Video-only oder
Brand-Faelle.

Neue Dachmarke: **stiftung-hoertest.de** ("Claria CIC Pro", Page
OrthoDirect) gehoert zur Dachmarke orthoback.de/podoback.com
(ORTHOSHOES/ORTHOFEET/ORTHOHEAD/ORTHOHEAL), auf die Nein-Liste.

Zwei Watchlist-Beobachtungen: **HearVita** (luganoworld.com, NL/BE) lief
nur 20.08.-17.09.2026, ausserhalb aller Fenster, Ad-Text unklar ob
Spray oder Geraet. **meloina.com/oorclear** (NL) ist ein frischer
Betreiber seit 25.11.2026 mit derselben HearXtreme-Copy, aktuell nur
4.967 Reach, Beobachten ob er ueber 10k kommt.

**Neue Methodik-Erkenntnis fuer die Wissensbasis:** Bei mehreren Domains
(beautogy.com, luganoworld.com, hebratis.com, stiftung-hoertest.de)
liefert der Pfad OHNE www eine 404, mit www aber HTTP 200. Vor dem
Urteil "Funnel tot" immer BEIDE Varianten (mit und ohne www) pruefen,
nicht nur den Accept-Language-Header variieren.

**Welle 39, erneuter Refresh PT/PL + EL/RO/CZ/HU (09.12.2026): 0 neue
Kandidaten, Befund unveraendert.** PT/PL: Bedingung 1 PT 3 Websites
(alle EN/Brand), PL 0; Bedingung 2 PT 15, PL 12 Websites, alle EN/Brand.
`country exact` kompletter Bestand PT 21 Websites (max 441 euReach), PL
11 Websites (max 921 euReach), beides weit unter 10k und ausserhalb jedes
Fensters. `language pol` liefert durchgaengig 0.

EL/RO/CZ/HU: in keinem der vier Maerkte eine landessprachige Funnelish-Ad
im Fenster, alle `country`-Treffer sind EN/Brand (dieselben bekannten:
groundingwell, relivex, koprez, treatmedy, skincu, cupids, joinhercules,
wellnessnest). Einziger landessprachiger Fund: top.ofertemag.ro/mixer-mana
(RO, Haushalt-Mixer, nur Video).

**Sprach-Tag-Update:** EL/RO/HU weiterhin unzuverlaessig wie in Welle
25/26 dokumentiert (RO zusaetzlich mit eingefrorenem Laenderindex seit
29.08.2026). **Korrektur zu CZ:** Welle 25 Teil 3 hatte "Tag hinkt nicht
nach" notiert, das gilt nicht mehr: das ces-Tag hinkt jetzt ebenfalls
nach (neuester Tag-Start 27.07.2026 gegen Laenderindex-Start 08.12.2026).
CZ kuenftig nur noch ueber `country` messen. Der leere Bestand selbst ist
aber echt (auch ueber `country` keine tschechische Funnelish-Ad).

Empfehlung bestaetigt: EL/RO/CZ/HU und PT/PL nicht mehr als eigene volle
Wellen einplanen, nur noch monatlicher Wachposten-Check ueber `country
exact`. RO erst wieder vollstaendig pruefen, wenn `country exact RO`
Starts nach dem 29.08.2026 zeigt.

**Welle 40 Teil 1, zweite Rotation NL/BE (09.12.2026): 0 neue
Kandidaten.** Frischer nld-Bestand (created 21 Tage, Bildformate, Reach
ab 10k) jetzt nur noch 10 Websites, hasMore false, davon 9 schon aus
Welle 29 bekannt, einzige neue Domain zachtethee.nl (Lebensmittel, keine
Nische). Bedingung 2 (lastSeen 5 Tage) 15 Websites, alle bekannt.
nld-Sprach-Tag bestaetigt aktuell (neueste Starts 04./05.12.2026).

Fuer die Ad-Nachsuche vorgemerkt: ClearLenz (Zeile 3) hat eine weitere
Ad bei 37.210 Reach (noch nicht per get_ad bestaetigt). Watchlist-Zusatz:
careteq.co/velluna (NL/BE, 3.771 Reach, waechst, Nische ungeklaert),
wohlseinmarkt.de/otv414 (Tinnitus, 2.198, inaktiv). Naechster Refresh
fruehestens 15.12.2026, zusammen mit den bestehenden Watchlist-Terminen.

**Welle 40 Teil 2, zweite Rotation DE/AT/CH (09.12.2026): 0 neue
Kandidaten.** deu-Hauptlauf (created 21 Tage, Reach ab 10k) nur noch
11 Websites, hasMore false, kompletter frischer Bestand, alle schon
bekannt oder Brand/Haushalt (ahead-nutrition.com, kuechen-check24.de,
landing.alexeve.de, magengesund.de, gesundheits-redaktion.de,
femdisc.de, eluricia.com, vallera.store,
heilpraktikerzentrum-berlin.de, de.apothekenreport.com, shop2cen.com).
Bedingung-2-Varianten (lastSeen 5 Tage, 15 Websites; `ended within 5`,
17 Websites) brachten nur Dauerlaeufer oder Bekanntes. Gegenprobe
country DE/AT/CH: DE und AT 0 verpasste deutsche Ads, CH 18 Websites
aber keine ueber 8.703 Reach (euReach bei CH-only-Ads oft null).

**Methodik-Korrektur, in diesem Lauf gemessen:** der Filter `ended
within N` ist **kein** sauberer Bedingung-2-Filter. Er lieferte auch
Ads mit `activeDuplicates` 1 bis 3, also noch aktive. Fuer Bedingung 2
`lastSeen` nehmen und `activeDuplicates 0` von Hand nachpruefen.

`link notContains` fuer DE-Bildlaeufe ergaenzt um: ahead-nutrition.com,
femdisc.de, vallera.store, smarttrinken.com, messer-kenner.de,
deutschland-wandert24.de, growies-kids.de, hellohair.com,
freisocken.de, safe-pro.co.

Watchlist-Zusatz aus dem vitalexperte/dasgesundheitsblatt-Netzwerk,
deutlich unter 10k: Nodulief (Heberden-Knoten,
shop.dasgesundheitsblatt.com/nodulief/adv, 1.472 Reach, Start
04.12.2026) und CircuPure Q (Blutdruck-Tropfen,
vitalexperte.com/circupure-q/adv, 929 Reach, Start 26.11.2026).
Nachmessen um den 15.12.2026, ein Durchbruch ueber 10k ist nach den
jetzigen Zahlen unwahrscheinlich.

deu-Bestand fuer Bedingung 1 und 2 damit erneut erschoepft (hasMore
false in allen Durchgaengen). Naechster DE-Refresh fruehestens
15.12.2026.

**Welle 40 damit abgeschlossen: NL/BE und DE/AT/CH zweite Rotation,
beide 0 Kandidaten.** Zweite Rotation des Bedingung-1-Refresh noch
offen fuer SE/FI, FR/IT, UK/IE, DK, ES.

**Welle 41 Teil 1, zweite Rotation SE/FI (09.12.2026): 0 neue
Kandidaten.** SE Bedingung 1 nur noch 2 Websites (mooinatuurlijk.com,
careteq.co), FI nur 1 (journal.bedground.com, Brand), beide hasMore
false. Bedingung 2 bringt fast nur noch aktive Dauerlaeufer
(activeDuplicates ungleich 0). Gegenprobe country ohne swe/fin-Tag
findet nur die bekannten englischen EU-weiten Domains, keine falsch
getaggte schwedische oder finnische Ad.

Neu gefunden: eloreve.com, zweite Domain des Eloria-Betreibers (neben
vivluna.com), gehoert auf dieselbe Nein-Liste. KneeRevive SE
(atnoviva.com/lan/l31-se) hat jetzt erstmals eine schwedische Bild-Ad
(3.196, wachsend), bleibt aber unter 10k und wegen reiner
Text-Video-Vergangenheit auf Watchlist, Nachmessen 15.12.2026.
Tryggid-Reach ist seit Welle 30 exakt eingefroren (20.068), Hinweis:
eine Rotation am selben Tag bringt hier nichts, naechstes Mal erst nach
3 bis 4 Tagen wiederholen.

SE/FI-Bestand fuer Bedingung 1 und 2 damit erneut erschoepft.

**Welle 41 Teil 2, zweite Rotation FR/IT (09.12.2026): 0 neue
Kandidaten.** FR Bedingung 1 nur noch 2 Websites, IT nur noch 5, beide
hasMore false, alle Marke, schon im Sheet oder Esoterik/Mode. Bedingung
2 ueber `lastSeen 14 Tage` plus `duplicates max 0` plus `created vor
heute minus 21` trennte diesmal saeuberlich, alle Treffer hatten
activeDuplicates 0 ohne Nacharbeit. Damit bestaetigt und ersetzt diese
Filterkombination die Welle-40-Korrektur zu `ended within N`.

**Neue Methodik:** `search_pages` mit `technology funnelish` und
Sprache als Pflicht-Gegenprobe. Das Funnelish-Tag der Page gilt fuer
irgendeine verlinkte Website, nicht nur die Ziel-Domain der einzelnen
Ad. Beleg: Page "Beauty Tips" ist Funnelish-getaggt, `get_ad` fuehrt
fuer tjdeals.co aber nur "shopify", und die Seite liefert trotzdem den
Funnelish-404-Fingerabdruck (96.749 Byte). Billiger Weg, Ads mit
falschem Ad-Tag zu finden, auch wenn er in diesem Lauf nur Marken und
Bekanntes brachte.

Ad-Pool-Hinweis (kein Kandidat): Microvia IT (Produktfunde Zeile 18)
hat auf tjdeals.co/Microvia-IT-Advertorial eine per get_ad bestaetigte
Bild-Ad (19.970 Reach, activeDuplicates 0, Page "Beauty Tips"), der
IT-Funnel selbst ist aber tot (404, 96.749 Byte), die Ad hoechstens als
Creative-Referenz brauchbar.

FR/IT-Bestand fuer Bedingung 1 und 2 damit erneut erschoepft. Naechster
FR/IT-Refresh fruehestens 15.12.2026.

**Welle 41 damit abgeschlossen: SE/FI und FR/IT zweite Rotation, beide
0 Kandidaten.** Zweite Rotation des Bedingung-1-Refresh noch offen fuer
UK/IE, DK, ES.

**Welle 42 Teil 2, zweite Rotation DK/ES (09.12.2026): 0 neue
Kandidaten.** DK Bedingung 1 frisch nur 1 Website ueber 10k
(Cervaris/orviene.com, schon Zeile 4 JA), hasMore false. ES Bedingung 1
frisch **0** spanischsprachige Bild-Ads ueber 10k, hasMore false.
Bedingung 2 (neue Filterkombination lastSeen 14 + duplicates max 0 +
created vor heute minus 21) bestaetigt erneut saubere Trennung ohne
Handarbeit noetig, in beiden Maerkten. Gegenprobe
`language not [eng, dan/spa]` findet nichts Neues, dan- und
spa-Sprach-Tag bleiben zuverlaessig.

Zwei neue Pages ueber die Reach-Zuwachs-Sortierung gefunden, aber ohne
Kandidaten: "Health News" (DK, gehoert zum Curalis-Netz) und "Fans
Club" (DK, gehoert zum tjdeals-Netz). Nebenfund ausserhalb DK/ES, nicht
verifiziert: tjdeals.co/ColonEase-IT-Advertorial (IT, Darm, 4.113
Reach, wachsend, Page "Fans Club"), vorgeschlagen zum Nachmessen im
naechsten IT-Refresh 15.12.2026.

DK/ES-Bestand fuer Bedingung 1 und 2 damit erneut erschoepft.
Naechster DK/ES-Refresh fruehestens 15.12.2026.

**Welle 42 Teil 1, zweite Rotation UK/IE (09.12.2026): 0 neue
Kandidaten.** `country GB` mit Reach ab 10k ist strukturell eine Abfrage
nach EU-weiten englischen Ads, nicht nach UK-Funnels: rein britische
Ads haben euReach null. Der komplette frische UK/IE-Bildbestand ohne
Reach-Grenze hat 26 Websites, alle unter 1.400 oder null, also kein
Kandidat ueber die Reach-Schwelle moeglich ohne eine neue EU-weite
englische Welle. Bedingung-2-Filterkombination (lastSeen 14 +
duplicates max 0 + created-Grenze) erneut bestaetigt, eng damit fuer
Bedingung 2 erschoepft.

Neue Domain im Velodent-Zahnblenden-Netz gefunden: eternicals.com
(Orelisse IE, Elvori NL/BE), gleiche Page "Active Wellness" wie
hebratis.com und eldito.com. Neue Nein-Domain try.allfeams.com
(Intim-Trockenheit nach Menopause, Brand-Signal "AllFeams 3.0",
alles Video). Fuer kuenftige GB/IE-Laeufe als Ausschluss vormerken:
selenepets.com, allfeams.com, eternicals.com, memoryvaultbox.com,
artuvate.co, betterdoglife.com, dynomuscle.com, trysculptique.com,
tryvasocore.com. Watchlist-Update: Velodent DE und KneeRevive SE haben
neue Video-Ads (28.663 bzw. 13.687), bleiben aber nach Abschnitt 29.3
ohne Zeile, solange nur Video.

UK/IE-Bestand fuer Bedingung 1 und 2 damit erneut erschoepft. Lohnt
erst wieder mit einer neuen EU-weiten englischen Welle, fruehestens
15.12.2026.

**Welle 42 damit abgeschlossen: UK/IE und DK/ES zweite Rotation, beide
0 Kandidaten. Damit ist die gesamte zweite Rotation des
Bedingung-1-Refresh (DE/AT/CH, NL/BE, SE/FI, FR/IT, UK/IE, DK, ES)
durch, ueberall 0 neue Kandidaten.**

**Welle 43, Netzwerk-Mining Zahnblende-Verbund + tjdeals.co
(09.12.2026): 0 neue Kandidaten.**

Page "Active Wellness" bespielt **9 Domains, nicht 3**:
sernalique.com (AfterLib-Hauptdomain, 113 SKUs), eternicals.com
(250+ SKUs), plutovisa.com, eldito.com, hebratis.com (bekannt),
frazeks.com, teverib.com, stanlime.com, nazarive.com. Die
Zahnblende laeuft dort unter fuenf Namen (Velodent, Veloren, Elvori,
Orelisse, **neu: Valmora SE**), wortgleiche Copy, also ein Produkt.
Ueber alle 9 Domains (link-Filter, hasMore false) nur Video im
28-Tage-Fenster, 0 Bild-Ads ueber 1.000 Reach. Die zwei Bild-Ads mit
Reach ueber 10k (Velodent, 15.914/11.753) laufen seit Oktober als
Dauerlaeufer und fallen in kein Fenster. Methodik-Hinweis: diese
Domains sind nur ueber den link-Filter zusammen pruefbar, nicht ueber
die Kataloge, Katalogbreite sagt nichts ueber laufende Werbung.

tjdeals.co/Pages "Fans Club", "Beauty Tips", **neu: "The Glow Club"**:
volles Sortiment (137 Ads, lastSeen 30 Tage, hasMore false) umfasst
Microvia-IT (Zeile 18, Ad-Pool), Dentelux (Video), QuickSeal
(Haushalt), QuietMind (Pflaster, Alkohol-Angle, unter 10k), GlucoGrip
(Blutzucker, gesperrt), ColonEase-IT (Verstopfung, unter 10k,
wachsend), SinusClear-IT (unter 10k), FlashKey, PureBreathe (404),
IceFreeX (Auto), WrinkleFix. Keine Bild-Ads ueber 10k im
Saisonfenster. Alte Bild-Ads ueber 10k (ZwellingAway, SciatiCare,
AlphaPatch gesperrt, u.a.) liefen alle vor dem Fenster aus. Methodik:
www.tjdeals.co hat keinen DNS-Eintrag, Funnel immer ohne www pruefen
(umgekehrt zu castalux.com, dort nur mit www). "The Glow Club" zeigt
eine grosse Luecke zwischen Page-Ad-Zaehler (93 aktiv) und
AfterLib-Suchindex (0 bis 4 erfasst), vermutlich laedt die
Meta-Werbebibliothek hier nicht vollstaendig, aus dieser Umgebung
nicht aufloesbar.

Ad-Pool-Bestaetigung (kein neuer Kandidat): Microvia IT (Zeile 18) hat
vier per get_ad bestaetigte Bild-Ads ueber 10k auf Page "Beauty Tips"
(19.970/13.825/13.659/13.246, activeDuplicates 0), IT-Funnel selbst
tot (404), FR-Funnel lebt nur mit www (castalux.com/fr-mic/adv).

Watchlist, Nachmessen 15.12.2026: ColonEase IT (4.113, wachsend),
SinusClear IT (3.670), Valmora SE (Video 44.948, Bild max 4.130).

Kein Kandidat erfuellt gleichzeitig Fenster, 3 Bild-Ads ueber 10k,
lebenden Funnel und Dedupe-Freiheit.

**Welle 44, Netzwerk-Mining serenwell.com (09.12.2026): 0 neue
Kandidaten.** Netzwerk besteht nur aus einer Domain (serenwell.com),
drei Pages, 486 Ads gesamt. **Korrektur der Sheet-Notiz zu Hoegoa
(Zeile 14):** der Betreiber ist seit **Ende August 2026** inaktiv, nicht
seit Juni (Page Tohtorin Neuvot lief bis Juli mit bis zu 38 aktiven
Ads). Alle 71 Ads ueber 10k im Netzwerk ausgewertet (hasMore false):
Oralhoe/Microvia (Zeile 18), EELHOE (Zeile 17) und Hoegoa (Zeile 14,
NEIN) sind schon bekannt. LungDetox, Gastro/COMPLETE, Lymfera,
NerveBright und Clario/Ionisator (Zeile 15, NEIN) sind Dauerlaeufer
oder fallen ausserhalb jedes Fensters. Alle anderen Pfade unter 3 Ads
ueber 10k. Serenwell.com gilt damit als komplett ausgeschoepft, lohnt
erst wieder bei neuer Aktivitaet in der Page-Ad-History.

**Neue Erkenntnis:** EELHOE und OceAura sind offenbar White-Label-
Herstellernamen, keine Serenwell-eigenen Fantasienamen. EELHOE laeuft
auch bei bellestore.sk und shopavenso.com, OceAura auch bei nuvere.fr.
Hinweis fuer den Pruefer bei Zeile 17 (EELHOE, offen): der ™-Name ist
kein exklusives Brand-Signal, beim Nachbau trotzdem eigenen Namen
waehlen. OceAura laeuft daneben als starker Dauerlaeufer bei
try.evolve-paris.fr (FR/BE, 20+ Bild-Ads bis 263.677, Start Feb bis
Apr 2026), aber ausserhalb jedes Fensters, evolve-paris.fr steht schon
in gezeigt.md.

**Welle 45, Netzwerk-Mining vitalexperte.com/dasgesundheitsblatt.com
(09.12.2026): 0 neue Kandidaten.** Netzwerk besteht aus 5 Domains
(vitalexperte.com, shop.dasgesundheitsblatt.com, novyqentra.com,
shop.freudecare.com, offer.vitalexperte.com), Markt DE/AT/CH plus AU,
18 Produktpfade ab 10k auf vitalexperte/dasgesundheitsblatt, 9 weitere
auf freudecare/novyqentra. Technology beider Haupt-Pages traegt sowohl
funnelish als auch shopify. Gesperrte Nischen ausgeschlossen: Endurox
und PowerMax (Potenz), Zenso Q/Cinnara/DiabeCheck (Blutzucker). Bereits
belegt oder dedupe: Respiraer1/Optivara (schon lokalisiert, FI-Tab),
Nicotex/QuitEase (Nische Rauchstopp dreifach belegt, Start vor Fenster),
SciatiCalm (laeuft schon seit 11.05.2025 bei stilso.com, Nische Ischias
schon belegt durch SciaRelief, Funnel zudem 404), DermaUnder (Nische
Hautfalten schon belegt durch Silvaya/Elitary Derma/EELHOE, Funnel 404),
CircuPure (Start 07.09.2025, vor Fenster), Neurivane (Ads passen in
kein Fenster). DriveAlert542 (Radarwarner, Nische Auto, vermutlich
rechtlich heikel in DE, Funnel antwortet nicht) und Focusa
(Nachtfahrbrille, nur 1 Bild-Ad ueber 10k) ebenfalls raus. Einziger
Bedingung-2-Treffer: VisionPro Q (24.609, bereits Watchlist in
gezeigt.md, nur 1 Bild-Ad ueber 10k). InhaleMax bleibt UNKLAR wie am
07.12. notiert, aber mit neuer Erkenntnis: hat jetzt einen echten
Funnelish-Funnel unter shop.dasgesundheitsblatt.com/inhalemax-w3/adv
(200, funnelish 8, loest den fruehren GemPages-Einwand), trotzdem kein
Kandidat, da frisch nur Video-Ads laufen und 3 Bild-Ads ueber 10k
fehlen. shop.freudecare.com antwortet auf allen geprueften Pfaden nicht
mehr (curl 000), Zweig wirkt abgeschaltet. Netzwerk hat viele
Personas ohne Dachmarke (Kit and Min, Anna & Carla, Monika & Juergen,
Eva & David, Matt Advance ISR, Klinische Studien Aktuell, Health Focus
Magazine, Gela's Finds, Piper's Blog, Sabine & Thomas, Gesundheit
Aktuell, EasyLiving, Australian Health Advisory, Grow Old Grow Healthy,
Candy's Corner, Dasgesundheitsblatt, Helga Von Meyer, Matilda James),
bestaetigt den Charakter als reines Betreibernetzwerk. Netzwerk gilt
fuer Bedingung 1, 2 und 3 als ausgeschoepft, Nachmessen fruehestens am
15.12.2026 zusammen mit VisionPro Q, Nodulief und CircuPure Q.

**Hinweis fuer den Pruefer:** DermaUnder (5 Bild-Ads 14.845 bis
370.860, inaktiv seit 10.09.2026, Funnel tot) ist ein moeglicher
Ad-Pool fuer die Hautfalten-Zeilen Silvaya/Elitary Derma, die Ads sind
aber nicht per get_ad bestaetigt und nicht ohne Nachpruefung zu
verwenden.

**Welle 46 Teil 2, zweite Rotation PL (09.12.2026): 0 Kandidaten.**
PL bleibt nach der zweiten Rotation unveraendert leer: `language pol`
liefert ueber alle Fenster 0 Treffer, `country exact PL` hat nur 11
Funnelish-Websites insgesamt, hoechster Reach 1.456 (nordicbewell,
schon abgelehnt), keine aktive Ad. Die Kontrolle ohne Funnelish-Filter
(Shopify/GemPages/PageFly/WooCommerce/Zipify, Bild, lastSeen 14,
Reach ab 10k) zeigt nur Mode, Schmuck und Markenkosmetik, kein
polnischer Health-Advertorial. Empfehlung aus Wellen 24/39 bestaetigt:
PL nicht mehr als eigene Welle, hoechstens monatlicher Wachposten-Check
ueber `funnelish` + `country exact PL`. Neu: Page "Kiki Sport" ist mit
`pol` getaggt, wirbt aber auf Spanisch, weiterer Beleg dass das
Sprach-Tag auf Page-Ebene unzuverlaessig ist.

**Welle 46 Teil 1, zweite Rotation PT (09.12.2026): 0 Kandidaten.**
Bestaetigt Welle 24/39 unveraendert: 0 portugiesischsprachige
Funnelish-Ads in allen drei Bedingungen, `language por` liefert 0,
`country exact PT` hat 21 Websites mit maximal 441 euReach. Die
Bedingung-2-Filterkombination trennt auch in PT sauber. Offene Frage
an Jeannine (Abschnitt 13): gilt die Funnelish-Pflicht fuer den
Funnel-Aufbau oder fuer das AfterLib-Tag, da die PT-Painpoint-Funnel
laut Welle 24 nur als Shopify-Produktseiten laufen. PT nur noch
monatlicher Wachposten ueber `country exact PT`, keine eigene Welle
mehr.

**Welle 46 Teil 3, zweite Rotation EL (09.12.2026): 0 Kandidaten.**
`language ell` ist fuer Funnelish jetzt auch ohne Datumsgrenze komplett
leer (0). `country exact GR` hat 15 Websites, alle inaktiv, hoechster
Reach 10. Griechischsprachige Ads mit Reach ab 1.000 in den letzten 28
Tagen gibt es auch ohne Funnelish-Pflicht nur von Modemarken (z.B.
projectshops.gr), der griechische Health-Funnel-Bestand fehlt also
wirklich. EL nur noch monatlicher Wachposten ueber `country exact GR`
mit Textpruefung, keine eigene Welle mehr.

**Welle 46 Teil 4, zweite Rotation RO (09.12.2026): 0 Kandidaten.**
Der Index-Kontrollaufruf `country exact RO` zeigt weiterhin den
neuesten Start am 29.08.2026, der RO-Index bleibt also eingefroren
(wie Welle 25/39). Bedingung 1 bleibt auch mit `created within 28`
ohne Aktivitaetsfilter leer. Bedingung 2 bringt nur EU-weite englische
Marken (cupids, koprez, skincu, groundingwell, tryasuno), Bedingung 3
nur Marken, Video und Haushaltsgeraete (ofertemag.ro). `language ron`
liefert insgesamt nur 6 Websites, alle Haushalt/Marke/inaktiv seit
05.02.2025. Neu: HairOff-Page hat +6 aktive Ads in 7 Tagen, aendert
nichts am Brand-Urteil. RO erst wieder voll pruefen, wenn
`country exact RO` Starts nach dem 29.08.2026 zeigt.

**Welle 46 Teil 5, zweite Rotation CZ (09.12.2026): 0 Kandidaten.**
Bestaetigt Welle 25/39: kein tschechischsprachiger Funnelish-Bestand.
`language ces` liefert 15 Websites, alle inaktiv seit 26.02.2025 oder
frueher. `country exact CZ` nur 1 Website (Brand, Video). Nebenfund,
nicht verifiziert: mb.olavita.co ("Mature Beauty Magazine", schlaffe
Haut nach Gewichtsverlust) mit 35 aktiven Unique Ads, 26.527 euReach,
aber nur englisches Video, waere hoechstens ein UK/IE-Lead, erst Brand-
Test und Bild-Ad-Suche noetig. CZ nur noch monatlicher Wachposten.

**Welle 46 Teil 6, zweite Rotation HU (09.12.2026): 0 Kandidaten.**
Bestaetigt Welle 26/39: HU ist strukturell leer, nicht durch einen
Filterfehler. `country exact HU` hat 15 Websites, einzige aktive
HU-exklusive Ad ist eine GroundingWell-Brand-Ad mit 1.178 Reach. Auch
die Kontrolle ohne Funnelish-Pflicht zeigt nur 3 frische HU-Bild-
Websites ueber 3.000 Reach, alle ausserhalb der Nische. Ungarischer
Funktionswort-Filter traf ohne Funnelish eine englische Beauty-of-
Joseon-Ad, also auch hier kein sicherer Sprachbeleg, immer auf oe/ue
pruefen. HU nur noch monatlicher Wachposten, naechster fruehestens
09.01.2027.

**Welle 46 damit abgeschlossen: PT, PL, EL, RO, CZ, HU, alle 0
Kandidaten.** Alle sechs Kleinmaerkte sind nach der zweiten Rotation
strukturell leer bestaetigt, nicht durch einen Suchfehler. Die Pflicht
zur Marktbreite aus Abschnitt 29.6 kann fuer diese sechs Maerkte
derzeit nicht erfuellt werden, der Ausgleich muss ueber DE/AT/CH,
NL/BE, SE/FI, FR/IT, UK/IE, DK, ES und Netzwerk-Mining kommen. Alle
sechs nur noch als monatlicher Wachposten, keine eigenen Wellen mehr
vor dem 09.01.2027 (RO: erst wenn der Index neue Starts zeigt).

**Welle 48, Netzwerk-Mining Page "The Wellness Blog" (09.12.2026): 0
Kandidaten. Spur ist abgeschlossen, nicht erneut als Nebenfund fuehren.**
Page-ID 100721355970334, 1.518 Likes, angelegt 26.04.2022, 116 aktive
Ads / 83 unique, 601 Ads in AfterLib. Die Page gehoert zum
nordicbewell-Netzwerk, nicht zu einem neuen Betreiber: Domains
secure.nordicbewell.com (Hauptdomain), secure.mecindoc.com,
checkout.nordicbewell.com, nordicbewell.com, secure.natygold.com, dazu
shop.thenordicstandards.com ueber Schwester-Pages. Weitere Pages
desselben Netzes: Linda Martinson (872388742840007), Natural Wellness
(743936378812248 und 1038430969357889), Natural Wellness Blog
(1262506783611370), Nordic Wellness Trend(s) (1038066036059075,
723129980893560), Mecindoc Wellness Trend (1115520158320641), Mecindoc
Beauty Trends (1385266668003558), William Ericson, Positive atitude /
Positive Attitude.

Ergebnis der Page selbst: alle Ads ueber 10k euReach (100+, hasMore true,
nur BetterLungsTea-Pfade) und alle Ads ohne Reach-Grenze ausserhalb der
BetterLungsTea-Pfade (11 Ads, hasMore false) sind **ausschliesslich
BetterLungsTea / Easy Air Tea** (Koenigskerzen-Lungentee, gezeigt.md NEIN),
plus drei Platzhalter-Ads (Orangensaft, ohne Link). Kein zweites Produkt
ueber diese Page.

Netzwerkweit (link-Filter auf alle 4 Domains, ohne BetterLungsTea, ab 10k:
250 Ads, hasMore false) laufen: Blood Sugar Tea (gesperrt), Healthy Tea /
Pressure Balance Tea (Blutdruck-Tee), PerfectLine Eyeliner (gezeigt.md
NEIN), Longlash Mascara, Nail Fungus Gel / NutraBoost (gesperrt, zudem US-
Marke NutraBoost), Intimate Care Cream (FreshHush-Angle, NEIN), CC Cream,
CandiClean / CandiFresh, Reminalizing Gum, Smiles and Joy, Detox Tea,
Good Sleep Tea, Bloodpressure Drops, Neck Brace SE (Funnel 404), Frosty
Ice Ring, DermaPro. **Keine einzige Bild-Ad ueber 10k erfuellt Bedingung 1
oder 2** (letzte Bild-Ad ueber 10k mit lastSeen nach 25.11.2026: keine).
Bedingung 3 nur bei gesperrten Nischen (Nagelpilz, Blutzucker), bei
PerfectLine (schon NEIN) und bei Healthy Tea, das seit 2024 als
Dauerlaeufer laeuft und die strenge Lesart aus 29.1 nicht erfuellt.
Frischer Bestand (Start 28 Tage, 88 Ads, hasMore false): fast nur GB/US,
staerkster EU-Reach 3.439.

Brand-Urteil bestaetigt: Dachmarken-Tendenz. nordicbewell.com/products.json
17 SKUs, 14 mit vendor "Nordicbewell", dazu Tee-Zubehoer (Teesieb,
Teebeutelhalter) und fremde Unterwaesche-SKUs, Advertorial nennt
"nordicbewell" sichtbar mehrfach. Funnel leben (HTTP 200 mit passendem
Accept-Language), ausser shop.thenordicstandards.com/neck-brace-SE/ (404).
Hinweis: der Verweis in Welle 46 Teil 5 auf diese Page stand nicht in
dieser Datei, dort ist nur mb.olavita.co notiert.

**Welle 49 Teil 1, Supplements-Nischen-Sweep EU-weit (09.12.2026): 0
Kandidaten in DE/AT/CH, NL/BE, FR. Abgebrochen nach rund 180 gelesenen
Ads/Websites (Leselimit), IT/ES/SE/UK/IE noch offen.** Supplement-
Funnelish ist in DE, NL und FR duenn: Bedingung 1 und 2 zusammen nur 4
bis 14 Websites je Sprache, jeweils hasMore false, also kompletter
Bestand, darin kein frischer Supplement-Funnel ohne Brand. Saison-
Treffer (Bedingung 3) gehoeren fast alle zu schon abgegrasten
Netzwerken (evolve-paris, holystrom, castalux, glowyft, larana) oder
gesperrten Nischen (Blutzucker, Potenz). Grenzfaelle, kein Kandidat:
FlexiVitaal/LeverVitaal (vitaliteitsmagazine.nl, NL, Dauerlaeufer seit
08/09.2025, Brand-Verdacht Cleanfit, FlexiVitaal schon Watchlist) und
NerveBright (larana-life.com, FR, Dauerlaeufer seit 24.10.2025, Copy
nah an gesperrter Nische Blutzucker). Noch zu tun in einem Folgelauf:
Bedingung 3 fuer NL, Seite 2 von Bedingung 3 fuer DE und FR, alle
Laeufe fuer IT, ES, SE und UK/IE.

**Ad-Nachsuche Cervaris/NiskaVire (09.12.2026): Ursprungsmarke Auvane
identifiziert, 4 Ads als Beleg-Pool ins Sheet.** Cervaris (Produktfunde
Zeile 4) ist eine Kopie von Auvane (auvane.fr, FR, Rotlicht-Geraet gegen
Fibromyalgie-Schmerzen am Schaedelansatz), zusaetzlich als "Balveris"
auf elenoura.com (NL, max. 4.542 Reach) und als "Advertorial-Auvane™"
auf brispire.com (NL, das ist die bereits im Sheet stehende 60.096-Ad).
Vier weitere Auvane-Ads ueber 10k gefunden (79.657/37.435/24.179/11.820,
Page "Confort Fibromyalgie France" und "Auvane"). Auf Jeannines
ausdrueckliche Anweisung ("pack die ergaenzen, die da auch passen rein
in Zeile 4") am 09.12.2026 direkt als Ad3 bis Ad6 in Produktfunde Zeile 4
eingetragen, trotz Doppelverwendung: alle vier waren bereits am selben
Tag als Quell-Copy fuer den FI-Funnel in Drive abgelegt und ins
Finnische uebersetzt. Das Sheet fuehrt sie jetzt zusaetzlich als
bestaetigten Beleg-Pool, der doppelte Gebrauch steht als Hinweis in
Spalte F. Wichtige Korrektur: Cervaris ist bereits unter dem Namen
**NiskaVire** mit eigenem FI-Funnel (noveliska.com/niskavire-fi/adv) in
Arbeit, orviene.com/elenoura.com sind weiterhin Competitor, nicht J9s
eigener Funnel. Auvane zeigt bei direktem Zugriff eine Bot-Pruefung
(403), die 9 SKUs aus der products.json sind daher nicht bestaetigt.
Offene Compliance-Frage an Jeannine, in Spalte F im Sheet vermerkt: die
FI-Ad-Copy "AD 4" enthaelt die Heilaussage "pyyhkisi pois fibroni 4
viikossa" (loescht meine Fibromyalgie in 4 Wochen) und "Suunniteltu
reumatologin kanssa" (mit einer Rheumatologin entwickelt), beides vom
eigenen Funnel nicht gedeckt, hohes Meta-Risiko. Zusaetzlich Page
"Confort Fibromyalgie France" (13.579 Likes, vorher unrelated
elvamode.nl Fashion-Ads) als Brand-Verdacht Repurposing im Sheet
vermerkt.

**Welle 49 Teil 2, Supplements-Sweep IT/ES (09.12.2026): 0 Kandidaten.
SE und UK/IE noch offen.** IT in allen drei Bedingungen erschoepft (11,
7 und 19 Websites, jeweils hasMore false, dazu ein Supplement-
Keywordlauf mit 5 Websites). Der italienische Supplement-Bestand auf
Funnelish besteht nur aus toten Netzen (nuovomedica, medinuovo,
medinovashop, bienetreslim, thebioedge), Brands (livebetter.eu,
organic-ceutical.com) und gesperrten Nischen (glamova GlucoBalance,
nordicbewell Blood Sugar Tea). Folixan (chiaraliguori.com, Haarwuchs-
Serum) ist Dauerlaeufer seit 30.05.2025 und seit 26.10.2026 aus, zudem
Serum statt Supplement mit ®-Namen, kein Kandidat. ES: Bedingung 1 und
2 zusammen nur 2 Bild-Websites ueber 10.000 (morgeskin, nordicbewell,
beide schon NEIN), Bedingung 3 Seite 1 ohne Supplement-Kandidat,
vetnoms.com ist Hunde-Probiotika (Tierbedarf), Seite 2 noch offen
(Cursor eyJncCI6MTV9). Notiz zur Marktbreite (29.6): Supplement-Funnel
auf Funnelish ohne Brand sind nach Teil 1 und 2 in DE, NL, FR, IT und
ES jeweils fast leer, der Supplement-Schwerpunkt bringt das 20er-Ziel
voraussichtlich kaum voran.

**Welle 49 Teil 3, Supplements-Sweep SE/UK/IE (09.12.2026): 0
Kandidaten. Welle 49 damit insgesamt abgeschlossen, 0 Kandidaten.** SE
B1 10, B2 3, B3 50 Websites (plus Supplement-Keywordlauf), alle hasMore
false. UK/IE B1 8, B2 15, B3 mit Supplement-Keywords 20 Websites, alle
hasMore false, dazu Country-Gegenprobe GB/IE. Fazit: Supplement-
Funnelish ohne Brand ist EU-weit fast leer, frische Tests laufen fast
nur als Video, die Saison-Bildlaeufer 2025 sind Dauerlaeufer oder haben
tote Domains. Neue Nein-Hinweise: carevira.com tot (NXDOMAIN), Flora
ist Kopie von allfemme Flora+ (Brand); Dauerlaeufer bodynity Livion
(auch eirevita Livion IE), glimmerald OxiPure, unamae Roedbetor/Moringa,
serivanna OmegaMax, wellnessnest Shilajit (seit 2023); velura-k ist ein
Netzwerk mit LungFlow, VitalSpray, VitalErect, JointFix, HeartEase,
AirVita; healthsciencejournal.co.uk (Dr. Sharon Davidson/Health Science
Journal) ist ein GB-Netz mit FlexiVita (seit 04/2026), FlowGut, Aurica,
Affinera, LidLift, alle euReach null. ES Bedingung 3 Seite 2 bleibt
offen (Cursor eyJncCI6MTV9), lohnt aber angesichts des Gesamtbilds
vermutlich nicht mehr.

**Welle 50, Netzwerk-Mining velura-k.com (09.12.2026): 0 Kandidaten. Spur
ist abgeschlossen, nicht erneut als Nebenfund fuehren.** 4 Pages, alle
Personas ohne Dachmarke, 12 bis 14 Likes: Madeline Fuller SE/NL/BE
(846201801910995, 293 Ads, seit 16.05.2026 0 aktiv), Madeline Fuller NO
(841695582359492, 152 Ads, euReach null), Beauty Products
(938576752673909, 355 Ads, meldet 26 aktive/1 unique, aber keine Ad mit
lastSeen innerhalb 14 Tagen im Index, neueste Ad 09.10.2026), The Smart
Home Guide (852828564569518, 5 Ads, max 1.474). Neueste velura-k-Ad
ueberhaupt: Start 23.10.2026, lastSeen 25.10.2026 (femglow, NO). Damit
Bedingung 1 und 2 aus 29.1 netzwerkweit unmoeglich.
Gesamter Bestand ueber 10k euReach: genau 7 Ads (hasMore false), alle
Bild, alle inaktiv: LungFlow 41.619 (22.12.2025, SE), VitalSpray 34.291
und 14.695 (Potenz, gesperrt), HeartEase 26.505 (07.01.2026, SE, Copy
"Ignorera inte hoegt blodtryck", Blutdruck-Angle), AirVita 16.951
(12.01.2026, NL/BE), VitalErect 14.624 (Potenz, gesperrt), moonnorth
12.377 (16.05.2026, Frauen-Libido, Potenz-Naehe). JointFix (Knie):
staerkste Ad 9.200, also 0 ueber 10k. Bedingung 3: nur LungFlow hat eine
Nov/Dez-2025-Ad ueber 10k, aber nur 1 statt 3. AirVita und HeartEase
starten im Januar 2026, ausserhalb. Alle Produktpfade geben 404
(LungFlow/AV, JointFix/AV, AirVita/ADV, HeartEase/adv, lungcleanse,
AirLume, gripdent, SilkDrop, AuriNord), Domainwurzel ist "Parked Domain".
Noch lebend (200, nur NO, euReach null, alle gesperrt oder nahe dran):
femglow (Scheidentrockenheit/Intim), moonnorth (Libido), glucangel-no
(Potenz), clearpulse (Metformin/B12, Blutzucker-Naehe),
vitalprostat--no (Pfad zeigt jetzt Fersenschmerz-Advertorial). Der
Namensvetter "AirVita" bei airvita.it ist eine eigene Marke (Page
AirVita, Shopify-Produktseite), "JointFix" bei fromevoshop.com ist ein
Fugenwerkzeug, beides nicht dasselbe Produkt.

**Welle 51 Teil 1, Gelenke/Knie/Ruecken-Nischen-Sweep (09.12.2026): 0
Kandidaten in DE/AT/CH, NL/BE, FR, SE, DK, UK/IE. IT, ES, FI noch
offen, UK/IE muss ohne Laenderfilter wiederholt werden (Fehler: eng
und GB/IE wurden kombiniert).** Die Nische ist fast ueberall durch
Dauerlaeufer seit 2025 belegt: HerbaFlex/FlexiVita (zenicx.com, seit
11/2025), KneeEase (atnoviva.com/orthosana.nl, seit 07/2025), Orthovex
(nordfarsk.com, seit 08/2025), Kniekissen news-cellsius.com (seit
04/2025, Brand-Verdacht Page "Cellsius" 13.985 Likes), Magnetfeld
VitaBrace/zanondo.com (seit 08/2025). Frische Gelenk-Bild-Ads ueber 10k
gibt es in DE gar nicht mehr (hasMore false). Bekannte Treffer bereits
im Sheet oder auf der Nein-Liste: Hyaflexa/Hylon (eigenes Produkt),
EaseFlex, FlexiSoin, Ledara, SciaRelief, KnieSteun, Mobilixa.
Vorgemerkt fuer Modus `ads`/`saison` mit weiterem Fenster:
handrevive.com (Handarthrose, EU-weit EN, 92.742 Reach, Start
08.01.2026, inaktiv seit 07/2026). Ausschlussliste ergaenzt:
news-cellsius.com/coussin-genou, sanoviefrance.com (Stabilix PRO,
Start 03/2026, Shopify-Produktseite).

**Welle 51 Teil 2 (Abschluss), Gelenke/Knie/Ruecken-Nischen-Sweep IT,
ES, FI, UK/IE (09.12.2026): 0 Kandidaten. Welle 51 damit insgesamt
abgeschlossen, 0 Kandidaten in allen 10 Sprachmaerkten (DE/AT/CH,
NL/BE, FR, SE, DK, UK/IE, IT, ES, FI).** Methodik wie Teil 1:
funnelish, je ein `language`-Filter, 20 Nischenbegriffe der Sprache,
Format image/dco/carousel/multi_images, euReach ab 10.000, Start nach
31.10.2025, dazu je ein eigener Bedingung-2-Lauf (`lastSeen within 14`
ohne Startgrenze). UK/IE diesmal korrekt nur mit `language eng`, ohne
GB/IE-Laenderfilter (Fehler aus Teil 1 behoben). Ergebnisse, alle
hasMore false, also kompletter Bestand:
- IT: Start-nach-31.10.-Lauf 11 Websites, B2-Lauf nur rotafixitalia
  (Dachmarke). Gelenk-Treffer: viarazen MagneRelief Schulter (Start
  25.09.2026, lastSeen 15.10., ausserhalb B1/B2), ortolex Valgux Hallux
  (Page 16.063 Likes, Shopify-Produktseite), ceravix Mira
  Nervenschmerz-Lotion nach Knie-OP (IT, nur 1 Ad ueber 10k, 11.432).
  Keyword "schiena" zog orviana EarPeace (Tinnitus) mit. B3-Gegenlauf
  ohne Keywords (Nov/Dez 2025, 19 Websites): kein Gelenkprodukt.
- ES: 10 Websites, B2-Lauf 0. Einziger echter Nischenfund:
  **shopchillvio.com/metalkneees** (Kniebandage, Page "Vivolis"
  214245301774387, 3.728 Likes), 7 Bild-Ads 10.959 bis 244.572 euReach,
  Start 27.08. bis 12.10.2026, **alle lastSeen 29.10.2026**, keine
  Page-Ad mit lastSeen innerhalb 14 Tagen. Funnel lebt (HTTP 200,
  /...-adv1 59.115 Byte, es-ES). Faellt an allen drei Fenstern aus 29.1
  durch, Grenzfall fuer Modus `ads`/`saison` oder Watchlist. Sonst
  bekannt: norgeroots Hyaflexa (eigenes Produkt), supporx (NEIN),
  vertaline CerviRest (Shopify-Produktseite, Page 5.960 Likes seit
  2020), ceravix Virenyx ist Potenz (gesperrt). Konkurrenz frisch nur
  Video und Brand: kalensia.com, covexia.es (Kniebandagen ES, Shopify-
  Produktseiten, nur Video).
- FI: 5 Websites, alle lastSeen Aug/Sep 2026 (serenwell SoundHeal,
  danevo NiskaRauha netlify, zlav.de SciaRelief = bekannt NEIN,
  aavalai Ischias, vivluna SleepFit = NEIN). B2-Lauf ohne Keywords nur
  vivluna Eloria und bedground (beide NEIN).
- UK/IE (eng, ohne Laenderfilter): B2 8 Websites, alles Marken oder
  NEIN (Koprez 137.550 Likes, ReliveX, GroundingWell, Grounding of
  Sweden, optimaldailyblog/SwingEase, artuvate 22.811 Likes,
  allhealthdaily Schuh-Listicle). Kein frischer B1-Start. B3 (Nov/Dez
  2025) 13 Websites: einziger Gelenkfund kamillu.com/nexora (IE,
  Nackenschmerz, 59.590), aber nur 1 Ad ueber 10k, Netzwerk kamillu
  seit 26.08.2026 komplett aus (IE-Page "Irish Health & Pharmacy
  Council", DE-Page "Adler Apotheke").
Fazit Welle 51: Gelenk-/Knie-/Rueckennische ist auf Funnelish EU-weit
durch Dauerlaeufer, Brands und eigene Produkte (Hyaflexa, Mobilixa)
belegt, frische Bild-Tests ueber 10k gibt es in keinem der 10 Maerkte.
Neuer Grenzfall zum Nachmessen ab 15.12.2026: metalkneees/shopchillvio
(ES), falls die Page wieder Ads schaltet.

**Welle 52, Nischen-Sweep "Haar/Nagel/Haut von innen" (Supplements,
keine aeusserlichen Seren/Shampoos/Cremes), alle 10 Sprachmaerkte
(09.12.2026): 0 Kandidaten.** Methodik wie Welle 49/51: funnelish, je
Markt ein eigener `language`-Filter (nie mit `country` kombiniert,
UK/IE nur `eng` ohne Laenderfilter), 15 bis 20 Nischenbegriffe,
Format image/dco/carousel/multi_images, euReach ab 10.000, Start nach
31.10.2025 (B1), dazu je Markt ein B2-Lauf (`lastSeen within 14`, ohne
Startgrenze), in IT/ES/FI zusaetzlich ein gelockerter Frischlauf
(Start innerhalb 28 Tagen, kein Reach-Filter, alle Formate) nach
Abschnitt 29.5. Ergebnisse:
- DE/AT/CH: haarausfallhilfe.com und drbalwi-hairscience.com (beide
  Shampoo/Spray, aeusserlich, Dauerlaeufer seit 2024/2025, inaktiv
  seit 09/2026), alexeve.de "Hormon Harmonie" (Akne von innen, B2,
  151.014, Brand-Verdacht, seit 2019 auf Shopify). sunuris HairRevive
  DE bestaetigt als Dauerlaeufer (bekannt).
- NL/BE: degezondheidgids.nl und zelfzorgmagazine.nl (Minoxidil-
  Alternative bzw. Haarausfall-Portale, hohe Likes, Brand-Verdacht,
  beide inaktiv), bylinora.com (Spray, aeusserlich).
- FR: holystrom.com "Optimal Collagen Plus" (Kollagen von innen,
  Eigenmarke, Dauerlaeufer seit 10.07.2025, 14 aktive Ads aber alle
  Kollagen-Ads inaktiv seit spaetestens 19.11.2026), sunuris HairRevive
  FR (Dauerlaeufer, bekannt).
- SE/DK: nur sunuris/essentell HairRevive-Kopien (Dauerlaeufer) und
  gesperrtes Nagelpilz-Material (halsiva, beaunelle, sundhedsblog),
  sonst fachfremd.
- UK/IE: hairlossproductreview.com/AlphaInfuse "Hair Regrowth System"
  (1.001.479 Reach, aktiv, Start 14.10.2025 also vor dem Fenster,
  vermutlich aeusserliches System nicht Supplement, Shopify-Brand mit
  Affiliate-Parametern). Trybello und Zephta bekannte Brands.
- IT: Folixan und Depura Haarserum (aeusserlich), Live Better Collagene
  (Brand, bekannt NEIN), HairBoost Shampoo (inaktiv).
- ES: GlowTan (Braeunung von innen, Kapseln, Kopie von glowyft
  InnerGlow, inaktiv seit 09/2026), VitalCabello (bekannt NEIN).
- FI: phavocare th841 (Schilddruese/Haarausfall, inaktiv seit 24.02.),
  ultryxis HairRevive (= sunuris HairRevive, inaktiv seit 02.09.),
  glowyft InnerGlow (Braeunung von innen, Netzwerk schon abgegrast).
Fazit Welle 52: Nische ist EU-weit durch aeusserliche Produkte
(Shampoo/Spray/Serum/Creme), Dauerlaeufer (HairRevive-Netzwerk,
Optimal Collagen Plus, GlowTan/InnerGlow) und gesperrtes Nagelpilz-
Material belegt. Kein Supplement-Treffer erfuellt eines der drei
Fenster mit mindestens 3 Bild-Ads ueber 10k. Bestaetigt Welle 49:
Supplement-Funnelish ist EU-weit fast leer. Nebenbefund: lorenge.eu
(Root-Activator-Shampoo, aeusserlich, nur Video 194 bis 259 Sek.,
laeuft frisch an seit 17.11.2026, kein Kandidat).

**Welle 53, dritte Rotation Bedingung-1-Refresh (reiner Grundfilter,
ohne Nischen-Keywords), alle 8 Marktgruppen (09.12.2026): 0 neue
Kandidaten.** Methodik wie im Grundrezept: `technology funnelish` +
`language` (ein Aufruf je Markt, nie mit `country` kombiniert, UK/IE
nur `eng`) + `reach >= 10000` + `created within 21` (ab ca.
18.11.2026) + `onePer website`, Format image/dco/carousel/
multi_images, ohne Keywordfilter, dazu je eine Laender-Gegenprobe
(CH ohne Reach-Grenze, euReach dort null) und eine Page-Gegenprobe
(`search_pages`). Ergebnis: der frische Bildbestand ueber 10k ist in
DE/AT/CH, NL/BE, FR und SE/FI identisch mit der zweiten Rotation
(Welle 40/41), keine neue Website seitdem ueber der Schwelle. In DK,
UK/IE, IT und ES ebenfalls nur Bekanntes (orviene/Cervaris, Brands wie
Ultradries, HERCULES, Zapply/mensperformanceguide, mellow NOIR,
rotafixitalia, Elitary Derma). ES-Bestand ohne Reach-Grenze besteht
fast nur aus lateinamerikanischen Shops mit `euReach null`, neue
Ausschlussliste fuer kuenftige ES-Laeufe: entreggaimportaciones.es,
serenivida.co/.mx, colbewell.com, cazapedidos.co,
entregascolombia.co, nutrividaonline.shop, ecowash.com.co,
comprasdehoy.com, boxhero.co, shopdogynow.com. Neu gesehen, kein
Kandidat: velvata.com/Heizora (beheizte Handschuhe CH, 1.096 Reach,
inaktiv, dasselbe Produkt wie HeatGlove, gehoert auf dessen
Watchlist-Zeile), vital-konzept.ch/balancia (Zahnfleisch-Mundspuelung
CH, euReach null). Tryggid (careteq.co, SE) lebt weiter, Reach von
20.068 auf +16.101 in 7 Tagen gestiegen, Watchlist-Termin 15.12.2026
bleibt. Neuer Netzwerk-Mining-Lead, noch nicht geprueft: Page "FGN"
(DE, Page-ID 104413404688141, 46 aktive Ads, +2,48 Mio. Reach in 7
Tagen), steht in keiner Wissensdatei. Naechster Refresh dieser
Maerkte fruehestens 15.12.2026.

**Welle 54, Netzwerk-Mining Page "FGN" (DE, Page-ID 104413404688141,
09.12.2026): 0 Kandidaten.** FGN ist keine Streuung sondern die echte
Dachmarke Fit Group Nutrition mit zwei Marken: FITGUN(R)
(Massagepistolen, fitgun.com) und TUNNELBLICK (Koffein-Pouches,
fgn-shop.com), dazu die inaktive, gesperrte Potenz-Seite
maennerguides.de. Reach-Zuwachs +2,48 Mio in 7 Tagen kam aus
Black-Week-Markenwerbung, nicht aus einem Funnel-Test. Brand-Belege:
Retail bei famila ("Neu bei famila: TUNNELBLICK von @fgn_nutrition"),
FITGUN(R) in jedem Ad-Titel, Influencer-Rabattcodes (ELENA, TOM, MERT,
ALI, Ali Bumaye, Zulu), alle Ads fuehren direkt auf Shopify-
Produktseiten ohne Advertorial, Page seit 15.07.2020. Lehre fuer
kuenftige Page-Gegenproben: eine hohe Reach-Steigerung bei
search_pages mit funnelish-Tag ist kein Netzwerk-Signal, das Tag kann
ueber die Shopify-Domain mitkommen. FGN/FITGUN/TUNNELBLICK
endgueltig als Brand in gezeigt.md eingetragen, nicht mehr als Lead
fuehren.

**Welle 55, Nischen-Sweep "Augen/Sehkraft von innen" (Supplements zum
Einnehmen, keine aeusserlichen Tropfen/Sprays/Roller/Cremes und keine
Brillen-Gadgets), alle 10 Sprachmaerkte (09.12.2026): 0 Kandidaten.**
Methodik wie Welle 49/51/52: funnelish, je Markt ein eigener
`language`-Filter (UK/IE nur `eng` ohne Laenderfilter), 15 bis 20
Nischenbegriffe, Format image/dco/carousel/multi_images, euReach ab
10.000, Start nach 31.10.2025 (B1), je Markt ein B2-Lauf (`lastSeen
within 14`), zusaetzlich ein EU-weiter gelockerter Gegenlauf (alle
Sprachen, `created within 45`, kein Reach-/Formatfilter) nach
Abschnitt 29.5. Kernbefund: die Augen-Nische ist auf Funnelish EU-weit
fast nur mit aeusserlichen Lutein-Sprays, Lipofuszin-Rollern und
Augentropfen sowie mit Brillen-Gadgets besetzt, nicht mit Kapseln.
Dasselbe Lutein-Spray-Muster (unser eigenes Optivara) laeuft bei
vielen Betreibern parallel: vitalexperte (VisionPro Q, Watchlist
15.12.), trenvit, raskfit, treduce, sundhedsblog (Pemiera), halsovinster
(VitaSight), gezondpunt, bewegungsmeister (BrightVue, EyeCare,
Dauerlaeufer seit 17.10.2025), mooinatuurlijk (Nuvello, NEIN, seit
04.12.2026 wieder aktiv aber nur Video), zenivacare. Echte Kapseln
zum Einnehmen (Visionel bei biopicklabo.com FR, Katarakt-Supplement)
sind tot (Funnel 404/keine Antwort) und faellt zudem am 3-Ad-Minimum.
US-Kapsel-Funnels (neuro-bella.com Visiovance, visionclaritylab.com,
masadena.com) haben keinen EU-Reach. Neuer Namens-Hinweis:
lumidam-beauty.com/de/b169vsrv2 heisst "Visora", sehr nah am eigenen
FI-Produkt Visiora, Verwechslungsgefahr in kuenftigen Berichten.
Bestaetigt Welle 49/52: Supplement-Funnelish ist EU-weit fast leer,
Sehkraft-Nachfrage wird ueber Gadgets/aeusserliche Produkte bedient.

**Welle 56, Nischen-Sweep "Schlaf von innen" (Melatonin-Alternativen,
Einschlaf-/Durchschlaf-Supplements, keine Gadgets wie Schlafmasken/
Lichtwecker/Erdungslaken), alle 10 Sprachmaerkte (09.12.2026): 0
Kandidaten.** Methodik wie Welle 49/51/52/55, B1/B2 je Markt,
zusaetzlich in IT/ES/FI ein gelockerter B2 ohne Reach/Format und ein
Frischlauf (45, FI 90 Tage) nach Abschnitt 29.5. FR, DK und UK/IE
vollstaendig gelesen (hasMore false). Zwei EU-weite Watchlist-
Grenzfaelle, beide ohne 3 Ads ueber 10k im Fenster:
- **Deep Reset** (Magnesium-Komplex "uden melatonin"), laeuft unter
  dem Pfadmuster `/deepreset/adv` bei mehreren Betreibern: DK
  discount.nervena.com (1 Ad 28.686, Start 23.12.2025, inaktiv seit
  08.09.2026), SE halsoguiden.com (1 Ad 35.108), IE
  discount.eirevita.com (alle unter 10k). Kuenftig mit Link-Filter auf
  das Pfadmuster das ganze Netz in einem Aufruf pruefen.
- **SchlafHarmonie** (DE, heilpraktikerzentrum-berlin.de), 4 Bild-Ads
  ueber 10k (28.267/17.705/17.651/10.655), aber Start 22.08. bis
  19.09.2026, lastSeen 15.10.2026, also ausserhalb aller drei Fenster.
  Gleiche Domain wie die bekannte NEIN-Dachmarke Magengesund/Veda
  Naturals, Brand-Verdacht.
Weitere Nebenfunde ohne Kandidatenstatus: UniRo FI (beaunelle.com, nur
1 Ad 15.618, Netzwerk seit 10.09.2026 tot), Magvelia FI
(lutanova.com, 1 Ad, euReach null), Soberra ES/FI (= Frimod, bereits
im Sheet Zeile 17 als JA, Dedupe). IT-Nebenfund fuer einen spaeteren
Abnehm-Sweep: "Notturna/NotteSnella"-Netzwerk, 5 Nutrizionista-
Persona-Domains (nutrizionistaranieri.com bis
slimpharmacosmetics.com), Abend-Abnehmtablette nicht Schlaf, inaktiv
seit 26.10.2026. Lehre fuer Keywords: breite Begriffe wie "magnesium"
oder "nachts wach" ziehen vor allem Prostata-/Reflux-/Lungen-Funnels
heran, enge Begriffe wie "melatonin", "einschlafen", "uden melatonin"
treffen besser. Bestaetigt Welle 49/52/55: Supplement-Funnelish ist
EU-weit fast leer. FR/DK/UK/IE muessen fuer diese Nische nicht erneut
gesweept werden, solange keine neuen Signale auftauchen.

**Welle 57, Netzwerk-Mining Deep Reset (/deepreset/adv-Pfadmuster) und
halsiva.com (09.12.2026).** Teil A, Deep Reset: EU-weiter Link-Filter
(ohne Sprach-/Laenderfilter) fand 2 neue Betreiber zu den 3 aus Welle
56: discount.britawell.com (GB, euReach null) und renvords.com/
products/deep-reset-lp (IE, Shopify, kein Funnelish, 1.210 Reach).
Insgesamt ueber alle 5 Betreiber nur 2 Bild-Ads ueber 10k (28.686 DK,
35.108 SE), keine im Fenster. Netzwerk ausgeschoepft, kein Kandidat.
Lehre: der Link-Filter tokenisiert Pfade, "deepreset" trifft
"deep-reset" nicht, immer beide Schreibweisen pruefen plus
Domain-Filter per AND. Nebenbefund: halsoguiden.com (SE) ist selbst
ein Persona-Netzwerk mit ueber 10 Produktpfaden (esorepair, nusava,
luvia, supracalm, nervebright, sciatiease, liver-complex, lungpure,
gut-alive), tot seit 15.10.2026.

Teil B, halsiva.com (SE): Mehrprodukt-Dachmarke/Plattform mit
Fake-Personas (Tumza, Ainsley, Lorilyn, Lynne Rogers, Bob Davidson,
John Floyd) und eigenem (TM)-Namen pro Produkt. Aktiv sind zurzeit nur
SmartFrid (Knie-Creme, Start Feb/Maerz 2026, B1/B2/B3 alle nein) und
nagelfrid (gesperrt). Alle anderen Pfade sind tot (404) oder verfehlen
B3 strikt: SomnaNu (Schlafpflaster, Start 22.08.2025, auch bei
sundhedsblog.com DK), KlarSyn (Tinnitus/Sehkraft, seit 10/2024 bei
ninapedersen.com, bereits gezeigt.md NEIN), RoekFri (Rauchstopp, seit
12/2024 bei renhetbutik.com), newsnarkstopp/SnarkStopp (seit
26.09.2025), glodblick, HoerTydligt, hjarnfrisk, alkostoppa (Funnel
404, Produktname unbekannt, Alkohol-Nische ohnehin voll:
AlkoStop/Revida/QuietMind/AlcoClean/Frimod-Soberra Zeile 16 JA plus
eigenes DrankVrij/AlkoStop NLBE). Relaunch-Pfade mit "new"/"nyy" sind
dasselbe Produkt, fuer B3 immer den Ursprungspfad pruefen.
**Grenzfall an produkt-pruefer weitergegeben:** HoerFrid (Tinnitus,
halsiva.com/horfrid), Funnel lebt, 5 Bild-Ads ueber 10k mit Start
05.11. bis 03.12.2025 (36.234/26.775/24.863/17.655/11.538), aelteste
Ad der Page-Historie aber schon 28.10.2025 also rund eine Woche vor
dem B3-Fenster, dazu 2 weitere Ads im Januar 2026. Dedupe-Risiko:
Tinnitus-Nische ist besetzt (Tinnoxa eigenes Produkt, Tinniora laut
Sheet "no sales").

**Pruefer-Urteil HoerFrid (09.12.2026): NEIN.** Aeltester belegter
Start ist der 28.10.2025 (5 Ads am selben Tag, Page Lorilyn, staerkste
8.184 Reach), also vor dem B3-Fenster (ab 31.10.2025). Damit faellt
der Kandidat allein am Fenster, egal wie Brand oder Dedupe ausfallen.
0 aktive Ads, lastSeen 28.08. bzw. 11.09.2026, B1 und B2 ebenfalls
nein. Brand-Frage bleibt unklar (Fake-Personas Lorilyn/John Floyd
ohne Markensignale im Advertorial-Text, aber halsiva.com/products.json
zeigt 30 SKUs mit Vendor "Haelsiva", heute per Cloudflare-Bot-
Challenge 403 nicht erneut pruefbar). In gezeigt.md eingetragen.
**Offene Methodik-Frage an Jeannine, vom Pruefer aufgeworfen:** gilt
Bedingung 3 aus Abschnitt 29.1 pro einzelner Ad oder pro Produkt/
Betreiber insgesamt? Bei der engen Lesart (so bisher angewendet)
zaehlt die aelteste bekannte Ad des Pfades/der Page, bei einer
lockeren Lesart (pro Ad) haette HoerFrid 5 Bild-Ads mit Start 05.11.
bis 03.12.2025 im Fenster gehabt und waere bestenfalls UNKLAR gewesen.
Bis zur Entscheidung bleibt die enge Lesart (Dauerlaeufer-Pruefung
pro Produkt/Pfad) der Standard.

**Welle 58, Nischen-Sweep "Gewichtsmanagement ohne medizinische
Behauptungen", alle 10 Sprachmaerkte, dazu Vertiefung Notturna-
Netzwerk IT (09.12.2026): 0 Kandidaten.** B2 (lastSeen 14 Tage) war in
allen 10 Maerkten leer, auch ohne Reach-/Formatfilter: aktuell laeuft
EU-weit keine Abnehm-Ad ueber Funnelish. Haupttreffer, alle inaktiv
oder tot:
- **Cortisol-Drink-Klone** (VeryCalm/Kortivi, DE/NL/SE) gehen auf die
  echte Brand **SuperCalm** (supercalm.fr, dazu A+ Nutrition,
  Ornevia, Komvida, Calmea) zurueck, laeuft dort schon seit Januar
  bzw. September 2025, B3 damit klar verfehlt. Alle Funnelish-Klone
  seit 09/10.2026 aus.
- **Ozempil/Ozempic-Klone** EU-weit (berevera OzemSlim, luminlife
  Slimora, nationalsante-ie, eirevita, flolarisa, ovelyne u.a.):
  Dedupe, J9 hat Ozempa/Ozempil bereits im Bestand.
- **Thyrowell, Metaboease, SlimSure, Metaburn, HerbaSlim, Trimora,
  SlimFit, ChestFit**: alle inaktiv seit Juni bis Oktober 2026 oder
  ausserhalb jedes Fensters.
- **medivancefit.com** (ES/FR, 4 Bild-Ads Start ab 15.11.2025, also
  inhaltlich B3-faehig) ist tot, Domain verfallen/Parkseite,
  vermutlich Teil des nuovomedica/medinuovo-Netzes.
- **zlav.de/ozempatch-quiz-fi**: nur 2 Bild-Ads im Fenster (unter dem
  3-Ads-Minimum), Dedupe mit eigenem Ozempa FI.
- **Notturna/NotteSnella** (IT, 5 Nutrizionista-Persona-Domains):
  aeltester Start 28.08.2025 (Video), im Nov/Dez-2025-Fenster nur
  Video-Ads (bis 1,62 Mio. Reach), keine Bild-Ad ueber 10k liegt im
  Fenster, Netzwerk seit 23.10.2026 komplett inaktiv, Funnel tot.
  Netzwerkbeobachtung: nutrizionistabianchini faehrt zusaetzlich
  SnellaMed, slimpharmacosmetics faehrt fachfremde Produkte
  (Ambra d'Oliva, Sexy Afghano, Brust-/Gesaess-Treatments). Keine
  weitere Domain mit Funnelish gefunden (naturewellnessonline.com/
  Herbal Health Nature und nadiagreco.com laufen ohne Funnelish-Tag,
  kein Kandidat nach geltender Pflicht).
Fazit: die Nische ist EU-weit entweder Dedupe (Ozempil), Brand
(SuperCalm), tot oder ausserhalb der Fenster. Eine Wiederholung lohnt
sich fruehestens im Januar 2027 mit den Neujahrs-Abnehmkampagnen.

**Welle 59, EU-weite Page-Gegenprobe nach Reach-Zuwachs (statt
Keyword-Nischensuche), alle 10 Sprachmaerkte (09.12.2026): 0
Kandidaten.** Methodik: `search_pages` mit `technology funnelish`, je
Markt ein eigener `language`-Filter, Likes-/Follower-Obergrenze
10.000 bis 15.000, sortiert nach Reach-Zuwachs 7 Tage, Top 15 bis 20
pro Sprache. Bestaetigtes Muster wie schon bei Welle 54 (FGN): der
hohe Reach-Zuwachs bei funnelish-getaggten Pages mit wenig Likes
kommt EU-weit fast immer aus Black-Friday-Markenwerbung auf Shopify-
Produktseiten, nicht aus Advertorial-Funneln. Neue Marken-Fronten
identifiziert (kein Kandidat, zur Wiedererkennung notiert): Apotheke
Kompakt/apotheken.gesundheits-blatt.de = ShinyHair, Isabella Lopez/
Jennifer Anderson = tryasuno (Asuno), Elisabeth Andersson/
sleepwellnessreviews.com = Grounding of Sweden, Susan Parker =
bedground, Laura Neumann = norveda, Hello Intima Magazine = Nuvaskin,
Prevention avec Carole = castalux, Well Well Wellness = humehealth-
Netz (gleicher Visits-Wert wie Matt Evans), Karin Andersson/
info.norvia-home.com+info.norgoodhome.com+info.norwellhome.com =
SnowPlus (Haushalt, Schneeschaufel). Qnuss (DE/UK), Koanna, Amaframe,
Dore & Rose, Hears, goda.co/Over 40 & Fabulous, Brut.Audience, Velkar
Shaving, Ulgago, Loeah/lunascycle, Kinevo/Nord Peak, Iconica: alle
echte Brands mit eigenem Shop, kein Advertorial.
**Grenzfall auf die Watchlist, kein Kandidat:** OrthoVital Pro
(Ischias/Ruecken-Geraet, Orthevia-Netz shoporthevia.com/
ortheviashop/ortheviaglobal, 3 Pages Orthevia/Orthevia Comfort/
Orthevia Relief). Bild-Ads ueber 10k starteten Juni/Juli 2026
(61.878/43.792/15.914/15.880), also ausserhalb aller drei Fenster,
frische Ads der letzten 28 Tage alle unter 10k (staerkste 1.514).
Brand-Verdacht (3 Domains tragen den Markennamen, dieselbe Page
faehrt parallel eine gesperrte Nagelpilz-Kampagne, Orthevia Nagel-
Patches stehen bereits als NEIN in gezeigt.md). Dedupe: Ischias/
Ruecken-Nische ist schon besetzt (SciaRelief NEIN im Sheet,
TheraSpine gezeigt.md). Methodik-Hinweis fuer kuenftige Page-
Gegenproben: Likes allein filtert Marken nicht heraus, Instagram-
Follower als zweiten Filter ergaenzen; der language-Filter bei Pages
trifft jede Page mit irgendeiner Ad in der Sprache, trennt Maerkte
also kaum, dadurch ueberschneiden sich die Ergebnislisten stark.

**Welle 60, Nischen-Sweep "Verdauung/Darm" (Blaehungen, Darmflora/
Probiotika, Reizdarm, keine Diagnose-/Heilversprechen), alle 10
Sprachmaerkte (09.12.2026): 0 Kandidaten.** B2 (lastSeen 14 Tage) ist
in allen 10 Maerkten leer. Haupttreffer, alle inaktiv seit 09/2026
oder sonst ausgeschlossen: DE berlyheal/ve911, magenvergleich.de,
gesundheitsradar.com, rubelena CandiBalance; NL bellablaine
digestease, beter-leven gutshield; FR vitavanna, clevyva fresh; SE
arivanno, xn--min-hlsa-4za.se/nordflow, amoresh gutshield, zynvora-
shop biogut (= bekannter FreshHush-Betreiber); DK sundhedsfakta
nordflow (= SE), serenwell gastro (Netzwerk ausgeschoepft); UK/IE
nationalsante (totes Netz), vita-heritage (Brand-Verdacht, 20.596
Likes). IT/ES/FI: kein echtes Darmprodukt in B1/B2, nur Tierprobiotika
(ES vetnoms/shopdogynow) und zwei Grenzfaelle ohne Kandidatenstatus:
ColonEase IT (tjdeals.co, Watchlist seit Welle 42/43, staerkste Ad
nur 4.113 Reach trotz frischem Start 03./08.12.2026) und GastroPure
(bodynity.com FI, gastropure.eu NL mit eigener Marken-Page,
salovio.com, Dauerlaeufer seit 01/2025, Brand-Verdacht).
**Drei EU-weite Watchlist-Faelle, keine Kandidaten, Nachmessen
15.12.2026:**
- **OxivaFlow** (Darmreinigung/Verstopfung), White-Label-Produkt bei
  mind. 12 Betreibern (medativa, lunavasa, ariovala, vita-heritage,
  belifier, mirioly, hildas-waren, bodynity, vitavanna, wohlseinmarkt,
  arivanno, shoplunavara, ethoraltd). EU-Bild-Ads (DE/IT/FR/IE) alle
  inaktiv seit 15.10.2026. **UK aktuell aktiv** bei ethoraltd.com/
  oxivaflow-uk (Page "Purevibe", mind. 15 Bild-Ads, Start 26.09. bis
  20.10.2026, activeDuplicates 1), aber euReach null (nur GB), nach
  Abschnitt 24.4 ohne parallele EU-Ad im Fenster keine Zeile. Am
  15.12. pruefen ob eine EU-Welle nachzieht. Pfadmuster fuer
  kuenftige Suche: /oxivaflow, /oxivaflow-40, /oxivaflow-uk/-be/-nl/
  -it, am besten per Link-Filter in einem Aufruf.
- **"1 lepel = totale darmreset"** (gezondpunt.nl/tbr405 NL) und
  **"5 kilos de caca"** (wohlseinmarkt.de/emm377-befr BE/FR),
  vermutlich dasselbe Produkt (beide Videos 242 Sekunden), frischer
  Test seit 27.11./03.12.2026, aber fast nur Video, staerkste Bild-Ad
  nur 305 Reach.
- **NordFlow** (SE/DK) und **GutShield** (NL/SE): beide bis Anfang/
  Mitte September 2026 mit Bild-Ads ueber 10k, seitdem aus, kein
  B2-Treffer.
Unbestaetigte Hypothese fuer kuenftige Wellen: vitavanna.com,
arivanno.com und zynvanna.com koennten derselbe Betreiber sein
(gleiche Pfadstruktur /FR/ bzw. /SE/, gleiche Personas "Elsa
Karlsson"/"Astrid Svea").

**Welle 61, Nischen-Sweep "Energie/Fokus" (Muedigkeit, Konzentration,
Nootropika ohne Diagnosebehauptungen), alle 10 Sprachmaerkte
(09.12.2026): 0 Kandidaten fuer die Tabelle, 1 Grenzfall an den
produkt-pruefer.** B2 (lastSeen 14 Tage) ist in allen 10 Maerkten
ohne echten Nischentreffer. In IT/ES/FI laeuft auf Funnelish derzeit
kein Nootropikum/Energie-Supplement; der einzige nennenswerte Treffer
ist ein totes B12-"Hirnnebel"-Netz (zynvannahalsa/valavana/lunavasa,
Pfade aivoterveys-insider/aivovitamiini, Nusava, nuorentavat-
terveysvinkit), das die echte US-Marke **Nusava** kopiert (Page
"Nusava" 7.748 Likes, 26.997 IG, nusava.com) und mit einem Diabetes/
Metformin-Angle an die gesperrte Nische grenzt. FerraVital (Eisen/
Ferritin, ultryxis.com FI) kopiert ebenso die US-Marke "Women's
Wellness Daily"/nivara-shop.com, inaktiv seit 15.09.2026. In DE/AT/CH,
NL/BE, FR, SE, DK, UK/IE laufen aktuell nur Brands ueber 10k, keine
Funnelish-Dropshipper (ahead, Turix, Zapply, wellnessnest, reliefsweb
Soursop, maicona Kortivi = SuperCalm-Klon). Gesperrte Nische B12/
Gluco fuer Diabetiker tauchte mehrfach auf (hyalora met12, healzura
vitanerv, zenlichaam metab12, zanondo gluco), nicht verwertbar.
**Grenzfall an produkt-pruefer weitergegeben: "Hirn-Vitamin" (vanna-
Netz, SE/NL/DE),** Pfade serivanna.com/hjaernhaelsa-insider/
hjrnvitamin, hersen-vitamine (NL), zynvannahalsa.com/DE/
gehirngesundheit-insider/gehirnvitamin (DE, nur Video). Funnelish
bestaetigt per get_ad. Aeltester belegter Start 17.11.2025, also im
B3-Fenster, mehrere Bild/dco-Ads ueber 10k mit Start Anfang Dezember
2025 (39.656/27.850/26.615/22.618, teils per get_ad bestaetigt).
Gegen den Kandidaten spricht: netzwerkweit seit 10.09.2026 komplett
inaktiv, der Funnel (serivanna.com) antwortet aktuell gar nicht (Proxy
502/connect_unreachable, nicht auf der Sperrliste, moeglicherweise
Host down), die Copy ist krankheitsnah (Nervenschaeden, Gedaechtnis-
verlust, erfundener "Dr. Henrik Nordstroem"), und das verwandte
Omega-3-Produkt desselben Netzes (auravanna.com) laeuft schon seit
07.09.2025 als Dauerlaeufer. Vom Pruefer zu klaeren: ist der Funnel
wirklich tot, und faehrt ein anderer Betreiber dasselbe B12-Hirn-
Produkt mit lebendem Funnel (Regel 5b)?
Weitere Nebenfunde ohne Kandidatenstatus (nur 1 Ad ueber 10k oder
Netzwerk/Fenster ungeprueft): DopaFlow (velvata.com), NeuroSprout
(viarazen.com), VitalRing (bewegungsmeister.de, Menopause-Gadget-
Ring). Keyword-Lehre: breite Begriffe wie "energia/energia/energia",
"fatica/fatiga", "pomeriggio" und "moe/fatigue" ziehen vor allem
Fremdnischen mit und ignorieren Akzente ueber Sprachen hinweg;
treffsicherer waren "aivosumu", "nebbia mentale", "B12" und
"ferritiini".

**Pruefer-Urteil "Hirn-Vitamin" vanna-Netz (09.12.2026): NEIN.** Alle
drei geforderten Funnel-Pfade sind tot: serivanna.com (SE) loest per
DNS nicht mehr auf, shoparivanna.com (NL) hat ein falsches SSL-
Zertifikat, zynvannahalsa.com/DE (404/Parkseite). Auch die Netz-
Ersatzpfade (tanvanna.com, zynvanna.com, zynvannahalsa.com/FI,
auravanna.com) sind alle tot. Netzwerkweit seit 10.09.2026 0 aktive
Ads (Page 709953328848452, 17 Wegwerf-Domains: zynvanna, tanvanna,
serivanna, sunvanna, zynvannahalsa, shoparivanna, arivanno, vitavanna,
zynvista, auravanna u.a.). Dedupe bestaetigt: J9 hat aus demselben
Netz bereits b12/vitanerv (Success Sheet Z.90, Funnel Sheet FI
lfd.Nr. 91) und nusava/zynvista.com (Success Sheet Z.81) im Bestand.
Die Copy macht zudem Heilversprechen mit Bezug auf diabetische
Neuropathie, Demenz/MS als Angstbild und Makuladegeneration, dazu ein
erfundener Arzt "Dr. Henrik Nordstroem". In gezeigt.md eingetragen.
**Zwei offene Methodikfragen an Jeannine:** (1) gilt die Dauerlaeufer-
Regel aus 29.1 pro einzelnem Produkt oder pro Betreibernetz/Domain
(das vanna-Netz ist schon seit August 2025 aktiv, einzelne Produkte
starten aber spaeter)? (2) zaehlt ein B12/Nervenstuetze-Produkt mit
Bezug auf "diabetische Neuropathie" in der Copy unter die Diabetes-
Sperre aus Abschnitt 19, auch wenn keine Ad Diabetiker direkt
anspricht? Bis zur Entscheidung werden solche Faelle als Grenzfall an
den Pruefer gegeben statt automatisch gesperrt.

**Welle 62, Nischen-Sweep "Immunsystem" (Vitamin-C/D/Zink, natuerliche
Abwehrstaerkung, keine Diagnose-/Heilversprechen bei Autoimmun/Krebs),
alle 10 Sprachmaerkte (09.12.2026): 0 Kandidaten, kein Grenzfall.** Die
Nische ist auf Funnelish EU-weit komplett leer, B1 und B2 ueberall 0
echte Treffer. Die Keywords ziehen durchweg Fremdnischen heran: Haut/
Hautfalten, Lunge, Hals/Raeuspern, Nase, Pilz, Hund, Prostata,
Gelenke, Hormone, Reflux, Schilddruese. Echte Vitamin-C-/Oregano-
Funnels (naturatrends.co, clicmarket.co, upperwayy.com) laufen nur in
Lateinamerika mit euReach null, keine Zeile moeglich (Abschnitt
24/25). Keyword-Lehre: "zink/zinc", "virus", "infectie/infezioni",
"propoli/propolis" und "Holunder/elderberry/sureau/Echinacea" ziehen
fast nur Fremdnischen an, treffsicherer waeren "sistema immunitario",
"vitamina C liposomal" und "flunssa". ES-Ausschlussliste um
naturatrends.co, clicmarket.co, upperwayy.com, mexselect.store
ergaenzt. Neue Domains ohne Kandidatenstatus notiert: nourifine.com/
mytamra (Ayurveda NL), gromen.nl/LymFlow (Lymphe NL, Page "Alvero" 189
aktive Ads, nur Video), castalux.com/fr-mrv (Hals FR/BE, nur Video).
Bestaetigt Welle 49/52/55/56/58/60/61: Supplement-Funnelish ist
EU-weit fast leer. Wiedervorlage fruehestens Januar 2027 bei einer
Erkaeltungswelle.

### Welle 63 (09.12.2026): Nische Nervensystem/Stress, letzte der 9 Subnischen aus Welle 49

Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK, UK/IE) und Teil 2 (IT, ES, FI), beide
getrennt gestartet, beide 0 Kandidaten.

Teil 1: essentialzenlife.com/myvial.de als 61-SKU-Supplement-Dachmarke
identifiziert, Funnels ohnehin tot (keine weitere Pruefung noetig).
maicona.com als Betreiber bestaetigt fuer ReliVia (steht schon im Sheet)
und Kortivi (SuperCalm-Klon, bereits aus Welle 58 bekannt). hverdagskomfort.dk
= Frimod-Dedupe (Sheet Zeile 16, JA).

Teil 2: Soberra/Frimod (Sheet Zeile 16/17, JA) bleibt der einzige echte
Stress-Nischen-Treffer EU-weit. NerveBright (IT) und TervaHermo (FI) als
Nicht-Kandidaten vermerkt (Brands bzw. unter Reach-Schwelle).

Damit sind jetzt alle 9 in Welle 49 identifizierten Supplement-Subnischen
(Gelenke, Haar/Nagel/Haut, Augen, Schlaf, Gewicht, Verdauung, Energie,
Immunsystem, Nervensystem/Stress) einzeln EU-weit durchsucht. Ergebnis
durchgehend 0 bis sehr wenige Kandidaten, kein neuer TESTEN/UNKLAR-Fund in
dieser gesamten Rotation. Naechster Schritt laut Auftrag: Suche ohne
Nischen-Keyword-Einschraenkung (reiner Bedingung-3-Datumsfilter) oder
Gadgets-Refresh, siehe Welle 64.

### Welle 64 (09.12.2026): reiner Bedingung-3-Sweep ohne Nischen-Keyword, EU-weit

Hypothese aus Welle 63: das Nischen-Keyword-Vokabular pro Sprache verpasst
vielleicht Funnels, die unter Bedingung 3 (Saison-Start Nov/Dez 2025, hohe
Reach) laufen, aber keinen der bisherigen Begriffe treffen. Dafuer ein reiner
Datums- und Reach-Filter ohne Keyword, pro Markt einzeln, sortiert nach
euReach: DE/AT/CH, NL/BE, FR, SE, DK, UK/IE (Teil 1) und IT, ES, FI (Teil 2).

**Ergebnis: 0 neue Kandidaten in allen 9 Maerkten. Die Hypothese hat sich
NICHT bestaetigt.** Ohne Keyword-Filter tauchen dieselben Domains auf wie in
den Wellen 34, 49 und 51. Das Saisonfenster ist in allen 9 Maerkten
abgegrast, nicht nur in den mit Keywords durchsuchten Nischen.

Lehre fuer kuenftige Auftraege: die 100-Ad-Grenze pro Lauf (AfterLib-Regel,
Rueckfrage vor mehr) in jedem Sucher-Auftrag ausdruecklich nennen, Teil 1
hat sie beim ersten Durchgang ohne Rueckfrage um 50 ueberschritten und musste
in einem Folgelauf die restlichen Leads nachpruefen.

**Grenzfall gelenkmagazin.de/reaktive-arthritis (DE), kein Kandidat:**
aelteste Ad 28.12.2025 (im Fenster), Funnel lebt (HTTP 200, "Endlich
Durchbruch bei Gelenkschmerzen"), Page nur 36 Likes, kein Brand-Signal. Hat
aber nur 2 Bild-Ads ueber 10.000 Reach im Fenster (223.227 und 20.358),
scheitert damit an der harten 3-Bild-Ads-Schwelle aus Abschnitt 15. Kein
Pruefer-Lauf, da unter dem Minimum. In keinem Sheet und nicht in
`gezeigt.md`, zur Wiedervorlage falls die Schwelle sich aendert.

**Dedupes bestaetigt gegen J9 Success Sheet (Blad1):** Liftara/elaracare.de
(Zeile 7, "Yes"), urinafix/solunera.com (Zeile 231, 18 Ad-Links), Arterion/
fitmieux.com (Zeile 214, "Yes"), Silvaya/Hautfalten-Nische (Zeile 229),
Warts/wartclear (Zeile 61), Nachtsichtbrille (Zeile 92 und 209). Neue
Dedupe-Quelle entdeckt: Sheet `Needed Profit % template` fuehrt eigene
J9-Produktnamen mit COGs/Verkaufspreis (liftara, nailperf, profix, mobilixa,
skinlifa), jetzt in Abschnitt 7 der Kriterien ergaenzt.

**Neue Netzwerk-Erkenntnisse:**
- Mehrere Pages wurden am 24.10.2025 innerhalb von 30 Sekunden (ca. 10:34 Uhr)
  angelegt und sitzen auf bereits bekannten Dedupe-Domains (heliness.com/
  FirmGlow, frostoni.com/WartClean, lumonarr.com/Ozempil, halsiva.com,
  bellablaine). Hypothese: gemeinsame Page-Fabrik. Als Signal fuer kuenftige
  Netzwerk-Mining-Wellen vermerkt.
- Liftara-Mehrprodukt-Shop: hverdagskomfort.dk, skandilivsstil.dk,
  elaracare.de (Page "Elara Care", angelegt 26.11.2025). Dieselbe Domain
  fuehrt auch Kontira, Protara und Nervero.
- Healvix-Netz: vitalaura.dk, elenoura.com, ellanza.com, uppercure.com.
- faera.it (IT, Inkontinenz/Haarausfall/Pigmentflecken FR): Markenname direkt
  am Produkt in der Copy ("mutandine Faera"), Dachmarken-Verdacht, fuer
  kuenftige Laeufe als Brand-Verdacht vermerken.
- DermaUnder-Ad-Pool (Hautfalten-Nische, Dedupe zu Silvaya/EELHOE/Elitary
  Derma): Spitzen-Ad azeluna.com/dermaunder/article mit 1.233.927 euReach
  (Start 11.12.2025, inzwischen inaktiv). Lebende Funnel: azeluna.com/
  dermaunder/article und vitalityfixly.com/DermaUnder/advertorial (SE). Tot:
  spreach.de/dermaunder, ovelyne.com (FI).
- Lumevia (Retinol-Creme, FI/DK): Dedupe zum eigenen NL/BE-Produkt
  "retinol"/Elyra. Laeuft ueber tryhelseva.com (DK), emiliakollektiv.dk (DK),
  trymedora (FI), ovelyne.com (FI).
- Moegliches `/lan`-Pfad-Netzwerk: orviana.com, velonaya.com, molivena.com,
  gleiche URL-Form `/<kuerzel>/lan`, teils gleiche Hook-Vorlage
  ("Lääkäri/Medico: Fai/Tee Questo Se..."). Ueberwiegend in gesperrten
  Nischen (Blutzucker, Erektion) unterwegs, kein belegter gemeinsamer
  Betreiber, nur als Beobachtung vermerkt.
- Anna-Persona-Netz: leraccomandazionidianna.com (IT) und
  recomendacionesdeana.com (ES), beide `/funnel/multistyler`, gleiches
  Personamuster "Anna". Vermutlich ein mehrsprachiger Betreiber.

Fazit: nach 3 vollen Geo-Rotationen, 9 Nischen-Sweeps und jetzt einem
nischenfreien Bedingung-3-Sweep ist das Funnelish-Inventar EU-weit in allen
gepruefte Maerkten erschoepft. Kein neuer Weg hat bisher einen TESTEN/UNKLAR-
Kandidaten ergeben. Naechster Schritt: Gadgets-Refresh (letzter dedizierter
Lauf war Welle 37) oder weiteres Netzwerk-Mining der hier neu gefundenen
Leads (Page-Fabrik 24.10., faera.it, /lan-Netz), siehe Welle 65.

### Welle 65 (09.12.2026): Gadgets-Nischen-Refresh EU-weit (B1/B2 und B3)

Letzter dedizierter Gadgets-Sweep war Welle 37. Teil 1 (DE/AT/CH, NL/BE, FR,
SE, DK, UK/IE) und Teil 2 (IT, ES, FI), je getrennt fuer B1/B2 (14-Tage-
Fenster) und B3 (Launch Nov/Dez 2025) durchsucht.

**Ergebnis: 0 neue Kandidaten in allen 6+3 Maerkten, in beiden Fenstern.**
Jeder Gadget-Treffer mit hoher Reach im Fenster ist entweder schon bekannt,
eine Brand, ein toter Funnel oder faellt bei strenger B3-Lesart als
Dauerlaeufer raus. Die Gadgets-Nische ist seit Welle 37 nicht neu
aufgefuellt worden, die Erschoepfung ist bestaetigt, keine neue Luecke.

**Grenzfall SleepPulse (Schnarchband, glamova-Netz, IT/ES), kein Kandidat:**
5 Bild-Ads ueber 10.000 im B3-Fenster (2 in IT, 3 in ES, alle 14. bis
19.12.2025), wuerde die 3-Bild-Ads-Schwelle erfuellen. Aber alle 4 geprueften
Funnel sind tot (glamova-shop.com SSL-Fehler, hildas-waren.de 404 mit dem
bekannten 96.749-Byte-Fingerabdruck, vitaalio.com SSL-Fehler, kamillu.com
NXDOMAIN). Aelteste Ads vom 21.08. und 12.09.2025, also ohnehin Dauerlaeufer
nach strenger Lesart. Page "Dr. Emily Boyer" gehoert zu glamova, das laut
Welle 21 auch NerveBright und GlucoBalance faehrt.

**Nicht nachgeprueft, als Hypothese vermerkt:** kayafeel.com/ClairVue (FR,
Auto-Anpass-Brille) koennte dasselbe Produkt wie clevyva.com sein
(VisionPro-Q-Nische, moeglicher Dedupe), noch nicht bestaetigt.

**Methodik-Lehren:**
- `anywhere contains` mit Produktnamen in mehreren Wortteilen (z.B. "Sleep
  Pulse") trifft Woerter in beliebiger Reihenfolge und liefert Falschtreffer
  (hier 20 verschwendete Reads auf die Brand Nurosym). Produktnamen immer
  ueber `link contains "/<Produktpfad>"` suchen, wie schon bei Livion
  gelernt.
- Daenische Gadget-Keywords mit ae/oe-Schreibweise liefern bei `adText
  contains` 0 Treffer. Fuer DK entweder mit æ/ø suchen oder ganz ohne
  Keyword, nur ueber Reach/Format/Datum filtern.
- ZYVO-Front schlafkissen-testsieger.de waechst schnell (+21.550 Reach in 7
  Tagen am 04.11., auf 1,72 Mio bis 17.11.2025 im B3-Fenster), aber immer nur
  1 Ad auf der Page, bleibt unter der 3-Bild-Ads-Schwelle. Zur Wiedervorlage,
  falls weitere Ads dazukommen.

Fazit: nach 3 Geo-Rotationen, 9 Supplement-Nischen-Sweeps, einem
nischenfreien B3-Sweep (Welle 64) und jetzt dem Gadgets-Refresh (Welle 65)
ist das Funnelish-Inventar EU-weit in allen bisher durchsuchten Wegen
erschoepft. Offene Leads fuer kuenftige Wellen: Netzwerk-Mining der Welle-
64-Funde (Page-Fabrik 24.10.2025, faera.it, /lan-Pfad-Netz orviana/velonaya/
molivena), kayafeel.com/ClairVue-Dedupe-Verdacht nachpruefen, oder eine neue
Suchmethode (z.B. weitere Page-Gegenproben wie Welle 59, diesmal mit anderem
Sortierkriterium).

### Welle 66 (09.12.2026): Netzwerk-Mining der Welle-64/65-Leads

Vier offene Leads einzeln nachgeprueft, alle vier ohne neuen Kandidaten:

1. **Page-Fabrik 24.10.2025 ~10:34 Uhr gehoert zum orviene-Netz.** Insgesamt
   mindestens 34 Pages in 31 Sekunden angelegt (NL/BE, SE, DE/AT, DK, NO).
   Noel Briggs (Cervaris-DK) und Karen Bell (Proveris-DK) aus dem orviene-Netz
   sind in dieser Gruppe. Nur 4 der 34 Pages haben noch aktive Ads, alle
   bekannt (Cervaris-Dedupe, Proveris und Noctiva unter 10k). Offener Lead
   fuer naechste Welle: Page "Gut Wellness Report" (836688216196176, 42
   aktive Unique Ads, 10.220 euReach, selber Anlagetag aber nicht dieselbe
   Minute).
2. **faera.it ist eine Dachmarke "Faera"**, Markenname direkt in der Copy
   quer ueber Inkontinenz-, Haarausfall- und Pigmentflecken-Linien.
   Endgueltig NEIN, siehe gezeigt.md.
3. **/lan-Pfad-Netz (orviana/velonaya/molivena):** gemeinsamer Betreiber
   teilweise belegt (Page-Fabrik-Signatur 09.07.2025 00:48 Uhr bei molivena
   und orviana). Erlaubte Nischen (Haemorrhoiden, Pigmentflecken, Ischias)
   alle inaktiv seit 10.09.2026 mit zu wenig Bild-Ads oder tot. Rest des
   Netzes sitzt in gesperrten Nischen (Blutzucker, Potenz, Tinnitus). Netz
   erschoepft.
4. **kayafeel.com/ClairVue ist Dedupe zu ClearLenz (levenoras.com,
   Produktfunde Z.3), NICHT zu VisionPro Q/clevyva wie in Welle 65
   vermutet.** ClairVue ist eine selbstanpassende Brille, keine Sehkraft-
   Supplement-Verwechslung. Hypothese aus Welle 65 damit korrigiert. 5
   Bild-Ads der Domain (nicht per get_ad bestaetigt) als moeglicher Zusatz
   fuer den ClearLenz-Ad-Pool vermerkt, falls spaeter gebraucht.

Fazit: alle vier Wiedervorlage-Leads aus Welle 64/65 sind jetzt abschliessend
geklaert. Einziger neuer offener Faden ist die Page "Gut Wellness Report".

### Welle 67 (09.12.2026): Page "Gut Wellness Report" (836688216196176)

0 Kandidaten. Die Page gehoert zur US-Dachmarke Everly(R) (try.shopeverly.shop/
shopeverly.shop, 77 SKUs, u.a. Darm/Abnehm/Parasitenkur-Angle mit Hook "What
if your body's biggest weight loss blocker... is living inside you?") mit
Ableger Cavora(R) (cavorashop.com, 10 SKUs, Berberine-A1C-Tropfen, gesperrte
Nische Blutzucker). Alle aktiven Ads laufen nur in US/CA, euReach durchgehend
null. Einzige Bild-Ad ueber 10.000 ist seit 10.09.2026 inaktiv. Anlagetag
24.10.2025 01:29 UTC ist Zufall, kein Teil des orviene-Netzes aus Welle 66
(dort ~10:34 UTC). Everly und Cavora auf die Dachmarken-Nein-Liste, siehe
gezeigt.md.

Damit ist die Page-Fabrik-Spur vom 24.10.2025 vollstaendig abgearbeitet,
kein offener Faden mehr aus Welle 64 bis 67.

### Welle 68 (09.12.2026): vierte Rotation Bedingung-1-Refresh PT/PL/EL/RO/CZ/HU

Letzte Rotation dieser Maerkte war Welle 46, laenger ueberfaellig als die
grossen Maerkte (dritte Rotation Welle 53). Ergebnis bestaetigt Welle 46:
**0 neue Kandidaten in allen 6 Maerkten.** Keine landessprachige Funnelish-
Ad ueber 10.000 Reach seit Welle 46 dazugekommen, unabhaengig von Methode
(Sprach-Tag, country-Filter, landessprachlicher Wortfilter, Page-
Gegenprobe nach Reach-Zuwachs ergaben alle 0). Die frischen Treffer ueber
10.000 sind ausschliesslich englische EU-weite Marken-Ads (groundingwell,
Ultradries, Koprez, Olavita, Zephta, Cupids, Boxhero), alle schon bekannt
oder neu als Brand identifiziert.

RO-Index weiterhin eingefroren: neuester Start fuer `country exact RO` ist
unveraendert der 29.08.2026 (fremde Mode-Ad). Bedingung 1 ist fuer RO
strukturell nicht messbar, seit Welle 25 unveraendert.

Neue Brands fuer die Nein-Liste: Zephta (Haarausfall-Quiz, seit 2020) und
Cupids (Deo-Marke). Naechster Wachposten fuer diese 6 Maerkte fruehestens
09.01.2027.

### Welle 69 (09.12.2026): vierte Rotation Bedingung-1-Refresh grosse EU-Maerkte

Dritte Rotation war Welle 53 (ebenfalls 09.12.2026, derselbe Tag). **Ergebnis:
0 neue Kandidaten in allen 8 Maerkten** (DE/AT/CH, NL/BE, FR, SE, DK, UK/IE,
IT, ES). Jeder Lauf kam mit `hasMore: false` zurueck, also kompletter
frischer Bildbestand ueber 10k gesichtet.

**Methodik-Lehre:** Die Zahlen fuer careteq.co/Tryggid-SE (20.068 Reach,
+16.101 in 7 Tagen) stimmen exakt mit Welle 53 ueberein, weil beide Wellen
am selben Tag liefen. Eine B1-Rotation sollte nicht am selben Tag wie die
vorherige laufen, sonst misst sie keine Veraenderung. Der naechste Refresh
dieser 8 Maerkte ist erst ab 15.12.2026 sinnvoll (Watchlist-Termin aus
Welle 53).

**Tryggid-Update:** hat am 09.12.2026 genau 1 Bild-Ad ueber 10.000, scheitert
damit weiterhin an der 3-Bild-Ads-Regel. Am 15.12. pruefen, ob weitere
Bild-Ads dazugekommen sind.

**Neue Brands fuer die Nein-Liste (IT):** Velociety (Mode/Spielzeug,
velocietyofficial.com/spiderheroes.com) und Organic Ceutical (Haarpflege,
organic-ceutical.it), siehe gezeigt.md.

Fazit: nach jetzt 4 Geo-Rotationen der grossen Maerkte, 4 Rotationen der
kleinen Maerkte, 9 Supplement-Nischen-Sweeps, einem nischenfreien B3-Sweep
und einem Gadgets-Refresh ist das Funnelish-Inventar EU-weit durchgehend
erschoepft. Weitere B1-Rotationen lohnen erst mit zeitlichem Abstand
(fruehestens 15.12. bzw. 09.01.2027 je Marktgruppe).

### Welle 70 (09.12.2026): Nischen-Sweep Pigmentflecken/Altersflecken EU-weit

Diese Nische tauchte in mehreren frueheren Wellen als Nebenfund mit
mehreren Betreibern auf, war aber noch nie als eigener Schwerpunkt
durchsucht. Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK, UK/IE) und Teil 2 (IT, ES,
FI), beide 0 Kandidaten.

**Ergebnis: Die Nische liegt EU-weit seit dem 10.09.2026 still.** Jeder
Betreiber mit Bild-Ads ueber 10.000 ist inaktiv, keiner startete innerhalb
eines erlaubten Fensters mit genug Bild-Ads. SkinErase (NL, revitasana.com)
ist die einzige Ad mit Start im B3-Fenster (16.12.2025), scheitert aber mit
nur 1 Bild-Ad an der 3-Bild-Ads-Regel.

**Watchlist-Kandidat SteelWeg (Warzen+Altersflecken, Dedupe-Verdacht zu
DermFrost/SkinSwift):** frisch angelaufen in ES (vitalia-lab.com/steelweg,
11 aktive Ads, staerkste 3.872) und BE (shoptuca.com/SteelWeg). Am
15.12.2026 pruefen, ob die ES-Bild-Ads ueber 10.000 wachsen.

**Netzwerk-Hypothesen (nicht abschliessend belegt):**
- Evendra(TM) laeuft ueber mindestens 3 Betreiber mit gleicher Pfadform
  `/evendra/adv`: vitalexperte.com (DE), luvra.it.com (FR, castalux-
  Verbund), bodynity.com/Evendra-SW (SE). Geteilte SKUs, kein belegter
  gemeinsamer Betreiber.
- Spotelle (luminlife.nl, NL) und Pletera (hverdagskomfort.dk, DK)
  vermutlich dasselbe Produkt, gleiche Claims ("72 Stunden", Gaenseblue-
  menextrakt).
- SkinErase/revitasana.com: Page "Johnnie Keller" angelegt 24.10.2025 um
  10:34:25, exakt die Page-Fabrik-Signatur des orviene-Netzes aus Welle 66.
  Hypothese: revitasana.com gehoert zum orviene-Netz.

**Methodik-Lehre:** Generische Keywords ("Flecken", "taches", "manchas",
"macchie") ziehen Selbstbraeuner, Foundation und Reiniger mit. Treffsicherer
sind Wortgruppen wie "Altersflecken", "donkere vlekken", "mörka fläckar",
"manchas de la edad". Fuer ES ist "manchas" allein unbrauchbar.

Damit sind jetzt neben den 9 Supplement-Subnischen auch die erste Beauty-
Subnische (Pigmentflecken) dediziert durchsucht, ebenfalls erschoepft.

### Welle 71 (09.12.2026): Nischen-Sweep Cellulite/Koerperstraffung EU-weit

Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK, UK/IE) und Teil 2 (IT, ES, FI), beide
0 Kandidaten. Der Nachfrage-Hinweis aus Welle 64 (Liftara 223.227 euReach)
war ein Dauerlaeufer-Signal, kein frischer Bestand: die Nische liegt EU-
weit seit dem 10.09.2026 praktisch still, genau wie Pigmentflecken in
Welle 70.

**Grosse Dedupe-Aufklaerung: Oceaura laeuft ueber mindestens 9 Betreiber**
("Santorini/57 Jahre, von Lotion auf Oel gewechselt"-Koerperoel): trymori.com
(MoriLift), secure.selure.de (Glow Remedy Oil), revuxa.com (RevitaFirm),
ellanza.com, tryhelseva.com (Velvaerelift), discount.nervena.com,
eirevita.com/eloirahealth.com, virtuousbeauty.net, try.evolve-paris.fr
(Firmea). Alles mit dieser Hook ist Oceaura-Dedupe, hoechstens Ad-Pool-
Material fuer das bestehende J9-Produkt (Funnel Sheet FRCA Z.60, Success
Z.68).

**Weitere Netzwerk-Hypothesen:**
- "Lifting Body Oil"-Vorlage mit Kaufe-X-erhalte-X-Aktion: trymori.com (NL),
  gleane.de, gleane.se. Vermutlich derselbe Betreiber wie MoriLift.
- Velmora (lushid.com, SE) teilt die Hook "VI SOGER/SOKER KVINDER OVER 40,
  slap/krepet hud" mit skandilivsstil.dk/Liftara. Hypothese: Velmora ist
  Liftara/Liftala unter anderem Namen.
- FirmGlow-Netz erweitert um luscira.com/firmglow-se (Page "Sofie
  Johansson", angelegt 04.10.2025) und velunayas.com/fi/firmglow (Page
  "Eline Andersson"). Bekannt waren schon heliness.com, alluria, azeluna.
- Hehkulift (FI) laeuft ueber ainowellness.com und trymedora.com, beide
  Page "Noora Niemi". ainowellness.com ist neu als Schwesterdomain im
  Lumevia-Netz.
- SenoForma MD/Glutei Lift (IT, Dott.ssa-Persona-Netz): elisaferrara.com,
  magdaborrelli.com, esteticamonteleone.com, slimpharmacosmetics.com. Echte
  Nachfrage fuer Po- und Brust-Straffung (Glutei Lift 280.165 euReach als
  Bild-Ad), aber immer ausserhalb jedes Fensters. Watchlist fuer naechsten
  Saisonlauf.

Fazit: zwei Beauty-Subnischen (Pigmentflecken, Cellulite/Koerperstraffung)
jetzt dediziert durchsucht, beide erschoepft, aber beide haben wertvolle
Netzwerk-Aufklaerung fuer den bestehenden Ad-Pool geliefert (Oceaura-9-fach-
Netz, Liftara/Velmora-Hypothese).

### Welle 72 (09.12.2026): Netzwerk-Mining Dott.ssa-Persona-Netz IT komplett

**0 neue Kandidaten.** Das komplette Netz (elisaferrara.com, magdaborrelli.com,
esteticamonteleone.com, slimpharmacosmetics.com, nutrizionistabianchini.com,
jessicabaroni.com) ist seit dem 30.10.2026 vollstaendig abgeschaltet: 0 Ads
mit lastSeen in den letzten 14 Tagen, 0 Ads im B3-Fenster, keine Persona-
Page hat noch eine aktive Ad. Alle 6 geprueften Funnel-Pfade sind nicht
erreichbar (SSL-Fehler oder Proxy 502).

Produkte im Netz: SenoForma MD (Bruststraffung, bis 786.749 euReach als
Bild-Ad, Mai-Welle 2026), Glutei Lift (Po-Straffung, 280.165, nur 2
Bild-Ads also ohnehin unter der 3er-Schwelle), Ambra d'Oliva (Hautserum,
bis 953.579), Afghano (Parfum, keine Painpoint-Nische), Notturna/SnellaMed
(Abnehm-Supplements, laut Welle 58 bereits tot). Alle Starts zwischen
Februar und Mai 2026, ausserhalb jedes erlaubten Fensters.

**Neue Schwesterdomains:** vittoriarossetti.com (2024er Vorlaeufer des
Brust-Serums, seit 2024 tot) und gleane.de/senoforma (deutscher Ableger,
Verbindung zum gleane/trymori-Netz aus Welle 71, Hypothese: geteilte SKUs
zwischen dem IT-Dott.ssa-Netz und dem gleane/trymori-Netz).

Watchlist-Hinweis: Nur dann neu pruefen, wenn eine der bekannten Persona-
Pages wieder eine aktive Ad zeigt (Kontrollabfrage: Page-Name plus
`ads >= 1`). Das Netz liefert aktuell keine Grundlage fuer eine
Wiedervorlage mit festem Termin.

### Welle 73 (09.12.2026): Nischen-Sweep Dehnungsstreifen/Narben EU-weit

Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK, UK/IE) und Teil 2 (IT, ES, FI), beide
0 Kandidaten. Dritte Beauty-Subnische ohne frischen Bestand, gleiches Bild
wie Pigmentflecken (Welle 70) und Cellulite (Welle 71): jeder echte
Nischen-Funnel mit Reach ueber 10.000 ist inaktiv, keiner startete im
B3-Fenster.

**Produkt "Acne Scar Repair Stick" laeuft ueber mindestens 3 Betreiber:**
lumidam-beauty.com (DE), dermatoliskavalet.com (SE), ohanabloom.com
("Cicaline", EU-weit englisch). Alle inaktiv, aber falls die Nische
anzieht sind sofort 3 Betreiber bekannt.

**qartel.co betreibt einen mehrsprachigen Dehnungsstreifen-Serum-Funnel**
(/fi/, /de/, /dk/, /se/ stretch-mark-scar-serum-article, Pages "EMS Therapy
Europe1"/"Edward Wilson"). Reiner 2023er Dauerlaeufer (Start Sept./Okt.
2023), inaktiv seit 03.09.2026, Laender-Tag vermutlich falsch (zeigt "US"
trotz deutschem/daenischem Text). Ergaenzt den HaemorFrei-Dedupe-Verdacht
Qartel aus gezeigt.md.

**Beobachtung Page "Dr. Ema Eriksson" (lumidam-beauty.com, 442862168905043):**
waermt sich gerade mit Engagement-Posts ohne Link auf (Hunde-Bilder, bis 15
aktive Kopien). Hypothese: sammelt Likes vor neuem Funnel-Start.
Wiedervorlage, falls dort bald echte Funnel-Ads mit Link auftauchen.

**Methodik-Lehre:** "Narben", "littekens", "cicatrices", "arpia" (FI) und
"ar" (DK) sind als alleinige Keywords unbrauchbar, sie ziehen fast nur
Warzen-Ads ("ohne Narben") bzw. das daenische Wort fuer "Jahr" mit.
Treffsicher sind zusammengesetzte Begriffe wie "Aknenarben",
"Schwangerschaftsstreifen", "raskausarvet", "smagliature", "estrías".

Damit sind jetzt drei Beauty-Subnischen (Pigmentflecken, Cellulite,
Dehnungsstreifen/Narben) dediziert durchsucht, alle erschoepft fuer die
aktuellen Fenster, aber alle mit nuetzlicher Netzwerk-Aufklaerung.

### Welle 74 (09.12.2026): Page-Gegenprobe v2, neu angelegte Pages mit aktiven Ads

Andere Methode als Welle 59 (die nach 7-Tage-Reach-Zuwachs sortierte).
Diesmal: Pages gesucht, die seit dem 25.09.2026 angelegt wurden und schon
mindestens 1 aktive Ad haben, EU-weit. **0 neue Kandidaten.** Der komplette
Bestand an Bild-Ads ueber 10.000 von solchen jungen Pages sind nur 6
Domains, alle schon bekannt, gesperrt oder Dachmarke (Rotafix, Maxorien,
EcoHeat/curalishealth, Psorelle/Gluena, Norveda, levenoras).

**Methodik-Fund, wichtig fuer kuenftige Wellen:** Das Ad-Feld `pageCreated`
in `search_ads` funktioniert deutlich besser als `search_pages` mit
Anlagedatum-Filter. Die Page-Suche findet nur Pages, deren Technik schon
auf Page-Ebene als Funnelish markiert ist, bei jungen Pages fehlt das oft
(z.B. 0 Treffer fuer SE). Die Ad-Suche prueft Funnelish auf der Ziel-
Website der Ad und bringt den kompletten Bestand in einem Aufruf. Festes
Rezept fuer einen "Jungpage-Sweep": `pageCreated after <Datum>` +
`technology funnelish` + Bildformat + `reach >= 10000`.

**Neuer Betreiber in erlaubter Nische, aber kein Markt fuer uns:** Ayazure
Vital (Page 1401558906382331, ayazure-vital.ch) faehrt Flussklar
(Wassereinlagerungen, bereits auf der Watchlist) und Erecano (Potenz,
gesperrt), aber nur in CH mit euReach null. Watchlist-Update: am 15.12.2026
pruefen, ob Flussklar auch in DE/AT mit EU-Reach startet.

**Norveda-Page-Fabrik:** am 08.10.2026 um 22:11 Uhr wurden 4 Pages (Mann
Gesundheit, Bernd Kuehn, Gesund ab 40, Ralf Behrens) innerhalb von 23
Sekunden angelegt, alle fuer norveda.shop (Potenz, gesperrt). Weitere
Fabrik-Signatur fuer kuenftiges Wiedererkennen.

**Fazit der Hypothese:** neue Funnelish-Pages aus Okt./Nov. 2026 sind EU-
weit fast nur Ableger bekannter Netze, Dachmarken oder gesperrte Nischen.
Kein unbekannter neuer Betreiber in erlaubter Nische und EU-Markt
gefunden.

### Welle 75 (09.12.2026): Nischen-Sweep Haarausfall/Haarwuchs EU-weit

Vierte Beauty-Subnische. Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK, UK/IE) und
Teil 2 (IT, ES, FI), beide **0 Kandidaten**. Gleiches Bild wie die drei
vorherigen Beauty-Subnischen: ausserhalb von Brands liegt die Nische EU-
weit seit ca. 10.09.2026 still.

**Watchlist-Kandidat beaulxy.com/uk/Man (GB, Scalp-Shampoo Maenner):**
Page "Angela Cooper", angelegt 19.09.2026, mindestens 10 Bild-Ads Ende
November 2026, aber nur GB mit euReach null. Funnel lebt (BEAULXY(TM),
163 Funnelish-Treffer). Am 15.12.2026 pruefen, ob der Betreiber in IE oder
EU mit messbarem Reach startet.

**Netzwerk-Hypothesen:**
- "Gesundheits Kompass"-Vorlage mit identischer Hook ("90% berichten von
  sichtbarem Erfolg") auf 4 Fronten: trywelza.de, gesundheitskompass24.de
  (DE), degezondheidgids.nl, zelfzorgmagazine.nl (NL). Alle Pages ueber
  7.700 Likes (Brand-Signal), alle inaktiv. Vermutlich ein Betreiber.
- beautydailyreviews.com (Page "Mature and Chic", seit 2015) ist vermutlich
  eine trybello-Front: gleiche Pfadform `-a###-adv` und gleicher
  Menopause-Haar-Angle wie start.trybello.com.
- Depura (IT) laeuft auch ueber eine dritte, bisher unbekannte Domain:
  capelliescienza.com/pre (763.754 euReach als Video, inaktiv seit
  10.09.2026). Bleibt NEIN (Brand-Signale unveraendert).
- Folixan (IT) laeuft ueber 2 Persona-Pages ("Dott.ssa Chiara Liguori" und
  "Dott.ssa Silvia Locatelli"), beide am 12.05.2025 im Abstand von 2,5
  Stunden angelegt. Hinweis auf denselben Betreiber, kein Beweis.
- sunuris HairRevive bleibt der einzige grosse Haar-Bild-Pool
  (DE/FR/SE, bis 130.666 euReach), aber Dauerlaeufer seit vor dem
  B3-Fenster.

Damit sind jetzt vier Beauty-Subnischen (Pigmentflecken, Cellulite,
Dehnungsstreifen/Narben, Haarausfall) dediziert durchsucht, alle
erschoepft fuer die aktuellen Fenster.

### Welle 76 (09.12.2026): Nischen-Sweep Zahnweiss/Zahnpflege EU-weit

Fuenfte Beauty-Subnische. Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK, UK/IE) und
Teil 2 (IT, ES, FI), beide **0 Kandidaten**. Die Nische "Zahn" ist im
Bestand fast ausschliesslich Zahnfleischrueckgang, Prothesenhaftung und
Zahnblende (Microvia-Dedupe-Familie), kaum echtes Bleaching.

**Konkretes Beispiel fuer die offene Bedingung-3-Methodikfrage: Dentora
(elyma.de/oravive).** 3 Bild-Ads ueber 10.000 im B3-Fenster (16.12., 04.11.,
13.11.2025), aber die aelteste Ad des Produkts ist vom 19.10.2025, also 12
Tage vor dem Fenster. Nach strenger Lesart NEIN, waere aber TESTEN/UNKLAR
wenn Jeannine B3 pro Ad statt pro Produkt entscheidet. Diese Frage steht
bereits seit Welle 57 offen, hier der naechste konkrete Beleg dafuer.

**Netzwerk-Erweiterungen:**
- elyma.de ist eine Soberra-Domain (faehrt auch das bestehende JA-Produkt
  Frimod). 4 weitere Bild-Ads fuer den Soberra-Ad-Pool notiert (bis 121.822
  euReach).
- GumEase laeuft ueber mindestens 3 Betreiber: bewegungsmeister.de (DE),
  kayafeel.com (FR), curavel.dk (SE), dieselbe "WARNUNG: Dein Zahnarzt"-
  Copy auch bei vita-trends.com/gumtrophen und prodigyberlin.de/gumvital.
- Velodent/Zahnblende-Verbund (Welle 43) erweitert um lutanova.com und
  ultryxis.com (beide FI, nur Video).
- allurenia.com (SE) zeigt denselben 96.749-Byte-404-Fingerabdruck wie
  hildas-waren.de. Hypothese: gehoert zum glamova-Netz.
- ceravix.com/Polymira (ES) und eudala.com/Dentivra (FI) vermutlich
  dasselbe Produkt (wortgleiche Copy ueber Kieferknochen-Abbau).

Fuenf Beauty-Subnischen jetzt dediziert durchsucht (Pigmentflecken,
Cellulite, Dehnungsstreifen, Haarausfall, Zahnweiss), alle erschoepft.

**Pruefer-Ergebnis zu Dentora (09.12.2026): NEIN, aber nicht wegen B3.**
Hauptgrund war Dedupe: J9 hat die exakte Competitor-URL
elyma.de/oravive/artikel schon am 09.01.2026 als eigenen Funnel TandFix
(kizoora.com) nachgebaut, Funnel Sheet Tab NLBE Z.80. Der Sucher hatte
diesen Treffer nicht gefunden, weil er nur nach Produktnamen gesucht
hatte, nicht nach der Competitor-URL selbst. Die B3-Methodikfrage war
fuer diesen Fall also nicht entscheidend, bleibt aber weiter offen
(aelteste Ad produktweit 28.08.2025, vor dem Fenster; nach Pro-Ad-Lesart
waeren 8 statt 3 Bild-Ads im Fenster erfuellt gewesen).

**Neue Methodik-Regel ab sofort:** Vor jedem Dedupe-Check immer auch die
Competitor-URL selbst (nicht nur den Produktnamen) woertlich in allen
Funnel-Sheet-Tabs suchen. Ein Produkt kann unter wechselndem Namen
laufen (hier: Ad-Name "Dentora", Funnel-Name "Oravive", J9-eigener Name
"TandFix"), aber die URL bleibt gleich.

### Welle 77 (09.12.2026): Nischen-Sweep Wimpern-/Augenbrauenserum EU-weit

Sechste Beauty-Subnische. Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK, UK/IE) und
Teil 2 (IT, ES, FI, NO, PT, PL, EL, RO, CZ, HU), beide **0 Kandidaten**,
je Land einzeln abgefragt, `hasMore: false` ueberall, also vollstaendiger
Bestand.

Die Nische ist seit dem 10.09.2026 fast still. Der Funnelish-Bestand
besteht fast nur aus Mascara, Brauenstempeln und Magnetwimpern (Make-up
ohne Painpoint, Video, Sales-Page ohne Advertorial). Echte
Serum-Advertorials sind selten, alt oder unter 10k:
- **hellointima.com/5-meilleurs-serums-cils** (FR/BE), Millionen-Reach,
  aber alles Video und Dauerlaeufer seit 03/2025, Bild-Ads alle seit
  10.09.2026 inaktiv. Affiliate/Brand-Verdacht (Page "Hello Intima
  Magazine", betreibt auch nuvaskin.fr).
- **livunea.com/blushe (NL)**, neuer Kopierer der Reveline-Copy
  (reveline.fr, bereits NEIN/Brand), seit 25.11.2026, nur Video, 63
  Reach. Watchlist, falls Bild-Ads ueber 10k auftauchen.
- **lunavasa.com/vitavenzi.com/medvanna.com**, "DHT follicle blockade"-
  Angle (Hormon-Wimpernausfall ab 40), vermutlich vanna-Netz (seit
  10.09.2026 netzwerkweit still, siehe Welle 57). Alle unter 10k.

**Methodik-Lektionen:**
- Suchbegriffe wie "cils", "lashes", "Wimpern", "wimpers", "gene" (RO),
  "bryn" (NO) sind zu generisch und ziehen vor allem Mascara/Stempel.
  Treffsicher: "sérum cils", "lash serum", "Wimpernserum", "ciglia
  rade", "pestañas ralas", "ohuet ripset".
- GB-only-Ads haben euReach null, ein Reach-Filter ab 10k liefert fuer
  GB deshalb immer 0 Treffer. Fuer GB ohne Reach-Filter suchen und
  danach von Hand pruefen.

Sechs Beauty-Subnischen jetzt dediziert durchsucht (Pigmentflecken,
Cellulite, Dehnungsstreifen, Haarausfall, Zahnweiss, Wimpern/Brauen),
alle erschoepft fuer die aktuellen Fenster.

### Welle 78 (09.12.2026): Netzwerk-Mining von vier offenen Spuren, 0 Kandidaten

GumEase-Netz, allurenia/ceravix-Fingerabdruck-Hypothese, Polymira/
Dentivra-Hypothese und hellointima/livunea-Reveling-Klon aus Welle 76/77
erneut geprueft. Keine der vier Spuren hat eine aktive Bild-Ad ueber
10.000 euReach mit lebendem Funnel.

**Korrektur einer frueheren Hypothese, wichtig fuer alle kuenftigen
Laeufe:** Der "96.749-Byte-404-Fingerabdruck" (zuletzt in Welle 76,
SleepPulse-Grenzfall, hildas-waren.de u.a.) ist **kein Netzwerk-Merkmal**,
sondern die generische Funnelish-Standard-404-Seite. Welle 78 hat
MD5-Gleichheit (`eb0bcadcf1b19e390c86f0f46970c280`) ueber sieben Domains
aus fuenf verschiedenen, unabhaengigen Netzwerken gemessen (allurenia,
hildas-waren, eudala, kayafeel, prodigyberlin, spreach). Dasselbe gilt
fuer die 180.262-Byte-Parkseite der Domainwurzel. **Jede fruehere und
kuenftige Dedupe-/Netzwerk-Zuordnung, die sich allein auf diese Byte-
Groesse stuetzt, ist nicht belegt** und braucht einen anderen Beleg
(gleiche Page, gleiche Copy, gleiches SKU-Set).

**Spur 1, GumEase:** netzwerkweit seit 10./11.09.2026 still, aelteste Ad
07.01.2025, Bild-Ads vor November 2025. Mehrere unabhaengige Betreiber
(bewegungsmeister.de, kayafeel.com, curavel.dk, vita-trends.com,
prodigyberlin.de, spreach.de, viveluxe.fr), keine gemeinsame Page
gefunden. Dedupe: Zahnfleisch-Nische schon mehrfach belegt (NLBE Z.16
gumprotect, Z.183 Dentavie, Research-Team Z.314 GumRestore).

**Spur 2, allurenia/ceravix:** Fingerabdruck-Hypothese widerlegt (siehe
oben). allurenia.com bleibt trotzdem NEIN (Teil des prodigyberlin/mira-
andersson-Netzes, alle Ads inaktiv seit 05.08.2026). ceravix.com/Polymira
lebt (200), aber keine Bild-Ad ueber 1.784, nur Videos ueber 10k.

**Spur 3, Polymira = Dentivra: bestaetigt dasselbe Produkt**
(Prothesen-Unterfuetterung, Copy wortgleich IT/FI/NL uebersetzt, dritter
Betreiber beter-leven.com dazugefunden). Research-Team Z.303 bereits
"No". Gehoert zur Microvia/DentuLock/Protara-Dedupe-Familie (Produktfunde
Z.18). Endgueltig als Dedupe fuehren, nicht mehr als Lead melden.

**Spur 4, hellointima/livunea: hellointima.com ist Front der Marke
Nuvaskin** (nuvaskin.co, Shopify-Produktseite, "2x Victoires de la
Beauté", Trustpilot 3000+ Bewertungen). Endgueltig NEIN. livunea.com/
blushe weiterhin nur 3 Videos unter 100 Reach, Test nach einem Tag
gestoppt, von der Watchlist streichen.

**Nebenbefund:** prodigyberlin.de (PureBreathe/SnoreFree) war zwischen
26.11. und 07.12.2026 kurz wieder aktiv (staerkste Bild-Ad nur 3.627),
am 09.12.2026 wieder bei 0 aktiven Ads. Das Netz schaltet in Wellen,
nicht endgueltig ab. Bei kuenftigen Checks dieses Netzes immer das
aktuelle Tagesdatum pruefen, nicht den letzten dokumentierten Stand
uebernehmen.

**livunea.com/volumizer, Nebenfund ohne Meldung:** neue Ad-Welle seit
26.11.2026 bewirbt eine Volumen-Buerste (Dedupe Silkara/FrizzVrij,
Funnel Sheet NLBE Z.143), aber der verlinkte Funnel zeigt weiterhin das
alte Nagelpilz-Advertorial (gesperrte Nische). Ad und Funnel passen
nicht zusammen, nur 1 Bild-Ad ueber 10k (25.683). Nur als moeglicher
Ad-Pool fuer FrizzVrij interessant, kein neues Produkt.

### Welle 79 (09.12.2026): Nischen-Sweep Augenringe/dunkle Schatten EU-weit

Siebte Beauty-Subnische. Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK, UK/IE) und
Teil 2 (IT, ES, FI, NO, PT, PL, EL, RO, CZ, HU), beide **0 Kandidaten**,
je Land einzeln, vollstaendiger Bestand (hasMore false bzw. Rest ohne
Nischenbezug). Die Nische ist wie Wimpern/Brauen seit dem 10.09.2026
praktisch tot, was noch laeuft ist Brand (Morge, DefyAge, Nordic Tallow,
hellointima/Nuvaskin).

**FreshGaze-Netzwerk bestaetigt und erweitert** (Traenensaecke/Augenringe,
bereits dokumentiert): gleicher Pfad /freshgaze/adv-34 und gleiche Copy
auf linda-leben.com, larana-life.com, elanora-trends.com,
hildas-waren.de und vitalicht.com. Im B3-Fenster 3 dco-Ads ueber 10k auf
hildas-waren.de (108.208 am 27.11., 57.501 am 08.11., 18.065 am
12.12.2025), aber aelteste Ad des Produkts bereits 07.10.2025 (54.311,
linda-leben.de), also vor dem Fenster. Nach strenger Lesart Dauerlaeufer,
nach pro-Ad-Lesart waere B3 erfuellt. Alles seit 10.09.2026 inaktiv.
Diese Zuordnung steht ueber gleichen Pfad und gleiche Copy, nicht ueber
die inzwischen widerlegte 404-Byte-Signatur (siehe Welle 78).

**Weitere Grenzfaelle, alle Dauerlaeufer vor dem Fenster oder unter 10k,
alle inaktiv seit 10.09.2026:** clevyva.com/puff (FR, aelteste Ad
21.10.2025), GlödBlick (halsiva.com, SE, 22.10.2025), eudala.com/Veloura
(FI, Sommer 2026, Mehrprodukt-Betreiber neben Dentivra),
hemlyx.com/Celyn (FI, seit 2024).

Sieben Beauty-Subnischen jetzt dediziert durchsucht (Pigmentflecken,
Cellulite, Dehnungsstreifen, Haarausfall, Zahnweiss, Wimpern/Brauen,
Augenringe), alle erschoepft fuer die aktuellen Fenster.

### Welle 80 (09.12.2026): Gadgets-Subnische Rotlicht/Infrarot-Therapiegeraete EU-weit

Erste dedizierte Gadgets-Subnische (parallel zur Beauty-Aufteilung).
Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK, UK/IE) und Teil 2 (IT, ES, FI, NO,
PT, PL, EL, RO, CZ, HU), beide **0 Kandidaten**, je Land einzeln,
vollstaendiger Bestand. Die Nische ist in allen 20 Maerkten leer: 0
frische Bild-Ads ueber 10k, der gesamte frische Funnelish-Bestand zu
Rotlicht/Infrarot-Keywords (Rezept "created within 28 Tage") sind nur
19 Websites, keine davon mit einer Bild-Ad ueber 10k.

**Dedupe-Hinweis statt Kandidat:** Cervaris/NiskaVire (unser eigenes
Produkt, Produktfunde Z.4) hat in DK eine frische Konkurrenz-Ad
gefunden (orviene.com/cervaris-dk, Start 28.11.2026, 13.191 euReach).
Kein neuer Kandidat, aber Material fuer einen `/ads-suchen`-Lauf.

**Tote Betreiber bestaetigt:** medinityrelief.com und acoryn.com
antworten nicht mehr (curl 000), salter-store.com gibt HTTP 402
(geschlossener Shop). zenicx.com/NL-infrabeam/artikel gibt jetzt 404.
InfraBeam™ bleibt Dauerlaeufer seit 24.06.2025, also vor dem B3-Fenster.
HealRay (try-healray.com/healray.de, 331 aktive Ads, eigene Domain nach
Produktnamen) als Brand-Verdacht notiert, noch nicht abschliessend
geprueft.

Fazit: Rotlicht/Infrarot ist aktuell keine ergiebige Gadgets-Subnische.
Eine Wiederholung lohnt erst nach einigen Wochen neuer Inventar-
Akkumulation, nicht als naechster Schritt.

### Welle 81 (09.12.2026): Gadgets-Subnische EMS-Muskelstimulation EU-weit

Zweite dedizierte Gadgets-Subnische. Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK,
UK/IE) und Teil 2 (IT, ES, FI, NO, PT, PL, EL, RO, CZ, HU), beide
**0 Kandidaten**, je Land einzeln, mehrere Gegenproben (Sprache statt
Land, Frischelauf ohne Reach-Grenze, Pfadsuche `link contains`), alle
`hasMore: false`. EMS ist wie Rotlicht (Welle 80) aktuell leer: ausserhalb
der Dachmarke ReliveX und der schon bekannten Nackengeraete-Familie
(ReliVia/CerviPulse/Cervilux/Nexiva/Nexora/NeuroNeck) gibt es keine
aktive Bild-Ad ueber 10k.

**Neuer Dedupe-Beleg:** Nexora (kamillu.com, IE) und Nexiva (hombela.com,
SE) tragen wortgleiche Copy ("ambulance"-Angle), gehoeren zur selben
Geraetefamilie wie ReliVia/CerviPulse/NeuroNeck. Beleg ist die Copy,
nicht die (laut Welle 78 widerlegte) 404-Byte-Signatur.

**Watchlist:** Relix™ Nackenstuetze (dolvaira.com, NL/BE), Start
04.12.2026, noch nur 43 Reach. Nachmessen um den 15.12.2026.

**CoreAktiv/AbsActief EMS-Bauchguertel** (softnordic.eu FI/NO,
zynvora-shop.com FI), Saison-Launch Ende November 2025, aber nur Video
bis 25.342, staerkste Bild-Ad nur 4.230. Lohnt nur bei Relaunch mit
Bild-Ads.

Fazit: EMS ist wie Rotlicht aktuell keine ergiebige Gadgets-Subnische.
Beide Gadgets-Sweeps (Welle 80, 81) zeigen dasselbe Muster wie die
Beauty-Subnischen: der Grossteil des Funnelish-Bestands ist seit
Fruehjahr/Sommer/10.09.2026 inaktiv, aktuell aktiv ist fast nur
Dachmarken-Material.

### Welle 82 (09.12.2026): Supplements-Subnische Leber/Entgiftung EU-weit

Zehnte Supplements-Subnische. Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK, UK/IE)
und Teil 2 (IT, ES, FI, NO, PT, PL, EL, RO, CZ, HU), beide
**0 Kandidaten**, je Land einzeln. Leber ist wie Rotlicht/EMS aktuell
leer: in keinem der 20 Maerkte liegt eine frische Bild-Ad ueber 10k im
Fenster.

**Zwei grosse Produktfamilien bestaetigt, beide Dedupe/Dauerlaeufer:**
- **Reinova/LiverShield**-Familie ("95% in 7 Tagen/1 uge"-Copy):
  hebratis.com/reinova, vitalaura.dk/livershield, amaliablog.com/led
  (GB). Aelteste Ad 23.10. bzw. 14.08.2025, vor dem B3-Fenster.
- **Livion/PureLiver**-Familie ("Alcohol, stress or heavy meals ... 3
  days"-Copy): glowyft.co, bodynity, eirevita (IE), valentique-shop,
  breathaze (NL). Bereits Research-Team Z.54 "No".
- **LiverBoost**-Familie (NAFLD/Fettleber-Copy): prodigyberlin.de,
  prodigy-stockholm, nervena.com, pharmaxtra.com, philoora.com,
  london-vitality, allyourvitals, dublin-vitals.com. Dauerlaeufer seit
  06.09.2025, Netz seit 30.11./08.12.2026 abgeschaltet.

**Watchlist:** balensa.co (DE), neuer Leber-Listicle seit 30.11.2026,
2 Pages, ueber 65 aktive Unique Ads, aber bisher nur Video unter 10k.
Resurgen (ES, tryvitaflex.com), schwach, 3.555 Reach. Beide in 1 bis 2
Wochen erneut pruefen.

Zehn Supplements-Subnischen jetzt dediziert durchsucht (Gelenke/Knie/
Ruecken, Haar/Nagel/Haut, Augen/Sehkraft, Schlaf, Gewichtsmanagement,
Verdauung/Darm, Energie/Fokus, Immunsystem, Nervensystem/Stress, Leber/
Entgiftung), alle erschoepft fuer die aktuellen Fenster.

### Welle 83 (09.12.2026): Gadgets-Subnische Fusspflege-Geraete EU-weit

Dritte dedizierte Gadgets-Subnische. Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK,
UK/IE) und Teil 2 (IT, ES, FI, NO, PT, PL, EL, RO, CZ, HU), beide
**0 Kandidaten**, je Land einzeln. Fusspilz-Laser/-Geraete wurden gar
nicht gesucht, da Fusspilz unter die Nagelpilz-Sperre (Abschnitt 19,
"alles Verwandte") faellt. Elektrische Hornhautentferner lieferten in
keinem der 20 Maerkte auch nur eine inaktive Funnelish-Ad. Hallux-
Valgus-Geraete laufen nur bei Brands (ortolex.com, treatmedy.com,
koprez.com).

**Neue Betreiber fuer die ZehenFit-Kopie-Familie gefunden** (bereits
NEIN, Dedupe): plutovisa.com (SE, als tform), evolve-paris.fr/orthotoe
(FR). Beide Start Januar 2026, inaktiv.

**Neuer CH-Betreiber ayazure-vital.ch** (Valgora, Kinesio-Tape statt
Geraet, 83 aktive Ads seit 07.11.2026, euReach null weil CH-only).
Ayazure Vital stand schon auf der Watchlist fuer eine andere Nische
(Flussklar, 15.12.2026 pruefen), jetzt auch als Fusspflege-Betreiber
bekannt.

Gadgets-Subnischen jetzt dediziert durchsucht: Rotlicht/Infrarot (Welle
80), EMS (Welle 81), Fusspflege-Geraete (Welle 83), alle erschoepft fuer
die aktuellen Fenster.

### Welle 84 (09.12.2026): Beauty-Subnische Lippenvolumen/Lip-Plumper EU-weit

Achte Beauty-Subnische. Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK, UK/IE) und
Teil 2 (IT, ES, FI, NO, PT, PL, EL, RO, CZ, HU), beide **0 Kandidaten**,
je Land einzeln. Die Nische ist wie die vorigen seit etwa 10.09.2026
praktisch still, aktiv laeuft nur Brand-Material (mellow NOIR, reveline,
try-glamory, fenvio, DefyAge).

**Plumpify™-Familie vollstaendig kartiert** (mindestens 5 Betreiber):
kylariblog.com/lip-de, nourifine.com/Plumpify, sunvanna.nl, murato.store/
LipLift, fleuvia.com/lip_aura, fioreluxe.com, astridpedersen.com/
plumpify-ww, aromaevasion.com (als Elycura™). Gemeinsame Copy ("7 von
100 ... Botox-Effekt") und teils gemeinsamer Pfad /product/1qyP4x/.
Aelteste Ad 05.03.2025, also Dauerlaeufer vor dem B3-Fenster, alle
inaktiv. Beleg ist die Copy, nicht die (laut Welle 78 widerlegte)
404-Byte-Signatur: nourifine.com/Plumpify/Adv gab 404 mit genau den
96.749 Byte, wurde aber korrekt NICHT als Netzwerk-Beleg verwendet.

**Grenzfall:** bewegungsmeister.de/GumEase13 (Lip-Gloss im GumEase-Netz),
formal im B3-Fenster (Start 03.11.2025), aber nur 1 Bild-Ad ueber 10k
statt 3.

**Watchlist:** Norelle™ (nativa-glow.com, NL/BE), Start 04.12.2026, noch
nur Video/41 Reach, Shark-Tank-Angle (Abmahnrisiko beachten). Nachmessen
um den 16.12.2026.

Acht Beauty-Subnischen jetzt dediziert durchsucht (Pigmentflecken,
Cellulite, Dehnungsstreifen, Haarausfall, Zahnweiss, Wimpern/Brauen,
Augenringe, Lippenvolumen), alle erschoepft fuer die aktuellen Fenster.

### Welle 85 (09.12.2026): Gadgets-Subnische Haltungstrainer/Rueckenstuetze EU-weit

Vierte dedizierte Gadgets-Subnische. Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK,
UK/IE) und Teil 2 (IT, ES, FI, NO, PT, PL, EL, RO, CZ, HU), beide
**0 Kandidaten**, je Land einzeln. Sprachuebergreifende Gegenprobe
(6 Sprachen, lastSeen 14 Tage) ergab 0 Treffer: seit 14 Tagen laeuft
keine einzige Funnelish-Ad zu Haltungskorrektoren mehr. Elektronische
Haltungstrainer mit Vibrationsalarm gibt es im Funnelish-Bestand
praktisch gar nicht, nur Textil-/Shopify-Produktseiten (orthotal,
postur-tech, DayEase), alle Video und inaktiv seit 2024/2025.

Vierte Gadgets-Subnische in Folge leer (nach Rotlicht, EMS, Fusspflege).
Gadgets sind als Kategorie im Funnelish-Bestand derzeit deutlich
schwaecher besetzt als Beauty/Supplements. Weitere Gadgets-Subnischen
erst nach neuem Inventar sinnvoll, nicht als naechster Schritt.

**Nebenbefund:** gesundheit-ratgeber.info/rueckenschmerzen (DE),
373.691 euReach, Start 10.11.2025, reines Ruecken-Advertorial ohne
Geraet, nicht dieser Subnische zugeordnet. Falls eine Ruecken-
schmerzen-ohne-Geraet-Welle sinnvoll erscheint, als Ausgangspunkt
notiert.

### Welle 86 (09.12.2026): Supplements-Subnische Hormonbalance/Wechseljahre EU-weit

Elfte Supplements-Subnische. Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK, UK/IE)
und Teil 2 (IT, ES, FI, NO, PT, PL, EL, RO, CZ, HU), beide
**0 Kandidaten**, je Land einzeln. Die Nische laeuft aktuell fast nur
ueber grosse englischsprachige EU-weite Brands (GroundingWell, allfemme,
Bloomin, Trybello, Olavita), meist Video, lokale Funnelish-Funnel sind
seit Sommer/Herbst 2026 aus.

**Wichtiger Dedupe-Fund: VitalRing/HarmoRing (Magnetring gegen
Wechseljahresbeschwerden, bewegungsmeister.de/prodigyberlin.de) hat J9
bereits selbst lokalisiert.** Drive-Suche fand "vitalring16 Ad 1/3.png"
vom 30.10.2025 mit NL-Copy "VitaalBalans ... overgang" (Ordner
1oxmnPkPIWP9ZpDrnJWoDDm4hUddJPez2, Owner jmomamos21). Kein neuer
Kandidat, schon im Bestand. Produkt selbst waere ohnehin Dauerlaeufer
(aelteste Ad 06.06.2025) und seit 10.09.2026 inaktiv.

**ThyroWell/HormoneFlow** (Schilddruese/Hormon-Erschoepfung, glamova-
shop.com, thebioedge.co): nur 1 Bild-Ad ueber 10k statt 3, Dauerlaeufer.

Elf Supplements-Subnischen jetzt dediziert durchsucht (Gelenke/Knie/
Ruecken, Haar/Nagel/Haut, Augen/Sehkraft, Schlaf, Gewichtsmanagement,
Verdauung/Darm, Energie/Fokus, Immunsystem, Nervensystem/Stress, Leber/
Entgiftung, Hormonbalance/Wechseljahre), alle erschoepft fuer die
aktuellen Fenster.

### Welle 87 (09.12.2026): dritte Page-Gegenprobe, Methodenwechsel, 0 Kandidaten

Nach 23 erschoepften Subnischen-Sweeps (8 Beauty, 11 Supplements, 4
Gadgets) Methodenwechsel zurueck zur Page-Gegenprobe (nach Welle 59,
74), diesmal mit Fokus auf Pages, die in den letzten 21-28 Tagen
angelegt wurden. Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK, UK/IE) und Teil 2
(IT, ES, FI, NO, PT, PL, EL, RO, CZ, HU), beide **0 Kandidaten**.

**Wichtige methodische Entdeckung, von beiden Teilen unabhaengig
bestaetigt:** Das Funnelish-Tag wird bei AfterLib erst mit einer
Verzoegerung von ca. 3-4 Wochen nach Page-Anlage vergeben. Am 09.12.2026
war die juengste funnelish-getaggte Page EU-weit vom 08.11.2026
(trysuprememale.com, US, Potenz, gesperrt). Fuer Pages ab dem 11.11.2026
gab es ueberall 0 Treffer mit `pageCreated after` + `technology
funnelish`, obwohl `pageCreated` ohne Technologiefilter juengere Pages
durchaus zeigt (bis 09.12.2026). **Konsequenz: das Welle-74-Jungpage-
Rezept kann strukturell nur Pages finden, die mindestens 3-4 Wochen alt
sind. Eine Wiederholung lohnt erst in 1-2 Wochen**, wenn die Pages vom
10.-18.11.2026 vermutlich getaggt sind.

Eine Gegenprobe ohne Funnelish-Filter (nur `pageCreated` + Bildformat +
Reach) fand zwar juengere Betreiber, aber durchweg Shopify-Produktseiten
ohne Advertorial (lindracare.com Kompressionssocken, vusilia.de/Knovita
Knoblauch, gesperrte Nische Potenz/Prostata ueber 4 Pages) oder
gesperrte/Haustier-/Mode-Nischen. Kein Treffer erfuellt Abschnitt 6b
(Funnelish-Technik erforderlich).

**Watchlist:** Biovantex (biovantex.com, ES, Tinnitus, Shopify statt
Funnelish, nur Video), Evoraly Vision (evoralygroup.com, Lutein-
Supplement, Dachmarken-Verdacht, nur Video). Beide um den 16.12.2026
nachmessen.

### Welle 88 (09.12.2026): Subnische Mikrostrom-Gesichtsgeraete EU-weit

Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK, UK/IE) und Teil 2 (IT, ES, FI, NO,
PT, PL, EL, RO, CZ, HU), beide **0 Kandidaten**, je Land einzeln. Die
Subnische ist im Funnelish-Bestand praktisch leer: Treffer sind fast
nur Oele/Cremes/RF-Geraete, keine echten Mikrostrom-Geraete-Funnel im
Fenster.

**Einziger echter Treffer:** robertolabs.com (Roberto™ LED+Microcurrent),
Dauerlaeufer seit Jan/Maerz 2025, EU-weit bis 1,08 Mio. historischer
Reach, komplett inaktiv seit 09/2026, Brand-Verdacht (™-Name). Faellt
bei Relaunch unter Modus saison.

**Nebenfund fuer kuenftige DE-Welle:** trysynea.com/Glowpads Pro
(DE/AT/CH), Start 26.12.2025, 103.561 Bild-Ad, inaktiv seit 06.09.2026,
kein Funnelish belegt, Brand-Verdacht. Nicht geprueft, nur als Hinweis.

Fazit: Mikrostrom ist wie Rotlicht/EMS/Haltungstrainer aktuell leer.
Eine Wiederholung lohnt erst nach neuem Inventar (fruehestens Anfang
Januar 2027 wegen der Funnelish-Tag-Verzoegerung aus Welle 87).

### Welle 89 (09.12.2026): Nische Ruecken-ohne-Geraet EU-weit

Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK, UK/IE) und Teil 2 (IT, ES, FI, NO,
PT, PL, EL, RO, CZ, HU), beide **0 Kandidaten**, je Land einzeln.

**Korrektur zu Welle 85:** gesundheit-ratgeber.info/rueckenschmerzen ist
entgegen der Annahme aus Welle 85 KEINE reine Rueckenschmerzen-
Advertorial ohne Geraet. Die Seite verkaufte zuerst das Lendenkissen
NovaSpine Pro und verkauft heute, ueber die lebenden Pfade
/spinalstenose-it1 und /wirbel-s-kruemmung-it1 (Fake-Personas "Sabine
Jannsen", "Dr. Martin Brunner"), den "Vertevo 3-fach-Massager ™" fuer
179,99 Euro, ein Geraet mit Markenname weit ueber der Preisspanne. Die
urspruengliche Rueckenschmerzen-Ad-Serie (373.691/180.101/119.445/90.119
euReach, Start 08.-10.11.2025) und der zugehoerige Funnel sind seit
20.01.2026 tot (404). Urteil: NEIN, toter Funnel, Geraet, Marke.

In DE/AT/CH, NL/BE, FR, SE, DK, UK/IE liefen Ruecken- und Ischias-Funnel
bis Sept./Okt. 2026 kraeftig (akupressurmatte.de Dauerlaeufer bis 1,02
Mio., Healthfix/gesundheits-news.com NEIN als Dachmarke, ReliveX/Koprez/
GroundingWell Brands), sind aber fast alle Video, Geraet oder Marke und
seit Herbst 2026 abgeschaltet. In IT/ES/FI dasselbe Bild (orthotal/
drvitalex/vertaline, alle Video oder Geraet, inaktiv seit Okt. 2026). In
PT/PL/EL/RO/CZ/HU weiterhin kein eigener Funnelish-Bestand (bestaetigt
Welle 24-26).

**Nebenfund NerveBright-Netzwerk** (larana-life.com, sunuris.com,
glamova-shop, serenwell.com): staerkste Bild-Ads der ganzen Welle (FR bis
106.531, NL-Ischias-Advertorial 79.720), aber Dauerlaeufer seit
24.10.2025 (faellt durch Bedingung 3 strenger Lesart) und Copy nennt
teilweise "diabetische Neuropathie", beruehrt moeglicherweise die
Diabetes-Sperre aus Abschnitt 19. Nicht als Kandidat gewertet, nur
Hinweis.

**Nebenfund optimaldailyblog.com/seadv** (UK/IE, Golfer-Ruecken-
Advertorial, Bild, 35.643 euReach, Start 13.02.2026, lastSeen 09.12.2026,
GB/IE/NL): Start liegt ausserhalb von B1 und B3, daher kein Kandidat,
nur Hinweis auf ein grosses englisches Advertorial-Netzwerk
(OptimalDaily Blog, 212 aktive Unique-Ads).

**Watchlist:** Ruecken-Nische B1-Nachmessung am 30.12.2026 (Funnelish-
Tag-Verzoegerung aus Welle 87, Ende-November/Anfang-Dezember-Starts
koennten erst dann sichtbar werden).

Fazit: Ruecken-ohne-Geraet ist EU-weit aktuell leer, Rueckenwinkel laufen
nur noch als Geraet/Gurtel (inaktiv) oder als Nervenschmerz/Neuropathie
(NerveBright, Diabetes-Naehe).

### Welle 90 (09.12.2026): Subnische Schwitzen/Hyperhidrose EU-weit

Erste Bearbeitung dieser Nische ueberhaupt (vorher kein Treffer im
gesamten Wissensbestand). Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK, UK/IE)
und Teil 2 (IT, ES, FI, NO, PT, PL, EL, RO, CZ, HU), beide **0
Kandidaten**, je Land einzeln.

**Wichtigster Methodenbefund:** breite Schwitz-Keywords (schwitzen,
zweten, svettas, sudore) ziehen in jeder Sprache fast nur Klimageraete
und Wechseljahre/Hitzewallungen-Copy. Erst enge Fachbegriffe
(Hyperhidrose, Achsel-/Hand-/Fussschweiss, Antitranspirant,
Iontophorese, mains moites, sweaty palms) zeigen den wahren, sehr
kleinen Bestand.

**Einziger echter Hyperhidrose-Funnel EU-weit:** SweatFree
(hildals-waren.de/sweatfree/adv, DE, Page "Dr. Krämer Lungenpraxis"),
aber staerkste Ad nur 2.061 euReach, Video/DCO, Start 29.10.2025,
inaktiv seit 10.09.2026, 0 aktive Kopien. Scheitert klar am Reach.

**Ausgeschlossen als Brand/Eigenmarke:** freisocken.de (DE, Schweiss-
Socken, aktiv, Bild-Ads bis 158.986 euReach, aber Eigenmarke-Shopify-
Shop, juengste Bild-Ad ausserhalb des 3-Wochen-Fensters), Etiaxil (FR,
Apothekenmarke), odaban.de/Lycia/Wild/Deoss/Cupids (IT/ES/alle Maerkte,
alle Brands, bis 3,77 Mio. euReach aber Video). Ausgeschlossen als
Nischenfremd: Klimageraete-Domains (ClimaFlow, BreezaMax u.a.,
Haushalt), Intertrigo/Hautfalten (EELHOE/Silvaya/Elitary-Derma-Familie,
schon bekannt), Inkontinenz (Dryelle trotz Namens), Wechseljahre/
Hitzewallungen (VitalRing-Dedupe, GroundingWell-Brand).

**Nebenfund fuer Ad-Pool (kein neues Produkt):** Elitary Derma
(Produktfunde Zeile 2, offen) hat eine frische IT-Bild-Ad, Start
04.12.2026, 18.205 euReach, Ad https://app.afterlib.com/ads/01a246f8-e9ac-7add-b6ce-927e32880fd1,
Funnel https://derma.elitary.net/LISTICLE_1 (200 OK).

**Watchlist:** Hyperhidrose ist vermutlich saisonal (alle Sommertreffer
Juni-August 2026), Nachmessen erst 30.04.2027 sinnvoll statt im
Dezember. Ein kurzer Fachbegriff-Nachlauf zusammen mit der Ruecken-
Nachmessung am 30.12.2026 (Funnelish-Tag-Verzoegerung) ist trotzdem
sinnvoll.

Fazit: Hyperhidrose ist aktuell EU-weit praktisch leer und eine reine
Brand-Nische, keine Dropshipping-Nische.

### Welle 91 (09.12.2026): Subnische Nagelpflege-von-aussen EU-weit

Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK, UK/IE) und Teil 2 (IT, ES, FI, NO,
PT, PL, EL, RO, CZ, HU), beide **0 Kandidaten**, je Land einzeln. Der
Funnelish-Bestand zu Naegeln ist fast vollstaendig von Nagelpilz belegt
(gesperrte Nische, Abschnitt 19), kosmetische Nagelpflege ohne Pilz-
Angle kommt nur vereinzelt vor und ist seit 10.09.2026 inaktiv.

**Netzwerk gefunden:** Keravia™ Nagelserum, mind. 6 Betreiber
(shop-salter.com, elara-essence.com, ceravix.com, kelia.nl,
elenoura.com, nuvia.dk, glowyft.com), wortgleiche Copy in DE/FR/SE/DK/
FI, staerkste Ad nur 10.269 euReach, alle seit 09/2026 pausiert.
Vermutlich saisonaler Test Okt/Nov 2025, bei Relaunch unter Modus
saison pruefen.

**Ausgeschlossen als Brand:** gesundheits-redaktion.de/Nail-Care-Pen
(DE, 19.226 euReach, aber nur 1 Ad und Teil der "Health Routine"-
Shopify-Dachmarke, die auch Myko-Matrix und ein Blutzucker-Set fuehrt),
freisocken.de, postur-tech.

**Methodenbefund:** Spanisch "uñas" ist als Suchwort unbrauchbar
(adText ignoriert Akzente, "uñas" = "unas"/"einige", 25 von 25
Fehltreffer). Fuer ES nur `link contains` oder Produktnamen nutzen.
Enge Fachbegriffslisten (wie in Welle 90 gelernt) funktionieren fuer
FI/NO/DE gut und liefern den kompletten Bestand in einem Aufruf.

**Nebenfund:** Eloura Nagelserum (lunaskadam.com, DK) steht in
gezeigt.md seit 07.12.2026 als "Kandidat, Pruefer offen", noch nicht
durch den produkt-pruefer gelaufen. Wird jetzt nachgeholt.

**Watchlist:** Nagelpflege allgemein, Nachmessen um 30.12.2026 (zusammen
mit Ruecken-Nachmessung, Funnelish-Tag-Verzoegerung aus Welle 87).

Fazit: Nagelpflege-von-aussen ist aktuell EU-weit praktisch leer,
dominiert von der gesperrten Pilz-Nische.

### Welle 92 (09.12.2026): Subnische Zahnaufhellung-Geraete EU-weit

Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK, UK/IE) und Teil 2 (IT, ES, FI, NO,
PT, PL, EL, RO, CZ, HU), beide **0 Kandidaten**, je Land einzeln.
LED-Zahnaufhellungsgeraete laufen im EU/UK-Funnelish-Bestand weder
frisch noch in der Saison 2025 noch historisch. Reihen sich damit in
die Gadgets-Subnischen-Reihe Rotlicht/EMS/Fusspflege/Haltungstrainer/
Mikrostrom ein, die alle leer blieben.

**Ausgeschlossen:** reine Pasten/Stifte/Seren ohne Geraet (ROOTS,
Elissor, Asuno, allurenia/puurwit, Velodent, Stilso PureWhite, Whitenix
u.v.m., alle Brand oder inaktiv), sowie als Brand/Shopify: Lumea Smile
(IT), Luminea+ Smile (ES), Instant Smile (IT), prowhitening.no/
dentis.no.

**Nebenfund neues Netzwerk selvoralux.com** (Page "Selvora", angelegt
22.10.2026, Shopify nicht Funnelish): HeatWave™ (NL, Haushalt, kein
Koerperbezug), LensVea™ Lesebrille (DE/IT, 8.592 euReach, unter 10k),
DentFree™ Aufhellungsschaum (SE/NO/NL, max. 36.891 euReach, aber
ausserhalb Fenster). Watchlist, Nachmessen 16.12.2026 (LensVea auf
10k+Bild, DentFree auf Fensterlage und Funnelish-Tag).

Fazit: Zahnaufhellungs-Geraete sind EU-weit eine reine Brand/Shopify-
Nische. Vorerst nicht erneut ueber Funnelish suchen.

### Welle 93 (09.12.2026): Subnische Wimpern/Augenbrauen-Geraete EU-weit

Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK, UK/IE) und Teil 2 (IT, ES, FI, NO,
PT, PL, EL, RO, CZ, HU), beide **0 Kandidaten**, je Land einzeln.
Funnelish fuehrt diese Geraete-Subnische (beheizte Wimpernzange,
Lash-Lift-Kit, Browlifting-Geraet, Microblading-Stift) EU/UK-weit mit 0
Ads, belegt durch zwei globale Laeufe ohne Land (14 und 21 Websites,
`hasMore: false`). Reiht sich in die leere Gadgets-Subnischen-Reihe
(Rotlicht, EMS, Fusspflege, Haltungstrainer, Mikrostrom, Zahnaufhellung)
ein.

**Gegenprobe ohne Funnelish zeigt:** die Subnische existiert nur als
Brand (Calisi Beauty, Luxe Cosmetics, Nanolash, Diablo, Didier Lab),
Salon/Schulung, oder als reine Shopify-Video-Massenware ohne
Advertorial (lash-ease.com, beffino.com/trendorashop.eu "Electric
Eyelash Curler Pro" CZ/HU, nabelo.dk Microblading-Pen DK 257.338
euReach). Keiner davon hat den Funnelish-Tag.

**Methodenbefund:** ein Funnelish-Lauf mit `link contains` auf
URL-Fragmente (lash, brow, curler, wimper, cils, sourcils etc.) ist eine
billige Vollerhebung einer Nische in einem einzigen Aufruf, empfohlen
als eigenes Rezept. Rumaenisch "gene" ist als Suchwort unbrauchbar
(trifft englisch "genes"), gleicher Fall wie "uñas" (ES, Welle 91).

**Watchlist:** nur bei Funnelish-Tag-Aenderung erneut pruefen, sonst
nicht vor 30.12.2026 (Sammel-Nachmessung).

Fazit: Wimpern/Augenbrauen-Geraete sind EU-weit komplett reine
Brand/Shopify-Nische, auf Funnelish nicht vorhanden.

### Welle 94 (09.12.2026): Netzwerk-Mining selvoralux.com

**0 Kandidaten**, aber wichtige Korrektur und Methodenfund.

**Korrektur zu Welle 92:** selvoralux.com ist kein eigenstaendiges
Netzwerk, sondern ein Ableger von solovea.com (schon bekannt, TurboHeat
steht seit 07.12. in gezeigt.md). Beleg ueber gleiche Produktnamen
(LensVea, DentFree laufen auf beiden Domains) und wortgleiche Ad-Texte,
nicht ueber Byte-Groesse. Weitere Domains desselben Netzwerks: vimalis.com,
fitelin.com, evomea.com, Pages Selvora/Solovea/Gemicia Store/Kathleen
Vandersteen. Die 36.891 euReach bei DentFree aus Welle 92 gehoeren zu
solovea.com, nicht selvoralux.com; auf Selvora selbst max. 3.320.

**Vollstaendige Produktliste des Netzwerks** (ueber Page-ID und
link-contains EU-weit erhoben, kein Treffer unentdeckt): HeatWave™/
TurboHeat™ (Haushalt, NEIN), DentFree™ (NEIN, Reach/Fenster), LensVea™
(NEIN, Dedupe mit ClearLenz/levenoras.com, bereits am 08.12. ins Sheet),
DarmGemak™ (neu, NL, nur 22/15 euReach, Watchlist), ZenuwVrij™
(Nerven, moeglicherweise diabetesnah, NEIN Reach), LongVea™ (Schleim,
NEIN inaktiv), Onyvera™ (Rauchentwoehnung, NEIN inaktiv), FUSPAD
(gesperrte Nische Nagelpilz), CleanSwift™ (Haushalt), OrthoFlow™/
ClearMag Pro (vimalis, NEIN Video/inaktiv). Kein SKU erfuellt
Abschnitt 29.

**Brand-Befund:** kein Dachmarken-Katalog, sondern ein Betreibernetzwerk
wie J9 selbst (jedes Produkt eigener erfundener ™-Name, eigene
Advertorial-Pfade, gemischte Nischen).

**Wichtiger Methodenfund zur Funnelish-Tag-Verzoegerung (Welle 87):**
selvoralux.com liefert im Seitenquelltext bis zu 59 Funnelish-Treffer,
obwohl AfterLib (`technology funnelish`, Page- und Ad-Ebene) 48 Tage
nach Page-Anlage (22.10.2026) noch nichts zeigt. **Der Seitenquelltext
selbst (curl/WebFetch auf die Landingpage) ist ein schnellerer
Funnelish-Beleg als auf den AfterLib-Tag zu warten** und kann bei
Verdachtsfaellen gezielt statt des Tag-Filters genutzt werden.

**Watchlist:** DarmGemak (selvoralux.com/darmgemak-nl/nvv) und DentFree
SE Selvora, beide Nachmessen 16.12.2026. Funnelish-Tag fuer
selvoralux.com erneut abfragen am 16.12. und 30.12.2026. Page Selvora
testet laufend neue Produkte (60 auf 135 auf 87 aktive Ads innerhalb
von 2 Wochen), Nachmessen per `pageId`-Abfrage am 16.12.2026.

### Welle 95 (09.12.2026): Jungpage-Sweep v2 mit Seitenquelltext-Methode

Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK, UK/IE) und Teil 2 (IT, ES, FI, NO,
PT, PL, EL, RO, CZ, HU), beide **0 Kandidaten**. `pageCreated`-Filter
der letzten 2-4 Wochen OHNE technology-Filter, dann Seitenquelltext
jedes interessanten Treffers per curl auf "funnelish" geprueft (Methode
aus Welle 94).

**Methodenbewertung, Teil 1:** 26 Landingpages geprueft, 3 davon echtes
Funnelish (rootregrowth.com/Avelu-Kinder-Gummies/luvra.it.com), aber
alle drei scheiterten an Brand, Reach oder gesperrter Nische (Potenz).
Trefferquote 11,5%, Methode funktioniert, aber Jungpage-Ansatz bleibt
strukturell schwach (junge Betreiber laufen zu ~90% auf reinem Shopify,
nicht Funnelish; Avelu schaltete alle Ads binnen 10 Tagen ab).

**Methodenbewertung, Teil 2 und WICHTIGE PRAEZISIERUNG zu Welle 94:**
20 Domains geprueft, 0 echtes Funnelish. rootregrowth.com/try-forge.com
zeigte nur ein Funnelish-Favicon (images.funnelish.com) und einen
Entwurfs-Kommentar im HTML, lief aber tatsaechlich auf reinem Shopify
(Headless-Theme). **Ein blosses Funnelish-Favicon allein ist KEIN
Funnelish-Beleg, es braucht mehrere echte Spuren wie bei der Kalibrierung
(derma.elitary.net/LISTICLE_1: 127 Treffer, shopify nur 2).** Zusaetzlich:
die selvoralux.com-Pfade aus Welle 94 (bis zu 59 Funnelish-Treffer)
liessen sich am 09.12. auf denselben Pfaden NICHT mehr reproduzieren
(funnelish 0, shopify 187) -- moeglicherweise haeufiger technischer
Wechsel oder A/B-Test der Seiten-Engine, noch ungeklaert.

**Datenbefund:** `page.createdAt` ist bei Instagram-only-Pages
unzuverlaessig, Pages mit Ads seit 2024/2025 zeigen ein Anlagedatum im
Dezember 2026 (picoline.store, frantisekjungvirt u.a.). Das verschmutzt
jeden pageCreated-Sweep.

**Empfehlung:** Jungpage-Sweep v2 nicht als Hauptmethode, nur gezielt in
Maerkten mit Funnelish-Bestand (DE/NL/BE/SE/DK/FR) und mit mehrfacher
Quelltext-Verifikation (nicht nur Favicon). Ostmaerkte PT/PL/EL/RO/CZ/HU
aus dieser Methode ausnehmen (bestaetigt erneut 0 Funnelish-Bestand).

**Ausgeschlossen als gesperrte Nische:** luvra.it.com/maxorien,
testorush.eu/trytestorush.com, nord-vig.co (alle Potenz/Testosteron).
Als Brand/Dachmarke: FORGEHAIR/try-forge.com (190 SKUs), vitalea.it
OrmoSana™, earsy.co Earsy™ Lift.

**Watchlist:** getavelu.de (Avelu, Kinder-Wachstums-Gummies, bei
Neustart mit 3+ Bild-Ads Kandidat, Nische heikel wegen Kinder,
Nachmessen 16./30.12.2026), earsy.co (nur falls Abschnitt-13-Lesart
sich aendert), erneuter Sweep nur DE/NL/BE/SE/DK/FR am 30.12.2026.

### Welle 96 (09.12.2026): Beauty-Subnische Akne/Pickel EU-weit

Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK, UK/IE) und Teil 2 (IT, ES, FI, NO,
PT, PL, EL, RO, CZ, HU), beide **0 Kandidaten**, je Land einzeln.
Akne/Pickel ist EU-weit zum Stand 09.12.2026 ohne einen einzigen
aktiven Funnelish-Funnel. Vollerhebung per `link contains` (acne, akne,
pimple, blemish, clearskin etc.) ergab EU-weit nur rund 10-30 Websites,
alle inaktiv.

**Ausgeschlossen:** Acne-Scar-Repair-Stick-Familie (lumidam-beauty.com/
dermatoliskavalet.com/ohanabloom, AT/SE, max. 64.432 euReach, alle
inaktiv seit Sommer 2026), alexeve.de "Testosteron-Akne" (Brand, schon
bekannt), morgeskin (Brand, schon NEIN), ClearSkin-Netzwerk (thedutchglow.com
u.a., tatsaechlich Nagelpilz-Copy unter Akne-Pfadnamen getarnt, gesperrte
Nische).

**Nebenfund ClearSkin-Netzwerk `/clearskin/adv`** (NL/SE/DK, Pages Mona
Arvidsson, Puur Welzijn, Dr. Lars Andersson u.a.): staerkste Ad
255.662 euReach, alle Start Okt. 2025, alle inaktiv seit 09/2026,
moeglicher Season-Launch-Kandidat falls Relaunch, aber ausserhalb des
Nov/Dez-Fensters.

**Methodenbefund:** "spots" (UK/IE) und breite Oberbegriffe sind
unbrauchbar als alleiniges Keyword (trifft "dark spots" etc.), gleicher
Fall wie "uñas" (Welle 91) und "gene" (Welle 93). Die Link-Suche
`link contains clearskin` findet ein ganzes Netzwerk in einem Aufruf.

**Watchlist:** Akne-Nische IT/ES/NO und ClearSkin-Netzwerk, Nachmessen
16./30.12.2026 (Funnelish-Tag-Verzoegerung). Acne-Scar-Repair-Stick,
Saison-Nachmessen 16.01.2027.

Fazit: Akne/Pickel ist EU-weit aktuell eine reine Brand-Nische ohne
laufenden Funnelish-Bestand. Damit sind jetzt alle 9 Beauty-Subnischen
durchsucht.

### Welle 97 (09.12.2026): fuenfte Rotation Bedingung-1-Refresh grosse Maerkte

Teil 1 (DE/AT/CH, FR, NL/BE) und Teil 2 (SE, IT, ES), beide **0
Kandidaten**. Bestand ist ausgeschoepft, Laender-Gegenproben ohne
Sprachfilter brachten keine zusaetzliche lokale Seite (bestaetigt
Welle 53/69).

**Dedupe bestaetigt:** Hyaflexa™ (hebratis.com) und FlexiVita™
(zanondo.com/flexi) sind dieselbe Knie-Hyaluron-Creme wie unser Hylon2
(Funnel Sheet FI!76, FRCA!52). Beide Domains auf die Dedupe-Liste.

**Methodenbefund Bedingung 2 (Zombie-Ads):** eine Ad, die gerade
auslaeuft, waehrend alle anderen Bild-Ads desselben Produkts schon vor
Monaten endeten, ist kein frisch ausgelaufener Funnel, sondern ein
Nachzuegler (Beispiel SmaertFrid/halsiva.com: euReach seit 28.10.2026
unveraendert trotz activeDuplicates 1). Bei Bedingung 2 immer das
lastSeen ALLER Bild-Ads ueber 10k pruefen, nicht nur der staerksten.

**Nebenfunde Ad-Pool fuer bestehende Sheet-Zeilen:** frische Elurica-
und Silvaya-Ads (SE, beide seit 08.12. im Sheet).

**Watchlist:** Tryggid (15.12.), naechster Bedingung-1-Refresh DE/AT/
FR/NL/BE nicht vor 15.12.2026 (zweites 0-Ergebnis am selben Tag nach
Welle 69), SE/IT/ES nicht vor 16.12.2026. FR-Bedingung-2 wurde in Teil 1
wegen Lesegrenze nicht gefahren, beim naechsten Lauf nachholen.

### Welle 98 (09.12.2026): fuenfte Rotation Bedingung-1-Refresh restliche Maerkte

Teil 1 (UK/IE, DK, FI, NO) und Teil 2 (PT, PL, EL, RO, CZ, HU), beide
**0 Kandidaten**. Damit ist die fuenfte Rotation (Welle 97+98) komplett
leer, EU-weit in allen 16 Maerkten.

**PT/PL/EL/RO/CZ/HU bestaetigen Welle 68 identisch:** kein eigener
landessprachiger Funnelish-Bestand, alle Treffer ueber 10k sind
englische EU-weite Ads. RO-Index seit Welle 25 unveraendert eingefroren
(neuester `country exact RO`-Treffer weiterhin 29.08.2026).

**UK/NO strukturell ohne EU-Reach** (euReach immer null fuer reine
UK/NO-Ads, siehe Abschnitt 24). DK/FI-Bestand ab 1.000 Reach ist
komplett nur 4 bzw. 2 Websites, fuer B1/B2 ausgeschoepft.

**Dedupe-Bestaetigungen:** FlexiVita (UK, healthsciencejournal.co.uk)
= Hylon2 (wie Welle 97). stilso Silkara (DK) = FrizzVrij-Dublette.
mooinatuurlijk/b504 (NO) = Silvaya-Dublette.

**Nebenfund Ad-Pool:** frische Cervaris-Ad (DK, schon im Sheet).

**Watchlist:** naechster Refresh fuer DK/FI/NO/UK/IE nicht vor
16.12.2026, fuer PT/PL/EL/RO/CZ/HU nicht vor 09.01.2027. Aqeron
(mooinatuurlijk/eluricia, NO, Tinnitus) weiter beobachten, Nachmessen
16.12.2026.

Fazit: die fuenfte Bedingung-1-Rotation ist EU-weit vollstaendig
durchgelaufen und komplett leer.

### Welle 99 (09.12.2026): Gadgets-Subnische Haarentfernung/IPL-Geraete EU-weit

Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK, UK/IE) und Teil 2 (IT, ES, FI, NO,
PT, PL, EL, RO, CZ, HU), beide **0 Kandidaten**, je Land einzeln.
IPL/Haarentfernung laeuft EU/UK-weit ausschliesslich ueber
Eigenmarken-Shops, Konzernmarken (Philips Lumea, Braun), Kliniken und
Affiliate-Vergleichs-Listicles (lolaschronicle.com u.a., teils Millionen
euReach aber kein eigenes Produkt). Ein Funnelish-Dropshipping-Bestand
existiert dort aktuell nicht.

**OFFENE GRUNDSATZFRAGE AN JEANNINE (von beiden Teilagenten
unabhaengig aufgeworfen):** Zaehlt Haarentfernung (Koerper/Gesichtshaar/
Hirsutismus) ueberhaupt als Painpoint? In der Wissensbasis steht sie
bisher als "kein Painpoint" (Belle Body, GladHud). Solange das gilt,
ist diese ganze Suchrichtung strukturell ausgeschlossen, auch der
naheste Treffer clevyva.com/hair (FR, Gesichtshaar/Damenbart,
Saison-Launch Nov/Dez 2025, staerkste Ad 61.126 euReach, aber inaktiv
seit 09/2026 und Dauerlaeufer seit 30.07.2025 nach strenger Lesart).

**Ausgeschlossen:** Gesichtshaar-Creme-Familie (zanondo/clevyva/
azaralofficial/glamova/zenicx, alle inaktiv, Dauerlaeufer), LumiSkyn-
Laser-Familie 2024 (alle Video), HairOff (Brand, schon bekannt).

**Nebenfund:** Praezisions-Epilierer fuer Augenbrauen/Nase/Ohren (FR,
miss-deals.com/lomirax.com/bangdeel.com, bis 445.555 euReach, aber
alles UGC-Video).

**Watchlist:** IPL-Subnische alle Maerkte, Gesichtshaar-Creme-Familie,
Praezisions-Epilierer FR: Nachmessen 23./30.12.2026 (Funnelish-Tag-
Verzoegerung).

Fazit: Haarentfernung/IPL ist EU-weit eine reine Brand/Affiliate-
Nische. Damit sind jetzt alle 7 Gadgets-Subnischen durchsucht.

### Welle 100 (09.12.2026): Subnische Menstruationsbeschwerden/Periodenschmerzen EU-weit

Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK, IE, GB) und Teil 2 (IT, ES, FI, NO,
PT, PL, EL, RO, CZ, HU), beide **0 Kandidaten**, je Land einzeln,
zusaetzlich EU-weite link-contains-Vollerhebung und ein
sprachunabhaengiger adText-Schlusslauf mit 20 Painpoint-Begriffen.

Der gesamte Funnelish-Bestand dieser Nische in EU/UK besteht praktisch
nur aus Periodenunterwaesche (Affiliate-Listicles: vrouwenzorgeloos.nl,
pubermamablog.nl, periodenunterwaesche-vergleich.de, GB-Neufund
womenshealthguide.co.uk) und Menstruationsscheiben/-Brands (femdisc.de,
iconica-underwear, menstruatietips.nl als Maysa-Front, Dauerlaeufer
menstruationsratgeber.de seit 15.10.2024). Ein eigenes Schmerzprodukt
(Waermeguertel, TENS-Pad, PMS-Supplement) mit mehr als 10.000 euReach
existiert in keinem der 17 gepruften Maerkte, weder frisch noch im
Saisonfenster Nov/Dez 2025. In IT/ES laeuft die Nische nur als reine
Shopify-Produktseiten fuer Waerme/TENS-Guertel mit Weihnachts-Angle
(Nuvia™, Thermosa Calma™, Cycle Hug u.a.), ohne Advertorial und ohne
Funnelish. In FR, SE, DK und IE kein einziger Periodenfunnel, nur
Fehltreffer aus anderen Nischen (Eisen, Vaginalgesundheit, Inkontinenz,
Hormonakne).

**Ausgeschlossen (Auszug):** allfemme/bioiron (Eisen bei starker
Periode, Brand, ausserhalb Fenster), orobody/ferraglow (Brand,
US/GB-only), zynvora-shop/femcare und axisheal (Inkontinenz/
Vaginalgesundheit statt Periodenschmerz), healo-us MenstrualBeltDE/NL
(Pamly-Waermeguertel, einziger echter Treffer im Bestand, aber 2024 und
nur 540 bis 1.284 euReach), curli.no (NO, TENS/Waerme-Advertorial,
Brand-Verdacht, kein Funnelish-Tag, euReach null).

**Keyword-Warnung (neu bestaetigt):** "PMS" matcht in PL/CZ/HU Mode-
und Black-Friday-Ads, "mensen" (NO) matcht Bademode/Inkontinenz,
"menstruacion" (ES) matcht Inkontinenz-Slips, breite Begriffe wie
"period"/"PM" liefern EU-weit fast nur Fehltreffer (Schulstunde,
Uhrzeit). Fuer diese Nische ist die link-contains-Vollerhebung die
sauberere Methode (vgl. Welle 93).

**Watchlist:** gesamte Subnische alle 17 Maerkte, Nuvia™-Waermeguertel-
Muster (nur relevant falls Wechsel zu Advertorial+Funnelish), curli.no:
Nachmessen 30.12.2026 (Funnelish-Tag-Verzoegerung 3 bis 4 Wochen).

Fazit: Periodenschmerzen/Menstruationsbeschwerden ist EU-weit aktuell
eine reine Brand/Affiliate/Shopify-Nische ohne eigenstaendigen
Dropshipping-Funnel ueber 10.000 euReach.

### Welle 101 (09.12.2026): Beauty-Subnische Rosacea/Couperose EU-weit

Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK, UK/IE) und Teil 2 (IT, ES, FI, NO,
PT, PL, EL, RO, CZ, HU), beide **0 Kandidaten**, je Land einzeln. Klar
getrennt von Pigmentflecken/Altersflecken (Welle 70) und Akne/Pickel
(Welle 96) gefuehrt, keine Ueberschneidung gemeldet.

Rosacea/Couperose besteht EU/UK-weit praktisch nur aus etablierten
Hautpflege-Brands (Rosalique, Erborian, Gladskin, Avène, Féline u.v.a.),
Kliniken/Apotheken und Shopify-Produktseiten ohne Advertorial. Kein
Funnelish-Dropshipping-Funnel in den 20 gepruften Maerkten liegt ueber
10.000 euReach und erfuellt gleichzeitig B1, B2 oder B3. Die staerkste
echte Rosacea-Ad (myhealthbeam.com nl-rosacea-corrector) hat nur 8.952
euReach und ist Video.

**Wichtiger Methodenbefund (Teil 1):** bei Aufrufen mit `technology
funnelish` plus adText kamen fast nur Ads mit active:false und
lastSeen um den 10.09.2026 zurueck, auch bei grossen Betreibern.
Derselbe Begriff ohne technology-Filter zeigt aktive Ads. Bestaetigt
erneut die Welle-87-Tag-Verzoegerung: frische Funnelish-Ads sind ueber
diesen Filter zeitweise unsichtbar, die Quelltext-Methode aus Welle
94/95 bleibt die schnellere Gegenprobe.

**Ausgeschlossen (Auszug):** maloskincare.com und lespetitsprodiges.com
(FR, Brand-Verdacht, Shopify, Video), apotheken-wochenzeit.de (DE/AT,
"Die besten Produkte gegen Rosazea im Test", 122.317 euReach, aber
inaktiv seit 09.09.2026 und kein Funnelish, nur Hinweis), elara-
essence.com/rosacalm (CH/FR, 193 euReach, frisch im Oktober gestartet),
elvagrace.com/calmira (BE, 4.769), marianza.com/vascupure-dk (DK,
3.961), trywondernaturals.com (ES, Video, Ekzem-Angle, Brand-Struktur).

**Nebenfund Venen-Netzwerk:** dasselbe Produkt laeuft unter mehreren
Namen auf verschiedenen Pages: Venaire (elenoura NL, brenoro FR),
Venora (nuvisana SE), Venoria (heliness), Vascura (valmine), VeinHeal
(castalux.com/hildas-waren.de). Staerkste Ad elenoura Venaire NL
109.276 euReach, aber Video und inaktiv seit 05.09.2026. Alle derzeit
inaktiv, fuer B2 zu lange. Lorevane/eldito.com steht dafuer laut
gezeigt.md schon auf der Watchlist, eine eigene Venen-Welle waere
sinnvoll, falls die Nische noch nicht erschoepft ist.

**Watchlist:** Rosacea-Subnische alle 20 Maerkte, myhealthbeam.com,
elara-essence.com, elvagrace.com, marianza.com, maloskincare.com,
IT/ES-Teil: Nachmessen 23./30.12.2026 (Funnelish-Tag-Verzoegerung).

Fazit: Rosacea/Couperose ist EU-weit aktuell eine reine Brand/Klinik-
Nische ohne eigenstaendigen Dropshipping-Funnel ueber 10.000 euReach.

### Welle 102 (09.12.2026): Netzwerk-Mining Venen-Produktfamilie

**0 Kandidaten.** Netzwerk-Identitaet geklaert: kein einziges Netz,
sondern mindestens drei unabhaengige Cluster plus Trittbrettfahrer mit
generischem Lieferanten-Template.

**Cluster A (Venaire/Venora/Venoria, Mikronadel-Balsam):** elenoura.com
(NL), heliness (SE), nuvisana.com (SE), wahrscheinlich ein Betreiber
(wortgleiche Advertorial-Copy in drei Sprachen). brenoro.com (FR)
nutzt dieselbe Copy, aber eigenes CMS statt Funnelish, moeglicherweise
Nachahmer. Alle Fronten inaktiv seit Ende August/Anfang September
2026, aktuelle Funnels 404 bis auf try.brenoro.com (kein Funnelish)
und nuvisana venora/adv (Funnelish, aber Produkt inaktiv).

**Cluster B (VeinHeal, Mikronadel-Pflaster):** castalux.com (FR/BE)
und hildas-waren.de (DACH, zwei Pages mit identischem createdAt
2021-08-09, also derselbe Page-Batch). Wortgleiche Titel/Hooks in
beiden Sprachen, gleicher SKU-Name. hildas-waren verlinkt karlundlina.de,
das laut Wissensbasis zum vita-trends-Netz gehoert. **VeinHeal steht
bereits im Funnel Sheet (SE!C67, hildas-waren.de/veinheal/lander)** und
elenoura.com/ventixa-nl vermutlich dasselbe Netz unter neuem SKU
(SE!C68 Ventixa). Alle Fronten inaktiv, staerkste Ads nur als Video
ueber 10k (castalux 119.276, hildas-waren 249.590).

**Vascura (valmine.com):** beruht auf einem generischen Lieferanten-
Template, das auch unabhaengig von glinterra.de, healthysee.shop und
mytkg.shop genutzt wird, also KEIN Netzwerkbeleg, nur ein austausch-
bares Dropshipping-Produkt mehrerer unabhaengiger Haendler.

**Bedingungen:** B1 nicht erfuellt (keine frische Venen-Ad), B2 nicht
erfuellt (alle seit ueber 12 Wochen inaktiv, weit ausserhalb des
2-Wochen-Fensters), B3 nicht erfuellt (fruehester Start 23.05.2026,
kein Nov/Dez-2025-Launch).

**EU-weite Sprachsuche** (deu, fra, nld, swe, fin, nor, dan, ita, spa,
por, pol, einzeln) ergab ausserhalb der bekannten Cluster nur Rauschen
(Kompressionssocken, Haemorrhoiden-Brands, Angiologen) und keinen
weiteren Venen-Dropshipping-Kandidaten ueber 10k.

**Watchlist:**
1. Lorevane (eldito.com/lorevane/adv, Funnel 200, Funnelish): aktuell
   wachsende Video-Ad (20.394 euReach, +~1.400/Tag, Start 23.11.2026).
   Nachmessen 15.12.2026, ob eine Bild-Ad ueber 10k nachzieht.
2. glinterra.de BalanceVie Venenpflaster: neue Welle seit 08.12.2026
   (18 Duplikate), bisher nur Video, generisches Template.
   Nachmessen 16.12.2026.
3. Cluster A und B: neu pruefen nur bei neuem Ad-Start. Nachmessen
   30.12.2026.

Fazit: die Venen-Produktfamilie ist aktuell komplett inaktiv und liegt
ausserhalb aller drei Fenster. VeinHeal/Ventixa sind bereits bekannte
J9-Dupes, keine neuen Kandidaten.

### Welle 103 (09.12.2026): Schwangerschafts-/Postpartum-Pflege EU-weit

Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK, UK/IE) und Teil 2 (IT, ES, FI, NO,
PT, PL, EL, RO, CZ, HU), beide **0 Kandidaten**, je Land einzeln. Keine
Ueberschneidung mit der allgemeinen Dehnungsstreifen/Narben-Subnische
(Welle 73) ausser bereits bekannten Treffern (qartel/NO, Ambra d'Oliva/
Dott.ssa-Netz IT).

Die Nische ist EU-weit stark nachgefragt (mehrere Ads zwischen 200k und
2,6 Mio. euReach), aber **fast ausschliesslich Eigenmarken auf Shopify**
mit gemeinsamer Copy-Vorlage, kein einziger Funnelish-Funnel in 20
Maerkten. Zentrale Produktfamilie: Diastase-/Postpartum-Kompressions-
Slip nach dem Bengkung-Prinzip, laeuft parallel unter Donnea Milano
(IT, 549.124), Velyforme (ES, 330.270), ShapeLab/try-shapelab (EN,
211.412 bzw. 194k), velt-ro.com (FR/BE/CH, 209.431), soheve.com/
doucelya.com/ovaniaco.com (424k/181k/455k, alle Video) und isella.se
(FI, Video). Alle per curl gegen Funnelish/Shopify geprueft (0
Funnelish-Treffer, 194 bis 430 Shopify-Treffer je Domain), also
zweifelsfrei Shopify statt Funnelish (Kriterium 6b).

Inkontinenz nach der Schwangerschaft laeuft vereinzelt als Funnelish-
Advertorial (stilso.com/urafree DK, zynvora, velvata, freudecare/
pelviflex, GB/IE-Beckenboden-Familie pelvitone/pelvidex/femelsa), aber
aktuell entweder unter 10k (stilso: 6.229 euReach) oder inaktiv seit
Sept. 2026.

**Nebenfund mit Relevanz fuer eine spaetere Welle:** OrmoSana
(vitalea.it, Persona-Seite "Dr.ssa Martina De Luca - Ginecologa",
2.600.493 euReach, Start 12.12.2025, inaktiv seit 03.12.2026, also
noch im B2-Zeitraum von max. 2 Wochen). Thema ist Wechseljahre/
Abnehmen, nicht Schwangerschaft, der Treffer kam nur ueber das Wort
"incinta". Persona-Muster passt zum Dott.ssa-Netz (Welle 72), laeuft
aber auf Shopify. Pruefen bei einer Wechseljahre-Vertiefung (Bezug zu
Welle 86), nicht hier gewertet.

**Keyword-Warnungen (neu):** HU "strip" matcht englische Ads, IT
"incinta" matcht Menopause-Ads, ES "suelo pélvico" matcht Vibrator-Ads.
Treffsichere Begriffe ohne Rauschen: "Kaiserschnitt"/"keizersnede"/
"césarienne"/"diastase"/"c-section". "Geburt", "Mama" und "gravid"
ziehen nur Brand-Rauschen.

**Watchlist:** stilso.com/urafree (DK) und freudecare/pelviflex:
Nachmessen 23.12.2026. IT/ES allgemein: Nachmessen 23.12.2026.
Diastase-Slip-Familie (velt-ro, Donnea, Velyforme, ShapeLab, Formslip-
Trio): Nachmessen 30.12.2026, ob ein Funnelish-Klon auftaucht
(Tag-Verzoegerung Welle 87). Ostmaerkte PL/EL/RO/CZ/HU: nicht vor
09.01.2027.

Fazit: Schwangerschafts-/Postpartum-Pflege ist EU-weit aktuell eine
reine Shopify-Eigenmarken-Nische ohne Funnelish-Dropshipping-Funnel
ueber 10.000 euReach.

### Welle 104 (09.12.2026): Zahnfleisch-/Parodontose-Nische EU-weit

Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK, UK/IE) und Teil 2 (IT, ES, FI, NO,
PT, PL, EL, RO, CZ, HU), beide **0 Kandidaten**, je Land einzeln. Klar
getrennt von Zahnweiss/Zahnpflege (Welle 76) gefuehrt, keine
Ueberschneidung gemeldet.

**Auffaelligster Befund:** die gesamte Zahnfleisch-Funnelish-Nische ist
in allen 20 gepruften Maerkten seit etwa 10.09.2026 gleichzeitig still
(activeDuplicates 0, lastSeen 02. bis 10.09.2026 bei fast allen
Betreibern), Hypothese eines netzwerkweiten Abschaltens. Frische Tests
seit Ende November 2026 laufen fast nur als Video oder als Mini-Test
unter 3.200 euReach, passend zur Welle-87-Tag-Verzoegerung.

**GumEase-Netz** (bewegungsmeister.de, Pages "Dr. Nico Schlotterbeck"
und "Gesundes Zahnfleisch, Gesundes Leben"): staerkste Ad 111.657
euReach, aber seit 10.09.2026 inaktiv und laeuft schon seit 2025
(kein B3 bei strenger Lesart), zudem Dedupe mit Funnel Sheet (NLBE
Z.16 gumprotect, Research-Team Z.314 GumRestore). **Brightsmile**
(trynexio.com, zenicx.com) und **oylani gumshield** (FR) sind Text-
Ableger derselben GumEase-Copy, also Dedupe-Familie, nicht neu.

**Parodontifix** (vitaliglow.com/parodontifix/adv): echter B3-Launch
(09.11.2025), aber nur 2 Bild-Ads ueber 10k und toter Funnel (404,
96.749 Byte, generische Funnelish-Standardseite nach Welle-78-Regel,
kein Netzwerkproblem). **norveli teethrepairgel** (SE): ebenfalls
B3-Launch (22.11.2025), aber nur 1 Bild-Ad und 1 dco ueber 10k,
inaktiv seit 05.09.2026. Beide an der Mindestzahl Bild-Ads gescheitert.

**Biolumic** (biolumic.de/mundpflege-magazin.de): Shopify-Dachmarke
mit eigenem Magazin-Advertorial, per Seitenquelltext bestaetigt (0
Funnelish- vs. 277 Shopify-Treffer). In Teil 2 ist der Kollagen-
Zahnfleisch-Angle komplett auf Shopify-Eigenmarken abgewandert
(suleia.com CollaGum ES Video 72.975, norlenka.no/gumcare NO Video).

**Watchlist:** thedutchglow TandSchild (NL, Video 154.837, Bild-Ads
abwarten), GumFix/info-news-sante.com (FR/BE), apothekenreport24.de,
Balancia (vital-konzept.ch), suleia CollaGum, norlenka gumcare,
vendyix/Oravix-NO-Netz: Nachmessen 16./23.12.2026. Gesamte Nische
EU-weit: Nachmessen 30.12.2026. Ostmaerkte PL/EL/RO/CZ/HU: nicht vor
09.01.2027.

Fazit: Zahnfleischpflege/Parodontose ist EU-weit aktuell eine reine
Brand-Nische mit stillgelegtem Dropshipping-Bestand, kein Kandidat
erfuellt die Mindestzahl Bild-Ads ueber 10.000 euReach in einem der
drei Fenster.

### Welle 105 (09.12.2026): Schnarchen/Snoring-Nische EU-weit

Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK, UK/IE) und Teil 2 (IT, ES, FI, NO,
PT, PL, EL, RO, CZ, HU), beide **0 Kandidaten**, je Land einzeln. Als
Lead aus den Wellen 103/104 direkt geprueft: das SnoreFree-Netz
(prodigyberlin.de, allyourvitals.com, mira-andersson.com, prodigy-
stockholm, dublin-vitals, vita-heritage, vitalnord) testet seit Ende
November 2026 neu (26.11.-07.12.2026), skaliert aber nicht: aktuell 0
aktive Ads, Reach unter 300. Die aelteste Ad des Netzes stammt vom
07.09.2025, keine Ad erreichte je 30.000 bis 50.000 euReach im
relevanten Zeitfenster, B1/B2/B3 alle verfehlt.

**SnoreGone** (favelins.com/sng, NL): waere stark gewesen (B3-Launch
24.11.2025, Bild-Ads 328.403/148.572/58.384, Funnel lebt), ist aber
**bereits im Funnel Sheet** (Tab NLBE, Zeile 118, woertlicher
URL-Treffer), also Dedupe, kein neuer Kandidat.

Weitere tote Funnels: halsiva SnarkStopp/newsnarkstopp (SE, 404),
luvra.it.com snoreease (FR, 404), lunavasa.com/IT (404, generische
Funnelish-Standardseite nach Welle-78-Regel). Dauerlaeufer seit 2025
ausserhalb des Fensters: hildas-waren SnoreZero (DE), pharmaxtra.com
SnoreZero (ES), din.healio.se Airflow (FI, 1,3 Mio. euReach, aber seit
2024).

**Nebenfund mit Skalierungs-Dynamik:** ein Schnarchkissen-Netz mit
identischem Hook laeuft frisch in SE/DK/IE/EN (drompod.de/eu,
renform.store, nordsomn.se/danmark, nordicstretch.com), staerkste Ad
nordicstretch 1.071.037 euReach. Komplett Shopify (/pages/, kein
Funnelish) und bisher ausschliesslich Video, daher kein Kandidat,
aber beobachtenswert, da der Angle "trotz Nasenpflaster und Sprays
getestet" gerade in Skandinavien skaliert.

**Watchlist:** SnoreFree-Netz, Schnarchkissen-Netz (drompod/renform/
nordsomn), schnarchspezialisten.de (DE), snoozeless.nl (NL, Video
261.029): Nachmessen 16./23.12.2026 wegen Funnelish-Tag-Verzoegerung.
Revuxa.com-NO-Snore-Artikel: Nachmessen 16.12.2026.

Fazit: Schnarchen ist EU-weit aktuell eine Brand-/Shopify-dominierte
Nische; der einzige qualifizierte Funnelish-Kandidat (SnoreGone) ist
bereits ein bekannter Dupe.

### Welle 106 (09.12.2026): Sodbrennen/Reflux-Nische EU-weit

Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK, UK/IE) und Teil 2 (IT, ES, FI, NO,
PT, PL, EL, RO, CZ, HU), beide **0 Kandidaten**, je Land einzeln. Klar
getrennt von der allgemeinen Verdauung/Darm-Subnische (Welle 60)
gefuehrt.

**Netzwerkweiter Stillstand wie bei Zahnfleisch (Welle 104):** die
gesamte Reflux-Dropship-Familie (EsoRepair, Esophacare, Refluvia,
AcidGuard, RefluxGuard, Esovera, Magero, Spifri, Lindrax, Gut917) lief
in DE, FI, IT und NO, wurde aber EU-weit um den 10.09.2026 gleichzeitig
stillgelegt. Wortgleiche Copy ("8 Jahre Omeprazol") bei helsiheal.com
(FI) und viarazen.com (IT) belegt einen gemeinsamen Betreiber. Keine
Ad liegt ueber 50.000 euReach, die staerkste (Ripovex IT) liegt bei
100.738, ist aber eine Dachmarke mit eigenem Shop (13 SKUs, Vendor
Ripovex, eBook, Shopify-Beleg 0 Funnelish vs. 242/321 Shopify-Treffer).

**Reflux-Keilkissen** laufen EU-weit nur ueber Haendler/Brands:
medcline.eu (NL, 5.832 Likes), hafaro.dk (DK, 32.551 Likes), nicht als
Funnelish-Funnel. **Veda-Naturals-Netz** (magengesund.de/.eu u.a.,
DE) steht bereits dreimal als NEIN in gezeigt.md.

**Nebenfund:** das Raeuspern/LPR-Videonetz (castalux/luvra/bellivora/
meloina, bereits als Marivo/KeelVrij-Familie bekannt, NEIN in
gezeigt.md) laeuft jetzt auch frisch in SE (meloina.com/SlemFri, Start
04.11.2026, 59.177 euReach, Video).

**CZ und HU bestaetigt:** kein lokalsprachiger Reflux-Dropship-Bestand,
nur englische EU-weite Ads oder lokale Pharma-Marken.

**Watchlist:** ruvimend.com (FR, frischer Start 06.12.2026), nano-
revive.com EsoRepair, oesoprotect.com, wieanfedy.com Keilkissen (NO),
livvewell.com/pages (ex-midwife-Reflux-Advertorial, 71.288 euReach,
Dachmarken-Verdacht, Funnelish-Pruefung offen): Nachmessen 16.12.2026.
Ripovex IT: Nachmessen 23.12.2026. Gesamte Reflux-Dropship-Familie
EU-weit auf Neustarts pruefen: Nachmessen 30.12.2026.

Fazit: Sodbrennen/Reflux ist EU-weit aktuell eine Pharma-/Brand-
dominierte Nische mit stillgelegtem Dropshipping-Bestand, kein
Kandidat erfuellt Mindestzahl Bild-Ads ueber 10.000 euReach in einem
der drei Fenster.

### Welle 107 (09.12.2026): Page-Gegenprobe v4 EU-weit

Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK, UK/IE) und Teil 2 (IT, ES, FI, NO,
PT, PL, EL, RO, CZ, HU), beide **0 Kandidaten**. Methodenwechsel nach
den wiederholten Befunden "Nische seit 10.09.2026 netzwerkweit
stillgelegt" (Wellen 104/106): statt Nischen-Keywords eine reine
Jungpage-/Reach-Suche ohne Themenfilter, zusaetzlich mit Welle-94/95-
Seitenquelltext-Pruefung bei jeder gefundenen Page.

**Zentrales Ergebnis:** In keinem der 20 Maerkte gibt es einen
genuinen neuen Funnelish-Netzwerkstart mit qualifizierenden Bild-Ads
ueber 10.000 euReach seit dem 10.09.2026. Alle gefundenen frischen
Pages mit hoher Reichweite sind Shopify-/WordPress-Dachmarken (Beleg
per Seitenquelltext funnelish vs. shopify und products.json-Check):

1. **apotheken-ratgeber.org** (Page 23.10.2026): Listicle-Front der
   Dachmarke VitaMoment (194 SKUs), WordPress, funnelish 0.
2. **Stillera/shopmonura.com** (Page 21.09.2026): Tinnitus/Schwindel-
   ueber-Nackenverspannung-Angle, bereits in 5 Maerkten lokalisiert
   (DE, FR, SE, DK, FI), aber Shopify (funnelish 4/17 vs. shopify
   175/182), 28 SKUs mehrerer Vendors, Dachmarken-Verdacht. Nur 4
   Bild-Ads ueber 10k, alle aelter als 3 Wochen (nur B2-relevant),
   seit 18.11.2026 nur noch Videos. Hypothese: Bezug zur bestehenden
   NeuroNeck-Pro-Watchlist.
3. **Mokuake.shop, Podolo.eu, Koriderm.com, Magnali.com**: alle
   Shopify-Markenshops mit eigenem SKU-Katalog, Koriderm bereits
   bekannt.
4. **rootsyglow.com/leafgardenry.com** (IT, Erboristeria-Persona-Netz,
   mehrere Pages seit 17.09.2026): Knie-Gel-Ad mit 614.493 euReach,
   aber Start 15.10.2026 (ausserhalb B1), kein Funnelish, Netz faehrt
   zusaetzlich einen Potenz-Angle. Grenzfall, kein Kandidat.
5. **shopsunvesa.com/Arterion** (NO, Page-Fabrik 11./12.09.2026):
   Dedupe, Arterion/fitmieux.com steht bereits im J9 Success Sheet
   Zeile 214 als JA.
6. **koprez/Foot Health Digest**: Brand (Page 137.563 Likes).

**Watchlist:** Stillera/shopmonura, rootsyglow Knie-Gel, shopsunvesa/
Arterion: Nachmessen 16.12.2026. Jungpages vom 10.-25.11.2026 auf
nachtraeglichen Funnelish-Tag pruefen: Nachmessen 16./30.12.2026
(Tag-Verzoegerung Welle 87). PT/PL/EL/RO/CZ/HU: nicht vor 09.01.2027.

Fazit: die Page-Gegenprobe v4 bestaetigt, dass der aktuelle Funnelish-
Neustart-Bestand EU-weit fast vollstaendig aus Dachmarken auf Shopify
besteht, kein neuer Dropshipping-Operator mit qualifizierenden Bild-
Ads wurde gefunden.

### Welle 108 (09.12.2026): Mundgeruch/Halitosis-Nische EU-weit

Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK, UK/IE) und Teil 2 (IT, ES, FI, NO,
PT, PL, EL, RO, CZ, HU), beide **0 Kandidaten**, je Land einzeln. Klar
getrennt von Zahnweiss (Welle 76) und Zahnfleisch (Welle 104) gefuehrt.

**Drittes Beispiel fuer den netzwerkweiten Stillstand** (nach
Zahnfleisch Welle 104 und Reflux Welle 106): die gesamte Halitosis-
Funnelish-Familie ist EU-weit zwischen 05. und 10.09.2026 gleichzeitig
stillgelegt worden. Betroffen: **EverFresh-Zungenspray** (glowyft.com,
vyensa.com, flowwearing.com, ellanza.com, tryhelseva.com), bereits in
frueheren Wellen als tot bekannt, und die **Candida-Zungenbelag-
Familie** (bellablaine.com/candidarein 541.024 euReach, elovura.com,
nervena.com, beter-leven.com, treduce.com, tankade.com, nordicbewell,
hildas-waren), alle inaktiv seit Anfang September 2026, keine mit
mindestens 3 Bild-Ads ueber 10k.

**Mentalip-Netz** (IT): WordPress-COD-Affiliate ueber Fake-
Erboristeria-Pages (Fellini, Essenza, San Benedetto u.a.), kein
Funnelish, staerkste Ad 274.268 euReach aber inaktiv seit 12.11.2026.

**Frischer Verkehr Dezember 2026 laeuft ausschliesslich auf Shopify-
Marken mit Video/Quiz:** Hauchklar.de (DE, Vendor-Shop), TryHerbal.co
(FR/BE/CH, Brand-Verdacht, nur 1 Ad ueber 30k), Nupure, Neutralea,
Breath Lab, sensefit GlorySmile (CZ), Golden Tree (CZ). Kein
Funnelish-Betreiber ist aktuell aktiv.

**PT, PL, EL, RO (bis auf Tierbedarf) und HU:** ab 01.11.2025 null
Halitosis-Ads im Funnelish-Bestand.

**Watchlist:** Avren Tonsillenstein-Spray (tryavren.com, SE/NO, neue
Page 01.11.2026, bisher nur Video, +11.187 Reach in 7 Tagen),
TryHerbal.co, favelins.com/BreathFix (NL/BE, Funnel lebt), vitaloreal.
com/bu68VS (GB/IE): Nachmessen 16./23.12.2026. Gesamte Nische EU-weit:
Nachmessen 30.12.2026.

Fazit: Mundgeruch/Halitosis ist EU-weit aktuell eine Brand-/Shopify-
dominierte Nische mit stillgelegtem Funnelish-Dropshipping-Bestand,
kein Kandidat erfuellt die Mindestzahl Bild-Ads ueber 10.000 euReach
in einem der drei Fenster.

### Welle 109 (09.12.2026): Beauty-Subnische Augenringe/dunkle Augenschatten EU-weit

Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK, UK/IE) und Teil 2 (IT, ES, FI, NO,
PT, PL, EL, RO, CZ, HU), beide **0 Kandidaten**, je Land einzeln.
**Bestaetigt das bereits aus Welle 79 bekannte Ergebnis** (ebenfalls 0
Kandidaten) ein zweites Mal: die Nische ist EU/UK-weit seit dem 03. bis
10.09.2026 praktisch eingefroren, dasselbe Stillstandsmuster wie bei
Zahnfleisch/Reflux/Mundgeruch (Wellen 104/106/108). Klar getrennt von
der Sehkraft-von-innen-Subnische (Welle 55) gefuehrt.

**Frischer Reach in der Nische** stammt fast ausschliesslich von
Skandinavien-/Korea-Skincare-Brands mit Eye Patches (sunster.dk,
Élanora/elanoraskin.com, swisspower.it mit Persona-Page "Monica
Campi", 26 SKUs Shopify-Dachmarke, lashly.no mit Persona "Mariann
Hansen") und Advertorial-Personas mit eigener Marke (rumicosmetiques/
"Tricia Jenner", apotheken-gesundheit.de/Jasminsalbe, Dachmarke seit
2023). Ein echter Dropshipping-Funnelish-Funnel war darunter nicht.
**rivistabellissima.it** (IT): Affiliate-Listicle, verlinkt auf
Amazon und cellexialabs.com, kein eigenes Produkt.

**Nebenfund mit Beobachtungswert:** Lidora (aus Welle 79 bekannt, seit
09.09.2026 inaktiv) ist seit 03.12.2026 unter neuer Domain
(elotori.com/products/lidora-terasteline, Page "SunnaLab") als
Shopify-Produktseite wieder aktiv, bisher nur Video, kein Funnelish-
Pfad.

**Watchlist:** elotori.com/Lidora-Relaunch, sunster.dk Eye Patches,
Jasminsalbe (apotheken-gesundheit.de): Nachmessen 16.12.2026. Gesamte
Augenringe-Nische IT/ES/FI/NO: Nachmessen 23.12.2026. PT/PL/EL/RO/CZ/
HU: nicht vor 09.01.2027 (zweimal in Folge leer).

Fazit: Augenringe/dunkle Augenschatten ist EU-weit zweimal hinter-
einander (Welle 79 und 109) als reine Brand-Nische ohne qualifizierenden
Dropshipping-Funnel bestaetigt.

### Ads-Nachschub 09.12.2026: ProstaVita/SnoreEase (Modus ads)

Jeannine hat direkt im Chat verlangt, fuer zwei schon im Produktfunde-Sheet
stehende Produkte (ProstaVita Zeile 20, SnoreEase Zeile 21) weitere Ads ab
10.000 euReach zu suchen, ausdruecklich auch inaktive Ads aus anderen Saisons/
Jahren. Drei Funde fuer kuenftige Ads-Suchen in diesem Modus:

1. **Die Archiv-Regel (Abschnitt 20, nur aktive Ads) gilt fuer neue
   Produktzeilen, nicht fuer Ads-Nachschub.** Im Modus ads (Abschnitt 2
   Kategorie B, 22.5) ist Alter/Saison bei schon bestaetigten Produkten
   explizit egal, wenn Jeannine das sagt. Inaktive Ads zaehlen dann als
   Creative-Vorlage, nicht fuer die Haupttabelle einer neuen Zeile.
2. **peach.pics (AfterLib-Bildvorschauen) blockiert manchmal nur vorueber-
   gehend.** Der produkt-sucher bekam fuer SnoreEase-Bilder durchgaengig
   Cloudflare-403, der direkt danach gestartete produkt-pruefer konnte
   dieselben 17 Vorschaubilder alle mit HTTP 200 laden. Bei einer Cloudflare-
   Sperre also einfach kurz spaeter/im naechsten Agent-Lauf erneut versuchen,
   nicht sofort als unprufbar abhaken.
3. **Page-Sperr-Verdachtsmuster erkannt:** Page "Schnarchfrei mit Sarah"
   (847190395150107) fiel laut get_page_ad_history am 27.06.2026 von 50
   aktiven Ads auf 0 und wurde seitdem nicht mehr gecrawlt, waehrend zwei
   verwandte Pages desselben Betreibers (Klartext Wellness, Patrick Lorentz)
   danach weiter gecrawlt wurden. Gleiches Muster wie beim SciaRelief-Fall
   (Zeile 6 im Sheet). Kein Beweis fuer eine Kontosperre, aber Grund genug,
   Ads einer solchen Page nur auf UNKLAR statt TESTEN zu setzen und Jeannine
   den Werbebibliothek-Link mitzugeben, statt im Chat nachzufragen.
4. ProstaVita-Netzwerk gemined: UroVitalis™ (novak-solution.com) und
   ProstaFix™ (chevanti.com) sind Klone desselben Ad-Textes/Motivs wie
   ProstaVita, kein eigenstaendiges Produkt. Fuer spaetere Dedupe-Checks
   merken.

### Welle 110 (09.12.2026): Blasenentzuendung/Harnwegsinfekt (UTI) EU-weit

**0 Kandidaten.** Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK, UK/IE) und Teil 2
(IT, ES, FI, NO, PT, PL, EL, RO, CZ, HU) beide leer, insgesamt 16 Laender
geprueft, zusammen ueber 170 Websites, hasMore ueberall false. Die Nische
wurde laut Grep in der Wissensbasis vorher noch nie gesucht.

**Befund:** Blasenentzuendung/Harnwegsinfekt/Zystitis ist EU-weit ein
reiner Marken- und Shopify-Markt, kein eigener Funnelish-Dropshipping-
Bestand. Starke Nicht-Funnelish-Belege (Pharma-Brands, teils aktiv, alle
ausgeschlossen): Canephron (576.710), utipro.de/Klinge Pharma (1.020.290),
Apoticaria FR (741.804), femidoc UroExpress (219.808), surpresanatural.de
(66.234), naturavignon Urinat FR (79.863), leevna.fr (40.341), Dimann
D-mannosio IT (67.677 Likes), GynoDefence ES (6.189 Likes), Laboratorios
Niam ClimaFort ES (60.331 Likes). Einziger Dropship-Funnel im Thema ist
**Blooma** (seraflow-Netzwerk: lunavasa/biovanna/valavana/zifanna/
biovesa/vivealthea, Angle "duennes Gewebe nach den Wechseljahren"), aber
nirgends ueber 158 euReach, FI/NL/CA, Watchlist 16./23.12.2026.

**Abgrenzung geschaerft:** Inkontinenz/Reizblase (UrinaFix, Elurica/
FloSecure, faera, getnorva/trynorva/revuxa, Ultradries, softnordic.eu/
blaerero) ist eine andere Nische und bleibt ausgeschlossen, auch wenn
Harnwegsinfekt dort manchmal nur als Angle erwaehnt wird (ultradries,
novacien.com/blmrauk GB).

**Stillstand-Frage:** anders als bei Zahnfleisch/Reflux/Mundgeruch. Hier
gab es nie einen eigenen Bestand, der hatte abreissen koennen. Das
Inkontinenz-Begleitnetz (seraflow/norva/revuxa) zeigt aber dasselbe
lastSeen-Fenster 25.08.-10.09.2026 wie die anderen drei Nischen, nur
betrifft das nicht die Zielnische dieser Welle.

**Nebenfund:** Page "Dr. Maya Santos Health" (109340502025236, vormals
novacien.com/blmrauk GB) ist umgebaut, wirbt jetzt mit Apple-Retourboxen
fuer BE (bellaviele.com). Nicht mehr als Gesundheits-Competitor fuehren.

**Keyword-Fallstricke notiert:** NL "branderig" und DK "svie/svider"
holen fachfremde Nischen (Haemorrhoiden, Haut, Nerven) herein, taugen
nicht als UTI-Indikator. NO "svie" und "tilbakevendende infeksjoner"
landen fast nur bei Inkontinenz. "cistite" trifft IT und PT gleichzeitig.

**Watchlist:** Blooma-Netzwerk auf EU-Ableger ueber 10k pruefen, 16. und
23.12.2026. Gesamte Nische ohne Funnelish-Filter neu ab etwa 06.01.2027
(Tag-Verzoegerung 3-4 Wochen), dann adText-Suche mit UTI/Blasenentzuendung/
D-Mannose/cystite/blaasontsteking plus created within 28, ohne Funnelish-
Filter, Treffer per Domain nachpruefen.

Fazit: Blasenentzuendung/Harnwegsinfekt ist EU-weit eine reine Marken-
nische ohne qualifizierenden Dropshipping-Funnel, klar getrennt von der
bereits mehrfach vertretenen Harninkontinenz-Nische.

### Welle 111 (09.12.2026): Tinnitus/Ohrgeraeusche EU-weit

**0 Kandidaten.** Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK, UK/IE) und Teil 2
(IT, ES, FI, NO, PT, PL, EL, RO, CZ, HU) beide leer. **Vierter Beleg fuer
den netzwerkweiten Stillstand ab 05.-10.09.2026** (nach Zahnfleisch Welle
104, Reflux Welle 106, Mundgeruch Welle 108): in DE, FR, DK, NL, IT, ES
und FI liegt fast der gesamte Funnelish-Tinnitus-Bestand mit lastSeen
zwischen 29.08. und 11.09.2026, activeDuplicates ueberall 0.

**Dedupe bestaetigt:** tinnix/castalux (FR, Success Z.19), EarFree/
rubelena (DE, Success Z.35), oorclear/meloina (NL, Success Z.218),
Tinniora/evolve-paris bzw. serenalys/norgeroots (FR/IT/ES, Success
Z.118/140, "no sales"), DearEar (Audivelle-Familie, NEIN), HoerFrid/
KlarSyn (NEIN), ReliVia/CerviPulse/NeuroRelease (schon in Produktfunde),
HearXtreme/beautogy.com (Success Z.89, trotz formal erfuellter
Bedingung 2 als Dupe ausgeschlossen).

**Stillera/shopmonura.com (Welle 107 Nebenfund) abschliessend als
Dachmarke bestaetigt:** products.json zeigt einen gemischten Katalog
("Stillera Ergonomisk Nakkepute", "Stillera EMS™ Nakkemassasje",
"Stillera UV-toalettdesinfiserer" sowie Hunde-/Katzenprodukte unter
Vendors Woodsen/Nordstep/Sensicat). Shopify weit vor Funnelish (DE 83
vs. 6, FI 88 vs. 18, FR 83 vs. 8). Kein eigener Tinnitus-Funnel, nur
EMS-Nackengeraet mit Tinnitus als einem von mehreren Angles. Watchlist
nur noch falls ein echter Funnelish-Lander auftaucht.

**Watchlist Shopify/Brand-Grenzfaelle, Nachmessen 16./23.12.2026:**
sensefit.shop IT (160.334), equilibriovita.com/EquiTinn IT (128.221),
aureva.es/Lumyra ES (167.788, Video), tiendacontraentrega.es
Tinnitus-Pflaster ES (91.781, Video, COD-Shopify), NeuroNeck Pro SE
(Betreiber schiebt seit 19.10./02.11.2026 neue Bild-Ads nach, noch
unter 10k aktiv).

Fazit: Tinnitus/Ohrgeraeusche ist EU-weit vollstaendig dedupe-abgedeckt
(bekannte Familien) oder durch den Netzwerk-Stillstand seit September
2026 lahmgelegt, frischer Traffic laeuft nur noch ueber Shopify/Brand/
Pharma.

### Welle 112 (09.12.2026): Reaktivierungs-Check der Stillstand-Netzwerke

**0 Kandidaten**, aber wichtige Korrektur am "netzwerkweiten Stillstand
ab 05.-10.09.2026" aus den Wellen 104/106/108/111: **er ist nicht
einheitlich.** Gezieltes Domain-Mining (nicht Land/Keyword) auf allen
bekannten Netzwerken ergab drei verschiedene Muster:

1. **Echt tot, keine Reaktivierung:** hverdagskomfort.dk/skandilivsstil.
   dk/voxosa.dk (DK, Page-Reach flach seit 30.11.), serenwell.com (SE/FI,
   0 aktive Ads seit 11.08.), travkko.com/novak-solution.com/
   aman-natural.com (NL/BE, alle drei Domains teilen dieselben Pages
   "Prostaat Gezondheid"/"Travkko Espresso"/"Travkko Coffee", geben
   502 ueber den Proxy), rubelena.com und ceravix.com. Alle mit
   `get_page_ad_history` auf 0 aktive Ads seit mindestens 30.11.2026
   belegt.
2. **Umzug statt Stillstand, dann zweites Abschalten:** das Soberra/
   Frimond-Whitelabel-Netzwerk (vanna-Familie: lunavasa/biovanna/
   valavana/zifanna/biovesa/vivealthea/altheavive/elavenzi/ariovala) ist
   NICHT im September gestorben, sondern auf neue Pages umgezogen
   (angelegt 07.-14.09.2026: Isla Mae, Elodie Beaumont, Adrien Morel,
   Dr. Vincent Wallace, Dylan Cooper, Blair William), hat Okt./Nov. eine
   grosse Testwelle gefahren (staerkste nur 5.861 euReach, nichts ueber
   10k), und ist dann am 10./11.11.2026 ein zweites Mal gemeinsam
   abgeschaltet. Seit 01.-05.12.2026 laeuft nur noch vivealthea.com NL/BE
   mit Mundgeruch-Gel (5.861) und Magnesium-Kniecreme (3.659), beide
   unter 10k. **Wichtiger Lead:** Page "Isla Mae" wirbt jetzt nur noch
   fuer za.dailywellnesssa.com/thyrovia (Suedafrika, kein euReach) -
   das Netzwerk verlagert Volumen nach ZA, interessant fuer Valltrexo,
   nicht fuer die EU-Suche.
3. **Teilweise reaktiviert, aber ohne Treffer ueber 10k:** welnessafit.
   com (NL/BE, testet seit 08.09.2026 laufend neue Produkte ueber die
   Pages Ans & Piet/Joke & Willem/Het Klinisch Welzijnsrapport/
   Nederlands Gezondheidsportaal, u.a. Ableger prostavita-q/inhalemax-r2/
   uronex-r2/arterion-w3/optivara-q/cardiflow-q/voltaris, alles sehr
   wenig Reach, nur Dentelle und Pulmora-Q als Videos ueber 10k),
   castalux.com (FR, Page "Prévention avec Carole" mit 50 aktiven Ads,
   aber nur Microvia/Marivo, beide schon bekannt), zenicx.com (testet
   jetzt vorwiegend in den USA, fuer EU-Suchen nicht mehr relevant).

**Dedupe/Ausschluss-Ergaenzung:** Enodent (ceravix.com, IT/ES, bis
35.881) ist Prothesenhaftung, dieselbe Produktart wie Microvia/Dentelle/
DentuLock/Affinera, eigener Funnel 404, damit der offene Watchlist-Punkt
erledigt. bodynity.com/"Svensk Hälsoshop" erneut als Zombie-Ad bestaetigt
(250 "aktive" Ads, aber 0 Reach-Zuwachs in 7 Tagen, Abschnitt 22.2).

**Fuer kuenftige Wellen:** Ein "Stillstand" in diesen Netzwerken ist ab
jetzt nicht mehr blind als tot zu behandeln, sondern per Domain/Page-
Mining zu pruefen, ob eine Page-Migration stattfand (neue Pages ab
September 2026 anlegen-Datum pruefen, nicht nur alte Page-IDs).

Watchlist: vivealthea.com NL/BE (Dulcie/Hypatia/Dr. Willem de Groot) am
16.12.2026 nachmessen, neue vanna-Pages auf weitere EU-Neustarts am
16./23.12.2026 pruefen, welnessafit-Ableger ebenfalls am 16.12.2026.

### Welle 113 (09.12.2026): Karpaltunnelsyndrom/Handgelenk-Gadget EU-weit

**0 Kandidaten.** Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK, UK/IE) und Teil 2
(IT, ES, FI, NO, PT, PL, EL, RO, CZ, HU) beide leer. Zusammen mit der
schon leeren Welle 81 (EMS) und dem FR-Fund "canal carpien" aus Welle 23
jetzt dreimal belegt.

**Funde, alle inaktiv/Brand:** Neroo Flow (DE, Rotlicht/Infrarot-Wrap,
nerooflow.com, Brand-Domain, nur Video, lastSeen spaetestens 18.09.2026),
TheraWrap/Treatwave (NL/UK, Rotlicht-Wrap, Shopify-Brand, Funnel 404),
HandRevive (EN EU-weit, Waerme/Kompression/Vibration, Mehrprodukt-Senioren-
Shop, nur 3 Ads ueber 10k und alle inaktiv seit 09.09.2026), diverse
Kompressionshandschuh-Brands (vitavix.de, orthotal.com, Preisol). In
Teil 2 nur ein wachsender EN-Angle ohne EU-Bild-Ad: kovaria.com/
"Dr Michael James" (Video 197.482 euReach, waechst noch, aber euReach
bei den Bild-Ads null, Shopify, kein Funnelish).

Watchlist: nerooflow.com/treatwave.co/handrevive.com/kovaria.com fruehestens
Januar 2027 neu pruefen (lastSeen within 14). HeatGlove (luganoworld.com)
bleibt auf bestehender Watchlist, nachmessen 15.12.2026.

Fazit: Karpaltunnel/Handgelenk ist EU-weit eine Brand-/Shopify-Nische mit
nur zwei stillgelegten Funnelish-Betreibern (Neroo Flow, Treatwave), kein
aktueller Kandidat.

### Welle 114 (09.12.2026): Reisekrankheit/Kinetose/Uebelkeit EU-weit

**0 Kandidaten.** Teil 1 (DE/AT/CH, NL/BE, FR, SE, DK, UK/IE) und Teil 2
(IT, ES, FI, NO, PT, PL, EL, RO, CZ, HU) beide leer, ohne Datumsgrenze
gemessen (zeigt den gesamten Funnelish-Bestand, nicht nur ein Fenster).
**Die Nische hat EU-weit keinen einzigen Funnelish-Funnel**, weder aktiv
noch archiviert. Gegenprobe ohne Funnelish-Filter zeigt reichlich
Werbung, aber ausschliesslich von Marken/Apotheken/Handel: sea-band.de,
etos.nl, reformhaus.de, lestroischenes.com/Petit Chêne, conceiveplus.eu,
natuurgezond.nl/Wapiti. Einziger Funnelish-Treffer ueberhaupt ist
MigraOff/healthylabco (Roll-on, nur AU/CA/GB/NZ/US, euReach null, Video,
inaktiv seit 10.09.2026, Page 20.350 Likes, Brand-Verdacht), kein EU-Markt.

**Methodenfalle notiert:** adText/Keyword-Suche mit "car sickness",
"bilsjuka", "køresyge" holt vor allem Hunde-Autositze herein, fuer diese
Nische ungeeignet.

**Watchlist:** Nische ist saisonal (Fruehjahr/Sommer), erneut pruefen ab
Februar 2027.

Fazit: Reisekrankheit/Kinetose ist EU-weit eine reine Marken-/Handels-
nische ohne jeden Dropshipping-Funnel, aktuell und saisonal unpassend
fuer Dezember.

**Welle 115 (09.12.2026): Bruxismus/Zaehneknirschen/Kieferverspannung
EU-weit, 0 Kandidaten.** Funnelish-Laeufe einzeln je Markt in DE/AT/CH,
NL/BE, FR, SE, FI, UK/IE (stellvertretend IE, GB-Ads haben keinen
euReach), DK, ES, IT, PT, PL, EL, RO, CZ, HU, dazu Keyword-Gegenproben
ohne Funnelish-Filter und Netzwerk-Mining ueber gefundene Shop-Domains.
In keinem der Maerkte existiert ein Bruxismus-Funnel auf Funnelish, die
Nische wird ausschliesslich von Shopify/WooCommerce-Markenshops und
Zahnkliniken bedient. Ausgeschlossene Grenzfaelle: Jawrest Daily (DE,
jawrest.de, Shopify, staerkste Ad 210.607 aber Start 09.06., ausserhalb
Fenster), Bruxless (FR, Dauerlaeufer seit 03/2025), Rest Up (NL,
restup.nl, Mehrprodukt-Marke, inaktiv), Nattelyst Grind Guard (DK,
WooCommerce-Brand, waechst aber kein Funnelish), Antibite (SE/DK, Brand
seit 2016), Oralshield (IT, B2B fuer Zahnaerzte), SnoreShield/DORMIPRO/
Narskis/Narskuttelu (Schnarch-Nebenangle oder Dachmarke). Keyword-Fallen
dokumentiert: "knirschen" holt Knie-Ads, "Kiefer" holt Akne-Ads
(alexeve), "ATM" holt Uhren-Werbung, "bitje" holt Schrauber-Bits.
Watchlist: Nattelyst Grind Guard DK (+42.712 Reach in 7 Tagen, falls als
Funnelish-Klon nachgebaut), Jawrest Daily DE (neue Bild-Tests seit
22.10./06.11.2026, noch unter 5k). Nachmessung 16./23.12.2026.

**Welle 116 (09.12.2026): Migraene/Kopfschmerzen-Nische EU-weit, 0
Kandidaten.** Gesucht in DE/AT/CH, NL/BE, FR, SE, FI, UK/IE, DK, ES, IT,
PT, PL, EL, RO, CZ, HU, je Markt einzeln, dazu Geraetetyp-Keywords in 11
Sprachen, ein Lauf ohne Funnelish-Filter und ein Saisonfenster-Lauf.
Alle bisher bekannten Funnelish-Migraene-Funnel (Otizen/otizen.it,
Neurva/sundhedsblog.com, NeuroEase/stilso.com, Sienara, NeckEase/
vitaloreal.com, HeadHush-MigraCool/urban-lovelle.com, migracalm/
rubelena.com) sind seit 05. bis 14.09.2026 inaktiv und liegen unter
3.000 euReach, passt zum bekannten September-Stillstand. Was es sonst
in der Nische gibt, ist Brand/Shopify ohne Funnelish: Soemni Ring
(somni-ring.com, Dauerlaeufer seit 13.02.2025), Filtervision Migraene-
brille (filtervision.nl, Shopify-Produktseite, staerkste Ads nur knapp
ueber 10k aber ausserhalb Fenster), Sister Feel Kuehlstirnband (fr,
Brand), moyumiaa.com Akupressur-Kopfmassierer (185.409 Reach, Shopify,
nur Video, inaktiv), Zeniva Migraenring (mirano.se, unter 10k). ReliVia/
maicona.com ist Dupe, steht laut Welle 111 schon in Produktfunde.
Keyword-Fallen: "Kopfschmerz"/"huvudvärk" ohne Funnelish-Filter ziehen
vor allem Potenz-Ads (Nebenwirkung) und Nackenkissen-/Brillen-Brands an,
kein brauchbarer alleiniger Suchweg. Watchlist: Otizen (otizen.it, IT,
einziges Funnelish-Produkt mit passendem Geraetetyp, pruefen sobald das
Netzwerk wieder anlaeuft), Filtervision (filtervision.nl, NL, falls
Bild-Ads vom 04.11. ueber 10k steigen oder ein Funnelish-Betreiber
nachzieht), moyumiaa.com (belegt Nachfrage mit 185k Reach, aber kein
Funnel). Nachmessung 16.12.2026.

**Welle 117 (09.12.2026): Page-Gegenprobe v5 EU-weit, 0 Kandidaten.**
Vier Durchgaenge je Markt (Pages nach Technologie funnelish sortiert
nach Reach-Zuwachs/Anlagedatum, Jungpage-Sweep wie Welle 74, Pages ohne
Technologiefilter als Umweg um die Funnelish-Tag-Verzoegerung) in
DE/AT/CH, NL/BE, FR, UK/IE, SE, FI, DK, ES, IT, PT, PL, EL, RO, CZ, HU.
Bestaetigt wie Wellen 59/74/87/107: neu angelegte Pages mit starkem
Reach-Zuwachs sind durchweg Shopify/WooCommerce-Brand-Fronten oder
gesperrte Nischen, kein neuer Funnelish-Betreiber mit Bild-Ad in
erlaubter Nische. Neue Page-Ableger bekannter Netze zum Wiedererkennen:
"Ganzheitliche Hautpflege 50+" (1267087526477443, mellow NOIR-Front),
"Der Stoffwechselratgeber" (1441272629071098, tryteravia.de, Blutzucker
gesperrt), "Vorsorge Ratgeber" (1493427113853521, vusilia.de/Knovita,
Potenz-Angle), "Dr. Evelyn Hartwell" (1462022340325135, trygenevamd.com
Dachmarke), "Dr. Allan Whitaker" (1323644204176030, getvoana.com, nur
Nicht-EU), "Rotafix Ufficiale" (1410435512155379, Rotafix-Dachmarke),
"Dr. Michele Verdi" (1409976875528431, vertaline.it/SleepRest+AirVex,
Brand und nur Video), "Leven met een hoge bloeddruk" (1311783875340514,
go.thyrawell.com, Brand-Verdacht, nur Video), "Nuvivorio" (1424563030735825,
try.nuvivor.com/Arthyra, Gicht, unter 10k und inaktiv). PT/PL/EL/RO/CZ/HU
weiterhin ohne jeden eigensprachigen Funnelish-Bestand, auch ohne
Reach-/Format-/Datumsfilter, diese sechs Maerkte vor Januar 2027 nicht
erneut per Page-Gegenprobe pruefen. Watchlist: Thyrawell Blutdruck-
Hibiscus (NL/BE), Arthyra Gicht (FR), vertaline SleepRest/AirVex (IT,
falls Bild-Ads mit EU-Reach nachkommen). Nachmessung 16.12.2026.

**Welle 118 (09.12.2026): Haemorrhoiden-Nische EU-weit, 0 Kandidaten.**
Gesucht in DE/AT/CH, NL/BE, FR, SE, FI, UK/IE, DK, ES, IT, PT, PL, EL,
RO, CZ, HU. Fast der gesamte Funnelish-Bestand der Nische hat lastSeen
zwischen 05. und 10.09.2026, seitdem laeuft in keinem Markt ein neuer
Haemorrhoiden-Funnel. Die Nische ist bei J9 bereits fuenffach belegt:
HaemorFrei (JA, Produktfunde Z.19/vita-trends.com), HemoFri (meloina),
Rectafix/Hemora (hyalora/mypurecosmetica/ethoraltd.com), Hemara
(hverdagskomfort.dk, daraus J9s eigenes Hemara) und Healvix (NEIN,
Dauerlaeufer, Netz hinter HaemorFrei: sorialy.com, vitalaura.dk,
zenicx.com, sundhedsblog.com, bodynity, try.evolve-paris.fr/hemovia).
Formule H (holystrom.com, FR) bleibt NEIN, Supplement und Dauerlaeufer
seit 10.07.2025. Ausgeschlossene Einzel-Ad-Grenzfaelle (alle nur 1-2
Ads ueber 10k oder ausserhalb des Fensters): norveli.com, zlav.de,
luvanelle.com/HemoRelief, glavium HemoHeal, ceravix hemcure, vyensa
hemorelief, velvata ReliefMist, beautivee hemocure, maicona AamFix,
hebratis tavren, fenaline HemRelief, chevanti hemroidvrij, bewegungsmeister
HemoEase. Keyword-Falle: UK "piles" trifft "pile of pillows". Apotheken-
Brands ActiProct (oloapteekki.fi) und Peristeen (Coloplast) sind keine
Kandidaten. Watchlist: mein-vitalmagazin.de (Page Vital Magazin, Copy
identisch mit Brand marien-apotheken.de, neue Video-Welle seit 27.11.2026,
noch keine Bild-Ad). Nachmessung erst bei einer neuen Start-Welle, nicht
vor Januar 2027.

**Welle 119 (09.12.2026): Sechste Rotation Bedingung-1-Refresh EU-weit,
0 Kandidaten.** Lief am selben Tag wie Welle 97/98 (fuenfte Rotation),
misst also keine echte Veraenderung, bestaetigt nur den bekannten Stand.
In DE/AT/CH, NL/BE, FR, UK/IE, SE, FI, DK, ES, IT, PT, PL, EL, RO, CZ,
HU kein neuer Funnelish-Funnel und kein Produkt, dessen Bild-Ads jetzt
erstmals ueber 10k liegen. Neue Domain fuer die Nein-Liste:
gesundimaltermagazin.de (COPD/Kurzatmigkeit "Vitalung", Page seit 2023,
1.354 Likes, Dauerlaeufer seit 25.07.2025, aktuelle Ads 09.09.2026,
ausserhalb aller drei Fenster, Brand-Verdacht "Hergestellt in
Deutschland"), snoli.it (Seiden-Kissenbezug, Shopify, Textil ohne
Painpoint) und vallera.store (Schmuck, Shopify, kein Painpoint).
Methodenhinweis: der Filter "ended within 14" liefert in AfterLib auch
noch aktive Ads, ein Bedingung-2-Lauf muss lastSeen/activeDuplicates
zusaetzlich pro Ad pruefen, reicht als alleiniger Filter nicht.
PT/PL/EL/RO/CZ/HU weiterhin ohne eigensprachigen Funnelish-Bestand.
Naechster Refresh dieser Maerkte erst zu den bereits gesetzten
Watchlist-Terminen (grosse Maerkte ab 15./16.12.2026, kleine Maerkte
nicht vor Januar 2027), nicht als eigene Welle am selben Tag wiederholen.

**Welle 120 (09.12.2026): Schwindel/Vertigo-Nische EU-weit, 0
Kandidaten.** Gesucht in DE/AT/CH, NL/BE, FR, SE, FI, UK/IE, DK, ES,
IT, PT, PL, EL, RO, CZ, HU. Die Nische ist EU-weit entweder durch die
SteadyEar/EarEase-Roll-on-Familie besetzt (Svimro/hverdagskomfort.dk,
VertiClear, SpinFree, Tinnix/castalux.com, EarEase/ceravix.com, alle
seit 09/2026 inaktiv, Dedupe Funnel Sheet NLBE liodall.com/SteadyEar)
oder durch englische Video-Dauerlaeufer (Vitelia/tryvitelia.com, seit
10/2025). Svimro/hverdagskomfort.dk ist Stand 09.12.2026 weiterhin
NICHT reaktiviert. Wichtiger Nebenfund: die EMS-Nackengeraet-Familie
ReliVia/CerviPulse/NeuroRelease (schon in Produktfunde) laeuft in
Spanien zusaetzlich mit einem dritten Angle "Nexora" gegen Schwindel
("vértigo cervicogénico", C1-C2, EMS 42°C), Saisonfenster 21.12.2025
bis 08.01.2026, staerkste Ad 377.345 euReach. Der Funnel mejorsaludplus.com
ist NXDOMAIN, daher kein neuer Kandidat, aber als spanischer Ad-Pool
fuer ReliVia moeglich falls der Pruefer das freigibt (appUrls
019bbd78-4f62-78ba-a62d-82b65dab932e, 019bbd78-7b89-7eb8-8f96-9df13ab52816,
019bbd76-b93b-7a79-b896-42b1b67e52b4, 019bbd7a-3b0c-7ac7-96ff-398ff0ee2403,
alle per get_ad bestaetigt). Watchlist: Senzio Vertigo-Angle
(senzio.store/pages/vertigo-senzio-adv-1, Brand-Verdacht, noch unter
4k, Nachmessung ~20.12.2026). Naechste Welle dieser Nische nicht vor
Mitte Januar 2027.

**Welle 121 (09.12.2026): Restless-Legs/Unruhige-Beine-Nische EU-weit,
0 Kandidaten.** Gesucht in DE/AT/CH, NL/BE, FR, SE, FI, UK/IE, DK, ES,
IT, PT, PL, EL, RO, CZ, HU, Nische zuvor nie gesucht. Restless Legs ist
EU-weit eine reine Brand-/Shopify-Nische (Massagegeraete, Vibrations-
trainer, Magnesium, Erdungslaken: ReliveX, restfulness.co, massagecare.fi,
vellafit.se/.fi, swellfree.co). Funnelish-Dropshipper bespielen stattdessen
nur die Nachbarnische Neuropathie/Kribbeln in Fuessen und Beinen
(NerviLux/norevaliss.com, Nerviva/hombela.com, NerveEase/svenska-reliving.com,
NervoRo/dansksundhedsfokus.dk, NerveBright-Netz), die haeufig "diabetische
Neuropathie" in der Copy nennt und damit unter die Diabetes-Sperre faellt
(phavocare.com, glowyft.co, zenara-cz.com, lumavelle.de, thedutchglow).
Alle Netzwerke seit dem bekannten September-Stillstand inaktiv. In
PT/PL/EL/RO/HU null Funnelish-Treffer, CZ nur zwei alte Video-Ads.
Keyword-Fallen: "RLS" trifft Ralph-Lauren-Produkte, "Kribbeln"/
"tintelingen"/"picotements"/"stickningar"/"neuropati"/"magnesium"
ziehen fast nur gesperrte Diabetes-Neuropathie-Ads. Watchlist:
swellfree.co (GB, Kompressionssocken, frisch gestartet, pruefen ob
IE/EU-Bild-Ad mit euReach dazukommt), restfulness.co RLS-Angle (NL/BE,
Dachmarken-Verdacht). Naechste Welle dieser Nische nicht vor Januar 2027.

**Welle 122 (09.12.2026): Osteoporose/Knochendichte-Nische EU-weit, 0
Kandidaten.** Gesucht in DE/AT/CH, NL/BE, FR, SE, FI, UK/IE, DK, ES, IT,
PT, PL, EL, RO, CZ, HU, Nische zuvor nie gesucht. Osteoporose ist
EU-weit fast ausschliesslich eine Institutionen-/Apotheken-/Shopify-
Brand-Nische (bioeg.de, osteoporosezentrum.de, drmax.it, Vibrationsplatten
wie avabeauty.se, hq-germany.com, rockerzfitness.de, alle Video/Shopify).
Der gesamte Funnelish-Bestand besteht aus genau einem echten Funnel
(JointShield, hildas-waren.de/jointshield/adv, Vitamin-K2-Angle "bringt
Kalzium in die Knochen", staerkste Ad nur 33.528 und faellt in den
September-Stillstand) plus zwei schwachen Angle-Tests (norveda.shop
Shilajit mit Osteoporose-Nebenangle, nur Video, unter 1k; CalciVitaal™
auf favelins.com, NL, nur 1 Video-Ad ueber 10k). Movira (tauriya.com/SE)
ist ein Einzel-Ad-Fund mit 384 Reach, kein Kandidat. yokunutrition.de
(Ostheoschild, DE) laeuft denselben K2-Angle ohne Funnelish, Brand-
Verdacht. Keyword-Fallen: "Osteoporose" trifft Sodbrennen/PPI-Copy
(Nebenwirkung), "Wirbelbruch" trifft "Zwerchfellbruch", "Knochen"/
"Kalzium"/"knogler"/"botten" ziehen Knie-, Kinder- und Potenz-Ads,
FR "os" ist unbrauchbar (besser "densité osseuse"). Watchlist: der
Vitamin-K2-Angle "Kalzium kommt in den Knochen an" (JointShield, Yoku,
norveda), falls neue Bild-Tests mit Reach auftauchen; avabeauty.se falls
Bild-Ads nachziehen. Naechste Welle dieser Nische nicht vor Januar 2027.

**Welle 123 (09.12.2026): Raynaud-Syndrom/kalte Haende und Fuesse
EU-weit, 0 Kandidaten.** Gesucht in DE/AT/CH, NL/BE, FR, SE, FI, UK/IE,
DK, ES, IT, PT, PL, EL, RO, CZ, HU, Nische zuvor nie gesucht. Einzige
echte Produktfamilie ist HeatGlove (beheizte Handschuhe): luganoworld.com/
heatglove/lander (NL/BE, staerkste Ad 58.064, aber Funnel am 09.12.2026
HTTP 404), glow-elle.com/warmivo, glosara-health.com, ethoraltd.com,
alle unter 10k oder tot. Bereits auf Watchlist (gezeigt.md Z.128,
Nachmessung 15.12.2026). Weitere Nachbarfunde, alle ausgeschlossen:
Varmelle-Umhang (nourifine.com, Funnel 404, nur Video), Saker-Handschuhe
(Werkzeugmarke Brand), Mervona (hebratis.com, nur 3 Tage gelaufen,
staerkste Ad 9.106, unter 10k), CalciVitaal (favelins.com, nur Video),
Thermahaven (novo-vita.de, unter 10k). Durchblutungs-/Neuropathie-
Funnels (NerveBright, Cirkulera, StepFlow, Lymféra) fallen entweder
unter die Diabetes-Sperre oder liegen ausserhalb des Fensters.
ES-Treffer mit lastSeen 21 Tage sind fast nur Lateinamerika (MX/CO,
euReach null). Naechste Welle dieser Nische nicht vor Januar 2027,
HeatGlove-Nachmessung bleibt beim bestehenden Termin 15.12.2026.

**Ads-Nachsuche Cervaris/NiskaVire (09.12.2026), Jeannines Wunsch nach
10 Ads insgesamt, Ergebnis negativ.** Auftrag: 4 weitere Ads (Ad7-Ad10)
ueber 10.000 euReach finden, zusaetzlich zu den bereits im Sheet
stehenden Ad1-Ad6 (Zeile 4). 9 Suchwege ausgeschoepft: Page-Historie
(Confort Fibromyalgie France/Auvane), Domain-Varianten, Copy-Klon-Suche,
Painpoint-Keywords mehrsprachig (DE/FR/NL/DK/FI), Rotlicht/Schaedelbasis-
spezifische Begriffe, Page-Namen-Suche. Jede Suche hasMore false. Es
existieren aktuell nur die bereits bekannten 6 Ads ueber 10.000 euReach
fuer dieses Produkt in AfterLib, keine weiteren, nichts nachgebaut (Regel
2). Copy-Klone fuer kuenftiges Dedupe notiert: flu-via.com, de.flu-via.com,
fluvora.de, vitalae-health.com, fasciane.com, evoraly.co (Fibromyalgie-
Klone), gezondpunt.nl/auv365 (Auvane-Klon). Page Confort Fibromyalgie
France ist eine umgewidmete Page (lief vorher unrelated elvamode.nl
Fashion-Ads), kein Brand. Zwei wachsende Ads unter 10k (2.413 Reach,
Start 23.11., und niedriger) koennten die Schwelle bei Nachmessung
reissen, Nachmessung 23.12.2026. Unbestaetigte Zusatzidee, noch nicht
verifiziert: dasselbe Geraet laeuft auch als Balveris mit Tinnitus-Angle
ueber elenoura.com, dort bisher keine Ads ueber 10k gefunden.

**Zweite Ads-Nachsuche Cervaris/NiskaVire (09.12.2026), Jeannines Wunsch
nach demselben Geraet unter anderen Markennamen, Ergebnis negativ.**
Auftrag: nicht mehr Ads derselben Marke, sondern Fibromyalgie-Rotlicht-
Nackengeraet mit demselben Angle unter komplett anderem Betreiber finden.
Gefunden und vom produkt-pruefer alle mit NICHT UEBERNEHMEN geprueft:
Noova Triple RedLight Pro (noovahealth.com, GB, Page "Wellness Magazine
Over 50"), Geraet und Angle fast identisch ("calm the pain alarm at the
base of your skull"), aber euReach bei GB-only-Ads immer null, also nicht
belegbar, zudem Shopify-Produktseite ohne Advertorial, alle Ads inaktiv.
Kommt nur als Copy-Inspiration in Frage (Entscheidung bei Jeannine), nicht
als Ad-Beleg. Vitality MagicPro 2.0/3.0 (myvitality.store) ist eine
bestaetigte Dachmarke (45 SKUs, bereits NEIN in gezeigt.md Z.120), hat
trotz hohem Reach (bis 97.506) kein Rotlicht und anderen Angle (Schwindel/
Vagusnerv). PostuFlow SE (lavellis.com, 248.790), Cervia DK (shopcervia.se,
staerkste Ad 198.300, nicht 81.213 wie zunaechst gemeldet), Nexiva FR/BE
(castalux.com, 76.714) und Neclune DE (neclune.com, Page-Ads bis 3,8 Mio.,
Brand-Verdacht) haben alle einen anderen Angle (Nacken/Schulterblatt/
Stress statt Fibromyalgie) oder kein Rotlicht. Fazit: auch unter anderen
Markennamen existiert in AfterLib aktuell keine zusaetzliche Ad, die alle
Kriterien erfuellt. Dedupe-Notiz: Noova Triple RedLight Pro (Page-ID
1278971891969466) als GB/US-Klon desselben Geraets vormerken, falls dort
spaeter EU-Reach messbar wird.

**Welle 125 (09.12.2026): Lipoedem-Nische EU-weit, 0 Kandidaten.** Gesucht
in DE/AT/CH, NL/BE, FR, SE, FI, DK, ES, IT, PT, PL, EL, RO, CZ, HU, jedes
Land einzeln, Nische zuvor nie gesucht. Lipoedem im engen Sinn laeuft EU-
weit fast nur ueber Shopify-Leggings-/Kompressions-Brands (getjolt.fr,
Caprienne, Gymfit, Loods CelluFit, Cellumove, Lipoelastic) und ueber
IT-Pharma-Arbitrage-Supplement-Domains (pharmacyherb, herblabpharma,
herbalyvenza, herbenthesia), nicht ueber Funnelish. Die Funnelish-
Nachbarnische "geschwollene Beine/Lymphe" besteht aus zwei toten
Familien: StepFlow/CircuLind/SwellClear/SwellFree/SwellEase (glosella.com
und nevygalleria.com beide 404, Dauerlaeufer seit 06.05.2025) und Lymfera
(lushid, berkina, serenwell, evia-uk, oroheal, Original nuflos.com,
inaktiv seit 08/2026). Mehrere Saisonstarts (revitasana LymphaFlow 03.01.,
velvata Lymphora 01.01., clevyva swell 09.01., ceralia Legging 02.01.2026)
fallen knapp aus dem strengen Nov/Dez-Fenster, zwei davon zusaetzlich mit
totem Funnel (velvata, clevyva beide 404). Offene Frage an Jeannine, noch
unbeantwortet: zaehlt ein Start in der ersten Januarwoche noch als Saison-
fenster? Keyword-Falle: "lymfödem"/"edem"/"oedem" trifft oft fremde
Nischen (Schilddruese, Prostata, Neuropathie). RO wird von AfterLib seit
Ende 08/2026 nicht mehr erfasst, HU-Sprachtag seit 02/2025 eingefroren.
Watchlist: Lymfera-Copy-Vorlage und StepFlow-Familie, falls frische Ads
auftauchen. Naechste Welle dieser Nische nicht vor Januar 2027.

**Welle 124 (09.12.2026): Wechseljahre/Menopause EU-weit, 0 Kandidaten.**
Gesucht in DE/AT/CH, NL/BE, FR, SE, FI, DK, ES, IT, PT, PL, EL, RO, CZ,
HU, jedes Land einzeln. Bestaetigt und vertieft das Nullergebnis aus
Welle 86. Jede Menopause-Produktfamilie mit Bild-Ads ueber 10k ist
Dedupe, Dauerlaeufer von vor November 2025, oder Brand: VitalRing/
HarmoRing (bewegungsmeister.de, prodigyberlin.de, "Meno-Tipps mit Mia",
"Wechseljahre mit Elena", J9 hat es schon), Oceaura-Oel-Familie
(trymori/revuxa/vevaro/ellanza/heliness/luminlife, J9 hat es schon),
HairRevive-Familie (sunuris.com, essentell.com, flowwearing.com,
novo-vita, Dauerlaeufer seit 21.10.-27.10.2025), revivher (Intimtrockenheit,
ausserhalb aller Fenster), marien-apotheken.de (Brand). Keyword-Fallen:
"estrogen"/"hormoner"/"Hormon" trifft EU-weite englische Brand-Ads
(GroundingWell, Trybello, Zephta, Bloomin, Skincu, Wellnessnest/AgeAura,
Allfemme, Ultradries) sowie fremde Nischen (Naegel, Haare, Libido).
Page-Namen sind kein Nischenbeleg: Page "Mission Wechseljahre" (4,79 Mio.
Reach) faehrt spanische IPL-Haarentfernungs-Ads, Page "Wechseljahre mit
Elena" faehrt VitalRing. Grenzfaelle ohne Kandidatenstatus: MenoBelly
(magazin.thevitalist.co/menobelly-2, naturmedizinwissen.info, Page
"Balance in den Wechseljahren", staerkste Bild-Ad 32.467 Reach am
27.12.2025, aber aelteste Ad schon 17.09.2025 und seit 09.2026 inaktiv,
auf Watchlist); Metava (welnessafit.com, NL, nur 2 Ads ueber 10k, eine
nennt Diabetes Typ 2, Diabetes-Sperre beruehrt); MenoMag NL (femabel.com,
1 Ad 31.363 Reach, Start 09./10.01.2026, ausserhalb Nov/Dez-Fenster; die
ES-Variante get.fistizi.com steht in gezeigt.md bereits als NEIN);
bylinora.com/nl/haargroei-spray (1 Ad, 16.423 Reach); castalux.com/
fr-climafrais (Ventilator, 70.758 Reach, ausserhalb aller Fenster).
Ungarische Suchbegriffe hőhögyás/hőhömrohamok waren fehlerhaft
geschrieben (korrekt hőhullám), HU-Nullbefund daher etwas weniger
belastbar. Watchlist: MenoBelly, falls neue Bild-Ads mit Reach auftauchen.
Naechste Welle dieser Nische nicht vor 09.01.2027.

**Welle 126 (09.12.2026): Fersensporn/Plantarfasziitis-Nische EU-weit,
0 Kandidaten.** Gesucht in DE/AT/CH, NL/BE, FR, SE, FI, DK, ES, IT, PT,
PL, EL, RO, CZ, HU, jedes Land einzeln, Nische zuvor nie gesucht. Fast
der gesamte Funnelish-Bestand ist Video. Aktive Brands (nicht Kandidat):
Koprez (EU-weit englisch, 137.563 Likes, 4+ Mio. Reach, NL-Kopie
thedutchglow.com/voetgemak 129.556 Reach inaktiv seit 09.09.), ReliveX
(NL/BE, magnetische Einlagen, Dachmarke), PodoFlex/ouramend.es (ES,
Page "Marta Fernandez" 11.618 Likes, 37 von 39 Ads Video). PL, GR, RO und
HU haben selbst ohne Datumsgrenze 0 Funnelish-Treffer, bestaetigt
Wellen 24-26. CZ nur 1 Treffer aus 2024. FR hat mit lastSeen-14 exakt 0
Treffer. Keyword-Fallen: "voeten"/"Füße"/"pieds"/"plantar fasciitis
(englisch)"/"heel pain"/"foot pain" ziehen Neuropathie-, Nagelpilz- und
EU-weite Brand-Ads herein, "inlägg" (SE) und "jalkasi" (FI) ziehen
fremde Nischen. Watchlist: thedutchglow.com/voetgemak (Koprez-NL-Kopie,
falls Betreiber neu startet), asphea.com/FootRevive (CH, Copy-Vorlage,
euReach null), trynorva.com (FI/SE, nur 2 Bild-Ads, unter Minimum).
Naechste Welle dieser Nische nicht vor Januar 2027.

**Welle 127 (09.12.2026): Tennisarm/Golferarm/Epicondylitis-Nische
EU-weit, 0 Kandidaten.** Gesucht in DE/AT/CH, NL/BE, FR, SE, FI, DK, ES,
IT, PT, PL, EL, RO, CZ, HU, jedes Land einzeln, ohne Datums- und Reach-
Grenze (gesamter Funnelish-Bestand). Es existiert in keinem Markt ein
einziger Funnelish-Funnel zu dieser Nische. Sie laeuft ausschliesslich
ueber Shopify-Sportmarken, fast nur Video: Jumperband (DE/AT/CH, 2,1
Mio.), Floky NO STRAIN/Elbow Support (ES/IT, 265-326k), PadelGuard Elbow
Brace (NL/BE/EU, 10.074 Likes, Bild-Ad 76.653 ausserhalb aller Fenster),
CourtX Coudière Padel (FR/BE/CH), Vamos Strap, Bauerfeind, RocketGrip,
Kensui. Der einzige EU-weite Funnelish-Treffer ist GroundingWell
(Erdungsmatte, Brand, Start 19.01.2026, ausserhalb aller Fenster).
Keyword-Fallen: "Ellenbogen"/"elleboog"/"coude"/"gomito"/"codo" ziehen
Psoriasis, Wollläden, Restaurants und Behoerden-Pages; "Unterarm"/
"onderarm"/"avant-bras" ziehen Haarentfernung; "RSI" und "tendinite"
unbrauchbar; "elbow" (englisch) zieht Nagelknipser-Produkte. Muster
passt zu Welle 113 (Karpaltunnel). Watchlist: Padel-Ellenbogenbandage,
falls ein Funnelish-Betreiber den Angle mit Bild-Ads nachbaut. Naechste
Welle dieser Nische nicht vor Januar 2027.

**Welle 128 (09.12.2026): Netzwerk-Mining castalux.com komplett, 0
Kandidaten.** castalux.com faehrt nur FR/BE, in keinem anderen EU-Markt
eigener Bestand. 31 Produktpfade/Produkte vollstaendig durchsucht, keine
Dachmarke sondern ein Betreibernetzwerk (eigene ™-Namen pro Produkt,
Domainwurzel 404 "Parked Domain", fuenf Fake-Persona-Pages: "Prévention
avec Carole", "Lugn & Livskraft", "Thérapies de Mamie", "Det Naturliga
Steget", "Naturlig Vagledning", Schwesterdomain luvaluxe.com). Seit
08.-10.09.2026 fast komplett still, Traffic fiel August 53.252 auf
Oktober 9.017, davon 43% Brasilien (Hypothese: Umzug Richtung BR). Nur
noch 2 aktive Pfade: Microvia (fr-mic, schon JA Produktfunde Z.18) und
Marivo (fr-mrv, schon NEIN gezeigt.md). Alle anderen Produkte ausge-
schlossen: Dedupe (Nexiva/Nexora = ReliVia/CerviPulse-Familie, Arterion,
Tinnix, Ozempil, Alko Stop schon bei J9), gesperrte Nische (Diabecheck,
Ceylan, DermaFlow = Blutzucker/Diabetes), Haushalt/Elektronik/Garten
(ClimaFrais, EcoHeat, VoltSaver, FreeCast/SmartHome, FreshZone/Clareo,
BurnRoot), oder unter 10k/nur Video/ausserhalb aller Fenster (TheraPulse,
Pluune, Fluvélia, Revair, SinusGuard, Velmira, OrthoFlow, VeinCalm,
ÉquiLibre, VesiCalm, NerveMag, ThermoSoulage). Hinweis: skandinavische
Ableger derselben Produkte laufen unter anderen Domains (hombela.com,
luscira.com, tauriya.com, luchique.nl). FreshZone/Clareo hatte echten
Saisonstart (azeluna.com DE/AT, 232.998, Dezember 2025), faellt aber
unter Haushalt/Abschnitt 27 raus, Watchlist falls Jeannine das aendern
will. VesiCalm (Blase, 5 Bild-Ads bis 56.213, Juli 2026, Funnel lebt)
koennte als Ad-Pool zu Elurica/FloSecure (Zeile 6) passen, noch nicht
per Produktabgleich geprueft. castalux.com ist damit als Modus-neu-Quelle
vollstaendig abgegrast, Suchrezepte Z.1721 bestaetigt. Naechste Pruefung
erst bei neuen Ad-Starts auf der Carole-Page.

**Welle 129 (09.12.2026): Schulterschmerzen/Frozen Shoulder-Nische
EU-weit, 0 Kandidaten.** Gesucht in DE/AT/CH, NL/BE, FR, SE, FI, DK, ES,
IT, PT, PL, EL, RO, CZ, HU, jedes Land einzeln. Einzige frische aktive
Schulterkampagne EU-weit ist Rotafix (IT, 2 Pages "Rotafix Ufficiale"
und "Rotafix in Offerta"), bereits als Dachmarke NEIN gefuehrt. Sonst
nur Dachmarken/Brands (GroundingWell, ReliveX, ZYVO/schlafkissen-
testsieger, marien-apotheken, Komforten, Saker) oder Video-Dauerlaeufer.
Magnesium-Schulter-Copyfamilie (berizen.com, try.brenoro.com/nervacalm,
try.zenicx.com/nervacalm, vita-weiss.ch, viarazen.it) ist der einzige
wiederkehrende Schulter-Angle ueber mehrere Maerkte, lief Sommer/Herbst
2026 mit 16k-34k Reach, wird im November 2026 mit Reach unter 3k neu
getestet, Watchlist, Nachmessung in 2-3 Wochen (~23.-30.12.2026).
Watchlist auch BracePro (breathaze.com/Lander-BracePro, NL/BE, Page
"Jouw Dagelijkse Zorg", 2 Video-Ads im Saisonfenster bis 94.949, falls
Video-Ausnahmen je zugelassen werden). Keyword-Fallen: generische
Schulter-Begriffe ziehen Nacken-Funnel (Nexiva/Cervira), BH-Produkte
und fremde Nischen herein. Naechste Welle dieser Nische nicht vor
Januar 2027.

**Welle 130 (09.12.2026): Ekzem/Neurodermitis-Nische EU-weit, 1 UNKLAR-
Kandidat.** Gesucht in DE/AT/CH, NL/BE, FR, SE, FI, DK, ES, IT, PT, PL,
EL, RO, CZ, HU, jedes Land einzeln. DermUltra (NL/BE/FR) ist schon
bekannt (Client Success Sheet Z.23) und alle Funnel tot (zanondo.com,
clevyva.com, spryluxe.com, revuxa.com alle 404). Neuer Kandidat
DermaBoost (NL/BE, FI) kam ins Sheet Produktfunde Zeile 23, Urteil
UNKLAR: Funnel offer.woopaly.com/dermaboost/adv1 lebt und ist laut
Quelltext Funnelish, AfterLib taggt Ad/Page aber nur Shopify (Tag-gegen-
Seite-Widerspruch wie Abschnitt 13, umgekehrt). Betreibernetzwerk
woopaly.com: Fake-Persona-Page "Jessie Gonzales" (7 Likes, seit 13.10.25),
12 eigene TM-Produkte (Firméa, Dermica, Relivra, Soleil Drops, Fungéxa,
DermaBoost), Firméa ist bei J9 schon aus diesem Netz gebaut (FI Z.81).
Dritte Ad laeuft ueber Page "Verywell Health By Dr. Hyman", die zwei
fremde echte US-Namen (Medienmarke + Arzt) nutzt und zum FreshHush-Netz
gehoert (elara-essence.com/zynvora-shop.com/tomanolar.com), Impersonation-
Risiko, diesen Namen nie nachbauen. Methodisches Learning: lastSeenAt
einer Ad kann Monate nach dem page-weiten Stopp liegen (Recrawl-
Artefakt), vor Laufzeitaussagen immer get_page_ad_history pruefen.
Oestliche Maerkte (PL/EL/RO/CZ/HU) weiterhin ohne eigensprachigen
Ekzem-Bestand. Naechste Welle dieser Nische nicht vor Januar 2027.

**Welle 131 (09.12.2026): Vitiligo/Pigmentverlust-Nische EU-weit, 0
Kandidaten.** Gesucht in DE/AT/CH, NL/BE, FR, SE, FI, DK, ES, IT, PT,
PL, EL, RO, CZ, HU, jedes Land einzeln. Vitiligo laeuft EU-weit nicht
als lokalisierter Funnelish-Funnel, sondern nur als englische Shopify-
Produktseiten mit Persona-Pages ("Dr. ..."), fast nur Video: Herbal
Vitiligo Cream-Familie (Ceoerty/Tiworld, selyneslab.com, genevamd.com,
trygenevamd.com = Dachmarke Welle 117, barebeau.com), Viticlear Pro,
VitiCalm, Cvreoz/LOVILDS (alle inaktiv, teils 6-stellige Reach-Spitzen
bis 565.929, aber Video/Shopify ohne Funnelish). Einziger echter
Funnelish-Vitiligo-Funnel EU-weit ist Elanora (orviene.com/elanora-dk,
DK, nur 1 Bild-Ad, 1.730 Reach) und Toneva (mynuvira.ch, CH, euReach
dort immer null, ueberwiegend Video, Variante auch FI via vorr.nl).
Vitiligo-Organics ist Brand (28.363 Likes). AfterLib vergibt das
Funnelish-Tag laut Welle 87/101 oft erst 3-4 Wochen verzoegert, daher
erst nach Wartezeit erneut pruefen. Keyword-Fallen: "weisse/helle
Flecken" zieht Zahnaufhellung/Zahnspangen/Selbstbraeuner, "Pigment-
stoerung" zieht Pigmentflecken (Welle 70, falsche Richtung), "witte
plekken" zieht Unkrautmittel, "plaques blanches" zieht Schuppen/
Mauersalpeter. Brauchbar nur: Vitiligo, Weissfleckenkrankheit,
Repigmentierung, Depigmentierung, Melanozyten, leucodermie. Naechste
Welle dieser Nische nicht vor Januar 2027.

### Welle 132 (09.12.2026): Lippenherpes/Fieberblaeschen EU-weit, 0 Kandidaten

Alle 11 Maerkte separat geprueft (DE/AT/CH, NL/BE, FR, SE, FI, DK, ES, IT, PT,
PL, EL, RO, CZ, HU). Ergebnis durchgehend negativ, selbst ohne Datums- oder
Reach-Grenze.

**Kernbefund:** Der gesamte Funnelish-Bestand zu Herpes/Lippenherpes ist
praktisch leer. Herpes-Traffic auf Meta laeuft fast ausschliesslich ueber
englische "Herpes ist ein Parasit"-Kuren mit Genitalherpes-Angle, als Video
auf Shopify (bw.muvost.com, bw.cynoen.com, bw.kenust.com, bw.esvavita.com,
sabellife, purelynutrient, tryalora), nicht als lokalsprachiger
Advertorial-Funnel. Geraete, Patches oder Sticks gegen Fieberblaeschen kommen
in AfterLib ueberhaupt nicht vor.

**Teil 1 (DE/AT/CH, NL/BE, FR):** reine Brand/Apotheken-Nische. SoreFix (NL,
170.390 Reach) ist Retail-Brand bei Kruidvat/Etos. SOS Lippenherpes Gel (DE),
Doppelherz (AT), Compeed/Farmaline (BE, Apotheke+Brand), Puressentiel (FR,
1,33 Mio. Likes) sind alle etablierte Marken. Kein Funnelish/Dropshipping-
Operator in keinem der 6 Maerkte gefunden, auch ohne Datums-/Reach-Limit.
SoreFix als Nachfrage-Beleg geflaggt: 566.070 historische Reach ueber eine
2024er Carousel-Ad, aber bisher kein Funnelish-Konkurrent, der den Angle
kopiert hat.

**Teil 2 (SE, FI, DK, ES, IT, PT, PL, EL, RO, CZ, HU):** 17 Herpes-Begriffe in
allen Sprachen gesucht, ohne Land-/Datums-/Reach-Grenze: 30 Ads gesamt,
hasMore false, das ist der volle Funnelish-Herpes-Bestand EU-weit. Kein
einziger Treffer ist ein EU-Lippenherpes-Funnel (siehe Ausgeschlossen-Tabelle
im Agentenbericht: niva-trends.com/lumivex SE Zahnfleisch, vita-maple.com/
ElloraCA nur Kanada euReach null, taste-zenith.com gesperrte Nische Potenz).
Gegenprobe pro Land ohne Funnelish-Filter (ab 25.10.2025): in IT nur Marken/
Apotheken (sensefit.shop, Bioceutica Milano, Biomed, Fitomedical), in den
uebrigen 10 Maerkten durchgehend 0 Websites. PL/EL/RO/CZ/HU bestaetigt
weiterhin ohne eigensprachigen Funnelish-Bestand zu dieser Nische (Linie
Wellen 24-26 fortgesetzt). RO-Einschraenkung bestaetigt: AfterLib nimmt seit
Ende 08/2026 keine neuen RO-Ads mehr auf (Welle 25), frische RO-Ads sind
deshalb gar nicht messbar.

**Keyword-Fallen:**
- "munsår" (SE) trifft Zahnfleisch- und Bleaching-Copy.
- "opar" (CZ) taugt ohne Länderfilter nicht.
- "cold sore" wird in Einzelwoerter zerlegt und trifft "cold" plus "sore"
  (Raynaud, Knie, Erkaeltung).
- "labial" trifft Henna- und Micro-Labial-Kursanbieter sowie spanischen
  Lippenstift.
- "lèvre"/"fièvre" (FR) ziehen Lippen-Vergroesserung/Haarentfernung bzw.
  einen Potenz-Spray.
- "Bläschen" (DE) zieht Wasserstoff-Tabletten/Lungenprodukte.

**Watchlist:** entfaellt, kein beobachtbarer Funnelish-Ansatz vorhanden.
SoreFix bleibt reiner Nachfrage-Beleg (kein Kandidat, nur Hinweis auf
moegliche Marktluecke). Naechste Pruefung nicht vor Februar 2027
(Fruehjahrs-Saison fuer Lippenherpes, Sonne), nicht nach dem sonst
ueblichen Januar-Muster.

### Welle 133 (09.12.2026): Doppelkinn/Halsstraffung-Geraete EU-weit, 0 Kandidaten

Alle 11 Maerkte separat geprueft (DE/AT/CH, NL/BE, FR, SE, FI, DK, ES, IT, PT,
PL, EL, RO, CZ, HU). Ueberschneidung mit Welle 88 (Mikrostrom-Gesichtsgeraete)
beachtet, kein doppelter Treffer gezaehlt.

**Kernbefund:** Die Nische ist EU-weit komplett ohne lebenden Funnelish-
Bestand. Die letzten Funnelish-Laeufer (RF-Geraete ueber lifetrendingdaily.com
u.a., Olavita Neck Lift, robertolabs.com Roberto LED+Mikrostrom) endeten alle
am 10.09.2026. Die Nachfrage selbst ist hoch, laeuft aber ausschliesslich ueber
etablierte Dachmarken auf Shopify, nicht ueber Dropshipping-Advertorials:
Masderm (ES, 7,1 Mio. Reach), Lico Cosmetics Neck Slim Cream (ES, 1,63 Mio.),
Nature's Finest "Hormone Fat Reset" (IT/ES/DE/SE), Chinology Kinnmaske
(248 aktive Unique Ads EU-weit), Akika V-line (IT), Soluna EMS-Halsgeraet,
Aera/Rituéa Drainage-Tools (FR), INIA Mikrostrom (ES).

**Teil 1 (DE/AT/CH, NL/BE, FR):** DE von einer Supplement-Brand besetzt
(essentialbeautydeals.de "Harmony Balance", Hormon-Kapseln, Page
Essential.beauty, 3.048 Likes/15.921 IG, seit 2021, "150.000+ zufriedene
Kundinnen"; frische Bild-Ads inaktiv, nur ein Video mit 280.078 Reach aktiv
seit 23.11.2026). AT ohne eigenen Funnelish-Bestand (nur derselbe DE-Funnel).
CH nur ein Video (mynuvira.ch/liftiva, euReach null, inaktiv seit 10.10.2026).
NL/BE/FR ohne aktuellen Funnelish-Treffer zur Nische, nur Fremdnischen
(Nackenschmerz, Ohrenschmalz, Hautanhaengsel, Armhaut-Straffung).

**Teil 2 (SE, FI, DK, ES, IT, PT, PL, EL, RO, CZ, HU):** in 9 von 11 Maerkten
war der einzige Treffer im aktiven Fenster eine fremde Anti-Aging-Ad
(skincu.com) ohne activeDuplicates. IT/PT/PL nur Keyword-Fehltreffer von
Brands (Koprez, GroundingWell, ReliveX). RO weiterhin unmessbar (AfterLib
nimmt seit 08/2026 keine neuen RO-Ads an, Welle 25). PL/EL/CZ/HU bestaetigen
erneut keinen eigensprachigen Funnelish-Bestand (Linie Welle 24/25
fortgesetzt). Eine EU-weite Nachfrage-Gegenprobe ohne Funnelish-Filter (als
reine Marktmessung, nicht als Kandidatensuche) zeigte die oben genannten
Dachmarken.

**Watchlist:** essentialbeautydeals.de "Harmony Balance" (DE/AT) nur als
Beobachtungspunkt, falls dort je eine Bild-Ad aktiv wird: aktuell reine
Video-Nische, Brand-Verdacht (eigene Kundenzahl-Behauptung, seit 2021), daher
kein Kandidat.

**Keyword-Fallen:**
- "Kinn"/"kin"/"menton" ziehen Gesichtshaarentfernung.
- "mâchoire" (FR), "mentón"/"mandíbula" (ES), "mento" (IT) ziehen
  Zahnprothesen-Funnel bzw. generische Fremdtreffer.
- "Kieferlinie" zieht Kinnpickel/Hormon-Themen.
- "cou"/"Hals"/"neck" ziehen Nackenschmerz- und Schnarch-Geraete.
- "hakan"/"hagen"/"haka" (SE/DK) ziehen Haarentfernung am Kinn.
- "slap hud … hals" (DK/SE) zieht die Koerperoel-Familie Liftara/OceAura
  (schon in Welle 71 dedupliziert).
- "papada" (ES) zieht Hormon-Supplements.
- "Liftiva" ist ein von mehreren fremden Betreibern parallel genutzter Name
  (Serum, BH, Creme, Hundebedarf), kein Hinweis auf ein echtes Produkt.

Naechste Pruefung dieser Nische nicht vor Januar 2027.

### Welle 134 (09.12.2026): Ischias/Bandscheibe/Nervenschmerz EU-weit, 0 Kandidaten

Alle 11 Maerkte separat geprueft (DE/AT/CH, NL/BE, FR, SE, FI, DK, ES, IT, PT,
PL, EL, RO, CZ, HU), gezielt auf den Ischias/Nervenschmerz-Angle, nicht auf
allgemeinen Rueckenschmerz (Abgrenzung zu Welle 51/89).

**Strukturbefund:** Jede Ischias-Produktfamilie EU-weit ist ein Dauerlaeufer,
der lange vor jedem moeglichen Fenster startete (NeuroRelief 17.03.2025,
SciaRelief/vevaro 19.08.2025, NerviFree/glimmerald 11.09.2025, SciatiCalm
05/2025, Orthogürtel 02/2025) und seit 09/2026 inaktiv ist. Frische
Ischias-Tests ueber 10k laufen fast nur als Video (drvitalex OrthoFlex Pro,
orthotal, doktoreins, SOFELA, Santevo). Der Nervenschmerz-Angle kippt fast
immer in "diabetische Neuropathie" (NerveBright-Netz, ZenuwRust, sunuris FR,
blisslins NeuroSmile/TheraPulse, glosella, hombela Nerviva, svenska-reliving
NerveEase, zynvanna) und ist damit durch die Blutzucker-Sperre (Abschnitt 19)
ausgeschlossen. Mehrfach bereits bekannte/abgelehnte Marken: SciaRelief/
Nervero (NEIN), NeuroHeal (NEIN), TheraSpine (bekannt), Komforten (bekannt),
ReliVia (schon in Produktfunde).

**Offene Frage fuer Jeannine (nicht selbst entschieden):** NerviFree
(glimmerald.com, SE) hat 4 Bild-Ads mit Start 15.11. bis 24.12.2025 (Nov/
Dez-2025-Saisonfenster), aber nur 12.480 bis 15.500 Reach je Ad, also deutlich
unter dem 50k-100k-Reach-Richtwert fuer Bedingung 3 aus dem Grossauftrag.
Unabhaengig von der offenen Methodenfrage "Bedingung 3 pro Ad oder pro
Produkt" reicht hier die Reach selbst nicht, NerviFree bleibt daher kein
Kandidat. Die aelteste Ad der Familie ist vom 11.09.2025, also laenger
Dauerlaeufer als der Saisonstart allein nahelegt.

**Markt-Einzelbefunde:**
- DE/AT/CH: einzige frische Bild-Ad eines Nicht-Brand-Funnels (CH, Nervara/
  vital-konzept.ch) ist reiner Neuropathie-Fuss-Angle, euReach null, nur CH,
  keine EU-Parallel-Ad, daher nach Abschnitt 24 keine Zeile.
- NL/BE: Watchlist thedutchglow.com/Lander-ZenuwRust (Magnesium, Neuropathie,
  9.452 Reach, +4.189 in 7 Tagen, Diabetes-Naehe in der Copy), Nachmessen um
  16.12.2026.
- FR: aktive Bild-Ads nur als Dauerlaeufer-Netzwerke (Orthevia/drvitalex,
  SOFELA, Santevo), alle mit Brand-Signal oder ausserhalb des Fensters.
- ES: OrthoFaja/norgeroots komplett ausgelesen, 18 Bild-Ads, aber nur 2 ueber
  10k und Page Bloomvita mit 17.984 Likes (Brand-Signal), seit 7 Monaten
  inaktiv, ausgeschlossen.
- PT: nur brasilianische Ads (euReach null), kein EU-Bestand.
- PL/EL/RO/HU: bestaetigt erneut keinen landessprachigen Funnelish-Bestand
  (Linie Welle 24/25 fortgesetzt). Einziger Treffer FootRelief Heel Cushion
  (spanische Copy, EU-weit ausgespielt, Video, unter 1.100 Reach).
- CZ: nur zwei tote Altfunde (2024/01-2025), beide Video.

**Keyword-Fallen:**
- Englische Begriffe ("sciatica", "nerve pain") im Laender-Aufruf liefern in
  FI/DK/IT/RO nur die Brands ReliveX und GroundingWell.
- "neuropatía" im Laender-Aufruf PL/HU trifft die spanische FootRelief Heel
  Cushion, die EU-weit ausgespielt wird.
- Spanisch ohne Reach-Filter zieht LatAm-Shops mit euReach null.
- Portugiesisch zieht ausschliesslich brasilianische Ads.

Naechste Pruefung dieser Nische nicht vor Januar 2027.

### Welle 135 (09.12.2026): Schuppen/Kopfhautjucken EU-weit, 0 Kandidaten

Alle 11 Maerkte separat geprueft (DE/AT/CH, NL/BE, FR, SE, FI, DK, ES, IT, PT,
PL, EL, RO, CZ, HU). Abgrenzung zu Welle 75 (Haarausfall/Haarwuchs) beachtet:
Kopfhaut-Begriffe treffen in fast allen Sprachen ueberwiegend Haarausfall-
Funnel, das ist Welle-75-Bestand und wurde hier nicht neu gezaehlt.

**Kernbefund:** Die einzige echte Schuppen/Kopfhautjucken-Produktfamilie
EU-weit ist ein Kopfhaut-Peeling/Formel-Klon-Kreis, der unter mehreren Namen
bei denselben Netzwerken lief: Hoegoa (FI/SE, serenwell.com/bodynity.com,
schon NEIN Produktfunde Z.14), HovedRo/Scalvera (DK, hverdagskomfort.dk/
tryhelseva.com), Psorielle/Psorelia (DE/AT, NL/BE, FR, bei glowyft.co,
elenoura.com, olethra.com, luvra.it.com), zanondo.com/scalp (NL/BE), ScalpFix
(NL/BE, luganoworld.com) und Scalpure (DE/AT, prodigyberlin.de). Alle Funnel
liefen zwischen November 2025 und September 2026 aus; die meisten sind heute
inaktiv, mehrere Funnel sind tot (zanondo.com/scalp 404, elenoura.com/
psorielle-nl 404).

**Teil 1 (DE/AT/CH, NL/BE, FR):** Grenzfaelle mit Belegen, keiner qualifiziert:
Psorielle/Psorelia (Start April bis Juni 2026, inaktiv seit August, trifft
kein Fenster); zanondo.com/scalp (7 Bild-Ads Start 17.12.2025 im
Saisonfenster, aber nur 2 ueber 10k und Funnel tot); ScalpFix/luganoworld
(nur 1 Ad ueber 10k, ausserhalb jedes Fensters, neuer Test seit 04.12.2026
noch unter 1.000 Reach); Scalpure/prodigyberlin (fast nur Video, nur 1
Bild-Ad ueber 10k, Verdacht auf Pilz-Sperre); dasgesundheitsjournal.de/
juckfre (inaktiv seit Juni 2026). CH durchgehend euReach null, nur Video.

**Teil 2 (SE, FI, DK, ES, IT, PT, PL, EL, RO, CZ, HU):** nur trybello (Brand)
oder die oben genannten toten Hoegoa/HovedRo/Scalvera-Funnel ueber 10k im
Saisonfenster, alle laengst inaktiv. PT/PL/EL/RO/CZ/HU bestaetigen erneut
keinen eigensprachigen Funnelish-Bestand (Linie Welle 24/25 fortgesetzt). ES
nur AquaBlizz-Duschfilter (Video, ausserhalb des 2-Wochen-Fensters). IT nur
Haarausfall-Dachmarken.

**Offene Frage fuer Jeannine (nicht selbst entschieden):** Faellt der
Kopfhautpilz-Angle (Scalpure/prodigyberlin, Hook "es ist ein Pilz, der auf
Ihrem Gesicht lebt"; auch wohlseinmarkt.de/clv408 NL/BE mit aehnlichem Angle)
unter die Nagelpilz/Fusspilz-Sperre aus Abschnitt 19, obwohl es um Kopfhaut
statt Nagel/Fuss geht? Ohne Klaerung bleiben beide ausgeschlossen.

**Watchlist:**
- ScalpFix (luganoworld.com/scalpfix/adv, NL/BE): neuer Test seit 04.12.2026,
  Nachmessen 15.12.2026, ob Reach hochlaeuft.
- wohlseinmarkt.de/clv408/adv (NL/BE, Kopfhautpilz-Angle): neu seit
  30.11.2026, bisher nur Video mit 69 euReach, Nachmessen 16.12.2026,
  Pilz-Sperre-Frage siehe oben.

**Keyword-Fallen:**
- "roos" (NL) zieht Rosen/Rosmarin.
- "pellicule"/"démangeaisons" (FR) ziehen Zungenbelag bzw. Haemorrhoiden/Bart.
- "Schuppen" (DE) zieht Bart, Psoriasis, Haut allgemein.
- "Kopfhaut"/"hoofdhuid"/"hårbotten"/"päänahka"/"cuoio capelluto"/"scalp"
  ziehen in fast jeder Sprache ueberwiegend Haarausfall (Welle 75).
- "mjäll" (SE)/"hilse" (FI) ziehen Tierhaar-Ads fuer Waschmaschinenreiniger.
- "caspa" (ES/PT) liefert nur gemeinsame LatAm-Ads mit euReach null.
- EN "dandruff"/"itchy scalp" ziehen in jedem Land nur trybello.

Naechste Pruefung dieser Nische nicht vor Januar 2027 (ausser den zwei
Watchlist-Terminen oben).

### Welle 136 (09.12.2026): haengende Augenlider/Lidstraffung EU-weit, 0 Kandidaten

Alle 11 Maerkte separat geprueft (DE/AT/CH, NL/BE, FR, SE, FI, DK, ES, IT, PT,
PL, EL, RO, CZ, HU). Abgrenzung zu Welle 79/109 (Augenringe/dunkle Schatten)
und Welle 88 (Mikrostrom-Gesichtsgeraete) beachtet, kein Treffer doppelt
gezaehlt.

**Kernbefund:** Die Lid-Nische hat EU-weit einen grossen historischen
Funnelish-Pool (ueber 100 gesehene Websites in beiden Teilen), der aber
komplett eingefroren ist, dieselbe Stillstandsstruktur wie Augenringe
(Welle 79/109) und Doppelkinn (Welle 133). Fast alle Funnel endeten zwischen
21.10. und 11.11.2026 (Teil 1) bzw. spaetestens 09.-10.10.2026 (Teil 2, SE
Spitze lag bereits Okt/Nov 2025). Das Produkt "LidLift/LidLyft" ist ein
Massenprodukt mit mindestens 10 parallelen Betreibern (nevygalleria, lorvado,
zantriel, sorialy, tjdeals, novo-vita, vitalityfixly, sunuris, zenicx als
LidLyft, murato, mira-andersson, kelia, melisima, zanondo), alle Dauerlaeufer
seit 2024/2025, mehrere Funnel heute tot (404: nevygalleria, tjdeals,
novo-vita, sunuris, zanondo). **Dedupe:** LidLift steht schon in "Product
Research-Team J9" Zeile 111 (Yes) und EyeLift (oylano.com) in Zeile 226, die
Nische ist intern also schon belegt.

**Teil 1 (DE/AT/CH, NL/BE, FR):** Bedingung 1/2 durchgehend 0. Einzige
Bedingung-3-Treffer (lumidam-beauty.com/b001lume DE, nur 2 Ads ueber 10k;
freudecare.com/instalid586 DE unter 10k) erfuellen das Minimum von 3 Ads
nicht. Aktive Nachfrage laeuft nur ueber Brands/Kliniken (LediBelle, Biovolen,
Cosline, Kess, Maison Cosmetics). luvra.it.com/eyeglow (FR/BE) nur 1 Ad ueber
10k, ausgelaufen 21.10.2026.

**Teil 2 (SE, FI, DK, ES, IT, PT, PL, EL, RO, CZ, HU):** staerkster
Grenzfall nevygalleria.com/LidLift (SE): 5 Bild-Ads ueber 10k mit Start
Nov/Dez 2025, aber Domain-aelteste Ad schon 30.09.2025 und produktweite
aelteste Ad (zantriel.com/lidlift) 02.11.2024, also klarer Dauerlaeufer nach
strenger Lesart, zudem Funnel heute 404. zenicx.com/lidlyft (ES) lebt noch
(HTTP 200), aber nur 2 Fenster-Ads und Dauerlaeufer seit 08.2025. PT/PL/EL/
RO/CZ/HU bestaetigen erneut keinen eigensprachigen Funnelish-Bestand (Linie
Welle 24/25 fortgesetzt).

**Watchlist:** healthsciencejournal.co.uk/LidLift (GB, ausserhalb der
EU-Maerkte, euReach immer null in GB) testet seit 01.12.2026 neue Bild-Ads.
Nachmessen nicht vor 16.12.2026, dann nur zur Beobachtung, da GB-Reach nach
der Welle-130-Regel ohnehin nie ueber 10.000 euReach zaehlt.

**Keyword-Fallen:**
- "eye lift"/"luomet" (FI) ziehen Muttermale bzw. Fremdnischen (groundingwell,
  koprez durch beliebige Wortreihenfolge).
- "hooded" im Link-Filter zieht Kapuzenmode.
- "Augenlid"/"Lid"/"ooglid"/"paupière" ziehen die Lutein-Augenspray-Familie
  (Optivara, Lutenova, zichthelder), weil deren Copy "direkt übers Lid" sagt.
- "oogleden" zieht Lunei/trockene-Augen-Nische.
- "Schlupflider" zieht Make-up und Lidstraffungs-Kliniken.
- "paupières" (FR) zieht Mascara und die Wallen/Poches-Nische.
- de-botox.com/botox-espana.com/botox-france.com (Dauerlaeufer seit 2024)
  tauchen bei jedem Lid-Keyword ganz oben auf und sind Alt-Bestand.

Naechste reguläre Pruefung dieser Nische nicht vor Januar 2027, PT/PL/EL/RO/
CZ/HU dabei gar nicht erst einplanen.

### Welle 137 (09.12.2026): Ohrenschmalz-Entferner/Ohrenreinigung EU-weit, 0 Kandidaten

Alle 11 Maerkte separat geprueft (DE/AT/CH, NL/BE, FR, SE, FI, DK, ES, IT, PT,
PL, EL, RO, CZ, HU). Abgrenzung zu Welle 38 (Hoerverstaerker) und Welle 111
(Tinnitus) beachtet, Hoerspray/Tinnitus-Dupes (HearXtreme, Tinniora, Hearvia,
EarSync, EchoPure, Audivara) nicht neu gezaehlt.

**Kernbefund:** Die Nische ist EU-weit fast reines Video-UGC ("So reinigen
Millionen Menschen ihre Ohren"). Der staerkste Saisonbeleg ist das Produkt
CleanEar/Aurix, das unter vielen Namen bei vielen Wegwerfdomains lief
(kayafeel FR 309.688, luminlife NL 156.328, femabel NL 62.243, tankade SE
301.928), aber ausnahmslos als Video. Bild-Ads ueber 10k existieren in der
Nische praktisch nicht. Der gesamte Bestand ist seit dem Netzwerk-Stillstand
vom 28.08. bis 10.09.2026 inaktiv, dieselbe Linie wie Welle 104/106/108/111.

**Teil 1 (DE/AT/CH, NL/BE, FR):** keine einzige Bild-Ad ueber 10k im Fenster.
kelia.nl/cleanears (Bild, 19.449) startete bereits 13.08.2025, ausserhalb
jedes Fensters. CH nur Video (mynuvira.ch/earclear-pp3, euReach null, Watchlist
bei Neustart mit Bild-Ads). **Hinweis zur Pruefung:** kizoora.com/oorhelder
(NL) wurde vom Sucher als moegliche eigene J9-Domain vermutet (Hypothese, nicht
geprueft) - bitte gegen die Liste eigener Domains abgleichen.

**Teil 2 (SE, FI, DK, ES, IT, PT, PL, EL, RO, CZ, HU):** grosster Bestand in
SE (Aurix/CleanEar/ClearSuction/ClearCanal-Kreis, alle Video, alle inaktiv,
mehrere Funnel tot). PT/PL/EL/RO/CZ/HU bestaetigen erneut keinen
eigensprachigen Funnelish-Bestand (Linie Welle 24/25 fortgesetzt). Voldic
(voldic.com) ist eine Brand mit Markennennung in der Ad-Copy, laeuft nur in
US/AU/CA/GB (euReach null), EU-Ads seit 10.09.2026 inaktiv.

**Offene Frage fuer Jeannine (nicht selbst entschieden):** Grenzfall
HörTydligt™ (halsiva.com, SE), Produkt ueberschneidet sich mit Tinnitus/
Hoerverlust-Angle (Welle 38/111). Hat 40 Bild-Ads mit diesem Funnel-Link,
davon nach der strengen Lesart von Abschnitt 29.1 nur 1 Ad ueber 50k im
Saisonfenster (81.850, Start 12.11.2025), aelteste Ad der Familie aber schon
05.08.2025, also Dauerlaeufer. Nach der lockeren pro-Ad-Lesart haette es 4
Bild-Ads ueber 10k im Saisonfenster (87.222/25.09., 85.483/12.09.,
81.850/12.11., 43.487/19.11.2025, alle 2025). Gleicher Betreiber wie HoerFrid
(Page "Lorilyn"), das schon NEIN ist. Faellt mit der offenen Methodenfrage
"Bedingung 3 pro Ad oder pro Produkt" zusammen (siehe fruehere Wellen). Ohne
Klaerung bleibt HörTydligt kein Kandidat.

**Keyword-Fallen:**
- "Ohren"/"oren"/"Wattestäbchen" (DE/NL) ziehen Hunde-Ohrprodukte und
  Potenz-Ads (norveda, gesperrt).
- "oreilles" (FR) zieht Tinnitus und Pferdeprodukte.
- "Gehörgang" (DE) zieht Hoergeraete (Claria, Brand-Verdacht).
- "tops" (SV) zieht Modeshops.
- "orecchie tappate"/"cotton fioc" (IT) ziehen einen Nasen-Funnel.
- "uszy" (PL), "earwax"/"ear cleaner" ziehen in jedem Land nur Voldic bzw.
  die Brand groundingwell.
- Spanisch/Portugiesisch ohne Laenderfilter liefern nur LatAm-Shops mit
  euReach null.

Naechste Pruefung dieser Nische nicht vor Januar 2027, PT/PL/EL/RO/CZ/HU
dabei nicht einplanen.

### Welle 138 (09.12.2026): Warzen/Hautwucherungen-Entferner EU-weit, 0 Kandidaten

Alle 11 Maerkte separat geprueft (DE/AT/CH, NL/BE, FR, SE, FI, DK, ES, IT, PT,
PL, EL, RO, CZ, HU).

**Kernbefund:** Die Nische hat einen grossen historischen Bestand unter dem
Namen WartClean (bzw. Klonen WartX, WartAway, WartErase, TagGone, Dermavix,
WartRelief), der bei mindestens 9 Betreibern parallel lief (SE saventiq,
zamireth, shopnordiva, revuxa; NL/BE frostoni, chevanti; IT mirioly; DK
nervena, beautite; DE/FR medinelle, ellanza, glowliftessence, najitiful).
Fast alle Funnel sind heute tot (HTTP 404 mit dem bekannten 96.749-Byte-
Fingerabdruck, oder antworten gar nicht). Die aelteste Ad der Familie ist
vom 13.09.2025 (zamireth), also klarer Dauerlaeufer nach strenger Lesart von
Abschnitt 29.1. Nische ist intern bereits belegt (J9 Success Sheet Z.61
"Warts/wartclear").

**Teil 1 (DE/AT/CH, NL/BE, FR):** einziger lebender Funnel mit hohem Reach
ist das Netzwerk-uebergreifende Produkt "jeden Morgen die Warze im Gesicht"
(clevyva.com FR, zanondo.com, vyensa.com, amoresh.com, frostoni.com,
elaracare.de, glowyft.co, ninavora.dk). clevyva.com/wart (FR) hat 6 Bild-Ads
mit 53k bis 356k Reach, Start im Saisonfenster (03.11. bis 28.12.2025), aber
die aelteste Ad der Familie (clevyva selbst) ist vom 06.10.2025, also
Dauerlaeufer, und der Funnel ist heute 404. **Offene Frage fuer Jeannine
(nicht selbst entschieden):** nach der lockeren pro-Ad-Lesart von Bedingung 3
waere clevyva.com/wart (FR) ein Kandidat gewesen (6 Bild-Ads ueber 10k im
Saisonfenster); nach der strengen Lesart (Dauerlaeufer-Pruefung) nicht. Haengt
mit der schon mehrfach aufgeworfenen Methodenfrage "Bedingung 3 pro Ad oder
pro Produkt" zusammen. Ein noch lebender Ersatz-Funnel desselben Produkts
(ninavora.dk/Cutalya/adv, FR/BE, HTTP 200) hat nur 3 Ads mit 27k bis 60k,
Start 28.02.2026, ausserhalb des Fensters. Page "Dr. Monique Fontaine" im
clevyva-Netz hat ueber 10k Likes, Brand-Signal zusaetzlich zur Dauerlaeufer-
Frage.

**Teil 2 (SE, FI, DK, ES, IT, PT, PL, EL, RO, CZ, HU):** RenHud (DK,
hverdagskomfort.dk, lebender Funnel, 7 Ads bis 193k) startete erst Jan 2026
und ist Dauerlaeufer (aelteste Ad 17.10.2025), ausserhalb des Fensters.
SteelWeg (ES, vitalia-lab.com) lebt noch (neuer Test seit 30.11.2026), aber
nur 3.872 Reach, Watchlist bestaetigt. PT/PL/EL/RO/CZ/HU bestaetigen erneut
0 eigensprachigen Funnelish-Bestand (Linie Welle 24/25/98 fortgesetzt).

**Watchlist:**
- SteelWeg (vitalia-lab.com/steelweg, ES/BE): Nachmessen 15.12.2026, bisher
  nur 3.872 Reach, Vermutung verzoegertes Funnelish-Tag (wie Welle 87).

**Keyword-Fallen:**
- "Muttermale"/"moedervlekken"/"ouderdomsvlekken" (DE/NL) ziehen Pigmentflecken-
  und Nagelpilz-Ads mit.
- IT "nei" (Muttermale, auch Allerweltswort) und "porri" ziehen Hallux-valgus-,
  Haarausfall- und Lungentee-Funnel.
- ES "lunares" zieht LatAm-Shops mit euReach null.
- Eine Linksuche ueber den Pfad "/steelweg" ohne volle URL zieht weitere
  shoptuca-Pfade mit.

Naechste Pruefung dieser Nische nicht vor Januar 2027, PT/PL/EL/RO/CZ/HU
dabei nicht einplanen.

### Welle 139 (09.12.2026): trockene Augen/Augenbrennen EU-weit, 0 Kandidaten

Alle 11 Maerkte separat geprueft (DE/AT/CH, NL/BE, FR, SE, FI, DK, ES, IT, PT,
PL, EL, RO, CZ, HU). Abgrenzung zu Welle 55 (Augen/Sehkraft-von-innen) und
Welle 136 (Lider/Traenensaecke) beachtet.

**Kernbefund:** Trockene/brennende Augen sind EU-weit praktisch kein eigener
Funnelish-Markt. Augen-Copy laeuft fast ueberall in die Nischen Sehkraft
(Optivara, BrightVue, VisionPro Q, OptiRoll, Oculen, Zichthelder, alle
Welle 55) oder Lider/Traenensaecke (morgeskin = Brand, FreshGaze, clevyva
puff, luvra eyeglow, brenoro, norgeroots, GlödBlick, alle Welle 136) ab,
nicht in die eigentliche Trockenheits-/Brenn-Thematik. Der einzige
EU-relevante Treffer mit Bild-Ads und Reach, Lunei (shop.lunei.co, NL/BE),
steht bereits als NEIN (Dachmarke, 149,95 EUR). Alle anderen echten
Trockene-Augen-Funnel liegen EU-weit unter 7.100 euReach und sind inaktiv
seit dem Netzwerk-Stillstand Ende August bis 10.09.2026.

**Teil 1 (DE/AT/CH, NL/BE, FR):** einziges echtes Produkt mit Saisonstart ist
HydraRest (acoryn.com, CH-only), 22 Ads Start 06./07.12.2025, aber euReach
null (nur CH, Abschnitt 24.4) und Funnel heute tot. Ocuklar (DE,
hildas-waren.de) ausserhalb des Fensters, Funnel 404. Sonst nur Video
(LumiSight, ClearSight, ZichtPlus) unter 15k.

**Teil 2 (SE, FI, DK, ES, IT, PT, PL, EL, RO, CZ, HU):** staerkster echter
Meibom/Trockene-Augen-Funnel ist blisslins.com/EyeReliefFL (FI), aber nur
1.615 euReach, inaktiv. Opti-Nano (vitahavn.dk, DK) 7.049 Reach, Brand-
Verdacht (Page 5.808 Likes). PT/PL/EL/RO/CZ/HU bestaetigen erneut keinen
eigensprachigen Funnelish-Bestand (Linie Welle 24/25/98 fortgesetzt).

**Watchlist:** blisslins.com/EyeReliefFL (FI), kein fester Termin, bei
Netzwerk-Neustart mit "link contains blisslins.com" nachmessen.

**Keyword-Fallen:**
- "müde Augen"/"yeux fatigués"/"vermoeide ogen"/"trötta ögon"/"väsyneet
  silmät"/"trætte øjne"/"occhi stanchi" ziehen fast nur Traenensaecke- und
  Augenringe-Beauty (Welle 136).
- "rote Augen"/"Sandkorn"/"grain de sable"/"Augen brennen"/"brûlures"
  (FR) ziehen Fremdnischen, u.a. Neuropathie (nervebright, purishe).
- "Augentropfen"/"oogdruppels"/"gouttes"/"øjne" laufen fast immer in die
  Lutein-/Sehkraft-Familie (Welle 55), nicht in Trockenheit.
- "Klarøje" (DK) klingt nach Sehen, ist aber eine Lidcreme (Welle 136).
- Englische Begriffe im Laenderfilter ("eye mask", "burning eyes") treffen
  nur die Brand groundingwell, weil die Woerter irgendwo im Ad-Text stehen.
- Italienische dco-Ads mit leerem Text ziehen ueber den Kartentext
  Fremdnischen (z.B. EarPeace/Tinnitus) mit.

Naechste Pruefung dieser Nische nicht vor Januar 2027, PT/PL/EL/RO/CZ/HU
dabei nicht einplanen. Eine Wiederholung lohnt eher bei einem Shopify-
statt Funnelish-Sweep.

### Welle 140 (09.12.2026): Netzwerk-Mining blisslins.com, 0 Kandidaten

Vollstaendiger Katalog ueber `link contains blisslins.com` ausgelesen (rund
220 Ads), nachdem die Domain in Welle 134 (TheraPulse, NeuroSmile) und
Welle 139 (EyeReliefFL) mehrfach mit unterschiedlichen Produkten auftauchte.

**Netzwerkstruktur: Betreibernetzwerk, keine Dachmarke.** Jedes Produkt
traegt einen eigenen erfundenen Namen (Refluzen™, Backrex™, Memvora,
PulseAir, Revya, NeumanWave, u.a.), der Name "Blisslins" ist in keinem
Advertorial als Marke sichtbar, nur als Caption in einzelnen Ad-Cards. Fake-
Magazinmarke "Gezondtijd" und Fake-Autoren "Dr. Erik van der Berg"/"Dr. Luca
Moretti" tauchen in den neueren Tests auf. Die Domainwurzel ist eine
Parkseite (404, 180.262 Byte), byte-identisch mit der Wurzel von
castalux.com (Hypothese: gleicher Verbund, nicht als Beweis zu werten, kann
auch Funnelish-Standard sein).

**Insgesamt 18 Produktlinien gefunden** (15 neu gegenueber den 3 schon
bekannten): PulseAir (Schnarchen, SE/FI, 103.455, Dauerlaeufer seit
29.07.2025), NeumanWave (Potenz/Stosswellengeraet, FI/SE/DK, 86.332 Start
24.12.2025 im Saisonfenster, aber **Potenz-Sperre** Abschnitt 19 und
Dauerlaeufer seit 28.08.2025), Revya Atemkette (Rauchstopp, FI, 55.839,
ausserhalb Fenster, Inhalations-Risiko Abschnitt 14), provitalize (Gelenke
ueber Darm, SE, 38.147), NeuroSmile (Neuropathie Fuesse, FI, 35.794,
Diabetes-Naehe), dawnbrush (Haarbuerste, NL/BE, 31.702), TheraPulse
(Schmerz-Pen, DK, 28.758), VertiClear (Schwindel, FI/SE, 16.213), FlowRevive
(Prostata, FI, 14.773), Lindurin (Harninkontinenz, NL, 17.292), EyeReliefFL
(trockene Augen, FI, 1.615), Memvora (Gedaechtnis, NL/BE), Refluzen™
(stille Reflux, NL/BE), Backrex™ (Rueckenschmerz/B12, NL/BE), HearIQ10
(Tinnitus, NL/BE), Acherelix (Ganzkoerperschmerzen, NL/BE), Skinova (Haut,
NL/BE), Sciatix (Ischias, NL, nur 1 Reach). Alle Funnel ausser den 5
aktuellen NL/BE-Tests (Memvora, Refluzen, Backrex, HearIQ10, Acherelix,
HTTP 200) sind 404.

**Pages:** Hauptpage LuxMixy (646269795240851, 207 Likes, seit 01.06.2025)
trug 54 von 55 Ads ueber 10k (FI/SE/DK), seit 09.09.2026 still. Seitdem
testet der Betreiber nur noch in NL/BE ueber Fake-Persona-Pages mit
identischen Vornamen ("Emma de Vries", "Emma Lindberg", "Erik Andersson",
"Lukas Schneider", "Sanne de Vries"), in schnellen 2-10-Tage-Wellen, nie
ueber 3.809 Reach.

**Kein Kandidat**, da: Bedingung 1/2 komplett leer (0 aktive Ads ueber 293
Reach), einzige Bedingung-3-Ad (NeumanWave) faellt unter die Potenz-Sperre
und ist zudem Dauerlaeufer, alle anderen Linien entweder unter 10k, ausserhalb
des Fensters oder mit totem Funnel.

**Watchlist geschlossen:** EyeReliefFL (Welle 139) hat toten Funnel, keine
weitere Beobachtung noetig. Wiedervorlage fuer blisslins.com nur, wenn
`link contains blisslins.com` mit Reach ab 10.000 und `lastSeen within 14`
wieder Treffer liefert.

### Welle 141 (09.12.2026): Nasenverstopfung/Nasendilatator EU-weit, 0 Kandidaten

Alle 11 Maerkte separat geprueft (DE/AT/CH, NL/BE, FR, SE, FI, DK, ES, IT, PT,
PL, EL, RO, CZ, HU). Abgrenzung zu Welle 105 (Schnarchen) beachtet.

**Kernbefund:** Nasendilatatoren/Nasenclips/Nasenspreizer gibt es im
Funnelish-Bestand EU-weit ueberhaupt nicht als eigenes Verkaufsprodukt, weder
aktuell noch historisch. Der Produkttyp ist eine reine Markenware
(Shopify-`/products`-Seiten mit UGC-Video, kein Advertorial): LEVEL
Equipment, Gymside Airbreaze, flowstrips.de, Omniair, Fresh Flow Up,
inspiretape.fr, Blazt Airstrip, Momcozy, rest-up.nl, snoozeless (schon NEIN),
zippit.nl, limitless-athlete, freshimprove.nl, jeweils mit 300k bis 3,6 Mio.
Reach. Keine davon ist Funnelish/Dropshipping im J9-Sinn. Nasen-Angles mit
Advertorial laufen ausschliesslich als Spray/Tropfen (NasalFlow SE,
naesefri/DK = Nosita, das J9 schon selbst hat), als Milbengeraet/Luftreiniger
(Haushalt, Abschnitt 27) oder als Schnarch-Zubehoer (Dedupe mit Welle 105).

**Teil 1 (DE/AT/CH, NL/BE, FR):** einzige Funnelish-Nasentreffer (easyair,
Nasalux, thermorelief, aircure, castalux Sinus-Maske, sunuris clearway)
liegen alle unter 10k oder ausserhalb des Fensters. sunuris-Netz faehrt sonst
Potenz/Intim/Diabetes (gesperrte Nischen).

**Teil 2 (SE, FI, DK, ES, IT, PT, PL, EL, RO, CZ, HU):** einziger relevanter
Treffer mit Dedupe-Konflikt ist hverdagskomfort.dk/naesefri (DK, 156.308
Reach, Start 02.02.2026), identisch mit Nosita (Funnel Sheet FI Z.107,
bereits J9-Produkt), zudem ausserhalb des Fensters. lunavasa.com/IT/
respirare-liberamente (96.166) laut Welle 105 Funnel 404. PT/PL/EL/RO/CZ/HU
bestaetigen erneut keinen eigensprachigen Funnelish-Bestand (Linie Welle
24/25 fortgesetzt).

**Watchlist:**
- wohlseinmarkt.de/nmr410 "NoMore" (NL): frischer Test seit 25.11.2026, nur
  Video, unter 10k, laeuft im bekannten Kurztest-Netzwerk von wohlseinmarkt.de.
- seladi.de/pages/berlinerschlafmagazin (DE): 1.138.072 Reach, Shopify/dco,
  kein Funnelish, Produkt nicht geklaert, nur zur Info.

**Keyword-Fallen:**
- "verstopfte Nase"/"verstopte neus"/"nez bouché" ziehen Milbengeraete und
  Luftreiniger (schon erfasst: Clario Produktfunde Z.15, LuminAir Research
  Z.59 NEIN).
- "neusstrips"/"Nasenstrips"/"bandelettes" ziehen Schnarch-Advertorials, in
  denen sie nur als Gegenargument vorkommen ("habe Nasenstrips probiert").
- "Nasenatmung"/"Mundatmung" ziehen Kinder-Haltungskissen (vivluna SleepFit).
- "Atemwege"/"besser atmen" ziehen Lungen-Supplements.
- "nez bouché" zieht zusaetzlich Baby-Nasensauger (Momcozy, Nebulia, air up).
- "nos" (CZ/PL) trifft das spanische Pronomen und zieht spanische Fremd-Ads.
- "breathe"/"respira" ziehen Lungen-/COPD-Funnel.

Diese Nische nicht erneut als eigene Welle einplanen, hoechstens eine
Wachposten-Messung ohne Land, mit den Geraetebegriffen, falls je ein
Funnelish-Dilatator auftaucht.

### Welle 142 (09.12.2026): Page-Gegenprobe v5 EU-weit, 0 Kandidaten

Alle 11 Maerkte separat geprueft (DE/AT/CH, NL/BE, FR, SE, FI, DK, ES, IT, PT,
PL, EL, RO, CZ, HU), Methode wie Welle 59/74/87/107/117 (neu angelegte oder
stark im Reach wachsende Funnelish-Pages statt Nischen-Keyword). Bestaetigt
erneut das Ergebnis dieser Vorwellen: wer gerade im Reach waechst, gehoert
fast immer zu einem schon bekannten Netz, einer Brand oder einer gesperrten
Nische.

**Strukturbefund:** Die Funnelish-Tag-Verzoegerung (Welle 87, 3-4 Wochen nach
Page-Anlage) macht diese Methode fuer Pages der letzten 3-4 Wochen blind.
Naechste Page-Gegenprobe erst zwischen 16. und 30.12.2026 sinnvoll.

**Teil 1 (DE/AT/CH, NL/BE, FR):** keine neuen Kandidaten. Watchlist:
ariovala.com/Viola Bellini (FR/BE, neuer Operator, seit 11.11.2026 inaktiv,
staerkste Ad 4.524, bei Neustart nachpruefen). gesundheitsradar.blog
(Shilajit-Vergleich, Dauerlaeufer, 1,17 Mio. Reach, Potenz-nah, nicht erneut
pruefen). Separater Hinweis (kein Kandidatenbefund, nur fuer einen Modus-
`saison`-Lauf): 18 DE-Websites mit Page-Anlage 08-12/2025 und Bild-Ads ueber
50k Start Nov/Dez 2025, alle heute inaktiv, Dedupe nicht geprueft
(schlafkissen-testsieger.de, gesundheit-ratgeber.info/rueckenschmerzen,
gesundheits-news.com, kollagen-vergleichsportal.de, apotheke-franziskus.info,
rubelena.com/OxiPure).

**Teil 2 (SE, FI, DK, ES, IT, PT, PL, EL, RO, CZ, HU):** keine neuen
Kandidaten. Neuer Netzwerk-Fund: Page "Lucas Smit" (vanna-Netz) mit neuer
Domain fr.bienovia.com/nervebright (Neuropathie, Diabetes-Naehe) neben der
bekannten zynvannahalsa.com/arterion (Potenz, gesperrt). Page "Better Women
Health" ist eine weitere Front der Brand Allfemme. PT/PL/EL/RO/CZ/HU
bestaetigen zum dritten Mal (nach Welle 117/141) 0 eigensprachige Funnelish-
Bild-Ads ueber 10k mit lastSeen innerhalb 14 Tagen, auch ohne Page-Alter-
Grenze.

**Nebenfunde fuer bereits im Sheet stehende Produkte (nicht neu eingetragen,
nur zur Info fuer einen spaeteren ads-suchen-Lauf):** frische Ads mit
activeDuplicates ≥1 fuer Cervaris (DK, 01a239b1-3277-74c8-8782-120cd7719a67,
13.191, Start 28.11.2026), Elitary Derma (IT, 01a246f8-e9ac-7add-b6ce-
927e32880fd1, 23.000, Start 04.12.2026), Silvaya (SE, 01a1e828-330f-76c3-
8f07-c772ee1a8eaf, 35.640, Start 12.11.2026) und Elurica/FloSecure (SE,
01a1f3c5-b7dd-76c8-a2d8-e64cffd2ec08, 22.870, Start 19.11.2026). Diese noch
nicht gegen die bestehenden Sheet-Zeilen und Dedupe geprueft, gehoeren in
einen eigenen `ads-suchen`-Lauf, nicht automatisch ins Sheet.

Naechste Page-Gegenprobe (v6) nicht vor 16.12.2026.

### Welle 143 (09.12.2026): Nachpruefung der 18 DE-Saisonfunde aus Welle 142, 0 Kandidaten

Vollstaendige Pruefung aller 18 Websites aus der Welle-142-Stichprobe (DE,
Funnelish-Bild-Ads Start Nov/Dez 2025, Reach ab 50.000, Page angelegt
08-12/2025). Zusammensetzung geklaert: 17 kommen ueber `language: deu`, die
18. (groundingwell.com) nur ueber `country: DE` mit englischen Ads.

**Abschliessendes Ergebnis: 0 Kandidaten.** Jede der 18 Websites faellt aus
einem eigenen Grund: Dachmarken (schlafkissen-testsieger.de = ZYVO,
marien-apotheken.de = Arthro Complete, kollagen-vergleichsportal.de =
CollaGlow®/Ketolabs, gesundheits-news.com = Healthfix, groundingwell.com),
fremde Nischen ohne Painpoint (Parfum, Tierbedarf, Haushalt, Auto, Kaffee,
Beauty-Gadget ohne Angle), tote Funnel (gesundheit-ratgeber.info/
rueckenschmerzen, prodigyberlin.de/lumify, rubelena.com/OxiPure), Dauerlaeufer
vor dem Fenster plus echte Markenprodukte (apotheke-franziskus.info), oder
zu wenige Bild-Ads ueber 10k (dailybeautyreport.com, viarazen.com).

**Einziger inhaltlich starker Fall, aber Dedupe: AlkoStop™** (puraglory.com
DE, nevobi.com NL, amberyne.com UK). 15 Bild-Ads ueber 10k im Fenster
(166.870/103.989/81.741 Reach, Start 04.-29.12.2025), Funnel lebt (HTTP 200,
373 Funnelish-Treffer), aelteste Ad der Familie 18.11.2025 (NL), also auch
nach strenger Lesart im Fenster. Steht aber schon im Funnel Sheet NLBE
lfd. Nr. 120 als Competitor-Funnel von J9s eigenem Produkt DrankVrij
(Produktfunde Z.16/Frimod). Hoechstens als Ad-Pool fuer einen spaeteren
`ads-suchen`-Lauf zu DrankVrij nutzbar, kein neuer Kandidat.

Die DE-Saisonstichprobe Nov/Dez 2025 mit Page-Anlage 08-12/2025 ist damit
abschliessend geprueft. Nicht erneut als Saison-Quelle fuehren.

### Welle 144 (09.12.2026): Blaehbauch/Voellegefuehl EU-weit, 0 Kandidaten

Alle 11 Maerkte separat geprueft (DE/AT/CH, NL/BE, FR, SE, FI, DK, ES, IT, PT,
PL, EL, RO, CZ, HU). Abgrenzung zu Welle 60 (Verdauung/Darm) beachtet, dort
schon bekannte Faelle (GastroPure, Serenwell, BioGut, NordFlow, ColonEase)
nur nachgemessen, nicht neu geprueft.

**Kernbefund:** Blaehbauch/Voellegefuehl laeuft EU-weit fast nie als eigenes
Produkt, sondern als Nebenhook in drei Familien: Lymph-Drainage-Tropfen
(LymFlow, Lymvida, Serenflow, Lymphoria, GastroPure teils Lymph-Angle),
Reflux/Sodbrennen (Veda-Naturals-Netz, Brand) und Candida/weisse Zunge
(rubelena, clevyva, nordicbewell). Die wenigen echten Blaehbauch-Supplements
(OregaLife, DigestPure, flora-blähbauch, Vedi Digest, GastroPure, BIO
COMPLETE/Serenwell, Livion) laufen fast ausschliesslich als Video oder sind
Dauerlaeufer mit totem Funnel/Shop, inaktiv seit 08/2026.

**Teil 1 (DE/AT/CH, NL/BE, FR):** keine Bild-Ad ueber 10k im Fenster.
Watchlist (nur Video, bei Relaunch mit Bild-Ads neu pruefen): LymFlow
(gromen.nl), Lymvida (ariavon.com), OregaLife (sunuris.com), DigestPure
(kinabeautynjewelry.com, Mehrprodukt-Shop mit SwimClear/Bustura/VlekVrij/
Moldrix/Kneevive).

**Teil 2 (SE, FI, DK, ES, IT, PT, PL, EL, RO, CZ, HU):** staerkste Grenzfaelle
GastroPure (bodynity.com, SE, bis 69.825 Reach, aber Funnel tot/bodynity
komplett abgeschaltet, Dauerlaeufer seit 01/2025) und BIO COMPLETE
(serenwell.com, FI/DK, Funnel lebt, aber im Fenster nur 22.421/29.240,
aelteste Ad 05.10.2025 vor dem Fenster, Shop inzwischen 402). Livion
(bodynity.com, SE, Leber-Angle mit Blaehbauch-Nebenhook) Dauerlaeufer seit
09/2025, Funnel tot. ColonEase (tjdeals.co, IT) Watchlist, Verstopfung statt
Blaehbauch, Nachmessen 16.12.2026. PT/PL/EL/RO/CZ/HU bestaetigen erneut
keinen eigensprachigen Funnelish-Bestand (Linie Welle 24/25/26 fortgesetzt).

**Keyword-Fallen:**
- "gaz"/"gases"/"gaser" ziehen Heizgeraete bzw. Haushalt/Katzenstreu.
- "Darm"/"darmen"/"probiotika"/"probióticos"/"intestino" ziehen in mehreren
  Sprachen Hunde-/Tierprobiotika.
- "aufgebläht"/"opgeblazen"/"uppsvälld"/"svullen"/"turvotus"/"hinchazón"/
  "gonfiore" ziehen vor allem Lymph-/Wassereinlagerungs- und Leberkuren-
  Produkte (Lymfera, Sundvel LightWell, amoresh viktease, Livion,
  Revitaliver, delphonia livercare).
- "Völlegefühl" zieht das Sodbrennen-Netz von Veda Naturals.
- "platt mage"/"vientre plano" ziehen Abnehm-Produkte (FettBort, SlimTrim,
  GreenSlim, Slimvera).
- "Bio Complete" ohne Funnelish-Filter trifft hunderte Bio-Kosmetikmarken.
- Finnische Flexionsformen ("vatsa") muessen vollstaendig angegeben werden
  (vatsa, vatsan, vatsaa, turvotus, turvotusta, turvotukselle).

Naechste Pruefung dieser Nische nicht vor Mitte Januar 2027 (Detox/Neujahr-
Saison), dabei gezielt "link contains bodynity.com, serenwell.com" mit
lastSeen 14 auf Neustart pruefen. PT/PL/EL/RO/CZ/HU dabei nicht einplanen.

### Welle 145 (09.12.2026): Psoriasis/Schuppenflechte EU-weit, 0 Kandidaten

Erstmals dediziert gesucht (bisher nur als Listenbegriff erwaehnt, nie als
eigene Welle). Abgrenzung zu Welle 130 (Ekzem/Neurodermitis) und Welle 135
(Schuppen/Kopfhautjucken) beachtet, dort nur Nachmessen.

**Kernbefund:** Psoriasis hatte Ende 2025 einen Funnelish-Bestand (hudro.dk,
azaral, Psorelle/Glüna-Netzwerk, PsoriaFix/zenicx, SoothePure/vibric), der
komplett inaktiv ist, grossteils seit 08/09 2026. Aktuell laeuft die Nische
EU-weit nur noch als Ekzem/Psoriasis-Kombi-Angle (mecindoc, SereniSkin,
ItchAway) oder als reiner Juckreiz-Sammelbegriff (azaralofficial), nie als
eigenstaendiger frischer Psoriasis-Funnel ueber 10k im Fenster.

**Teil 1 (DE/AT/CH, NL/BE, FR):** 0 Treffer in allen drei Fenstern.
Staerkster Einzelfund Psorelle (Glüna-Netzwerk, DE, 24.313, Start
27.10.2026) seit über 5 Wochen beendet und unter 30k, faellt aus Fenster 1+2.
CalmCure (kelia.nl, NL, 71.527) Start 04.08.2025, also ausserhalb des
Saisonfensters Nov/Dez 2025.

**Teil 2 (SE, FI, DK, ES, IT, PT, PL, EL, RO, CZ, HU):** 0 Treffer. Auf
Koordinator-Hinweis zusaetzlich geprueft: hverdagskomfort.dk/hudro (DK,
9.065, unter 10k), saventiq.com/sereniskin (SE, staerkste Ad 23.236, aelteste
vor 01.11., B3 scheitert), azaralofficial.com/rdfri (SE, Funnel tot/404,
Psoriasis nur in Linkbeschreibung neben Ekzem/Akne/Intiminfektionen). Alle
drei raus. PT/PL/EL/RO/CZ/HU bestaetigen erneut 0 eigensprachigen
Psoriasis-Funnelish-Bestand.

**Watchlist:**
- Sootheva (bluout.com/sootheva/281, NL/BE), Page "Marjolein van der Velde",
  bisher nur Video (80/33 Reach), Start 09.12.2026, Angle eher Ekzem/Psoriasis-
  Mischung ohne das Wort "psoriasis" im Text. Nachmessen ca. 16.12.2026 auf
  Bild-Ads.
- CamoActive (saldiumitalia.com, bionaturecure.com, scontoaffare.com, IT),
  Rissige-Haende-Fuesse-Creme mit Psoriasis/Ekzem-Angle, Bild-Ads bis 797.637
  Reach, aber kein Funnelish (WordPress + Zahlung bei Lieferung) und alle
  Ads inaktiv seit 07/2026, aelteste Ad 07/2025 vor dem Fenster. Nur relevant,
  falls Jeannine auch Nicht-Funnelish-COD-Funnel zulaesst, offene Frage.
- mecindoc (Kraeutercreme Ekzem+Psoriasis), Page mit 73 aktiven Ads, bisher
  nur Video (ES 39.224, IT 19.242). Nachmessen, sobald Bild-Ads laufen.
- hverdagskomfort.dk/hudro: bei Neustart erneut pruefen.

**Keyword-Fallen:**
- "Plaques"/"plaque" zieht Arterien-Claims (castalux) und Zahnbelag (wohlia,
  GumFix).
- "squames"/"schilfers"/"schilferige huid"/"squame"/"desquamazione"/"piel
  escamosa"/"escamas" ziehen Kopfhaut-/Pilz-Angles (Welle 135) oder OceAura
  (Keratosis pilaris).
- "jeuk"/"Juckreiz"/"klåda"/"kløe"/"prurito"/"picor" ziehen Hunde-Probiotika
  (vetnoms, mijngezondehond), Intertrigo (Silvaya, Elitary Derma) und
  Haarentfernung (HairOff).
- "eczema"/"eksem" zieht fast immer den Ekzem-Psoriasis-Kombi-Angle
  (mecindoc, SereniSkin, ItchAway, looro, bodynity dermaflora).
- "hudpletter" zieht Warzen/Hautflecken (renhud, tagaway). "fjällig" zieht
  Tallow-Balsam-Brands.
- "psoriasis" ohne Funnelish-Filter liefert fast nur Apotheken-/Pharmabrands
  (BIOpH+, J&J, UCB, Daxxin, Dermovitamina, Oasis Biolabs).
- Finnisch "hilseily" zieht Tierfutter/Pferdepflege.

Saisonfenster 25.10.2025 bis 10.01.2026 EU-weit ueberprueft: keine einzige
Psoriasis-Bild-Ad ueber 50k in den Zielmaerkten. Naechste Pruefung dieser
Nische nicht vor Ende Januar 2027, dann gezielt Sootheva und mecindoc auf
Bild-Ads pruefen.

### Welle 146 (09.12.2026): Bartwuchs/Beard Growth EU-weit, 0 Kandidaten

Erstmals gesucht (maennliche Zielgruppe, bewusst andere Demografie als die
bisherigen Wellen). Alle 11 Maerkte einzeln, zusaetzlich EU-weite Funnelish-
Kontrollsuche ohne Laendergrenze.

**Kernbefund:** Bartwuchs bei Maennern hat in AfterLib ueberhaupt keinen
Funnelish-Bestand, weder im Fenster noch ausserhalb. Die einzigen aktiven
Werbetreibenden sind etablierte Marken-Shops (MaxBarber, La Douce Barbe,
Barb'Art, Etern Homme, Marsanya Spectral, Angry Beards, vigoshop/s-mania)
oder Shopify-COD-Seiten ohne Advertorial, alle nur Video. Weltweit gibt es
nur einen einzigen Funnelish-Bartwuchs-Funnel (getyourbeard.com, nur US,
seit 05/2026 inaktiv, fuer EU nicht verwertbar).

**Teil 1 (DE/AT/CH, NL/BE, FR):** 0 Treffer ohne Datumsgrenze (deu 17, fra
15, nld 50+ Websites gepruefter kompletter Bestand). Alles war Damenbart-
Entfernung, Bartschuppen/Bartpilz-Angle oder Brands. MaxBarber (FR,
1.204.768 euReach gesamt, DHT-Blocker-Bild-Ads 33.855/30.611, seit
29.09.2026 aktiv) zeigt starke Nachfrage, ist aber Brand/Shopify.

**Teil 2 (SE, FI, DK, ES, IT, PT, PL, EL, RO, CZ, HU):** 0 Treffer. Staerkste
Einzelfunde Etern Homme (ES, 521.174, Video, Brand), BarbPlus/Barba Plus
(IT, bis 95.593, Video, Brand/kein Funnelish). PT/PL bestaetigen 0 auch ohne
Funnelish-Filter ueber 10k. EL/RO/CZ/HU nur Grossmarken/Ramsch-Shops.

**Watchlist:**
- MaxBarber (max-barber.fr): bei DHT-Blocker-Bild-Ads nachmessen ca.
  23.12.2026, ob ein Dropshipper das Produkt mit Funnelish-Advertorial
  kopiert. Suchbegriffe dann "kit pousse barbe", "beard roller",
  "coffret viking" plus Funnelish.
- "Bartjucken ist ein Pilz"-Klon-Familie (Barbilova/vita-trends,
  BeardRelief/bellivora SE, Scalpure/prodigyberlin, fenaline/ironbeard,
  shop-salter/beardcare, fr.lutivia/Stronghold): alle inaktiv, alle unter
  13k oder ausserhalb der gesuchten Maerkte. Offene Frage fuer Jeannine:
  faellt "Pilz im Bart" unter die Pilz-Sperre aus Abschnitt 19 (gleiche
  offene Frage wie Scalpure in Welle 135)?
- Bart-Filler-Pen-Familie (NL/BE Shopify-Netz): nur Video, Tarnkosmetik
  statt Wachstums-Painpoint, nur relevant falls Jeannine das als Painpoint
  zulaesst.

**Keyword-Fallen:**
- "Bart"/"Bartwuchs"/"Gesichtsbehaarung"/"snor"/"stoppels"/"bovenlip"/
  "skäggstubb"/"skæg"/"barbering"/"vousy"/"knírek" ziehen fast nur
  Damenbart-Entfernung (alexeve.de, HairOff, HairAway, Veloura, Valoria,
  Hairerase, elaracare).
- "barba" ohne Laenderfilter zieht LatAm-Nachnahme-Shops mit euReach null.
- "Bart" (DE) im Dezember zieht Weihnachts-Deko (Wichtel, Weihnachtsmann).
- "barbe" (FR) zieht "barbe à papa" (Zuckerwatte).
- pageName "Bart" trifft Persona-Namen ("Mike Bartens", "Jared Bartens").
- "beard"/"barba"/"parta" generell ziehen Barbershops, Trimmer- und
  Pflegemarken (Braun, Philips, Proraso), kaum den Wachstums-Painpoint.

Empfehlung: Bartwuchs nicht erneut als eigene Funnelish-Welle einplanen,
es ist ein reiner Markenprodukt-Markt ohne Advertorial-Betreiber. Naechster
Blick nur gezielt auf MaxBarber-Klone ab 23.12.2026.

### Welle 147 (09.12.2026): Scheidenpilz/Vaginalgesundheit EU-weit, 0 Kandidaten

Erstmals dediziert gesucht. Abschnitt 19 vorher gelesen: die Pilz-Sperre gilt
ausdruecklich nur fuer Nagel- und Fusspilz, nicht fuer Intim-/Vaginalpilz.
Abgrenzung zu Welle 110 (Blasenentzuendung/UTI) beachtet.

**Kernbefund:** Der gesamte Funnelish-Bestand zur Vaginalgesundheit ist seit
10.09.2026 netzwerkweit stillgelegt, dasselbe Stillstand-Fenster wie bei
Zahnfleisch/Reflux/Halitosis/UTI. Seitdem laeuft praktisch nur noch die
Marke AllFemme Flora+ als Video. Die Nische hat eine erkennbare Klon-Familie
nach dem AllFemme-Vorbild (SheBalance, PureFemme, PureFem, Flora/vivluna,
berlyheal/fl898), aber keine erfuellt im Nov/Dez-2025-Fenster alle drei
Bedingungen gleichzeitig.

**Teil 1 (DE/AT/CH, NL/BE, FR):** 0 Treffer. Staerkster Grenzfall SheBalance
(alluria.de/bewegungsmeister.de, DE, wortgleicher Klon von AllFemme Flora+,
Page "Dr. Jana Klein", gleiches Netz wie SnoreEase), Start 05.11.2025 passt
zeitlich ins Saisonfenster, aber nur 2 Bild-Ads ueber 10k (62.899/16.108)
statt der geforderten 3, alle Ads inaktiv seit 17.06.2026. beautefix.nl/
Intiemedroogte (NL) Dauerlaeufer, nur 1 Ad im Fenster, Pfad inzwischen auf
anderes Produkt umgewidmet, dieselbe Page faehrt nebenbei eine Erektions-
Reihe (Naehe zur Potenz-Sperre).

**Teil 2 (SE, FI, DK, ES, IT, PT, PL, EL, RO, CZ, HU):** 0 Treffer.
Grenzfaelle SensiCare/Flora™/Intimelle (SE/DK, orviene/carevira/nevygalleria-
Netz) alle mit totem Funnel (404/NXDOMAIN) oder nur 1 Ad im Fenster.
SensiFresh (SE) stellte sich als Maenner-Intimcreme heraus, nicht Zielnische.
PT/PL/EL/RO/CZ/HU bestaetigen erneut 0 eigensprachigen Bestand.

**Watchlist:**
- SheBalance (alluria.de/shebalance/p1, bewegungsmeister.de/shebalance6/p1):
  Funnel lebt (HTTP 200), Saisonmaterial Nov/Dez 2026. Nachmessen, ob ein
  Relaunch mit einer 3. Bild-Ad kommt.
- lushid.com/Femellea (SE): Funnel lebt, bisher nur Video. Nachmessen, sobald
  Bild-Ads laufen.
- Vaginalgesundheit Nordics (nevygalleria/orviene/glowyft/carevira): bei
  Netzwerk-Neustart zuerst hier sichtbar, Nachmessen ca. 06.01.2027.
- beautefix.nl: Page faehrt parallel eine Erektions-Reihe, bei jeder
  Wiederaufnahme auf Potenz-Naehe pruefen.

**Keyword-Fallen:**
- "Candida" zieht fast nur die Zungen-/Darm-Candida-Familie (CandiBalance,
  CandiClean, CandiFresh, Orevita), nicht Vaginalpilz.
- "Hefe-Balance"/"Yeast-Balance" zieht das Hundeprodukt Veyric.
- "Intimbereich"/"zone intime"/"intieme zone" zieht Intim-Haarentfernung
  (HairOff), Potenz (mannpulse, maxorien, duraflexa), Leisten-Juckreiz und
  Inkontinenz-Slips.
- "mycose" (FR) und "schimmel" (NL) ziehen Nagelpilz (gesperrt) bzw.
  Wandschimmel-Geraete.
- "Geruch"/"geurtje" ziehen Raum-/Rauchgeruch-Geraete.
- SE "lukt"/"sveda"/"candida" ziehen Nagelpilz, Haemorrhoiden, Intertrigo,
  Selbstbraeuner und Reflux. Nur "underlivet", "vaginal", "slidan",
  "fisklukt", "intimflora" liefern saubere Treffer.
- FI "kutina" zieht ausschliesslich Haut-/Kopfhaut-/Hunde-Juckreiz; "emätin",
  "hiiva", "intiimi" liefern keinen einzigen Vaginal-Funnel.
- DK "svamp" zieht Intim-Hautpilz statt Vaginalpilz; "skeden"/"dernede"
  funktionieren.
- CandiClean/CandiFresh sind Zungen-/Darm-Candida, nicht vaginal, nicht
  verwechseln.

Naechste Pruefung dieser Nische nicht vor 06.01.2027 (Netzwerk-Stillstand-
Ende), dann gezielt SheBalance und Femellea auf neue Bild-Ads pruefen.

### Welle 148 (09.12.2026): Zahnspange/Clear Aligner EU-weit, 0 Kandidaten

Erstmals dediziert gesucht. Abgrenzung zu Welle 76 (Zahnweiss/Zahnpflege)
und Welle 104 (Zahnfleisch/Parodontose) beachtet.

**Kernbefund:** Zahnspange/Aligner ist in allen 11 Zielmaerkten keine
Dropshipping-Nische auf Funnelish. Der Bestand teilt sich in Kliniken/
Kieferorthopaeden, etablierte Marken (Invisalign, Impress/smile2impress,
GUM, Hismile) und die bereits bekannte Zahnblenden/Veneer-Familie
(Velodent/GrinEase/Elissor), die nur als Video laeuft. Ein echter
Dropshipping-Aligner-Funnel mit Advertorial existiert im Bestand nicht,
weder frisch noch in der Saison 2025 noch aelter.

**Teil 1 (DE/AT/CH, NL/BE, FR):** 0 Treffer. Staerkster Grenzfall GrinEase/
Elissor-Klon (hildas-waren.de, tryelissor.com, Zahnblende statt Aligner,
Dedupe-Familie, aelteste Ad vor dem Fenster, seit 3 Monaten inaktiv). Wohlia
(wohlia.de, DE), Zahnpflege fuer Spangentraeger, 5 Bild-Ads im B3-Fenster
(36.320/36.185/16.963/15.888/10.643), aber Funnel tot (404), direkte
Produktseite statt Advertorial, und Angle ist Pflege nicht Korrektur.
Nebenfund Ultraschall-Reiniger fuer Aligner/Retainer (Zima Dental, Sonic
Dental) laeuft stark, aber nur als Marke auf Shopify.

**Teil 2 (SE, FI, DK, ES, IT, PT, PL, EL, RO, CZ, HU):** 0 Treffer in allen
drei Fenstern, auch ohne Datums-/Reach-Grenze. PL und EL haben ueberhaupt
keinen Funnelish-Bestand in ihrer Sprache. PT/RO/CZ/HU haben Funnelish-
Bestand, aber keinen einzigen Zahn-Funnel darin.

**Watchlist:**
- GrinEase/Elissor-Zahnblenden-Klon: Nachmessen ca. 16.12.2026 auf neue
  Bild-Welle, laeuft aber auch dann nur unter Zahnblenden-Dedupe.
- wohlia.de (DE, Zahnspangen-Pflege fuer Kinder): nur relevant, falls
  Jeannine "Zahnspangen-Zubehoer" als eigene Nische zulassen will. Funnel-
  Status zuletzt 404.
- Ultraschall-Retainer-Reiniger (Zima Dental, Sonic Dental, orabliss.se):
  nur interessant, falls ein Funnelish-Klon mit Bild-Ads auftaucht
  (bisheriger einziger Klon berevera.com/orthosonic-nl-be nur Video).

**Keyword-Fallen:**
- "aligner" trifft Bodendielen-Werkzeug (SE "Aligner Pro"), Kissen (FR
  Cellsius) und Bauklemmen (ES "alineadores de ladrillos").
- "brace/braces" (EN) trifft fast nur Knie-/Ruecken-/Nackenbandagen.
- "beugel" (NL)/"bøjle" (DK) treffen BH-Buegel und Bandagen.
- "tænder" (DK) ist auch das Verb "einschalten", zieht Kuehler/
  Geruchsgeraete.
- "teeth corrector" zieht das V34-Farbkorrektur-Serum (Zahnweiss-Familie).
- "denti storti"/"dientes chuecos"/"dentes tortos" fuehren zu Veneers/
  Zahnblenden und Kliniken, nicht zu Alignern.
- "mascherina"/"bite" (IT) und "hammaskisko" (FI) ziehen CPAP/Schnarch-
  Funnel.
- "tandskenor" (SE) zieht Reiniger fuer Schienen/Prothesen statt Aligner.
- "Zahnspange" (DE) zieht Pflegeprodukte fuer Spangentraeger, keine Aligner.

Empfehlung: diese Nische wie Welle 92 (Zahnaufhellungs-Geraete) als "ueber
Funnelish nicht erneut suchen" fuehren. Naechster Blick fruehestens Januar
2027, nur bei einem konkreten DE/FR/NL-Nebenfund.

### Welle 149 (09.12.2026): Maennlicher Haarausfall/Glatzenbildung EU-weit, 0 Kandidaten

Erstmals gezielt nach dem maennlichen Angle gesucht (Abgrenzung zu Welle 75,
die ueberwiegend weiblich gepraegte Funnel fand), mit Dedupe gegen Welle 75
und Welle 52 (AlphaInfuse/hairlossproductreview/Zephta/Trybello bereits dort
als Brand bekannt).

**Kernbefund:** Maennlicher Haarausfall laeuft EU-weit praktisch nur ueber
Brands (AlphaInfuse, Depura/IT, Zephta, Trybello) oder als Dauerlaeufer
(haarausfallhilfe.com seit 2023). Ein frischer Dropshipping-Funnel mit
Maenner-Angle und Bild-Ads im Fenster existiert in keinem der 11 Maerkte.
IT hat den staerksten lokalen Bestand (Depura, Folixan), aber Depura ist
bereits als Brand/NEIN bekannt und Folixan liegt ausserhalb aller drei
Fenster.

**Teil 1 (DE/AT/CH, NL/BE, FR):** 0 Treffer. Staerkster Grenzfall
tipps.haarausfallhilfe.com (Procapil-Set), 3 Ads im B3-Fenster (10.11.2025),
aber aelteste Ad bereits von 2023 (Dauerlaeufer-Frage offen fuer Jeannine),
seit 11.09.2026 komplett inaktiv. Gesundheits Kompass/Welza-Netzwerk
(trywelza.de, degezondheidgids.nl, Maenner-Angle "Geheimratsecken") Brand-
Signal (9.336 bis 36.789 Likes), ueberwiegend Video.

**Teil 2 (SE, FI, DK, ES, IT, PT, PL, EL, RO, CZ, HU):** 0 Treffer.
AlphaInfuse (EU-weit englisch) klares Brand-Signal (49.039 Likes, 185 aktive
Ads, 247.344 Visits/Monat), staerkste Ads ausserhalb aller drei Fenster.
PT/PL/EL/RO/CZ/HU bestaetigen 0 Haar-Bestand, sowohl per Sprache als auch
per Land doppelt gemessen.

**Watchlist:**
- tipps.haarausfallhilfe.com: offene Frage fuer Jeannine, ob ein Saisonstart
  Nov 2025 fuer B3 zaehlt, obwohl derselbe Funnel schon seit 2023 laeuft.
  Funnel aktuell inaktiv seit 11.09.2026.
- Folixan (silvialocatelli.com, chiaraliguori.com, IT): Maenner-Glatzen-
  Angle mit Vorher/Nachher, bisher ausserhalb des Fensters. Beobachten bei
  neuen Bild-Ads.
- mynuvira.ch/hairboost-adv, swiss-biolabs.com: DHT-Blocker Maenner-Angle,
  bisher nur Video/nur CH (euReach null). Beobachten auf EU-Ableger.
- liveheaven.se ReGrowth, mirano.se Scaluna: einzige maennliche SE-Funnel,
  nur Video, inaktiv.

**Keyword-Fallen:**
- "Haarwuchs"/"haargroei"/"repousse" ziehen Damenbart-/Enthaarungs-Funnel.
- "Kopfhaut" zieht Schuppen-/Pilz-Funnel (Welle 135).
- "haaruitval"/"hiustenlähtö" ziehen Schilddruesen-Funnel (ThyroHerb/
  ThyroWell).
- "man"/"hij" ziehen Prothesen- und Intimrasur-Funnel.
- FR "cheveux" ist zu breit, trifft Kollagen, Foehn-Vergleiche und Potenz
  (gesperrte Nische).
- SE "flint"/"vikar"/"keps" und DA "vige"/"kasket" ziehen fremde Nischen
  (Potenz, Ozempic-Ersatz, Inkontinenz).
- ES "entradas"/"caída del cabello" ziehen LatAm-Shops und Duschfilter.
- IT "Turchia"/"trapianto" liefern fast nur Depura (Brand).
- "adText contains hair" ohne Sprachfilter wird von AlphaInfuse/Zephta
  dominiert.

Naechste Pruefung dieser Nische nicht vor Mitte Januar 2027.

### Welle 150 (09.12.2026): Gicht/Grosser-Zeh-Schmerz EU-weit, 0 Kandidaten

Erstmals dediziert gesucht. WICHTIGER DEDUPE-BEFUND: Die gesamte Gicht-
Produktfamilie (ArthroFix = NordFlex = Arthyra = Uricelle/Ledfri/Uribalance,
alle mit wortgleicher linkDescription "5 Gründe, warum deine Gichtanfälle
immer schlimmer werden") ist J9 bereits bekannt: steht im J9 Success Sheet
als "athrofix" (Zeile 46) und "Arthyra". Jeder zukuenftige Gicht-Fund unter
diesen Namen ist KEIN neues Produkt, sondern Dedupe.

**Kernbefund:** Die Nische war im Sommer 2026 ein grosser Hit (584.485
euReach bei rubelena.com/CH, 262.739 bei amoresh.com/NL), ist aber seit
02.09. bis 19.09.2026 EU-weit komplett abgeschaltet (netzwerkweiter
Stillstand). Aktuell laeuft nur ein kurzer Test (dasgesundheitsjournal.de,
DE, 521 Reach) und ein AU-Ableger (go.usevelaro.com, euReach null, nicht
zaehlbar). Zusaetzliche Heilversprechen-Warnung: die Copy spricht die
Diagnose Gicht direkt an und verspricht "Gichtkristalle aufloesen in
24-48 Stunden", vergleichbar mit der Blutzucker-Sperre aus Abschnitt 19.
Offene Frage fuer Jeannine: soll Gicht aehnlich gesperrt werden?

**Teil 1 (DE/AT/CH, NL/BE, FR):** 0 Treffer in allen Fenstern, ArthroFix-
Netz (rubelena/amoresh/zenlichaam/kamillu) seit 26.08.-10.09.2026 inaktiv.
Hallux-Nebenfund evolve-paris.fr/orthotoe (47.351, gleiche Copy wie bereits
bekanntes ZehenFit/hebratis, NEIN) knapp unter Saisongrenze.

**Teil 2 (SE, FI, DK, ES, IT, PT, PL, EL, RO, CZ, HU):** 0 Treffer.
NordFlex (sundhedsfakta.dk, DK, 69.788) seit 05.09.2026 aus, Funnel SSL-
Fehler. PT/PL/EL/RO/CZ/HU bestaetigen 0 eigensprachigen Bestand sowohl per
Sprache als auch per Land.

**Watchlist:**
- ArthroFix/Arthyra-Netz (rubelena/amoresh/meloina/sundhedsfakta/ceravix/
  healthbloguk/usevelaro): Reaktivierung nicht vor 06.01.2027 pruefen. Bei
  Wiederanlauf sofort als Dedupe gegen Success Sheet "athrofix"/"Arthyra"
  fuehren, kein neuer Kandidat.
- evolve-paris.fr/orthotoe (FR/BE, Hallux): knapp unter Saisongrenze, seit
  03.09.2026 aus.

**Keyword-Fallen:**
- FR "goutte"/"la goutte" treffen "gouttes" (Tropfen): Tinniora, PeakBoost
  (gesperrt), GlucoWave (gesperrt), OregaLife, LiverBoost.
- ES/PT "gota" heisst auch Tropfen, trifft Nutravia/Resurgen/GotaSlim,
  Parfuem, Schmuck. Brauchbar nur "ácido úrico"/"acide urique".
- "cristaux" (FR) trifft Esoterik-Kristalle.
- EN "uric acid" trifft das Prostata-Produkt ProstaPo; "gout" trifft
  Shopify-Kleinfunde.
- DE "Zehen"/"Zehengelenk" ziehen Neuropathie und Nagelpilz (gesperrt).
- DE/NL "Gicht"/"jicht" oft nur Nebenwort in Schmerzlisten (Magnesiumoel,
  CoolRelief-Roller).
- DK "gigt" heisst allgemein Arthritis/Rheuma, zieht Gelenkcreme/
  Kniebandage/Rotlicht. Brauchbar nur "urinsyre"/"urinsyregigt"/
  "gigtkrystaller".
- SE "stortå"/DK "storetå"/ES "dedo gordo"/FI "isovarvas" ziehen Hallux-
  valgus-Funnel statt Gicht.
- Link-Pfad "/nordflex" trifft bei trykittolab.com (IT) eine Thermohose.
- CZ "dna" kollidiert mit DNA, stattdessen "dnou"/"kyselina močová".
- Sprach-Tag "por" ist fuer PT unbrauchbar (zeigt spanischsprachige
  Treffer), nur "country PT" taugt.

Naechste Pruefung dieser Nische nicht vor 06.01.2027.

### Welle 151 (09.12.2026): Mandelsteine/Tonsillensteine EU-weit, 0 Kandidaten

Erstmals dediziert gesucht, inklusive Nachmessung des Welle-108-Nebenfunds
Avren. Abgrenzung zu Welle 108 (Mundgeruch/Halitosis) beachtet.

**Kernbefund:** Mandelsteine sind in allen 11 Zielmaerkten keine Funnelish-
Nische. Der einzige weltweite Funnelish-Bestand (Biomevia/AU, Oramune/
SE+AU, OralHarmony/DE) ist seit Mai bis September 2026 tot, Funnels
antworten 404 oder haben euReach null (AU nicht EU). Was aktuell neu
anlaeuft (Avren SE/NO seit 01.11.2026, Tonsilyx ES seit 03.12.2026), sind
reine Shopify-Video-Tests mit direkter Produktseite statt Advertorial,
scheitern also an der Funnelish-Pflicht.

**Teil 1 (DE/AT/CH, NL/BE, FR):** 0 Treffer. Gesamter Mandelstein-Verkehr
laeuft ueber Shopify/Dachmarken ohne Funnelish (oral-clean.de, Nèvo
TonsilClean, relievu.com, hauchklar.de, lyveli.com). hildas-waren.de/
oralharmony tot (404).

**Teil 2 (SE, FI, DK, ES, IT, PT, PL, EL, RO, CZ, HU):** 0 Treffer.
Avren-Nachmessung: ausschliesslich Video, kein Advertorial, Funnel ist
direkte Shopify-Produktseite, scheitert an Funnelish-Pflicht und
Video-Regel. FREOS (try-freos.com/pages/adv-cripta, IT) hat zwar ein
Advertorial, aber keine Technik-Kennung (kein Funnelish) und ist seit
03.11.2026 ausserhalb des 2-Wochen-Fensters. Oravita (useoravita.com, IT)
zeigt, dass der Bild-Ad-Angle im Fruehjahr 2026 funktionierte (120.145
Reach), ist aber Shopify ohne Funnelish und seit 29.07.2026 inaktiv.
PT/PL/EL/RO/CZ/HU bestaetigen 0 eigensprachigen Bestand.

**Watchlist:**
- Avren (tryavren.com, SE/NO): relevant nur, wenn Bild-Ads oder ein
  Advertorial dazukommen. Nachmessen 16.12.2026.
- Tonsilyx (tonsilyx.com, ES, seit 03.12.2026 neu, IT-Ableger): bisher nur
  Video/Shopify. Nachmessen 16.12.2026.
- Oramune-Netzwerk (fjelda.com/SE und enariv.com/AU, identischer Pfad
  /oramune/artikel bzw. /article, identische Bild-Ads): Netzwerk-
  Fingerabdruck fuer spaetere Reaktivierungspruefung.
- Gesamte Nische: Nachmessen 30.12.2026 zusammen mit der Halitosis-
  Watchlist aus Welle 108.

**Keyword-Fallen:**
- "Mandeln"/"amandelen"/"mandler"/"mandel" bedeuten auch die Nuss/Lebens-
  mittel-Brands. Immer "Mandelsteine"/"Tonsillenstein"/"tonsillsten"/
  "amandelstenen"/"mandelsten" statt "Mandeln" allein verwenden.
- "caseum"/"caséum" trifft Weingueter (Tenuta di Caseo), Kataloge und
  Gesichtspflege-Ads ("boules blanches").
- "bolitas blancas" (ES) trifft Hautpflege und Bettwaesche.
- Englisches "tonsil" zieht in jedem Land dieselben EU-weiten Brand-Ads
  (tryoracare, neutralea, useriverwell) nach oben, kein Beweis fuer einen
  lokalen Markt.
- "tonsillitter" (DK) trifft ein Mandelentzuendungs-Probiotikum, nicht den
  Mandelstein-Spray.
- Halitosis-Begriffe ziehen den stillgelegten EverFresh-/Candida-Bestand
  und Tierbedarf (Hunde-Zahnpflege), nicht mit Mandelstein-Angle mischen.
- "propjes in je keel"/"witte bolletjes" (NL) treffen Raeusper-Ads
  (LungClear/Marivo-Familie) bzw. Lebensmittel, nicht Mandelsteine.
- DAK-Gesundheit und andere Krankenkassen-Aufklaerungsinhalte (ueber 1 Mio.
  Reach) sind kein Produkt, verzerren aber Reach-Sortierungen.

Naechste Pruefung dieser Nische zusammen mit Welle 108 am 30.12.2026.

### Welle 152 (09.12.2026): Gerstenkorn/Lidrandentzuendung EU-weit, 0 Kandidaten

Erstmals dediziert gesucht. Abgrenzung zu Welle 139 (trockene Augen) und
Welle 109/136 (Augenringe/Lid-Lifting) beachtet.

**Kernbefund:** Gerstenkorn/Blepharitis hat EU-weit praktisch keinen
Funnelish-Bestand, unabhaengig von Alter und Reach. Der einzige echte
Blepharitis-Anbieter mit nennenswertem EU-Reach ist thisisweye.com (ES,
"Pack Blefaritis", 285.022 euReach), aber Brand/WooCommerce ohne
Advertorial. Was unter Lidrand-/Augenlid-Begriffen sonst erscheint, gehoert
fast immer zu Nachbarnischen: Lid-Lifting/Traenensaecke (Welle 136),
Augenringe (Welle 109) oder trockene Augen (Welle 139).

**Teil 1 (DE/AT/CH, NL/BE, FR):** 0 Treffer. Einziger echter Treffer
yliva.de/eyvora (DE), aber nur 1.860 Reach und inhaltlich naeher an
trockenen Augen. keloria.nl/products/stm (NL) hat starke Reichweite
(2.223.877) aber nur Video und Shopify. elenovaluxury.com/eyeclear (BE) zu
schwach (max. 2.265).

**Teil 2 (SE, FI, DK, ES, IT, PT, PL, EL, RO, CZ, HU):** 0 Treffer, sowohl
mit engen Nischenbegriffen als auch in einer breiten sprachunabhaengigen
Gegenprobe. SE/FI/DK/IT lieferten nur Lid-Lifting-Fehltreffer. PL und EL
bestaetigen 0 eigensprachigen Bestand; PT/RO/CZ/HU haben Bestand, aber
nichts zur Nische.

**Watchlist:**
- thisisweye.com (ES): nur Marktbeleg, kein Kandidat. Relevant erst, wenn
  ein Funnelish-Betreiber das Angle mit Bild-Ads kopiert.
- zylvea.com (FR, Lidrand-Waermestab): neue dco-Tests seit 26.11./04.12.2026,
  bisher nur schwache Bild-Ad (3.930). Nachmessen 16.12.2026.
- keloria.nl/products/stm (NL): nur relevant, wenn mit Bild-Ads neu startet.
- eloirahealth.com (IE, Waermemaske gegen Nebenhoehlenentzuendung): andere
  Nische, nur Hinweis fuer einen moeglichen Waermemasken/Sinus-Gadget-Lauf.

**Keyword-Fallen:**
- "Gerstenkorn" trifft Lederjacken im Gerstenkorn-Look und Mode.
- "stye"/"styes" (EN) liefern im Funnelish-Bestand kein echtes Produkt,
  nur Zufallstreffer quer durch fremde Nischen.
- "Demodex"/"chalazion"/"acariens" ziehen Rosacea-Funnels oder Tierbedarf
  (Augentropfen fuer Hund/Katze).
- "Meibom"/"glandes de Meibomius"/"Lidrandhygiene" ziehen die Nische
  trockene Augen.
- "compresse chaude"/"warm compress" ziehen Ischias-/Schulter-Advertorials
  oder Hooded-Eyelid-Funnel.
- "chalazion"/"orgelet" ziehen in CH/BE Fremdtreffer (Erotikroman, Haustier-
  Augentropfen).
- "terçol" (PT) trifft ohne Akzent-Beachtung das Fassadenreinigungsmittel
  Tercol.
- "øjenlåg"/"ögonlocken"/"silmäluomet"/"palpebre gonfie" ziehen fast nur
  Lid-Lifting/Augenringe, nie "Augenlid" allein verwenden, nur spezifische
  Diagnosebegriffe.
- "eye wipes" (EN) trifft die Tierbedarf-Brand Uproot Clean.
- "heated mask" (EN) trifft Sinus-Waermemasken, nicht Augenlid-Kompressen.

Naechste Pruefung dieser Nische fruehestens Januar 2027, PT/PL/EL/RO/CZ/HU
dabei nicht einplanen.

### Welle 153 (09.12.2026): Nachtschweiss/Night Sweats EU-weit, 0 Kandidaten

Erstmals dediziert gesucht. Abgrenzung zu Welle 86/124 (Wechseljahre) und
Welle 90 (Hyperhidrose) beachtet.

**Kernbefund:** Ein eigenstaendiger Nachtschweiss-Angle ohne Menopause-
Bezug hat im Funnelish-Bestand praktisch keine Ads. Der einzige echte
Treffer ist Aeris™ Kuehldecke/Kuehlkissenbezug (beautyandhacks.com,
Multi-Brand-Advertorial-Host), aber alle Ads liegen ausserhalb aller drei
Fenster (Start Juli-Aug 2025, inaktiv seit 10.09.2026, keine reine
Bild-Ad ueber 10k). Die Nische ist vermutlich sommersaisonal wie
Hyperhidrose. Alles andere unter Nachtschweiss-Begriffen ist Menopause-
Brand (GroundingWell, WellnessNest, Bloomin, VitalRing) oder nischenfremd
(Klimageraete, Alkoholentzug/Soberra, Intertrigo).

**Teil 1 (DE/AT/CH, NL/BE, FR):** 0 Treffer in allen Fenstern, komplette
Gegenprobe ohne Datum zeigte ebenfalls nichts im Fenster. Staerkster
Fehltreffer SleepCooling/bergxperten.de (Shopify, Brand-Verdacht).

**Teil 2 (SE, FI, DK, ES, IT, PT, PL, EL, RO, CZ, HU):** 0 Treffer. EL/PL
0 Bestand ueberhaupt. WICHTIGER TECHNISCHER BEFUND: die Sprach-Tags fuer
por/ron/ces/hun scheinen eingefroren (juengste getaggte Ad Jan/Feb 2025),
genau wie fruehere Befunde zu PL/HU aus Welle 124. Fuer diese Maerkte ist
der `country`-Lauf Pflicht, nicht nur eine Ergaenzung zum Sprachlauf.

**Watchlist:**
- Aeris™ Kuehldecke (beautyandhacks.com): nur relevant bei Neustart mit
  Bild-Ads ab Fruehjahr/Sommer 2027, vorher Brand-Verdacht pruefen.
  Nachmessen ab 30.04.2027.
- bettwaesche-vergleich.de: rein sommersaisonal, Nachmessen ab Mai 2027.

**Keyword-Fallen:**
- "schwitzen"/"Kühlung"/"zweten"/"verkoelende"/"rafraîchissant"/
  "transpiration"/"svettas"/"sweating" ziehen fast nur Klimageraete und
  Luftkuehler (Haushalt).
- "nächtliches Schwitzen"/"night sweats"/"sueurs nocturnes" ziehen fast
  nur Menopause-Brands (GroundingWell, VitalRing-Familie, WellnessNest,
  Bloomin, orthoterres).
- "empapada"/"empapado" (ES) treffen fremde Nischen (Nicora/norgeroots).
- "svettattacker"/"sudore" plus Nacht treffen Alkoholentzug (Soberra).
- "svettig på natten" trifft Intertrigo-Funnels.
- "viilentävä" (FI) trifft Beinroller, nicht Schlafprodukte.
- "sudar por la noche" trifft Daunendecken-Angebote.
- "cooling comforter"/"cooling pillowcase"/"hot sleeper" sind die
  einzigen Begriffe, die das echte Produkt (Aeris) finden.
- "Bettwäsche" zieht Hautirritations-/Stofftest-Advertorials.

Naechste Pruefung dieser Nische fruehestens Mai 2027 (Sommersaison).

### Welle 154 (09.12.2026): Netzwerk-Mining hildas-waren.de komplett, 0 Kandidaten

Vollkatalog der Domain (Praezedenz Welle 128/140), rund 760 Ads gelesen,
99 Produktpfade erfasst, 123 Funnel-URLs geprueft.

**Netzwerk-Struktur:** Betreibernetzwerk, keine Dachmarke. Jedes Produkt
hat eigenen ™-Namen und eigene Fake-Caption-Domain, "Hildas-Waren" steht
nur im Footer/Impressum. Domainwurzel 404. Nischen komplett gemischt
(Potenz, Diabetes, Nagelpilz, Lunge, Zaehne, Venen, Brust, Schlaf, Haare).
Schwesterdomain **karlundlina.de** (Footer-Support info@karlundlina.de,
Page "Praxis Dr. Julia Hartmann" mit 319 Ads auf karlundlina.de, 129 auf
hildas-waren.de) ist noch NICHT gemined, naechster Netzwerk-Mining-
Kandidat. Weitere Hinweise auf lucylene.com (Schwedische Variante) und
ladyflourish.com (NL, identischer Slimora-Pfad). Page-Batches mit
identischem createdAt 2021-08-09 15:05:14/15 (6 Pages: HautLeben,
VitaHaut Klinik, BloomHaut, DermCare Berlin, HautZeit Plus, FreshHaut)
decken sich mit dem bei castalux dokumentierten Batch, Hypothese: gleicher
Page-Lieferant/Verbund, nicht als Beweis werten. Alle Pages geben sich als
Arztpraxen/Kliniken mit Personennamen aus (Impersonation-Risiko, nie
nachbauen). Fast nur DACH/Deutsch. Abbruch 10.09.2026 (September-
Stillstand wie castalux/blisslins), danach nur eine kurze Testwelle
06.-23.10.2026, seither still.

**Ergebnis:** 0 Kandidaten. Alles entweder gesperrte Nische (Potenz:
HardRise/PowerSurge/MaxErec/Endurelix/BraceLife; Diabetes: VitaGluco/
GlucoBand/GlucoSlim; Nagelpilz: NagelKlar/NailHeal/NailPure/KeratoNail/
MycoDerm), bereits bekannt/Dedupe (VeinHeal=Funnel Sheet SE!C67, GrinEase=
Velodent-Familie, Ozempil=schon bei J9, ClearLenz=Produktfunde Z.3,
UricEase=Gicht-Familie Welle 150), oder mit totem Funnel ausserhalb aller
drei Fenster (Décolleva, Lymphoria, AirPure/PuffiAir, Slimora, u.v.a.).
Einziger aktiver Funnel ist OzemPlus (GLP-1-Verstopfung), aber Dauerlaeufer
seit 04/05.2026 und Funnel 404.

**Nebenfund:** Lymphoria-Copy laeuft wortgleich bei mayaverra.com (ES,
Brand), zentheca.us (nur Video), it.getfeelora.com (IT). Generische
Lieferanten-Copy, kein Funnelish, kein Kandidat.

**Wiedervorlage:** hildas-waren.de nur erneut ansehen, wenn `lastSeen
within 14` neue Pfade ausser ozemplus liefert. karlundlina.de als
Schwesterdomain als naechstes Netzwerk-Mining-Ziel vormerken.

### Welle 155 (09.12.2026): Netzwerk-Mining karlundlina.de/meinkarlundlina.de komplett, 0 Kandidaten

Vollkatalog (rund 800 Ad-IDs, 132 Pfade karlundlina.de, 10 Pfade
meinkarlundlina.de, 171 Funnel-URLs geprueft).

**Wichtiger Befund:** karlundlina.de ist NXDOMAIN (dns.google Status 3).
Lueckenloser Nachfolger ist **meinkarlundlina.de** ab 13.09.2025 (letzte
Ad auf karlundlina.de: 11.09.2025). Funnel laufen nur unter www., die
www-Wurzel ist die bekannte 180.262-Byte-Funnelish-Parkseite, ohne www
liegt ein Shopify-Shop (IP 23.227.38.32, identisch mit hildas-waren.de).

**Netzwerk-Struktur:** Betreibernetzwerk wie hildas-waren.de, keine
Dachmarke, Pages geben sich als Arztpraxen/Kliniken aus. 22 Pages warben
fuer karlundlina.de. NEUER Page-Batch gefunden (createdAt 2022-09-23,
Uhrzeiten 07:11 bis 16:36), verbindet drei Laendernetze als Hypothese:
DACH (karlundlina/hildas-waren, u.a. Klinik Sonnenblick Berlin, Praxis
Dr. Julia Hartmann), DK (hverdagskomfort.dk, voxosa.dk, Dr. Lars Nielsen/
Ella Sørensen) und NL/BE (medischkompas.com, Medischadviesblog). Zusammen
mit dem 2021-08-09-Batch aus Welle 154 (castalux/hildas-waren) ist das
der zweite dokumentierte Page-Batch dieses moeglichen Verbunds. NAECHSTE
MINING-ZIELE: medischkompas.com (NL) und lucylene.com (SE-Variante,
bereits in Welle 154 als Link im GrinEase-Advertorial aufgefallen).

**Ergebnis:** 0 Kandidaten. Potenz/Diabetes/Nagelpilz tauchen erneut mit
ueber 20 Pfaden auf (gesperrt). Alle anderen Pfade (VitaSchlank, GlowStraff,
SunKiss, LidVive, PlantarStuetze, LungenFrei, BuestenForm, HaemorFrei,
ProstataSchub u.v.a.) sind auf karlundlina.de seit 09.2025 tot (NXDOMAIN).
Auf dem Nachfolger meinkarlundlina.de leben die Funnel zwar, aber
lastSeen maximal 08.09.2026, kein Fenster erfuellt (IntimaCare/MaxLoad/
LiverCleanse/Ozempil alle nur dco weit unter 50k). HaemorFrei bereits
Produktfunde Zeile 19 (Dauerlaeufer), Dentora bereits gezeigt.md Zeile 179
(NEIN), Ozempil bereits laut Welle 154 bei J9.

**Wiedervorlage:** nur wenn `link contains meinkarlundlina.de` oder
`karlundlina.de` mit lastSeen within 14 wieder Treffer bringt.

### Welle 156 (09.12.2026): Netzwerk-Mining medischkompas.com und lucylene.com komplett, 0 Kandidaten

Vollkatalog: medischkompas.com 650 Ads auf 21 Pfaden, lucylene.com 298 Ads
auf 29 Pfaden, rund 950 gelesene Ads, 51 Funnel-URLs geprueft.

**Direkter technischer Beweis fuer den Verbund (neu, kein Hypothese mehr):**
im lebenden Advertorial hildas-waren.de/grinease/adv steckt ein versteckter
Link auf lucylene.com/metaslim-sw/lander#next-step (metaslim ist ein
eigener lucylene-Pfad, NL-Abnehmpflaster) UND ein Link auf karlundlina.de.
Damit ist belegt: hildas-waren.de, lucylene.com und karlundlina.de teilen
sich mindestens einen Funnel-Bauer oder ein Funnelish-Konto. Die
Wissensbasis notierte schon "Checkout ueber lucylene.com" bei hildas-waren
(Zeile 1669).

**medischkompas.com:** ueberwiegend SCHWEDISCH, nicht NL (NL-Lander-Texte
auf SE-Funnel uebertragen, z.B. "Circulatie Blog" fuer aederfoerkalkning/SE).
Ad-Zeitraum 05.08.2024 bis 05.11.2025, komplett tot seit 10.09.2026.
Staerkste Funnel: aederfoerkalkning (SE, Potenz, 252.517 dco, gesperrt),
Neurodrops (SE, Tinnitus, 251.617, aber Start 08/2025 vor dem B3-Fenster),
Slagaderblog (NL/BE, Potenz, gesperrt). Einziger Pfad im Nov/Dez-2025-
Fenster ist myoliftblog (GB, haengende Augenlider), aber euReach null und
Funnel 404.

**lucylene.com:** zwei Phasen, NL/BE 08/2024 bis 04/2025 und FI 05.2026
bis 08.2026 (AT-Test), seit 31.08.2026 tot. Staerkster Fund VagiSoft™
(vaginale Trockenheit, 697.739 euReach Bild, Lander lebt mit Fake-
Pressezitaten humo.be), aber Saison 2024, ausserhalb aller drei Fenster.
LeakControl™ (Inkontinenz-Pflaster) und TagAway™ (Warzen, nur Keyword-
Falle in Rezepte Zeile 7881) jeweils ausserhalb Fenster oder Funnel 404.

**Gesperrte Nischen:** Potenz (aederfoerkalkning, Slagaderblog, AlphaFlex
FI, Hypothese IronFlex FI) und Nagelpilz (Nagelschimmelblog). Diabetes
taucht bei beiden Domains NICHT auf.

**Erweiterter Verbund, neue Faeden:**
- Page-Batch createdAt 2023-11-01T07:43:23 (Lydia Freriks, Suzy Harting,
  Eva Hoekstra, alle medischkompas), dritter dokumentierter Batch neben
  2021-08-09 (Welle 154) und 2022-09-23 (Welle 155).
- Just-Jenny-Strang: Page "Dr. Md Amanda Miller" bewirbt try.getjustjenny.com,
  try.justjennyskincare.com, mylinalumiere.com UND medischkompas.com.
  BlogPostVeins (medischkompas) verlinkt zusaetzlich mylinalumiere.com und
  secure.qartel.co (Qartel bereits als Dedupe-Name bekannt).
- Maya-Santos-Strang: Page "Dr. Maya Santos Health" bewirbt lucylene.com
  UND sovaciel.com, novacien.com, puracienne.com (ZA), divanelle.com (FR),
  bellaviele.com. Diese Page ist HEUTE aktiv (17 Ads, +29.316 euReach/7
  Tage), aber nur mit "30-Euro-Apple-Retourbox"-Masche auf bellaviele.com,
  gleiches Muster wie lizolena.com in gezeigt.md, keine Produktnische.

**Dedupe:** kein Produktname dieser Domains steht in gezeigt.md oder den
Wissensdateien, ausser TagAway als Keyword-Falle.

**Wiedervorlage:** medischkompas.com/lucylene.com nur bei `lastSeen within
14`-Treffer erneut ansehen. VagiSoft und Neurodrops nur als Ad-Pool-
Material pruefen, falls J9 Intimtrockenheit oder Tinnitus-Tropfen schon
im Bestand hat. NAECHSTE MINING-ZIELE aus dem 2022-09-23-Batch (Welle 155)
weiterhin offen: hverdagskomfort.dk und voxosa.dk (DK), noch nicht gemined.

### Welle 157 (09.12.2026): Netzwerk-Mining hverdagskomfort.dk/voxosa.dk, 0 Kandidaten

Vollkatalog: hverdagskomfort.dk rund 860 gelesene Ads (Top 600 nach Reach
bis 2.635 Reach, plus B3 und Restpfade) auf 35 Pfaden ueber 10k, voxosa.dk
200 Ads auf 11 Pfaden. B1/B2 (lastSeen within 30) fuer beide Domains 0
Treffer, letzte Sichtung hverdagskomfort 09.09.2026, voxosa 02.09.2026.

**Korrektur Altbestand:** die bisherige Notiz "seit 18.10.2026 keine neue
Ad" zu hverdagskomfort.dk ist falsch, letzter Ad-Start war der 13.05.2026.

**B3-Treffer (9 Pfade, alle Dedupe):** liftara=elaracare (Success Sheet
Z.7), lungero=LungClear (Produktfunde offen), ledara=FlexiVita
(Produktfunde), kontira=UrinaFix (Produktfunde JA), stromara (Research-
Team Z.124 No), svimro=SteadyEar (Research-Team Z.68), protara/
tandprotese=Microvia (Produktfunde JA, gezeigt.md Z.140), frimod
(Produktfunde JA, Success Sheet), nervero=SciaRelief (NEIN, gezeigt.md
Z.140). voxosa.dk hat nur einen B3-Treffer (stromaflex, 30.458, unter
dem Mindestbild-Pfad).

**Netzwerk-Erweiterung:** voxosa.dk ist die Checkout-/Shopify-Domain des
Netzwerks (products.json zeigt Vendor "Voxosa" fuer alle hverdagskomfort-
Produkte plus Mode/Gadgets). Neue Domain norvena.de (NL, Pfadmuster
`/<produkt>/<id>/<sprache>`, wie levenoras.com/zanondo.com/mellunor.com)
ueber versteckten Link im hverdagskomfort.dk/hudskaer-Advertorial
gefunden, aber alle norvena-Starts Dez 2024 bis Jun 2025, ausserhalb
jedes Fensters, kein weiteres Mining-Ziel daraus. Vorlagen-Signatur
"Emma de Vries | 20 september 2024" (bekannte NL/BE-Fake-Persona,
blisslins/LuxMixy) auch auf DK-Advertorials gefunden, dazu niederlaendischer
Ad-Text bei diabea (gesperrt, Blutzucker) identisch zu norvena.de/gluco,
lumingo.nl, verzacht.com, wholende.de, philoora.com.

**Verbund-Hypothese DACH/DK/NL (Welle 155):** nur teilweise gestuetzt.
DK-zu-NL ist technisch belegt (Vorlagen, Sprache, versteckter Link).
DK-zu-DACH beruht weiterhin nur auf dem Page-Batch 2022-09-23, ohne
geteilte Domain/Mail/Checkout/Page; im selben Batch steckt auch "Health
Digest" (ClickFunnels, vermutlich fremder Betreiber), also ist der
Page-Batch moeglicherweise nur ein gemeinsamer Page-Haendler, kein Beweis
fuer denselben Betreiber.

**Gesperrte Nischen:** Potenz (potera), Diabetes (diabea, norvena/gluco),
Nagelpilz (neglera). Leistenpilz (klofri) offen, analog zu Fusspilz
behandelt.

**Einschaetzung Netzwerk-Mining-Kette:** dieser Zweig (hverdagskomfort/
voxosa/norvena) ist jetzt durchgemined und liefert kein weiteres frisches
Ziel. Die Kette hildas-waren/karlundlina/medischkompas/lucylene/
hverdagskomfort/voxosa/norvena gilt damit als weitgehend ausgeschoepft.
Naechste Wellen wieder als Nischen-Keyword-Sweep.

**Wiedervorlage:** nur bei `lastSeen within 14`-Treffer fuer eine der
sieben Domains.

### Welle 158 (09.12.2026): Besenreiser/Spider-Veins-Nische EU-weit, 0 Kandidaten

Beide Teile (DE/AT/CH+NL/BE+FR und SE/FI/DK/ES/IT/PT/PL/EL/RO/CZ/HU)
abgeschlossen, zusammen rund 150 gesehene Websites. Besenreiser laeuft in
keinem EU-Markt als eigener Funnelish-Funnel mit Bild-Ads ueber 10k im
Fenster. Es taucht nur in vier Formen auf: als Nebenclaim im gesperrten
Venen-Netz (Welle 102), als Nebenclaim von Lymph-Leggings-Shops, bei
Brands/Kliniken, oder als reiner Video-Test ohne Bild-Ad.

**Staerkste Einzelfunde, alle ausgeschlossen:**
- hebratis.com/zelvani: einzige wirklich Besenreiser-spezifische Creme,
  aber nur Video (14.891), Start 07.11.2026, inaktiv seit 19.11.2026.
  Domain bereits in gezeigt.md (Relmora/ZehenFit/KurvenLift).
- daily-wellness24.com/veniselle (ES-Schwerpunkt, Page "Bio Care", 735
  aktive Ads seit 09.2026): nur Video, staerkste Ad 31.239 (ES). Hypothese
  fuer eine kuenftige ES-Suche: dort koennten Bild-Ads laufen.
- Venalux-Netz IT (5 Betreiber, bis 3,25 Mio. euReach, Krampfadern-
  Ratgeber statt Besenreiser): reine Videos, inaktiv seit Anfang
  September. Nicht Teil von Welle 102, neu notiert.
- Cevoria (frazeks.com, sernalique.com, US/GB, Start Nov/Dez 2026): neuer
  Ableger des Lorevane-Netzes aus Welle 102.

**Gesperrte Nischen:** Venen-Netz aus Welle 102 (Venaire/Venora/Vascura/
VeinHeal/Lorevane inkl. neuem Cevoria-Ableger) bewusst nicht erneut
bewertet.

**Fazit:** Besenreiser als eigene Nische gilt jetzt als erschoepft,
analog Welle 101/102. Watchlist-Hinweis aus Teil 2: Dermevia
(try.norgeroots.com/dermevia-es, ES, 119.550 euReach, Nachbarnische
blaue Flecken/duenne Haut) ausserhalb jedes Fensters, aber als Einstieg
in eine eigene Subnische "blaue Flecken/duenne Haut" vorgemerkt.

**Wiedervorlage:** nur wenn Bio Care/veniselle in ES Bild-Ads startet
oder Venalux IT reaktiviert.

### Welle 159 (09.12.2026): blaue Flecken/duenne Haut-Nische EU-weit, 0 Kandidaten

Beide Teile (DE/AT/CH+NL/BE+FR und SE/FI/DK/ES/IT/PT/PL/EL/RO/CZ/HU)
abgeschlossen, zusammen rund 130 gesehene Websites. Die Nische hat 2026
gut funktioniert (mindestens 9 Dermevia-Domains, bis 446.730 euReach bei
shop2cen.com NL), ist aber seit dem netzwerkweiten Stillstand um den
10.09.2026 komplett tot. Keine Ad in 14 der 14 geprueften Maerkte erfuellt
eines der drei Fenster aus 29.1.

**Dermevia-Familie (9 Domains) gezielt geprueft:** try.norgeroots.com
(ES), ellanza.com, yalyabeauty.com, try.brenoro.com (FR), elenoura.com
(NL), orviene.com (DK), eudala.com (FI), hildas-waren.de, mirioly.com/
der182 (IT). `lastSeen within 30` ergibt 0 Treffer, letzte Sichtung
22.10.2026 (Dermevia) bzw. 10.09.2026 (Hauptbestand). Staerkste Einzel-Ad
shop2cen.com/dermashield (NL) mit 446.730 euReach, Hook "Oma, warum hast
du so viele blaue Flecken".

**Grenzfall ausserhalb Auftrag:** OceAura (try.evolve-paris.fr, FR/BE,
Crêpe-Haut-Koerperoel, bis 263.677 euReach, Dauerlaeufer seit Feb/Apr
2026, kein Fenster erfuellt). evolve-paris.fr bereits als Netzwerk
bekannt (Dentora/RaciFlamme, gezeigt.md). Hypothese (ungeprueft): die
Hook-Vorlage "57, Lotion statt Oel, Santorini" (OceAura/FirmGlow/
Velvaerelift) koennte Vorlage fuer J9s eigenes FI-Produkt Glowina Oil
sein, kein Dedupe-Check durchgefuehrt.

**Fazit:** Nische in allen 14 Maerkten erschoepft.

**Wiedervorlage:** nur wenn `link contains dermevia, der182, skinrevive,
hudvarn, hudshield, purelift, peauneuve` mit `lastSeen within 14` wieder
Treffer liefert, oder kelmavorra.com/d275d (DE, frischer Test seit
07./08.12.2026, bisher nur 261 euReach) hochskaliert.

**Keyword-Falle:** "piel fina"/"pelle sottile" treffen fast nur
Faltencremes statt duenner Haut.

### Welle 160 (09.12.2026): dunkle Achseln/Hyperpigmentierung-Nische EU-weit, 0 Kandidaten

Beide Teile (DE/AT/CH+NL/BE+FR und SE/FI/DK/ES/IT/PT/PL/EL/RO/CZ/HU)
abgeschlossen, zusammen rund 150 gesehene Websites. Dunkle Achseln sind
in keinem der 14 Maerkte eine Funnelish-Nische, keine der drei Fenster
aus 29.1 ist irgendwo erfuellt. Die Nische laeuft ausschliesslich ueber
Shopify-Produktseiten (`/products/`) und Brands, fast durchgehend Video.

**Staerkste Nebenfunde, alle ausgeschlossen (Brand oder Shopify/Video):**
mymosa.fr (FR, 265.093, Brand-Verdacht 2.227 Likes), curma.fr (FR,
226.667, Brand), labo-acm.com/Dépiwhite (FR, 738.118, 20.113 Likes,
Brand), jadia-skin.com (FR, 791.711, 12.990 Likes, Brand), melplexion.com
(NL, 201.233, Brand-Verdacht), biocenti.com (ES, 555.352, Shopify/Video,
Brand-Verdacht), bellamujer.site (ES, 136.444, Shopify/Video),
korean-essence.se (SE, 36.856, Shopify/Video, inaktiv).

**Keyword-Fallen:** "armhålor"/"kainalot"/"armhuler"/"ascelle" ziehen
Haarentfernung und Schweiss statt Pigmentierung. "axilas" zieht
Lateinamerika. haferloewe.de (DE) nennt dunkle Achseln als Symptom der
Insulinresistenz, also Randgebiet der gesperrten Diabetes-Nische.

**Fazit:** Nische in allen 14 Maerkten fest in Brand-/Shopify-Hand, keine
Funnelish-Advertorial-Struktur. Fuer kuenftige Wellen nicht erneut
ansetzen.

**Wiedervorlage:** nur wenn ein Funnelish-Betreiber eine Kojic- oder
Arbutin-Achselcreme mit Bild-Ads startet, am ehesten in ES oder SE.

### Welle 161 (09.12.2026): Winterdepression/Lichttherapie-Nische EU-weit, 0 Kandidaten

Beide Teile (DE/AT/CH+NL/BE+FR und SE/FI/DK/ES/IT/PT/PL/EL/RO/CZ/HU)
abgeschlossen, zusammen rund 400 gesehene Websites/Pages (ohne
Datumsgrenze, deckt damit automatisch alle drei Fenster aus 29.1 ab).
Lichttherapie-/Tageslichtlampen gegen Winterdepression (SAD) existieren
in AfterLib in KEINEM der 14 Maerkte als Funnelish-Nische, auch nicht
ausserhalb der Fenster. Die Nische laeuft ausschliesslich ueber Marken
(Beurer DE, Luminette FR, AYO NL, NorthRay FI) oder winzige Shopify-
Produktseiten unter 10k Reach.

**Keyword-Falle:** "Lichttherapie"/"luminothérapie"/"lichttherapie"
treffen im Funnelish-Bestand fast ausschliesslich LED-Gesichtsmasken,
Rotlicht-Bandagen oder Nagelpilz-Lichtgeraete (gesperrte Nische).

**Grenzfaelle (Supplement statt Lampe, alle ausgeschlossen):** DopaFlow
(velvata.com, DE/AT, "mehr emotionale Balance im Winter", nur 1 Bild-Ad
ueber 10k mit 30.848, Rest unter 530, inaktiv seit 09/2026), Moodora-NL
(bodynity.com, 13.489, ausserhalb B3), ApothekenReport (AT, ShinyHair-
Dachmarke, 5.835).

**Fazit:** Nische in allen 14 Maerkten ohne Funnelish-Struktur, nicht
bedienbar. Fuer kuenftige Wellen nicht erneut ansetzen, ausser ein
Funnelish-Betreiber startet eine Tageslichtlampe mit Advertorial.

### Welle 162 (09.12.2026): Spliss/Haarbruch-Nische EU-weit, 0 Kandidaten

Beide Teile (DE/AT/CH+NL/BE+FR und SE/FI/DK/ES/IT/PT/PL/EL/RO/CZ/HU)
abgeschlossen, zusammen rund 215 gesehene Websites. Spliss/Haarbruch ist
in keinem der 14 Maerkte eine eigene Funnelish-Nische. "Haarbruch" und
"brüchiges Haar" treten im Bestand fast nur als Nebenhook von Haarausfall-
Produkten auf (Welle 75, dort korrekt gezaehlt, hier nicht als Kandidat
gewertet) oder bei Duschfiltern/Kollagen. Die Nische existiert real nur
ueber Marken-Shops auf Shopify (Hickap 1,46 Mio. euReach, Redken/primor.eu,
Valquer, Madara, Hairlust), nie ueber Funnelish-Advertorials.

**Einziger echter Funnelish-Spliss-Funnel:** se.veraholm.com/eu021
("Mitt trick mot kluvna toppar", SE), 2 Video-Ads (130.557 und 27.340
euReach), Start 05.02.2024, inaktiv seit 10.09.2026. Faellt an allen drei
Fenstern (29.1) und an der Video-Regel (29.3).

**Keyword-Falle:** NL-Keyword "haar" bedeutet auch "ihr/sie" (Pronomen-
Treffer). "keratin"/"frizz"/"tørt hår" ziehen in DK/SE fast nur Fremd-
nischen. "kluvna toppar" ist der einzige SE-Begriff mit echten Treffern.

**Fazit:** Nische in allen 14 Maerkten ohne Funnelish-Struktur. Naechste
Pruefung fruehestens Januar 2027 oder bei Reaktivierung von veraholm.

### Welle 163 (09.12.2026): Mundtrockenheit-Nische EU-weit, 0 Kandidaten

Beide Teile (DE/AT/CH+NL/BE+FR und SE/FI/DK/ES/IT/PT/PL/EL/RO/CZ/HU)
abgeschlossen, zusammen rund 500 gesehene Websites/Treffer (ohne
Datumsgrenze, deckt alle drei Fenster aus 29.1 ab). Mundtrockenheit/
Xerostomie hat in KEINEM der 14 Maerkte einen Funnelish-Bestand. Die
Nische liegt vollstaendig in Pharma- und Markenhand (GUM, TePe, ApaCare,
VITIS, Curasept, XeroLacer, Xylimelts, EKULF), nie Funnelish. In
Funnelish-Ads kommt trockener Mund nur als Nebensymptom vor (Schnarchen,
Rauchstopp, Prothese, Blase/Inkontinenz, Sinus).

**Einziger thematisch naher Fund:** NordGum (sundhedsfakta.dk, DK),
Sjögren-Hook, aber Angle ist Zahnfleisch/Karies, nur 1 Ad ueber 10k
(32.063), ausserhalb aller Fenster (Start 11.04.2026, inaktiv seit
05.09.2026).

**Keyword-Fallen:** "torr mun"/"tør mund"/"muntorrhet" treffen
Nebenwirkungstexte in Blasen-/Inkontinenz-Advertorials. "bocca secca"/
"boca seca" treffen Schnarchen/Nasenverstopfung. "saliv"/"spyt"/"saliva"
treffen Prothesenhaftmittel. "Sjögren" trifft Fremdmarken.

**Fazit:** Nische in allen 14 Maerkten ohne Funnelish-Struktur, nicht
bedienbar. Nicht erneut ansetzen, ausser ein Funnelish-Betreiber startet
ein Mundspray/Lutschtabletten mit Advertorial.

**Angrenzender Hinweis aus Teil 1:** Mundpflaster gegen Mundatmung
(mouth tape, in-flow.fr FR) ist eine eigene, noch nie durchsuchte
Subnische, Brand-Verdacht (4.382 Likes, 235 aktive Ads), bisher nur
Video. Als naechste Welle vorgemerkt.

### Welle 164 (09.12.2026): Mundpflaster/Mundatmung-Nische EU-weit, 0 Kandidaten

Beide Teile (DE/AT/CH+NL/BE+FR und SE/FI/DK/ES/IT/PT/PL/EL/RO/CZ/HU)
abgeschlossen, zusammen rund 230 gesehene Websites. Mundpflaster gegen
Mundatmung (mouth tape) hat in KEINEM der 14 Maerkte einen Funnelish-
Bestand, in keinem der drei Fenster. Die Nische ist reine Shopify-
Markenware (DK staerkster Markt mit 7 Marken: nattelyst.dk, feelair.dk,
nosefix.dk, funktionelterapi.dk, healthsky.dk, relievepro.dk, easy-
breath.dk; ES mit Gudslip 3,48 Mio. euReach; FR mit in-flow.fr, bereits
Welle 163 als Brand vermerkt, 242 aktive Ads, Technologien Shopify/
Pagefly/Klaviyo/Loox, kein Funnelish).

**Keyword-Falle:** Mundpflaster-Begriffe ("mouth tape", "muntejp",
"suuteippi") ziehen im Funnelish-Bestand Schnarch-/Kiefer-/Nasen-
Advertorials, die Mundpflaster nur als gescheiterte Alternative nennen.
In PT/PL/GR/CZ/HU erscheint ausschliesslich die Brand groundingwell.com
(Erdungslaken) als einziger Treffer, reiner Fehlgriff.

**Watchlist (Nebenfund, kein Kandidat):** Kinder-Mundatmungs-
Haltungskissen skaliert gerade als Video/Shopify: monsori.nl (109.267,
aktiv), lulabini.de (404.557), nuagery.com FR (71.756, inaktiv).

**Fazit:** Nische in allen 14 Maerkten ohne Funnelish-Struktur. Nicht
erneut ansetzen, hoechstens Wachposten ueber `link contains` auf
Mundpflaster-Pfade.

### Welle 165 (10.12.2026): Zahnstein/Zahnbelag-Geraete-Nische EU-weit, 0 Kandidaten

Beide Teile (DE/AT/CH+NL/BE+FR und SE/FI/DK/ES/IT/PT/PL/EL/RO/CZ/HU)
abgeschlossen, zusammen rund 130 gesehene Websites. Zahnstein-/Plaque-
Entferner-Geraete (Ultraschall) haben in keinem der 14 Maerkte einen
Funnelish-Funnel in einem der drei Fenster. Zahnstein-Geraete fuer
Menschen laufen nur ueber Shopify-Video-Produktseiten (lyra-officiel.fr
1,2 Mio. euReach, dentaclean.se 764.186, onneksi.com IT). Der Funnelish-
Bestand zum Keyword "Zahnstein" ist zu ueber 80% Tierbedarf (Vetsonic,
dentapet, freshbite, BarkGuard und weitere, Abschnitt 6).

**Einziger relevanter Funnelish-Fund:** PlaqueFree™ Enzym-Schaum (kein
Geraet), Netzwerk rubelena.com (DE/AT/CH) + beter-leven.com/crysensa.com
(NL/BE), bis 477.832 euReach, aber seit dem netzwerkweiten Stillstand ab
10.09.2026 komplett tot (aelterster Start 11.06.2026, kein Fenster
erfuellt). Frischer Ableger Vespera™ (cleanhealthjournal.com, FR,
29./30.11.2026, 20 Bild-Ads, max. 1.414 euReach, noch zu klein) ist
dieselbe Dedupe-Familie.

**Keyword-Fallen:** "Zahnstein"/"tandsteen"/"tartre"/"sarro" ziehen
ueberwiegend Tierbedarf. "tartre" zieht zusaetzlich Haushalt (WC,
Kalk). "plack"/"ultraljud" (SE) treffen Arterien-/Blutdruck-Claims.
AfterLibs `link contains` trifft nur ganze Tokens, "plaque" findet
"/plaquefree/" nicht.

**Fazit:** Nische in allen 14 Maerkten ohne nutzbaren Funnelish-Bestand.
Watchlist: PlaqueFree-Neustart, Vespera-Skalierung, dentaclean.se falls
Funnelish-Advertorial kommt (nachmessen ca. 30.12.2026). Nicht vor
Januar 2027 erneut ansetzen.

### Welle 166 (10.12.2026): Wadenkraempfe/naechtliche Beinkraempfe-Nische EU-weit, 0 Kandidaten

Beide Teile (DE/AT/CH+NL/BE+FR und SE/FI/DK/ES/IT/PT/PL/EL/RO/CZ/HU)
abgeschlossen, zusammen rund 430 gesehene Ads/Websites. Wadenkraempfe/
naechtliche Beinkraempfe haben in KEINEM der 17 Maerkte (alle Zielmaerkte
ausser UK/NO) einen Funnelish-Funnel in einem der drei Fenster, in
keiner Produktform (Magnesium-Spray/-Gel, EMS-Geraet, Kompressionssocke
mit Krampf-Angle).

**Keyword-Falle:** "Krampf"/"kramp"/"crampe" treffen fast ausschliesslich
Verdauung (Verstopfung), Statin-Copy und Neuropathie. Neuropathie-Copy
ist oft Diabetes-nah und damit teilweise gesperrt (Abschnitt 19). Passt
zur Nachbarnische Restless Legs (Welle 121, EU-weit ebenfalls 0).

**Staerkste Einzelfunde, alle ausgeschlossen:** myhealthbeam
Kompressionssocken mit Krampf-Hook (NL, "Wakker van krampen?", nur 2.749
euReach, Video, inaktiv, Brand-Verdacht 33.297 Likes), shopchillvio
Beinmassagegeraet (ES, Angle ist allgemeiner Beinschmerz nicht Krampf,
13.938, inaktiv).

**Fazit:** Nische EU-weit ohne eigenen Funnelish-Angle. Nicht erneut
ansetzen ohne neue Datenlage.

### Welle 167 (10.12.2026): Sinusitis/Nasennebenhoehlen-Nische EU-weit, 0 Kandidaten

Beide Teile (DE/AT/CH+NL/BE+FR und SE/FI/DK/ES/IT/PT/PL/EL/RO/CZ/HU)
abgeschlossen, 11 Maerkte einzeln gesucht, zusammen rund 170 gesehene
Ads/Websites. Sinusitis/Nasennebenhoehlen haben in KEINEM der 11
Zielmaerkte einen Funnelish-Funnel in einem der drei Fenster. Abgrenzung
zu Welle 141 (Nasendilatator/Nasenverstopfung) wurde eingehalten,
Treffer dort wurden nur notiert, nicht gewertet.

**Staerkste Einzelfunde, alle ausgeschlossen:**
- AirCure Nasenreiniger (prodigyberlin.de/aircure, femabel.com/clearflow,
  DE/FR): nur 1 Ad ueber 10.000 euReach, DCO nicht reines Bild, damit
  die B3-Pflicht von 3 Ads ueber 10.000 nicht erfuellt.
- ReliefRay/FiruTech/ClearSinus Rotlicht-Sinusgeraete: nur Video-Ads.
- ThermoRelief/ThermoSoulage/ThermoMask, beheizte Sinus-Waermemaske,
  vierfach vertrieben und damit das staerkste Produkt im gesamten
  Funnelish-Bestand der Nische: elaracare.de/thermorelief/adv (DE/AT,
  29.916 euReach, Video, Start 20.04.2026), eloirahealth.com/thm (IE,
  20.282, Bild, Start 26.02.2026), castalux.com/fr-thermosoulage/adv
  (FR/BE, 13.223, Bild, Start 01.04.2026), unamae.com/thermorelief-mask
  (SE, 2.334 bzw. 2.854). Alle vier activeDuplicates 0, alle Teil des
  netzwerkweiten Stillstands ab 10.09.2026, alle gestartet 2026 (nicht
  Nov/Dez 2025), keine Ad aktuell aktiv oder erst vor 2 Wochen ausgelaufen.
- SinusClear IT (tjdeals.co): 3.670 euReach, inaktiv seit 15.11.2026,
  stand schon auf der Watchlist zum Nachmessen, weiter zu klein.
- Aeriva (ceravix.com, IT), AeroSinus (fi.noreliashop.com/follica, FI),
  NasalClear (discount.nervena.com, DK): alle unter 4.000 euReach oder
  nur Video.
- Brand/Shopify ohne Funnelish: nuvira.se (Sinus One/Pro, bis 306.968
  euReach), elza-paris.com, Puressentiel, Lignosus (de.lignosus.com,
  ca.lignosus.com, 69.199 bzw. 70.811, Pilz-Supplement-Marke).

**Keyword-Fallen:** "sinus" (DE, FR, RO, NL) trifft Wechselrichter
("reiner Sinus") und das Fahrrad Winora Sinus. "bihålor" (SE) und
"bihuler" (NO) ziehen Luftreiniger und Milbengeraete (Clario, bereits
Z.15 im Sheet). "lavaggi nasali" (IT) zieht Nasenverstopfung/Schnarchen
(Welle 105/141). "senos nasales" (ES) liefert im Funnelish-Bestand
nichts. "Cool Breath" als Page-Name ist keine Sinus-Page.

**Watchlist, kein Kandidat:** ThermoRelief/ThermoSoulage/ThermoMask
erst bei einem Neustart des Netzwerks nachmessen. AirCure
(prodigyberlin.de/aircure) auf einen Winter-2026-Neustart mit mehr
Bild-Ads pruefen. Ein Nebenfund aus Teil 1 (danerra.com/puurskin, NL/BE,
2 frische Bild-Ads, Start 19.10.2026, damit schon laenger als 3 Wochen
aktiv und ausserhalb von Fenster B1) wurde nicht weiter verfolgt, da er
nach eigener Einordnung des Sucher-Agenten in keines der drei Fenster
faellt; bei einer spaeteren Sinusitis-Nachsuche gegenpruefen, falls er
dann noch aktiv ist.

**Fazit:** Nische EU-weit fast vollstaendig in Brand-/Video-Hand, der
einzige relevante Funnelish-Funnel (ThermoRelief-Familie) liegt seit
10.09.2026 netzwerkweit auf Eis. Nicht vor einem erkennbaren Neustart
erneut ansetzen.

### Welle 168 (10.12.2026): Schlafapnoe/Sleep-Apnea-Gadget-Nische EU-weit, 0 Kandidaten

Beide Teile (DE/AT/CH+NL/BE+FR und SE/FI/DK/ES/IT/PT/PL/EL/RO/CZ/HU)
abgeschlossen, 14 Maerkte einzeln gesucht, zusammen rund 160 gesehene
Websites. Schlafapnoe hat in KEINEM Zielmarkt einen eigenstaendigen
Funnelish-Funnel. Abgrenzung zu Welle 105 (Schnarchen) und Welle 141
(Nasendilatator) wurde eingehalten: nur Funde mit explizitem Apnoe-/
CPAP-Wort oder Kieferschiene als Hauptprodukt wurden geprueft.

**Kernbefund:** Was "Apnoe"/"apnée"/"apnea"/"CPAP" im Text nennt, ist
durchgehend Schnarch-Bestand (SnoreEase/SnoreFree/SnoreCure/SnoreGuard/
SnurkStop/SleepPulse-Familie, siehe Welle 105), der CPAP nur als
gescheiterte Alternative im Hook erwaehnt. Ein eigener Apnoe-Funnel mit
3 Bild-Ads ueber 10.000 euReach in einem der drei Fenster existiert in
keinem der 14 Maerkte. Fast der gesamte Bestand ist seit 10.09.2026
netzwerkweit inaktiv; `lastSeen within 14` ergab in DE/NL/FR/SE/FI/DK/
ES/IT ueberall 0 bis wenige Treffer, keiner davon ein Apnoe-Produkt mit
Bild-Ads ueber 10k.

**Staerkste ausgeschlossene Funde:**
- DrSnooze Kieferschiene (doktoreins.com, SE): staerkste Bild-Ad nur
  39.133 euReach, Start 09.10.2025, also vor Fenster 3; die Videos im
  Fenster (bis 203.369) zaehlen nach Abschnitt 29.3 nicht.
- Sofela AirFlow (sofelaofficiel.com, FR): 5.800.285 euReach, aber nur
  Video, Dauerlaeufer seit 17.03.2024, Brand-Verdacht (Mehr-SKU-Shop).
- spencer-foster.co/important und vitamor.fr/snoreguard (FR): staerkste
  Bild-Ads 372.873 bzw. 168.546, aber Start Juli/Sept 2025, vor jedem
  Fenster, inaktiv seit 10.09.2026, beide mit Heilversprechen-Flag
  ("VAINCU definitivement", "met fin ... a l'apnee obstructive").
- ebellita.com/adv-snoreease (DE) und SnoreCure-Familie (jholine.nl,
  vyensa.com): Dedupe mit Produktfunde Z.21/gezeigt.md Z.144, Starts vor
  Fenster 3, Heilversprechen-Flag ("CPAP gehort der Vergangenheit an").
- AirFlow (din.healio.se, SE/FI/DK/IT): Dauerlaeufer seit 2023/24, reiner
  Schnarch-Angle trotz Apnoe-Wort im Namen.
- SleepEase Pro NEMS-Halsmuskelstimulator (`/slp995/eas` auf 6 Domains:
  swedhealth, helsiheal, axisheal, oroheal, glevaraa, berlyheal): staerkste
  Ad nur 7.134 euReach, unter 10k, aber explizites Heilversprechen
  ("CPAP botar inte somnapne. Det har gor det.").
- RespiraNotte/SnoreSense (IT/DK), BreatheRest (SE), PulseAir (FI/SE,
  schon Welle 140 gemined), SnoreFree-Armband und SnoreAway (SE/DK, schon
  Welle 105 SnoreFree-Netz): alle unter der 3-Ads-Pflicht oder vor dem
  Fenster.

**Heilversprechen-Flags gesehen, nicht gemeldet:** mehrfach "CPAP gehoert
der Vergangenheit an" / "zeg vaarwel tegen CPAP" / "dites adieu au CPAP" /
"permanent loese soevnapnoe ... ved roden" / "certifie par l'Assurance
Maladie" (buvela, FR/IE) als direkte Heilungsbehauptung gegen eine
Diagnose. Fuer eine spaetere Nachsuche: diese Nische ist Heilversprechen-
anfaellig wie Diabetes/Neuropathie, aber nicht in Abschnitt 19 gesperrt.

**Keyword-Fallen:** "CPAP"/"apnée"/"apneu" stehen fast immer als
gescheiterte Alternative in Schnarch-Copy, kein Alleinbeleg fuer ein
Apnoe-Produkt. "Unterkiefer"/"mâchoire"/"kaak" ziehen Zahnprothesen-
Funnel. "Atemnot"/"essoufflé" ziehen Lungen-Advertorials. "Rückenlage"/
"Seitenschläfer"/"slaaphouding" ziehen Schlaf-/Nackenkissen statt
Positionstrainer. "apnø"/"søvnapnø" (DK) zieht Abnehm-Copy und
Nackenkissen. "apnea" (ES/IT) zieht Lungen-/Raucher-Funnel und
Nasenspray-Advertorials aus Welle 141. "férula"/"mentonera" (ES) ziehen
Hallux-Schienen.

**Watchlist, kein Kandidat:** SleepEase Pro NEMS (`/slp995/eas`,
6 Domains) bei einem Reach-Wachstum nachmessen. vivluna.com/sleepfit
Kinder-Houdingskussen (NL/BE, Mundatmung bei Kindern ohne Apnoe-Angle,
3 Bild-Ads 39.373/29.047/16.926 euReach, activeDuplicates 1, lastSeen
09.12.2026) ist kein Apnoe-Fund. Vor einer eigenen Kinderschlaf-Welle
pruefen: vivluna.com ist bereits als Dachmarke abgelehnt (Betreibernetz
vivluna.com, Zeile 1085 ff., 6 SKUs unter gemeinsamem vendor "VIVLUNA",
Eloria™-Urteil Nein, dort schon "vivluna SleepFit = NEIN" bei Welle 55
notiert, Zeile 4397). Die Bild-Ads hier sind frischer, aber das
Brand-Urteil bleibt dasselbe Netz, kein neuer Pruefauftrag noetig.

**Fazit:** Schlafapnoe ist EU-weit kein eigener Funnelish-Markt, sondern
nur ein Nebenclaim im laengst erschoepften Schnarch-Bestand. Nicht
erneut ansetzen ohne neuen Anlass (z.B. einen frischen CPAP-Alternativen-
Launch).

### Welle 169 (10.12.2026): Massagepistole/Percussion-Massager-Gadget EU-weit, 0 Kandidaten

Beide Teile (DE/AT/CH+NL/BE+FR und SE/FI/DK/ES/IT/PT/PL/EL/RO/CZ/HU)
abgeschlossen, 14 Maerkte einzeln gesucht, zusammen rund 430 gesehene
Ads/Websites. Massagepistolen/Percussion-Massager haben in KEINEM der
14 Zielmaerkte einen Funnelish-Funnel in einem der drei Fenster.
Abgrenzung zu EMS (Welle 81), Ruecken-ohne-Geraet (Welle 89) und
Haltungstrainer (Welle 85) eingehalten; FITGUN/FGN (Welle 54) wurde wie
vorgegeben nicht erneut geprueft.

**Kernbefund:** Die Nische ist EU-weit eine reine Marken-/Shopify-Nische
ohne Funnelish-Dropshipping-Bestand, aehnlich wie EMS (Welle 81).
Sprachuebergreifend gibt es im gesamten Funnelish-Bestand nur EIN
echtes Percussion-Geraet (Paris Picks, FR) und zwei weitere 2024er
Dauerleichen (mediflash.nl/sanorex.nl, NL), alle ausgeschlossen.

**Staerkste ausgeschlossene Funde:**
- Paris Picks (parispicks.com, FR): 19.870 euReach, Start 31.12.2025,
  nur 1 Video-Ad statt 3 Bild-Ads, Preisanker "99€ -> 9€", 59 Likes,
  inaktiv seit 25.04.2026. Einziger echter Funnelish-Percussion-Funnel
  EU-weit.
- MysticThrob "massagepistool 2.0" (mediflash.nl, NL) und identische
  Copy auf sanorex.nl: beide aus 2024, Video 135.986 bzw. 11.277
  euReach, inaktiv seit 3+ Monaten, Page mit 21.077 Likes (Brand-Signal).
- TheraPoint/SpineSoothe (frilume.com/din.healio.se, SE): 135.921 bzw.
  273.204 euReach, aber Liegemassagegeraet/Nacken-Trigger, keine
  Pistole, beide Video, einer Dauerlaeufer seit 12.12.2023.
- Reine Marken ohne Funnelish, EU-weit aktiv: Pulsio (pulsio.eu, FR,
  2.530.729 euReach, 15.608 Likes), JOLT Recovery (getjolt.fr, 13.989
  Likes), AVA Advanced Recovery (avacr7.com, ES, MiniGun-Bild-Ad 25.000
  euReach aktiv), Theratex (lefaya.de, DE, 261.590 euReach), Blackroll,
  SKG, Orthomechanik OrthoGun, Dynamic Bike Care Therminator.

**Keyword-Fallen:** "massage gun"/"Massagepistole"/"pistolas de masaje"
stehen in Funnelish-Copy fast immer als gescheiterte Alternative
("Heating pad. Massage gun. Stretching pillow."), kein Alleinbeleg
(betroffen: MagicPro/myvitality, Halipax, Hyperblade/Cervitrax,
EaseNordic Axon, Qelara, Nekora/monsori.nl, Koprez). "percussion"/
"perkussion" ziehen Schlagzeug-Samples. "pistola"/"pistole"/"pistol" im
Link-Pfad ziehen Werkzeug (Nagelpistole, Lackierpistole, Bohrmaschine).
"triggerpunkt"/"muskelspänningar"/"masaje profundo"/"contratture" ziehen
Nacken-/Magnesium-/Fibromyalgie-Funnel und Neuropathie (Diabetes-Naehe).
NL "gun" trifft das Verb "gunnen" (Salons/Headspas). "Faszien" trifft
die Faszienrolle-Dachmarke (styleholz, bereits bekannt).

**Fazit:** Nische EU-weit ohne nutzbaren Funnelish-Bestand, reine
Marken-/Shopify-Domaene. Nicht erneut ansetzen ohne einen neuen
Funnelish-Betreiber mit Advertorial.

### Welle 170 (10.12.2026): Lymphdrainage-Geraete-Gadget EU-weit, 0 Kandidaten

Beide Teile (DE/AT/CH+NL/BE+FR und SE/FI/DK/ES/IT/PT/PL/EL/RO/CZ/HU)
abgeschlossen, 14 Maerkte einzeln gesucht. Lymphdrainage-Geraete
(Pressotherapie-/Kompressionsstiefel, EMS-Lymph, Lymph-Massager) haben
in KEINEM der 14 Zielmaerkte einen Funnelish-Funnel, der 3 Bild-Ads
ueber 10.000 euReach in einem der drei Fenster erfuellt. Abgrenzung zu
Welle 102 (Venen-Netzwerk) und Welle 158 (Besenreiser) eingehalten: nur
expliziter Lymphe-/Lymphoedem-Angle gewertet, Venen-Copy nur notiert.

**Kernbefund:** Pressotherapie/Kompressionsstiefel sind EU-weit eine
reine Marken- und Shopify-Nische ohne Funnelish-Bestand (JOLT Recovery,
Pulsio, Airecover, Fitem, Reboots, Bootech, Hyperice, Nooro, Postur
Tech, naxir alle als Brand/US-GB ausgeschlossen). Die ehemals
existierende Funnelish-Familie "Beinmassager mit Lymphoedem-Angle"
(postur-tech.com/co, soothenix.com, prorelieve.fr, voluglow.nl
ComfyLeg, santevoshop.com/Santevo, karlundlina.de) ist seit spaetestens
10.09.2026 netzwerkweit inaktiv (sehr viele Ads lastSeen zwischen
26.08. und 11.09.2026). Der Lymph-Angle lebt in der EU fast nur als
Supplement/Creme/Tropfen (LymphEaze, Lymfera, LymphaFlow, SwellClear,
Lymflotion), nicht als Geraet.

**Staerkste ausgeschlossene Funde:**
- Santevo (santevoshop.com/bienetrefacile.com, FR): staerkste Bild-Ads
  nur 25.491 und 9.808 euReach (Start August 2025), der Rest Video
  (bis 133.241), 0 aktive Ads seit 29.08.2026, aelteste Ad 19.05.2025
  also Dauerlaeufer, neuere Ads wechseln auf Neuropathie (Diabetes-Naehe).
- ReliveX (relivex.nl, NL): 2.373.125 euReach, aber Dachmarke nach
  Abschnitt 28 ("Core Reset Guide", "90-Day Treatment Plan"), NEIN.
- GroundingWell (Erdungsmatte/-laken, EU-weit): einziger durchgehend
  frischer Treffer in der 14-Tage-Gegenprobe in SE/FI/DK/ES/IT, aber
  Brand (138.317 Likes, 613 aktive Ads), fast nur Video.
- Luftkompressions-Beinmassagegeraet Vivolis (shopchillvio.com, ES):
  nur 1 Ad (13.938 euReach), Mehrproduktshop, Kreislauf-/Schwellungs-
  statt Lymph-Angle, ausserhalb aller Fenster.
- SwellClear (vitalaura.dk, DK/mynurovita.com EU-weit): Supplement,
  Funnel tot (NXDOMAIN), bis zu 1.664.524 euReach aber inaktiv.
- Nooro Leg Air Massager, Lymflotion (beltwell-us.com): Brand-Verdacht,
  nur Video.

**Keyword-Fallen:** "lymphatic drainage"/"lymphedema" ziehen fast immer
GroundingWell. "edema"/"svullnad"/"turvotus"/"hævelse"/"otok" treffen
Blaehbauch-, Schilddruesen-, Prostata-, Neuropathie-, Gelenk- und
Knie-Funnel. "edema test" trifft Nooro. "swollen legs"/"gambe
gonfie"/"svullna ben" treffen Venen-Cremes, Schuhe (naturastep,
trynorva) und Cellulite-Cremes. "drenaje linfático" trifft LATAM-Detox-
Oele ohne euReach. "Lymphdrainage" steht in Supplement-Copy oft nur als
gescheiterte Alternative, kein Alleinbeleg fuer ein Geraet. In
PL/GR/RO/HU ist der Bestand zu diesen Begriffen rein englisch und
EU-weit, ohne lokale Sprache.

**Fazit:** Nische EU-weit ohne nutzbaren Funnelish-Bestand, reine
Marken-/Supplement-Domaene, Geraete-Familie seit 10.09.2026 im
Stillstand. Nicht erneut ansetzen ohne einen neuen Funnelish-Betreiber
mit Advertorial.

### Welle 171 (10.12.2026): Mitesser/Komedonensauger-Gadget (Pore Vacuum) EU-weit, 0 Kandidaten

Beide Teile (DE/AT/CH+NL/BE+FR und SE/FI/DK/ES/IT/PT/PL/EL/RO/CZ/HU)
abgeschlossen, 14 Maerkte einzeln gesucht, zusammen rund 250 gesehene
Websites. Pore-Vacuum/Komedonensauger haben in KEINEM der 14 Maerkte
einen Funnelish-Funnel. Abgrenzung zu Welle 96 (Akne/Pickel, Creme/
Spray-Angle) und Welle 88 (Mikrostrom-Gesicht) eingehalten.

**Kernbefund:** Pore-Vacuum-Geraete laufen EU-weit mit sehr hohem Reach,
aber ausschliesslich ueber Shopify-Produktseiten/eigene Lander ohne
Funnelish-Tag, fast nur Video. Der einzige echte Funnelish-Treffer der
gesamten Nische ist PureExtract (amoresh.com, BE) mit 1 euReach, ein
abgebrochener Test. Die Mitesser-Nachfrage wird bei Funnelish fast nur
ueber Gruentee-Maskensticks bedient (Grevea, GreenMask, GlowUp,
GreenLuxe, oozydream), nicht ueber Geraete.

**Staerkste ausgeschlossene Funde:**
- Aspirateur points noirs (landing.miss-deals.com, FR): 261.841 euReach,
  Start 30.09.2026, aktiv, +16.928 in 7 Tagen, aber kein Funnelish-Tag,
  nur 2 Video-Ads, Page "Miss Deals" 5.652 Likes/26 aktive Ads
  (Mehrprodukt-Dealshop, Brand-Verdacht). Staerkster aktiver Fund der
  Nische, Watchlist.
- Porify mee-eter verwijderaar (heroka.nl/herokacosmetics.com/
  givenza.dk, NL/BE/FI/DK): 5.277.027 euReach, Start 15.12.2025, aber
  Brand (Heroka, 8.219 Likes, 105 aktive Ads), kein Funnelish, nur
  Video.
- Lumeva "Adieu points noirs" (my-lumeva.com, FR): 5.320.745 euReach,
  Brand-Shop, nur Video, kein Funnelish.
- coozyland.com rechargeable pore vacuum (EU-weit EN): 461.970 euReach,
  Brand (33.067 Likes), nur Video.
- Grevea/GreenMask/GlowUp Gruentee-Maskensticks (diystar.vip,
  vitalaura.dk): bis 200.931 euReach, aber Creme/Stick statt Geraet,
  reiner Welle-96-Angle, inaktiv seit 09/2026.

**Keyword-Fallen:** "vacuum"/"aspirateur"/"vacuüm"/"aspirador"/
"odkurzacz"/"porszívó" treffen fast nur Haushalts-/Auto-/Roboter-/
Milbenstaubsauger. "Poren"/"pores"/"poriën"/"poros" treffen
Zahnprothesen-Reiniger, Kollagenmasken, Foundation, Selbstbraeuner.
"points noirs" trifft "noir" in Fremdkontexten (Likoer, Uhren).
"Hautunreinheiten"/"imperfections" treffen Warzen-/Hautanhaengsel-
Funnel (DermFrost, clevyva, medinelle) und Autositzbezuege. "imu" (FI)
trifft Ohrenschmalz-Sauger. "vacuum massage" trifft Schroepfgeraete
(ReliefCup).

**Watchlist:** landing.miss-deals.com aspirateur points noirs (FR) ab
16.12.2026 nachmessen, ob Funnelish-Tag nachgezogen wird oder mehr
Bild-Ads kommen. Porify-Netz (heroka.nl) nur relevant, wenn ein
Nicht-Brand-Betreiber dasselbe Geraet per Advertorial faehrt.

**Fazit:** Nische EU-weit ohne nutzbaren Funnelish-Bestand, reine
Marken-/Shopify-Domaene mit Video-Ads. Nicht erneut ansetzen ohne einen
neuen Funnelish-Betreiber mit Advertorial.

### Welle 172 (10.12.2026): Zahnen/Beissring-Baby-Nische EU-weit, 0 Kandidaten

Beide Teile (DE/AT/CH+NL/BE+FR und SE/FI/DK/ES/IT/PT/PL/EL/RO/CZ/HU)
abgeschlossen, 14 Maerkte einzeln gesucht, zusammen rund 200 gesehene
Websites, dazu ein sprachuebergreifender Gesamtcheck. Zahnen bei Babys
hat in KEINEM der 14 Maerkte, in KEINER Sprache und in KEINEM der drei
Fenster einen Funnelish-Funnel. Abgrenzung zu Welle 103 (Schwangerschaft/
Postpartum, betrifft die Mutter) eingehalten.

**Kernbefund:** Die Nische ist EU-weit sehr nachgefragt (einzelne Ads bis
4,29 Mio. euReach), existiert aber im gesamten Funnelish-Bestand von
AfterLib ueberhaupt nicht, in keiner der getesteten 13 Sprachen. Alles
laeuft ausschliesslich ueber Shopify-/WooCommerce-Produktseiten direkter
Babymarken, fast nur Video.

**Staerkste ausgeschlossene Funde (alle ohne Funnelish):**
- babulino.de Zahnungsroller (DE): 986.713 euReach, Shopify, inaktiv.
- myneeko.com "Bebe Zen Roller" (FR): 1.581.472 euReach, Video, Listicle,
  Page 2.719 Likes, inaktiv.
- Silikon-Beisshandschuh (it.bynekko.com, IT): 4.291.310 euReach, Video,
  WooCommerce, seit 2023.
- Bernstein-Babykissen (mommies.hu, HU): 875.925 euReach, Brand (30.746
  Likes), Video.
- Fogzaskesztyu Beisshandschuh (lindalime.com, HU): bis 438.006 euReach,
  Mehrprodukt-Shop (56.784 Likes), Dauerlaeufer.
- Baby Teether Gloves (thefamilysplace.com, EU-weit EN): 277.039
  euReach, Brand (13.358 Likes), Video.
- Weitere reine Marken ohne Funnelish: Osanit, Dentinox, Kamistad,
  Löwenkind, Jordan (NL), Pototam (FR, aktiv, 2,0 Mio.), Calmosine,
  Boiron Camilia, Gifrer, Novalac, MAM, Nattou, Kimelou, babynatura,
  Moonie (PL), Puntja (CZ), Frootimals (ES), Oli&Carol (IT), BIBS,
  Moonkie, Snoozip.

**Keyword-Fallen:** "Zahnen"/"zahnen" trifft akzentfrei "Zähnen" und
zieht Erwachsenen-Zahnfleisch-/Prothesen-/Bleaching-Funnel (GumEase,
GrinEase, FesterBiss, denthera, dentium). "mordedor"/"mordisco" (ES)
treffen Prothesen-Copy und Hundekauartikel. "teething" trifft
Katzengras-Sticks und Kinder-Magnesium. "tandjes" (NL) trifft
Lippenstift-Advertorials mit "babyshower" und Hundezahn-Ads. "dentition"/
"dents de lait" (FR) treffen Erwachsenen-Prothesen. "Zahnungsbeschwerden"
zieht Hunde-Kauspielzeug. Seitennamen mit "Mama"/"Kind"/"bébé" ziehen
Kinderkleidung, Spielzeug, Parasitenkuren statt Zahnungsprodukte.

**Watchlist:** Zahnungsroller-Familie (babulino, little-wonder/MyCalmly,
Neeko, PureLuxure, bis 1,58 Mio. euReach, alle Shopify) auf einen
Funnelish-Klon nachmessen (`link contains` mit "Zahnungsroller"/
"tandjesroller"/"roller dentition" + technology funnelish).

**Fazit:** Nische EU-weit ohne jeden Funnelish-Bestand, vollstaendig
Marken-/Shopify-Domaene. Nicht erneut ansetzen ohne Hinweis auf einen
neuen Funnelish-Betreiber.

### Welle 173 (10.12.2026): Senkfuss/Fussgewoelbe-Einlagen-Gadget EU-weit, 0 Kandidaten

Beide Teile (DE/AT/CH+NL/BE+FR und SE/FI/DK/ES/IT/PT/PL/EL/RO/CZ/HU)
abgeschlossen, 14 Maerkte einzeln gesucht, zusammen rund 280 gesehene
Websites. Orthopaedische Einlagen/Fussgewoelbe-Stuetzen gegen Senkfuss/
Plattfuss haben in KEINEM der 14 Maerkte einen Funnelish-Funnel, der
3 Bild-Ads ueber 10.000 euReach in einem der drei Fenster erfuellt.
Abgrenzung zu Welle 83 (Fusspflege-Geraete/Hallux) und Welle 126
(Fersensporn/Plantarfasziitis) eingehalten.

**Kernbefund:** Die Gewoelbe-Einlage lief bei Funnelish-Betreibern 2024
und Anfang 2025 als Video-Advertorial (Akusoli/renova-care, PediSupport/
fivella, komforten) und ist heute Archiv. Was aktuell noch laeuft, sind
entweder Dachmarken (ReliveX, ZYVO, komforten, Koprez mit 137.563
Likes), reine Schuh-Shops oder US/CA-Brands (peak-footwear, musabela,
serenivida.co). In SE/DK/ES laufen Einlagen fast immer mit Fersensporn-
oder Hallux-Angle statt Senkfuss und gehoeren damit zu Welle 126/83.

**Staerkste ausgeschlossene Funde:**
- MediSole Comfort Insoles (frilume.com, SE, Angle "Problem sitzt in den
  Fuessen"): nur 2 Bild-Ads im Fenster (24.646/17.775 euReach, Start
  04./12.11.2025) statt 3, aelteste Ad vom 26.09.2025 also vor dem
  Fenster, landingPageUrl eine direkte Sales-Page ohne Advertorial,
  Domain seit 10.12.2026 mit TLS-Handshake-Fehler. Andere Betreiber
  (hildas-waren.de/medisole DE, tankade.com SE, belifier.com/medisole-dk
  DK) alle unter 10.000 bzw. Netzwerk schon in Welle 154 gemined.
- SoleStride (norina-life.com/DK, larana-life.com/FR): Hoechstwert nur
  8.950 euReach, unter der Grenze, Funnel ohne Antwort (Timeout).
- OrthoFlex/PodoFlex-Familie (dag-rabatter.com SE, offer.ouramend.com
  ES, elevategear.eu NL, miraona.com NL, bergxperten.de DE): fast nur
  Video, bis 13.101.836 euReach bei bergxperten, aber inaktiv und
  Brand-Verdacht; ouramend/PodoFlex schon aus Welle 126 bekannt.
- Komforten FotSupporten (din.komforten.se, SE/FI/DK): bis 3,47 Mio.
  euReach, aber Dachmarke (Abschnitt 12), nur Video.
- bergxperten.de/orthocare (DE): 13.101.836 euReach, aber direkte
  /products/-Seite, inaktiv, Brand-Verdacht.

**Keyword-Fallen:** DE "Einlagen" findet Inkontinenz-Einlagen.
"Fußschmerzen"/"voetpijn"/"jalkasi"/"fodsmerter"/"dolor de pies"/
"dolore ai piedi" ziehen Neuropathie-Geraete, Venen, Lymphe, Nagelpilz
(gesperrt) und Knie-Supplements. FR "orthopédique(s)" findet Kissen,
ISG-Guertel und Schuhe. "Sohlen"/"såler"/"ortopediska"/"ortopædiske"
ziehen orthopaedische Schuhmarken. "OrthoFlex" ist doppelt vergeben:
bei dag-rabatter/ouramend/elevategear sind es Einlagen, bei drvitalex.com
ein Ruecken-Vibrationsgeraet (Dachmarke, aktiv, nicht diese Nische).
"plantillas" zieht SereniVida (Lateinamerika, kein EU-Reach).

**Fazit:** Nische EU-weit ohne nutzbaren Funnelish-Bestand im Fenster,
Gewoelbe-Angle entweder Archiv (2024/Anfang 2025) oder Dachmarke.
Watchlist: dag-rabatter.com/orthoflex/adv (SE, lebender Advertorial-
Funnel, aber nur Video, auf Bild-Ads nachmessen), MediSole bei einem
Betreiberwechsel. Nicht erneut ansetzen ohne neuen Anlass.

### Welle 174 (10.12.2026): Blasenbildung/Fersenblase-Nische (Blister-Schutz) EU-weit, 0 Kandidaten

Beide Teile (DE/AT/CH+NL/BE+FR und SE/FI/DK/ES/IT/PT/PL/EL/RO/CZ/HU)
abgeschlossen, 14 Maerkte einzeln gesucht, zusammen rund 270 gesehene
Websites. Blasenschutz/Anti-Blister-Socken gegen Blasenbildung an
Fuessen/Fersen haben in KEINEM der 14 Maerkte einen nutzbaren Funnelish-
Funnel. Abgrenzung zu Welle 126 (Fersensporn), Welle 83 (Fusspflege-
Geraete) und Welle 173 (Senkfuss-Einlagen) eingehalten.

**Kernbefund:** In allen 14 Maerkten gibt es genau einen Funnelish-
Betreiber mit Blasen-Angle: freisocken.de (DE/AT/CH), bereits in
gezeigt.md Zeile 15 als NEIN/Brand dokumentiert (3 SKUs, gemeinsamer
Vendor "Freisocken", Page 484 Likes, 146 aktive Ads). In NL, FR und
allen 11 kleineren Maerkten gibt es NULL Funnelish-Funde zu Fussblasen.
Die Nische laeuft EU-weit sonst ausschliesslich ueber Sport-/Pflaster-
Marken auf Shopify (Compeed, Wrightsock, CEP, Compressport, Nordic
Socks, Dolccia, HeyStride, GladaStrumpor, Calcetinos Dynamic, AGGS
Gripsocks), fast nur Video.

**Staerkste ausgeschlossene Funde:**
- freisocken.de (DE/AT/CH): staerkste Bild/DCO-Ads bis 159.543 euReach,
  Hook "Die meisten Wanderer denken, Blasen gehoeren einfach dazu.",
  Advertorial-Pfade /pages/10-grunde-warum-du-blasenfrei-ankommst
  u.a., aber Brand (Dedupe gezeigt.md Z.15), Fenster 1 nicht erfuellt.
- HeyStride Anti-Blister Socks (getheystride.com, EU-weit EN): 75.075
  euReach, kein Funnelish, ausserhalb aller Fenster.
- Dolccia Zehenschutz (dolccia.com, ES): Brand (46.080 Likes), 3,38
  Mio. euReach, kein Funnelish.
- AGGS Gripsocks (aggs.store, IT): Sportmarke mit Serie-A-Testimonial,
  kein Funnelish, 130.519 euReach aktiv.
- laglappen.nl/be/fr: Fersen-Reparaturpatches fuer Schuhe, nischenfremd
  (kein Blasenschutz am Fuss), kein Funnelish.

**Keyword-Fallen:** "Blase"/"blåsa"/"rakko"/"vesciche" treffen oft die
Harnblase (Inkontinenz/Prostata) statt den Fuss; ital. "vesciche"
(Blasen) und "vescica" (Harnblase) liegen gefaehrlich nah beieinander.
"Blister" trifft Tablettenblister. "ampoule" (FR) trifft Gluehbirnen.
"schuren"/"wrijving"/"frottement"/"Scheuerstellen"/"rozaduras"/"skav"
treffen Intertrigo-Sticks gegen Hautfalten-Reibung statt Fussblasen.
"heel"/"hielbeschermer"/"talons"/"gnaver" treffen Fersensporn (Welle
126). "hydrocolloid" trifft Pickel-Patches statt Blasenpflaster.
"talones" (ES) trifft Neuropathie-Fersenkissen.

**Fazit:** Nische EU-weit ohne nutzbaren Funnelish-Bestand ausser der
bereits bekannten Brand freisocken.de. Watchlist: nur falls ein neuer
Ein-Produkt-Betreiber den freisocken-Angle mit Bild-Ads in einem
anderen Markt nachbaut. Nicht vor Fruehjahr 2027 erneut ansetzen
(Wander-/Laufsaison ist der natuerliche Anlass).

### Welle 175 (10.12.2026): Nackenkissen/Reisekissen-Nische EU-weit, 0 Kandidaten

Beide Teile (DE/AT/CH+NL/BE+FR und SE/FI/DK/ES/IT/PT/PL/EL/RO/CZ/HU)
abgeschlossen, 14 Maerkte einzeln gesucht, zusammen rund 375 gesehene
Websites. Nackenkissen/Reisekissen (U-Kissen, Auto/Flugzeug/Zug) haben
in KEINEM der 14 Maerkte einen Funnelish-Funnel. Abgrenzung zu Welle 56
(Schlaf-von-innen), Welle 114 (Reisekrankheit-Gadget) und NeuroNeck
Pro (Tinnitus-Nackenband) eingehalten.

**Kernbefund:** Die Nische ist EU-weit stark nachgefragt (einzelne Ads
bis 7,62 Mio. euReach), laeuft aber ausschliesslich ueber Shopify-
Produktseiten, Marken und Haendler, fast nur Video. Der einzige echte
Funnelish-Reisekissen-Treffer im GESAMTEN Bestand ist go.dealsdaddy.co/
travel-pillow (nur US, 783 euReach, Video, Stand 05/2024).

**Staerkste ausgeschlossene Funde:**
- ZYVO Rest Pillow (schlafkissen-testsieger.de, DE): 1.720.022 euReach
  (Saison-Ad), Dachmarke (14 SKUs), bereits in gezeigt.md NEIN.
- Saker Memory-Foam-Nackenkissen (funnel.sakerwerkzeuge.de, DE/AT/CH/
  BE): 1.784.511 euReach, Werkzeugmarke (®-Name), nur Video.
- Healthfix Nacken (gesundheits-news.com, DE): 176.525 euReach,
  Dachmarke (22 SKUs), bereits gezeigt.md NEIN.
- ReseStödet (purerest.se, SE): 1.101.314 euReach, keine Brand-Signale,
  aber Video/Shopify.
- FlyHugz (flyhugz.com, SE): 143.308 euReach, waechst (+75.913 in 7
  Tagen), aber Brand (11.265 Likes).
- Relix (dolvaira.com, NL/BE): einziger echte Bild-Ad-Test der ganzen
  Nische mit Funnelish-Advertorial, aber nach 1 Tag gestoppt (max. 43
  euReach, Start 04./05.12.2026).

**Keyword-Fallen:** "Reise"/"voyage"/"reizen"/"resor"/"flyg" ziehen
Reisetaschen, Roaming-WLAN, Prostata-/Inkontinenz-/Herz-Advertorials
mit "Reise" in der Story. "Kissen"/"coussin"/"kussen"/"cuscino"/
"cojín" ziehen Knie-/Sitz-/Steissbein-Kissen, Kinder-Haltungskissen
(vivluna, bereits NEIN) und Intimkissen. "Nacken"/"nek"/"cou"/"collare"
ziehen Nackengeraete (CerviPulse, ReliVia, NeckFlow) statt Kissen und
Hunde-Zeckenhalsbaender. "cuscino per sedile auto" zieht Ruecken-
Autokissen (Elegato). "nackkudde" mischt Reisekissen mit Traktions-
geraeten.

**Watchlist:** ReseStödet (SE) und FlyHugz (SE) falls ein Nicht-Brand-
Betreiber den Angle kopiert. Relix (NL/BE) und CloudCozy (BE,
shoptuca.com) bei einem Neustart nachmessen (~17.12.2026).

**Fazit:** Nische EU-weit ohne nutzbaren Funnelish-Bestand, reine
Marken-/Shopify-Domaene. Nicht vor Fruehjahr 2027 erneut ansetzen
(Reisesaison ist der natuerliche Anlass, wie bei Welle 114).

### Welle 176 (10.12.2026): Lesebrille/Sehschwaeche-Gadget (Presbyopie) EU-weit, 0 neue Kandidaten

Beide Teile (DE/AT/CH+NL/BE+FR und SE/FI/DK/ES/IT/PT/PL/EL/RO/CZ/HU)
abgeschlossen, 14 Maerkte einzeln gesucht. Lesebrillen-Alternativen/
Sehhilfen gegen Presbyopie sind auf Funnelish EU-weit monoproduktiv:
die selbstanpassende/fokussierbare Brille ("eine Brille fuer alle
Staerken"), bereits bekannt als ClearLenz in `Produktfunde` Zeile 3
(Status offen). Dieselbe Brille laeuft unter mindestens 15 Namen bei
ebenso vielen Betreibern (ClearSight, ClearVision, KlarSyn/halsiva,
SynKlar, VisionMax, VisionPro, Optinova, OptiSyn, Norallo Smart
Glasses, Clarite, LensVea, OptiFlex/femalyze, Klara/azaral, ClairVue,
"Adaptive Focal Synchronization"/glowyft). Die Nachtfahrbrille
(HeadlightGlasses/vitalaura, GlareGuard/luvanelle, KlarSyn/stilso) ist
Duplikat von Zeile 9. Lupenbrillen, Drehrad-Brillen und Lochbrillen
haben in keinem der 14 Maerkte Funnelish-Bestand ueber 10.000 euReach.

**Fuer die bestehende Zeile 3 (ClearLenz) gefunden, noch NICHT
verifiziert:**
- Neue Bild-Ad ueber 10k, per get_ad bestaetigt: levenoras.com/clear/
  628/nl, 10.344 euReach, Start 04.12.2026, activeDuplicates 1.
- Zwei leere Funnel-Slots der Zeile 3: mehrere lebende Funnel desselben
  Produkts unter verschiedenen Domains gefunden (eluricia.com/de/
  b332nglsss/adv, selvoralux.com/lensvea-de/post, elaracare.de/
  optiflex/adv, azeluna.com/clearlenz/salespage, elenoura.com/
  lensora-nl/advertorial, solovea.com/lensvea-nl bzw. -fr, kayafeel.com/
  clairvue/salespage), alle HTTP 200 mit Funnelish im Quelltext, aber
  OHNE Brand-Test (products.json). Vor einer Eintragung als Funnel 2/3
  muss der produkt-pruefer diese Domains auf Brand pruefen.
- Ad-Pool-Hinweis SE (nicht per get_ad bestaetigt): halsiva.com/
  newklarsyn, 22.819 euReach, Start 22.11.2025 (Saisonfenster).

**Keyword-Fallen:** "lunette" (FR) trifft den WC-Sitz. "scherp
zien" (NL) trifft die Marke Morge Skin. "förstoring"/"forstørrelse"
(SE/DK) treffen Penisvergroesserung (gesperrte Nische). "lup"/"lupp"
(DK/SE) treffen Hoergeraete-Vergleichsportale und Kindermikroskope.
"lentes"/"lenti" (ES/IT) treffen Augentropfen statt Brillen. "läsa på
nära håll"/"suddig syn"/"klar syn" ziehen Lutein-Supplements (Welle 55/
139). Englisches "glasses"/"glas" zieht EU-weite Fremdnischen
("glass"-Treffer). Toter-Funnel-Fingerabdruck 96.749 Byte erneut
bestaetigt (zanondo.com, clevyva.com, avaniqueshop.com, glowyft.co).

**Watchlist:** LensVea/Solovea-Netzwerk (140 aktive Ads auf der Page)
am 16.12.2026 nachmessen, bleibt aber ClearLenz-Duplikat.

**Fazit:** Nische EU-weit monoproduktiv, kein neuer Kandidat. Die
Erweiterung von Zeile 3 (neue Ad + Funnel-Alternativen) braucht einen
eigenen Pruefer-Lauf vor der Sheet-Eintragung. Presbyopie-Brillen nicht
erneut als eigene Welle ansetzen, solange kein zweites eigenstaendiges
Produkt auftaucht.

### Welle 177 (10.12.2026): Juckreiz/Hautjucken-Gadget-Nische EU-weit, 0 Kandidaten

**Maerkte:** Teil 1 DE/AT/CH, NL/BE, FR. Teil 2 SE, FI, DK, ES, IT, PT, PL, EL,
RO, CZ, HU. Jeder Markt als eigener AfterLib-Aufruf.

**Kernbefund:** Allgemeiner Juckreiz (ohne Pilz-, Intim- oder
Haemorrhoiden-Angle) hat in keinem der 14 Zielmaerkte einen eigenstaendigen
Funnelish-Bestand. Elektronische Stichheiler und Kuehlroller laufen nur ueber
Brands/Handel (heatit.de, Autan/rossmann.de), sind zudem Sommerprodukte und im
Dezember ohnehin ohne Ads. Was in den Treffern mit "Juckreiz" wirbt, gehoert
fast immer zu bereits bekannten Nachbarnischen: Haemorrhoiden (HemoCalm,
HemoRelief, Orviana hvx, holystrom Formule H), Intertrigo/Hautfalten-Familie
Silvaya/Elitary Derma/EELHOE (Hudfrid, Hudvakt, Lenora, maicona VitaSkin,
ninavora Protegia, ceravix Clareva, olethra CalmiPeau, sunuris DermaZone),
Pilz (gesperrt, FungiCalm, FungiDerm, gesundheits-redaktion.de), Intimbereich
(norveda.shop, mecindoc, melisima FreshHush, femdisc, SensiFresh, Intimro,
Derman Intimo), Tierbedarf (Pfoten Welt, mijngezondehond, Veyric, Vetnoms,
Dogy Now), Kopfhaut/Psoriasis (Hoegoa, dasgesundheitsjournal juckfre, elenoura
Psorielle, prodigyberlin Scalpure) oder Haushalt/Milben-Luftreiniger (SKOELD,
Clario Air Ionizer, AllerGuard, AllerShield).

**Nebenfund zu bekannten Produkten (kein neuer Kandidat):** Elitary Derma
(Zeile 2) hat eine frische IT-Ad (derma.elitary.net/LISTICLE_1, 23.000
euReach, Start 04.12.2026) und Silvaya (Zeile 5, JA) eine frische SE-Ad
(mooinatuurlijk.com/se/b504sknfldtrtmnt/adv, 35.640 euReach, Start
12.11.2026) laut `search_ads`. Beide Ads stehen schon in diesem Dokument
(Zeile ~7740/7741), kein Handlungsbedarf.

**Watchlist (nachmessen ~17.12.2026):**
- Curalyn (milaweber.com/Curalyn/sp, CH, erlaubtes Betreibernetzwerk laut
  Abschnitt 28): nur Video, euReach null (nur CH), nachsehen ob Bild-Ads in
  einem EU-Land laufen.
- veloruna.com/dermacalm (FR, Ekzem-Juckreiz): 1 Bild-Ad, kein Kandidat bei
  nur einer Ad.
- wohlseinmarkt.de/ggl406/adv (NL/BE, jeukende huid): vermutlich clv408-Familie
  aus Welle 135.

**Keyword-Fallen:**
- Juckreiz/jeuk/demangeaison ziehen fast nur Tier-, Intim-, Haemorrhoiden-,
  Pilz- und Intertrigo-Funnel.
- FR "piqure" zieht vor allem Blutzucker-Messgeraete (gesperrte Nische).
- SE/DK "klada"/"kliar"/"kloe" ziehen Haemorrhoiden, Intertrigo, Intimcremes
  und Milben-Luftreiniger.
- FI "kutina" zieht Pilz, Kopfhaut, Ekzem und Hund (bestaetigt Welle 147).
- ES "picor"/"comezon" ziehen fast nur Hunde-Probiotika und LatAm-Intimprodukte
  mit euReach null.
- IT "prurito" faengt nach dem vesciche/vescica-Prinzip vor allem Anal- und
  Intimjucken (Haemorrhoiden, Intertrigo), nicht Hautjucken allgemein.
- Stichheiler-/Insektenstich-Begriffe (myggbett, insektstik, picadura de
  mosquito, puntura di zanzara, hyttysenpisto) brachten in keinem Markt einen
  Treffer, da Dezember nicht Insektensaison ist.

**Fazit:** Niche fruehestens zur Insektensaison Mai/Juni 2027 neu pruefen.
PT/PL/EL/RO/CZ/HU: 0 Treffer in allen 12 Aufrufen (Sprache + Land einzeln),
deckt sich mit Wellen 24 bis 26 und 130 bis 135.

### Welle 178 (10.12.2026): Blaulichtbrille/Bildschirm-Augenbelastung EU-weit, 0 Kandidaten

**Maerkte:** Teil 1 DE/AT/CH, NL/BE, FR. Teil 2 SE, FI, DK, ES, IT, PT, PL, EL,
RO, CZ, HU. Jeder Markt als eigener AfterLib-Aufruf.

**Kernbefund:** Die Blaulicht/Bildschirm-Angle (Computer-Augenbelastung,
trockene/muede Augen vom Bildschirm) ist in keinem der 14 Zielmaerkte ein
eigener Funnelish-Markt. Was mit "Bildschirm" oder "Blaulicht" wirbt, ist
fast immer ein Nebenmerkmal der selbstanpassenden Presbyopie-Brille
(ClearLenz-Familie, Sheet Zeile 3: glowyft.co, norallo.com, LensVea auf
selvoralux.com/solovea.com, KlaraSyn auf tjdeals.co, comprasdehoy.com/LecturaM4)
oder gehoert zu Massagegeraeten (optisoothe.com, Lunei, bereits NEIN laut
gezeigt.md). LumiSight (favelins.com, NL/BE) und OptiSoothe sind reine
Video-Brand-Funnel, beide seit 2025/2026 inaktiv.

**Nebenfund zu ClearLenz (Zeile 3, kein neuer Kandidat):** Ad1 (01a221d6,
levenoras.com/clear/628/nl) ist per get_ad bestaetigt: Bild, 40.278 euReach,
Start 27.11.2026. Das Sheet wurde entsprechend aktualisiert (vorher 37.210
vermerkt). Eine zweite, schwaechere Ad auf derselben Funnel-URL (01a248ec,
10.344 euReach, Start 04.12.2026, aus Welle 176) bringt keinen Zugewinn und
wurde nur in den Hinweisen vermerkt, da alle 10 Ad-Slots belegt sind. Eine
LensVea-IT-Ad (01a231ad, 2.729 euReach) bestaetigt die Watchlist aus Welle
176, bleibt aber unter 10k.

**Keyword-Fallen:**
- Bildschirm/scherm/ecran/skaerm/pantalla ziehen ueberwiegend Fremdnischen:
  Potenz (gesperrt), Traenensaecke (Brand), Kinderspielzeug/LED-Tafeln,
  Handy-Angebote, Krampfadern-Geraet (karlundlina VaricoseKlar), Erdungslaken
  (groundingwell, Brand), Nackenmassager.
- "blue light" (international) zieht Haar-Lichttherapiegeraete.
- "screen time" zieht groundingwell und andere Fremdnischen.
- PL/EL/RO/CZ/HU: 0 Treffer auch hier, deckt sich mit Wellen 24 bis 26, 139
  und 177.

**Fazit:** Nische in DE/NL/FR und den kleinen Maerkten nicht vor Januar 2027
neu pruefen, eher per Shopify-Sweep statt Funnelish-Suche denkbar.

### Welle 179 (10.12.2026): Nagelkauen-Stopp-Nische EU-weit, 0 Kandidaten

**Maerkte:** Teil 1 DE/AT/CH, NL/BE, FR. Teil 2 SE, FI, DK, ES, IT, PT, PL, EL,
RO, CZ, HU. Jeder Markt als eigener AfterLib-Aufruf.

**Kernbefund:** Nagelkauen-Stopp hat in keinem der 14 Zielmaerkte einen
Funnelish-Bestand, auch nicht ausserhalb des Fensters (Kontrollmessungen ohne
Datums-/Reach-Grenze blieben leer). Die Nische existiert auf Meta, aber
ausschliesslich als Shopify-Produktseite/Brand-Schmuck: drehbare
Anti-Stress-Ringe (Vielring, AURA/nordus.se, LE MOSCH, Calm by Astrid,
Calmoria, Claira, Zam Zam Paris, Celene Paris, Paloma), Gelnagel-/Faux-Ongles-
Brands (Glowdip, Ongles Lab, Glaam Nails, Gleessy, Maniko, The Care Gel,
Nailster) oder Bitterlack/Sticker (NordlSeek, Ordelo), fast alle inaktiv und
reine Videos. Kein Advertorial mit Painpoint-Story irgendwo gefunden.

**Keyword-Fallen:**
- "an den Naegeln"/"naglar"/"kynnet" ziehen fast nur Nagelpilz (gesperrt).
- "kauen" zieht Kaugummi-Vitamine (nicapur).
- NL "nagels bijten" zieht Katzen-Nagelknipser/Tierbetten.
- FR "ronger" zieht Gelnagel-Brands.
- ES-Fehltreffer: norgeroots.com FesterBiss ist Zahnprothesenhaftung, nicht
  Nagelkauen.
- In SE/DK laeuft die Nische fast nur als "Anti-Stress-Ring", nicht als
  Bitterlack.

**Watchlist:** nordus.se/AURA-Linie (SE, 89.530 euReach archiviert) und
LE MOSCH (DK, 44.365 euReach, aktiv aber ausserhalb 3-Wochen-Fenster und
Brand) nachmessen ~30.12.2026, zusammen mit der Nagelpflege-Watchlist aus
Welle 91, falls ein Funnelish-Betreiber den Ring-Angle uebernimmt.

**Fazit:** Solange Funnelish Pflicht ist (Kriterien 6b), ist die Nische fuer
J9 leer. Deckt sich mit Welle 91 (Nagelpflege-von-aussen, praktisch leer).
