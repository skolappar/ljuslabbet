# Ljuslabbet

Vrid speglarna tills laserstrålen träffar lampan. Ljuset studsar, bryts i vatten och kan vända tillbaka vid ytan – reflektion och brytning i fysik åk 7–9.

![Ljuslabbet](public/kort.png)

**Spela:** https://ljuslabbet.skolappar.org · **På Skolappar:** [skolappar.org/app/ljuslabbet](https://www.skolappar.org/app/ljuslabbet) · öppen källkod (MIT)

## Om appen

Ljuslabbet tränar reflektion och brytning i fysik åk 7–9. En laser skjuter en stråle över en
spelplan med speglar, en lampa och – på de två sista nivåerna – en vattenyta. Eleven drar i den
runda ratten på en spegel och strålen ritas om direkt; infallsvinkel, reflektionsvinkel och
brytningsvinkel visas i grader medan man vrider.

Nivå 1: en spegel, en lampa. Eleven upptäcker att infallsvinkeln och reflektionsvinkeln är lika
stora, mätta mot spegelns normal. Nivå 2: två speglar som båda måste ställas in, så strålen går i
två led. Nivå 3: strålen träffar en vattenyta och bryts mot normalen (n = 1,33) – lampan står under
ytan och vinkeln i vattnet är mindre än i luften. Nivå 4: först brytning ner i vattnet, sedan en
spegel under ytan, sedan lampan – brytningen sker bara vid ytan, under vattnet gäller samma
spegelregel som i luften.

Ingen tid och inga liv. Fel vinkel kostar ingenting: strålen går bara miste om lampan och eleven
vrider vidare. Ratten snappar till den exakta vinkeln när man är nära, och knapparna ger 1°-steg
för den som vill finjustera. Varje nivå ger en stjärna och lampan tänds med ett ljud. All text
som sägs finns också skriven, och ljudet kan stängas av. Källa för kunskapskravet: Skolverket,
Lgr22. Ingen inloggning, inga annonser, inga länkar ut, inga personuppgifter.

## Läroplanen

Ljuslabbet följer Lgr22 och tränar det här centrala innehållet:

- **Fysik, åk 7–9 – Fysiken i naturen och samhället:** Hur ljus breder ut sig, reflekteras och bryts. (FY.7-9.1.6)

## Om Skolappar

Ljuslabbet är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Ljuslabbet körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

Det finns också en `Dockerfile` för att köra appen i en container.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
