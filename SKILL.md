---
name: pembentuk-naskah
description: Membentuk naskah produksi dari lembar fakta — untuk dokumenter (termasuk dokumenter panjang gaya Fern), narasi video, dan format stickman. Berdiri sendiri: masukannya lembar fakta terverifikasi, keluarannya dokumen naskah terkunci (header register/diksi, peta beat, baris narasi/dialog dengan nuansa emosi, niat visual per beat, estimasi durasi) yang siap dipakai skill produksi mana pun (stickman-by-richy, jalur dokumenter clipper, format faceless). Memuat doktrin terkunci: aturan keras fakta, register sebelum diksi, gerbang humanize, emosi campuran dominan/bocor, hook yang tidak bisa ditawar, ritme narasi terukur. Gunakan saat diminta menulis, membentuk, atau memperbaiki naskah dari bahan fakta.
---

# Pembentuk Naskah

Skill ini hanya membentuk **naskah**. Ia tidak memproduksi suara, gambar, atau video — keluaran­nya adalah dokumen naskah terkunci yang menjadi masukan skill produksi (§7).

Doktrin di §2–§5 diangkat utuh dari tahap naskah `stickman-by-richy` (keputusan terkunci L7, L8, dan L9 di SKILL sumber, `references/naskah.md`, `references/audio.md`, `references/templates.md`) — termasuk gerbang persetujuan user di §5.3. Adaptasi khusus dokumenter ditandai **[dokumenter]** di tempatnya; butir yang diimpor dari doktrin di luar sumber ini (mis. doktrin tempo clipper di §2.6) ditandai asal-usulnya di tempatnya juga. Bila ada pertentangan antara skill ini dan skill sumber, skill sumber yang berlaku dan konfliknya dilaporkan ke user.

Tiga prinsip yang mengikat seluruh skill:

1. **Naskah hanya memakai isi lembar fakta.** Tidak ada fakta dari ingatan, karangan, atau "kebenaran puitis".
2. **Keputusan diambil di depan.** Register, mode genre, dan diksi diputuskan dan dicatat sebelum satu baris pun ditulis.
3. **Naskah dikunci lewat gerbang.** Naskah belum jadi sebelum lolos seluruh daftar cek §5.
4. **Verdict user adalah kunci terakhir (L9).** Naskah yang lolos semua cek internal tetap belum terkunci sebelum ditunjukkan ke user dan disetujui (§5.3); penilaian user mengalahkan metrik dan hasil checklist mana pun.

## 1. Masukan wajib: lembar fakta (gerbang masuk)

Naskah **tidak mulai** sebelum lembar fakta lolos cek bagian ini — padanan gerbang G1 di skill sumber.

### 1.1 Format lembar fakta — `fakta-<slug>.md`

```
# Fakta: <judul>
| # | Fakta | Sumber 1 | Sumber 2 | Status |
|---|---|---|---|---|
| F1 | <fakta> | [judul, tanggal] | [judul, tanggal] | 2 sumber |
| F2 | <angka yang bertentangan antar sumber> | ... | ... | kisaran — tulis kualitatif |
| F3 | <klaim satu sumber> | [judul] | — | SATU SUMBER — hanya dengan rumusan berjarak, atau buang |
```

Ditambah, bila relevan:

- **Kondisi lingkungan & properti menurut sumber** (satu-dua baris di bawah tabel).
- **Data visual (WAJIB untuk tokoh nyata):** gaya/panjang rambut, sisi tubuh setiap luka atau keadaan asimetris, tinggi relatif antar tokoh, pakaian per adegan, lampiran foto arsip. Butir yang tidak disebut sumber boleh diisi sebagai penahan tempat, ditandai **BUKAN FAKTA**, dan dipakai konsisten — tidak pernah naik status menjadi fakta.

### 1.2 Syarat kelengkapan (cek sebelum menulis)

- [ ] Setiap fakta terverifikasi **minimal 2 sumber independen**, atau ditandai SATU SUMBER.
- [ ] Angka yang bertentangan antar sumber ditulis sebagai kisaran atau kualitatif — tidak dipilih salah satu diam-diam.
- [ ] Klaim SATU SUMBER hanya boleh masuk naskah dengan **rumusan berjarak/atribusi** ("menurut …", "disebut-sebut", kualitatif). Kalau tidak bisa dirumuskan begitu, buang.
- [ ] Fakta tentang video/bahan referensi hanya dari berkasnya sendiri, bukan dari ingatan atau ulasan pihak lain.
- [ ] Untuk tokoh nyata: bagian data visual ada (atau penahan tempatnya ditandai BUKAN FAKTA).

Satu butir saja gagal → perbaiki lembar fakta dulu. Menulis naskah di atas lembar fakta yang belum lolos = dilarang (§8).

## 2. Keputusan di depan (dicatat di header naskah)

Semua keputusan di bagian ini diambil **sebelum menulis**, dan ditulis di header dokumen naskah (§6). Mengubahnya di tengah penulisan hanya boleh dengan mencatat alasannya di header.

### 2.1 Register — diputuskan SEBELUM diksi

Register adalah tingkat bahasa. Tiga pilihan:

