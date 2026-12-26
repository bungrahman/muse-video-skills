# Muse Video Skills

A suite of production skills for **Muse**, the personal AI agent — battle-tested workflows for producing vertical short-form videos (YouTube Shorts / TikTok / Reels) end-to-end with code-driven pipelines: Three.js 3D scenes, Canvas 2D line art, Remotion motion graphics, flat 2D storybook animation, photorealistic ASMR nature clips, miniature-cooking videos, tilt-shift miniature-effect videos, presenter-replacement edits, miniature full-build construction ASMR, code-rendered low-poly diorama worlds, and a landscape object-dissection explainer. The suite currently contains **seventeen skills**.

Each skill is a self-contained playbook (a `SKILL.md`, some with a `skill.yaml`) that tells Muse exactly how to run one video format: a coded intake checklist the creator answers with short codes, a scene table, locked characters and voices, camera grammar, layered quality checks, and a ready-to-post delivery package.

> Catatan singkat (Bahasa Indonesia): Ini kumpulan skill produksi video untuk agen AI personal Muse. Setiap folder adalah satu format video lengkap dengan checklist, tabel scene, dan cek kualitasnya. Silakan adaptasi path, webhook, dan aset ke setup kamu sendiri.

## Snippets — 8-second previews

Too busy to watch the full examples? Each snippet below is an 8-second highlight cut from one of the showcase productions (the original thirteen skills have showcase examples; the newest ones, `/mini-cooking`, `/tilt-shift`, `/tinybuild`, and `/diorama`, are linked as files below the embedded previews) — the full videos live in the [Showcase](#showcase--real-productions-made-with-these-skills-contoh-hasil-nyata) section.

https://github.com/user-attachments/assets/941c1ceb-19d6-469b-8908-ac5614f09a68

https://github.com/user-attachments/assets/b9169ac3-3b6d-4483-9329-c9391a276170

https://github.com/user-attachments/assets/c995368c-cb64-48e7-8cbf-6ad2100082f6

https://github.com/user-attachments/assets/77db1f2c-dfe1-4eed-89a1-bb6eaede3516

https://github.com/user-attachments/assets/40996adc-c3bd-44f7-8f16-f45b1eaf41df

https://github.com/user-attachments/assets/70ec8414-d6bb-4667-a39b-19ef3327014d

https://github.com/user-attachments/assets/f478d780-4e5c-44d5-8bf4-7a78f4a80ef7

https://github.com/user-attachments/assets/f43171c6-4734-4574-bc92-f58d6904c7d7

https://github.com/user-attachments/assets/f3262a7f-762d-42eb-8bb8-ec93cd3d0d93

https://github.com/user-attachments/assets/381e187e-c10b-4b87-8393-1d6cdd00f095

https://github.com/user-attachments/assets/d1f73b98-7f92-4590-a1a6-3b33f95ff88b

https://github.com/user-attachments/assets/2d5c245c-57fa-4b9c-9d4a-a61b0eda6ea7

https://github.com/user-attachments/assets/98c749ce-de13-4dd4-b400-fa975ad501a4

## Documentation / Dokumentasi

📖 **Full usage guide (Bahasa Indonesia): [docs/PANDUAN.md](docs/PANDUAN.md)** — how to get and install these skills in Muse, how to use each command step by step (with example conversations), what you must adapt to your own setup, the shared quality system, and an FAQ/troubleshooting section.

## The skills

| Command | Skill folder | What it makes |
|---|---|---|
| `/roblox` | `skills/roblox_video/` | Roblox-style 3D vertical videos (Three.js): first-person POV narration + voiced dialog, locked blocky cast, locked dense-set standard (ROBLOX PADAT — blocky plastic + studs, three layered depth planes, realistic textures are a QC fail), locked cinematography standard (SINEMATOGRAFI REVISI — POV camera with slow push-in, main subject as frame hero, mandatory body reaction, light that changes with emotion, shot tempo shortening toward the peak), locked character-movement standard (GERAKAN TOKOH SESUAI NARASI — movement per beat starts on its narration trigger word, real walk rig, sliding/generic movement fails QC, antar-frame movement check), 8 themes; Padat set kits/props built with Sculta (declarative object factory, watertight GLB; mass studs stay InstancedMesh), locked per-character voice-library cast (VOICE LIBRARY CAST — eight characters, eight distinct Indonesian library voices with locked speeds, Edge TTS superseded), locked camera-emotion dictionary (KAMUS KAMERA EMOSI — pull-back/pan-tracking/tilt-up/crash zoom/Hitchcock zoom/crane-up chosen by narration emotion, starting on its trigger word, hard-spice moves rationed, antar-frame QC) |
| `/stickman` | `skills/stickman_video/` | Stickman videos drawn entirely with code (Canvas 2D) in two modes: B1 minimal line art on paper, or B2 filled card characters in a coloured layered world with bold 1–3-word captions and a never-still camera, locked camera-emotion dictionary (KAMUS KAMERA EMOSI — camera move chosen by narration emotion on its trigger word) |
| `/motion` | `skills/motion_graphics_video/` | Motion-graphics explainers in Remotion: kinetic typography, a locked mascot presenter, five approval gates, locked MOTION LOOP + HERO LOWPOLY standard (seamless loop — circular script, first frame = highlight poster the last frame returns to, periodic music; final hero spec 2026-12-18: a dense, rich true-3D isometric hero object per scene built as real geometry — not an AI-generated image — standing unwrapped on the Kertas Grid stage with a soft ground shadow and floating label chips, free periodic hero animation (blob/rotate/float), never cropped in any frame; flat/painterly/AI-generated hero is a QC fail; kinetic typography and all other /motion rules unchanged; hero objects built with Sculta — Sculta-Pipe to watertight GLB, Three.js keeps stage/camera/animation) |
| `/onthel` | `skills/onthel_video/` | Onthel-style 3D videos: Indonesian small-town world with a locked rich-environment standard (textured, layered sets — only rider/bike stay stylized), human-proportioned low-poly riders on detailed classic bicycles; bicycle + town kit built with Sculta (watertight GLB) plus mandatory Three.js procedural texture/grain, locked camera-emotion dictionary (KAMUS KAMERA EMOSI — tracking/pan/crane dominant, chosen by narration emotion) |
| `/hidup` | `skills/hidup_video/` | "Living World" overlay for any of the other skills: breathing/blinking characters, a world that moves on its own, living sound, prop-state continuity |
| `/gantipresenter` | `skills/video_presenter_replacement/` | Edits an uploaded video: replaces the on-camera presenter with a 3D animated mascot streamer, Indonesian dub + burned-in subtitles |
| `/color-pencil` | `skills/color_pencil_video/` | Colored-pencil-on-paper videos drawn with code: jittered strokes, hatched fills, line-boil animation |
| `/storybook` | `skills/storybook_2d_flat_video/` | Flat 2D storybook videos: pastel palette, rounded simple shapes, locked cute characters, visual symbols, cross-sections and time-lapse growth, karaoke subtitles, five gates |
| `/asmr` | `skills/asmr_video/` | Photorealistic ASMR clips in phone-recording style — rain is just one trigger category, alongside six other nature-sound families (ocean waves, river/waterfall, morning forest, campfire, rice-field wind, village night), tapping/soap-cutting, and cooking sounds: Indonesian village and nature scenes, no text, natural trigger audio with no music, camera movement that follows the title's meaning, batch production with frame+audio QC |
| `/mini-cooking` | `skills/miniature_cooking_video/` | Photorealistic miniature-cooking videos: ALL cooking equipment is toy-sized mini, ingredients stay real original size beside it as scale reference, oversized ingredients enter as small cut pieces shown beside the whole ingredient, eggs are cracked into a normal bowl then spooned in, liquids go through a tiny spoon first, cooking steps follow the real recipe order, and the dish is only served in its dish at the very end once fully cooked; five gates, per-step segment production, final-frame QC |
| `/tilt-shift` | `skills/tilt_shift_video/` | Tilt-shift miniature-effect videos: a village, city, market or harbour from a high angle made to look like a toy model — one thin sharp band following the main subject, smooth graduated blur above and below, saturation raised like model paint, slow push-in, an original-vs-tilt-shift comparison still as QC proof, plus a shift mode for architecture perspective correction; five gates |
| `/tinybuild` | `skills/tiny_builds_video/` | Miniature full-build construction ASMR: any tiny building (kampung house, mountain cabin, lighthouse, bakery, workshop) built from an empty plot to a lived-in payoff in 60–80s, eight stage-per-cut segments (site/materials, foundation, floor/frame, walls, roof frame, roof cover, details/fixtures, landscaping/payoff), giant-hands scale cue, a locked continuity bible across segments, mandatory visible causality (a lamp lights only after fixture installed, power connected, and switch pressed; same for fire and water), natural contact-synced ASMR audio with no music or narration, RME Gate A–H QC with honest NOT_VERIFIABLE audio sync |
| `/diorama` | `skills/diorama_video/` | Low-poly 3D diorama worlds rendered 100% locally with code (zero video-generation quota, zero AI image/video): one whole miniature world — dam, bridge, volcano, harbour, Indonesian landmark — explored by an aerial pan/zoom camera following the narration (history → construction → finished → function → today), locked dense-and-rich object standard (layered varied trees, subdivided terraced terrain with grain, detailed buildings with road markings, railings, lamps, lit windows and cables, soft water glints instead of bright tiles, shadows, closed world edges; plain/simple objects are a QC fail), /motion-style kinetic word-pop title, word-by-word sticker subtitles, small fact pills, and no bottom-right watermark text, locked camera-emotion dictionary aerial edition (KAMUS KAMERA EMOSI — crane/pull-back/push-in/pan only; crash zoom and Hitchcock zoom banned); five approval gates |
| `/kolase` `/bongkar` `/gamejadul` `/simrumah` | `skills/animation_style_packs/` | Four own-named animation style packs at a real-3D bar: Kolase Fakta (archive-desk collage, pop-up map, red string), Bongkar Tuntas (exploded view of a real object with intact numbered labels), Misi Kampung (dense jadul low-poly 3D + mission HUD), Sim Rumah Tangga (cutaway house filling the frame + needs bars); objects must resemble the real thing, dense rich textured mesh, storyboard anti-defect gate |
| `/bedah` | `skills/bedah_video/` | Landscape 16:9 object-dissection explainers rendered with code: one whole 3D hero object/machine/vehicle in its minimal environment, orbited and broken down chapter by chapter — scale hook, animated dimension lines, labelled exterior parts, moving mechanisms, hidden/below-surface parts, dollhouse cutaway interior, all-labels profile recap; pill labels with leader lines pinned to components, burned-in Indonesian subtitles synced to narration clauses, objects must resemble the real thing (dense rich textured mesh), storyboard anti-defect gate, -14 LUFS mastering |
| `/render` | `skills/gamedev_rendering/` | Rendering + mastering overlay for every code-rendered video: Three.js scene/color management, one named shadow source, contact shadows, camera grammar, game-feel juice tiers, seeded set variation, SwiftShader performance budget, -14 LUFS mastering with ducking, playtest-style QC |
| (style proof) | `skills/video_style_proof/` | Prove a new/adapted style with one short example at the full locked quality bar for the creator to rate before it is locked, batched, or posted; flat placeholders are a failed proof |

## Showcase — real productions made with these skills (contoh hasil nyata)

One best example per skill, all produced end-to-end with the exact playbooks in this repo:

| Production | Skill(s) | Format | What it demonstrates |
|---|---|---|---|
| ["Ada yang Ikut Jaga di Pos Ronda" — Part 1](examples/roblox-ikut-jaga-part1.mp4) | `/roblox` | 55.0s · 720x1280 · 30fps | The opener of a 3-part village-horror series: first-person POV narration with voiced dialog, locked character voices, kinetic sticker captions, mandatory theme music |
| [Roblox Padat night-watch test](examples/roblox-padat-pos-ronda.mp4) | `/roblox` | 5.25s · 720x1280 · 30fps | The locked ROBLOX PADAT set standard: blocky plastic world with studs, dense three-layer village street (night-watch post, small shop, utility poles, laundry, empty house), cinematic light and living background motion — dense, not textured |
| ["Penjaga Terakhir" — Part 3 of the same series](examples/hidup-ikut-jaga-part3.mp4) | `/roblox` + `/hidup` | 56.5s · 720x1280 · 30fps | The /hidup overlay's first full application on top of /roblox: breathing and blinking, reaction delays, living night ambience, props that keep their state across beats |
| [Pos Ronda stickman test v2](examples/stickman-pos-ronda-v2.mp4) | `/stickman` | 29.12s · 720x1280 | A minimal line-art night-watch story drawn purely with code, shot with the 2D camera system (wide / medium / close-up / macro) |
| ["Cara Membuat Motion Grafis"](examples/motion-cara-membuat-motion-grafis.mp4) | `/motion` | 99.47s · 1080x1920 | A full-resolution motion-graphics explainer: locked mascot presenter, kinetic typography, word-by-word sticker subtitles, all five approval gates. (Produced before the MOTION LOOP + HERO LOWPOLY standard — seamless loop + dense rich true-3D isometric hero per scene, final hero spec 2026-12-18 — which now governs new /motion productions) |
| [Onthel rich-set village ride](examples/onthel-keliling-kampung.mp4) | `/onthel` | 5.2s · 720x1280 · 30fps | The locked SET KAYA PENUH standard: textured warung with readable signage, tile-roof houses, laundry, utility poles, detailed palms and bunded rice fields with real rice clumps — only the rider/bike stay stylized, living-world ambient motion throughout |
| [PhoneBot presenter replacement](examples/gantipresenter-phonebot.mp4) | `/gantipresenter` | 58.4s | An existing talking-head video re-edited: presenter replaced by the animated 3D mascot streamer, Indonesian dub + burned-in subtitles, verified frame-by-frame with zero presenter leakage |
| [Layangan Pertama di Kampung Senja](examples/color-pencil-layangan-pertama-kampung-senja.mp4) | `/color-pencil` | 31.7s · 720x1280 | Colored-pencil-on-paper drawn entirely with code: jittered multi-pass strokes, directional hatching, paper grain and line boil; a village kid's first kite falls, nearly hits a fence, then dances in the dusk sky |
| [Benih Kecil Jadi Pohon Raksasa](examples/storybook-benih-kecil-jadi-pohon-raksasa.mp4) | `/storybook` | 29.5s · 720x1280 | Flat 2D pastel storybook: locked cute seed character grows through rain, a labelled soil/root cross-section and time-lapse into a giant tree, karaoke subtitles, loop-friendly falling seed ending |
| [Mendaki Gunung Singgalang hujan deras](examples/asmr-mendaki-singgalang-hujan-deras.mp4) | `/asmr` | 10.0s · 720x1280 | First-person POV hiking a muddy rainforest trail in heavy rain: title-driven camera movement, matched rain physics (splashes and ripples in puddles), no text, no people, natural rain ASMR audio, frame+audio QC |
| [Nasi goreng miniature cooking](examples/miniature-cooking-nasi-goreng.mp4) | `/mini-cooking` | 15.0s · 720x1280 · 30fps | Real-size ingredients beside a toy-sized stove, small cut pieces sauteed in the tiny wok, egg spooned from a normal bowl, rice spooned from a normal plate, soy sauce dripped via a tiny spoon, served only at the end with a whole prawn cracker as the final scale contrast |
| [Kampung jadi maket (tilt-shift)](examples/tilt-shift-kampung-maket.mp4) | `/tilt-shift` | 8.0s · 720x1280 · 30fps | An Indonesian village from above turned into a moving toy model: buses, cars, motorcycles and people really move through the thin sharp band on the road, graduated blur above and below, raised saturation |
| [Tiny Kampung House by the Lake](examples/tiny-builds-lake-house.mp4) | `/tinybuild` | 72.0s · 720x1280 · 24fps | The skill's first full build: staked empty plot, foundation posts, floor and frame, woven bamboo walls, roof frame, thatch layers, door/window and an unlit lantern with battery connected, then landscaping, the switch pressed before the lantern lights, and a fisherman figurine placed by hand on the dock as a fish jumps; eight hard-cut stages, giant hands, natural ASMR, Gate A–H QC PASS_WITH_NOTES |
| [Bendungan Cirata diorama prototype v3](examples/diorama-bendungan-cirata.mp4) | `/diorama` | 5.0s · 720x1280 · 24fps | The skill's locked prototype: a whole code-rendered low-poly dam world (~248k static triangles) — teal reservoir with soft sun glint, terraced grassy dam wall with road markings, railings and street lamps, intake tower, spillway, powerhouse with lit windows, transmission towers with cables, 620 layered trees, floating fish cages, boats and moving vehicles — aerial camera orbiting and zooming in, /motion-style kinetic word-pop title, word-by-word sticker subtitles synced to Indonesian TTS narration, fact pill, clean bottom-right corner, rendered locally with zero generation quota |
| [Kolase Fakta proof](examples/kolase-bukti-5detik.mp4) | `/kolase` | 5s · 720x1280 · 30fps | Archive-desk collage at the real-3D bar: torn textured paper layers, pop-up map, 3D red string drawing the route, highlighter, ARSIP FAKTA stamp; creator-approved proof 2026-12-25 |
| [Bongkar Tuntas proof](examples/bongkar-bukti-5detik.mp4) | `/bongkar` | 5s · 720x1280 · 30fps | A real 3D phone exploding into screen, chip board, battery and camera module with intact numbered labels (5.000 mAh readable), then reassembling; framing revised so the hero fills the frame; creator-approved proof 2026-12-25 |
| [Misi Kampung proof](examples/gamejadul-bukti-5detik.mp4) | `/gamejadul` | 5s · 720x1280 · 30fps | Jadul low-poly 3D: a runner hauling a water gallon through a dense kampung street (warung, motorbike, brick/tile houses), mission HUD with objective panel, wanted stars and radar; the first proof the creator approved as the standard for the other packs |
| [Sim Rumah Tangga proof](examples/simrumah-bukti-5detik.mp4) | `/simrumah` | 5s · 720x1280 · 30fps | Cutaway house filling the frame width, character cooking at a real stove, crystal marker, needs bars and cursor; framing revised so the house is the hero; creator-approved proof 2026-12-25 |
| ["Mengenal Kapal Tunda" — Bedah Objek](examples/bedah-kapal-tunda.mp4) | `/bedah` | 69.6s · 1280x720 · 30fps | The suite's first landscape format: one whole code-rendered 3D tugboat in open sea, orbited and dissected in eight chapters — scale hook against a container-ship giant, animated dimension lines (±30 m × ±10 m), bow/tire fenders, winch with a rope that visibly tightens, 360° wheelhouse with rotating radar, twin propellers in nozzles below the waterline, dollhouse cutaway interior (twin diesels, generator, fuel tank, crew cabin), all-labels profile recap; pill labels with leader lines, burned-in Indonesian subtitles, -13.3 LUFS; creator chose the full build over a proof and approved it 2026-12-26 ("OK mantap"), locking `/bedah` |

> **Honest note:** one example video per skill **is included in this repo** under [`examples/`](examples/) — click a production title above to watch it. Full production outputs and working files are not kept here; media files are excluded elsewhere by design (see `.gitignore`). The skills are the recipes; these productions are what came out of them.

## The shared quality system

All skills share one quality stack, developed from real production failures:

0. **Gate System (all skills)** — every skill runs five named approval gates adapted to its own pipeline (checklist/intake → assets & character → scene table **with storyboard images** → production → final QC). No gate is skipped or auto-approved; the user answers APPROVE, REVISE, or REGENERATE at each one. Exception: `/motion`'s storyboard gate presents a single preview image instead of a per-scene storyboard sheet, because its stage is the same static shot in every scene.
1. **Asset Gate** — before any scene table or render, a per-video `ASSET-CHECKLIST.md` lists every needed asset item-by-item as present/missing; every missing item is built and verified on a read-back still *before* rendering. No more "rendered already, turns out X doesn't exist".
2. **Isaac Check** — anti-"looks AI" discipline: one locked character identity (never a guessing sheet), the reference image wins over contradicting text, and every beat names its camera as *angle · lens · light* — "cinematic" is not a camera spec.
3. **Send Check** — materials, light, camera: no flat colours (every material gets noise/dirt/roughness variation), light must bounce (key + sky + coloured bounce fill), camera at eye level looking *into* the space. One locked exception: `/roblox` replaces the materials point with ROBLOX PADAT — flat plastic + studs + dense three-layer sets, because realistic textures stop reading as Roblox.
4. **HIDUP overlay** — life lives between the big actions: breath and blink cycles, reaction delay, ambient world motion, a breathing camera, three layers of living sound, and props that remember their state.

5. **Anti Slop & Platform Policy (all skills)** — every video needs its own idea and story angle (no same-template-new-title), facts are checked before the script locks with the honest twist included, and QC gates must pass before anything ships. Platform rules (YouTube reused/inauthentic content and equivalents): no reuploads or compilations of other people's work, no copyrighted assets (unlicensed music, game textures/assets, fake brand logos — CC0/licensed/synthesised only), real variation across a slate/series so it never reads as templated mass production, AI-info/AI-generated disclosure labels enabled when the platform requires them, and no empty clickbait in title/thumbnail/first frame. Checked in internal QC before sending, including full-auto slates; if in doubt, fix it or report it — never ship a violation.

6. **Delivery Narasi = Adegan (narration = scene, narrated skills)** — one narration clause = one literal event visible in the picture, starting on its trigger word; the story chain runs normal → anomaly → character reaction that translates the meaning → physical proof → meaning revealed → consequence, so a first-time viewer understands the scene from the image, not just the voice-over. Motion direction is judged on the viewer's screen (growing = advancing, shrinking = retreating): a retreat that matters to the story uses a side 3/4 shot so it never reads as advancing toward camera, and inter-frame QC checks screen direction + scale change, not just stepping feet. Gate 3 storyboards show each clause's event; Gate 5 QC proves it with a timestamp | clause | visible event | pass/fail table from the final MP4 plus a mute comprehension test (a contact sheet without narration must retell the meaning). A failed clause means re-rendering that beat, never a written-off compromise. Dose varies per host (element/number/hero in `/motion`, fact pill + frontal zoom in `/diorama`, component/label highlight in the style packs, full character+scene standard in `/roblox`, `/stickman`, `/onthel`); `/hidup` carries it as an overlay reference.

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
