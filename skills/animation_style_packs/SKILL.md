---
name: animation_style_packs
description: >
  Empat style pack animasi vertikal render-by-code bernama sendiri:
  /kolase Kolase Fakta (meja arsip kertas, peta pop-up, benang merah),
  /bongkar Bongkar Tuntas (exploded view komponen nyata berlabel),
  /gamejadul Misi Kampung (3D low-poly jadul + HUD misi), dan
  /simrumah Sim Rumah Tangga (rumah cutaway + kristal + bar kebutuhan).
  Semua di standar 3D real gamedev_rendering: objek mirip benda aslinya,
  mesh padat kaya bertekstur, storyboard gate, narasi=visual, mastering
  -14 LUFS, full posting package, berhenti di approval kreator.
---

# Animation Style Packs (/kolase /bongkar /gamejadul /simrumah)

DIKUNCI kreator 2026-12-25. Riwayat bukti: empat contoh 5 detik versi
flat ditolak kreator ("jelek banget gag real"); /gamejadul direvisi
jadi 3D real dan di-approve sebagai patokan standar; tiga gaya lain
direvisi naik ke standar itu (framing /bongkar + /simrumah diperbaiki
sekali lagi setelah QC internal), lalu ketiganya di-approve kreator
("OK mantap"). Adaptasi teknik/grammar visual dari
artemnovitckii/claude-animation-skills (MIT) dengan nama, tokoh, dan
produksi sendiri — tanpa brand/logo sumber.

File bukti patokan (jangan dihapus, jadi pembanding revisi):
- /kolase: `~/workspace/projects/style-packs-contoh-5detik/kolase-v2/contoh-kolase-v2-5detik.mp4`
- /bongkar: `~/workspace/projects/style-packs-contoh-5detik/bongkar-v2-revframing/contoh-bongkar-v2-revframing-5detik.mp4`
- /gamejadul: `~/workspace/projects/style-packs-contoh-5detik/gamejadul-v2/` (patokan pertama yang di-approve)
- /simrumah: `~/workspace/projects/style-packs-contoh-5detik/simrumah-v2-revframing/contoh-simrumah-v2-revframing-5detik.mp4`

## Standar bersama (mengikat semua pack)

- Overlay wajib: `gamedev_rendering` (scene, material/lighting/shadow,
  kamera, juice, budget SwiftShader, mastering audio, QC playtest) dan
  `video_style_proof` untuk gaya/varian baru. Kolom RENDER kosong =
  gate gagal.
- **Objek harus mirip benda aslinya**: siluet, bagian-bagian, material,
  dan skala terbaca sebagai benda itu. Mesh padat kaya bertekstur,
  bukan kubus polos / bentuk datar / placeholder. Proof cepat yang
  flat = proof gagal, bukan draft.
- Master vertikal 720×1280, 30 fps, render deterministik `render(t)`
  Three.js/WebGL headless; resolusi internal dan budget frame dicatat
  jujur (default set padat 540×960 upscale Lanczos).
- Satu sumber bayangan bernama per lokasi, contact shadow di semua
  titik sentuh, hero utuh + margin aman ≥4% di semua frame, zona
  subtitle bawah bersih.
- Narasi = visual: lokasi/waktu/cuaca, kejadian, tokoh pendukung, dan
  prop bukti yang disebut narasi terlihat di layar pada beat-nya.
  Kejadian terjadi di layar, kontak tangan–prop nyata, joint overlap.
- Lokasi gonta-ganti antar-episode/batch; set dibangun baru, bukan
  recolor. Waktu/cuaca bervariasi dan terlihat.
- Storyboard still per shot dari renderer asli di-QC dulu (contact
  sheet) sebelum render penuh; anti-cacat gate gamedev_rendering
  harus hijau. Final QC dari MP4 final: contact sheet, antar-frame
  movement, subtitle spacing utuh, audio -14 LUFS ±1 / true peak
  ≤-1 dBTP terukur dari file final.
- Delivery: link download (bukan player in-chat) + full package
  (judul, deskripsi, hashtag/tags, thumbnail, SRT, pinned comment,
  setting upload). Berhenti di approval kreator sebelum posting;
  verifikasi identitas channel tujuan sebelum upload apa pun.
- Gaya/varian baru di luar empat pack ini: buktikan satu contoh dulu
  di standar penuh, kreator nilai, baru dikunci/dibatch. Diam bukan
  approval.

## DELIVERY NARASI = ADEGAN (terkunci kreator 2026-12-25)

