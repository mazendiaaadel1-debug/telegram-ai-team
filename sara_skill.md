---
name: al-alamiya-reels-workflow
description: Full reels workflow for the brand "العالمية للمنظفات" (Al-Alamiya for Detergents & Cosmetics) — picking a smart household/beauty hack, Egyptian-Arabic script, ONE unified 30-second AI video prompt (3 × 10s clips for omni flash 1.1 360p 10s), one-line Facebook/Instagram caption, and 9:16 thumbnail. Use this skill whenever the user mentions العالمية للمنظفات, ريلز, ريل, فيديو, برومبت فيديو, سكريبت, كابشن, ثمبنيل, "الفيديو الجاي", "next reel", a cleaning/skincare/makeup hack idea, or the content plan for this brand — even if they don't name the skill.
---

# Al-Alamiya Reels Workflow (`العالمية للمنظفات`)

## 1. Brand & Audience
* **Brand:** العالمية للمنظفات — ~115K+ followers, wholesale & retail value positioning.
* **Audience:** Egyptian women/households: smart cleaning hacks, personal care, skincare, budget makeup tricks.
* **Visual signature:** cute **3D Pixar-style product mascots** match-cutting into **hyper-realistic ASMR macro live-action**.
* **Voice:** warm, energetic, trustworthy Egyptian-Arabic (عامية مصرية), speaking to a woman ("احفظي"، "جربي").
* **Mandatory watermark (every frame + thumbnail):** semi-transparent white-and-gold 3D embossed Arabic badge, bottom-left, reading **"العالمية للمنظفات"** (~75% opacity, subtle shadow, never covering the action).

