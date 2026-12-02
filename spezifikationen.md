# Spezifikation — OpenRouter-Provider-Vergleich

Stand: 2. Dezember 2026
Referenzimplementierung: <https://joschuajaenicke-ui.github.io/provider-comparison/>

Dieses Dokument beschreibt das Verhalten des Programms: welche Daten es woher nimmt, wie es
rechnet, was es anzeigt und wie es sich in Sonderfällen verhält. Es ist als Grundlage für eine
Neuimplementierung gedacht — unabhängig von Sprache, Framework und Plattform.

Beschrieben sind **Verhalten und Rechenregeln**, nicht die Technik: Fensteraufteilung in Pixeln,
Farbtöne, Widget-Klassen und Framework sind frei wählbar. Alle Zahlenbeispiele sind gegen die
Referenzimplementierung geprüft.

---

## 1 Zweck

Die Anwendung vergleicht für **ein ausgewähltes OpenRouter-Modell** alle Anbieter (Endpoints), die
dieses Modell bedienen:

- Listenpreis je Million Input-, Output- und Cache-Token
- Durchsatz und Time-to-first-token der letzten 30 Minuten
- Uptime der letzten 30 Minuten und Betriebsstatus
- Cache-Trefferquote je Anbieter (letzte Woche)
- daraus hochgerechnete Kosten für ein Nutzungsprofil — einmal absolut, einmal je 1.000 Calls

Sie ist ein Analysewerkzeug, **keine Routing-Konfiguration**. Sie schreibt keine Blacklists, ruft
keine Modelle auf und braucht kein Konto.

## 2 Abgrenzung

| Nicht enthalten | Begründung |
|---|---|
| Whitelist/Blacklist-Erzeugung, Provider-Ausschluss | wird direkt bei OpenRouter gepflegt |
| Eigene Messungen (eigene Requests, Latenztests) | alle Zahlen kommen von OpenRouter |
| Qualitätsbewertung der Modelle | nicht messbar aus diesen Daten |
| Konten, Anmeldung, API-Key | alle Quellen sind ohne Auth lesbar |
| Server, Telemetrie, Cloud-Speicherung | die Anwendung läuft eigenständig |

## 3 Randbedingungen

Für den Betrieb ergeben sich fünf Anforderungen, die unabhängig von der Umsetzung gelten:

1. **Datenabruf durch die Anwendung selbst.** Die Daten werden einmal beim Start geladen (falls
   der lokale Bestand älter als 24 h ist) und auf Knopfdruck aktualisiert.
2. **Lokaler Datenbestand.** Die Rohdaten werden als eine Datei im Benutzerverzeichnis abgelegt
   (Referenz: rund 600 KB für gut 650 Modelle, ~1.600 Endpoints, ~96 Anbieter). Beim Start wird
   dieser Bestand sofort angezeigt, damit die Ansicht nicht leer ist; die Aktualisierung läuft
   danach.
3. **Fehlertoleranz.** Ein fehlgeschlagenes Modell (HTTP-Fehler, Timeout) wird
   übersprungen und gezählt; die Aktualisierung bricht deswegen nicht ab. Erst wenn **kein**
   Modell geladen werden konnte, gilt die Aktualisierung als gescheitert.
4. **Direkter Netzzugriff.** Die Anwendung spricht selbst mit `openrouter.ai`; es gibt keinen
   Proxy und keinen Dienst dazwischen.
5. **Datenschutz.** Der Activity-Log wird ausschließlich lokal gelesen und nie übertragen.
   Die Anwendung sendet nur die unter §4 genannten Abrufe an OpenRouter.

## 4 Datenquellen

Alle Quellen sind ohne Authentifizierung lesbar. **Es darf kein API-Key mitgeschickt werden** —
ein Key würde die Abrufe dem Konto zuordnen und bei öffentlicher Verbreitung des Programms
missbraucht werden können.

### 4.1 Modellliste

```
GET https://openrouter.ai/api/v1/models?output_modalities=all
```

Liefert `data[]` mit `id`, `name`, `canonical_slug`, `created`, `context_length`, `architecture`
(`modality`, `input_modalities`, `output_modalities`), `pricing` (`prompt`, `completion`,
`input_cache_read`). Das sind die **Listenpreise des Modells** ohne Anbieterwahl; sie dienen nur
als Referenz, nicht für die Kostenrechnung.

