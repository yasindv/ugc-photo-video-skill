# UGC Photo + Video Prompt Skill

A Claude skill that turns a product image or description into ready-to-paste prompts:

- a **photo prompt** for any image generator
- a **video prompt** (structured JSON) for any AI video tool
- a **poster prompt + caption** for ad posts
- ad photo prompts in five styles (3D, luxury, cinematic, hero, flat lay)

Works in English, Somali, or mixed languages.

## Commands

**UGC (person + product, 9:16)**

| Command | Output |
|---|---|
| `/photo` | Photo prompt only |
| `/video` | Video prompt (JSON) only |
| `/ugc` | Photo prompt, then a video prompt that continues from it |

**Ad design (product only, 4:5)**

| Command | Output |
|---|---|
| `/post` | Poster prompt + caption |
| `/3d` | 3D product advertising |
| `/luxury` | Luxury product photography |
| `/cinematic` | Cinematic product photography |
| `/hero` | Product hero shot |
| `/flatlay` | Flat lay product photography |

**Other**

| Command | Output |
|---|---|
| `/ideas` | 5 ad concepts to choose from |
| `/help` | Command list |

With no command, Claude behaves like `/ugc`.

## Workflow

1. Send a product image (or describe the product) and a command, e.g. `/ugc` or `/post`.
2. Generate the image with the prompt.
3. For UGC: upload that image to your video tool and paste the JSON prompt.

## Install

1. Download `ugc-photo-video.skill` from Releases.
2. In Claude: **Settings → Capabilities → Skills → Upload skill**, and select the file.

Or copy the `ugc-photo-video/` folder into your skills directory.

## Structure

```
ugc-photo-video/
  SKILL.md                    # commands, recipes, rules
  references/
    video-types.md            # short category recipes for video
    ad-styles.md              # ad photo styles and poster layouts
```

## Examples

Same fictional product ("Viva Juice"), three commands:

**/post** - poster ad with big background word, callouts and CTA

<img src="post.png" width="360">

**/luxury** - luxury product photography

<img src="luxury.png" width="360">

**/3d** - 3D product advertising

<img src="3d.png" width="360"> 

## Notes

- The skill writes prompts only; it does not generate images or video.
- It never invents prices, results, or health claims in posts or dialogue.
- Do not use it to impersonate real brands or people.

## Credits

Workflow idea (photo first, then JSON video prompt) inspired by a public ad-prompt guide. All text in this repo was written independently.

## License

MIT, see `LICENSE`.
