# Image model prompt templates

Structured prompt templates for 12 image models. Each entry lists the field order the model responds to, the assembler template, a negative prompt, and worked examples.

Every template is also available as a browser-based builder with no signup: https://kitforgepro.com/

---

## Flux Prompt Generator

- Model: `Flux 1.1`
- Updated: 2026-12-01
- Builder: https://kitforgepro.com/flux-prompt-generator/

**Template**

```text
{subject}, {style}, {lighting}, {camera}, {detail}
```

**Negative prompt**

```text
blurry, low contrast, oversaturated, plastic skin, extra fingers, garbled text, watermark, jpeg artifacts
```

**Fields**

- `subject` (required)
- `style` (optional) — one of: cinematic photography, editorial photography, 35mm film photo, watercolor illustration, flat vector art, 3D render, anime key visual, oil painting
- `lighting` (optional) — one of: soft morning light, golden hour backlight, overcast diffused light, hard noon sun, neon night light, single window light, studio softbox
- `camera` (optional) — one of: 24mm, wide shot, 35mm, full shot, 50mm, medium shot, 85mm, close-up portrait, 100mm macro, telephoto, compressed background
- `detail` (optional)
- `aspect` (optional) — one of: 1:1, 4:5, 3:4, 16:9, 21:9, 9:16

**Examples**

_Portrait_

```text
an old fisherman mending a net, editorial photography, overcast diffused light, 85mm, close-up portrait, salt-crusted hands, 4:5
```

_Product_

```text
a matte black ceramic mug on a concrete ledge, studio product photography, single window light, 100mm macro, shallow depth of field, 1:1
```

**What changed in this version**

- Flux 1.1 handles long natural-language prompts better than 1.0, so full sentences beat keyword stacks.
- Text rendering improved, so short quoted strings inside the prompt usually come out legible.
- Heavy quality tags (8k, ultra-detailed, masterpiece) now add almost nothing and can flatten contrast.

---

## Flux 1.1 Prompt Generator

- Model: `Flux 1.1`
- Updated: 2026-12-01
- Builder: https://kitforgepro.com/flux-1-1-prompt-generator/

**Template**

```text
{subject}. {scene}. {style}, {lighting}.
```

**Negative prompt**

```text
flat lighting, muddy shadows, over-sharpened, plastic texture, deformed hands, unreadable text
```

**Fields**

- `subject` (required)
- `scene` (optional)
- `style` (optional) — one of: documentary photography, cinematic still, analog film, clean product render, illustration, concept art
- `lighting` (optional) — one of: blue hour, wet reflections, warm tungsten interior, harsh midday sun, soft overcast, backlit haze, single practical light
- `aspect` (optional) — one of: 1:1, 4:5, 3:4, 16:9, 9:16

**Examples**

_Street scene_

```text
a cyclist waiting under a bridge in the rain. The street behind her is empty and the lights are just coming on. Documentary photography, blue hour, wet reflections.
```

_Sign with text_

```text
a small bakery storefront at dawn. The window reads "open since 1974" in hand-painted letters. Analog film, soft overcast.
```

**What changed in this version**

- 1.1 follows multi-sentence descriptions, so you can write a scene instead of a comma stack.
- Quoted text in the prompt renders more reliably — put the exact wording in double quotes.
- Style transfer is stronger, which means naming an artist or a film stock can overwhelm the subject. Use one reference at most.
- The 1.1 update reduced the benefit of stacked quality tags; they now mostly cost you tokens.

---

## Midjourney Prompt Generator

- Model: `Midjourney v7`
- Updated: 2026-11-20
- Builder: https://kitforgepro.com/midjourney-prompt-generator/

**Template**

```text
{subject}, {style}, {lighting}, {mood} --ar {aspect} --stylize 100 --v 7
```

**Negative prompt**

```text
text, watermark, extra limbs, blurry
```

**Fields**

- `subject` (required)
- `style` (optional) — one of: photography, cinematic, illustration, 3D render, pixel art, woodblock print, editorial fashion
- `lighting` (optional) — one of: neon night, golden hour, studio, overcast, candlelight, harsh flash
- `mood` (optional)
- `aspect` (optional) — one of: 1:1, 3:2, 2:3, 16:9, 9:16

**Examples**

_Night street_

```text
a neon-lit ramen stall at midnight, photography, neon night, quiet and humid --ar 3:2 --stylize 100 --v 7
```

