# TechieMan — Learn to Code by Fighting Code

**A developer learns programming in arcade mode. Hard concepts are villains.
Languages are the main bosses. You don't study code to survive this world —
you fight it.**

> **This is a game in active development.** There is no public playable
> build yet. The roster, the first world, and the game systems are built and
> verified; the current internal build is **r13** (see
> [Status](#status)). This repository is the game's public home — the
> introduction video, the idea, the characters, and the gameplay, explained
> properly. The source code lives in a private repository while the game is
> being built.

---

## Watch the introduction video

[![TechieMan — introduction video](images/video-thumbnail.jpg)](https://www.youtube.com/watch?v=REPLACE_WITH_VIDEO_ID)

**[▶ Watch the 60-second introduction video on YouTube](https://www.youtube.com/watch?v=REPLACE_WITH_VIDEO_ID)**
· or [download the video file directly (MP4, 60 MB)](assets/launch-video.mp4)

*The introduction video was created with
**[Cardboard.ai](https://cardboard.ai)** — thank you to the Cardboard team
for the tool that made this video possible. Cardboard is an agentic AI video
editor in the browser; the video above was made with it.*

> **Note:** the YouTube link above is a placeholder. The video file is in
> this repository at `assets/launch-video.mp4` — once it is uploaded to
> YouTube, replace `REPLACE_WITH_VIDEO_ID` with the real video ID in this
> README and on the website.

---

## What the video shows — the concept in 60 seconds

The video is the game's thesis, told in ink. It opens with a **black ink
drop splashing onto white paper** — the world itself is drawn in ink, which
is the game's whole art style: pure black-and-white, ink manga, with only
subtle colour in active effects.

Then the hero stands on a **cracked stone road under a crescent moon**, a
gothic castle behind him, floating islands in the sky labelled **"OOP
Empire"** and **"Array Abyss"**, and giant letter-blocks spelling fragments
of `CODE` around him. The words on screen say it plainly:

> **EVERY LANGUAGE HAS A VILLAIN.**

The ground **breaks apart under his feet** — the world is not safe, it is
the lesson. He fights: a glowing strike, and the counter reads
**"12 HIT COMBO!"** — one attack knocking back many enemies, each with its
own physics.

Then the first boss appears: **NULLPOINTER**, a skull-faced monster built
out of the letters of its own name — `NULL` across its forehead, red
glowing eyes, its body the giant letters `NULLPOINTER`, crossed spears
behind it. The words on screen:

> **THE LANGUAGE ITSELF IS THE FINAL BOSS.**

The heroes assemble — TechieMan raising his glowing pen-staff, Coder,
Logic Wizard, and Kernel with his shield and hammer beside him — while a
giant serpent shadow looms behind them under the moon. That is **PYTHON**,
the final boss of the second road, waiting.

The video ends on the title card:

> **TECHIEMAN — CODE · LEARN · CONQUER — Learn everything with Techie.**

That is the whole game: **code is a world, bugs are monsters, and the only
way to learn a language is to fight it.**

---

## The idea

TechieMan is a 3D action-learning game. You play a developer — **TechieMan**
— fighting through the kingdoms of programming languages. Every hard
concept is a living villain: a `NullPointerException` is a cloaked lord, an
`IndentationError` shifts the ground under your feet, a `RecursionError`
splits into copies of itself. You beat the troops, solve the puzzles,
defeat the language's major boss — and finally the language itself.

The point is not to quiz you. It is to make you **learn programming to
survive the world** — the concept is the weapon, and the fight is the
lesson.

![The world map — the language kingdoms](images/gameplay/gameplay_expectation_01_world_map_grid.png)

*The world map: PYTHON KINGDOM, JAVA FORTRESS, C++ CITADEL, NULL POINTER
KINGDOM, RUBY KING. "LEARN. FIGHT. CONQUER." — design art from the
gameplay thread; the first playable world is Kotlin Road Chapter 1.*

---

## The world

A ruined gothic world in black ink: cracked stone, gothic towers, chains,
floating islands, grey stormy sky and mist. The camera is third-person
behind the hero, free 360° orbit — you roam the world, it is not a corridor.

The first arena is **Kotlin Road, Chapter 1 — "The Hollow `?`"**, a
checkpoint road with a stone gate and a glowing sigil. Then the road
continues: Chapter 2, "One Past the End"; Chapter 3, "The Uncaught";
Chapter 4, "The Unfinished". After Kotlin comes **Python** — six worlds of
ten levels each: Syntax & Indentation (indentation is law — a wrong indent
is a pit), Data & Collections, Functions & Scope, Objects & Classes, Async
& Concurrency (the GIL; time moves strangely), and The Zen (the Zen of
Python is written on the walls — and it fights back).

![The dark gothic world — Kotlin Road](images/gameplay/gameplay_preview1.png)

![The checkpoint road](images/gameplay/gameplay_preview2.png)

![The ruined world](images/gameplay/gameplay_preview3.png)

*The world look, from the Drive gameplay previews that govern it: dark wet
cracked stone, grey stormy sky, floating islands, chains, gothic towers.
The hero is large in frame, sharp and detailed.*

---

## The heroes — 8 of them

There are eight heroes, each a developer with a different discipline. Every
hero is a proper 3D model (built in Blender, ~10k–20k triangles), with 16
actions — idle, walk, run, jump, fall, light/heavy attack, guard, perfect
guard, dodge, air attack, hit reaction, knockdown, revive, power cast,
ultimate — and a chest word that is **structural**, built into the armour
as geometry, never a flat printed logo.

![The eight heroes](images/heroes/techieman_final_hero_roster_sheet.png)

*The eight heroes: TechieMan, Kernel, Coder, Developer, Logic Wizard,
Algorithm, Byte, Cipher.*

| Hero | Chest word | Weapon | Power accent |
|---|---|---|---|
| **TechieMan** (the player) | CODE + LEARN / BUILD / SOLVE (solid white) | Codex Pen-Staff | Pale yellow |
| **Kernel** | GUARDIAN | Root Shield + Kernel Hammer | Soft green |
| **Coder** | DEBUG | Breakpoint Rapier | Muted red |
| **Developer** | CODE / LEARN / CONQUER | Genesis Pen-Staff | Pale yellow |
| **Logic Wizard** | LOGIC / IF / ELSE | Branching Wand | Soft green / pale yellow |
| **Algorithm** | ALGO | Algorithm Bow | Pale yellow |
| **Byte** | HACKER | Exploit Blades (dual) | Muted red |
| **Cipher** | ARCHITECT | Glyph Loom | Soft green |

![The heroes in monochrome with subtle power accents](images/heroes/techieman_8_heroes_monochrome_with_subtle_power_accents.png)

*The look: monochrome with subtle power accents — colour appears only in
active effects, never as decoration.*

![TechieMan — detailed reference](images/heroes/techieman_detailed_character_reference.png)

*TechieMan in detail: black armour, black cape, solid white CODE, the
Codex Pen-Staff with its fountain nib, and soft-green wisps at the left
hand.*

![The four heroines](images/heroes/remaining_four_heroes_mesh_and_asset_turnaround_board.png)

*Logic Wizard, Algorithm, Byte, and Cipher — the four heroines.*

![TechieMan — all 16 actions](images/heroes/techieman_16_action_visual_poster.png)

*Every hero has the same 16 canonical actions.*

---

## The villains

Villains are monstrous, fully-humanoid **letter-built** figures — the text
IS the character. A villain's name is its body. NULLPOINTER is the model
for all of them.

![The language villains](images/villains/techieman_language_villains_sheet.png)

*The language villains.*

![Heroes and villains](images/villains/hero_villaians.png)

### Major bosses and final bosses

| Boss | Role | How it fights |
|---|---|---|
| **NULLPOINTER** | Major boss of Kotlin | A cloaked lord built from the letters of its name. Deflect/guard duels, phases, redirection, guided spears. Its line: even the smallest mistake can break everything. |
| **TIMEOUT** | Major boss of Python | A countdown fight — "I can wait as long as it takes." |
| **PYTHON** | Final boss of Python | A giant serpent whose body is the Zen of Python; each Zen line is a real attack pattern. |
| **KOTLIN** | Final boss of Kotlin | The language itself. Very cruel. |

### Section villains (Python)

- **INDENTATION** — World 1 (Syntax & Indentation). Indentation is law.
- **THE GIL** — World 5 (Async & Concurrency). Time moves strangely.
- **NONE** — World 6 (The Zen). The approach to the final boss.

![The Null Pointer boss arena](images/gameplay/gameplay_expectation_02_nullpointer_arena.png)

*The Null Pointer boss arena: red boss bar, "The Final Compile", minimap,
and the touch controls.*

![The Kingdom of Nothing — the first story frame](images/gameplay/gameplay_expectation_20_nullpointer_story_frame1.png)

*NullPointer story frame 1, "The Kingdom of Nothing": the NullPointer Lord
warns CODE that even the smallest mistake can break everything. Learning
objective: what null means, why accessing a non-existent object throws, and
how to prevent it.*

---

## The troops

Twenty troops are built — **15 Python** and **5 Kotlin** — each a proper 3D
model with the same 16 actions and the same letter-built rule.

**Kotlin troops (Chapter 1–4):** NULL Wisp, Elvis Imp, −1 Skitterer,
EXCEPTION Brute, Lateinit Golem (Chapter 4 mini-boss).

**Python troops (World 1–6):** IndentationError, NameError, TypeError,
KeyError, IndexError, ImportError, ZeroDivisionError, AttributeError,
ValueError, RecursionError, None/NoneType, The GIL, Mutable Default,
Decorator, Async/Await.

![The NullPointer troops](images/troops/nullpointer_troop_design_sheet.png)

*The NullPointer troop designs.*

![Troops in the world](images/troops/null_pointer_troops_drive.webp)

*The 8 NullPointer family troops (Scamp, Dereference Gunner, Dangling Node,
Nil Weaver, Safe-Checker, and others) are a separate scope decision and are
**deferred** — they are not part of the current build.*

---

## The gameplay

The core loop, in order:

1. **Cinematic cutscene** — hero and villain exchange dialogues and
   warnings in close-up, real 3D. The first is NullPointerFrame1, "The
   Kingdom of Nothing" (5 shots, ~23 seconds).
2. **Open-world exploration** — the narrator explains concepts while you
   explore and fight.
3. **Troop combat** — one powerful attack knocks back multiple enemies,
   each with its own physics and hit reaction.
4. **Concept checkpoint** — the narrator pauses the action and explains the
   concept through a short visual.
5. **Puzzle challenge** — solve a coding or logic puzzle to unlock a gate,
   activate a bridge, or disable a boss shield.
6. **Timed boss challenge** — a slow-motion sequence starts; solve before
   the timer expires to counter the boss's fatal attack.
7. **Language boss battle** — defeat the language's boss to progress to
   the next kingdom.

### Troop combat

Light/heavy attacks, guard and perfect guard (a 0.15-second window), dodge,
knockdown and revive. One swing can hit many troops at once — the combo
counter climbs (47, 52, 103 in the design frames).

![Troop combat — one swing, many enemies](images/gameplay/gameplay_expectation_06_troop_combat_quiz.png)

*Troop combat: a golden sword arc hitting many troops at once, combo
counter, boss bar, and a quiz bar along the bottom.*

![The C++ Troop Army](images/gameplay/gameplay_expectation_09_cpp_troop_army.png)

### The narrator freezes the world

Theory moments pause the game — the whole world freezes completely and
only the hero and the narrator move. The narrator **teaches** the concept
(never quizzes); the lesson plays over the visible game screen. The
narrator also tells **historical lore**: Alan Turing (variables, the
universal machine, the origin of logic — 1936/1945), Grace Hopper (loops,
1945), Aryabhata (zero).

![The frozen world — the narrator teaches "Compile"](images/gameplay/gameplay_expectation_13_frozen_narrator_compile.png)

*The narrator scene: the world is frozen mid-battle — troops hang in the
air — while the narrator explains the concept.*

![The Origin of Logic — Alan Turing](images/gameplay/gameplay_expectation_14_origin_of_logic_turing.png)

![Loops — Grace Hopper, 1945](images/gameplay/gameplay_expectation_16_loops_hopper.png)

![The History of Zero — Aryabhata](images/gameplay/gameplay_expectation_18_history_of_zero_aryabhata.png)

### Quiz gates are timed puzzles

A quiz sits in the middle like a puzzle: **20 seconds on the clock**.
Solve it and the door opens — or you kill the villain. Fail and the
villain gives you a death punch (40 damage; lethal only below 40 HP, then
knockdown auto-revives — never an instant game-over). Questions are real
concepts only, for example: *"Which keyword is used to create a class in
Java?"* and *"int arr[4] = {10, 20, 30, 40} — what is arr[2]?"* The first
quiz gate sits after wave 1 of Chapter 1.

![Quiz Time — solve it or take the death punch](images/gameplay/gameplay_expectation_12_quiz_time_103_combo.png)

*Quiz Time: 103 COMBO, the Java class question, and the countdown.*

![A logic puzzle blocks the door](images/gameplay/gameplay_expectation_10_logic_puzzle.png)

### Bullet time

Every 4th boss attack is a **fatal attack**: a longer tell, then a guided
spear (70 damage). A 3-second slow-motion window opens with a cinematic
camera push-in on the boss. Deflect the spear inside the window and the
boss staggers; let the window expire and the hit lands.

![Slow motion — the fatal attack](images/gameplay/gameplay_expectation_19_stack_overflow_slowmo.png)

### Cinematic cutscenes

Between gameplay, hero and villains exchange dialogues and warnings in
close-up, real 3D — the world frozen, only hero and villain animated.

![Dialogue — CODE vs NullPointer](images/gameplay/gameplay_expectation_08_dialogue_code_vs_nullpointer.png)

*"You think you can break the rules? In this world, I write them." —
"I don't follow rules. I break them to build something better."*

### Controls — touch and keyboard/mouse

The game supports both: **touch** (virtual joystick bottom-left,
action-button cluster bottom-right) and **keyboard/mouse PC mode** (WASD,
Space jump, mouse light attack, K hold-release heavy, guard, Shift dodge,
E/R powers, middle-drag orbit, wheel zoom). The mode auto-detects from the
device last used and the HUD adjusts per mode. The HUD: hero portrait + HP
bar top-left, boss bar top-centre, minimap top-right, combo counter
centre-right, quiz/narrator box bottom-centre.

### Arrays — a concept, ten frames

The arrays concept is taught as ten frames, one scene each: `int arr[4] =
{10, 20, 30, 40}` and what each index holds. This is how a concept becomes
a level — one idea, taught properly, then fought.

![Arrays — the concept, frame by frame](images/gameplay/gameplay_expectation_21_arrays_grid.png)

---

## The look

**Ink manga.** Pure black-and-white with subtle power accents in active
effects only — green for logic and success, gold/yellow for attacks and
smashes, red for danger and boss bars. Characters are letter-built, never
boxy geometry. The world is dark gothic: cracked stone, towers, chains,
floating islands, grey stormy sky and mist. The hero is always large in
frame, sharp, and detailed — never a silhouette, never a miniature.

---

## Status — honestly

This is where the game actually is. No hype, no pretending.

### Done

- **Roster complete and verified**: 8 heroes + 6 villains + 20 troops,
  built as proper `.glb` models in Blender, parsed and eye-checked.
- **World complete**: Kotlin Road Chapter 1 — "The Hollow `?`", Blender
  source and Unity import, eye-gate passed.
- **Systems authored and integration-verified**: player + combat, level
  flow, troop AI, NULLPOINTER boss, narrator, quiz gates, audio, input
  modes (touch + keyboard/mouse), HUD, bullet time, cinematic cutscenes,
  historical lore.
- **Core loop proven in playtests**: levels auto-start, waves spawn and
  attack, narrator pause + resume works, boss redirection works, the
  LightAttack swing is proven.
- **Dark-world rework**: halftone dots removed everywhere, clean world
  textures, dark gothic lighting, free 360° orbit camera.

### In progress

- **The next build (r14)**: the compile check for the new systems
  **passed** (all 15 new + 5 modified files compiled), but the final
  **wasm link was interrupted by a license death**. It needs a re-run.
  The current playable build is **r13**.
- **Boss deflect**: not yet proven (the test is staged). Boss redirection
  is proven; the deflect is not.
- **World mood pass**: the script is authored; the run and eye
  verification are owed (pale grey stone → dark wet stone).
- **Scene wiring**: the cutscene, bullet-time, and quiz-gate objects still
  need to be wired into the scene.
- **Quiz-gate wiring**: placement decided (first gate after wave 1) — the
  hook into the wave flow is owed.
- **Audio**: the audio system runs, but there are **no audio assets** yet
  — the game currently plays silent. Villain dialogue is specified as
  real spoken performance, never synthesised; the narrator is the one
  text-to-speech exception.

### Not yet

- No public playable build. No release date. No platforms announced.
- The 8 NullPointer family troops are deferred (a separate scope call).

**The honest summary:** the game is real, the characters and the first
world exist, the systems are written, and the core loop plays — but it is
not finished, and this page will say so until it is.

---

## Wishlist — Notify Me

Want to know when the full game is built? Leave your name and email and
we will reach out to you when it is ready. No spam, no selling your
details — one email when the game is out.

### 👉 [Notify Me — join the wishlist](https://forms.gle/REPLACE_WITH_FORM_LINK)

*The wishlist is a short Google Form (name + email, and optionally which
language you want to learn first). Responses go to a private sheet owned
by the developer, so he can email everyone on the list when the full game
is built. Your email is only used for that one announcement.*

> **Note:** the form link above is a placeholder. The developer creates
> the Google Form (about 2 minutes — name + email fields) and replaces
> `REPLACE_WITH_FORM_LINK` with the real link here and on the website.

---

## Credits

- **Introduction video — created with [Cardboard.ai](https://cardboard.ai).**
  Cardboard is an agentic AI video editor in the browser. The 60-second
  introduction video above was made with it.
- **Gameplay-expectation images** — from the "Generate Game Scenes" design
  thread; they are design references for the game, not screenshots of the
  built game. The in-game world is Kotlin Road Chapter 1 and the playable
  build is r13.
- **Character references** — Manus-generated reference sheets and GLBs;
  the characters were rebuilt in Blender from them.
- **TechieMan** — designed and built by Vishwet Nadimetla.

## Links

- The game: this repository (public). The source code is in a private
  repository while the game is in active development.
- The promotional website: see `website/` in this repo
  (published with GitHub Pages).
- The introduction video: [YouTube](https://www.youtube.com/watch?v=REPLACE_WITH_VIDEO_ID)
  · [MP4 in this repo (60 MB)](assets/launch-video.mp4)
