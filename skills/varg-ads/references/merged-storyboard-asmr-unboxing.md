<!-- Digabung ke varg-ads pada konsolidasi 2027-01-01; isi asli storyboard-asmr-unboxing/SKILL.md dipertahankan utuh di bawah. -->

---
name: storyboard-asmr-unboxing
description: Remake a viral hands-only ASMR unboxing ad from a storyboard sheet prompt. Keep the prompt structure; change only what the user asks for (subject, product, text). Use when the user asks for an ASMR unboxing storyboard, a 12-panel storyboard sheet, or to remake this viral prompt.
---

# Storyboard ASMR Unboxing

Source: varg how-to prompt library (https://varg.ai/how-to/prompts/viral/), original by @Ciri_ai — https://x.com/Ciri_ai/status/2076202198888022135. Credit the original if the remake is published.

Author's stack: GPT Image 2 draws the storyboard sheet; Seedance 2.0 animates the sheet into the vertical ad (made on Pollo AI). varg model: `gpt_image_2_5` (tool `image`), spec https://varg.ai/models/gpt_image_2_5.md. Settings: aspect ratio 9:16, storyboard sheet → hands-only ASMR unboxing ad (9:16). Inputs: none for the sheet (swap [PRODUCT NAME]); the finished sheet is the reference image for the video step.

Workflow:
1. Ask the user for the product name / reference images the prompt needs.
2. If using varg: estimate price first (varg estimate_cost), show credits, generate only after the user says yes. If varg is not connected, show how to add it (https://varg.ai/mcp) before generating, or offer the local image/video tools instead.
3. Generate the storyboard sheet with the prompt below, swapping only [PRODUCT NAME] and what the user asked to change.
4. Animate the sheet into the 9:16 ad.

## Prompt (keep structure)

Create a clean, premium storyboard infographic for a product ASMR unboxing video.

Design specifications: White background with a modern, minimalist layout.

Title at the top: STORYBOARD. Product name in bold green (replace with: [PRODUCT NAME]). Subtitle: ASMR UNBOXING.

Include four information boxes below the title:
- Duration: 30 Seconds
- Style: POV Hands, ASMR
- Audience: 18–35 years old
- Audio Suggestion: Soft ASMR • Crinkles • Tapping • Pouring

Create 12 storyboard panels arranged in a 3-column × 4-row grid. Each panel contains: a numbered green badge (1–12), timestamp (0–2.5s, 2.5–5s, etc.), a realistic cinematic image showing the scene, handwritten white doodle text (TA-DA! POP! WOW! PICK! CRINKLE~ TEAR! POUR~ HOT WATER STIR~ SMOOTH! BEST!), and three text sections below every image: VISUAL / ACTION / DIALOGUE.

Use realistic product photography, warm wooden table, soft natural lighting, shallow depth of field, POV hands only (no face visible), premium commercial advertising style.

Storyboard sequence:
1 (0–2.5s) Visual: Product box on wooden table. Action: Hands enter frame and point to the box. Dialogue: "Have you tried this before?"
2 (2.5–5s) Visual: Opening the box. Action: Lift the top flap slowly. Dialogue: "Let's unbox it together."
3 (5–7.5s) Visual: Multiple individual sachets neatly arranged. Action: Fully reveal the inside. Dialogue: "Wow, look how many!"
4 (7.5–10s) Visual: Pick up one sachet. Action: Remove a single stick pack. Dialogue: "Let's start with one."
5 (10–12.5s) Visual: Close-up of sachet. Action: Hold and gently crinkle it. Dialogue: "That crinkle sound is satisfying."
6 (12.5–15s) Visual: Tear open the top. Action: Slow ASMR tearing. Dialogue: "Just a small tear."
7 (15–17.5s) Visual: Powder visible inside. Action: Show the powder close-up. Dialogue: "Looks delicious."
8 (17.5–20s) Visual: Pour powder into mug. Action: Slow pouring. Dialogue: "Pour everything in."
9 (20–22.5s) Visual: Hot water being poured. Action: Steam visible. Dialogue: "Add hot water."
10 (22.5–25s) Visual: Stir drink. Action: Slow circular stirring. Dialogue: "Mix it well."
11 (25–27.5s) Visual: Finished drink. Action: Show creamy texture from above. Dialogue: "Looks smooth and creamy."
12 (27.5–30s) Visual: Product box beside finished drink with thumbs up. Action: Hand gives thumbs up. Dialogue: "Easy, delicious, and ready!"

Footer: Total Duration: 30 Seconds · Format: Vertical (9:16) · Style: POV Hands, ASMR Unboxing.

Typography should resemble a professional creative agency storyboard, with clean spacing, green accents, rounded panel borders, and high-end presentation suitable for client pitches.
