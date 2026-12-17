# Motion skills setup

Skills for making short motion videos live in `.claude/skills/`, so every Claude Code session in this repo loads them.

## Installed skills

| Source | Skills |
|---|---|
| heygen-com/hyperframes @ 284a3a8 | hyperframes, hyperframes-cli, hyperframes-registry, reverse-any-video, media-use, style-sampling, slideshow |
| charlie947/motion-graphics-skills @ 229022e | brand-intake, reference-to-motion, motion-brief-writer, motion-prompt-writer, motion-effects, animated-chart, milestone-reveal, launch-video, title-sequence-3d, newsletter-promo, model-showdown, loop-cover, apple-launch-film, reel-export, vox-explainer |
| anthropics/skills @ c82f95b | frontend-design |
| greensock/gsap-skills @ aed9cfd | gsap-core, gsap-timeline, gsap-plugins, gsap-utils, gsap-scrolltrigger, gsap-performance, gsap-react, gsap-frameworks |
| LottieFiles/motion-design-skill @ d77a9fc | motion-design |
| elevenlabs/skills @ 0b96c47 | sound-effects, music |

Each source repo's licence applies to its skill files. To update, re-copy the skill folders from the newest version of each repo.

## Folders

- `references/`: 3 to 5 screenshots or screen recordings of videos and sites whose look you like
- `icons/`: your own icons (transparent PNG, 1024 × 1024, one object per image)
- `final/`: finished videos, saved with a version number, never overwritten

## Tools

- Node.js, Python and ffmpeg: already in the cloud environment (Node 22, Python 3.13, ffmpeg 6.1).
- ElevenLabs: optional, for generated sound effects and music. It is connected to this cloud session already.

## Next steps

1. Put references in `references/`, then ask Claude: "Study each reference frame by frame and write MOTION.md" (or run the brand-intake skill).
2. Make a 5-second test with the prompt on page 5 of the kit.
