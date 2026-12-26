---
name: bedah_video
description: >
  Bedah Objek (/bedah): explainer LANDSCAPE 16:9 render-by-code satu hero
  object/mesin/kendaraan 3D utuh di lingkungan minimalnya, di-orbit kamera
  dan dibedah per bab — hook skala, dimensi garis ukur, bagian luar
  terlabel, mekanisme bergerak, bagian tersembunyi/bawah permukaan,
  cutaway interior dollhouse, recap profil semua label. Label pill +
  garis penunjuk menempel komponen, subtitle terbakar sinkron klausa,
  VO narasi Indonesia, overlay gamedev_rendering wajib, mastering
  -14 LUFS, full posting package, berhenti di approval kreator.
  Started by the /bedah command plus a subject.
---

# Bedah Objek (/bedah)

DIKUNCI kreator 2026-12-26 setelah video full "Mengenal Kapal Tunda"
(landscape 1280×720, 30 fps, 69,6 detik, -13,3 LUFS) dinilai kreator
"OK mantap". Kreator memilih langsung full ±70 detik (bukan proof
15 detik) setelah melihat referensi explainer sejenis; naskah, model,
dan produksi orisinal kita — adaptasi grammar format saja, jangan
menyalin naskah, kalimat, label, atau urutan persis referensi orang
lain.

File benchmark patokan (jangan dihapus, jadi pembanding revisi):
- Video: `~/workspace/projects/kapal-tunda-bedah-landscape/exports/kapal-tunda-bedah-landscape.mp4`
- Thumbnail: `~/workspace/projects/kapal-tunda-bedah-landscape/exports/thumbnail-kapal-tunda.png`
- SRT + posting package: `~/workspace/projects/kapal-tunda-bedah-landscape/exports/`
- QC report + scene table + renderer: `~/workspace/projects/kapal-tunda-bedah-landscape/qc/QC-REPORT.md`, `scene-table.md`, `index.html`

## Pemicu

- `/bedah` + subjek, mis. `/bedah kapal tunda`, `/bedah pesawat
  turboprop`, `/bedah lokomotif diesel`, `/bedah turbin angin`.
- Tanpa subjek: tawarkan 3 subjek objek/mesin/kendaraan yang belum
  pernah dibuat dan bagian-bagiannya visualnya kuat (punya mekanisme
  bergerak + interior yang layak di-cutaway), tunggu pilihan kreator.

## Grammar format (terkunci dari benchmark)

- **Landscape 16:9, master 1280×720, 30 fps, durasi ±60–90 detik.**
  Ini satu-satunya format landscape di suite kita; aturan vertikal
  skill lain tidak berlaku di sini, standar kualitasnya tetap.
- **Satu hero object utuh** — mesin, kendaraan, atau benda teknis —
  dibangun sebagai geometri 3D nyata dari kode (Three.js/WebGL
  headless, render deterministik `render(t)`) di **lingkungan
  minimalnya** (laut untuk kapal, landasan untuk pesawat, rel untuk
  lokomotif). Lingkungan melayani skala dan konteks, bukan jadi
  dunia kedua yang merebut frame.
- **Komponen tidak meledak lepas.** Objek tetap utuh dan berputar
  di-orbit kamera; pembedahan dilakukan lewat urutan bab, label,
  highlight, kamera yang mendekat, dan cutaway — bukan exploded view.
- Urutan bab acuan (sesuaikan isi subjek, jaga logikanya):
  1. **Hook skala** — hero utuh 3/4 + pembanding skala/fungsi di latar
     (kapal kontainer raksasa di belakang kapal tunda), judul besar,
     hook satu kalimat soal kontras ukuran vs tenaga/fungsi.
  2. **Dimensi** — view samping/atas, garis ukur beranimasi menggambar
     panjang/lebar/tinggi, narasi mengaitkan ukuran ke sifatnya
     (lambung lebar-rendah = stabil).
  3. **Bagian luar terlabel** — kamera mendekat ke bagian khas subjek,
     label muncul berurutan menempel komponennya.
  4. **Mekanisme bergerak** — bagian yang bekerja benar-benar bergerak
     di layar pada kata pemicunya (tali winch menegang, radar
     berputar, baling-baling berputar), bukan disebut saja.
  5. **Bagian tersembunyi / bawah permukaan** bila relevan — kamera
     melewati batas yang biasanya tidak terlihat (bawah waterline,
     dalam tanah, balik panel) menunjukkan bagian yang bekerja di
     sana.
  6. **Cutaway interior dollhouse** — sisi objek terbuka (clipping
     plane / panel terangkat) memperlihatkan isi: mesin, tangki,
     generator, kabin/ruang awak, semua terlabel dan terbaca.
  7. **Recap profil** — pull-back ke profil samping utuh, semua label
     bab muncul bersamaan, kalimat penutup orisinal.
