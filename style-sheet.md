# Style sheet

Built from 5 references: A and B for the whole style, C for the font style (see "Font style C"), D for the dark blue graphics (see "Reference D"), E for emotional milestone reels (see "Reference E"). It describes structure and feel only: never reuse their footage, script, voice, music, logos or characters.
All sizes are for 1080x1920, scaled up from the 720x1280 references. Font names are visual matches, not confirmed.
Where a reference differs from `CLAUDE.md`, `CLAUDE.md` wins.

## User preferences (learned from feedback; these win over every reference)
- **Speaker:** full screen, original room kept unless the user picks another background. A dark blue glow background (style D) has been approved for one reel; ask each time. Nothing may cover the hair or face. Large split screens and big white cards were disliked.
- **Overlays:** small, in the empty area above the hair, with crisp thin borders. Lists go in a small card. No ring behind the head.
- **Text:** font style C. No black shadow or haze behind it; use a thin navy outline (#0A1536) so it stays readable.
- **Name box:** small black strip with a thin blue gradient border and a small blue job tag below it.
- **Sound:** no background music unless asked. Plenty of effects matched to the words. Voice loud (about -13 to -14 LUFS), noise removed, long pauses trimmed.
- **Delivery:** Instagram Reel format, no extra compression.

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

## Reference D (dark blue explainer)
Length 69 s: 64 s of content, then 4.7 s of legal and logo cards. Loudness -14.0 LUFS. Speech about 210 words per minute, approximate because Whisper made mistakes.

**What makes it work**
- **One colour world:** near-black background with a soft blue glow (#002D55 in the centre, fading to black), white text, and one light blue accent (#64B5FB). Speaker's room is dark too, so graphics and footage blend with a soft fade instead of a hard divider.
- **Two-level captions:** a small white line builds word by word (about 42 px), then the key phrase lands below it in large light blue extra-bold with a glow (about 105 px, mostly capitals). One big phrase per sentence.
- **Every noun gets a picture:** thin white line icons with blue fill appear on the word.
- **Ideas shown as simple meters:** a budget bar fills until it overflows; one large block splits into equal small tiles; a selector highlights its first and last values.
- **Big numbers:** condensed, about 230 px tall, white, with the unit in blue.
- **Dark glass cards:** translucent navy, thin light border, rounded. Checklist rows add one at a time with a blue tick.

**Hook (first 3 s):** starts on the first word with a relatable need, not a product. First icon by about 0.2 s, big blue phrase at about 1.8 s, second icon at about 2 s, then the problem from about 2.8 s. The product is named only at about 20 s.

**Rhythm:** a layout change every 2 to 8 s (about 4 s on average), with something new inside each layout about every second. All layout changes are hard cuts; elements fade and rise in about 0.2 s.

**Layouts, in rotation:** speaker in the lower half with graphics above; closer speaker with captions on the chest over a dark fade; full graphic with voice only.

**Structure:** need, problem, smart way, solution, features with numbers, best part as a checklist, proof of reach, back to the opening example, one reminder, comment keyword.

**Sound:** short bright chimes seem to sit on ticks and reveals (about 25, 32, 35, 45 and 46 s). Judged from the spectrum, not by ear.

**Weak points to avoid:** the full-graphic scenes open almost empty for about half a second; some icons and captions sit too close to the top edge.

**Use in our videos:** two-level captions, line icons, meters, dark glass cards, big numbers and the need-first hook, placed above the hair with the speaker full screen. Numbers only when the user says them. Full-graphic scenes only if the user approves them in the storyboard. Skip the dark fade behind captions.

## Reference E (emotional milestone reel)
A different kind of video: real event footage with story text and film-style audio, and nobody talking to camera. Use it for achievements, results days, convocations, festivals and personal stories. Do not use it for teaching reels.
Length 23 s. Loudness -14.1 LUFS, peak -0.6 dBFS.

**What makes it work**
- **One fixed line for the whole video:** a small black rounded banner (about 850 px wide, y about 345 to 415) that contrasts a long effort with a short moment. Anyone who joins late still understands the story.
- **Double exposure:** from about 1.7 to 11.6 s two clips play on top of each other, the big moment behind and the personal one (friends, family) in front. The clean single shot returns when the message turns hopeful, so the change itself feels like a release.
- **Handwritten subtitles:** thin white script, about 60 to 95 px, near the middle of the screen, one short phrase for 1 to 2 s.
- **Three-font payoff:** key word in heavy red capitals (about 67 px tall), next word in wide white lowercase, last words in script, stacked with a slight overlap, each arriving with the audio.
- **Silence of text:** after the payoff at about 15 s there are no more subtitles. The footage and music carry the last 7 s, then a short fade to black.

**Hook (first 3 s):** the banner is there from the first frame, and the person's name builds word by word in heavy white capitals within about 0.5 s.

**Sound:** quiet live event sound, a hard stop at about 1.9 s, then dialogue over a low bed, a build-up and a change to full music at about 14.4 s. Judged from the spectrum, not by ear.

**Weak points to avoid:** thin script is hard to read on bright or busy areas; the longest subtitle nearly touches the right edge; double exposure hides faces if held too long; people crossing the camera distract.

**Use in our videos:** the fixed contrast banner, double exposure, script subtitles with a thin navy outline, the three-font payoff in blue instead of red, and the quiet ending. Needs at least two of the user's own clips. This style depends on music, so ask first. Never use film dialogue or commercial songs: use the user's own voice, their event sound, or audio they add in Instagram.

## Reference F (typed dialogue over an event clip)

Landscape stage clip, one emotional spoken audio, and the spoken line typed on screen in sync. No banner, no box, no other graphics.

- **Main text:** rounded art-deco sans (closest free font: Righteous), white, one short line at a time, centred just above the people.
- **One accent line:** hand-drawn capitals (Boogaloo) in yellow `#FCD100`.
- **Payoff in three steps:** a very large yellow word at the left (Righteous), then a white line lower and further right, then a white script line (Molle italic) lower still. The three form a staircase and stay together.
- **Motion:** letters type on, about 15 letters a second, starting with the spoken line; hold; fade out in about 0.2 s. The payoff words appear at once, each on its spoken word.
- **Ending:** no text for the last 1 to 1.5 s.
- **Our changes:** thin navy outline so white text stays readable on bright screens; correct spelling; text never on faces.