- **santai** — bercerita akrab, kolokial ringan;
- **formal** — rapi dan sopan, tanpa slang, tetapi tetap lisan dan manusiawi, bukan bahasa siaran pers;
- **begundalan** — ceplas-ceplos, kasar-jalanan, slang padat, humor mentah.

Register mengikat **seluruh** naskah. Mencampur register tanpa alasan cerita = cacat naskah. Register break yang disengaja: tepat satu, di puncak.

### 2.2 Mode genre / POV — sumbu terpisah dari register

Mode genre (sudut orang) dan register (tingkat bahasa) adalah **dua keputusan berbeda**. Keduanya diputuskan di depan; jangan sampai tertukar.

Mode genre bukan pilihan bebas — kriterianya:

- **Tokoh nyata** (termasuk kisah survival orang nyata) → **biografi orang ketiga**. Orang kedua hanya untuk sapaan/ajakan pembuka.
- **Tokoh rekaan** → boleh survival imersif orang kedua (kala kini, penanda waktu sebagai engsel babak, satu sistem akuntansi sumber daya yang konsisten matematis).
- **Biografi / orang ketiga:** suara bercerita akrab; kutipan batin tokoh hanya bila ada di lembar fakta.

### 2.3 Catatan diksi — mengikuti register, ditulis sebelum teks dibuat

- kata ganti (lo/gue, kamu, atau Anda);
- kepadatan slang — slang hanya bila benar harfiah dan lolos uji suara narator, maksimal 2–3 per video pendek;
- panjang kalimat khas;
- kosakata yang dipakai dan yang dihindari.

### 2.4 Format target

Pilih satu dan catat: **dokumenter panjang** (10–20 menit), **dokumenter pendek / segmen** (< ±5 menit), **stickman**, atau **narasi faceless**. Format menentukan struktur §3 dan anggaran kata §2.6.

**[dokumenter]** Mode dokumenter diputuskan per video: **ekspositori** atau **pui­tis** — dicatat di header.

### 2.5 Kunci suara per tokoh — antarmuka, bukan produksi

Skill ini tidak memproduksi suara (§7), tetapi header naskah mencatat antarmukanya:

- **Narator dikunci per seri** (satu narator kontinu untuk seluruh seri; penggantian hanya keputusan user).
- **Tiap tokoh punya satu sumber suara sendiri** di seluruh seri; antar tokoh dianjurkan berbeda sumber (aturan F5 di skill sumber — produksi dan pengunciannya di lembar suara seri, bukan di sini).
- Yang dicatat di skill ini: daftar penutur + **nama penanda subtitle** tiap tokoh (§4.5).
- **Daftar pelafalan per produksi** adalah dokumen turunan naskah ini: disusun dari semua nama, angka, istilah asing, dan token suara di naskah, sebelum TTS pertama, dan diserahkan ke tahap suara (§7). Naskah dan subtitle tetap memakai ejaan benar — ejaan-ucap hanya hidup di daftar itu dan di input TTS.

### 2.6 Tempo dan anggaran kata

- Ritme acuan narasi: **±2,3–2,4 kata/detik**. Terukur untuk narator standar berjalan (Helio): 0,431 dtk/kata = 2,32 kata/dtk. Suara lain: tempo **diukur** dari rekaman nyata (Σ durasi bicara ÷ Σ kata, minimal 20 baris), tidak dipinjam dari suara lain.
- Estimasi durasi tiap baris = jumlah kata × tempo terukur. Total kata naskah diturunkan dari durasi target: mis. dokumenter 15 menit ≈ 2.070–2.160 kata pada tempo acuan.
- Jeda dirancang sejak penulisan: jeda antar kalimat ≤ ±1 detik, kecuali hening yang ditandai `[HENING]`. Titik jeda alami dirancang setidaknya tiap ±4 detik bacaan — butir ini **bukan warisan terukur skill sumber**, melainkan impor dari doktrin tempo praktik clipper user; statusnya aturan tempo kerja, bukan angka terukur naskah.

## 3. Struktur

### 3.1 Hook — rumusan terkunci, tidak bisa ditawar

**Hook dalam detik pertama, tidak boleh turun.** Buka dengan sapaan atau ajakan imersif + citra konkret + pukulan kolokial.

- Pola yang disetujui: *"Bayangkan bangun tidur, dan lantai rumahmu sudah jadi kolam. Buat [tokoh] kecil di [kota], itu langganan."*
- Pembuka eksposisi baku ("Di [kota], rumah [tokoh] kebanjiran lagi.") **DITOLAK**.

Aturan rantai (chaining) hanya mengatur **penempatan** premis/fakta — ia tidak pernah menjadi alasan meratakan bahasa (lihat §3.2).

### 3.2 Logika rantai = penempatan, bukan perataan bahasa

- Setiap fakta menjadi setup, payoff, atau mata rantai sebab-akibat di titik ia muncul.
- Fakta yatim: pindahkan ke adegannya sendiri, atau buang.
- Perbaikan berupa bedah kecil — jangan menulis ulang jadi kaku demi kerapian.

### 3.3 Peta beat — wajib sebelum menulis