- **Sistem teks konsisten sepanjang video:**
  - Kotak judul bab di kiri-atas (disembunyikan di hook bila tabrakan
    dengan judul besar).
  - Label pill putih + garis penunjuk + titik aksen (oranye di
    benchmark) menempel tepat di komponennya, pop masuk pada kata
    pemicu narasi.
  - Garis dimensi beranimasi dengan angka terbaca utuh.
  - Subtitle Indonesia terbakar di bar bawah, sinkron per klausa VO,
    maks 1–2 baris, spasi antar-kata utuh, tidak menutupi hero.
- **Audio:** VO narasi Indonesia (TTS bawaan bila kreator tidak
  menyediakan suara lain — nyatakan apa adanya, bukan suara kreator),
  musik latar pelan ter-ducking di bawah VO, SFX seperlunya yang
  menempel kejadian (tanduk kapal, ratchet winch, gelembung bawah
  air), bed ambience lingkungan kontinu.
- **Tanpa tokoh manusia**, kecuali subjeknya memang menuntut; skala
  ditunjukkan pembanding objek/lingkungan, bukan orang.

## Bedanya dari tetangga

- **/bongkar** (animation_style_packs) = exploded view **vertikal**:
  komponen meledak lepas berlabel lalu rakit kembali. /bedah objeknya
  tetap utuh, landscape, di-orbit + cutaway.
- **/diorama** = satu **dunia mini utuh** dijelajahi kamera aerial.
  /bedah satu objek hero di lingkungan minimal, bukan dunia.
- **/motion** = hero isometric di panggung Kertas Grid + presenter.
  /bedah hero-nya di lingkungan aslinya, tanpa presenter, narasi
  membedah per bab.

## Standar mengikat

- Overlay wajib `gamedev_rendering`: scene/color management, material
  dan lighting, kamera, juice per tier, budget SwiftShader, mastering,
  QC playtest. Kolom RENDER kosong di scene table = gate gagal.
- **Objek harus mirip benda aslinya**: siluet, bagian-bagian,
  material, dan skala terbaca sebagai benda itu (kapal tunda terbaca
  kapal tunda: fender haluan tebal, ban fender berderet, anjungan
  berjendela melingkar, cerobong, tiang radar, winch, bollard,
  railing, nama di lambung terbaca). Mesh padat kaya bertekstur,
  bukan kubus polos / bentuk datar / placeholder. Flat = gagal,
  bukan draft.
- Hero utuh + margin aman ≥4% di semua frame, termasuk frame tengah
  gerakan orbit; zona subtitle bawah bersih dari aksi penting.
- Satu sumber bayangan bernama per lokasi (benchmark: matahari siang
  kanan-atas, satu castShadow), contact shadow/waterline masuk akal
  di titik sentuh hero dengan lingkungannya.
- Label utuh terbaca di ukuran tampil: tidak kepotong tepi frame,
  tidak ketutup komponen lain, garis penunjuk benar-benar menunjuk
  komponen yang disebut. Angka dimensi/spesifikasi tidak boleh
  terpotong.
- **Fakta dan angka diverifikasi.** Dimensi dan spesifikasi yang
  tampil sebagai fakta harus benar untuk subjeknya; angka tipikal/
  ilustratif dinyatakan sebagai ± dan dicatat sifatnya di laporan
  produksi (benchmark: ±30 m × ±10 m adalah ukuran tipikal kapal
  tunda pelabuhan).
