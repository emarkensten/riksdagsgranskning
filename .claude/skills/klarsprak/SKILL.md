---
name: klarsprak
description: >-
  Riksdagskammarens röst. Använd när du skriver eller granskar text som
  besökaren läser — rubriker, ingresser, knappar, tomma tillstånd, felmeddelanden,
  fyndtexter — och framför allt när du skriver eller ändrar prompten som
  genererar de 2 587 klartexterna (sakfraga, ja_innebar, nej_innebar). Bär
  sajtens egen röst som korpus, en mätt lista över de maskintells som finns i
  databasen i dag, och regeln som är viktigare än alla ordval: säg vad som
  gäller i världen, inte vad riksdagen gjorde med en motion. Trigger:
  "skriv om texten", "låter som AI", "vässa copyn", "microcopy", "ny rubrik",
  "ändra prompten", "klartext", "ja_innebar", "regenerera lager 2", "tonläge",
  "UX-copy". Använd även utan att bli ombedd, efter att du själv skrivit svensk
  text som hamnar i gränssnittet.
---

# Klarspråk — Riksdagskammarens röst

Sajten har två sorters text, och de misslyckas på olika sätt.

**Gränssnittstexten** är handskriven och redan bra. Den behöver skyddas, inte
lagas — se [references/rosten.md](references/rosten.md) för korpusen.

**Klartexterna** är 2 587 maskinskrivna stycken som utgör merparten av sajtens
ord. Det är där AI-känslan bor. De är inte dåligt formulerade, de svarar på
**fel fråga**, och därför kan ingen omskrivning rädda en enskild av dem.

## Regeln som går före allt annat

> Säg vad som gäller i världen. Inte vad riksdagen gjorde med en motion.

Ett avslag på en motion är inte "ingenting hände". Det är **"reglerna behålls"**,
och det är en upplysning om verkligheten som läsaren kom för. Skillnaden:

| Förfarande (fel) | Sakinnehåll (rätt) |
|---|---|
| "Ja innebar att riksdagen avslog samtliga motioner om vattenkraft. Riksdagen gav alltså inte regeringen något nytt uppdrag i frågan." | "Miljöprövningarna av vattenkraften förblir pausade. Ingen ny utbyggnad, inga nya tillståndsregler." |
| "Riksdagen gjorde därmed inget tillkännagivande till regeringen." | "Reglerna ändras inte." |

Den andra kolumnen står redan i repot: `lib/fragor.ts` gör exakt det här för
hand, för nio frågor. Skillen finns för att göra samma sak för de övriga 2 578.

## Tre följdregler

1. **Aldrig partinamn före svaret.** 2 362 av nej-texterna inleds med vems
   reservation det gäller. Den som får veta partiet först svarar inte längre på
   frågan, utan på partiet. Attributionen är facit och hör hemma efteråt.
2. **Upprepa inte etiketten.** Texten står redan under rubriken "Rösta ja".
   Att inleda "Ja innebar att…" är att läsa upp knappen man just tryckte på.
3. **Ingen andra mening som säger om den första.** "Ja innebar att avslå SD:s
   motion. Riksdagen skulle därmed inte göra det som motionen föreslog." Den
   andra meningen bär noll ny information. Stryk den.

## Arbetsflöde

1. **Avgör textsort.** Gränssnitt eller klartext? De har olika mått nedan.
2. **Läs korpusen.** [references/rosten.md](references/rosten.md) — sajtens egna
   meningar och vad som gör dem starka. Härma dem, inte en abstrakt idé om god copy.
3. **Läs tellsen.** [references/tells.md](references/tells.md) — de mönster som
   faktiskt står i databasen, med antal och omskrivning.
4. **Skriv om.** Bär sakinnehållet först, i huvudsats, med ett verb.
5. **Andra passet.** Läs din egen text och fråga: *lär sig läsaren något om
   Sverige av den här meningen, eller bara om riksdagens arbetsordning?* Om det
   senare — skriv om.
6. **Mät, om det är klartext i bulk.** SQL-koll finns i
   [references/tells.md](references/tells.md). En stickprovsläsning duger inte
   när populationen är 2 587.

## Mått

**Gränssnittstext.** Rubriker är frågor eller påståenden, aldrig substantivfraser.
Ingressen tar ställning i första meningen. Inga uppvärmningsmeningar, ingen
avslutande ihopsamling. Konkreta exempel i placeholders, aldrig "sök här".

**Klartext.** `sakfraga`: en mening, börjar inte med "Om" eller "Voteringen
handlade om". `ja_innebar` / `nej_innebar`: ett till två led, sakinnehållet
först, inget partinamn, ingen etikettupprepning. Samma längdordning i båda —
en tolvordare bredvid en sextioordare läser som slarv även när båda är sanna.

## Vad den här skillen inte gör

Den värderar inte politik. Uppgiften är översättning av procedur, aldrig omdöme
— se `docs/BESLUT_2026-08.md`. En text som blir livfullare genom att antyda
vilken sida som har rätt har gjort sajten sämre, inte bättre.

Den ersätter inte heller falsifierbarheten. Varje mening ska gå att härleda ur
utskottets förslag och reservationstexten. Blir en omskrivning skarpare än
underlaget bär är den ett fel, inte ett framsteg.

## Relaterade skills

- `antrop-toolbox:avoid-ai-swedish` — generell svensk AI-tvätt (nominalstil,
  passiv röst, tankstreck). Kör den **efter** den här på längre stycken; den
  här skillen äger strukturen och domänen, den äger grammatiken.
- `writing-clearly-and-concisely` — Strunk. Bra sista pass på /om och /metod.
