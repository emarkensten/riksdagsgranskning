# Prosaaudit: sidtexterna

Mätt 2026-08-20 på 5 042 ord sidtext ur 14 sidor. Metod: AUDIT-läget i
`copywriting-prose-creator`, med SVT-korpusen 2019 (1 202 380 meningar,
Språkbanken/Korp) som mänsklig baslinje.

Gäller **sidtexterna**. De 2 587 klartexterna i databasen har ett eget,
annat problem och mäts i `.claude/skills/klarsprak/references/tells.md`.

---

## Kortversionen

Prosans mekanik är frisk. Rytm, meningslängd och ordval ligger på mänskliga
nivåer och behöver inte röras.

Ett enda drag är ur proportion, och det bär sajtens hela trovärdighetsidé.
Det gör frågan svårare än en tic, eftersom draget inte går att stryka utan
att förbehållen försvinner med det.

---

## Vad mätningen visar

### Syntax och rytm — friskt, lämna

| Mått | Utfall | Mål |
|---|---|---|
| Medellängd | 13,8 ord | kategoridefault ±2 |
| σ (spridning) | 7,7 | **σ < 4 = starkt AI-tell** |
| σ i 100-meningsfönster | 7,0–8,7 | samma tröskel |
| Meningar ≤ 8 ord | 29,2 % | ≥ 15 % |
| Meningar ≥ 25 ord | 8,7 % | ≤ 10 % |

Kadensen varierar väl. Hypotesen att texten är "jämntjock" håller inte vid
mätning, och den lades ned.

De korta meningarnas andel är hög. Det är i sig ingen brist, men de bär draget
i nästa avsnitt: en kort huvudsats är antitesens vanligaste leveransform.

### Ett drag, 47 gånger

| | Riksdagskammaren | SVT-2019 |
|---|---|---|
| Antitesen "X, inte Y" | 47 meningar = **12,8 %** | 0,17 % |

**75 gånger den mänskliga nivån**, fördelat över 13 av 14 sidor. Tätast på
`/metod` (12) och `/blocken` (9).

### Interpunktion

| Tecken | Per 1 000 ord | Anmärkning |
|---|---|---|
| Em-dash `—` | 13,5 | 68 förekomster |
| En-dash `–` | 1,0 | 5 förekomster |
| Semikolon | 0 | |
| Utropstecken | 0 | |

Svenskt tankstreck är `–`. SVT-2019 använder det 202 741 gånger mot 338 em-dash.
Sajtens kvot är omvänd.

### Upprepning mellan sidor

| Försäkran | Sidor | Förekomster |
|---|---|---|
| "M, KD och L röstar lika" | 9 av 14 | 16 |
| Proveniens: "öppna data", "går att räkna om" | 6 av 14 | 15 |

### Förbehållsrutor

**24 stycken på 12 sidor**, i två komponenter: 20 `Forbehall` (rutan) och
4 `Forbehallsrad` (utfällbar rad, alla på `/rosta`). Rutorna är tätast på
`/partier/[parti]` (4) och `/fragor/[slug]` (3).

En första körning angav högre tal per sida. Korpusextraktorn skrev ut både
rutans innehåll och dess `rubrik` som var sin rad, så varje ruta med rubrik
räknades två gånger. Totalen 24 stämde, fördelningen inte.

Sex av rubrikerna är antitesen i rubrikform: *"Samma linje, inte samma åsikt."*
· *"Procedur, inte enighet."* · *"Aritmetik, inte anklagelse."* ·
*"Talen mäter position, inte kvalitet."* · *"Talet mäter maktposition, inte
aktivitet."* · *"Talet säger hur ofta ledamöterna inte deltog, inget annat."*

---

## Adversariell läsning: det metriken missar

`/metod` skriver ut sin egen arkitektur: *"regeln först, förbehållet efter."*

Det är ett medvetet redaktionellt val, och ett bra sådant. Men läs förbehållen
i följd:

> "Måttet säger vad partierna gjorde, inte varför."
> "Avstår är en egen linje och behandlas som ett ställningstagande, inte som ett uteblivet svar."
> "De är valda för att vara enkla nog att kontrollera, inte för att vara raffinerade."
> "Det är aritmetik, inte en anklagelse."
> "En hög siffra är därför inte ett påstående om försummelse — bara om hur ofta ledamoten inte deltog."

**Varje förbehåll har samma grammatiska form.** Draget och förbehållet är
samma sak.

Därför är detta ingen stilfråga. Sajtens kunskapshållning är korrekt och
bärande: hävda aldrig mer än underlaget bär, skriv alltid ut gränsen. Den har
råkat få exakt en språklig realisering, och den realiseringen upprepas tills
läsaren hör mallen i stället för omdömet.

