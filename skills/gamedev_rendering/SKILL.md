---
name: gamedev_rendering
description: >
  Overlay standar rendering + mastering untuk semua video render-by-code
  (Animatedwithme Three.js, /roblox, /onthel, /motion): scene setup, color
  management, material/lighting/shadow, GLB, terjemahan rasa-visual,
  kamera, game-feel/juice, shader murah, variasi set prosedural, budget
  performa SwiftShader, mastering audio, dan QC gaya playtest. Companion
  overlay seperti /hidup — tidak menggantikan skill host, hanya menambah
  kolom RENDER di scene table dan checklist anti-cacat + Final QC.
---

# Gamedev Rendering + Mastering (/render)

Dibuat 2026-12-24 atas perintah kreator: adaptasi bundle skill gamedev
jadi standar rendering video kita. DIKUNCI kreator 2026-12-25 setelah
still bukti v2 (gerobak warung kopi hujan) dinilai OK: overlay wajib
untuk semua video render-by-code berikutnya, termasuk produksi harian
Animatedwithme mulai Ep.10. Adapted from
gamedev-skills/awesome-gamedev-agent-skills (Apache-2.0), disintesis
ulang dengan kata sendiri untuk video vertikal render-by-code. Skill
sumber: threejs-scene-setup, threejs-materials-lighting,
threejs-gltf-loading, web-game-playtest, game-visuals, camera-systems,
audio-design, game-feel, performance-optimization, shader-programming,
create-game-assets, procedural-gen.

## Command and scope

- Start saat kreator kirim `/render`, minta "naikkan kualitas render /
  lighting / mastering", atau otomatis sebagai overlay tiap produksi
  video render-by-code berjalan (Animatedwithme, /roblox, /onthel,
  /motion, /stickman B2).
- Ini COMPANION OVERLAY seperti /hidup, bukan pipeline pengganti. Skill
  host menjaga semua gate, intake, cast lock, dan aturan ceritanya;
  /render hanya MENAMBAH kolom `RENDER:` di scene table host dan item
  wajib di gate storyboard + Final QC host. Kolom RENDER kosong =
  gate host gagal, sama seperti kolom HIDUP kosong.
- Target teknis tetap: master vertikal **720×1280, 30 fps**, render
  frame-by-frame deterministik `render(t)` di Chromium headless +
  SwiftShader (software rendering, tanpa GPU), frame dipipe ke FFmpeg.
  Semua standar di bawah diukur terhadap target itu, bukan terhadap
  game 60 fps di GPU beneran.
- Prinsip inti: **rasa dulu, teknik kemudian.** Kreator/penonton
  menyebut rasa ("hujan", "cozy", "pasar malam"); tugas skill ini
  menerjemahkannya jadi keputusan lighting/material/partikel yang
  terukur, lalu membuktikannya di still sebelum render penuh.

## 1. Scene setup & color management (threejs-scene-setup)

- Baca versi `three` yang terpasang di project sebelum menulis kode;
  project lama mempertahankan versinya. Pola di skill ini ditulis
  untuk r170+ (lighting fisik default sejak r155 — intensitas tutorial
  lama akan terlalu gelap).
- Renderer: `WebGLRenderer({antialias:true})`, `setPixelRatio(1)`
  selalu di VM ini (pixel ratio >1 = membakar waktu SwiftShader tanpa
  penonton yang melihat bedanya). WebGPU tidak dipakai: headless
  SwiftShader tidak punya backend-nya.
- **Color management dikunci sekali per project, tidak diubah per
  scene:** `renderer.outputColorSpace = SRGBColorSpace` (default),
  `renderer.toneMapping = ACESFilmicToneMapping`,
  `toneMappingExposure` 1.0–1.15. Tone mapping dipilih di still
  pertama lalu dikunci; mengganti kurva di tengah seri = warna cast
  berubah antar-episode.
- Tekstur warna (map, emissiveMap, sprite, face texture) WAJIB
  `tex.colorSpace = SRGBColorSpace`; data map (normal, roughness,
  metalness, alpha mask) tetap linear. Warna pucat/keputihan hampir
  selalu tekstur warna yang lupa di-tag sRGB.
