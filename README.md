# Muse Video Skills

A suite of production skills for **Muse**, the personal AI agent — battle-tested workflows for producing vertical short-form videos (YouTube Shorts / TikTok / Reels) end-to-end with code-driven pipelines: Three.js 3D scenes, Canvas 2D line art, Remotion motion graphics, and presenter-replacement edits.

Each skill is a self-contained playbook (a `SKILL.md`, some with a `skill.yaml`) that tells Muse exactly how to run one video format: a coded intake checklist the creator answers with short codes, a scene table, locked characters and voices, camera grammar, layered quality checks, and a ready-to-post delivery package.

> Catatan singkat (Bahasa Indonesia): Ini kumpulan skill produksi video untuk agen AI personal Muse. Setiap folder adalah satu format video lengkap dengan checklist, tabel scene, dan cek kualitasnya. Silakan adaptasi path, webhook, dan aset ke setup kamu sendiri.

## Snippets — 8-second previews

Too busy to watch the full examples? Each snippet below is an 8-second highlight cut from one of the showcase productions — the full videos live in the [Showcase](#showcase--real-productions-made-with-these-skills-contoh-hasil-nyata) section.

https://github.com/user-attachments/assets/941c1ceb-19d6-469b-8908-ac5614f09a68

https://github.com/user-attachments/assets/b9169ac3-3b6d-4483-9329-c9391a276170

https://github.com/user-attachments/assets/c995368c-cb64-48e7-8cbf-6ad2100082f6

https://github.com/user-attachments/assets/77db1f2c-dfe1-4eed-89a1-bb6eaede3516

https://github.com/user-attachments/assets/40996adc-c3bd-44f7-8f16-f45b1eaf41df

https://github.com/user-attachments/assets/70ec8414-d6bb-4667-a39b-19ef3327014d


## Documentation / Dokumentasi

📖 **Full usage guide (Bahasa Indonesia): [docs/PANDUAN.md](docs/PANDUAN.md)** — how to get and install these skills in Muse, how to use each command step by step (with example conversations), what you must adapt to your own setup, the shared quality system, and an FAQ/troubleshooting section.

## The skills

| Command | Skill folder | What it makes |
|---|---|---|
| `/roblox` | `skills/roblox_video/` | Roblox-style 3D vertical videos (Three.js): first-person POV narration + voiced dialog, locked blocky cast, 8 themes |
| `/stickman` | `skills/stickman_video/` | Stickman videos drawn entirely with code (Canvas 2D) in two modes: B1 minimal line art on paper, or B2 filled card characters in a coloured layered world with bold 1–3-word captions and a never-still camera |
| `/motion` | `skills/motion_graphics_video/` | Motion-graphics explainers in Remotion: kinetic typography, original SVG vectors, a locked mascot presenter, five approval gates |
| `/onthel` | `skills/onthel_video/` | Onthel-style 3D videos: Indonesian small-town world, human-proportioned low-poly riders on detailed classic bicycles |
| `/hidup` | `skills/hidup_video/` | "Living World" overlay for any of the other skills: breathing/blinking characters, a world that moves on its own, living sound, prop-state continuity |
| `/gantipresenter` | `skills/video_presenter_replacement/` | Edits an uploaded video: replaces the on-camera presenter with a 3D animated mascot streamer, Indonesian dub + burned-in subtitles |
| `/color-pencil` | `skills/color_pencil_video/` | Colored-pencil-on-paper videos drawn with code: jittered strokes, hatched fills, line-boil animation |

## Showcase — real productions made with these skills (contoh hasil nyata)

One best example per skill, all produced end-to-end with the exact playbooks in this repo:

| Production | Skill(s) | Format | What it demonstrates |
|---|---|---|---|
| ["Ada yang Ikut Jaga di Pos Ronda" — Part 1](examples/roblox-ikut-jaga-part1.mp4) | `/roblox` | 55.0s · 720x1280 · 30fps | The opener of a 3-part village-horror series: first-person POV narration with voiced dialog, locked character voices, kinetic sticker captions, mandatory theme music |
| ["Penjaga Terakhir" — Part 3 of the same series](examples/hidup-ikut-jaga-part3.mp4) | `/roblox` + `/hidup` | 56.5s · 720x1280 · 30fps | The /hidup overlay's first full application on top of /roblox: breathing and blinking, reaction delays, living night ambience, props that keep their state across beats |
| [Pos Ronda stickman test v2](examples/stickman-pos-ronda-v2.mp4) | `/stickman` | 29.12s · 720x1280 | A minimal line-art night-watch story drawn purely with code, shot with the 2D camera system (wide / medium / close-up / macro) |
| ["Cara Membuat Motion Grafis"](examples/motion-cara-membuat-motion-grafis.mp4) | `/motion` | 99.47s · 1080x1920 | A full-resolution motion-graphics explainer: locked mascot presenter, kinetic typography, word-by-word sticker subtitles, all five approval gates |
| [Onthel village-ride test](examples/onthel-keliling-kampung.mp4) | `/onthel` | 10.0s · 720x1280 | A leisurely ride through a village to terraced rice fields: detailed spoked-wheel bicycle with synced pedals and legs, game-style follow camera |
| [PhoneBot presenter replacement](examples/gantipresenter-phonebot.mp4) | `/gantipresenter` | 58.4s | An existing talking-head video re-edited: presenter replaced by the animated 3D mascot streamer, Indonesian dub + burned-in subtitles, verified frame-by-frame with zero presenter leakage |
| — | `/color-pencil` | — | No example yet — the newest skill; its first production is still pending |

> **Honest note:** one example video per skill **is included in this repo** under [`examples/`](examples/) — click a production title above to watch it. Full production outputs and working files are not kept here; media files are excluded elsewhere by design (see `.gitignore`). The skills are the recipes; these productions are what came out of them.

## The shared quality system

All skills share one quality stack, developed from real production failures:

0. **Gate System (all skills)** — every skill runs five named approval gates adapted to its own pipeline (checklist/intake → assets & character → scene table **with storyboard images** → production → final QC). No gate is skipped or auto-approved; the user answers APPROVE, REVISE, or REGENERATE at each one. Exception: `/motion`'s storyboard gate presents a single preview image instead of a per-scene storyboard sheet, because its stage is the same static shot in every scene.
1. **Asset Gate** — before any scene table or render, a per-video `ASSET-CHECKLIST.md` lists every needed asset item-by-item as present/missing; every missing item is built and verified on a read-back still *before* rendering. No more "rendered already, turns out X doesn't exist".
2. **Isaac Check** — anti-"looks AI" discipline: one locked character identity (never a guessing sheet), the reference image wins over contradicting text, and every beat names its camera as *angle · lens · light* — "cinematic" is not a camera spec.
3. **Send Check** — materials, light, camera: no flat colours (every material gets noise/dirt/roughness variation), light must bounce (key + sky + coloured bounce fill), camera at eye level looking *into* the space.
4. **HIDUP overlay** — life lives between the big actions: breath and blink cycles, reaction delay, ambient world motion, a breathing camera, three layers of living sound, and props that remember their state.

Plus standing rules across the suite: theme-matched background music is mandatory (CC0 or synthesised only), kinetic per-word sticker subtitles with no background panel, honest QC that separates technical checks from actually watching the result, and a ready-to-post package (title, description, hashtags) with every finished video.

## Install

1. Clone this repo.
2. Copy the skill folders you want from `skills/` into your own Muse custom-skills directory (e.g. `~/workspace/custom-skills/`).
3. Ask Muse to use them — e.g. send `/roblox <your title>` in chat and Muse will run the skill's intake checklist.

For the complete walkthrough — verification steps, per-skill usage, adaptation checklist, and troubleshooting — read the Indonesian guide: **[docs/PANDUAN.md](docs/PANDUAN.md)**.

## Adapt it to your setup

These skills were written for one creator's pipeline, then sanitised for release. Before using them, adapt:

- **Paths** — project/asset paths are generic placeholders (`projects/…`, `assets/…`, `tools/…`); point them at your own folders.
- **Webhooks** — delivery can optionally POST a finished video to your own automation (the skills use an n8n webhook, shown as `<YOUR_N8N_WEBHOOK_URL>`); set your own URL and payload schema, and keep the "ask before sending" rule.
- **Characters, voices, brand assets** — the cast names, TTS voice profiles, and mascot references inside the skills are the original creator's content; replace them with your own.

## Contributing

Contributions are very welcome.
These skills reflect only my current ability and knowledge — and I don't come from a video editing background. I built them by learning as I went.
So if you can make them better — fix something, improve a workflow, or add what is missing — please feel free to fork this repo, play around, and open a pull request.

Let's learn together.

## License

MIT — see [LICENSE](LICENSE).

---

Built with Muse.
