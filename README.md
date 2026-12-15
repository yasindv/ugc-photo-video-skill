# UGC Photo + Video Prompt Skill

A Claude skill that turns a product image or description into ready-to-paste prompts:

- a **photo prompt** for any image generator
- a **video prompt** (structured JSON) for any AI video tool
- a **promotional post** (caption + hashtags)

Works in English, Somali, or mixed languages.

## Commands

| Command | Output |
|---|---|
| `/photo` | Photo prompt only |
| `/video` | Video prompt (JSON) only |
| `/ugc` | Photo prompt, then a video prompt that continues from it |
| `/post` | Promotional post only |
| `/ideas` | 5 ad concepts to choose from |
| `/help` | Command list |

With no command, Claude behaves like `/ugc`.

## Workflow

1. Send a product image (or describe the product) and a command, e.g. `/ugc`.
2. Generate the image with the photo prompt.
3. Upload that image to your video tool and paste the JSON prompt.

## Install

1. Download this repo as a ZIP, or grab `ugc-photo-video.skill` from Releases.
2. In Claude: **Settings → Capabilities → Skills → Upload skill**, and select the file.

Or copy the `ugc-photo-video/` folder into your skills directory.

## Structure

```
ugc-photo-video/
  SKILL.md                  # commands, recipes, rules
  references/video-types.md # short category recipes
```

## Notes

- The skill writes prompts only; it does not generate images or video.
- It never invents prices, results, or health claims in posts or dialogue.
- Do not use it to impersonate real brands or people.

## Credits

Workflow idea (photo first, then JSON video prompt) inspired by a public ad-prompt guide. All text in this repo was written independently.

## License

MIT, see `LICENSE`.
