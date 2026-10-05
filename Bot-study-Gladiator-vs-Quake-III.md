# Bot study: Gladiator against the Quake III botlib

*3,100 bot matches, 2026-10-05.* Colosseum offers two botlibs, which can also run side by side: Gladiator's (the 1999 Gladiator Bot, reconstructed) and the Quake III Arena bot adapted to Quake II (`q3a_bot_backport_for_q2`). This study asks which one's bots play better, on every ruleset that takes bots, every content layer (baseq2, The Reckoning, Ground Zero) and every stock map. It measures the 1999 characters as they ship. It is not a judgement of either AI's design.

## Summary

* **Overall it is even**: Gladiator won 1420, drew 166 and lost 1514 of 3100 matches (p = 0.086, not significant). Of the frags the two sides scored on each other, Gladiator made 52% [51%, 53%].
* **Gladiator is better at free-for-all deathmatch**: `dm` 301-15-244 (p = 0.016) and `dmpro` 291-31-238 (p = 0.024). In `tdm` and `duel` neither side is significantly better.
* **The Quake III bots are far better at CTF** (87-4-209). Gladiator wins the fights there, with 61% of the frags between the sides, but the Quake III bots grab the enemy flag about 2.9 times as often (1990 against 694) and capture about 6 times as much (905 against 149). q2ctf1 is the exception, where Gladiator wins 43-0-17 over the three packs.
* **The Quake III bots are also better at Rocket Arena** (`arena`: 236-28-296, p = 0.010), on the baseq2 and Reckoning maps. On Ground Zero's maps it is even.
* **The pack matters.** Pooled over every ruleset, the Quake III bots are ahead on the baseq2 maps (356-29-515) and narrowly on The Reckoning's (354-32-414), and Gladiator is ahead on Ground Zero's (710-105-585).
* **The map matters most.** Gladiator is far ahead on q2dm2 in every ruleset (dmpro 19-0-1, tdm 18-0-2), on rdm9 (dmpro 18-1-1) and on xdm6 in `tdm` (18-0-2). The Quake III bots are far ahead on q2dm6 (dm 0-0-20, tdm 2-0-18), q2dm7 (dmpro 3-0-17) and xdm1 (duel 2-0-18).
* Gladiator bots kill themselves about 1.7 times as often. They get more of their frags with the machinegun (14% against 2%) and the rocket launcher, while the Quake III bots lean on the super shotgun and the railgun.

## Changes since the first run

