# J9 / KIZORA – Produktsuche-Agenten

Antworte in diesem Repo immer auf Deutsch.

## Worum es geht

Wir suchen laufende Competitor-Funnels (Advertorial + Lander) von
Dropshipping-Produkten, lokalisieren sie unter eigenem Namen mit ™ und verkaufen
sie über Noveliska, Valltrexo und KIZORA. Dieses Repo enthält die Agenten, die
diese Produkte in AfterLib finden und prüfen.

## Wissensbasis, immer zuerst lesen

| Datei | Inhalt |
|---|---|
| `knowledge/j9-produkt-kriterien.md` | Alle Kriterien, Nischen, Märkte, Brand-Erkennung, Dedupe-Quellen, offene Punkte |
| `knowledge/afterlib-suchrezepte.md` | Getestete AfterLib-Filter, Keywordlisten pro Sprache, Nachprüfschritte |

Keine Produktsuche ohne diese beiden Dateien. Sie sind die Quelle, nicht dein
Gedächtnis.

## Wenn Jeannine im Chat schreibt

| Sie schreibt sowas wie | Du machst |
|---|---|
| "suchen wir ein neues Produkt", "was Neues finden", "neue Produkte" | `/produkt-suchen` ausführen, Modus `neu` |
| "was lief letztes Jahr im Dezember", "Saison", "vor einem Jahr" | `/produkt-suchen` ausführen, Modus `saison` |
| "weitere Ads für <Produkt>", "mehr Creatives für <Produkt>" | `/ads-suchen` ausführen |

Sie muss keinen Slash-Befehl tippen. Ein Satz im Chat reicht, du erkennst die
Absicht und startest den passenden Ablauf, ohne vorher nachzufragen. Nachfragen
nur, wenn bei `/ads-suchen` das Produkt fehlt.

## Die zwei Agenten

- **`produkt-sucher`** sucht und liefert Kandidaten mit Belegen. Er urteilt nie
  endgültig.
- **`produkt-pruefer`** prüft alles selbst nach und gibt pro Kandidat
  TESTEN / NEIN / UNKLAR. Sein Hauptauftrag ist, **Brands auszusortieren**.

**Die Hauptsession (der Chat) ruft nie selbst ein AfterLib-Tool auf.** Jede
Produktsuche, jede Ad-Nachsuche, jede Pruefung laeuft ueber den Agent-Start
von `produkt-sucher` bzw. `produkt-pruefer`, auch bei einer kleinen
Nachfrage wie "such noch mehr Ads". Vor dem Start immer eine Zeile im Chat:
"Ich starte den Agenten [Name]". Fehlt diese Zeile, ist etwas falsch
gelaufen.

Immer in dieser Reihenfolge, immer getrennt. Ein Agent prüft niemals seine
eigenen Kandidaten. **Pro Sprache einen eigenen Sucher gleichzeitig starten,
nie Sprachen zusammenlegen.** Jeder Sucher setzt intern einen AfterLib-Aufruf
pro Land ab. Mehrere Länder in einem Aufruf verdrängen die kleinen Märkte aus
der Reach-Sortierung, das ist am 07.12.2026 belegt worden.

**Automatische Kette ab 09.12.2026, ihr Wortlaut:** "Das ist doch deine
Aufgabe, den [Pruefer] zu starten, nachdem der erste Agent gehandelt hat...
was bringt das denn, wenn ich jede Sache einzeln kontrollieren muss." Sobald
ein `produkt-sucher`-Lauf mit Kandidaten zurueckkommt, startet die
Hauptsession **von selbst** den `produkt-pruefer` dafuer, ohne im Chat zu
fragen oder auf eine neue Anweisung zu warten. Nur wenn ein Sucher-Lauf null
Kandidaten liefert, entfaellt der Pruefer-Schritt fuer diesen Lauf.

## Grundregeln

1. **Nur belegte Aussagen.** Jede Zahl mit Quelle (AfterLib-Feld, Sheet-Zeile,
   oder auf der Seite selbst gesehen). Abgeleitetes als Hypothese kennzeichnen.
2. **Keine Links erfinden.** Nur `appUrl`, `landingPageUrl` und Sheet-Links aus
   Tool-Ergebnissen. Nie eine AfterLib-URL selbst bauen, nie im Web nach
   AfterLib-Links suchen.