Satu baris per segmen/bab, diisi sebelum teks baris ditulis:

`Tekanan masuk | Peristiwa (satu) | Harga | Tekanan keluar (harus berubah) | Detail sensorik | Benda subteks | Kait keluar (bukan kalimat tanya)`

Untuk biografi tambahkan dua kolom: `Meteran (nilai bab ini) | Taruhan bab`. Setiap bab harus mengubah nilai meteran **atau** taruhannya; bab yang tidak mengubah keduanya dipotong atau digabung.

**Meteran faktual (biografi):** satu meteran yang berubah lintas cerita (uang/modal, umur, jarak, jumlah kegagalan, …) dipilih dari lembar fakta, disebut ulang setidaknya tiap ±30 detik bacaan (untuk dokumenter panjang: setidaknya sekali per bab), muncul ≥3 kali, dan setiap kemunculannya direncanakan insert visualnya di kolom niat visual (§3.5).

### 3.4 [dokumenter] Dokumenter panjang: pembagian bab

- Durasi 10–20 menit dibagi menjadi **bab-bab ±2–4 menit** (±300–550 kata per bab pada tempo acuan).
- Setiap bab memuat: engsel waktu di awal ("Hari pertama, …", "Umur sepuluh, …", "Tahun 2007, …" — dari lembar fakta), satu peristiwa utama, satu taruhan atau keputusan nyata tokoh, dan perubahan meteran/taruhan (§3.3).
- **Jembatan rasa penasaran antar-bab:** kait keluar bab menahan satu hal — ancaman sudah diungkap, yang ditahan adalah kapan/apakah ia jatuh (ironi dramatis mengalahkan penahanan; pengecualian: bila kejutan itu sendiri twist-nya). Kait keluar **bukan** kalimat tanya dan bukan ringkasan bab berikutnya.
- Penutup memakai meteran dan objek loop yang sama dengan pembuka (§3.6) — bukan ringkasan moral.
- Sesudah puncak: **beat bantal** (satu kalimat sensorik tanpa informasi plot) dan setidaknya satu **lembah tensi** di antara puncak-puncak.

### 3.5 [dokumenter] Narasi memimpin, visual mengikuti (gaya Fern)

- Setiap beat narasi dipasangkan dengan **niat visualnya** dalam kolom rencana visual (§6): jenis materi (footage arsip / foto arsip / peta / kartu teks / gambar hasil generate / insert grafis), gerak yang direncanakan (pan/zoom pelan, parallax ringan, hard cut), dan perkiraan durasi visual.
- Larangan narasi mengulang gambar dan aturan kilas balik visual berlaku penuh di sini — keduanya aturan umum lintas format, dirumuskan di §3.9.
- Satu grafis peta skematik per rute/perpindahan besar lebih bernilai daripada deskripsi verbal arah.

### 3.6 Setup → payoff dan objek loop

- Tabel setup → payoff **wajib**: setiap payoff (termasuk nasihat, objek loop, angka akhir) menunjuk baris setup-nya. Payoff tanpa setup = cacat.
- **Objek berulang = meteran cerita.** Satu objek atau angka boleh kembali di akhir sebagai loop penutup, asal setup-nya jelas di tengah. Objek loop harus direncanakan terlihat di frame payoff (catat di niat visual).
- **Kalimat penutup harus bisa dikutip** dan mengunci loop ke objek pembuka.

### 3.7 Teknik suasana yang boleh dipakai (pilih, catat di peta beat)

Ironi dramatis · beat bantal · lembah tensi · urutan teror → horor → jijik (yang tak terlihat dulu) · subteks tiga lapis (yang dikatakan / ditahan / tak terucapkan) · suara dulu (bunyi ditulis ke naskah; sumbernya boleh ditunda pengungkapannya) · klimaks di luar panggung · engsel waktu (baru saja → sedang → akan terjadi) · jejak lingkungan menggantikan peristiwa · callback rekontekstualisasi · memadatkan lalu melompat · masuk telat, keluar cepat (tiap adegan membalik satu nilai +/−) · fakta kunci yang diisolasi (beri ruang sendiri) · mini-payoff + konteks tepat waktu · kalimat putaran (fakta dunia → kalimat pendek yang menerapkannya ke tokoh) · penutup paralel tanpa resolusi atau fakta polos yang menggantung.

**DITOLAK:** fabrikasi demi "kebenaran puitis" — bertabrakan dengan aturan keras fakta (§8 butir 1).

**Audit suasana generik:** bila suasana naskah bisa diganti "kabut + cahaya lembut + ruangan sunyi" tanpa kehilangan apa-apa, naskahnya belum spesifik.

### 3.8 Adaptasi mesin survival untuk biografi (diangkat utuh dari `naskah.md` §8 di skill sumber — tunduk penuh pada aturan keras fakta)

Mesin survival (orang kedua, meteran yang memburuk, engsel waktu, dilema, penutup paralel) membuat narasi terasa mendesak. Untuk biografi, mesin itu boleh dipinjam **hanya** dengan bahan dari lembar fakta. Bila lembar fakta tidak memuat bahannya, butir itu dilewati — jangan dikarang.