### 4.2 Endpoints eines Modells

```
GET https://openrouter.ai/api/v1/models/{id}/endpoints
```

Liefert `data.endpoints[]`, je Endpoint:

- `provider_name`, `tag`, `quantization`, `name`
- `pricing.{prompt, completion, input_cache_read}` (Preis **pro Token**)
- `discount` (Rabatt, 0–1)
- `throughput_last_30m.p50`, `latency_last_30m.p50`, `uptime_last_30m`
- `status`, `context_length`, `max_completion_tokens`
- `supports_moderation`

### 4.3 Frontend-Statistiken (Pflichtquelle)

Zwei Abrufe, beide nur über den **datierten Permaslug** erreichbar:

```
GET https://openrouter.ai/api/frontend/v1/stats/endpoint
      ?permaslug={slug}&variant=standard
      &perfWorkload=text_generation&latencyMetric=latency

GET https://openrouter.ai/api/frontend/v1/stats/cache-hit-rate-comparison
      ?permaslug={slug}&timeRange=1w
```

Der erste liefert je Endpoint `id`, `provider_slug`, `pricing`, `stats.{p50_throughput,
p50_latency, request_count}`, `status`, `quantization`, `discount_to_user`.
Der zweite liefert eine Wochenreihe `data[].y` mit **einem Prozentwert je Endpoint-ID**;
maßgeblich ist der **letzte** Punkt der Reihe.

**Die Cache-Trefferquote gibt es ausschließlich hier.** Die offizielle `/v1`-API enthält sie
nicht — weder pro Modell noch pro Endpoint. Wer die Quote braucht, muss diesen Weg gehen. Sie liegt
für die meisten Endpoints vor: im Referenzbestand für 1.511 von 1.612 (26 ohne Endpoint-Zuordnung,
101 ohne Wert), Spanne 0,0–99,6 %, Median 59,5 % (Stand 1.12.2026). Beim Referenzmodell aus §17
sind es alle Endpoints.

### 4.4 Zuordnung und Fallstricke

Diese Punkte sind die eigentliche Fehlerquelle einer Neuimplementierung:

1. **Permaslug ist nicht die Modell-ID.** Der Permaslug ist der *datierte* `canonical_slug`
   (z. B. `deepseek/deepseek-v4.1-flash-20261017`), während die Modell-ID
   `deepseek/deepseek-v4.1-flash-1017` lauten kann. Die Slug-Form aus dem Endpoint-`name`
   („Anbieter | slug“) trifft nicht immer. Deshalb **drei Kandidaten der Reihe nach probieren**,
   bis einer Endpoints liefert: `canonical_slug` → Teil nach `" | "` im Endpoint-Namen →
   Modell-`id`.
2. **Frontend-Endpoint → Katalog-Endpoint** wird über `provider_slug` (Frontend) gleich `tag`
   (Katalog) zugeordnet. Ohne `tag` fällt der Endpoint aus der Zuordnung heraus.
3. **Frontend-Preise sind die abgerechneten Preise.** Sind sie gesetzt, gewinnen sie gegen die
   Katalogpreise.
4. **Durchsatz und Latenz** doppelt vorhalten: erst `throughput_last_30m.p50` bzw.
   `latency_last_30m.p50` aus `/v1`, bei `null` die Frontend-Werte `stats.p50_*` einsetzen.
5. **Ein fehlender Cache-Tarif ist kein Preis von 0.** `input_cache_read` fehlt bei manchen
   Endpoints; dann kosten Cache-Token den **vollen Input-Preis** (§6.3).
6. **Antwortsemantik:** `404` bei `/endpoints` heißt „Modell hat keine Endpoints“ (überspringen),
   nicht „Fehler, abbrechen“.

### 4.5 Aktualisierung

- Vollständiger Durchlauf: 1 + 2 Requests je Modell, also rund 1.400 bei ~680 Modellen.
  Mit 6 parallelen Arbeitern dauert das in der Referenzimplementierung rund zwei Minuten.
- Ein einzelner Abruf darf 1–2 Endpoints verlieren; das ist normal (Anbieter kommen und gehen).
- Bestand mit Zeitstempel speichern und im Kopf der Anwendung anzeigen
  („Datenstand 10.11.2026 11:00 UTC“), damit sichtbar ist, wie alt die Zahlen sind.