En ransonering till "två per sida" hade tagit bort förbehåll som gör verklig
nytta. Det rådet var fel och dras tillbaka.

---

## Buckets

### Signature — kodifiera och bevara

1. **Regel först, förbehåll efter.** Sajtens kontrakt med läsaren.
2. **Konkret domänlexikon.** Toppbigram: *utskottets förslag* (14), *öppna data*
   (12), *partiets linje* (10), *röstade lika* (7), *eget förslag* (7). Aldrig
   abstraherat.
3. **Rubriker är läsarens fråga, ordagrant.** "Vad gjorde de?", "Var är
   riksdagen oenig?", "Varför ser tre av partisidorna likadana ut?"
4. **Det återkommande exemplet.** "Mer pengar till skolan" bärs genom sajten
   (6 gånger) för att förklara procedurinversionen. En förklaring, återanvänd.
5. **Kadensen.** σ 7,7. Rör den inte.

### Default — behåll, inget att göra

Meningsrubriker utan versalisering. Noll utropstecken, noll semikolon.
Förstaperson sparsamt och bara på `/om`.

### Liability — kodifiera som förbud

1. **Antitesens monokultur.** 47 förekomster, 75× baslinjen.
2. **`Forbehall` som standardbehållare.** 24 rutor. Komponenten gör "svara på en
   invändning ingen rest" till arkitektur.
3. **Em-dash som svenskt tankstreck.** 13,5 mot 1,0 per 1 000 ord.
4. **Försäkran upprepad mellan sidor.** M/KD/L-brasklappen 16 gånger.

### Noise — ingen åtgärd

Fem strökvarvna en-dash. Partinamn i blandade former, vilket huvudsakligen
kommer ur databastexterna.

---

## Keep, kill, differentiate

**Keep.** Regel-först-förbehåll-efter. Frågerubrikerna. Lexikonet. Kadensen.

**Kill.** `Forbehall` som förval. Em-dash. Brasklappen som upprepas på nio sidor
när den hör hemma på metodsidan.

**Differentiate.** Den enda punkten som kräver nytt arbete. Förbehållet behöver en
repertoar. Samma redaktionella rörelse, flera grammatiska former:

| # | Form | Exempel på samma innehåll |
|---|---|---|
| 1 | Antites *(nuvarande, 100 %)* | "Det är aritmetik, inte en anklagelse." |
| 2 | Positiv avgränsning | "Talet mäter hur ofta ledamoten uteblev. Det är allt det mäter." |
| 3 | Villkorlig | "Läser du det som försummelse läser du in mer än datan bär." |
| 4 | Fråga och svar | "Säger det något om skälet? Nej. Bara om närvaron." |
| 5 | Konkret motexempel | "En ledamot med hög frånvaro kan ha varit föräldraledig. Det syns inte här." |
| 6 | Räckvidd | "Gäller närvaro. Inte skäl." |

Målnivå: ingen enskild form över **35 %** av förbehållen, antitesen under
**2 %** av alla meningar. Det lämnar den kvar som signatur och tar bort mallen.

---

## Utfall av steg 1

Beslutet blev: bort helt, ned i brödtexten där förbehållet gäller. Genomfört
2026-08-20. Komponenten `Forbehall` är borttagen ur `components/system.tsx`,
och alla 20 förbehåll står nu som brödtext på den plats de gäller, skrivna i
sex olika former enligt repertoaren ovan.

`Forbehallsrad` står kvar. Den gör något annat: ramar in quizet på `/rosta`
innan besökaren börjar, bakom ett klick i stället för som avbrott.

Mätt om på samma korpus efter ändringen:

| Mått | Före | Efter | Mål |
|---|---|---|---|
| Förbehållsrutor | 24 | **0** | 0 |
| Antites, andel av meningarna | 12,8 % | **7,9 %** | < 2 % |
| Em-dash per 1 000 ord | 13,5 | 11,6 | ~1 |
| σ (kadens) | 7,7 | 7,5 | rör inte |

Rutorna bar alltså ungefär två femtedelar av antiteserna. De 32 som står kvar
ligger i vanlig brödtext och når inte målet på egen hand. Kadensen är oförändrad,
vilket var meningen.

## Nästa steg

1. ~~Beslut om `Forbehall`.~~ Klart.
2. PROSE.md byggd på detta memo, med repertoaren ovan som voice markers.
3. `humanizer` på prosan, med PROSE.md som mål. Det är steget som ska ta
   antitesen från 7,9 % till under 2 % och em-dashen till svensk nivå.
4. `avoid-ai-swedish` som svenskt slutpass.

---

*Skrivet under sina egna fynd. Mätt på memots löptext: 46 meningar, noll
antiteser av egen hand, noll em-dash som bindemedel, inga förbehållsrutor.
De "inte"-konstruktioner och tankstreck som står kvar är citat ur materialet.*
