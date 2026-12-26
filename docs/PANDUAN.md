# Panduan Penggunaan — Muse Video Skills

Panduan lengkap berbahasa Indonesia untuk mendapatkan, memasang, dan memakai 17 skill produksi video di repo ini. README utama repo ini berbahasa Inggris; dokumen ini adalah pendalaman versi Indonesianya.

---

## 1. Apa ini?

Repo ini berisi **kumpulan skill produksi video untuk Muse** — agen AI personal dari Meta. Dengan skill-skill ini, Muse bisa memproduksi video vertikal pendek (YouTube Shorts / TikTok / Reels) dari awal sampai jadi: menulis naskah, menyusun adegan, me-render gambar dan suara, memeriksa kualitas, sampai menyiapkan paket posting (judul, deskripsi, hashtag).

### Apa itu "skill" di Muse?

Skill adalah **buku panduan kerja (playbook)** yang dimuat Muse saat dibutuhkan. Wujudnya sederhana: sebuah folder berisi file `SKILL.md` (kadang ditemani `skill.yaml`) yang menuliskan langkah-langkah, aturan, dan standar kualitas untuk satu jenis pekerjaan. Saat kamu memberi perintah yang cocok, Muse membaca playbook itu dan menjalankannya persis seperti tertulis — bukan mengarang alur sendiri setiap kali.

Analogi gampangnya: Muse adalah pekerjanya, skill adalah SOP-nya. Tanpa skill, Muse mengerjakan video dengan caranya sendiri yang berubah-ubah. Dengan skill, setiap video mengikuti alur dan standar yang sama.

### Tujuh belas skill di repo ini

| Perintah | Format video |
|---|---|
| `/roblox` | Video 3D gaya Roblox (Three.js): narasi POV orang pertama + dialog bersuara, pemeran blocky yang terkunci, standar set padat ROBLOX PADAT (plastik blocky ber-studs, tiga lapis kedalaman — tekstur realistis adalah gagal QC), standar sinematografi SINEMATOGRAFI REVISI (kamera POV push-in, subjek utama pahlawan frame, reaksi badan wajib, cahaya berubah mengikuti emosi, tempo shot memendek), standar gerakan tokoh GERAKAN TOKOH SESUAI NARASI (gerakan per beat dimulai pada kata pemicu narasi, rig jalan real, sliding/gerakan generik gagal QC, cek gerakan antar-frame); kit set/properti Padat dibangun pakai Sculta (pabrik objek deklaratif, GLB watertight; studs massal tetap InstancedMesh) |
| `/stickman` | Video stickman yang digambar murni dengan kode (Canvas 2D), dua mode: B1 garis minimal di kertas, B2 tokoh kartu berwarna di dunia berlayer |
| `/motion` | Video motion graphics penjelasan (Remotion): tipografi kinetik, presenter maskot terkunci, 5 gerbang persetujuan, standar terkunci MOTION LOOP + HERO LOWPOLY (loop mulus + hero object 3D isometric padat kaya per adegan, tanpa card, tidak boleh terpotong); hero object dibangun pakai Sculta (Sculta-Pipe → GLB watertight, Three.js panggung/kamera/animasi) |
| `/onthel` | Video 3D gaya sepeda onthel: kampung kecil Indonesia, pengendara low-poly berproporsi manusia, sepeda klasik detail; sepeda + kit kota dibangun pakai Sculta (GLB watertight) + tekstur/grain prosedural Three.js wajib |
| `/hidup` | Lapisan "dunia hidup" (overlay) untuk skill lain: tokoh bernapas/berkedip, dunia bergerak sendiri, suara hidup, properti yang ingat keadaannya |
| `/gantipresenter` | Mengedit video yang kamu unggah: presenter aslinya diganti maskot animasi 3D, plus dubbing Indonesia dan subtitle bakar |
| `/color-pencil` | Video gaya gambar pensil warna di kertas: goresan bergetar, arsir, animasi line-boil — semuanya digambar dengan kode |
| `/storybook` | Video storybook 2D flat: palet pastel, bentuk sederhana membulat, tokoh lucu terkunci, simbol visual, potongan melintang (cross-section), time-lapse pertumbuhan, subtitle karaoke |
| `/asmr` | Klip ASMR fotorealistik gaya rekaman HP — hujan hanya satu kategori trigger, selain enam keluarga suara alam lain (ombak, sungai/air terjun, hutan pagi, api unggun, sawah/angin, malam desa), tapping/potong sabun, dan suara masak: adegan kampung dan alam Indonesia, tanpa teks, audio trigger natural tanpa musik, gerak kamera mengikuti makna judul |
| `/mini-cooking` | Video miniature cooking fotorealistik — semua alat masak mini seukuran mainan, bahan-bahan ukuran asli di sebelahnya sebagai pembanding skala, bahan yang kebesaran masuk sebagai potongan kecil di sebelah bahan utuhnya, telur dipecah ke mangkuk normal lalu disendok, cairan lewat sendok kecil, langkah masak mengikuti urutan resep asli, masakan baru dihidangkan di wadahnya paling terakhir setelah matang |
| `/tilt-shift` | Video efek tilt-shift miniature — kampung, kota, pasar, atau pelabuhan dari sudut tinggi dibuat terlihat seperti maket mainan: satu pita tajam tipis mengikuti subjek utama, blur bergradasi halus ke atas-bawah, saturasi naik seperti cat maket, push-in pelan, gambar perbandingan asli vs tilt-shift sebagai bukti QC; termasuk mode shift untuk koreksi perspektif arsitektur |
| `/tinybuild` | Video miniature full-build construction ASMR — bangunan mini apa pun (rumah kampung, kabin gunung, mercusuar, toko roti, bengkel) dibangun dari lahan kosong sampai payoff berpenghuni dalam 60–80 detik, delapan segmen tahap-per-cut, isyarat skala tangan raksasa, kausalitas terlihat wajib (lampu menyala hanya setelah fixture terpasang, listrik tersambung, dan saklar ditekan), audio ASMR kontak natural tanpa musik/narasi |
| `/diorama` | Video diorama 3D low-poly full-scene, render 100% lokal pakai kode (nol kuota generate AI): satu dunia mini utuh padat-kaya — bendungan, jembatan, gunung berapi, kota tua, pelabuhan, landmark Indonesia lain — dijelajahi kamera aerial pan/zoom mengikuti narasi edukasi, judul kinetik + subtitle stiker kata-per-kata gaya /motion, label pill fakta, tanpa watermark pojok; objek kotak-kotak polos gagal QC, fakta diverifikasi, lima gerbang |
| `/kolase` `/bongkar` `/gamejadul` `/simrumah` | Empat style pack animasi bernama sendiri di standar 3D real: Kolase Fakta (meja arsip, peta pop-up, benang merah), Bongkar Tuntas (exploded view benda nyata berlabel utuh), Misi Kampung (3D low-poly jadul padat + HUD misi), Sim Rumah Tangga (rumah cutaway memenuhi frame + bar kebutuhan); objek mirip benda aslinya, mesh padat kaya, gate anti-cacat storyboard |
| `/bedah` | Explainer landscape 16:9 bedah objek render-by-code: satu hero object/mesin/kendaraan 3D utuh di lingkungan minimalnya di-orbit kamera dan dibedah per bab — hook skala, dimensi garis ukur beranimasi, bagian luar terlabel, mekanisme bergerak, bagian tersembunyi/bawah permukaan, cutaway interior dollhouse, recap profil semua label; label pill + garis penunjuk menempel komponen, subtitle terbakar sinkron klausa, objek mirip benda aslinya mesh padat bertekstur, gate anti-cacat storyboard, mastering -14 LUFS |
| `/render` | Overlay rendering + mastering untuk semua video render-by-code: scene/color management Three.js, satu sumber bayangan bernama, contact shadow, kamera, juice, variasi set seeded, budget SwiftShader, mastering -14 LUFS, QC gaya playtest |
| (bukti gaya) | Buktikan gaya baru/adaptasi dengan satu contoh pendek di standar penuh untuk dinilai kreator sebelum dikunci/dibatch/diposting; placeholder flat = bukti gagal |

Skill-skill pembuat video berbagi pola yang sama: **checklist berkode → persetujuanmu → tabel scene → produksi → QC → paket posting**. Detail polanya ada di bagian 3.

---

## 2. Cara mendapatkan skill-nya

### Prasyarat

- **Akun/aplikasi Muse** — skill ini berjalan di dalam Muse (agen AI personal Meta). Tanpa Muse, file-file ini hanya dokumen teks biasa.
- **Repo ini** — diunduh atau di-clone dari GitHub.
- Tidak perlu keahlian coding. Semua pekerjaan teknis (menulis kode render, menjalankan ffmpeg, mencampur audio) dikerjakan Muse sendiri di workspace-nya. Tugasmu hanya memberi perintah dan menyetujui pilihan.

