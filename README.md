# naturalnihbro

Skill Claude untuk menulis dan menyunting teks bahasa Indonesia supaya terbaca natural. Kaidahnya benar, ragamnya pas dengan medium, pola khas keluaran AI dibuang, dan suara penulisnya tetap terdengar.

Versi **1.0.0** (14 Desember 2026).

## Isinya apa

naturalnihbro menyatukan dua skill bahasa Indonesia yang saling melengkapi:

- **bahasa-skills** kuat di sisi *menulis*: aturan anti AI-slop, kata baku, EYD V, lima tingkat ragam, dan aturan khusus untuk marketing, website, SEO, serta karya ilmiah.
- **humanizer-indonesia** kuat di sisi *menyunting*: alur delapan langkah untuk teks yang terasa kaku, terasa terjemahan, atau terasa buatan model, lengkap dengan katalog tell AI, uji kalke, preset suara, dan audit hasil Gemini/ChatGPT.

Di atas keduanya ada satu berkas pemandu ([SKILL.md](SKILL.md)) yang memilih jalur kerja dari permintaanmu, lalu memutuskan aturan mana yang menang ketika kedua sumber berbeda pendapat.

## Empat jalur kerja

| Jalur | Kapan dipakai | Hasil yang kamu terima |
|---|---|---|
| **A. Tulis** | Bikin teks baru: caption, artikel, email, landing page, abstrak | Naskah jadi, plus catatan asumsi kalau ada |
| **B. Cek** | Periksa ejaan, kata baku, frasa slop, atau suntingan ringan | Laporan temuan per kalimat |
| **C. Humanize** | Tulis ulang teks jadi yang kaku, terasa AI, atau terasa terjemahan | Draf revisi, temuan audit, daftar keputusan diksi, tabel metrik sebelum dan sesudah, poin konfirmasi |
| **D. Audit** | Teks sudah disunting model lain dan perlu dicek kerusakannya | Tabel perbandingan versi lama dan baru, lalu pertanyaan untuk keputusan yang jadi wewenangmu |

Kategori ditentukan dari tempat teks akan tayang. Artikel tentang produk tetap diperlakukan sebagai artikel SEO, dan caption tentang hasil riset tetap caption.

## Pemasangan

**Claude Code (Windows).** Clone langsung ke folder skill pengguna:

```powershell
git clone https://github.com/rdfariz/naturalnihbro "$env:USERPROFILE\.claude\skills\naturalnihbro"
```

**Claude Code (macOS/Linux).**

```bash
git clone https://github.com/rdfariz/naturalnihbro ~/.claude/skills/naturalnihbro
```

Buka sesi baru supaya skill terbaca.

**Claude.ai (web, desktop, mobile).** Kompres folder `naturalnihbro` menjadi ZIP dengan folder itu di akar arsip, lalu unggah di bagian Skills pada pengaturan Claude.

Skrip pemeriksa butuh Python 3 tanpa pustaka tambahan.

## Cara pakai

Skill ini aktif sendiri setiap kali tugasnya menyangkut teks bahasa Indonesia. Kamu juga bisa memanggilnya langsung:

```
/naturalnihbro tulis caption IG untuk kopi susu gula aren, persona teman, 3 varian
/naturalnihbro cek draf-email.md ragam konsultatif
/naturalnihbro humanize abstrak.docx akademik
/naturalnihbro audit bab3-gemini.md, versi lamanya bab3.md
```

Perintah lama dari sumbernya, seperti `/humanizer-id`, tetap dikenali.

## Skrip pemeriksa

Dua skrip ini cuma membaca berkas yang kamu sebut. Tidak ada akses jaringan, dan tidak ada berkas yang ditulis.

```powershell
python skills\bahasa-inti\scripts\periksa.py --ragam konsultatif draf.md
```

