# ASMR Video (/asmr)

Skill video ASMR hujan fotorealistik Habibi. Dibuat 2026-12-13 atas perintah
Habibi ("tambahin jadi skill kita ya /asmr") setelah contoh pertama
`~/workspace/your_files/asmr-hujan/asmr-hujan-teras-kampung-contoh.mp4`
(720×1280, 10 detik, teras kampung + atap seng + halaman tanah basah)
dibuat sebagai jawaban referensi ASMR hujan @abdullahridhos di Threads
(template "t2" di akun Muse lain: batch video hujan acak untuk FB Pro).

## Pemicu

- `/asmr` + tema/jumlah, mis. `/asmr 6 video acak`, `/asmr sawah mendung`,
  `/asmr malam atap seng`.
- Tanpa detail: tawarkan checklist intake singkat (kode di bawah), tunggu
  jawaban Habibi atau "gas" untuk rekomendasi default.

## Intake (kode)

1. Jumlah: A=1 · B=3 · C=6 (maksimal 6 video per pesan; batch lebih besar
   dibagi per pesan berikutnya, jangan janji lebih)
2. Adegan: A=acak dari bank adegan · B=teras kampung · C=gang kampung ·
   D=sawah/jalan tanah · E=jendela kamar · F=hutan/kebun · G=sungai/batu ·
   H=atap seng malam
3. Intensitas: A=gerimis · B=deras (default) · C=badai petir jauh
4. Waktu: A=sore mendung (default) · B=pagi berkabut · C=malam lampu hangat
5. Kamera: A=diam handheld halus (default) · B=push-in sangat pelan ·
   C=tilt dari genangan ke latar
6. Durasi hasil: A=10 detik apa adanya · B=diperlambat 0,8× jadi ±12 detik
   (ffmpeg setpts+atempo, audio ikut melambat natural)

Default rekomendasi: 1C 2A 3B 4A 5A 6A.

## Aturan realisme terkunci (inti skill ini)

Target: terlihat seperti rekaman HP asli, BUKAN sinematik AI. Kelemahan
referensi yang wajib dihindari: teks papan nama ngaco/berubah, objek pindah
posisi sendiri, air atap deras tapi cipratan tanah minim, sunset cerah saat
hujan, warna oversaturated, kamera melayang terlalu mulus.

- **Tanpa teks sama sekali**: tidak ada papan nama, poster, tulisan di dinding,
  watermark, logo. Teks adalah sumber artefak AI paling gampang ketahuan.
- **Tanpa orang dan hewan**: tidak ada tangan/kaki nyempil di tepi frame.
- **Cuaca konsisten**: langit mendung kelabu natural saat hujan deras;
  dilarang sunset cerah/neon kecuali Habibi minta eksplisit. Malam = satu
  sumber lampu hangat realistis, bukan neon warna-warni.
- **Fisika hujan sepadan**: garis hujan di udara, cipratan + riak cincin di
  genangan, tetesan/aliran dari atap, dan gerakan daun kena hujan harus satu
  intensitas. Hujan deras di udara = cipratan ramai di tanah.
- **Warna natural** mendung, kontras wajar, tidak ada vignette berat,
  tidak ada bokeh tetesan raksasa.
- **Kamera HP**: diam dengan goyangan handheld sangat halus atau gerak sangat
  pelan; dilarang glide melayang mulus ala drone.
- **Adegan Indonesia yang masuk akal**: teras + atap seng, halaman tanah,
  daun pisang, pagar kayu, jalan tanah, sawah, warung tanpa tulisan,
  jendela berembun. Detail boleh kaya tapi tidak ada yang mustahil.

## Bank adegan (untuk mode acak, jangan ulang adegan sama dalam satu batch)

1. Teras kampung, atap seng netes, halaman tanah + genangan, daun pisang
2. Gang kampung basah sore mendung, dinding polos tanpa poster/tulisan
3. Jalan tanah tepi sawah mendung, genangan beriak, padi hijau (bukan sunset)
4. Jendela kamar berembun, tetesan mengalir di kaca, luar blur hijau basah
5. Kebun/hutan tropis, hujan di daun lebar, tanah berlumpur, kabut tipis
6. Tepi sungai berbatu, hujan memercik di permukaan air, arus pelan
7. Atap seng malam, lampu teras hangat satu, hujan deras + petir jauh samar
8. Halaman masjid/surau kampung kosong (tanpa tulisan), lantai basah memantul
9. Kolam ikan pekarangan, riak hujan rapat, daun talas di tepi
10. Jalan desa aspal basah, lampu jalan satu, genangan memantulkan cahaya wajar

## Produksi

- Generate per video dengan media.generate_video: vertikal 9:16, ±10 detik.
- Prompt wajib memuat: adegan spesifik, "fotorealistik seperti rekaman HP
  asli, bukan sinematik berlebihan", aturan realisme di atas yang relevan,
  dan audio: "suara hujan natural ASMR saja (tetesan atap/cipratan sesuai
  adegan), tanpa musik, tanpa suara orang".
- Batch: maksimal 6 video per pesan Habibi. Kalau satu adegan gagal,
  laporkan apa adanya, jangan diam-diam mengganti tema.
- Simpan hasil ke `~/workspace/your_files/asmr-hujan/` dengan nama
  `asmr-hujan-<adegan>-<n>.mp4`.

## QC wajib sebelum kirim

- ffprobe: 720×1280 (atau 9:16), durasi ±10 detik (atau ±12 bila 0,8×),
  ada stream audio.
- Contact sheet frame (tiap ±2 detik) diperiksa visual: tidak ada teks,
  tidak ada orang/hewan, objek tidak berubah bentuk/posisi secara mustahil,
  warna natural, hujan terlihat di udara DAN cipratan/riak di tanah.
- Audio dicek levelnya (volumedetect): tidak bisu, tidak clipping parah.
- Video yang gagal QC: regenerate adegan itu sekali; kalau masih gagal,
  kirim yang lolos dan sebutkan yang gagal beserta alasannya.

## Paket kirim + approval

- Kirim video sebagai lampiran + caption siap salin + hashtag secukupnya
  (mis. #asmrhujan #suarahujan #hujan #asmrindonesia) — caption tidak
  mengklaim rekaman asli; label AI-generated dipakai saat posting.
- Berhenti di approval Habibi. Jangan posting, menjadwalkan, atau mengirim
  ke webhook/platform mana pun tanpa ACC eksplisit di chat.
- Jadwal upload (mis. per jam untuk FB Pro) hanya dibuat bila Habibi minta,
  dan posting tetap keputusan dia.