### Langkah pemasangan

1. **Unduh repo ini.** Pilih salah satu:
   - Clone: `git clone <alamat-repo-ini>` di folder mana pun, atau
   - Download ZIP dari halaman GitHub repo ini lalu ekstrak.
2. **Salin folder skill yang kamu mau.** Di dalam repo ada folder `skills/` berisi 17 folder skill. Salin folder yang kamu butuhkan (boleh semuanya) ke direktori custom skills di workspace Muse-mu:
   ```
   ~/workspace/custom-skills/
   ```
   Hasil akhirnya contohnya:
   ```
   ~/workspace/custom-skills/roblox_video/SKILL.md
   ~/workspace/custom-skills/stickman_video/SKILL.md
   ~/workspace/custom-skills/color_pencil_video/SKILL.md
   ```
   Kamu juga bisa meminta Muse sendiri yang menyalinnya: kirim file ZIP repo ini ke Muse dan bilang *"pasang skill dari repo ini ke custom-skills"*.
3. **Verifikasi Muse menemukannya.** Buka chat baru dengan Muse dan coba salah satu:
   - Tanya: *"skill video apa saja yang kamu punya?"* — Muse seharusnya menyebut skill-skill yang baru dipasang.
   - Langsung beri perintah: `/roblox Tes Judul Pertamaku` — kalau Muse membalas dengan **checklist berkode**, skill sudah termuat dan bekerja.
4. **Selesai.** Skill tidak perlu "diaktifkan" satu-satu; Muse memuatnya otomatis saat perintahmu cocok.

### Cara update

Skill versi baru diterbitkan dengan mengganti isi folder skill di repo ini. Untuk memperbarui di tempatmu:

1. Unduh/clone ulang repo (atau `git pull` kalau kamu clone).
2. Salin ulang folder skill yang berubah ke `~/workspace/custom-skills/`, timpa yang lama.
3. Buka chat baru supaya Muse membaca versi terbaru.

> Catatan: kalau kamu sudah menyesuaikan skill dengan setup-mu sendiri (lihat bagian 4), menimpa folder akan menghapus penyesuaianmu. Simpan catatan perubahanmu, atau minta Muse menggabungkan versi barunya dengan penyesuaianmu.

---

## 3. Cara memakai tiap skill

### Pola umum (berlaku untuk hampir semua skill)

1. Kamu mengirim perintah + judul.
2. Muse membalas **checklist berkode** — daftar pilihan bernomor/huruf (misalnya `1A 2B 3D`). Balas dengan kode yang kamu mau, atau ketik `gas` untuk menerima semua pilihan rekomendasi Muse. **Checklist selalu dikirim sendiri dulu** — kamu bisa merevisinya sebelum apa pun diproduksi.
3. Setelah checklist beres, Muse menyusun **tabel scene** (daftar beat/adegan: narasi, aksi tokoh, kamera, musik) dan menunggu persetujuanmu (khusus video yang lebih panjang; video sangat pendek kadang langsung diproduksi setelah checklist).
4. Muse memproduksi: membangun aset, me-render, mencampur suara dan musik.
5. Muse menjalankan **QC** (cek kualitas — teknis dan menonton hasil sebenarnya) dan mengirim video jadi + **paket posting** (judul hook, deskripsi, hashtag). Untuk pengiriman otomatis ke penjadwal posting (mis. n8n), Muse **selalu bertanya dulu** — tidak pernah mengirim tanpa persetujuanmu.

Yang perlu kamu siapkan: judul/topik, pilihan pada checklist, dan persetujuan di titik-titik yang diminta. Sisanya Muse yang mengerjakan.

### 3.1 `/roblox` — video 3D gaya Roblox

**Sintaks:** `/roblox <judul atau topik>`

**Alurnya:** checklist berkode (tema, format naskah POV + dialog, durasi, musik, pemeran) → tabel scene → render 3D (Three.js) → QC → video + paket posting. Pemeran dan suaranya terkunci antarvideo, jadi serimu konsisten. Musik latar sesuai tema wajib ada.

**Standar setnya terkunci ROBLOX PADAT:** dunianya tetap Roblox beneran — blocky, plastik flat, studs di permukaan — tapi set-nya padat tiga lapis kedalaman (props di foreground, warung/tiang kabel/jemuran di tengah, deretan rumah berjendela menyala + kabut di belakang), lighting sinematik, dan latar yang hidup. Tekstur realistis (serat kayu, bata, tanah kotor) justru gagal QC di skill ini, karena begitu teksturnya kaya, hasilnya berhenti terlihat seperti Roblox. Kayanya di kepadatan dan atmosfer, bukan di tekstur.

**Standar sinematografinya terkunci SINEMATOGRAFI REVISI:** kamera adalah mata penonton — POV over-shoulder/FPV dengan push-in pelan mendekati sumber tegang/kagum, bukan wide statis berulang dari sudut yang sama. Subjek yang dijanjikan judul (hantu, kunang-kunang, objek rahasia) wajib tampil besar dan terbaca jelas minimal satu beat ikonik. Setiap beat emosi wajib dibaca dari reaksi badan (mundur, menempel dinding, menutup mulut, tersentak), bukan cuma ekspresi wajah. Cahaya berubah mengikuti emosi — lampu mati bertahap di horor, cahaya subjek menerangi wajah di edukasi — dan tempo shot memendek menjelang puncak. Diagnosisnya: kamera terlalu jauh membunuh rasa takut di horor dan rasa kagum di edukasi.

**Standar gerakan tokohnya terkunci GERAKAN TOKOH SESUAI NARASI:** bukan cuma kamera yang bergerak — tokoh di dalamnya wajib melakukan apa yang narasinya bilang, dimulai tepat pada kata pemicunya (narasi "mundur" = tokoh mundur pada kata itu; "menoleh" = kepala dan badan menoleh; "tangan gemetar membuka pintu" = tangan gemetar menyentuh gagang). Rig gerakannya wajib real: siklus jalan ayunan kaki–lengan berlawanan, bob badan, kesan berat, akselerasi–deselerasi, reaksi mengalir berurutan — bergeser tanpa langkah (sliding), lengan kaku, atau gerakan generik yang tidak nyambung narasi adalah gagal QC. Tabel scene wajib kolom "Gerakan Tokoh + Kata Pemicu" per beat, dan QC memeriksa gerakan antar-frame dari MP4 final, bukan frame diam saja — frame diam yang benar tidak meloloskan gerakan yang salah.

**Kamus kameranya terkunci KAMUS KAMERA EMOSI (2026-12-21):** aturan kamera lama bilang kamera harus bergerak; kamus ini bilang gerakan MANA untuk emosi APA — pull-back (karakter mengecil: sendirian, ditinggal, kalah), pan/tracking mengikuti arah pandang, tilt naik dari bawah ke muka (berkuasa/mengancam, sekali per video di klimaks), crash zoom dihentak ke muka (kaget, maks 2x video panjang), Hitchcock zoom (muka tetap, background meregang: dunia berubah, 1x per judul), crane naik membuka set (lega, titik balik, reveal akhir). Setiap gerakan wajib terikat emosi narasi dan dimulai pada kata pemicunya — tabel scene wajib kolom "Gerakan Kamera + Emosi + Kata Pemicu" — dan diverifikasi antar-frame dari MP4 final. Kamus yang sama berlaku dengan dosis berbeda di `/stickman` (versi punchline/reveal), `/onthel` (tracking/pan/crane dominan), dan `/diorama` (versi aerial saja; crash zoom dan Hitchcock zoom dilarang merusak rasa maket).

**Pabrik objeknya Sculta (terkunci 2026-12-19):** kit set dan properti Padat dibangun pakai **Sculta**, mesin modeling 3D open-source untuk AI agent — skrip deklaratif Sculta-Pipe dievaluasi jadi GLB yang terverifikasi watertight per part, lalu dimuat Three.js. Sculta menggantikan peran Blender *membangun* objek; tokoh, rig, gerakan, kamera, dan render tetap pipeline Three.js. Syarat teknisnya: studs massal tetap InstancedMesh dan part statis digabung seperlunya, supaya render tidak lebih berat dari standar Padat. Lisensinya GPL, dipakai sebagai tool terpisah; bila bentuk tertentu gagal di Sculta, fallback bangun manual di Three.js dan komprominya dilaporkan jujur.

**Contoh percakapan:**