- Keine automatische Aktualisierung im Hintergrund während der Arbeit; nur bei Start (älter als
  24 h) und auf ausdrücklichen Wunsch.

## 5 Datenmodell

### 5.1 Modell

| Feld | Typ | Bedeutung |
|---|---|---|
| `id` | string | OpenRouter-Modell-ID, eindeutig |
| `name` | string | Anzeigename („DeepSeek: V4.1 Flash“) |
| `slug` | string | datierter Permaslug, Schlüssel für die Frontend-Statistiken |
| `ctx` | int | Kontextfenster in Token |
| `in`, `out`, `cache` | float/– | Listenpreis je Mio Token (nur Referenz) |
| `endpoints` | liste | siehe 5.2 |

### 5.2 Endpoint

| Feld | Einheit | Bedeutung |
|---|---|---|
| `provider` | string | Anbietername, wie von OpenRouter geliefert |
| `tag` | string | eindeutige Variante des Anbieters (z. B. `wafer/mxfp4`); Schlüssel für die Zuordnung |
| `quant` | string | Quantisierung, klein geschrieben; `unknown`, wenn nicht angegeben |
| `in` | $/Mio | Input-Preis |
| `out` | $/Mio | Output-Preis |
| `cache` | $/Mio oder `null` | Cache-Lesepreis; `null` = kein Cache-Tarif |
| `discount` | 0–1 | Rabatt für Endnutzer |
| `toks` | tok/s oder `null` | Median-Durchsatz der letzten 30 Minuten (p50) |
| `ttft` | ms oder `null` | Median-Time-to-first-token der letzten 30 Minuten |
| `uptime` | % oder `null` | Erreichbarkeit der letzten 30 Minuten |
| `hit` | % oder `null` | Cache-Trefferquote der letzten Woche, **je Endpoint** |
| `status` | int | Betriebsstatus, siehe 5.3 |
| `ctx`, `maxOut` | int | Kontextfenster und maximale Ausgabe des Endpoints |
| `req` | int oder `null` | Anfragen im Messfenster (nur informativ) |

Preise werden auf **Preis pro Million Token** normiert (Rohwert × 1.000.000, 4 Nachkommastellen)
und so gespeichert und gerechnet. Alle Kostenrechnungen teilen anschließend durch 1e6.

`hit` kann ganz fehlen (nicht nur `null`) — die Frontend-Statistik liefert dann keinen Wert für
diesen Endpoint. Beide Fälle gleich behandeln: kein Wert. Ein fehlender Cache-Tarif ist häufig
und kein Sonderfall: 468 der 1.612 Endpoints im Referenzbestand haben `cache = null`.

### 5.3 Betriebsstatus

`status = 0` ist normal, jeder andere Wert wird als **degradiert** angezeigt. Beobachtete Werte
im Referenzbestand (Stand 1.12.2026, 1.612 Endpoints):

| Wert | Anzahl | Median-Uptime | Median tok/s | Median TTFT | Beobachtung |
|---|---|---|---|---|---|
| `0` | 1.582 | 100 % | 78 | 931 ms | normal |
| `-2` | 23 | 92,8 % | 40 | 1.658 ms | läuft, aber ausgebremst |
| `-5` | 7 | 48,4 % | 29 | 1.911 ms | überwiegend Ausfall, oft ohne Messwerte |

Die Zuordnung der Codes schwankt von Tag zu Tag — an anderen Tagen lag `-5` bei 9,5 %
Median-Uptime. Für die Anwendung zählt nur: `≠ 0` heißt „nicht normal“, die Zahlen stehen daneben
in der Tabelle.

**OpenRouter dokumentiert diese Skala nicht.** Die Bedeutung ist aus dem Vergleich mit den
Messwerten abgeleitet und kann sich ändern. Die Anwendung darf `status` deshalb nur als Fahne
darstellen (Badge, farbiger Rand im Diagramm) und **nicht** in die Rechnung einbeziehen —
degradierte Endpoints bleiben mit Preis und Messwerten in der Tabelle.

## 6 Kostenmodell

### 6.1 Nutzungsprofil

Zwei Quellen, gleiche Rechnung. Intern wird immer **pro Call** gerechnet:

```
calls             = Anzahl Calls
inputTotal        = Input-Token gesamt (inklusive Cache-Anteil)
outputTotal       = Output-Token gesamt
prompt_per_call   = inputTotal  / calls
completion_per_call = outputTotal / calls
```

