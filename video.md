# Video model prompt templates

Structured prompt templates for 9 video models. Each entry lists the field order the model responds to, the assembler template, a negative prompt, and worked examples.

Every template is also available as a browser-based builder with no signup: https://kitforgepro.com/

---

## Pika Prompt Generator

- Model: `Pika 2.2`
- Updated: 2026-11-18
- Builder: https://kitforgepro.com/pika-prompt-generator/

**Template**

```text
{subject}, {setting}. {action}. {camera}, {look}, {aspect}.
```

**Negative prompt**

```text
warping, morphing faces, flickering, extra limbs, sudden cut
```

**Fields**

- `subject` (required)
- `action` (optional)
- `camera` (optional) — one of: slow dolly in, handheld follow, static locked-off shot, slow pan left, orbit around subject, crane up
- `setting` (optional)
- `look` (optional) — one of: cinematic 35mm, documentary handheld, anime, 3D animation, vintage 16mm
- `aspect` (optional) — one of: 16:9, 9:16, 1:1

**Examples**

_Cold platform_

```text
A woman in a red coat on a snowy train platform at night. She turns to look over her shoulder as the wind lifts her hair. Slow dolly in, cinematic 35mm, 16:9.
```

_Product motion_

```text
A glass bottle of amber serum on wet stone. Water droplets run down the label as light sweeps across. Orbit around subject, cinematic 35mm, 9:16.
```

**What changed in this version**

- Pika handles one camera move per clip well; two moves in one prompt usually cancel out.
- Physical interaction (water, cloth, smoke, hair) is the strongest motion cue — describe it explicitly.
- Long prompts drift; keep the action to a single beat.

---

## Veo Prompt Generator

- Model: `Veo 3`
- Updated: 2026-11-15
- Builder: https://kitforgepro.com/veo-prompt-generator/

**Template**

```text
Subject: {subject}. Action: {action}. Camera: {camera}. Lighting: {lighting}. Look: {look}. Aspect: {aspect}.
```

**Negative prompt**

```text
morphing, warped faces, text artifacts, frame flicker
```

**Fields**

- `subject` (required)
- `action` (optional)
- `camera` (optional) — one of: slow push in, locked-off wide, handheld tracking, crane up, whip pan, low angle tilt up
- `lighting` (optional) — one of: warm dusk, practical lights, cold blue night, harsh noon, soft overcast, single bare bulb
- `look` (optional)
- `aspect` (optional) — one of: 16:9, 9:16, 1:1

**Examples**

_Street food_

```text
Subject: a street food vendor at dusk. Action: flips a sizzling pan and steam rolls toward the lens. Camera: slow push in. Lighting: warm dusk, practical lights. Look: 35mm, shallow depth of field, slight grain. Aspect: 16:9.
```

_Interior light change_

```text
Subject: an empty reading room with tall arched windows. Action: dust drifts through a shaft of light. Camera: static, wide. Lighting: late afternoon sun cutting across the floor. Look: 50mm, natural colours, fine grain. Aspect: 16:9.
```

**What changed in this version**

- Veo follows explicit camera language (dolly, crane, whip pan) more literally than earlier versions.
- Audio cues in the prompt can influence pacing; mention ambient sound if timing matters.
- Very fast action in the first second often gets clipped — lead with a beat of stillness.

---

## Sora 2 Prompt Generator

- Model: `Sora 2`
- Updated: 2026-12-06
- Builder: https://kitforgepro.com/sora-2-prompt-generator/

**Template**

```text
One continuous shot, {duration}. {subject}, {setting}. {lighting}. Camera: {camera}. Audio: {audio}. No cuts, no text overlays.
```

**Negative prompt**

```text
cuts, scene changes, on-screen text, warped faces, extra limbs, flickering, sudden lighting jumps
```

**Fields**

- `subject` (required)
- `setting` (optional)
- `camera` (optional) — one of: slow push in, handheld follow, static tripod shot, slow orbit around subject, low angle tracking shot, pull back to reveal
- `lighting` (optional) — one of: overcast dusk with practical lights, hard afternoon sun, neon signage at night, soft window light, fog with headlights
- `duration` (optional) — one of: 4 seconds, 5 seconds, 8 seconds, 10 seconds
- `audio` (optional) — one of: ambient street sound only, ambient plus one clear sound effect, quiet room tone, no audio

**Examples**

_Street beat_

```text
One continuous shot, 5 seconds. A woman in a raincoat steps off a tram and opens an umbrella in a wet cobblestone street at dusk. Overcast dusk with practical lights. Camera: handheld follow. Audio: ambient street sound only. No cuts, no text overlays.
```

_Product reveal_

```text
One continuous shot, 4 seconds. A matte black watch sits on wet slate as water drips onto the case. Single hard key light from the left. Camera: slow push in. Audio: quiet room tone. No cuts.
```

**What changed in this version**

