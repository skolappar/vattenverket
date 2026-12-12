# Vattenverket – från sjövatten till dricksvatten

Vattenverket – från sjövatten till dricksvatten is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://vattenverket.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/vattenverket

> Bygg kedjan som gör sjövatten till dricksvatten: galler, sedimentering, sandfilter, aktivt kol och desinfektion. Förklara varför varje steg finns och hitta felet när vattnet blir grumligt eller unket.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Bygg kedjan som gör sjövatten till dricksvatten: galler, sedimentering, sandfilter, aktivt kol och desinfektion. Förklara varför varje steg finns och hitta felet när vattnet blir grumligt eller unket.

![Vattenverket – från sjövatten till dricksvatten](public/kort.png)

**Spela:** https://vattenverket.skolappar.org · **På Skolappar:** [skolappar.org/app/vattenverket](https://www.skolappar.org/app/vattenverket) · öppen källkod (MIT)

## Om appen

Vattenverket tränar reningskedjan som en sekvens man kan ta på, inte som en lista att memorera.

Nivå 1 – bygg kedjan: fem steg ligger i rätt ordning utom ett, och tre stegkort ligger under spelplanen. Barnet trycker på det kort som hör till luckan och ser kedjan slutas. Ordningen är galler (fångar löv och skräp), sedimentering (tyngre partiklar sjunker), sandfilter (kvarvarande partiklar fastnar), aktivt kol (lösta ämnen och lukt adsorberas) och desinfektion (bakterier och virus oskadliggörs).

Nivå 2 – varför: samma steg, men frågan är vad steget gör. Varför räcker det inte att sila? Vad händer i kolet? Vad dödar klor och UV?

Nivå 3 – hitta felet: vattnet är grumligt, luktar unket eller har bakterier, eller sjön är förorenad av bekämpningsmedel. Barnet pekar ut vilket steg som brustit och får veta vad verket klarar och inte klarar – aktivt kol tar inte tungmetaller, och förorenad råvatten måste stoppas innan den når verket.

Femton uppgifter på ungefär fem minuter, en stjärna per löst uppgift och en slutskärm. Fel svar kostar ingen stjärna: appen förklarar och barnet försöker igen, och efter två fel pulserar rätt kort. Allt ritas i kod, ingen bildfil och inget utifrån. Varje mening finns som inläst mp3 på svenska (röst: omni) och som text, så appen fungerar med ljudet avstängt. Fakta bygger på Svenskt Vattens beskrivning av dricksvattenberedning och Naturvårdsverkets material om vattenrening; källorna anges på startskärmen under ”För dig som vuxen”.

Lgr22: kemi åk 7–9, centralt innehåll om kemiska processer i mark, luft och vatten kopplade till miljö och hälsa, till exempel vattenrening.

## Läroplanen

Vattenverket följer Lgr22 och tränar det här centrala innehållet:

- **Kemi, åk 7–9 – Kemin i naturen, i samhället och i människokroppen:** Några kemiska processer i mark, luft och vatten samt deras koppling till frågor om miljö och hälsa, till exempel växthuseffekten, vattenrening och spridning av miljögifter. (KE.7-9.1.4)

## Om Skolappar

Vattenverket är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Vattenverket körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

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

## Verify

`node verify.cjs` – runs the app's own checks.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