`calls` ist auf mindestens 1 zu begrenzen, sonst entstehen Divisionen durch 0.

Die Eingabefelder sind **absolute Summen**, nicht Werte pro Call — so lassen sie sich aus dem
OpenRouter-Dashboard übertragen. Standardbelegung: 1.000 Calls, 2 Mio Input, 0,5 Mio Output.

### 6.2 Cache-Anteil je Endpoint

Drei Betriebsarten, in dieser Reihenfolge ausgewertet:

| Modus | Verwendete Quote |
|---|---|
| `none` | 0 % — so rechnen, als gäbe es kein Caching |
| `log` | Quote aus dem Activity-Log für alle Endpoints gleich |
| `provider` (Standard) | `hit` des Endpoints; fehlt er, Quote aus dem Log; fehlt auch die, 0 % |

Die Quote wird auf 0–100 % begrenzt.

### 6.3 Formel

```
hit          = clamp(quote, 0, 100) / 100
cached       = prompt_per_call * hit
fresh        = prompt_per_call - cached
price_cache  = endpoint.cache, falls vorhanden, sonst endpoint.in

per_call     = (fresh * in  + cached * price_cache + completion_per_call * out) / 1e6
total        = per_call * calls
per_1000     = per_call * 1000
```

Aufschlüsselung für die Spalten (jeweils absolut über das ganze Profil):

```
anteil_input = fresh              * in          / 1e6 * calls
anteil_cache = cached             * price_cache / 1e6 * calls
anteil_output= completion_per_call* out         / 1e6 * calls
```

Es gilt `anteil_input + anteil_cache + anteil_output = total`. Fehlt ein Preisfeld, wird es als 0
behandelt, nicht als „unbekannt“.

### 6.4 Modellbindung des Logs (zentrale Regel)

Ein Log gehört zu **einem** Modell. Die Tokenmengen eines Modells auf die Preise eines anderen zu
übertragen ist kein Kostenvergleich, sondern ein Modellvergleich — und der sagt bei
unterschiedlichem Nutzungsverhalten nichts aus. Deshalb:

1. **Ist ein Log geladen, gilt für jede Rechnung nur der Ausschnitt des aktuell gewählten
   Modells.** Das betrifft Kostenspalten, Kennzahlen, „im Log“-Markierungen und den Export.
2. **Kommt das gewählte Modell im Log nicht vor**, ist das Profil leer: 0 Calls, 0 Input,
   0 Output. Die Kostenspalten bleiben **leer** („—“), nicht `$0.00` — eine Null würde als
   berechneter Wert gelesen. Dazu ein Hinweis mit der Anzahl der Calls im Log, der Anzahl der
   enthaltenen Modelle und einem Knopf zum Wechsel auf das stärkste Modell des Logs.
3. **Ohne Log** gelten die Eingabefelder.

Zuordnung Log-Zeile → Modell: exakt über `model_permaslug` gleich `id` oder `slug`; zusätzlich
tolerant, indem ein abschließendes Datums-Suffix `-\d{6,8}` auf beiden Seiten entfernt wird
(`…-flash-20261017` trifft `…-flash-20261126`).

**Achtung bei der toleranten Zuordnung:** Sie kann mehrere Log-Schlüssel treffen — ein Export
enthält regelmäßig zwei datierte Snapshots desselben Modells (im Referenzlog
`…-20261017` mit 5.236 Calls und `…-20260910` mit 154). Dann ist der Schlüssel mit den **meisten
Calls** zu nehmen, nicht der erste gefundene.

## 7 Activity-Log importieren

Quelle beim Nutzer: OpenRouter → Dashboard → Logs → Drei-Punkte-Menü → Export.

Format: CSV mit Kopfzeile, UTF-8 (BOM möglich), Komma-getrennt, Zahlen mit Dezimalpunkt.

| Spalte | Pflicht | Verwendung |
|---|---|---|
| `model_permaslug` | ja | Gruppierung je Modell |
| `tokens_prompt` | ja | Input inklusive Cache-Anteil |
| `tokens_completion` | ja | Output |
| `tokens_cached` | optional | Cache-Anteil des Inputs |
| `tokens_reasoning` | optional | nur mitgezählt |
| `provider_name` | optional | „im Log“-Markierung je Anbieter |
| `cost_total` | optional | Kosten laut Log |
| `created_at` | optional | Zeitraum |

Regeln:

