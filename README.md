# frozen-mannequin-video

A Claude **skill** to generate faceless AI videos in the **"frozen diorama" / mannequin**
style — smooth faceless 3D mannequin sculptures frozen mid-action, time completely stopped,
and **only the camera moves** (clean, constant, clinical motion). Built for faceless YouTube
channels (historical storytelling, news, real events) generated via **Higgsfield** (Seedance
2.0 or Kling 3.0).

## The style in one line

No faces, total stillness, a constant-speed camera gliding through a grey low-poly/clay
diorama — with 1–2 levitating elements frozen mid-air to sell the freeze.

## What's inside

| File | Purpose |
|------|---------|
| [`SKILL.md`](SKILL.md) | The skill: the 3 pillars (mannequins, frozen time, clinical camera), the prompt structure + a ready-to-fill prompt template |
| [`references/higgsfield-usage.md`](references/higgsfield-usage.md) | Generating via Higgsfield: Seedance 2.0 vs Kling 3.0, required params, the auto-preset gotcha |
| [`references/variants.md`](references/variants.md) | The two validated render families (faceted low-poly vs smooth papier-mâché) and when to use each |
| [`references/example-scenes.md`](references/example-scenes.md) | Full, tested prompts to reuse as a base (WWI trench, night plane cabin) |

## Install as a Claude skill

```bash
git clone https://github.com/AlanECE/frozen-mannequin-video ~/.claude/skills/frozen-mannequin-video
```

Then ask Claude for a frozen-mannequin / diorama-figé faceless video and it will use the skill.

## License

MIT — see [`LICENSE`](LICENSE).
