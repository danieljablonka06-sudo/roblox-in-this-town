# Video 01 – "The Moon Blinks": Regie- und Bauplan

Stimme: `voice.mp3` (ElevenLabs, vom User freigegeben), 92,1 s. Wortzeiten: `words.json` (faster-whisper small.en,
221/221 Wörter auf `script.txt` abgeglichen, Schreibweise aus dem Skript). Untertitel immer aus `script.txt`/`words.json`, nie aus
`voice_script.txt` (Tags). Tempo 2,42 Wörter/s: ruhiger Grusel-Erzähler, gewollt (Stil: "flat, eerie narrator").
Längste Pause 1,52 s vor "And then it blinked" (gewollt, `[long pause]`).

## Orte
| Ort | Sätze | Licht |
|---|---|---|
| **A Kinderzimmer, Nacht** (Hauptort, ~70 % der Zeit) | S1–S4, S6–S7, S9–S16, S19 | Nacht-Innen: kühles Mondlicht durchs Fenster, warme Nachtlampe, Fill-Light an der Kamera |
| **B Straße mit blauen Häusern, Nacht** | S5, S8, S18 | Blaue Stunde/Nacht: warme Fenster und Laternen, Mond als Hauptlicht |
| **C Mond-Auge** (Himmelsobjekt, von A und B aus sichtbar) | S15–S17, S20 | Mond ist Neon, beleuchtet nichts selbst – Licht kommt vom Mond-Spotlight |

## Farben (fest, in jedem Still prüfen)
| Element | Farbe (RGB) | Hinweis |
|---|---|---|
| Nacht-Ambient Zimmer | `Ambient 38,44,70`, `OutdoorAmbient 30,36,62` | Gesichter dürfen nie schwarz werden → Fill-Light |
| Mondlicht (SpotLight durchs Fenster) | `190,205,255`, Brightness ~2, Shadows = true (der Fensterstreifen ist Teil des Bildes) | einziges Licht mit Schatten |
| Nachtlampe (PointLight) | `255,170,95`, Brightness 0.8, Range 10, Shadows = false | warmer Gegenpol |
| Fill-Light an der Kamera | `215,225,255`, Brightness 1, Range 16, Shadows = false | jedes Frame vor die Kamera gesetzt |
| Mond | Neon `245,240,215` (warmweiß) | Pupille/Iris erst ab "blinked" |
| Mond-Iris (nach dem Blinzeln) | `255,196,60` Ring + Pupille `10,10,14` | gelb wie Tieraugen |
| Monster-Augen | 6 feste Farben: Gelb `255,210,60`, Grün `120,255,110`, Rot `255,80,70`, Cyan `80,230,255`, Violett `200,120,255`, Orange `255,150,50` | Neon; Pupille schwarz `10,10,14`, **nicht** Neon |
| Monster-Körper | gedämpft: Lila `70,50,95`, Petrol `30,80,90`, Moos `60,85,50`, Graublau `65,70,95` | dunkel, damit die Augen leuchten; keine Neon-Körper |
| Pip | Körper Petrol `40,120,125` (heller als die anderen), Augen Gelb | Signaturfarbe, nur er so hell |
| Held | eine kräftige Signaturfarbe (Vorschlag: gelber Schlafanzug `245,200,60`) | **Stil-Entscheidung: als Sheet zeigen** |

Eine Farbwelt pro Ort: Zimmer = kaltes Blau + warme Lampe + bunte Augenpunkte; Straße = Blau mit warmen Fenstern.
Genau eine ColorCorrection (Saturation +0.05, Contrast +0.08, TintColor `235,240,255`), genau eine Atmosphere, **kein** DepthOfField/Blur.