- **DELIVERY narasi=adegan** (terkunci kreator 2026-12-25): satu
  klausa narasi = satu bagian terlihat/ter-highlight/bergerak pada
  kata pemicunya; penonton awam paham maksud bab dari gambarnya.
  Dosis host ini: klausa = komponen/label/mekanisme yang disebut
  muncul, ter-highlight, atau bergerak pada katanya. Gate 5 wajib
  tabel bukti `timestamp | klausa narasi | kejadian terlihat |
  sesuai/tidak` dari frame MP4 final + **uji pemahaman bisu**
  (contact sheet tanpa narasi harus bisa diceritakan ulang urutannya).
  Klausa gagal = render ulang beat itu, bukan kompromi lolos.
- Storyboard still per bab dari renderer asli di-QC dulu (contact
  sheet) sebelum render penuh; anti-cacat gate gamedev_rendering
  harus hijau. Cacat benchmark yang ketemu di gate dan wajib dicek
  tiap produksi: bagian tersembunyi ketutup badan objek, cutaway
  kekecilan/gelap, kilau lingkungan jadi blob, tekstur bergaris/UV
  salah, pembanding skala mendominasi frame, papan nama ketutup
  bevel, judul tabrakan kotak bab.
- Mastering **-14 LUFS ±1, true peak ≤-1 dBTP**, diukur dari MP4
  final (ebur128), bukan dari meter editor. Musik ducking tidak
  pumping, VO tetap paling depan.
- Resolusi internal dan budget SwiftShader dicatat jujur. Default
  landscape: internal 960×540 upscale Lanczos ke 1280×720 bila
  budget menuntut; naikkan internal/AA bila scene memungkinkan.
  Tidak mengklaim resolusi yang tidak ada di file final.
- Delivery: **link download** (bukan player in-chat) + full package
  (judul, deskripsi + chapter timestamp, hashtag/tags, thumbnail
  1280×720, SRT, pinned comment, setting upload termasuk label
  konten AI/TTS). Berhenti di approval kreator sebelum posting;
  verifikasi identitas channel tujuan sebelum upload apa pun.

## Intake & gate per produksi

1. Kreator kirim `/bedah` + subjek. Konfirmasi singkat: subjek,
   durasi target, bahasa, channel tujuan bila posting. Varian subjek
   baru boleh langsung full bila kreator memilih (benchmark lahir
   begitu), tetap berhenti di rating sebelum posting/batch.
2. Scene table per bab: visual, narasi per klausa + kata pemicu,
   RENDER (rasa→keputusan, key light bernama, kamera orbit, tier
   juice, seed/set), label/dimensi yang muncul.
3. Storyboard stills + anti-cacat gate. Gagal = perbaiki still dulu.
4. Render penuh, mastering, Final QC dari MP4 final (contact sheet,
   antar-frame movement: orbit halus, mekanisme berputar/bergerak,
   tabel bukti, uji bisu, subtitle, audio terukur).
5. Full package + link download, berhenti di approval kreator.

Gaya turunan yang menyimpang jauh dari grammar ini (mis. vertikal,
presenter, exploded) bukan /bedah lagi: buktikan dulu per
`video_style_proof`, kreator nilai, baru dikunci. Diam bukan approval.

## Limits and honesty

- SwiftShader software rendering: efek di luar budget diganti padanan
  murah dan dinyatakan di laporan. Tidak mengklaim fotorealistik
  atau resolusi yang tidak ada di file final.
- Kekurangan benchmark kapal tunda yang diketahui kreator dan wajib
  diperbaiki produksi berikutnya, bukan diulang: internal 960×540
  AA-off upscale sehingga gambar agak soft dan tepi sedikit
  bergerigi (naikkan AA/resolusi internal bila budget memungkinkan);
  VO TTS bawaan jelas tapi robotik; kabin cutaway terbaca tapi
  mungil (interior jangan mungil — kamera cutaway lebih dekat /
  ruang interior diperbesar); pola tekstur laut berulang terlihat di
  shot lebar (tekstur lingkungan jangan berulang terlihat); objek
  pembanding skala sederhana memang hanya penanda skala, jangan
  sampai mendominasi atau terbaca asal-asalan.
- Anti Slop & kebijakan platform skill host berlaku penuh: subjek,
  naskah, dan model orisinal tiap episode, variasi subjek/palet/
  lingkungan antar-episode agar tidak templated.
