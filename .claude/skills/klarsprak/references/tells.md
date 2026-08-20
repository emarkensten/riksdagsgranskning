# Tells — mätta, inte gissade

Alla tal nedan är räknade på `punkt_klartext` 2026-08-20, n = 2 587. De är
inte en uppfattning om att texten "känns AI"; de är populationen.

| Tell | Antal | Andel |
|---|---|---|
| `ja_innebar` börjar "Ja innebar…" | 2 532 | 97,9 % |
| `nej_innebar` börjar "Nej innebar…" | 2 533 | 97,9 % |
| Nej-texten namnger ett parti inom 90 tecken | 2 468 | 95,4 % |
| Nej-texten börjar "…stöd för reservationen" | 2 362 | 91,3 % |
| `sakfraga` börjar "Om …" | 1 866 | 72,1 % |
| Innehåller "alltså" | 1 087 | 42,0 % |
| Innehåller "därmed" | 651 | 25,2 % |
| Innehåller "tillkännagivande" | 650 | 25,1 % |
| Innehåller "avslog samtliga" | 608 | 23,5 % |

Ett mönster som återkommer i 98 % av fälten är inte en stilfråga. Det är en
mall, och läsaren ser mallen efter tredje kortet.

---

## 1. Etikettupprepningen — 97,9 %

Texten står under en knapp som redan säger "Rösta ja". Att inleda "Ja innebar
att" är att läsa upp knappen.

**Ursprung:** `scripts/lager2/prompt.mjs` säger *"Om du bara skriver 'Nej
innebar att avslå förslaget' har du misslyckats"* och beskriver fältet som
"Vad innebar det konkret att rösta Ja?". Modellen svarar genom att eka
frågans stam. Instruktionen är sakligt riktig och stilistiskt förödande.

> ❌ Ja innebar att riksdagen avslog samtliga motioner om vattenkraft. Riksdagen gav alltså inte regeringen något nytt uppdrag i frågan.
> ✅ Miljöprövningarna av vattenkraften förblir pausade. Riksdagen ger regeringen inga nya uppdrag.

## 2. Förfarandet i stället för sakinnehållet

Sju av nio ja-alternativ på frågesidorna är avslag på motioner. Databasen
skriver då "ingenting hände". Sakinnehållet är "reglerna behålls".

> ❌ Ja innebar att riksdagen avslog både Vänsterpartiets och Centerpartiets motioner. Regeringen fick alltså inget nytt uppdrag om reglerna för hur skolbibliotek får tillhandahållas.
> ✅ Reglerna för skolbibliotek behålls. Små skolor får fortsatt inget utpekat undantag för att lägga biblioteket på en annan skola eller på folkbiblioteket.

## 3. Partinamnet före svaret — 95,4 %

> ❌ Nej innebar stöd för Vänsterpartiets reservation: betalningsplanen skulle kortas från fem till tre år.
> ✅ Betalningsplanen vid skuldsanering kortas från fem till tre år, med två betalningsfria månader om året.

Attributionen är facit. Den hör hemma i röstdatan under, inte i förklaringen över.

## 4. Tautologisk andra mening

Den renaste sloppen i materialet — en mening som säger om den föregående med
andra ord.

> ❌ Ja innebar att avslå Sverigedemokraternas motion om bistånd till UNRWA. **Riksdagen skulle därmed inte göra det som motionen föreslog.**
> ✅ Biståndet till UNRWA fortsätter. Riksdagen ger regeringen inga nya instruktioner om utbetalningarna.

Testet: stryk andra meningen. Försvann någon upplysning? Om nej — den var slop.

## 5. Riksdagsjargong som lämnats oöversatt — 25,1 %

`tillkännagivande`, `riksdagsuppdrag`, `avslog samtliga motioner`,
`riktade inget nytt tillkännagivande till regeringen`. Uppgiften var att
översätta procedurspråk. De här orden är procedurspråket.