- Sora 2 keeps physical continuity across a shot far better than earlier versions, so fewer hedging words are needed.
- Camera direction written as a plain instruction (slow push in, handheld follow) is followed more reliably than cinematic jargon.
- Audio behaves better when you describe it separately from the picture: room tone, one distinct sound, no music unless asked.

---

## Veo 3 Prompt Generator

- Model: `Veo 3`
- Updated: 2026-12-06
- Builder: https://kitforgepro.com/veo-3-prompt-generator/

**Template**

```text
{subject}, {setting}. Camera: {camera}. Dialogue: {dialogue}. Audio bed: {sound}. Natural sound only, no music score.
```

**Negative prompt**

```text
background music, subtitles, on-screen text, lip sync drift, extra people, warped hands
```

**Fields**

- `subject` (required)
- `setting` (optional)
- `camera` (optional) — one of: slow dolly in, static medium shot, over-the-shoulder follow, top-down overhead, handheld close-up
- `dialogue` (optional)
- `sound` (optional) — one of: espresso machine, cups, low chatter, rain on a window, traffic and distant horns, quiet room tone, wind and fabric
- `aspect` (optional) — one of: 16:9, 9:16, 1:1

**Examples**

_Cafe moment_

```text
A barista slides a cup across a steel counter in a small third-wave coffee bar, morning. Camera: slow dolly in. Dialogue: Barista: ready in a second. Audio bed: espresso machine, cups, low chatter. Natural sound only, no music score.
```

_Quiet product_

```text
A glass bottle turns slowly on a wet stone surface. Camera: static medium shot. Audio bed: quiet room tone with a single water drip. Natural sound only.
```

**What changed in this version**

- Audio is generated together with the video, so an unspecified soundtrack means the model invents one.
- One line of dialogue per shot works; two speakers in four seconds usually fails.
- Describing the sound source (a kettle, a train, rain on metal) produces cleaner audio than naming a mood.

---

## Runway Prompt Generator

- Model: `Runway Gen-4`
- Updated: 2026-12-05
- Builder: https://kitforgepro.com/runway-prompt-generator/

**Template**

```text
{subject}, {motion}. Camera: {camera}. Lighting: {lighting}. {duration} clip, photorealistic, no cuts.
```

**Negative prompt**

```text
cuts, camera shake, morphing objects, warped geometry, text overlays, flicker
```

**Fields**

- `subject` (required)
- `motion` (optional) — one of: fabric lifts and settles slowly, subject walks toward camera, liquid pours and pools, object rotates in place, smoke drifts across frame, crowd moves past the subject
- `camera` (optional) — one of: locked off, no movement, slow lateral slide, gentle handheld, crane up, dolly in
- `lighting` (optional) — one of: soft window light, hard sun and shadow, tungsten interior, overcast exterior, backlit haze
- `duration` (optional) — one of: 4 seconds, 5 seconds, 8 seconds, 10 seconds

**Examples**

_Interior detail_

```text
a linen curtain by an open window, fabric lifts and settles slowly. Camera: locked off, no movement. Lighting: soft window light. 5 seconds clip, photorealistic, no cuts.
```

_Product spin_

```text
a brushed steel kettle on a concrete surface, object rotates in place. Camera: dolly in. Lighting: hard sun and shadow. 4 seconds clip, photorealistic.
```

**What changed in this version**

- Gen-4 holds character and object consistency better with a reference image, so the text prompt can stay short.
- Motion verbs are the strongest control: drifts, rotates, settles, unfolds.
- Asking for a still camera is respected more than it used to be, which helps product shots.

---

## Kling Prompt Generator

- Model: `Kling 3.0`
- Updated: 2026-12-05
- Builder: https://kitforgepro.com/kling-prompt-generator/

**Template**

```text
{subject},, {setting}. Motion: {amplitude}. Camera: {camera}. {duration}, cinematic, consistent anatomy.
```

**Negative prompt**

```text
extra limbs, melted faces, duplicated bodies, flicker, sudden cuts, text overlays
```

**Fields**

- `subject` (required)
- `amplitude` (optional) — one of: subtle, almost still, moderate, controlled, large, energetic, explosive movement
- `camera` (optional) — one of: slow orbit, static wide, tracking follow, low angle push in, handheld close
- `setting` (optional)
- `duration` (optional) — one of: 5 seconds, 10 seconds

**Examples**

_Dance_

```text
a dancer in a red coat turns slowly in an empty hall, in an empty dance hall with tall windows. Motion: moderate, controlled. Camera: slow orbit. 5 seconds, cinematic, consistent anatomy.
```

_Walk_

```text
a man in a grey coat walks toward the camera through light rain, in a narrow city street. Motion: moderate, controlled. Camera: tracking follow. 5 seconds, cinematic.
```

**What changed in this version**

- 3.0 handles longer actions without breaking limb geometry, so walking and turning shots are viable.
- Motion strength is a separate setting: a calm prompt plus high strength still gives you a violent move.
- Start and end frame conditioning works best when both frames share the same lighting and lens.