- `cached := min(tokens_cached, tokens_prompt)` — der Export kann unsinnige Werte enthalten.
- Frischer Input ist `tokens_prompt − cached`; die **Cache-Quote des Logs** ist
  `cached / tokens_prompt`, nicht `cached / (prompt − cached)`.
- Zeilen ohne `model_permaslug` werden übersprungen; bleibt keine Zeile übrig, ist der Import ein
  Fehler.
- `calls` ist die Anzahl der übernommenen Zeilen.
- Zeitraum aus **Minimum und Maximum** von `created_at` (auf 16 Zeichen gekürzt), nicht aus
  erster und letzter Zeile — der Export ist nicht chronologisch sortiert.
- „Kosten laut Log“ ist die Summe von `cost_total`, nur wenn die Spalte existiert; sonst wird sie
  nicht angezeigt (keine 0 vortäuschen).
- Nur die Kopfzeile bestimmt die Spalten; zusätzliche Spalten werden ignoriert, fehlende
  Pflichtspalten führen zu einer Fehlermeldung, die die fehlenden Namen nennt.
- Nach dem Import sind die Eingabefelder gesperrt und zeigen die Summen des gewählten Modells;
  ein Zurücksetzen gibt sie wieder frei.

## 8 Spalten

Die Anwendung zeigt **eine** Tabelle. Jede Spalte ist ein-/ausblendbar, die Anbieterspalte ist
fix.

| Schlüssel | Einheit | Format |
|---|---|---|
| `provider` | — | Name, dahinter Badges (8.1), darunter `tag`, wenn der Anbieter mehrere Endpoints hat |
| `quant` | — | Quantisierung als farbiger Chip |
| `in` / `out` / `cache` | $/Mio | `$` mit 0/4/3/2/1 Nachkommastellen je Größenordnung (8.2) |
| `projTotal` | $ | Kosten des ganzen Profils, gleiches Preisformat |
| `proj1000` | $ | Kosten je 1.000 Calls, gleiches Preisformat |
| `projIn` / `projCache` / `projOut` | $ | Aufschlüsselung des Profils (§6.3) |
| `ctx` | Token | ≥ 1 Mio: „1,0 Mio“ (≥ 10 Mio ohne Nachkommastelle), sonst „128k“ |
| `toks` | tok/s | ganzzahlig |
| `ttft` | ms | < 1000 ganzzahlig in ms, darüber in s mit 1 Nachkommastelle |
| `uptime` | % | 1 Nachkommastelle |
| `hit` | % | 1 Nachkommastelle — **die für die Rechnung verwendete Quote** (§6.2) |
| `discount` | % | Rabatt für Endnutzer |
| `maxOut` | Token | wie `ctx` |

Fehlende Messwerte (`null`) werden als „—“ dargestellt, nie als 0. Spaltenüberschriften tragen
einen Tooltip mit Definition und Messfenster; Werte, die auf einer Schätzung beruhen (Cache-Quote
aus dem Log, Kosten ohne Cache-Tarif), sind im Tooltip zu benennen.

### 8.1 Badges in der Anbieterspalte

| Badge | Bedingung |
|---|---|
| schnellster | höchster `toks` unter den sichtbaren Zeilen |
| günstigster | kleinste `proj1000` unter den sichtbaren Zeilen |
| degradiert | `status ≠ 0` |
| im Log | Anbieter kommt im Log-Ausschnitt des gewählten Modells vor |

„günstigster“ und „schnellster“ nur vergeben, wenn eine Kostenbasis bzw. ein Messwert existiert —
bei leerem Profil sonst alle Zeilen gleichzeitig (0 ist nicht der günstigste Preis, sondern kein
Preis).

### 8.2 Spaltenvorlagen

| Vorlage | Spalten |
|---|---|
| Übersicht (Standard) | provider, quant, in, out, cache, projTotal, proj1000, toks, ttft, uptime, hit |
| Preise (Liste) | provider, quant, in, out, cache, hit, proj1000 |
| Preise (Nutzung) | provider, quant, projTotal, proj1000, hit, toks, ttft, uptime |
| Leistung | provider, quant, toks, ttft, uptime, hit |
| Kompakt | provider, quant, proj1000, toks |
| Alle | alle Spalten |

## 9 Filter und Suche