| Mesin survival | Adaptasi biografi | Syarat fakta |
|---|---|---|
| Meteran sumber daya yang memburuk (kayu 6→3→1, suhu −20→−26) | **Satu meteran faktual** yang berubah lintas bab: uang/modal, umur, jumlah pelanggan, jarak, jumlah kegagalan. Disebut ulang tiap ±30 dtk dan **divisualkan sebagai insert** | angka dari lembar fakta; kisaran → kualitatif |
| Engsel waktu "Hari pertama, …" | **Engsel tahun/usia:** "Umur sepuluh, …", "Tahun 2007, …" di awal bab | tahun/usia terverifikasi |
| Kala kini, ancaman belum selesai | Kala kini untuk adegan (penanda waktu tetap jelas); taruhan bab ditulis sebagai yang sedang dipertaruhkan | taruhan harus tercatat di sumber |
| Dilema dua pilihan buruk | **Keputusan nyata** tokoh di titik balik, dua cabang dan harganya masing-masing satu kalimat | keputusan dan alternatifnya tercatat di sumber; motif batin hanya bila dikutip sumber |
| Akuntansi tubuh (harga fisik dalam angka) | **Harga yang terukur:** utang, jam kerja, jarak tempuh, yang dikorbankan | angka dari sumber |
| Sudut orang kedua ("lo") | Default biografi tetap **orang ketiga**. Orang kedua hanya untuk ajakan imersif pembuka ("Bayangkan…") atau pengandaian umum, TIDAK untuk menyatakan apa yang tokoh nyata rasakan/pikirkan | aturan fakta: tidak ada pengalaman batin karangan |
| Penutup paralel tiga baris tanpa resolusi | Penutup paralel yang memakai **meteran dan objek loop yang sama** (mis. "Dulu… / Sekarang… / Dan [objek] itu masih…") | setiap baris faktual |
| Beat hening + room tone | Sama | — |

Cek tambahan khusus biografi:

- [ ] Satu meteran faktual dipilih, muncul ≥3 kali, setiap kemunculan punya insert visual.
- [ ] Setiap bab punya engsel waktu dan satu taruhan/keputusan dari lembar fakta.
- [ ] Tidak ada kalimat orang kedua yang menyatakan isi batin tokoh nyata.
- [ ] Penutup memakai meteran/objek loop, bukan ringkasan moral.

*Catatan genre (dari sumber):* ketegangan fiksi survival tidak bisa ditiru penuh oleh biografi tanpa melanggar aturan fakta. Itu batas yang disengaja — bila produksi mengejar rasa survival penuh, pilih cerita yang memang survival/imersif.

### 3.9 Aturan umum lintas format: narasi dan gambar

Dua aturan berikut berlaku untuk **semua format** (dokumenter, stickman, faceless), bukan khusus dokumenter — di dokumenter keduanya bekerja lewat kolom niat visual (§3.5), di format lain lewat scene plan.

- **Larangan narasi yang mengulang gambar:** narasi hanya memasok yang tidak bisa ditunjukkan gambar — tanggal, sebab, angka, konsekuensi, taruhan. Kalimat yang mendeskripsikan apa yang sudah terlihat di layar = cacat.
- **Kilas balik visual:** kilas balik visual hanya bila barisnya menuntut lokasi/masa yang tidak bisa dibawa narasi. Timbang biayanya dulu — lokasi baru + varian usia tokoh + kemungkinan sheet tokoh baru — terhadap alternatif murah: satu baris narasi di atas gambar/close-up masa kini. **Default untuk segmen pendek (< ±60 dtk) dan video ≤5 menit: tanpa kilas balik visual.** Kilas balik yang dipakai dicatat alasannya di peta beat.

## 4. Penulisan baris

### 4.1 Mesin kalimat

1. **Satu ide per kalimat,** dalam rantai sebab-akibat.
2. **Ritme mengatur tekanan.** Kalimat memendek saat tekanan naik — di segmen menekan, rata-rata panjang kalimat paruh kedua < paruh pertama. Penerapan penuh teknik ritme menambah **±20–35% kata** — hitung biayanya di peta beat (§3.3) dan anggaran kata (§2.6).
3. **Fragmen pendek sebagai pukulan.** Maksimal ±1/3 kalimat per segmen, hanya di segmen puncak. Kalimat pembuka segmen boleh ±16 kata.
4. **Satu detail sensorik konkret per adegan** (dingin = kulit/napas; takut = suara kecil/jarak; lapar = perut/bau). Mode biografi: sensorik boleh menghidupkan suasana umum, **tidak** boleh menciptakan fakta biografis.
5. **Subteks benda:** emosi dibawa benda, bukan diumumkan. Sebut benda dan keadaannya secara polos.
6. **Dilema dua pilihan buruk:** sebut keduanya, beri harga tiap cabang maksimal satu kalimat, pilihan diambil sebagai fragmen pendek.
7. **Hening yang tertulis:** titik reveal/payoff ditandai `[HENING ±1 dtk]` sejak penulisan.
8. **Larangan kata penilaian sebagai kesimpulan emosi.** "mahal", "berharga", "menyakitkan", "sakit", dan sejenisnya tidak boleh berdiri sebagai kesimpulan — ganti dengan akibat yang terukur atau terlihat.
9. **Akuntansi tubuh (mode survival/biografi):** tindakan besar diberi harga fisik/terukur yang ada di lembar fakta (utang, jam kerja, jarak, yang dikorbankan).

