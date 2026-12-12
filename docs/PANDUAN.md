# Panduan Penggunaan — Muse Video Skills

Panduan lengkap berbahasa Indonesia untuk mendapatkan, memasang, dan memakai 7 skill produksi video di repo ini. README utama repo ini berbahasa Inggris; dokumen ini adalah pendalaman versi Indonesianya.

---

## 1. Apa ini?

Repo ini berisi **kumpulan skill produksi video untuk Muse** — agen AI personal dari Meta. Dengan skill-skill ini, Muse bisa memproduksi video vertikal pendek (YouTube Shorts / TikTok / Reels) dari awal sampai jadi: menulis naskah, menyusun adegan, me-render gambar dan suara, memeriksa kualitas, sampai menyiapkan paket posting (judul, deskripsi, hashtag).

### Apa itu "skill" di Muse?

Skill adalah **buku panduan kerja (playbook)** yang dimuat Muse saat dibutuhkan. Wujudnya sederhana: sebuah folder berisi file `SKILL.md` (kadang ditemani `skill.yaml`) yang menuliskan langkah-langkah, aturan, dan standar kualitas untuk satu jenis pekerjaan. Saat kamu memberi perintah yang cocok, Muse membaca playbook itu dan menjalankannya persis seperti tertulis — bukan mengarang alur sendiri setiap kali.

Analogi gampangnya: Muse adalah pekerjanya, skill adalah SOP-nya. Tanpa skill, Muse mengerjakan video dengan caranya sendiri yang berubah-ubah. Dengan skill, setiap video mengikuti alur dan standar yang sama.

### Tujuh skill di repo ini

| Perintah | Format video |
|---|---|
| `/roblox` | Video 3D gaya Roblox (Three.js): narasi POV orang pertama + dialog bersuara, pemeran blocky yang terkunci |
| `/stickman` | Video stickman yang digambar murni dengan kode (Canvas 2D), dua mode: B1 garis minimal di kertas, B2 tokoh kartu berwarna di dunia berlayer |
| `/motion` | Video motion graphics penjelasan (Remotion): tipografi kinetik, vektor SVG orisinal, presenter maskot terkunci, 5 gerbang persetujuan |
| `/onthel` | Video 3D gaya sepeda onthel: kampung kecil Indonesia, pengendara low-poly berproporsi manusia, sepeda klasik detail |
| `/hidup` | Lapisan "dunia hidup" (overlay) untuk skill lain: tokoh bernapas/berkedip, dunia bergerak sendiri, suara hidup, properti yang ingat keadaannya |
| `/gantipresenter` | Mengedit video yang kamu unggah: presenter aslinya diganti maskot animasi 3D, plus dubbing Indonesia dan subtitle bakar |
| `/color-pencil` | Video gaya gambar pensil warna di kertas: goresan bergetar, arsir, animasi line-boil — semuanya digambar dengan kode |

Keenam skill pembuat video berbagi pola yang sama: **checklist berkode → persetujuanmu → tabel scene → produksi → QC → paket posting**. Detail polanya ada di bagian 3.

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
2. **Salin folder skill yang kamu mau.** Di dalam repo ada folder `skills/` berisi 7 folder skill. Salin folder yang kamu butuhkan (boleh semuanya) ke direktori custom skills di workspace Muse-mu:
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

**Contoh percakapan:**

