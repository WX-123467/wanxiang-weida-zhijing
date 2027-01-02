# Beyond All Forms

[简体中文](README.md) · **English**

**An AI skill for original visual ideas.** Start with a reference, a feeling, or a half-formed thought. Find what moves you and imagine an entirely different way to show it.

> What has been will be again, and what has been done will be done again. There is nothing new under the sun.
>
> — Ecclesiastes 1:9

**v0.42 · Form and perception** · Default branch `main`

## Try it

Give your AI assistant the [English skill instructions](SKILL.en.md) and tell it what you want to make. Attach character references when they matter. If you have a style or technique in mind, name it.

> Keep my original character (OC) recognizable. Imagine coming back to the dorm after my last exam. Make it a little strange.

If your tool automatically loads `SKILL.md`, keep the project structure intact. The default instructions direct English requests to [SKILL.en.md](SKILL.en.md), which links to the English references.

## The idea

The skill gives the artist a direction. The model chooses how to get there based on the user’s intent and the needs of the piece. It can invent a better approach or begin with the idea it already has.

What would it look like to feel free after the last exam? Someone bends down to untie their shoes, but their shadow has already dived into bed. Or perhaps a hand relaxes and a pen rolls toward the edge of a desk. Once that gesture carries the feeling, the picture may be finished.

**Anchor the work in a feeling. Explore any form it might take.** If words fall short, return to the reference. Invent, change, or drop a persona as you please. A chance word need never determine the viewpoint. One quiet expanse, an image packed to the edges, or many simultaneous gestures can each carry a feeling.

For a short introduction, read [The girl and the bee](experiments/exp-004-girl-and-bee.en.md). How can a tea service turn an enormous insect into a possible guest?

## Explore the skill

| Resource | When to open it |
| --- | --- |
| [Inspiration library](references/inspiration.en.md) | Explore eight optional directions, including identity, conflict, synthesis, and absurd realism. |
| [Word bank](examples/seeds.en.md) | Bring an element of chance into the work. |
| [Visual expression](references/aesthetics.en.md) | Explore density, the path of the eye, light, and details. |
| [Creative preferences](references/preferences.en.md) | Work with a particular style or original character. |
| [Worked examples](examples/golden-cases.en.md) | See how a single choice changes the scene. |

## Studio notes

Open these archives when revisiting a specific study. The skill leaves them unloaded during ordinary creative work.

- [001 · At ease in public](experiments/exp-001-relaxed.en.md) shows an AI reconstruction alongside the twelve variations made from the original photograph. Which changes alter your first impression?
- [002 · From v0.2 to v0.3](experiments/exp-002-v02-postmortem-and-v03-umwelt.en.md) looks at three failed studies and two experiments with nonhuman perception.
- [003 · From butterfly wings to opal](experiments/exp-003-feeling-to-form.en.md) follows four nature references into a mineral study. The artist names a feeling. The AI suggests other forms that might carry it. The artist chooses what to pursue or combine.
- [004 · The girl and the bee](experiments/exp-004-girl-and-bee.en.md) explores how scale, setting, and expression shape an encounter. Includes the original Chinese study panels.

## Version history and credits

All dates below use Beijing time. **Fang Shuo (方朔)** conceived and named the project.

| Version | Date | Origin | Contributors and changes |
| --- | --- | --- | --- |
| **v0.1** | 2026-12-30 | `5ade65a` | Fang Shuo established the creative principles. ChatGPT / Codex set up the repository and drafted the skill. Together they developed Case 001. Identify key details, find the feeling, reimagine it across media, then consider whether it reads without a title. |
| **v0.2** | 2026-12-30 | `main` at `dd2d7a9` | Gemini reviewed and restructured the skill around a YAML lock, a six-axis matrix, a checklist for removing cues, and three checkpoints. In trials, that rigidity undermined spontaneity and visual appeal. |
| **v0.3** | 2026-12-30 | `v0.3` | Fang Shuo identified the rigidity and proposed stepping directly into another creature’s sensory world (Umwelt). Gemini rewrote the skill, documented the trials, and brought back the visual guidance in `aesthetics.md`. Chance words and shifts of perception became central to the exploration. |
| **v0.3.1** | 2026-12-30 | `v0.3` → `main` | Fang Shuo gave the model freedom to choose its methods. ChatGPT / Codex revised the instructions and references and archived studies 001 and 003 ([027166f](https://github.com/WX-123467/beyond-all-forms/commit/027166f5d7d1ce06cc897ee33f25b7f86947456c), [4f326fc](https://github.com/WX-123467/beyond-all-forms/commit/4f326fc9bf1ec070a711979a3aa4fcae3d6181c7), [31a488c](https://github.com/WX-123467/beyond-all-forms/commit/31a488c6ed103bad287c7c75210ae9710988c356)). Gemini corrected the version table, clarified when to load the archives, and marked the historical rules in study 001 ([7d3a16f](https://github.com/WX-123467/beyond-all-forms/commit/7d3a16f6e378bf3973f3f44602b043cbc8475e60)). Start creating directly. All techniques are optional and new ones are welcome. |
| **v0.4** | 2027-01-01 | `main` | Fang Shuo proposed the design and supplied the study images. ChatGPT / Codex edited both editions and cropped the images. The optional inspiration library brings sensory differences into a broader choice of identities. Open and densely filled compositions have equal standing. Added the paired life and death studies and the girl and bee essay. |
| **v0.41** | 2027-01-02 | `v0.41` | Fang Shuo (concept), ChatGPT / Codex (writing and translation) | Added optional guidance on spatial relationships, depth and checking overlaps without blur. |
| **v0.42** | 2027-01-02 | `v0.42` | Fang Shuo (source material and direction), ChatGPT / Codex (writing and translation) | Explore how changes in material and contour affect perception, then carry a relationship into a new subject. |

**Bilingual edition** · Fang Shuo requested Chinese and English editions. ChatGPT / Codex translated the documentation and added language links on 2026-12-30. The version at that time was v0.3.1.