Angka rujukan kewajaran (dari video referensi terukur di skill sumber: 45 kalimat, 398 kata, rata-rata 8,8 kata/kalimat, 8 fragmen ≤4 kata) adalah **cek kewajaran, bukan kuota** — penyimpangan cukup diberi alasan tertulis di hasil gerbang §5.

### 4.2 Kutipan terdokumentasi

Kutipan lisan tokoh yang tercatat di sumber dan berbahasa asing **diterjemahkan** ke Bahasa Indonesia dan ditulis sebagai KUTIPAN di naskah (tanda petik, atribusi jelas). Audit fakta mencatat: `terjemahan dari kata terdokumentasi` + teks asli + sumbernya. Terjemahan tidak boleh menambah nada, motif, atau penekanan yang tidak ada di aslinya. Mengarang kutipan = dilarang (§8).

### 4.3 Nuansa per baris dan emosi campuran (F6)

Setiap baris — narasi maupun dialog — membawa catatan nuansa. Catatan permukaan saja **tidak cukup**: yang dibutuhkan pengisi suara adalah apa yang dirasakan penutur di dalam dan keadaan adegan yang membentuk cara bicaranya.

**Emosi campuran: dominan + bocor (F6 — aturan umum penulisan naskah).** Nuansa per baris tidak harus satu emosi. Tulis campuran emosi yang hadir bersamaan pada momen itu, dan tandai:

- **dominan** — yang terdengar di permukaan (menentukan tempo, volume, nada dasar);
- **bocor** — yang terasa lewat getar, napas, atau tempo; tidak ditampilkan setara.

Format di kolom nuansa/emosi batin: `dominan: <emosi> · bocor: <emosi> (lewat <getar/napas/tempo>)`. Satu emosi saja tetap sah bila momennya memang tunggal; campuran tanpa penanda dominan/bocor = belum lengkap.

*Contoh kanonis:* Maria saat pesawat mau jatuh = sedih + takut jadi satu → `dominan: pasrah-sedih (bicara pelan, menggenggam tangan anaknya) · bocor: takut (getar suara, napas tidak stabil — ia menahan takut agar anaknya tidak ikut panik)`.

Aturan pendamping:

- Permukaan dan batin boleh bertentangan — justru itu yang sering dicari. Tuliskan keduanya.
- **Tokoh nyata:** emosi batin adalah *tafsir akting* — ditandai demikian, harus konsisten dengan fakta terdokumentasi (Maria bicara tenang → dominan bukan panik), dan tidak pernah pindah ke teks narasi atau subtitle.
- Nuansa baris dialog harus cocok dengan narasi pengantarnya (narasi menyebut "berbisik pelan:" → permukaan baris itu menepatinya).

**Catatan sutradara per baris (netral-alat).** Catatan untuk setiap baris ditulis dengan kosakata pengarahan tetap: `emosi-batin` (yang dirasakan penutur di dalam) · `suasana` (keadaan adegan yang membentuk cara bicara) · `emosi` (nada permukaan) · `tempo` (lambat / normal / cepat) · `tekanan` (kata yang ditekan, dikutip dari baris) · `jeda` (sebelum/sesudah, dalam detik bila perlu) · `volume` (berbisik / pelan / normal / keras) · `token-suara`. Catatan ini **netral-alat** — tidak memakai sintaks tag milik satu alat; penerjemahannya ke input alat adalah urusan adapter di tahap suara (§7), dan ganti alat tidak mengubah catatan naskah. Untuk dialog, kosakata ini wajib penuh lewat tabel momen dialog (§4.4); untuk baris **narasi**, ia hidup di kolom catatan tabel baris (§6.3) — `emosi-batin` + `suasana` wajib untuk narasi di momen puncak dan dianjurkan untuk semua baris narasi, unsur pengarahan lain (tempo, tekanan, jeda, volume) diisi bila barisnya menuntut penyampaian khusus.

### 4.4 Naskah berdialog — tabel momen dialog

Wajib untuk setiap naskah berdialog. Satu baris tabel = satu baris dialog (= satu berkas suara di tahap produksi). Kolom wajib: penutur (penanda subtitle) · teks persis · **situasi** (apa yang baru saja terjadi) · **emosi batin** (§4.3, termasuk dominan/bocor) · **suasana** · **permukaan** (emosi · tempo · volume · tekanan · jeda) · **token suara** · sumber fakta.