---

## Luma Prompt Generator

- Model: `Luma Ray3`
- Updated: 2026-11-30
- Builder: https://kitforgepro.com/luma-prompt-generator/

**Template**

```text
{subject}, {light}. Camera: {camera}. Motion: {motion}. {duration}, natural physics, high dynamic range, filmic.
```

**Negative prompt**

```text
cuts, warped wheels, flicker, oversharpened, artificial look, text overlays
```

**Fields**

- `subject` (required)
- `light` (optional) — one of: late afternoon sun, deep shadows, overcast and flat, blue hour with warm windows, harsh noon, fog with soft highlights
- `camera` (optional) — one of: gentle handheld follow, static wide, slow lateral track, low drift forward, overhead static
- `motion` (optional) — one of: very slow and still, steady, natural pace, brisk, continuous single take
- `duration` (optional) — one of: 5 seconds, 9 seconds

**Examples**

_Avenue_

```text
a cyclist coasts down a tree-lined avenue, late afternoon sun with deep shadows. Camera: gentle handheld follow. Motion: steady, natural pace. 5 seconds, natural physics, high dynamic range, filmic.
```

_Interior_

```text
steam rises from a cup on a windowsill, blue hour with warm windows. Camera: static wide. Motion: very slow and still. 5 seconds, natural physics, high dynamic range.
```

**What changed in this version**

- Ray3 supports HDR output, so specifying bright practicals and deep shadows actually shows up.
- Natural handheld motion reads better than specified cinematic moves.
- Long slow actions work; fast cuts and whip pans usually break the shot.

---

## Seedance Prompt Generator

- Model: `Seedance 2.5`
- Updated: 2026-12-06
- Builder: https://kitforgepro.com/seedance-prompt-generator/

**Template**

```text
{duration}. Shot 1: {subject} {shotA}. Shot 2: {subject} {shotB}. Style: {style}. Consistent subject across shots.
```

**Negative prompt**

```text
changing clothing, different face between shots, extra people, text overlays, flicker
```

**Fields**

- `subject` (required)
- `shotA` (optional)
- `shotB` (optional)
- `style` (optional) — one of: cinematic, shallow depth of field, documentary handheld, clean commercial, moody night, bright daylight
- `duration` (optional) — one of: 5 seconds, one shot, 10 seconds, two shots, 15 seconds, three shots

**Examples**

_Two-shot story_

```text
10 seconds, two shots. Shot 1: a woman in a cream trench coat, short dark hair steps out of a doorway into light rain. Shot 2: a woman in a cream trench coat, short dark hair hails a cab, hand raised. Style: cinematic, shallow depth of field. Consistent subject across shots.
```

_Product pair_

```text
10 seconds, two shots. Shot 1: a matte black bottle sits on wet stone, water beading. Shot 2: a matte black bottle is lifted by a hand, label facing camera. Style: clean commercial. Consistent product across shots.
```

**What changed in this version**

- Multi-shot prompting works: number the shots and keep each under one action.
- Repeat the subject description word for word between shots to hold identity.
- Physical motion and object interaction are more believable than earlier versions, so prop details help.

---

## Hailuo Prompt Generator

- Model: `Hailuo 2.3`
- Updated: 2026-11-27
- Builder: https://kitforgepro.com/hailuo-prompt-generator/

**Template**

```text
{subject}. Camera: {camera}. Gesture: {gesture}. Lighting: {light}. {duration}, subtle performance, natural skin texture.
```

**Negative prompt**

```text
blank stare, frozen face, exaggerated expression, extra fingers, warped eyes, flicker
```

**Fields**

- `subject` (required)
- `camera` (optional) — one of: close-up, static, medium shot, slow push in, over-the-shoulder, profile close-up, two-shot, static
- `gesture` (optional) — one of: eyes lower to the page, jaw tightens, slow blink, slight head tilt, hand rises to touch the face, shoulders drop, breath out, looks up toward camera
- `light` (optional) — one of: single soft window light, warm lamp at night, cool overcast, hard side light, backlit silhouette
- `duration` (optional) — one of: 5 seconds, 6 seconds, 10 seconds

**Examples**

_Reading a letter_

```text
a young man reading a letter, expression shifting from calm to worry. Camera: close-up, static. Gesture: eyes lower to the page, jaw tightens. Lighting: single soft window light. 5 seconds, subtle performance, natural skin texture.
```

_Listening_

```text
a woman listening to someone off camera, half-smiling. Camera: profile close-up. Gesture: slow blink, slight head tilt. Lighting: warm lamp at night. 5 seconds, subtle performance.
```

**What changed in this version**

- Micro-expression handling improved, so a described emotion actually reads on the face.
- Close and medium shots are more reliable than wide shots with many people.
- Explicit eye direction and head movement reduces the blank stare problem.

---