`periksa.py` menandai kata tidak baku, frasa slop, tanda pisah, salah tulis *di-*/*di*, kapital judul, dan panjang judul SEO (`--seo`). Ragam yang tersedia: `beku`, `resmi`, `konsultatif`, `santai`, `akrab`.

```powershell
python skills\humanizer-indonesia\scripts\metrik.py draf.md --preset semiformal
```

`metrik.py` mengukur ritme kalimat, nominalisasi, konektor, kepadatan kata pemadat, daftar tiga butir, dan penyangkalan antisipatif. Presetnya `akademik`, `ajar`, dan `semiformal`. Ambangnya dikalibrasi dari tulisan penulis humanizer-indonesia, jadi untuk tulisanmu sendiri angkanya petunjuk arah, bukan vonis.

Nol temuan dari kedua skrip belum berarti tulisannya bagus. Kalke dan kalimat yang bisa ditempel di topik apa pun hanya ketahuan saat dibaca.

## Pakai suaramu sendiri

Jalur humanize paling bagus hasilnya kalau ada contoh tulisanmu. Ada dua cara:

1. Lampirkan dua atau tiga tulisanmu di percakapan, lalu minta disunting mengikuti gaya itu.
2. Buat preset permanen: salin `skills/humanizer-indonesia/references/voice-template-id.md` menjadi `voice-<namamu>-id.md`, lalu isi dari korpus tulisanmu. Skill otomatis memakai preset `voice-*.md` selain milik penulis asli.

Tanpa contoh tulisan, skill memakai suara netral sesuai register dan memberi tahu bahwa kalibrasi suara tidak dilakukan.

## Batasan

- Hasil humanize adalah **draf untuk kamu sunting**, bukan teks jadi. Pengukuran di humanizer-indonesia menunjukkan bahwa suntingan tangan penulis tetap yang paling mengubah hasil.
- Skill ini tidak dibuat untuk mengakali GPTZero, Turnitin, atau detektor AI lain. Kalau kampus, jurnal, atau kantormu mewajibkan pengungkapan pemakaian AI, ungkapkan.
- Teks berbahasa Inggris, paten, kontrak, peraturan, kutipan langsung, dan instrumen penelitian tervalidasi tidak ditulis ulang.
- Angka, sitasi, dan klaim tidak diubah diam-diam. Yang meragukan masuk daftar poin konfirmasi.

## Struktur folder

```
naturalnihbro/
├── SKILL.md                     pemandu jalur dan aturan penengah
├── README.md
├── lisensi/                     lisensi MIT kedua proyek sumber
└── skills/
    ├── bahasa-inti/             fondasi: larangan, kaidah, EYD V, periksa.py
    ├── bahasa-marketing/        caption, iklan, email promosi, media sosial
    ├── bahasa-website/          landing page, microcopy, UX writing
    ├── bahasa-seo/              artikel SEO, kata kunci, title dan meta
    ├── bahasa-peneliti/         skripsi, jurnal, abstrak, sitasi
    └── humanizer-indonesia/     alur humanize 8 langkah, katalog tell AI, preset suara, metrik.py
```

## Referensi dan kredit

naturalnihbro tidak akan ada tanpa dua proyek ini. Isi folder `skills/` disalin dari keduanya tanpa diubah, dan semua kredit aturan, katalog, serta skrip milik penulis aslinya.

| Proyek | Penulis | Versi yang dipakai | Lisensi |
|---|---|---|---|
| [alvinindra/bahasa-skills](https://github.com/alvinindra/bahasa-skills) | Alvin Indra | 1.4.1, commit `3db6504` (22 November 2026) | MIT |
| [adhiprib/humanizer-indonesia](https://github.com/adhiprib/humanizer-indonesia) | Pribadi Mumpuni Adhi | 1.7.2, commit `05231b5` (18 November 2026) | MIT |

Yang diambil dari **bahasa-skills**: seluruh isi `skills/` (bahasa-inti, bahasa-marketing, bahasa-website, bahasa-seo, bahasa-peneliti) beserta `periksa.py`. Riset pendukung, contoh keluaran, dan daftar sumbernya (kerangka ragam Ivan Lanin, kajian *excess vocabulary*, kerangka Antislop, dan lainnya) ada di folder `sumber/` dan `penelitian/` repo aslinya.

Yang diambil dari **humanizer-indonesia**: `SKILL.md`, katalog `id-ai-tells.md`, preset suara `voice-prib-id.md` dan kerangkanya, serta `metrik.py`. Riwayat pengukuran detektor dan versi portabel untuk ChatGPT/Gemini ada di repo aslinya.

Yang ditambahkan naturalnihbro: berkas pemandu `SKILL.md` (pemilihan jalur, pemetaan register ke ragam, delapan keputusan untuk aturan yang bentrok, aturan pemakaian kedua skrip) dan README ini.

Kalau skill ini berguna, beri bintang ke kedua repo sumbernya.

## Lisensi

MIT, lihat [LICENSE](LICENSE). Teks lisensi asli kedua proyek sumber ada di [lisensi/LICENSE-bahasa-skills](lisensi/LICENSE-bahasa-skills) dan [lisensi/LICENSE-humanizer-indonesia](lisensi/LICENSE-humanizer-indonesia).