- **Baris dialog pendek:** <10 kata untuk cut cepat; hindari klausa bersarang dan kata yang harus dieja.
- **Token suara** (Ssst, Hahaha, Hmm, Hiks, desahan, …) ditulis dengan ejaan baku di teks, lalu ditandai di kolom token suara dengan bunyi yang dimaksud (mis. "desis panjang ±0,8 dtk"). Ejaan fonetis hanya muncul di input TTS tahap produksi — tidak pernah di teks naskah atau subtitle.
- **Arahan panggung tidak masuk teks baris.** *(mendesah)*, [tertawa], \*batuk\* ditulis di kolom catatan, bukan di teks yang dibaca pengisi suara/TTS atau tampil di subtitle.
- **Emosi yang ditolak diperbaiki di naskah dulu.** Bila user menolak emosi sebuah baris dialog, perbarui redaksi + nuansa baris itu di tabel momen dialog (dalam batas aturan fakta) sebelum generate ulang — menempel tag emosi baru di atas teks yang sama bukan perbaikan.

### 4.5 Penanda penutur subtitle (antarmuka ke tahap subtitle)

- Penanda = **nama singkat di awal kartu** (`ANA: …`): huruf kapital, maks. 6 karakter, satu nama per tokoh, dikunci di header/lembar suara seri.
- Hanya kartu **dialog** yang diberi penanda; kartu narator tidak.
- Penanda **dihitung ke batas 42 karakter** dan 2–7 kata per kartu — pecah kartu dialog lebih pendek bila perlu. Kartu lanjutan dari kalimat penutur yang sama tidak mengulang penanda.
- Penanda hanya hidup di subtitle; tidak pernah masuk teks yang diucapkan/TTS. Di dokumen naskah, penanda ditulis di **kolom penutur**, bukan diketik ke dalam teks baris (mengetiknya menggeser hitungan timing).

### 4.6 [dokumenter] Kartu teks versi tanpa-suara — parafrase hemat

Pelajaran dari pilot dokumenter Juliane (2026-12-01): bila produksi berjalan **tanpa voice**, cerita dibawa kartu teks — dan kartu teks adalah **parafrase hemat dari baris naskah terkunci, bukan salinan barisnya**.

- Satu gagasan per kartu; potong semua kata yang tidak menambah fakta atau rasa.
- Parafrase tetap tunduk penuh pada aturan keras fakta: memendekkan boleh, menggeser makna tidak.
- Label konteks boleh tampil sebagai kartu label kapital berjarak (tempat · tanggal · nama tokoh) di luar hitungan kartu isi.
- Kutipan terdokumentasi (§4.2) boleh tampil utuh sebagai kartu kutipan dengan atribusinya.
- Setiap kartu teks menunjuk ID baris naskah asalnya, supaya audit fakta tetap bisa berjalan.

## 5. Gerbang kualitas naskah (padanan G2)

Naskah lolos gerbang internal hanya bila **semua** butir berikut lolos — kunci finalnya adalah persetujuan user (§5.3). Hasil gerbang (termasuk alasan deviasi) dicatat di akhir dokumen naskah.

### 5.1 Daftar cek

- [ ] **Header lengkap:** register, mode genre, catatan diksi, format target, mode dokumenter (bila dokumenter), narator + daftar penutur/penanda, meteran (bila biografi).
- [ ] **Audit fakta per kalimat selesai:** setiap baris punya sumber (kolom sumber menunjuk ID lembar fakta); 0 fakta di luar lembar fakta; klaim satu sumber berumusan berjarak/atribusi; tidak ada klaim totalitas/negasi di luar lembar fakta.
- [ ] **Hook** memenuhi rumusan §3.1 (bukan pembuka eksposisi datar).
- [ ] **Register konsisten** di seluruh naskah; register break: 0 atau tepat 1, di puncak.
- [ ] **Humanize lulus uji baca-keras** (§5.2) untuk register apa pun — formal yang kaku tetap gagal.
- [ ] **Ritme:** total kata cocok dengan durasi target pada tempo acuan §2.6; rata-rata kata/kalimat 7–11 — atau alasan deviasi tertulis; ≥1 fragmen ≤4 kata per segmen, di pukulan atau penutup; di segmen menekan, rata-rata paruh kedua < paruh pertama.
- [ ] **Peta beat lengkap** dan setiap segmen/bab mengubah tekanan keluar; bab biografi mengubah meteran atau taruhan.
- [ ] **Tabel setup → payoff lengkap:** setiap payoff menunjuk baris setup-nya.
- [ ] **Nuansa terisi untuk semua baris;** 0 kalimat yang menamai emosi sebagai kesimpulan; ≥1 detail sensorik konkret per adegan; titik reveal membawa `[HENING]`.
- [ ] **Kurva tekanan:** punya ≥1 lembah tensi dan ≥1 beat bantal sesudah puncak.
- [ ] **Narasi tidak mendeskripsikan yang sudah terlihat di gambar** (§3.9) — berlaku semua format.
- [ ] **(Berdialog)** Tabel momen dialog lengkap: setiap baris punya emosi batin + suasana; emosi campuran ditandai dominan/bocor; tidak ada catatan permukaan saja; emosi batin tokoh nyata ditandai *tafsir akting* dan tidak bertentangan dengan fakta; token suara ditandai di kolomnya; tidak ada arahan panggung di dalam teks baris.
- [ ] **(Dokumenter)** Setiap beat punya niat visual; setiap bab punya engsel waktu + jembatan keluar; penutup memakai meteran/objek loop, bukan ringkasan moral.
- [ ] **Audit suasana generik lolos** (§3.7).

