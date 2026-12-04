<p align="center">
  <img src="assets/banner.png" alt="image-studio: one Claude skill, five design engines" width="100%">
</p>

# Image Studio

One Claude skill for designing images, posters, covers and banners. It routes each request to the best of five bundled engines, so you get Adobe-style results from a single plain-language request.

## What it does

| Engine | Folder | Best for | API key |
|---|---|---|---|
| Code engine (Pillow + numpy) | `code-engine/` | Typographic, gradient and geometric graphics, quote cards, banners, thumbnails | None |
| canvas-design | `canvas-design/` | Museum-quality one-page posters as PNG or PDF | None |
| Design Image Studio | `design-image-studio/` | AI images with strong creative direction (product visuals, key visuals, infographics) | Volcengine Seedream |
| Mondo poster design | `mondo-poster/` | Poster, book and album covers in the style of famous poster designers | Optional |
| Torn-paper collage | `torn-paper-collage/` | Ripped-paper editorial collage posters | An image generator |

The top-level `SKILL.md` picks the engine, runs it, checks the result (legible text, correct right-to-left Hebrew, nothing cut off) and delivers the file.

## Install

Claude Code:

```bash
git clone https://github.com/<your-user>/image-studio.git ~/.claude/skills/image-studio
pip install pillow numpy
```

Optional, only for the Seedream-based engine: `pip install "volcengine-python-sdk[ark]"` and set `ARK_API_KEY`.

Claude.ai: zip the folder and upload it under Settings > Capabilities > Skills.

## Use

Just ask, for example:

- "Design a poster for a jazz night, 3:4, bold and minimal."
- "Make a quote card, 1:1, dark gradient, Hebrew text."
- "Torn-paper collage poster about the first moon landing."

## Credits

This repository bundles the following open-source skills, each under its own license (kept in its folder):

- [anthropics/skills](https://github.com/anthropics/skills) - `canvas-design` (Apache-2.0)
- [hassancs91/claude-image-generation](https://github.com/hassancs91/claude-image-generation) - `level-1-image-generator`, shipped here as `code-engine` (MIT)
- [kangarooking/design-image-studio](https://github.com/kangarooking/design-image-studio) (MIT)
- [joeseesun/qiaomu-mondo-poster-design](https://github.com/joeseesun/qiaomu-mondo-poster-design) (MIT)
- [agentara/skills](https://github.com/agentara/skills) - `torn-paper-collage-poster` (MIT)

Fonts in `canvas-design/canvas-fonts` ship with their own open font licenses.

The routing layer (top-level `SKILL.md` and this README) is MIT licensed.
