# Style sheet

Built from 3 references: A and B for the whole style, C for the font style (see "Font style C"). It describes structure and feel only: never reuse their footage, script, voice, music, logos or characters.
All sizes are for 1080x1920, scaled up from the 720x1280 references. Font names are visual matches, not confirmed.
Where a reference differs from `CLAUDE.md`, `CLAUDE.md` wins.

## The shared formula
1. A talking head carries the video; clean graphics show each thing as it is said.
2. Captions are on screen almost the whole time, in Roman-script Hinglish.
3. Hook, then a promise with a number, then numbered steps, then result, then call to action.
4. Light, calm graphic backgrounds; one main accent colour; bold sans mixed with italic serif.
5. Speech is tight: almost no silence.

## Hook (first 3 seconds)
- Speech and the first caption word start at once. No logo, greeting or title card.
- Line pattern: "Everyone is doing X, but nobody tells you Y."
- Something visual moves within about 0.5 s: A slides the speaker down to reveal a wall of examples (0.5 to 0.9 s) and has a full headline by about 1.2 s; B pops three example cards out from behind the speaker's head by about 0.5 s.
- Next (about 4 to 10 s): a timed promise ("in the next 60 seconds"), shown as a big number or a row of icons.
- A then uses a 2.6 s series card. Skip it: our rule is no long intro.

## Rhythm
| | A | B | Use |
|---|---|---|---|
| Length | 104 s | 102 s | as long as the voiceover |
| Detected shot changes | 7 | about 29 | |
| Typical gap | long shots, busy graphics | median about 2 s, longest about 12 s | new shot or layout every 2 to 4 s |
| Change inside graphics | about every 0.5 to 1 s | about every 1 s | something new every 1 to 2 s |

**Speech:** roughly 210 to 240 words per minute in both, with almost no gaps over 0.3 s. This is approximate, because Whisper missed about 8 s of A and about 4 to 10 s of B. We keep the user's voiceover timing as recorded.

## Layouts (rotate them)
1. **Split:** graphic on top, speaker below. The divider is at 55% of the height in A and 50% in B. This is the main layout.
2. **Full speaker:** for hook, emphasis and call to action, with small cards floating around the head.
3. **Full graphic:** voice only, for lists, folders and results.
4. **Cut-out:** speaker without background in front of a grid of examples (B).
- B alternates front and side camera angles. With one camera, use punch-in zooms (about 1.1x to 1.5x) instead.

## Captions
| | A | B |
|---|---|---|
| Look | white bold sans, no box; black on light graphics | dark text in a white rounded input bar, coloured outline, blinking cursor |
| Size | about 70 px | about 50 px in a bar about 900 x 117 px |
| Position | centred on the split line | on the split line, or about y 1360 to 1475 on full shots |
| Keyword | italic serif in the accent colour | accent colour, or yellow marker behind it |

Both: 1 to 4 words per group, words added one by one with the voice, each fading and rising slightly in about 0.1 s, group replaced with no exit animation.

**Ours:** groups of 3 to 4 words in font style C (below), with exactly ONE highlight at most. Bold sans, 60 to 72 px. Keep the text on a plain area or in a bar so it never sits on a busy background.

## Font style C (chosen by the user; use this for captions and headlines)
Font names are close free matches, not confirmed.
- **Captions:** white, medium-weight, tightly spaced sans (Host Grotesk 600, about 64 px) with a faint white glow, on a dark area.
- **Key word:** at most one per group, in glowing blue italic serif (EB Garamond 600 italic, about 88 px, #3E82FF). It replaces the moving highlight: words appear one by one with the voice, so the caption still follows the speech.
- **Motion:** each word fades in and rises about 30 px in 0.2 s; the group then disappears with no exit animation.
- **Headlines:** geometric extra-bold capitals (League Spartan 800), one part in blue (#1F5BFF on light, #3E82FF on dark).
- C places captions over two lines on a soft dark haze. Ours sit on one line in a solid black bar when old burned-in captions must be hidden.

## Type (A and B)
- Headlines and captions: bold, tight neo-grotesque sans (Inter-like, 700 to 900).
- Accent words: condensed italic serif, one per headline at most.
- Step labels: wide extra-bold capitals in a white pill with a thin outline (B).
- Big numbers: about 200 to 240 px.

## Colour
| Role | A | B | Ours |
|---|---|---|---|
| Accent | blue, about #047CF4 | burnt orange, about #D85C3A | user's brand colour |
| Second | amber #F4B404, orange | soft yellow marker #FCDC88 | one softer brand colour |
| Graphic background | off-white to pale blue | off-white #ECECE8 with a faint grid | off-white or brand tint |
| Text | near-black / white | near-black | same |
| Success | green tick | none | green tick |

## Graphics and motion
- Rebuild interfaces as simplified, enlarged windows instead of raw screen recordings, with a visible cursor, click highlight and typed text.
- Cards: white, rounded corners, soft shadow. Lists fill in one item at a time, on the word.
- Entrances: quick pop, or slide with motion blur; about 0.2 to 0.4 s with a soft landing.
- Transitions: mostly hard cuts; blurred whip or zoom into a new section; panels slide to change layout. No fancy presets.
- Focus: dim the other items and outline the active one.

## Sound
- Measured loudness: A -14.2 LUFS, B -14.3 LUFS. Ours: about -14 LUFS with true peak at or below -1 dBTP (both references peak above 0).
- Effects seem to sit on visual events: whoosh with slides, low thump on big reveals (A at about 0.5, 2.8, 4.6 and 9.1 s), light ticks on pops. Judged from the waveform, not by ear.
- Both seem to have a quiet low bed under the voice. We do not add one: no background music unless asked.

## Ending
- A: full speaker, call-to-action pill, then the name in large type. B: full speaker with the caption bar moved to the top and a follow card.
- Ours: one clear action, then the small logo on the last screen only.

## Differences we keep on purpose
- Important text stays between y 200 and y 1620.
- No invented numbers or claims, even though the references lead with numbers.