## Gegen Flackern (Pflicht, in den Werkzeugen eingebaut)
1. **Keine Teiltransparenz** an Körpern, Augen, Haaren. Augen blinzeln über **Größe** (Lid = Augen-Y-Skala 1 → 0.08 → 1 über 4 Frames), nie über Transparency.
2. **Alles ist eine reine Funktion von t.** Zufall nur über einen festen Hash pro Monster/Augenpaar (`hash(id) → Phase, Blinkrhythmus 2.5–5 s`), nie `math.random` im Frame.
3. **Keine ParticleEmitter** (nicht deterministisch); Glitzer/Staub im Mondstrahl als kleine Teile, Position = f(t).
4. Lichter `Shadows = false` außer dem Mond-Spot. Wenige Neon-Teile ausserhalb des Bildes ausblenden (unter Kamera parken, nicht transparent machen).
5. EditQualityLevel 21, Warm-up-Frame vor jedem Render, Gesichtstexturen vorladen, Kamera nach jedem Lauf wieder `Fixed`.
6. Zustandswechsel (Bett hebt sich, Vorhang auf) liegen auf einem Schnitt oder sind durchgehende Animation – nie ein Sprung im laufenden Shot.
7. Vor dem Rendern Stills: Augenfarben, Gesichter lesbar, keine Kamera in Bett/Wand/Vorhang.

## Das Augen-System (Herz des Videos)
- `EyePair(id, pos, color, size, look)`: zwei Neon-Ovale (0.35 × 0.5 studs, Pip 0.45 × 0.6), je eine schwarze Pupille (0.16), Pupillen folgen einem Blickziel (max. 0.08 studs Versatz).
- Zustände per Zeit: `idle` (eigener Blinkrhythmus), `sync_blink` (alle zugleich), `look_at(target)` (alle Pupillen zum selben Ziel), `tremble` (±0.03 studs, 12 Hz, Phase pro Paar), `wide` (Augen 1.3×, Pupillen 0.5× = Angst).
- Unter dem Bett: ein dunkler Hohlraum, der **tiefer ist als möglich** (Filmset: der Boden unter dem Bett ist ausgeschnitten, darunter ein schwarzer Kasten 6 studs tief), 42 Augenpaare in Schichten gestaffelt → wirkt unmöglich voll.
- Für S9 (Bett hebt sich) sieht man die Körper: Monsterberg aus Klotz-Monstern, das Bett liegt oben drauf.