```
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

**Alurnya:** meniru pola `/roblox` (checklist berkode, lalu tabel scene + gambar storyboard di gerbangnya masing-masing — total 5 gerbang persetujuan), tapi dunia dan tokohnya berbeda total: kampung kecil Indonesia, pengendara berproporsi manusia, dan sepeda onthel klasik yang detail (roda berjari-jari berputar, pedal dan kaki sinkron). Cocok untuk cerita keseharian, nostalgia, dan keliling kampung.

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

### 3.8 Contoh hasil nyata — satu contoh terbaik per skill

Skill-skill ini bukan teori: masing-masing sudah dipakai memproduksi video beneran dari awal sampai jadi. Ini satu contoh terbaik untuk tiap skill — perhatikan teknik yang ditunjukkannya:

- **`/roblox` — ["Ada yang Ikut Jaga di Pos Ronda", Part 1](../examples/roblox-ikut-jaga-part1.mp4)** (55,0 detik, 720x1280, 30fps). Pembuka seri horor desa 3 bagian. Perhatikan: narasi POV orang pertama yang menyambung ke dialog bersuara, suara tokoh yang terkunci, caption stiker kinetik per kata, dan musik tema yang wajib ada — semua ciri khas pipeline /roblox murni.
- **`/hidup` — ["Penjaga Terakhir", Part 3 seri yang sama](../examples/hidup-ikut-jaga-part3.mp4)** (56,5 detik, 720x1280). Ini penerapan penuh pertama overlay /hidup di atas /roblox. Perhatikan: tokoh bernapas dan berkedip, ada jeda reaksi sebelum merespons, ambien malam yang hidup, dan properti yang ingat keadaannya antaradegan — bandingkan rasanya dengan Part 1 yang belum memakai /hidup.
- **`/stickman` — [Tes Pos Ronda stickman v2](../examples/stickman-pos-ronda-v2.mp4)** (29,12 detik, 720x1280). Cerita jaga malam bergaya garis minimal yang digambar murni dengan kode. Perhatikan sistem kamera 2D-nya: pergantian framing wide / medium / close-up / macro yang membuat gambar sederhana tetap terasa sinematik.
- **`/motion` — ["Cara Membuat Motion Grafis"](../examples/motion-cara-membuat-motion-grafis.mp4)** (99,47 detik, 1080x1920). Penjelasan motion graphics resolusi penuh yang melewati kelima gerbang persetujuan. Perhatikan: presenter maskot yang terkunci dan tidak berubah rupa, tipografi kinetik, dan subtitle stiker kata per kata.
- **`/onthel` — [Tes gowes keliling kampung](../examples/onthel-keliling-kampung.mp4)** (10,0 detik, 720x1280). Gowes santai dari kampung menuju sawah berpetak. Perhatikan detail sepedanya: roda berjari-jari yang berputar dengan pedal dan kaki yang sinkron, plus kamera ikuti bergaya game.
- **`/gantipresenter` — [Edit PhoneBot](../examples/gantipresenter-phonebot.mp4)** (58,4 detik). Video presenter yang sudah ada diedit ulang: presenter aslinya diganti maskot animasi 3D yang berperan sebagai streamer, audio diganti dubbing Bahasa Indonesia, subtitle dibakar ke video. Hasilnya diverifikasi frame demi frame — tidak ada satu pun sisa presenter asli yang bocor.
- **`/color-pencil` — belum ada contoh produksi.** Ini skill terbaru di repo ini; produksi pertamanya masih ditunggu. Baris ini akan diisi begitu contoh pertamanya jadi — kami tidak mengarang contoh yang belum ada.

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

- **Bawaan (gratis):** Microsoft Edge TTS dengan profil suara per tokoh (suara laki-laki/perempuan Bahasa Indonesia + pengaturan kecepatan/nada per karakter). Ini yang dipakai skill secara default dan tidak berbayar.
- **Suaramu sendiri:** untuk `/motion`, sumber suara yang diutamakan adalah **rekaman suaramu** membaca naskah per scene yang sudah disetujui. Kalau rekaman belum ada, Muse memakai TTS dan **wajib menyatakannya terus terang** — Muse tidak akan pernah mengklaim suara TTS sebagai suaramu.
- Profil suara per tokoh disimpan sebagai tabel di dalam skill; sesuaikan nama tokoh dan profilnya dengan pemeranmu.

### 4.4 Musik dan efek suara

Aturan keras di semua skill: **hanya musik/SFX berlisensi CC0 atau yang disintesis sendiri** — tidak pernah musik komersial tanpa lisensi dan tidak pernah suara comotan dari game/karya orang. Skill menyebut sumber CC0 sebagai contoh; kamu bebas menunjuk folder/library CC0 milikmu sendiri. Yang tidak boleh berubah: musik latar sesuai tema itu **wajib ada** di setiap video (dengarkan aturannya di checklist).

### 4.5 Pemeran dan maskot itu milik kreator aslinya — buat punyamu sendiri

Di dalam skill ada nama-nama pemeran, maskot, dan profil tokoh. Itu adalah **pemeran seri milik kreator asli skill ini** (sebagai contoh: pemeran utama bawaan seri /roblox bernama Habibi, dengan maskot presenter bernama Jangkar). Anggap itu contoh yang menunjukkan *format* pencatatan pemeran — untuk produksimu sendiri:

1. Tentukan pemeranmu: nama, penampilan pembeda, aturan yang tidak boleh dilanggar (misalnya atribut yang selalu dipakai).
2. Minta Muse mencatatnya sebagai roster resmi serimu dan mengunci builder/rig tokohnya, supaya tokoh tidak berubah rupa antarvideo.
3. Ganti profil suara per tokoh mengikuti pemeranmu.

Langkah ini penting: sistem kualitas di bagian 5 bergantung pada identitas tokoh yang terkunci.

---

## 5. Sistem kualitas bersama — kenapa Muse banyak bertanya dan memeriksa

Keempat hal ini akan kamu temui di semua skill. Ini bukan birokrasi; masing-masing lahir dari kegagalan produksi yang nyata.

- **Asset Gate (gerbang aset).** Sebelum tabel scene dikunci dan sebelum render apa pun, Muse menyusun `ASSET-CHECKLIST.md` khusus video itu: daftar aset satu per satu (tokoh, properti, latar) dengan status ADA/BELUM. Yang BELUM harus dibangun dan dibuktikan lewat gambar uji **sebelum** render. Tujuannya: tidak ada lagi kejadian "sudah render, ternyata aset X tidak ada".
- **Isaac Check.** Tiga disiplin anti "kelihatan AI": (1) identitas tokoh hanya satu dan terkunci — tidak ada lembar tebakan banyak pose; (2) kalau gambar referensi bertentangan dengan teks adegan, **gambar yang menang** — referensinya yang diperbaiki, bukan teksnya diakali; (3) setiap beat wajib menyebut kameranya sebagai **sudut · lensa · cahaya** — kata "cinematic" bukan spesifikasi kamera.
- **Send Check.** Tiga cek dari sisi bahan, cahaya, kamera: (1) **bahan** — tidak ada warna flat; setiap material diberi variasi noise/kotoran/kekasaran, karena permukaan asli tidak ada yang mulus sempurna; (2) **cahaya** — cahaya harus memantul: satu sumber kunci + cahaya langit + pantulan berwarna dari permukaan sekitar (prinsipnya, diterapkan sesuai kemampuan pipeline masing-masing); (3) **kamera** — ketinggian setara mata (±1,6 m) sebagai bawaan untuk adegan POV/pembuka, memandang *ke dalam* ruang, bukan kamera melayang yang datar.
- **Overlay HIDUP.** Kehidupan ada di *antara* aksi besar: napas dan kedipan tokoh, jeda reaksi sebelum merespons, gerakan ambien dunia, kamera yang bernapas, tiga lapis suara hidup, dan properti yang ingat keadaannya. Di QC ada cek khusus: ditonton tanpa suara, tidak boleh ada 3 detik yang terasa mati (kecuali beat hening yang memang disengaja).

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