> ❌ Riksdagen gjorde då inget tillkännagivande till regeringen i frågan.
> ✅ Riksdagen bad inte regeringen om någon ändring.

## 6. Inlagda definitioner mitt i satsen

Modellen förklarar sina egna ord i förbifarten och bryter meningen i tre.

> ❌ …låta totalförsvaret växa balanserat mellan verkan, alltså förmågan att genomföra uppgifter, och stöd, som exempelvis resurser och funktioner som krävs för att försvaret ska fungera uthålligt.
> ✅ …bygga ut försvarets stödfunktioner i samma takt som stridskrafterna.

## 7. Partinamn i tre konventioner i samma fält

"Vänsterpartiets", "SD:s och C:s", "S och MP:s" — förekommer om vartannat.
Välj en och håll den. Sajten skriver ut partinamnet i löptext och förkortningen
i tabeller.

## 8. Nej-texten är systematiskt 48 % längre än ja-texten

Snittlängd `ja_innebar` 207 tecken, `nej_innebar` 307. Skillnaden är inte att
reservationer är mer innehållsrika — den är att modellen refererar
reservationstexten den fått i underlaget, medan ja-sidan bara har ett avslag
att beskriva. Resultatet syns som obalans i gränssnittet: två kort bredvid
varandra där det ena alltid är fylligare, oavsett fråga.

Botemedlet är regel 1 i SKILL.md. När ja-sidan bär sakinnehållet ("reglerna
behålls, och det betyder X") har den lika mycket att säga som nej-sidan.

## 9. `sakfraga` börjar "Om" — 72,1 %

> ❌ Om regeringen ska agera för att fler föräldrar ska kunna få barnomsorg när de arbetar på kvällar, nätter, helger eller tidiga morgnar.
> ✅ Barnomsorg på kvällar, nätter och helger — ska kommunerna vara skyldiga att erbjuda den?

---

## Viktigt förbehåll

Varje omskrivning ovan måste gå att härleda ur utskottets förslag och
reservationstexten för just den punkten. En text som blir skarpare än
underlaget bär är ett fel, inte ett framsteg — och på den här sajten är ett
fällt påstående dyrare än en trist mening. Vid tveksamhet: behåll
förfarandeformuleringen och sätt `sakerhet` till `låg`.

---

## Mätningen, körbar

Kör via Supabase MCP efter varje regenerering. Gränserna är satta så att en
mall inte kan smyga tillbaka obemärkt.

```sql
select count(*) as totalt,
  round(100.0 * count(*) filter (where ja_innebar like 'Ja innebar%')  / count(*), 1) as pct_ja_mall,
  round(100.0 * count(*) filter (where nej_innebar like 'Nej innebar%') / count(*), 1) as pct_nej_mall,
  round(100.0 * count(*) filter (where left(nej_innebar, 90) ~ '(Vänsterpartiet|Socialdemokrat|Sverigedemokrat|Moderat|Centerpartiet|Miljöpartiet|Kristdemokrat|Liberalerna|\m(S|V|M|C|KD|MP|L|SD)\M)') / count(*), 1) as pct_parti_forst,
  round(100.0 * count(*) filter (where sakfraga like 'Om %') / count(*), 1) as pct_sakfraga_om,
  round(100.0 * count(*) filter (where ja_innebar ilike '%tillkännagivande%' or nej_innebar ilike '%tillkännagivande%') / count(*), 1) as pct_jargong,
  round(avg(length(ja_innebar)))  as snitt_ja,
  round(avg(length(nej_innebar))) as snitt_nej
from punkt_klartext;
```

Godkänt utfall: inget mönster över **5 %**, och `snitt_ja` / `snitt_nej` inom
25 % av varandra.

Utgångsläget 2026-08-20, att mäta mot: `pct_ja_mall` 97,9 · `pct_nej_mall` 97,9
· `pct_parti_forst` 95,4 · `pct_sakfraga_om` 72,1 · `pct_jargong` 25,1 ·
`snitt_ja` 207 · `snitt_nej` 307.