**Anbieterfilter:** Mehrfachauswahl aller Anbieter des Modells mit Häkchen, Zähler
(sichtbar/gesamt), „alle“/„keine“, Suchfeld innerhalb der Liste. Ausgeblendete Anbieter
verschwinden aus Tabelle, Diagramm, Kennzahlen und Export gleichzeitig. Die Anbieterliste zeigt
alle Anbieter des Modells, nicht nur die sichtbaren.

**Modellsuche:** findet ein Modell aus dem gesamten Katalog (~680). Bewertung der Treffer:
exakte Übereinstimmung von `id` oder `name` (0), Präfix (1), Teilstring (2), Zeichenfolge als
Teilsequenz (3). Sortierung nach Bewertung, dann nach Anzahl der Endpoints, maximal 60 Treffer.
Leere Eingabe zeigt die 60 Modelle mit den meisten Anbietern. Auswahl per Klick oder Tastatur
(Pfeile, Enter, Escape schließt ohne Auswahl). Kein Modell ausgewählt = keine Tabelle.

## 10 Diagramm

Ein Streudiagramm, ein Punkt je Endpoint, **keine Verbindungslinien**. x- und y-Achse sind
unabhängig aus elf Kennzahlen wählbar: Kosten des Profils, Kosten je 1.000 Calls, Input-, Output-,
Cache-Preis, Durchsatz, TTFT, Uptime, Cache-Quote, Kontextfenster, Rabatt.

- **Skala:** je Achse linear oder logarithmisch umschaltbar, frei für jede Kennzahl. Vorbelegt
  logarithmisch: Kosten des Profils, Kosten je 1.000 Calls, Input-, Output- und Cache-Preis sowie
  Kontextfenster. Vorbelegt linear: Durchsatz, TTFT, Uptime, Cache-Quote, Rabatt — bei
  Prozentwerten ist die logarithmische Achse zuzulassen, aber nicht vorzuwählen.
- **Datenbereich:** nur Punkte mit beiden Werten ungleich `null`; auf logarithmischer Achse
  zusätzlich nur Werte > 0 (sonst fällt der Punkt still heraus).
- **Rand:** logarithmisch Bereich ×/÷ 1,25, linear 6 % (x) bzw. 8 % (y).
- **Achsenschritte:** logarithmisch eine Marke je Zehnerpotenz; umfasst der Bereich weniger als
  drei Zehnerpotenzen, stattdessen lineare Zwischenschritte (5–6 Marken), sonst stehen nur
  `0 100 200 …` da, wo Zwischenwerte gebraucht werden.
- **Farbkodierung** nach Quantisierung, feste Zuordnung:

  | Quant | Farbe | Quant | Farbe |
  |---|---|---|---|
  | fp4 | `#2563eb` | fp32 | `#9f1239` |
  | fp8 | `#0d9488` | int8 | `#a16207` |
  | nvfp4 | `#7c3aed` | int4 | `#be185d` |
  | mxfp4 | `#c2410c` | unknown | `#8b929b` |
  | fp16 | `#0369a1` | | |
  | bf16 | `#4d7c0f` | | |

  Die Legende ist sichtbar; Anbieter mit mehreren Quantisierungen erscheinen mehrfach.
- **Degradiert:** Punkt ohne Füllung, dafür roter Rand.
- **Tooltip:** Anbieter, Variante, Quantisierung und alle Kennzahlen; bei fehlenden Werten „—“.
- **Kopplung:** Hover über eine Zeile hebt den Punkt hervor und umgekehrt; Klick wählt aus.
- **Vorlagen** setzen Achsen, Spalten und Sortierung gemeinsam:

  | Vorlage | x | y | Sortierung |
  |---|---|---|---|
  | Preis/Leistung (Liste) | Output-Preis | Durchsatz | Output-Preis ↑ |
  | Preis/Leistung (Nutzung) | Kosten je 1.000 | Durchsatz | Kosten ↑ |
  | Latenz | TTFT | Durchsatz | TTFT ↑ |
  | Zuverlässigkeit | Uptime | TTFT | Uptime ↓ |
  | Cache-Nutzen | Cache-Preis | Cache-Quote | Cache-Preis ↑ |
  | Alles zeigen | Kosten je 1.000 | Durchsatz | Kosten ↑ |

## 11 Sortierung