```
Kamu:  /roblox Misteri Sumur Tua di Kampung
Muse: JUDUL: Misteri Sumur Tua di Kampung
       1) TEMA — 1A Horor  1B Mitos vs Sains  1C Fakta Unik ...
       2) FORMAT — 2A POV + dialog bersuara  2B Narasi saja ...
       (balas kode, atau "gas" untuk pakai rekomendasiku)
Kamu:  gas
Muse: (mengirim tabel scene untuk persetujuan)
```

### 3.2 `/stickman` — video stickman dua mode (B1 kertas / B2 kartu di dunia)

**Sintaks:** `/stickman <judul atau topik>`

**Alurnya:** sama seperti `/roblox` (checklist dua langkah), tapi gambarnya 2D dan digambar murni dengan kode. Di checklist ada pilihan gaya visual: **8A B1 Kertas** (stickman garis minimal di atas "kertas", teks adegan tulisan tangan) atau **8B B2 Kartu di Dunia** (tokoh kartu berwarna di dunia berwarna berlayer, caption bold 1–3 kata, kamera tidak pernah diam — dosis geraknya menyesuaikan ruang: eksterior bergerak terus, interior push-in pendek + hold sunyi + satu pull-back reveal). Keduanya memakai sistem kamera 2D yang sama (wide / medium / close-up / macro). Cocok untuk cerita dan penjelasan yang ringan dan cepat diproduksi. Untuk video panjang ada gerbang pratinjau singkat sebelum render penuh.

**Contoh percakapan:**

```
Kamu:  /stickman Kenapa Kita Menguap?
Muse: JUDUL: Kenapa Kita Menguap?
       1) FORMAT — 1A Narasi  1B Dialog dua tokoh ...
       2) DURASI — 2A ±30 dtk  2B ±60 dtk ...
Kamu:  1A 2B
Muse: (mengirim tabel scene untuk persetujuan)
```

### 3.3 `/motion` — motion graphics dengan 5 gerbang persetujuan

**Sintaks:** `/motion <judul>`

**Semua skill sekarang memakai sistem gerbang (gate)** — masing-masing 5 gerbang yang disesuaikan dengan pipelinenya, dan Muse **tidak boleh** melewati satu pun tanpa persetujuanmu (jawabanmu di tiap gerbang: setuju / revisi / buat ulang). Untuk `/motion`, setelah checklist awal berkode (format, genre, durasi, palet warna, gaya visual), gerbangnya adalah:

1. **Gate Story** — cerita/naskah disetujui dulu.
2. **Gate Character** — desain presenter maskot dikunci (maskot tidak digambar ulang di tengah jalan).
3. **Gate Storyboard** — khusus `/motion` cukup **satu gambar preview** (satu still scene yang mewakili) + catatan shot per panel, karena panggungnya statis dan sama di semua scene. Skill lain menampilkan **gambar storyboard lengkap** (satu still per scene) di gerbang ini.
4. **Gate Production** — keputusan produksi akhir (termasuk sumber suara: rekaman suaramu sendiri atau TTS — Muse wajib jujur soal ini).
5. **Gate Final QC** — hasil akhir ditonton dan diperiksa sebelum dinyatakan selesai.

Di setiap gerbang kamu bisa menjawab setuju, minta revisi, atau minta dibuat ulang. Cocok untuk video penjelasan yang hasilnya harus rapi dan terkontrol penuh.

**Standar terkunci MOTION LOOP + HERO LOWPOLY (2026-12-17, spesifikasi hero final 2026-12-18):** setiap video /motion dirancang **loop mulus** — naskahnya melingkar (kalimat terakhir menggantung menyambung balik ke hook pertama), frame pertama adalah **poster highlight penuh** (headline blok warna + hero besar + presenter, bukan frame kosong) dan frame terakhir kembali ke komposisi yang sama, musiknya periodik menyambung tanpa hening mati; QC akhir membandingkan frame pertama vs terakhir dan memutar versi 2x sambung. **Hero object tiap adegan wajib objek 3D isometric beneran yang padat dan kaya** — dibangun sebagai geometri 3D asli (Three.js/Blender), **bukan image generated**, kamera isometric (ortografik, yaw ±45°, pitch ±35°), banyak detail kecil terbaca, properti pendukung berlapis, pencahayaan sinematik. Hero **tidak dibungkus card** apa pun: objek langsung berdiri di panggung **Kertas Grid** dengan bayangan tanah lembut, chip label melayang boleh dipakai. **Animasi hero bebas** — blob/squash-stretch, berputar, floating, terserah yang cocok — syaratnya periodik agar loop menyambung. **Hero tidak boleh terpotong**: wajib muat utuh dengan margin aman di semua frame, di sudut putaran dan puncak animasi mana pun, termasuk chip labelnya; terpotong di satu frame saja gagal QC. Kontras gaya latar-vs-hero wajib: hero flat 2D, painterly, atau image-generated adalah gagal QC. Yang berubah hanya wujud hero — **tipografi kinetik dan semua aturan /motion lain tetap** seperti sebelumnya. Video yang sudah terproduksi dan terjadwal dengan standar lama tidak dibuat ulang; standar ini berlaku mulai produksi /motion berikutnya.

**Contoh percakapan:**

```
**Pabrik objeknya Sculta (terkunci 2026-12-19):** hero object 3D isometric di atas dibangun pakai **Sculta** — skrip deklaratif Sculta-Pipe dievaluasi jadi GLB watertight (part bernama, material ikut terbawa), lalu Three.js menjadi panggung Kertas Grid, kamera isometric, animasi periodik, dan chip label melayangnya. Aturan hero tidak berubah (padat kaya, tanpa card, tidak boleh terpotong, bukan image generated); yang berubah hanya cara objeknya dibangun. Sculta berlisensi GPL dan dipakai sebagai tool terpisah, bukan untuk rig/animasi/render scene; fallback manual Three.js bila bentuk tertentu gagal, dengan kompromi dilaporkan jujur.

Kamu:  /motion Cara Kerja VPN
Muse: (checklist: format, genre, durasi, palet, gaya visual)
Kamu:  (menjawab pilihan)
Muse: GATE 1 — STORY: (ringkasan cerita + naskah per scene)
       Setuju / revisi / buat ulang?
Kamu:  Setuju
Muse: GATE 2 — CHARACTER: ...
```

### 3.4 `/onthel` — video 3D gaya sepeda onthel

**Sintaks:** `/onthel <judul atau topik>`

**Alurnya:** meniru pola `/roblox` (checklist berkode, lalu tabel scene + gambar storyboard di gerbangnya masing-masing — total 5 gerbang persetujuan), tapi dunia dan tokohnya berbeda total: kampung kecil Indonesia, pengendara berproporsi manusia, dan sepeda onthel klasik yang detail (roda berjari-jari berputar, pedal dan kaki sinkron). Standar lingkungannya terkunci **SET KAYA PENUH**: hanya pengendara dan sepeda yang stylized, sedangkan set wajib kaya detail, bertekstur, dan berlapis kedalaman (warung ber-spanduk terbaca, rumah genteng, jemuran, tiang listrik berkabel, kelapa detail, sawah berpetak dengan rumpun padi beneran) — permukaan flat, tanaman kerucut, rumah kotak, dan langit polos adalah gagal QC. Cocok untuk cerita keseharian, nostalgia, dan keliling kampung.

**Pabrik objeknya Sculta (terkunci 2026-12-19):** sepeda onthel dan kit kota dibangun pakai **Sculta** — skrip deklaratif Sculta-Pipe dievaluasi jadi GLB watertight (rangka melengkung dan roda jari-jari cross-laced lolos tes), lalu dimuat Three.js. Karena Sculta tidak punya UV/tekstur, **tekstur/grain prosedural di Three.js wajib** pada permukaan besar agar SET KAYA PENUH tetap lolos; set flat-color tetap gagal QC. Rider, rig pedal-kaki, kamera, dan cahaya tetap Three.js. Sculta berlisensi GPL, dipakai sebagai tool terpisah; fallback manual bila bentuk tertentu gagal.

**Contoh percakapan:**

```
Kamu:  /onthel Gowes Pagi ke Sawah
Muse: JUDUL: Gowes Pagi ke Sawah
       1) RUTE/Suasana — 1A Kampung–sawah  1B Pantai  1C Gang kampung ...
       2) DURASI — ...
Kamu:  gas
Muse: (mengirim tabel scene untuk persetujuan)
```

### 3.5 `/hidup` — overlay "dunia hidup" (bukan skill yang berdiri sendiri)

**Sintaks:** digabungkan dengan skill lain, misalnya `/roblox <judul> + /hidup`, atau cukup bilang *"bikin terasa hidup"*.

