---
name: ugc-photo-video
description: Generate ready-to-paste UGC ad prompts - a PHOTO prompt (for image generation) and a VIDEO prompt (structured JSON, for any AI video tool) from a product image/description, plus poster-style ad designs with captions. Supports shortcuts /photo, /video, /ugc (UGC, 9:16) and /post, /3d, /luxury, /cinematic, /hero, /flatlay (ad poster or product photo, 4:5), /ideas, /help. Use whenever the user wants UGC ads, product ad prompts, poster-style product ads, 3D or luxury product photography, review/vlog style videos, or types any of those commands, even if they write in Somali or mix languages.
---

# UGC Photo + Video Prompt Generator

Output is ALWAYS prompts, ready to copy and paste: a **photo prompt** and/or a **video prompt**. Never name or depend on a specific video tool; just say "video".

Reply in the user's language (Somali, English or mixed). Keep prompts themselves in English unless asked otherwise.

## Shortcuts

**UGC (person + product, vertical 9:16)**

| Command | What Claude returns |
|---|---|
| `/photo` | Only the PHOTO prompt |
| `/video` | Only the VIDEO prompt (JSON) |
| `/ugc` | Both: PHOTO prompt first, then VIDEO prompt that continues from that photo |

**Ad design (product only, 4:5 by default, 3:4 if asked)**

| Command | What Claude returns |
|---|---|
| `/post` | POSTER PROMPT (ad poster with big background word, callouts, CTA) + CAPTION to paste |
| `/3d` | Prompt for 3D product advertising image |
| `/luxury` | Prompt for luxury product photography |
| `/cinematic` | Prompt for cinematic product photography |
| `/hero` | Prompt for a product hero shot |
| `/flatlay` | Prompt for flat lay product photography |

**Other**

| Command | What Claude returns |
|---|---|
| `/ideas` | 5 short ad concepts to choose from; after the user picks one, run the matching command |
| `/help` | Short list of these commands and what info Claude needs |

No command given: treat as `/ugc`.

Size rules: `/photo`, `/video`, `/ugc` stay 9:16 vertical short video size. Ad design commands (`/post`, `/3d`, `/luxury`, `/cinematic`, `/hero`, `/flatlay`) are image-only prompts at 4:5 (or 3:4 on request), never video.

## Inputs to collect (ask once, in one short message, only what is missing)

1. Product (type, name, or uploaded image)
2. Style: UGC selfie/vlog, studio model, CGI/surreal, or minimalist product shot
3. Aspect ratio (default 9:16 for /photo /video /ugc; 4:5 for ad design commands)
4. Model details if a person appears: gender, age range
5. Spoken line, if the video has voice (default: no voice)

If the user uploaded a product image, never ask what it is; describe it yourself and proceed. Fill reasonable defaults and state them in one line rather than asking many questions.

## Output format

Use clear labels and code blocks so the user can copy easily.

**/photo output**

````
PHOTO PROMPT
```
<prompt text>
```
Upload: <which images to attach, e.g. product image, model image>
````

**/video output**

````
VIDEO PROMPT
```json
{ ... }
```
Upload: the photo from the previous step (or the product image)
````

**/ugc output**: PHOTO PROMPT block, then VIDEO PROMPT block, then a 3-line "how to use" (generate the photo, upload it to the video tool, paste the JSON).

Keep any extra commentary to a minimum. Bracketed placeholders such as [age] must be filled in by Claude from the user's input, never left blank unless the info is truly missing.

## /post rules (poster prompt + caption)

Return two labeled code blocks, nothing else except one short line stating defaults.

**1. POSTER PROMPT** - a prompt for an advertising poster image (4:5 by default). Build it from these parts:

- Product: the user's product, shown exactly as in the uploaded image (shape, label, colors unchanged); placed in the center, tilted or floating
- Giant background word: 1-3 big words behind the product (e.g. FRESH, GLOW, a benefit word in the user's language), light tone, partly hidden by the product
- Callouts: 2-3 small labels with short benefits supplied by the user
- Volume/size badge and CTA button (e.g. Order now) if the user gave them
- Decor that fits the product (water splash, ice, fruit, flowers, ribbon, stones, leaves, powder), and a color palette taken from the product itself
- Lighting: soft glow behind the product, realistic shadow or reflection
- Typography: clean modern sans-serif, high contrast; keep on-image text short, because long text renders badly in image generators. Put exact text in quotes

**2. CAPTION** - ready to paste: hook line, 2-4 short benefit lines, call to action, 5-8 hashtags; under 80 words; match the user's language and platform; a few emojis only.

Only use claims, sizes and prices the user gave. Use placeholders like [price] and [contact] when missing. No health or result claims. Never reproduce another brand's logo or name in the poster; use the user's own brand.

Output format:

````
POSTER PROMPT
```
<prompt>
```
Upload: <product image>

CAPTION
```
<caption + hashtags>
```
````

## Ad photo styles (/3d, /luxury, /cinematic, /hero, /flatlay)

Return one prompt in a code block plus the upload line. Product always unchanged; no people unless asked; 4:5. Read `references/ad-styles.md` for the recipe of the chosen style. If the user gives no style, ask once which of the five they want, or default to `/hero`.

## Photo prompt recipe

Write one flowing prompt containing, in this order:

1. **Task**: what to create (model holding/wearing/using the product, product on set, etc.)
2. **Product fidelity**: product design, label, text, colors and proportions stay exactly as the source image
3. **Person** (if any): realistic, natural skin texture (no over-smoothing), natural grip/pose, scale matching the product
4. **Setting and background**: UGC = real home/street, slightly lived-in but tidy; studio = clean seamless backdrop; CGI = the concept scene
5. **Lighting**: matched to setting (daylight for UGC, softbox for studio), consistent shadows and color grading
6. **Framing and aspect ratio**
7. **Quality tags**: photorealistic, high resolution, advertising quality

## Video prompt recipe (JSON)

Always produce valid, structured JSON with these keys (omit a key only if irrelevant):

- `description`: what happens, and that the product and person from the input image must remain unchanged
- `style`: e.g. "UGC vlog, authentic, natural daylight"
- `model`: gender, age, appearance, expression, motion (blinking, small head movements)
- `product`: must stay identical (text, logo, color, shape); how it is shown or handled
- `environment`: location and background
- `camera`: aspect_ratio, style (front-facing phone selfie, or cinematic), movement (handheld shake for UGC, slow push-in for studio)
- `dialogue`: spoken_text and tone (only when voice is wanted; keep to about 15-20 words for 8 seconds)
- `lighting`
- `audio`: music, sfx, ambience
- `duration`: default "8 seconds"
- `composition_rules`: product always visible, readable label, no cropping
- `ending`: final frame (e.g. smiles to camera holding product)
- `keywords`: array of style and format terms

### Style presets

- **UGC review/vlog**: phone selfie, handheld, casual home setting, conversational dialogue, ambient room sound
- **Studio model**: polished lighting, slow cinematic zoom, soft music or ambience
- **CGI/surreal**: product in an imaginative scene (city, sky, landscape); keep product identical; dramatic camera
- **Minimalist product**: clean background, water drops, mist, rotation or macro motion; no person

## Variations

When the user says "variation", "another", or "different": keep the same product, change one or two of setting, mood, camera movement, model, or concept, and return a fresh prompt. Offer at most 3 variations at a time.

## Rules

- Product details (text, colors, design, shape) are never altered.
- Do not claim to be generating the image or video; Claude writes the prompts.
- No real celebrities, brand-impersonating ads, or misleading claims (health, results) in dialogue.
- If the person uploads a model photo of a real individual, keep the likeness unchanged for the photo; do not ask to make them look like someone else.

## More recipes

- Product-category recipes for video (beauty, jewelry, clothing, perfume/bottles/cans/packets, CGI): `references/video-types.md`
- Poster layouts and the five ad photo styles: `references/ad-styles.md`