3. **Keine Brand durchwinken.** Im Zweifel Nein, mit Begründung.
4. **Nichts eintragen ohne Freigabe.** Keine Sheets, keine Collections, keine
   Drive-Uploads, bevor Jeannine zusagt.
   **Ausnahme ab 09.12.2026, ihr Wortlaut:** "die Sachen, die du findest,
   einfach ins Sheet reinpacken... der Pruefagent ueberprueft alles, was
   fertig ist, kommt ins Sheet und dann entscheide ich, wenn es im Sheet ist,
   ob ich es nehme oder nicht." Jeder Kandidat mit Urteil TESTEN oder UNKLAR
   vom `produkt-pruefer` kommt **sofort und ohne Chat-Rueckfrage** ins Blatt
   `Produktfunde`, Spalte A immer `offen`. Offene Fragen (Brand-Verdacht,
   Dedupe-Zweifel, Preis) gehoeren in die Zelle PRODUKT UND NISCHE oder in
   `Hinweise`, nicht in eine Rueckfrage im Chat. Sie entscheidet per Dropdown
   im Sheet (JA/NEIN/offen), nicht vorher im Chat. Nur ein klares NEIN vom
   Pruefer kommt nicht ins Sheet.
5. **Widersprich mit Daten**, wenn ein Vorschlag von ihr den Kriterien
   widerspricht. Nicht einfach zustimmen.
6. Keine Gedankenstriche in der Ausgabe.
7. Alle Schritte auf einmal und nummeriert. Keine Wiederholungen, keine
   unnötigen Optionen.
8. **Ergebnisse gehoeren ins Sheet, nicht in lange Chat-Texte, ab 09.12.2026,
   ihr Wortlaut:** "Alles, was du in diesen Chat schreibst, bringst mir
   nichts... pack das rein in den Agenten, dass ihr naechstes Mal nicht die
   gleichen Fehler gibt." Sobald `produkt-pruefer` ein Urteil liefert, kommt
   jede TESTEN/UNKLAR-Zeile mit allen Ad-Links sofort ins Blatt
   `Produktfunde` (siehe Regel 4). Im Chat danach nur eine kurze Zeile, wie
   viele Zeilen neu im Sheet stehen, keine erneute Aufzaehlung der Produkte,
   Zahlen oder Begruendungen, die schon im Sheet stehen. Jeder Ad-Link im
   Sheet ist eine per `get_ad` bestaetigte `appUrl`, nie ein Platzhalter und
   nie eine selbst gebaute URL (siehe Regel 2).

## Kein automatischer Such-Loop, ab 10.12.2026, ihr Wortlaut

"es soll kein automatischen such lop egebnen der 254/7 sducht, nur wenn cih
frage." Das hebt jede fruehere Anweisung auf, Wellen von selbst und ohne
Anfrage endlos weiterzustarten (auch die aelteste `/goal`-Anweisung "ein Nein
gibt es nicht, suche weiter" aus Abschnitt 29 der Kriterien). Ab sofort gilt:

1. Die Hauptsession startet **keine** neue Suchwelle (`produkt-sucher`),
   solange Jeannine nicht im aktuellen Chat danach gefragt hat. Kein
   automatisches Wiederanlaufen nach einer abgeschlossenen Welle, kein
   ScheduleWakeup/Autonomous-Loop, der von selbst die naechste Welle startet.
2. Ist eine Welle bereits gestartet und laeuft noch, wird sie zu Ende
   gefuehrt und dokumentiert (Wissensbasis, Sheet, Task-Status), aber danach
   wird **nicht** automatisch die naechste Welle angehaengt.
3. Die automatische `produkt-pruefer`-Kette nach einem `produkt-sucher`-Treffer
   (Abschnitt "Automatische Kette ab 09.12.2026") bleibt bestehen, weil sie
   nur den **begonnenen** Fund fertig bearbeitet, keine neue Suche anstoesst.
4. Fragt Jeannine explizit nach einer neuen Suche (siehe "Wenn Jeannine im
   Chat schreibt"), gilt das wie gewohnt fuer genau diesen einen Auftrag,
   nicht als Freigabe fuer einen Dauerlauf danach.

## Grosser Auftrag "20 Produkte" ab 09.12.2026

Siehe `knowledge/j9-produkt-kriterien.md` Abschnitt 29 fuer die Details
(kombiniertes Fenster, Reach-Richtwert, keine Videos, kein Abbruch bei null
Treffern, Marktbreite-Pflicht). Jeder `produkt-sucher`- und `produkt-pruefer`-
Lauf dieses Auftragstyps liest Abschnitt 29 zuerst. **Abschnitt 29.5 ("kein
Abbruch bei null Treffern") gilt weiter fuer die Filterung innerhalb eines
angefragten Laufs, nicht mehr als Freibrief, nach Abschluss eines Laufs von
selbst die naechste Welle zu starten (siehe "Kein automatischer Such-Loop"
oben).

## Grenzen dieser Session

Diese Umgebung hat Zugriff auf AfterLib, GetHookd, Google Drive/Sheets/Docs,
Shopify und Higgsfield. Sie hat **keinen** Zugriff auf die normalen
claude.ai-Chats. Was dort nur im Gespräch festgelegt wurde, muss hier in
`knowledge/` stehen, sonst ist es für die Agenten nicht vorhanden. Kommt eine
neue Anforderung im Chat, gehört sie in `knowledge/j9-produkt-kriterien.md`.