Eine Spalte sortiert auf- oder absteigend; Standard ist „Kosten je 1.000 Calls“ aufsteigend.
Fehlende Werte (`null`) stehen immer am Ende, unabhängig von der Richtung. Textsortierung
lokalisiert, Zahlen numerisch. Bei Gleichstand nach Anbietername.

## 12 Persistenz

Lokal zu merken: gewähltes Modell, Nutzungsprofil (Calls, Input, Output, Cache-Modus),
sichtbare Spalten, Achsenwahl, Sprache, Farbthema. **Nicht** zu merken: Anbieterfilter und
Sortierung — die sollen je Sitzung frisch beginnen. Der importierte Log wird nicht gespeichert.

## 13 Export

„Angezeigte Liste als CSV“ exportiert **die sichtbaren Zeilen nach allen Filtern** mit **den
sichtbaren Spalten**, in der aktuellen Sortierung.

- Dateiname: `openrouter-provider-<modell-id mit - statt />-<YYYY-MM-DD>.csv`
- Deutsch: Trennzeichen `;`, Dezimalkomma. Englisch: `,` und Dezimalpunkt.
- UTF-8 **mit BOM** (sonst zerstört Excel deutsche Umlaute).
- Zahlen ohne Tausendertrennzeichen und ohne Währungssymbol, 4 Nachkommastellen bei Preisen.
- Fehlende Werte als leeres Feld, nicht als 0 oder „—“.
- Ohne Kostenbasis bleiben die Kostenspalten leer.

## 14 Sprache

Deutsch ist die Ausgangssprache, Englisch per Umschalter. Übersetzt werden alle Beschriftungen,
Tooltips, Vorlagen, Leerzustände, Fehlermeldungen, der Hinweis zum Log-Ausschnitt und die
Methodik. Zahlen- und Datumsformat folgen der Sprache (de: `1.234,5` und `10.11.2026`; en:
`1,234.5` und `11/10/2026`). Der Umschalter wirkt sofort, ohne Neuladen.

## 15 Oberfläche — Reihenfolge

Die Reihenfolge ist bindend, weil sie den Arbeitsablauf vorgibt:

1. Kopf: Name der Anwendung, Datenstand, Aktualisieren, Sprache, Thema
2. **Modellsuche und Vorlagen unmittelbar über der Tabelle** — sie gehören zusammen
3. **Nutzungsprofil als eigener Absatz** (vor der Tabelle): Calls, Input, Output in Mio,
   Cache-Modus, Import des Logs, Kennzahlen zum Profil (Ø Input und Output je Call, Verhältnis
   Input:Output, verwendete Cache-Quote), Warnhinweis bei fehlendem Log-Eintrag
4. Spaltenauswahl, Anbieterfilter, Export
5. Tabelle mit Fußnote: Anzahl Endpoints, Anzahl Anbieter, Anzahl ohne Messwerte, Preisspanne
6. Diagramm mit Achsenwahl, Skalenschaltern, Legende
7. Methodik (Rechenweg, Herkunft der Cache-Quote, Grenzen) und Datenschutz

Kennzahlen zum Profil immer dann mit „—“ belegen, wenn keine Grundlage existiert — nie mit 0.

## 16 Sonderfälle

| Fall | Verhalten |
|---|---|
| Modell ohne Endpoints | Modell wird beim Laden übersprungen, nicht in der Suche geführt |
| Endpoint ohne `toks`/`ttft` | Zeile bleibt, Werte „—“; Punkt fehlt im Diagramm, Zählung „ohne Messwerte“ in der Fußnote |
| `uptime` fehlt | „—“ (nicht 0 %, das wäre ein Ausfall) |
| `cache` fehlt | Rechnung mit vollem Input-Preis; Tooltip weist darauf hin |
| `hit` fehlt | Rückfall auf Log-Quote, dann 0 % |
| Profil leer (Log ohne dieses Modell) | Kostenspalten leer, Kennzahlen „—“, Hinweis, kein „günstigster“-Badge |
| `calls = 0` | wie leeres Profil behandeln, nie durch 0 teilen |
| Export ohne Kostenbasis | Kostenspalten leer |
| Log mit mehreren datierten Snapshots | Schlüssel mit den meisten Calls |
| Aktualisierung schlägt komplett fehl | alter Bestand bleibt nutzbar, Fehlermeldung mit Zeitstempel |

## 17 Referenzwerte für Abnahmetests

