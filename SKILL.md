---
name: rixclips
description: Misunderstood-genius 3D toon story shorts, director engine, outfits, props, lighting and camera shots. Commands start/topics/script. Voice and theme only, no code SFX.
---

# RICKSCLIP SKILL — Toon Story Shorts 3D (Alfaaz updated 2026-12-17)

Complete standalone skill: workflow + idea-finding + script formula + style bible + shot grammar + critique.
Audio rule: voice + theme only, NO code SFX. Original stories only.

---
## FILE: SKILL.md

---
name: toon-story-shorts-3d
description: Make 60-second vertical 9:16 story shorts in the "ink-bean 3D toon" style (white round-headed stick-limbed cartoon characters inside bright, richly lit 3D worlds, word-by-word captions, counterintuitive-history hook-and-twist narration). Commands - "start", "topics", "script", then upload a voiceover (or say "no voiceover") to get the finished MP4 built with Three.js.
---

# Toon Story Shorts 3D

Recreates, 1:1 in look and pacing, three reference shorts ("Why Perfect Railroads Don't Work", "The Job Nobody
Wants in Japan", "The Ancient Jar That Warned an Empire") for **new topics**. One video per request, never a mash-up.

Read these before working (they are the style bible; this file is the workflow):

| File | When |
|---|---|
| `references/style-bible.md` | before designing any scene: characters, lighting, sets, camera, captions, sound |
| `references/script-formula.md` | before "topics" and "script" |
| `references/shot-grammar.md` | before writing the shot list / episode.js |
| `references/engine-api.md` | before writing episode.js |
| `references/critique.md` | at every review pass |
| `assets/ref_*.jpg` | reference contact sheets (2 fps) — open them during critique for side-by-side comparison |

## One-time setup (run on "start")

```bash
SK=<this skill dir>; W=/home/claude/toon; mkdir -p $W && cp -r $SK/engine $W/ && cd $W/engine
npm i three@0.170 --silent
pip install --break-system-packages -q faster-whisper scipy piper-tts
fc-list | grep -qi montserrat || echo "WARN: install Montserrat (captions + signs use weight 800/900)"
node render.mjs examples/demo episode.js /tmp/check.jpg --stills 40   # smoke test: must write /tmp/check_f40.jpg
```
Headless Chrome (google-chrome or Playwright chromium) renders WebGL through SwiftShader: ~0.9–1.3 s per
1080×1920 frame, so a 60 s video takes ~25–35 min. Tell the user the expected wait before a full render.

## Commands

### "start"
Run setup silently, then reply in 3–4 lines: what the channel style is, the command list
(`topics` → pick one → `script` → upload voiceover **or** say `no voiceover`), and that one video is made per request.

### "topics"
Generate **10** topics following `references/script-formula.md` → *Topic engine*. Each topic: title in the reference
title pattern, the one-line hook (the actual first sentence of the video), the twist in ≤12 words, the main set
(era/place), and the cast (2–4 characters). Number them 1–10. No duplicates of the three reference stories.

### "script" (after the user picks a topic)
Produce, in this order:
1. **Voiceover script** — 215–235 words (≈60–64 s at 210–225 wpm), plain text ready to record, following the
   7-beat formula exactly. Mark nothing inside it (no stage directions) so it can be pasted into a recorder/TTS.
2. **Beat sheet** — the 7 beats with approximate timestamps.
3. **Shot list** — 24–32 shots: `#, approx time, VO words covered, set, camera move, characters + expression/action,
   key prop/sign text, transition` (no SFX cue: theme-only audio). Follow `references/shot-grammar.md`.
4. **Cast sheet** — every character's fixed look (outfit colour, hat, hair, extras). It never changes mid-video.
Save the voiceover text to `$W/episodes/<slug>/script.txt` (slug = kebab-case title) and the shot list next to it.
5. One line: "Upload your voiceover, or say **no voiceover** and I'll narrate it with a synthetic voice."

If the user already said they have no voiceover, still deliver 1–4 (the script becomes the TTS narration).

### Voiceover uploaded → final video
```bash
EP=$W/episodes/<slug>; mkdir -p $EP && cp <upload> $EP/voice_in.<ext>
python3 $W/engine/align.py $EP/voice_in.<ext> $EP --script $EP/script.txt   # words.json, captions.json, vo.wav
```
Then: re-time the shot list to `words.json` (shot boundaries on phrase starts, see shot-grammar), write
`$EP/episode.js` and `$EP/cues.json`, run the **critique loop**, then `bash $W/engine/build.sh $EP --mood <mood>` →
`$EP/final.mp4`. Video duration = last word end + 0.3 s.

### "no voiceover" → final video
```bash
python3 $W/engine/tts.py $EP/script.txt $EP/voice_in.wav        # Piper en_US-ryan-high, ~215 wpm
python3 $W/engine/align.py $EP/voice_in.wav $EP --script $EP/script.txt
```
then exactly as above. Tell the user in one line that the narration is synthetic and they can swap in a real
recording later (only align + build need re-running).

Deliver `final.mp4` with SendUserFile plus one line of context. Never deliver an unreviewed render.

## Critique loop (mandatory, see references/critique.md)
1. **Stills pass**: `node render.mjs $EP episode.js $EP/review/s.jpg --stills <mid-frame of every shot>,<3 transition frames>`
   → tile them (`ffmpeg ... tile=8x4`) and open next to `assets/ref_*.jpg`. Score every checklist item; fix and
   re-render stills until every item passes (normally 2–3 rounds).
2. **Motion pass**: render a 6–8 s excerpt containing a dissolve and the angriest acting moment
   (`--from/--to`), view a 15 fps contact strip, fix pacing/easing/expression timing.
3. **Full build**, then the **final QA**: 2 fps contact sheet vs reference sheet, sync check (caption vs word ≤1
   frame, shot changes within ±3 frames of phrase starts), loudness −14 ±1 LUFS, no silence > 0.15 s at −50 dB,
   1080×1920, 30 fps, H.264 + AAC. Report anything that still deviates.

## Non-negotiables (the things that make it look like the references)
- Characters: big white sphere head with flat drawn face, small bean body in a saturated outfit colour, thin black
  stick limbs, black ink outline on everything; oversized era-defining hat. See style-bible §2.
- World: real 3D depth, rich painterly textures, golden key light + blue sky fill, soft shadows, bloom, haze,
  vignette. Never flat 2D backgrounds, never grey untextured boxes in frame.
- Camera never still. Every shot pushes, arcs, cranes or flies. Shots change every 1.5–3 s; dissolves of 6 frames.
- Captions: 1–3 words, white Montserrat 800, thin dark outline + soft shadow, centred at 70.5 % height, exactly on
  the spoken word. Nothing else on screen as overlay text (signs live *inside* the 3D world).
- Narration starts at frame 0, no intro/title/logo, no outro/CTA; the last line is the punchline and the video ends
  ~0.3 s after it.
- Visualise the noun being spoken *as it is spoken* (literal, often comic).
- One topic → one video, 58–66 s.


## Alfaaz adaptations (installed 2026-12-17 — these override anything above)
- **THEME-ONLY AUDIO (hard rule, 2026-12-16): NO code-generated SFX ever.** No whoosh/thud/
  sparkle/tick/foley cues. Audio = voice + theme music bed only, theme ducked under voice.
  The mixer in this skill has been patched to ignore all SFX cues; do not re-enable them,
  do not write cues.json/sfx lists expecting sound. Wordless styles = theme music only.
- **Existing local setup — do NOT reinstall:** Kokoro + Whisper already installed via
  faceless-shorts (`~/workspace/custom-skills/faceless-shorts/scripts/py` venv). Capture
  browser: prefix commands with
  `CHROME=$HOME/workspace/.playwright-browsers/chromium_headless_shell-1193/chrome-linux/headless_shell`
  (bundled /opt/meta-chromium will not start here). 3D styles on this VM may need
  `SOFTWARE_GL=1` and render slowly — QA with a contact sheet first, render in background.
  Ignore any pip/npm/playwright install lines above unless a dependency is truly missing;
  then ask Alfaaz first. Never auto-upload/post; publishing needs his explicit confirmation.

## Update 2026-12-17 — from g russ "Opus 5.5 + Creatorize RicksClips" guide (17:27, watched/analysed)
Technique only; we do NOT use/pay Creatorize, do NOT copy RicksClips scripts/transcripts
word-for-word, and Alfaaz's theme-only rule overrides its auto-SFX sound design.
Chapters: 0:00 intro · 1:25 Berserk supervisor mode · 2:57 scriptwriting/research ·
6:02 voiceover · 7:34 build project · 9:23 refine · 11:44 review · 12:57 quality ·
14:28 scalability · 16:11 plans/results.

### Scripting upgrade (apply in topics/script)
- Formula = "misunderstood genius": hero does something apparently stupid/doomed →
  others mock → nothing happens/clue → reality proves hero right → real mechanism
  explains reversal → final line corrects the viewer too (viewer sided with skeptics).
- Research first: pick a REAL historical event with big real-world/economic effect;
  fact-check online (never training data alone); numbers must be sourced in script.
- Generate THREE script variants, run a verification + tonality/consistency pass,
  then pick the strongest. Hook = weird action in sentence one; payoff + mechanism
  near the end; last line short, argument-provoking, loops to hook.
- Length: 60s default; up to ~80-90s allowed if story/retention justify (do not pad).
  Cut ALL dead air/gaps from voiceover for snappy pacing (their 1:24 → 1:02 example).

### Voice options (ask once, default ours)
1. Our local Kokoro voice (free, default). 2. User's own voiceover upload.
3. Google AI Studio Gemini TTS (free; guide used English, masculine, medium pitch,
   "Puck" voice) — user generates + uploads, we sync by word timings.

### Berserk-style supervisor passes (our version, mandatory before delivery)
Pass 0 Direction: write creative direction (look, cast, sets, camera language) BEFORE build.
Pass 1 Build: scenes/shots/characters/places synced to word timings; shot every ~2.5s,
  camera always moving, one-word captions clear of faces.
Pass 2 Frame inspection: contact sheet + key frames; list inconsistencies (signs cut
  off at frame edge, character scale, caption over face, prop continuity, number
  readings like 1847 vs 1,847) and fix minor ones first.
Pass 3 Camera angles: vary/rebuild weak camera paths; depth, fog, DOF/background blur.
Pass 4 Environment overhaul: props, set dressing, floating dust particles, lighting
  changes between scenes/characters, facial expressions readable at phone size.
Pass 5 Post + shading: grade, shading, theme-music mix ducked under voice (NO SFX),
  final QA sheet, cover, title/caption/hashtags. Never upload without confirmation.
Expect long renders (guide: ~42 min first version, +~1h refinement in Creatorize);
tell Alfaaz expected wait before full render; preview/QA stills first.

---
## FILE: references/script-formula.md

# Script formula (from the three reference narrations)

Measured: 218–235 words, 61–65 s, 200–225 wpm, first word at 0.00 s, no greeting, no CTA, no "subscribe".

## Topic engine
The niche: **a true, counterintuitive story where something that looks stupid/crazy turns out to be genius
(or something that looks kind is secretly cruel)**, rooted in history, engineering, science or a culture's
economics. The viewer learns the hidden "why" behind a real thing.

Reference trio (do not reuse):
- Railroad expansion gaps (young engineer mocked → "perfect" rival track buckles in summer heat).
- Japan's *oidashi-beya* "career development rooms" (paid to do nothing → designed to make you quit).
- Zhang Heng's seismoscope (court laughs at the jar → it detected a distant earthquake).

Good topic sources: engineering safety details (expansion joints, fuses, crumple zones, spillways), ancient
inventions dismissed in their time, strange laws/workplace customs, survival/medical discoveries, military
deceptions, economic paradoxes, nature-inspired designs. Check every topic is true; keep numbers real.

Title patterns: "Why Perfect X Don't Work" · "The Job Nobody Wants in <Country>" · "The Ancient <Object> That
Warned/Saved/Fooled an Empire" · "The <Person> Everyone Laughed At" · "Why <Everyday thing> Has <Weird feature>".

Each topic card: `Title — Hook sentence — Twist (≤12 words) — Main set/era — Cast`.

## The 7 beats (≈ timings for a 62 s read)
1. **Cold-open hook (0–4 s, 1–2 sentences).** State the strange act or paradox as fact, concrete, with a number
   or vivid object. Patterns: "He [did odd thing] [every N units]." / "It's impossible to X in Y, but Z found
   something way worse." / "He [did odd thing] and told [authority], if this ever happens, run."
2. **"You see," context (4–12 s).** Stakes and rivalry in one breath: who, where, what's at stake, often a race or
   prize ("whoever finishes first gets the whole country's business").
3. **Conflict & ridicule (12–25 s).** Authority/peers mock the protagonist; include ONE short quoted line of
   dialogue from the antagonist ("You're wrecking my railroad." / "Hey, it's the toy guy."). Protagonist
   refuses to back down ("but he won't close a single one").
4. **The other side wins (25–35 s).** The "sensible" choice succeeds; public opinion turns; a nickname or
   newspaper mocks the hero. Use "Meanwhile," or "Now they laughed even harder."
5. **Shift (35–48 s).** "Then [summer comes / one night / one Monday], and something weird happens." Escalate
   with a ticking progression (May → July; one ball → another → all eight; months → three years).
6. **Collapse/turn (48–55 s).** The opposite outcome lands on the doubters — shown, not explained yet.
7. **Reveal + punchline (55–64 s).** One plain-words explanation of the hidden mechanism (physics/law/design),
   then a final line that reframes everything and ENDS the video ("…right as a train rolls onto it." /
   "…because nobody can do nothing forever." / "…was right underneath them."). Optional alternative: put the
   explanation before the collapse and end on the collapse image (Railroad).

## Sentence-level rules
- Present tense for immediacy (Railroad, Japan) or simple past (Jar); second person "Imagine your boss…" works
  for social topics. Pick one and keep it.
- Short words, short clauses, fragments for rhythm ("Rail touching rail."). Average 9–12 words per sentence.
- Concrete numbers and objects in nearly every sentence (39 feet, a coin, a sheet of paper, eight dragons, six
  o'clock, three years, family photos).
- Pivots: "You see," · "But" · "Meanwhile," · "Then," · "Still," · "So," · "The next morning,".
- Humour from understatement and callbacks ("See? Even your gaps know you were wrong.").
- Every sentence must be *drawable*: a concrete visual for each noun phrase. Avoid abstract statistics.
- No hedging ("some say"), no moralising wrap-up, no question to the audience at the end.
- 215–235 words. Read it aloud at 215 wpm → 60–65 s.

## Misunderstood-genius formula (added 2026-12-17)
Weird/doomed action → public mockery → nothing happens → clue → payoff →
science/mechanism explanation → short final line that corrects the viewer and
provokes comments. Real researched event, sourced numbers, 3 variants + fact-check
+ tonality pass before choosing. Original writing only — never lift a reference
transcript's wording.

## Transcript analysis 2026-12-17 (4 RicksClips transcripts from Alfaaz)
Pattern confirmed across spike-steering-wheel, fake-tree, prison-tunnel, 82-holes:
- **Hook (0-3s):** absurd action + impossible result in one breath. No intro, no name.
- **"You see,"** pivot at ~3-7s into setup; present tense, second person sprinkled.
- **Failed normal solutions first** (seatbelts, brakes / patrol, sniper test) — proves
  the weird solution is necessary; skeptics voice the viewer's objection in dialogue
  ("Are you insane?" / "grating cheese?" / "first guy to break back in").
- **Escalation with numbers:** 20 years zero → 1, 2, 30 days; 20 rounds; 82 holes/arrows.
  Specific numbers = credibility + visual counters on screen.
- **Delayed reveal ~65-75%:** "You see, that tree was never wood" / guards' scheme /
  risk-compensation mechanism. Mechanism explained in plain words, one breath.
- **Ending:** concrete visual punchline, no moral lecture (seat pushed all the way back;
  watching ladders before every attack; cash in lunch boxes; not a single one misses).
  Last line loops to hook image and invites argument.
- **Pacing:** ~150-170 words / 60s in these (slower than 210wpm); short sentences,
  dialogue beats, cut on words, new picture every line.
- Topics: real mechanism/history (risk compensation, WWI observation tree, prison
  corruption scheme, rocket-arrow cart) retold as one man's weird action.
Write ORIGINAL scripts in this structure; never reuse transcript wording/stories.

## How to FIND new ideas (added 2026-12-17, Alfaaz asked)
Mine these sources: history oddities, military tricks/deceptions, prison & heist
schemes, psychology mechanisms (risk compensation etc.), engineering loopholes/
safety details, strange laws & workplace customs, economic paradoxes, ancient
inventions mocked in their time, "why X exists / why X has weird feature" origins.
Every candidate must pass ALL 6 tests or it is rejected:
1. Real story/mechanism, fact-checkable online, numbers real.
2. One man/woman does something that looks stupid/doomed.
3. Hidden mechanism explainable in ONE breath at the reveal.
4. Skeptics built in (crowd/commander/rival mock him; viewer sides with them).
5. A specific number that can count on screen (82, 20 years, $5.83→16c).
6. Hook is ONE drawable picture + ending invites argument/comments.
Workflow: research → 10 topic cards (Title — Hook — Twist ≤12 words — Set/era —
Cast) → Alfaaz picks → 3 script variants → fact-check + tonality pass → best script.
Never reuse reference stories/wording (railroad, Japan job, jar, spike, fake tree,
prison tunnel, 82 holes are taken).

---
## FILE: references/style-bible.md

# Style bible — measured from the three references

All three: 1080×1920, 30 fps, H.264, AAC 44.1 kHz, 61–65 s, integrated loudness ≈ −14 LUFS, voice from 0.00 s.

## 1. Overall look
A *2.5D cartoon-in-3D* look: hand-drawn-feeling characters (flat faces, ink outlines) living inside fully
modelled, lit, textured 3D sets. Think stylised game cinematic: saturated, high-key, warm, deep perspective,
lots of set dressing. Two lighting "looks" exist and an episode uses one:

| look | reference | materials | lighting | palette |
|---|---|---|---|---|
| `paint` (default) | Railroad, Jar | soft PBR, painterly canvas textures, little/no outline on sets | golden sun key, blue sky fill, soft shadows, bloom on fire/lamps/sun, atmospheric haze | warm oranges/reds vs cobalt blue sky; royal reds/golds vs stone grey; sunset pinks; moonlit indigo |
| `cel` | Japan office | flat 3-step toon shading, ink outlines on **everything** (desks, doors, walls) | even, bright, bluish fill; yellow sun-patch on walls; one warm lamp in blue night | electric cobalt floor, pale blue/white office, mint-green brick room, yellow accents, red alarm details |

Grade: saturation +10–15 %, slight warm lift, vignette ~0.25–0.3, bloom 0.2–0.4. Blacks are inky
blue-black, never crushed grey. Depth of field: backgrounds softly blurred in close-ups (fake with fog/haze or
foreground objects out of focus; foreground props often pass very close to camera, large and blurred).

## 2. Characters ("ink-beans")
Proportions (character height ≈ 2.9 head diameters):
- **Head**: large sphere, diameter ≈ 1.6× body width, off-white `#f6f3ec`, gently shaded but reads as white even
  in shade; thick black ink outline (~3–4 px at 1080 w in mid-shot).
- **Face** (flat, drawn, black ink): eyes = small vertical oval dots, set wide, at head centre; thick short brow
  strokes; small mouth well below the eyes. Expression vocabulary (engine `EXPR`):
  neutral, smile, happy (closed ^ ^ eyes + open mouth), grin (closed eyes + white teeth grid — the boss's signature
  fake smile), smug/skeptic (lidded eyes, one raised brow), angry/stern (slanted brows), furious (whole head purple
  + teeth grid + white steam puffs from both sides), shocked (big white ring eyes with pupils + O mouth),
  worried/nervous (ring eyes, worried brows, wavy mouth or teeth, light-blue sweat drop), bored/sleepy, laugh.
  Extras: mustache (emperor, old boss), round glasses, blush.
- **Hair**: dark brown/black bowl cap or side tufts (grey for older men), drawn as a solid 3D cap with outline.
- **Hat** = role/era signifier, oversized: striped newsboy cap (young worker), bowler (boss/businessman),
  top hat (tycoon), conductor cap, official/scholar flat-board hat, crown, soldier helmet with red plume.
- **Body**: small capsule/bean, saturated single outfit colour, with 1–3 details: tie, collar, gold buttons,
  lanyard ID card, sash/belt, robe cross-collar.
- **Limbs**: thin black sticks (no hands drawn beyond a tiny round end), legs straight and thin with small black
  shoes. Arms bend at one elbow.
- **Acting**: constant subtle idle (breathing bob, head sway). Big readable poses: hands on hips, pointing,
  arms raised, shrug, hand on chin, holding a prop (newspaper, phone, gift box, goblet). Expression swaps exactly on
  the emotional word ("his face goes **purple**"). Mouths flap only when a character's quoted line is spoken;
  during narration they react silently. Crowds laugh in unison (closed eyes, open mouths, bouncing).
- **Cast design**: protagonist in teal/sky-blue; antagonist/boss in mustard, navy or royal purple; extras in mixed
  saturated colours (purple, yellow, green, red). Each character's look is fixed for the whole video.

## 3. Sets & props
- Real 3D sets with depth and lots of dressing: canyon walls with banded rock strata, gravel ballast, wooden ties,
  steel trestle bridges, Victorian station with glass roof; open-plan office with ceiling tiles, desks, name
  plates, cork boards, cat figurine, filing cabinets; throne hall with stained glass, red/gold throne, banners,
  braziers, patterned carpets; castle gate, market, hill at sunset, moonlit fields.
- **In-world text carries information**: banners ("FIRST LINE IN GETS IT ALL!"), newspaper headline
  ("THE CLICKETY CLACK LINE!"), door sign ("CAREER DEVELOPMENT ROOM"), a big red "FIRE EMPLOYEE" button,
  wall calendar ("NOV FRI 18"), clocks, a phone inbox screen ("Inbox (0) No new mail"), thermometer, name plate
  "KEN". Text is bold, few words, readable in 1 s.
- **Hero prop** per story, modelled carefully and shown in close-up/cutaway (bronze jar with 8 gold dragons and
  frogs; rails and expansion gaps; the red button). Cutaway/x-ray views explain mechanisms (inside of the jar:
  pendulum + rods; earth layers with the quake below the city).
- Time-of-day signals story beats: bright day (setup) → sunset (exile/turning point) → blue moonlit night
  (crisis) → warm morning/hazy aftermath (reveal).

## 4. Camera
- Lens feels 30–45° vfov for character shots, 50–60° for travel/fly shots. Camera height usually chest/eye of
  characters or low (looking up at the boss/emperor = power).
- **Never static**: every shot has a move — slow push-in (most common), lateral dolly, arc around a character,
  crane up to a wide reveal, crane down into a close-up, fast fly-through along tracks/over a crowd, tilt from
  prop to face. Subtle handheld drift always on.
- Shot types used: extreme close-up on a face for the punch word; medium two-shot for dialogue; low-angle hero;
  huge wide establishing for scale (army, canyon, building façade at night); insert close-ups of props;
  POV/screen shots (phone UI full frame); cutaway/cross-section.
- Foreground framing: things pass very close to lens (rails, desks, people's heads in silhouette) for depth.

## 5. Editing & rhythm
- New visual idea every 1.5–3 s (Railroad/Jar avg 2.4–2.8 s per shot incl. moves; Japan ≈ 2 s).
- Transitions: soft cross-dissolve 6–8 frames (0.2–0.27 s) *while both shots keep moving* — the dominant
  transition. Fast whip/fly moves with motion blur link locations. Hard cuts are rare (punchlines).
- Shot boundaries land on phrase starts (the first word of the next caption chunk), never mid-word.

## 6. Captions
- 1–3 words per chunk (≤15 characters), exact spoken words incl. punctuation, sentence case.
- Font: Montserrat ExtraBold (800), ~68 px at 1080 w, white `#fff`, thin dark outline (~7 px) + soft drop shadow.
- Centred horizontally, vertical centre at 70.5 % of height (y ≈ 1354 px). No colour highlights, no emoji, no
  background box. Tiny pop (6 % scale over 3 frames) on each new chunk.

## 7. Sound
- Voice: one energetic male narrator, close-mic, ~200–225 wpm, pauses ≤0.5 s. Character lines are delivered by
  the same narrator with a slight voice change.
- Bed: a quiet playful underscore runs the whole video (no digital silence anywhere), ducked under the voice.
- SFX: whooshes on fly moves, steam hiss on anger, pops on expression swaps/appear, thuds, crowd laugh hits,
  rumble/crash at the disaster, ticks for clocks. SFX sit ~12 dB under the voice.

## WhatsApp reference analysis (2026-12-17, 59s Creatorize RicksClips breakdown)
5 steps, technique only (original implementation, no Creatorize):
1. **Face kit:** two black oval eyes, small mouth, short brows, NO nose; same face on
   everyone — hat/outfit tells characters apart.
2. **Measured in heads:** proportions in head units; limbs ~6% of a head wide;
   hands = balls of ink, no fingers.
3. **The snap:** every frame a new pose; most of a move in first 4-5 frames
   (fast ease-out); when a character stops, DEAD STILL (no idle drift).
4. **Camera never rests:** still in only ~4.5% of frames; push-in, orbit, whip that
   stops in one frame; CUT ON THE WORD.
5. **Finish:** 9 post effects per frame (fog, depth of field, bloom + grade/vignette/
   grain etc.) — apply as our post pass, theme-only audio still applies.
Marketing claims to ignore: "60 seconds" (real builds take ~1h+), 154K subs/25M views
pitch, "train your own style won't look like this" lock-in.

---
## FILE: references/shot-grammar.md

# Shot grammar — turning words.json into a shot list

## Timing
- Target 24–32 shots per minute. Each shot 1.5–3.0 s; dialogue/punch shots may be 1.2 s; scale reveals up to 4 s.
- A shot starts on the **start time of the first word of a caption chunk** (from captions.json) minus 0.1 s, so
  the 0.2 s dissolve (`xf`, default 0.2) is centred just before the word lands. Never start a shot mid-word.
- Shot 1 starts at 0.0 with the hero already mid-action (no establishing preamble). Last shot ends at
  last word end + 0.3 s = `duration`.
- Expression swaps, prop reveals and SFX cues are keyed to the exact word time (`words.json`).

## Visual mapping rules
1. **Literal noun = picture.** When the VO says "a ball in a dragon's mouth", the camera is on the dragon's mouth.
2. **Numbers become props**: tape measure/painted "39 FT" on a tie, calendar pages, a coin sliding into a gap,
   clocks jumping, counter of balls.
3. **Dialogue lines** = two-shot or close-up of the speaker, mouth flapping (`talk:true`), listener reacting.
4. **Ridicule** = crowd/court laughing shot, camera low and slightly tilted, bounce animation.
5. **Scale/stakes** = wide establishing fly-over (canyon, army, skyline) with motion blur (`blur: 3`).
6. **Passage of time** = time-of-day change, calendar flip, sun arc, seasonal colour shift.
7. **Mechanism reveal** = cutaway/x-ray or slow-motion macro of the hero prop; camera orbits it.
8. **Punchline** = either a tight face close-up with the strongest expression, or the disaster image (fast push,
   shake 0.03–0.06), then end.

## Camera move menu (pick one per shot; vary consecutive shots)
| move | use | engine sketch |
|---|---|---|
| slow push-in | default, emotional beats | `from` 4.5 m → `to` 3 m, fov 40→34, `ease.out` |
| arc | dialogue, reveal of a second character | pos rotates 15–35° around subject |
| crane up reveal | scale, endings | y 1.5→8, look rises, fov 45→55 |
| crane down / drop-in | arrive at a new place | y 8→1.8, `ease.out` |
| fly-through | travel between sets, speed, transitions | 20–50 m travel, fov 55–60, `blur: 3`, SFX whoosh |
| tilt prop→face | cause→reaction | look target lerps prop → head |
| dutch hit | shock, anger | roll 0→6°, shake 0.03 |

Easing: `ease.out` for arrivals, `ease.inOut` for drifts, `ease.in` into a whip. Moves never stop dead inside a
shot; the camera is still moving when the dissolve starts.

## Shot list line format
`#07 | 14.2–16.4 | "his face goes purple." | canyon track | low push-in + dutch 4° | Boss: angry→furious@15.6
(steam), Kid: skeptic | — | dissolve | steam@15.6`

## cues.json conventions
- `whoosh` at the start of every fly-through / fast move (t = shot start − 0.1).
- `swish` on quick arcs and whip tilts; `pop` on expression swaps and props appearing.
- `steam` when a face turns purple; `laugh_hit` on crowd laughter; `tick` on clocks (one per 0.5 s, max 4).
- `rumble` 1–2 s before a disaster, `crash`/`thud` on impact. Keep 10–20 cues per video; fewer is better than
  cluttered.

---
## FILE: references/critique.md

# Critique checklist — compare against assets/ref_*.jpg every pass

Score each item PASS / FIX. Fix every FIX before moving to the next stage. Write the scores in your notes, not to
the user; tell the user only what still deviates at the end.

## A. Stills pass (mid-frame of every shot + 3 dissolve frames)
1. **Head** reads white (not grey) in every shot; outline continuous; face centred on the camera-facing side.
2. **Proportions**: head ≈ 1.6× body width; limbs thin black; shoes visible on full-body shots.
3. **Expression matches the word** under the caption in that frame (purple on "purple", wide eyes on fear).
4. **Cast consistency**: same outfit/hat/hair for each character in every shot.
5. **Set richness**: no empty grey planes or untextured boxes in frame; at least 3 depth layers (fg / subject / bg).
6. **Lighting**: warm key + cool fill, soft shadows visible under characters, highlights not clipped to white
   areas larger than the sun/lamps; night shots are indigo-blue with warm practical lights.
7. **Composition**: subject between 25 % and 62 % of frame height; faces never behind the caption band
   (y 64–77 %); horizon not dead-centre unless symmetrical hero shot.
8. **Caption** present, 1–3 words, right font/size/position, readable on every background.
9. **In-world text** spelled correctly, readable, ≤5 words.
10. **Side-by-side with ref sheet**: saturation, contrast and warmth comparable; if ours looks flatter → raise
    `saturation`, hemi/sun intensity or exposure; if washed → lower `exposure`/fog.

## B. Motion pass (6–8 s excerpt, 15 fps strip)
11. Camera moves in every shot; no dead holds; no jitter/popping between frames.
12. Dissolve 6 frames, both shots moving; no black or white flash frames.
13. Expression and action changes land within ±2 frames of the word.
14. Walk cycles don't slide badly (feet speed ≈ root speed) or are framed above the feet.
15. Fly-throughs have motion blur and a whoosh cue.

## C. Final QA (after build.sh)
16. `ffprobe`: 1080×1920, 30 fps, H.264 yuv420p, AAC; duration = last word + 0.3 s (±0.1).
17. Caption start vs word start ≤ 1 frame (compare captions.json to words.json).
18. Shot boundaries within ±3 frames of phrase starts.
19. Loudness: `ebur128` I = −14 ± 1 LUFS; `silencedetect=n=-50dB:d=0.15` finds nothing except possibly the last
    0.3 s.
20. 2 fps contact sheet next to the reference sheet: the two should look like the same channel.
21. Story check: hook in first 4 s visible *and* audible; twist explained visually; video ends on the punchline.

Common fixes: grey heads → raise head `emissiveIntensity` or hemi light; muddy darks → texture colour × material
colour multiplied (use white material colour with a map); empty frames → add set dressing in the fg/bg; static
feel → longer move distance or add arc; captions over faces → raise camera/subject.

## Supervisor critique additions (2026-12-17)
Check: signs/text cut off at frame edges; character scale consistency; captions
never over faces; facial expressions readable; depth/fog/DOF; dust particles;
lighting change per scene; prop continuity; spoken numbers read naturally;
dead air removed; theme ducked under voice; zero code SFX.
- Face kit exact? (oval eyes, small mouth, short brows, no nose, hat = identity)
- Limbs ~6% head width, ink-ball hands, no fingers?
- Snap timing: move mostly in 4-5 frames, then dead still?
- Camera moving ~95% of frames; whip stops in 1 frame; cuts on words?
- Finish pass: fog + DOF + bloom + grade on every frame?

---
## FILE: references/engine-api.md

# Engine API (engine/)

```
engine/
  stage.html        page that hosts the episode (import map → node_modules/three)
  render.mjs        node render.mjs <epDir> episode.js <out.mp4|out.jpg> [--from F --to F] [--stills a,b,c] [--step N]
  build.sh          bash build.sh <epDir> [--mood curious|tense|warm|epic] [--music bed.mp3]  → final.mp4
  align.py          voice → words.json, captions.json, vo.wav
  tts.py            script.txt → narration wav (Piper, no-voiceover mode)
  audio.py          vo + synthesized bed + cues.json SFX → mix.wav (−14 LUFS, ducked bed)
  lib/core.js       Engine, shots/dissolves, motion blur, post (bloom, grade, vignette), captions, camMove, track, ease
  lib/characters.js makeCharacter, EXPR, ARM presets, outline(), std()
  lib/props.js      sky, lights, ground, tex.*, mat, box/cyl/ball/prop, sign, label, puffs, sparks, dust, crowd, setLook
  examples/demo     canyon 'paint' look (3 shots, dissolves, purple-anger, fly-through)
  examples/office   'cel' look office
```

## Episode module (`<epDir>/episode.js`)
```js
import * as THREE from 'three';
import { camMove, makeCamera, ease, track } from '/lib/core.js';
import { makeCharacter, armL, armR } from '/lib/characters.js';
import { sky, lights, ground, tex, mat, box, cyl, sign, puffs, crowd } from '/lib/props.js';

export default {
  duration: 62.4,            // last word end + 0.3
  look: 'paint',             // or 'cel'
  exposure: 1.05, bloom: 0.35, vignette: 0.28, saturation: 1.12,
  shots: [ { start, end, xf: 0.2, blur: 1, build(ctx) { ...; return { scene, camera, actors: [chars], update(lt, u, gt) {} } } }, ... ]
};
```
- `build(ctx)` runs once, lazily. Share sets and characters with `ctx.get('key', () => create())` so a set is
  built once and reused by many shots (and characters keep one look).
- `actors` lists the characters visible in this shot; the engine hides other characters in the shared scene.
  Position/pose actors inside `update` every frame (shared objects are re-posed per shot).
- `update(lt, u, gt)`: `lt` seconds since shot start (negative during the incoming dissolve), `u` 0..1 progress
  (clamped −0.2..1.2), `gt` global time (use for idle cycles so motion is continuous across dissolves).
- `xf` = dissolve length into the *next* shot (default 0.2 s; 0 = hard cut). `blur` = motion-blur subframes
  (1 = off, 3 for fly-throughs; costs ×blur render time).
- Captions come from `<epDir>/captions.json` automatically; `captions:false` disables, `captionStyle:{size,y}`.

## Camera
```js
const cam = camMove({ from:{pos:[x,y,z], look:[x,y,z], fov:40, roll:0}, to:{...}, ease: ease.out, shake: 0 });
cam(camera, u, gt);   // in update
const f = track([[0,[0,1,5]],[1.2,[0,2,3]],[2,[1,2,2]]], ease.inOut); f(lt) // multi-key paths for any value
```
Units: metres. A character (scale 1) is ≈ 2.6 m to the head top (hat adds 0.2–0.6), eyes ≈ 2.1, body centre ≈ 1.2.
Close-up: camera ~1.6 m from the head at y≈2.1, fov 30–36. Full-body: 4.5–6 m, y 1.6–2.0.

## Characters
```js
const boss = makeCharacter({ outfit:0xd4a52f, hat:'bowler', hair:'side', hairColor:0x8b8b8b, buttons:true,
  tie:false, mustache:true, glasses:false, lanyard:false, accent:0xb3262d, scale:1 });
boss.root.position.set(x, groundY, z); boss.root.rotation.y = yaw;
boss.pose(gt, { expr:'furious', talk:true, steam:true, walk:0..1, walkRate:1,
  armL: armL('hip'), armR: armR('point'), look:[yaw,pitch], tilt:0, lean:0, hop:0 });
```
Hats: cap, bowler, tophat, conductor, helmet, official, crown, (none). Hair: bowl, side, bun, none.
Expressions: neutral smile happy grin smug angry furious shocked worried nervous sad bored sleepy laugh stern
skeptic dazed. Arm presets: rest point up wave hip hold shrug cheer chin fist (custom: `[pitch, elbow, side]`).
Attach a prop to a hand: `char.arms[1].b.add(prop)` positioned at `y = -0.3`.
Add new expressions by extending `EXPR` (eyes: dot wide closed lidded line; brows: flat up angry worry raise1;
mouth: line smile frown smirk wavy o talk open laugh teeth; flags: purple blush sweat).

## Props / sets
- `sky(scene,{top,horizon,bottom,clouds,sunDir,sunGlow,fog:{color,near,far}})` — gradient dome + cloud band.
- `lights(scene,{sun,sunI,dir,hemiSky,hemiGround,hemiI,area,target})` — shadowed sun + hemisphere fill;
  `area` = half-size of the shadow box (keep it tight around the action for crisp shadows).
- `pointGlow(scene,pos,color,intensity,dist)` — lamp with visible bulb (bloom catches it).
- `tex.noise|planks|bricks|tiles|checker|strata|gravel|carpet|clouds(...)` — procedural canvas textures; use
  `mat(0xffffff,{map})` so colours are not multiplied darker.
- `box/cyl/ball/prop(geo, material, {pos,rot,scale,ol})` — `ol` = outline thickness (auto in 'cel').
- `sign(['LINE 1','line 2'],{w,h,bg,fg,border})` — bold in-world signage; `label(text)` camera-facing text.
- `puffs` (smoke/steam), `sparks`, `dust` motes, `crowd({rows,cols,...})` with `.update(gt,{expr})`.
- Many repeated objects (rail ties, seats, soldiers): prefer `THREE.InstancedMesh` for speed.
- Screens/UI inserts (phone inbox, newspaper): draw on a canvas → `CanvasTexture` on a plane; fill the frame.

## Performance
SwiftShader ≈ 0.9–1.3 s/frame at 1080×1920 (more with `blur`). build.sh renders two halves in parallel.
Review with `--stills` (seconds) before the full render (~30 min for 60 s). Keep shadow map 2048, avoid >150k
triangles per shot, reuse geometries/materials.

---
## V2 ENGINE UPDATE (2026-12-17)
# RicksClip V2 Reference Analysis — 40 images, Drive folder REFERENC3
Inspected every image (4 contact sheets, centre crops). Screenshots of RicksClips-style shorts; technique only, original art.

## Face / expressions
White round/oval head, thick black outline, NO nose, two black oval/dot eyes (wide white-ring eyes for shock), short thick brows angled for emotion, small mouth (line/smile/teeth grin/O/wavy/frown), blush, sweat drop, purple anger tint, >_< squeezed eyes + teeth for pain/headache, half-lidded smug, closed-arc happy. Identity by hat+outfit colour, same face base. Expressions readable at thumbnail size; one emotion per shot, snap change.

## Outfits
Bean torso in single saturated colour (yellow clerk vest+ID badge+tie, blue police uniform+star+belt, red/orange tees, purple shirt, teal bowtie suit, black suit, royal red robe+crown, blue emperor robe, soldier olive+helmet, pirate stripes, swim yellow, traditional blue robe+sash). Stick arms/legs black, ink-ball hands, tiny shoes. Layering: vest/badge/tie/belt/sash signal job instantly.

## Hairstyles
Brown side-swept cap of hair, orange spiky fringe, black bowl, bald+side tufts (grandfather), grey bun (grandmother), long black, topknot+pin (emperor), moustache, beard stubble. Hair is a solid sculpted cap with strand lines, sits high, never covers eyes.

## Accessories
Police cap with star, cowboy/sheriff hat, straw sun hat, bowler+bowtie, crown, helmet (soldier/palace), beanie, cap, glasses (round), ID badge, watch, belt with gold buckle, bag/camera, phone, money/sign props. Oversized hat = silhouette ID.

## Lighting / colour / texture
Punchy saturated, warm highlights. Signature grades: golden sunset (peach/orange/pink sky, long shadows), purple-pink dusk, deep blue night with warm lamp pools + string bulbs, bright cyan day, teal-blue indoor night, warm amber interior. Soft glow/bloom on lamps/moon/signs, vignette, gradient skies, reflective water/pool/car paint, wood grain, stone brick, halftone dot texture in night sky, detailed signage typography. Backgrounds fully modelled 3D-ish sets, shallow depth blur foreground/background, characters sharp.

## Environments seen
Resort pool/palace cliff, bench street, shop counter, bedroom, coffin/funeral, yacht at dusk, red car road, board/chart room, living room night, police station, palace throne, sunrise hill cart, prison gates, castle wall, pirate ship deck+cannon, battlefield sandbags, car interior, suburban street+red car, pool night string lights, plaza night, Japanese prize hall/shop, road+big tree, betting hall, bar. Every scene: foreground prop, midground character, background architecture/sky.

## Camera
Vertical 9:16. Extreme close-up face, medium two-shot, wide establishing tiny character, top-down board, low-angle hero, over-shoulder counter, tracking car/road, foreground occlusion (wheel, cannon, bars). Cut on word, camera rarely still, push-in on emotion, whip to prop insert (scratchcard, sign, phone).

### Engine code engine/v2/engine.js
```js
// RicksClip V2 Engine — original canvas code-drawn, no dependencies.
// Modules: Character, FacialExpression, Hairstyle, Clothing, Accessories,
// Environment, Lighting, Camera, ScriptInterpreter. Theme-only audio rule applies upstream.
export const W=1080,H=1920;
const INK='#16141a';
function rr(g,x,y,w,h,r){g.beginPath();g.roundRect(x,y,w,h,r)}
function ell(g,x,y,rx,ry,c,ol=6){g.beginPath();g.ellipse(x,y,rx,ry,0,0,7);g.fillStyle=c;g.fill();if(ol){g.lineWidth=ol;g.strokeStyle=INK;g.stroke()}}
function line(g,x1,y1,x2,y2,w=10,c=INK){g.beginPath();g.moveTo(x1,y1);g.lineTo(x2,y2);g.lineWidth=w;g.lineCap='round';g.strokeStyle=c;g.stroke()}
function grad(g,stops,y0=0,y1=H){const gr=g.createLinearGradient(0,y0,0,y1);stops.forEach(s=>gr.addColorStop(s[0],s[1]));g.fillStyle=gr;g.fillRect(0,0,W,H)}
function shadow(g,x,y,rx){ell(g,x,y,rx,rx*0.18,'rgba(0,0,0,.28)',0)}

// ---------- FacialExpressionEngine ----------
export const EXPRESSIONS={
 happy:{brow:-18,eye:'arc',mouth:'open'},sad:{brow:24,eye:'dot',mouth:'frown'},angry:{brow:-38,eye:'dot',mouth:'frown',tint:'rgba(130,40,180,.35)'},
 surprised:{brow:-30,eye:'wide',mouth:'o'},confused:{brow:10,eye:'dot',mouth:'wavy',tilt:.08},scared:{brow:30,eye:'wide',mouth:'teeth',sweat:1},
 worried:{brow:26,eye:'wide',mouth:'wavy',sweat:1},nervous:{brow:22,eye:'dot',mouth:'teeth',sweat:1},laughing:{brow:-20,eye:'arc',mouth:'laugh',blush:1},
 crying:{brow:28,eye:'arcD',mouth:'open',tear:1},serious:{brow:-12,eye:'dot',mouth:'line'},suspicious:{brow:-8,eye:'lid',mouth:'smirk'},
 neutral:{brow:0,eye:'dot',mouth:'line'},smug:{brow:-14,eye:'lid',mouth:'smirk'},pain:{brow:-30,eye:'squeeze',mouth:'teeth'}};
export const VISEMES={closed:0,small:.25,open:.7,wide:1,round:.5,teeth:.35};
export function visemeFor(ch){if('mbp'.includes(ch))return'closed';if('aei'.includes(ch))return'wide';if('ou'.includes(ch))return'round';if('fvsz'.includes(ch))return'teeth';return'open'}
export function drawFace(g,x,y,r,expr='neutral',t=0,look=[0,0],talk=0){
 const e=EXPRESSIONS[expr]||EXPRESSIONS.neutral, blink=(t%3.2)>3.05;
 if(e.tint){g.fillStyle=e.tint;g.beginPath();g.ellipse(x,y+r*.35,r*.92,r*.65,0,0,7);g.fill()}
 if(e.blush)for(const s of[-1,1])ell(g,x+s*r*.55,y+r*.28,r*.22,r*.11,'rgba(255,120,120,.4)',0);
 for(const s of[-1,1]){const ex=x+s*r*.36,ey=y-r*.05;
  line(g,ex-r*.22,ey-r*.42+e.brow*s*0+ (e.brow>0? (s<0?10:-10)*0:0),ex+r*.22,ey-r*.42+(e.brow<0?-e.brow*.4:e.brow*.2),r*.09);
  if(blink||e.eye==='arc'){g.beginPath();g.arc(ex,ey+r*.08,r*.16,Math.PI*1.1,Math.PI*1.9);g.lineWidth=r*.07;g.strokeStyle=INK;g.stroke()}
  else if(e.eye==='squeeze'){line(g,ex-r*.16,ey-r*.12,ex+r*.16,ey+r*.12,r*.08);line(g,ex-r*.16,ey+r*.12,ex+r*.16,ey-r*.12,r*.08)}
  else if(e.eye==='wide'){ell(g,ex,ey,r*.2,r*.24,'#fff',5);ell(g,ex+look[0]*8,ey+look[1]*8,r*.07,r*.1,INK,0)}
  else if(e.eye==='lid'){line(g,ex-r*.18,ey,ex+r*.18,ey,r*.08);ell(g,ex,ey+r*.07,r*.07,r*.05,INK,0)}
  else ell(g,ex+look[0]*6,ey+look[1]*6,r*.075,r*.11,INK,0);}
 const my=y+r*.42,open=Math.max(talk, e.mouth==='open'||e.mouth==='laugh'?.8:e.mouth==='o'?.6:0);
 g.lineWidth=r*.07;g.strokeStyle=INK;
 if(open>.15){ell(g,x,my,r*.2*(e.mouth==='o'?.6:1),r*.22*open,'#5b1f1f',5);if(e.mouth==='laugh')ell(g,x,my+r*.08,r*.12,r*.07,'#ff8a8a',0)}
 else if(e.mouth==='smile'||e.mouth==='smirk'){g.beginPath();g.arc(x+(e.mouth==='smirk'?r*.08:0),my-r*.12,r*.24,.25,Math.PI-.6);g.stroke()}
 else if(e.mouth==='frown'){g.beginPath();g.arc(x,my+r*.22,r*.22,Math.PI*1.2,Math.PI*1.8);g.stroke()}
 else if(e.mouth==='teeth'){rr(g,x-r*.24,my-r*.1,r*.48,r*.2,8);g.fillStyle='#fff';g.fill();g.stroke();line(g,x,my-r*.1,x,my+r*.1,4)}
 else if(e.mouth==='wavy'){g.beginPath();for(let i=0;i<=20;i++)g.lineTo(x-r*.24+i*r*.024,my+Math.sin(i)*5);g.stroke()}
 else line(g,x-r*.16,my,x+r*.16,my,r*.06);
 if(e.sweat)ell(g,x+r*.78,y-r*.35,12,20,'#7fd4ff',3);
 if(e.tear)for(const s of[-1,1])ell(g,x+s*r*.42,y+r*.22,10,22,'#7fd4ff',0);
}
// ---------- Hairstyle / Clothing / Accessories ----------
export const HAIRSTYLES=['sideSweep','spiky','bowl','baldTufts','bun','long','topknot','curly','messy','greyShort','none'];
export function drawHair(g,x,y,r,style='sideSweep',color='#6b3a1e'){
 g.fillStyle=color;g.strokeStyle=INK;g.lineWidth=6;
 if(style==='none')return;
 if(style==='bun'){ell(g,x,y-r*1.02,r*.34,r*.3,'#cfcfcf');}
 if(style==='baldTufts'){for(const s of[-1,1])ell(g,x+s*r*.88,y-r*.25,r*.22,r*.34,'#ddd');return}
 g.beginPath();
 if(style==='spiky'){g.moveTo(x-r,y-r*.2);for(let i=0;i<6;i++){g.lineTo(x-r+i*r*.4,y-r*(1.25-(i%2)*.25))}g.lineTo(x+r,y-r*.2);g.quadraticCurveTo(x,y-r*.75,x-r,y-r*.2)}
 else if(style==='long'){g.moveTo(x-r*1.05,y+r*1.1);g.quadraticCurveTo(x-r*1.15,y-r*1.2,x,y-r*1.15);g.quadraticCurveTo(x+r*1.15,y-r*1.2,x+r*1.05,y+r*1.1);g.quadraticCurveTo(x,y-r*.45,x-r*1.05,y+r*1.1)}
 else if(style==='curly'){for(let i=0;i<7;i++)ell(g,x-r*.8+i*r*.27,y-r*.82+((i%2)*14),r*.3,r*.28,color);return}
 else{g.arc(x,y-r*.12,r*1.02,Math.PI,0);g.quadraticCurveTo(x+r*.4,y-r*.72,x-r*.2,y-r*.62);g.quadraticCurveTo(x-r*.8,y-r*.55,x-r,y-r*.12)}
 g.fill();g.stroke();
 g.strokeStyle='rgba(0,0,0,.35)';g.lineWidth=4;for(let i=-2;i<3;i++){g.beginPath();g.arc(x+i*r*.25,y-r*.35,r*.45,Math.PI*1.15,Math.PI*1.6);g.stroke()}
 if(style==='topknot'){ell(g,x,y-r*1.18,r*.26,r*.22,color);line(g,x-r*.4,y-r*1.18,x+r*.4,y-r*1.18,6,'#d4a017')}
}
export function drawAccessory(g,x,y,r,kind){
 if(!kind||kind==='none')return;
 if(kind==='policeCap'||kind==='cap'){g.fillStyle=kind==='policeCap'?'#1746a0':'#e23b3b';rr(g,x-r*.95,y-r*1.28,r*1.9,r*.55,30);g.fill();g.lineWidth=6;g.strokeStyle=INK;g.stroke();ell(g,x,y-r*.78,r*1.08,r*.15,INK,0);if(kind==='policeCap'){g.fillStyle='#ffd23f';g.font=`${r*.5}px sans-serif`;g.textAlign='center';g.fillText('★',x,y-r*.82)}}
 else if(kind==='sheriffHat'||kind==='strawHat'||kind==='bowler'){ell(g,x,y-r*.82,r*1.35,r*.22,kind==='strawHat'?'#e8c96a':'#5b3a22');rr(g,x-r*.62,y-r*1.45,r*1.24,r*.68,28);g.fillStyle=kind==='strawHat'?'#f2d98c':'#6f4527';g.fill();g.strokeStyle=INK;g.lineWidth=6;g.stroke()}
 else if(kind==='crown'){g.fillStyle='#f2b01e';g.beginPath();g.moveTo(x-r*.8,y-r*.75);g.lineTo(x-r*.8,y-r*1.35);g.lineTo(x-r*.35,y-r*.95);g.lineTo(x,y-r*1.5);g.lineTo(x+r*.35,y-r*.95);g.lineTo(x+r*.8,y-r*1.35);g.lineTo(x+r*.8,y-r*.75);g.closePath();g.fill();g.strokeStyle=INK;g.stroke()}
 else if(kind==='helmet'){g.beginPath();g.arc(x,y-r*.55,r*1.05,Math.PI,0);g.fillStyle='#5a6b3f';g.fill();g.strokeStyle=INK;g.lineWidth=6;g.stroke();ell(g,x,y-r*.55,r*1.18,r*.16,'#465434')}
 else if(kind==='beanie'){g.beginPath();g.arc(x,y-r*.62,r*1.02,Math.PI,0);g.fillStyle='#222';g.fill();g.strokeStyle=INK;g.stroke()}
 else if(kind==='glasses'){for(const s of[-1,1]){g.beginPath();g.arc(x+s*r*.36,y-r*.05,r*.3,0,7);g.lineWidth=7;g.strokeStyle=INK;g.stroke()}line(g,x-r*.06,y-r*.05,x+r*.06,y-r*.05,6)}
 else if(kind==='goggles'){rr(g,x-r*.85,y-r*1.15,r*1.7,r*.42,20);g.fillStyle='#333';g.fill();g.strokeStyle=INK;g.stroke()}
}
// ---------- CharacterEngine ----------
export const ARCHETYPES={
 main:{body:'#f2b01e',hair:'sideSweep',hairColor:'#6b3a1e',acc:'none',expr:'happy',scale:1},
 sheriff:{body:'#1746a0',hair:'none',acc:'policeCap',expr:'serious',badge:1,belt:1,scale:1.05},
 soldier:{body:'#5a6b3f',hair:'none',acc:'helmet',expr:'serious',belt:1,scale:1.02},
 palaceGuard:{body:'#8e1f2f',hair:'none',acc:'crown',expr:'serious',sash:'#f2b01e',scale:1.03},
 thief:{body:'#22242c',hair:'none',acc:'beanie',expr:'smug',scale:.97},
 rich:{body:'#15917b',hair:'bowl',hairColor:'#222',acc:'bowler',expr:'smug',bowtie:1,scale:1},
 poor:{body:'#b08968',hair:'messy',hairColor:'#3a2a1a',acc:'none',expr:'worried',scale:.95},
 grandfather:{body:'#7a4a2b',hair:'baldTufts',acc:'glasses',expr:'happy',moustache:1,scale:.92},
 grandmother:{body:'#7b4ba8',hair:'bun',acc:'glasses',expr:'happy',scale:.9},
 supporting:{body:'#e4572e',hair:'spiky',hairColor:'#d96c27',acc:'cap',expr:'surprised',scale:.98}};
export function drawCharacter(g,x,y,s=1,arch='main',o={}){
 const a={...ARCHETYPES[arch],...o},u=150*s*(a.scale||1),bob=Math.sin((o.t||0)*3+(o.phase||0))*6*(o.walk?2:1);
 shadow(g,x,y+u*2.55,u*.75);
 const hipY=y+u*1.55+bob,shY=y+u*.78+bob,headY=y+bob;
 // legs (walk swing)
 const sw=o.walk?Math.sin((o.t||0)*9)*u*.35:u*.22;
 line(g,x-u*.18,hipY,x-sw,y+u*2.5,u*.11);line(g,x+u*.18,hipY,x+sw,y+u*2.5,u*.11);
 ell(g,x-sw,y+u*2.52,u*.17,u*.08,INK,0);ell(g,x+sw,y+u*2.52,u*.17,u*.08,INK,0);
 // body bean
 g.beginPath();g.moveTo(x-u*.58,hipY);g.quadraticCurveTo(x-u*.62,shY,x,shY-u*.12);g.quadraticCurveTo(x+u*.62,shY,x+u*.58,hipY);g.quadraticCurveTo(x,hipY+u*.22,x-u*.58,hipY);
 g.fillStyle=a.body;g.fill();g.lineWidth=7;g.strokeStyle=INK;g.stroke();
 if(a.sash)line(g,x-u*.45,shY+u*.1,x+u*.45,hipY-u*.05,u*.16,a.sash);
 if(a.belt){g.fillStyle=INK;g.fillRect(x-u*.55,hipY-u*.16,u*1.1,u*.16);g.fillStyle='#ffd23f';g.fillRect(x-u*.12,hipY-u*.16,u*.24,u*.16)}
 if(a.badge){g.fillStyle='#ffd23f';g.font=`${u*.34}px sans-serif`;g.textAlign='center';g.fillText('★',x+u*.3,shY+u*.42)}
 if(a.bowtie){for(const sd of[-1,1]){g.beginPath();g.moveTo(x,shY+u*.08);g.lineTo(x+sd*u*.34,shY-u*.08);g.lineTo(x+sd*u*.34,shY+u*.24);g.closePath();g.fillStyle='#d62839';g.fill();g.strokeStyle=INK;g.stroke()}}
 // arms pose: down|point|wave|hold|cheer
 const pose=o.pose||'down',aw=o.walk?Math.sin((o.t||0)*9)*u*.3:0;
 const hand={down:[[x-u*.85,hipY+aw],[x+u*.85,hipY-aw]],point:[[x-u*.8,hipY],[x+u*1.25,shY]],wave:[[x-u*.8,hipY],[x+u*1.05,shY-u*.75]],hold:[[x-u*.35,hipY-u*.25],[x+u*.35,hipY-u*.25]],cheer:[[x-u*1.05,shY-u*.7],[x+u*1.05,shY-u*.7]]}[pose];
 line(g,x-u*.5,shY+u*.15,hand[0][0],hand[0][1],u*.1);line(g,x+u*.5,shY+u*.15,hand[1][0],hand[1][1],u*.1);
 ell(g,hand[0][0],hand[0][1],u*.13,u*.13,INK,0);ell(g,hand[1][0],hand[1][1],u*.13,u*.13,INK,0);
 if(o.watch)ell(g,hand[1][0]-u*.12,hand[1][1]-u*.08,u*.11,u*.11,'#ffd23f',4);
 // head
 ell(g,x,headY,u*.78,u*.72,'#fff8ee',8);
 drawHair(g,x,headY,u*.78,a.hair,a.hairColor);
 drawFace(g,x,headY,u*.78,o.expr||a.expr,o.t||0,o.look||[0,0],o.talk||0);
 if(a.moustache){g.beginPath();g.arc(x,headY+u*.38,u*.3,.15,Math.PI-.15);g.lineWidth=u*.12;g.strokeStyle='#ddd';g.stroke()}
 drawAccessory(g,x,headY,u*.78,a.acc);
 return {head:[x,headY],hands:hand};
}
// ---------- LightingEngine ----------
export const LIGHTING={
 goldenSunset:{sky:[[0,'#7b2d8b'],[.45,'#ff7e5f'],[.75,'#feb47b'],[1,'#ffe3b3']],tint:'rgba(255,150,60,.16)',vig:.32,glow:'#ffb35c'},
 warmEvening:{sky:[[0,'#3b2d6b'],[.6,'#b8547a'],[1,'#ffb37a']],tint:'rgba(255,120,80,.12)',vig:.36,glow:'#ff9a5c'},
 softMorning:{sky:[[0,'#8ec9ff'],[.6,'#cfeaff'],[1,'#fff2cc']],tint:'rgba(255,230,160,.08)',vig:.18,glow:'#ffe9a8'},
 daylight:{sky:[[0,'#1e9bff'],[.7,'#7fd0ff'],[1,'#dff6ff']],tint:'rgba(255,255,255,.03)',vig:.15,glow:'#fff6c9'},
 cloudy:{sky:[[0,'#8fa3b8'],[.7,'#c3cfda'],[1,'#e8edf0']],tint:'rgba(120,140,160,.12)',vig:.24,glow:'#dfe8ee'},
 blueHour:{sky:[[0,'#1b2a6b'],[.65,'#4a5fb8'],[1,'#ff9e7a']],tint:'rgba(60,80,200,.14)',vig:.38,glow:'#ffb37a'},
 night:{sky:[[0,'#060b2e'],[.7,'#12245e'],[1,'#1d3a7a']],tint:'rgba(20,40,120,.18)',vig:.45,glow:'#ffd98a'},
 warmIndoor:{sky:[[0,'#5b3a2a'],[1,'#8a5a36']],tint:'rgba(255,170,80,.14)',vig:.4,glow:'#ffc27a'},
 dramatic:{sky:[[0,'#141428'],[.6,'#3a2440'],[1,'#6b2d3a']],tint:'rgba(0,0,0,.22)',vig:.55,glow:'#ff7a5c'},
 palace:{sky:[[0,'#4a1020'],[1,'#7a1f2e']],tint:'rgba(255,190,80,.13)',vig:.42,glow:'#ffd98a'}};
export function applyLighting(g,preset,t=0){
 const L=LIGHTING[preset]||LIGHTING.daylight;g.fillStyle=L.tint;g.fillRect(0,0,W,H);
 const vg=g.createRadialGradient(W/2,H*.45,H*.25,W/2,H*.5,H*.85);vg.addColorStop(0,'rgba(0,0,0,0)');vg.addColorStop(1,`rgba(0,0,0,${L.vig})`);
 g.fillStyle=vg;g.fillRect(0,0,W,H);
}
export function glowDot(g,x,y,r,c){const gr=g.createRadialGradient(x,y,0,x,y,r);gr.addColorStop(0,c);gr.addColorStop(1,'rgba(255,200,100,0)');g.fillStyle=gr;g.beginPath();g.arc(x,y,r,0,7);g.fill()}
// ---------- EnvironmentEngine ----------
function tree(g,x,y,s=1,c='#2e8b47'){g.fillStyle='#6b3a1e';g.fillRect(x-14*s,y-180*s,28*s,180*s);for(const[dx,dy,r]of[[0,-260,120],[-90,-200,85],[90,-200,85],[0,-170,95]])ell(g,x+dx*s,y+dy*s,r*s,r*.85*s,c,5)}
function house(g,x,y,w,h,wall='#ffe8c9',roof='#b84a39'){g.fillStyle=wall;g.fillRect(x,y-h,w,h);g.strokeStyle=INK;g.lineWidth=6;g.strokeRect(x,y-h,w,h);g.beginPath();g.moveTo(x-30,y-h);g.lineTo(x+w/2,y-h-130);g.lineTo(x+w+30,y-h);g.closePath();g.fillStyle=roof;g.fill();g.stroke();g.fillStyle='#7fd0ff';g.fillRect(x+w*.15,y-h*.72,w*.24,h*.3);g.strokeRect(x+w*.15,y-h*.72,w*.24,h*.3);g.fillStyle='#6b3a1e';g.fillRect(x+w*.6,y-h*.55,w*.24,h*.55)}
function car(g,x,y,s=1,c='#e23b3b'){rr(g,x,y-150*s,460*s,150*s,45*s);g.fillStyle=c;g.fill();g.lineWidth=7;g.strokeStyle=INK;g.stroke();rr(g,x+80*s,y-265*s,300*s,130*s,40*s);g.fillStyle=c;g.fill();g.stroke();g.fillStyle='#bfeaff';g.fillRect(x+105*s,y-245*s,110*s,95*s);g.fillRect(x+240*s,y-245*s,110*s,95*s);for(const dx of[90,370])ell(g,x+dx*s,y,58*s,58*s,'#222',6)}
function room(g,wall,floor){g.fillStyle=wall;g.fillRect(0,0,W,H*.72);g.fillStyle=floor;g.beginPath();g.moveTo(0,H*.72);g.lineTo(W,H*.72);g.lineTo(W,H);g.lineTo(0,H);g.fill();g.strokeStyle='rgba(0,0,0,.25)';for(let i=0;i<6;i++)line(g,i*220,H*.72,i*160-100,H,4,'rgba(0,0,0,.25)')}
export const ENVIRONMENTS=['bedroom','living','kitchen','dining','indianHouse','modernHouse','palaceInterior','policeStation','villageHouse','richInterior','villageRoad','cityStreet','forest','garden','palaceExterior','market','field','road'];
export function drawEnvironment(g,env,light='daylight',t=0){
 const L=LIGHTING[light]||LIGHTING.daylight;
 const indoor=['bedroom','living','kitchen','dining','indianHouse','modernHouse','palaceInterior','policeStation','villageHouse','richInterior'].includes(env);
 if(!indoor){grad(g,L.sky);
  if(light==='night'||light==='blueHour'){for(let i=0;i<70;i++)ell(g,(i*173)%W,(i*291)%800,3,3,'#fff',0);ell(g,850,300,80,80,'#fff6d8',0);glowDot(g,850,300,240,'rgba(255,240,190,.55)')}
  else{ell(g,820,420,130,130,'#fff3b0',0);glowDot(g,820,420,420,'rgba(255,190,90,.6)')}
  for(let i=0;i<4;i++)ell(g,150+i*260+Math.sin(t*.2+i)*20,300+(i%2)*130,130,48,'rgba(255,255,255,.85)',0);
  g.fillStyle='#3f9e4d';g.fillRect(0,H*.68,W,H*.32);
 }
 switch(env){
  case 'villageRoad': case 'road': g.fillStyle='#8a6a4a';g.beginPath();g.moveTo(380,H);g.lineTo(520,H*.68);g.lineTo(640,H*.68);g.lineTo(820,H);g.fill();house(g,60,1320,300,300);house(g,720,1300,300,280,'#ffd9e8','#5a6b9e');tree(g,120,1420,1.1);tree(g,960,1400,.9);break;
  case 'cityStreet': for(let i=0;i<4;i++){g.fillStyle=['#f2c14e','#7fd0ff','#ff9e9e','#b8e986'][i];g.fillRect(i*280,520-(i%2)*180,240,800)}g.fillStyle='#444';g.fillRect(0,H*.74,W,H*.26);car(g,300,1620,.9);break;
  case 'forest': for(let i=0;i<7;i++)tree(g,80+i*160,1450-(i%3)*90,1.2-(i%3)*.15);break;
  case 'garden': case 'field': for(let i=0;i<40;i++)ell(g,(i*137)%W,1400+(i*89)%420,16,16,['#ff5d8f','#ffd23f','#fff'][i%3],0);tree(g,900,1380,1.2);break;
  case 'palaceExterior': g.fillStyle='#f6e3c5';g.fillRect(240,620,600,700);g.strokeStyle=INK;g.strokeRect(240,620,600,700);for(const x of[240,760]){g.fillRect(x-60,420,120,900);g.beginPath();g.moveTo(x-80,420);g.lineTo(x,240);g.lineTo(x+80,420);g.fillStyle='#8e1f2f';g.fill()}g.fillStyle='#6b3a1e';rr(g,460,980,160,340,70);g.fill();break;
  case 'market': for(let i=0;i<3;i++){g.fillStyle=['#e23b3b','#f2b01e','#15917b'][i];g.beginPath();g.moveTo(i*360,900);g.lineTo(i*360+180,760);g.lineTo(i*360+360,900);g.fill();g.fillStyle='#8a5a36';g.fillRect(i*360+30,900,300,320)}break;
  case 'bedroom': room(g,'#b8d4f0','#c98f6a');rr(g,90,1180,620,220,30);g.fillStyle='#ff8fab';g.fill();g.strokeStyle=INK;g.stroke();rr(g,110,1120,220,120,30);g.fillStyle='#fff';g.fill();g.stroke();glowDot(g,900,900,260,'rgba(255,200,120,.7)');break;
  case 'living': room(g,'#ffe3c2','#a9744f');rr(g,180,1160,720,260,50);g.fillStyle='#e4572e';g.fill();g.strokeStyle=INK;g.stroke();glowDot(g,920,820,300,'rgba(255,200,120,.7)');break;
  case 'kitchen': room(g,'#d8f0e8','#9e9e9e');g.fillStyle='#fff';g.fillRect(60,980,960,300);g.strokeStyle=INK;g.strokeRect(60,980,960,300);for(let i=0;i<4;i++)ell(g,220+i*220,1080,55,18,'#333',0);break;
  case 'dining': room(g,'#f6e3c5','#8a5a36');ell(g,540,1330,380,90,'#6b3a1e');g.fillRect(510,1330,60,260);break;
  case 'indianHouse': case 'villageHouse': room(g,'#f2d5a0','#b07a4a');g.fillStyle='#d62839';g.fillRect(120,420,240,340);g.fillStyle='#ffd23f';g.font='bold 90px sans-serif';g.textAlign='center';g.fillText('ॐ',240,620);glowDot(g,880,1100,240,'rgba(255,190,90,.8)');break;
  case 'modernHouse': case 'richInterior': room(g,'#e8eef5','#c9b8a3');g.fillStyle='#bfeaff';g.fillRect(620,300,360,620);g.strokeStyle=INK;g.strokeRect(620,300,360,620);rr(g,120,1180,560,220,40);g.fillStyle='#33415c';g.fill();break;
  case 'palaceInterior': room(g,'#7a1f2e','#5b2a1e');for(const x of[90,900]){g.fillStyle='#d4a017';g.fillRect(x,260,90,1080)}rr(g,390,760,300,560,120);g.fillStyle='#b51e2e';g.fill();g.strokeStyle='#ffd23f';g.lineWidth=10;g.stroke();break;
  case 'policeStation': room(g,'#cfe0f2','#8fa3b8');g.fillStyle='#1746a0';g.fillRect(240,360,600,150);g.fillStyle='#fff';g.font='bold 72px sans-serif';g.textAlign='center';g.fillText('POLICE',540,455);g.fillStyle='#6b3a1e';g.fillRect(140,1220,800,180);break;
  default: tree(g,150,1420,1);house(g,620,1340,340,320);
 }
}
// ---------- CameraEngine ----------
export const CAMERA={wide:{scale:.62,y:980},medium:{scale:1,y:900},close:{scale:1.35,y:760},extremeClose:{scale:2.6,y:700},low:{scale:1.15,y:1020},high:{scale:.8,y:820},side:{scale:1,y:900},twoShot:{scale:.85,y:920},reaction:{scale:1.9,y:740},tracking:{scale:.95,y:920},ots:{scale:1.25,y:880}};
export function cameraTransform(g,shot='medium',u=0,move='dollyIn'){
 const c=CAMERA[shot]||CAMERA.medium;let s=c.scale,dx=0,dy=0;
 if(move==='dollyIn')s*=1+u*.18; if(move==='dollyOut')s*=1.18-u*.18;
 if(move==='panLeft')dx=u*120; if(move==='panRight')dx=-u*120;
 if(move==='tiltUp')dy=u*90; if(move==='orbit')dx=Math.sin(u*Math.PI)*90;
 if(move==='whip')dx=Math.sin(u*Math.PI)*260;
 g.translate(W/2+dx,c.y+dy);g.scale(s,s);g.translate(-W/2,-c.y);
 return c;
}
// ---------- ScriptInterpreter ----------
export function interpretScript(text){
 const s=text.toLowerCase();
 const env=s.includes('police')?'policeStation':s.includes('palace')?'palaceInterior':s.includes('kitchen')?'kitchen':s.includes('bedroom')?'bedroom':s.includes('forest')?'forest':s.includes('market')?'market':s.includes('city')?'cityStreet':s.includes('village')?'villageRoad':s.includes('house')||s.includes('home')?'indianHouse':'villageRoad';
 const light=s.includes('sunset')?'goldenSunset':s.includes('night')?'night':s.includes('evening')?'warmEvening':s.includes('morning')?'softMorning':'daylight';
 const chars=[];for(const k of Object.keys(ARCHETYPES))if(s.includes(k.replace('palaceGuard','guard').replace('grandfather','grandfather')))chars.push(k);
 if(s.includes('old man')&&!chars.includes('grandfather'))chars.push('grandfather');
 if(!chars.length)chars.push('main');
 const expr=s.includes('surpris')?'surprised':s.includes('worr')?'worried':s.includes('angr')?'angry':s.includes('sad')?'sad':s.includes('laugh')?'laughing':s.includes('scared')?'scared':'happy';
 const camera=chars.length>1?'twoShot':expr==='surprised'?'reaction':s.includes('walk')?'tracking':'medium';
 return {environment:env,lighting:light,characters:chars,expression:expr,camera,move:s.includes('walk')?'tracking':'dollyIn',
  generateNewEnvironment:!ENVIRONMENTS.includes(env),note:'If environment/character missing, code new component first, QA sheet, add to library — never flat substitute.'};
}
export function drawScene(g,cfg,t=0){
 const c={environment:'villageRoad',lighting:'goldenSunset',characters:['main'],expression:'happy',camera:'medium',move:'dollyIn',...cfg};
 drawEnvironment(g,c.environment,c.lighting,t);
 g.save();cameraTransform(g,c.camera,(t%4)/4,c.move);
 c.characters.forEach((a,i)=>{const x=c.characters.length===1?540:340+i*400;
  drawCharacter(g,x,980,.95,a,{t,expr:i===0?c.expression:undefined,walk:c.move==='tracking',pose:i===0&&c.expression==='happy'?'wave':'down'})});
 g.restore();applyLighting(g,c.lighting,t);
}
```

---
## V2 REAL 3D ENGINE CODE (three-engine.js)
```js

// RicksClip V2 REAL 3D engine (Three.js) — original modelled ink-bean characters + sets.
// Theme-only audio rule lives in skill docs; this module is visuals only.
import * as THREE from 'three';
import { makeCharacter, EXPR, ARM, armL, armR, std, outline } from '../lib/characters.js';
import { mat, box, cyl, ball, sky, lights, pointGlow, sign, ground } from '../lib/props.js';
export { EXPR, ARM, armL, armR };

// ---------- expressions (15+) ----------
export const EXPRESSIONS = {
  neutral:'neutral', happy:'happy', smile:'smile', grin:'grin', laugh:'laugh',
  sad:'sad', angry:'angry', furious:'furious', surprised:'shocked', shocked:'shocked',
  confused:'skeptic', scared:'worried', worried:'worried', nervous:'nervous',
  serious:'stern', suspicious:'skeptic', disappointed:'sad', smug:'smug',
  bored:'bored', sleepy:'sleepy', dazed:'dazed', pain:'nervous',
};
export const visemeFor = (ch='') => ({a:'open',e:'teeth',i:'teeth',o:'o',u:'o',m:'line',b:'line',p:'line'}[ch.toLowerCase()]||'talk');
export function blinkAt(t, seed=0){ const k=((t+seed)%3.7); return k<0.09; }

// ---------- hairstyles / accessories (extra 3D meshes on head) ----------
function addMesh(parent, geo, material, pos=[0,0,0], rot=[0,0,0], scale=[1,1,1]){
  const m=new THREE.Mesh(geo,material); m.castShadow=true; outline(m,0.04);
  m.position.set(...pos); m.rotation.set(...rot); m.scale.set(...scale); parent.add(m); return m;
}
export function addHairstyle(head, style, color=0x2b2220){
  const m=std(color,0.75), R=0.5;
  if(style==='spiky') for(let i=-2;i<=2;i++) addMesh(head,new THREE.ConeGeometry(0.11,0.34,8),m,[i*0.16,0.62-Math.abs(i)*0.04,0],[0,0,-i*0.28]);
  else if(style==='curly') for(let i=0;i<9;i++){const a=i/9*Math.PI*2; addMesh(head,new THREE.SphereGeometry(0.15,12,8),m,[Math.cos(a)*0.34,0.5+Math.sin(i*2.3)*0.07,Math.sin(a)*0.34]);}
  else if(style==='long'){ addMesh(head,new THREE.SphereGeometry(0.53,24,16,0,Math.PI*2,0,Math.PI*0.5),m,[0,0.06,-0.04],[-0.25,0,0]);
    addMesh(head,new THREE.BoxGeometry(0.72,0.95,0.16),m,[0,-0.25,-0.42]); }
  else if(style==='topknot'){ addMesh(head,new THREE.SphereGeometry(0.52,24,16,0,Math.PI*2,0,Math.PI*0.42),m,[0,0.05,0],[-0.3,0,0]);
    addMesh(head,new THREE.SphereGeometry(0.16,14,10),m,[0,0.68,-0.05]); addMesh(head,new THREE.CylinderGeometry(0.02,0.02,0.5,8),std(0xd4a640,0.3),[0,0.68,-0.05],[0,0,Math.PI/2]); }
  else if(style==='tufts') for(const s of[-1,1]) addMesh(head,new THREE.SphereGeometry(0.17,12,8),std(0xd9d9d9,0.85),[s*0.47,0.12,0],[0,0,0],[0.55,1,1]);
  else if(style==='bun') addMesh(head,new THREE.SphereGeometry(0.19,14,10),std(0xcfcfcf,0.85),[0,0.58,-0.22]);
  else if(style==='moustache') addMesh(head,new THREE.TorusGeometry(0.15,0.045,8,16,Math.PI),m,[0,-0.2,0.46],[0.3,0,Math.PI]);
  else if(style==='beard') addMesh(head,new THREE.SphereGeometry(0.42,20,12,0,Math.PI*2,Math.PI*0.55,Math.PI*0.45),m,[0,-0.08,0.06]);
  return head;
}
export function addAccessory(char, kind, color=0x22222a){
  const head=char.head, body=char.body;
  if(kind==='sheriffHat'||kind==='strawHat'||kind==='cowboyHat'){
    const c=kind==='strawHat'?0xe3c878:0x8a5a2b;
    addMesh(head,new THREE.CylinderGeometry(0.72,0.78,0.05,28),std(c,0.8),[0,0.42,0]);
    addMesh(head,new THREE.CylinderGeometry(0.4,0.46,0.34,24),std(c,0.8),[0,0.58,0]);
    if(kind==='sheriffHat') addMesh(head,new THREE.CylinderGeometry(0.09,0.09,0.03,5),std(0xf2c94c,0.3,{metalness:0.6}),[0,0.58,0.45],[Math.PI/2,0,0]);
  }
  else if(kind==='policeCap'){ addMesh(head,new THREE.CylinderGeometry(0.5,0.54,0.24,24),std(0x1f3a8a,0.6),[0,0.52,0]);
    addMesh(head,new THREE.CylinderGeometry(0.42,0.42,0.04,20,1,false,-Math.PI/2,Math.PI),std(0x111118,0.35),[0,0.42,0.34],[0.25,0,0]);
    addMesh(head,new THREE.CylinderGeometry(0.08,0.08,0.03,5),std(0xf2c94c,0.3,{metalness:0.6}),[0,0.54,0.52],[Math.PI/2,0,0]); }
  else if(kind==='helmet'){ addMesh(head,new THREE.SphereGeometry(0.56,24,14,0,Math.PI*2,0,Math.PI*0.48),std(color,0.5),[0,0.1,0]);
    addMesh(head,new THREE.CylinderGeometry(0.58,0.6,0.05,24),std(color,0.5),[0,0.3,0]); }
  else if(kind==='crown'){ addMesh(head,new THREE.CylinderGeometry(0.4,0.34,0.3,8,1,true),std(0xe2b23c,0.25,{metalness:0.8,side:THREE.DoubleSide}),[0,0.62,0]);
    for(let i=0;i<8;i++){const a=i/8*Math.PI*2; addMesh(head,new THREE.ConeGeometry(0.07,0.2,6),std(0xf2c94c,0.3,{metalness:0.7}),[Math.cos(a)*0.38,0.84,Math.sin(a)*0.38]);} }
  else if(kind==='beanie'){ addMesh(head,new THREE.SphereGeometry(0.54,24,14,0,Math.PI*2,0,Math.PI*0.5),std(color,0.9),[0,0.12,0]);
    addMesh(head,new THREE.TorusGeometry(0.5,0.07,10,28),std(color,0.9),[0,0.3,0],[Math.PI/2,0,0]); }
  else if(kind==='glasses') for(const s of[-1,1]) addMesh(head,new THREE.TorusGeometry(0.14,0.018,8,24),std(0x16141a,0.4),[s*0.19,0.02,0.48]);
  else if(kind==='sunglasses') addMesh(head,new THREE.BoxGeometry(0.62,0.16,0.05),std(0x111118,0.25),[0,0.03,0.48]);
  else if(kind==='badge') addMesh(body,new THREE.CylinderGeometry(0.07,0.07,0.025,5),std(0xf2c94c,0.3,{metalness:0.6}),[0.14,0.16,0.25],[Math.PI/2,0,0]);
  else if(kind==='bowtie'){ for(const s of[-1,1]) addMesh(body,new THREE.ConeGeometry(0.08,0.16,4),std(0xb3262d,0.6),[s*0.09,0.34,0.24],[0,0,s*Math.PI/2]); }
  else if(kind==='belt'){ addMesh(body,new THREE.TorusGeometry(0.28,0.045,10,28),std(0x2b1c10,0.7),[0,-0.22,0],[Math.PI/2,0,0],[1,0.85,1]);
    addMesh(body,new THREE.BoxGeometry(0.11,0.09,0.03),std(0xf2c94c,0.3,{metalness:0.6}),[0,-0.22,0.27]); }
  else if(kind==='sash') addMesh(body,new THREE.BoxGeometry(0.14,0.78,0.03),std(color,0.7),[0,0,0.26],[0,0,0.6]);
  else if(kind==='watch') addMesh(char.arms[1].b,new THREE.TorusGeometry(0.055,0.02,8,18),std(0xf2c94c,0.3,{metalness:0.6}),[0,-0.24,0],[Math.PI/2,0,0]);
  else if(kind==='bag') addMesh(body,new THREE.BoxGeometry(0.3,0.36,0.14),std(color,0.8),[0.38,-0.15,0]);
  return char;
}

// ---------- 10 archetypes ----------
export const ARCHETYPES = {
  main:{outfit:0xf2b01e,accent:0x1f3a8a,hair:'side',hairColor:0x4a2c14,tie:true,lanyard:true,expr:'smile'},
  sheriff:{outfit:0x8a5a2b,accent:0xf2c94c,hair:'none',mustache:true,accessories:['sheriffHat','badge','belt'],expr:'stern'},
  police:{outfit:0x2456c8,accent:0xf2c94c,hair:'none',accessories:['policeCap','badge','belt'],expr:'stern'},
  soldier:{outfit:0x5a6b35,accent:0x3d4a22,hair:'none',accessories:['helmet','belt'],hatColor:0x5a6b35,expr:'serious'},
  palaceGuard:{outfit:0xb3262d,accent:0xf2c94c,hair:'none',accessories:['helmet','sash'],hatColor:0xe2b23c,expr:'serious'},
  thief:{outfit:0x33333d,accent:0x16141a,hair:'none',accessories:['beanie','bag'],expr:'smug',scale:0.96},
  rich:{outfit:0x123a5e,accent:0xf2c94c,hair:'side',hairColor:0x16141a,accessories:['bowtie','watch','sunglasses'],expr:'smug',scale:1.03},
  poor:{outfit:0x9a7b55,accent:0x6b4f30,hair:'bowl',hairColor:0x2b2220,expr:'sad',scale:0.97},
  grandfather:{outfit:0x7a5c3e,accent:0xffffff,hair:'none',mustache:true,glasses:true,extraHair:'tufts',expr:'smile',scale:0.94},
  grandmother:{outfit:0x8e44ad,accent:0xf2c94c,hair:'none',glasses:true,extraHair:'bun',expr:'happy',scale:0.92},
  supporting:{outfit:0x2f9e8f,accent:0xffffff,hair:'side',hairColor:0x16141a,expr:'neutral'},
};
export function makeArchetype(name='main', overrides={}){
  const cfg={...(ARCHETYPES[name]||ARCHETYPES.main),...overrides};
  const accessories=cfg.accessories||[]; const extraHair=cfg.extraHair; delete cfg.accessories; delete cfg.extraHair;
  if(cfg.expr && EXPRESSIONS[cfg.expr]) cfg.expr=EXPRESSIONS[cfg.expr];
  const char=makeCharacter(cfg); char.archetype=name;
  if(extraHair) addHairstyle(char.head,extraHair);
  if(overrides.hairstyle) addHairstyle(char.head,overrides.hairstyle,overrides.hairColor);
  for(const a of accessories) addAccessory(char,a);
  for(const a of (overrides.accessories||[])) addAccessory(char,a);
  char.setExpression=(name2,t=0,talk=false)=>char.pose(t,{expr:blinkAt(t)?'sleepy':(EXPRESSIONS[name2]||name2),talk});
  return char;
}

// ---------- animation: snap timing + gestures ----------
export const snap = u => { u=Math.min(1,Math.max(0,u)); return 1-Math.pow(1-u,4); }; // most move in first frames, then dead still
export function animateChar(char,t,p={}){
  const pose={...p}; if(pose.expr) pose.expr=EXPRESSIONS[pose.expr]||pose.expr;
  if(blinkAt(t,p.blinkSeed||0) && !p.noBlink) pose.expr='sleepy';
  char.pose(t,pose);
  char.head.traverse(m=>{ if(m.material&&m.material.transparent&&m.material.map&&!m.material.map.userData.flipped){
    m.material.map.wrapS=THREE.RepeatWrapping; m.material.map.repeat.x=-1; m.material.map.userData.flipped=true; m.material.map.needsUpdate=true; }});
  return char;
}

// ---------- lighting presets ----------
export const LIGHTING = {
  goldenSunset:{top:0x7a4a8e,horizon:0xffb36b,bottom:0xff8a5c,sun:0xffc27a,sunI:3.0,dir:[-8,5,7],hemiSky:0xffd9b0,hemiGround:0x8a5a3a,hemiI:1.5,fog:0xf2a56b},
  warmEvening:{top:0x4a3a7a,horizon:0xf28a6b,bottom:0x7a4a5e,sun:0xffab6b,sunI:2.2,dir:[-7,4,7],hemiSky:0xc9a6ff,hemiGround:0x6b4a3a,hemiI:1.2,fog:0xc97a6b},
  softMorning:{top:0x8ec9ff,horizon:0xffe9c9,bottom:0xf3d9b0,sun:0xfff0d6,sunI:2.6,dir:[7,10,8],hemiSky:0xcfe6ff,hemiGround:0xc98f6a,hemiI:1.8},
  brightDaylight:{top:0x2d9be0,horizon:0xbfefff,bottom:0xe8f3d9,sun:0xffffff,sunI:3.2,dir:[6,16,9],hemiSky:0xcfe6ff,hemiGround:0x9ab87a,hemiI:2.0},
  cloudyAfternoon:{top:0x8aa3b8,horizon:0xd9e2e8,bottom:0xb8b0a0,sun:0xe8eef2,sunI:1.6,dir:[4,14,8],hemiSky:0xd9e6f2,hemiGround:0x8a8272,hemiI:1.7,fog:0xc9d4dc},
  blueHour:{top:0x1e2a5e,horizon:0x6b7ac9,bottom:0x2a2a4e,sun:0x9ab8ff,sunI:1.1,dir:[-6,6,8],hemiSky:0x7a8fd9,hemiGround:0x3a3a5e,hemiI:1.0,fog:0x3a4470},
  nightCinematic:{top:0x0a1028,horizon:0x1e2a4e,bottom:0x0a0a18,sun:0xbfd4ff,sunI:0.9,dir:[5,12,6],hemiSky:0x4a5a8e,hemiGround:0x1a1a2e,hemiI:0.8,fog:0x141a33},
  warmIndoor:{top:0x5e3a22,horizon:0x8a5a33,bottom:0x3d2616,sun:0xffc27a,sunI:1.8,dir:[5,9,7],hemiSky:0xffd9a8,hemiGround:0x6b4a2e,hemiI:1.4},
  dramatic:{top:0x1a1a2e,horizon:0x5e2a3a,bottom:0x120a14,sun:0xff9a6b,sunI:3.4,dir:[-10,6,5],hemiSky:0x6b5a8e,hemiGround:0x2e1a22,hemiI:0.7,fog:0x2a1a2e},
  palace:{top:0x6b2a5e,horizon:0xf2c94c,bottom:0x8a3a2e,sun:0xffd968,sunI:2.8,dir:[-6,11,8],hemiSky:0xffe9b0,hemiGround:0x8a5a2e,hemiI:1.6},
};
export function applyLighting(scene,name='goldenSunset'){
  const L=LIGHTING[name]||LIGHTING.goldenSunset;
  sky(scene,{top:L.top,horizon:L.horizon,bottom:L.bottom,fog:L.fog});
  lights(scene,{sun:L.sun,sunI:L.sunI,dir:L.dir,hemiSky:L.hemiSky,hemiGround:L.hemiGround,hemiI:L.hemiI});
  if(L.fog) scene.fog=new THREE.Fog(L.fog,18,60);
  return L;
}

// ---------- environment building blocks ----------
const M=(c,r=0.8)=>mat(c,{roughness:r});
function tree(scene,x,z,s=1,leaf=0x3e7a2e){
  const g=new THREE.Group(); g.position.set(x,0,z); g.scale.setScalar(s); scene.add(g);
  g.add(cyl(0.14,0.22,1.8,M(0x6b3a14),{pos:[0,0.9,0]}));
  for(const [px,py,pz,r] of [[0,2.5,0,1.05],[-0.65,2.0,0.2,0.7],[0.65,2.05,-0.15,0.75],[0,3.15,0,0.7]])
    g.add(ball(r,M(leaf,0.9),{pos:[px,py,pz]}));
  return g;
}
function house(scene,x,z,w=3.4,h=2.4,wall=0xf2e3c9,roof=0xb3512e,ry=0){
  const g=new THREE.Group(); g.position.set(x,0,z); g.rotation.y=ry; scene.add(g);
  g.add(box(w,h,2.6,M(wall),{pos:[0,h/2,0]}));
  const r=cyl(0.01,w*0.72,1.2,M(roof),{pos:[0,h+0.55,0],seg:4}); r.rotation.y=Math.PI/4; r.scale.z=0.72; g.add(r);
  g.add(box(0.72,1.35,0.08,M(0x6b3a14),{pos:[-w*0.22,0.68,1.32]}));
  for(const s of[-1,1]) g.add(box(0.62,0.62,0.07,M(0xffd968,0.35),{pos:[s*w*0.3,1.45,1.32]}));
  return g;
}
function car(scene,x,z,color=0xd93a2e,ry=0){
  const g=new THREE.Group(); g.position.set(x,0,z); g.rotation.y=ry; scene.add(g);
  g.add(box(2.6,0.55,1.25,M(color,0.35),{pos:[0,0.55,0]}));
  g.add(box(1.5,0.55,1.12,M(color,0.35),{pos:[-0.1,1.08,0]}));
  g.add(box(1.34,0.42,1.14,M(0xbfefff,0.2),{pos:[-0.1,1.1,0]}));
  for(const [px,pz] of [[-0.85,0.64],[0.85,0.64],[-0.85,-0.64],[0.85,-0.64]]){
    const w=cyl(0.34,0.34,0.18,M(0x16141a,0.9),{pos:[px,0.34,pz]}); w.rotation.x=Math.PI/2; g.add(w); }
  return g;
}
function room(scene,wall=0xf2d9b0,floor=0x9a6b42){
  ground(scene,{color:floor});
  scene.add(box(16,7,0.3,M(wall),{pos:[0,3.5,-4.2]}));
  scene.add(box(0.3,7,12,M(wall),{pos:[-6,3.5,0]})); scene.add(box(0.3,7,12,M(wall),{pos:[6,3.5,0]}));
  scene.add(box(2.2,2.6,0.12,M(0xbfefff,0.3),{pos:[-3,3.4,-4.0]}));
  pointGlow(scene,[2.5,3.6,-1],0xffc27a,10,11);
}
function tableSet(scene,x,z){ scene.add(box(1.9,0.1,1.0,M(0x8a5a2b),{pos:[x,0.92,z]}));
  for(const [dx,dz] of [[-0.8,-0.4],[0.8,-0.4],[-0.8,0.4],[0.8,0.4]]) scene.add(box(0.09,0.92,0.09,M(0x6b3a14),{pos:[x+dx,0.46,z+dz]})); }
function lampPost(scene,x,z){ scene.add(cyl(0.05,0.07,3.2,M(0x2b2b33,0.5),{pos:[x,1.6,z]}));
  scene.add(ball(0.2,mat(0xffe9a8,{emissive:0xffc27a,emissiveIntensity:1.6}),{pos:[x,3.35,z]})); pointGlow(scene,[x,3.35,z],0xffc27a,7,9); }
function road(scene){ ground(scene,{color:0x7ab648});
  scene.add(box(4.2,0.04,40,M(0x4a4a52,0.95),{pos:[0,0.02,-8]}));
  for(let i=0;i<9;i++) scene.add(box(0.18,0.05,1.4,M(0xffffff),{pos:[0,0.05,4-i*3]})); }

// ---------- 18 environments ----------
export const ENVIRONMENTS = ['villageRoad','cityStreet','forest','garden','palaceExterior','market','field','bedroom','livingRoom','kitchen','diningRoom','indianHouse','modernHouse','palaceInterior','policeStation','villageHouse','richInterior','battlefield'];
export function buildEnvironment(scene,name='villageRoad'){
  const n=name;
  if(n==='villageRoad'||n==='cityStreet'){ road(scene); house(scene,-4.6,-5,3.6,2.6,n==='cityStreet'?0xd9c9f2:0xf2e3c9,0xb3512e,0.25);
    house(scene,4.8,-7,3.4,2.4,0xffe0b8,0x8a4a6b,-0.2); house(scene,-5,-11,4,3,0xcfe8ff,0x5e3a6b,0.15);
    tree(scene,-3.4,-2,1.15); tree(scene,3.8,-3.5,1); tree(scene,4.4,-10,1.3); car(scene,1.7,-4.5,0xd93a2e,0.06); lampPost(scene,-2.6,-6); }
  else if(n==='forest'||n==='garden'||n==='field'){ ground(scene,{color:n==='field'?0xe8c95e:0x5e9e42});
    for(let i=0;i<9;i++) tree(scene,-7+(i%3)*6.5,-3-Math.floor(i/3)*4.5,1+((i*37)%40)/60,i%2?0x2e6b2e:0x4a9e3e);
    if(n==='garden') for(let i=0;i<14;i++) scene.add(ball(0.14,M([0xff6b9a,0xffd968,0xff8a5c][i%3]),{pos:[-4+(i*1.37)%8,0.18,-1.5-(i%4)]}));
    if(n==='field') house(scene,5,-10,3.4,2.4); }
  else if(n==='palaceExterior'||n==='palaceInterior'){
    if(n==='palaceInterior'){ room(scene,0x7a2a3e,0x8a2e3e);
      scene.add(box(2.4,0.5,1.4,M(0xe2b23c,0.35),{pos:[0,0.25,-3.2]})); scene.add(box(2.0,2.6,0.35,M(0xb3262d),{pos:[0,1.8,-3.8]}));
      for(const s of[-1,1]){ scene.add(cyl(0.28,0.34,5.4,M(0xf2d9a8,0.5),{pos:[s*3.6,2.7,-3]})); lampPost(scene,s*2.6,-1.5);} }
    else { ground(scene,{color:0xd9b878}); house(scene,0,-9,8,4.6,0xffe9c9,0xb3262d);
      for(const s of[-1,1]){ scene.add(cyl(0.7,0.85,6.4,M(0xffe9c9),{pos:[s*4.6,3.2,-8.4]}));
        const dome=ball(0.95,M(0xe2b23c,0.35),{pos:[s*4.6,6.9,-8.4]}); dome.scale.y=1.25; scene.add(dome); tree(scene,s*3.6,-3.5,1.2);} } }
  else if(n==='market'){ ground(scene,{color:0xd9a877});
    for(let i=0;i<3;i++){ const x=-4.4+i*4.4; scene.add(box(3,1.5,1.6,M(0x9a6b42),{pos:[x,0.75,-4]}));
      const aw=box(3.4,0.1,2.2,M([0xd93a2e,0x2f9e8f,0xf2b01e][i]),{pos:[x,2.35,-3.8]}); aw.rotation.x=0.28; scene.add(aw);
      for(let j=0;j<5;j++) scene.add(ball(0.2,M([0xff8a2e,0x7ac74f,0xd93a2e][j%3]),{pos:[x-1+j*0.5,1.68,-3.6]})); }
    lampPost(scene,-3,-1); lampPost(scene,3,-1); }
  else if(n==='policeStation'){ room(scene,0xcfe0f2,0x8a97a8);
    scene.add(sign(['POLICE'],{w:3.2,h:0.8,bg:'#1f3a8a',fg:'#ffffff'})); scene.children.at(-1).position.set(0,4.6,-3.9);
    tableSet(scene,0,-2.2); scene.add(box(1.6,1.1,0.08,M(0xffffff),{pos:[3.4,2.8,-4]}));
    for(let i=0;i<5;i++) scene.add(cyl(0.035,0.035,3.4,M(0x4a4a52,0.4),{pos:[-4.6+i*0.45,1.7,-3.6]})); }
  else if(n==='battlefield'){ ground(scene,{color:0xd9b878});
    for(let i=0;i<10;i++) scene.add(ball(0.5,M(0xb89a68,0.95),{pos:[-4+i*0.9,0.28,-3.4-(i%2)*0.5]}));
    tree(scene,-5,-7,1.2,0x6b7a3e); house(scene,5.5,-9,3,2.2,0xc9b898,0x6b4a33,-0.3); car(scene,3.4,-4,0x5a6b35,0.4); }
  else { // indoor family: bedroom livingRoom kitchen diningRoom indianHouse modernHouse villageHouse richInterior
    const rich=n==='richInterior', village=n==='villageHouse'||n==='indianHouse';
    room(scene, rich?0x3d2a5e:(village?0xf2c98a:0xf2d9e8), rich?0x5e3a22:0x9a6b42);
    if(n==='bedroom'){ scene.add(box(2.6,0.55,1.7,M(0xffffff),{pos:[-2.6,0.45,-2.6]})); scene.add(box(2.6,0.25,1.7,M(0x6b8fd9),{pos:[-2.6,0.82,-2.6]}));
      scene.add(box(0.25,1.5,1.7,M(0x8a5a2b),{pos:[-4,0.95,-2.6]})); lampPost(scene,3,-2.5); }
    else if(n==='kitchen'){ scene.add(box(5.4,1.05,0.9,M(0xe8e2d9),{pos:[0,0.53,-3.5]})); scene.add(box(5.4,0.1,1,M(0x4a4a52),{pos:[0,1.1,-3.5]}));
      for(let i=0;i<4;i++) scene.add(cyl(0.2,0.2,0.3,M([0xd93a2e,0xf2b01e,0x2f9e8f,0x6b8fd9][i]),{pos:[-1.8+i*1.2,1.32,-3.5]})); }
    else if(n==='diningRoom'){ tableSet(scene,0,-2); for(const s of[-1,1]) scene.add(box(0.55,1.0,0.55,M(0x8a5a2b),{pos:[s*1.5,0.5,-2]}));
      scene.add(ball(0.32,M(0xff8a2e),{pos:[0,1.2,-2]})); }
    else { scene.add(box(3.2,1.0,1.3,M(rich?0x7a1f4e:0x2f9e8f),{pos:[-2.4,0.65,-2.8]})); scene.add(box(3.2,1.1,0.35,M(rich?0x9a2a66:0x35b8a8),{pos:[-2.4,1.25,-3.35]}));
      tableSet(scene,1.8,-1.6); lampPost(scene,3.6,-3); if(village) scene.add(sign(['HOME'],{w:1.6,h:0.55})); if(scene.children.at(-1).position) scene.children.at(-1).position?.set?.(0,4.4,-3.95); }
  }
  return scene;
}

// ---------- camera engine ----------
export const SHOTS = {
  wide:{pos:[0,2.6,11],look:[0,1.5,-2],fov:46}, medium:{pos:[0,1.9,6.2],look:[0,1.45,0],fov:42},
  closeUp:{pos:[0.5,2.15,3.1],look:[0,1.95,0],fov:38}, extremeCloseUp:{pos:[0.25,2.25,1.9],look:[0,2.1,0],fov:36},
  overShoulder:{pos:[-1.7,2.2,3.4],look:[0.4,1.7,-1],fov:42}, lowAngle:{pos:[0,0.55,5.2],look:[0,2.0,0],fov:44},
  highAngle:{pos:[0,6.5,5.5],look:[0,0.8,-1],fov:46}, side:{pos:[5.6,1.9,1.2],look:[0,1.5,0],fov:42},
  twoShot:{pos:[0,2.0,7.2],look:[0,1.5,-0.5],fov:44}, reaction:{pos:[-0.7,2.2,2.7],look:[0,2.0,0],fov:38},
  tracking:{pos:[2.8,2.1,6.5],look:[0,1.5,0],fov:44},
};
export function applyCamera(camera, shot='medium', t=0, move='dollyIn', u=0){
  const s=SHOTS[shot]||SHOTS.medium, k=snap(Math.min(1,u*1.6));
  const pos=new THREE.Vector3(...s.pos), look=new THREE.Vector3(...s.look);
  if(move==='dollyIn') pos.lerp(look,0.16*k); else if(move==='dollyOut') pos.lerp(look,-0.14*k);
  else if(move==='panLeft') look.x-=1.6*k; else if(move==='panRight') look.x+=1.6*k;
  else if(move==='tiltUp') look.y+=1.1*k; else if(move==='orbit'){ const a=0.55*k, r=Math.hypot(pos.x,pos.z);
    pos.x=Math.sin(a)*r; pos.z=Math.cos(a)*r; }
  else if(move==='whip') look.x+= (u<0.12? (u/0.12)*2.2 : 2.2*(1-(u-0.12)/0.2));
  else if(move==='tracking'){ pos.x+=Math.sin(t*0.7)*0.7; }
  pos.x+=Math.sin(t*0.9)*0.03; pos.y+=Math.sin(t*1.3+1)*0.02; // never dead still
  camera.position.copy(pos); camera.lookAt(look); camera.fov=s.fov; camera.updateProjectionMatrix();
  return camera;
}

// ---------- script interpreter ----------
const ENV_KEYS=[[/police|sheriff|station/,'policeStation'],[/palace|king|throne|royal/,'palaceInterior'],[/bedroom|sleep|bed/,'bedroom'],
 [/kitchen|cook|food/,'kitchen'],[/market|shop|buy|sell/,'market'],[/forest|tree|jungle/,'forest'],[/garden|flower/,'garden'],
 [/field|farm|crop/,'field'],[/battle|war|soldier|army/,'battlefield'],[/city|street|traffic|car/,'cityStreet'],
 [/village|road|walk/,'villageRoad'],[/rich|mansion|gold/,'richInterior'],[/house|home|family/,'indianHouse']];
const CHAR_KEYS=[[/sheriff/,'sheriff'],[/police|officer/,'police'],[/soldier|army/,'soldier'],[/guard|palace/,'palaceGuard'],
 [/thief|steal|rob/,'thief'],[/rich|millionaire|king/,'rich'],[/poor|beggar/,'poor'],[/grandfather|old man|grandpa/,'grandfather'],
 [/grandmother|old woman|grandma/,'grandmother']];
const EXPR_KEYS=[[/surpris|shock|amazed/,'surprised'],[/angry|furious|shout/,'angry'],[/sad|cry|tears/,'sad'],
 [/scared|afraid|fear/,'scared'],[/worried|nervous|tension/,'worried'],[/laugh|funny/,'laugh'],[/happy|smile|joy/,'happy'],
 [/confused|puzzled/,'confused'],[/suspicious|doubt/,'suspicious']];
export function interpretScript(text=''){
  const s=text.toLowerCase();
  const environment=(ENV_KEYS.find(([re])=>re.test(s))||[])[1]||'villageRoad';
  const characters=[...new Set(CHAR_KEYS.filter(([re])=>re.test(s)).map(([,c])=>c))];
  if(!characters.length) characters.push('main');
  const expression=(EXPR_KEYS.find(([re])=>re.test(s))||[])[1]||'neutral';
  const lighting=/sunset|evening/.test(s)?'goldenSunset':/night|dark|midnight/.test(s)?'nightCinematic':
    /morning|sunrise/.test(s)?'softMorning':/palace|royal/.test(s)?'palace':
    /kitchen|bedroom|house|home|station/.test(s)?'warmIndoor':'brightDaylight';
  const camera=/walk|run|chase/.test(s)?'tracking':/emotional|cry|close/.test(s)?'closeUp':
    characters.length>1?'twoShot':'medium';
  return {environment,lighting,characters,expression,camera,
    newEnvironmentRule:'If script location is not in ENVIRONMENTS, build a new modelled 3D set in this style (fg/mid/bg layers) and add it to the library — never reuse a wrong flat background.'};
}
export function buildScene(scene, scriptOrConfig){
  const cfg=typeof scriptOrConfig==='string'?interpretScript(scriptOrConfig):scriptOrConfig;
  applyLighting(scene,cfg.lighting||'goldenSunset');
  buildEnvironment(scene,cfg.environment||'villageRoad');
  const chars=(cfg.characters||['main']).map((name,i)=>{
    const c=makeArchetype(name); c.root.position.set((i-((cfg.characters.length-1)/2))*1.7,0,-0.4-i*0.3);
    c.root.rotation.y=i%2? -0.25:0.25; scene.add(c.root); return c; });
  return {cfg,chars};
}
```

## V2.1 DEPTH EXPANSION (2026-12-17)
Feedback addressed: static/boring environments, missing lighting/shadow/texture/depth.
Files: engine/v2/three-engine.js, engine/v2/depth.js, engine/v2/bloom.js, demo21.html.
QA: ricksclip-v21-demo-sheet.jpg (8 panels: village sunset, resort pool, pirate ship
dusk, plaza night, castle storm, bar, outfits+hairstyles lineup, hats+weapons lineup).

### Counts
- 20 characters: main sheriff police soldier palaceGuard thief rich poor grandfather
  grandmother supporting king queen pirate clerk doctor teacher farmer shopkeeper kid
- 20 hairstyles: side bowl spiky curly long topknot tufts bun moustache beard
  sideSweep fringe mohawk ponytail pigtails braid afro buzz messy wavy
- 28 environments: previous 18 + resortPool yachtDeck pirateShip prison castleWall
  bar prizeHall bettingHall suburbStreet plazaNight
- 30 outfits (OUTFITS + applyOutfit/pulseOutfit): procedural pattern textures
  (stripes checks plaid polka floral stars hearts zigzag camo royal embroidery
  gradient denim uniform sari weave); royal/uniform/sari outfits have emissive
  glow trim + chest gem that pulses and blooms.
- 18 hats (HATS): sheriff/straw/cowboy/policeCap/helmet/crown/beanie/pirateHat/tiara
  cap bowler tophat turban chefHat partyHat graduationCap hardHat nurseCap
- 14 weapons/props (PROPS + addProp): sword shield spear bow axe staff wand umbrella
  phone moneyBag book guitar torch key (staff/wand/torch glow)

### Lighting, shadows, glow
lightingRig: hemisphere + 2048 directional shadow map (radius/bias tuned) + rim/back
light + fill + sun glow sprite + fog. lampPool: flickering point light + halo sprite.
contactShadow discs. gradeRenderer: ACES + PCFSoft shadows. makeBloom (bloom.js):
UnrealBloomPass strength 0.32 / threshold 0.88 for soft lamp/sun glow.
16 lighting presets: 10 original + SKIES sunrise sunset dusk night cloudy storm
(storm = rain + dark storm clouds, no birds).

### Textures (TEX, depth.js)
wood, brick, stone, roofTiles, grass, dirt, plaster, fabric, stripes, marble,
metal, water (animated offset shimmer), asphalt, skyGradient. Applied across
houses, roads, rooms, palace, market, cars, outfits.

### Nature types
GRASS_TYPES meadow lush dry wheat moss flowerMeadow; TREE_TYPES round pine palm
willow autumn blossom dead bamboo; ROAD_TYPES asphalt muddy granite stone dirt
cobble; CLOUD_TYPES puffy flat wispy storm sunsetTint; birds, hills, rain.

### Anti-static (call updateEnvironment(scene,t) every frame)
Swaying tree crowns/grass/plants/curtains, drifting clouds, flapping birds,
flickering lamps, water shimmer, waving flags, dust/leaves/fireflies, pulsing
string lights, fountain jet, sail/awning flap, falling rain.

### Checked tools
motion-github-repos.md + Remotion skills reviewed: 2D/video/web motion tools,
nothing for Three.js lighting. Native Three.js addons bloom used; no new installs.

### Honest limits
Low-poly modelled sets (below reference detail), face texture on sphere, viseme
lip-sync, full-frame threshold bloom, SwiftShader QA stills. Theme-only audio.


# V3 UPDATE — cinematic lighting/camera/motion + skeleton rig

## Summary
Files: engine/v2/v3.js, engine/v2/skeleton.js, demo engine/v2/demo3.html,
QA sheet workspace/your_files/recreate-any-styles/ricksclip-v3-demo-sheet.jpg (8 panels).
Lighting: godRays (additive cone/plane shader shafts), windowShafts (+dust motes),
makePostV3 = RenderPass -> UnrealBloom (threshold 0.92 selective-ish; emissiveBoost
pushes glow mats past threshold) -> BokehPass DOF (setFocus, rackFocus helper) ->
grade shader (GRADES tealOrange/golden/purpleDusk/punch/nightNeon/softPastel/
dramatic: lift/gamma/gain+sat+contrast+vignette) -> OutputPass. aoDisc/aoUnderChar
stronger contact AO (jump = shrink/fade). wetReflection = real Reflector plane +
tint overlay + ripple rings (pool/wet road). faceKeyLight = tracking spot + eye
catchlight glints + halo for close-ups.
Camera: applyCameraV3(camera,shot,t,move,u,{handheld,dutch,crane,pushIn,lookAt});
foregroundOcclusion(scene,'trunk'|'pole'|'leaves'|'arch',side).
Motion: animateV3(char,t,{action,intensity,reactAt,reactExpr,...}) actions run jump
fall dance sit kneel fight laughShake cryShake headShake nod; exprAtIntensity ladder
(angry stern->angry->furious etc); reaction delay holds neutral then snaps.
Skeleton (skeleton.js): BONES hips/spine/chest/neck/head, shoulder/elbow/wrist
(+3 finger tips/hand), hip/knee/ankle; bonePositions(char), fingerTips,
makeSkeletonDebug(scene,char) glowing bones+joint balls (QA/teaching, hide in final).
POSES 16 FK poses (surprised sad angry happy scared thinking point shrug bow
celebrate tired confident sneaky plead facepalm neutral); EXPR_POSE syncs body to
expression (surprised=head back+hands up, sad=head down+shoulders drop, angry=
fists+lean); blendPose(a,b,k) smoothstep blending; CLIPS wave clap bounce march
tiptoe stretch scratchHead thumbsUp beckon shiver (clipPose); animateRig(char,t,
{pose|clip|expr,blendTo,blendK,intensity}) + wrist micro-motion. Hand/leg/head
movement all FK through shoulder/elbow, hip/knee, headPivot.
Usage per frame: updateEnvironment(scene,t); animateV3/animateRig(...);
applyCameraV3(...); post.setFocus(rackFocus(...)) if DOF; post.render().
Audio theme-only, no SFX. Original art. Honest limits: bloom selective-ish via
threshold+emissive boost (not true selective pass), BokehPass DOF can halo on
SwiftShader, Reflector is planar only (flat pool/wet ground), skeleton is FK
(no IK solver, fingers are 3-tip fans not articulated), face still texture,
sets low-poly vs reference, SwiftShader stills softer than GPU.


## Full code: engine/v2/v3.js

```js
// RicksClip V3 — cinematic lighting / camera / motion layer on top of V2.1.
// Original code. Theme-only audio rule lives in skill docs; visuals only.
// Usage: import { makePostV3, godRays, animateV3, applyCameraV3, ... } from './v3.js';
import * as THREE from 'three';
import { EffectComposer } from 'three/addons/postprocessing/EffectComposer.js';
import { RenderPass } from 'three/addons/postprocessing/RenderPass.js';
import { UnrealBloomPass } from 'three/addons/postprocessing/UnrealBloomPass.js';
import { BokehPass } from 'three/addons/postprocessing/BokehPass.js';
import { ShaderPass } from 'three/addons/postprocessing/ShaderPass.js';
import { OutputPass } from 'three/addons/postprocessing/OutputPass.js';
import { Reflector } from 'three/addons/objects/Reflector.js';
import { animateChar, applyCamera, EXPRESSIONS } from './three-engine.js';
import { registerAnim, glowSprite } from './depth.js';

// ================= LIGHTING =================
// --- god rays / light shafts: additive transparent cones + planes, soft shader falloff
const shaftMat = (color, opacity) => new THREE.ShaderMaterial({
  transparent: true, depthWrite: false, blending: THREE.AdditiveBlending, side: THREE.DoubleSide,
  uniforms: { uColor: { value: new THREE.Color(color) }, uOpacity: { value: opacity }, uTime: { value: 0 } },
  vertexShader: `varying vec2 vUv; void main(){ vUv=uv; gl_Position=projectionMatrix*modelViewMatrix*vec4(position,1.0); }`,
  fragmentShader: `varying vec2 vUv; uniform vec3 uColor; uniform float uOpacity,uTime;
    void main(){ float edge=sin(vUv.x*3.14159); float fade=pow(vUv.y,1.6);
      float flick=0.9+0.1*sin(uTime*0.7+vUv.x*9.0);
      gl_FragColor=vec4(uColor, uOpacity*edge*fade*flick); }`,
});
export function godRays(scene, { pos = [-6, 7, -6], tilt = 0.6, count = 5, length = 13, width = 1.1,
  color = 0xffc27a, opacity = 0.16 } = {}) {
  const g = new THREE.Group(); g.position.set(...pos); g.rotation.z = tilt;
  const mats = [];
  for (let i = 0; i < count; i++) {
    const m = shaftMat(color, opacity * (0.7 + (i % 3) * 0.25)); mats.push(m);
    const plane = new THREE.Mesh(new THREE.PlaneGeometry(width * (0.7 + (i % 3) * 0.5), length, 1, 1), m);
    plane.position.set((i - (count - 1) / 2) * width * 1.15, -length / 2, -i * 0.35);
    plane.rotation.y = (i % 2 ? 0.5 : -0.2); g.add(plane);
    const cone = new THREE.Mesh(new THREE.ConeGeometry(width * 0.55, length, 18, 1, true), m);
    cone.position.copy(plane.position); cone.rotation.x = Math.PI; g.add(cone);
  }
  scene.add(g);
  registerAnim(scene, t => mats.forEach(m => m.uniforms.uTime.value = t));
  return g;
}
// window light shafts (indoor): angled bright planes from a window + dust motes inside
export function windowShafts(scene, { pos = [2.6, 2.6, -2.5], tilt = 0.85, count = 3, length = 5.5,
  color = 0xffe0b0, opacity = 0.2 } = {}) {
  const g = godRays(scene, { pos, tilt, count, length, width: 0.55, color, opacity });
  const n = 90, p = new Float32Array(n * 3);
  for (let i = 0; i < n; i++) { p[i * 3] = pos[0] - Math.random() * 3.4; p[i * 3 + 1] = 0.4 + Math.random() * 2.6; p[i * 3 + 2] = pos[2] + Math.random() * 1.6; }
  const geo = new THREE.BufferGeometry(); geo.setAttribute('position', new THREE.BufferAttribute(p, 3));
  const dust = new THREE.Points(geo, new THREE.PointsMaterial({ color: 0xfff0d0, size: 0.035, transparent: true, opacity: 0.85, depthWrite: false }));
  scene.add(dust);
  registerAnim(scene, t => { dust.position.y = Math.sin(t * 0.35) * 0.08; dust.position.x = Math.sin(t * 0.22) * 0.06; });
  return g;
}
// --- stronger AO / contact shadow: layered radial-gradient discs (multiply-ish dark)
let aoTex = null;
function aoTexture() {
  if (aoTex) return aoTex;
  const c = document.createElement('canvas'); c.width = c.height = 256; const g = c.getContext('2d');
  const gr = g.createRadialGradient(128, 128, 8, 128, 128, 128);
  gr.addColorStop(0, 'rgba(8,6,14,0.85)'); gr.addColorStop(0.45, 'rgba(8,6,14,0.5)');
  gr.addColorStop(0.78, 'rgba(8,6,14,0.18)'); gr.addColorStop(1, 'rgba(8,6,14,0)');
  g.fillStyle = gr; g.fillRect(0, 0, 256, 256);
  aoTex = new THREE.CanvasTexture(c); return aoTex;
}
export function aoDisc(scene, x, z, r = 0.85, opacity = 0.62, y = 0.02) {
  const m = new THREE.Mesh(new THREE.PlaneGeometry(r * 2, r * 2),
    new THREE.MeshBasicMaterial({ map: aoTexture(), transparent: true, opacity, depthWrite: false }));
  m.rotation.x = -Math.PI / 2; m.position.set(x, y, z); m.renderOrder = 2; scene.add(m); return m;
}
export function aoUnderChar(scene, char, r = 0.8) { // follows character (jump = shadow shrinks/fades)
  const disc = aoDisc(scene, char.root.position.x, char.root.position.z, r, 0.66);
  registerAnim(scene, () => { const h = Math.max(0, char.rig.position.y);
    disc.position.x = char.root.position.x; disc.position.z = char.root.position.z;
    const s = 1 / (1 + h * 0.55); disc.scale.setScalar(s); disc.material.opacity = 0.66 * s; });
  return disc;
}
// --- wet road / pool reflection: real planar Reflector + tinted water overlay + ripple rings
export function wetReflection(scene, { w = 9, d = 5, pos = [0, 0.03, 1.6], color = 0x35506b,
  tint = 0x2e8fd9, tintOpacity = 0.34 } = {}) {
  const refl = new Reflector(new THREE.PlaneGeometry(w, d),
    { clipBias: 0.003, textureWidth: 512, textureHeight: 512, color });
  refl.rotation.x = -Math.PI / 2; refl.position.set(...pos); scene.add(refl);
  const over = new THREE.Mesh(new THREE.PlaneGeometry(w, d),
    new THREE.MeshStandardMaterial({ color: tint, transparent: true, opacity: tintOpacity, roughness: 0.12, metalness: 0.1, depthWrite: false }));
  over.rotation.x = -Math.PI / 2; over.position.set(pos[0], pos[1] + 0.012, pos[2]); scene.add(over);
  const rings = [];
  for (let i = 0; i < 7; i++) {
    const ring = new THREE.Mesh(new THREE.RingGeometry(0.16, 0.2, 28),
      new THREE.MeshBasicMaterial({ color: 0xdff4ff, transparent: true, opacity: 0.5, depthWrite: false, side: THREE.DoubleSide }));
    ring.rotation.x = -Math.PI / 2;
    ring.position.set(pos[0] + (Math.random() - 0.5) * w * 0.8, pos[1] + 0.025, pos[2] + (Math.random() - 0.5) * d * 0.8);
    ring.userData.ph = Math.random(); scene.add(ring); rings.push(ring);
  }
  registerAnim(scene, t => rings.forEach(r => { const k = ((t * 0.45 + r.userData.ph) % 1);
    r.scale.setScalar(0.5 + k * 2.6); r.material.opacity = 0.5 * (1 - k); }));
  return refl;
}
// --- face key light + catchlights (close-ups): soft spot in front of head, tiny eye glints
export function faceKeyLight(scene, char, { color = 0xfff0d8, intensity = 14, dist = 3.2 } = {}) {
  const spot = new THREE.SpotLight(color, intensity, 9, 0.62, 0.85, 1.4);
  scene.add(spot); scene.add(spot.target);
  const glints = [];
  for (const s of [-1, 1]) {
    const glint = new THREE.Mesh(new THREE.SphereGeometry(0.028, 10, 8),
      new THREE.MeshBasicMaterial({ color: 0xffffff }));
    glint.position.set(s * 0.155, 0.1, 0.475); char.head.add(glint); glints.push(glint);
  }
  const halo = glowSprite(color, 1.3, 0.2); scene.add(halo);
  registerAnim(scene, t => {
    const hp = new THREE.Vector3(); char.head.getWorldPosition(hp);
    spot.position.set(hp.x + 1.1, hp.y + 0.9, hp.z + dist); spot.target.position.copy(hp);
    halo.position.set(hp.x + 0.55, hp.y + 0.45, hp.z + 1.15);
    const tw = 0.85 + Math.sin(t * 3.1) * 0.15; glints.forEach(g => g.scale.setScalar(tw));
  });
  return spot;
}
// --- selective-ish bloom helper: push only glow materials past the bloom threshold
export function emissiveBoost(root, boost = 2.4) {
  root.traverse(m => { const mat = m.material;
    if (mat && mat.emissive && mat.emissiveIntensity > 0.55) mat.emissiveIntensity = Math.max(mat.emissiveIntensity, boost); });
  return root;
}

// --- colour grades (LUT-style shader: lift/gamma/gain + saturation + contrast + tint + vignette)
export const GRADES = {
  tealOrange: { lift: [0.0, 0.03, 0.06], gamma: [1.02, 1.0, 0.96], gain: [1.12, 1.02, 0.9], sat: 1.22, con: 1.1, vig: 0.34 },
  golden:     { lift: [0.05, 0.02, -0.02], gamma: [1.0, 0.99, 0.94], gain: [1.14, 1.04, 0.86], sat: 1.18, con: 1.06, vig: 0.3 },
  purpleDusk: { lift: [0.04, 0.0, 0.09], gamma: [0.99, 0.97, 1.05], gain: [1.02, 0.94, 1.14], sat: 1.2, con: 1.12, vig: 0.42 },
  punch:      { lift: [0, 0, 0], gamma: [1, 1, 1], gain: [1.06, 1.06, 1.06], sat: 1.38, con: 1.14, vig: 0.26 },
  nightNeon:  { lift: [0.0, 0.02, 0.08], gamma: [0.97, 1.0, 1.06], gain: [0.96, 1.05, 1.18], sat: 1.3, con: 1.16, vig: 0.46 },
  softPastel: { lift: [0.07, 0.06, 0.07], gamma: [1.04, 1.04, 1.04], gain: [0.99, 0.99, 1.0], sat: 0.92, con: 0.96, vig: 0.18 },
  dramatic:   { lift: [-0.02, -0.02, 0.0], gamma: [0.96, 0.96, 0.98], gain: [1.1, 0.98, 0.94], sat: 1.12, con: 1.24, vig: 0.52 },
};
const GradeShader = {
  uniforms: { tDiffuse: { value: null }, uLift: { value: new THREE.Vector3() },
    uGamma: { value: new THREE.Vector3(1, 1, 1) }, uGain: { value: new THREE.Vector3(1, 1, 1) },
    uSat: { value: 1.15 }, uCon: { value: 1.08 }, uVig: { value: 0.32 } },
  vertexShader: `varying vec2 vUv; void main(){ vUv=uv; gl_Position=projectionMatrix*modelViewMatrix*vec4(position,1.0); }`,
  fragmentShader: `varying vec2 vUv; uniform sampler2D tDiffuse;
    uniform vec3 uLift,uGamma,uGain; uniform float uSat,uCon,uVig;
    void main(){ vec4 c=texture2D(tDiffuse,vUv); vec3 col=c.rgb;
      col=col*uGain+uLift; col=pow(max(col,0.0),1.0/uGamma);
      float l=dot(col,vec3(0.299,0.587,0.114)); col=mix(vec3(l),col,uSat);
      col=(col-0.5)*uCon+0.5;
      float d=distance(vUv,vec2(0.5,0.46)); col*=1.0-uVig*smoothstep(0.42,0.92,d);
      gl_FragColor=vec4(col,c.a); }`,
};
// --- full V3 post chain: render -> selective-threshold bloom -> DOF (BokehPass) -> grade -> output
export function makePostV3(renderer, scene, camera, { grade = 'golden', bloomStrength = 0.3,
  bloomThreshold = 0.92, bloomRadius = 0.55, dof = false, focus = 6.5, aperture = 0.00055, maxblur = 0.005 } = {}) {
  const size = renderer.getSize(new THREE.Vector2());
  const composer = new EffectComposer(renderer);
  composer.addPass(new RenderPass(scene, camera));
  const bloom = new UnrealBloomPass(new THREE.Vector2(size.x, size.y), bloomStrength, bloomRadius, bloomThreshold);
  composer.addPass(bloom);
  let bokeh = null;
  if (dof) { bokeh = new BokehPass(scene, camera, { focus, aperture, maxblur }); composer.addPass(bokeh); }
  const gradePass = new ShaderPass(GradeShader); composer.addPass(gradePass);
  composer.addPass(new OutputPass());
  const api = { composer, bloom, bokeh, gradePass, render: () => composer.render(),
    resize: (w, h) => composer.setSize(w, h),
    setGrade(name) { const g = GRADES[name] || GRADES.golden, u = gradePass.uniforms;
      u.uLift.value.set(...g.lift); u.uGamma.value.set(...g.gamma); u.uGain.value.set(...g.gain);
      u.uSat.value = g.sat; u.uCon.value = g.con; u.uVig.value = g.vig; return api; },
    setFocus(d) { if (bokeh) bokeh.uniforms['focus'].value = d; return api; } };
  api.setGrade(grade);
  return api;
}

// ================= CAMERA =================
// foreground occlusion props: trunk / pole / leaves / arch close to camera, frame edges
export function foregroundOcclusion(scene, kind = 'trunk', side = -1) {
  const g = new THREE.Group();
  const std = (c, r = 0.9) => new THREE.MeshStandardMaterial({ color: c, roughness: r });
  if (kind === 'trunk') {
    const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.34, 0.46, 9, 12), std(0x5e4026, 1));
    trunk.position.set(side * 2.05, 3.4, 3.4); trunk.rotation.z = side * 0.06; trunk.castShadow = true; g.add(trunk);
    for (let i = 0; i < 5; i++) { const leaf = new THREE.Mesh(new THREE.SphereGeometry(0.85, 14, 10), std(0x2f6b2e, 1));
      leaf.position.set(side * (1.7 + Math.random() * 0.9), 5.6 + Math.random() * 1.1, 3.2); leaf.scale.y = 0.62; g.add(leaf); }
  } else if (kind === 'pole') {
    const pole = new THREE.Mesh(new THREE.CylinderGeometry(0.09, 0.11, 8, 10), std(0x3a3f4a, 0.5));
    pole.position.set(side * 1.85, 3.2, 3.1); g.add(pole);
    const lamp = new THREE.Mesh(new THREE.SphereGeometry(0.17, 14, 10),
      new THREE.MeshStandardMaterial({ color: 0xffd9a8, emissive: 0xffb36b, emissiveIntensity: 2.6 }));
    lamp.position.set(side * 1.85, 5.1, 3.1); g.add(lamp);
    const halo = glowSprite(0xffc27a, 1.5, 0.7); halo.position.copy(lamp.position); g.add(halo);
  } else if (kind === 'leaves') {
    for (let i = 0; i < 9; i++) { const leaf = new THREE.Mesh(new THREE.SphereGeometry(0.42 + Math.random() * 0.3, 12, 8), std(i % 2 ? 0x3f8a3a : 0x2f6b2e, 1));
      leaf.position.set(side * (1.55 + Math.random() * 1.0), 4.3 + Math.random() * 1.7, 3.3); leaf.scale.set(1, 0.55, 0.7); g.add(leaf); }
  } else if (kind === 'arch') {
    const mat = std(0x8a6a4a, 0.95);
    for (const s of [-1, 1]) { const col = new THREE.Mesh(new THREE.BoxGeometry(0.55, 7, 0.55), mat);
      col.position.set(s * 2.25, 3.0, 3.3); col.castShadow = true; g.add(col); }
    const top = new THREE.Mesh(new THREE.BoxGeometry(5.1, 0.6, 0.6), mat); top.position.set(0, 6.1, 3.3); g.add(top);
  }
  scene.add(g);
  registerAnim(scene, t => { g.rotation.z = Math.sin(t * 0.6) * 0.004; });
  return g;
}
// rack focus helper: returns focus distance easing between two world points over u
export function rackFocus(camera, from, to, u) {
  const k = u * u * (3 - 2 * u); // smoothstep
  const a = camera.position.distanceTo(new THREE.Vector3(...from));
  const b = camera.position.distanceTo(new THREE.Vector3(...to));
  return a + (b - a) * k;
}
// V3 camera: base shot/move + handheld shake, dutch tilt, crane, slow push-in
export function applyCameraV3(camera, shot = 'medium', t = 0, move = 'dollyIn', u = 0, opts = {}) {
  applyCamera(camera, shot, t, move, u);
  const { handheld = 0, dutch = 0, crane = 0, pushIn = 0, lookAt = null } = opts;
  if (crane) { camera.position.y += crane * (u * u * (3 - 2 * u)); }
  if (pushIn) { const dir = new THREE.Vector3(); camera.getWorldDirection(dir);
    camera.position.addScaledVector(dir, pushIn * (1 - Math.pow(1 - Math.min(1, u), 2))); }
  if (lookAt) camera.lookAt(...lookAt);
  if (handheld) { // layered low-freq noise, stronger on rotation
    camera.position.x += (Math.sin(t * 2.1) + Math.sin(t * 3.7 + 1.3) * 0.6) * 0.022 * handheld;
    camera.position.y += (Math.sin(t * 2.6 + 0.7) + Math.sin(t * 4.3) * 0.5) * 0.018 * handheld;
    camera.rotation.z += Math.sin(t * 1.9 + 0.4) * 0.011 * handheld;
    camera.rotation.x += Math.sin(t * 2.3 + 2.0) * 0.008 * handheld;
  }
  if (dutch) camera.rotation.z += dutch;
  return camera;
}

// ================= MOTION / EMOTION =================
export const ACTIONS_V3 = ['run', 'jump', 'fall', 'dance', 'sit', 'kneel', 'fight',
  'laughShake', 'cryShake', 'headShake', 'nod'];
const EXPR_LADDER = { // intensity 0..1 picks milder/stronger variant
  angry: ['stern', 'angry', 'furious'], happy: ['smile', 'happy', 'laugh'],
  sad: ['disappointed', 'sad', 'sad'], worried: ['nervous', 'worried', 'scared'],
  surprised: ['confused', 'surprised', 'shocked'],
};
export function exprAtIntensity(name, intensity = 0.6) {
  const ladder = EXPR_LADDER[name]; if (!ladder) return name;
  return ladder[Math.min(2, Math.max(0, Math.round(intensity * 2)))];
}
// animateV3(char,t,p): p.action, p.intensity, p.reactAt+p.reactExpr (reaction delay),
// plus everything animateChar takes (expr, talk, walk, armL/R, look...).
export function animateV3(char, t, p = {}) {
  const intensity = p.intensity ?? 0.6;
  const pose = { ...p };
  // reaction delay: hold neutral, then snap to reaction expression at reactAt
  if (p.reactExpr != null && p.reactAt != null)
    pose.expr = t < p.reactAt ? (p.beforeExpr || 'neutral') : p.reactExpr;
  if (pose.expr) pose.expr = exprAtIntensity(pose.expr, intensity);
  const action = p.action;
  if (action === 'run') { pose.walk = 1; pose.walkRate = 1.9; }
  animateChar(char, t, pose);
  const { rig, headPivot, arms, legs, body } = char;
  rig.rotation.set(0, 0, 0);
  // emotion intensity: head/body emphasis
  const hs = 1 + (intensity - 0.5) * 0.1; char.head.scale.setScalar(hs);
  if (!action) return char;
  const ph = t * 9;
  if (action === 'run') { rig.rotation.x = 0.24; rig.position.y += Math.abs(Math.sin(ph * 1.9)) * 0.07;
    arms[0].set(Math.sin(ph * 1.9) * 0.95, -1.15, -0.3); arms[1].set(-Math.sin(ph * 1.9) * 0.95, -1.15, 0.3); }
  else if (action === 'jump') { const k = (t % 1.15) / 1.15, air = Math.sin(k * Math.PI);
    rig.position.y += air * 0.85; legs[0].set(-0.5 * air, 0.9 * air, -0.14); legs[1].set(0.35 * air, 0.7 * air, 0.14);
    arms[0].set(-2.6 * air - 0.2, -0.3, -0.55); arms[1].set(-2.6 * air - 0.2, -0.3, 0.55);
    rig.rotation.x = -0.12 * air; }
  else if (action === 'fall') { const k = Math.min(1, Math.max(0, (t - (p.fallAt ?? 0)) / 0.55));
    const e = k * k; rig.rotation.x = -1.32 * e; rig.position.y += Math.sin(k * Math.PI) * 0.22 - 0.34 * e;
    arms[0].set(-2.9 * Math.sin(Math.min(1, k * 1.4) * Math.PI * 0.5), -0.4, -0.8);
    arms[1].set(-2.9 * Math.sin(Math.min(1, k * 1.4) * Math.PI * 0.5), -0.4, 0.8);
    legs[0].set(-0.7 * e, 0.3 * e, -0.12); legs[1].set(-0.45 * e, 0.5 * e, 0.16); }
  else if (action === 'dance') { const b = Math.sin(t * 6.2);
    rig.position.y += Math.abs(Math.sin(t * 6.2)) * 0.16; rig.rotation.z = b * 0.13; rig.rotation.y = Math.sin(t * 3.1) * 0.4;
    arms[0].set(-2.4 + b * 0.7, -0.5, -0.6); arms[1].set(-2.4 - b * 0.7, -0.5, 0.6);
    legs[0].set(Math.max(0, b) * 0.55, Math.max(0, -b) * 0.6, -0.16);
    legs[1].set(Math.max(0, -b) * 0.55, Math.max(0, b) * 0.6, 0.16);
    headPivot.rotation.z += b * 0.14; }
  else if (action === 'sit') { rig.position.y -= 0.52;
    legs[0].set(-1.45, 1.5, -0.1); legs[1].set(-1.45, 1.5, 0.1);
    body.scale.y *= 0.97; }
  else if (action === 'kneel') { rig.position.y -= 0.44; rig.rotation.x = 0.1;
    legs[0].set(-1.5, 1.65, -0.08); legs[1].set(0.25, 1.5, 0.1);
    headPivot.rotation.x += 0.22; }
  else if (action === 'fight') { const punch = Math.sin(t * 7.5), guard = -1.9;
    rig.rotation.y = punch * 0.34; rig.position.y += Math.abs(Math.sin(t * 7.5)) * 0.05;
    arms[0].set(punch > 0 ? -1.55 : guard, punch > 0 ? -0.05 : -1.5, -0.22);
    arms[1].set(punch > 0 ? guard : -1.55, punch > 0 ? -1.5 : -0.05, 0.22);
    legs[0].set(-0.42, 0.35, -0.2); legs[1].set(0.38, 0.3, 0.2);
    headPivot.rotation.y += punch * 0.18; }
  else if (action === 'laughShake') { const s = Math.sin(t * 13) * 0.045 * (0.5 + intensity);
    rig.position.y += Math.abs(Math.sin(t * 13)) * 0.035; rig.rotation.x = 0.14 + s;
    headPivot.rotation.x += -0.16 + s * 1.6; body.scale.y *= 1 + Math.sin(t * 13) * 0.02; }
  else if (action === 'cryShake') { const s = Math.sin(t * 11) * 0.03 * (0.5 + intensity);
    rig.rotation.x = 0.2; headPivot.rotation.x += 0.3 + s * 1.8; headPivot.rotation.z += s;
    arms[0].set(-0.9, -2.15, -0.3); arms[1].set(-0.9, -2.15, 0.3); } // hands to face
  else if (action === 'headShake') { headPivot.rotation.y += Math.sin(t * 6.5) * 0.42 * (0.4 + intensity); }
  else if (action === 'nod') { headPivot.rotation.x += (Math.sin(t * 5.2) * 0.5 + 0.5) * 0.34 * (0.4 + intensity); }
  return char;
}
export { EXPRESSIONS };

```


## Full code: engine/v2/skeleton.js

```js
// RicksClip V3 skeleton / rig layer — bones, FK pose library, procedural clips,
// pose blending, expression-synced body language, skeleton debug view.
// Maps onto the existing ink-bean character (rig/body/headPivot/arms/legs).
import * as THREE from 'three';
import { animateChar, EXPRESSIONS } from './three-engine.js';
import { registerAnim } from './depth.js';

// Bone map: name -> how to get its world position from a character.
// hips/spine/chest/neck/head = torso chain; shoulder/elbow/wrist (+finger tips);
// hip/knee/ankle. Simple FK: limbs rotate at shoulder/hip + elbow/knee joints.
export const BONES = ['hips', 'spine', 'chest', 'neck', 'head',
  'shoulderL', 'elbowL', 'wristL', 'shoulderR', 'elbowR', 'wristR',
  'hipL', 'kneeL', 'ankleL', 'hipR', 'kneeR', 'ankleR'];
const LINKS = [['hips', 'spine'], ['spine', 'chest'], ['chest', 'neck'], ['neck', 'head'],
  ['chest', 'shoulderL'], ['shoulderL', 'elbowL'], ['elbowL', 'wristL'],
  ['chest', 'shoulderR'], ['shoulderR', 'elbowR'], ['elbowR', 'wristR'],
  ['hips', 'hipL'], ['hipL', 'kneeL'], ['kneeL', 'ankleL'],
  ['hips', 'hipR'], ['hipR', 'kneeR'], ['kneeR', 'ankleR']];
const V = () => new THREE.Vector3();
export function bonePositions(char) {
  char.root.updateWorldMatrix(true, true);
  const rigY = char.rig.position.y, base = char.root.position, s = char.root.scale.x;
  const at = (x, y, z = 0) => new THREE.Vector3(base.x + x * s, base.y + (y + rigY) * s, base.z + z * s);
  const limb = (l, len1, len2) => {
    const sh = V(); l.root.getWorldPosition(sh);
    const el = V(); l.jointB.getWorldPosition(el);
    // wrist/ankle: extend elbow->end along forearm direction
    const dir = el.clone().sub(sh).normalize();
    // forearm world dir from jointB quaternion
    const q = new THREE.Quaternion(); l.b.getWorldQuaternion(q);
    const fore = new THREE.Vector3(0, -1, 0).applyQuaternion(q);
    const end = el.clone().addScaledVector(fore, len2 * s);
    return [sh, el, end];
  };
  const [shL, elL, wrL] = limb(char.arms[0], 0.3, 0.3);
  const [shR, elR, wrR] = limb(char.arms[1], 0.3, 0.3);
  const [hpL, knL, anL] = limb(char.legs[0], 0.46, 0.46);
  const [hpR, knR, anR] = limb(char.legs[1], 0.46, 0.46);
  const head = V(); char.head.getWorldPosition(head);
  return { hips: at(0, 0.95), spine: at(0, 1.18), chest: at(0, 1.42), neck: at(0, 1.62), head,
    shoulderL: shL, elbowL: elL, wristL: wrL, shoulderR: shR, elbowR: elR, wristR: wrR,
    hipL: hpL, kneeL: knL, ankleL: anL, hipR: hpR, kneeR: knR, ankleR: anR };
}
// finger-ish tips: 3 short segments fanning from each wrist
export function fingerTips(char, side = 1) {
  const pos = bonePositions(char), wrist = side < 0 ? pos.wristL : pos.wristR;
  const elbow = side < 0 ? pos.elbowL : pos.elbowR;
  const dir = wrist.clone().sub(elbow).normalize();
  const sideV = new THREE.Vector3().crossVectors(dir, new THREE.Vector3(0, 0, 1)).normalize();
  return [-0.5, 0, 0.5].map(a => wrist.clone()
    .addScaledVector(dir, 0.11).addScaledVector(sideV, a * 0.07).add(new THREE.Vector3(0, -0.02, 0.02)));
}
// debug view: glowing bones + joint balls + finger lines, follows the character
export function makeSkeletonDebug(scene, char, { color = 0x35f2d0, jointColor = 0xffd23f } = {}) {
  const g = new THREE.Group(); scene.add(g);
  const lineGeo = new THREE.BufferGeometry();
  lineGeo.setAttribute('position', new THREE.BufferAttribute(new Float32Array((LINKS.length + 6) * 6), 3));
  const lines = new THREE.LineSegments(lineGeo,
    new THREE.LineBasicMaterial({ color, transparent: true, opacity: 0.95, depthTest: false }));
  lines.renderOrder = 99; g.add(lines);
  const joints = BONES.map(() => { const j = new THREE.Mesh(new THREE.SphereGeometry(0.045, 12, 8),
    new THREE.MeshBasicMaterial({ color: jointColor, depthTest: false })); j.renderOrder = 100; g.add(j); return j; });
  const update = () => {
    const pos = bonePositions(char), arr = lineGeo.attributes.position.array; let i = 0;
    for (const [a, b] of LINKS) { arr.set([pos[a].x, pos[a].y, pos[a].z, pos[b].x, pos[b].y, pos[b].z], i); i += 6; }
    for (const side of [-1, 1]) { const w = side < 0 ? pos.wristL : pos.wristR;
      for (const tip of fingerTips(char, side)) { arr.set([w.x, w.y, w.z, tip.x, tip.y, tip.z], i); i += 6; } }
    lineGeo.attributes.position.needsUpdate = true;
    BONES.forEach((b, k) => joints[k].position.copy(pos[b]));
  };
  registerAnim(scene, update); update();
  return { group: g, setVisible: v => g.visible = v, update };
}

// ---------- FK pose library (armL/armR = [shoulderPitch, elbowBend, shoulderSide]) ----------
export const POSES = {
  neutral:   { armL: [0.05, -0.25, -0.18], armR: [0.05, -0.25, 0.18], look: [0, 0], lean: 0, tilt: 0, rigY: 0, expr: 'neutral' },
  surprised: { armL: [-2.75, -0.35, -0.75], armR: [-2.75, -0.35, 0.75], look: [0, -0.28], lean: -0.14, tilt: 0, rigY: 0.06, expr: 'surprised' },
  sad:       { armL: [0.22, -0.12, -0.08], armR: [0.22, -0.12, 0.08], look: [0, 0.42], lean: 0.16, tilt: 0.06, rigY: -0.07, expr: 'sad' },
  angry:     { armL: [-0.85, -1.65, -0.42], armR: [-0.85, -1.65, 0.42], look: [0, 0.1], lean: 0.24, tilt: 0, rigY: -0.02, expr: 'angry' },
  happy:     { armL: [-2.5, -0.4, -0.65], armR: [-2.5, -0.4, 0.65], look: [0, -0.16], lean: -0.06, tilt: 0.08, rigY: 0.05, expr: 'happy' },
  scared:    { armL: [-1.5, -2.2, -0.3], armR: [-1.5, -2.2, 0.3], look: [0.3, 0.12], lean: -0.18, tilt: -0.1, rigY: -0.09, expr: 'scared' },
  thinking:  { armL: [-0.5, -2.35, -0.25], armR: [0.15, -0.9, 0.35], look: [0.45, -0.2], lean: 0.05, tilt: 0.16, rigY: 0, expr: 'confused' },
  point:     { armL: [0.1, -0.3, -0.2], armR: [-1.5, -0.05, 0.12], look: [0.2, -0.05], lean: 0.08, tilt: 0, rigY: 0, expr: 'serious' },
  shrug:     { armL: [-0.55, -0.55, -1.05], armR: [-0.55, -0.55, 1.05], look: [0, -0.08], lean: -0.03, tilt: 0.18, rigY: 0.03, expr: 'confused' },
  bow:       { armL: [0.35, -0.15, -0.3], armR: [-0.7, -1.9, 0.3], look: [0, 0.55], lean: 0.55, tilt: 0, rigY: -0.05, expr: 'smile' },
  celebrate: { armL: [-3.0, -0.25, -0.5], armR: [-3.0, -0.25, 0.5], look: [0, -0.3], lean: -0.1, tilt: -0.08, rigY: 0.1, expr: 'laugh' },
  tired:     { armL: [0.3, -0.1, -0.06], armR: [0.3, -0.1, 0.06], look: [0, 0.3], lean: 0.2, tilt: 0.12, rigY: -0.1, expr: 'sleepy' },
  confident: { armL: [-0.25, -2.0, -0.85], armR: [-0.25, -2.0, 0.85], look: [0, -0.12], lean: -0.07, tilt: -0.05, rigY: 0.02, expr: 'smug' },
  sneaky:    { armL: [-0.95, -1.7, -0.35], armR: [-0.95, -1.7, 0.35], look: [-0.55, 0.15], lean: 0.32, tilt: 0.1, rigY: -0.14, expr: 'suspicious' },
  plead:     { armL: [-1.25, -0.55, -0.14], armR: [-1.25, -0.55, 0.14], look: [0, -0.22], lean: 0.12, tilt: 0.1, rigY: -0.04, expr: 'worried' },
  facepalm:  { armL: [0.15, -0.3, -0.2], armR: [-1.65, -2.45, 0.18], look: [0, 0.34], lean: 0.14, tilt: -0.12, rigY: -0.04, expr: 'disappointed' },
};
// expression -> synced body pose (surprised=head back+hands up, sad=head down+shoulders drop...)
export const EXPR_POSE = { surprised: 'surprised', shocked: 'surprised', sad: 'sad', disappointed: 'sad',
  angry: 'angry', furious: 'angry', happy: 'happy', laugh: 'celebrate', scared: 'scared',
  worried: 'plead', nervous: 'plead', confused: 'thinking', suspicious: 'sneaky',
  serious: 'point', smile: 'neutral', neutral: 'neutral', sleepy: 'tired', smug: 'confident' };
const lerp = (a, b, k) => a + (b - a) * k;
const lerpArr = (a, b, k) => a.map((v, i) => lerp(v, b[i], k));
export function blendPose(a, b, k) { // pose blending between any two pose objects
  const A = typeof a === 'string' ? POSES[a] : a, B = typeof b === 'string' ? POSES[b] : b;
  k = Math.min(1, Math.max(0, k)); const e = k * k * (3 - 2 * k);
  return { armL: lerpArr(A.armL, B.armL, e), armR: lerpArr(A.armR, B.armR, e),
    look: lerpArr(A.look, B.look, e), lean: lerp(A.lean, B.lean, e),
    tilt: lerp(A.tilt, B.tilt, e), rigY: lerp(A.rigY, B.rigY, e),
    legL: lerpArr(A.legL || [0, 0, -0.06], B.legL || [0, 0, -0.06], e),
    legR: lerpArr(A.legR || [0, 0, 0.06], B.legR || [0, 0, 0.06], e),
    expr: k < 0.5 ? A.expr : B.expr };
}
// procedural animation clips: clipPose(name,t) -> pose object (blendable)
export const CLIPS = ['wave', 'clap', 'bounce', 'march', 'tiptoe', 'stretch', 'scratchHead', 'thumbsUp', 'beckon', 'shiver'];
export function clipPose(name, t) {
  const base = { ...POSES.neutral };
  if (name === 'wave') return { ...base, armR: [-2.65, -0.35 + Math.sin(t * 9) * 0.55, 0.55], tilt: 0.1, expr: 'happy' };
  if (name === 'clap') { const c = Math.sin(t * 10) * 0.16;
    return { ...base, armL: [-1.35, -0.45, -0.12 - c], armR: [-1.35, -0.45, 0.12 + c], rigY: Math.abs(Math.sin(t * 10)) * 0.03, expr: 'happy' }; }
  if (name === 'bounce') return { ...base, rigY: Math.abs(Math.sin(t * 7)) * 0.14,
    armL: [-0.6 - Math.sin(t * 7) * 0.5, -0.6, -0.5], armR: [-0.6 + Math.sin(t * 7) * 0.5, -0.6, 0.5], expr: 'grin' };
  if (name === 'march') { const s = Math.sin(t * 8);
    return { ...base, legL: [s * 0.85, Math.max(0, -Math.cos(t * 8)) * 0.9, -0.08],
      legR: [-s * 0.85, Math.max(0, Math.cos(t * 8)) * 0.9, 0.08],
      armL: [-s * 0.8, -0.5, -0.25], armR: [s * 0.8, -0.5, 0.25], lean: 0.06, expr: 'serious' }; }
  if (name === 'tiptoe') { const s = Math.sin(t * 5.5);
    return { ...POSES.sneaky, rigY: -0.05 + Math.abs(Math.cos(t * 5.5)) * 0.05,
      legL: [s * 0.4, Math.max(0, -s) * 0.7, -0.06], legR: [-s * 0.4, Math.max(0, s) * 0.7, 0.06] }; }
  if (name === 'stretch') { const k = (Math.sin(t * 1.8) + 1) / 2;
    return blendPose('neutral', { armL: [-3.05, -0.15, -0.3], armR: [-3.05, -0.15, 0.3],
      look: [0, -0.35], lean: -0.16, tilt: Math.sin(t * 1.8) * 0.14, rigY: 0.07, expr: 'sleepy' }, k); }
  if (name === 'scratchHead') return { ...POSES.thinking,
    armR: [-2.5, -2.5 + Math.sin(t * 11) * 0.28, 0.5], expr: 'confused' };
  if (name === 'thumbsUp') return { ...base, armR: [-1.15, -1.35, 0.3], tilt: -0.08, expr: 'grin' };
  if (name === 'beckon') return { ...base, armR: [-1.4, -0.5 - (Math.sin(t * 6) * 0.5 + 0.5) * 1.1, 0.25], lean: 0.1, expr: 'smile' };
  if (name === 'shiver') { const s = Math.sin(t * 26) * 0.035;
    return { ...POSES.scared, rigY: -0.08 + s, tilt: s * 2.2,
      armL: [-0.7, -2.3, -0.55], armR: [-0.7, -2.3, 0.55] }; }
  return base;
}
// animateRig(char,t,p): p.pose (name), p.blendTo+p.blendK, p.clip, p.expr (auto body-sync
// unless p.pose given), p.intensity scales pose amplitude, plus animateChar fields.
export function animateRig(char, t, p = {}) {
  const intensity = p.intensity ?? 0.75;
  let poseName = p.pose || (p.expr && EXPR_POSE[p.expr]) || 'neutral';
  let pose = POSES[poseName] || POSES.neutral;
  if (p.clip) pose = clipPose(p.clip, t);
  if (p.blendTo) pose = blendPose(pose, p.blendTo, p.blendK ?? 0.5);
  pose = blendPose(POSES.neutral, pose, 0.35 + intensity * 0.65); // intensity = amplitude
  animateChar(char, t, { ...p, expr: p.expr || pose.expr,
    armL: pose.armL, armR: pose.armR, look: p.look || pose.look, tilt: pose.tilt });
  char.rig.rotation.x = pose.lean; char.rig.position.y += pose.rigY;
  if (pose.legL) { char.legs[0].set(...pose.legL); char.legs[1].set(...pose.legR); }
  // hand micro-motion: wrist flicker so hands never look frozen
  char.arms[0].b.rotation.z = Math.sin(t * 3.3) * 0.06;
  char.arms[1].b.rotation.z = Math.sin(t * 3.3 + 1.7) * 0.06;
  return char;
}
export { EXPRESSIONS };

```

---

## V4 Face Parts (2026-12-17) — eyes / brows / mouths library

From 5 reference screenshots (shape language only, original code-drawn art):
big round ink-ring eyes, half-lidded smug eyes, squeeze `>_<` pain eyes,
closed happy arcs, toothy grin, gritted teeth, small-o surprise.

Code: `engine/v2/face-v4.js`, integrated into `three-engine.js`
(`char.setFaceV4(spec)`, `animateChar(char,t,{face:'pain'})`, blink-aware).

- **16 eye types:** roundWide, halfLidded, squeeze, dot, ringPupil, sideLook,
  closedHappy, teary, star, sleepy, angrySlit, shocked, spiral, heart, wink, uneven
- **12 brow types:** raised, worried, angryV, flat, oneRaised, thick, thin,
  arched, sad, determined, zigzag, none
- **14 mouth types:** toothyGrin, smallO, gritted, smirk, openLaugh, flat,
  wavy, frown, tongue, whistle, smile, cat, buckTeeth, drool
- **28 presets:** neutral, happy, grin, smug, driverSmug, pain, headache,
  shocked, caught, worried, nervous, sad, crying, angry, furious, stern,
  skeptic, suspicious, starStruck, inLove, dizzy, sleepy, cheeky, innocent,
  proud, pleading, goofy, determined
- Extras: blush, sweat, tear, purple anger tint, vein, painMarks, sparkle,
  mustache, glasses, look offset `[x,y]`.

Usage:
```js
char.setFaceV4('pain');                                   // preset
char.setFaceV4({eyes:'star',brows:'raised',mouth:'toothyGrin'}); // custom mix
animateChar(char,t,{face:'smug',walk:1});                 // per-frame + blink
```
QA sheet: `ricksclip-v4-face-sheet.jpg` (24 faces rendered + inspected).
// RicksClip V4 face parts — original code-drawn eyes / brows / mouths.
// Reference screenshots were used only to study shape language (big round eyes,
// thick ink outlines, squeeze >_< pain eyes, half-lidded smug eyes, toothy grin,
// gritted teeth, small-o surprise). No reference frame is copied or shipped.
// Face texture layout matches lib/characters.js: 1024x640 canvas on the front
// half of the head sphere, so V4 faces drop onto every existing archetype.
import * as THREE from 'three';

export const EYE_TYPES = [
  'roundWide',    // big white circle, ink ring, centred pupil (prize-counter grin)
  'halfLidded',   // flat lid line + low pupil = smug / unimpressed (car driver)
  'squeeze',      // >_< squeezed shut (headache / pain / effort)
  'dot',          // plain ink dot/oval (neutral default)
  'ringPupil',    // white eye, hollow ring pupil (excited / scheming)
  'sideLook',     // pupils pushed sideways (suspicious / listening)
  'closedHappy',  // ^ ^ happy arcs (shopkeeper girl)
  'teary',        // glossy wide eye + tear welling (sad / pleading)
  'star',         // star pupils (star-struck / prize / money)
  'sleepy',       // heavy lid, low slit pupil, lash ticks
  'angrySlit',    // slanted slit under a hard lid (furious)
  'shocked',      // huge white, tiny pin pupil (shock / caught)
  'spiral',       // spiral pupils (dizzy / hypnotised / confused)
  'heart',        // heart pupils (in love / favourite thing)
  'wink',         // one dot eye, one happy arc (cheeky)
  'uneven',       // one wide, one dot (skeptic / "really?")
]; // 16

export const BROW_TYPES = [
  'raised',     // both high arcs (surprise / delight)
  'worried',    // inner ends up, outer down (worry / pleading)
  'angryV',     // steep V toward nose (anger)
  'flat',       // straight neutral bars
  'oneRaised',  // one flat, one arched high (skeptic / smug)
  'thick',      // extra-thick straight bars (stern / dad energy)
  'thin',       // fine elegant arcs (queen / calm)
  'arched',     // high soft arches (happy / proud)
  'sad',        // inner-up soft slope + droop (sad / disappointed)
  'determined', // low, slightly angled, close to eyes (focus / hero)
  'zigzag',     // wobbly zigzag (nervous / headache)
  'none',       // no brows (baby / blank shock)
]; // 12

export const MOUTH_TYPES = [
  'toothyGrin', // wide grin with tooth grid (excited / scheming)
  'smallO',     // tiny round o (surprise / caught)
  'gritted',    // clenched teeth box (pain / effort / anger)
  'smirk',      // one-side lifted smirk (smug)
  'openLaugh',  // big open laugh + tongue (joy)
  'flat',       // straight line (deadpan)
  'wavy',       // wavy nervous line (anxious / sick)
  'frown',      // downturned arc (sad)
  'tongue',     // smile + tongue sticking out (playful / yuck)
  'whistle',    // small pursed circle offset (whistling / innocent)
  'smile',      // simple upturned arc (content)
  'cat',        // ω cat mouth (cute / pleased)
  'buckTeeth',  // smile with two front teeth (kid / goofy)
  'drool',      // open smile + drool drop (hungry / sleepy)
]; // 14

// Expression presets = eye + brow + mouth (+ extras). Mix freely:
// setFaceV4(char, {eyes:'star', brows:'raised', mouth:'toothyGrin'})
export const FACE_PRESETS_V4 = {
  neutral:      { eyes:'dot',         brows:'flat',       mouth:'flat' },
  happy:        { eyes:'closedHappy', brows:'arched',     mouth:'openLaugh', blush:true },
  grin:         { eyes:'ringPupil',   brows:'raised',     mouth:'toothyGrin' },
  smug:         { eyes:'halfLidded',  brows:'oneRaised',  mouth:'smirk' },
  driverSmug:   { eyes:'halfLidded',  brows:'determined', mouth:'toothyGrin' },
  pain:         { eyes:'squeeze',     brows:'zigzag',     mouth:'gritted', painMarks:true, sweat:true },
  headache:     { eyes:'squeeze',     brows:'angryV',     mouth:'gritted', painMarks:true },
  shocked:      { eyes:'shocked',     brows:'raised',     mouth:'smallO' },
  caught:       { eyes:'roundWide',   brows:'raised',     mouth:'smallO', sweat:true },
  worried:      { eyes:'roundWide',   brows:'worried',    mouth:'wavy', sweat:true },
  nervous:      { eyes:'sideLook',    brows:'worried',    mouth:'gritted', sweat:true },
  sad:          { eyes:'teary',       brows:'sad',        mouth:'frown', tear:true },
  crying:       { eyes:'squeeze',     brows:'sad',        mouth:'wavy', tear:true, blush:true },
  angry:        { eyes:'angrySlit',   brows:'angryV',     mouth:'gritted' },
  furious:      { eyes:'angrySlit',   brows:'thick',      mouth:'gritted', purple:true, vein:true },
  stern:        { eyes:'dot',         brows:'thick',      mouth:'flat' },
  skeptic:      { eyes:'uneven',      brows:'oneRaised',  mouth:'flat' },
  suspicious:   { eyes:'sideLook',    brows:'determined', mouth:'flat' },
  starStruck:   { eyes:'star',        brows:'raised',     mouth:'openLaugh', sparkle:true },
  inLove:       { eyes:'heart',       brows:'arched',     mouth:'cat', blush:true },
  dizzy:        { eyes:'spiral',      brows:'zigzag',     mouth:'wavy' },
  sleepy:       { eyes:'sleepy',      brows:'flat',       mouth:'drool' },
  cheeky:       { eyes:'wink',        brows:'oneRaised',  mouth:'tongue' },
  innocent:     { eyes:'roundWide',   brows:'arched',     mouth:'whistle' },
  proud:        { eyes:'closedHappy', brows:'determined', mouth:'smirk' },
  pleading:     { eyes:'teary',       brows:'worried',    mouth:'smallO', blush:true },
  goofy:        { eyes:'uneven',      brows:'raised',     mouth:'buckTeeth' },
  determined:   { eyes:'dot',         brows:'determined', mouth:'gritted' },
}; // 28 presets

const FW = 1024, FH = 640, INK = '#16141a';

function drawEye(g, type, x, y, s, look) {
  const lx = look[0] * 16, ly = look[1] * 10;
  g.lineWidth = 12; g.strokeStyle = INK; g.fillStyle = INK;
  const white = (r) => { g.fillStyle = '#fff'; g.beginPath(); g.arc(x, y, r, 0, 7); g.fill();
    g.lineWidth = 11; g.stroke(); g.fillStyle = INK; };
  const pupil = (px, py, r) => { g.beginPath(); g.arc(px, py, r, 0, 7); g.fill();
    g.fillStyle = '#fff'; g.beginPath(); g.arc(px - r * 0.35, py - r * 0.35, r * 0.32, 0, 7); g.fill(); g.fillStyle = INK; };
  switch (type) {
    case 'dot': g.beginPath(); g.ellipse(x + lx, y + ly, 15, 22, 0, 0, 7); g.fill(); break;
    case 'roundWide': white(47); pupil(x + lx, y + 3 + ly, 16); break;
    case 'ringPupil': white(47); g.lineWidth = 10; g.beginPath(); g.arc(x + lx, y + ly, 19, 0, 7); g.stroke();
      g.beginPath(); g.arc(x + lx, y + ly, 6, 0, 7); g.fill(); break;
    case 'shocked': white(52); pupil(x + lx * 0.4, y + ly * 0.4, 7); break;
    case 'sideLook': white(45); pupil(x + 24 + lx * 0.3, y + 2 + ly, 15); break;
    case 'halfLidded': white(44);
      g.fillStyle = '#f6f3ec'; g.fillRect(x - 46, y - 46, 92, 34); // lid block
      g.lineWidth = 13; g.beginPath(); g.moveTo(x - 44, y - 12); g.lineTo(x + 44, y - 12); g.stroke();
      pupil(x + lx, y + 16 + ly, 13); break;
    case 'sleepy': g.lineWidth = 13; g.beginPath(); g.arc(x, y - 16, 34, Math.PI * 0.15, Math.PI * 0.85); g.stroke();
      g.beginPath(); g.ellipse(x + lx, y + 12, 13, 7, 0, 0, 7); g.fill();
      g.lineWidth = 8; for (const d of [-22, 0, 22]) { g.beginPath();
        g.moveTo(x + d, y + 22); g.lineTo(x + d * 1.25, y + 36); g.stroke(); } break;
    case 'squeeze': g.lineWidth = 16; g.beginPath(); // > or <
      g.moveTo(x - s * 34, y - 30); g.lineTo(x + s * 26, y); g.lineTo(x - s * 34, y + 30); g.stroke(); break;
    case 'closedHappy': g.lineWidth = 14; g.beginPath();
      g.arc(x, y + 16, 32, Math.PI * 1.1, Math.PI * 1.9); g.stroke(); break;
    case 'teary': white(46); pupil(x + lx, y + 6 + ly, 17);
      g.fillStyle = 'rgba(140,200,255,0.85)'; g.beginPath();
      g.ellipse(x, y + 30, 34, 13, 0, 0, Math.PI); g.fill(); g.fillStyle = INK;
      g.fillStyle = '#fff'; g.beginPath(); g.arc(x - 14, y - 12, 8, 0, 7); g.fill(); g.fillStyle = INK; break;
    case 'star': white(46); g.fillStyle = '#f2b01e'; g.beginPath();
      for (let k = 0; k < 10; k++) { const r = k % 2 ? 11 : 26, a = k * Math.PI / 5 - Math.PI / 2;
        g[k ? 'lineTo' : 'moveTo'](x + lx + Math.cos(a) * r, y + ly + Math.sin(a) * r); }
      g.closePath(); g.fill(); g.lineWidth = 6; g.stroke(); g.fillStyle = INK; break;
    case 'heart': white(46); g.fillStyle = '#e83a6b'; g.beginPath();
      const hx = x + lx, hy = y + ly;
      g.moveTo(hx, hy + 22); g.bezierCurveTo(hx - 34, hy - 2, hx - 16, hy - 28, hx, hy - 10);
      g.bezierCurveTo(hx + 16, hy - 28, hx + 34, hy - 2, hx, hy + 22); g.fill();
      g.lineWidth = 6; g.stroke(); g.fillStyle = INK; break;
    case 'spiral': white(46); g.lineWidth = 8; g.beginPath();
      for (let a = 0; a < Math.PI * 5; a += 0.25) { const r = 3 + a * 2.1;
        const px = x + Math.cos(a) * r, py = y + Math.sin(a) * r;
        a === 0 ? g.moveTo(px, py) : g.lineTo(px, py); } g.stroke(); break;
    case 'angrySlit': g.lineWidth = 15; g.beginPath();
      g.moveTo(x - s * 40, y - 22); g.lineTo(x + s * 38, y + 6); g.stroke();
      g.beginPath(); g.ellipse(x + lx, y + 16, 12, 9, 0, 0, 7); g.fill(); break;
    case 'wink': if (s < 0) { g.beginPath(); g.ellipse(x + lx, y + ly, 15, 22, 0, 0, 7); g.fill(); }
      else { g.lineWidth = 14; g.beginPath(); g.arc(x, y + 16, 32, Math.PI * 1.1, Math.PI * 1.9); g.stroke(); } break;
    case 'uneven': if (s < 0) { white(48); pupil(x + lx, y + ly, 15); }
      else { g.beginPath(); g.ellipse(x + lx, y + ly, 13, 19, 0, 0, 7); g.fill(); } break;
    default: g.beginPath(); g.ellipse(x, y, 15, 22, 0, 0, 7); g.fill();
  }
}

function drawBrow(g, type, x, y, s) {
  if (type === 'none') return;
  g.strokeStyle = INK; g.lineCap = 'round';
  g.lineWidth = type === 'thick' ? 26 : type === 'thin' ? 8 : 15;
  const line = (pts) => { g.beginPath(); pts.forEach(([px, py], i) =>
    i ? g.lineTo(px, py) : g.moveTo(px, py)); g.stroke(); };
  const arc = (lift, droop = 0) => { g.beginPath(); g.moveTo(x - 36, y + droop);
    g.quadraticCurveTo(x, y - lift, x + 36, y + droop); g.stroke(); };
  switch (type) {
    case 'flat': line([[x - 36, y], [x + 36, y]]); break;
    case 'thick': line([[x - 38, y], [x + 38, y]]); break;
    case 'thin': arc(20); break;
    case 'raised': arc(30, -14); break;
    case 'arched': arc(26, -4); break;
    case 'worried': line([[x - s * 38, y + 14], [x + s * 34, y - 18]]); break; // inner end up
    case 'sad': g.beginPath(); g.moveTo(x - s * 38, y + 16);
      g.quadraticCurveTo(x, y - 16, x + s * 34, y - 12); g.stroke(); break;
    case 'angryV': line([[x - s * 40, y - 20], [x + s * 36, y + 18]]); break; // inner end down
    case 'determined': line([[x - s * 38, y - 6], [x + s * 36, y + 12]]); break;
    case 'oneRaised': if (s < 0) line([[x - 36, y + 8], [x + 36, y + 8]]); else arc(34, -16); break;
    case 'zigzag': line([[x - 38, y], [x - 19, y - 14], [x, y + 4], [x + 19, y - 14], [x + 38, y]]); break;
    default: line([[x - 36, y], [x + 36, y]]);
  }
}

function drawMouth(g, type, cx, my) {
  g.strokeStyle = INK; g.fillStyle = INK; g.lineWidth = 12; g.lineCap = 'round'; g.lineJoin = 'round';
  const teethBox = (w, h, cols, rows) => {
    g.fillStyle = '#fff'; g.beginPath(); g.roundRect(cx - w / 2, my - h / 2, w, h, 16); g.fill();
    g.lineWidth = 10; g.stroke(); g.lineWidth = 6; g.beginPath();
    for (let i = 1; i < rows; i++) { g.moveTo(cx - w / 2, my - h / 2 + i * h / rows);
      g.lineTo(cx + w / 2, my - h / 2 + i * h / rows); }
    for (let i = 1; i < cols; i++) { g.moveTo(cx - w / 2 + i * w / cols, my - h / 2);
      g.lineTo(cx - w / 2 + i * w / cols, my + h / 2); }
    g.stroke(); g.fillStyle = INK; };
  switch (type) {
    case 'flat': g.beginPath(); g.moveTo(cx - 36, my); g.lineTo(cx + 36, my); g.stroke(); break;
    case 'smile': g.beginPath(); g.arc(cx, my - 28, 44, Math.PI * 0.18, Math.PI * 0.82); g.stroke(); break;
    case 'frown': g.beginPath(); g.arc(cx, my + 38, 40, Math.PI * 1.2, Math.PI * 1.8); g.stroke(); break;
    case 'smirk': g.beginPath(); g.moveTo(cx - 34, my + 8);
      g.quadraticCurveTo(cx + 8, my + 12, cx + 44, my - 16); g.stroke();
      g.beginPath(); g.moveTo(cx + 44, my - 16); g.lineTo(cx + 38, my - 2); g.stroke(); break;
    case 'smallO': g.fillStyle = '#2a1416'; g.beginPath(); g.ellipse(cx, my, 19, 25, 0, 0, 7); g.fill(); g.stroke(); break;
    case 'whistle': g.fillStyle = '#2a1416'; g.beginPath(); g.ellipse(cx + 22, my, 15, 15, 0, 0, 7); g.fill(); g.stroke();
      g.lineWidth = 7; g.beginPath(); g.arc(cx + 52, my - 26, 12, Math.PI * 0.9, Math.PI * 1.9); g.stroke();
      g.beginPath(); g.arc(cx + 74, my - 44, 9, Math.PI * 0.9, Math.PI * 1.9); g.stroke(); break;
    case 'wavy': g.beginPath(); g.moveTo(cx - 44, my);
      for (let i = 0; i <= 8; i++) g.lineTo(cx - 44 + i * 11, my + (i % 2 ? -8 : 8)); g.stroke(); break;
    case 'toothyGrin': { // wide grin: curved tooth band
      g.fillStyle = '#fff'; g.beginPath();
      g.moveTo(cx - 80, my - 26); g.quadraticCurveTo(cx, my + 74, cx + 80, my - 26);
      g.quadraticCurveTo(cx, my + 4, cx - 80, my - 26); g.closePath(); g.fill();
      g.lineWidth = 10; g.stroke(); g.lineWidth = 6; g.beginPath();
      for (let i = 1; i < 5; i++) { const px = cx - 80 + i * 32;
        g.moveTo(px, my - 12 + Math.abs(i - 2.5) * 3); g.lineTo(px, my + 26 - Math.abs(i - 2.5) * 7); }
      g.moveTo(cx - 72, my + 10); g.quadraticCurveTo(cx, my + 38, cx + 72, my + 10); g.stroke();
      g.fillStyle = INK; break; }
    case 'gritted': teethBox(108, 54, 5, 2); break;
    case 'buckTeeth': g.beginPath(); g.arc(cx, my - 30, 46, Math.PI * 0.15, Math.PI * 0.85); g.stroke();
      g.fillStyle = '#fff'; g.beginPath(); g.roundRect(cx - 24, my + 2, 48, 34, 6); g.fill();
      g.lineWidth = 8; g.stroke(); g.beginPath(); g.moveTo(cx, my + 2); g.lineTo(cx, my + 36); g.stroke();
      g.fillStyle = INK; break;
    case 'openLaugh': g.fillStyle = '#3a1a1e'; g.beginPath();
      g.moveTo(cx - 72, my - 20); g.quadraticCurveTo(cx, my + 118, cx + 72, my - 20);
      g.closePath(); g.fill(); g.stroke();
      g.fillStyle = '#fff'; g.fillRect(cx - 60, my - 20, 120, 18);
      g.fillStyle = '#e86a7a'; g.beginPath(); g.ellipse(cx, my + 38, 28, 13, 0, 0, 7); g.fill();
      g.fillStyle = INK; break;
    case 'tongue': g.beginPath(); g.arc(cx, my - 28, 46, Math.PI * 0.15, Math.PI * 0.85); g.stroke();
      g.fillStyle = '#ff8aa8'; g.beginPath(); g.ellipse(cx + 14, my + 26, 20, 26, 0.15, 0, 7); g.fill();
      g.lineWidth = 8; g.stroke(); g.beginPath(); g.moveTo(cx + 14, my + 8); g.lineTo(cx + 16, my + 40); g.stroke();
      g.fillStyle = INK; break;
    case 'cat': g.lineWidth = 11; g.beginPath();
      g.arc(cx - 22, my - 12, 22, Math.PI * 0.1, Math.PI * 0.9);
      g.arc(cx + 22, my - 12, 22, Math.PI * 0.1, Math.PI * 0.9); g.stroke(); break;
    case 'drool': g.beginPath(); g.arc(cx, my - 26, 42, Math.PI * 0.18, Math.PI * 0.82); g.stroke();
      g.fillStyle = '#a9dcff'; g.beginPath();
      g.moveTo(cx + 34, my + 14); g.quadraticCurveTo(cx + 52, my + 44, cx + 34, my + 54);
      g.quadraticCurveTo(cx + 16, my + 44, cx + 34, my + 14); g.fill();
      g.lineWidth = 6; g.stroke(); g.fillStyle = INK; break;
    default: g.beginPath(); g.moveTo(cx - 36, my); g.lineTo(cx + 36, my); g.stroke();
  }
}

// Draw a full face onto a fresh 1024x640 canvas. spec: preset name or
// {eyes,brows,mouth,look:[x,y],blush,sweat,tear,purple,vein,painMarks,sparkle,mustache,glasses}
export function drawFaceCanvasV4(spec = {}) {
  const p = typeof spec === 'string' ? (FACE_PRESETS_V4[spec] || FACE_PRESETS_V4.neutral) : spec;
  const look = p.look || [0, 0];
  const c = document.createElement('canvas'); c.width = FW; c.height = FH;
  const g = c.getContext('2d');
  const cx = FW / 2, cy = FH * 0.47, ex = 92;
  g.lineCap = 'round'; g.lineJoin = 'round';
  if (p.purple) { const gr = g.createLinearGradient(0, FH * 0.3, 0, FH);
    gr.addColorStop(0, 'rgba(120,40,170,0)'); gr.addColorStop(0.3, 'rgba(120,40,170,0.95)');
    gr.addColorStop(1, 'rgba(110,30,160,1)'); g.fillStyle = gr; g.fillRect(0, 0, FW, FH); }
  if (p.blush) { g.fillStyle = 'rgba(255,120,140,0.4)';
    for (const s of [-1, 1]) { g.beginPath(); g.ellipse(cx + s * 158, cy + 66, 46, 23, 0, 0, 7); g.fill();
      g.strokeStyle = 'rgba(220,80,110,0.55)'; g.lineWidth = 5;
      for (let i = -1; i <= 1; i++) { g.beginPath();
        g.moveTo(cx + s * 158 + i * 20 - 9, cy + 56); g.lineTo(cx + s * 158 + i * 20 + 9, cy + 76); g.stroke(); } } }
  for (const s of [-1, 1]) drawEye(g, p.eyes || 'dot', cx + s * ex, cy, s, look);
  const browY = cy - (['roundWide','ringPupil','shocked','teary','star','heart','spiral','sideLook'].includes(p.eyes) ? 84 : 62);
  for (const s of [-1, 1]) drawBrow(g, p.brows || 'flat', cx + s * ex, browY, s);
  drawMouth(g, p.mouth || 'flat', cx, cy + 114);
  // extras
  g.strokeStyle = INK; g.fillStyle = INK;
  if (p.mustache) { g.beginPath(); for (const s of [-1, 1]) {
    g.moveTo(cx, cy + 88); g.bezierCurveTo(cx + s * 30, cy + 64, cx + s * 72, cy + 84, cx + s * 66, cy + 114);
    g.bezierCurveTo(cx + s * 50, cy + 96, cx + s * 20, cy + 98, cx, cy + 96); } g.fill(); }
  if (p.glasses) { g.lineWidth = 9; for (const s of [-1, 1]) {
      g.beginPath(); g.arc(cx + s * ex, cy, 54, 0, 7); g.stroke(); }
    g.beginPath(); g.moveTo(cx - 40, cy); g.lineTo(cx + 40, cy); g.stroke(); }
  if (p.sweat) { const x = cx + 252, y = cy - 118; g.fillStyle = '#a9dcff'; g.beginPath();
    g.moveTo(x, y - 48); g.quadraticCurveTo(x + 36, y + 8, x, y + 24);
    g.quadraticCurveTo(x - 36, y + 8, x, y - 48); g.fill(); g.lineWidth = 7; g.stroke(); }
  if (p.tear) for (const s of [-1, 1]) { const x = cx + s * (ex + 44), y = cy + 52;
    g.fillStyle = '#a9dcff'; g.beginPath(); g.moveTo(x, y - 34);
    g.quadraticCurveTo(x + 26, y + 8, x, y + 18); g.quadraticCurveTo(x - 26, y + 8, x, y - 34);
    g.fill(); g.lineWidth = 6; g.stroke(); }
  if (p.vein) { g.strokeStyle = '#c22a4e'; g.lineWidth = 9; const x = cx + 196, y = cy - 150;
    g.beginPath(); g.moveTo(x - 26, y); g.quadraticCurveTo(x, y - 22, x + 26, y);
    g.moveTo(x, y - 26); g.quadraticCurveTo(x + 8, y, x, y + 26); g.stroke(); }
  if (p.painMarks) { g.strokeStyle = '#e83a2e'; g.lineWidth = 15;
    for (const [dx, dy, a] of [[210, -150, -0.5], [262, -104, -0.15], [188, -196, -0.85]]) {
      g.beginPath(); g.moveTo(cx + dx, cy + dy);
      g.lineTo(cx + dx + Math.cos(a) * 52, cy + dy + Math.sin(a) * 52); g.stroke(); } }
  if (p.sparkle) { g.fillStyle = '#ffd968';
    for (const [dx, dy, r] of [[-238, -120, 22], [238, -92, 17], [196, -190, 13]]) {
      g.beginPath(); const x = cx + dx, y = cy + dy;
      g.moveTo(x, y - r); g.quadraticCurveTo(x, y, x + r, y); g.quadraticCurveTo(x, y, x, y + r);
      g.quadraticCurveTo(x, y, x - r, y); g.quadraticCurveTo(x, y, x, y - r); g.fill(); } }
  return c;
}

const texCache = new Map();
export function faceTextureV4(spec = {}) {
  const key = JSON.stringify(spec);
  if (!texCache.has(key)) {
    const t = new THREE.CanvasTexture(drawFaceCanvasV4(spec));
    t.colorSpace = THREE.SRGBColorSpace; t.anisotropy = 8;
    t.wrapS = THREE.RepeatWrapping; t.repeat.x = -1; // match engine face flip
    texCache.set(key, t);
  }
  return texCache.get(key);
}

function findFaceMesh(char) {
  let found = null;
  char.head.traverse(m => { if (!found && m.isMesh && m.material && m.material.transparent
    && m.geometry && m.geometry.type === 'SphereGeometry') found = m; });
  return found;
}

// Apply a V4 face to any archetype character. spec: preset name or parts object.
// Keeps mustache/glasses from the character's own opts unless overridden.
export function setFaceV4(char, spec = 'neutral', opts = {}) {
  const base = typeof spec === 'string' ? { ...(FACE_PRESETS_V4[spec] || FACE_PRESETS_V4.neutral) } : { ...spec };
  if (base.mustache === undefined && char.opts?.mustache) base.mustache = true;
  if (base.glasses === undefined && char.opts?.glasses) base.glasses = true;
  Object.assign(base, opts);
  const face = findFaceMesh(char);
  if (!face) return char;
  face.material.map = faceTextureV4(base);
  face.material.needsUpdate = true;
  if (char.head.material?.color) {
    char.head.material.color.set(base.purple ? 0x7d2fa8 : (char.opts?.headColor ?? 0xf6f3ec));
    char.head.material.emissive?.set(base.purple ? 0x3a0f55 : (char.opts?.headColor ?? 0xf6f3ec));
  }
  char.faceV4 = base;
  return char;
}

// Blink helper: swap to squeeze/sleepy eyes for a beat, keeping brows+mouth.
export function blinkFaceV4(char, t, seed = 0) {
  const k = ((t + seed) % 3.7);
  if (k < 0.09 && char.faceV4 && !char._blinking) {
    char._blinking = true;
    setFaceV4(char, { ...char.faceV4, eyes: 'sleepy' });
  } else if (k >= 0.09 && char._blinking) {
    char._blinking = false;
    const { eyes, ...rest } = char.faceV4; // restore via stored preset parts
    setFaceV4(char, char._faceV4Restore || { ...rest, eyes: char._faceV4Eyes || 'dot' });
  }
  return char;
}
// Remember the open-eye spec so blink can restore it:
const _set = setFaceV4;
export function setFaceV4Tracked(char, spec = 'neutral', opts = {}) {
  const base = typeof spec === 'string' ? { ...(FACE_PRESETS_V4[spec] || {}) } : { ...spec };
  char._faceV4Eyes = base.eyes || 'dot';
  char._faceV4Restore = { ...base, ...opts };
  return _set(char, spec, opts);
}

## V5 HAIR (volumetric, replaces painted skull-cap)
Purana hair R*1.025 patli shell tha = khopdi par colour. V5 `engine/v2/hair-v5.js`:
layered swept shells (r 0.58-0.64, dark under-layer + base top layer, hairline step),
strand clumps (elongated spheres), tapered locks (cones, tip down), fringe row with
gaps, side locks, back panels, shine clumps (light mat), ink outline har piece par.
20 styles: side bowl spiky curly long topknot tufts bun moustache beard sideSweep
fringe mohawk ponytail pigtails braid afro buzz messy wavy.
Use: `makeArchetype('main',{hairstyle:'sideSweep',hairColor:0x4a2c14})`,
`char.setHairstyle('messy',0xb3541e)`, `addHairstyleV5(char.head,'long',color)`.
Archetype default hair bhi V5 se aata hai (lib shell bypass). QA sheet:
your_files/recreate-any-styles/ricksclip-v5-hair-sheet.jpg (3/4 angle close-ups).
Rule: naya hairstyle = shell + clumps + locks, kabhi single thin shell nahi.

```js
// engine/v2/hair-v5.js (full)
// hair-v5.js — RicksClip volumetric 3D hair. NOT a painted skull cap:
// layered swept shells (r 0.58–0.64 on R=0.5 head) + strand clumps (elongated
// spheres) + tapered locks (cones) + fringe/side locks + shine clumps + ink outline.
// Reference shape language only (big swept fringe, side locks, chunky clumps); original code.
import * as THREE from 'three';
import { std, outline } from '../lib/characters.js';

export const HAIRSTYLES_V5 = ['side','bowl','spiky','curly','long','topknot','tufts','bun','moustache','beard',
  'sideSweep','fringe','mohawk','ponytail','pigtails','braid','afro','buzz','messy','wavy']; // 20

function mats(color){
  const c=new THREE.Color(color);
  const dark=c.clone().multiplyScalar(0.5), light=c.clone().lerp(new THREE.Color(0xffffff),0.13);
  return {
    base: std(color,0.42,{emissive:c.clone().multiplyScalar(0.16)}),
    dark: std(dark.getHex(),0.55),
    light: std(light.getHex(),0.3,{emissive:light.clone().multiplyScalar(0.22)}), // shine/rim clumps
  };
}
function put(g,geo,mat,pos=[0,0,0],rot=[0,0,0],scale=[1,1,1],ol=0.05){
  const m=new THREE.Mesh(geo,mat); m.castShadow=true; m.receiveShadow=true; if(ol) outline(m,ol);
  m.position.set(...pos); m.rotation.set(...rot); m.scale.set(...scale); g.add(m); return m;
}
// layered swept shell: two offset sphere segments = volume + visible layer step at hairline
function shell(g,M,{r=0.6,theta=0.5,y=0.1,z=-0.08,tilt=-0.38,roll=0}={}){
  put(g,new THREE.SphereGeometry(r,36,22,0,Math.PI*2,0,Math.PI*theta),M.dark,[0,y-0.03,z-0.02],[tilt,0,roll],[1,0.96,1],0.035);
  put(g,new THREE.SphereGeometry(r+0.035,36,22,0,Math.PI*2,0,Math.PI*(theta-0.13)),M.base,[0,y+0.035,z+0.01],[tilt-0.06,0,roll],[1,0.94,1],0.035);
}
// strand clump: elongated sphere flowing in a direction
function clump(g,M,pos,rot=[0,0,0],len=0.34,w=0.11,mat=null){
  return put(g,new THREE.SphereGeometry(1,14,10),mat||M.base,pos,rot,[w,len/2,w*0.72],0.07);
}
// tapered lock: cone, tip pointing down-out from scalp point
function lock(g,M,pos,tiltX=0.25,tiltZ=0,len=0.34,w=0.1,mat=null){
  const geo=new THREE.ConeGeometry(w,len,10); geo.rotateX(Math.PI); geo.translate(0,-len/2,0); // base at origin, tip down
  return put(g,geo,mat||M.base,pos,[tiltX,0,tiltZ],[1,1,0.72],0.07);
}
// fringe row across forehead: chunky locks with gaps, varied length (reference hairline)
function fringe(g,M,{n=7,y=0.42,z=0.42,len=0.3,sweep=0,mat=null}={}){
  for(let i=0;i<n;i++){ const t=n===1?0:(i/(n-1)-0.5)*2, x=t*0.4;
    const L=len*(1-Math.abs(t)*0.25)+((i*37)%3)*0.035;
    lock(g,M,[x+sweep*t*0.1,y-Math.abs(t)*0.07+sweep*t*0.06,z-Math.abs(t)*0.13],0.32,t*0.34-sweep*0.5,L,0.105,mat);
    clump(g,M,[x,y+0.09-Math.abs(t)*0.05,z-0.1],[0.9,0,t*0.3-sweep*0.4],0.3,0.1,mat);
  }
}
function sideLocks(g,M,{len=0.42,y=0.3,x=0.5,z=0.1,n=2}={}){
  for(const s of[-1,1]) for(let i=0;i<n;i++)
    lock(g,M,[s*(x-i*0.05),y-i*0.1,z-i*0.16],0.08-i*0.12,s*0.22,len-i*0.06,0.1,i?M.dark:null);
}
function backPanel(g,M,{rows=3,len=0.5,y=0.28}={}){
  for(let rI=0;rI<rows;rI++) for(let i=-2;i<=2;i++){
    const t=i/2;
    clump(g,M,[t*0.36,y-rI*0.26,-0.46+Math.abs(t)*0.1],[0.22+rI*0.1,0,t*0.22],len,0.13,rI%2?M.dark:null);
  }
}
function shine(g,M,n=4,y=0.6){ // light clumps on crown = glossy highlight band
  for(let i=0;i<n;i++){ const t=(i/(n-1)-0.5)*1.6;
    clump(g,M,[t*0.3,y-Math.abs(t)*0.1,0.16-Math.abs(t)*0.14],[1.15,0,t*0.5],0.34,0.075,M.light); }
}
function spikes(g,M,{n=9,h=0.42,spread=0.42,z=0.02}={}){
  for(let i=0;i<n;i++){ const t=(i/(n-1)-0.5)*2;
    const geo=new THREE.ConeGeometry(0.11,h*(1-Math.abs(t)*0.3)+((i*29)%3)*0.05,9);
    put(g,geo,i%3?M.base:M.light,[t*spread,0.56-Math.abs(t)*0.14,z-Math.abs(t)*0.12],[-0.18,t*0.2,-t*0.55],[1,1,0.75],0.07);
  }
}

export function addHairstyleV5(head, style, color=0x2b2220){
  const g=new THREE.Group(); g.name='hairV5:'+style; head.add(g);
  const grey=(style==='tufts'||style==='bun')&&color===0x2b2220;
  const M=mats(grey?0xd9d9d9:color);
  switch(style){
    case 'side': shell(g,M,{roll:0.1}); fringe(g,M,{sweep:0.9,len:0.34}); sideLocks(g,M,{len:0.34});
      for(let i=0;i<4;i++) clump(g,M,[-0.28+i*0.19,0.62-i*0.03,0.05],[1.25,0,-0.85],0.42,0.1,i%2?M.light:null); break;
    case 'bowl': shell(g,M,{theta:0.57,y:0.07}); fringe(g,M,{n:9,len:0.26,y:0.4}); sideLocks(g,M,{len:0.5,n:3}); shine(g,M,3,0.64); break;
    case 'spiky': shell(g,M,{theta:0.46,r:0.58}); spikes(g,M,{}); spikes(g,M,{n:7,h:0.3,spread:0.36,z:-0.24}); fringe(g,M,{len:0.2,y:0.44}); break;
    case 'curly': shell(g,M,{r:0.6,theta:0.52});
      for(let i=0;i<30;i++){ const a=i*2.4, ph=0.25+(i%5)*0.24, rr=0.58;
        put(g,new THREE.SphereGeometry(0.13+((i*31)%3)*0.02,12,9),i%4?M.base:M.light,
          [Math.sin(ph)*Math.cos(a)*rr,Math.cos(ph)*rr+0.06,Math.sin(ph)*Math.sin(a)*rr-0.05]); }
      fringe(g,M,{len:0.18,y:0.42}); break;
    case 'long': shell(g,M,{theta:0.54}); fringe(g,M,{len:0.28}); sideLocks(g,M,{len:0.85,n:3,y:0.34}); backPanel(g,M,{rows:4,len:0.55}); shine(g,M); break;
    case 'topknot': shell(g,M,{theta:0.48,r:0.585});
      for(let i=0;i<6;i++){const a=i/6*Math.PI*2; clump(g,M,[Math.cos(a)*0.3,0.52,Math.sin(a)*0.3-0.04],[Math.sin(a)*0.9,0,-Math.cos(a)*0.9],0.34,0.08,M.dark);}
      put(g,new THREE.SphereGeometry(0.19,18,13),M.base,[0,0.76,-0.06],[0,0,0],[1,0.9,1],0.06);
      clump(g,M,[0.06,0.86,-0.02],[0.7,0,-0.7],0.26,0.07,M.light);
      put(g,new THREE.CylinderGeometry(0.022,0.022,0.56,8),std(0xd4a640,0.3,{metalness:0.6}),[0,0.76,-0.06],[0,0,Math.PI/2]); break;
    case 'tufts': // bald crown, chunky grey side tufts + stray strands
      for(const s of[-1,1]){ for(let i=0;i<5;i++)
          clump(g,M,[s*0.5,0.3-i*0.11,0.14-i*0.13],[0.3,0,s*0.85],0.34,0.1,i%2?M.light:null);
        lock(g,M,[s*0.52,0.05,0.16],0.15,s*0.3,0.3,0.09); }
      for(let i=-1;i<=1;i++) clump(g,M,[i*0.16,0.56,-0.05],[1.3,0,i*0.4],0.3,0.035,M.light); break;
    case 'bun': shell(g,M,{theta:0.5}); fringe(g,M,{len:0.22,sweep:0.4}); sideLocks(g,M,{len:0.36});
      put(g,new THREE.SphereGeometry(0.24,20,14),M.base,[0,0.66,-0.34],[0,0,0],[1,0.92,1],0.06);
      for(let i=0;i<5;i++){const a=i/5*Math.PI*2; clump(g,M,[Math.cos(a)*0.17,0.66+Math.sin(a)*0.14,-0.42],[0,0,a],0.24,0.06,i%2?M.light:M.dark);} break;
    case 'moustache': for(const s of[-1,1]){
        clump(g,M,[s*0.15,-0.2,0.47],[0.2,0,s*1.25],0.34,0.085);
        clump(g,M,[s*0.3,-0.26,0.42],[0.3,0,s*0.7],0.26,0.07,M.dark);
        lock(g,M,[s*0.38,-0.2,0.36],0.3,s*0.5,0.18,0.05); } break;
    case 'beard': for(let i=0;i<11;i++){ const t=(i/10-0.5)*2, a=t*1.15;
        clump(g,M,[Math.sin(a)*0.44,-0.3-Math.cos(a)*0.1+Math.abs(t)*0.14,Math.cos(a)*0.4],[0.25,0,t*0.35],0.42-Math.abs(t)*0.12,0.12,i%3?M.base:M.dark); }
      lock(g,M,[0,-0.52,0.36],0.3,0,0.3,0.11); sideLocks(g,M,{len:0.4,y:0.05}); break;
    case 'sideSweep': shell(g,M,{roll:0.16,theta:0.54});
      for(let i=0;i<5;i++) clump(g,M,[-0.34+i*0.18,0.5-i*0.055,0.38-i*0.02],[0.85,0,-1.0],0.46,0.115,i%2?M.light:null);
      fringe(g,M,{len:0.24,sweep:1.2,y:0.4}); sideLocks(g,M,{len:0.38}); break;
    case 'fringe': shell(g,M,{theta:0.52}); fringe(g,M,{n:9,len:0.38,y:0.44}); sideLocks(g,M,{len:0.4}); shine(g,M); break;
    case 'mohawk': shell(g,M,{r:0.545,theta:0.44}); // shaved sides
      for(let i=0;i<7;i++){ const z=0.36-i*0.14, h=0.55-Math.abs(i-3)*0.07;
        const geo=new THREE.ConeGeometry(0.14,h,9);
        put(g,geo,i%2?M.base:M.light,[0,0.52+h/2-0.08,z],[(i-3)*0.14,0,0],[0.4,1,1],0.07);
        clump(g,M,[0,0.56,z],[1.2,0,0],0.3,0.09,M.dark); } break;
    case 'ponytail': shell(g,M,{theta:0.52}); fringe(g,M,{len:0.24,sweep:0.3}); sideLocks(g,M,{len:0.34});
      put(g,new THREE.TorusGeometry(0.14,0.05,10,20),std(0xd93a6b,0.6),[0,0.5,-0.5],[0.8,0,0]);
      for(let i=0;i<5;i++) clump(g,M,[(i%2?0.05:-0.05),0.34-i*0.24,-0.58-i*0.03],[0.3,0,(i%2?0.18:-0.18)],0.42-i*0.04,0.13-i*0.014,i%2?M.dark:null);
      lock(g,M,[0,-0.72,-0.68],0.35,0,0.3,0.08); break;
    case 'pigtails': shell(g,M,{theta:0.5}); fringe(g,M,{len:0.26});
      for(const s of[-1,1]){ put(g,new THREE.SphereGeometry(0.1,14,10),std(0xffd968,0.55),[s*0.52,0.38,-0.02]);
        for(let i=0;i<4;i++) clump(g,M,[s*(0.58+i*0.03),0.18-i*0.23,-0.06],[0.1,0,s*0.3],0.4-i*0.04,0.125-i*0.015,i%2?M.dark:null);
        lock(g,M,[s*0.7,-0.68,-0.06],0.1,s*0.35,0.26,0.07); } break;
    case 'braid': shell(g,M,{theta:0.52}); fringe(g,M,{len:0.24,sweep:-0.4}); sideLocks(g,M,{len:0.5,n:2});
      for(let i=0;i<7;i++) clump(g,M,[(i%2?0.09:-0.09),0.4-i*0.19,-0.55],[0.25,0,(i%2?-0.6:0.6)],0.3-i*0.02,0.115-i*0.01,i%2?M.dark:M.base);
      put(g,new THREE.TorusGeometry(0.09,0.035,8,18),std(0xd93a6b,0.6),[0,-0.82,-0.55],[1.2,0,0]);
      lock(g,M,[0,-0.86,-0.55],0.3,0,0.24,0.06); break;
    case 'afro': put(g,new THREE.SphereGeometry(0.74,32,22),M.dark,[0,0.4,-0.1],[0,0,0],[1,0.9,1],0.03);
      for(let i=0;i<36;i++){ const a=i*2.4, ph=0.2+(i%6)*0.26, rr=0.72;
        put(g,new THREE.SphereGeometry(0.16+((i*31)%3)*0.025,12,9),i%5?M.base:M.light,
          [Math.sin(ph)*Math.cos(a)*rr,Math.cos(ph)*rr*0.9+0.4,Math.sin(ph)*Math.sin(a)*rr-0.1]); } break;
    case 'buzz': shell(g,M,{r:0.55,theta:0.52,y:0.06}); // close crop, but layered edge + hairline locks
      fringe(g,M,{n:11,len:0.1,y:0.4,z:0.44}); sideLocks(g,M,{len:0.16,y:0.26});
      for(let i=0;i<14;i++){const a=i/14*Math.PI*2; clump(g,M,[Math.cos(a)*0.34,0.52,Math.sin(a)*0.34-0.04],[Math.sin(a),0,-Math.cos(a)],0.16,0.05,M.dark);} break;
    case 'messy': shell(g,M,{theta:0.56,roll:-0.08}); spikes(g,M,{n:8,h:0.36,spread:0.44,z:0.14});
      fringe(g,M,{len:0.32,y:0.42}); sideLocks(g,M,{len:0.44,n:3});
      for(let i=0;i<6;i++){const a=-1.1+i*0.44; lock(g,M,[Math.sin(a)*0.48,0.5,Math.cos(a)*0.3-0.18],-0.4,a*0.7,0.3,0.085,i%2?M.light:null);} break;
    case 'wavy': shell(g,M,{theta:0.54}); fringe(g,M,{len:0.26,sweep:0.5}); shine(g,M);
      for(const s of[-1,1]) for(let i=0;i<5;i++)
        clump(g,M,[s*(0.52+(i%2)*0.07),0.3-i*0.22,0.02-(i%2)*0.1],[0.15,0,s*(0.35+(i%2)*0.3)],0.4,0.13,i%2?M.dark:null);
      backPanel(g,M,{rows:3,len:0.48}); break;
    default: shell(g,M,{}); fringe(g,M,{}); sideLocks(g,M,{});
  }
  return g;
}
export function removeHairV5(head){ for(const c of[...head.children]) if(c.name?.startsWith('hairV5:')) head.remove(c); }
```

---

## V6 — Garment outfits + body shapes (2026-12-17)

User feedback: V2.1 outfits were basic pattern painted on bean. V6 (`engine/v2/outfit-v6.js`, integrated in three-engine) builds **real garment geometry**:

- **11 garment types** across 30 outfits: shirt (open collar flaps, placket, buttons, chest pocket+flap, long sleeves+cuffs, hem band), t-shirt (ribbed neck, short sleeves, chest print), hoodie (hood shell behind neck, drawstrings+aglets, kangaroo pocket), jacket (open fronts, lapels, zip teeth, inner tee, twin pockets), sweater knit (ribbed collar/cuffs/hem), kurta (mandarin collar, buttons, flared skirt, gold hem), sari (skirt drape, diagonal pallu sash + gold border), dress (puff sleeves, waist sash+bow, flared skirt), uniform (epaulettes+fringe, badge, pockets, belt+buckle), royal robe (cape, fur collar, gold placket, belt, glow trim+gem), overalls (bib, straps+buttons, bib pocket).
- **Fabric/lighting interaction:** procedural fabric texture with weave + fold-shading streaks used as bumpMap, per-type roughness (robe silkier 0.55), metal gold buttons/buckles, emissive glow trim on royal/uniform/sari — sunset key + cool rim light plays across folds/trims.
- **5 body shapes + kid:** `setBodyShape(char,'slim'|'normal'|'fat'|'tall'|'short'|'kid')` / `char.setBodyShape(...)` / `makeArchetype(name,{bodyShape:'fat'})`. Adjusts body width/height, head size/height, arm/leg spacing, leg length; garment auto-refits (re-applies current outfit). Skeleton poses unchanged (rig-level).
- API: `applyOutfitV6(char,name)`, `char.setOutfit(name)`, `OUTFITS_V6`, `BODY_SHAPES`, `GARMENT_TYPES`. Archetypes with outfitStyle now use V6 garments automatically.
- QA sheet: `ricksclip-outfits-v6-sheet.jpg` (30 outfits labelled by garment type + body-shape panel), demo `engine/v2/demo-outfits-v6.html`.
- Honest limits: sleeves are static garment pieces (do not follow arm bones yet — pose arms near body or accept), skirt/drape are open cones (no cloth sim), fold shading is texture+bump not sculpted folds.

### outfit-v6.js (full code)
```js
// outfit-v6.js — RicksClip V6: real garment geometry + 5 body shapes.
// Garments are modelled pieces (collar/placket/buttons/sleeves/cuffs/pocket/hem/hood/lapels/
// epaulettes/drape/skirt/bib...) over a fabric shell, not just a pattern painted on the bean.
// Materials: procedural fabric texture + bump weave, varied roughness, sheen-ish emissive trim,
// metal buttons/buckles — so sunset/rim/lamp light plays across folds and trims.
import * as THREE from 'three';
import { std, outline } from '../lib/characters.js';

const hex = n => '#'+n.toString(16).padStart(6,'0');
function fabricTex(pattern,a,b){
  const c=document.createElement('canvas'); c.width=c.height=256; const g=c.getContext('2d');
  g.fillStyle=hex(a); g.fillRect(0,0,256,256); g.fillStyle=hex(b); g.strokeStyle=hex(b);
  if(pattern==='stripes') for(let i=0;i<8;i+=2) g.fillRect(0,i*32,256,16);
  else if(pattern==='checks'||pattern==='plaid'){ g.globalAlpha=.45;
    for(let i=0;i<8;i+=2){ g.fillRect(i*32,0,16,256); g.fillRect(0,i*32,256,16);} g.globalAlpha=1; }
  else if(pattern==='polka') for(let y=0;y<6;y++)for(let x=0;x<6;x++){g.beginPath();g.arc(x*44+(y%2)*22+10,y*44+12,9,0,7);g.fill();}
  else if(pattern==='floral') for(let i=0;i<26;i++){const x=(i*83)%256,y=(i*61)%256;
    for(let p=0;p<5;p++){g.beginPath();g.ellipse(x+Math.cos(p*1.26)*10,y+Math.sin(p*1.26)*10,8,5,p,0,7);g.fill();}
    g.fillStyle='#ffd968';g.beginPath();g.arc(x,y,5,0,7);g.fill();g.fillStyle=hex(b);}
  else if(pattern==='stars') for(let i=0;i<22;i++){const x=(i*97)%256,y=(i*71)%256;g.beginPath();
    for(let p=0;p<10;p++){const r=p%2?5:13,an=p*Math.PI/5-Math.PI/2;g[p?'lineTo':'moveTo'](x+Math.cos(an)*r,y+Math.sin(an)*r);}g.closePath();g.fill();}
  else if(pattern==='hearts') for(let i=0;i<18;i++){const x=(i*89)%256,y=(i*67)%256;g.beginPath();
    g.moveTo(x,y+12);g.bezierCurveTo(x-18,y-4,x-8,y-18,x,y-6);g.bezierCurveTo(x+8,y-18,x+18,y-4,x,y+12);g.fill();}
  else if(pattern==='zigzag'){g.lineWidth=13;for(let y=0;y<6;y++){g.beginPath();
    for(let x=0;x<=8;x++)g[x?'lineTo':'moveTo'](x*32,y*44+(x%2?0:22));g.stroke();}}
  else if(pattern==='camo') for(let i=0;i<44;i++){g.globalAlpha=.75;g.beginPath();
    g.ellipse((i*71)%256,(i*113)%256,20+(i*37)%34,12+(i*23)%20,i,0,7);g.fill();}
  else if(pattern==='royal'||pattern==='embroidery'){g.lineWidth=4;
    for(let y=0;y<5;y++){g.beginPath();for(let x=0;x<=256;x+=8)g[x?'lineTo':'moveTo'](x,y*54+26+Math.sin(x/22)*10);g.stroke();
      for(let x=16;x<256;x+=42){g.beginPath();g.arc(x,y*54+26,5,0,7);g.fill();}}}
  else if(pattern==='gradient'){const gr=g.createLinearGradient(0,0,0,256);
    gr.addColorStop(0,hex(a));gr.addColorStop(1,hex(b));g.fillStyle=gr;g.fillRect(0,0,256,256);}
  else if(pattern==='knit'){g.globalAlpha=.35;for(let x=0;x<256;x+=10)g.fillRect(x,0,4,256);
    g.globalAlpha=.2;for(let y=0;y<256;y+=8)g.fillRect(0,y,256,3);g.globalAlpha=1;}
  // fabric weave + fold shading streaks (bump source too)
  for(let i=0;i<1400;i++){g.globalAlpha=.10;g.fillStyle=i%2?'#000':'#fff';g.fillRect((i*67)%256,(i*41)%256,6,2);}
  g.globalAlpha=.13;g.fillStyle='#000';
  for(let x=18;x<256;x+=46){const gr=g.createLinearGradient(x,0,x+20,0);
    gr.addColorStop(0,'rgba(0,0,0,0)');gr.addColorStop(.5,'rgba(0,0,0,.55)');gr.addColorStop(1,'rgba(0,0,0,0)');
    g.fillStyle=gr;g.fillRect(x,0,20,256);}
  g.globalAlpha=1;
  const t=new THREE.CanvasTexture(c);t.colorSpace=THREE.SRGBColorSpace;
  t.wrapS=t.wrapT=THREE.RepeatWrapping;t.repeat.set(2,2);t.anisotropy=8;return t;
}
const fabric=(pattern,a,b,rough=0.85)=>{const t=fabricTex(pattern,a,b);
  return new THREE.MeshStandardMaterial({map:t,bumpMap:t,bumpScale:0.6,roughness:rough,metalness:0});};
const plain=(col,rough=0.8,extra={})=>std(col,rough,extra);
const gold=()=>plain(0xf2c94c,0.28,{metalness:0.75});
const glowMat=col=>new THREE.MeshStandardMaterial({color:col,emissive:col,emissiveIntensity:1.4,roughness:0.35});

// ---------- 5 body shapes (+kid) ----------
export const BODY_SHAPES={
  slim:  {w:0.78,h:1.06,head:0.97,label:'Slim'},
  normal:{w:1.00,h:1.00,head:1.00,label:'Normal'},
  fat:   {w:1.48,h:0.94,head:1.02,label:'Fat / Round'},
  tall:  {w:0.90,h:1.30,head:0.96,label:'Tall'},
  short: {w:1.14,h:0.76,head:1.06,label:'Short / Stocky'},
  kid:   {w:0.86,h:0.78,head:1.18,label:'Kid'},
};
export function setBodyShape(char,shape='normal'){
  const s=BODY_SHAPES[shape]||BODY_SHAPES.normal; char.bodyShape=shape; char.shapeDims=s;
  char.body.scale.set(s.w,s.h,0.82*Math.min(s.w,1.25));
  char.body.position.y=1.18+(s.h-1)*0.42;
  char.headPivot.position.y=1.62+(s.h-1)*0.62; char.head.scale.setScalar(s.head);
  char.arms.forEach((l,i)=>{l.root.position.set((i?1:-1)*0.29*s.w,1.42+(s.h-1)*0.5,0);});
  char.legs.forEach((l,i)=>{l.root.position.set((i?1:-1)*0.12*Math.min(s.w,1.3),0.93,0);
    l.root.scale.y=shape==='tall'?1.18:shape==='short'||shape==='kid'?0.82:1;});
  if(char.outfitV6Name) applyOutfitV6(char,char.outfitV6Name); // refit garment
  return char;
}

// ---------- 30 outfits: garment type + pattern + palette ----------
export const OUTFITS_V6={
  plainRed:{type:'tshirt',pattern:'weave',a:0xd93a2e,b:0xb3262d},
  plainTeal:{type:'hoodie',pattern:'weave',a:0x2f9e8f,b:0x1e6e62},
  pirateStripes:{type:'shirt',pattern:'stripes',a:0xffffff,b:0xd93a2e},
  sailorStripes:{type:'tshirt',pattern:'stripes',a:0xffffff,b:0x2456c8},
  clerkChecks:{type:'shirt',pattern:'checks',a:0xf2b01e,b:0xffffff},
  picnicChecks:{type:'dress',pattern:'checks',a:0xffffff,b:0xff6b9a},
  lumberPlaid:{type:'jacket',pattern:'plaid',a:0xb3262d,b:0x2b2b33},
  schoolPlaid:{type:'sweater',pattern:'plaid',a:0x2a4a8e,b:0xffffff},
  polkaParty:{type:'dress',pattern:'polka',a:0xff6b9a,b:0xffffff},
  polkaNight:{type:'dress',pattern:'polka',a:0x2a2a5e,b:0xffd968},
  floralSpring:{type:'dress',pattern:'floral',a:0xfff3d6,b:0xff6b9a},
  floralGarden:{type:'shirt',pattern:'floral',a:0x2f7a4a,b:0xffd968},
  starHero:{type:'hoodie',pattern:'stars',a:0x2456c8,b:0xffd968},
  starMagic:{type:'robe',pattern:'stars',a:0x4a2a8e,b:0xffffff,glow:0xc99aff},
  heartSweet:{type:'sweater',pattern:'hearts',a:0xffe0ec,b:0xd93a6b},
  zigzagRetro:{type:'tshirt',pattern:'zigzag',a:0xf2b01e,b:0xd93a2e},
  camoSoldier:{type:'uniform',pattern:'camo',a:0x5a6b35,b:0x3d4a22},
  camoDesert:{type:'uniform',pattern:'camo',a:0xd9b878,b:0xa87a4e},
  royalRed:{type:'robe',pattern:'royal',a:0xb3262d,b:0xf2c94c,glow:0xffc27a},
  royalPurple:{type:'robe',pattern:'royal',a:0x5e2a8e,b:0xf2c94c,glow:0xc99aff},
  embroideredKurta:{type:'kurta',pattern:'embroidery',a:0x2f7a8e,b:0xffd968},
  embroideredRose:{type:'kurta',pattern:'embroidery',a:0x8e2a4e,b:0xffd9a8},
  sunsetGradient:{type:'hoodie',pattern:'gradient',a:0xff8a5c,b:0x8e44ad},
  oceanGradient:{type:'jacket',pattern:'gradient',a:0x2eb8d9,b:0x1e3a8e},
  denimBlue:{type:'overalls',pattern:'knit',a:0x2a5a9e,b:0x1e4478},
  denimBlack:{type:'jacket',pattern:'knit',a:0x2b2b33,b:0x16141a},
  policeUniform:{type:'uniform',pattern:'weave',a:0x2456c8,b:0x1a3578,glow:0x7ac7ff},
  palaceUniform:{type:'uniform',pattern:'weave',a:0xb3262d,b:0x7a1a20,glow:0xffc27a},
  sariPink:{type:'sari',pattern:'embroidery',a:0xd93a6b,b:0xffffff,glow:0xff9ab8},
  sariTeal:{type:'sari',pattern:'embroidery',a:0x2f9e8f,b:0xffd968,glow:0x7ae8d9},
};

export function applyOutfitV6(char,name='plainRed',overrides={}){
  const o={...(OUTFITS_V6[name]||OUTFITS_V6.plainRed),...overrides};
  if(char.garmentV6){char.garmentV6.parent?.remove(char.garmentV6);}
  // hide painted bean details that would poke through garment
  char.body.children.forEach(ch=>{if(!ch.userData.isOutline)ch.visible=false;});
  const s=char.shapeDims||BODY_SHAPES.normal;
  const g=new THREE.Group(); g.name='garmentV6';
  g.position.y=char.body.position.y; g.scale.set(s.w,s.h,Math.min(s.w,1.25));
  char.rig.add(g); char.garmentV6=g; char.outfitV6Name=name; char.outfitName=name;
  const mat=fabric(o.pattern,o.a,o.b,o.type==='robe'?0.55:0.85);
  const dark=plain(o.b,0.8), light=plain(0xffffff,0.75);
  const put=(geo,m,pos=[0,0,0],rot=[0,0,0],scale=[1,1,1],ol=0.035)=>{
    const mesh=new THREE.Mesh(geo,m);mesh.castShadow=true;mesh.receiveShadow=true;
    if(ol)outline(mesh,ol);mesh.position.set(...pos);mesh.rotation.set(...rot);mesh.scale.set(...scale);
    g.add(mesh);return mesh;};
  // torso shell — slightly proud of bean, flattened front/back like reference shirts
  const long=['kurta','robe','dress','sari'].includes(o.type);
  const shell=put(new THREE.CapsuleGeometry(0.30,long?0.52:0.44,8,28),mat,[0,long?-0.05:0,0],[0,0,0],[1,1,0.86],0.045);
  // hem band
  put(new THREE.TorusGeometry(0.295,0.035,10,32),dark,[0,long?-0.42:-0.36,0],[Math.PI/2,0,0],[1,0.86,1]);
  const sleeves=(len=0.34,r=0.115,cuff=true)=>{
    for(const sd of[-1,1]){ const ang=0.34; // sleeves hang down-out, not T-pose wings
      const sl=put(new THREE.CylinderGeometry(r*0.82,r,len,18),mat,[sd*0.33,0.20,0],[0,0,sd*ang]);
      put(new THREE.SphereGeometry(r*1.02,18,12),mat,[sd*0.28,0.35,0]); // shoulder cap
      if(cuff)put(new THREE.TorusGeometry(r*0.86,0.032,10,24),dark,
        [sd*(0.33+Math.sin(ang)*len*0.52),0.20-Math.cos(ang)*len*0.52,0],[Math.PI/2,0,sd*ang]);
    }};
  const buttons=(n=4,x=0,z=0.275,y0=0.24,dy=0.15,m=gold())=>{
    for(let i=0;i<n;i++)put(new THREE.SphereGeometry(0.028,12,10),m,[x,y0-i*dy,z],[0,0,0],[1,1,0.55],0.12);};
  const collarShirt=()=>{ // open collar: two angled flaps + neck band
    put(new THREE.TorusGeometry(0.17,0.045,10,28),dark,[0,0.44,0],[Math.PI/2.15,0,0],[1,0.85,1]);
    for(const sd of[-1,1])put(new THREE.ConeGeometry(0.11,0.24,4),mat,[sd*0.11,0.36,0.22],[Math.PI,0,sd*0.55],[1,1,0.35]);};
  const pocket=(x=0.15,y=0.08)=>{put(new THREE.BoxGeometry(0.15,0.17,0.03),mat,[x,y,0.255],[-0.08,0,0]);
    put(new THREE.BoxGeometry(0.16,0.045,0.035),dark,[x,y+0.1,0.26],[-0.08,0,0]);};
  const belt=(col=0x2b1c10)=>{put(new THREE.TorusGeometry(0.305,0.05,10,32),plain(col,0.65),[0,-0.24,0],[Math.PI/2,0,0],[1,0.86,1]);
    put(new THREE.BoxGeometry(0.13,0.1,0.04),gold(),[0,-0.24,0.27]);};

  if(o.type==='shirt'){ sleeves(0.4,0.11); collarShirt();
    put(new THREE.BoxGeometry(0.075,0.68,0.025),dark,[0,0.02,0.262],[-0.04,0,0]); // placket
    buttons(4,0,0.285,0.26,0.16,light); pocket(); }
  else if(o.type==='tshirt'){ sleeves(0.22,0.125,false);
    put(new THREE.TorusGeometry(0.16,0.04,10,28),dark,[0,0.45,0],[Math.PI/2.15,0,0],[1,0.85,1]); // ribbed neck
    put(new THREE.CircleGeometry(0.11,24),dark,[0,0.05,0.268]); // chest print disc
    put(new THREE.CircleGeometry(0.065,24),light,[0,0.05,0.272]); }
  else if(o.type==='hoodie'){ sleeves(0.42,0.12);
    const hood=put(new THREE.SphereGeometry(0.30,24,16,0,Math.PI*2,0,Math.PI*0.62),mat,[0,0.48,-0.10],[0.9,0,0],[1.05,0.9,1]);
    put(new THREE.TorusGeometry(0.18,0.05,10,28),dark,[0,0.44,0.02],[Math.PI/2.2,0,0],[1,0.85,1]);
    for(const sd of[-1,1]){put(new THREE.CylinderGeometry(0.016,0.016,0.26,8),light,[sd*0.07,0.26,0.27],[0.15,0,sd*0.12]);
      put(new THREE.SphereGeometry(0.03,10,8),gold(),[sd*0.085,0.12,0.29]);} // drawstrings
    put(new THREE.BoxGeometry(0.34,0.2,0.05),mat,[0,-0.24,0.24],[-0.12,0,0]); // kangaroo pocket
    put(new THREE.BoxGeometry(0.36,0.04,0.055),dark,[0,-0.13,0.245],[-0.12,0,0]); }
  else if(o.type==='jacket'){ sleeves(0.44,0.12); collarShirt();
    put(new THREE.BoxGeometry(0.30,0.62,0.02),light,[0,0.02,0.25],[-0.03,0,0]); // inner tee
    for(const sd of[-1,1])put(new THREE.BoxGeometry(0.17,0.66,0.035),mat,[sd*0.16,0.0,0.255],[-0.03,sd*0.18,sd*0.10]); // open fronts
    for(const sd of[-1,1])put(new THREE.ConeGeometry(0.13,0.34,4),dark,[sd*0.13,0.34,0.27],[Math.PI,0,sd*0.7],[1,1,0.3]); // lapels
    put(new THREE.BoxGeometry(0.03,0.6,0.02),plain(0xc9d4dc,0.3,{metalness:0.7}),[0.075,0,0.285]); // zip teeth
    pocket(-0.17,-0.16); pocket(0.17,-0.16); }
  else if(o.type==='sweater'){ sleeves(0.44,0.125);
    put(new THREE.TorusGeometry(0.17,0.065,12,28),dark,[0,0.45,0],[Math.PI/2.15,0,0],[1,0.85,1]); // turtleneck-ish rib
    put(new THREE.TorusGeometry(0.30,0.055,10,32),dark,[0,-0.34,0],[Math.PI/2,0,0],[1,0.86,1]); }
  else if(o.type==='kurta'){ sleeves(0.44,0.11);
    put(new THREE.CylinderGeometry(0.17,0.19,0.11,24,1,true),dark,[0,0.47,0]); // mandarin collar
    put(new THREE.BoxGeometry(0.07,0.4,0.025),dark,[0,0.22,0.265]); buttons(3,0,0.285,0.36,0.14);
    put(new THREE.CylinderGeometry(0.31,0.40,0.42,28,1,true),mat,[0,-0.52,0],[0,0,0],[1,1,0.86]); // flared skirt
    put(new THREE.TorusGeometry(0.40,0.03,10,36),gold(),[0,-0.72,0],[Math.PI/2,0,0],[1,0.86,1]); }
  else if(o.type==='sari'){ sleeves(0.2,0.12,false);
    put(new THREE.CylinderGeometry(0.31,0.44,0.55,28,1,true),mat,[0,-0.5,0],[0,0,0],[1,1,0.86]); // skirt drape
    put(new THREE.TorusGeometry(0.44,0.035,10,36),gold(),[0,-0.77,0],[Math.PI/2,0,0],[1,0.86,1]);
    const sash=put(new THREE.BoxGeometry(0.24,0.95,0.035),mat,[0.02,0.08,0.27],[0,0,0.62]); // pallu diagonal
    put(new THREE.BoxGeometry(0.05,0.95,0.04),gold(),[0.135,0.08,0.275],[0,0,0.62]);
    put(new THREE.TorusGeometry(0.16,0.04,10,28),gold(),[0,0.45,0],[Math.PI/2.15,0,0],[1,0.85,1]); }
  else if(o.type==='dress'){ // puff sleeves + waist sash + flared skirt
    for(const sd of[-1,1])put(new THREE.SphereGeometry(0.14,18,14),mat,[sd*0.32,0.32,0],[0,0,0],[1,0.9,1]);
    put(new THREE.TorusGeometry(0.16,0.04,10,28),dark,[0,0.45,0],[Math.PI/2.15,0,0],[1,0.85,1]);
    put(new THREE.TorusGeometry(0.30,0.05,10,32),dark,[0,-0.08,0],[Math.PI/2,0,0],[1,0.86,1]); // waist
    put(new THREE.CylinderGeometry(0.30,0.52,0.58,32,1,true),mat,[0,-0.42,0],[0,0,0],[1,1,0.88]);
    put(new THREE.TorusGeometry(0.52,0.035,10,40),dark,[0,-0.70,0],[Math.PI/2,0,0],[1,0.88,1]);
    put(new THREE.SphereGeometry(0.06,14,10),dark,[0,-0.08,0.28]); } // bow knot
  else if(o.type==='uniform'){ sleeves(0.44,0.115); collarShirt();
    put(new THREE.BoxGeometry(0.075,0.68,0.025),dark,[0,0.02,0.262]); buttons(4);
    for(const sd of[-1,1]){put(new THREE.BoxGeometry(0.24,0.05,0.16),gold(),[sd*0.30,0.42,0],[0,0,sd*-0.18]); // epaulettes
      for(let f=0;f<4;f++)put(new THREE.CylinderGeometry(0.012,0.012,0.09,6),gold(),[sd*0.40,0.36,-0.06+f*0.04]);}
    put(new THREE.CylinderGeometry(0.075,0.075,0.03,5),gold(),[0.16,0.18,0.26],[Math.PI/2,0,0]); // badge
    pocket(-0.16,0.1); belt(); }
  else if(o.type==='robe'){ sleeves(0.5,0.15);
    put(new THREE.CylinderGeometry(0.34,0.58,1.05,28,1,true,Math.PI*0.55,Math.PI*0.9),
      fabric(o.pattern,o.b,o.a,0.6),[0,-0.25,-0.06],[0,0,0],[1,1,0.9]); // cape behind
    put(new THREE.TorusGeometry(0.22,0.085,12,32),light,[0,0.44,0],[Math.PI/2.2,0,0],[1,0.88,1]); // fur collar
    put(new THREE.BoxGeometry(0.09,0.8,0.03),gold(),[0,-0.02,0.27]); buttons(3,0,0.3,0.28,0.2);
    put(new THREE.CylinderGeometry(0.32,0.46,0.5,28,1,true),mat,[0,-0.55,0],[0,0,0],[1,1,0.86]);
    put(new THREE.TorusGeometry(0.46,0.04,10,36),gold(),[0,-0.79,0],[Math.PI/2,0,0],[1,0.86,1]); belt(0x4a2a10); }
  else if(o.type==='overalls'){ sleeves(0.2,0.12,false); // tee under
    put(new THREE.BoxGeometry(0.36,0.42,0.045),fabric('knit',o.a,o.b,0.9),[0,-0.02,0.24],[-0.05,0,0]); // bib
    for(const sd of[-1,1]){put(new THREE.BoxGeometry(0.09,0.42,0.04),fabric('knit',o.a,o.b,0.9),[sd*0.13,0.32,0.235],[-0.1,0,0]);
      put(new THREE.SphereGeometry(0.04,12,10),gold(),[sd*0.13,0.14,0.28],[0,0,0],[1,1,0.6]);}
    put(new THREE.BoxGeometry(0.2,0.16,0.03),dark,[0,-0.06,0.27]); // bib pocket
    put(new THREE.CylinderGeometry(0.31,0.36,0.4,28,1,true),fabric('knit',o.a,o.b,0.9),[0,-0.45,0],[0,0,0],[1,1,0.86]); }
  if(o.glow){ // sheen trim + gem, catches rim/bloom
    const trim=put(new THREE.TorusGeometry(0.20,0.025,10,32),glowMat(o.glow),[0,0.40,0.03],[Math.PI/2.2,0,0],[1,0.85,1],0);
    const gem=put(new THREE.OctahedronGeometry(0.06),glowMat(o.glow),[0,0.20,0.30],[0,0,0],[1,1,1],0);
    char.outfitGlow={trim,gem};
  } else char.outfitGlow=null;
  return char;
}
export const GARMENT_TYPES=[...new Set(Object.values(OUTFITS_V6).map(o=>o.type))];
```


---

# V7 — DIRECTOR ENGINE + INTERCHANGEABLE + SIGNAGE + IDEA + PROPS (2026-12-17)

The **Director Engine** (`engine/v2/director.js`) is the mind / art-director board of
this skill. It guides camera, lighting, environment, character acting, expressions,
eyes, signage — and rechecks everything against the script, fixing ONLY the specific
broken thing without redoing the rest.

## Director pipeline
1. `planScript(lines)` — script lines → shot-list plan. Per beat: camera shot+move
   (never static; hook dollyIn, emotion closeUp, dialogue twoShot, walk tracking),
   lighting preset + colour grade + exposure, environment, cast (bodyShape /
   hairstyle / outfit / accessories), face preset + face parts (eyes/brows/mouth),
   skeleton pose/clip/action + intensity, signage, timing (~2.6 words/s), caption.
2. `validatePlan(plan, statsByBeat)` / `validateBeat(beat, stats, prev)` — rechecker:
   missing lighting/grade, too-dark / flat / blown / washed frame (real rendered
   pixel stats via `analyzeFrameStats`), missing required accessory, wrong
   expression vs script emotion, static camera, empty/unknown background,
   character cropped, bad outfit/body/hair/face/pose, signage clutter, and
   **continuity breaks** (look changed with no swap event).
3. `autoFix(plan, issues)` — patches ONLY the broken field, logs every fix
   (`{beat, code, detail, patch}`). The rest of the plan is untouched.
4. `supervisorPasses(plan, stats)` — Pass 0 direction → 1 plan → 2 validate →
   3 auto-fix → 4 recheck → 5 lock. Loops until clean.
5. `buildBeatScene(beat)` + `animateBeat(built, beat, camera, t, u)` — build/animate.

**Police rule (hard):** police ALWAYS wears `policeCap` (+badge+belt). Enforced in
`makeArchetype` via `REQUIRED_ACCESSORIES` (police/sheriff/soldier/palaceGuard/king/
queen/pirate/thief/farmer) and rechecked by the validator; if a plan drops the cap,
auto-fix puts it back on that beat and every later beat.

## Interchangeable system (mid-video swaps)
Any character's **outfit / body type / hairstyle / accessories** can change mid-video
per beat — costume change, disguise, rich→poor, fat→slim, wig, puts-on-hat.
- Script phrases auto-declare swap events: "disguises as a thief", "becomes rich",
  "loses everything", "changes clothes", "grows fat", "new hairstyle/wig",
  "puts on a cap/crown/glasses…". Plan stores `{character, kind, from, to, transition}`.
- Transitions: `snap` (scale pop), `whip` (whip-pan disguise), `spin`, `poof`,
  `cutaway` — see `swapTransitionFx(transition, u)`, new look applies at u=0.5.
- Continuity validator: identity/look stays stable across beats UNLESS a swap event
  declares the change; undeclared changes are auto-fixed back to the previous look.
- Demo: hero disguises as thief (whip, beat 3) then becomes rich (snap, beat 4) —
  same character, look swapped. Sheet: `ricksclip-director-sheet.jpg`,
  plan: `ricksclip-director-plan.json`.

## Signage / Text Environment Engine (`engine/v2/signage.js`)
Readable words in the 3D world, auto-added by the Director from script context
(`signageForBeat`): store signs (PRIZE COUNTER, POLICE STATION), boards, labels,
posters (WANTED), price tags, product packaging boxes (CHIPS / CHOCO / COOKIES /
SHAMPOO), banners (ROYAL PALACE), road signs (VILLAGE 2 KM), calendars (OCTOBER
with circled date), notices, name plates, menu boards. Canvas textures, bold sans,
auto-fit, high contrast, slight emissive (readable at night). Placement rules:
max 3 text props per beat, hero sign high centre-back, posters/notices side walls,
packaging counter foreground — never covering faces. Generic words only, never
real brand logos. QA: `ricksclip-signage-sheet.jpg`.

## Idea / Inspiration Engine (`engine/v2/idea.js`)
Commands: **"topics"** → research + scored candidates; **"script <topic>"** →
fact-check + formula script; **"start"** → full pipeline.
- Sources (8 lanes): true-absurd, stupid inventions, escapes/heists, animals,
  numbers, TIL/Reddit (verify at primary source), Wikipedia unusual lists,
  misunderstood-genius.
- **6 tests** (0–2 each, pass ≥9/12, no zero on real/mechanism): 1 real &
  fact-checkable, 2 looks stupid in sentence one, 3 mechanism in one breath,
  4 natural skeptics, 5 countable number, 6 drawable hook + argument.
- `scoreTopic` / `rankTopics` + `takenCheck` against `TAKEN_TOPICS`
  (spike steering, fake tree, prison tunnel reference, 82 holes, shampoo prize
  counter, headache pill, middle button, we-buy-summers — never remake).
- Topic → hook (`hookFor`) → script formula (`scriptOutline`): 0–3s absurd hook,
  "You see," failed normal solutions, skeptics dialogue, number repeat, nothing
  happens, reveal ~70%, payoff punchline, loop ending. 150–170 words / 60s,
  3 variants, fact-check online, cut dead air, theme-only audio.

## Props / Accessories V7 (`engine/v2/props-v7.js`) + outfits
New accessories via `addAccessory(char, kind)`: handcuffs, handbag, purse,
**toyGun (cartoon water-pistol, orange tip — never realistic)**, goggles, camera
(strap), keys, wallet (cash peeking), briefcase, backpack, earrings, bracelet,
ring, sneakers, boots, sandals, fedora, flatCap, sunHat, headphones, umbrellaHat.
Plus existing: sunglasses, phone, watch, belt, jewellery (necklace/tiara/crown),
18 hats, weapons/props. QA: `ricksclip-props-v7-sheet.jpg`.
Outfits now **46**: + simple tees (teeWhite/Black/Yellow/Pocket/GraphicStar/Heart),
designer (designerGeo/Monogram/Floral), vintage/period (vintageSepia/Sailor/Royal,
periodVictorian/Retro70, oldVillageKurta, farmerVintage).

## GEMINI COMMAND — generate what's missing, never substitute
Paste this exact command to Gemini (or follow it yourself) whenever a script needs
a scene / character / outfit / environment / prop / sign that is not in the library:

```text
RICKSCLIP DIRECTOR RULE — MISSING COMPONENT COMMAND
You are the RicksClip Director Engine assistant. Read the script beat and the
Director plan (camera, lighting+grade, environment, cast look, face parts,
skeleton pose, signage). If ANY needed scene, character, outfit, hairstyle,
body type, accessory/prop, environment, sign/text prop, expression or camera
setup is missing from the library, you must GENERATE IT YOURSELF following the
Director rules — never substitute a wrong character/outfit/background, never
use a flat background, never skip it.

For each missing item, in this order:
1. NAME it (camelCase) and say which beat/script line needs it.
2. CODE it first as a reusable component in the matching engine file
   (character/outfit -> outfit-v6.js or three-engine.js ARCHETYPES;
   prop/accessory -> props-v7.js; environment -> three-engine.js
   buildEnvironment + ENVIRONMENTS; sign -> signage.js SIGNAGE_RULES;
   face -> face-v4.js; pose/clip -> skeleton.js; lighting -> LIGHTING/GRADES).
   Match the house style: modelled 3D (not painted), ink outline, punchy
   colours, sunset/warm lighting interaction, fg/mid/bg depth, anti-static
   motion, readable signage, police always wears policeCap.
3. QA it: render a labelled contact-sheet panel, inspect it visually, fix
   cropping/flatness/darkness, re-render until it reads clearly.
4. ADD it to the library (export list + Director vocab: DEFAULT_LOOK /
   REQUIRED_ACCESSORIES / ENVIRONMENTS / OUTFITS_V6 / SIGNAGE_RULES as needed)
   so planScript can select it automatically next time.
5. RE-RUN the Director: planScript -> supervisorPasses with frame stats.
   Auto-fix only specific issues; log every fix. Remaining issues must be 0.
6. REPORT: new component name, file, QA sheet path, and the updated plan JSON.
Audio is voice + theme only (no code SFX). Original art/words only — never copy
reference frames, transcripts, brand logos, or paid kit assets.
```


### Full code — `engine/v2/director.js`

```js
// RicksClip DIRECTOR ENGINE — the art-director board / mind of the skill.
// Script lines -> shot-list plan (camera, lighting+grade, environment, cast with
// body/hair/outfit/accessories, face parts, skeleton pose/clip, timing, swap events).
// Validator rechecks plan + rendered frame stats; auto-fix patches ONLY the broken
// thing (never rebuilds the whole plan) and logs every fix. Supervisor passes loop
// validate->fix until clean. Interchangeable system: any character's outfit/body/
// hairstyle/accessories can swap mid-video per beat (costume change, disguise,
// rich->poor) with a transition; continuity validator keeps identity stable unless
// the script/plan explicitly declares a swap.
import * as THREE from 'three';
import { makeArchetype, addAccessory, applyLighting, buildEnvironment, applyCamera,
  interpretScript, ARCHETYPES, ENVIRONMENTS, LIGHTING, SHOTS, REQUIRED_ACCESSORIES,
  FACE_PRESETS_V4, OUTFITS_V6, BODY_SHAPES, HAIRSTYLES, contactShadow } from './three-engine.js';
import { animateRig, POSES, CLIPS, EXPR_POSE } from './skeleton.js';
import { applyCameraV3, animateV3, GRADES, faceKeyLight, godRays, windowShafts } from './v3.js';
import { signageForBeat, addSignage, SIGNAGE_KINDS } from './signage.js';
export { signageForBeat, SIGNAGE_KINDS };
export { REQUIRED_ACCESSORIES };

// ---------- vocab ----------
export const CAMERA_MOVES = ['dollyIn','dollyOut','panLeft','panRight','tiltUp','orbit','whip','tracking','static'];
export const SWAP_TRANSITIONS = ['snap','whip','spin','poof','cutaway'];
const EMOTIONS = [ // [regex, facePreset, pose, intensity]
  [/furious|enraged/,'furious','angry',1], [/angry|shout|furious|mad/,'angry','angry',0.8],
  [/surpris|shock|amazed|stunned|what\?!/,'shocked','surprised',0.9],
  [/caught|busted|oh no/,'caught','scared',0.85], [/scared|afraid|fear|terrified/,'worried','scared',0.9],
  [/worried|nervous|tension|anxious/,'worried','plead',0.7], [/sad|cry|tears|heartbroken/,'sad','sad',0.75],
  [/laugh|funny|hilarious/,'happy','celebrate',0.9], [/happy|smile|joy|proud|won|rich/,'grin','happy',0.75],
  [/smug|clever|genius|trick/,'smug','confident',0.7], [/confused|puzzled|why/,'skeptic','thinking',0.65],
  [/suspicious|doubt|secret|steal|sneak/,'suspicious','sneaky',0.7],
  [/plead|please|beg/,'pleading','plead',0.8], [/pain|hurt|headache/,'pain','facepalm',0.85],
  [/sleep|tired|yawn/,'sleepy','tired',0.6], [/love|beautiful/,'inLove','happy',0.8],
  [/determined|promise|never give/,'determined','point',0.85],
];
const CHAR_KEYS = [[/sheriff/,'sheriff'],[/police|officer|cop/,'police'],[/soldier|army/,'soldier'],
  [/palace guard|guard/,'palaceGuard'],[/thief|robber|steal/,'thief'],[/king/,'king'],[/queen/,'queen'],
  [/pirate/,'pirate'],[/rich|millionaire/,'rich'],[/poor|beggar/,'poor'],
  [/grandfather|old man|grandpa/,'grandfather'],[/grandmother|old woman|grandma/,'grandmother'],
  [/doctor/,'doctor'],[/teacher/,'teacher'],[/farmer/,'farmer'],[/shopkeeper/,'shopkeeper'],
  [/kid|child|boy|girl/,'kid'],[/clerk/,'clerk']];
const DEFAULT_LOOK = { // archetype -> director default body/hair/outfit (swap baseline)
  main:{bodyShape:'normal',hairstyle:'side',outfit:'clerkChecks'}, sheriff:{bodyShape:'tall',hairstyle:'none',outfit:'lumberPlaid'},
  police:{bodyShape:'tall',hairstyle:'none',outfit:'policeUniform'}, soldier:{bodyShape:'normal',hairstyle:'none',outfit:'camoSoldier'},
  palaceGuard:{bodyShape:'tall',hairstyle:'none',outfit:'palaceUniform'}, thief:{bodyShape:'slim',hairstyle:'none',outfit:'denimBlack'},
  rich:{bodyShape:'normal',hairstyle:'sideSweep',outfit:'royalPurple'}, poor:{bodyShape:'slim',hairstyle:'bowl',outfit:'plainTeal'},
  grandfather:{bodyShape:'short',hairstyle:'tufts',outfit:'embroideredKurta'}, grandmother:{bodyShape:'short',hairstyle:'bun',outfit:'sariPink'},
  supporting:{bodyShape:'normal',hairstyle:'side',outfit:'plainTeal'}, king:{bodyShape:'fat',hairstyle:'none',outfit:'royalRed'},
  queen:{bodyShape:'normal',hairstyle:'wavy',outfit:'sariPink'}, pirate:{bodyShape:'fat',hairstyle:'beard',outfit:'pirateStripes'},
  clerk:{bodyShape:'normal',hairstyle:'side',outfit:'clerkChecks'}, doctor:{bodyShape:'normal',hairstyle:'sideSweep',outfit:'plainTeal'},
  teacher:{bodyShape:'normal',hairstyle:'bun',outfit:'floralSpring'}, farmer:{bodyShape:'fat',hairstyle:'none',outfit:'picnicChecks'},
  shopkeeper:{bodyShape:'fat',hairstyle:'bowl',outfit:'zigzagRetro'}, kid:{bodyShape:'kid',hairstyle:'fringe',outfit:'starHero'},
};
// script phrases that DECLARE an interchangeable swap (identity may change look)
const SWAP_KEYS = [
  [/disguis\w* as (?:a |an )?(\w+)/, 'disguise'], [/dressed as (?:a |an )?(\w+)/, 'disguise'],
  [/becomes? rich|gets? rich|millionaire now/, 'rich'], [/becomes? poor|loses everything|now poor/, 'poor'],
  [/costume change|changes? (?:his |her )?clothes|new outfit|wears? a (\w+)/, 'outfit'],
  [/grows? (?:fat|big)|becomes? fat/, 'fat'], [/gets? slim|becomes? slim|loses weight/, 'slim'],
  [/new hairstyle|cuts? (?:his |her )?hair|wig/, 'hair'], [/puts? on (?:a |the )?(\w+)/, 'accessory'],
];
const GRADE_FOR = { goldenSunset:'golden', sunset:'golden', warmEvening:'golden', softMorning:'softPastel',
  brightDaylight:'punch', cloudyAfternoon:'softPastel', cloudy:'softPastel', blueHour:'purpleDusk', dusk:'purpleDusk',
  nightCinematic:'nightNeon', night:'nightNeon', warmIndoor:'golden', dramatic:'dramatic', palace:'golden', storm:'dramatic', sunrise:'golden' };
const INDOOR = ['bedroom','livingRoom','kitchen','diningRoom','indianHouse','modernHouse','palaceInterior',
  'policeStation','villageHouse','richInterior','bar','prizeHall','bettingHall','prison'];
const clone = o => o===undefined?undefined:JSON.parse(JSON.stringify(o));

// ---------- 1. PLAN: script lines -> shot list ----------
export function planScript(lines, opts = {}) {
  const list = (Array.isArray(lines) ? lines : String(lines).split(/\n+/)).map(s => s.trim()).filter(Boolean);
  let env = opts.environment || null, lighting = opts.lighting || null, cast = new Map(); // id -> look (continuity state)
  let clock = 0;
  const beats = list.map((line, i) => {
    const s = line.toLowerCase(), base = interpretScript(line);
    const locWords=/village|road|police|station|palace|bedroom|kitchen|market|forest|garden|field|battle|city|street|mansion|rich|house|home|shop|pool|ship|prison|castle|bar|prize|suburb|plaza|yacht/;
    if (!env || (locWords.test(s) && !/same|still|continues/.test(s))) env = base.environment;
    if (/sunset|evening|night|morning|sunrise|dark|storm|cloudy/.test(s) || !lighting) lighting = base.lighting;
    if (INDOOR.includes(env) && !/night|dark/.test(s)) lighting = env === 'palaceInterior' ? 'palace' : 'warmIndoor';
    // cast: named characters join/return; hero 'main' persists once introduced
    let named = CHAR_KEYS.filter(([re]) => re.test(s)).map(([, c]) => c);
    // disguise / becomes-rich-or-poor is a SWAP of the hero, not a new character entering
    if (/disguis|dressed as|becomes? rich|becomes? poor|gets? rich/.test(s))
      named = named.filter(c => !['thief','rich','poor','police','soldier','king'].includes(c) || /officer stops|police stops/.test(s));
    if (!cast.size && !named.length) named.push('main');
    for (const id of named) if (!cast.has(id)) cast.set(id, { id, archetype:id,
      ...clone(DEFAULT_LOOK[id] || DEFAULT_LOOK.supporting),
      accessories:[...(ARCHETYPES[id]?.accessories || REQUIRED_ACCESSORIES[id] || [])] });
    const onStage = named.length ? [...new Set([...(cast.has('main') && i > 0 ? ['main'] : []), ...named])] : [cast.has('main') ? 'main' : [...cast.keys()][0]];
    // emotion -> face parts + skeleton pose (expression-sync)
    const emo = EMOTIONS.find(([re]) => re.test(s));
    const face = emo ? emo[1] : (i === 0 ? 'grin' : 'neutral');
    const pose = emo ? emo[2] : 'neutral', intensity = emo ? emo[3] : 0.55;
    const action = /run|chase|sprint/.test(s) ? 'run' : /jump|leap/.test(s) ? 'jump'
      : /dance|celebrat/.test(s) ? 'dance' : /fight|punch|hit/.test(s) ? 'fight'
      : /fall|trip|slip/.test(s) ? 'fall' : /walk|goes|enters|arrives/.test(s) ? 'march' : null;
    // camera grammar: hook punch-in, new place wide, emotion close, dialogue two-shot, walk tracking
    const newPlace = i === 0 || (beats => false)();
    const shot = i === 0 ? 'medium' : action === 'run' || action === 'march' ? 'tracking'
      : onStage.length > 1 ? 'twoShot' : intensity >= 0.85 ? 'closeUp'
      : /looks at|realises|realizes|sees/.test(s) ? 'reaction' : i % 3 === 2 ? 'overShoulder' : 'medium';
    const move = i === 0 ? 'dollyIn' : action ? 'tracking' : shot === 'closeUp' ? 'dollyIn'
      : i % 4 === 3 ? 'orbit' : i % 2 ? 'panRight' : 'dollyIn'; // never static by design
    const words = line.split(/\s+/).length, dur = Math.max(1.2, words / 2.6); // ~2.6 words/s
    // interchangeable swap events declared by this line
    const swaps = detectSwaps(s, onStage, cast);
    const beat = { index:i, line, start:+clock.toFixed(2), duration:+dur.toFixed(2),
      environment:env, lighting, grade:GRADE_FOR[lighting] || 'punch',
      camera:{ shot, move, handheld: shot === 'closeUp' ? 0.6 : 0.25, dutch: /fight|fall|chaos/.test(s) ? 0.06 : 0 },
      characters:onStage.map(id => ({ ...clone(cast.get(id)), face, faceParts:{ ...(FACE_PRESETS_V4[face] || FACE_PRESETS_V4.neutral) },
        pose, clip: action === 'march' ? 'march' : null, action: action === 'march' ? null : action, intensity,
        position:[(onStage.indexOf(id) - (onStage.length - 1) / 2) * 1.5, 0, -0.4] })),
      swaps, caption:line, emotion:face, signage:signageForBeat(line, env), addFaceKey:/night|blueHour/.test(lighting), exposure:/night/.test(lighting)?1.3:1.15 };
    clock += dur;
    return beat;
  });
  return { title:opts.title || 'RicksClip', version:'director-1', totalDuration:+clock.toFixed(2), beats, fixes:[] };
}
function detectSwaps(s, onStage, cast) {
  const swaps = [], target = onStage.find(id => id === 'main') || onStage[0];
  for (const [re, kind] of SWAP_KEYS) {
    const m = s.match(re); if (!m) continue;
    const cur = cast.get(target); if (!cur) continue;
    const to = {};
    if (kind === 'disguise') { const who = CHAR_KEYS.find(([r]) => r.test(m[1] || ''))?.[1] || 'thief';
      Object.assign(to, clone(DEFAULT_LOOK[who]), { accessories:[...(REQUIRED_ACCESSORIES[who] || [])], disguiseAs:who }); }
    else if (kind === 'rich') Object.assign(to, { outfit:'royalPurple', bodyShape:'fat', accessories:['bowtie','watch','sunglasses'] });
    else if (kind === 'poor') Object.assign(to, { outfit:'plainTeal', bodyShape:'slim', accessories:[] });
    else if (kind === 'fat') to.bodyShape = 'fat';
    else if (kind === 'slim') to.bodyShape = 'slim';
    else if (kind === 'hair') to.hairstyle = /wig/.test(s) ? 'afro' : 'buzz';
    else if (kind === 'accessory') { const acc = { cap:'cap', hat:'cowboyHat', crown:'crown', glasses:'glasses', helmet:'helmet' }[m[1]];
      if (acc) to.accessories = [...new Set([...(cur.accessories || []), acc])]; }
    else if (kind === 'outfit') to.outfit = 'sunsetGradient';
    if (!Object.keys(to).length) continue;
    const from = {}; for (const k of Object.keys(to)) from[k] = clone(cur[k]);
    Object.assign(cur, clone(to)); // continuity state updates from this beat on
    swaps.push({ character:target, kind, from, to, transition: kind === 'disguise' ? 'whip' : 'snap', atBeat:null });
  }
  return swaps;
}

// ---------- 2. VALIDATE: plan + frame stats ----------
export function analyzeFrameStats(px) { // px: {data:Uint8ClampedArray,width,height} RGBA or precomputed stats
  if (px && px.meanLuminance !== undefined) return px;
  const { data, width = 0, height = 0 } = px || {}; if (!data?.length) return null;
  let sum = 0, sum2 = 0, dark = 0, bright = 0, sat = 0, n = 0;
  for (let i = 0; i < data.length; i += 16) { // sample every 4th pixel
    const r = data[i] / 255, g = data[i + 1] / 255, b = data[i + 2] / 255;
    const l = 0.299 * r + 0.587 * g + 0.114 * b; sum += l; sum2 += l * l; n++;
    if (l < 0.08) dark++; if (l > 0.92) bright++;
    sat += Math.max(r, g, b) - Math.min(r, g, b);
  }
  const mean = sum / n;
  return { meanLuminance:+mean.toFixed(3), contrast:+Math.sqrt(Math.max(0, sum2 / n - mean * mean)).toFixed(3),
    darkFrac:+(dark / n).toFixed(3), brightFrac:+(bright / n).toFixed(3), saturation:+(sat / n).toFixed(3), width, height };
}
export function validateBeat(beat, stats = null, prevBeat = null) {
  const issues = [], add = (code, detail, fix) => issues.push({ beat:beat.index, code, detail, fix });
  if (!ENVIRONMENTS.includes(beat.environment)) add('empty-background', `environment "${beat.environment}" not in library`, { environment:'villageRoad' });
  if (!LIGHTING[beat.lighting]) add('missing-lighting', `lighting "${beat.lighting}" unknown`, { lighting: INDOOR.includes(beat.environment) ? 'warmIndoor' : 'goldenSunset' });
  if (!GRADES[beat.grade]) add('missing-grade', `grade "${beat.grade}" unknown`, { grade: GRADE_FOR[beat.lighting] || 'punch' });
  if (!beat.camera || beat.camera.move === 'static' || !CAMERA_MOVES.includes(beat.camera.move))
    add('static-camera', 'camera has no movement', { camera:{ ...(beat.camera || {}), shot:beat.camera?.shot || 'medium', move:'dollyIn', handheld:0.3 } });
  if (beat.camera && !SHOTS[beat.camera.shot]) add('bad-shot', `shot "${beat.camera.shot}" unknown`, { camera:{ ...beat.camera, shot:'medium' } });
  for (const c of beat.characters || []) {
    for (const req of REQUIRED_ACCESSORIES[c.archetype] || [])
      if (!(c.accessories || []).includes(req))
        add('missing-accessory', `${c.archetype} missing required ${req}`, { character:c.id, addAccessory:req });
    if (c.outfit && !OUTFITS_V6[c.outfit]) add('bad-outfit', `outfit "${c.outfit}" unknown`, { character:c.id, outfit:'plainRed' });
    if (c.bodyShape && !BODY_SHAPES[c.bodyShape]) add('bad-body', `bodyShape "${c.bodyShape}" unknown`, { character:c.id, bodyShape:'normal' });
    if (c.hairstyle && c.hairstyle !== 'none' && !HAIRSTYLES.includes(c.hairstyle))
      add('bad-hair', `hairstyle "${c.hairstyle}" unknown`, { character:c.id, hairstyle:'side' });
    if (!FACE_PRESETS_V4[c.face]) add('bad-face', `face "${c.face}" unknown`, { character:c.id, face:'neutral' });
    if (c.pose && !POSES[c.pose]) add('bad-pose', `pose "${c.pose}" unknown`, { character:c.id, pose:'neutral' });
    const [x, , z] = c.position || [0, 0, 0];
    if (Math.abs(x) > 2.6 || z > 1.6) add('character-cropped', `${c.id} at x=${x} z=${z} risks frame edge`, { character:c.id, position:[Math.sign(x) * 1.4, 0, -0.4] });
    // continuity: look may only change when a swap event declares it
    const prev = prevBeat?.characters?.find(p => p.id === c.id);
    if (prev && !beat.swaps?.some(sw => sw.character === c.id)) {
      for (const k of ['outfit','bodyShape','hairstyle'])
        if (prev[k] !== c[k]) add('continuity-break', `${c.id} ${k} ${prev[k]}->${c[k]} with no swap event`,
          { character:c.id, [k]:prev[k] });
      const lost = (prev.accessories || []).filter(a => !(c.accessories || []).includes(a)
        && !(REQUIRED_ACCESSORIES[c.archetype] || []).includes(a));
      if (lost.length) add('continuity-break', `${c.id} lost accessories ${lost.join(',')} with no swap event`,
        { character:c.id, accessories:prev.accessories });
    }
  }
  if ((beat.signage || []).length > 3) add('signage-clutter', `${beat.signage.length} text props > 3`, { signage:beat.signage.slice(0, 3) });
  for (const sg of beat.signage || []) if (!SIGNAGE_KINDS.includes(sg.kind) || !sg.text)
    add('bad-signage', `signage ${JSON.stringify(sg)} invalid`, { signage:(beat.signage || []).filter(x => SIGNAGE_KINDS.includes(x.kind) && x.text) });
  // script emotion vs planned face
  const emo = EMOTIONS.find(([re]) => re.test(beat.line.toLowerCase()));
  if (emo && beat.characters?.[0] && beat.characters[0].face !== emo[1] && beat.emotion !== emo[1])
    add('wrong-expression', `script reads ${emo[1]} but face is ${beat.characters[0].face}`,
      { character:beat.characters[0].id, face:emo[1], pose:emo[2], intensity:emo[3] });
  // rendered-frame stats: too dark / flat / blown / empty
  if (stats) {
    if (stats.meanLuminance < 0.16 || stats.darkFrac > 0.55)
      add('too-dark', `mean luminance ${stats.meanLuminance}, dark ${(stats.darkFrac * 100) | 0}%`,
        { lighting: INDOOR.includes(beat.environment) ? 'warmIndoor' : 'goldenSunset', grade:'golden', exposure:1.35, addFaceKey:true });
    else if (stats.meanLuminance > 0.88 || stats.brightFrac > 0.5)
      add('blown-out', `mean luminance ${stats.meanLuminance}`, { exposure:0.95, grade:'softPastel' });
    if (stats.contrast < 0.07) add('flat-lighting', `contrast ${stats.contrast} — no depth/shadow read`,
      { grade:'dramatic', addGodRays:!INDOOR.includes(beat.environment), addFaceKey:true });
    if (stats.saturation < 0.05) add('washed-colour', `saturation ${stats.saturation}`, { grade:'punch' });
  }
  return issues;
}
export const validatePlan = (plan, statsByBeat = {}) =>
  plan.beats.flatMap((b, i) => validateBeat(b, statsByBeat[b.index] || null, plan.beats[i - 1] || null));

// ---------- 3. AUTO-FIX: patch ONLY the broken thing ----------
export function autoFix(plan, issues) {
  const next = clone(plan), log = [];
  for (const iss of issues) {
    const beat = next.beats[iss.beat]; if (!beat) continue;
    const f = iss.fix || {}, before = clone(beat);
    for (const [k, v] of Object.entries(f)) {
      if (k === 'character' || k === 'addAccessory') continue;
      if (['outfit','bodyShape','hairstyle','face','pose','intensity','position','accessories'].includes(k) && f.character) {
        const c = beat.characters.find(x => x.id === f.character); if (c) {
          c[k] = v;
          if (k === 'face') { c.faceParts = { ...(FACE_PRESETS_V4[v] || {}) }; beat.emotion = v; }
        }
      } else beat[k] = v; // environment/lighting/grade/camera/exposure/addFaceKey/addGodRays
    }
    if (f.addAccessory && f.character) {
      const c = beat.characters.find(x => x.id === f.character);
      if (c && !c.accessories.includes(f.addAccessory)) c.accessories.push(f.addAccessory);
      // required accessory stays on for every later beat too (continuity)
      for (const b of next.beats.slice(iss.beat + 1)) { const c2 = b.characters.find(x => x.id === f.character);
        if (c2 && !c2.accessories.includes(f.addAccessory)) c2.accessories.push(f.addAccessory); }
    }
    log.push({ beat:iss.beat, code:iss.code, detail:iss.detail, patch:f,
      changed:Object.keys(f).filter(k => k !== 'character') });
    void before;
  }
  next.fixes = [...(next.fixes || []), ...log];
  return { plan:next, log };
}
// supervisor passes: 0 direction -> 1 plan -> 2 validate -> 3 fix -> 4 recheck -> 5 lock
export function supervisorPasses(plan, statsByBeat = {}, maxRounds = 4) {
  const report = [{ pass:0, name:'direction', note:`${plan.beats.length} beats, ${plan.totalDuration}s` },
    { pass:1, name:'plan', note:'shot list built' }];
  let current = plan, allFixes = [];
  for (let round = 0; round < maxRounds; round++) {
    const issues = validatePlan(current, round === 0 ? statsByBeat : {}); // frame stats only judge the render they came from
    report.push({ pass:2 + round, name:'validate', round, issues:issues.length,
      codes:[...new Set(issues.map(i => i.code))] });
    if (!issues.length) break;
    const { plan:fixed, log } = autoFix(current, issues);
    current = fixed; allFixes.push(...log);
    report.push({ pass:2 + round, name:'auto-fix', round, fixes:log.length });
  }
  const remaining = validatePlan(current);
  report.push({ pass:5, name:'lock', remainingIssues:remaining.length });
  return { plan:current, fixes:allFixes, report, remaining };
}

// ---------- 4. BUILD a beat into a Three scene (interchangeable looks applied) ----------
export function buildBeatScene(beat, t = 0.6) {
  const scene = new THREE.Scene();
  applyLighting(scene, beat.lighting);
  buildEnvironment(scene, beat.environment);
  if (beat.signage?.length) addSignage(scene, beat.signage); // director auto-adds readable text props
  if (beat.addGodRays) godRays(scene, {});
  if (beat.addFaceKey && INDOOR.includes(beat.environment)) windowShafts(scene, {});
  const chars = beat.characters.map(c => {
    const ch = makeArchetype(c.archetype, { bodyShape:c.bodyShape, outfitStyle:c.outfit,
      hairstyle: c.hairstyle || 'none', accessories:[] });
    for (const a of c.accessories || []) if (!(ch.accessories || []).includes(a)) addAccessory(ch, a);
    ch.root.position.set(...(c.position || [0, 0, -0.4]));
    ch.root.rotation.y = beat.characters.length > 1 ? (c.position[0] < 0 ? 0.3 : -0.3) : -0.12;
    scene.add(ch.root); contactShadow(scene, c.position?.[0] || 0, c.position?.[2] ?? -0.4, 0.66, 0.36);
    if (beat.addFaceKey) faceKeyLight(scene, ch, {});
    return { plan:c, char:ch };
  });
  return { scene, chars };
}
export function animateBeat(built, beat, camera, t = 0.6, u = 0.5) {
  applyCameraV3(camera, beat.camera.shot, t, beat.camera.move, u,
    { handheld:beat.camera.handheld || 0, dutch:beat.camera.dutch || 0, pushIn:beat.camera.move === 'dollyIn' ? 0.35 : 0 });
  for (const { plan:c, char } of built.chars) {
    if (c.action) animateV3(char, t, { action:c.action, expr:c.face, intensity:c.intensity });
    else animateRig(char, t, { pose:c.pose, clip:c.clip || undefined, expr:c.face, intensity:c.intensity });
    char.setFaceV4(c.faceParts && Object.keys(c.faceParts).length ? c.faceParts : c.face);
  }
  return built;
}
// swap transition helper for render loop: returns 0..1 progress + camera/char effect
export function swapTransitionFx(transition, u) { // u = 0..1 across ~0.35s around the swap frame
  const k = Math.min(1, Math.max(0, u));
  return { transition, progress:k, whipPan: transition === 'whip' ? Math.sin(k * Math.PI) * 2.4 : 0,
    spinY: transition === 'spin' ? k * Math.PI * 2 : 0, scalePop: transition === 'snap' ? 1 + Math.sin(k * Math.PI) * 0.12 : 1,
    poof: transition === 'poof' ? Math.sin(k * Math.PI) : 0, applyNewLookAt:0.5 };
}
export const DIRECTOR_RULES = [
  'Police ALWAYS wears policeCap (+badge+belt); required accessories are enforced in makeArchetype and rechecked by the validator.',
  'Camera never static: every beat has a move; hook = dollyIn, emotion = closeUp, dialogue = twoShot, walk/run = tracking.',
  'Face, skeleton pose and intensity come from the script emotion (expression-sync); validator flags wrong-expression.',
  'Lighting preset + grade follow time/place; frame stats (luminance/contrast/saturation) trigger targeted light fixes.',
  'Interchangeable: outfit/body/hairstyle/accessories may swap mid-video ONLY via a declared swap event (snap/whip/spin/poof/cutaway); otherwise continuity validator restores the previous look.',
  'Auto-fix patches only the broken field and logs it — the rest of the plan is untouched.',
];

```

### Full code — `engine/v2/signage.js`

```js
// RicksClip SIGNAGE / TEXT ENVIRONMENT ENGINE — readable words in the 3D world.
// Store signs, boards, labels, posters, price tags, product packaging (CHIPS/CHOCO),
// banners, road signs, calendars, notices. Generated from script context by the
// Director (plan.signage per beat), drawn as canvas textures, placed by rules:
// hero sign readable in frame, never covering faces, max 3 text props per beat,
// big bold sans, high contrast, slight tilt for hand-made feel.
import * as THREE from 'three';

export const SIGNAGE_KINDS = ['storeSign','board','label','poster','priceTag','packaging',
  'banner','roadSign','calendar','notice','namePlate','menuBoard'];
// script context -> signage the director auto-adds
export const SIGNAGE_RULES = [
  [/police|officer|station/, [{kind:'storeSign',text:'POLICE',sub:'STATION'},{kind:'notice',text:'WANTED',sub:'REWARD $1000'}]],
  [/shop|store|buy|sell|market|prize|counter/, [{kind:'storeSign',text:'PRIZE COUNTER',sub:'WINNER!'},{kind:'packaging',text:'CHIPS'},{kind:'packaging',text:'CHOCO'},{kind:'priceTag',text:'$5'}]],
  [/school|class|teacher|exam/, [{kind:'board',text:'ABC 123',sub:'CLASS'},{kind:'calendar',text:'OCTOBER'}]],
  [/kitchen|cook|food|restaurant/, [{kind:'menuBoard',text:'MENU',sub:'TEA $2 · CAKE $4'},{kind:'label',text:'SUGAR'}]],
  [/road|village|walk|drive|car/, [{kind:'roadSign',text:'VILLAGE',sub:'2 KM'}]],
  [/rich|mansion|gold|millionaire/, [{kind:'banner',text:'RICH!',sub:'$ $ $'},{kind:'namePlate',text:'MANSION'}]],
  [/palace|king|queen|royal/, [{kind:'banner',text:'ROYAL PALACE'},{kind:'poster',text:'LONG LIVE THE KING'}]],
  [/prison|jail|thief|steal/, [{kind:'notice',text:'WANTED',sub:'REWARD $1000'},{kind:'board',text:'CELL 9'}]],
  [/doctor|hospital|sick|headache/, [{kind:'storeSign',text:'CLINIC',sub:'OPEN'},{kind:'poster',text:'WASH HANDS'}]],
  [/farm|field|crop/, [{kind:'roadSign',text:'FARM',sub:'FRESH'}]],
  [/home|house|family|grandfather|grandmother/, [{kind:'namePlate',text:'HOME'},{kind:'calendar',text:'OCTOBER'}]],
  [/bank|loan/, [{kind:'storeSign',text:'BANK',sub:'LOANS'},{kind:'poster',text:'SAVE MONEY'}]],
];
export function signageForBeat(line = '', environment = '') {
  const s = line.toLowerCase(), out = [], seen = new Set(); // script words only
  for (const [re, items] of SIGNAGE_RULES) if (re.test(s))
    for (const it of items) if (!seen.has(it.kind + it.text)) { seen.add(it.kind + it.text); out.push({ ...it }); }
  return out.slice(0, 3); // placement rule: max 3 text props per beat (readability)
}
const PALETTES = { storeSign:['#1f3a8a','#ffffff','#f2c94c'], board:['#23402e','#ffffff','#ffd968'],
  label:['#ffffff','#16141a','#d93a2e'], poster:['#ffd968','#16141a','#d93a2e'],
  priceTag:['#d93a2e','#ffffff','#ffd968'], packaging:['#2f9e8f','#ffffff','#ffd968'],
  banner:['#b3262d','#ffffff','#f2c94c'], roadSign:['#1e6b3a','#ffffff','#ffffff'],
  calendar:['#ffffff','#16141a','#d93a2e'], notice:['#f4ead8','#16141a','#b3262d'],
  namePlate:['#8a5a2b','#ffffff','#f2c94c'], menuBoard:['#2b2b33','#ffd968','#ffffff'] };
const PACK_COLORS = { CHIPS:'#2f9e8f', CHOCO:'#8a4a2b', COOKIES:'#f2b01e', SHAMPOO:'#3a9be0', MILK:'#ffffff', TEA:'#d93a6b' };
export function signTexture({ kind = 'poster', text = 'HELLO', sub = '' } = {}) {
  const W = 512, H = kind === 'banner' || kind === 'storeSign' ? 192 : 320;
  const c = document.createElement('canvas'); c.width = W; c.height = H;
  const g = c.getContext('2d');
  let [bg, fg, accent] = PALETTES[kind] || PALETTES.poster;
  if (kind === 'packaging' && PACK_COLORS[text]) bg = PACK_COLORS[text];
  g.fillStyle = bg; g.fillRect(0, 0, W, H);
  g.strokeStyle = accent; g.lineWidth = 14; g.strokeRect(10, 10, W - 20, H - 20);
  if (kind === 'calendar') { g.fillStyle = accent; g.fillRect(0, 0, W, 74); }
  if (kind === 'priceTag') { g.beginPath(); g.arc(52, H / 2, 20, 0, 7); g.fillStyle = '#fff'; g.fill(); }
  g.fillStyle = fg; g.textAlign = 'center'; g.textBaseline = 'middle';
  const fit = (t, max, base) => { let s = base; g.font = `900 ${s}px Arial, sans-serif`;
    while (g.measureText(t).width > max && s > 18) { s -= 4; g.font = `900 ${s}px Arial, sans-serif`; } return s; };
  if (kind === 'calendar') {
    g.fillStyle = '#fff'; fit(text, W - 60, 54); g.fillText(text, W / 2, 40);
    g.fillStyle = fg; g.font = '700 34px Arial';
    for (let r = 0; r < 4; r++) for (let col = 0; col < 7; col++)
      g.fillText(String(r * 7 + col + 1), 62 + col * 65, 122 + r * 48);
    g.strokeStyle = accent; g.lineWidth = 6; g.beginPath(); g.arc(62 + 4 * 65, 122 + 48, 30, 0, 7); g.stroke();
  } else {
    fit(text, W - 70, kind === 'packaging' ? 92 : 84);
    g.fillText(text, W / 2, sub ? H / 2 - 34 : H / 2);
    if (sub) { g.fillStyle = accent === bg ? fg : accent; fit(sub, W - 80, 44); g.fillText(sub, W / 2, H / 2 + 52); }
    if (kind === 'packaging') { g.fillStyle = 'rgba(255,255,255,.9)';
      g.beginPath(); g.arc(W / 2, H - 52, 30, 0, 7); g.fill();
      g.fillStyle = '#16141a'; g.font = '900 30px Arial'; g.fillText('★', W / 2, H - 50); }
  }
  const t = new THREE.CanvasTexture(c); t.colorSpace = THREE.SRGBColorSpace; t.anisotropy = 8; return t;
}
// placement rules: hero sign high centre-back, poster left wall, packaging on counter
// right foreground, road sign roadside, calendar/notice wall right — never face height centre.
export const SIGNAGE_PLACEMENT = {
  storeSign:{ pos:[0, 3.95, -3.9], size:[3.4, 1.05] }, banner:{ pos:[0, 4.05, -3.85], size:[4.2, 1.1] },
  board:{ pos:[-3.1, 3.1, -3.95], size:[2.2, 1.5] }, menuBoard:{ pos:[3.2, 3.2, -3.95], size:[2.0, 1.4] },
  poster:{ pos:[-4.6, 2.9, -3.9], size:[1.25, 1.6], tilt:0.05 }, notice:{ pos:[4.6, 2.9, -3.9], size:[1.25, 1.6], tilt:-0.05 },
  calendar:{ pos:[3.4, 3.0, -3.95], size:[1.15, 1.45] }, namePlate:{ pos:[0, 3.9, -3.95], size:[1.7, 0.6] },
  roadSign:{ pos:[-2.85, 1.9, -1.7], size:[1.7, 1.05], pole:true }, label:{ pos:[1.9, 1.25, -1.6], size:[0.85, 0.55] },
  priceTag:{ pos:[2.5, 1.05, -1.2], size:[0.8, 0.5], tilt:-0.12 }, packaging:{ pos:[2.1, 0.85, -1.35], size:[0.72, 0.95], box:true },
};
export function makeSign(item, index = 0) {
  const p = SIGNAGE_PLACEMENT[item.kind] || SIGNAGE_PLACEMENT.poster;
  const g = new THREE.Group(); g.name = 'signage:' + item.kind + ':' + item.text;
  const [w, h] = p.size, offset = index * 0.95;
  const tex = signTexture(item);
  const face = new THREE.MeshStandardMaterial({ map:tex, roughness:0.75,
    emissive:0xffffff, emissiveMap:tex, emissiveIntensity:0.18 }); // readable in shade/night
  if (p.box) { // product packaging: real box, label on front
    const side = new THREE.MeshStandardMaterial({ color:PACK_COLORS[item.text] || 0x2f9e8f, roughness:0.8 });
    const box = new THREE.Mesh(new THREE.BoxGeometry(w, h, 0.42), [side, side, side, side, face, side]);
    box.castShadow = true; g.add(box);
  } else {
    const board = new THREE.Mesh(new THREE.BoxGeometry(w, h, 0.07),
      [0,0,0,0,face,0].map(m => m || new THREE.MeshStandardMaterial({ color:0x6b4a2b, roughness:0.9 })));
    board.castShadow = true; g.add(board);
    if (p.pole) { const pole = new THREE.Mesh(new THREE.CylinderGeometry(0.05, 0.06, 2.1, 10),
      new THREE.MeshStandardMaterial({ color:0x4a4a52, roughness:0.5, metalness:0.4 }));
      pole.position.y = -h / 2 - 0.9; g.add(pole); }
  }
  g.position.set(p.pos[0] + (item.kind === 'packaging' ? offset : 0), p.pos[1], p.pos[2]);
  g.rotation.z = p.tilt || 0; g.rotation.y = p.pos[0] < -3 ? 0.18 : p.pos[0] > 3 ? -0.18 : 0;
  return g;
}
export function addSignage(scene, items = []) {
  const group = new THREE.Group(); group.name = 'signage';
  let packIdx = 0;
  for (const item of items.slice(0, 3)) group.add(makeSign(item, item.kind === 'packaging' ? packIdx++ : 0));
  scene.add(group); return group;
}
export const SIGNAGE_RULES_DOC = [
  'Director auto-adds signage from script context (signageForBeat) — store signs, posters, packaging, road signs, calendars, notices.',
  'Max 3 text props per beat; hero sign high centre-back, posters/notices on side walls, packaging on counter foreground — never covering faces.',
  'Text is canvas-drawn bold sans, high contrast, auto-fit, slight emissive so it stays readable at night.',
  'Words must be generic/original (CHIPS, CHOCO, POLICE, WANTED) — never real brand logos.',
];

```

### Full code — `engine/v2/idea.js`

```js
// RicksClip IDEA / INSPIRATION ENGINE — topic finding with scoring.
// Sources -> candidate topics -> 6 tests (score 0-12) -> taken-topics check ->
// topic -> hook -> script formula pipeline. Commands: "topics" / "script".
export const IDEA_SOURCES = [
  { lane:'true-absurd', where:'true stories that sound fake: Darwin-adjacent, bizarre court cases, "man does X for 30 years"',
    search:'"the man who" absurd true story · unusual true stories list' },
  { lane:'stupid-inventions', where:'inventions that looked idiotic and won: pet rock logic, failed-then-genius products',
    search:'stupid inventions that made millions · rejected inventions that succeeded' },
  { lane:'escapes-heists', where:'prison escapes, heists, cons with a clever mechanism (never instructions for crime)',
    search:'most ingenious prison escapes · heists with a twist' },
  { lane:'animals', where:'animal legends: escape-artist octopus, mayor dog, bear soldier, pigeon heroes',
    search:'famous animals with jobs · animal escape artists true' },
  { lane:'numbers', where:'countable absurdity: 82 holes, 1,000 paperclips, 37 years of the same lunch',
    search:'world records absurd numbers · "for 40 years" same thing' },
  { lane:'til-reddit', where:'r/todayilearned, r/interestingasfuck — verify every claim at a primary source before scripting',
    search:'todayilearned top all time · TIL misunderstood genius' },
  { lane:'wikipedia-unusual', where:'Wikipedia: List of unusual deaths, List of fictional... no — List of unusual units, List of longest...',
    search:'site:en.wikipedia.org "List of unusual" · List of common misconceptions' },
  { lane:'misunderstood-genius', where:'mocked first, proven right later: scientists, athletes, builders, stubborn inventors',
    search:'laughed at then proved right · mocked inventor vindicated' },
];
// TAKEN — never remake these (reference transcripts + our own published/planned)
export const TAKEN_TOPICS = [
  'spike steering wheel / spike on steering', 'fake tree disguise escape', 'prison tunnel escape (reference version)',
  '82 holes / holes in body story', 'shampoo prize counter story', 'headache pill story',
  'button in the middle police story', 'driving summers / we buy summers story',
];
const norm = s => s.toLowerCase().replace(/[^a-z0-9 ]/g, ' ').split(/\s+/).filter(w => w.length > 3);
export function takenCheck(topic, extraTaken = []) {
  const words = new Set(norm(topic));
  for (const t of [...TAKEN_TOPICS, ...extraTaken]) {
    const tw = norm(t), hit = tw.filter(w => words.has(w)).length;
    if (hit >= Math.min(3, tw.length) && hit / tw.length >= 0.5)
      return { taken:true, match:t, overlap:hit };
  }
  return { taken:false };
}
// 6 tests, each 0-2. Pass = total >= 9 and no zero on real/mechanism.
export const IDEA_TESTS = [
  { id:'real', q:'Is it REAL and fact-checkable at a primary source?', hint:'Wikipedia/news/book — not only Reddit' },
  { id:'looksStupid', q:'Does the hero action LOOK stupid/doomed in sentence one?', hint:'mockable on sight' },
  { id:'mechanism', q:'Can the real mechanism be said in ONE breath?', hint:'the "ohh, THAT is why" line' },
  { id:'skeptics', q:'Are there natural SKEPTICS to argue with?', hint:'officials, family, experts, crowd' },
  { id:'number', q:'Is there a COUNTABLE number to repeat?', hint:'days, holes, rupees, attempts, years' },
  { id:'drawable', q:'Drawable hook + argument in our 3D sets?', hint:'one hero prop, one location, two characters max' },
];
export function scoreTopic(topic, scores = {}, extraTaken = []) {
  const taken = takenCheck(topic, extraTaken);
  const per = IDEA_TESTS.map(t => ({ id:t.id, score:Math.max(0, Math.min(2, scores[t.id] ?? 0)) }));
  const total = per.reduce((a, b) => a + b.score, 0);
  const verdict = taken.taken ? 'REJECT-taken' : total >= 9 && per[0].score > 0 && per[2].score > 0
    ? 'GREEN-light' : total >= 7 ? 'MAYBE-strengthen' : 'REJECT-weak';
  return { topic, total, max:12, per, taken, verdict };
}
export function rankTopics(candidates, extraTaken = []) { // [{topic, scores}]
  return candidates.map(c => scoreTopic(c.topic, c.scores, extraTaken))
    .sort((a, b) => (b.verdict === 'GREEN-light') - (a.verdict === 'GREEN-light') || b.total - a.total);
}
// topic -> hook -> script formula (misunderstood genius, ~150-170 words / 60s)
export function hookFor(topic) {
  return [
    `This man ${topic} — and everyone laughed at him.`,
    `He looked completely stupid. Until day [NUMBER].`,
    `Nobody believed him. Then the [SKEPTIC] saw it happen.`,
  ];
}
export function scriptOutline(topic) {
  return { topic, targetWords:'150-170', durationSec:60, beats:[
    { at:'0-3s', beat:'HOOK', line:`Absurd action in sentence one: "This man ${topic}." Hero prop big in frame.` },
    { at:'3-8s', beat:'YOU SEE', line:'"You see," + normal solutions everyone tried first — they all failed.' },
    { at:'8-20s', beat:'SKEPTICS', line:'Skeptics mock him in dialogue. Repeat the countable number.' },
    { at:'20-35s', beat:'NOTHING HAPPENS', line:'Days pass (calendar/number counter). Tension: maybe he IS stupid.' },
    { at:'35-45s', beat:'REVEAL ~70%', line:'Reality proves him right. Mechanism in one breath.' },
    { at:'45-55s', beat:'PAYOFF', line:'Skeptics flip. Visual punchline, hero pose, sign/banner gag.' },
    { at:'55-60s', beat:'LOOP', line:'Final line corrects the viewer too; last frame echoes first frame.' },
  ], rules:['Fact-check online first; numbers sourced in script notes.',
    'Three script variants, pick strongest; cut ALL dead air.',
    'Theme-only audio. Original words — never copy a reference transcript.',
    'Hand beats to Director Engine planScript() for camera/lighting/cast/signage.'] };
}
export const IDEA_COMMANDS = {
  topics:'"topics" -> research 8 lanes, return 10 candidates scored by 6 tests + taken-check, GREEN ones first with hook lines.',
  script:'"script <topic>" -> fact-check, 3 variants, formula outline filled, then Director shot list.',
  start:'"start" -> full pipeline: topic -> script -> director plan -> build -> supervisor -> render.',
};

```

### Full code — `engine/v2/props-v7.js`

```js
// RicksClip PROPS / ACCESSORIES V7 — handcuffs, purse, toy gun (cartoon only),
// goggles, camera, keys, wallet, briefcase, backpack, jewellery, shoes, more hats.
// addAccessory() in three-engine delegates unknown kinds here.
import * as THREE from 'three';
import { std, outline } from '../lib/characters.js';
import { TEX, texMat, fabricMat } from './depth.js';

export const ACCESSORIES_V7 = ['handcuffs','handbag','purse','toyGun','goggles','camera','keys',
  'wallet','briefcase','backpack','earrings','bracelet','ring','sneakers','boots','sandals',
  'fedora','flatCap','sunHat','headphones','umbrellaHat'];
function put(parent, geo, mat, pos = [0,0,0], rot = [0,0,0], scale = [1,1,1]) {
  const m = new THREE.Mesh(geo, mat); m.castShadow = true; outline(m, 0.04);
  m.position.set(...pos); m.rotation.set(...rot); m.scale.set(...scale); parent.add(m); return m;
}
const metal = (c = 0xc9d4dc) => texMat(TEX.metal(c), { rough:0.3, metal:0.65 });
const gold = () => std(0xf2c94c, 0.25, { metalness:0.8 });

export function addAccessoryV7(char, kind, color = 0x22222a) {
  const head = char.head, body = char.body, handR = char.arms[1].b, handL = char.arms[0].b;
  const g = new THREE.Group(); g.name = 'accessory:' + kind;
  if (kind === 'handcuffs') { // two steel rings + chain, held in right hand
    handR.add(g); g.position.set(0, -0.34, 0.05);
    for (const sd of [-1, 1]) put(g, new THREE.TorusGeometry(0.13, 0.028, 10, 28), metal(), [sd * 0.17, -0.1, 0], [0.3, sd * 0.4, 0]);
    for (let i = 0; i < 4; i++) put(g, new THREE.TorusGeometry(0.035, 0.012, 8, 16), metal(0x8a97a8), [-0.06 + i * 0.04, 0.02, 0], [i % 2 ? Math.PI / 2 : 0, 0, 0]);
  } else if (kind === 'handbag' || kind === 'purse') {
    handL.add(g); g.position.set(-0.05, -0.55, 0.05);
    const c = kind === 'purse' ? 0xd93a6b : 0x8e44ad;
    put(g, new THREE.BoxGeometry(0.42, 0.34, 0.16), fabricMat(c), [0, 0, 0]);
    put(g, new THREE.BoxGeometry(0.44, 0.1, 0.17), fabricMat(0x5e2a8e), [0, 0.16, 0]);
    put(g, new THREE.TorusGeometry(0.16, 0.025, 10, 24, Math.PI), std(0x2b1c10, 0.6), [0, 0.2, 0]);
    put(g, new THREE.SphereGeometry(0.045, 12, 8), gold(), [0, 0.12, 0.1]);
  } else if (kind === 'toyGun') { // cartoon water-pistol: bright, chunky, orange tip — never realistic
    handR.add(g); g.position.set(0, -0.32, 0.08); g.rotation.x = -0.4;
    put(g, new THREE.BoxGeometry(0.13, 0.2, 0.42), std(0x2eb8d9, 0.4), [0, 0.08, 0.12]);
    put(g, new THREE.CylinderGeometry(0.055, 0.055, 0.3, 14), std(0xffd968, 0.4), [0, 0.14, 0.42], [Math.PI / 2, 0, 0]);
    put(g, new THREE.CylinderGeometry(0.07, 0.07, 0.09, 14), std(0xff6b2e, 0.4), [0, 0.14, 0.6], [Math.PI / 2, 0, 0]); // orange toy tip
    put(g, new THREE.BoxGeometry(0.11, 0.26, 0.14), std(0xd93a6b, 0.45), [0, -0.1, 0.02], [0.35, 0, 0]);
    put(g, new THREE.SphereGeometry(0.09, 14, 10), std(0x7ae8ff, 0.2, { emissive:0x2eb8d9, emissiveIntensity:0.5 }), [0, 0.24, 0.05]); // water tank
  } else if (kind === 'goggles') {
    head.add(g);
    for (const sd of [-1, 1]) {
      put(g, new THREE.TorusGeometry(0.15, 0.045, 12, 28), std(0xff8a2e, 0.45), [sd * 0.2, 0.05, 0.46]);
      put(g, new THREE.CircleGeometry(0.14, 24), std(0x9ad4ff, 0.15, { emissive:0x3a7ab8, emissiveIntensity:0.35 }), [sd * 0.2, 0.05, 0.47]);
    }
    put(g, new THREE.BoxGeometry(0.16, 0.06, 0.04), std(0xff8a2e, 0.45), [0, 0.07, 0.47]);
    put(g, new THREE.TorusGeometry(0.52, 0.035, 10, 32), std(0x2b2b33, 0.7), [0, 0.05, 0], [Math.PI / 2.15, 0, 0]);
  } else if (kind === 'camera') { // hanging on strap, chest
    body.add(g); g.position.set(0, -0.02, 0.3);
    put(g, new THREE.BoxGeometry(0.34, 0.24, 0.16), std(0x2b2b33, 0.4), [0, 0, 0]);
    put(g, new THREE.CylinderGeometry(0.09, 0.1, 0.12, 20), metal(0x4a4a52), [0, 0, 0.13], [Math.PI / 2, 0, 0]);
    put(g, new THREE.CircleGeometry(0.06, 20), std(0x7ac7ff, 0.1, { emissive:0x2e8fd9, emissiveIntensity:0.8 }), [0, 0, 0.2]);
    put(g, new THREE.BoxGeometry(0.1, 0.06, 0.05), std(0xd93a2e, 0.4), [0.11, 0.15, 0]);
    for (const sd of [-1, 1]) put(g, new THREE.CylinderGeometry(0.016, 0.016, 0.55, 8), std(0x16141a, 0.8), [sd * 0.2, 0.32, -0.05], [0, 0, sd * 0.5]);
  } else if (kind === 'keys') {
    handR.add(g); g.position.set(0, -0.36, 0.05);
    put(g, new THREE.TorusGeometry(0.09, 0.018, 10, 24), metal(), [0, 0.05, 0]);
    for (let i = 0; i < 3; i++) { const a = -0.5 + i * 0.5;
      put(g, new THREE.BoxGeometry(0.045, 0.24, 0.02), i === 1 ? gold() : metal(), [Math.sin(a) * 0.12, -0.12, 0], [0, 0, a]);
      put(g, new THREE.BoxGeometry(0.07, 0.05, 0.02), i === 1 ? gold() : metal(), [Math.sin(a) * 0.12 + 0.03, -0.22, 0], [0, 0, a]); }
  } else if (kind === 'wallet') {
    handR.add(g); g.position.set(0, -0.34, 0.06); g.rotation.x = -0.5;
    put(g, new THREE.BoxGeometry(0.3, 0.2, 0.06), fabricMat(0x6b3a14), [0, 0, 0]);
    put(g, new THREE.BoxGeometry(0.26, 0.12, 0.02), std(0x7ac74f, 0.7), [0, 0.1, 0.01], [-0.25, 0, 0]); // cash peeking
    put(g, new THREE.BoxGeometry(0.3, 0.035, 0.065), std(0xf2c94c, 0.5), [0, -0.02, 0]);
  } else if (kind === 'briefcase') {
    handR.add(g); g.position.set(0.05, -0.62, 0.02);
    put(g, new THREE.BoxGeometry(0.62, 0.44, 0.16), fabricMat(0x4a2c14), [0, 0, 0]);
    put(g, new THREE.BoxGeometry(0.64, 0.07, 0.17), std(0x2b1c10, 0.6), [0, 0.1, 0]);
    put(g, new THREE.TorusGeometry(0.13, 0.028, 10, 24, Math.PI), std(0x2b1c10, 0.5), [0, 0.24, 0]);
    for (const sd of [-1, 1]) put(g, new THREE.BoxGeometry(0.09, 0.09, 0.03), gold(), [sd * 0.18, 0.1, 0.09]);
  } else if (kind === 'backpack') {
    body.add(g); g.position.set(0, 0.02, -0.34);
    put(g, new THREE.BoxGeometry(0.52, 0.66, 0.3), fabricMat(0x2e8fd9), [0, 0, 0]);
    put(g, new THREE.BoxGeometry(0.38, 0.3, 0.1), fabricMat(0xff8a2e), [0, -0.12, -0.18]);
    put(g, new THREE.TorusGeometry(0.11, 0.03, 10, 20, Math.PI), std(0x1e4478, 0.7), [0, 0.36, 0]);
    for (const sd of [-1, 1]) put(g, new THREE.TorusGeometry(0.2, 0.035, 10, 24), std(0x1e4478, 0.7), [sd * 0.24, 0.08, 0.22], [0.3, sd * 0.5, 0]);
  } else if (kind === 'earrings') {
    head.add(g);
    for (const sd of [-1, 1]) { put(g, new THREE.SphereGeometry(0.04, 12, 8), gold(), [sd * 0.5, -0.05, 0.08]);
      put(g, new THREE.OctahedronGeometry(0.055), std(0xff5c8a, 0.2, { emissive:0xd93a6b, emissiveIntensity:0.6 }), [sd * 0.5, -0.2, 0.08]); }
  } else if (kind === 'bracelet') {
    handL.add(g); g.position.set(0, -0.2, 0);
    put(g, new THREE.TorusGeometry(0.065, 0.022, 10, 24), gold(), [0, 0, 0], [Math.PI / 2, 0, 0]);
    for (let i = 0; i < 6; i++) put(g, new THREE.SphereGeometry(0.025, 10, 8),
      std([0xff5c8a,0x2eb8d9,0xffd968][i % 3], 0.25), [Math.cos(i) * 0.065, 0, Math.sin(i) * 0.065]);
  } else if (kind === 'ring') {
    handR.add(g); g.position.set(0.03, -0.3, 0.04);
    put(g, new THREE.TorusGeometry(0.045, 0.016, 10, 24), gold(), [0, 0, 0], [Math.PI / 2.4, 0, 0]);
    put(g, new THREE.OctahedronGeometry(0.04), std(0xbfefff, 0.1, { emissive:0x7ac7ff, emissiveIntensity:1.2 }), [0, 0.05, 0.02]);
  } else if (kind === 'sneakers' || kind === 'boots' || kind === 'sandals') {
    char.legs.forEach((leg, i) => { const f = new THREE.Group(); f.name = 'accessory:' + kind;
      f.position.set(0, -0.44, 0.04); leg.b.add(f);
      if (kind === 'sneakers') { put(f, new THREE.BoxGeometry(0.17, 0.11, 0.36), fabricMat(i ? 0xd93a2e : 0x2e8fd9), [0, 0.02, 0.05]);
        put(f, new THREE.BoxGeometry(0.18, 0.045, 0.38), std(0xffffff, 0.7), [0, -0.04, 0.05]);
        put(f, new THREE.BoxGeometry(0.13, 0.03, 0.16), std(0xffffff, 0.8), [0, 0.09, 0.1], [-0.3, 0, 0]); }
      else if (kind === 'boots') { put(f, new THREE.CylinderGeometry(0.1, 0.11, 0.34, 16), fabricMat(0x4a2c14), [0, 0.18, 0]);
        put(f, new THREE.BoxGeometry(0.17, 0.13, 0.38), fabricMat(0x6b3a14), [0, 0.0, 0.06]);
        put(f, new THREE.BoxGeometry(0.18, 0.05, 0.4), std(0x2b1c10, 0.8), [0, -0.06, 0.06]); }
      else { put(f, new THREE.BoxGeometry(0.16, 0.04, 0.36), fabricMat(0xd9a877), [0, -0.03, 0.05]);
        put(f, new THREE.TorusGeometry(0.07, 0.02, 8, 18, Math.PI), std(0xd93a6b, 0.6), [0, 0.0, 0.12], [0.5, 0, 0]); }
    });
    return char;
  } else if (kind === 'fedora' || kind === 'flatCap' || kind === 'sunHat') {
    head.add(g);
    if (kind === 'fedora') { put(g, new THREE.CylinderGeometry(0.66, 0.7, 0.05, 28), fabricMat(0x5e4a3a), [0, 0.44, 0], [0.06, 0, -0.05]);
      put(g, new THREE.CylinderGeometry(0.4, 0.47, 0.32, 24), fabricMat(0x6b5544), [0, 0.6, 0], [0.06, 0, -0.05]);
      put(g, new THREE.CylinderGeometry(0.475, 0.475, 0.1, 24), fabricMat(0x2b2b33), [0, 0.5, 0], [0.06, 0, -0.05]); }
    else if (kind === 'flatCap') { put(g, new THREE.SphereGeometry(0.52, 24, 14, 0, Math.PI * 2, 0, Math.PI * 0.42), texMat(TEX.stripes(0x8a97a8, 0x5e6b7a, [3, 1])), [0, 0.18, 0], [0, 0, 0], [1, 0.75, 1]);
      put(g, new THREE.CylinderGeometry(0.34, 0.34, 0.04, 20, 1, false, -Math.PI / 2, Math.PI), fabricMat(0x5e6b7a), [0, 0.36, 0.42], [0.28, 0, 0]); }
    else { put(g, new THREE.CylinderGeometry(0.85, 0.9, 0.04, 32), fabricMat(0xf2d9a8), [0, 0.4, 0], [0.05, 0, 0.04]);
      put(g, new THREE.SphereGeometry(0.44, 24, 14, 0, Math.PI * 2, 0, Math.PI * 0.5), fabricMat(0xf7e3b8), [0, 0.4, 0]);
      put(g, new THREE.TorusGeometry(0.44, 0.045, 10, 28), fabricMat(0xff6b9a), [0, 0.44, 0], [Math.PI / 2, 0, 0]); }
  } else if (kind === 'headphones') {
    head.add(g);
    put(g, new THREE.TorusGeometry(0.54, 0.045, 10, 32, Math.PI), std(0x2b2b33, 0.5), [0, 0.08, 0], [0, 0, 0]);
    for (const sd of [-1, 1]) put(g, new THREE.CylinderGeometry(0.17, 0.17, 0.11, 20), std(0xd93a2e, 0.45), [sd * 0.54, 0.02, 0], [0, 0, Math.PI / 2]);
  } else if (kind === 'umbrellaHat') {
    head.add(g);
    put(g, new THREE.ConeGeometry(0.85, 0.4, 20, 1, true), texMat(TEX.stripes(0xffd968, 0x2eb8d9, [4, 1])), [0, 0.85, 0]);
    put(g, new THREE.CylinderGeometry(0.025, 0.025, 0.4, 8), std(0x4a4a52, 0.5), [0, 0.55, 0]);
  } else return null;
  return char;
}

```

## Eyewear fix (2026-12-17)
Goggles/glasses/sunglasses ab `engine/v2/eyewear.js` se: **round lenses** (square/rectangle hata diya),
transparent domed lens (glasses opacity 0.16 clear, goggles 0.28 blue, sunglasses 0.62 dark-transparent),
aankhein lens ke through dikhti hain, proper rim torus + curved bridge + temple arms/ear hooks + hinge,
goggles mein thick orange rim + side shields + elastic strap (back arc, aankhon par bar nahi).
`addAccessory(char,'glasses'|'sunglasses'|'goggles')`. 3D eyewear lagne par drawn face-glasses auto off.
QA: `ricksclip-goggles-fix-sheet.jpg`.


## Scientist pack + Lighting alignment + Colour/Nature (2026-12-17)
- **Scientist** (`engine/v2/scientist.js`): archetypes `scientist` (wild white hair
  `wild` hairstyle #21, `labCoat` garment, goggles+gloves REQUIRED), `labAssistant`
  (bun, glasses, `labCoatAssistant`, gloves+idBadge), `labAssistant2` (spiky,
  goggles, `labCoatPink`). Lab coat = open front, lapels, tie, patch pockets,
  pens. Accessories: `gloves`, `idBadge`, `stethoscope`. Held props via
  `addProp`: `flask`, `roundFlask`, `beaker`, `testTube`, `syringe` (cartoon,
  blunt), `magnifier`, `microscopeProp`.
- **chemistryLab** environment (29th): benches+cabinets, glowing bubbling
  glassware row, test-tube racks, Bunsen flame + flask over flame, microscope,
  atom model (orbiting electrons), periodic-table + whiteboard-formula boards,
  bottle shelves, fume hood, stools, safety sign, colourful liquid glow pools.
  Lighting preset `lab` (cool key, teal rim, crisp shadows). Director keywords:
  scientist/professor/inventor/assistant/lab/chemistry/chemical/experiment/
  potion/flask -> cast + chemistryLab + lab lighting + neonLab grade.
  QA: `ricksclip-scientist-sheet.jpg`, demo `demo-scientist.html`.
- **Lighting/shadow alignment** (`depth.js`): `sunAngles(dir)` derives shadow
  length/softness/darkness from sun elevation (time of day): low sun = long,
  soft, lighter shadows; noon/lab = short crisp. Per-preset
  `shadowRadius/shadowIntensity/rim/rimI/wrapI`. Rim opposite key azimuth,
  sky-tinted light-wrap fill + ground bounce. `contactShadow` elongates away
  from sun (grounding). Outfit fabric = MeshPhysicalMaterial sheen+bump;
  `applyMaterialLightResponse(scene)` tints sheen/emissive with preset colour
  temperature (Director calls it after cast). Legacy rig flag for QA compare.
  QA: `ricksclip-lighting-align-sheet.jpg`, demo `demo-lighting-align.html`.
- **Colour LUTs** (`v3.js` GRADES): + `poppy`, `candyPop`, `sunsetGlow`,
  `eveningVibe`, `mintFresh`, `royalGold`, `neonLab` with vibrance (muted
  colours pop, saturated protected), hue shift, split-tone shadow/highlight
  tints. `ENV_GRADES`/`gradeForEnv(env,lighting)` gives each environment a
  signature grade (Director plan uses it). Sky is now 5-stop gradient
  (top/mid/horizon/bottom + sun halo); `ENV_HUES` blends per-environment
  mid-sky/fog hue over the preset (evening/sunset vibes per place).
- **Nature recode**: grass = curved tapered blades, vertex-colour gradient
  (dark base -> bright tip), dense clumps (`grassClump`), wind sway; trees =
  `foliageCrown` layered foliage (dark core, leaf-textured clusters, bright
  top, leaf cards). Roads: `gravel`/`sand` types added, muddy = mud texture +
  wheel ruts + puddles, gravel shoulders + edge stones everywhere.
- **Textures everywhere**: new TEX `gravel`, `mud`, `leaf`, `wallpaper`,
  `floorTiles`, `carpet`, `concrete`, `sand`; `texMat` adds bumpMap by
  default. Rooms: wallpaper + wainscot + carpet + wood floor; kitchen tile
  backsplash; furniture fabric/wood/marble; market gravel, battlefield mud,
  plaza/pool floor tiles, castle cobble road.
  QA: `ricksclip-colour-nature-sheet.jpg`, demo `demo-colour.html`.

### scientist.js (full code)
```js
// RicksClip SCIENTIST PACK — scientist + assistants, chemistry lab environment,
// colourful bubbling liquids, lab props. Original modelled 3D, ink outline,
// anti-static (bubbles rise, Bunsen flame flickers, smoke curls, liquids glow-pulse).
import * as THREE from 'three';
import { std, outline } from '../lib/characters.js';
import { mat, box, cyl, ball, ground, sign } from '../lib/props.js';
import { TEX, texMat, fabricMat, registerAnim, lampPool, glowSprite, particles, contactShadow } from './depth.js';

export const LAB_LIQUIDS = [0x2ee66b, 0xff3ea5, 0x2eb8ff, 0xffb02e, 0x9a5cff, 0xff4a3e, 0x2ee6d6, 0xd6ff3e];
export const LAB_PROPS = ['flask', 'roundFlask', 'beaker', 'testTube', 'syringe', 'magnifier', 'microscopeProp'];
export const LAB_ACCESSORIES = ['gloves', 'idBadge', 'stethoscope'];

const glassMat = () => new THREE.MeshPhysicalMaterial({ color:0xd8f4ff, roughness:0.08, metalness:0,
  transparent:true, opacity:0.32, clearcoat:1, side:THREE.DoubleSide, depthWrite:false });
const liquidMat = c => new THREE.MeshStandardMaterial({ color:c, emissive:c, emissiveIntensity:0.85, roughness:0.25 });
function put(parent, geo, material, pos=[0,0,0], rot=[0,0,0], scale=[1,1,1], ol=0.04){
  const m=new THREE.Mesh(geo,material); m.castShadow=true; m.receiveShadow=true;
  if(ol) outline(m,ol); m.position.set(...pos); m.rotation.set(...rot); m.scale.set(...scale);
  parent.add(m); return m;
}
// bubbles inside a liquid volume; registered on scene when scene given
function bubbles(scene, parent, r, h, color, n=7){
  const bs=[];
  for(let i=0;i<n;i++){
    const b=put(parent,new THREE.SphereGeometry(0.016+((i*29)%3)*0.01,10,8),
      new THREE.MeshStandardMaterial({color:0xffffff,emissive:color,emissiveIntensity:0.7,transparent:true,opacity:0.85,roughness:0.15}),
      [Math.sin(i*2.4)*r*0.6, -h/2+((i*37)%10)/10*h, Math.cos(i*2.4)*r*0.6],[0,0,0],[1,1,1],0);
    bs.push([b, 0.25+((i*41)%10)/22, ((i*53)%10)/10]);
  }
  if(scene) registerAnim(scene,t=>{ for(const [b,sp,ph] of bs){
    const u=((t*sp+ph)%1); b.position.y=-h/2+u*h; const s=0.7+u*0.7; b.scale.setScalar(s); } });
  return bs;
}
function smoke(scene, parent, x, y, z, color=0xcfe8d8, n=6, s=1){
  const puffs=[];
  for(let i=0;i<n;i++){
    const sp=glowSprite(color, 0.34*s, 0.30); sp.position.set(x,y,z); parent.add(sp);
    puffs.push([sp, i/n]);
  }
  if(scene) registerAnim(scene,t=>{ for(const [sp,ph] of puffs){
    const u=((t*0.22+ph)%1);
    sp.position.set(x+Math.sin((u*5)+ph*9)*0.09*s, y+u*0.85*s, z);
    sp.scale.setScalar((0.22+u*0.55)*s); sp.material.opacity=0.34*(1-u); } });
}

// ---------- glassware (scene optional: enables bubble/smoke animation) ----------
export function makeFlask(color=0x2ee66b, s=1, scene=null){ // Erlenmeyer
  const g=new THREE.Group(); g.name='lab:flask'; g.scale.setScalar(s);
  const pts=[[0.001,0],[0.21,0],[0.215,0.03],[0.085,0.34],[0.075,0.46],[0.095,0.5],[0.095,0.54],[0.075,0.54]]
    .map(p=>new THREE.Vector2(p[0],p[1]));
  const glass=put(g,new THREE.LatheGeometry(pts,28),glassMat(),[0,0,0],[0,0,0],[1,1,1],0.05);
  glass.renderOrder=3;
  const liqPts=[[0.001,0.015],[0.19,0.015],[0.185,0.05],[0.135,0.2],[0.001,0.2]].map(p=>new THREE.Vector2(p[0],p[1]));
  const liq=put(g,new THREE.LatheGeometry(liqPts,24),liquidMat(color),[0,0,0],[0,0,0],[1,1,1],0);
  const bub=new THREE.Group(); bub.position.y=0.11; g.add(bub); bubbles(scene,bub,0.13,0.16,color,8);
  if(scene){ registerAnim(scene,t=>{ liq.material.emissiveIntensity=0.75+Math.sin(t*2.6+color%7)*0.25; });
    smoke(scene,g,0,0.56,0,color,5,0.8); }
  return g;
}
export function makeRoundFlask(color=0xff3ea5, s=1, scene=null){
  const g=new THREE.Group(); g.name='lab:roundFlask'; g.scale.setScalar(s);
  const glass=put(g,new THREE.SphereGeometry(0.24,28,20),glassMat(),[0,0.24,0],[0,0,0],[1,1,1],0.05); glass.renderOrder=3;
  put(g,new THREE.CylinderGeometry(0.075,0.09,0.26,20,1,true),glassMat(),[0,0.52,0],[0,0,0],[1,1,1],0.05);
  put(g,new THREE.TorusGeometry(0.082,0.018,10,24),glassMat(),[0,0.65,0],[Math.PI/2,0,0],[1,1,1],0);
  const liq=put(g,new THREE.SphereGeometry(0.215,24,16,0,Math.PI*2,Math.PI*0.42,Math.PI*0.58),liquidMat(color),[0,0.24,0],[0,0,0],[1,1,1],0);
  const bub=new THREE.Group(); bub.position.y=0.17; g.add(bub); bubbles(scene,bub,0.14,0.2,color,9);
  if(scene){ registerAnim(scene,t=>{ liq.material.emissiveIntensity=0.8+Math.sin(t*3.1+color%5)*0.3; });
    smoke(scene,g,0,0.68,0,color,6,0.9); }
  return g;
}
export function makeBeaker(color=0x2eb8ff, s=1, scene=null){
  const g=new THREE.Group(); g.name='lab:beaker'; g.scale.setScalar(s);
  const glass=put(g,new THREE.CylinderGeometry(0.19,0.165,0.42,26,1,true),glassMat(),[0,0.21,0],[0,0,0],[1,1,1],0.05);
  glass.renderOrder=3;
  put(g,new THREE.CylinderGeometry(0.165,0.165,0.025,26),glassMat(),[0,0.015,0],[0,0,0],[1,1,1],0);
  put(g,new THREE.TorusGeometry(0.19,0.016,10,30),glassMat(),[0,0.42,0],[Math.PI/2,0,0],[1,1,1],0);
  for(let i=0;i<3;i++) put(g,new THREE.BoxGeometry(0.07,0.014,0.01),std(0xffffff,0.5),[0.1,0.14+i*0.1,0.155],[0,0.6,0],[1,1,1],0); // measure ticks
  const liq=put(g,new THREE.CylinderGeometry(0.17,0.15,0.24,24),liquidMat(color),[0,0.14,0],[0,0,0],[1,1,1],0);
  const bub=new THREE.Group(); bub.position.y=0.14; g.add(bub); bubbles(scene,bub,0.11,0.2,color,7);
  if(scene) registerAnim(scene,t=>{ liq.material.emissiveIntensity=0.7+Math.sin(t*2.2+color%9)*0.25; });
  return g;
}
export function makeTestTube(color=0xffb02e, s=1, scene=null){
  const g=new THREE.Group(); g.name='lab:testTube'; g.scale.setScalar(s);
  const glass=put(g,new THREE.CylinderGeometry(0.055,0.055,0.42,18,1,true),glassMat(),[0,0.24,0],[0,0,0],[1,1,1],0.06);
  glass.renderOrder=3;
  put(g,new THREE.SphereGeometry(0.055,18,10,0,Math.PI*2,Math.PI/2,Math.PI/2),glassMat(),[0,0.03,0],[0,0,0],[1,1,1],0);
  put(g,new THREE.TorusGeometry(0.057,0.012,8,20),glassMat(),[0,0.45,0],[Math.PI/2,0,0],[1,1,1],0);
  put(g,new THREE.CylinderGeometry(0.045,0.045,0.2,16),liquidMat(color),[0,0.14,0],[0,0,0],[1,1,1],0);
  const bub=new THREE.Group(); bub.position.y=0.14; g.add(bub); bubbles(scene,bub,0.03,0.16,color,5);
  return g;
}
export function makeBottle(color=0x9a5cff, s=1, label='H2O'){
  const g=new THREE.Group(); g.name='lab:bottle'; g.scale.setScalar(s);
  put(g,new THREE.CylinderGeometry(0.11,0.12,0.34,20),liquidMat(color),[0,0.17,0]);
  put(g,new THREE.CylinderGeometry(0.045,0.09,0.12,16),liquidMat(color),[0,0.4,0]);
  put(g,new THREE.CylinderGeometry(0.055,0.055,0.07,16),std(0x2b2b33,0.5),[0,0.49,0]); // cap
  const lab=sign([label],{w:0.17,h:0.13,bg:'#ffffff',fg:'#16141a',border:'#16141a'});
  lab.position.set(0,0.18,0.115); g.add(lab);
  return g;
}
export function makeTestTubeRack(scene=null){
  const g=new THREE.Group(); g.name='lab:tubeRack';
  const wood=texMat(TEX.wood(0x8a5a2b,[2,1]));
  put(g,new THREE.BoxGeometry(0.95,0.06,0.3),wood,[0,0.34,0]);
  put(g,new THREE.BoxGeometry(0.95,0.06,0.3),wood,[0,0.03,0]);
  for(const sd of[-1,1]) put(g,new THREE.BoxGeometry(0.06,0.37,0.3),wood,[sd*0.45,0.19,0]);
  for(let i=0;i<5;i++){ const tube=makeTestTube(LAB_LIQUIDS[i%LAB_LIQUIDS.length],1,scene);
    tube.position.set(-0.36+i*0.18,0.1,0); tube.rotation.z=(i%2?0.05:-0.05); g.add(tube); }
  return g;
}
export function makeBunsen(scene=null, s=1){
  const g=new THREE.Group(); g.name='lab:bunsen'; g.scale.setScalar(s);
  const metal=texMat(TEX.metal(0x8a97a8),{rough:0.35,metal:0.6});
  put(g,new THREE.CylinderGeometry(0.17,0.2,0.05,22),metal,[0,0.025,0]);
  put(g,new THREE.CylinderGeometry(0.045,0.055,0.42,16),metal,[0,0.26,0]);
  put(g,new THREE.TorusGeometry(0.06,0.018,8,20),std(0xd93a2e,0.5),[0,0.13,0],[Math.PI/2,0,0]);
  const hosePts=[new THREE.Vector3(0.05,0.08,0),new THREE.Vector3(0.3,0.03,0.12),new THREE.Vector3(0.55,0.02,0.3)];
  put(g,new THREE.TubeGeometry(new THREE.CatmullRomCurve3(hosePts),16,0.025,8),std(0xd93a2e,0.7),[0,0,0],[0,0,0],[1,1,1],0);
  const flame=put(g,new THREE.ConeGeometry(0.085,0.42,18),
    new THREE.MeshStandardMaterial({color:0x7ac7ff,emissive:0x2e8fd9,emissiveIntensity:2.4,transparent:true,opacity:0.85,roughness:0.3}),
    [0,0.68,0],[0,0,0],[1,1,1],0);
  const core=put(g,new THREE.ConeGeometry(0.04,0.24,14),
    new THREE.MeshStandardMaterial({color:0xd8f4ff,emissive:0xbfefff,emissiveIntensity:2.8,transparent:true,opacity:0.95}),
    [0,0.58,0],[0,0,0],[1,1,1],0);
  const halo=glowSprite(0x5cb8ff,1.1,0.5); halo.position.set(0,0.7,0); g.add(halo);
  if(scene) registerAnim(scene,t=>{ const f=1+Math.sin(t*13)*0.13+Math.sin(t*29)*0.07;
    flame.scale.set(2-f>0?1/Math.sqrt(f):1,f,1); flame.rotation.z=Math.sin(t*9)*0.06;
    core.scale.y=f; halo.material.opacity=0.42+Math.sin(t*17)*0.1; });
  return g;
}
export function makeMicroscope(s=1){
  const g=new THREE.Group(); g.name='lab:microscope'; g.scale.setScalar(s);
  const metal=texMat(TEX.metal(0x3a3f46),{rough:0.35,metal:0.6});
  put(g,new THREE.BoxGeometry(0.42,0.07,0.55),metal,[0,0.035,0]);
  put(g,new THREE.BoxGeometry(0.46,0.045,0.46),metal,[0,0.34,0.02]); // stage
  put(g,new THREE.BoxGeometry(0.3,0.02,0.14),std(0xbfefff,0.2),[0,0.375,0.02]); // slide
  put(g,new THREE.SphereGeometry(0.035,12,8),liquidMat(0xff3ea5),[0,0.4,0.02],[0,0,0],[1,0.5,1],0);
  const arm=put(g,new THREE.BoxGeometry(0.09,0.62,0.09),metal,[0,0.42,-0.2],[0.35,0,0]);
  const tube=put(g,new THREE.CylinderGeometry(0.055,0.065,0.52,16),metal,[0,0.66,-0.02],[0.5,0,0]);
  put(g,new THREE.CylinderGeometry(0.04,0.04,0.1,14),std(0x16141a,0.4),[0,0.9,-0.14],[0.5,0,0]); // eyepiece
  put(g,new THREE.CylinderGeometry(0.035,0.05,0.12,14),std(0xf2c94c,0.3,{metalness:0.7}),[0,0.44,0.1],[0.5,0,0]); // objective
  for(const sd of[-1,1]) put(g,new THREE.CylinderGeometry(0.07,0.07,0.04,18),std(0x2b2b33,0.5),[sd*0.11,0.52,-0.16],[0,0,Math.PI/2]); // focus knobs
  const mirror=put(g,new THREE.CylinderGeometry(0.09,0.09,0.02,20),
    new THREE.MeshStandardMaterial({color:0xd8f4ff,roughness:0.05,metalness:0.9,emissive:0x9ad4ff,emissiveIntensity:0.5}),
    [0,0.16,0.02],[0.7,0,0]);
  return g;
}
export function makeAtomModel(scene=null, s=1){
  const g=new THREE.Group(); g.name='lab:atom'; g.scale.setScalar(s);
  put(g,new THREE.CylinderGeometry(0.16,0.2,0.05,20),std(0x2b2b33,0.5),[0,0.025,0]);
  put(g,new THREE.CylinderGeometry(0.025,0.025,0.3,10),std(0x8a97a8,0.4),[0,0.2,0]);
  const core=new THREE.Group(); core.position.y=0.62; g.add(core);
  put(core,new THREE.SphereGeometry(0.11,20,14),
    new THREE.MeshStandardMaterial({color:0xffd968,emissive:0xf2b01e,emissiveIntensity:1.6,roughness:0.3}),[0,0,0],[0,0,0],[1,1,1],0);
  const rings=[];
  [0xff3ea5,0x2eb8ff,0x2ee66b].forEach((c,i)=>{
    const ring=new THREE.Group(); ring.rotation.set(i*1.05,i*0.7,0); core.add(ring);
    put(ring,new THREE.TorusGeometry(0.3,0.012,8,44),std(c,0.4,{emissive:c,emissiveIntensity:0.7}),[0,0,0],[0,0,0],[1,1,1],0);
    const e=put(ring,new THREE.SphereGeometry(0.045,14,10),
      new THREE.MeshStandardMaterial({color:c,emissive:c,emissiveIntensity:1.8,roughness:0.25}),[0.3,0,0],[0,0,0],[1,1,1],0);
    rings.push([ring,e,i]);
  });
  if(scene) registerAnim(scene,t=>{ for(const [ring,e,i] of rings){
    const a=t*(1.6+i*0.5)+i*2.1; e.position.set(Math.cos(a)*0.3,Math.sin(a)*0.3,0);
    ring.rotation.y+=0.0; } core.rotation.y=t*0.5; });
  return g;
}

// ---------- wall art: periodic table + whiteboard formulas (canvas textures) ----------
function canvasBoard(w,h,draw){
  const c=document.createElement('canvas'); c.width=w; c.height=h; draw(c.getContext('2d'),w,h);
  const t=new THREE.CanvasTexture(c); t.colorSpace=THREE.SRGBColorSpace; t.anisotropy=8; return t;
}
export function periodicTableTexture(){
  const els=[['H','#7ac7ff'],['He','#c99aff'],['Li','#ff9a6b'],['Be','#ffd968'],['B','#7ae8a8'],['C','#e8e8e8'],
    ['N','#5cb8ff'],['O','#ff6b6b'],['F','#a8ff7a'],['Ne','#c99aff'],['Na','#ff9a6b'],['Mg','#ffd968'],
    ['Al','#d9dee6'],['Si','#f2c98a'],['P','#ff8a5c'],['S','#ffe93e'],['Cl','#7ae86b'],['Ar','#c99aff'],
    ['K','#ff9a6b'],['Ca','#ffd968'],['Fe','#e08a5c'],['Cu','#f2a56b'],['Zn','#b8c9d9'],['Ag','#e8ecf2'],
    ['Au','#ffd23f'],['Hg','#c9d4dc'],['Pb','#8a97a8'],['U','#7ae86b']];
  return canvasBoard(1024,640,(g,w,h)=>{
    g.fillStyle='#10233e'; g.fillRect(0,0,w,h);
    g.fillStyle='#ffffff'; g.font='900 52px Arial'; g.textAlign='center';
    g.fillText('PERIODIC TABLE',w/2,62);
    const cols=7, cw=(w-80)/cols, ch=(h-130)/4;
    els.forEach(([sym,col],i)=>{
      const x=40+(i%cols)*cw, y=95+Math.floor(i/cols)*ch;
      g.fillStyle=col; g.beginPath(); g.roundRect(x+5,y+5,cw-10,ch-10,14); g.fill();
      g.fillStyle='#16141a'; g.font='900 54px Arial'; g.fillText(sym,x+cw/2,y+ch/2+4);
      g.font='700 24px Arial'; g.fillText(String(i+1),x+cw/2,y+34);
    });
  });
}
export function whiteboardTexture(){
  return canvasBoard(1024,640,(g,w,h)=>{
    g.fillStyle='#f7fbff'; g.fillRect(0,0,w,h);
    g.strokeStyle='#c9d4dc'; g.lineWidth=10; g.strokeRect(8,8,w-16,h-16);
    g.textAlign='left';
    g.fillStyle='#1f3a8a'; g.font='900 64px Arial'; g.fillText('H₂O + CO₂ → ?',50,95);
    g.fillStyle='#d93a2e'; g.font='900 58px Arial'; g.fillText('E = mc²',50,200);
    g.fillStyle='#1e7a4a'; g.font='800 52px Arial'; g.fillText('Na + Cl → NaCl',50,300);
    g.fillStyle='#7a2a8e'; g.font='800 52px Arial'; g.fillText('pH 7 = neutral',50,400);
    // molecule sketch
    g.strokeStyle='#16141a'; g.lineWidth=9;
    const cx=760,cy=330;
    for(const [dx,dy] of [[-120,60],[120,60],[0,-130]]){
      g.beginPath(); g.moveTo(cx,cy); g.lineTo(cx+dx,cy+dy); g.stroke(); }
    const atom=(x,y,r,col,lab)=>{ g.fillStyle=col; g.beginPath(); g.arc(x,y,r,0,7); g.fill();
      g.fillStyle='#fff'; g.font='900 44px Arial'; g.textAlign='center'; g.fillText(lab,x,y+16); g.textAlign='left'; };
    atom(cx,cy,58,'#d93a2e','O'); atom(cx-120,cy+60,42,'#2e8fd9','H');
    atom(cx+120,cy+60,42,'#2e8fd9','H'); atom(cx,cy-130,42,'#2ee66b','?');
    g.fillStyle='#16141a'; g.font='900 54px Arial'; g.fillText('BOOM?',50,530);
    g.strokeStyle='#f2b01e'; g.lineWidth=8; g.beginPath();
    g.moveTo(300,505); g.lineTo(430,505); g.lineTo(405,480); g.moveTo(430,505); g.lineTo(405,530); g.stroke();
  });
}
function boardMesh(tex,w,h){
  const face=new THREE.MeshStandardMaterial({map:tex,roughness:0.6,emissive:0xffffff,emissiveMap:tex,emissiveIntensity:0.22});
  const frame=new THREE.MeshStandardMaterial({color:0x4a4a52,roughness:0.5,metalness:0.4});
  const m=new THREE.Mesh(new THREE.BoxGeometry(w,h,0.08),[frame,frame,frame,frame,face,frame]);
  m.castShadow=true; return m;
}

// ---------- chemistry lab environment ----------
export function buildChemistryLab(scene){
  const g=new THREE.Group(); g.name='env:chemistryLab'; scene.add(g);
  // floor: chequered lab tiles
  ground(scene,{map:TEX.stone(0xb8c9d4,[10,10])});
  const tile=new THREE.Mesh(new THREE.PlaneGeometry(15,12),
    texMat(TEX.marble(0xdfe9f2,0x7ac7d9,[6,5]),{rough:0.35}));
  tile.rotation.x=-Math.PI/2; tile.position.set(0,0.012,-1); tile.receiveShadow=true; g.add(tile);
  // walls: cool mint/white with teal stripe
  const wallMat=texMat(TEX.plaster(0xe6f2ee,[4,2]));
  g.add(box(16,7,0.3,wallMat,{pos:[0,3.5,-4.6]}));
  g.add(box(0.3,7,12,wallMat,{pos:[-6.4,3.5,0]})); g.add(box(0.3,7,12,wallMat,{pos:[6.4,3.5,0]}));
  g.add(box(16,0.55,0.34,texMat(TEX.fabric(0x2f9e8f)),{pos:[0,1.05,-4.58]})); // teal stripe
  g.add(box(16,0.3,0.36,texMat(TEX.wood(0xffffff,[6,1])),{pos:[0,0.15,-4.45]}));
  // periodic table + whiteboard + safety sign
  const pt=boardMesh(periodicTableTexture(),3.3,2.05); pt.position.set(-2.9,3.85,-4.4); g.add(pt);
  const wb=boardMesh(whiteboardTexture(),3.3,2.05); wb.position.set(2.9,3.85,-4.4); g.add(wb);
  const sgn=sign(['CHEMISTRY'],{w:2.9,h:0.72,bg:'#0e5a6b',fg:'#ffffff',border:'#2ee6d6',sub:'#a8fff2'});
  sgn.position.set(0,5.55,-4.42); g.add(sgn);
  const safe=sign(['⚠ GOGGLES ON!'],{w:1.7,h:0.55,bg:'#ffd23f',fg:'#16141a',border:'#16141a'});
  safe.position.set(5.3,2.2,-4.42); safe.rotation.z=-0.04; g.add(safe);
  // back bench with cabinets + colourful glassware row
  const bench=(x,z,w=5.6)=>{
    const b=new THREE.Group(); b.position.set(x,0,z); g.add(b);
    b.add(box(w,0.12,1.25,texMat(TEX.marble(0xf4f6f8,0x9ad4ff,[4,1]),{rough:0.25}),{pos:[0,1.06,0]}));
    b.add(box(w-0.2,0.95,1.05,texMat(TEX.fabric(0x2e6b7a)),{pos:[0,0.52,0]}));
    for(let i=0;i<Math.floor(w/1.1);i++){
      b.add(box(0.92,0.72,0.05,texMat(TEX.fabric(0x35808f)),{pos:[-w/2+0.75+i*1.1,0.52,0.55]}));
      b.add(ball(0.045,mat(0xf2c94c,{rough:0.3}),{pos:[-w/2+0.75+i*1.1+0.32,0.52,0.6]}));
    }
    return b;
  };
  bench(0,-3.55,7.6); bench(-4.9,-1.2,3.4); bench(4.9,-1.2,3.4);
  g.children.at(-2).rotation.y=Math.PI/2; g.children.at(-1).rotation.y=-Math.PI/2;
  // glassware on back bench (hero row, glowing liquids)
  const row=[makeFlask(0x2ee66b,1.25,scene),makeRoundFlask(0xff3ea5,1.15,scene),makeBeaker(0x2eb8ff,1.2,scene),
    makeFlask(0xffb02e,1.05,scene),makeRoundFlask(0x9a5cff,1.0,scene),makeBeaker(0xff4a3e,1.1,scene)];
  row.forEach((f,i)=>{ f.position.set(-3.1+i*1.24,1.12,-3.75); g.add(f); });
  const rack=makeTestTubeRack(scene); rack.position.set(3.35,1.12,-3.35); rack.rotation.y=-0.15; g.add(rack);
  const rack2=makeTestTubeRack(scene); rack2.position.set(-3.5,1.12,-3.3); rack2.rotation.y=0.2; g.add(rack2);
  // Bunsen + flask over flame (centre-left), microscope + atom (right)
  const bun=makeBunsen(scene,1.15); bun.position.set(-1.55,1.12,-3.15); g.add(bun);
  const overFlask=makeRoundFlask(0x2ee6d6,0.95,scene); overFlask.position.set(-1.55,1.95,-3.15); g.add(overFlask);
  put(g,new THREE.TorusGeometry(0.26,0.025,10,28),texMat(TEX.metal(0x4a4a52),{rough:0.4,metal:0.6}),[-1.55,1.98,-3.15],[Math.PI/2,0,0]);
  put(g,new THREE.CylinderGeometry(0.03,0.03,0.95,10),texMat(TEX.metal(0x4a4a52),{rough:0.4,metal:0.6}),[-1.9,1.6,-3.15]);
  const micro=makeMicroscope(1.15); micro.position.set(1.7,1.12,-3.3); micro.rotation.y=-0.35; g.add(micro);
  const atom=makeAtomModel(scene,1.1); atom.position.set(4.75,1.12,-1.5); g.add(atom);
  // shelves of bottles on side walls
  for(const sd of[-1,1]) for(let lvl=0;lvl<2;lvl++){
    const y=2.5+lvl*1.05;
    g.add(box(0.5,0.07,3.6,texMat(TEX.wood(0x8a5a2b,[1,3])),{pos:[sd*6.05,y,-2.2]}));
    const labels=['H2O','NaCl','HCl','O2','CO2','Fe','Au','pH'];
    for(let i=0;i<5;i++){
      const bot=makeBottle(LAB_LIQUIDS[(i+lvl*3+(sd>0?2:0))%LAB_LIQUIDS.length],0.95,labels[(i+lvl*2)%labels.length]);
      bot.position.set(sd*6.05,y+0.04,-3.6+i*0.72); bot.rotation.y=sd>0?-Math.PI/2:Math.PI/2; g.add(bot);
    }
  }
  // fume hood (left back corner) with glowing interior
  const hood=new THREE.Group(); hood.position.set(-5.15,0,-3.9); g.add(hood);
  hood.add(box(2.0,2.9,0.9,texMat(TEX.metal(0xd9dee6),{rough:0.4,metal:0.3}),{pos:[0,1.95,0]}));
  hood.add(box(1.7,1.5,0.06,mat(0xbfefff,{rough:0.1,transparent:true,opacity:0.35,emissive:0x2ee66b,emissiveIntensity:0.35}),{pos:[0,1.85,0.47]}));
  hood.add(box(2.0,0.35,0.95,texMat(TEX.fabric(0x2e6b7a)),{pos:[0,3.55,0]}));
  const hf=makeFlask(0xd6ff3e,1.1,scene); hf.position.set(-0.35,1.12,0.1); hood.add(hf);
  const hb=makeBeaker(0xff3ea5,1.0,scene); hb.position.set(0.4,1.12,0.1); hood.add(hb);
  lampPool(scene,[-5.15,2.6,-3.4],0x2ee66b,7,7,0.05);
  // stools + foreground bench edge (fg layer, never covering faces)
  for(const [x,z] of [[-2.3,-1.9],[2.4,-1.9],[0.2,-2.1]]){
    g.add(cyl(0.34,0.34,0.09,fabricMat(0xd93a6b),{pos:[x,0.78,z]}));
    g.add(cyl(0.05,0.05,0.74,texMat(TEX.metal(0x8a97a8),{rough:0.35,metal:0.6}),{pos:[x,0.39,z]}));
    g.add(cyl(0.3,0.34,0.05,texMat(TEX.metal(0x4a4a52),{rough:0.4,metal:0.6}),{pos:[x,0.03,z]}));
    contactShadow(scene,x,z,0.45,0.3);
  }
  const fgFlask=makeFlask(0x9a5cff,1.35,scene); fgFlask.position.set(-3.6,0,1.7); g.add(fgFlask);
  const fgRack=makeTestTubeRack(scene); fgRack.position.set(3.7,0,1.8); fgRack.rotation.y=0.4; g.add(fgRack);
  // colourful liquid glow pools + cool ceiling panels
  lampPool(scene,[-2.4,1.9,-3.3],0x2ee66b,8,8,0.04);
  lampPool(scene,[1.2,1.9,-3.3],0xff3ea5,7,8,0.04);
  lampPool(scene,[3.4,1.9,-3.2],0x2eb8ff,6,7,0.04);
  for(const x of[-3,0,3]){
    g.add(box(2.2,0.09,0.9,mat(0xeaf7ff,{rough:0.3,emissive:0xcfeaff,emissiveIntensity:1.5}),{pos:[x,5.9,-2.2]}));
    lampPool(scene,[x,5.5,-2.0],0xcfeaff,10,13,0.015);
  }
  particles(scene,{count:90,size:0.035,area:[11,4.5,8],zBase:-2,mode:'dust',color:0xcfeaff});
  return g;
}

// ---------- held lab props (addProp kinds) ----------
export function addLabProp(char, kind='flask', color=0x2ee66b){
  const hand=char.arms[1].b, g=new THREE.Group(); g.name='labProp:'+kind;
  g.position.set(0,-0.34,0.06); hand.add(g);
  if(kind==='flask'){ const f=makeFlask(color,0.95); f.position.y=-0.05; f.rotation.z=0.18; g.add(f); }
  else if(kind==='roundFlask'){ const f=makeRoundFlask(color,0.9); f.position.y=-0.08; g.add(f); }
  else if(kind==='beaker'){ const f=makeBeaker(color,0.95); f.position.y=-0.02; g.add(f); }
  else if(kind==='testTube'){ const f=makeTestTube(color,1.15); f.position.y=-0.12; f.rotation.z=0.25; g.add(f); }
  else if(kind==='syringe'){ // cartoon syringe: chunky, colourful liquid, blunt rounded tip
    g.rotation.x=-0.5;
    const barrel=put(g,new THREE.CylinderGeometry(0.075,0.075,0.42,18),glassMat(),[0,0.16,0],[0,0,0],[1,1,1],0.06);
    barrel.renderOrder=3;
    put(g,new THREE.CylinderGeometry(0.06,0.06,0.26,16),liquidMat(color),[0,0.1,0],[0,0,0],[1,1,1],0);
    put(g,new THREE.CylinderGeometry(0.02,0.055,0.14,14),std(0xf2c94c,0.4),[0,0.44,0]); // blunt hub
    put(g,new THREE.SphereGeometry(0.028,12,8),std(0xf2c94c,0.4),[0,0.52,0],[0,0,0],[1,1,1],0); // rounded tip
    put(g,new THREE.CylinderGeometry(0.03,0.03,0.22,12),std(0xffffff,0.6),[0,-0.12,0]); // plunger rod
    put(g,new THREE.CylinderGeometry(0.09,0.09,0.035,18),std(0xd93a6b,0.5),[0,-0.24,0]); // thumb pad
    put(g,new THREE.BoxGeometry(0.24,0.035,0.09),std(0x2e8fd9,0.5),[0,-0.04,0]); // finger wings
    for(let i=0;i<3;i++) put(g,new THREE.TorusGeometry(0.077,0.008,8,22),std(0x16141a,0.6),[0,0.05+i*0.12,0],[Math.PI/2,0,0],[1,1,1],0);
  }
  else if(kind==='magnifier'){
    g.rotation.x=-0.35;
    put(g,new THREE.TorusGeometry(0.21,0.035,12,36),std(0xf2c94c,0.3,{metalness:0.7}),[0,0.3,0]);
    const lens=put(g,new THREE.CircleGeometry(0.2,32),
      new THREE.MeshPhysicalMaterial({color:0xd8f4ff,transparent:true,opacity:0.22,roughness:0.05,clearcoat:1,side:THREE.DoubleSide,depthWrite:false}),
      [0,0.3,0],[0,0,0],[1,1,1],0);
    lens.renderOrder=3;
    put(g,new THREE.CylinderGeometry(0.035,0.045,0.34,14),texMat(TEX.wood(0x8a5a2b,[1,1])),[0,-0.05,0]);
    const glint=glowSprite(0xffffff,0.3,0.55); glint.position.set(-0.07,0.4,0.03); g.add(glint);
  }
  else if(kind==='microscopeProp'){ const m=makeMicroscope(0.85); m.position.y=-0.25; g.add(m); }
  char.prop=g; return char;
}

// ---------- lab accessories (addAccessory kinds) ----------
export function addLabAccessory(char, kind, color=0x2ee6d6){
  if(kind==='gloves'){ // teal lab gloves over ink-ball hands + cuffs
    char.arms.forEach(arm=>{
      const g=new THREE.Group(); g.name='accessory:gloves'; arm.b.add(g);
      put(g,new THREE.SphereGeometry(0.105,18,14),std(color,0.55),[0,-0.3,0.01],[0,0,0],[1,1.12,1]);
      put(g,new THREE.CylinderGeometry(0.075,0.09,0.16,16),std(color,0.6),[0,-0.16,0]);
      put(g,new THREE.TorusGeometry(0.088,0.02,10,22),std(0xffffff,0.6),[0,-0.085,0],[Math.PI/2,0,0]);
    });
    return char;
  }
  if(kind==='idBadge'){ // lanyard + ID card on chest
    const g=new THREE.Group(); g.name='accessory:idBadge'; char.body.add(g);
    for(const sd of[-1,1]) put(g,new THREE.CylinderGeometry(0.014,0.014,0.42,8),std(0x2e8fd9,0.7),
      [sd*0.09,0.24,0.26],[0.15,0,sd*0.42],[1,1,1],0);
    const card=sign(['LAB'],{w:0.19,h:0.26,bg:'#ffffff',fg:'#0e5a6b',border:'#2e8fd9'});
    card.position.set(0,-0.02,0.3); card.rotation.x=-0.1; g.add(card);
    put(g,new THREE.SphereGeometry(0.035,12,8),std(0xffd968,0.4),[0,0.03,0.32],[0,0,0],[1,1,0.5],0);
    return char;
  }
  if(kind==='stethoscope'){
    const g=new THREE.Group(); g.name='accessory:stethoscope'; char.body.add(g);
    const pts=[new THREE.Vector3(-0.16,0.42,0.14),new THREE.Vector3(-0.2,0.12,0.26),
      new THREE.Vector3(0,0.0,0.3),new THREE.Vector3(0.18,0.1,0.27)];
    put(g,new THREE.TubeGeometry(new THREE.CatmullRomCurve3(pts),24,0.022,8),std(0x2b2b33,0.6),[0,0,0],[0,0,0],[1,1,1],0);
    put(g,new THREE.CylinderGeometry(0.07,0.07,0.035,20),texMat(TEX.metal(0xc9d4dc),{rough:0.3,metal:0.7}),
      [0.2,0.08,0.28],[Math.PI/2.3,0,0]);
    for(const sd of[-1,1]) put(g,new THREE.SphereGeometry(0.032,12,8),std(0xd93a6b,0.5),[sd*0.16,0.44,0.13],[0,0,0],[1,1,1],0);
    return char;
  }
  return null;
}
export const SCIENTIST_RULES=[
  'Scientist ALWAYS: wild white hair + labCoat outfit + goggles + gloves (REQUIRED_ACCESSORIES enforced).',
  'Assistants: labCoatAssistant outfit + glasses/goggles + gloves + idBadge.',
  'chemistryLab environment auto-pairs with lab lighting (cool key + colourful liquid glow pools).',
  'Liquids are emissive + bubbling + smoke; Bunsen flame flickers; atom electrons orbit — never static.',
  'Script words scientist/lab/experiment/chemical/potion/flask -> scientist cast + chemistryLab + lab lighting (Director).',
];

```

## Public Drive Assets

Follow this public Drive assets link for SFX, music, and transitions: https://drive.google.com/drive/folders/17k2G2CuApBkVSMKY0UUhKeVnrvhgLtgj

