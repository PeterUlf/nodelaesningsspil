# Lyd (klaverlyd)

Alt om lyd i Nodespillet. Selve koden ligger stadig i `../index.html` (spillet er én fil og udgives som artifact), i funktionerne `ensureAudio` og `playMidi`. Denne mappe er stedet for lydrelaterede noter og eventuelle fremtidige lydfiler.

## Regler for lyd

- **Syntetiseret klaver via Web Audio.** Ingen lydfiler. `playMidi(m)` lægger 7 sinus-overtoner med hurtigt anslag og eksponentielt fald oven på hinanden, bag et lavpasfilter, plus et kort støjknald som "hammer".
- **Frekvens:** `440 * 2^((midi-69)/12)`. MIDI-nummeret kommer fra `midiOf(note)`, som regnes ud fra nodens position (`BASE` og `pos`) og fortegn.
- **Standard er fra.** Valget gemmes i `S.sound` (localStorage). Lydknappen er i topbjælken, og menuen har også et valg.
- **Hvornår der spilles (brugerens valg):** kun når en ny node vises (`next()`), og når brugeren trykker på "afspil igen" (`#replay`). Ingen lyd ved tryk på tangenter og ingen bekræftelseslyd ved rigtigt/forkert svar. Ændr ikke dette uden at spørge.
- **Rytmesporet ("Find slagene", brugerens valg 2026-12-10):** rytmen spilles først, *efter* man har trykket Tjek, uanset om svaret er rigtigt eller forkert, og igen med "afspil igen", som kun vises efter svar. Rytmen må aldrig høres, før man har svaret, for så er opgaven løst. `playRhythm(d)` spiller tonen C5 (`RMIDI`) med 100 slag i minuttet (`RQ` = 0,6 s pr. slag), og hver node dæmpes efter sin længde (`playMidi(m, dur)`). Den første tone spilles straks i trykket, resten med `setTimeout`, som `stopRhythm()` rydder (ved Næste og ved skift af trin). Efter et rigtigt svar venter spillet, til rytmen er spillet færdig, før det går videre. En takt er højst 2,4 s.
- **Brugerbevægelse kræves:** `AudioContext` oprettes/genoptages først ved første tryk eller tastetryk (`pointerdown`/`keydown`-lytter, kun hvis lyd er til). Det er et krav på iOS og Android og i artifact-visningen. Kald ikke `playMidi` før en bevægelse har fundet sted.

## Begrænsninger

- Klangen kan ikke høres i forhåndsvisningen, så den skal brugeren lytte efter på sin egen telefon. Test derfor kun, at `AudioContext` oprettes, at lyd er fra som standard, og at knappen skifter.
- Hold lyde korte (under ca. 3,5 s), og stop oscillatorerne efter brug, så mobilen ikke bliver belastet.
