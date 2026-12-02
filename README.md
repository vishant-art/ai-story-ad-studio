# ai-story-ad-studio

Makes an AI-animated story ad in Higgsfield that keeps the real product label. Needs a paid Higgsfield account.

A Claude Code skill. It is part of [cosmisk-skills](https://github.com/vishant-art/cosmisk-skills), a set of skills for running Meta ads for D2C brands. The lessons come from Smashed, our performance marketing agency. Published by [Cosmisk](https://cosmisk.com).

## Install

```bash
git clone https://github.com/vishant-art/ai-story-ad-studio ~/.claude/skills/ai-story-ad-studio
```

Start a new Claude Code session and the skill loads. To use it in one project only, clone it into that project's `.claude/skills/` folder.

## Needs

- A paid Higgsfield account (higgsfield.ai). Video, Elements and voice tools use credits; the free tier is not enough for a full ad. The method also works in other tools with character references and image-to-video, but the steps name Higgsfield features.
- A video editor: CapCut desktop, Premiere Pro or DaVinci Resolve.
- Real pack shots of the product (front, back, one hand-held), or the product to photograph.
- Optional: yt-dlp and Whisper to download and transcribe reference ads.

## First run

In Claude Code, say:

"Use ai-story-ad-studio. My product is a 2% salicylic acid body wash for bumpy skin on arms and legs, ₹449. Write the one-page brief, a villain-to-product script in Hinglish, and the storyboard sheet. Do not generate anything yet."

You should get a brief, a script in the six-beat order (villain hook, failed fixes, ingredient heroes, product reveal, after, call to action) and a storyboard table with one row per clip. No credits are spent until you approve the storyboard.

## Inside

- `SKILL.md`: the method and the rules, with the reason for each.

- `references/`: longer reference material the skill reads when needed.

## Use with care

Read the rules in SKILL.md and check what Claude produces before you use it. Example numbers are labelled as examples. Nothing here promises a result.

## Licence

MIT. See [LICENSE](LICENSE).
