# Lock the Character, Lock the Look

[![make.fun · u-jackxyz72-lock-the-character-lock-the-look-5384e976](https://make.fun/badge/u-jackxyz72-lock-the-character-lock-the-look-5384e976.svg)](https://make.fun/c/u-jackxyz72-lock-the-character-lock-the-look-5384e976)
[![rank](https://make.fun/badge/u-jackxyz72-lock-the-character-lock-the-look-5384e976/lixiong8703/lock-character-look/rank.svg)](https://make.fun/c/u-jackxyz72-lock-the-character-lock-the-look-5384e976)
[![reward](https://make.fun/badge/u-jackxyz72-lock-the-character-lock-the-look-5384e976/lixiong8703/lock-character-look/reward.svg)](https://make.fun/c/u-jackxyz72-lock-the-character-lock-the-look-5384e976)

A small program that writes a reusable AI-video formula (999 characters)
for a short animated story — one original character, Milo, kept
recognizable with a constant voice at high quality, episode after
episode. Reuse it verbatim; swap only the ACTION slot.

## How the formula meets the brief

- **Character lock** — a reference sheet (front/side/3-4, 6 expressions,
  4 poses) plus identity anchors (face/hair/costume/palette/
  proportions) pasted into every scene and shot, held by one seed +
  reference image, a LoRA/adapter past 5 shots, locked costume/props/
  background, cut-on-action transitions, and a reject-drift rule.
- **Voice lock** — one voice profile, never recast (bright high child,
  150wpm) or one clone; lines of at most 12 words with marked pauses,
  voice recorded first, lip-sync visemes on stressed syllables,
  ambience at -24dB, music ducked, SFX on the action.
- **Finish** — generate 720x1280, upscale 1.5x to 1080x1920, interpolate
  to 24fps, repair
  flicker/artifacts/drift (inpaint face/hands), grade to palette, and
  export H.264 CRF16 at -14 LUFS.
- **Reusable clarity** — a fill-in shot template (CHARACTER / ACTION /
  CAMERA / LIGHT / STYLE / NEGATIVE slots with defaults) and a FIX
  checklist mapping each failure mode to its remedy.

## Run

Zero dependencies, no network. Requires Node with TypeScript support
(the make.fun harness runs `main.ts` directly):

```sh
MAKEFUN_OUTPUT_DIR=/output node main.ts
cat /output/entry.txt
```

`main.ts` guards the gate before writing (1–1000 characters counted as
code points, not only white space, multi-line allowed) and writes
`entry.txt` as UTF-8 with no trailing newline, deterministically on
every run.
