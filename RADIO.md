# ASS2ROID: Ex Profundo — Radio

*Working document for the in-game radio: stations, songs, DJ voices and licences.*

The rover has a radio. Each station is a small gameplay modifier and a piece of world-building in the Korova Rock Tourist Guide's voice: dry, official, and completely serious about absurd things.

**Status:** songs in progress in Suno. Finished: Down in the Shaft, Hard Hat, Hard Body (The Pump Zone), Amore Orbitale, I Dig You (All Night Long) and Dolce de Leche+ (Disco Gravitas), Ex Profundo (Void FM) and The You Show (Space oddities). Not yet in the game (Prototypes 1 and 2 have no sound). Planned for Prototype 3.

---

## Design principles

- **Every station has a fixed DNA.** The DNA is the station's sound and attitude. Every song on the station shares it.
- **Every song has a role:** **signature**, **driver**, **contrast** or **wildcard**. The roles keep each station varied without it feeling scattered. Songs for special occasions (such as Stillness overload) live outside the stations, in [Space oddities](#space-oddities-special-occasions).

  | Role | What it does |
  |------|--------------|
  | Signature | The station's hit. The song players remember the station by. |
  | Driver | Faster and more energetic. Keeps the digging going. |
  | Contrast | Slower or quieter. A breather. |
  | Wildcard | Bends the DNA furthest, e.g. instrumental or more electronic. |

- **All lyrics are about mining,** in three emotional registers:

  | Station | Register |
  |---------|----------|
  | The Pump Zone | **Body** |
  | Disco Gravitas | **Heart** |
  | Void FM | **Consciousness** |

## Radio decisions (2026-10-23)

- **All stations are available from the start**, plus the rover cassette (Testarocca). The radio is the game's personality, not a reward.
- **Station effects:** The Pump Zone digs slightly faster. Disco Gravitas: shake to the beat, a third faster mixing (its one perk since 2026-11-24; it no longer calms the meter). **Void FM is a mood, not a tactic. Except in the dark** (2026-11-12): in The Crack it gives night vision, and the light reaches twice as far. The drift is saved for the ending.
- **Radio keeps playing between layers**; the loading screen ducks it under the engine.
- **Music first (2026-11-12).** The radio starts off, and the drill won't run without music: pressing R is the first thing the player does. Then a short lesson: each station does something, R for the next, T for the tape.
- **V for volume (2026-11-12).** V cycles loud, soft and muted, on every screen; the radio panel shows which. Sound is input too, and the player decides how much of it. A muted radio still counts as music for the drill.
- **Joining mid-broadcast (2026-11-12).** Like a real radio, a station you switch to is already playing: tuning in, R, a Frenzy cutting in or Stillness bringing Void FM all join a random song at a random place in its first three quarters. A song that ends gives way to the next from its start; The You Show in the Drift starts at the top.
- **Seamless (2026-11-15).** Two decks: songs cross-fade over 1.5 s instead of dipping out and in. Hard cuts (the broken drill, Candygirl) are a 0.15 s cross-fade, still a cut but without a click. The music starts dipping 0.4 s before a DJ speaks (to 60%), and comes back over 1.5 s after.
- **The first song starts from the top (2026-11-14).** When the radio first comes on, the song plays from its beginning. Switching stations still joins a song mid-broadcast, like a real radio.
- **Real sound in the game (2026-11-12).** The finished songs play from audio/Radio/<station>/ (shipped in the itch.io zip, kept out of the repository). The radio comes on with the first key or click, Begin shift. R cross-fades to the next station, T to the tape, which is blank for now. While the tape is blank, the radio starts on the Pump Zone, so Begin shift always has music. The Drift plays The You Show. **Frenzy and Stillness change the sound, not the station (2026-11-14):** Stillness muffles and slows the music (lower, like a slowed tape, as if through rock); a Frenzy speeds it up, thinner and a little distorted. Before, a Frenzy cut to the Pump Zone and Stillness switched to Void FM. **The voices go through a radio (2026-11-14):** the DJ clips were too clean next to the songs, so they're narrowed to a radio band, compressed, warmed a little and given a short room, and sit a little lower; the music only ducks to 60% under them. Both go through one bus, so the states change the voices too. (Web Audio; on file:// only the speed changes.) Behind pause, loading and end screens the radio ducks.
- **Jingles and Näsa ads (2026-11-18).** Between songs, now and then (about 1 in 3), a station plays one of its own jingles: four on the Pump Zone (one a Milk+ ad), one on Disco Gravitas, five on Void FM. About 1 in 6, Näsa buys the slot instead: the long commercial (47 s) or the short interlude (10 s), with the Näsa pop-up. Never on Void FM: not endorsed by Näsa. The DJ voices are off (2026-11-17).
- **Bilingual echoes on every station (2026-10-25).** The bilingual echo started with Disco Gravitas (Italian and English). Now each station has its own language flair, echoed in English.

## Rules (from the GDD)

- **I write the lyrics myself. AI tools help with mix and arrangement.**
- Music is **original**, or **AI-generated or royalty-free under licences that allow it**. No real tracks.
- Songs are generated in **Suno**. Before release, check that the Suno plan used when each song was made allows commercial use.
- **Suno rights**, from Suno's own [Terms of Service](https://suno.com/terms) (effective 3 September 2026, read 2026-10-23). All songs so far were made on the **Pro plan**.
  - **The songs are yours:** for Pro and Premier subscribers, Suno *assigns to you all of its right, title and interest* in the songs made from your prompts. Suno does not promise that copyright exists in AI output.
  - **Commercial use needs a download:** you may use a song commercially only once you have **downloaded** it through Suno, within your plan's monthly download allowance (shown at suno.com/account). Songs you haven't downloaded may not be used commercially.
  - **Once downloaded, it's permanent:** the rights are not affected by using up the allowance, later changes, or cancelling the subscription.
  - **No attribution is required** by the terms.
  - **Free-tier songs and Remixes** are personal and non-commercial only. Remixes stay non-commercial even on a paid plan.
  - **Suno keeps a licence to what you put in:** prompts, lyrics and other submissions can be used by Suno, including to train its models ([Privacy Notice](https://suno.com/privacy)).
  - **Before release:** download the final version of every song while subscribed.
- DJ voices are made with **ElevenLabs**.
- **A DJ who speaks English with a German accent (2026-11-12): Coach Rocky, on The Pump Zone (decided 2026-11-14).** Fits Presslufthammerherz, the station's German flair.
- Every song and voice clip gets a row in the [licence log](#licence-log) before it goes into the game.

---

## Method: lyrics with bracketed directions

The first prompts sounded flat. It worked when the lyrics included **directions for each section in brackets**: voice, energy and sound. It's like directing a performance.

**Template:**

```
[Intro: <sound>, <energy>]

[Verse 1: <voice>, <energy>]
<lyrics>

[Pre-Chorus: <voice>, <how the energy changes>]
<lyrics>

[Chorus: <voice>, <energy>, <what the band does>]
<lyrics>

[Verse 2: <voice>, <energy>]
<lyrics>

[Bridge: <voice>, <energy>, <sound change>]
<lyrics>

[Chorus: <variation, e.g. bigger, half-time, a cappella>]
<lyrics>

[Outro: <how it ends>]
```

**Example directions:**
- `[Verse 1: low gravelly voice, restrained, palm-muted guitar]`
- `[Chorus: gang vocals, full energy, drums open up]`
- `[Bridge: whispered, almost silent, only pads]`
- `[Chorus: falsetto, vocoder doubling, arpeggios return]`

**Tips:**
- One direction per section, kept short. The style prompt sets the station's DNA; the brackets direct the performance inside it.
- For songs that loop on the radio, end with a clean `[Outro]` or `[End]` rather than a long fade.
- **Bilingual echo** (a line in Italian, echoed in English, or the other way round) makes Italo disco both funny and authentic. Use it as a structure, not a gimmick.
- **Phonetic spelling steers pronunciation:** write it the way it should sound, e.g. "Letche" for *leche*.

---

## Stations

### The Pump Zone

- **Concept:** the **body**. Gym meets the mine: sweat, reps, heavy lifting and heavier digging.
- **In-game effect:** digging goes slightly faster.
- **DNA:** 80s metal and gym, distorted guitars, mining lyrics, sweat and innuendo.
- **DJ: Coach Rocky.** Speaks English with a German accent. An overly positive aerobics instructor and gym coach in one. Loud, encouraging, counts reps, and takes everything completely seriously. *"You know what you want, and if you don't, Rocky does."*
- **On air (2026-11-14):** Coach Rocky talks on the Pump Zone. Six clips take turns between songs (about one break in three, never the same clip twice in a row). Three are tied to moments, so he seems to be watching: *Good morning Korova* at Begin shift, *Frenzy is not a problem* when a Frenzy starts (on any station: he breaks in), and *If you switch to Void FM I will know* when you tune back from Void FM. One is rare: *There is one song on this station that is not on the menu. I did not tell you that.* The radio teaches you things: it points at Candygirl. The song ducks under him and comes back up. He stays quiet on every other station, in the Drift, and on the tape when the drill is broken. The clips are in `audio/Radio/The Pump Zone/Coach Rocky/`; see the DJ voice log.
- **Example lines:**
  - *"Good morning, Korova Rock! Are you warm? Are you hydrated? Are you digging? Let's GO!"*
  - *"Four more! Three more! Two more! The rock does not respect hesitation!"*
  - *"Remember, prospectors: all documented side effects are also features. Feel the burn!"*
  - *"Never leave a bro hanging. Coming up next on The Pump Zone!"*
  - *"That frenzy you're feeling? That's not a problem. That's PROGRESS."*
- **Suno style prompt (draft):**
  > 80s heavy metal gym anthem, distorted guitars, gated reverb drums, pounding bass, gang vocals, shouted call-and-response, sweaty, cheeky innuendo, arena energy

| Role | Song | What varies | Status |
|------|------|-------------|--------|
| Signature | **Down in the Shaft** | Arena-sized, 150 BPM, gang vocals | **Finished** |
| Contrast | **Hard Hat, Hard Body** | Slower, sultry power ballad, breathy vocals | **Finished** |
| Wildcard | **Presslufthammerherz** (Jackhammer Heart) | Synth metal, sequenced bass, more electronic; drill sounds sampled into the rhythm. In German: the Pump Zone's language flair | **Finished** |
| Driver | **Drill Instructor** | Added 2026-11-13 as Sergeant Rock, renamed 2026-11-14; replaces Heavy Ore, which is out | **Finished** |
| Secret | **Candygirl (Asylum Mix)** | Acid techno. The Candygirl recipe is chanted in it: one Chrome Filings, one Crack Spores (see the secret menu in the GDD). **Exclusive to the drink (2026-11-15):** it never plays in the Pump Zone's rotation, only when you drink Candygirl. (What follows, about turning up now and then once found, is how it was before.) **The drink plays it (2026-11-14):** drinking Candygirl cuts to it, from the top, on any station, for the drink's 45 seconds, like the broken drill cuts to the tape. **Hidden (2026-11-14):** otherwise it only plays once you've found Candygirl on the secret menu; then it turns up 1 time in 5 when the Pump Zone picks a song (tuning in, a song ending), and stays unlocked between shifts | **Finished** (2026-11-14) |

### Disco Gravitas

- **Concept:** the **heart**. Love songs about mining, broadcast late at night to lonely prospectors.
- **In-game effect:** calms the balance meter a little (nudges it back toward balanced).
- **DNA:** Italo and space disco, arpeggios, vocoder, love songs about mining.
- **DJ:** an over-enthusiastic host who mixes Italian and English and dedicates songs to the player.
- **Example lines:**
  - *"This one goes out to the prospector in Crater 5. Digging alone? Not tonight. Disco Gravitas!"*
  - *"Bellissimo, prospectors! It's late, the drill is warm, and this one is sweet like your mamma's Milk+. Dolce de Leche+, only on Disco Gravitas!"*
- **Suno style prompt (draft):**
  > Italo disco, space disco, arpeggiated synths, vocoder, warm analog bass, gated snare, dreamy pads, falsetto vocals, romantic, 80s

| Role | Song | What varies | Status |
|------|------|-------------|--------|
| Signature | **Amore Orbitale** | Mid-tempo, romantic, big chorus, falsetto | **Finished** |
| Driver | **I Dig You (All Night Long)** | Faster dance track, 125 BPM, playful | **Finished** |
| Contrast | **Dolce de Leche+** | Slow and sticky, a duet, sweet and cheesy | **Finished** |
| Wildcard | **Asteroid Belt Boulevard** | Instrumental space disco, lasers and vocoder | _Not yet_ |

### Void FM

- **Concept:** **consciousness**. Gazing out and falling in: the deeper you dig, the further away everyone else is.
- **In-game effect:** none. Choosing Void FM is choosing a mood, not a tactic.
- **DNA:** futurepop at the edge of emptiness. Space without an object, rather than melancholia. Wide, still, unhurried; feeling is allowed, sorrow is not the point.
- **DJ:** a sleepy, laissez-faire, posh goth gentleman, 80s Victorian goth. A calm, slow late-night voice who talks about depth and distance as if they were the same thing. Never in a hurry.
- **On air (2026-11-14): The Broadcaster.** Nine clips. Six take turns between songs, like Coach Rocky's: the station ID (*not sponsored by Naesa… Nothing is.*), the stars that may already be gone, and facts about Dante, Sappho, galaxies and static. Three are moments: *Welcome to the never-ending show* the first time you tune in to Void FM in a shift; *Space is not scary, it is restful* when Stillness starts (on any station: he comes through); and, once a shift, between songs around 400 m down, *You are four hundred metres below the surface of a rock that is drifting through nothing. Here is a song about that.* The song ducks under him; he goes quiet off Void FM and in the Drift. The clips are in `audio/Radio/Void FM/The Broadcaster/`; see the DJ voice log.
- **Station ID:** *"Welcome to the never-ending show"* (spoken by the DJ when the signal first comes through)
- **Slogans (2026-11-13, in the game):** they take turns in the radio ticker after the song title, a different one with each song. A song can keep one of its own: Alea Iacta Est, early industrial, always gets the wreckers; Stella Solaris, about a dead mother, always gets the cry.
- **Taglines first, for every station (2026-11-24):** the ticker reads *station · tagline · Now playing: song*. The Pump Zone and Disco Gravitas got taglines from their DJs' own breaks: *"Hydrate. Dominate. Excavate."*, *"No pain, no gain."* (Coach Rocky); *"Somewhere, someone is digging toward you."*, *"Stasera, the stars are ours."* (Rocky Giovanni).
- **The radio starts somewhere new (2026-11-24):** a random station, partway into a random song, at soft volume.
- **The radio, rebuilt (2026-11-24): a tractor's dial and an aircraft's lamps.** A name plate like every panel's; a small VOL knob (V) under it and a big TUNE knob (R) at the other end; a lit tuning band with the three stations as places and a red needle that sweeps when you tune (off: dark, parked left; tape: the band rests). Under it the song and its tagline (always rolling) and the effect in amber. Annunciator lamps, in plain words: DIG FASTER / MIX FASTER / NIGHT VISION light amber for the station working (Night vision outlined, armed, away from the dark: filled means on); TAPE white, NO POWER amber. The panel is plain dash metal: only the band and the lit lamps glow. Mockups in `mockups/radio.html`.
- **The radio comes alive (2026-11-24):** tuning to another station gives a short burst of static and the band breaks up while the needle sweeps. Jingles show the station and their words: *The Pump Zone · “Hard rock, heavy ore”*. The words come from the jingle's title (its file name); Disco Gravitas jingle 1: *“Stasera, the stars are ours”* (the user).
- **No VU meter (2026-11-24).** A SIGNAL meter following the music was tried and taken out the same day: it told you nothing you could act on, and its constant movement drew the eye from the mine.
  - *"Not endorsed by Näsa. Listened to by wreckers of civilisation."*
  - *"In space no one can hear you cry."* A nod to the Alien tagline, scream turned to cry.

  The first one nods to early industrial music: "wreckers of civilisation" is what a British MP called COUM Transmissions, the art group that became Throbbing Gristle, over their 1976 ICA show; the band wore it as a badge.
- **Slogans are DJ lines too (2026-11-13).** When the DJ voices come in, the DJ says the slogans between songs, a different one each time, as well as reading them in the ticker. Every station can collect its own.
- **Example lines (draft):**
  - *"You are three hundred metres down. Everyone you know is above you. This is Void FM."*
  - *"If you can hear this, you are deeper than the signal was designed to reach."*

| Role | Song | What varies | Status |
|------|------|-------------|--------|
| Signature | **Falling Forwards Backwards Into Dimension** | Anthemic, 130 BPM, builds to an uplifting chorus | _Not yet_ |
| Driver | **Parallax for Two Prospectors** | More driving, a duet between two distant voices | _Not yet_ |
| Contrast | **No Ground Beneath, No Ceiling** | Sparse and intimate, almost whispered, slow | _Not yet_ |
| Wildcard | **Kármán Lines (Extended Mix)** | Long instrumental, ambient, made for drifting | **Finished** |
| _To decide_ | **Ex Profundo** | Replaces one of the four planned songs (which one: to decide) | **Finished** |
| (new) | **Stella Solaris** | Rewritten as trip-hop (2026-11-13); 2026-11-18: became Stella's Show, the Drift's song, and left Void FM | **Finished** |
| (new) | **Alea Iacta Est** | Early industrial, added 2026-11-14. Its ticker always carries the *wreckers of civilisation* slogan | **Finished** |

### Space oddities *(special occasions)*

- **Concept:** a folder, not a station. Songs that only play on special occasions, triggered by what happens in the game, never in normal rotation.
- **Occasions so far:** Stillness overload (Stella's Show since 2026-11-18; The You Show before).

| Occasion | Song | Status |
|----------|------|--------|
| Stillness overload | **Stella's Show** (since 2026-11-18; The You Show before) | **Finished** |

#### The You Show

- **Folder:** Space oddities (special occasions)
- **Status:** finished.
- **Role:** Stillness track. Plays only when the balance meter tips fully toward Stillness (too much Calm). Not in normal rotation.
- **Concept:** a warm female guide leads the listener through a slow, weightless state. Halfway through, the perspective shifts and the listener becomes the traveller. In the outro the guides return together: the ones who came before are watching from below, holding the traveller in their embrace.
- **Style prompt:**
  > Experimental minimal indie, 66 BPM, detuned upright piano recorded in a large empty room, warped tape and wow-and-flutter, granular ambient drones, bowed metal and distant radio transmissions, sparse cello used as texture not melody, unpolished deadpan female vocal, half-spoken and slightly off-mic, intimate and strange, unquantized and human, long silences between phrases, lo-fi home recording character, cold and vast
- **Exclude:**
  > pop, ballad, polished, belting, big chorus, power ballad, radio-friendly, string swell, drums
- **Lyrics (final):**

```
[Intro: faint radio static, vinyl scratch, spoken older female voice, deadpan spoken-sung, room noise, old piano slightly out of time]
The opening to the wormhole is underneath but not below
I dare you to go through, it's okay to take it slow
Let's look at the pretty pictures inside your mind
Everything you were, and what you left behind
Old memories turn into cosmic soil
Take my hand, let's peak together
This is a little something I like to call
The You show

[Verse 1: cello enters as texture, female voice tender and maternal]
Let me tell you a story
It begins with a loop in the sky
Celestial cathedrals, where old voices pray
Echoing their hellos and their goodbyes
It's okay if you cry. We all need to, sometimes
Press the quick-release, and let it all go
But remember: in space, tears spiral, they don't flow

[Pre-Chorus: voices lower and conspiratorial, tape starting to warp]
Here's the thing: physics doesn't always behave
Just follow along, start floating away
Stars kissing your cheeks, moonflowers wave
You'll soon come to know the Milky Way
You're falling through time, gaze turns to grain

[Verse 2: the voice changes perspective, now singing as the traveller]
I feel a bit low, or did I learn to fly?
I know how it started, now I slip off the edge of the night
I'm sinking through the ground
I've become nothing but pure life

[Chorus: everything drops out except a bowed metal tone and the voice]
Beneath the frame you see every day
Someone has hidden a very strange game
I'm falling through time, I'm drifting off the page
I keep forgetting my name, I don't remember my age

[Bridge: tape slowing down, words stretched apart]
My hands are an aeon away
Your voice arrives a minute late
I watch myself from somewhere high
I couldn't move if I tried
(and I don't mind)

[Outro: single repeating piano note and static, the guides' voices return, singing clearly and with love]
I think you already know
The ones who came before
They are watching you from below
Nebulae holding you in their embrace
Cradling your face
```

#### Stillness overload sequence (storyboard)

What the player sees while The You Show plays (about 4 minutes). No controls, no task: the point is to just watch. **Stillness overload is itself an ending:** it can end the game early, before the core. Each shot starts as its section of the song begins.

| Song section | What we see |
|--------------|-------------|
| **Intro** | An actual wormhole opens. The prospector drifts through into deep, vast, absolute black space, with galaxies, stars, nebulae. |
| **Verse 1** | More space phenomena appear, but all is still, sublime and vast. |
| **Pre-Chorus** | *(continues)* |
| **Verse 2** | The prospector starts to dissolve into beautiful cosmic dust, trailing behind them. |
| **Chorus** | *(continues)* |
| **Bridge** | The prospector is completely dissolved. Beautiful space sparkles. |
| **Outro** | The black space meets a beautiful sunrise, a beam of light from within: cosmic love from the ancient galaxies. |

Throughout: slow somersaults.

**Built (2026-11-14).** The Drift now lasts the whole song and follows the song's own clock, so each shot lands on its section. Section times are estimated from the song's loudness and live in CONFIG.drift.sections; adjust them if a shot lands early or late:

| Section | Starts at | What we see in the game |
|---|---|---|
| Intro | 0:00 | The shaft falls away; the prospector rises to the middle. A wormhole of violet rings opens, pulling inward; the prospector shrinks into it, a white flash, and it closes. They come out the other side into deep space. |
| Verse 1 | 0:32 | Nebulae (magenta, blue, teal) and spiral galaxies come out one by one; a comet crosses, slowly. The whole sky turns. |
| Pre-Chorus | 1:10 | *(continues)* |
| Verse 2 | 1:40 | The prospector starts to dissolve: cosmic dust leaves the body and trails behind. |
| Chorus | 2:12 | *(continues: more dust, less prospector)* |
| Bridge | 3:12 | Nothing of the prospector is left. Space sparkles. |
| Outro | 3:46 | A warm sunrise rises from below, and a beam of light from within: rays from where the prospector was. The galaxies turn warm. |

The song ending ends the Drift: CONTACT LOST. Esc still ends it early. The canvas drops Stillness's blue tint in the Drift, so space has its own colours. Developer mode: O drifts off at once; ] skips 15 seconds.

### The rover's tape deck

- **Concept:** the rover has a tape deck as well as the radio. Tapes are physical things the prospector carries, not stations.
- **The tape plays the end (2026-11-15).** When the shift ends, at the Core or after the Drift, the radio cross-fades to Testarocca, from the top, under the end screen. A new shift brings your station back.
- **Named Tape (2026-11-15).** The ticker said Testarocca twice (the tape and the song), so the tape is just *Tape* now, and its song says which side: *Tape · Now playing: Testarocca · Side A*. A B side can come with the next tape song.
- **The broken drill plays the tape (2026-11-14).** The radio runs on the drill's power: when the drill breaks, the radio dies with it, and the rover cuts straight to the tape, which runs on its own battery. The radio panel: *"The radio died with the drill. Only the tape deck runs, on its own battery. Recovery brings the radio back."* R and T stay on the tape: *"No power for the radio. Only the tape."* Recovery repairs the drill, and the station you were on comes back. The Pump Zone's speed only counts while it actually plays. The tape plays even over a Frenzy: no power is no power. The game now starts on the Pump Zone; T still plays the tape any time.
- **Tapes so far:**

| Tape | What it is | Contents |
|------|------------|----------|
| **Testarocca** | A nod to OutRun (1986), where you picked the music on the car radio before the drive. The name crosses that game's car with rock. | **Testarocca** (2026-11-14), in audio/Radio/Tape/ |

### Näsa – Big Space™ *(commercial breaks)*

- **Concept:** not a station. Every few minutes Näsa cuts into whatever is playing, which matches the pop-up ad gag in the GDD.
- **Voice:** ElevenLabs, bright and fake.
- **Example lines:**
  - *"Näsa. Big Space™."*
  - *"Tired of rock? Try less rock."*
  - *"Näsa Premium Void™. Void, but better."*
  - *"Näsa is not liable for frenzy."*
- **In-game feel:** duck the music, show a chrome pop-up, and make the close button slightly annoying to hit.

---

## Licence log

Checked against the files the game ships on 2026-12-10. Every song, jingle and ad was made in Suno and downloaded while subscribed to Pro (confirmed by the user, 2026-12-10), so all are cleared for commercial use, with no attribution required.

| # | Title | Station | Source (tool / composer / library) | Licence / plan | Commercial use OK? | Attribution needed | File | Date added |
|---|-------|---------|-------------------------------------|----------------|--------------------|--------------------|------|------------|
| 1 | Down in the Shaft | The Pump Zone | Suno | Pro: song assigned to you | Yes (downloaded on Pro) | Not required | audio/Radio/The Pump Zone/The Pump Zone Down In The Shaft.mp3 | 2026-11-12 |
| 2 | Hard Hat, Hard Body | The Pump Zone | Suno | Pro: song assigned to you | Yes (downloaded on Pro) | Not required | audio/Radio/The Pump Zone/The Pump Zone Hard Hat, Hard Body.mp3 | 2026-11-18 |
| 3 | In Profundum Imus (Ex Profundo) (logged first as Ex Profundo) | Void FM | Suno | Pro: song assigned to you | Yes (downloaded on Pro) | Not required | audio/Radio/Void FM/Void FM In Profundum Imus (Ex Profundo).mp3 | 2026-11-12 |
| 4 | ~~The You Show~~ (not in the game since 2026-11-18: Stella's Show replaced it in the Drift) | Space oddities | Suno | Pro: song assigned to you | Yes (downloaded on Pro) | Not required | not shipped | — |
| 5 | Ti Sento nel Profondo (I Dig You) (logged first as I Dig You (All Night Long)) | Disco Gravitas | Suno | Pro: song assigned to you | Yes (downloaded on Pro) | Not required | audio/Radio/Disco Gravitas/Disco Gravitas Ti Sento nel Profondo (I Dig You).mp3 | 2026-11-12 |
| 6 | Amore Orbitale | Disco Gravitas | Suno | Pro: song assigned to you | Yes (downloaded on Pro) | Not required | audio/Radio/Disco Gravitas/Disco Gravitas Amore Orbitale.mp3 | 2026-11-12 |
| 7 | Dolce de Leche+ | Disco Gravitas | Suno | Pro: song assigned to you | Yes (downloaded on Pro) | Not required | audio/Radio/Disco Gravitas/Disco Gravitas Dolce de Leche Plus.mp3 | 2026-11-12 |
| 8 | Candygirl (Asylum Mix) | The Pump Zone (secret menu) | Suno | Pro | Yes (made on Pro) | No | audio/Radio/The Pump Zone/Candygirl (Asylum Mix).mp3 | 2026-11-14 |
| 9 | Presslufthammerherz | The Pump Zone | Suno | Pro: song assigned to you | Yes (downloaded on Pro) | Not required | audio/Radio/The Pump Zone/The Pump Zone Presslufthammerherz.mp3 | 2026-11-12 |
| 10 | Drill Instructor (was Sergeant Rock) | The Pump Zone | Suno | Pro: song assigned to you | Yes (downloaded on Pro) | Not required | audio/Radio/The Pump Zone/The Pump Zone Drill Instructor.mp3 | 2026-11-12 |
| 11 | Kármán Lines (Extended Mix) | Void FM | Suno | Pro: song assigned to you | Yes (downloaded on Pro) | Not required | audio/Radio/Void FM/Void FM Kármán Lines (Extended Mix).mp3 | 2026-10-23 |
| 12 | Stella Solaris (the Drift's song; its file is named Stella's Show) | Space oddities (the Drift) | Suno | Pro: song assigned to you | Yes (downloaded on Pro) | Not required | audio/Radio/Space oddities/Stella's Show.mp3 | 2026-11-13 |
| 13 | Alea Iacta Est | Void FM | Suno | Pro: song assigned to you | Yes (downloaded on Pro) | Not required | audio/Radio/Void FM/Void FM Alea Iacta Est.mp3 | 2026-11-14 |
| 14 | Testarocca | Tape (the rover's own) | Suno | Pro: song assigned to you | Yes (downloaded on Pro) | Not required | audio/Radio/Tape/Testarocca.mp3 | 2026-11-14 |
| 15 | Latte acidico, doppio+ | Disco Gravitas (secret menu: plays while Doppio+ lasts) | Suno | Pro: song assigned to you | Yes (downloaded on Pro) | Not required | audio/Radio/Disco Gravitas/Disco Gravitas Latte acidico, doppio+.mp3 | 2026-11-18 |
| 17 | Näsa Big Space Commercial | Näsa – Big Space™ (ad break) | Suno | Pro: assigned to you | Yes (downloaded on Pro) | Not required | audio/Radio/Näsa Big Space/Näsa Big Space Commercial.mp3 | 2026-11-18 |
| 18 | Näsa Big Space, short interlude | Näsa – Big Space™ (ad break) | Suno | Pro: assigned to you | Yes (downloaded on Pro) | Not required | audio/Radio/Näsa Big Space/Näsa Big Space - short interlude.mp3 | 2026-11-18 |
| 19 | Jingle: Stasera, the stars are ours | Disco Gravitas | Suno | Pro: assigned to you | Yes (downloaded on Pro) | Not required | audio/Radio/Disco Gravitas/Disco Gravitas jingle 1 - Stasera, the stars are ours.mp3 | 2026-11-18 |
| 20 | Jingle: hard muscles, hard rock | The Pump Zone | Suno | Pro: assigned to you | Yes (downloaded on Pro) | Not required | audio/Radio/The Pump Zone/radio jingles/hard muscles, hard rock.mp3 | 2026-11-18 |
| 21 | Jingle: hard rock heavy ore | The Pump Zone | Suno | Pro: assigned to you | Yes (downloaded on Pro) | Not required | audio/Radio/The Pump Zone/radio jingles/hard rock heavy ore.mp3 | 2026-11-18 |
| 22 | Jingle: kein schmerz, kein erz | The Pump Zone | Suno | Pro: assigned to you | Yes (downloaded on Pro) | Not required | audio/Radio/The Pump Zone/radio jingles/kein schmerz, kein erz.mp3 | 2026-11-18 |
| 23 | Jingle: milk+ ad | The Pump Zone | Suno | Pro: assigned to you | Yes (downloaded on Pro) | Not required | audio/Radio/The Pump Zone/radio jingles/milk+ ad.mp3 | 2026-11-18 |
| 24 | Jingle: 108.1 | Void FM | Suno | Pro: assigned to you | Yes (downloaded on Pro) | Not required | audio/Radio/Void FM/jingles/108.1.mp3 | 2026-11-18 |
| 25 | Jingle: dying stars shine brighter | Void FM | Suno | Pro: assigned to you | Yes (downloaded on Pro) | Not required | audio/Radio/Void FM/jingles/dying stars shine brighter.mp3 | 2026-11-18 |
| 26 | Jingle: golden record | Void FM | Suno | Pro: assigned to you | Yes (downloaded on Pro) | Not required | audio/Radio/Void FM/jingles/golden record.mp3 | 2026-11-18 |
| 27 | Jingle: in space no one can hear you cry | Void FM | Suno | Pro: assigned to you | Yes (downloaded on Pro) | Not required | audio/Radio/Void FM/jingles/in space no one can hear you cry.mp3 | 2026-11-18 |
| 28 | Jingle: welcome to the never-ending show | Void FM | Suno | Pro: assigned to you | Yes (downloaded on Pro) | Not required | audio/Radio/Void FM/jingles/welcome to the never-ending show.mp3 | 2026-11-18 |

## DJ voice log

**Not shipped since 2026-12-10.** The DJ voices are switched off in the game (CONFIG.radio.voices, off since 2026-11-17), so the itch build leaves their files out: Coach Rocky (both folders), the Broadcaster and Rocky Giovanni. The rows below stay as the record; log Rocky Giovanni's nine clips and fill in the settings before the voices ever come back.

| # | Station | Line | ElevenLabs voice | Settings | File | Date added |
|---|---------|------|------------------|----------|------|------------|
| 1 | The Pump Zone | Good morning Korova (begin shift: the first time the radio plays in a shift, if it's on the pump zone) | Coach Rocky | _To fill_ | audio/Radio/The Pump Zone/Coach Rocky/Good morning Korova.mp3 | 2026-11-14 |
| 2 | The Pump Zone | Hydrate dominate excavate (between songs) | Coach Rocky | _To fill_ | audio/Radio/The Pump Zone/Coach Rocky/Hydrate dominate excavate.mp3 | 2026-11-14 |
| 3 | The Pump Zone | No pain no gain (between songs) | Coach Rocky | _To fill_ | audio/Radio/The Pump Zone/Coach Rocky/No pain no gain.mp3 | 2026-11-14 |
| 4 | The Pump Zone | Heartrate (between songs) | Coach Rocky | _To fill_ | audio/Radio/The Pump Zone/Coach Rocky/Heartrate.mp3 | 2026-11-14 |
| 5 | The Pump Zone | Näsa jab (between songs) | Coach Rocky | _To fill_ | audio/Radio/The Pump Zone/Coach Rocky/Näsa jab.mp3 | 2026-11-14 |
| 6 | The Pump Zone | Never leave a brother hanging (between songs) | Coach Rocky | _To fill_ | audio/Radio/The Pump Zone/Coach Rocky/Never leave a brother hanging.mp3 | 2026-11-14 |
| 7 | The Pump Zone | Side effects are not bad (between songs) | Coach Rocky | _To fill_ | audio/Radio/The Pump Zone/Coach Rocky/Side effects are not bad.mp3 | 2026-11-14 |
| 8 | The Pump Zone | Frenzy is not a problem (a frenzy cuts in) | Coach Rocky | _To fill_ | audio/Radio/The Pump Zone/Coach Rocky/Frenzy is not a problem.mp3 | 2026-11-14 |
| 9 | The Pump Zone | If you switch to Void FM I will know. (tuning from void fm back to the pump zone) | Coach Rocky | _To fill_ | audio/Radio/The Pump Zone/Coach Rocky/If you switch to Void FM I will know..mp3 | 2026-11-14 |
| 10 | The Pump Zone | There is one song on this station that is not on the menu. I did not tell you that. (rare, between songs: hints at candygirl) | Coach Rocky | _To fill_ | audio/Radio/The Pump Zone/Coach Rocky/There is one song on this station that is not on the menu. I did not tell you that..mp3 | 2026-11-14 |
| 11 | Void FM | Welcome to the never-ending show (the first time you tune in to Void FM in a shift, or Begin shift on Void FM) | The Broadcaster | _To fill_ | audio/Radio/Void FM/The Broadcaster/Welcome to the never-ending show.mp3 | 2026-11-14 |
| 12 | Void FM | Space is not scary, it is restful (Stillness lets Void FM come through) | The Broadcaster | _To fill_ | audio/Radio/Void FM/The Broadcaster/Space is not scary, it is restful.mp3 | 2026-11-14 |
| 13 | Void FM | You are four hundred metres below the surface of a rock that is drifting through nothing. Here is a song about that. (between songs, around 400 m down, once a shift) | The Broadcaster | _To fill_ | audio/Radio/Void FM/The Broadcaster/You are four hundred metres below the surface of a rock that is drifting through nothing. Here is a song about that..mp3 | 2026-11-14 |
| 14 | Void FM | This is Void FM. We are not sponsored by Naesa... Nothing is. (between songs) | The Broadcaster | _To fill_ | audio/Radio/Void FM/The Broadcaster/This is Void FM. We are not sponsored by Naesa... Nothing is..mp3 | 2026-11-14 |
| 15 | Void FM | Some of the stars you see may already be gone. And yet they shine. (between songs) | The Broadcaster | _To fill_ | audio/Radio/Void FM/The Broadcaster/Some of the stars you see may already be gone. And yet they shine..mp3 | 2026-11-14 |
| 16 | Void FM | Dante fact (between songs) | The Broadcaster | _To fill_ | audio/Radio/Void FM/The Broadcaster/Dante fact.mp3 | 2026-11-14 |
| 17 | Void FM | Galaxy fact (between songs) | The Broadcaster | _To fill_ | audio/Radio/Void FM/The Broadcaster/Galaxy fact.mp3 | 2026-11-14 |
| 18 | Void FM | Sappho fact (between songs) | The Broadcaster | _To fill_ | audio/Radio/Void FM/The Broadcaster/Sappho fact.mp3 | 2026-11-14 |
| 19 | Void FM | Static fact (between songs) | The Broadcaster | _To fill_ | audio/Radio/Void FM/The Broadcaster/Static fact.mp3 | 2026-11-14 |

---

## Technical notes (for later)

- **Format:** `.ogg` (with `.mp3` fallback) for browser support. Keep files small enough for itch.io load times.
- **File naming:** `audio/<station>/<nn>-<slug>.ogg`, e.g. `audio/pump-zone/01-down-in-the-shaft.ogg`.
- **Browser autoplay:** sound can only start after the player's first key press or click. "Begin shift (Enter)" is a natural moment to switch the radio on.
- **Controls:** one key to change station (not yet chosen; 1–4 are taken by the shakes, P by pause).
- **Effects in `CONFIG`:** each station's gameplay modifier should live in the config object, like every other tunable number.

---

## Open questions

- Does the station effect stack with Milk+ (e.g. Disco Gravitas + Calm)?
- Should Näsa breaks be a pure joke, or a real cost (e.g. a few seconds of slower digging)?
- How many songs per station is enough for a 10–15 minute game? Four each gives about 12 songs in total.
