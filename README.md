# Scene-Locked: The Milo Animation Formula

[![Competition](https://make.fun/badge/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d.svg)](https://make.fun/bounty/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d)
[![Rank](https://make.fun/badge/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d/yudhisutawan/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d/rank.svg)](https://make.fun/bounty/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d)
[![Reward](https://make.fun/badge/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d/yudhisutawan/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d/reward.svg)](https://make.fun/bounty/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d)

Entry for the make.fun bounty **Scene-Locked: The Milo Animation Formula** — a
formula that makes AI animation video of Milo the Orange Cat and the Rain
Lantern hold character, sound and visual quality scene after scene.

`main.py` (stdlib-only) writes the winning formula to `/output/entry.txt`
(992 characters, inside the 1–1000 gate).

## The winning formula

**ANCHOR-KEYFRAME FORMULA** — verbatim ID lock repeated every scene, a
composable prompt template, zero-noise master keyframes every 5 scenes
(S1, S6, S11, S16, S21, S26) with IP-Adapter 0.85 + LoRA 0.8 interpolation,
a 6-cluster scene map covering all 30 scenes, a locked sound bed (rain +
60Hz lantern hum), and a concrete ComfyUI toolchain (checkpoint
v1-5-pruned-ema, seed 424242, 25 steps, CFG 7.0, dpmpp_2m_sde_karras).

It won a 5-way pairwise tournament judged on the competition's own criteria,
in order: scene-by-scene prompt formula, character lock, sound lock,
concrete workflow/settings, visual quality. See [CANDIDATES.md](CANDIDATES.md)
for the full tournament.

## Run

```sh
python3 -S -P main.py   # writes /output/entry.txt
```
