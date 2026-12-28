# motion-graphics

Free video-editing skills for Claude Code. Each skill does one job.

## Skills

| Skill | What it does |
|---|---|
| [`motion-broll`](skills/motion-broll/README.md) | Give it a video and a transcript and it makes motion-graphic B-roll timed to your words. |
| [`object-separation`](skills/object-separation/README.md) | Separates a person, product or hand from the background in a video, on your own computer. |
| [`explainer-high-energy`](skills/explainer-high-energy/README.md) | A 12–20 s hype promo for any product: beat-locked kinetic type and shape transitions. |
| [`explainer-default`](skills/explainer-default/README.md) | A clean 45–90 s product demo: your product's UI rebuilt and filmed up close while it's used. |
| [`explainer-engaging`](skills/explainer-engaging/README.md) | A 10–30 s one-take story: one element travels through your product's workflow. |
| [`sound-effects`](skills/sound-effects/README.md) | Adds real sound effects timed to the beat and measured, so it doesn't sound like cheap beeps. |

> **Want the full course?** I teach my entire AI video editing process step by step in my community: **[Join Bart's AI Workshop on Skool](https://www.skool.com/barts-ai-workshop-4507/about)**

## Install

```
npx skills add Barty-Bart/motion-graphics
```

Pick the skills you want. It works in Claude Code and other agents that read skills. Or copy a skill's folder from `skills/` into `.claude/skills/`.

## Examples

### motion-broll

<p align="center"><img src="docs/demo-cutaway.gif" width="80%" alt="Motion B-roll cutaway timed to speech"></p>

[Full guide →](skills/motion-broll/README.md)

### object-separation

<p align="center"><img src="docs/object-separation.gif" width="80%" alt="Original footage beside the same footage with the speaker separated onto a new background"></p>

[Full guide →](skills/object-separation/README.md)

### explainer-high-energy

<p align="center"><img src="docs/explainer-high-energy.gif" width="80%" alt="A brief turning into a hype promo"></p>

[Full guide →](skills/explainer-high-energy/README.md)

### explainer-default

<p align="center"><img src="docs/explainer-default.gif" width="80%" alt="A brief turning into a clean product demo"></p>

[Full guide →](skills/explainer-default/README.md)

### explainer-engaging

<p align="center"><img src="docs/explainer-engaging.gif" width="80%" alt="A brief turning into a one-take product story"></p>

[Full guide →](skills/explainer-engaging/README.md)

### sound-effects

<p align="center"><img src="docs/sound-effects.gif" width="80%" alt="A silent clip, then the same clip with sound effects"></p>

[Full guide →](skills/sound-effects/README.md)

## Included skill packs

### Motion Graphics Skill Pack — Charlie Hills (MIT)

15 code-driven motion design skills from [`charlie947/motion-graphics-skills`](https://github.com/charlie947/motion-graphics-skills) (MIT — licence in [`third_party_licenses/`](third_party_licenses/charlie947-motion-graphics-skills-LICENSE.txt)). Each frame is HTML/CSS/JS rendered to MP4.

| Skill | What it does |
|---|---|
| [`vox-explainer`](skills/vox-explainer/SKILL.md) | 30–60 s Vox-style documentary explainer in code: torn paper, halftone, condensed type, motion on twos. |
| [`animated-chart`](skills/animated-chart/SKILL.md) | Animated charts and data reveals. |
| [`apple-launch-film`](skills/apple-launch-film/SKILL.md) | Apple-style product launch film. |
| [`brand-intake`](skills/brand-intake/SKILL.md) | Turns a brand into a reusable design system for motion. |
| [`launch-video`](skills/launch-video/SKILL.md) | Product launch video. |
| [`loop-cover`](skills/loop-cover/SKILL.md) | Seamless looping cover / hero animation. |
| [`milestone-reveal`](skills/milestone-reveal/SKILL.md) | Milestone / number reveal. |
| [`model-showdown`](skills/model-showdown/SKILL.md) | Side-by-side comparison video. |
| [`motion-brief-writer`](skills/motion-brief-writer/SKILL.md) | Writes the motion brief. |
| [`motion-effects`](skills/motion-effects/SKILL.md) | Library of motion effects (with `references/effects.md`). |
| [`motion-prompt-writer`](skills/motion-prompt-writer/SKILL.md) | Writes prompts for motion generation. |
| [`newsletter-promo`](skills/newsletter-promo/SKILL.md) | Newsletter / promo spot. |
| [`reel-export`](skills/reel-export/SKILL.md) | Exports vertical reels. |
| [`reference-to-motion`](skills/reference-to-motion/SKILL.md) | Recreates a reference video's motion in code. |
| [`title-sequence-3d`](skills/title-sequence-3d/SKILL.md) | 3D title sequence. |

### Remotion Agent Skills — Remotion (Remotion License)

14 official agent skills from [`remotion-dev/remotion`](https://github.com/remotion-dev/remotion/tree/main/packages/skills) (`packages/skills`, v4.0.552), for making videos as React code. Remotion's licence is in [`third_party_licenses/remotion-LICENSE.md`](third_party_licenses/remotion-LICENSE.md) (free for individuals and companies up to 3 people; larger companies need a company licence).

`remotion-best-practices` · `remotion-create` · `remotion-captions` · `remotion-docs` · `remotion-elements` · `remotion-interactivity` · `remotion-license` · `remotion-maps` · `remotion-markup` · `remotion-multimedia` · `remotion-render` · `remotion-saas` · `remotion-studio` · `remotion-upgrade` — each skill is a folder in [`skills/`](skills/) with a `SKILL.md`. To use them you need Node.js and a Remotion project (`npx create-video@latest`); inside a project, `npx remotion skills add` installs the same skills. This repository only carries the skill instructions.

### Paper collage, cutout & tactile editing packs (MIT / Apache-2.0)

More told-in-paper skills — torn paper, die-cut photo stickers, tape, stamps, halftone, hard-shadow stickers and physical motion — plus the HyperFrames base and helpers they read. Licences are in [`third_party_licenses/`](third_party_licenses).

| Skill | What it does | Source · licence |
|---|---|---|
| [`hyperframes`](skills/hyperframes/SKILL.md) | Base skill for HyperFrames (HTML rendered to video): render contract, work loop, frame presets. Read first by the HyperFrames skills below. | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) · Apache-2.0 |
| [`hyperframes-cli`](skills/hyperframes-cli/SKILL.md) | HyperFrames CLI: scaffold, check frames, edit timeline, preview, render, share. | heygen-com/hyperframes · Apache-2.0 |
| [`media-use`](skills/media-use/SKILL.md) | Gets or makes any media (music, SFX, images, cutouts, grades) for a HyperFrames video. | heygen-com/hyperframes · Apache-2.0 |
| [`style-sampling`](skills/style-sampling/SKILL.md) | Makes a new episode in a proven style (e.g. Collage Explainer) on your topic. | heygen-com/hyperframes · Apache-2.0 |
| [`hyperframes-tactile-collage`](skills/hyperframes-tactile-collage/SKILL.md) | Tactile paper-collage style system: warm paper, cutout layers, ink marks, tape, stamps, notebook diagrams, physical motion. | [audrey-560/hyperframes-tactile-collage](https://github.com/audrey-560/hyperframes-tactile-collage) · MIT |
| [`hyperframes-cinematic-caption`](skills/hyperframes-cinematic-caption/SKILL.md) | Designed cinematic captions: hero words as ordered mixed-case stacks around the subject. | [audrey-560/hyperframes-cinematic-caption](https://github.com/audrey-560/hyperframes-cinematic-caption) · MIT |
| [`paper-collage`](skills/paper-collage/SKILL.md) | DIY scrapbook / mixed-media stop-motion kit: torn paper labels, die-cut photo stickers, crumpled grid paper, three example scenes, storyboard generator. | [rafiimanggala/paper-collage-skill](https://github.com/rafiimanggala/paper-collage-skill) · MIT |
| [`vox-paper-collage-skill`](skills/vox-paper-collage-skill/SKILL.md) | Vox-style paper-cutout explainer workflow: independent layers for subjects and props, front/back occlusion, semantic camera (docs in Chinese). | [junjieliu879-hub/vox-paper-collage-skill](https://github.com/junjieliu879-hub/vox-paper-collage-skill) · MIT |
| [`paper-collage-promo`](skills/paper-collage-promo/SKILL.md) | Remotion template for paper-collage promos: torn edges, halftone dots, hard-shadow stickers, 120 BPM beat cut (docs in Chinese). | [Dayword/paper-collage-skill](https://github.com/Dayword/paper-collage-skill) · MIT |
| [`motion-graphics`](skills/motion-graphics/SKILL.md) | Remotion motion-graphics skill: official-asset research preflight, reference selection, build authorisation. | [Liamrjohnston/remotion-motion-graphics-skill](https://github.com/Liamrjohnston/remotion-motion-graphics-skill) · MIT |
| [`cinematic-camera`](skills/cinematic-camera/SKILL.md) | Continuous-scene Remotion camera system. | Liamrjohnston/remotion-motion-graphics-skill · MIT |
| [`article-highlights`](skills/article-highlights/SKILL.md) | Editorial Remotion article inserts with layered highlights. | Liamrjohnston/remotion-motion-graphics-skill · MIT |
| [`terminal-inserts`](skills/terminal-inserts/SKILL.md) | Restrained Remotion terminal inserts. | Liamrjohnston/remotion-motion-graphics-skill · MIT |
| [`kinetic-typography`](skills/kinetic-typography/SKILL.md) | Kinetic typography: split-text reveals, stagger by char/word/line, variable weight, text on a path — CSS, GSAP, Framer Motion, Remotion. | [iart-ai/kinetic-typography-skills](https://github.com/iart-ai/kinetic-typography-skills) · MIT |

The HyperFrames skills need Node.js (`npx hyperframes`); the Remotion ones need a Remotion project. Demo videos/previews from those repositories were left out to keep this repo light; the skill instructions, templates and references are intact.

## Edit Labs AI — paper-collage video plugin

[`edit-labs-ai/`](edit-labs-ai/README.md) is a skill pack for vertical paper-collage videos (1080×1920, 24 fps). Each skill is a folder with a `SKILL.md`; they share the local engine in `edit-labs-ai/motor/` and the rules in `edit-labs-ai/REGRAS.md` (so `CLAUDE_PLUGIN_ROOT` = `edit-labs-ai/`).

| Skill | What it does |
|---|---|
| [`explicador-vox`](edit-labs-ai/skills/explicador-vox/SKILL.md) | 30–60 s Vox-style explainer with voice: paper collage, 12 qps stepped motion, camera beats, captions, measured sound, local render. |
| [`colagem-camadas`](edit-labs-ai/skills/colagem-camadas/SKILL.md) | Layered paper collage that lifts registered layers to show what is inside a body, object, planet or machine. |
| [`colagem-historia`](edit-labs-ai/skills/colagem-historia/SKILL.md) | Short history-curiosity reel without voice: old paper, real period photos and a red pen line that measures and traces. |
| [`motion-arquivo`](edit-labs-ai/skills/motion-arquivo/SKILL.md) | Narrated archive-paper documentary style: 10 qps, every spoken word becomes an event on screen. |
| [`motion-vox`](edit-labs-ai/skills/motion-vox/SKILL.md) | Editorial motion graphics and burned-in captions over a talking head or podcast clip. |
| [`corte-viral`](edit-labs-ai/skills/corte-viral/SKILL.md) | Turns long podcasts, interviews and lives into vertical 9:16 clips. |
| [`decupagem-inteligente`](edit-labs-ai/skills/decupagem-inteligente/SKILL.md) | Edits raw footage end to end in gated phases (F0–F7): retakes, silence cuts, audit, motion plan, captions, master. |
| [`time-motion`](edit-labs-ai/skills/time-motion/SKILL.md) | Four parallel agents (references, motion director, insets, sound) prepare an edit; assembling needs the invideo connector. |
| [`edit-labs-ai`](edit-labs-ai/skills/edit-labs-ai/SKILL.md) | Entry point: picks the right style and walks the project from brief to delivery. |

To use it, point your agent at the plugin root `edit-labs-ai/` (in OpenCode: `"skills": ["./edit-labs-ai/skills"]`, with `edit-labs-ai/` as the plugin root). It needs `ffmpeg` and Python 3.10–3.12; the render engine lives in `edit-labs-ai/motor/colagem/`. Fonts: Inter (OFL). Image and sound licences of each project live in that project's `CREDITOS.md`.

## Licence

MIT. Geist fonts: SIL Open Font License. Icon paths adapted from Lucide (ISC). Sound effects in `skills/sound-effects/sfx/`: CC0 1.0 (see that skill's [`LICENSES.md`](skills/sound-effects/LICENSES.md)). Sound-pass method by Vox ([@Voxyz_ai](https://x.com/Voxyz_ai/status/2109358372873183564)); full credits are in each skill's README.
