# Rösten — korpus ur sajten själv

Det här är inte en beskrivning av tonläget. Det är **de meningar som redan
står på sajten och håller**. Härma dem.

Skälet att korpusen är sajtens egen och inte en känd skribents: "skriv som
X" ger modellen ett statistiskt medelvärde av vad folk skrivit *om* X, inte
X:s faktiska meningar. Det producerar stilkryddad slop. Femton riktiga
meningar ur den här filen styr hårdare än vilket namn som helst.

---

## Ställningstagandet

> **Vad gjorde de?**
> Valkompasserna frågar vad partierna vill göra. Här står vad de gjorde:
> 2 587 beslut med namnupprop, vart och ett förklarat på vanlig svenska —
> vad frågan gällde, vad ett ja innebar och vad ett nej innebar.

*Varför den håller:* rubriken är tre ord och en fråga. Ingressen definierar
sajten genom att ställa den mot något läsaren redan känner till, i första
meningen, utan uppvärmning. Sedan kommer siffran, sedan vad man får. Ingen
mening är där för att vara trevlig.

> Riksdagens öppna data är fritt tillgängligt och nästan oläsbart.

*Varför:* ett påstående som kan vara fel, i åtta ord. Sajtens hela existensberättigande.

> Så långt som du själv kan kontrollera dem — och det är meningen att du ska.

*Varför:* svarar på en förtroendefråga genom att lämna över kontrollen i stället
för att be om tillit. Tilltalar läsaren direkt.

---

## Sakinnehållet före förfarandet

Ur `lib/fragor.ts`. Det här är måttstocken för varje klartext:

> **Sverige går med i Nato.** Anslutningen, Natos statusavtal och lagen om
> immunitet för organisationen godkänns.

> **Sverige står utanför.** Anslutningen och statusavtalet avslås, och Sverige
> fortsätter vara militärt alliansfritt.

> **Reglerna ändras inte.** Riksdagen ger regeringen inga nya uppdrag om
> uppehållstillstånd eller utvisning.

*Varför de håller:* första satsen säger vad som gäller i Sverige. Punkt. Först
därefter, och bara om det behövs, kommer riksdagsmekaniken. Inget "Ja innebar
att". Inget partinamn. Det tredje exemplet är särskilt viktigt — det är ett
avslag på motioner, alltså precis det fall som i databasen blir "riksdagen
gjorde inget tillkännagivande", och här blir det **"reglerna ändras inte"**.

---

## Rubriker

> Hur räknas samstämmighet, frånvaro och partilinje?
> Varför säger listan och fynden olika många?
> Varför ser tre av partisidorna likadana ut?
> Säger politikerna en sak och röstar tvärtom?

*Varför:* rubriken är läsarens fråga, ordagrant, inte ämnets namn. Den sista
ställer den obekväma frågan i stället för att undvika den.

---

## Microcopy

> Sök på en fråga — kärnkraft, skolan, klimat

*Varför:* tre konkreta exempel, alla med träffar. En placeholder är det enda
stället som visar vad man får fråga om; "sök här" slösar bort platsen.

> Varje votering, förklarad på vanlig svenska.

*Varför:* undertiteln säger inte "i riksdagen" — namnet gör det redan. Varje
ord som kan strykas är struket.

> Anmäl det, gärna med länk till voteringen och vad som borde ha stått.

*Varför:* säger exakt vad som behövs. Inget "vänligen", ingen ursäkt.

---

## Dragen som återkommer

- **Huvudsats med verb i första satsen.** Aldrig nominalstil.
- **Tilltal.** *du* och *vi* är tillåtna och används.
- **Ett påstående som kan falla.** Sajtens vallgrav är att inget påstående
  faller — men den skriver ändå påståenden, den gömmer sig inte bakom hedgar.
- **Siffran står ensam.** Ingen "cirka", ingen "det kan noteras att".
- **Kort före långt.** Den bärande meningen är kortast.
- **Ingen ihopsamling.** Ingen sektion slutar med en sammanfattning av sig själv.

## Dragen som aldrig förekommer

- Uppvärmningsmening före det egentliga innehållet.
- "Det är viktigt att notera att".
- Treklanger — tre adjektiv eller tre led där två räcker.
- Tankstreck som ersätter komma eller punkt i löpande brödtext. (Sajten
  använder det, men sparsamt och för avbrott — inte som allmänt bindemedel.)
- Emojier.
