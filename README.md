# Slå rutan

Slå rutan is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://slarutan.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/slarutan

> Ddakji från Korea: papperet viks tre gånger med svep över streckade linjer, sedan sveper barnet snabbt över sin ruta så kompisens ruta vänder sig.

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

## Lgr22

- Idrott och hälsa årskurs 1–3, Rörelse: ”Lekar och andra enkla rörelseaktiviteter, inomhus och utomhus.” (IDH.1-3.1.2)
- Matematik årskurs 1–3, Geometri: ”Grundläggande geometriska tvådimensionella objekt samt objekten klot, kon, cylinder och rätblock. Egenskaper hos dessa objekt och deras inbördes relationer. Konstruktion av geometriska objekt.” (MA.1-3.3.2)

## About this app

Ddakji (딱지치기), den koreanska pappersleken, för barn 4–7 år. Först viks ett papper tre gånger,
sedan ligger den färdiga rutan på mattan vid kompisens ruta. Barnet sveper handflatan snabbt över sin
ruta — luftdraget far iväg och vänder kompisens ruta. Fem rutor → fest, och sedan får man slå hur
mycket man vill.

## Mekaniken

- **Vikningen är tre svep.** Papperet är 2:1 (en remsa, som det riktiga ddakjit papperet). Svep åt
  vänster, svep uppåt, svep åt vänster — varje svep måste börja på den halva som ska flyttas och
  korsa den streckade viklinjen. Papperet halveras för varje vikning och slutar som en liten kvadrat
  (`L.minS`), alltså fyra gånger mindre än det började. Ett svep åt fel håll vinkas vänligt
  ("Svep åt vänster!") och ingenting går förlorat.
- **Slaget är fart, inte riktning.** Efter vikningen ligger barnets ruta nere på mattan och kompisens
  ruta uppe. Barnet sveper över sin egen ruta; farten mäts som `sträcka / tid` mellan `pointerdown`
  och `pointerup` (med svepbanans längd som reserv om fingret kröker). Trösklarna stiger per ruta:
  500, 580, 660, 740, 820 px/s. Under tröskeln händer inget värre än att rutan skakar lite och rösten
  säger "Svep snabbare!" — efter två försök tänds en grön pil.
- **Vändningen.** En vit ring far från barnets ruta till kompisens (0,26 s), rutan trycks ihop
  (`scale(1, |cos|)`) och byter sida vid halva tiden: framsidan har X-mönstret, baksidan är
  kraftpapper med en stämpel. Sedan en stjärna, konfetti och nästa ruta — som är lite större och
  kräver lite snabbare svep.
- **Barnets ruta har en egen färg** (`MINRUTA`, sandgul) som ingen kompisruta har, annars blandas de
  ihop när kompisrutan råkar vara mintgrön.
- **Ingen förlust.** Inga poäng dras, ingen klocka, ingen motståndare som vinner. Festen efter fem
  rutor är fri lek där rutorna fortsätter att komma.

## Filer

`index.html`, `app.js`, `kotten.js` (maskoten), `sma-ljud.js` (tyst pet när ett tryck annars är
tyst), `sw.js` (cache-first), `manifest.webmanifest`, ikoner, `delningsbild.png`, `ljud/` (19
röstfiler från Shipholms `speak`, röst `omni`, fart 0.9) och `larare.html`.

## Röst

`ljud/roster.txt` innehåller meningarna; `python3 verktyg/rost.py slarutan` skapar mp3:orna och
`ljud/lines.js`. Alla meningar i `ROST`-tabellen i `app.js` finns som fil — annars blir de tysta
(det finns ingen talsyntes som reserv).

## Testat

Spelat igenom med riktiga `PointerEvent`: alla tre vikningarna (även fel håll), fem rundor till fest,
för långsamt svep två gånger → grön pil, rotation mitt i vikningen (papperet hittar tillbaka till
mattans mitt med rätt mått) och i speläget, porträtt 768×1024 och landskap 1024×768, "En gång till".
Noll JS-fel i `window.__errs`. Testkrok: `window.__sr` (`state`, `start`, `vik`, `svep`, `tap`).

## AI

Texten, röstens meningar och spelets uppbyggnad skrevs med AI när spelet byggdes och ligger färdiga i
appen. Inget skickas till AI när barnet spelar, inget barns data lämnar enheten och barnet kan inte få
ett oväntat svar.

## Publicerad

https://spel.shipholm.dev/slarutan/ (undermapp till hubb-appen — kontot har 50 av 50 appar).
Eget repo: `enzotown/slarutan`.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