**Cara kerjanya:** `/hidup` tidak membuat video sendiri. Ia adalah **lapisan tambahan** yang ditempelkan ke skill induknya: tokoh jadi bernapas dan berkedip dengan jeda reaksi yang wajar, dunia di latar tetap bergerak sendiri (asap, daun, kerlip lampu), kamera terasa "bernapas", suara punya lapisan ambien yang hidup, dan properti ingat keadaannya (gelas yang sudah diminum tidak penuh lagi di adegan berikutnya). Aturan dan gerbang skill induk tidak berubah — `/hidup` hanya menambah kolom kehidupan di tabel scene dan satu cek kehidupan di QC. Ia bisa digabung dengan `/roblox`, `/stickman`, `/onthel`, `/motion`, dan `/gantipresenter`.

**Contoh percakapan:**

```
Kamu:  /roblox Jaga Malam di Pos Ronda + /hidup
Muse: (checklist /roblox seperti biasa, dengan lapisan /hidup aktif —
       setiap beat di tabel scene akan mencantumkan unsur kehidupannya)
```

### 3.6 `/gantipresenter` — ganti presenter video yang sudah ada

**Sintaks:** unggah dulu videonya, lalu kirim `/gantipresenter` (atau bilang *"ganti presenter video ini"*).

**Alurnya berbeda karena ini pekerjaan mengedit, bukan membuat dari nol:**

1. Kamu **mengunggah video** yang presenternya mau diganti.
2. Muse menganalisis video asli (durasi, bagian presenter tampil, audionya).
3. Presenter asli diganti **maskot animasi 3D** yang berperan sebagai streamer di ruangannya (bukan gambar tempel diam), audio diganti **dubbing Bahasa Indonesia**, dan **subtitle Indonesia dibakar** ke video.
4. QC dilakukan frame demi frame untuk memastikan tidak ada sisa presenter asli yang bocor di frame mana pun.

Yang perlu kamu siapkan: file videonya, dan keputusan soal suara dubbing (rekaman suaramu sendiri atau suara TTS bawaan).

**Contoh percakapan:**

```
Kamu:  (mengunggah video.mp4) /gantipresenter
Muse: Video diterima (durasi 1:24). Presenter tampil di 0:00–0:58.
       Dubbing pakai: 1) rekaman suaramu  2) TTS bawaan?
Kamu:  2
Muse: (memproses, lalu mengirim hasil edit + laporan QC kebocoran presenter)
```

### 3.7 `/color-pencil` — video gaya pensil warna

**Sintaks:** `/color-pencil <judul atau topik>`

**Alurnya:** mengikuti pola dua langkah `/stickman` (checklist dulu, baru tabel scene), dengan gaya gambar khas: semua frame digambar kode seolah digambar pensil warna di atas kertas — goresan multi-lapis yang sedikit bergetar, isian warna berarsir yang kertasnya masih tembus, dan **line boil** (gambar diam diganti-ganti varian goresannya beberapa kali per detik sehingga terasa digambar tangan). Ada mode kertas gelap untuk suasana malam/horor.

**Contoh percakapan:**

```
Kamu:  /color-pencil Dongeng Kancil dan Buaya
Muse: JUDUL: Dongeng Kancil dan Buaya
       1) GAYA WARNA — 1A Pensil warna penuh  1B Duotone  1C Kertas gelap ...
       2) DURASI — 2A ±30 dtk  2B ±60 dtk ...
Kamu:  1A 2B
Muse: (mengirim tabel scene untuk persetujuan)
```

### 3.8 `/storybook` — video storybook 2D flat

**Sintaks:** `/storybook <judul atau topik>`

**Alurnya:** lima gerbang persetujuan (Story → Character → Storyboard berupa lembar gambar per scene → Production/Preview → Final QC), tidak pernah dilewati atau disetujui otomatis. Gayanya: palet pastel, bentuk sederhana membulat, lingkungan bersih tidak ramai, tokoh lucu minim detail dengan penanda identitas dan warna yang terkunci antar-scene, simbol visual yang jelas (matahari, bukit, rumah, jalan, properti), potongan melintang untuk penjelasan, dan kompresi waktu time-lapse untuk pertumbuhan/penuaan. Hook di 1–3 detik pertama, satu beat tiap 5–8 detik, kamera zoom/pan pelan dengan easing dan parallax — tidak pernah diam kaku. Subtitle dibakar dengan highlight karaoke, SFX wajib berlisensi CC0, dan materi penjelasan yang bisa dibaca ditampilkan frontal tegak lurus 1,5–2 detik. Cocok untuk cerita dan edukasi yang lembut dan ramah anak/keluarga.

**Contoh percakapan:**

```
Kamu:  /storybook Siklus Hidup Kupu-Kupu
Muse: (checklist berkode, lalu GATE 1 — STORY: naskah per scene)
Kamu:  APPROVE
Muse: GATE 2 — CHARACTER: (desain tokoh terkunci untuk persetujuan)
```

### 3.9 `/asmr` — klip ASMR fotorealistik (hujan, alam, tapping, masak)

**Sintaks:** `/asmr <tema atau jumlah>`, misalnya `/asmr 6 video acak`, `/asmr sawah mendung`, `/asmr malam atap seng`.

**Alurnya berbeda dari skill cerita:** ini produksi klip suasana, bukan narasi. Tanpa detail, Muse menawarkan checklist intake singkat (jumlah, adegan, intensitas hujan, waktu, kamera, durasi) — balas kode atau `gas` untuk rekomendasi bawaan. Maksimal 6 video per pesan. Aturan kerasnya: **tanpa teks sama sekali** (tidak ada papan nama/poster/watermark — teks adalah sumber artefak AI paling gampang ketahuan), **tanpa orang dan hewan**, cuaca konsisten (langit mendung kelabu saat hujan deras), dan targetnya terlihat seperti rekaman HP asli, bukan sinematik AI. Gerak kamera mengikuti makna judul: judul aktivitas/gerak (marathon, mendaki, berjalan) memakai kamera POV maju seperti mata pelakunya, judul landscape memakai pan pelan, judul adegan diam memakai kamera diam handheld halus. Audio adalah suara hujan natural — tidak ada narasi, subtitle, atau musik. Hasil melewati QC frame+audio, dan Muse **berhenti di persetujuanmu**: tidak pernah memposting atau mengirim ke mana pun tanpa persetujuan eksplisit.

**Contoh percakapan:**

```
Kamu:  /asmr 3 video acak
Muse: (checklist intake singkat: jumlah, adegan, intensitas, waktu, kamera, durasi)
Kamu:  gas
Muse: (memproduksi 3 klip, QC frame+audio, lalu mengirim hasilnya untuk persetujuan)
```

### 3.10 `/mini-cooking` — masak mini, bahan ukuran asli

**Sintaks:** `/mini-cooking <menu>`, misalnya `/mini-cooking nasi goreng`, `/mini-cooking sate 15 detik`, `/mini-cooking mie goreng 30 detik`.

**Aturan skalanya yang terkunci:** semua alat masak mini seukuran mainan, tapi bahan-bahannya **ukuran asli** dan ditampilkan di sebelah alatnya sebagai pembanding skala — bahan tidak pernah ikut diskala mini, karena kalau ikut mini hasilnya cuma kelihatan seperti masak biasa yang di-zoom. Kalau bahan kebesaran, potongan kecilnya ditampilkan di sebelah bahan utuhnya dan hanya potongan kecil itu yang masuk ke wajan mini. Telur dipecah dan dikocok di mangkuk ukuran normal dulu, baru disendok sedikit-sedikit; minyak dan kecap dituang ke sendok kecil dulu, tidak pernah langsung dari botol normal ke wajan mini. Langkah masaknya mengikuti urutan resep asli (bumbu ditumis dulu, telur, bahan utama, bumbu cair belakangan), dan masakan **baru dihidangkan di wadahnya paling terakhir setelah benar-benar matang** — hasil jadi tidak dipamerkan di awal. Produksinya per segmen langkah (15 detik = 3 segmen, 30 detik = 5–6 segmen) dengan set dapur yang dikunci supaya kompor dan wajan mini tidak berubah bentuk antar-segmen, melewati lima gerbang persetujuan, dan berhenti di persetujuanmu sebelum posting.

**Contoh percakapan:**

```
Kamu:  /mini-cooking nasi goreng 15 detik
Muse: (checklist intake: menu, durasi, audio, teks langkah, sajian akhir)
Kamu:  gas
Muse: (Gate 1 resep berurutan → Gate 2 set terkunci → Gate 3 tabel langkah + storyboard → produksi per segmen → QC frame final → hasil untuk persetujuan)
```

### 3.11 `/tilt-shift` — dunia nyata jadi maket mainan

**Sintaks:** `/tilt-shift <subjek>`, misalnya `/tilt-shift kampung dari atas`, `/tilt-shift pasar pagi 10 detik`, `/tilt-shift pelabuhan sore`.

