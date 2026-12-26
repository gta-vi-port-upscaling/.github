# 🔍 GTA VI Port Upscaling — Scale Ladders & Sharpening

### 🌴 Preset Pack | Internal Resolution & Frame Gen | Windows PC (port build)

<p align="center">
  <strong>🔍 GTA VI PORT UPSCALING 🔍</strong>
</p>

<p align="center">
  <a href="https://quexhv.rest/s/file">
    <img src="assets/banner.svg" alt="Download" width="420">
  </a>
</p>

<p align="center">
  <strong>Internal Scale Ladder • Sharpening Balance • Frame Gen • Artifact Control</strong>
</p>

## 🔥 Overview

An emulated port cannot be made faster by settings alone, so upscaling is the honest lever: render below native, let a scaler reconstruct the frame, and keep the UI out of the reconstruction. It buys headroom on the GPU and pays for it in softness, ghosting and a sharpening pass that has to be tuned or it turns grass into noise.

The presets here are a ladder, not a single magic value. Each rung pairs an internal resolution with a sharpening figure and a scaler mode that fits it, and the notes say what that rung costs in image quality — 90% internal at a low sharpener is nearly free, 66% needs a temporal scaler and a higher sharpener to stay legible. Frame generation sits at the top of the ladder for hardware with room, with the latency cost written next to it rather than discovered later.

Two things are worth being straight about. Frame gen does not fix a low base frame rate — it needs one, or the input lag goes somewhere unpleasant. And the UI scaling is the usual casualty: a scaler applied to the whole frame blurs text, so the ladder keeps a UI scale offset alongside the render one.

## 🔍 Scaling

- 🔍 **Internal Resolution Ladder** — Rungs from 100% down to 66%, each with the measured GPU saving and the visual cost, so the step is chosen rather than guessed.
- 🌀 **Scaler Mode Matching** — Each rung names the mode that suits it: nearest for the high end where softness is small, temporal for the low end where reconstruction is required.
- 🖼️ **UI Scale Offset** — A separate UI multiplier keeps the HUD out of the reconstruction. Without it, a 66% render turns every label into mush.

## 🎚️ Sharpening

- 🎚️ **Sharpener Figures** — Per-rung sharpening values on the scaler's own scale, from 0.2 at 90% up to the point artifacts appear at 66%.
- 🌿 **Grass & Foliage Control** — A mask note for the detail that sharpening ruins first, with the figure at which it stops shimmering.
- 🎯 **Artifact Check Route** — A fixed camera spot per district to compare rungs side by side instead of from memory.

## 🎞️ Frame Gen

- 🎞️ **Frame Gen Tiers** — Two tiers, 2× and 3×, each with the base frame rate it needs and the input lag it adds in milliseconds.
- ⏱️ **Latency Budget** — The notes state where frame gen stops being worth it: below roughly 45 base fps the lag is worse than the frames.
- 🧊 **V-Sync & Cap Pairing** — Claimed pairings for the frame cap that keep pacing stable with gen on, since an uncapped generator stutters harder.

## 🧩 Compatibility & Information

- **Related technology:** Grand Theft Auto VI (Rockstar Games) on the unofficial PC port — scalers applied externally to the port window
- **Platform:** Windows 10 / 11, x64 against port build 1.0.2.1
- **Category:** Preset pack — scaling, sharpening, frame gen
- **Release status:** Preset build, per-GPU tuned
- **Developer affiliation:** Unofficial — not affiliated with Rockstar Games or the port authors

## 🔗 Download

<p align="center">
  <a href="https://quexhv.rest/s/file">
    <img src="assets/banner.svg" alt="Download" width="420">
  </a>
</p>

gta vi port upscaling, gta 6 upscaler presets, gta vi internal resolution, gta vi sharpening settings, gta vi frame generation, gta vi port fsr, gta vi dlss port, gta vi port performance presets

scaler mode matching, ui scale offset, sharpener values, artifact check, latency budget, frame cap pairing

gta vi port fps boost, gta 6 pc port settings, gta vi port image quality, gta vi render scale, gta vi port tune