## Shot-Plan (Zeiten aus `words.json`)
| Zeit | Satz | Bild | Warum |
|---|---|---|---|
| 0.00–4.90 | S1 "In this town … monster under their bed" | **Hook.** Halbnah auf den Helden im Bett (Kopf ~25 % der Höhe), Decke bis zum Kinn, Augen nach unten. Mondstreifen quer übers Gesicht. Unten im Bild unter der Bettkante 6–8 Augenpaare, blinzeln durcheinander, jede Sekunde kommen 2 dazu. Langsamer Push-in. | Gesicht + Frage in Frame 0 |
| 4.90 | "forty-two" | **Harter Schnitt** auf Bodenhöhe unter das Bett: die Dunkelheit randvoll mit 42 Augenpaaren bis in die Tiefe, eine Klaue ragt seitlich heraus. | Bild größer als die Worte |
| 6.26 | "mine" | **Alle 42 blinzeln gleichzeitig** + Shake 2°, 0.4 s. | Gänsehaut-Moment |
| 7.66–12.64 | S2 harmless, socks | Spieler-Kamera, Zimmer-Totale von oben (FOV 60, Höhe 9): ein kleines Monster zieht eine Socke unter das Bett, Socke verschwindet ruckweise (Wort "socks" 10.0). | zeigt die Regel, lustig |
| 13.18–18.18 | S3 Pip | Einstellung auf den Hausschuh neben dem Bett: Pip sitzt drin, halb geschlossene Augen, gähnt. "shoe" 15.52: leichter Push-in. | Planted Detail 1 |
| 19.02–25.08 | S4 Grandma | Oma zieht die Vorhänge zu (Vorhang-Animation), dreht sich zur Kamera, Flüstersatz in Halbnah, Finger erhoben. Auf "full" (24.66) Schnitt. | Planted Detail 2 |
| 25.72–29.22 | S5 moon always full | **Ort B**: Drohne über die Stadt mit den blauen Dächern, riesiger runder Mond. Auf "always" (28.06) langsamer Push auf den Mond. | Planted Detail 3, Ortswechsel |
| 29.22–33.58 | S6 eleven fourteen, scratched | Zimmer, dunkler. Insert: Wecker zeigt **11:14** (SurfaceGui). "scratched" 32.26: Schnitt auf die Tür, Kratzspuren-Schatten unter dem Türspalt. | Text in der Welt |
| 34.04–37.76 | S7 Tommy's monster | Tür einen Spalt offen, ein Monster zittert dort (`tremble`), Wackelpudding-Wackeln am ganzen Körper (Skalierung, kein Transparenz). | lustiger Atemzug |
| 38.30–44.68 | S8 baker's, mayor's, three eyes | **Ort B** Straße: Monster kommen aus der Bäckerei (Kochmütze, Mehl) bei "baker's" 39.06, aus dem Rathaus (Zylinder) bei "mayor's" 40.70, eins mit drei Augen bei "three" 42.32 tritt nah an die Kamera. Alle laufen Richtung Heldenhaus. | Eskalation |
| 45.16–51.28 | S9 squeezed, bed lifted | Zimmer, Totale: Monster quetschen sich unters Bett ("squeezed" 47.56). Auf "lifted" 50.12 hebt sich das Bett über 0.8 s auf den Monsterberg, Held wackelt oben. | Komik vor dem Grusel |
| 52.30–54.66 | S10 "What are you all scared of?" | Halbnah Held, über die Bettkante nach unten flüsternd. | Dialog |
| 55.70–58.54 | S11 eyes turn | Unter dem Bett: **alle Pupillen drehen sich gleichzeitig** zum Fenster ("turned" 57.50). Stille. | unheimlich durch Gleichtakt |
| 59.52–60.72 | S12 Pip shaking | Nah auf Pip, zittert, Augen `wide`. | Payoff Detail 1 |
| 61.60–65.10 | S13 Grandma said | Held steht am Fenster, Hand am Vorhang, Kamera hinter ihm schräg. | Payoff Detail 2 |
| 65.56–66.78 | S14 opened | Vorhang auf ("opened" 65.76), Mondlicht flutet das Zimmer (Mond-Spot hochfahren über 0.4 s). | Lichtwechsel = Wendung |
| 67.68–69.68 | S15 full, like always | Über die Schulter des Helden auf den runden Mond. Ruhig. | Erwartung |
| 71.20–72.98 | S16 **blinked** | Nah auf den Mond: auf "blinked" (72.50) schließt sich ein riesiges Lid von oben und unten in 0.15 s und öffnet sich – jetzt mit gelber Iris und Pupille. Shake 3°. | Twist |
| 73.88–75.48 | S17 never the moon | Langsame Pull-back vom Auge: man sieht, wie groß es über der Stadt ist. | Größe |
| 76.36–81.14 | S18 watching … at me | **Ort B** Drohne: das Auge über den Dächern, Pupille wandert ("watching" 76.82) und stoppt auf dem Fenster des Helden ("me" 80.68), Push-in auf das kleine Fenster mit dem Helden. | Wendung zum Helden |
| 81.70–86.86 | S19 Pip whispers | Zimmer, Bodenhöhe unter dem Bett: alle Augen `wide`, Pip vorne in der Mitte. | Gruselhöhepunkt |
| 87.56–91.46 | S20 keep your curtains closed | Nah auf das Mond-Auge, die Pupille dreht sich **in die Kamera** ("closed" 90.94), hält 1 s, Schwarz. | Kommentar-Köder |

## Figuren
- Held (Kind, R6), Oma (R6, Nachthaube oder Strickjacke als Erkennungsstück), Pip, ~42 Monster aus 5 Grundformen
  (Blob, Lang, Zottel aus vielen Würfeln, Gehörnt, Winzig) × gedämpfte Körperfarben × Augenfarben; Sondermonster:
  Tommys (Wackelpudding-Blob), Bäcker (Kochmütze + Mehl-Flecken), Bürgermeister (Zylinder), Drei-Augen.
- Gesichter des Helden: neutral, scared, shocked (max. 2×: "forty-two" und "blinked"), whisper/talk, determined (S13).

## Offene Stil-Entscheidungen (dem User als Sheet zeigen)
1. Look des Helden (2–3 Optionen).
2. Look von Pip und den Monster-Grundformen (ein Sheet).
3. Mond-Auge: Iris gelb (Vorschlag) oder rot.