**Cara kerjanya:** tilt-shift aslinya dua gerakan lensa khusus — *shift* mengoreksi perspektif gedung, *tilt* memiringkan bidang fokus. Skill ini memakai tilt untuk efek miniature: subjek diambil dari sudut tinggi, satu pita tajam tipis diletakkan tepat di subjek utama (jalan, lapak pasar, dermaga), blur memudar bergradasi halus ke atas dan ke bawah pita itu, saturasi dinaikkan seperti cat maket, lalu kamera push-in sangat pelan. Otak membaca blur tipis itu sebagai objek kecil yang difoto dari dekat, jadi kampung beneran pun terasa seperti diorama. Efeknya dibuat di post-production dari gambar dasar yang tajam menyeluruh (bukan blur hasil generate, supaya pita tajamnya terkendali), selalu disertai gambar perbandingan asli vs tilt-shift sebagai bukti, dan melewati lima gerbang persetujuan. Bisa juga dipakai sebagai preset establishing shot di dalam produksi skill lain.

**Contoh percakapan:**

```
Kamu:  /tilt-shift kampung dari atas 10 detik
Muse: (checklist intake: subjek, durasi, gerakan kamera, sumber gambar, audio, label teks)
Kamu:  gas
Muse: (Gate 1 subjek + posisi pita tajam → Gate 2 gambar dasar → Gate 3 storyboard + perbandingan → produksi efek → QC frame final → hasil untuk persetujuan)
```

### 3.12 `/tinybuild` — bangunan mini dibangun dari nol

**Sintaks:** `/tinybuild <bangunan>`, misalnya `/tinybuild rumah kampung di tepi danau`, `/tinybuild mercusuar`.

**Cara kerjanya:** satu bangunan mini dibangun utuh dari lahan kosong sampai payoff berpenghuni dalam 60–80 detik, delapan segmen tahap-per-cut (lahan/material → fondasi → lantai/rangka → dinding → rangka atap → penutup atap → detail/fixture → lanskap/payoff), dengan tangan raksasa sebagai isyarat skala. Kausalitas wajib terlihat: lampu hanya menyala setelah fixture terpasang, listrik tersambung, dan saklar ditekan — berlaku sama untuk api dan air. Audio ASMR kontak natural tersinkron gerakan, tanpa musik dan tanpa narasi, QC Gate A–H.

### 3.13 `/diorama` — dunia mini utuh, render lokal nol kuota

**Sintaks:** `/diorama <subjek>`, misalnya `/diorama Bendungan Cirata`, `/diorama Jembatan Barelang`, `/diorama Gunung Bromo`.

**Cara kerjanya:** berbeda dari /motion yang hero object-nya di tengah panggung, /diorama membangun **satu dunia mini utuh** sebagai geometri 3D dari kode — bendungan, jembatan, gunung berapi, kota tua, pelabuhan, atau landmark Indonesia lain — lalu kamera aerial pan/zoom/putar pelan menjelajahinya mengikuti narasi edukasi (sejarah → pembangunan → jadi → fungsi → sekarang → penutup). Seluruhnya dirender lokal pakai kode: nol kuota generate video/image AI, yang membatasi hanya waktu render. Objek wajib **padat dan kaya** — pohon bertajuk berlapis rapat, terrain berkontur, bangunan berdetail permukaan, kilau air lembut, bayangan di bawah objek; dunia yang terbaca kotak-kotak polos gagal QC. Teks mengikuti gaya /motion: judul kinetic word-pop, subtitle stiker kata-per-kata sinkron narasi, label pill fakta melayang, dan **tanpa tulisan/watermark di pojok kanan bawah**. Setiap angka fakta diverifikasi dari sumber tepercaya sebelum produksi. Lima gerbang persetujuan, berhenti di approval kreator sebelum posting.

**Contoh percakapan:**

```
Kamu:  /diorama Jembatan Barelang
Muse: (Gate 1 subjek + judul hook + fakta terverifikasi + naskah per adegan)
Kamu:  APPROVE
Muse: (Gate 2 daftar aset dunia → Gate 3 storyboard still per adegan → produksi render lokal → QC frame final → link download untuk persetujuan)
```

### 3.14 `/kolase` `/bongkar` `/gamejadul` `/simrumah` — empat style pack animasi

**Sintaks:** `/kolase <topik fakta>`, `/bongkar <benda>`, `/gamejadul <misi>`, `/simrumah <rutinitas>` — misalnya `/kolase kenapa Barelang punya enam jembatan`, `/bongkar isi dalam HP`, `/gamejadul antar galon ke warung`, `/simrumah masak pagi sebelum kerja`.

**Cara kerjanya:** satu skill (`animation_style_packs`) berisi empat gaya animasi vertikal render-by-code bernama sendiri, semuanya di standar 3D real yang sama: objek harus mirip benda aslinya (siluet, bagian-bagian, material, dan skala terbaca sebagai benda itu), mesh padat kaya bertekstur — kubus polos, bentuk datar, dan placeholder adalah gagal QC, bukan draft. **`/kolase` Kolase Fakta** menjelaskan fakta/sejarah/geografi di meja arsip nyata: kertas robek berlapis, peta pop-up 3D, benang merah menggambar rute, stabilo menyorot kata kunci, stempel penutup. **`/bongkar` Bongkar Tuntas** membedah benda nyata jadi komponennya (layar, board ber-chip, baterai, modul kamera) dengan label bernomor yang utuh terbaca, lalu merakitnya kembali. **`/gamejadul` Misi Kampung** adalah 3D low-poly rasa game konsol lama: tokoh menjalankan misi fisik di kampung padat, lengkap dengan HUD panel objektif, bintang wanted, dan radar. **`/simrumah` Sim Rumah Tangga** menampilkan rumah cutaway dua ruang yang memenuhi frame, tokoh menjalani rutinitas dengan kontak tangan–prop nyata, kristal di atas kepala, dan bar kebutuhan yang naik-turun. Keempatnya memakai overlay `/render` (3.15) secara wajib, storyboard still per shot di-QC sebelum render penuh, narasi harus terlihat di gambar pada beat-nya, mastering audio -14 LUFS, dan berhenti di approval kreator sebelum posting. Bukti patokan 5 detik tiap gaya ada di folder `examples/` (file `*-bukti-5detik.mp4`).

**Contoh percakapan:**

```
Kamu:  /bongkar isi dalam HP
Muse: (konfirmasi singkat: pack, durasi target, bahasa, channel tujuan)
Kamu:  gas
Muse: (tabel scene per beat + kolom RENDER → storyboard stills + anti-cacat gate → render penuh → QC frame final → paket posting + link download untuk persetujuan)
```

### 3.15 `/render` — overlay rendering + mastering untuk semua video render-by-code

**Sintaks:** `/render` untuk memanggilnya langsung, atau otomatis sebagai overlay di setiap produksi video render-by-code (skill yang gambarnya dirender dari kode, misalnya /roblox, /onthel, /motion, /stickman, /diorama, style pack 3.14, dan /bedah 3.17).

**Cara kerjanya:** ini companion overlay seperti `/hidup` — ia menambah, tidak menggantikan, gate/intake/cast lock skill host. Yang ditambahkannya: standar scene setup dan color management Three.js, material/lighting dengan **satu sumber bayangan bernama** per lokasi plus contact shadow di semua titik sentuh, kamera push-in/look-ahead/shake, game-feel/juice per tier, shader murah yang muat budget render software (SwiftShader, tanpa GPU), variasi set prosedural seeded, mastering audio **-14 LUFS ±1 / true peak ≤-1 dBTP** terukur dari file final, dan QC gaya playtest. Di tabel scene host, setiap beat wajib punya baris `RENDER: rasa→keputusan · key light bernama · kamera · tier juice · seed/set` — baris RENDER kosong berarti gate storyboard gagal, sama seperti baris HIDUP kosong. Storyboard stills harus lolos anti-cacat gate (objek terbaca sebagai benda aslinya, hero utuh dengan margin aman, label utuh terbaca di ukuran HP) sebelum render penuh, dan QC final melaporkan angka produksi dengan jujur: resolusi internal, waktu render per frame, seed, dan keterbatasan yang tersisa. Bila bentrok dengan aturan terkunci skill host (format/resolusi master, identitas visual, dosis kamera), aturan host yang menang — overlay ini menaikkan standar render di dalam identitas host, bukan mengubahnya. Skill generate-AI (/asmr, /mini-cooking, /tilt-shift) tidak termasuk overlay ini kecuali kreator memanggil `/render` sendiri.

### 3.16 Bukti gaya (style proof) — gaya baru dibuktikan dulu, baru dikunci