Die Datenabhängigen Werte unten sind **illustrativ** (Datenstand 1.12.2026, 00:54 UTC): Sie
driften täglich und dienen nur dazu, eine frische Implementierung gegen einen echten Abruf zu
prüfen. Verbindlich sind allein die Rechenproben ohne Daten.

**Startmodell `deepseek/deepseek-v4.1-flash-1017`** (Permaslug
`deepseek/deepseek-v4.1-flash-20261017`): 55 Endpoints, 43 Anbieter, 1 Endpoint ohne
Durchsatzmessung, keiner mit `status ≠ 0`, alle mit Cache-Tarif, Output-Preise 0,20–2,40 $/Mio.
Sail Research erscheint zweimal (zwei Varianten mit identischen Werten) — genau der Fall, für den
die `tag`-Spalte gebraucht wird.

**Kostenprofil 1.000 Calls / 2 Mio Input / 0,5 Mio Output / Cache-Modus „Anbieter“:**

| Endpoint | in | out | cache | hit | erwartet je 1.000 Calls |
|---|---|---|---|---|---|
| Sail Research (fp4) | 0,02 | 0,20 | 0,001 | 92,6 % | $0,1048 |
| DeepInfra (fp8) | 0,0784 | 0,2352 | 0,0024 | 94,8 % | $0,1303 |
| Ambient (fp4) | 0,045 | 0,25 | 0,0025 | 77,8 % | $0,1489 |

(Gerechnet mit vier Nachkommastellen; die Tabelle in der Anwendung rundet je nach Größenordnung
auf 2–4 Stellen.)

Nachrechenbar am ersten Fall: Input 2.000 Token/Call, davon 1.852 im Cache → frisch 148.
`(148 × 0,02 + 1.852 × 0,001 + 500 × 0,20) / 1e6 = 0,0001048` pro Call.

**Rechenprobe ohne Daten** — Endpoint mit in 0,25 / out 1,00 / cache 0,05 / hit 80 %, Profil
1.000 Calls × 2.000 Input × 500 Output:

- erwartet: `(400 × 0,25 + 1.600 × 0,05 + 500 × 1,00) / 1e6 = 0,00068` → **$0,68 je 1.000 Calls**
- gleicher Endpoint **ohne** Cache-Tarif (`cache = null`): `0,0001 + 0,0004 + 0,0005` →
  **$1,00 je 1.000 Calls**

**Log-Import** (Export vom 26.11.2026): 6.208 Zeilen, 4 Modelle, Input gesamt 1.038.213.982
Token, davon 1.002.912.638 im Cache → Cache-Quote **96,60 %**, Output 3.966.745, Kosten laut Log
**$6,8267**. Bei gewähltem `deepseek/deepseek-v4.1-flash-1017` müssen 5.236 Calls verwendet
werden (nicht die 154 des Snapshots `…-20260910`).

**Darstellung:** Profil mit 2 Mio Input / 0,5 Mio Output zeigt „Ø 2.000 Input / 500 Output je
Call“ und das Verhältnis „4,0 : 1“.

## 18 Abnahmekriterien

1. Kaltstart ohne Netz: Fenster öffnet mit gespeichertem Bestand, Datenstand sichtbar.
2. Aktualisierung lädt alle Modelle in unter 5 Minuten, ohne Abbruch bei einzelnen Fehlern.
3. Für ein Modell stimmt die Zeilenzahl mit der Endpoint-Zahl des Bestands überein.
4. Die Kostenspalten erfüllen die Rechenproben aus §17 auf 4 Nachkommastellen.
5. Das Diagramm zeigt so viele Punkte, wie Endpoints beide Achsenwerte besitzen; Zahl in der
   Fußnote stimmt.
6. Anbieterfilter reduziert Tabelle, Diagramm und Export gleichzeitig; „alle“ stellt den
   Ausgangszustand wieder her.
7. Import des Referenzlogs erzeugt die Werte aus §17; ein Modell ohne Log-Eintrag führt zu
   leeren Kostenspalten samt Hinweis, nicht zu `$0.00`.
8. Export enthält genau die sichtbaren Spalten und Zeilen, mit BOM und sprachrichtigem
   Trennzeichen.
9. Sprachwechsel ändert alle Beschriftungen sofort; Zahlenformat folgt der Sprache.
10. Kein Absturz bei: Modell ohne Endpoints, Endpoint ohne Messwerte, Log ohne `cost_total`,
    leerem Anbieterfilter, `calls = 0`.
