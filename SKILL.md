---
name: image-studio
description: סטודיו עיצוב אחד שמחליף אדובי - פוסטרים, אינפוגרפיקות, כריכות, באנרים, תמונות לרשתות, קולאז' נייר קרוע, עיצוב בסגנון מונדו. בוחר אוטומטית את המנוע המתאים (עיצוב בקוד, canvas-design, מחולל תמונות AI). הפעל כשמבקשים לעצב תמונה, פוסטר, כריכה, באנר, קאבר, "משהו מגניב ויזואלי", או כשאומרים design / poster / cover / banner / thumbnail / infographic / collage.
---

# Image Studio

Single entry point for image and poster design. Five engines live in subfolders next to this file. Pick one, read that folder's `SKILL.md`, follow it, and run everything from inside that folder so relative paths (fonts, lib, scripts) work.

Base path: `~/.claude/skills/image-studio/`

## Step 1 - Get the brief (ask only what is missing)

Topic, the exact text to appear on the image (Hebrew text must be RTL and correctly shaped), aspect ratio or platform, mood or style. If the user gave enough, skip the questions and start.

## Step 2 - Pick the engine

| Request looks like | Engine | Folder | Needs API key |
|---|---|---|---|
| Typographic / abstract / gradient / geometric graphic, quote card, banner, thumbnail, wallpaper, quick designed PNG | Code engine (Pillow + numpy) | `code-engine/` | No |
| Museum-quality art poster, one-page static piece as PNG or PDF, with a written design philosophy | canvas-design | `canvas-design/` | No |
| Photo-like or illustrated image with strong creative direction: product visual, key visual, PPT cover, infographic | design-image-studio | `design-image-studio/` | Volcengine Seedream |
| Poster, book cover, album cover in the style of known poster designers (Mondo style, 30+ styles) | mondo-poster | `mondo-poster/` | Optional (Seedream) |
| Torn-paper editorial collage poster (ripped paper, stamps, tape, photocopy grain) | torn-paper-collage | `torn-paper-collage/` | Needs an image generator |

Default when unsure: code engine for speed, canvas-design for a polished final poster. For "wow" results, produce one version with each of two fitting engines and let the user choose.

## Step 3 - Run and verify

1. Read `<engine folder>/SKILL.md` fully before producing anything.
2. If the engine needs an API key that is not set, do not fake it: say what is missing, and either switch to a key-free engine or output the prepared prompt only.
3. For image generation without a bundled backend (torn-paper-collage, mondo-poster without a key), build the prompt, then use any connected image tool in the session (ElevenLabs `creative_generate_image`, Figma `generate_image`) to render it.
4. Save outputs in the working directory, open the result image with Read to check it: text legible, nothing cut off, Hebrew not reversed, breathing room around elements. Fix and re-render once if anything is off.
5. Deliver the file with SendUserFile. One line of context, no recap of the steps.

## Rules

- Original work only. No copyrighted characters, brand logos, or real named people's likeness. Translate the intent into an original design instead.
- Never overwrite the user's files; write new ones.
- Keep Hebrew text out of image-model prompts when possible (diffusion models garble it). Render Hebrew text with the code engine or canvas-design, or overlay it afterward.
