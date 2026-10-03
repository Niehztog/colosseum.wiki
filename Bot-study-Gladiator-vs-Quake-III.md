# Bot study: Gladiator against the Quake III botlib

*3,100 bot matches, 2026-10-02.* Colosseum offers two botlibs, which can also run side by side: Gladiator's (the 1999 Gladiator Bot, reconstructed) and the Quake III Arena bot adapted to Quake II (`q3a_bot_backport_for_q2`). This study asks which one's bots play better, on every ruleset that takes bots, every content layer (baseq2, The Reckoning, Ground Zero) and every stock map. It measures the 1999 characters as they ship. It is not a judgement of either AI's design.

## Summary

* **Overall it is close to even**: Gladiator won 1394, drew 154 and lost 1552 of 3100 matches (p = 0.004, slightly in the Quake III bots' favour). Of the frags the two sides scored on each other, Gladiator made 51% [50%, 52%].
* **Gladiator is better at plain deathmatch** (`dm`: 314-22-224, p < 0.001). In `dmpro` and `tdm` neither side is significantly better.
* **The Quake III bots are far better at CTF** (70-1-229). Gladiator wins the fights there, with 61% of the frags between the sides, but the Quake III bots grab the enemy flag about 2.8 times as often (2099 against 747) and capture about 6 times as much (949 against 157).
* **The Quake III bots are also better at Rocket Arena** (`arena`: 224-45-291) **and narrowly at 1-vs-1** (`duel`: 229-50-281), mostly on the baseq2 and Reckoning maps.
* **The map matters more than the ruleset.** Gladiator is far ahead on q2dm2 in every ruleset (for example dm 18-0-2, tdm 17-0-3) and on q2dm3, rdm1 and rdm9. The Quake III bots are far ahead on q2dm4, q2dm7, xdm1 (tdm 1-2-17, duel 3-0-17), rdm7 and rdm10.
* Gladiator bots kill themselves about 1.5 times as often. They get more of their frags with the machinegun and the rocket launcher, while the Quake III bots lean on the shotguns and the chaingun.

## How to read the tables

**Side A is Gladiator (`gladiator`). Side B is the Quake III botlib at skill 4 (`q3:4`).** Every figure is given from A's point of view or as "A : B".

| column | meaning |
|---|---|
| **n** | number of matches in the row |
| **W-D-L (A)** | **Wins - Draws - Losses**, counted from side A's point of view: how many matches Gladiator **won**, how many were **drawn** (a dead heat), and how many it **lost**, i.e. the Quake III side won. `314-22-224` means 314 Gladiator wins, 22 draws and 224 Quake III wins. Who won a match is decided by **the ruleset's own goal**: flag captures under `ctf`, rounds won under `arena`, and the side's total score everywhere else. When that is tied, the score decides, and only a match level on both counts is a draw. |
| **p** | an exact two-sided sign test of wins against losses, with draws left out. This is the probability of a split at least this lopsided if both sides were equally good. Below 0.05 is marked significant. |
| **better** | the side the sign test favours (**A** or **B**) when p < 0.05, and `n.s.` (not significant) otherwise |
| **H2H share A [95%]** | head-to-head: of the frags between the two sides, the share side A scored. 0.50 is parity. The value is the mean over matches, with a bootstrap 95% confidence interval. Frags of a team-mate, or of a bot on the same side in free-for-all, are excluded. |
| **Dmg share A** | A's share of the damage the two sides did to each other. Damage counts what reached health, after armour. |
| **Score/bot**, **Kills/bot** | the ruleset's own score and the kills of other players, per bot per 10 minutes. Under `arena` the score is RA2's damage-based score. |
| **K/D** | a side's kills divided by its deaths, totalled over all the matches in the row |
| **Suic** | deaths a bot caused itself or got from the world (lava, falling, its own rocket), per bot per 10 minutes |
| **Pick** | items picked up per bot per 10 minutes. Arena hands out its loadout and has no pickups, so it shows 0. |

Each per-map row is 20 matches, one per seed. With this many cells, some will cross p < 0.05 by chance alone (about 1 in 20 of those where the two sides are really equal). The pooled rows, *Overall* and *Ruleset by pack*, are where the strong evidence is.

## Method

* **Line-up.** Two bots a side, one a side under `duel`. Each match draws its characters at random from each botlib's roster (Gladiator's 18 in `bots.cfg`, Quake III's 35). No character appears twice in a match. Gladiator characters carry their skill in their character files; the Quake III bots all play at skill 4.
* **Teams.** Under `tdm`, `duel`, `ctf` and `arena` each team is one botlib, and every match checks this afterwards. Which side joins first, and so is red or team 0, alternates with the seed, so an unequal map does not favour one botlib.
* **Coverage.** `dm`, `dmpro`, `tdm`, `duel` and `arena` were played on each pack's stock deathmatch maps with that pack's content on: q2dm1-8, The Reckoning's xdm1-7 (`xatrix 1`), Ground Zero's rdm1-14 (`rogue 1`). `arena` runs a deathmatch map as RA2 does, as one arena with two pickup teams. `ctf` was played on q2ctf1-5 under each of the three packs. **rdm5 is missing**: Gladiator's map compiler (bspc v1.4) reports a leak on it and makes no navigation mesh, so no Gladiator bot can play it.
* **Frame-based.** The server runs with `fixedtime`: every pass of q2pro's main loop is exactly one 100 ms game frame, with no sleeping, and every command is timed in frames. Each match measures exactly 6,000 frames (10 minutes of game time). Measurement starts after the warm-up, and under the tourney rulesets only after "Match has started!". A match takes 2-10 seconds of real time, and host load cannot change its result.
* **Seeded.** 20 seeds per configuration. A preloaded `time()` returns the seed, which seeds the engine's, the game's and both botlibs' random number generators, so a seed fully decides a match: replaying it gives exactly the same match.
* **Navigation meshes.** Each botlib uses its own. The Quake III meshes come from its own bspc. Gladiator's are the shipped q2dm/q2ctf meshes or its own bspc's for the pack maps, and each is loaded once beforehand so the botlib computes and saves its navigation data, then checked not to recompute on the next load. Otherwise that calculation would run on real time at the start of every match.
* **What is counted.** A console diagnostic in the game library, `sv botstats`, counts per client: kills, deaths, suicides, team kills, damage given and taken, hits and pickups, plus one line per death naming killer, victim and weapon. CTF captures, flag grabs and returns, and arena round wins come from the server's own announcements.
* **Validity.** A match counts only if the map loaded once, the measurement lasted exactly 6,000 frames, nothing ended or interrupted it, every bot was present on the botlib it was added to, and each team was one side. All 3,100 passed.

## Controls

A measurement that has never been shown to fail is not trusted, so the method was run against cases with a known answer first:

| control | expected | result |
|---|---|---|
| the same seed twice | identical match | identical (33 kills, same scores) |
| a different seed | a different match | different |
| Gladiator against Gladiator (dm + tdm, q2dm1-8, 5 seeds) | no difference | 36-2-42, p = 0.57, H2H 0.49 [0.45, 0.52] |
| Quake III skill 4 against itself | no difference | 38-3-39, p = 1.00, H2H 0.51 [0.48, 0.53] |
| Quake III skill 1 against skill 5 | clear difference | 2-0-78, p < 0.001, H2H 0.22 [0.19, 0.24] |

The null controls show that join order, team colour and the counting do not invent a difference. The skill control shows the method sees a real one.

## Limits

* The Quake III side was played at **skill 4 only**. A different skill would move every number on this page; the skill-1-against-5 control shows how much.
* Bots only, two a side. Neither botlib was tuned against the other, and nothing here says how either plays against people.
* Builds: game library built locally from the source of commit `a53aab9` (release v1.1.0), which includes the `sv botstats` diagnostic. Botlibs: `gladiator.so` sha1 `40cf31abb519` (gladiator-bot-restored `1cdbba2`) and `q3bot.so` sha1 `35f7b168439a` (q3a_bot_backport_for_q2 `c1f5f8f`). Engine: q2pro r3735, on a Raspberry Pi 5.
* The driver is [`tools/botduel.py`](https://github.com/Niehztog/colosseum/blob/main/tools/botduel.py) (`meshes`, `run`, `report`, `control`); DEVELOPMENT.md says how to run it. The tables below are its generated report, unedited.

---

## Overall

| scope | n | W-D-L (A) | p | better | H2H share A [95%] | Dmg share A | Score/bot A : B | Kills/bot A : B | K/D A : B | Suic A : B | Pick A : B |
|---|---|---|---|---|---|---|---|---|---|---|---|
| everything | 3100 | 1394-154-1552 | 0.004 | **B** | 0.51 [0.50, 0.52] | 0.50 | 8.4 : 10.8 | 8.2 : 7.3 | 0.97 : 0.80 | 1.2 : 0.8 | 122 : 115 |
| ruleset dm | 560 | 314-22-224 | 0.000 | **A** | 0.54 [0.52, 0.56] | 0.50 | 11.1 : 9.7 | 12.7 : 10.6 | 1.02 : 0.78 | 1.7 : 1.1 | 148 : 148 |
| ruleset dmpro | 560 | 291-12-257 | 0.159 | n.s. | 0.53 [0.51, 0.54] | 0.50 | 11.3 : 10.2 | 12.5 : 10.9 | 1.01 : 0.80 | 1.6 : 1.1 | 146 : 147 |
| ruleset tdm | 560 | 266-24-270 | 0.897 | n.s. | 0.49 [0.48, 0.51] | 0.50 | 6.9 : 6.6 | 8.1 : 7.5 | 0.91 : 0.81 | 1.3 : 0.8 | 142 : 133 |
| ruleset duel | 560 | 229-50-281 | 0.024 | **B** | 0.47 [0.44, 0.50] | 0.48 | 3.7 : 4.3 | 4.5 : 4.8 | 0.79 : 0.92 | 1.0 : 0.6 | 169 : 147 |
| ruleset ctf | 300 | 70-1-229 | 0.000 | **B** | 0.61 [0.58, 0.64] | 0.61 | 19.9 : 47.7 | 7.1 : 4.3 | 1.37 : 0.58 | 0.9 : 0.2 | 134 : 116 |
| ruleset arena | 560 | 224-45-291 | 0.004 | **B** | 0.46 [0.44, 0.48] | 0.46 | 3.1 : 3.7 | 3.7 : 4.3 | 0.75 : 1.01 | 0.6 : 0.6 | 0 : 0 |
| pack baseq2 | 900 | 402-30-468 | 0.027 | **B** | 0.52 [0.50, 0.53] | 0.50 | 9.6 : 12.4 | 9.8 : 8.7 | 0.94 : 0.76 | 1.9 : 1.4 | 104 : 97 |
| pack xatrix | 800 | 339-35-426 | 0.002 | **B** | 0.49 [0.47, 0.51] | 0.48 | 9.0 : 13.2 | 8.0 : 7.9 | 0.95 : 0.89 | 0.8 : 0.5 | 129 : 122 |
| pack rogue | 1400 | 653-89-658 | 0.912 | n.s. | 0.51 [0.50, 0.53] | 0.51 | 7.3 : 8.5 | 7.2 : 6.0 | 1.01 : 0.79 | 1.0 : 0.5 | 130 : 122 |


## Ruleset by pack

| ruleset / pack | n | W-D-L (A) | p | better | H2H share A [95%] | Dmg share A | Score/bot A : B | Kills/bot A : B | K/D A : B | Suic A : B | Pick A : B |
|---|---|---|---|---|---|---|---|---|---|---|---|
| dm / baseq2 | 160 | 85-4-71 | 0.298 | n.s. | 0.54 [0.52, 0.57] | 0.50 | 12.0 : 11.0 | 14.6 : 12.8 | 0.97 : 0.75 | 2.7 : 1.9 | 119 : 119 |
| dm / xatrix | 140 | 82-8-50 | 0.007 | **A** | 0.55 [0.52, 0.58] | 0.48 | 12.3 : 10.7 | 13.3 : 11.5 | 1.06 : 0.81 | 1.1 : 0.9 | 152 : 155 |
| dm / rogue | 260 | 147-10-103 | 0.006 | **A** | 0.53 [0.51, 0.56] | 0.52 | 9.9 : 8.2 | 11.1 : 8.7 | 1.03 : 0.80 | 1.3 : 0.6 | 163 : 162 |
| dmpro / baseq2 | 160 | 81-4-75 | 0.689 | n.s. | 0.53 [0.50, 0.55] | 0.50 | 12.4 : 11.7 | 14.5 : 13.2 | 0.97 : 0.77 | 2.5 : 2.1 | 120 : 118 |
| dmpro / xatrix | 140 | 79-5-56 | 0.058 | n.s. | 0.55 [0.53, 0.58] | 0.49 | 12.5 : 11.2 | 13.1 : 11.6 | 1.07 : 0.81 | 1.1 : 0.8 | 150 : 154 |
| dmpro / rogue | 260 | 131-3-126 | 0.803 | n.s. | 0.51 [0.49, 0.54] | 0.52 | 10.1 : 8.8 | 10.9 : 9.1 | 1.01 : 0.82 | 1.2 : 0.6 | 160 : 161 |
| tdm / baseq2 | 160 | 81-4-75 | 0.689 | n.s. | 0.51 [0.48, 0.54] | 0.50 | 8.7 : 7.3 | 10.5 : 9.0 | 0.94 : 0.73 | 1.9 : 1.6 | 117 : 107 |
| tdm / xatrix | 140 | 62-4-74 | 0.346 | n.s. | 0.47 [0.44, 0.50] | 0.49 | 7.0 : 8.1 | 7.7 : 8.8 | 0.78 : 1.02 | 0.9 : 0.6 | 151 : 149 |
| tdm / rogue | 260 | 123-16-121 | 0.949 | n.s. | 0.49 [0.47, 0.52] | 0.50 | 5.8 : 5.4 | 6.9 : 5.9 | 0.96 : 0.77 | 1.1 : 0.5 | 151 : 140 |
| duel / baseq2 | 160 | 71-9-80 | 0.515 | n.s. | 0.50 [0.46, 0.55] | 0.49 | 4.8 : 4.5 | 6.2 : 5.5 | 0.90 : 0.75 | 1.4 : 1.2 | 147 : 131 |
| duel / xatrix | 140 | 46-10-84 | 0.001 | **B** | 0.37 [0.32, 0.43] | 0.41 | 3.2 : 5.6 | 3.5 : 5.9 | 0.56 : 1.47 | 0.5 : 0.4 | 186 : 160 |
| duel / rogue | 260 | 112-31-117 | 0.792 | n.s. | 0.51 [0.47, 0.55] | 0.51 | 3.2 : 3.5 | 4.1 : 3.8 | 0.86 : 0.84 | 0.9 : 0.4 | 175 : 150 |
| ctf / baseq2 | 100 | 29-0-71 | 0.000 | **B** | 0.62 [0.58, 0.67] | 0.60 | 21.1 : 49.0 | 7.4 : 4.4 | 1.39 : 0.58 | 0.9 : 0.2 | 133 : 119 |
| ctf / xatrix | 100 | 21-0-79 | 0.000 | **B** | 0.59 [0.54, 0.64] | 0.61 | 19.0 : 49.8 | 6.7 : 4.4 | 1.26 : 0.63 | 0.9 : 0.2 | 135 : 114 |
| ctf / rogue | 100 | 20-1-79 | 0.000 | **B** | 0.61 [0.56, 0.65] | 0.61 | 19.5 : 44.3 | 7.3 : 4.1 | 1.48 : 0.55 | 0.8 : 0.2 | 133 : 115 |
| arena / baseq2 | 160 | 55-9-96 | 0.001 | **B** | 0.43 [0.40, 0.47] | 0.44 | 3.2 : 4.5 | 4.6 : 5.6 | 0.65 : 0.98 | 1.4 : 1.1 | 0 : 0 |
| arena / xatrix | 140 | 49-8-83 | 0.004 | **B** | 0.43 [0.40, 0.47] | 0.44 | 3.2 : 4.3 | 3.5 : 4.4 | 0.75 : 1.23 | 0.2 : 0.1 | 0 : 0 |
| arena / rogue | 260 | 120-28-112 | 0.646 | n.s. | 0.49 [0.46, 0.52] | 0.48 | 2.9 : 2.9 | 3.2 : 3.4 | 0.87 : 0.92 | 0.3 : 0.5 | 0 : 0 |


## dm, per map

| pack / map | n | W-D-L (A) | p | better | H2H share A [95%] | Dmg share A | Score/bot A : B | Kills/bot A : B | K/D A : B | Suic A : B | Pick A : B |
|---|---|---|---|---|---|---|---|---|---|---|---|
| baseq2 / q2dm1 | 20 | 11-2-7 | 0.481 | n.s. | 0.53 [0.46, 0.59] | 0.47 | 15.7 : 15.9 | 16.2 : 16.6 | 1.06 : 0.87 | 0.7 : 0.8 | 140 : 148 |
| baseq2 / q2dm2 | 20 | 18-0-2 | 0.000 | **A** | 0.66 [0.61, 0.71] | 0.61 | 20.9 : 11.2 | 21.6 : 11.9 | 1.43 : 0.58 | 1.1 : 0.9 | 93 : 110 |
| baseq2 / q2dm3 | 20 | 13-1-6 | 0.167 | n.s. | 0.60 [0.56, 0.64] | 0.54 | 14.1 : 10.2 | 16.6 : 13.1 | 1.09 : 0.64 | 2.7 : 3.2 | 147 : 115 |
| baseq2 / q2dm4 | 20 | 3-0-17 | 0.003 | **B** | 0.45 [0.38, 0.51] | 0.47 | 6.0 : 9.7 | 9.9 : 11.0 | 0.66 : 0.96 | 3.9 : 1.6 | 100 : 109 |
| baseq2 / q2dm5 | 20 | 12-0-8 | 0.503 | n.s. | 0.60 [0.52, 0.67] | 0.50 | 12.6 : 9.8 | 14.1 : 11.2 | 1.16 : 0.69 | 1.5 : 1.4 | 141 : 115 |
| baseq2 / q2dm6 | 20 | 5-1-14 | 0.064 | n.s. | 0.41 [0.32, 0.50] | 0.42 | -1.8 : 2.8 | 6.7 : 8.7 | 0.41 : 0.66 | 8.4 : 5.9 | 73 : 114 |
| baseq2 / q2dm7 | 20 | 11-0-9 | 0.824 | n.s. | 0.51 [0.44, 0.58] | 0.47 | 11.5 : 14.1 | 15.2 : 15.2 | 0.87 : 0.85 | 3.5 : 1.4 | 89 : 98 |
| baseq2 / q2dm8 | 20 | 12-0-8 | 0.503 | n.s. | 0.58 [0.51, 0.64] | 0.51 | 16.8 : 14.6 | 16.7 : 14.6 | 1.24 : 0.80 | 0.1 : 0.2 | 170 : 140 |
| xatrix / xdm1 | 20 | 6-1-13 | 0.167 | n.s. | 0.40 [0.33, 0.47] | 0.42 | 9.7 : 13.1 | 10.1 : 13.6 | 0.77 : 1.16 | 0.4 : 0.7 | 125 : 145 |
| xatrix / xdm2 | 20 | 11-1-8 | 0.648 | n.s. | 0.54 [0.47, 0.61] | 0.35 | 15.4 : 12.7 | 16.2 : 13.7 | 1.08 : 0.81 | 1.0 : 1.1 | 138 : 140 |
| xatrix / xdm3 | 20 | 14-1-5 | 0.064 | n.s. | 0.65 [0.59, 0.72] | 0.59 | 12.2 : 8.3 | 14.8 : 8.7 | 1.18 : 0.62 | 2.6 : 0.5 | 145 : 158 |
| xatrix / xdm4 | 20 | 12-2-6 | 0.238 | n.s. | 0.56 [0.49, 0.62] | 0.47 | 10.8 : 10.1 | 11.9 : 11.0 | 1.05 : 0.80 | 1.1 : 1.1 | 160 : 174 |
| xatrix / xdm5 | 20 | 15-0-5 | 0.041 | **A** | 0.58 [0.50, 0.66] | 0.44 | 13.2 : 10.3 | 14.1 : 11.1 | 1.16 : 0.75 | 0.9 : 0.8 | 165 : 153 |
| xatrix / xdm6 | 20 | 14-2-4 | 0.031 | **A** | 0.60 [0.53, 0.67] | 0.59 | 12.8 : 9.0 | 13.8 : 9.8 | 1.18 : 0.70 | 1.1 : 0.9 | 166 : 154 |
| xatrix / xdm7 | 20 | 10-1-9 | 1.000 | n.s. | 0.53 [0.47, 0.59] | 0.47 | 11.8 : 11.7 | 12.3 : 12.5 | 1.03 : 0.87 | 0.6 : 0.9 | 166 : 160 |
| rogue / rdm1 | 20 | 16-0-4 | 0.012 | **A** | 0.60 [0.55, 0.64] | 0.55 | 15.1 : 11.2 | 15.7 : 11.4 | 1.21 : 0.74 | 0.7 : 0.5 | 196 : 226 |
| rogue / rdm2 | 20 | 14-1-5 | 0.064 | n.s. | 0.56 [0.50, 0.62] | 0.59 | 13.0 : 9.5 | 13.8 : 9.6 | 1.07 : 0.82 | 0.9 : 0.2 | 173 : 169 |
| rogue / rdm3 | 20 | 14-0-6 | 0.115 | n.s. | 0.58 [0.51, 0.66] | 0.59 | 16.1 : 11.0 | 17.1 : 11.2 | 1.17 : 0.73 | 1.1 : 0.6 | 112 : 114 |
| rogue / rdm4 | 20 | 9-0-11 | 0.824 | n.s. | 0.53 [0.46, 0.59] | 0.37 | 14.7 : 14.8 | 18.4 : 16.1 | 0.89 : 0.85 | 3.8 : 1.2 | 180 : 182 |
| rogue / rdm6 | 20 | 14-0-6 | 0.115 | n.s. | 0.52 [0.46, 0.57] | 0.36 | 9.2 : 7.9 | 9.7 : 8.1 | 0.99 : 0.91 | 0.6 : 0.2 | 221 : 173 |
| rogue / rdm7 | 20 | 5-1-14 | 0.064 | n.s. | 0.32 [0.21, 0.44] | 0.40 | 2.6 : 6.0 | 4.0 : 6.0 | 0.56 : 1.32 | 1.5 : 0.1 | 173 : 110 |
| rogue / rdm8 | 20 | 10-2-8 | 0.815 | n.s. | 0.54 [0.50, 0.59] | 0.57 | 10.4 : 9.3 | 11.3 : 10.2 | 1.03 : 0.81 | 1.0 : 1.0 | 150 : 156 |
| rogue / rdm9 | 20 | 20-0-0 | 0.000 | **A** | 0.70 [0.65, 0.74] | 0.64 | 14.5 : 5.8 | 17.2 : 7.3 | 1.23 : 0.49 | 2.7 : 1.6 | 184 : 196 |
| rogue / rdm10 | 20 | 8-3-9 | 1.000 | n.s. | 0.43 [0.27, 0.59] | 0.53 | 2.2 : 2.6 | 2.6 : 2.8 | 0.73 : 1.09 | 0.5 : 0.2 | 133 : 65 |
| rogue / rdm11 | 20 | 3-1-16 | 0.004 | **B** | 0.47 [0.34, 0.61] | 0.53 | 2.3 : 4.1 | 3.7 : 4.8 | 0.71 : 0.87 | 1.4 : 0.8 | 143 : 225 |
| rogue / rdm12 | 20 | 14-0-6 | 0.115 | n.s. | 0.55 [0.49, 0.61] | 0.66 | 10.1 : 7.5 | 10.7 : 7.9 | 1.08 : 0.80 | 0.6 : 0.5 | 140 : 144 |
| rogue / rdm13 | 20 | 6-2-12 | 0.238 | n.s. | 0.50 [0.42, 0.58] | 0.41 | 4.8 : 6.5 | 5.5 : 6.4 | 0.87 : 0.97 | 0.9 : 0.2 | 144 : 179 |
| rogue / rdm14 | 20 | 14-0-6 | 0.115 | n.s. | 0.60 [0.54, 0.66] | 0.52 | 13.6 : 10.9 | 14.5 : 11.4 | 1.18 : 0.75 | 0.9 : 0.6 | 166 : 167 |


## dmpro, per map

| pack / map | n | W-D-L (A) | p | better | H2H share A [95%] | Dmg share A | Score/bot A : B | Kills/bot A : B | K/D A : B | Suic A : B | Pick A : B |
|---|---|---|---|---|---|---|---|---|---|---|---|
| baseq2 / q2dm1 | 20 | 11-1-8 | 0.648 | n.s. | 0.53 [0.48, 0.57] | 0.47 | 15.9 : 16.8 | 16.2 : 17.5 | 1.04 : 0.86 | 0.9 : 1.4 | 139 : 152 |
| baseq2 / q2dm2 | 20 | 17-0-3 | 0.003 | **A** | 0.69 [0.63, 0.74] | 0.64 | 22.8 : 11.1 | 22.8 : 11.3 | 1.57 : 0.52 | 1.1 : 0.9 | 102 : 106 |
| baseq2 / q2dm3 | 20 | 16-1-3 | 0.004 | **A** | 0.63 [0.59, 0.68] | 0.56 | 17.0 : 10.0 | 19.1 : 13.3 | 1.17 : 0.59 | 2.8 : 3.5 | 149 : 114 |
| baseq2 / q2dm4 | 20 | 7-1-12 | 0.359 | n.s. | 0.48 [0.43, 0.52] | 0.49 | 9.3 : 11.4 | 12.1 : 12.8 | 0.77 : 0.91 | 3.0 : 1.9 | 100 : 114 |
| baseq2 / q2dm5 | 20 | 7-0-13 | 0.263 | n.s. | 0.45 [0.40, 0.51] | 0.41 | 9.8 : 11.9 | 10.4 : 13.2 | 0.83 : 0.95 | 0.9 : 1.9 | 132 : 114 |
| baseq2 / q2dm6 | 20 | 4-0-16 | 0.012 | **B** | 0.36 [0.30, 0.43] | 0.43 | -2.8 : 3.1 | 5.5 : 8.0 | 0.36 : 0.72 | 7.8 : 5.0 | 73 : 105 |
| baseq2 / q2dm7 | 20 | 5-1-14 | 0.064 | n.s. | 0.49 [0.44, 0.54] | 0.46 | 10.8 : 15.0 | 13.5 : 16.0 | 0.80 : 0.92 | 3.2 : 1.6 | 90 : 98 |
| baseq2 / q2dm8 | 20 | 14-0-6 | 0.115 | n.s. | 0.57 [0.50, 0.64] | 0.50 | 16.6 : 14.2 | 16.4 : 13.8 | 1.21 : 0.80 | 0.2 : 0.4 | 176 : 141 |
| xatrix / xdm1 | 20 | 6-1-13 | 0.167 | n.s. | 0.43 [0.37, 0.49] | 0.42 | 11.3 : 15.0 | 11.1 : 15.1 | 0.80 : 1.16 | 0.2 : 0.5 | 124 : 145 |
| xatrix / xdm2 | 20 | 12-2-6 | 0.238 | n.s. | 0.55 [0.50, 0.60] | 0.49 | 14.9 : 13.1 | 15.3 : 13.3 | 1.10 : 0.82 | 0.9 : 0.8 | 138 : 144 |
| xatrix / xdm3 | 20 | 15-0-5 | 0.041 | **A** | 0.63 [0.56, 0.71] | 0.59 | 10.5 : 7.4 | 13.1 : 7.8 | 1.05 : 0.65 | 3.0 : 0.6 | 143 : 152 |
| xatrix / xdm4 | 20 | 8-0-12 | 0.503 | n.s. | 0.47 [0.41, 0.53] | 0.46 | 9.0 : 10.2 | 9.4 : 11.1 | 0.88 : 0.93 | 0.8 : 1.2 | 160 : 179 |
| xatrix / xdm5 | 20 | 13-0-7 | 0.263 | n.s. | 0.59 [0.51, 0.66] | 0.43 | 14.2 : 10.2 | 14.3 : 10.4 | 1.23 : 0.72 | 0.6 : 0.8 | 163 : 153 |
| xatrix / xdm6 | 20 | 17-1-2 | 0.001 | **A** | 0.62 [0.56, 0.68] | 0.58 | 14.1 : 9.2 | 14.8 : 10.0 | 1.26 : 0.65 | 1.2 : 1.0 | 163 : 151 |
| xatrix / xdm7 | 20 | 8-1-11 | 0.648 | n.s. | 0.56 [0.50, 0.62] | 0.49 | 13.1 : 13.1 | 13.7 : 13.6 | 1.18 : 0.78 | 0.8 : 0.9 | 158 : 156 |
| rogue / rdm1 | 20 | 17-0-3 | 0.003 | **A** | 0.65 [0.60, 0.69] | 0.56 | 17.8 : 11.6 | 17.9 : 11.4 | 1.40 : 0.65 | 0.6 : 0.4 | 201 : 226 |
| rogue / rdm2 | 20 | 8-0-12 | 0.503 | n.s. | 0.50 [0.45, 0.56] | 0.48 | 11.9 : 12.3 | 12.4 : 12.5 | 0.93 : 0.97 | 1.0 : 0.4 | 173 : 170 |
| rogue / rdm3 | 20 | 10-0-10 | 1.000 | n.s. | 0.53 [0.47, 0.58] | 0.54 | 14.0 : 12.4 | 14.3 : 12.4 | 1.00 : 0.89 | 1.0 : 0.5 | 109 : 113 |
| rogue / rdm4 | 20 | 14-0-6 | 0.115 | n.s. | 0.58 [0.52, 0.65] | 0.43 | 18.1 : 14.2 | 19.7 : 15.1 | 1.08 : 0.74 | 2.4 : 1.3 | 173 : 172 |
| rogue / rdm6 | 20 | 3-0-17 | 0.003 | **B** | 0.39 [0.33, 0.45] | 0.52 | 7.4 : 10.1 | 8.2 : 10.2 | 0.68 : 1.31 | 1.1 : 0.2 | 228 : 171 |
| rogue / rdm7 | 20 | 3-0-17 | 0.003 | **B** | 0.33 [0.24, 0.43] | 0.43 | 3.0 : 5.4 | 4.4 : 5.5 | 0.57 : 1.39 | 1.6 : 0.1 | 173 : 106 |
| rogue / rdm8 | 20 | 12-1-7 | 0.359 | n.s. | 0.54 [0.48, 0.59] | 0.55 | 11.4 : 9.6 | 11.9 : 10.3 | 1.03 : 0.81 | 0.9 : 1.2 | 147 : 155 |
| rogue / rdm9 | 20 | 17-0-3 | 0.003 | **A** | 0.66 [0.60, 0.72] | 0.60 | 13.3 : 5.8 | 15.8 : 7.0 | 1.14 : 0.52 | 3.0 : 1.6 | 184 : 189 |
| rogue / rdm10 | 20 | 4-1-15 | 0.019 | **B** | 0.27 [0.15, 0.40] | 0.51 | 1.4 : 3.0 | 1.9 : 3.0 | 0.53 : 1.42 | 0.6 : 0.2 | 126 : 72 |
| rogue / rdm11 | 20 | 3-0-17 | 0.003 | **B** | 0.48 [0.38, 0.58] | 0.47 | 2.5 : 4.2 | 4.0 : 4.6 | 0.76 : 0.83 | 1.6 : 0.6 | 130 : 227 |
| rogue / rdm12 | 20 | 16-0-4 | 0.012 | **A** | 0.60 [0.53, 0.66] | 0.60 | 10.6 : 7.3 | 11.0 : 7.3 | 1.23 : 0.70 | 0.6 : 0.5 | 142 : 145 |
| rogue / rdm13 | 20 | 9-1-10 | 1.000 | n.s. | 0.57 [0.48, 0.67] | 0.48 | 5.7 : 6.2 | 6.4 : 6.2 | 1.08 : 0.80 | 0.8 : 0.2 | 136 : 188 |
| rogue / rdm14 | 20 | 15-0-5 | 0.041 | **A** | 0.57 [0.51, 0.61] | 0.51 | 13.6 : 11.8 | 14.1 : 12.2 | 1.08 : 0.80 | 0.9 : 1.0 | 161 : 164 |


## tdm, per map

| pack / map | n | W-D-L (A) | p | better | H2H share A [95%] | Dmg share A | Score/bot A : B | Kills/bot A : B | K/D A : B | Suic A : B | Pick A : B |
|---|---|---|---|---|---|---|---|---|---|---|---|
| baseq2 / q2dm1 | 20 | 10-1-9 | 1.000 | n.s. | 0.48 [0.42, 0.54] | 0.47 | 11.7 : 11.2 | 11.9 : 12.6 | 0.89 : 0.92 | 0.7 : 1.1 | 146 : 149 |
| baseq2 / q2dm2 | 20 | 17-0-3 | 0.003 | **A** | 0.71 [0.64, 0.77] | 0.67 | 18.2 : 6.3 | 19.0 : 7.0 | 2.24 : 0.35 | 0.9 : 0.7 | 96 : 104 |
| baseq2 / q2dm3 | 20 | 18-0-2 | 0.000 | **A** | 0.64 [0.59, 0.70] | 0.62 | 11.8 : 3.6 | 14.5 : 7.8 | 1.34 : 0.41 | 2.8 : 3.9 | 142 : 118 |
| baseq2 / q2dm4 | 20 | 7-0-13 | 0.263 | n.s. | 0.47 [0.38, 0.56] | 0.46 | 4.3 : 7.0 | 7.2 : 8.5 | 0.62 : 0.95 | 3.1 : 1.3 | 103 : 101 |
| baseq2 / q2dm5 | 20 | 6-1-13 | 0.167 | n.s. | 0.40 [0.33, 0.48] | 0.39 | 7.4 : 10.1 | 8.0 : 11.5 | 0.64 : 1.19 | 0.8 : 1.4 | 140 : 114 |
| baseq2 / q2dm6 | 20 | 7-0-13 | 0.263 | n.s. | 0.43 [0.31, 0.55] | 0.48 | -2.4 : -0.5 | 1.9 : 2.0 | 0.31 : 0.49 | 4.2 : 2.1 | 43 : 41 |
| baseq2 / q2dm7 | 20 | 4-1-15 | 0.019 | **B** | 0.42 [0.36, 0.49] | 0.42 | 6.8 : 11.0 | 9.6 : 12.7 | 0.61 : 1.09 | 2.9 : 1.7 | 88 : 92 |
| baseq2 / q2dm8 | 20 | 12-1-7 | 0.359 | n.s. | 0.53 [0.44, 0.62] | 0.49 | 12.1 : 10.0 | 11.8 : 10.1 | 1.15 : 0.82 | 0.1 : 0.3 | 181 : 133 |
| xatrix / xdm1 | 20 | 1-2-17 | 0.000 | **B** | 0.29 [0.22, 0.37] | 0.32 | 5.2 : 12.6 | 5.2 : 12.9 | 0.39 : 2.22 | 0.1 : 0.3 | 127 : 139 |
| xatrix / xdm2 | 20 | 11-0-9 | 0.824 | n.s. | 0.49 [0.42, 0.57] | 0.48 | 8.7 : 8.6 | 9.1 : 9.4 | 0.88 : 0.91 | 0.8 : 0.6 | 138 : 134 |
| xatrix / xdm3 | 20 | 14-0-6 | 0.115 | n.s. | 0.61 [0.53, 0.69] | 0.59 | 5.7 : 4.3 | 7.8 : 4.7 | 1.12 : 0.55 | 2.3 : 0.4 | 155 : 146 |
| xatrix / xdm4 | 20 | 10-0-10 | 1.000 | n.s. | 0.45 [0.37, 0.52] | 0.47 | 5.2 : 5.9 | 5.8 : 7.1 | 0.74 : 0.99 | 0.7 : 0.9 | 146 : 175 |
| xatrix / xdm5 | 20 | 12-0-8 | 0.503 | n.s. | 0.51 [0.42, 0.59] | 0.59 | 8.3 : 8.7 | 8.7 : 9.1 | 0.89 : 0.97 | 0.5 : 0.5 | 164 : 150 |
| xatrix / xdm6 | 20 | 11-0-9 | 0.824 | n.s. | 0.53 [0.45, 0.61] | 0.53 | 7.7 : 6.7 | 8.4 : 7.3 | 1.02 : 0.79 | 0.8 : 0.6 | 166 : 147 |
| xatrix / xdm7 | 20 | 3-2-15 | 0.008 | **B** | 0.42 [0.36, 0.48] | 0.44 | 7.9 : 10.2 | 8.7 : 11.2 | 0.72 : 1.11 | 0.8 : 0.9 | 162 : 150 |
| rogue / rdm1 | 20 | 14-1-5 | 0.064 | n.s. | 0.58 [0.51, 0.65] | 0.57 | 11.8 : 8.1 | 11.8 : 8.5 | 1.31 : 0.68 | 0.5 : 0.3 | 198 : 220 |
| rogue / rdm2 | 20 | 10-0-10 | 1.000 | n.s. | 0.52 [0.44, 0.60] | 0.48 | 8.1 : 8.2 | 8.9 : 8.5 | 0.95 : 0.90 | 0.4 : 0.3 | 171 : 161 |
| rogue / rdm3 | 20 | 11-0-9 | 0.824 | n.s. | 0.54 [0.47, 0.60] | 0.53 | 9.1 : 7.7 | 9.5 : 8.0 | 1.09 : 0.78 | 0.4 : 0.6 | 106 : 112 |
| rogue / rdm4 | 20 | 8-1-11 | 0.648 | n.s. | 0.51 [0.44, 0.58] | 0.41 | 9.2 : 10.6 | 12.9 : 11.5 | 0.84 : 0.81 | 3.2 : 0.9 | 183 : 179 |
| rogue / rdm6 | 20 | 4-1-15 | 0.019 | **B** | 0.43 [0.36, 0.50] | 0.48 | 4.0 : 5.9 | 4.4 : 6.0 | 0.66 : 1.31 | 0.5 : 0.1 | 223 : 141 |
| rogue / rdm7 | 20 | 5-0-15 | 0.041 | **B** | 0.28 [0.15, 0.42] | 0.34 | 0.6 : 2.5 | 1.4 : 2.6 | 0.41 : 1.70 | 0.8 : 0.1 | 151 : 68 |
| rogue / rdm8 | 20 | 13-1-6 | 0.167 | n.s. | 0.55 [0.48, 0.61] | 0.57 | 8.1 : 5.7 | 8.7 : 7.0 | 1.11 : 0.68 | 0.7 : 1.3 | 147 : 149 |
| rogue / rdm9 | 20 | 14-0-6 | 0.115 | n.s. | 0.67 [0.62, 0.72] | 0.62 | 4.8 : 3.5 | 10.2 : 5.0 | 0.95 : 0.41 | 5.3 : 1.5 | 167 : 188 |
| rogue / rdm10 | 20 | 4-2-14 | 0.031 | **B** | 0.35 [0.25, 0.44] | 0.47 | 0.2 : 1.3 | 0.7 : 1.4 | 0.35 : 1.50 | 0.6 : 0.2 | 106 : 52 |
| rogue / rdm11 | 20 | 7-5-8 | 1.000 | n.s. | 0.40 [0.20, 0.60] | 0.50 | 0.3 : 0.6 | 0.5 : 0.7 | 0.56 : 1.08 | 0.2 : 0.1 | 89 : 128 |
| rogue / rdm12 | 20 | 13-2-5 | 0.096 | n.s. | 0.57 [0.50, 0.63] | 0.64 | 6.2 : 4.5 | 6.7 : 5.1 | 1.15 : 0.68 | 0.5 : 0.4 | 137 : 134 |
| rogue / rdm13 | 20 | 5-1-14 | 0.064 | n.s. | 0.37 [0.28, 0.47] | 0.30 | 2.1 : 3.4 | 2.9 : 3.5 | 0.65 : 1.15 | 0.9 : 0.1 | 114 : 136 |
| rogue / rdm14 | 20 | 15-2-3 | 0.008 | **A** | 0.58 [0.53, 0.62] | 0.57 | 10.5 : 7.9 | 11.6 : 8.6 | 1.18 : 0.68 | 0.8 : 0.6 | 175 : 158 |


## duel, per map

| pack / map | n | W-D-L (A) | p | better | H2H share A [95%] | Dmg share A | Score/bot A : B | Kills/bot A : B | K/D A : B | Suic A : B | Pick A : B |
|---|---|---|---|---|---|---|---|---|---|---|---|
| baseq2 / q2dm1 | 20 | 10-0-10 | 1.000 | n.s. | 0.51 [0.39, 0.63] | 0.50 | 7.7 : 7.0 | 7.9 : 7.2 | 1.05 : 0.86 | 0.3 : 0.6 | 185 : 175 |
| baseq2 / q2dm2 | 20 | 16-1-3 | 0.004 | **A** | 0.67 [0.56, 0.77] | 0.61 | 13.6 : 4.5 | 12.8 : 4.8 | 2.52 : 0.37 | 0.2 : 0.4 | 142 : 123 |
| baseq2 / q2dm3 | 20 | 17-0-3 | 0.003 | **A** | 0.66 [0.57, 0.74] | 0.62 | 7.7 : 1.9 | 9.9 : 5.3 | 1.30 : 0.40 | 2.4 : 3.4 | 195 : 174 |
| baseq2 / q2dm4 | 20 | 2-0-18 | 0.000 | **B** | 0.41 [0.29, 0.53] | 0.43 | -2.8 : 3.6 | 2.5 : 4.5 | 0.26 : 1.27 | 4.8 : 1.1 | 114 : 100 |
| baseq2 / q2dm5 | 20 | 12-0-8 | 0.503 | n.s. | 0.55 [0.45, 0.64] | 0.47 | 5.5 : 3.7 | 5.9 : 5.1 | 1.03 : 0.70 | 0.7 : 1.4 | 179 : 139 |
| baseq2 / q2dm6 | 20 | 6-5-9 | 0.607 | n.s. | 0.36 [0.08, 0.69] | 0.40 | -0.9 : -1.1 | 0.2 : 0.2 | 0.26 : 0.18 | 0.7 : 1.1 | 8 : 28 |
| baseq2 / q2dm7 | 20 | 1-3-16 | 0.000 | **B** | 0.30 [0.22, 0.38] | 0.35 | 1.8 : 8.9 | 4.2 : 9.6 | 0.35 : 1.77 | 2.4 : 1.2 | 126 : 131 |
| baseq2 / q2dm8 | 20 | 7-0-13 | 0.263 | n.s. | 0.45 [0.34, 0.56] | 0.47 | 6.2 : 7.3 | 6.1 : 7.0 | 0.86 : 1.13 | 0.1 : 0.1 | 224 : 175 |
| xatrix / xdm1 | 20 | 3-0-17 | 0.003 | **B** | 0.19 [0.08, 0.31] | 0.23 | 1.8 : 8.4 | 1.9 : 8.4 | 0.23 : 4.31 | 0.2 : 0.0 | 153 : 149 |
| xatrix / xdm2 | 20 | 6-0-14 | 0.115 | n.s. | 0.34 [0.22, 0.46] | 0.39 | 4.5 : 8.8 | 4.7 : 8.9 | 0.51 : 1.80 | 0.2 : 0.2 | 195 : 141 |
| xatrix / xdm3 | 20 | 10-3-7 | 0.629 | n.s. | 0.50 [0.36, 0.63] | 0.49 | 3.4 : 2.4 | 4.2 : 2.9 | 1.12 : 0.63 | 0.8 : 0.4 | 176 : 153 |
| xatrix / xdm4 | 20 | 5-2-13 | 0.096 | n.s. | 0.34 [0.18, 0.50] | 0.43 | 1.0 : 5.2 | 1.8 : 5.3 | 0.29 : 2.72 | 0.7 : 0.2 | 161 : 209 |
| xatrix / xdm5 | 20 | 7-2-11 | 0.481 | n.s. | 0.39 [0.25, 0.53] | 0.42 | 3.8 : 5.2 | 3.9 : 5.2 | 0.73 : 1.25 | 0.1 : 0.3 | 210 : 158 |
| xatrix / xdm6 | 20 | 9-2-9 | 1.000 | n.s. | 0.45 [0.31, 0.58] | 0.44 | 3.0 : 3.1 | 3.7 : 4.1 | 0.75 : 0.82 | 0.8 : 1.3 | 192 : 145 |
| xatrix / xdm7 | 20 | 6-1-13 | 0.167 | n.s. | 0.41 [0.30, 0.52] | 0.44 | 4.5 : 5.8 | 4.7 : 6.2 | 0.72 : 1.18 | 0.3 : 0.6 | 214 : 167 |
| rogue / rdm1 | 20 | 10-2-8 | 0.815 | n.s. | 0.58 [0.45, 0.70] | 0.55 | 8.3 : 5.8 | 8.8 : 5.9 | 1.31 : 0.65 | 0.8 : 0.3 | 247 : 271 |
| rogue / rdm2 | 20 | 13-1-6 | 0.167 | n.s. | 0.56 [0.48, 0.64] | 0.60 | 6.5 : 4.7 | 6.5 : 4.7 | 1.36 : 0.71 | 0.1 : 0.1 | 187 : 167 |
| rogue / rdm3 | 20 | 12-0-8 | 0.503 | n.s. | 0.52 [0.41, 0.63] | 0.53 | 6.2 : 5.7 | 6.2 : 5.8 | 1.01 : 0.90 | 0.3 : 0.2 | 134 : 138 |
| rogue / rdm4 | 20 | 4-1-15 | 0.019 | **B** | 0.40 [0.30, 0.50] | 0.34 | 2.9 : 9.2 | 6.3 : 10.0 | 0.46 : 1.39 | 3.5 : 0.9 | 238 : 220 |
| rogue / rdm6 | 20 | 6-3-11 | 0.332 | n.s. | 0.45 [0.31, 0.60] | 0.46 | 1.7 : 3.6 | 1.9 : 3.5 | 0.53 : 1.79 | 0.2 : 0.0 | 239 : 101 |
| rogue / rdm7 | 20 | 4-4-12 | 0.077 | n.s. | 0.35 [0.14, 0.56] | 0.39 | 0.1 : 0.8 | 0.6 : 0.8 | 0.48 : 1.55 | 0.3 : 0.0 | 178 : 56 |
| rogue / rdm8 | 20 | 12-0-8 | 0.503 | n.s. | 0.52 [0.42, 0.63] | 0.48 | 4.0 : 4.2 | 4.0 : 4.8 | 0.78 : 1.00 | 0.3 : 0.8 | 143 : 143 |
| rogue / rdm9 | 20 | 8-2-10 | 0.815 | n.s. | 0.56 [0.43, 0.68] | 0.53 | 0.2 : 0.2 | 3.9 : 2.4 | 0.63 : 0.39 | 3.9 : 2.1 | 188 : 188 |
| rogue / rdm10 | 20 | 9-5-6 | 0.607 | n.s. | 0.57 [0.27, 0.86] | 0.52 | 0.2 : 0.1 | 0.4 : 0.5 | 0.53 : 0.56 | 0.2 : 0.5 | 104 : 39 |
| rogue / rdm11 | 20 | 1-11-8 | 0.039 | **B** | 0.33 [0.08, 0.62] | 0.39 | -0.5 : 0.5 | 0.2 : 0.5 | 0.29 : 1.50 | 0.2 : 0.1 | 107 : 151 |
| rogue / rdm12 | 20 | 15-1-4 | 0.019 | **A** | 0.68 [0.60, 0.77] | 0.70 | 4.9 : 2.6 | 5.0 : 2.5 | 1.85 : 0.50 | 0.2 : 0.1 | 154 : 132 |
| rogue / rdm13 | 20 | 5-1-14 | 0.064 | n.s. | 0.37 [0.23, 0.50] | 0.49 | 0.6 : 2.2 | 1.9 : 2.6 | 0.46 : 1.13 | 1.5 : 0.4 | 156 : 154 |
| rogue / rdm14 | 20 | 13-0-7 | 0.263 | n.s. | 0.58 [0.47, 0.69] | 0.58 | 6.8 : 5.4 | 7.0 : 5.4 | 1.21 : 0.74 | 0.5 : 0.2 | 198 : 196 |


## ctf, per map

| pack / map | n | W-D-L (A) | p | better | H2H share A [95%] | Dmg share A | Score/bot A : B | Kills/bot A : B | K/D A : B | Suic A : B | Pick A : B |
|---|---|---|---|---|---|---|---|---|---|---|---|
| baseq2 / q2ctf1 | 20 | 12-0-8 | 0.503 | n.s. | 0.76 [0.69, 0.83] | 0.75 | 36.9 : 21.0 | 9.1 : 2.9 | 2.21 : 0.31 | 1.2 : 0.0 | 115 : 119 |
| baseq2 / q2ctf2 | 20 | 1-0-19 | 0.000 | **B** | 0.60 [0.51, 0.68] | 0.58 | 16.2 : 65.1 | 6.5 : 4.3 | 1.47 : 0.65 | 0.1 : 0.2 | 115 : 104 |
| baseq2 / q2ctf3 | 20 | 2-0-18 | 0.000 | **B** | 0.60 [0.49, 0.70] | 0.58 | 21.1 : 72.8 | 8.7 : 5.7 | 1.17 : 0.63 | 1.7 : 0.5 | 167 : 126 |
| baseq2 / q2ctf4 | 20 | 13-0-7 | 0.263 | n.s. | 0.61 [0.50, 0.72] | 0.58 | 8.8 : 8.3 | 3.4 : 2.2 | 1.13 : 0.64 | 0.7 : 0.1 | 67 : 59 |
| baseq2 / q2ctf5 | 20 | 1-0-19 | 0.000 | **B** | 0.55 [0.45, 0.65] | 0.51 | 22.3 : 77.8 | 9.3 : 6.8 | 1.22 : 0.72 | 0.6 : 0.2 | 201 : 185 |
| xatrix / q2ctf1 | 20 | 8-0-12 | 0.503 | n.s. | 0.80 [0.72, 0.86] | 0.80 | 32.4 : 22.3 | 8.6 : 2.3 | 2.49 : 0.26 | 1.1 : 0.1 | 108 : 117 |
| xatrix / q2ctf2 | 20 | 1-0-19 | 0.000 | **B** | 0.54 [0.44, 0.64] | 0.54 | 18.0 : 69.3 | 6.6 : 4.5 | 1.41 : 0.68 | 0.1 : 0.1 | 128 : 97 |
| xatrix / q2ctf3 | 20 | 0-0-20 | 0.000 | **B** | 0.55 [0.46, 0.64] | 0.54 | 21.5 : 75.0 | 8.7 : 6.5 | 1.02 : 0.70 | 2.0 : 0.6 | 175 : 133 |
| xatrix / q2ctf4 | 20 | 11-0-9 | 0.824 | n.s. | 0.54 [0.43, 0.66] | 0.59 | 4.5 : 7.6 | 2.2 : 2.2 | 0.74 : 0.97 | 0.7 : 0.1 | 65 : 47 |
| xatrix / q2ctf5 | 20 | 1-0-19 | 0.000 | **B** | 0.53 [0.43, 0.63] | 0.60 | 18.4 : 74.7 | 7.6 : 6.2 | 1.08 : 0.80 | 0.6 : 0.2 | 199 : 177 |
| rogue / q2ctf1 | 20 | 9-0-11 | 0.824 | n.s. | 0.71 [0.61, 0.80] | 0.74 | 26.4 : 26.2 | 7.8 : 2.8 | 1.93 : 0.35 | 1.3 : 0.1 | 114 : 106 |
| rogue / q2ctf2 | 20 | 1-0-19 | 0.000 | **B** | 0.70 [0.63, 0.77] | 0.64 | 19.2 : 54.6 | 6.8 : 3.1 | 2.08 : 0.44 | 0.2 : 0.1 | 123 : 109 |
| rogue / q2ctf3 | 20 | 1-0-19 | 0.000 | **B** | 0.56 [0.48, 0.64] | 0.56 | 15.6 : 73.5 | 8.3 : 6.6 | 1.04 : 0.74 | 1.4 : 0.6 | 160 : 128 |
| rogue / q2ctf4 | 20 | 4-1-15 | 0.019 | **B** | 0.40 [0.29, 0.52] | 0.52 | 5.0 : 12.4 | 2.3 : 3.0 | 0.62 : 1.25 | 0.7 : 0.1 | 73 : 48 |
| rogue / q2ctf5 | 20 | 5-0-15 | 0.041 | **B** | 0.68 [0.60, 0.76] | 0.61 | 31.6 : 54.5 | 11.3 : 5.2 | 1.96 : 0.45 | 0.5 : 0.1 | 195 : 186 |

| pack / map | captures A : B (flag grabs A : B, returns A : B) |
|---|---|
| baseq2 / q2ctf1 | 32 : 25 (63 : 113, 61 : 17) |
| baseq2 / q2ctf2 | 6 : 91 (43 : 162, 43 : 26) |
| baseq2 / q2ctf3 | 8 : 99 (54 : 185, 56 : 30) |
| baseq2 / q2ctf4 | 5 : 8 (29 : 56, 32 : 7) |
| baseq2 / q2ctf5 | 6 : 102 (67 : 178, 60 : 45) |
| xatrix / q2ctf1 | 25 : 28 (63 : 133, 74 : 18) |
| xatrix / q2ctf2 | 10 : 97 (52 : 149, 29 : 24) |
| xatrix / q2ctf3 | 9 : 101 (53 : 190, 60 : 32) |
| xatrix / q2ctf4 | 2 : 7 (24 : 40, 15 : 8) |
| xatrix / q2ctf5 | 5 : 100 (54 : 172, 57 : 31) |
| rogue / q2ctf1 | 19 : 32 (62 : 113, 62 : 23) |
| rogue / q2ctf2 | 10 : 77 (45 : 148, 45 : 20) |
| rogue / q2ctf3 | 3 : 99 (40 : 157, 39 : 24) |
| rogue / q2ctf4 | 2 : 13 (25 : 51, 19 : 10) |
| rogue / q2ctf5 | 15 : 70 (73 : 152, 61 : 37) |


## arena, per map

| pack / map | n | W-D-L (A) | p | better | H2H share A [95%] | Dmg share A | Score/bot A : B | Kills/bot A : B | K/D A : B | Suic A : B | Pick A : B |
|---|---|---|---|---|---|---|---|---|---|---|---|
| baseq2 / q2dm1 | 20 | 7-0-13 | 0.263 | n.s. | 0.39 [0.30, 0.47] | 0.40 | 5.2 : 7.8 | 5.2 : 8.0 | 0.65 : 1.48 | 0.1 : 0.1 | 0 : 0 |
| baseq2 / q2dm2 | 20 | 15-0-5 | 0.041 | **A** | 0.61 [0.53, 0.69] | 0.57 | 7.9 : 5.0 | 8.1 : 5.2 | 1.51 : 0.62 | 0.2 : 0.2 | 0 : 0 |
| baseq2 / q2dm3 | 20 | 5-1-14 | 0.064 | n.s. | 0.44 [0.36, 0.52] | 0.45 | 2.2 : 4.3 | 5.9 : 7.3 | 0.54 : 0.82 | 3.6 : 3.0 | 0 : 0 |
| baseq2 / q2dm4 | 20 | 5-0-15 | 0.041 | **B** | 0.44 [0.37, 0.50] | 0.45 | 2.0 : 3.4 | 2.9 : 3.8 | 0.62 : 1.14 | 0.9 : 0.4 | 0 : 0 |
| baseq2 / q2dm5 | 20 | 7-1-12 | 0.359 | n.s. | 0.44 [0.37, 0.51] | 0.45 | 3.9 : 4.8 | 4.3 : 5.3 | 0.75 : 1.10 | 0.5 : 0.5 | 0 : 0 |
| baseq2 / q2dm6 | 20 | 5-6-9 | 0.424 | n.s. | 0.33 [0.18, 0.50] | 0.40 | -0.4 : -0.3 | 0.6 : 0.8 | 0.34 : 0.45 | 1.0 : 1.1 | 0 : 0 |
| baseq2 / q2dm7 | 20 | 4-1-15 | 0.019 | **B** | 0.42 [0.36, 0.49] | 0.43 | 0.8 : 4.7 | 6.0 : 8.0 | 0.45 : 0.86 | 5.2 : 3.2 | 0 : 0 |
| baseq2 / q2dm8 | 20 | 7-0-13 | 0.263 | n.s. | 0.37 [0.28, 0.46] | 0.39 | 3.7 : 6.2 | 3.7 : 6.6 | 0.56 : 1.59 | 0.0 : 0.4 | 0 : 0 |
| xatrix / xdm1 | 20 | 8-1-11 | 0.648 | n.s. | 0.43 [0.34, 0.52] | 0.43 | 3.6 : 4.8 | 3.6 : 4.8 | 0.74 : 1.32 | 0.0 : 0.1 | 0 : 0 |
| xatrix / xdm2 | 20 | 7-2-11 | 0.481 | n.s. | 0.48 [0.41, 0.54] | 0.50 | 4.7 : 5.3 | 4.8 : 5.3 | 0.88 : 1.09 | 0.0 : 0.0 | 0 : 0 |
| xatrix / xdm3 | 20 | 4-0-16 | 0.012 | **B** | 0.37 [0.28, 0.46] | 0.41 | 1.5 : 3.1 | 1.6 : 3.1 | 0.51 : 1.85 | 0.1 : 0.0 | 0 : 0 |
| xatrix / xdm4 | 20 | 4-2-14 | 0.031 | **B** | 0.33 [0.25, 0.40] | 0.37 | 1.4 : 3.0 | 2.1 : 3.4 | 0.50 : 1.37 | 0.7 : 0.4 | 0 : 0 |
| xatrix / xdm5 | 20 | 9-1-10 | 1.000 | n.s. | 0.50 [0.41, 0.60] | 0.47 | 4.1 : 4.0 | 4.2 : 4.1 | 1.00 : 0.93 | 0.1 : 0.2 | 0 : 0 |
| xatrix / xdm6 | 20 | 9-2-9 | 1.000 | n.s. | 0.50 [0.40, 0.61] | 0.49 | 2.9 : 3.3 | 3.4 : 3.4 | 0.88 : 0.99 | 0.5 : 0.1 | 0 : 0 |
| xatrix / xdm7 | 20 | 8-0-12 | 0.503 | n.s. | 0.40 [0.31, 0.49] | 0.42 | 4.4 : 6.5 | 4.5 : 6.5 | 0.68 : 1.44 | 0.1 : 0.1 | 0 : 0 |
| rogue / rdm1 | 20 | 10-0-10 | 1.000 | n.s. | 0.51 [0.43, 0.58] | 0.49 | 4.3 : 3.9 | 4.3 : 4.0 | 1.05 : 0.91 | 0.1 : 0.1 | 0 : 0 |
| rogue / rdm2 | 20 | 8-4-8 | 1.000 | n.s. | 0.51 [0.44, 0.58] | 0.49 | 3.9 : 3.4 | 3.9 : 3.4 | 1.14 : 0.88 | 0.0 : 0.0 | 0 : 0 |
| rogue / rdm3 | 20 | 12-0-8 | 0.503 | n.s. | 0.52 [0.43, 0.61] | 0.49 | 4.7 : 4.6 | 4.8 : 4.7 | 0.99 : 0.97 | 0.1 : 0.1 | 0 : 0 |
| rogue / rdm4 | 20 | 12-0-8 | 0.503 | n.s. | 0.43 [0.34, 0.53] | 0.44 | 4.5 : 2.7 | 5.2 : 6.4 | 0.74 : 0.72 | 0.6 : 3.7 | 0 : 0 |
| rogue / rdm6 | 20 | 9-0-11 | 0.824 | n.s. | 0.52 [0.43, 0.62] | 0.50 | 3.6 : 3.9 | 4.2 : 4.0 | 0.92 : 0.91 | 0.7 : 0.1 | 0 : 0 |
| rogue / rdm7 | 20 | 9-4-7 | 0.804 | n.s. | 0.56 [0.43, 0.69] | 0.51 | 1.1 : 1.2 | 1.2 : 1.3 | 0.85 : 0.94 | 0.2 : 0.1 | 0 : 0 |
| rogue / rdm8 | 20 | 9-0-11 | 0.824 | n.s. | 0.44 [0.35, 0.53] | 0.45 | 3.8 : 4.8 | 4.3 : 5.5 | 0.72 : 1.11 | 0.5 : 0.7 | 0 : 0 |
| rogue / rdm9 | 20 | 5-3-12 | 0.143 | n.s. | 0.47 [0.37, 0.57] | 0.47 | 1.1 : 1.9 | 2.1 : 2.5 | 0.59 : 0.93 | 1.1 : 0.6 | 0 : 0 |
| rogue / rdm10 | 20 | 10-7-3 | 0.092 | n.s. | 0.56 [0.42, 0.71] | 0.52 | 0.8 : 0.3 | 0.9 : 0.7 | 1.09 : 0.57 | 0.1 : 0.3 | 0 : 0 |
| rogue / rdm11 | 20 | 7-7-6 | 1.000 | n.s. | 0.38 [0.23, 0.55] | 0.42 | 0.7 : 0.6 | 0.8 : 0.9 | 0.79 : 0.79 | 0.1 : 0.4 | 0 : 0 |
| rogue / rdm12 | 20 | 10-0-10 | 1.000 | n.s. | 0.49 [0.39, 0.59] | 0.50 | 3.5 : 3.3 | 3.6 : 3.5 | 0.99 : 0.93 | 0.1 : 0.2 | 0 : 0 |
| rogue / rdm13 | 20 | 9-2-9 | 1.000 | n.s. | 0.46 [0.36, 0.55] | 0.45 | 1.8 : 1.6 | 1.8 : 1.8 | 1.00 : 0.92 | 0.0 : 0.1 | 0 : 0 |
| rogue / rdm14 | 20 | 10-1-9 | 1.000 | n.s. | 0.47 [0.38, 0.56] | 0.46 | 4.2 : 5.2 | 4.2 : 5.3 | 0.79 : 1.24 | 0.0 : 0.1 | 0 : 0 |

| pack / map | rounds won A : B |
|---|---|
| baseq2 / q2dm1 | 80 : 132 |
| baseq2 / q2dm2 | 142 : 73 |
| baseq2 / q2dm3 | 120 : 171 |
| baseq2 / q2dm4 | 46 : 69 |
| baseq2 / q2dm5 | 64 : 94 |
| baseq2 / q2dm6 | 17 : 22 |
| baseq2 / q2dm7 | 122 : 221 |
| baseq2 / q2dm8 | 56 : 107 |
| xatrix / xdm1 | 53 : 76 |
| xatrix / xdm2 | 70 : 82 |
| xatrix / xdm3 | 15 : 54 |
| xatrix / xdm4 | 32 : 68 |
| xatrix / xdm5 | 66 : 63 |
| xatrix / xdm6 | 48 : 58 |
| xatrix / xdm7 | 62 : 111 |
| rogue / rdm1 | 70 : 60 |
| rogue / rdm2 | 59 : 47 |
| rogue / rdm3 | 78 : 73 |
| rogue / rdm4 | 150 : 96 |
| rogue / rdm6 | 59 : 69 |
| rogue / rdm7 | 15 : 19 |
| rogue / rdm8 | 75 : 94 |
| rogue / rdm9 | 36 : 53 |
| rogue / rdm10 | 15 : 4 |
| rogue / rdm11 | 16 : 10 |
| rogue / rdm12 | 55 : 51 |
| rogue / rdm13 | 26 : 23 |
| rogue / rdm14 | 61 : 84 |


## Frags by weapon

Frags between and within the sides, pooled over every valid match of the ruleset; the share is of that side's frags.


**dm**

| weapon | A | A share | B | B share |
|---|---|---|---|---|
| sshotgun | 1803 | 13% | 1930 | 16% |
| railgun | 1762 | 12% | 1625 | 14% |
| rocket | 2045 | 14% | 1065 | 9% |
| hyperblaster | 1262 | 9% | 1097 | 9% |
| machinegun | 1999 | 14% | 256 | 2% |
| blaster | 1376 | 10% | 851 | 7% |
| r_splash | 1108 | 8% | 1055 | 9% |
| chaingun | 864 | 6% | 1096 | 9% |
| shotgun | 310 | 2% | 661 | 6% |
| etf_rifle | 257 | 2% | 565 | 5% |
| phalanx | 378 | 3% | 319 | 3% |
| heatbeam | 240 | 2% | 294 | 2% |
| grenade | 168 | 1% | 353 | 3% |
| tesla | 159 | 1% | 108 | 1% |
| bfg_effect | 81 | 1% | 98 | 1% |
| g_splash | 40 | 0% | 108 | 1% |
| ripper | 79 | 1% | 64 | 1% |
| bfg_blast | 57 | 0% | 84 | 1% |
| vengeance_sphere | 66 | 0% | 62 | 1% |
| defender_sphere | 26 | 0% | 44 | 0% |
| prox | 19 | 0% | 21 | 0% |
| chainfist | 24 | 0% | 14 | 0% |
| hunter_sphere | 17 | 0% | 18 | 0% |
| bfg_laser | 17 | 0% | 8 | 0% |
| dopple_vengeance | 0 | 0% | 17 | 0% |
| trap | 7 | 0% | 8 | 0% |
| telefrag | 1 | 0% | 11 | 0% |
| hg_splash | 5 | 0% | 0 | 0% |
| unknown | 0 | 0% | 2 | 0% |
| handgrenade | 2 | 0% | 0 | 0% |
| dopple_hunter | 0 | 0% | 1 | 0% |

**dmpro**

| weapon | A | A share | B | B share |
|---|---|---|---|---|
| sshotgun | 1867 | 13% | 2090 | 17% |
| railgun | 1602 | 11% | 1796 | 15% |
| rocket | 2065 | 15% | 1063 | 9% |
| blaster | 1367 | 10% | 988 | 8% |
| machinegun | 1990 | 14% | 314 | 3% |
| hyperblaster | 1172 | 8% | 1057 | 9% |
| r_splash | 1027 | 7% | 1067 | 9% |
| chaingun | 952 | 7% | 1129 | 9% |
| shotgun | 279 | 2% | 584 | 5% |
| etf_rifle | 227 | 2% | 550 | 5% |
| phalanx | 408 | 3% | 295 | 2% |
| grenade | 204 | 1% | 364 | 3% |
| heatbeam | 200 | 1% | 267 | 2% |
| tesla | 150 | 1% | 105 | 1% |
| bfg_effect | 83 | 1% | 90 | 1% |
| g_splash | 48 | 0% | 116 | 1% |
| bfg_blast | 74 | 1% | 90 | 1% |
| ripper | 79 | 1% | 55 | 0% |
| vengeance_sphere | 65 | 0% | 48 | 0% |
| defender_sphere | 36 | 0% | 42 | 0% |
| prox | 29 | 0% | 22 | 0% |
| hunter_sphere | 19 | 0% | 18 | 0% |
| chainfist | 23 | 0% | 11 | 0% |
| bfg_laser | 12 | 0% | 11 | 0% |
| dopple_vengeance | 0 | 0% | 14 | 0% |
| trap | 4 | 0% | 8 | 0% |
| telefrag | 4 | 0% | 7 | 0% |
| hg_splash | 3 | 0% | 0 | 0% |
| unknown | 1 | 0% | 1 | 0% |
| handgrenade | 1 | 0% | 0 | 0% |
| held_grenade | 1 | 0% | 0 | 0% |
| dopple_hunter | 0 | 0% | 1 | 0% |

**tdm**

| weapon | A | A share | B | B share |
|---|---|---|---|---|
| sshotgun | 1172 | 13% | 1451 | 17% |
| railgun | 1016 | 11% | 1551 | 18% |
| rocket | 1566 | 17% | 887 | 11% |
| r_splash | 875 | 10% | 825 | 10% |
| machinegun | 1376 | 15% | 154 | 2% |
| hyperblaster | 789 | 9% | 732 | 9% |
| chaingun | 657 | 7% | 688 | 8% |
| blaster | 577 | 6% | 373 | 4% |
| shotgun | 149 | 2% | 359 | 4% |
| etf_rifle | 124 | 1% | 318 | 4% |
| phalanx | 211 | 2% | 211 | 3% |
| grenade | 112 | 1% | 239 | 3% |
| heatbeam | 135 | 1% | 202 | 2% |
| bfg_effect | 70 | 1% | 80 | 1% |
| bfg_blast | 70 | 1% | 76 | 1% |
| tesla | 52 | 1% | 43 | 1% |
| g_splash | 16 | 0% | 70 | 1% |
| vengeance_sphere | 37 | 0% | 37 | 0% |
| ripper | 32 | 0% | 24 | 0% |
| defender_sphere | 15 | 0% | 31 | 0% |
| bfg_laser | 15 | 0% | 16 | 0% |
| prox | 10 | 0% | 16 | 0% |
| hunter_sphere | 17 | 0% | 7 | 0% |
| chainfist | 10 | 0% | 2 | 0% |
| trap | 5 | 0% | 3 | 0% |
| dopple_vengeance | 0 | 0% | 7 | 0% |
| telefrag | 1 | 0% | 2 | 0% |
| unknown | 1 | 0% | 0 | 0% |
| hg_splash | 1 | 0% | 0 | 0% |

**duel**

| weapon | A | A share | B | B share |
|---|---|---|---|---|
| rocket | 534 | 21% | 372 | 14% |
| sshotgun | 355 | 14% | 495 | 18% |
| railgun | 290 | 11% | 444 | 17% |
| r_splash | 278 | 11% | 348 | 13% |
| hyperblaster | 246 | 10% | 288 | 11% |
| machinegun | 414 | 16% | 13 | 0% |
| chaingun | 158 | 6% | 250 | 9% |
| etf_rifle | 28 | 1% | 125 | 5% |
| shotgun | 21 | 1% | 73 | 3% |
| phalanx | 27 | 1% | 52 | 2% |
| blaster | 60 | 2% | 17 | 1% |
| heatbeam | 22 | 1% | 48 | 2% |
| grenade | 26 | 1% | 38 | 1% |
| bfg_blast | 17 | 1% | 29 | 1% |
| bfg_effect | 10 | 0% | 24 | 1% |
| vengeance_sphere | 21 | 1% | 8 | 0% |
| tesla | 12 | 0% | 9 | 0% |
| ripper | 5 | 0% | 10 | 0% |
| defender_sphere | 2 | 0% | 11 | 0% |
| hunter_sphere | 8 | 0% | 4 | 0% |
| g_splash | 3 | 0% | 7 | 0% |
| dopple_vengeance | 0 | 0% | 9 | 0% |
| prox | 1 | 0% | 5 | 0% |
| bfg_laser | 1 | 0% | 3 | 0% |
| trap | 1 | 0% | 1 | 0% |
| chainfist | 2 | 0% | 0 | 0% |
| unknown | 0 | 0% | 1 | 0% |
| hg_splash | 0 | 0% | 1 | 0% |

**ctf**

| weapon | A | A share | B | B share |
|---|---|---|---|---|
| rocket | 1050 | 25% | 387 | 15% |
| r_splash | 698 | 16% | 432 | 17% |
| sshotgun | 490 | 11% | 485 | 19% |
| machinegun | 739 | 17% | 73 | 3% |
| hyperblaster | 442 | 10% | 321 | 12% |
| chaingun | 388 | 9% | 357 | 14% |
| railgun | 267 | 6% | 259 | 10% |
| blaster | 72 | 2% | 89 | 3% |
| grenade | 26 | 1% | 62 | 2% |
| shotgun | 7 | 0% | 69 | 3% |
| bfg_effect | 44 | 1% | 9 | 0% |
| bfg_blast | 33 | 1% | 4 | 0% |
| telefrag | 13 | 0% | 9 | 0% |
| g_splash | 2 | 0% | 15 | 1% |
| bfg_laser | 8 | 0% | 1 | 0% |
| grapple | 1 | 0% | 0 | 0% |

**arena**

| weapon | A | A share | B | B share |
|---|---|---|---|---|
| rocket | 1333 | 33% | 1267 | 26% |
| r_splash | 928 | 23% | 1205 | 25% |
| railgun | 788 | 19% | 510 | 11% |
| sshotgun | 211 | 5% | 781 | 16% |
| chaingun | 338 | 8% | 510 | 11% |
| hyperblaster | 45 | 1% | 405 | 8% |
| machinegun | 447 | 11% | 0 | 0% |
| grenade | 0 | 0% | 38 | 1% |
| shotgun | 0 | 0% | 29 | 1% |
| ripper | 0 | 0% | 9 | 0% |
| etf_rifle | 0 | 0% | 9 | 0% |
| g_splash | 0 | 0% | 7 | 0% |
| telefrag | 2 | 0% | 3 | 0% |
| heatbeam | 0 | 0% | 5 | 0% |
| phalanx | 0 | 0% | 4 | 0% |


## Within-side frags

Under dm and dmpro a bot also frags its own side; these are excluded from H2H.

| ruleset | A frags A | B frags B | A frags B | B frags A |
|---|---|---|---|---|
| dm | 4927 | 4697 | 9245 | 7138 |
| dmpro | 4754 | 4833 | 9238 | 7370 |
| tdm | 0 | 0 | 9111 | 8404 |
| duel | 0 | 0 | 2542 | 2685 |
| ctf | 0 | 0 | 4280 | 2572 |
| arena | 0 | 0 | 4092 | 4782 |

