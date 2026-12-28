# Motion Design Resources

A code-first motion design toolkit for interaction designers, design-system teams, creative developers and AI coding agents. Use it to prototype UI motion, build explainers, create product launch films and render video from code.

[Back to Design Resources](../README.md) · Repository links checked 28 December 2026

## 1. Animation engines and UI motion

| Repository | Best for |
| --- | --- |
| [Anime.js](https://github.com/juliangarnier/anime) | Lightweight JavaScript timelines, staggered animation, SVG, DOM and object animation. |
| [GSAP](https://github.com/greensock/GSAP) | Precise sequencing, scroll-driven motion, SVG and text animation. |
| [Motion](https://github.com/motiondivision/motion) | React and JavaScript UI transitions, layout animation, springs and gestures. |
| [Motion Primitives](https://github.com/ibelick/motion-primitives) | Reusable animated React interface components. |

## 2. AI coding-agent skills

| Repository | Best for |
| --- | --- |
| [GSAP AI Skills](https://github.com/greensock/gsap-skills) | Official guidance for coding agents on GSAP timelines, plugins, integration and performance. |
| [Motion AI Kit](https://github.com/motiondivision/ai-kit) | Animation documentation, spring generation and agent guidance; some features require Motion+. |
| [Remotion Agent Skills](https://github.com/remotion-dev/skills) | Official agent workflows for generating and reviewing videos with Remotion. |
| [Motion Graphics Skill Pack](https://github.com/charlie947/motion-graphics-skills) | Agent skills for creating code-rendered motion graphics and launch videos. |
| [Awesome Motion Design Agent Skills](https://github.com/frankxai/awesome-motion-design-agent-skills) | Community-maintained catalog and workflows for UI motion, video and animation quality reviews. |

## 3. Code-driven video, explainers and 3D

| Repository | Best for |
| --- | --- |
| [Remotion](https://github.com/remotion-dev/remotion) | React-based programmatic video, reusable compositions and data-driven films. |
| [Motion Canvas](https://github.com/motion-canvas/motion-canvas) | TypeScript-based animated diagrams, educational content and explainer videos. |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | HTML/CSS-based animated compositions and video rendering for agent workflows. |
| [Three.js](https://github.com/mrdoob/three.js) | Browser-based 3D animation, cameras, lighting and immersive scenes. |

## 4. Vector animation and interactive assets

| Repository | Best for |
| --- | --- |
| [Lottie Web](https://github.com/airbnb/lottie-web) | Play Lottie/Bodymovin vector animation JSON on the web. |
| [dotLottie Web](https://github.com/LottieFiles/dotlottie-web) | Web players for Lottie and dotLottie assets with interactive controls. |
| [Rive Web Runtime](https://github.com/rive-app/rive-wasm) | Interactive vector animation, state machines and responsive UI motion. |

## 5. Video editing and delivery

| Repository | Best for |
| --- | --- |
| [OpenCut](https://github.com/OpenCut-app/OpenCut) | Editing and assembling video content. |
| [Mediabunny](https://github.com/Vanilagy/mediabunny) | JavaScript media processing, encoding and conversion. |
| [FFmpeg](https://github.com/FFmpeg/FFmpeg) | Video inspection, encoding, resizing and final delivery. |

## Choose a stack by outcome

| Design challenge | Suggested stack |
| --- | --- |
| Design-system microinteractions | Motion or Anime.js; reuse motion tokens and patterns. |
| Product website or scroll narrative | GSAP + GSAP AI Skills. |
| AI assistant states and feedback | Motion or Rive; make status changes understandable without animation. |
| Service blueprint or AI workflow animation | Motion Canvas or Remotion. |
| Product launch and portfolio films | Remotion or HyperFrames + FFmpeg. |
| Interactive illustration | Rive or dotLottie Web. |
| 3D visual storytelling | Three.js + GSAP. |

## Motion design workflow

1. Define what the motion communicates: a state change, spatial relationship, emphasis or narrative.
2. Storyboard the key states and timing. Establish reusable durations, easing and spring tokens.
3. Select an engine appropriate to the deliverable, rather than adding multiple animation libraries by default.
4. Prototype and iterate; test subtle and reduced-motion alternatives.
5. Review accessibility (including `prefers-reduced-motion`), keyboard interactions and performance on representative devices. Do not use animation as the sole carrier of essential information.
6. For video, render a short preview, review representative frames and transitions, then export and inspect the final file.

## Using these repos

The collection links to the upstream repositories instead of copying their source. This preserves attribution, allows access to current documentation and avoids maintaining duplicated code. To inspect any project locally, use `git clone` with its repository URL plus `.git`. Review licensing and dependency/agent-skill security before installing or using any resource in commercial work. Some libraries or features have specific commercial terms or paid tiers; this collection does not assert that every resource is free or open source under an OSI-approved license.

## Source note

Inspired by Prakhar Saxena / Altair AI Solutions' screenshot of a post titled “12 repos for motion design.” Anime.js is explicitly identifiable; the central overlay obscures much of the other eleven cards. GSAP-related tooling and other motion/video resources are included based on the visible fragments and research, supplemented by related repositories. This is a verified curated collection of 19 upstream repositories, not a confirmed transcription of the original twelve.
