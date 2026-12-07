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
- **Ohne Keyword-Filter kommt Müll, aber nur ohne `technology`-Filter.**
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
    {"field":"format","op":"in","values":["image","dco","carousel"]},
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

**A2 – wie A1, aber Video.** `format` auf `["video","multi_videos"]` setzen. Jeder Treffer wird
mit "Video: Text/Sprache noch zu prüfen" markiert. Textlose Videos dürfen auch
direkt auf eine Sales-Page führen, deshalb entfällt bei A2 die Funnel-Pfad-Prüfung
als Ausschlussgrund, sie wird nur notiert.

**A3 – Funnel-Pfad-Variante.** Liefern A1/A2 zu wenig, denselben Filtersatz mit
zusätzlich:
```json
{"field":"link","op":"contains","values":["/adv","/advertorial","/article","/artikel","/lander","/lp","/sp","/bericht","/pages","/redenen","/listicle","/grunde","/gruende","/raisons","/skal","/syyta"]}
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

### Funnelish ist außerhalb von DE kaum erkannt

Gemessen am 07.12.2026 für NL und BE: mit `technology = funnelish`, aber ohne
Keywords und ohne Datumsgrenzen, existieren für NL/BE **insgesamt 10 Ads**, und
keine davon ist ein frischer Painpoint-Funnel. Dieselbe Suche **ohne**
`technology`, dafür mit Keywords und 21 Tagen, brachte 20 Treffer mit
`hasMore: true`. Von sechs NL-Kandidaten trug nur einer das Funnelish-Tag, und
zwar nur auf Page-Ebene, nicht in `get_ad`.

AfterLib erkennt Funnelish also nur bei einem Teil der Seiten, bei
niederländischen fast nicht. Die fünf anderen NL-Kandidaten liefen auf
**Shopify mit PageFly** und waren strukturell genau unser Modell:
Advertorial mit Fake-Persona-Byline, Listicle, Bundles, Geld-zurück-Garantie.

**Offene Entscheidung für Jeannine** (steht auch in den Kriterien unter offene
Punkte): Gilt Funnelish als harte Pflicht, dann liefern NL, BE und
wahrscheinlich die Nordics nach Rezept A praktisch nichts. Gilt stattdessen der
Funnelaufbau als Maßstab und Funnelish nur als starkes Plus, dann zählt
Shopify + PageFly mit Advertorial mit. Bis sie entscheidet: beide Varianten
suchen, das Tag pro Kandidat belegen und im Report klar trennen.

### Pro Markt verschieden ergiebig (gemessen 07.12.2026)

| Markt | Befund |
|---|---|
| DE, AT, CH | ergiebigster Markt, 6 Kandidaten. Funnelish wird hier erkannt |
| NL, BE | 6 Kandidaten, aber nur 1 mit Funnelish-Tag. Advertorials unter `/pages/<slug>` |
| IT | 2 Kandidaten, Video dominiert (11 von 15 Treffern) |
| ES, PT | 1 Kandidat |
| FR, BE, CH | 5 Kandidaten, **alle Shopify, kein einziger Funnelish.** Ein Funnelish-Treffer über sechs Stufen und fünf Keywordlisten, und der war deutschsprachig |
| SE, DK | je 12 Treffer, aber **kein einziger mit Funnelish.** Alle Kandidaten laufen auf Shopify oder ohne erkannte Technologie |
| FI | 10 Treffer, stärkster Markt der Nordics |
| NO | **mit `pageLikes ≤ 10000` auf keiner Stufe ein Treffer.** Die NO-Keywordliste greift, es laufen aber ausschließlich große internationale Marken über NO mit (hears.com 5.845 Likes / 123.110 IG, bodyselect.com 24.897 Likes, hairlust.com 18.371 Likes / 122.018 IG). Aus Norwegen kommt derzeit kein Kandidat. Leer, nicht defekt |
| PL | **bis Stufe 6 vollständig leer.** Die PL-Keywordliste greift (Validierungssuche fand Primabiotic, Nature's Finest, Pircid), aber in unserer Nische gibt es für Polen derzeit kein Inventar über 10k Reach in 45 Tagen. PL zuletzt und kurz abarbeiten |

### Eskalationsleiter (in dieser Reihenfolge)

| Stufe | Änderung gegenüber A1 | Wann |
|---|---|---|
| 1 | A1 unverändert, `format: image` | immer zuerst |
| 2 | `format: video` statt image | nach Stufe 1 |
| 3 | **`pageFollowers`-Grenze auf 20000** | unter 5 Kandidaten |
| 4 | `lastSeen`-Filter weglassen | unter 5 Kandidaten |
| 5 | `created` auf 45 Tage | unter 5 Kandidaten |
| 6 | `technology` weglassen, dafür den `link`-Pfadfilter setzen. Dann ist der Keywordfilter Pflicht | letzte Stufe |

Außerhalb von DE/AT/CH lohnt es sich, **Stufe 6 früh zu testen**: in NL/BE
blieben Stufe 1 bis 4 vollständig leer, alle sechs Kandidaten kamen ohne
`technology`-Filter. Dann aber bei jedem Kandidaten per `get_ad` und `get_page`
belegen, welche Technologie wirklich erkannt wurde.

Die Follower-Grenze wurde am 07.12.2026 von Stufe 6 auf Stufe 3 vorgezogen:
die beiden Kandidaten mit dem höchsten Reach (704.487 und 36.193, auf Pages mit
Ads über 5,37 und 8,44 Millionen Reach) wurden von `pageFollowers ≤ 5000`
weggeschnitten, weil deutsche Fake-Redaktionen 6.608 und 8.227 IG-Follower
haben. `pageLikes ≤ 10000` bleibt dagegen unangetastet, das ist der tragende
Brand-Filter.

Nie mehrere Stufen auf einmal überspringen und **nie** das 10k-Reach-Minimum,
die EU-Märkte oder den Brand-Filter `pageLikes ≤ 10000` anfassen. Wird auf
Stufe 5 ohne `technology` gesucht, muss Funnelish im Prüfer über `get_ad`
(`view: "full"`) verifiziert werden.

### Qualitätsmaßstab aus dem ersten Echtlauf (DE, 07.12.2026, 93 Ads gelesen)

Stufe 1 mit der DE-Keywordliste brachte **null Treffer**, auch über alle 14
EU-Länder. Ohne Keywords genau einen. Erwarte also nicht, auf Stufe 1 fertig zu
sein, und notiere im Protokoll jede Stufe mit Trefferzahl.

Treffer, die unserem Modell entsprechen:
- `norveda.shop/nv/gummies/v1/seite` – Potenz-Gummies, Page "Mann Gesundheit"
  mit **33 Likes**, 126.107 Reach, 202 aktive Unique Ads, mehrere
  Fake-Persona-Pages auf dieselbe Domain. Lehrbuchfall.
- `gesundheitspiegel.ch/fettverbrennung` – Advertorial mit "Anzeige"-Kennzeichen,
  Fake-Persona plus Fake-Experteninterview, Page 69 Likes. Format `dco`.
- `magengesund.de/sodbrennen-...` – Advertorial, Fake-Autoren, Quellenliste,
  Image-Ad, 20.020 Reach mit 17.418 Zuwachs in 7 Tagen.

Treffer, die der Prüfer aussortieren muss:
- `tryasuno.com` – Tanning Gummies und Zahnweiß. **Haben wir schon** (TanLux,
  TanLuxa, ValoDent, Dentora). Zeigt, warum Dedupe Pflicht ist.
- `freisocken.de` – Zehensocken. Funnelaufbau passt perfekt, aber 2.810
  Trustpilot-Bewertungen, "84.200 Paare verkauft", offizieller
  Megamarsch-Partner, Produktversion "Coolmax 2.0". Nach Abschnitt 5 Grenzfälle
  ein Nein. Genau der Fall, für den der Prüfer existiert.
- `alexeve.de`, `livadur.com`, `joinhercules.se`, `lioran.de` – Brands.
  joinhercules nennt sich im Ad-Text wörtlich "A Swedish Brand".
- `lebensvital.de` – bewirbt die Fremdmarke "Glow25", kein eigener Funnel.
- `rootscosmetics.nl`, `zachtethee.nl`, `hellohair.com` – `/products/`-Seite
  ohne Advertorial.
- `solovea.com` – nackte Startseite, Ad-Text "Give a like and comment".

Wichtig zur Zählung von Kriterium 4: beim `search_ads` mit `pageId` **kein**
`onePer` setzen. Mit `onePer: "website"` zählt man eine Ad pro Domain und nicht
die Ads über 10.000 Reach, und das Kriterium ist dann nicht belegt.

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
