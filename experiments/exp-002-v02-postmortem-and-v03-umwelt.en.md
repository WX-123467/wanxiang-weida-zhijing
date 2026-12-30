# Experiment 002 · Why v0.2 failed and how v0.3 explored Umwelt

[简体中文](exp-002-v02-postmortem-and-v03-umwelt.md) · **English**

> **Research archive.** Keep this historical record out of routine skill use.

### Credits · December 30, 2026

- **Fang Shuo** found the results from DeepSeek under v0.2 so poor that he called them “garbage at best.” A skill meant to spark imagination had become too rigid. He suggested going straight into the sensory world of another creature, such as an insect, skipping abstract intermediate descriptions of how the scene might feel physically.
- **Gemini** documented three unsuccessful v0.2 images and two exploratory v0.3 images from the session, then drafted the v0.3 rewrite.

## 1. What went wrong in v0.2?

### What the team saw

Gemini tried three images for Case 001 under the v0.2 instructions.

- **Peeling an orange at an airport.** The finish looked plastic and mass-produced. The blank expression and stiff gesture gave little sense of being at home.
- **An apple on an auditorium lectern.** A long strip of red peel hung down, yet the half apple on the lectern still had its skin. The crest and the slope of the lectern faced the camera while the audience behind it also faced the lectern. The directions were hard to reconcile.
- **A musical staff bending in the middle.** The five lines curved, but the rigid beams above them stayed put. The result looked like a printing error. The idea of sneaking a rest was lost.

Fang Shuo also reported that the DeepSeek run left little room for association and produced almost nothing he found visually appealing.

### The team’s diagnosis

1. **The YAML lock and `drift_guard`.** Treating a feeling like a unit test discouraged leaps of imagination. The model kept pairing a formal setting with a household prop.
2. **Descriptions stripped of emotional cues.** Removing mood, atmosphere, and emotional language for blind review left the image model with something like a surveillance report. The images lost much of their appeal.
3. **Early feasibility checks.** Replacing `aesthetics.md` with a check on what could be rendered encouraged the model to discard ambitious ideas too early and settle for predictable compositions.
4. **Forms and checkpoints.** In these trials, six axes of blanks and three mandatory checks drew reasoning models such as DeepSeek into an exercise in getting the format right. Little attention remained for free association.
5. **Differences between image models.** The underlying generator also influenced the results. Fang Shuo decided to favor GPT or a dedicated workflow for later images where visual quality mattered most.

## 2. The first v0.3 trials

The theme was **danger beneath the stillness**.

### Changes to the approach

- Retire the YAML locks, compulsory six-axis matrix, four-line cards, cue-removal checklist, and early feasibility checks.
- Try an outside word to interrupt familiar associations. Explore **Umwelt**, the sensory world of a particular creature, by entering a world of light, vibration, refraction, or scent directly.
- Bring back the descriptive language of film direction and cinematic background painting.

### Two images generated in Gemini

**A small fish and a silhouette in the light of a lotus pond**

Golden shafts of light, an emerald web of caustics, and the still, inverted shadow of a heron gave the scene more emotional depth than the three earlier studies. Even without a title, the reviewer could feel a silent gaze within the warm light.

The heron’s legs and reflection looked like a romantic painting from the surface. A view from below would need closer attention to refraction and total internal reflection around Snell’s window.

**A snail and trembling dew on the rail at dawn**

Pale blue and peach fog against cold silver steel set the mood. Ripples ahead of the snail and two headlights at the edge of the mist suggested danger approaching through the quiet.

The snail was much too large for the width of a real rail, giving the scene the quality of a miniature in a picture book. A smaller snail could make the danger feel more severe.

## 3. Questions left for Fang Shuo, GPT, and DeepSeek

These were proposed follow-ups at the time of the review.

- [ ] Give GPT the v0.3 skill, references, and word bank. Compare the range of associations and finish of its images with Gemini’s work on the same theme.
- [ ] See whether DeepSeek’s written ideas regain spontaneity when it can use a genuinely random outside word and the sensory viewpoint of an insect or object without filling in forms.
- [ ] Explore how an original character might enter a nonhuman scene through symbols. In the earlier “Level 2” approach, a signature palette, pattern, or possession could appear in a tiny world while the character remained out of frame.