_Portrait_

```text
editorial portrait of a boxer between rounds, editorial fashion, harsh flash, sweat and dust --ar 2:3 --stylize 150 --v 7
```

**What changed in this version**

- v7 leans harder on natural language than v5 did; comma-stacked keywords now produce mush.
- Parameter defaults shifted — --stylize 100 is a reasonable middle, not 250.
- --no still works as a negative prompt and is usually cleaner than describing what you don't want.

---

## Negative Prompt Generator

- Model: `Universal`
- Updated: 2026-11-10
- Builder: https://kitforgepro.com/negative-prompt-generator/

**Template**

```text
{subject} — negative: {issue}
```

**Negative prompt**

```text
deformed hands, extra fingers, fused limbs, blurry, low contrast, watermark, garbled text, over-sharpened
```

**Fields**

- `subject` (required)
- `issue` (optional) — one of: anatomy and hands, muddy or flat lighting, text and watermarks, oversharpened plastic look, cluttered background, wrong style
- `model` (optional) — one of: Flux, Stable Diffusion, Midjourney, Other

**Examples**

_Hands problem_

```text
deformed hands, extra fingers, fused limbs, awkward wrist angle
```

_Flat lighting_

```text
flat lighting, muddy shadows, grey haze, low contrast, washed out highlights
```

**What changed in this version**

- Short negatives (five to eight terms) outperform long lists on most diffusion models.
- Midjourney uses --no instead of a negative prompt field; the terms are the same.
- If you already describe a clean image well, you often need no negative prompt at all.

---

## SDXL Prompt Generator

- Model: `Stable Diffusion XL 1.0`
- Updated: 2026-12-05
- Builder: https://kitforgepro.com/sdxl-prompt-generator/

**Template**

```text
{subject}, {style}, {lighting}, {detail}, highly detailed, sharp focus, 8k
```

**Negative prompt**

```text
lowres, bad anatomy, bad hands, extra fingers, missing limbs, watermark, signature, text, jpeg artifacts, blurry, oversaturated
```

**Fields**

- `subject` (required)
- `style` (optional) — one of: digital painting, photorealistic, concept art, anime, oil painting, 3D render, comic ink
- `lighting` (optional) — one of: warm firelight, cinematic rim light, overcast daylight, neon glow, moonlight, studio lighting
- `detail` (optional)
- `negativeFocus` (optional) — one of: anatomy and hands, text and watermarks, blur and noise, oversaturation, extra limbs
- `aspect` (optional) — one of: 1:1, 3:2, 2:3, 16:9, 9:16

**Examples**

_Fantasy scene_

```text
a knight resting beside a dying campfire, digital painting, warm firelight, worn armour, embers, fog, highly detailed, sharp focus, 8k
```

_Product shot_

```text
a glass bottle of amber perfume on wet slate, photorealistic, studio lighting, water droplets, reflections, highly detailed, 8k
```

**What changed in this version**

- SDXL truncates at 77 tokens per chunk, so anything past roughly 40 words starts losing influence.
- A real negative prompt matters here. On Flux and 1.1 it barely does anything; on SDXL it changes the output a lot.
- Quality tags still help on SDXL. The advice to drop them applies to newer models, not this one.

---

## Ideogram Prompt Generator

- Model: `Ideogram 3.0`
- Updated: 2026-12-05
- Builder: https://kitforgepro.com/ideogram-prompt-generator/

**Template**

```text
{subject}, {style}, with the text "{text}" {placement}, lettering in {lettering}
```

**Negative prompt**

```text
misspelled text, garbled letters, duplicated words, extra characters, watermark, low contrast text
```

**Fields**

- `subject` (required)
- `text` (required)
- `placement` (optional) — one of: centred on the sign above the door, across the top as a headline, small, bottom right as a caption, on the product label, as a large background word
- `lettering` (optional) — one of: hand-painted serif, bold geometric sans, neon tube letters, brush script, letterpress, chrome 3D
- `style` (optional) — one of: warm film photograph, flat vector poster, risograph print, cinematic still, 3D render, watercolour
- `aspect` (optional) — one of: 1:1, 4:5, 2:3, 16:9, 9:16

**Examples**

_Shop sign_

```text
a vintage coffee shop storefront, warm film photograph, with the text "SLOW MORNINGS" centred on the sign above the door, lettering in hand-painted serif
```

