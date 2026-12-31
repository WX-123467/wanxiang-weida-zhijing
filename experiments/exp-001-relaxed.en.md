# Experiment 001 · At ease in public

[简体中文](exp-001-relaxed.md) · **English**

> **Research archive.** Keep this file out of routine skill use. It records the street photograph study and the review that led from v0.1 to v0.2.

### Credits · December 30, 2026

- **Fang Shuo and ChatGPT (Codex)** began the comparison, varying one feature at a time. They proposed three directions for Case 001 and made images for the first two. See the v0.1 README.
- **Gemini** reviewed how well each idea might read with its title hidden. The review identified drift in the feeling and difficulty making the premise clear in a single frame. Both findings influenced v0.2.
- **ChatGPT (Codex)** archived the original street photograph, the twelve-panel comparison, and the viewing notes in `4f326fc`.
- **Gemini** clarified which v0.2 terms and files had since been retired and revised the transitions between sections.

## 1. The original study in v0.1

### Street reference (AI reconstruction)

At Fang Shuo’s request, ChatGPT / Codex redrew this image to remove the caption bar. The subject, shoes and pavement differ in detail. The twelve panels below still reflect the original photograph.

![A person leans against a wall with elbows out and feet apart](assets/exp-001/street-reference.webp)

### Twelve-panel comparison

![Twelve generated panels in three rows of four. The upper left is the redrawn baseline.](assets/exp-001/street-comparison.png)

Read left to right, then top to bottom. Panel 01 is a generated baseline and differs from the original photograph above. Each other cell names the main change attempted.

| Row | First | Second | Third | Fourth |
| --- | --- | --- | --- | --- |
| Top | 01 Redrawn baseline | 02 Torn clothing | 03 Polished wall | 04 Straightened wall |
| Middle | 05 Feet together | 06 Arms down | 07 Laughing openly | 08 Wide-leg trousers in place of the skirt |
| Bottom | 09 High heels | 10 Light-colored tights | 11 Darker top | 12 Wider shot |

### From observation to judgment

Compare 01, 03, 05, and 06 first. Which changes your first impression more, the wall or the position of the limbs? Then look at 02, 07, and 08. When the pose stays roughly the same, does your reading of the gesture change?

The first interpretation emphasized the contrast between clothing and stance. Fang Shuo singled out the ease of the moment. A new image could replace every visible element and keep that feeling. This judgment applies to this set of images. It leaves the pose, style, and composition of future work open.

### Early notes, including the labels used in v0.2

In the reference, a woman in a long skirt leans against a stone wall on a street, hands behind her head and legs comfortably apart. The generated images also changed in incidental ways, so the comparisons offer qualitative evidence only.

- Lowering the hands or bringing the feet together noticeably weakened the sense of ease. The v0.2 label was `L1 load-bearing element`.
- Smoothing the stone wall left that ease intact. The v0.2 label was `L4 replaceable surface`.

Both labels were retired in v0.3. The feeling the team identified in v0.1 was the freedom to be as comfortable in public as you would be home alone, briefly unconcerned with anyone watching.

## 2. What the v0.2 review found

The review considered how the three v0.1 ideas would read without their titles.

### Why did the queen on the throne hold up best?

The throne embodies public ceremony. Kicking off a shoe and lying across it suggests the privacy of home. The viewer can see both at once, and each makes the other more vivid.

### Why did time stopping at a crosswalk drift a little?

Freezing time took away the pressure of other people’s eyes. Magic or solitude could register before the freedom to ignore that gaze. A single suspended raindrop could also look like a photograph taken at a fast shutter speed. The frame alone offered little evidence that time had stopped.

### Why did the resting musical staff drift so far?

When the whole staff sagged into a hammock, the orderly background disappeared. What remained was a cute personification of music taking the day off. The idea had become as generic as the v0.1 notes warned against.

### Historical rules introduced in v0.2 and retired in v0.3

- The former `references/deconstruct-and-lock.md` described the **Invariants Lock**, which specified the two sides of the tension, interpretations to avoid, and expectations for a blind review.
- The former `references/visual-compile-and-blind-eval.md` added a check for whether a single frame made the premise clear.
- A shorter comparison went into the [worked examples](../examples/golden-cases.en.md).

## 3. Follow-up ideas recorded at the time

The v0.3 and v0.3.1 work superseded the earlier plan. Crossed-out items are retained for context.

- [ ] ~~Reuse one `invariants_lock` to test Axis 1 (everyday restraint), Axis 3 (traces of an absent person), and a revised Axis 5 (one relaxed bar in a rigid score).~~ Experiments 002 and 003 took different directions.
- [ ] ~~Ask a subagent with no prior context to read a description stripped of emotional cues and compare its reading with independent human reactions to the image.~~ From v0.3 onward, viewer feedback on finished images is optional.
- [ ] Collect one or two examples of polished images that fail to convey the intended feeling for future comparison.