### 5.2 Gerbang humanize (untuk SEMUA register)

- **Uji baca-keras:** naskah dibaca keras-keras; kalimat yang tidak akan diucapkan manusia dengan cara itu ditulis ulang.
- Bersihkan: kata sambung baku khas teks resmi/AI; kalimat yang seragam panjangnya; pembuka eksposisi datar.
- Lint kata di bawah ini **ditandai untuk keputusan manusia, bukan auto-gagal**:
  - kata sambung baku/AI: "merupakan", "dengan demikian", "hal ini menunjukkan", tumpukan "selain itu", "tak hanya itu", "sejatinya";
  - kata penilaian sebagai kesimpulan: "mahal", "berharga", "menyakitkan", "sakit", "luar biasa", "menginspirasi", "tak ternilai";
  - klaim totalitas/negasi di luar lembar fakta: "selalu", "tidak pernah", "semua", "satu-satunya", "pertama kali" — wajib cocok dengan lembar fakta.

Perintah cepat:

```
grep -nE "merupakan|dengan demikian|hal ini menunjukkan|selain itu|mahal|berharga|menyakitkan|\bsakit\b|selalu|tidak pernah|satu-satunya|pertama kali" naskah-<slug>.md
grep -niE "\b(s+s*t+|ss+h+|(ha){2,}|(hi){2,}|(he){2,}|hiks+|hm{2,}|ehem|huft|fiuh|uhuk)\b|\*[^*]+\*" naskah-<slug>.md
```

Perintah kedua menandai token suara dan arahan panggung yang terselip di teks baris (§4.4).

### 5.3 Gerbang persetujuan user (padanan G2 — kunci terakhir)

Lolos §5.1–§5.2 belum mengunci naskah. Bahan yang **ditunjukkan ke user**: naskah + header register/diksi + tabel setup → payoff + tabel momen dialog (bila berdialog) + hasil audit fakta + hasil lint. Naskah berstatus **TERKUNCI** hanya dengan **persetujuan yang jelas** dari user.

- **Verdict user mengalahkan metrik (L9).** Bila angka dan penilaian mata user bertentangan, penilaian user berlaku dan tidak dilitigasi ulang dengan angka.
- Penolakan atau permintaan ubah dari user mengembalikan naskah ke revisi; gerbang §5 dijalankan ulang pada bagian yang berubah.
- **Maksimal 2 ronde revisi per gerbang.** Bila sesudah 2 ronde masih belum disetujui, berhenti dan beri user pilihan (sederhanakan, potong, ubah rute) — jangan ronde ketiga diam-diam.
- Sesi tanpa user: kerjakan persiapan sampai gerbang ini, lalu berhenti dan laporkan; naskah berstatus **BELUM**.

## 6. Format keluaran: dokumen naskah

Satu dokumen `naskah-<slug>.md` dengan susunan berikut.

### 6.1 Header (wajib, sebelum isi apa pun)

```
# Naskah: <judul>
Format target: dokumenter panjang | dokumenter pendek | stickman | faceless
Durasi target: <menit>  ·  Anggaran kata: <n> (tempo acuan <x> kata/dtk)
Mode genre: biografi, orang ketiga        Register: santai
Diksi: kata ganti "kamu" untuk sapaan pembuka, "dia" untuk tokoh; slang ringan maks 2;
       kalimat 6–12 kata; hindari: "merupakan", "selain itu", kata penilaian sebagai kesimpulan.
Mode dokumenter: puitis                   (khusus dokumenter)
Narator (antarmuka, dikunci per seri): <nama/sumber suara>
Penutur & penanda: MARIA — ibu · JULI — tokoh utama   (bila berdialog)
Meteran: <meteran faktual>  ·  Kurva tekanan: <nilai awal → … → akhir>   (bila biografi)
Sumber cerita: fakta-<slug>.md (lolos §1 pada <tanggal>)
```

### 6.2 Peta beat

Tabel §3.3 — satu baris per segmen/bab, di atas tabel baris.

### 6.3 Tabel baris per beat

| ID | Bab/Segmen | Narasi / Dialog | Catatan sutradara (nuansa · pengarahan) | Niat visual | Sumber | Kata | Est. dtk |
|---|---|---|---|---|---|---|---|
| S01 | 1 | "Bayangkan bangun jam empat, dan korannya sudah basah duluan." | dominan: tenang-berat | foto arsip dermaga subuh, zoom pelan | F1 | 10 | 4,3 |
| D01 | 1 | "Sudah, Nak. Korannya biar saja." | dominan: kecewa yang ditelan · bocor: sayang (lewat tempo melambat) | — (rincian di tabel momen dialog) | F2 | 5 | 2,2 |

Aturan tabel:

- ID narasi `S<nn>`, ID dialog `D<nn>`, berurutan lintas dokumen; ID ini dipakai semua tahap hilir (berkas suara, subtitle, scene plan). Konvensi ini meneruskan penamaan sumber (baris narasi `S01`, berkas suara `vo/S01.wav`) supaya kesinambungan dengan dokumen dan berkas hilir tidak putus.
- Baris narasi: kolom catatan sutradara memakai kosakata pengarahan §4.3 (emosi-batin, suasana, emosi, tempo, tekanan, jeda, volume, token-suara), bukan nuansa saja — penuh untuk momen puncak.
- Baris dialog: teks persis + nuansa ringkas di sini; rincian penuh (situasi, emosi batin, suasana, permukaan, token suara) di tabel momen dialog §6.4.
- Kolom **Niat visual** wajib untuk dokumenter (§3.5); untuk format lain boleh diisi seperlunya atau diteruskan ke scene plan.
- **Est. dtk = kata × tempo terukur** (§2.6). Di kaki tabel: total kata, total estimasi durasi, dan deviasi terhadap durasi target.

### 6.4 Tabel momen dialog (wajib bila berdialog)

Format §4.4. Tokoh nyata: tambahkan penanda *tafsir akting* di kolom emosi batin.

### 6.5 Tabel setup → payoff

| Payoff (baris) | Setup (baris) | Objek/angka |
|---|---|---|
| S48 "…dan satu sepeda biru." | S07 | sepeda biru |

### 6.6 Pemecahan kartu (bila relevan)

- **Kartu subtitle:** pemecahan baris menjadi kartu 2–7 kata, maks ±42 karakter, penanda penutur mengikuti §4.5. Pemecahan final berjangkar jeda bicara dari rekaman jadi adalah urusan tahap subtitle (§7) — di sini cukup rancangannya.
- **[dokumenter] Kartu teks tanpa-suara:** daftar kartu parafrase hemat (§4.6), masing-masing menunjuk ID baris asalnya.

### 6.7 Hasil gerbang

Blok di akhir dokumen: tanggal, daftar cek §5 yang lolos, alasan deviasi tertulis (bila ada), dan status: **TERKUNCI** (hanya sesudah persetujuan user, §5.3) atau **BELUM** (dengan butir yang menggantung).

## 7. Antarmuka

Keluaran skill ini (dokumen naskah terkunci §6) menjadi masukan bagi:

- **stickman-by-richy §5.2** — produksi stickman dan paket gayanya;
- **jalur dokumenter clipper** — perakitan dokumenter dari footage/foto arsip + kartu teks (termasuk versi tanpa-suara §4.6);
- **format narasi faceless** — narasi kontinu di atas materi visual pendukung.

Yang **bukan** urusan skill ini — dirujuk, tidak diduplikasi isinya:

- **Casting dan produksi suara:** satu sumber suara per tokoh, beragam antar tokoh, kunci per seri, setelan per alat — di lembar suara seri dan tahap audio skill produksi (aturan F5 di skill sumber). Skill ini hanya mencatat antarmukanya di header (§2.5).
- **Daftar pelafalan per produksi:** disusun dari naskah terkunci (semua nama, angka, istilah asing, dan token suara) dan diserahkan ke tahap suara sebelum TTS pertama; penyusunannya dipicu oleh naskah, pengerjaan ucapannya di tahap suara.
- **Produksi visual** (sheet tokoh, gambar adegan, klip motion), **timing subtitle final** dari rekaman jadi, **perakitan dan QC produksi** — semua di skill produksi masing-masing.
- Perubahan naskah sesudah terkunci hanya lewat pengulangan gerbang §5; naskah yang sudah diproduksi suaranya tidak diubah diam-diam.

## 8. Yang dilarang

1. **Mengubah fakta demi struktur, ketegangan, atau "kebenaran puitis".** Teknik hanya boleh mengubah ritme, pemenggalan, dan urutan penyajian. Dilarang menambah klaim totalitas, negasi, motif, atau angka di luar lembar fakta.
2. **Menulis naskah tanpa lembar fakta** yang lolos §1 — atau memakai fakta dari luar lembar fakta.
3. **Memulai diksi sebelum register dan mode genre diputuskan** dan dicatat di header (§2.1–§2.3). Dua sumbu itu tidak boleh tertukar.
4. **Mengarang kutipan**, atau menerjemahkan kutipan terdokumentasi dengan tambahan nada, motif, atau penekanan yang tidak ada di aslinya.
5. **Menyatakan isi batin tokoh nyata sebagai fakta** — di narasi, subtitle, atau kartu teks. Emosi batin tokoh nyata hanya hidup sebagai *tafsir akting* di kolom catatan (§4.3).
6. **Narasi yang mendeskripsikan apa yang sudah terlihat di gambar** (§3.9).
7. **Penutup berupa ringkasan moral.**
8. **Mencampur register** tanpa alasan cerita, atau register break lebih dari satu / bukan di puncak.
9. **Menyalin baris naskah utuh menjadi kartu teks** versi tanpa-suara — wajib parafrase hemat (§4.6).
10. **Mengetik penanda penutur ke dalam teks baris**, memasukkan arahan panggung ke teks yang diucapkan, atau menulis ejaan fonetis token suara di teks naskah/subtitle (§4.4–§4.5).
11. **Meloloskan naskah dari gerbang §5 dengan butir yang digantung** tanpa mencatatnya di hasil gerbang §6.7.
