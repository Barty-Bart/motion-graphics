---
name: Tactile Paper Collage
styleAuthority: presentation
---

# Design specification

## Intent

Turn each narrative beat into one legible physical metaphor assembled from paper, ink, and restrained editorial typography. Keep supplied media recognizable and preserve approved identity assets.

## Semantic color roles

```css
:root {
  --tpc-paper: #f3e8cc;
  --tpc-sheet: #fffaf0;
  --tpc-ink: #25231f;
  --tpc-primary: #3159c8;
  --tpc-signal: #d95b45;
  --tpc-spark: #e2b93f;
  --tpc-resolve: #58aa8d;
  --tpc-shadow: rgba(37, 35, 31, 0.22);
}
```

These are neutral defaults, not a mandatory brand palette. Remap accents to approved brand colors while retaining contrast and semantic roles. Keep paper and sheet surfaces warm enough to read as physical media and dark enough against pure white platform chrome.

## Type

- Handwritten emphasis: Permanent Marker, short phrases only.
- Operational copy and captions: Courier Prime Bold.
- Display statements: an approved heavy sans-serif already present in the project, otherwise a strong local sans-serif fallback.

## Geometry

- Ink outlines: 3-6px at a 1080px short edge.
- Resting rotation: normally within `-5deg` to `5deg`.
- Paper shadows: one consistent down-right direction.
- Texture: low-contrast grain, dots, fibers, or ruled lines; never over load-bearing copy.
- One hero object per beat; supporting objects must explain sequence, evidence, grouping, or state.

## Layout modes

- `behind-subject`: graphic plates below a transparent speaker and captions above.
- `direct-overlay`: bounded paper objects in stable negative space over intact footage.
- `full-frame`: paper world owns the beat when footage is absent or unhelpful.

## Approved entities

Record retained logos, exact copy, semantic brand colors, protected source UI, and identity constraints here before implementation.

## Motion

Use placed, drawn, passed, opened, stacked, checked, and stamped actions. Keep entrances short, hierarchy obvious, and all render-critical motion deterministic and seek-safe.
