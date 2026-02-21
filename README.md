# cat-focal-clarity

## Overview

Cat Focal Clarity measures the degree to which a cat emerges from its surroundings as the immediate, unmistakable subject of a photograph. It returns a scalar score between 0 and 1 — not a judgment of beauty, photographic technique, or artistic composition, but a focused evaluation of visual authority: does the cat command the frame, or does it get lost in it?

A score near **1** means the cat is visually sovereign. It stands apart from everything else in the image with enough separation, contrast, and freedom from competition to be recognized instantly as the subject. A score near **0** means the cat is visually buried — lost in clutter, dissolved into its background, or forced to share the stage with elements that fracture the viewer's attention.

## Input

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `image` | image | Yes | A photograph containing a cat. |

The function accepts any photograph containing a cat, regardless of source, setting, or condition. Indoor or outdoor, close-up or distant, professionally composed or casually captured — the function evaluates the visual reality as presented. The cat may be any breed, any color, in any posture. What matters is not how the image was made, but the relationship between the cat and its surroundings as they appear in the frame.

## Output

A scalar score in the range **[0, 1]** representing the overall focal clarity of the cat in the image.

| Score Range | Interpretation |
|-------------|----------------|
| **0.8 – 1.0** | The cat is the undeniable subject. Clean background, strong visual separation, and no competing elements. The viewer's eye lands on the cat instantly. |
| **0.5 – 0.8** | The cat is recognizable as the subject but with some compromise — moderate clutter, partial blending, or mild competition from other elements. |
| **0.2 – 0.5** | The cat struggles to assert itself. Significant clutter, weak contrast with the background, or competing elements dilute its presence. |
| **0.0 – 0.2** | The cat is effectively lost. It blends into its surroundings, is overwhelmed by visual noise, or is upstaged by dominant competing features. |

## What It Evaluates

The score is derived from three interconnected qualities. Each captures a different dimension of what it means for a cat to be visually clear in an image, and all three must align for the cat to achieve true focal clarity.

### 1. Background Simplicity

How clean and uncluttered is the environment surrounding the cat? A simple background recedes from attention — a plain wall, an open sky, a smooth surface, or any setting whose elements blur together into a quiet, visually uniform field. A cluttered background intrudes — filled with distinct objects, busy patterns, or scattered items that fragment the viewer's gaze across the frame.

Simplicity does not require emptiness. A forest can read as simple if its elements merge into a soft wash of color. A living room can read as simple if its furnishings are muted and orderly. What matters is whether the background, taken as a whole, feels calm and subordinate or noisy and demanding.

**Scores high when:** The cat is photographed against a clean, uniform, or softly blurred background with nothing else pulling the viewer's eye away.

**Scores low when:** The background is crowded with objects, patterns, or visually demanding elements that compete with the cat for the viewer's attention.

### 2. Subject-Background Distinction

How visually distinguishable is the cat from its immediate surroundings? Even against a perfectly simple background, a cat can lose clarity if it blends in. A black cat on a dark couch, a tabby on a similarly patterned rug, a white cat against snow — in each case, the boundary between subject and environment dissolves.

Strong distinction arises from contrast in color, tone, texture, and lighting. A ginger cat on a blue blanket, a dark cat against a sunlit wall, a fluffy cat on a smooth hard surface — these pairings create natural boundaries that the eye follows effortlessly. This quality evaluates the relationship between the cat and what surrounds it, not the cat's appearance in isolation. The same cat can score very differently depending on where it sits.

**Scores high when:** The cat's fur color, tone, and texture contrast sharply with the background, creating a crisp, readable silhouette with clearly defined edges.

**Scores low when:** The cat blends into its surroundings through similar colors, matching tones, low contrast, heavy shadow, or camouflage against a busy pattern.

### 3. Attentional Dominance

Is the cat the most visually compelling element in the entire frame? This goes beyond background simplicity — a scene can be relatively uncluttered and yet contain a single competing element that steals focus. Human faces are especially powerful competitors, as viewers are naturally drawn to them. Bright or unusual objects, other animals, vivid splashes of color, and glowing screens can also act as visual anchors that rival the cat for primacy.

A cat achieves attentional dominance when a viewer would say, without hesitation, that this is a picture of a cat and of nothing else.

**Scores high when:** The cat is the largest, most prominent, and most visually striking element in the image, with nothing else in the frame that could plausibly draw a viewer's eye away from it.

**Scores low when:** Other elements — faces, bright objects, other animals, vivid colors — compete with or outright claim visual primacy over the cat.

## Use Cases

- **Photo platform curation** — Surface the most visually striking cat images by scoring how clearly the cat stands out, rewarding clean compositions regardless of equipment or editing.
- **Editorial filtering** — Quickly narrow thousands of submissions to those where the cat reads unambiguously as the subject, before any human editor reviews them.
- **Photographer feedback** — Provide a learning signal that helps photographers understand how successfully they isolated their subject, revealing which backgrounds, lighting conditions, and compositions produce the clearest results.
- **ML dataset quality gating** — Filter large image corpora to ensure training data contains only images where the cat is the visually dominant subject, reducing noise and improving downstream model performance.

## Important Notes

- This function evaluates **visual clarity**, not aesthetic quality. A technically imperfect photo where the cat stands out clearly will outscore a beautifully composed image where the cat blends into busy surroundings.
- The function expects the image to contain a cat. Results on images without cats are undefined.
- The same cat can receive very different scores in different settings, because focal clarity is a property of the image as a whole — the cat, its background, and the relationship between the two.