_Poster_

```text
a midnight jazz club poster, flat vector poster, with the text "BLUE HOUR" across the top as a headline, lettering in bold geometric sans
```

**What changed in this version**

- Ideogram 3.0 renders longer strings than earlier versions, but short phrases still come out more reliably than paragraphs.
- Text in quotes inside the prompt is treated as literal wording; unquoted words get interpreted as scene description.
- Specifying the lettering style (serif, hand-painted, neon tube) changes the result more than adding style adjectives.

---

## Nano Banana Prompt Generator

- Model: `Nano Banana 2`
- Updated: 2026-12-06
- Builder: https://kitforgepro.com/nano-banana-prompt-generator/

**Template**

```text
{change}. Keep {keep} unchanged. Apply the change to {strength}. {style}.
```

**Negative prompt**

```text
do not restyle the subject, do not change facial features, do not add objects, no text overlays
```

**Fields**

- `change` (required)
- `keep` (required)
- `strength` (optional) — one of: only the background, the whole frame but keep composition, just this object, lighting and colour only
- `style` (optional) — one of: natural photographic finish, film grain, clean commercial retouch, illustrated, high contrast editorial
- `aspect` (optional) — one of: same as input, 1:1, 4:5, 16:9, 9:16

**Examples**

_Background swap_

```text
Replace the grey sky with a clear sunset. Keep the person, their pose and the jacket unchanged. Apply the change to only the background. Natural photographic finish.
```

_Product refresh_

```text
Change the label colour to deep green and remove the scuff on the corner. Keep the bottle shape, reflections and camera angle unchanged. Apply the change to just this object. Clean commercial retouch.
```

**What changed in this version**

- Instruction-style prompts win here. Long style descriptions make the model repaint more than you asked for.
- Naming what must stay unchanged is the single biggest quality lever on edit models.
- Character consistency across several images works best when you describe the person the same way every time.

---

## Seedream Prompt Generator

- Model: `Seedream 5.5`
- Updated: 2026-12-06
- Builder: https://kitforgepro.com/seedream-prompt-generator/

**Template**

```text
{subject}, {material}, {style}, {lighting}, colour palette of {palette}
```

**Negative prompt**

```text
cluttered background, plastic sheen, blown highlights, distorted text, watermark, low resolution
```

**Fields**

- `subject` (required)
- `material` (optional)
- `palette` (optional) — one of: warm neutral, deep green accent, monochrome with one red accent, cool grey and pale blue, sun-bleached pastel, high contrast black and gold
- `lighting` (optional) — one of: soft directional studio light, hard sun with long shadows, diffused overcast, warm interior lamp, rim light on dark background
- `style` (optional) — one of: editorial product photography, clean 3D render, flat graphic poster, traditional ink painting, cinematic still
- `aspect` (optional) — one of: 1:1, 4:5, 3:4, 16:9, 9:16

**Examples**

_Product_

```text
a ceramic tea set on a stone plinth, matte celadon glaze and rough granite, editorial product photography, soft directional studio light, colour palette of warm neutral with a deep green accent
```

_Poster_

```text
a lone hiker on a ridge at sunrise, flat graphic poster, hard sun with long shadows, colour palette of sun-bleached pastel
```

**What changed in this version**

- Seedream 5.5 renders short text in both Chinese and English far better than earlier versions.
- Naming materials (brushed steel, raw linen) changes the output more than naming a render engine.
- Very long prompts dilute the subject. Two sentences is the sweet spot.

---

## GPT Image Prompt Generator

- Model: `GPT Image 2`
- Updated: 2026-12-06
- Builder: https://kitforgepro.com/gpt-image-prompt-generator/

**Template**

```text
{subject}, {layout}, {style}. Render the text "{text}" clearly. Do not add any other text or logos.
```

**Negative prompt**

```text
no extra text, no logos, no watermarks, no duplicated objects, no distorted hands
```

**Fields**

- `subject` (required)
- `layout` (optional) — one of: flat lay, centred composition, wide environmental shot, close crop on the product, split composition with negative space for text, isometric view
- `text` (optional)
- `style` (optional) — one of: clean editorial photography, soft 3D render, flat vector illustration, watercolour, high contrast poster, documentary photo
- `aspect` (optional) — one of: 1:1, 4:5, 3:2, 16:9, 9:16

**Examples**

_Product flat lay_