- Kalau pakai EffectComposer: rantai WAJIB diakhiri `OutputPass`,
  kalau tidak tone mapping + konversi sRGB hilang dan gambar jadi
  gelap kusam. Default kita: tanpa composer, efek dibuat di material
  (lebih murah di SwiftShader).
- Pipeline dibuktikan bertahap: mesh `MeshNormalMaterial` dulu (kalau
  itu saja tidak tampil, masalahnya kamera/skala/loading, bukan
  lighting), baru material berlampu.
- State scene = plain object + fungsi `render(t)` murni dari waktu;
  tidak ada `Math.random()` tanpa seed, tidak ada akumulasi delta.
  Frame yang sama harus menghasilkan piksel yang sama di render ulang.

## 2. Material & lighting (threejs-materials-lighting)

- Default `MeshStandardMaterial`. `MeshPhysicalMaterial` hanya untuk
  clearcoat/transmission/sheen yang benar-benar terlihat di frame
  (biaya fragment-nya nyata di SwiftShader). `MeshBasicMaterial`
  hanya untuk unlit yang disengaja: sprite, label, ghost, glow card.
- **Satu sumber bayangan bernama per lokasi** (aturan paten kreator):
  scene table menyebut sumbernya ("lampu meja kanan", "matahari
  pagi dari timur", "lampu jalan"), dan hanya lampu itu yang
  `castShadow`. Lampu lain (fill, hemisphere, point tanpa shadow)
  boleh banyak tapi tidak membuang bayangan kedua yang bertabrakan.
- Rig dasar per lokasi: hemisphere/ambient fill rendah + 1 key
  directional/spot bernama (intensitas key ±2–3 di skala fisik) +
  aksen praktikal (lampu yang terlihat di frame harus benar-benar
  menyinari sekitarnya — lampu menyala tapi ruangan tidak kena
  cahayanya = cacat).
- Shadow: tiga saklar wajib semua nyala (`renderer.shadowMap.enabled`,
  `light.castShadow`, mesh `castShadow`/`receiveShadow`).
  `shadow.mapSize` 1024 default kita (2048 hanya untuk hero close-up),
  frustum shadow camera DIPASANG KETAT ke area main scene — frustum
  kegedean = bayangan kotak-kotak, kekecilan = bayangan terpotong di
  tepi frame.
- **Shadow acne** (garis-garis kotor di permukaan): `shadow.bias`
  kecil negatif (−0.0002 s.d. −0.001) + `shadow.normalBias` 0.02–0.05.
  Bayangan melayang/lepas dari kaki objek = bias kebesaran; turunkan.
- **Contact shadow wajib:** setiap tokoh/prop yang menyentuh tanah
  punya bayangan kontak gelap tepat di titik sentuhnya (dari shadow
  map, atau blob shadow murah: plane gradien radial di bawah kaki).
  Tokoh tanpa contact shadow terbaca melayang — QC fail.
- Environment/IBL: kalau ada HDR, `scene.environment` dari
  PMREMGenerator + `environmentIntensity` diatur eksplisit; tanpa
  HDR, hemisphere fill + envMapIntensity rendah di material glossy.
  Jangan biarkan material metalness>0 tanpa environment — hasilnya
  hitam pekat.
- Roughness bervariasi per permukaan (lantai basah 0.15, kayu 0.7,
  kain 0.95, plastik Roblox 0.35). Semua permukaan roughness sama =
  dunia terasa plastik mainan satu bahan.
- PointLight castShadow dilarang (render scene 6× per lampu).
  Bayangan lampu praktikal dipalsukan dengan blob/gradien.

## 3. Model GLB (threejs-gltf-loading)

- Hanya bila project memakai model GLB (Sculta kit, aset impor).
  Inspeksi dulu sebelum kode loader: daftar mesh, clip animasi,
  ekstensi kompresi (Draco/Meshopt/KTX2), ukuran tekstur. Tiap
  ekstensi kompresi butuh decoder-nya terpasang dari versi three
  yang sama.
- Skala glTF = meter. Log bounding box saat load pertama; model
  raksasa/mikro hampir selalu ekspor centimeter. Normalisasi skala
  di wrapper group, jangan ubah node anak satu-satu.
- Satu `AnimationMixer` per root beranimasi; `mixer.update(dtDetik)`
  tiap frame dari `t` deterministik (bukan jam dinding). Cross-fade
  antar-clip 0.2–0.4 dtk, clip baru di-`reset()` dulu sebelum fade.
- Clone tokoh ber-skeleton pakai `SkeletonUtils.clone` + mixer
  sendiri per clone; `.clone()` biasa berbagi skeleton (semua clone
  bergerak sama / hanya satu yang bergerak).
- Model hitam pekat = material PBR tanpa lampu/environment, bukan
  model rusak. Cek dengan rig lampu standar dulu sebelum menyentuh
  tekstur model.
- Optimasi GLB tidak boleh menghapus nama node yang dipakai kode
  (flatten/join/instance dimatikan untuk node bernama).

## 4. Terjemahan rasa → visual (game-visuals)

Kreator menyebut rasa; kolom RENDER menerjemahkannya. Tabel wajib:

| Rasa yang diminta | Keputusan konkret | Yang dijaga |
|---|---|---|
| Hujan / basah | Ground roughness 0.1–0.25 + env reflection, streak hujan (line/points miring searah angin), cipratan ring kecil di tanah, kabut tipis, langit abu kebiruan, lampu memantul sebagai streak vertikal di tanah basah | Tokoh tetap terbaca; hujan tidak menutupi wajah/subtitle |
| Cozy / hangat | Key 2700–3200K (oranye), fill biru sangat rendah, pool cahaya lokal di sekitar lampu, vignette lembut, partikel debu di berkas cahaya | Kontras wajah tetap; tidak semua frame jadi oranye |
| Pasar malam | Banyak sumber praktikal kecil berwarna (lampu gantung, gerobak), emissive signage, tanah basah memantulkan warna, latar ramai tapi lebih gelap dari subjek | Satu sumber bayangan bernama tetap; warna aksen tidak merebut hero |
| Pagi kampung | Key rendah dari timur (bayangan panjang), hemisphere langit biru pucat, kabut jarak jauh, embun = roughness rendah di daun/tanah | Bayangan panjang tidak menelan tokoh |
| Siang terik | Key tinggi intensitas besar, shadow pendek tajam, saturasi naik sedikit, langit cerah | Highlight tidak clipping putih di wajah |
| Malam desa / horor | Fill sangat rendah biru, satu praktikal (senter/lampu minyak) jadi key, latar jatuh ke gelap berlapis, ambient hidup berhenti sebelum reveal (aturan /hidup) | Siluet tokoh terbaca; gelap bukan hitam pekat rata |
| Berkilau / sparkle | Glint mengikuti sudut pandang di metal/air, motes melayang di cahaya, burst kecil saat momen koleksi | Sparkle menempel ke permukaan/momen, bukan taburan acak |
| Sinematik | Komposisi dulu: sumber cahaya beralasan, kedalaman berlapis (foreground–subjek–latar), nilai gelap-terang terkontrol, siluet fokal | Subtitle zone tetap bersih |

Aturan umum: aksen terang dibatasi ke sedikit titik; latar dibuat
lebih tenang dulu sebelum menaikkan partikel/bloom. Efek diuji di
still DAN gerakan kamera pelan (screen-space effect bisa runtuh saat
kamera bergerak).

## 5. Kamera (camera-systems)

- Rig kamera deterministik dari `t`: posisi = fungsi easing atas
  keyframe shot, bukan fisika. Smoothing follow memakai
  `1 − exp(−rate·dt)` (rate 5–12) atau easing kurva; `lerp(a,b,0.1)`
  per frame dilarang (rasa berubah mengikuti fps render).
- **Push-in** default shot narasi: dolly pelan 5–12% jarak selama
  beat, ease-out, berhenti dengan settle halus. Zoom FOV hanya untuk
  snapZoom/efek sadar, bukan pengganti dolly.
- **Look-ahead:** kamera memimpin arah gerak tokoh ±0.3–0.6 m di
  depan, di-ease supaya ganti arah tidak mencambuk frame.
- **Deadzone:** gerakan mikro tokoh (napas, idle /hidup) tidak
  dikejar kamera; kamera hanya bergerak untuk aksi beat.
- **Shake = trauma model:** nilai trauma 0–1 ditambah saat impact,
  meluruh linear ±1.2/dtk, offset = trauma² × noise halus (sinus
  berjumlah, bukan random per frame — random = buzz statis). Shake
  ditambahkan SETELAH follow, tidak pernah ditulis ke target follow.
  Tier: kecil 0.1–0.2 (langkah/ketuk), sedang 0.3–0.5 (jatuh/
  tabrak ringan), besar 0.7–1.0 (klimaks) — lihat §6.
- **Anti-jitter:** kamera diupdate setelah tokoh bergerak di frame
  yang sama; tidak ada lag satu frame. Micro-drift napas kamera
  (±2–4 px, aturan /hidup) memakai noise seeded berfrekuensi rendah.
- **Framing & safe margin:** hero utuh di dalam frame dengan margin
  aman ≥4% lebar frame di semua sisi di SEMUA frame (termasuk frame
  tengah gerakan) — hero terpotong = QC fail. Zona subtitle bawah
  (±18% tinggi frame) bebas dari aksi penting dan wajah. Kepala tidak
  menempel tepi atas; ruang pandang searah tatapan tokoh.
- Kamera tidak menembus dinding/prop; shot orbit/push melewati set
  dicek di still tengah gerakan, bukan hanya keyframe awal/akhir.
- Cut antar-shot = reset state smoothing (tidak ada slingshot kamera
  mengejar dari shot sebelumnya).

## 6. Game-feel / juice untuk beat video (game-feel)

Juice menerjemahkan event cerita jadi rasa fisik. Tiap beat penting
diberi tier di scene table; bundle-nya konsisten per tier:

| Tier | Event contoh | Bundle |
|---|---|---|
| Kecil | langkah, ketuk, ambil barang kecil | SFX kontak + squash 2–3% / 80 ms, tanpa shake |
| Sedang | jatuh duduk, pintu dibanting, kaget | trauma 0.3–0.5, hit-stop 40–60 ms, partikel 6–12, flash aksen tipis |
| Besar | klimaks, jumpscare, punchline fisik | trauma 0.7–1.0, hit-stop 100–150 ms, partikel 20–40, snapZoom/zoom aksen |

- **Easing wajib untuk semua yang bergerak:** ease-out untuk
  mendarat/settle, `back` overshoot untuk pop (prop muncul, ekspresi
  kaget), ease-in hanya untuk anticipation. Gerakan linear = robot.
- **Anticipation:** sebelum aksi besar ada persiapan berlawanan arah
  80–150 ms (jongkok sebelum lompat, tarik tangan sebelum lempar).
- **Squash & stretch** di visual group saja (rig/collision tidak
  berubah), selalu kembali persis ke skala rest di akhir efek —
  skala yang tidak kembali = drift cacat.
- **Hit-stop:** waktu scene membeku 40–150 ms di frame impact;
  shake decay, subtitle, dan audio berjalan di waktu nyata. Satu
  deadline bersama untuk hit-stop tumpang tindih; tidak pernah
  membeku permanen.
- **Reaction delay** (dari /hidup): reaksi tokoh 0.25–0.4 dtk
  SETELAH stimulus, tidak pernah di frame yang sama.
- Juice rutin tidak boleh menyaingi klimaks: kalau semua beat
  berguncang, tidak ada yang terasa besar. Flash terang besar ≤3×
  per detik (keamanan fotosensitivitas).

## 7. Shader murah untuk SwiftShader (shader-programming)

- Efek yang diizinkan (fragment murah, ≤2 texture sample):
  fresnel rim (tepi tokoh menyala dari lampu belakang), dissolve
  bertepi glow (transisi hantu/mimpi), outline (inverted hull atau
  fresnel tajam), scrolling UV (air mengalir, awan), tint/vignette
  grading, gradien langit.
- Aturan biaya: hindari `discard` di area layar besar (mematikan
  early-depth), hindari branch per-piksel (pakai `mix`/`smoothstep`),
  normalisasi vektor interpolasi di fragment, satu ruang koordinat
  untuk semua vektor lighting, `smoothstep` tidak pernah terbalik
  edge-nya, time uniform dari `t` absolut yang di-wrap (bukan
  akumulasi).
- Shader custom hanya di hero/aksen, tidak pernah di seluruh set.
  Setiap ShaderMaterial baru wajib diukur: render still dengan dan
  tanpa shader, selisih waktu frame dicatat di laporan produksi.
- Raw GLSL = WebGLRenderer saja (sudah default kita).

## 8. Variasi set prosedural (procedural-gen)

- **Satu RNG seeded per produksi**, seed dicatat di scene table;
  child seed terpisah per sistem (layout, prop scatter, cuaca,
  partikel) supaya menambah satu dekorasi tidak mengacak ulang
  layout. `Math.random()` telanjang dilarang di kode render.
- **Aturan variasi lokasi kreator (paten):** setting/lokasi
  diganti-ganti, penonton bosan kalau sama. Per hari produksi
  3 episode = 3 lokasi utama berbeda, maksimal 1 utamanya di dalam
  rumah, minimal 2 outdoor, waktu/cuaca bervariasi, set dibangun
  baru — bukan set lama di-recolor.
- Prop scatter: tabel berbobot per lokasi (warung: galon, bangku,
  spanduk; sawah: pematang, gubuk, burung), penempatan dengan
  jarak minimum antar-prop dan larangan zona (jalur jalan tokoh,
  zona subtitle di layar, depan wajah). Percobaan penempatan
  dibatasi (cap attempts) — loop "sampai muat" dilarang.
- Validasi hasil generate: jalur tokoh bebas rintangan, tidak ada
  prop melayang/tembus tanah, tidak ada dua prop bertumpuk di titik
  yang sama. Seed yang gagal validasi diganti seed turunan, bukan
  diperbaiki manual diam-diam.
- Determinisme adalah fitur: seed sama = set sama, supaya revisi
  satu beat tidak mengubah beat lain.

## 9. Konsistensi aset (create-game-assets)

- Manifest aset per produksi (ASSET-CHECKLIST host): nama, peran,
  ukuran dunia, pivot, sumber/lisensi, status approval. Aset
  placeholder greybox dipisah jelas dari aset produksi.
- Satu aset hero/style target di-approve dulu sebelum keluarga aset
  dibuat; keluarga aset memakai palet, proporsi, arah cahaya, dan
  kepadatan detail yang sama. Batch kecil koheren, bukan prompt
  satu-satu yang drift.
- QA aset di ukuran tampil sebenarnya (720×1280, jarak kamera shot):
  siluet terbaca, skala relatif benar, pivot di titik kontak tanah,
  tekstur tidak pecah/terlalu tajam (shimmer), alpha bersih.
- Tekstur tileable diuji repeat 3×3 sebelum dipakai; seam terlihat =
  perbaiki sumbernya, bukan ditambal di runtime.
- Provenance dicatat: sumber URL/tool, lisensi, catatan generate.
  Aset berhak cipta (tekstur game, logo brand) dilarang — aturan
  Anti Slop host tetap berlaku penuh.

## 10. Budget performa VM (performance-optimization)

Ukur, jangan menebak. Loop-nya: tetapkan budget → ukur baseline →
perbaiki satu bottleneck terbesar → ukur lagi → laporkan angka.

- **Budget waktu frame** dicatat per produksi sebelum render penuh:
  ukur 10 frame representatif (scene terberat) di resolusi internal
  pilihan. Patokan terukur kita: set padat ±1.2 dtk/frame di
  720×1280 penuh. Kalau estimasi total melewati jendela produksi,
  turunkan resolusi internal, bukan memotong isi scene diam-diam.
- **Strategi resolusi internal:** render di 540×960 lalu upscale
  Lanczos ke 720×1280 adalah default untuk set padat; 720×1280
  internal hanya untuk set ringan/hero close-up. Keputusan + alasan
  dicatat di laporan; penonton tidak boleh diberi tahu "full HD"
  kalau internalnya di bawah itu.
- **Draw call:** target <300 draw call per frame untuk set padat.
  Elemen berulang (stud, genteng, tanaman, pagar, partikel statis)
  WAJIB InstancedMesh / merged geometry. Cek `renderer.info.render`
  di still QC: calls, triangles, textures dicatat.
- **Tekstur:** ≤1024 px untuk prop, ≤512 untuk latar jauh; tekstur
  yang sama dipakai ulang, tidak di-load ulang per scene.
- **Partikel:** satu Points/InstancedMesh per sistem (hujan, debu,
  cipratan), update di shader/vertex atau precomputed dari `t` —
  tidak ada alokasi objek per frame di loop render (GC spike =
  frame hitch = gerakan patah di video).
- Shadow map 1024 default; menaikkan ke 2048 harus dibenarkan still
  perbandingan. Lampu castShadow tetap satu (§2).
- Perbaikan performa tidak boleh mengubah look tanpa still
  before/after di ukuran tampil; aksen terang dan siluet tokoh
  dibandingkan, bukan hanya angka ms.

## 11. Mastering audio (audio-design)

- Bus, bukan volume per klip: `Master ← Voice, Music←MusicDuck,
  SFX, Ambience`. Semua sumber masuk bus-nya; tidak ada klip yang
  bypass langsung ke master.
- **Loudness target Shorts/Reels: −14 LUFS integrated (±1),
  true peak ≤ −1 dBTP.** Diukur dari file final dengan
  `ffmpeg -af ebur128=peak=true`, bukan dari meter editor. Dialog
  harus tetap paling depan: kalau loudness tercapai tapi suara
  tenggelam, mix-nya yang salah, bukan targetnya.
- **Ducking:** musik turun 6–10 dB di bawah dialog (sidechain
  compressor threshold ±−30 dB di bus voice, ratio 4:1–8:1, attack
  ≤10 ms, release 300–500 ms) atau automation gain di bus MusicDuck
  mengikuti segmen VO. Release terlalu cepat = musik "bernapas"
  (pumping) — QC fail. Ducking tidak pernah menimpa level dasar
  musik yang sudah dikunci.
- **Variasi SFX:** bunyi berulang (langkah, ketuk, cipratan) memakai
  pool ≥3 varian atau pitch ±3–6% + volume ±2 dB acak seeded;
  tidak ada dua bunyi identik berturut-turut (efek "mesin tembak").
- Ambience bed kontinu per lokasi, crossfade antar-scene satu
  lokasi (aturan /hidup); bed tidak restart per scene.
- Beat musik dan event visual dikunci ke grid waktu audio (detik
  absolut dari timeline VO), bukan ke nomor frame — frame bisa
  berubah resolusi/fps, timeline audio tidak.
- Limiter di master hanya jaring pengaman; clipping yang ditambal
  limiter tetap cacat mix. Tidak ada silence panjang >2 dtk di
  bawah −45 dB kecuali beat hening yang disengaja dan tercatat.

## 12. QC gaya playtest (web-game-playtest)

Buktikan di build yang berjalan, bukan di kode. Urutan wajib:

1. **Storyboard stills sebelum render penuh:** satu still per scene
   dari renderer asli (bukan mockup), disusun contact sheet di
   samping scene table. Still membuktikan: komposisi, sumber
   bayangan bernama, contact shadow, hero utuh + margin, zona
   subtitle bersih, lokasi bervariasi.
2. **Probe angka:** dari still/QC script catat draw calls,
   triangles, jumlah lampu + lampu castShadow, tone mapping aktif,
   tekstur warna tanpa tag sRGB (harus nol), waktu render per frame.
   Angka dan gambar harus sepakat; screenshot hitam dengan probe
   "sukses" tetap gagal.
3. **Contact sheet dari MP4 final** (bukan dari frame render):
   ekstrak frame tiap scene + frame tengah gerakan terberat.
4. **Antar-frame movement check:** frame berurutan per beat —
   langkah kaki sesuai perpindahan (tidak sliding), gerakan mulai
   di kata pemicu narasi, reaksi setelah stimulus, kamera tidak
   jitter/lag.
5. **Subtitle spacing check:** spasi antar-kata utuh, tidak ada kata
   menyatu/terpotong, tidak overlap wajah/aksi, terbaca di ukuran
   HP. Subtitle adalah bagian frame, dicek di frame.
6. **Audio check terukur:** LUFS + true peak dari file final,
   ducking tidak pumping di momen tersibuk, transisi bed mulus.
7. Kegagalan direproduksi dengan seed + `t` yang sama sebelum
   diperbaiki; perbaikan diverifikasi di rute/beat yang sama.

## Aturan paten kreator yang mengikat overlay ini

- **Narasi = visual:** lokasi/waktu, kejadian, tokoh pendukung
  payoff, dan prop bukti yang disebut narasi WAJIB terlihat di
  layar pada beat-nya. Narasi menyebut pasar malam tapi visual
  dapur = fail, sebagus apa pun lighting-nya.
- **Variasi lokasi** (§8): gonta-ganti setting, set baru, waktu/
  cuaca bervariasi. Set sama berulang = penonton bosan = fail.
- **Tokoh pendukung tampil** di layar saat perannya tiba, bukan
  hanya disebut suara.
- **Kejadian terjadi di layar**, tidak dilaporkan setelahnya.
- **Kontak tangan–prop nyata:** tangan menyentuh/memegang prop di
  titik kontaknya (di bawah kotak saat mengangkat, di gagang saat
  menuang), diverifikasi zoom di still.
- **Joint overlap:** leher, bahu, pergelangan, pinggang, pergelangan
  kaki saling tumpang tindih fisik; tidak ada kepala/anggota
  terlepas. Dicek zoom sebelum still dikirim.
- **Subtitle word-spacing integrity** (§12.5).
- **Hero tidak pernah terpotong** frame (§5).
- Bayangan, bentuk, dan lighting adalah standar QC eksplisit
  kreator — bukan hiasan opsional.

## Anti-cacat gate (sebelum render penuh)

Render penuh DILARANG mulai sebelum semua ini hijau di still:

- [ ] Kolom RENDER terisi per beat: rasa → keputusan visual (§4),
      sumber bayangan bernama, tier juice, seed set.
- [ ] Tone mapping + exposure terkunci; tidak ada tekstur warna
      tanpa tag sRGB (probe = 0).
- [ ] Satu lampu castShadow; frustum shadow pas; tidak ada acne /
      bayangan melayang / bayangan terpotong tepi frame.
- [ ] Contact shadow di semua titik sentuh tanah.
- [ ] Hero utuh + margin aman di still awal, tengah, akhir beat.
- [ ] Zona subtitle bersih; tidak ada wajah/aksi penting di sana.
- [ ] Narasi=visual per beat: lokasi, kejadian, tokoh pendukung,
      prop bukti terlihat.
- [ ] Joint overlap + kontak tangan–prop lolos zoom check.
- [ ] Lokasi bervariasi sesuai aturan hari itu; set bukan recolor.
- [ ] Budget frame terukur (10 frame scene terberat); resolusi
      internal diputuskan dan dicatat; draw calls <300.
- [ ] Bus audio terpetakan; segmen VO terukur durasinya; ducking
      terencana per segmen dialog.

## Final QC checklist (dari MP4 final)

- [ ] Contact sheet MP4 final diperiksa mata, bukan hanya probe.
- [ ] Antar-frame: tidak sliding, gerakan di kata pemicu, reaksi
      berdelay, kamera halus tanpa jitter/slingshot.
- [ ] Juice kembali ke rest (skala, trauma 0, hit-stop selesai).
- [ ] Tidak ada frame hitam, freeze tak sengaja, atau hero terpotong
      di frame mana pun yang disampel.
- [ ] Subtitle: spasi utuh, ejaan benar, sinkron, terbaca di HP.
- [ ] Audio: −14 LUFS ±1, true peak ≤−1 dBTP, ducking tidak
      pumping, SFX tidak berulang identik, bed kontinu.
- [ ] Angka produksi dilaporkan jujur: resolusi internal, waktu
      render/frame, draw calls, seed, keterbatasan yang tersisa.

## Kolom RENDER di scene table host

Satu baris per beat, format ringkas:

`RENDER: rasa→keputusan · key light bernama · kamera · tier juice · seed/set`

Contoh: `RENDER: pasar malam basah→ground rough 0.15 + streak lampu
gerobak · key: lampu gantung gerobak Pak Darma · push-in 8% +
look-ahead · tier sedang (jatuh) · seed 2412-pasar`

## Limits and honesty

- Overlay ini menaikkan standar, bukan menjanjikan GPU: SwiftShader
  tetap software rendering. Efek yang tidak muat budget diganti
  padanan murahnya (blob shadow, streak palsu, gradien) dan
  penggantiannya dinyatakan di laporan, tidak disembunyikan.
- Tidak pernah mengklaim resolusi/lighting/efek yang tidak benar-
  benar ada di file final. Laporan delivery menyebut: resolusi
  internal, sumber bayangan, tier juice yang dipakai, LUFS/true
  peak terukur, dan QC yang belum bisa dibuktikan.
- Aturan Anti Slop & Kebijakan Platform skill host berlaku penuh;
  rendering bagus tidak menutupi video templated/kosong.