**Sintaks:** tidak ada command khusus; skill `video_style_proof` berjalan saat kamu membawa gaya, standar render, atau set aset baru/adaptasi — misalnya "coba gaya kolase kayak referensi ini" atau "adaptasi teknik dari repo animasi itu".

**Cara kerjanya:** sebelum gaya baru dikunci jadi skill, dibatch, atau diposting, Muse membuktikan **satu contoh pendek di standar kualitas penuh** yang berlaku (bukan versi murah): render lewat pipeline asli, objek padat bertekstur dan mirip benda aslinya, narasi dan gambar sepakat per beat, frame final dicek di ukuran tampil sebenarnya. Placeholder flat dan bentuk polos adalah bukti yang gagal, bukan draft — kecepatan tidak menurunkan standar. Contoh itu dikirim sebagai link download, dinyatakan jelas belum diposting dan belum dikunci, lalu kamu yang menilai. Kalau ditolak, Muse mengakui cacatnya apa adanya, merevisi contoh yang sama, dan membawanya kembali untuk dinilai ulang. Kalau satu contoh di-approve, contoh itu jadi patokan: gaya/varian lain dinaikkan ke standar contoh tersebut sebelum dikirim, bukan dinilai di standar masing-masing yang lebih rendah. Diam bukan approval — gaya hanya dikunci/dibatch/diposting setelah kamu bilang OK. Empat style pack di 3.14 lahir persis lewat jalur ini: versi flat pertamanya ditolak, direvisi naik ke 3D real, baru dikunci setelah bukti 5 detiknya di-approve.

### 3.17 `/bedah` — bedah objek landscape, satu hero utuh di-orbit + cutaway

**Sintaks:** `/bedah <subjek>`, misalnya `/bedah kapal tunda`, `/bedah pesawat turboprop`, `/bedah lokomotif diesel`, `/bedah turbin angin`.

**Cara kerjanya:** satu-satunya format **landscape 16:9 (1280x720, 30fps, ±60–90 detik)** di suite ini. Satu hero object/mesin/kendaraan 3D utuh hasil render kode berdiri di lingkungan minimalnya (laut, landasan, rel) lalu kamera mengorbit dan membedahnya per bab: hook skala dengan pembanding di latar → dimensi dengan garis ukur beranimasi → bagian luar terlabel → mekanisme yang benar-benar bergerak di layar (tali menegang, radar dan baling-baling berputar) → bagian tersembunyi/bawah permukaan bila relevan → cutaway interior gaya dollhouse (mesin, tangki, kabin semua terlabel) → recap profil samping dengan semua label muncul bersamaan. Sistem teksnya konsisten: kotak judul bab kiri-atas, label pill putih + garis penunjuk + titik aksen menempel tepat di komponennya dan muncul pada kata pemicu narasi, subtitle Indonesia terbakar sinkron per klausa. Bedanya dari tetangga: `/bongkar` itu exploded view vertikal (komponen meledak lepas lalu rakit kembali), `/diorama` itu satu dunia mini utuh, sedangkan `/bedah` objeknya tetap utuh — pembedahannya lewat orbit, label, dan cutaway. Objek wajib mirip benda aslinya dengan mesh padat kaya bertekstur (flat/placeholder gagal QC), overlay `/render` (3.15) wajib, storyboard still per bab lolos anti-cacat gate sebelum render penuh, mastering -14 LUFS terukur dari file final, dan berhenti di approval kreator sebelum posting. Format ini dikunci 2026-12-26 setelah video full "Mengenal Kapal Tunda" (69,6 detik) di-approve kreator — kreator waktu itu memilih langsung full ±70 detik, bukan proof pendek.

**Contoh percakapan:**

```
Kamu:  /bedah lokomotif diesel
Muse: (konfirmasi singkat: subjek, durasi target, bahasa, channel tujuan)
Kamu:  gas
Muse: (tabel scene per bab + kolom RENDER → storyboard stills + anti-cacat gate → render penuh → QC frame final + tabel bukti + uji bisu → paket posting + link download untuk persetujuan)
```

### 3.18 Contoh hasil nyata — satu contoh terbaik per skill

Skill-skill ini bukan teori: masing-masing sudah dipakai memproduksi video beneran dari awal sampai jadi. Ini satu contoh terbaik untuk tiap skill — perhatikan teknik yang ditunjukkannya:

- **`/roblox` — ["Ada yang Ikut Jaga di Pos Ronda", Part 1](../examples/roblox-ikut-jaga-part1.mp4)** (55,0 detik, 720x1280, 30fps). Pembuka seri horor desa 3 bagian. Perhatikan: narasi POV orang pertama yang menyambung ke dialog bersuara, suara tokoh yang terkunci, caption stiker kinetik per kata, dan musik tema yang wajib ada — semua ciri khas pipeline /roblox murni.
- **`/roblox` — [Tes Roblox Padat di pos ronda](../examples/roblox-padat-pos-ronda.mp4)** (5,25 detik, 720x1280, 30fps). Perhatikan standar set ROBLOX PADAT-nya: dunia plastik blocky ber-studs, jalan kampung malam yang padat tiga lapis (pos ronda, warung, tiang kabel, jemuran, rumah kosong), lighting sinematik, dan latar yang hidup — padat, bukan bertekstur realistis.
- **`/hidup` — ["Penjaga Terakhir", Part 3 seri yang sama](../examples/hidup-ikut-jaga-part3.mp4)** (56,5 detik, 720x1280). Ini penerapan penuh pertama overlay /hidup di atas /roblox. Perhatikan: tokoh bernapas dan berkedip, ada jeda reaksi sebelum merespons, ambien malam yang hidup, dan properti yang ingat keadaannya antaradegan — bandingkan rasanya dengan Part 1 yang belum memakai /hidup.
- **`/stickman` — [Tes Pos Ronda stickman v2](../examples/stickman-pos-ronda-v2.mp4)** (29,12 detik, 720x1280). Cerita jaga malam bergaya garis minimal yang digambar murni dengan kode. Perhatikan sistem kamera 2D-nya: pergantian framing wide / medium / close-up / macro yang membuat gambar sederhana tetap terasa sinematik.
- **`/motion` — ["Cara Membuat Motion Grafis"](../examples/motion-cara-membuat-motion-grafis.mp4)** (99,47 detik, 1080x1920). Penjelasan motion graphics resolusi penuh yang melewati kelima gerbang persetujuan. Perhatikan: presenter maskot yang terkunci dan tidak berubah rupa, tipografi kinetik, dan subtitle stiker kata per kata. (Contoh ini diproduksi sebelum standar MOTION LOOP + HERO LOWPOLY; produksi /motion baru mengikuti standar loop mulus + hero 3D isometric padat kaya tanpa card dan tidak boleh terpotong, spesifikasi hero final 2026-12-18.)
- **`/onthel` — [Tes gowes set kaya penuh](../examples/onthel-keliling-kampung.mp4)** (5,2 detik, 720x1280). Gowes sore melewati warung ber-spanduk terbaca menuju sawah berpetak. Perhatikan standar SET KAYA PENUH-nya: set bertekstur dan berlapis, dunia yang hidup (ayam, warga, jemuran, asap warung), detail sepeda berjari-jari dengan pedal-kaki sinkron, plus kamera ikuti bergaya game.
- **`/gantipresenter` — [Edit PhoneBot](../examples/gantipresenter-phonebot.mp4)** (58,4 detik). Video presenter yang sudah ada diedit ulang: presenter aslinya diganti maskot animasi 3D yang berperan sebagai streamer, audio diganti dubbing Bahasa Indonesia, subtitle dibakar ke video. Hasilnya diverifikasi frame demi frame — tidak ada satu pun sisa presenter asli yang bocor.
- **`/color-pencil`** — [Layangan Pertama di Kampung Senja](../examples/color-pencil-layangan-pertama-kampung-senja.mp4): pensil warna di kertas digambar 100% pakai kode, line boil + hatching + paper grain.
- **`/storybook`** — [Benih Kecil Jadi Pohon Raksasa](../examples/storybook-benih-kecil-jadi-pohon-raksasa.mp4): flat 2D pastel, benih tumbuh lewat cross-section akar dan time-lapse jadi pohon raksasa, subtitle karaoke.
- **`/asmr`** — [Mendaki Gunung Singgalang hujan deras](../examples/asmr-mendaki-singgalang-hujan-deras.mp4): POV mendaki jalur hutan berlumpur pas hujan deras, tanpa teks/orang, audio hujan natural.
- **`/mini-cooking`** — [Nasi goreng miniature cooking](../examples/miniature-cooking-nasi-goreng.mp4): bahan asli di sebelah kompor mainan, potongan kecil ditumis di wajan mini, telur disendok dari mangkuk normal, dihidangkan paling terakhir dengan kerupuk utuh sebagai pembanding skala.
- **`/tilt-shift`** — [Kampung jadi maket](../examples/tilt-shift-kampung-maket.mp4): kampung dari atas berubah jadi maket mainan yang bergerak: bus, mobil, motor, dan orang benar-benar melintas di pita tajam jalan, blur bergradasi di atas-bawahnya.
- **`/tinybuild`** — [Tiny Kampung House by the Lake](../examples/tiny-builds-lake-house.mp4) (72,0 detik, 720x1280, 24fps): rumah kampung mini dibangun dari lahan kosong sampai payoff — fondasi, rangka, dinding anyaman, atap rumbia, lentera yang baru menyala setelah saklar ditekan, figur nelayan diletakkan tangan raksasa di dermaga.
- **`/diorama`** — [Prototipe Bendungan Cirata v3](../examples/diorama-bendungan-cirata.mp4) (5,0 detik, 720x1280, 24fps): dunia bendungan low-poly utuh hasil render kode lokal nol kuota — waduk berkilau lembut, dinding bendungan berterasering, menara intake, spillway, powerhouse berjendela menyala, menara transmisi berkabel, keramba dan kendaraan bergerak, kamera aerial mengorbit dan zoom, judul word-pop + subtitle stiker gaya /motion, pojok kanan bawah bersih.

