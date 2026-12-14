# Real People Images

**Make AI pictures of people that look like real photos, not adverts.**

Ask your AI assistant for a picture of people ("my aunt laughing in her kitchen in Accra", "two nurses on a night shift in Manila") and this skill rewrites your request before the image is made. The result looks like a photo someone really took: ordinary faces, real skin, the right town, people looking at the right thing.

It is free to use.

---

## What it fixes

| Without it | With it |
|---|---|
| Glossy, plastic skin | Real skin texture, no beauty filter |
| Everyone looks like a model | Ordinary people of different ages and builds |
| A generic "anywhere" background | The actual town or city you named |
| People staring at nothing | People looking at the thing they are doing |
| Poverty clichés for some countries | People shown doing real, everyday things |
| Fake brand logos and garbled signs | No made-up text or logos |

It covers ten regions of the world, plus photo styles (phone snap, documentary, flash, studio) and illustration styles.

---

## Install (about 2 minutes)

### 1. Download

Go to **[Releases](../../releases/latest)** and download one file:

- **`real-people-images-skill.zip`** for Claude or ChatGPT (upload as a skill)
- **`real-people-images-plugin.zip`** for Codex or other tools that take a full plugin

Do not unzip the skill file before uploading it.

### 2. Add it to your assistant

**Claude (claude.ai or the desktop app)**
1. Open **Settings**, then **Capabilities**.
2. Under **Skills**, choose **Upload skill**.
3. Pick `real-people-images-skill.zip`.

**ChatGPT or any assistant that supports skills**
Upload `real-people-images-skill.zip` wherever that app lets you add a skill.

**Codex**
Unzip `real-people-images-plugin.zip` into your plugins folder, or add the folder as a local plugin.

When you upload it yourself, ChatGPT lists *you* as the developer. That is normal: it shows the account that uploaded it.

### 3. Use it

Just ask for a picture as you normally would. You do not need to mention the skill.

> A candid photo of a grandmother making rotis in a Pune flat.

> Two colleagues talking over coffee in a Lyon office kitchen.

> Football fans watching a match in a bar in Guadalajara.

**Tip:** name a real town or city. That is the single biggest improvement.

---

## Tell us what you think

This is an early release and feedback shapes the next one.

- **Got a bad image?** [Open a "Bad image" report](../../issues/new?template=bad-image.md). Paste what you asked for and attach the picture.
- **Have an idea?** [Suggest something](../../issues/new?template=idea.md).

See [CONTRIBUTING.md](CONTRIBUTING.md) for more.

---

## What is inside

```
skills/real-people-images/
  SKILL.md              the main instructions
  references/           people, places, layouts, styles
    regions/            one file per world region
tests/                  test prompts used to check the skill
plugin.json             plugin details
```

---

## Licence

Free for personal and commercial use. The images you make are yours to use. The skill files themselves may not be copied, resold or republished. See [LICENSE](LICENSE).

Made by [PichaLabs](https://github.com/pichalabs).
