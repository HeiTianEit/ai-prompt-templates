# AI Prompt Templates — KitForge

Prompt templates for the image, video and text models people actually use, kept current as versions ship.

Most prompt guides are keyword dumps. These are structure: the order each model weights its input, which fields matter, and what belongs in a negative prompt. Copy the template, fill the placeholders, paste it in.

| Category | Models | File |
| --- | --- | --- |
| Image | 12 | [image.md](./image.md) |
| Video | 9 | [video.md](./video.md) |
| Text | 6 | [text.md](./text.md) |

Covered so far: Flux, Midjourney, Ideogram, SDXL, Nano Banana, Seedream, GPT Image, Firefly, Qwen-Image, Grok Imagine, Sora 2, Veo 3, Runway, Kling, Luma, Seedance, Hailuo, Pika, Claude, ChatGPT, Gemini, Grok, DeepSeek, Kimi.

## Why structure beats adjectives

A prompt like "masterpiece, 8k, ultra detailed, cinematic" tells a model almost nothing. It does not know what the subject is, where the light comes from, or what lens it is looking through. Put the subject first, then style, then light, then lens, then aspect ratio — models weight earlier tokens more heavily, so the subject survives.

## Using these

Every template here has a matching browser builder that assembles the prompt from form fields and appends a negative prompt sized to the model. No account, nothing uploaded:

**https://kitforgepro.com**

New model versions are covered within a day of release. The running list is at https://kitforgepro.com/changelog/.

## Contributing

Corrections welcome — if a template works poorly on a model version, open an issue with the prompt, the output, and what you expected. Model behaviour changes and these should follow it.

## License

MIT for the templates in this repository. Model names are trademarks of their respective owners. This project is independent and not affiliated with any model provider.