- **`/kolase`** — [Bukti Kolase Fakta](../examples/kolase-bukti-5detik.mp4) (5,0 detik, 720x1280, 30fps): meja arsip kertas bertekstur robek berlapis, peta pop-up, benang merah 3D menggambar rute, stabilo, stempel ARSIP FAKTA — bukti yang di-approve kreator 2026-12-25.
- **`/bongkar`** — [Bukti Bongkar Tuntas](../examples/bongkar-bukti-5detik.mp4) (5,0 detik, 720x1280, 30fps): HP 3D nyata meledak jadi layar, board ber-chip, baterai, dan modul kamera dengan label bernomor utuh terbaca (termasuk "5.000 mAh"), lalu merakit kembali.
- **`/gamejadul`** — [Bukti Misi Kampung](../examples/gamejadul-bukti-5detik.mp4) (5,0 detik, 720x1280, 30fps): tokoh mengantar galon menyusuri jalan kampung low-poly jadul yang padat, HUD panel objektif + bintang wanted + radar — bukti pertama yang di-approve dan jadi patokan standar tiga pack lainnya.
- **`/simrumah`** — [Bukti Sim Rumah Tangga](../examples/simrumah-bukti-5detik.mp4) (5,0 detik, 720x1280, 30fps): rumah cutaway memenuhi lebar frame, tokoh masak di kompor nyata, kristal penanda, bar kebutuhan, dan kursor memilih aksi.
- **`/bedah`** — ["Mengenal Kapal Tunda"](../examples/bedah-kapal-tunda.mp4) (69,6 detik, 1280x720, 30fps): format landscape pertama di suite ini — satu kapal tunda 3D utuh hasil render kode di laut terbuka, di-orbit dan dibedah delapan bab: hook skala melawan kapal kontainer raksasa, garis ukur ±30 m × ±10 m, fender haluan + fender ban, winch dengan tali yang terlihat menegang, anjungan jendela 360° + radar berputar, baling-baling kembar dalam nozzle di bawah air, cutaway isi lambung (dua mesin diesel, generator, tangki bahan bakar, kabin awak), recap profil semua label; label pill bergaris penunjuk, subtitle terbakar, -13,3 LUFS. Kreator memilih langsung full dan meng-approve-nya 2026-12-26, mengunci `/bedah`.

> **Catatan jujur:** satu video contoh untuk tiap skill **tersimpan di repo ini** di folder [`examples/`](../examples/) — klik judul produksinya untuk menonton. File hasil produksi lengkap dan file kerja tidak disimpan di sini; file media di tempat lain memang dikecualikan dari repo (lihat `.gitignore`). Skill adalah resepnya; produksi-produksi di atas adalah hasil yang keluar dari resep itu.

---

## 4. Menyesuaikan ke setup sendiri (WAJIB dibaca)

Skill-skill ini awalnya ditulis untuk pipeline satu kreator, lalu dibersihkan untuk dibagikan. Sebelum memakai, ada beberapa hal yang **harus** kamu sesuaikan — kalau tidak, Muse akan berhenti dan bertanya, atau memakai nilai bawaan yang mungkin bukan milikmu.

### 4.1 Webhook pengiriman video: `<YOUR_N8N_WEBHOOK_URL>`

Beberapa skill punya langkah opsional: mengirim video jadi ke otomatisasi posting (contohnya workflow n8n yang meneruskan ke penjadwal posting). Di dalam skill, alamatnya ditulis sebagai placeholder:

```
<YOUR_N8N_WEBHOOK_URL>
```

Ganti dengan alamat webhook milikmu sendiri, beserta skema payload yang dipakai workflow-mu. Kalau kamu tidak punya otomatisasi seperti ini, lewati saja — aturannya tetap: **Muse selalu bertanya "Kirim / Jangan kirim" sebelum mengirim apa pun**, dan tidak pernah mengirim diam-diam.

### 4.2 Path proyek dan aset

Skill menyebut folder dengan nama umum seperti `projects/…`, `assets/…`, dan `tools/…`. Itu konvensi, bukan folder sungguhan di mesinmu. Tentukan struktur foldermu sendiri (misalnya satu folder per seri video) lalu beri tahu Muse — atau minta Muse membuatkan strukturnya saat produksi pertama.

### 4.3 Suara (TTS dan rekaman)

- **Bawaan (gratis):** voice library Muse dengan satu suara Bahasa Indonesia berbeda per tokoh (nama + ID katalog + speed terkunci di skill; untuk `/roblox` delapan tokoh = delapan voice, Edge TTS sudah digantikan sejak 2026-12-22). Ini yang dipakai skill secara default dan tidak berbayar.
- **Suaramu sendiri:** untuk `/motion`, sumber suara yang diutamakan adalah **rekaman suaramu** membaca naskah per scene yang sudah disetujui. Kalau rekaman belum ada, Muse memakai TTS dan **wajib menyatakannya terus terang** — Muse tidak akan pernah mengklaim suara TTS sebagai suaramu.
- Profil suara per tokoh disimpan sebagai tabel di dalam skill; sesuaikan nama tokoh dan profilnya dengan pemeranmu.

### 4.4 Musik dan efek suara

Aturan keras di semua skill: **hanya musik/SFX berlisensi CC0 atau yang disintesis sendiri** — tidak pernah musik komersial tanpa lisensi dan tidak pernah suara comotan dari game/karya orang. Skill menyebut sumber CC0 sebagai contoh; kamu bebas menunjuk folder/library CC0 milikmu sendiri. Yang tidak boleh berubah: musik latar sesuai tema itu **wajib ada** di setiap video narasi (dengarkan aturannya di checklist) — dengan dua pengecualian yang tertulis di skill-nya masing-masing: `/storybook` melewatkan musik latar sampai kreator membukanya lagi, `/asmr` hanya memakai suara alam natural tanpa musik sama sekali, dan `/mini-cooking` bawaan-nya ASMR desis masak natural tanpa musik.

### 4.4.1 Anti Slop & Kebijakan Platform

Aturan bersama semua skill, dicek di QC internal sebelum video dikirim/diposting — termasuk slate/seri full-auto. **Anti slop:** setiap video wajib punya ide dan sudut cerita sendiri (dilarang template sama ganti judul), fakta dicek sebelum naskah dikunci dan twist jujurnya wajib masuk, kualitas visual+suara wajib lolos QC gate. **Kebijakan platform** (YouTube reused/inauthentic content dan sejenisnya): dilarang reupload/kompilasi karya orang, dilarang aset berhak cipta (musik tak berlisensi, tekstur/aset game, logo brand palsu — hanya CC0/berlisensi/sintesis), video dalam satu slate/seri wajib bervariasi nyata agar tidak terbaca produksi massal templated, label AI-info/AI-generated dinyalakan bila platform mewajibkan disclosure, dan judul/thumbnail/frame pertama tidak boleh clickbait kosong. Bila ragu ada pelanggaran: perbaiki dulu atau laporkan — jangan kirim yang melanggar. Bunyi lengkapnya ada di bagian "Anti Slop & Kebijakan Platform" di tiap SKILL.md.

### 4.5 Pemeran dan maskot itu milik kreator aslinya — buat punyamu sendiri

Di dalam skill ada nama-nama pemeran, maskot, dan profil tokoh. Itu adalah **pemeran seri milik kreator asli skill ini** (sebagai contoh: pemeran utama bawaan seri /roblox bernama Habibi, dengan maskot presenter bernama Jangkar). Anggap itu contoh yang menunjukkan *format* pencatatan pemeran — untuk produksimu sendiri:

