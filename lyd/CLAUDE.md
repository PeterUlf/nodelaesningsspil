# Lyd (klaverlyd)

Alt om lyd i Nodespillet. Selve koden ligger stadig i `../index.html` (spillet er én fil og udgives som artifact), i funktionerne `ensureAudio` og `playMidi`. Denne mappe er stedet for lydrelaterede noter og eventuelle fremtidige lydfiler.

## Regler for lyd

- **Syntetiseret klaver via Web Audio.** Ingen lydfiler. `playMidi(m)` lægger 7 sinus-overtoner med hurtigt anslag og eksponentielt fald oven på hinanden, bag et lavpasfilter, plus et kort støjknald som "hammer".
- **Frekvens:** `440 * 2^((midi-69)/12)`. MIDI-nummeret kommer fra `midiOf(note)`, som regnes ud fra nodens position (`BASE` og `pos`) og fortegn.
- **Standard er fra.** Valget gemmes i `S.sound` (localStorage). Lydknappen er i topbjælken, og menuen har også et valg.
- **Hvornår der spilles (brugerens valg):** kun når en ny node vises (`next()`), og når brugeren trykker på "afspil igen" (`#replay`). Ingen lyd ved tryk på tangenter og ingen bekræftelseslyd ved rigtigt/forkert svar. Ændr ikke dette uden at spørge.
- **Rytmesporet ("Find slagene", brugerens valg 2026-12-10):** rytmen spilles først, *efter* man har trykket Tjek, uanset om svaret er rigtigt eller forkert, og igen med "afspil igen", som kun vises efter svar. Rytmen må aldrig høres, før man har svaret, for så er opgaven løst. `playRhythm(d)` spiller tonen C5 (`RMIDI`) med 100 slag i minuttet (`RQ` = 0,6 s pr. slag), og hver node dæmpes efter sin længde (`playMidi(m, dur)`). **Pauser** (negative varigheder) er stille, men tager deres tid. Den første tone spilles straks i trykket, resten med `setTimeout`, som `stopRhythm()` rydder (i `rnext` og ved skift af trin). Starter rytmen med en pause, startes et lydløst lydstykke på 1 sample i selve trykket, så lyden er låst op på iPhone, før den første tone kommer med `setTimeout`. Efter svar går spillet videre af sig selv: efter et rigtigt svar, når den sidste node er spillet færdig (`rlen(d)` + 0,4 s; pauser til sidst venter man ikke på), efter et forkert svar efter mindst 2,5 s (med lyd `rlen(d)` + 0,8 s, hvis det er længere). En 4/4-takt er 2,4 s, en 3/4-takt 1,8 s. Rytmer på 2 takter (helpause i takt 2) lyder kun i den første takt, så ingen rytme lyder i mere end 2,4 s.
- **Akkordsporet ("Akkorder"):** når en ny akkord vises (`anext()`), og med "afspil igen" (`#replay`), spilles hele akkorden på én gang (`playChord(c)`: `playMidi` for hver tone, ingen arpeggio, hver tone højst 2,5 s og med styrken 0,32 / √antal toner, så summen ikke overstyrer; `playMidi(m, dur, vol)` har `vol` som valgfri tredje parameter). Ingen lyd ved svar, og akkorden spilles *før* svaret, som tonerne (man skal ikke kunne løse opgaven med øret alene, men høre klangen). `anext()` spiller kun, hvis lyd er til og `userActed` er sand (sat af det første tryk eller tastetryk), så der aldrig kaldes `playMidi` før en brugerbevægelse, heller ikke ved opstart i akkordsporet.
- **Brugerbevægelse kræves:** `AudioContext` oprettes/genoptages først ved første tryk eller tastetryk (`pointerdown`/`keydown`-lytter, kun hvis lyd er til). Det er et krav på iOS og Android og i artifact-visningen. Kald ikke `playMidi` før en bevægelse har fundet sted.

## Begrænsninger

- Klangen kan ikke høres i forhåndsvisningen, så den skal brugeren lytte efter på sin egen telefon. Test derfor kun, at `AudioContext` oprettes, at lyd er fra som standard, og at knappen skifter.
- Hold lyde korte (under ca. 3,5 s), og stop oscillatorerne efter brug, så mobilen ikke bliver belastet.