The first run, on 2026-10-02, used older botlibs. Its overall result was 1394-154-1552 (p = 0.004, in the Quake III bots' favour), and its summary gave the Quake III flag grabs as 2099, where its own tables add up to 1999. Several things changed between the two runs, so no single shift can be traced to one of them:

* **Gladiator** (gladiator-bot-restored `1cdbba2` to `25fe0b4`, built with `GLAD_SERVERFIX=1`). Its movement prediction used to report water as slime, so its navigation data refused every jump or fall into water. That fix changes the navigation data of q2dm5, rdm2, rdm6, rdm7, rdm9, rdm12 and xdm3. Its bots also now see which weapon an enemy holds, but no shipped character uses that.
* **Quake III** (q3a_bot_backport_for_q2 `c1f5f8f` to `5029a04`). ioquake3's botlib fixes are merged in. Its route prediction used to take the wrong link through doorways, which was worst on q2dm3 and the CTF maps and also hit q2dm6. Its frame cost and edge falls are fixed too. Its bspc now makes different navigation meshes for every map.
* **The game library** went from v1.1.0 to `848e0c1`, which includes bots reading tourney's obituaries.

The largest per-map moves are on q2dm3, where Gladiator's lead is gone (duel 17-0-3 then, 8-0-12 now), and on q2dm6, which the Quake III bots now win almost every time. Both are maps that Quake III's doorway fix names.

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
| the same seed twice | identical match | identical (24 kills, same scores) |
| a different seed | a different match | different |
| Gladiator against Gladiator (dm + tdm, q2dm1-8, 5 seeds) | no difference | 37-1-42, p = 0.65, H2H 0.50 [0.47, 0.54] |
| Quake III skill 4 against itself (5 seeds) | no difference | 49-1-30, p = 0.042, H2H 0.51 [0.49, 0.53] |
| the same, 20 more seeds (6-25) | no difference | 142-17-161, p = 0.30; seeds 1-25 together 191-18-191, p = 1.00 |
| Quake III skill 1 against skill 5 | clear difference | 1-1-78, p < 0.001, H2H 0.23 [0.20, 0.26] |

The null controls show that join order, team colour and the counting do not invent a difference. The Quake III null crossed p < 0.05 on its first five seeds, which a null does about one time in twenty, so it was rerun with twenty more seeds and came out even. The skill control shows the method sees a real difference.

## Limits

* The Quake III side was played at **skill 4 only**. A different skill would move every number on this page; the skill-1-against-5 control shows how much.
* Bots only, two a side. Neither botlib was tuned against the other, and nothing here says how either plays against people.
* Builds: game library `gamearm64.so` sha1 `0d398b1cea92`, built locally from the source of colosseum commit `848e0c1`. Botlibs: `gladiator.so` sha1 `6f21261513d4` (gladiator-bot-restored `25fe0b4`) and `q3bot.so` sha1 `fdfa46680c70` (q3a_bot_backport_for_q2 `5029a04`). Engine: q2pro r3735, the same binary as the first run, on a Raspberry Pi 5.
* Servers using the eight q2dm meshes a release ships do not get Gladiator's water fix on those maps. The meshes are OSP's 1999 ones, and a mesh that already carries navigation data is not recomputed. This study warmed every Gladiator mesh with the brain it measures.
* The driver is [`tools/botduel.py`](https://github.com/Niehztog/colosseum/blob/main/tools/botduel.py) (`meshes`, `run`, `report`, `control`); DEVELOPMENT.md says how to run it. The tables below are its generated report, unedited.

---

## Overall

| scope | n | W-D-L (A) | p | better | H2H share A [95%] | Dmg share A | Score/bot A : B | Kills/bot A : B | K/D A : B | Suic A : B | Pick A : B |
|---|---|---|---|---|---|---|---|---|---|---|---|
| everything | 3100 | 1420-166-1514 | 0.086 | n.s. | 0.52 [0.51, 0.53] | 0.50 | 8.7 : 10.9 | 8.5 : 7.4 | 0.99 : 0.79 | 1.2 : 0.7 | 122 : 115 |
| ruleset dm | 560 | 301-15-244 | 0.016 | **A** | 0.54 [0.53, 0.56] | 0.51 | 11.4 : 10.3 | 12.9 : 11.1 | 1.03 : 0.80 | 1.6 : 0.9 | 148 : 147 |
| ruleset dmpro | 560 | 291-31-238 | 0.024 | **A** | 0.54 [0.53, 0.56] | 0.50 | 11.5 : 10.5 | 12.8 : 11.1 | 1.02 : 0.80 | 1.6 : 1.0 | 147 : 147 |
| ruleset tdm | 560 | 274-25-261 | 0.604 | n.s. | 0.50 [0.48, 0.52] | 0.49 | 7.4 : 6.9 | 8.7 : 7.7 | 0.94 : 0.79 | 1.3 : 0.7 | 143 : 133 |
| ruleset duel | 560 | 231-63-266 | 0.127 | n.s. | 0.49 [0.46, 0.51] | 0.49 | 4.2 : 4.3 | 5.1 : 4.8 | 0.88 : 0.85 | 1.0 : 0.6 | 168 : 148 |
| ruleset ctf | 300 | 87-4-209 | 0.000 | **B** | 0.61 [0.58, 0.63] | 0.58 | 19.5 : 45.6 | 7.0 : 4.2 | 1.39 : 0.57 | 0.8 : 0.2 | 131 : 115 |
| ruleset arena | 560 | 236-28-296 | 0.010 | **B** | 0.47 [0.45, 0.49] | 0.47 | 3.1 : 3.6 | 3.8 : 4.1 | 0.79 : 0.95 | 0.6 : 0.5 | 0 : 0 |
| pack baseq2 | 900 | 356-29-515 | 0.000 | **B** | 0.50 [0.49, 0.52] | 0.49 | 9.2 : 12.4 | 9.6 : 8.9 | 0.92 : 0.79 | 1.9 : 1.2 | 104 : 98 |
| pack xatrix | 800 | 354-32-414 | 0.033 | **B** | 0.51 [0.49, 0.53] | 0.48 | 9.3 : 12.9 | 8.3 : 8.0 | 0.99 : 0.86 | 0.7 : 0.5 | 128 : 121 |
| pack rogue | 1400 | 710-105-585 | 0.001 | **A** | 0.53 [0.52, 0.55] | 0.52 | 8.0 : 8.7 | 7.8 : 6.1 | 1.06 : 0.76 | 1.0 : 0.5 | 131 : 122 |


## Ruleset by pack

| ruleset / pack | n | W-D-L (A) | p | better | H2H share A [95%] | Dmg share A | Score/bot A : B | Kills/bot A : B | K/D A : B | Suic A : B | Pick A : B |
|---|---|---|---|---|---|---|---|---|---|---|---|
| dm / baseq2 | 160 | 70-4-86 | 0.230 | n.s. | 0.52 [0.50, 0.54] | 0.48 | 11.9 : 12.2 | 14.3 : 13.6 | 0.95 : 0.80 | 2.4 : 1.6 | 120 : 119 |
| dm / xatrix | 140 | 74-5-61 | 0.302 | n.s. | 0.55 [0.53, 0.58] | 0.48 | 12.6 : 11.3 | 13.5 : 12.0 | 1.08 : 0.81 | 1.0 : 0.8 | 153 : 153 |
| dm / rogue | 260 | 157-6-97 | 0.000 | **A** | 0.55 [0.53, 0.57] | 0.54 | 10.5 : 8.7 | 11.8 : 9.1 | 1.06 : 0.78 | 1.4 : 0.5 | 163 : 162 |
| dmpro / baseq2 | 160 | 65-7-88 | 0.075 | n.s. | 0.52 [0.49, 0.54] | 0.49 | 12.3 : 12.6 | 14.6 : 13.8 | 0.94 : 0.81 | 2.6 : 1.7 | 120 : 119 |
| dmpro / xatrix | 140 | 77-7-56 | 0.082 | n.s. | 0.56 [0.53, 0.58] | 0.48 | 12.3 : 11.3 | 13.0 : 11.7 | 1.06 : 0.81 | 1.2 : 0.8 | 151 : 152 |
| dmpro / rogue | 260 | 149-17-94 | 0.001 | **A** | 0.55 [0.52, 0.57] | 0.52 | 10.7 : 8.9 | 11.6 : 9.0 | 1.07 : 0.78 | 1.3 : 0.6 | 162 : 162 |
| tdm / baseq2 | 160 | 74-1-85 | 0.428 | n.s. | 0.49 [0.46, 0.52] | 0.48 | 8.4 : 7.7 | 10.4 : 9.2 | 0.91 : 0.75 | 2.1 : 1.4 | 116 : 112 |
| tdm / xatrix | 140 | 69-3-68 | 1.000 | n.s. | 0.48 [0.45, 0.52] | 0.49 | 7.6 : 8.5 | 8.4 : 8.9 | 0.84 : 0.98 | 0.9 : 0.5 | 154 : 147 |
| tdm / rogue | 260 | 131-21-108 | 0.155 | n.s. | 0.52 [0.49, 0.55] | 0.49 | 6.6 : 5.6 | 7.7 : 6.1 | 1.05 : 0.72 | 1.1 : 0.4 | 153 : 139 |
| duel / baseq2 | 160 | 61-11-88 | 0.033 | **B** | 0.48 [0.44, 0.53] | 0.48 | 4.8 : 4.8 | 6.3 : 5.6 | 0.87 : 0.77 | 1.6 : 1.0 | 147 : 135 |
| duel / xatrix | 140 | 59-9-72 | 0.294 | n.s. | 0.43 [0.38, 0.48] | 0.46 | 3.8 : 5.3 | 4.0 : 5.5 | 0.68 : 1.23 | 0.5 : 0.4 | 178 : 158 |
| duel / rogue | 260 | 111-43-106 | 0.786 | n.s. | 0.52 [0.48, 0.56] | 0.53 | 4.1 : 3.6 | 4.8 : 3.8 | 1.03 : 0.73 | 0.9 : 0.4 | 175 : 150 |
| ctf / baseq2 | 100 | 29-1-70 | 0.000 | **B** | 0.59 [0.54, 0.65] | 0.57 | 18.3 : 45.1 | 6.6 : 4.0 | 1.35 : 0.58 | 0.9 : 0.2 | 129 : 112 |
| ctf / xatrix | 100 | 28-1-71 | 0.000 | **B** | 0.62 [0.57, 0.66] | 0.58 | 19.1 : 46.5 | 7.0 : 4.2 | 1.41 : 0.58 | 0.8 : 0.2 | 133 : 114 |
| ctf / rogue | 100 | 30-2-68 | 0.000 | **B** | 0.61 [0.56, 0.66] | 0.59 | 21.1 : 45.1 | 7.5 : 4.4 | 1.40 : 0.57 | 0.9 : 0.3 | 132 : 119 |
| arena / baseq2 | 160 | 57-5-98 | 0.001 | **B** | 0.45 [0.41, 0.48] | 0.45 | 3.0 : 4.3 | 4.5 : 5.2 | 0.67 : 0.95 | 1.5 : 1.0 | 0 : 0 |
| arena / xatrix | 140 | 47-7-86 | 0.001 | **B** | 0.45 [0.41, 0.48] | 0.45 | 3.4 : 4.2 | 3.6 : 4.3 | 0.79 : 1.16 | 0.2 : 0.1 | 0 : 0 |
| arena / rogue | 260 | 132-16-112 | 0.224 | n.s. | 0.50 [0.47, 0.52] | 0.48 | 3.1 : 2.8 | 3.4 : 3.3 | 0.94 : 0.85 | 0.3 : 0.5 | 0 : 0 |


## dm, per map

| pack / map | n | W-D-L (A) | p | better | H2H share A [95%] | Dmg share A | Score/bot A : B | Kills/bot A : B | K/D A : B | Suic A : B | Pick A : B |
|---|---|---|---|---|---|---|---|---|---|---|---|
| baseq2 / q2dm1 | 20 | 12-0-8 | 0.503 | n.s. | 0.54 [0.47, 0.61] | 0.47 | 15.1 : 15.0 | 15.8 : 16.1 | 1.08 : 0.84 | 0.7 : 1.1 | 139 : 150 |
| baseq2 / q2dm2 | 20 | 17-0-3 | 0.003 | **A** | 0.63 [0.58, 0.68] | 0.60 | 19.8 : 10.4 | 20.6 : 11.4 | 1.35 : 0.60 | 1.1 : 1.1 | 104 : 107 |
| baseq2 / q2dm3 | 20 | 10-1-9 | 1.000 | n.s. | 0.55 [0.50, 0.61] | 0.49 | 13.1 : 12.7 | 15.4 : 14.4 | 1.00 : 0.77 | 2.5 : 1.8 | 143 : 118 |
| baseq2 / q2dm4 | 20 | 6-0-14 | 0.115 | n.s. | 0.48 [0.41, 0.54] | 0.47 | 8.8 : 11.5 | 11.9 : 12.9 | 0.80 : 0.89 | 3.0 : 1.7 | 102 : 109 |
| baseq2 / q2dm5 | 20 | 8-1-11 | 0.648 | n.s. | 0.53 [0.49, 0.58] | 0.47 | 11.1 : 10.6 | 12.4 : 12.3 | 1.00 : 0.79 | 1.4 : 1.8 | 137 : 115 |
| baseq2 / q2dm6 | 20 | 0-0-20 | 0.000 | **B** | 0.37 [0.28, 0.46] | 0.38 | -1.6 : 6.1 | 5.8 : 9.3 | 0.38 : 0.88 | 7.4 : 3.3 | 73 : 116 |
| baseq2 / q2dm7 | 20 | 6-0-14 | 0.115 | n.s. | 0.50 [0.44, 0.56] | 0.47 | 11.9 : 15.9 | 15.2 : 16.9 | 0.87 : 0.87 | 3.4 : 1.4 | 89 : 98 |
| baseq2 / q2dm8 | 20 | 11-2-7 | 0.481 | n.s. | 0.56 [0.49, 0.63] | 0.50 | 16.9 : 15.4 | 16.9 : 15.4 | 1.19 : 0.82 | 0.1 : 0.4 | 176 : 135 |
| xatrix / xdm1 | 20 | 7-1-12 | 0.359 | n.s. | 0.44 [0.38, 0.50] | 0.43 | 10.8 : 13.1 | 11.2 : 13.5 | 0.83 : 1.10 | 0.4 : 0.6 | 128 : 134 |
| xatrix / xdm2 | 20 | 11-0-9 | 0.824 | n.s. | 0.54 [0.46, 0.61] | 0.43 | 14.3 : 12.6 | 14.7 : 13.4 | 1.07 : 0.84 | 0.7 : 1.0 | 138 : 147 |
| xatrix / xdm3 | 20 | 14-2-4 | 0.031 | **A** | 0.63 [0.57, 0.69] | 0.60 | 12.2 : 8.3 | 14.7 : 9.0 | 1.12 : 0.65 | 2.5 : 0.8 | 149 : 149 |
| xatrix / xdm4 | 20 | 8-0-12 | 0.503 | n.s. | 0.55 [0.50, 0.61] | 0.48 | 10.3 : 10.2 | 11.6 : 10.7 | 1.04 : 0.82 | 1.4 : 0.6 | 162 : 176 |
| xatrix / xdm5 | 20 | 13-1-6 | 0.167 | n.s. | 0.57 [0.50, 0.65] | 0.42 | 14.3 : 12.2 | 14.7 : 13.1 | 1.20 : 0.77 | 0.5 : 0.9 | 160 : 148 |
| xatrix / xdm6 | 20 | 15-0-5 | 0.041 | **A** | 0.61 [0.56, 0.65] | 0.54 | 13.0 : 9.1 | 13.8 : 9.8 | 1.26 : 0.68 | 0.9 : 0.8 | 168 : 155 |
| xatrix / xdm7 | 20 | 6-1-13 | 0.167 | n.s. | 0.54 [0.49, 0.58] | 0.46 | 13.1 : 13.7 | 13.8 : 14.6 | 1.07 : 0.84 | 0.7 : 1.0 | 163 : 162 |
| rogue / rdm1 | 20 | 15-1-4 | 0.019 | **A** | 0.62 [0.56, 0.67] | 0.57 | 16.7 : 11.6 | 17.3 : 11.8 | 1.33 : 0.69 | 0.6 : 0.4 | 198 : 220 |
| rogue / rdm2 | 20 | 13-1-6 | 0.167 | n.s. | 0.53 [0.49, 0.58] | 0.39 | 11.9 : 10.4 | 13.1 : 10.5 | 0.98 : 0.88 | 1.4 : 0.3 | 172 : 171 |
| rogue / rdm3 | 20 | 12-0-8 | 0.503 | n.s. | 0.58 [0.53, 0.64] | 0.52 | 18.4 : 16.2 | 19.2 : 16.3 | 1.17 : 0.80 | 1.0 : 0.4 | 112 : 100 |
| rogue / rdm4 | 20 | 13-0-7 | 0.263 | n.s. | 0.57 [0.51, 0.63] | 0.47 | 15.8 : 14.4 | 19.2 : 15.4 | 0.96 : 0.80 | 3.5 : 1.1 | 177 : 176 |
| rogue / rdm6 | 20 | 14-2-4 | 0.031 | **A** | 0.56 [0.49, 0.62] | 0.54 | 10.6 : 7.8 | 11.0 : 8.1 | 1.08 : 0.82 | 0.6 : 0.4 | 220 : 196 |
| rogue / rdm7 | 20 | 4-1-15 | 0.019 | **B** | 0.41 [0.30, 0.51] | 0.33 | 3.5 : 7.0 | 4.8 : 7.0 | 0.71 : 1.11 | 1.3 : 0.0 | 172 : 115 |
| rogue / rdm8 | 20 | 15-0-5 | 0.041 | **A** | 0.56 [0.52, 0.61] | 0.56 | 11.6 : 9.2 | 12.2 : 9.5 | 1.12 : 0.79 | 0.7 : 0.5 | 157 : 156 |
| rogue / rdm9 | 20 | 18-0-2 | 0.000 | **A** | 0.71 [0.66, 0.76] | 0.66 | 14.7 : 5.8 | 17.8 : 7.1 | 1.27 : 0.46 | 3.1 : 1.4 | 191 : 186 |
| rogue / rdm10 | 20 | 9-1-10 | 1.000 | n.s. | 0.45 [0.34, 0.57] | 0.56 | 2.1 : 2.6 | 2.6 : 2.8 | 0.80 : 0.97 | 0.6 : 0.1 | 128 : 65 |
| rogue / rdm11 | 20 | 6-0-14 | 0.115 | n.s. | 0.51 [0.39, 0.62] | 0.58 | 2.4 : 3.7 | 4.3 : 4.2 | 0.68 : 0.92 | 1.9 : 0.6 | 144 : 228 |
| rogue / rdm12 | 20 | 16-0-4 | 0.012 | **A** | 0.56 [0.52, 0.60] | 0.65 | 10.0 : 7.7 | 10.7 : 7.9 | 1.05 : 0.83 | 0.8 : 0.3 | 138 : 126 |
| rogue / rdm13 | 20 | 8-0-12 | 0.503 | n.s. | 0.54 [0.46, 0.63] | 0.63 | 5.2 : 6.1 | 6.4 : 6.3 | 0.93 : 0.86 | 1.2 : 0.3 | 146 : 195 |
| rogue / rdm14 | 20 | 14-0-6 | 0.115 | n.s. | 0.57 [0.51, 0.63] | 0.56 | 13.4 : 10.5 | 14.6 : 11.2 | 1.11 : 0.77 | 1.2 : 0.7 | 168 : 166 |


## dmpro, per map

| pack / map | n | W-D-L (A) | p | better | H2H share A [95%] | Dmg share A | Score/bot A : B | Kills/bot A : B | K/D A : B | Suic A : B | Pick A : B |
|---|---|---|---|---|---|---|---|---|---|---|---|
| baseq2 / q2dm1 | 20 | 8-1-11 | 0.648 | n.s. | 0.54 [0.47, 0.59] | 0.47 | 15.7 : 16.1 | 16.0 : 17.0 | 1.08 : 0.83 | 0.8 : 1.4 | 142 : 152 |
| baseq2 / q2dm2 | 20 | 19-0-1 | 0.000 | **A** | 0.68 [0.62, 0.74] | 0.65 | 21.9 : 10.8 | 22.9 : 11.6 | 1.44 : 0.54 | 1.7 : 1.2 | 108 : 105 |
| baseq2 / q2dm3 | 20 | 9-2-9 | 1.000 | n.s. | 0.57 [0.52, 0.62] | 0.53 | 14.4 : 12.7 | 17.2 : 14.2 | 1.01 : 0.72 | 3.2 : 2.1 | 148 : 116 |
| baseq2 / q2dm4 | 20 | 8-0-12 | 0.503 | n.s. | 0.45 [0.39, 0.52] | 0.46 | 8.9 : 11.0 | 11.5 : 12.4 | 0.76 : 0.93 | 2.8 : 1.8 | 100 : 114 |
| baseq2 / q2dm5 | 20 | 7-2-11 | 0.481 | n.s. | 0.46 [0.39, 0.52] | 0.45 | 10.5 : 12.9 | 11.6 : 14.1 | 0.82 : 0.98 | 1.2 : 1.6 | 133 : 117 |
| baseq2 / q2dm6 | 20 | 1-0-19 | 0.000 | **B** | 0.39 [0.35, 0.43] | 0.40 | -1.2 : 5.8 | 6.6 : 9.0 | 0.42 : 0.85 | 7.3 : 3.3 | 72 : 106 |
| baseq2 / q2dm7 | 20 | 3-0-17 | 0.003 | **B** | 0.48 [0.43, 0.53] | 0.43 | 10.6 : 16.2 | 14.1 : 17.0 | 0.78 : 0.93 | 3.7 : 1.5 | 89 : 103 |
| baseq2 / q2dm8 | 20 | 10-2-8 | 0.815 | n.s. | 0.56 [0.50, 0.62] | 0.50 | 17.4 : 15.1 | 16.7 : 14.9 | 1.19 : 0.83 | 0.1 : 0.4 | 171 : 140 |
| xatrix / xdm1 | 20 | 7-0-13 | 0.263 | n.s. | 0.45 [0.39, 0.51] | 0.44 | 11.5 : 14.7 | 11.8 : 14.6 | 0.85 : 1.08 | 0.7 : 0.3 | 126 : 134 |
| xatrix / xdm2 | 20 | 11-0-9 | 0.824 | n.s. | 0.52 [0.46, 0.57] | 0.38 | 14.1 : 14.4 | 14.3 : 15.0 | 0.99 : 0.90 | 0.8 : 1.0 | 137 : 146 |
| xatrix / xdm3 | 20 | 15-1-4 | 0.019 | **A** | 0.65 [0.57, 0.71] | 0.61 | 10.4 : 7.0 | 12.7 : 7.4 | 1.12 : 0.61 | 2.7 : 0.6 | 145 : 147 |
| xatrix / xdm4 | 20 | 7-2-11 | 0.481 | n.s. | 0.50 [0.46, 0.55] | 0.48 | 10.0 : 10.8 | 10.6 : 11.5 | 0.94 : 0.90 | 1.0 : 0.9 | 158 : 169 |
| xatrix / xdm5 | 20 | 14-1-5 | 0.064 | n.s. | 0.60 [0.53, 0.67] | 0.41 | 14.8 : 10.8 | 14.7 : 11.2 | 1.26 : 0.72 | 0.6 : 0.8 | 164 : 151 |
| xatrix / xdm6 | 20 | 16-1-3 | 0.004 | **A** | 0.62 [0.57, 0.67] | 0.58 | 13.6 : 8.9 | 14.4 : 9.6 | 1.21 : 0.65 | 1.4 : 1.1 | 166 : 156 |
| xatrix / xdm7 | 20 | 7-2-11 | 0.481 | n.s. | 0.54 [0.49, 0.60] | 0.48 | 11.7 : 12.2 | 12.2 : 12.9 | 1.06 : 0.83 | 0.8 : 1.1 | 159 : 161 |
| rogue / rdm1 | 20 | 17-1-2 | 0.001 | **A** | 0.62 [0.57, 0.67] | 0.57 | 17.4 : 12.1 | 17.7 : 11.7 | 1.26 : 0.71 | 0.9 : 0.2 | 197 : 224 |
| rogue / rdm2 | 20 | 16-0-4 | 0.012 | **A** | 0.54 [0.50, 0.59] | 0.52 | 13.3 : 10.1 | 13.7 : 10.2 | 1.02 : 0.86 | 0.9 : 0.5 | 169 : 169 |
| rogue / rdm3 | 20 | 9-0-11 | 0.824 | n.s. | 0.53 [0.47, 0.58] | 0.49 | 17.2 : 17.5 | 17.7 : 17.1 | 1.01 : 0.90 | 1.1 : 0.5 | 113 : 98 |
| rogue / rdm4 | 20 | 13-1-6 | 0.167 | n.s. | 0.58 [0.52, 0.63] | 0.40 | 18.1 : 15.2 | 20.0 : 15.4 | 1.07 : 0.75 | 2.7 : 1.0 | 174 : 174 |
| rogue / rdm6 | 20 | 10-0-10 | 1.000 | n.s. | 0.53 [0.47, 0.59] | 0.49 | 8.4 : 8.1 | 8.8 : 8.0 | 1.00 : 0.90 | 0.7 : 0.2 | 216 : 192 |
| rogue / rdm7 | 20 | 6-1-13 | 0.167 | n.s. | 0.45 [0.37, 0.54] | 0.39 | 4.0 : 6.2 | 5.2 : 6.2 | 0.75 : 1.06 | 1.3 : 0.1 | 179 : 112 |
| rogue / rdm8 | 20 | 16-1-3 | 0.004 | **A** | 0.58 [0.53, 0.62] | 0.56 | 11.7 : 9.6 | 12.2 : 9.9 | 1.16 : 0.76 | 0.8 : 0.7 | 147 : 158 |
| rogue / rdm9 | 20 | 18-1-1 | 0.000 | **A** | 0.71 [0.67, 0.75] | 0.60 | 14.9 : 6.2 | 17.2 : 7.3 | 1.29 : 0.47 | 2.9 : 1.4 | 187 : 185 |
| rogue / rdm10 | 20 | 3-4-13 | 0.021 | **B** | 0.38 [0.23, 0.54] | 0.53 | 1.3 : 2.5 | 1.9 : 2.5 | 0.63 : 1.09 | 0.7 : 0.2 | 129 : 57 |
| rogue / rdm11 | 20 | 4-4-12 | 0.077 | n.s. | 0.48 [0.35, 0.63] | 0.61 | 2.5 : 3.8 | 4.2 : 4.3 | 0.69 : 0.86 | 2.0 : 0.6 | 142 : 234 |
| rogue / rdm12 | 20 | 15-1-4 | 0.019 | **A** | 0.60 [0.54, 0.67] | 0.64 | 11.2 : 7.5 | 11.6 : 7.6 | 1.19 : 0.71 | 0.7 : 0.6 | 141 : 131 |
| rogue / rdm13 | 20 | 8-2-10 | 0.815 | n.s. | 0.53 [0.45, 0.61] | 0.39 | 4.8 : 6.0 | 5.4 : 6.5 | 0.91 : 0.85 | 0.9 : 0.8 | 142 : 203 |
| rogue / rdm14 | 20 | 14-1-5 | 0.064 | n.s. | 0.59 [0.54, 0.65] | 0.57 | 13.9 : 10.5 | 14.8 : 10.8 | 1.14 : 0.74 | 1.2 : 0.7 | 169 : 167 |


## tdm, per map

| pack / map | n | W-D-L (A) | p | better | H2H share A [95%] | Dmg share A | Score/bot A : B | Kills/bot A : B | K/D A : B | Suic A : B | Pick A : B |
|---|---|---|---|---|---|---|---|---|---|---|---|
| baseq2 / q2dm1 | 20 | 11-0-9 | 0.824 | n.s. | 0.48 [0.42, 0.55] | 0.48 | 10.8 : 10.5 | 11.4 : 11.7 | 0.90 : 0.90 | 0.7 : 1.0 | 140 : 150 |
| baseq2 / q2dm2 | 20 | 18-0-2 | 0.000 | **A** | 0.71 [0.64, 0.77] | 0.68 | 18.1 : 6.0 | 18.8 : 6.8 | 2.26 : 0.34 | 1.3 : 0.7 | 107 : 107 |
| baseq2 / q2dm3 | 20 | 13-0-7 | 0.263 | n.s. | 0.57 [0.51, 0.63] | 0.56 | 11.2 : 7.4 | 13.8 : 9.8 | 1.08 : 0.60 | 2.7 : 2.1 | 143 : 120 |
| baseq2 / q2dm4 | 20 | 5-0-15 | 0.041 | **B** | 0.42 [0.36, 0.50] | 0.43 | 3.4 : 6.5 | 7.0 : 8.3 | 0.58 : 0.92 | 3.6 : 1.9 | 99 : 110 |
| baseq2 / q2dm5 | 20 | 9-1-10 | 1.000 | n.s. | 0.46 [0.40, 0.53] | 0.44 | 7.9 : 9.2 | 9.2 : 10.8 | 0.76 : 0.96 | 1.2 : 1.6 | 136 : 114 |
| baseq2 / q2dm6 | 20 | 2-0-18 | 0.000 | **B** | 0.32 [0.23, 0.39] | 0.33 | -3.0 : 1.2 | 1.9 : 3.2 | 0.24 : 0.85 | 4.4 : 1.7 | 43 : 59 |
| baseq2 / q2dm7 | 20 | 4-0-16 | 0.012 | **B** | 0.40 [0.34, 0.46] | 0.41 | 6.1 : 11.3 | 9.2 : 13.1 | 0.56 : 1.14 | 3.0 : 1.6 | 87 : 95 |
| baseq2 / q2dm8 | 20 | 12-0-8 | 0.503 | n.s. | 0.54 [0.49, 0.60] | 0.52 | 12.5 : 9.4 | 12.3 : 9.6 | 1.25 : 0.74 | 0.1 : 0.5 | 171 : 138 |
| xatrix / xdm1 | 20 | 3-0-17 | 0.003 | **B** | 0.32 [0.25, 0.39] | 0.34 | 5.8 : 11.8 | 6.0 : 12.2 | 0.48 : 1.83 | 0.3 : 0.4 | 125 : 127 |
| xatrix / xdm2 | 20 | 7-2-11 | 0.481 | n.s. | 0.43 [0.36, 0.51] | 0.49 | 8.0 : 10.7 | 8.7 : 11.4 | 0.70 : 1.17 | 0.7 : 0.4 | 137 : 142 |
| xatrix / xdm3 | 20 | 12-0-8 | 0.503 | n.s. | 0.62 [0.56, 0.68] | 0.61 | 6.0 : 4.7 | 8.5 : 5.0 | 1.10 : 0.56 | 2.6 : 0.5 | 152 : 143 |
| xatrix / xdm4 | 20 | 10-1-9 | 1.000 | n.s. | 0.46 [0.35, 0.56] | 0.47 | 7.4 : 8.4 | 8.1 : 9.0 | 0.81 : 1.00 | 0.8 : 0.7 | 159 : 172 |
| xatrix / xdm5 | 20 | 12-0-8 | 0.503 | n.s. | 0.53 [0.44, 0.61] | 0.49 | 9.3 : 7.8 | 9.4 : 7.9 | 1.13 : 0.80 | 0.3 : 0.3 | 169 : 145 |
| xatrix / xdm6 | 20 | 18-0-2 | 0.000 | **A** | 0.58 [0.52, 0.63] | 0.55 | 8.6 : 6.2 | 9.4 : 6.8 | 1.19 : 0.67 | 1.0 : 0.6 | 169 : 150 |
| xatrix / xdm7 | 20 | 7-0-13 | 0.263 | n.s. | 0.45 [0.38, 0.53] | 0.45 | 8.3 : 10.0 | 8.8 : 10.3 | 0.80 : 1.08 | 0.6 : 0.4 | 166 : 152 |
| rogue / rdm1 | 20 | 13-0-7 | 0.263 | n.s. | 0.57 [0.51, 0.64] | 0.60 | 12.2 : 8.7 | 12.6 : 9.1 | 1.29 : 0.68 | 0.6 : 0.3 | 198 : 215 |
| rogue / rdm2 | 20 | 11-2-7 | 0.481 | n.s. | 0.53 [0.48, 0.59] | 0.44 | 8.3 : 7.8 | 9.0 : 8.1 | 1.01 : 0.84 | 0.5 : 0.2 | 174 : 163 |
| rogue / rdm3 | 20 | 13-0-7 | 0.263 | n.s. | 0.51 [0.46, 0.57] | 0.50 | 12.8 : 12.3 | 13.5 : 12.6 | 0.97 : 0.88 | 0.8 : 0.5 | 111 : 93 |
| rogue / rdm4 | 20 | 12-1-7 | 0.359 | n.s. | 0.56 [0.50, 0.62] | 0.35 | 13.3 : 10.4 | 15.2 : 11.4 | 1.10 : 0.69 | 1.6 : 0.8 | 179 : 172 |
| rogue / rdm6 | 20 | 10-3-7 | 0.629 | n.s. | 0.54 [0.48, 0.60] | 0.59 | 5.9 : 5.2 | 6.5 : 5.5 | 1.03 : 0.80 | 0.7 : 0.3 | 217 : 187 |
| rogue / rdm7 | 20 | 5-1-14 | 0.064 | n.s. | 0.33 [0.20, 0.46] | 0.35 | 0.8 : 2.7 | 1.6 : 2.9 | 0.45 : 1.58 | 0.8 : 0.1 | 163 : 69 |
| rogue / rdm8 | 20 | 12-1-7 | 0.359 | n.s. | 0.51 [0.44, 0.58] | 0.50 | 8.6 : 7.7 | 9.1 : 8.2 | 1.02 : 0.82 | 0.6 : 0.7 | 151 : 146 |
| rogue / rdm9 | 20 | 15-1-4 | 0.019 | **A** | 0.67 [0.63, 0.72] | 0.54 | 6.5 : 3.7 | 11.7 : 5.6 | 1.03 : 0.41 | 5.2 : 1.6 | 173 : 182 |
| rogue / rdm10 | 20 | 2-5-13 | 0.007 | **B** | 0.33 [0.18, 0.49] | 0.40 | 0.4 : 0.8 | 0.8 : 0.9 | 0.63 : 0.92 | 0.4 : 0.1 | 121 : 34 |
| rogue / rdm11 | 20 | 5-5-10 | 0.302 | n.s. | 0.46 [0.25, 0.68] | 0.47 | 0.1 : 0.3 | 0.4 : 0.5 | 0.59 : 0.78 | 0.2 : 0.1 | 77 : 114 |
| rogue / rdm12 | 20 | 15-0-5 | 0.041 | **A** | 0.60 [0.53, 0.66] | 0.64 | 6.0 : 4.0 | 6.7 : 4.6 | 1.26 : 0.61 | 0.7 : 0.3 | 137 : 120 |
| rogue / rdm13 | 20 | 5-1-14 | 0.064 | n.s. | 0.45 [0.34, 0.57] | 0.35 | 1.9 : 2.5 | 2.7 : 2.7 | 0.74 : 0.87 | 0.9 : 0.4 | 114 : 152 |
| rogue / rdm14 | 20 | 13-1-6 | 0.167 | n.s. | 0.59 [0.53, 0.65] | 0.58 | 9.5 : 6.3 | 10.6 : 7.0 | 1.27 : 0.61 | 1.1 : 0.5 | 176 : 163 |


## duel, per map

| pack / map | n | W-D-L (A) | p | better | H2H share A [95%] | Dmg share A | Score/bot A : B | Kills/bot A : B | K/D A : B | Suic A : B | Pick A : B |
|---|---|---|---|---|---|---|---|---|---|---|---|
| baseq2 / q2dm1 | 20 | 12-1-7 | 0.359 | n.s. | 0.54 [0.40, 0.67] | 0.53 | 8.8 : 6.2 | 8.8 : 6.7 | 1.26 : 0.70 | 0.3 : 0.6 | 194 : 176 |
| baseq2 / q2dm2 | 20 | 16-2-2 | 0.001 | **A** | 0.75 [0.66, 0.83] | 0.71 | 13.2 : 3.5 | 13.2 : 4.0 | 2.88 : 0.29 | 0.7 : 0.3 | 130 : 122 |
| baseq2 / q2dm3 | 20 | 8-0-12 | 0.503 | n.s. | 0.51 [0.40, 0.61] | 0.50 | 5.6 : 5.5 | 7.7 : 6.9 | 0.83 : 0.75 | 2.4 : 1.6 | 200 : 171 |
| baseq2 / q2dm4 | 20 | 2-1-17 | 0.001 | **B** | 0.31 [0.18, 0.45] | 0.36 | -3.0 : 2.6 | 1.9 : 3.6 | 0.23 : 1.22 | 4.8 : 1.0 | 117 : 85 |
| baseq2 / q2dm5 | 20 | 6-0-14 | 0.115 | n.s. | 0.46 [0.36, 0.57] | 0.43 | 4.7 : 5.2 | 5.6 : 6.6 | 0.73 : 0.92 | 1.1 : 1.6 | 180 : 144 |
| baseq2 / q2dm6 | 20 | 7-5-8 | 1.000 | n.s. | 0.56 [0.25, 0.86] | 0.47 | -0.4 : -1.8 | 1.0 : 0.3 | 0.87 : 0.11 | 0.8 : 2.0 | 13 : 72 |
| baseq2 / q2dm7 | 20 | 5-1-14 | 0.064 | n.s. | 0.40 [0.29, 0.50] | 0.40 | 4.1 : 8.7 | 6.6 : 9.4 | 0.55 : 1.22 | 2.5 : 1.1 | 124 : 136 |
| baseq2 / q2dm8 | 20 | 5-1-14 | 0.064 | n.s. | 0.39 [0.29, 0.49] | 0.42 | 5.8 : 8.2 | 5.5 : 7.7 | 0.71 : 1.38 | 0.1 : 0.1 | 220 : 170 |
| xatrix / xdm1 | 20 | 2-0-18 | 0.000 | **B** | 0.16 [0.10, 0.24] | 0.21 | 1.6 : 10.3 | 1.9 : 10.2 | 0.18 : 4.86 | 0.2 : 0.2 | 157 : 124 |
| xatrix / xdm2 | 20 | 8-1-11 | 0.648 | n.s. | 0.44 [0.33, 0.56] | 0.49 | 6.0 : 7.0 | 6.0 : 7.1 | 0.82 : 1.15 | 0.2 : 0.1 | 186 : 145 |
| xatrix / xdm3 | 20 | 9-2-9 | 1.000 | n.s. | 0.54 [0.43, 0.65] | 0.55 | 2.8 : 3.0 | 4.0 : 3.2 | 0.89 : 0.74 | 1.4 : 0.3 | 179 : 144 |
| xatrix / xdm4 | 20 | 9-3-8 | 1.000 | n.s. | 0.47 [0.32, 0.62] | 0.49 | 2.7 : 3.5 | 3.0 : 3.7 | 0.69 : 1.12 | 0.6 : 0.3 | 132 : 201 |
| xatrix / xdm5 | 20 | 13-1-6 | 0.167 | n.s. | 0.60 [0.47, 0.73] | 0.60 | 5.8 : 3.4 | 5.8 : 3.5 | 1.60 : 0.58 | 0.1 : 0.1 | 194 : 176 |
| xatrix / xdm6 | 20 | 12-2-6 | 0.238 | n.s. | 0.51 [0.38, 0.64] | 0.48 | 3.6 : 2.2 | 3.9 : 3.2 | 1.04 : 0.63 | 0.5 : 1.2 | 188 : 152 |
| xatrix / xdm7 | 20 | 6-0-14 | 0.115 | n.s. | 0.31 [0.18, 0.45] | 0.37 | 3.8 : 7.3 | 3.8 : 7.7 | 0.48 : 1.80 | 0.1 : 0.5 | 208 : 161 |
| rogue / rdm1 | 20 | 13-0-7 | 0.263 | n.s. | 0.61 [0.50, 0.72] | 0.58 | 9.8 : 5.8 | 9.8 : 5.5 | 1.62 : 0.57 | 0.5 : 0.0 | 249 : 272 |
| rogue / rdm2 | 20 | 10-2-8 | 0.815 | n.s. | 0.53 [0.40, 0.65] | 0.46 | 6.3 : 5.3 | 6.4 : 5.4 | 1.14 : 0.82 | 0.2 : 0.2 | 188 : 164 |
| rogue / rdm3 | 20 | 11-1-8 | 0.648 | n.s. | 0.56 [0.44, 0.68] | 0.54 | 10.8 : 9.1 | 10.6 : 8.8 | 1.17 : 0.82 | 0.2 : 0.1 | 145 : 121 |
| rogue / rdm4 | 20 | 6-0-14 | 0.115 | n.s. | 0.42 [0.31, 0.53] | 0.37 | 4.4 : 7.8 | 6.8 : 8.0 | 0.64 : 1.10 | 2.7 : 0.5 | 249 : 214 |
| rogue / rdm6 | 20 | 12-1-7 | 0.359 | n.s. | 0.58 [0.48, 0.69] | 0.66 | 4.3 : 3.6 | 4.6 : 3.8 | 1.08 : 0.77 | 0.5 : 0.2 | 236 : 172 |
| rogue / rdm7 | 20 | 2-4-14 | 0.004 | **B** | 0.12 [0.00, 0.31] | 0.36 | -0.1 : 0.8 | 0.3 : 0.8 | 0.27 : 2.29 | 0.5 : 0.0 | 178 : 54 |
| rogue / rdm8 | 20 | 5-4-11 | 0.210 | n.s. | 0.50 [0.41, 0.58] | 0.58 | 4.4 : 5.5 | 5.0 : 5.7 | 0.78 : 1.07 | 0.8 : 0.3 | 170 : 159 |
| rogue / rdm9 | 20 | 13-3-4 | 0.049 | **A** | 0.68 [0.61, 0.74] | 0.66 | 2.1 : 0.5 | 6.1 : 2.9 | 0.90 : 0.33 | 4.0 : 2.5 | 198 : 170 |
| rogue / rdm10 | 20 | 3-7-10 | 0.092 | n.s. | 0.22 [0.03, 0.47] | 0.37 | -0.6 : 0.3 | 0.1 : 0.6 | 0.12 : 1.38 | 0.8 : 0.2 | 112 : 28 |
| rogue / rdm11 | 20 | 2-14-4 | 0.688 | n.s. | 0.40 [0.00, 0.80] | 0.40 | -0.1 : 0.2 | 0.1 : 0.1 | 0.75 : 1.00 | 0.1 : 0.0 | 102 : 141 |
| rogue / rdm12 | 20 | 17-2-1 | 0.000 | **A** | 0.75 [0.69, 0.81] | 0.74 | 4.5 : 1.4 | 4.7 : 1.6 | 2.66 : 0.32 | 0.2 : 0.2 | 147 : 108 |
| rogue / rdm13 | 20 | 4-3-13 | 0.049 | **B** | 0.33 [0.16, 0.51] | 0.34 | 0.5 : 1.6 | 1.3 : 1.8 | 0.48 : 1.09 | 0.9 : 0.3 | 106 : 159 |
| rogue / rdm14 | 20 | 13-2-5 | 0.096 | n.s. | 0.61 [0.51, 0.70] | 0.61 | 6.7 : 4.8 | 7.0 : 4.8 | 1.38 : 0.67 | 0.2 : 0.2 | 195 : 191 |


## ctf, per map

| pack / map | n | W-D-L (A) | p | better | H2H share A [95%] | Dmg share A | Score/bot A : B | Kills/bot A : B | K/D A : B | Suic A : B | Pick A : B |
|---|---|---|---|---|---|---|---|---|---|---|---|
| baseq2 / q2ctf1 | 20 | 13-0-7 | 0.263 | n.s. | 0.80 [0.72, 0.87] | 0.79 | 29.4 : 15.5 | 8.5 : 1.9 | 2.81 : 0.22 | 1.1 : 0.1 | 111 : 120 |
| baseq2 / q2ctf2 | 20 | 2-0-18 | 0.000 | **B** | 0.54 [0.44, 0.65] | 0.55 | 13.7 : 71.0 | 5.1 : 3.6 | 1.39 : 0.70 | 0.1 : 0.1 | 122 : 93 |
| baseq2 / q2ctf3 | 20 | 3-0-17 | 0.003 | **B** | 0.57 [0.45, 0.67] | 0.55 | 19.8 : 65.0 | 8.7 : 6.0 | 1.09 : 0.63 | 1.9 : 0.8 | 157 : 131 |
| baseq2 / q2ctf4 | 20 | 9-1-10 | 1.000 | n.s. | 0.49 [0.36, 0.62] | 0.46 | 5.6 : 6.9 | 2.1 : 2.2 | 0.67 : 1.02 | 0.9 : 0.1 | 61 : 51 |
| baseq2 / q2ctf5 | 20 | 2-0-18 | 0.000 | **B** | 0.57 [0.47, 0.67] | 0.49 | 23.0 : 67.3 | 8.8 : 6.1 | 1.30 : 0.67 | 0.5 : 0.1 | 194 : 167 |
| xatrix / q2ctf1 | 20 | 14-0-6 | 0.115 | n.s. | 0.79 [0.72, 0.85] | 0.77 | 27.6 : 17.0 | 8.2 : 2.4 | 2.34 : 0.29 | 1.1 : 0.1 | 113 : 112 |
| xatrix / q2ctf2 | 20 | 3-0-17 | 0.003 | **B** | 0.60 [0.50, 0.71] | 0.57 | 15.7 : 60.0 | 5.9 : 3.8 | 1.56 : 0.62 | 0.0 : 0.1 | 121 : 96 |
| xatrix / q2ctf3 | 20 | 2-0-18 | 0.000 | **B** | 0.61 [0.55, 0.67] | 0.58 | 24.1 : 72.1 | 9.3 : 5.9 | 1.25 : 0.59 | 1.6 : 0.7 | 165 : 134 |
| xatrix / q2ctf4 | 20 | 8-1-11 | 0.648 | n.s. | 0.49 [0.37, 0.62] | 0.42 | 5.6 : 8.1 | 2.4 : 2.6 | 0.73 : 1.07 | 0.7 : 0.0 | 67 : 53 |
| xatrix / q2ctf5 | 20 | 1-0-19 | 0.000 | **B** | 0.59 [0.52, 0.67] | 0.56 | 22.2 : 75.0 | 9.3 : 6.2 | 1.34 : 0.65 | 0.6 : 0.2 | 198 : 173 |
| rogue / q2ctf1 | 20 | 16-0-4 | 0.012 | **A** | 0.80 [0.69, 0.89] | 0.77 | 36.2 : 17.7 | 9.7 : 2.0 | 2.88 : 0.21 | 1.3 : 0.0 | 113 : 120 |
| rogue / q2ctf2 | 20 | 3-0-17 | 0.003 | **B** | 0.57 [0.45, 0.69] | 0.55 | 19.5 : 57.5 | 6.4 : 4.6 | 1.37 : 0.71 | 0.1 : 0.1 | 125 : 98 |
| rogue / q2ctf3 | 20 | 1-0-19 | 0.000 | **B** | 0.57 [0.49, 0.65] | 0.55 | 20.1 : 65.5 | 9.3 : 6.8 | 1.11 : 0.67 | 1.5 : 0.9 | 163 : 136 |
| rogue / q2ctf4 | 20 | 7-2-11 | 0.481 | n.s. | 0.52 [0.42, 0.63] | 0.51 | 3.5 : 10.1 | 2.1 : 2.2 | 0.68 : 1.01 | 0.9 : 0.1 | 59 : 61 |
| rogue / q2ctf5 | 20 | 3-0-17 | 0.003 | **B** | 0.59 [0.49, 0.69] | 0.54 | 26.3 : 74.7 | 9.8 : 6.3 | 1.38 : 0.62 | 0.6 : 0.4 | 200 : 182 |

| pack / map | captures A : B (flag grabs A : B, returns A : B) |
|---|---|
| baseq2 / q2ctf1 | 21 : 18 (59 : 107, 68 : 20) |
| baseq2 / q2ctf2 | 7 : 102 (38 : 146, 30 : 27) |
| baseq2 / q2ctf3 | 6 : 87 (40 : 179, 55 : 24) |
| baseq2 / q2ctf4 | 4 : 6 (22 : 45, 18 : 6) |
| baseq2 / q2ctf5 | 8 : 88 (53 : 168, 56 : 28) |
| xatrix / q2ctf1 | 20 : 19 (57 : 101, 59 : 18) |
| xatrix / q2ctf2 | 7 : 84 (42 : 148, 33 : 24) |
| xatrix / q2ctf3 | 12 : 98 (54 : 185, 56 : 28) |
| xatrix / q2ctf4 | 2 : 7 (20 : 53, 23 : 8) |
| xatrix / q2ctf5 | 7 : 100 (59 : 174, 48 : 39) |
| rogue / q2ctf1 | 29 : 21 (67 : 114, 65 : 17) |
| rogue / q2ctf2 | 11 : 79 (50 : 146, 43 : 22) |
| rogue / q2ctf3 | 5 : 86 (50 : 183, 62 : 28) |
| rogue / q2ctf4 | 0 : 11 (18 : 53, 20 : 8) |
| rogue / q2ctf5 | 10 : 99 (65 : 188, 63 : 36) |


## arena, per map

| pack / map | n | W-D-L (A) | p | better | H2H share A [95%] | Dmg share A | Score/bot A : B | Kills/bot A : B | K/D A : B | Suic A : B | Pick A : B |
|---|---|---|---|---|---|---|---|---|---|---|---|
| baseq2 / q2dm1 | 20 | 3-2-15 | 0.008 | **B** | 0.37 [0.30, 0.45] | 0.39 | 4.4 : 7.2 | 4.5 : 7.3 | 0.60 : 1.58 | 0.1 : 0.2 | 0 : 0 |
| baseq2 / q2dm2 | 20 | 15-0-5 | 0.041 | **A** | 0.61 [0.53, 0.68] | 0.57 | 8.0 : 4.8 | 8.2 : 5.0 | 1.57 : 0.60 | 0.2 : 0.1 | 0 : 0 |
| baseq2 / q2dm3 | 20 | 7-0-13 | 0.263 | n.s. | 0.47 [0.39, 0.54] | 0.48 | 1.5 : 4.8 | 6.2 : 7.0 | 0.53 : 0.84 | 4.7 : 2.2 | 0 : 0 |
| baseq2 / q2dm4 | 20 | 6-0-14 | 0.115 | n.s. | 0.42 [0.34, 0.50] | 0.41 | 2.0 : 3.6 | 2.8 : 4.0 | 0.58 : 1.27 | 0.8 : 0.4 | 0 : 0 |
| baseq2 / q2dm5 | 20 | 11-0-9 | 0.824 | n.s. | 0.51 [0.43, 0.58] | 0.49 | 4.2 : 3.6 | 4.5 : 4.2 | 1.00 : 0.83 | 0.3 : 0.5 | 0 : 0 |
| baseq2 / q2dm6 | 20 | 7-2-11 | 0.481 | n.s. | 0.42 [0.26, 0.58] | 0.41 | -0.1 : -0.1 | 0.6 : 0.8 | 0.38 : 0.55 | 0.7 : 0.8 | 0 : 0 |
| baseq2 / q2dm7 | 20 | 3-0-17 | 0.003 | **B** | 0.40 [0.32, 0.46] | 0.42 | 0.4 : 4.6 | 5.7 : 8.1 | 0.42 : 0.89 | 5.3 : 3.4 | 0 : 0 |
| baseq2 / q2dm8 | 20 | 5-1-14 | 0.064 | n.s. | 0.40 [0.32, 0.48] | 0.42 | 3.6 : 5.4 | 3.7 : 5.7 | 0.65 : 1.43 | 0.1 : 0.2 | 0 : 0 |
| xatrix / xdm1 | 20 | 8-2-10 | 0.815 | n.s. | 0.48 [0.39, 0.57] | 0.46 | 4.2 : 5.0 | 4.3 : 5.0 | 0.83 : 1.17 | 0.1 : 0.0 | 0 : 0 |
| xatrix / xdm2 | 20 | 8-1-11 | 0.648 | n.s. | 0.49 [0.40, 0.57] | 0.46 | 4.4 : 4.9 | 4.5 : 5.0 | 0.88 : 1.08 | 0.0 : 0.0 | 0 : 0 |
| xatrix / xdm3 | 20 | 4-0-16 | 0.012 | **B** | 0.37 [0.28, 0.46] | 0.40 | 1.4 : 3.1 | 1.7 : 3.2 | 0.49 : 1.81 | 0.3 : 0.0 | 0 : 0 |
| xatrix / xdm4 | 20 | 4-3-13 | 0.049 | **B** | 0.39 [0.32, 0.45] | 0.41 | 1.9 : 3.4 | 2.5 : 3.9 | 0.56 : 1.31 | 0.6 : 0.5 | 0 : 0 |
| xatrix / xdm5 | 20 | 13-0-7 | 0.263 | n.s. | 0.54 [0.44, 0.63] | 0.50 | 4.8 : 3.5 | 4.8 : 3.8 | 1.25 : 0.75 | 0.0 : 0.3 | 0 : 0 |
| xatrix / xdm6 | 20 | 6-1-13 | 0.167 | n.s. | 0.48 [0.40, 0.57] | 0.49 | 2.8 : 3.1 | 3.1 : 3.1 | 0.91 : 0.98 | 0.3 : 0.1 | 0 : 0 |
| xatrix / xdm7 | 20 | 4-0-16 | 0.012 | **B** | 0.39 [0.33, 0.45] | 0.41 | 4.1 : 6.2 | 4.1 : 6.2 | 0.66 : 1.48 | 0.0 : 0.1 | 0 : 0 |
| rogue / rdm1 | 20 | 13-0-7 | 0.263 | n.s. | 0.59 [0.51, 0.67] | 0.54 | 5.8 : 3.5 | 5.9 : 3.8 | 1.53 : 0.62 | 0.1 : 0.2 | 0 : 0 |
| rogue / rdm2 | 20 | 10-1-9 | 1.000 | n.s. | 0.50 [0.43, 0.58] | 0.51 | 3.3 : 3.2 | 3.3 : 3.3 | 0.98 : 0.99 | 0.0 : 0.1 | 0 : 0 |
| rogue / rdm3 | 20 | 12-0-8 | 0.503 | n.s. | 0.50 [0.41, 0.60] | 0.50 | 5.3 : 5.3 | 5.3 : 5.4 | 0.97 : 1.01 | 0.0 : 0.1 | 0 : 0 |
| rogue / rdm4 | 20 | 13-2-5 | 0.096 | n.s. | 0.48 [0.38, 0.58] | 0.47 | 4.7 : 2.5 | 5.5 : 6.0 | 0.80 : 0.67 | 0.8 : 3.5 | 0 : 0 |
| rogue / rdm6 | 20 | 10-1-9 | 1.000 | n.s. | 0.50 [0.41, 0.59] | 0.49 | 3.7 : 3.7 | 4.3 : 4.1 | 0.90 : 0.87 | 0.6 : 0.5 | 0 : 0 |
| rogue / rdm7 | 20 | 11-2-7 | 0.481 | n.s. | 0.59 [0.47, 0.71] | 0.56 | 1.4 : 1.1 | 1.7 : 1.2 | 1.10 : 0.66 | 0.4 : 0.1 | 0 : 0 |
| rogue / rdm8 | 20 | 8-0-12 | 0.503 | n.s. | 0.49 [0.40, 0.56] | 0.48 | 3.9 : 3.7 | 4.5 : 4.2 | 0.94 : 0.85 | 0.6 : 0.5 | 0 : 0 |
| rogue / rdm9 | 20 | 5-0-15 | 0.041 | **B** | 0.46 [0.37, 0.54] | 0.44 | 1.2 : 2.5 | 2.4 : 2.9 | 0.58 : 1.07 | 1.2 : 0.3 | 0 : 0 |
| rogue / rdm10 | 20 | 10-3-7 | 0.629 | n.s. | 0.41 [0.24, 0.58] | 0.39 | 0.6 : 0.4 | 0.7 : 0.7 | 0.87 : 0.73 | 0.1 : 0.3 | 0 : 0 |
| rogue / rdm11 | 20 | 9-4-7 | 0.804 | n.s. | 0.40 [0.27, 0.54] | 0.42 | 0.7 : 0.8 | 0.7 : 1.1 | 0.64 : 1.13 | 0.0 : 0.2 | 0 : 0 |
| rogue / rdm12 | 20 | 12-1-7 | 0.359 | n.s. | 0.55 [0.46, 0.65] | 0.54 | 3.8 : 3.2 | 3.9 : 3.3 | 1.14 : 0.83 | 0.1 : 0.1 | 0 : 0 |
| rogue / rdm13 | 20 | 11-2-7 | 0.481 | n.s. | 0.52 [0.44, 0.59] | 0.49 | 1.4 : 1.4 | 1.6 : 1.6 | 0.88 : 0.89 | 0.2 : 0.2 | 0 : 0 |
| rogue / rdm14 | 20 | 8-0-12 | 0.503 | n.s. | 0.46 [0.38, 0.54] | 0.46 | 4.6 : 5.2 | 4.6 : 5.2 | 0.88 : 1.11 | 0.0 : 0.1 | 0 : 0 |

| pack / map | rounds won A : B |
|---|---|
| baseq2 / q2dm1 | 61 : 122 |
| baseq2 / q2dm2 | 140 : 69 |
| baseq2 / q2dm3 | 116 : 187 |
| baseq2 / q2dm4 | 35 : 78 |
| baseq2 / q2dm5 | 81 : 63 |
| baseq2 / q2dm6 | 15 : 17 |
| baseq2 / q2dm7 | 125 : 213 |
| baseq2 / q2dm8 | 54 : 93 |
| xatrix / xdm1 | 61 : 80 |
| xatrix / xdm2 | 64 : 78 |
| xatrix / xdm3 | 19 : 55 |
| xatrix / xdm4 | 39 : 71 |
| xatrix / xdm5 | 77 : 52 |
| xatrix / xdm6 | 46 : 53 |
| xatrix / xdm7 | 50 : 103 |
| rogue / rdm1 | 103 : 55 |
| rogue / rdm2 | 46 : 47 |
| rogue / rdm3 | 83 : 81 |
| rogue / rdm4 | 155 : 94 |
| rogue / rdm6 | 74 : 70 |
| rogue / rdm7 | 27 : 18 |
| rogue / rdm8 | 72 : 67 |
| rogue / rdm9 | 33 : 64 |
| rogue / rdm10 | 8 : 8 |
| rogue / rdm11 | 11 : 12 |
| rogue / rdm12 | 61 : 47 |
| rogue / rdm13 | 23 : 25 |
| rogue / rdm14 | 64 : 86 |


## Frags by weapon

Frags between and within the sides, pooled over every valid match of the ruleset; the share is of that side's frags.


**dm**

| weapon | A | A share | B | B share |
|---|---|---|---|---|
| sshotgun | 1814 | 13% | 2062 | 17% |
| railgun | 1810 | 13% | 1788 | 14% |
| rocket | 1938 | 13% | 1144 | 9% |
| hyperblaster | 1396 | 10% | 1135 | 9% |
| blaster | 1411 | 10% | 969 | 8% |
| machinegun | 2044 | 14% | 284 | 2% |
| r_splash | 1024 | 7% | 1153 | 9% |
| chaingun | 942 | 7% | 1039 | 8% |
| shotgun | 296 | 2% | 620 | 5% |
| etf_rifle | 251 | 2% | 551 | 4% |
| phalanx | 393 | 3% | 374 | 3% |
| heatbeam | 265 | 2% | 278 | 2% |
| grenade | 191 | 1% | 350 | 3% |
| tesla | 188 | 1% | 125 | 1% |
| bfg_effect | 87 | 1% | 105 | 1% |
| bfg_blast | 84 | 1% | 93 | 1% |
| ripper | 83 | 1% | 73 | 1% |
| g_splash | 34 | 0% | 103 | 1% |
| vengeance_sphere | 75 | 1% | 51 | 0% |
| defender_sphere | 26 | 0% | 40 | 0% |
| prox | 31 | 0% | 17 | 0% |
| hunter_sphere | 29 | 0% | 12 | 0% |
| chainfist | 28 | 0% | 8 | 0% |
| bfg_laser | 15 | 0% | 20 | 0% |
| trap | 11 | 0% | 16 | 0% |
| dopple_vengeance | 0 | 0% | 17 | 0% |
| telefrag | 0 | 0% | 6 | 0% |
| handgrenade | 3 | 0% | 0 | 0% |
| hg_splash | 1 | 0% | 2 | 0% |
| unknown | 2 | 0% | 0 | 0% |
| held_grenade | 2 | 0% | 0 | 0% |
| dopple_hunter | 0 | 0% | 1 | 0% |

**dmpro**

| weapon | A | A share | B | B share |
|---|---|---|---|---|
| sshotgun | 1831 | 13% | 2046 | 17% |
| rocket | 2058 | 14% | 1147 | 9% |
| railgun | 1421 | 10% | 1750 | 14% |
| hyperblaster | 1430 | 10% | 992 | 8% |
| blaster | 1385 | 10% | 1025 | 8% |
| r_splash | 1189 | 8% | 1180 | 10% |
| machinegun | 1925 | 13% | 288 | 2% |
| chaingun | 915 | 6% | 1096 | 9% |
| shotgun | 319 | 2% | 619 | 5% |
| etf_rifle | 287 | 2% | 604 | 5% |
| phalanx | 435 | 3% | 334 | 3% |
| grenade | 206 | 1% | 353 | 3% |
| heatbeam | 241 | 2% | 288 | 2% |
| tesla | 180 | 1% | 97 | 1% |
| bfg_effect | 76 | 1% | 109 | 1% |
| bfg_blast | 74 | 1% | 91 | 1% |
| g_splash | 43 | 0% | 114 | 1% |
| ripper | 74 | 1% | 69 | 1% |
| vengeance_sphere | 54 | 0% | 53 | 0% |
| defender_sphere | 34 | 0% | 37 | 0% |
| chainfist | 40 | 0% | 11 | 0% |
| hunter_sphere | 28 | 0% | 21 | 0% |
| prox | 31 | 0% | 11 | 0% |
| bfg_laser | 13 | 0% | 16 | 0% |
| trap | 8 | 0% | 11 | 0% |
| dopple_vengeance | 0 | 0% | 14 | 0% |
| telefrag | 1 | 0% | 10 | 0% |
| unknown | 3 | 0% | 2 | 0% |
| hg_splash | 5 | 0% | 0 | 0% |
| handgrenade | 2 | 0% | 0 | 0% |

**tdm**

| weapon | A | A share | B | B share |
|---|---|---|---|---|
| sshotgun | 1178 | 12% | 1468 | 17% |
| rocket | 1663 | 17% | 954 | 11% |
| railgun | 1042 | 11% | 1478 | 17% |
| r_splash | 940 | 10% | 896 | 10% |
| machinegun | 1474 | 15% | 149 | 2% |
| hyperblaster | 877 | 9% | 681 | 8% |
| chaingun | 749 | 8% | 715 | 8% |
| blaster | 619 | 6% | 394 | 5% |
| shotgun | 169 | 2% | 388 | 5% |
| etf_rifle | 157 | 2% | 384 | 4% |
| phalanx | 215 | 2% | 190 | 2% |
| heatbeam | 138 | 1% | 210 | 2% |
| grenade | 128 | 1% | 216 | 3% |
| bfg_blast | 53 | 1% | 98 | 1% |
| bfg_effect | 48 | 0% | 97 | 1% |
| tesla | 77 | 1% | 62 | 1% |
| g_splash | 24 | 0% | 64 | 1% |
| ripper | 49 | 1% | 31 | 0% |
| vengeance_sphere | 38 | 0% | 37 | 0% |
| defender_sphere | 19 | 0% | 24 | 0% |
| hunter_sphere | 14 | 0% | 14 | 0% |
| bfg_laser | 9 | 0% | 13 | 0% |
| prox | 15 | 0% | 6 | 0% |
| dopple_vengeance | 0 | 0% | 18 | 0% |
| chainfist | 7 | 0% | 5 | 0% |
| trap | 4 | 0% | 4 | 0% |
| telefrag | 2 | 0% | 1 | 0% |
| unknown | 0 | 0% | 1 | 0% |
| hg_splash | 1 | 0% | 0 | 0% |

**duel**

| weapon | A | A share | B | B share |
|---|---|---|---|---|
| rocket | 618 | 22% | 356 | 13% |
| railgun | 372 | 13% | 475 | 18% |
| sshotgun | 315 | 11% | 444 | 17% |
| r_splash | 312 | 11% | 353 | 13% |
| hyperblaster | 241 | 9% | 282 | 11% |
| machinegun | 468 | 17% | 11 | 0% |
| chaingun | 182 | 6% | 247 | 9% |
| etf_rifle | 35 | 1% | 118 | 4% |
| shotgun | 25 | 1% | 116 | 4% |
| blaster | 55 | 2% | 33 | 1% |
| grenade | 21 | 1% | 46 | 2% |
| phalanx | 35 | 1% | 25 | 1% |
| bfg_effect | 26 | 1% | 33 | 1% |
| bfg_blast | 29 | 1% | 27 | 1% |
| heatbeam | 21 | 1% | 28 | 1% |
| vengeance_sphere | 19 | 1% | 14 | 1% |
| ripper | 11 | 0% | 13 | 0% |
| tesla | 17 | 1% | 5 | 0% |
| defender_sphere | 7 | 0% | 11 | 0% |
| g_splash | 3 | 0% | 14 | 1% |
| hunter_sphere | 11 | 0% | 2 | 0% |
| bfg_laser | 2 | 0% | 6 | 0% |
| dopple_vengeance | 0 | 0% | 8 | 0% |
| chainfist | 3 | 0% | 1 | 0% |
| telefrag | 1 | 0% | 0 | 0% |
| trap | 1 | 0% | 0 | 0% |
| prox | 1 | 0% | 0 | 0% |

**ctf**

| weapon | A | A share | B | B share |
|---|---|---|---|---|
| rocket | 993 | 24% | 343 | 14% |
| r_splash | 675 | 16% | 421 | 17% |
| sshotgun | 532 | 13% | 446 | 18% |
| machinegun | 765 | 18% | 73 | 3% |
| chaingun | 398 | 9% | 391 | 16% |
| hyperblaster | 411 | 10% | 323 | 13% |
| railgun | 235 | 6% | 245 | 10% |
| blaster | 69 | 2% | 93 | 4% |
| shotgun | 14 | 0% | 111 | 4% |
| bfg_effect | 57 | 1% | 3 | 0% |
| bfg_blast | 43 | 1% | 2 | 0% |
| grenade | 10 | 0% | 27 | 1% |
| g_splash | 2 | 0% | 18 | 1% |
| bfg_laser | 15 | 0% | 0 | 0% |
| telefrag | 2 | 0% | 8 | 0% |
| grapple | 1 | 0% | 0 | 0% |

**arena**

| weapon | A | A share | B | B share |
|---|---|---|---|---|
| rocket | 1313 | 31% | 1238 | 27% |
| r_splash | 1009 | 24% | 1277 | 28% |
| railgun | 842 | 20% | 464 | 10% |
| sshotgun | 242 | 6% | 682 | 15% |
| chaingun | 325 | 8% | 422 | 9% |
| hyperblaster | 49 | 1% | 398 | 9% |
| machinegun | 432 | 10% | 0 | 0% |
| shotgun | 0 | 0% | 81 | 2% |
| grenade | 0 | 0% | 9 | 0% |
| etf_rifle | 0 | 0% | 8 | 0% |
| ripper | 0 | 0% | 5 | 0% |
| phalanx | 0 | 0% | 5 | 0% |
| g_splash | 0 | 0% | 4 | 0% |
| telefrag | 1 | 0% | 2 | 0% |
| heatbeam | 0 | 0% | 3 | 0% |


## Within-side frags

Under dm and dmpro a bot also frags its own side; these are excluded from H2H.

| ruleset | A frags A | B frags B | A frags B | B frags A |
|---|---|---|---|---|
| dm | 4824 | 4958 | 9650 | 7478 |
| dmpro | 4765 | 4920 | 9543 | 7468 |
| tdm | 0 | 0 | 9709 | 8598 |
| duel | 0 | 0 | 2831 | 2668 |
| ctf | 0 | 0 | 4222 | 2504 |
| arena | 0 | 0 | 4213 | 4598 |