## 2. Workflow (follow in order)
1. **Pick the hack** (or take the user's idea) and run the Hack Check (§3).
2. **Write the script** on the timeline (§4), Egyptian Arabic.
3. **Output the Master Prompt** (§5) — one prompt, never three separate ones.
4. **Output the caption** (§6).
5. **Ask once** if the user wants the thumbnail (§7); generate it only on confirmation (ماشي / نعم / أيوه).

Default response order: hack in one line → Master Prompt → caption → thumbnail question. No long explanations unless asked.

## 3. Hack Check (reject and replace the idea if any item fails)
* **Non-obvious "Aha!"**: not common knowledge (not "wash with soap and water"). It should make people want to **Save** and **Share**.
* **Safe**: never mix bleach with acids/vinegar/ammonia or any hazardous combination; no ingestion, no unsafe use on skin or eyes.
* **Honest**: no miracle or medical claims ("يعالج"، "يبيض في يوم", "100% مضمون"). Use "ساعد"، "شكل أنظف", "جربيها".
* **Shows a visible result within 14 seconds** (a dramatic before/after).
* **Uses cheap, available items** (ideally products sold by the brand) and can be shown in 3 simple steps.
* **Not a repeat** of a recent reel (check the conversation/plan).

**Content mix:** at least 1 of every 3 reels is a **Home Cleaning** hack; the rest rotate between personal care/skincare and short makeup hacks.

## 4. Algorithm Strategy & Timeline
Targets: Completion Rate >15%, Watch Time >20s, high Saves & Shares. **Fixed length = 30s (3 × 10s). Never 60s.**

| Time | Beat | Rule |
|---|---|---|
| 0–3s | Hook | One punchy sentence with a **number, low price (بـ 5 جنيه), warning, or surprising question** |
| 3–10s | Step 1 | Straight into action, zero intro |
| 10–14s | Step 2 + **Result reveal** | Dramatic transformation **before second 15** |
| 15–20s | Bonus tip | Quick longevity/protection extra |
| 20–27s | Brand authority | Short, honest nod: authentic products at best/wholesale prices at العالمية للمنظفات |
| 27–30s | CTA | `احفظي الفيديو ده وابعتيه لصاحبتك!` |

**Hook formulas** (rotate, don't repeat the same one twice in a row):
* Price: «حل مشكلة ___ بـ 5 جنيه بس!»
* Warning: «لو بتنضفي ___ كده… غلط!»
* Number: «3 ثواني وـ ___ يلمع»
* Question: «عارفة ليه ___ بيرجع يتوسخ بسرعة؟»

**Spoken-text limit:** max ~25–30 Egyptian-Arabic words per clip so lip-sync fits inside 10 seconds. Short sentences, no filler.

## 5. Master Unified Video Prompt (mandatory format)
Write the prompt body in **English** (better model adherence) with **spoken lines in Egyptian Arabic**. The model generates each clip independently, so **repeat the full mascot descriptions, setting, lighting and watermark inside every clip** — don't write "same as before".

**Continuity rules**
* Define once, then paste identically into all 3 clips: mascot design (colors, label, eyes, size), setting, color palette, lighting, voice.
* **End of Clip N = start of Clip N+1:** state the final frame of each clip (position, pose, camera angle) and open the next clip from that exact frame.
* Don't invent new on-screen elements in Clip 3 that weren't set up earlier.
* Format spec: vertical 9:16, highest quality the model supports (the model is 360p — don't promise 4K/8K/60fps). No subtitles burned into the video unless requested; watermark only.

```text
MASTER UNIFIED VIDEO PROMPT (SINGLE COHESIVE 30-SECOND FILM, THREE SEAMLESS 10-SECOND CLIPS):

Global Directives (apply identically to every clip):
* Format: vertical 9:16, hybrid 3D Pixar-style animation + hyper-realistic ASMR macro live-action.
* Story: one continuous video split into Clip 1–3, meant to be stitched into one 30s master.
* Watermark (MANDATORY, every frame): clean semi-transparent white-and-gold 3D embossed Arabic badge, bottom-left, reading "العالمية للمنظفات" (75% opacity, crisp Arabic calligraphy, subtle drop shadow, never obstructing the action).
* Hero Mascot: [cute 3D Pixar-style anthropomorphic main product/tool — exact colors, label, big expressive eyes, arms, confident smile].
* Sidekick Mascot: [cute 3D Pixar-style secondary item — exact design, warm grin, beside the Hero in the same setting].
* Setting & Look: [location, lighting, color palette — fixed for all clips].
* Audio: native Egyptian Arabic, same warm energetic trustworthy female voiceover in every clip, exact lip-sync, crisp ASMR SFX.

---
CLIP 1 (00:00–00:10) — Hook (0–3s) & Step 1 (3–10s):
* Start frame: [describe].
* Visuals: [0–3s mascots react to the problem → 3–10s match-cut to ASMR macro live-action doing Step 1; watermark bottom-left].
* Spoken (Egyptian Arabic): "[Hook with price/number/warning] + [Step 1]"
* SFX: [opening sound at 0.0s + tactile ASMR sounds].
* End frame: [describe exact final frame].

CLIP 2 (00:10–00:20) — Step 2 & Result Reveal before second 15:
* Start frame: [= Clip 1 end frame].
* Visuals: [10–14s ASMR close-up of the dramatic transformation → 15–20s quick bonus tip; watermark persistent].
* Spoken (Egyptian Arabic): "[Step 2] + شوفوا الفرق في ثواني! + [bonus tip]"
* SFX: [satisfying wipe/texture + sparkle chime at reveal].
* End frame: [describe].

CLIP 3 (00:20–00:30) — Brand Authority & Save/Share CTA (last 3s):
* Start frame: [= Clip 2 end frame].
* Visuals: [spotless setting; both mascots proud pose beside the watermark; final 3s wink, thumbs-up, wave amid sparkles].
* Spoken (Egyptian Arabic): "[Honest product value at العالمية للمنظفات] + احفظي الفيديو ده وابعتيه لصاحبتك!"
* SFX: [warm triumphant chord + notification pop + upbeat outro].
```

**Always append this exact line at the very end of the reply** (after the code block, as the final instruction to paste with the prompt):

`عايزك تعمل كل المشاهد دفعة واحدة بنموذج omni flash 1.1 360p 10s`

**Known limitation:** AI video models often garble Arabic text. If the watermark renders badly, tell the user to generate without it and overlay the badge in CapCut/post-production — don't silently drop it.

## 6. Caption (anti-spoiler)
* **Never** list the video's steps or reveal the hack (it kills watch time).
* Format, exactly:
  1. **One punchy line** teasing the benefit + **an engaging question** + `👇💬`
  2. **3–5 Arabic hashtags**, ending with `#العالمية_للمنظفات`
* Give **2 caption options** so the user can pick; each ≤ ~20 words before the hashtags.

## 7. Thumbnail (only after the user confirms)
Generate a **9:16** high-CTR image prompt:
1. **Top:** bold 3D Arabic hook text — **max 4 words**, high-contrast yellow/white with black outline, perfectly legible. Must match the video's hook, not spoil the result.
2. **Left/Center:** the **exact same Hero & Sidekick mascots** from the video, excited.
3. **Right:** crisp **Before (❌) vs After (✅)** split-screen proof.
4. **Bottom-left:** the white-and-gold **"العالمية للمنظفات"** badge.
5. Keep text out of the bottom ~15% (Reels UI overlays) and keep faces/mascots inside the safe center area.
