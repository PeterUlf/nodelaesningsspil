# Design: mørk stjernehimmel

Spillet ligner Rumstaven-designet (design-forslag, "Asteroidebæltet"): en mørk natblå himmel med små stjerner, lyse noder og én varm ravgul accent. Det skal føles roligt og lidt magisk, ikke som et arkadespil. **Ingen planeter, raketter eller figurer: noden er altid en ren node.** Alle farver og mål ligger som CSS-variabler i `:root` i `index.html`, og nodesystemets farver ligger som konstanter (`C_STAFF`, `C_INK`, `C_OK`, `C_BAD`, `C_AMBER`) i JS. Brug dem, ikke nye hexkoder.

## Farver
| Variabel | Værdi | Brug |
|---|---|---|
| `--bg` | `#10172e` | sidens natblå baggrund, sorte tangenter |
| `--panel` | `#1a2342` | menuvinduer, bogstavknapper |
| `--ink` | `#eef0ff` | tekst, noder, nøgler, stjerner |
| `--muted` | `#a7afd6` | sekundær tekst, ikoner i hvile |
| `--line` | `#2a3560` | tynde kanter, tom fremgangsbjælke |
| `--staff` | `#8f9bd6` | nodelinjer og hjælpelinjer |
| `--amber` | `#ffb547` | **eneste** accent: trin-etiket, tændte stjerner, fremgangsbjælke, primære knapper, logo-punktum |
| `--ok` | `#6fd39a` | rigtigt svar (blød grøn) |
| `--bad` | `#ff8b7b` | forkert svar (blød koral) |

Ingen neon, gradienter eller farvede bokse bag tekst. Ravgul bruges til det, der er vigtigt nu, ikke til pynt.

## Typografi
- Skrift: `"Space Grotesk", "Helvetica Neue", Helvetica, "Segoe UI", system-ui`. Ingen eksterne skrifttyper (spillet skal virke offline og i artifact-sandkassen), så Space Grotesk bruges kun, hvis den findes på enheden.
- Logo: små bogstaver med stor bogstavafstand (`node.spillet`), i `--muted` med ravgult punktum.
- Trin-etiket ("Trin 3 af 9"): 12 px, store bogstaver, `letter-spacing: .16em`, ravgul.
- Trin-titel (fx "G-nøgle"): 27 px, vægt 600. Under den en grå undertekst (fx "2 hjælpelinjer over og under").
- Spørgsmålet over nodesystemet: "Hvad hedder noden?", 17 px.
- Al tekst på dansk.

## Komponenter
- **Nodesystemet** står direkte på himlen (ingen kort eller ramme) med små stjerner i baggrunden. Stjernerne ligger altid uden for nodernes område, så de aldrig kan forveksles med noder.
- **Dagens stjernebillede** (øverst til højre): én stjerne pr. tone i dagens mål. Hver rigtig tone i dag tænder en stjerne. Mønsteret er nyt hver dag. Det erstatter tælleren "I dag: x / y".
- **Klaveret:** lyse tangenter `#e9ecff` med navne i natblå, sorte tangenter i `--bg`. Inaktive sorte tangenter er nedtonet blågrå (`#4a5584`).
- **Knapper:** helt runde. Primær: ravgul med natblå tekst. Sekundær: gennemsigtig med tynd `--line`-kant. Min. højde 48 px (38 px for små).
- **Menuvinduer:** `--panel` med tynd kant, mørk sløret baggrund bag.
- **Ikoner:** enkle streger (`stroke-width` 1,6, runde ender). **Ingen emojis.**
- QR-koden står altid på hvid baggrund, ellers kan den ikke scannes.

## Bevægelse
- Dæmpet og kort: ny node toner ind (ca. 0,28 s), knapper skalerer let ved tryk, bjælken animerer blødt. Ingen blink, konfetti eller hop.

## Mobil først
- Maks. bredde ca. 460 px, centreret, 20 px polstring. Tryk-mål mindst 44 px. Brug `env(safe-area-inset-bottom)` ved bunden.

## Undgå
- Planeter, raketter, figurer eller andet, der erstatter noden. Flere accentfarver, neon, tykke rammer, lyse kort på den mørke baggrund, emojis.