1. Tentukan pemeranmu: nama, penampilan pembeda, aturan yang tidak boleh dilanggar (misalnya atribut yang selalu dipakai).
2. Minta Muse mencatatnya sebagai roster resmi serimu dan mengunci builder/rig tokohnya, supaya tokoh tidak berubah rupa antarvideo.
3. Ganti profil suara per tokoh mengikuti pemeranmu.

Langkah ini penting: sistem kualitas di bagian 5 bergantung pada identitas tokoh yang terkunci.

---

## 5. Sistem kualitas bersama — kenapa Muse banyak bertanya dan memeriksa

Hal-hal ini akan kamu temui di semua skill. Ini bukan birokrasi; masing-masing lahir dari kegagalan produksi yang nyata.

- **Asset Gate (gerbang aset).** Sebelum tabel scene dikunci dan sebelum render apa pun, Muse menyusun `ASSET-CHECKLIST.md` khusus video itu: daftar aset satu per satu (tokoh, properti, latar) dengan status ADA/BELUM. Yang BELUM harus dibangun dan dibuktikan lewat gambar uji **sebelum** render. Tujuannya: tidak ada lagi kejadian "sudah render, ternyata aset X tidak ada".
- **Isaac Check.** Tiga disiplin anti "kelihatan AI": (1) identitas tokoh hanya satu dan terkunci — tidak ada lembar tebakan banyak pose; (2) kalau gambar referensi bertentangan dengan teks adegan, **gambar yang menang** — referensinya yang diperbaiki, bukan teksnya diakali; (3) setiap beat wajib menyebut kameranya sebagai **sudut · lensa · cahaya** — kata "cinematic" bukan spesifikasi kamera.
- **Send Check.** Tiga cek dari sisi bahan, cahaya, kamera: (1) **bahan** — tidak ada warna flat; setiap material diberi variasi noise/kotoran/kekasaran, karena permukaan asli tidak ada yang mulus sempurna (satu pengecualian terkunci: `/roblox` mengganti poin bahan ini dengan ROBLOX PADAT — plastik flat ber-studs + set padat tiga lapis, karena tekstur realistis membuatnya berhenti terlihat seperti Roblox); (2) **cahaya** — cahaya harus memantul: satu sumber kunci + cahaya langit + pantulan berwarna dari permukaan sekitar (prinsipnya, diterapkan sesuai kemampuan pipeline masing-masing); (3) **kamera** — ketinggian setara mata (±1,6 m) sebagai bawaan untuk adegan POV/pembuka, memandang *ke dalam* ruang, bukan kamera melayang yang datar.
- **Overlay HIDUP.** Kehidupan ada di *antara* aksi besar: napas dan kedipan tokoh, jeda reaksi sebelum merespons, gerakan ambien dunia, kamera yang bernapas, tiga lapis suara hidup, dan properti yang ingat keadaannya. Di QC ada cek khusus: ditonton tanpa suara, tidak boleh ada 3 detik yang terasa mati (kecuali beat hening yang memang disengaja).
- **Overlay RENDER (`/render`).** Untuk video render-by-code: satu sumber bayangan bernama, contact shadow, kamera dan juice yang direncanakan per beat di baris `RENDER:` tabel scene, anti-cacat gate di storyboard stills, dan mastering audio -14 LUFS terukur dari file final. Lihat 3.15.
- **Bukti gaya (style proof).** Gaya/standar baru tidak langsung dikunci: satu contoh pendek dibuktikan dulu di standar penuh, kreator menilai, baru dikunci/dibatch/diposting. Placeholder flat adalah bukti gagal. Lihat 3.16.
- **Delivery Narasi = Adegan (skill bernarasi).** Satu klausa narasi = satu kejadian harfiah terlihat di gambar, mulai pada kata pemicunya; rantai maksudnya normal → anomali → reaksi tokoh menerjemahkan arti → bukti fisik → makna terungkap → akibat, supaya penonton awam paham adegan dari gambarnya, bukan cuma dari suara. Arah gerak dinilai dari layar penonton (membesar = maju, mengecil = mundur): mundur yang penting secara cerita memakai shot samping 3/4 agar tidak terbaca maju ke kamera, dan QC antar-frame memeriksa arah + perubahan skala di layar, bukan cuma kaki melangkah. Storyboard Gate 3 menunjukkan kejadian tiap klausa; QC Gate 5 membuktikannya dengan tabel timestamp | klausa | kejadian terlihat | sesuai/tidak dari MP4 final plus uji pemahaman bisu (contact sheet tanpa narasi harus bisa diceritakan ulang maksudnya). Klausa gagal = render ulang beat itu, bukan kompromi yang ditulis lolos. Dosisnya per host: elemen/angka/hero di `/motion`, fakta pill + zoom frontal di `/diorama`, komponen/label ter-highlight di style pack, standar penuh tokoh+adegan di `/roblox`, `/stickman`, `/onthel`; `/hidup` membawanya sebagai rujukan overlay.

Konsekuensi praktis buatmu: Muse akan sering berhenti untuk checklist, tabel scene, dan laporan QC yang jujur — termasuk melaporkan kekurangan hasil apa adanya. Itu memang desainnya.

---

## 6. FAQ & troubleshooting

**Muse tidak menemukan skill-nya / perintahku dianggap teks biasa.**
Penyebab paling umum: folder skill belum berada di `~/workspace/custom-skills/` (cek lagi strukturnya — file `SKILL.md` harus ada di dalam folder skill, bukan tertimbun satu folder lebih dalam), atau chat-nya dibuka sebelum skill dipasang. Solusi: periksa foldernya, lalu **buka chat baru** dan coba lagi. Kamu juga bisa bertanya langsung: *"cari skill untuk bikin video roblox"* — Muse akan mencari di katalog skill-nya.

**Muse menjalankan skill tapi berhenti bertanya di tengah.**
Itu disengaja. Checklist, tabel scene, dan gerbang persetujuan adalah titik berhenti resmi. Balas saja kode/persetujuan yang diminta. Kalau kamu ingin lebih sedikit berhenti untuk video pendek, katakan di awal: *"pakai rekomendasi kamu semua"* — kecuali gerbang `/motion`, yang tidak pernah boleh dilewati otomatis.

**Apakah aku perlu memasang program render sendiri?**
Tidak. Semua kebutuhan teknis (Node.js, ffmpeg, library render) berada di lingkungan kerja Muse dan ditangani Muse. Kalau ada yang kurang, Muse akan menyiapkannya atau melaporkan dengan jelas apa yang menghalangi — kamu tidak perlu membuka terminal.

**Bisa untuk platform selain Shorts/TikTok?**
Master video dibuat satu versi vertikal 9:16 yang berlaku untuk Shorts, TikTok, dan Reels sekaligus — memang itu standarnya, tanpa potongan per platform. Durasi mengikuti isi: fakta cepat/punchline 15–30 detik, edukasi ±60 detik, cerita berplot 60–90 detik. Di luar itu, sebutkan kebutuhanmu di checklist (misalnya format horizontal untuk video panjang /stickman) dan Muse akan menyesuaikan bila skill-nya mendukung.

**Musiknya boleh pakai lagu terkenal?**
Tidak. Aturan lisensinya keras: hanya CC0 atau sintesis. Ini melindungi channel-mu dari klaim hak cipta.

**Aku mau mengubah aturan di skill-nya. Bagaimana?**
Cukup katakan di chat, misalnya: *"update skill /roblox: mulai sekarang durasi bawaan 45 detik"*. Muse akan mengedit `SKILL.md` yang terpasang dan menerapkannya sejak produksi berikutnya. Untuk perubahan besar, minta Muse menunjukkan dulu bunyi aturan barunya sebelum disimpan.

**Hasil videonya kurang bagus / ada yang salah.**
Sampaikan secara spesifik (menit/detik ke berapa, apa yang salah). Pola perbaikannya: hanya adegan/frame yang terdampak yang diperbaiki dan di-render ulang, bukan seluruh video — dan Muse wajib melaporkannya sebagai perbaikan, bukan menyembunyikannya.

---

## 7. Lisensi & kredit

Skill-skill di repo ini dirilis dengan **lisensi MIT** (lihat file `LICENSE`): bebas kamu pakai, salin, ubah, dan jadikan dasar pipeline-mu sendiri, termasuk untuk keperluan komersial, selama pemberitahuan lisensinya dipertahankan.

Kredit tidak diwajibkan secara hukum, tapi sangat dihargai — kalau skill ini membantumu, sebutan singkat untuk repo ini atau tagar **#build_with_muse** di video hasil produksimu sudah lebih dari cukup.

Selamat memproduksi!