```text
three ceramic bowls on a linen table, seen from above, flat lay, centred composition, clean editorial photography. Render the text "HANDMADE IN PORTUGAL" clearly. Do not add any other text or logos.
```

_Simple illustration_

```text
a fox curled asleep under a birch tree, wide environmental shot, flat vector illustration with a limited palette. Do not add any text.
```

**What changed in this version**

- Instruction phrasing works: say what to include and what to leave out in plain sentences.
- Quoted text is rendered literally and stays legible at short lengths.
- Counts and positions are respected more often than on diffusion models, so be explicit about both.

---

## Firefly Prompt Generator

- Model: `Adobe Firefly 4`
- Updated: 2026-11-28
- Builder: https://kitforgepro.com/firefly-prompt-generator/

**Template**

```text
{subject}, {style}, {mood}, colour direction of {colour}, natural lighting
```

**Negative prompt**

```text
brand logos, celebrity likeness, distorted text, extra limbs, watermark
```

**Fields**

- `subject` (required)
- `mood` (optional) — one of: warm and inviting, calm and minimal, energetic and bright, moody and cinematic, clean and corporate
- `style` (optional) — one of: lifestyle photography, product photography, flat graphic illustration, watercolour, 3D render, editorial collage
- `colour` (optional) — one of: warm neutrals, cool pastels, bold primary colours, monochrome, earth tones
- `aspect` (optional) — one of: 1:1, 4:5, 3:2, 16:9, 9:16

**Examples**

_Lifestyle_

```text
a small bakery counter in the morning, lifestyle photography, warm and inviting, colour direction of warm neutrals, natural lighting
```

_Corporate_

```text
a tidy desk with a laptop and a plant by a window, product photography, clean and corporate, colour direction of cool pastels, natural lighting
```

**What changed in this version**

- Firefly 4 understands longer scene descriptions than earlier versions but still prefers plain language over tag stacks.
- Artist and studio names carry little weight here; describing the look directly works better.
- Style reference images now influence output more than any adjective in the prompt.

---

## Qwen Image Prompt Generator

- Model: `Qwen-Image 3`
- Updated: 2026-11-25
- Builder: https://kitforgepro.com/qwen-image-prompt-generator/

**Template**

```text
{subject}, {style}, with the text "{text}" placed {placement}, clean legible lettering
```

**Negative prompt**

```text
garbled characters, wrong strokes, duplicated text, watermark, muddy colours, low resolution
```

**Fields**

- `subject` (required)
- `text` (optional)
- `placement` (optional) — one of: top of the frame, centred, bottom right corner, on a hanging banner, on the packaging, large, behind the subject
- `style` (optional) — one of: Chinese ink painting, modern flat poster, warm film photograph, 3D render, woodblock print
- `aspect` (optional) — one of: 1:1, 3:4, 4:5, 16:9, 9:16

**Examples**

_Tea poster_

```text
a quiet tea house interior with wooden screens, Chinese ink painting, with the text "春茶上市" placed top of the frame, centred, clean legible lettering
```

_English label_

```text
a matte kraft coffee bag on a wooden counter, warm film photograph, with the text "SINGLE ORIGIN" placed on the packaging, clean legible lettering
```

**What changed in this version**

- Chinese typography is the headline feature: short phrases come out readable, long paragraphs do not.
- It follows layout hints reasonably well, so say where the text sits.
- English text works too, though Latin lettering is slightly less reliable than Chinese.

---

## Grok Imagine Prompt Generator

- Model: `Grok Imagine 1.5`
- Updated: 2026-11-21
- Builder: https://kitforgepro.com/grok-imagine-prompt-generator/

**Template**

```text
{subject}, {twist}. {style}, {aspect}.
```

**Negative prompt**

```text
text, watermark, extra limbs, blurry, cluttered composition
```

**Fields**

- `subject` (required)
- `twist` (optional)
- `style` (optional) — one of: photorealistic, cinematic still, comic illustration, 3D render, meme format, retro print
- `aspect` (optional) — one of: 1:1, 4:5, 16:9, 9:16

**Examples**

_Absurd scene_

```text
a shark wearing a business suit at a boardroom table, everyone else at the table is a fish. photorealistic, 1:1.
```

_Retro poster_

```text
a chrome robot serving coffee in a 1950s diner, neon sign reflection in its chest plate. retro print, 4:5.
```

---