Standar ini dikunci kreator 2026-12-25 setelah sebuah video bukti lolos penilaian kreator:
penonton awam harus paham maksud adegan dari gambarnya, bukan cuma
mendengar narasinya. Ia mengikat aturan lama yang sudah ada di skill
ini — standar bersama pack ini (narasi = visual, storyboard anti-cacat) dan overlay gamedev_rendering — bukan menggantikannya dan bukan menumpuk duplikat;
bila poin di bawah sudah diatur seksi lama, seksi lama itu yang
dirujuk. Aturan terkunci host menang bila bentrok.

1. **Satu klausa narasi = satu kejadian harfiah terlihat.** Kejadian
   mulai pada kata pemicunya; setiap kata kerja narasi wajib
   benar-benar terjadi di gambar, bukan reaksi generik atau diagram
   statis yang berdiri sendiri.
2. **Rantai maksud untuk penonton awam:** normal → anomali/perubahan
   → reaksi tokoh menerjemahkan arti → bukti fisik → makna terungkap
   → akibat/penutup. Narasi menjawab satu pertanyaan penonton per
   kalimat: apa yang terjadi, kenapa aneh/penting, buktinya mana,
   artinya apa. Tanpa simbol/metafora yang butuh tafsir; satu-satunya
   misteri yang boleh tersisa adalah pilihan/pertanyaan penutup,
   bukan maksud cerita.
3. **ARAH BACA LAYAR.** Arah gerak dinilai dari layar penonton:
   membesar = maju, mengecil = mundur, menyamping = menjauh/mendekat.
   Gerak menjauhi ancaman/sumber tidak boleh searah kamera sampai
   terbaca maju (dan sebaliknya) — pelajaran cacat video bukti:
   klausa "mundur satu langkah" terbaca maju karena tokoh menghadap
   kamera dan bergerak menjauhi ancaman searah kamera. Untuk
   mundur/mendekat yang penting secara cerita pakai shot samping 3/4
   (ancaman di satu sisi frame, tokoh melangkah ke sisi lain) atau
   staging setara yang arahnya tidak ambigu. QC strip antar-frame
   wajib memeriksa arah + perubahan skala di layar, bukan cuma kaki
   melangkah/bob/posisi dunia 3D.
4. **Suara dan reaksi sesuai peran.** Tokoh bersuara sesuai peran
   cerita (dialog tokoh tidak diganti narator tunggal); reaksi
   wajah/badan terbaca besar saat konflik; punggung tokoh hanya
   singkat dan disengaja (beat hening), bukan babak konflik.
5. **Prop payoff dan cahaya.** Bukti/temuan/pengungkapan dapat
   insert frontal utuh tanpa penghalang, terbaca di ukuran HP
   (aturan frontal zoom yang sudah ada tetap berlaku); cahaya/glow
   lahir tepat di sumbernya (bohlam/lampu/senter), tidak menempel di
   badan tokoh; caption maks 2 baris dan kosong saat beat hening.
6. **Dosis, bukan kewajiban tiap video:** beat hening terencana
   sebelum pengungkapan (musik duck/out, tokoh membeku, push-in
   pelan) dan penutup pengulangan motif gambar pembuka boleh dipakai
   bila cerita membutuhkannya.
7. **Gate 3 + Gate 5.** Gate 3 storyboard: tiap klausa narasi punya
   still kejadiannya, bukan cuma suasana. Gate 5 QC: tabel bukti
   `timestamp | klausa narasi | kejadian terlihat | sesuai/tidak`
   dari frame MP4 final, plus strip antar-frame untuk gerak penting;
   plus **UJI PEMAHAMAN BISU** — contact sheet tanpa narasi harus
   bisa diceritakan ulang maksudnya oleh yang tidak tahu naskah.
   Klausa yang gagal = render ulang beat itu; tidak boleh ditulis
   sebagai kompromi lolos.
8. **Dosis host ini:** klausa = komponen/label/bagian yang disebut narasi muncul atau ter-highlight pada katanya (komponen /bongkar, rute/bukti /kolase, objektif/aksi /gamejadul, kebutuhan/aksi /simrumah); arah baca layar berlaku untuk gerak tokoh/kamera di pack yang punya tokoh.

## /kolase — Kolase Fakta

Explainer fakta/sejarah/geografi di meja arsip nyata.
- Grammar: kertas bertekstur robek berlapis, foto/dokumen, peta
  pop-up 3D, benang merah 3D menggambar rute, pin, stabilo menyorot
  kata kunci, stempel (mis. ARSIP FAKTA), klip kertas, kaca pembesar.
- Kamera: top-down miring di atas meja, push-in ke detail bukti,
  pan mengikuti benang merah. Frame penuh meja arsip, tidak ada
  bidang kosong.
- Beat: hook pertanyaan di kertas → bukti dibuka satu-satu → rute/
  hubungan digambar benang → stabilo kesimpulan → stempel penutup.
- Teks di kertas/peta terbaca utuh di ukuran HP; tidak ada label
  kepotong tepi frame.

## /bongkar — Bongkar Tuntas

Exploded view benda nyata per komponen, lalu merakit kembali.
- Grammar: hero benda (HP, motor, pompa, dll) 3D beneran memenuhi
  frame, meledak jadi lapisan/komponen nyata (layar, board ber-chip,
  baterai, modul kamera, sekrup) dengan label bernomor + garis
  penunjuk, highlight bergilir per komponen, lalu assemble balik.
- Label utuh terbaca termasuk angka/spesifikasi (mis. "5.000 mAh"
  tidak boleh ketutup layer lain); pita label tidak kepotong kanan.
- Tidak ada bidang kosong besar di bawah/samping hero; hero adalah
  subjek frame di semua fase exploded.
- Beat: benda utuh → pertanyaan "di dalamnya ada apa" → exploded
  bertahap per komponen + fungsi → rakit kembali → kesimpulan.

## /gamejadul — Misi Kampung

3D low-poly jadul rasa game konsol lama, misi kampung Indonesia.
- Grammar: dunia kampung padat (warung, rumah bata/genteng
  bertekstur, motor parkir detail, tiang listrik, pohon, papan tanda
  terbaca), tokoh berproporsi menjalankan misi fisik (antar galon,
  kejar ayam, dll), debu langkah, bayangan sore.
- HUD wajib: panel objektif "MISI: ...", bintang wanted, radar/
  minimap, caption sticker terbaca utuh (tidak kepotong kiri-kanan),
  penutup "MISI SELESAI".
- Gerakan tokoh sesuai narasi: lari/angkat/lempar mulai di kata
  pemicu, walk/run rig nyata (ayun lengan-kaki berlawanan + bob),
  sliding = QC fail. Kamera follow + look-ahead, deadzone idle.
- Low-poly adalah gaya permukaan, bukan alasan set kosong: kepadatan
  prop dan tekstur tetap standar gamedev_rendering.

## /simrumah — Sim Rumah Tangga

Rumah cutaway dua ruang, tokoh menjalani rutinitas, UI kebutuhan.
- Grammar: rumah 3D cutaway (dapur + ruang keluarga) memenuhi lebar
  frame, perabot nyata bertekstur (kompor, kulkas, sofa, meja),
  tokoh masak/bersih-bersih dengan kontak tangan–prop, kristal di
  atas kepala tokoh aktif, bar kebutuhan (lapar/energi/sosial),
  kursor klik memilih aksi, gelembung pikiran.
- Rumah hero memenuhi frame; pita rumput/latar kosong menyusut jadi
  strip tipis, ujung atap tidak kepotong tepi frame, panel kebutuhan
  utuh terbaca, tokoh tidak mungil.
- Beat: kebutuhan turun (bar merah) → kursor memilih aksi → tokoh
  menjalankan aksi di ruangan yang benar → bar naik → momen hangat/
  lucu penutup.

## Intake & gate per produksi

1. Kreator kirim command + judul/ide. Konfirmasi singkat: pack,
   durasi target, bahasa, tokoh (cast lock seri bila ada), channel
   tujuan bila posting.
2. Scene table per beat: visual, narasi, RENDER (rasa→keputusan,
   key light bernama, kamera, tier juice, seed/set), HUD/label.
3. Storyboard stills + anti-cacat gate. Gagal = perbaiki still dulu.
4. Render penuh, mastering, Final QC dari MP4 final.
5. Full package + link download, berhenti di approval kreator.

## Limits and honesty

- SwiftShader software rendering: efek di luar budget diganti padanan
  murah dan dinyatakan di laporan. Tidak mengklaim fotorealistik
  manusia atau resolusi yang tidak ada di file final.
- Kekurangan bukti patokan yang diketahui kreator: pita "BATERAI
  Li-ion" /bongkar ketutup sebagian di kanan; ujung atap /simrumah
  kepotong tepi frame. Produksi berikutnya wajib memperbaiki dua itu,
  bukan mengulanginya.
- Anti Slop & kebijakan platform skill host berlaku penuh.
