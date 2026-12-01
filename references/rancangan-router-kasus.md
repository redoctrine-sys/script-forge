# Sintesis Gabungan Skill Naskah — Rancangan Router Kasus

**Status: DOKUMEN USULAN (2026-12-01). Bukan skill live. Tidak ada skill yang diubah oleh dokumen ini.**

> Catatan v2.0.0: sebagian rancangan ini diwujudkan di SKILL.md v2 (sumbu jenis dan mode tutur, protokol riset, naskah bersih TTS). Rujukan ke `stickman-by-richy`, "skill sumber", dan kode L/F di dokumen ini bersifat historis; SKILL.md v2 tidak bergantung padanya. Router penuh (Q0–Q6, J1–J5) tetap usulan.
Kelanjutan dari `sintesis-skill-naskah-creator-20261201.md` (peta kategori + catatan review validitas).

**Koreksi arah user (2026-12-01):** hasil akhir yang diminta bukan paket pasang yang dipilih sekali, melainkan **satu skill pengarahan (router)**: skill membaca jenis kasus yang datang, lalu mengarahkan pekerjaan ke jalur yang sesuai — dokumenter ke jalur dokumenter, drama ke jalur drama, naskah film ke jalur film, dan seterusnya. Pilihan terjadi **per kasus, otomatis, di dalam skill** — bukan per instalasi.

**Aturan lisensi yang dipakai dokumen ini:** mekanik dan rumusan hanya diangkat dari sumber MIT / Apache-2.0 dengan atribusi nama repo. Sumber tanpa lisensi atau NOASSERTION (anima, pai-code, theneoai) hanya disebut **konsepnya** dalam kalimat sendiri — tidak ada teks atau rumusan khas mereka yang disalin. Skill lokal milik user bebas dirujuk penuh.

Sumber donor yang dibaca isinya untuk rancangan ini:

| Donor | Yang diambil | Lisensi |
|---|---|---|
| `eternityspring/shuohao-skills` → `novel-script` | Pengukur durasi deterministik, buku baris per tokoh, gerbang kualitas terprogram, disiplin hook cold-open | Apache-2.0 |
| `ilkaydemiralay/vision_art_creator` → `creator-screenwriter` | Tangga keluaran logline→sinopsis→treatment→outline→skenario, pertanyaan pengumpul maksud di depan, tabel bukti untuk bahan nyata | MIT |
| `yasdelayu/kie-mcp-kit` → `youtube-factory` | Tahap naskah belajar struktur dari transkrip kompetitor; kerangka hook→promise→beat→payoff | MIT |
| `roeea2/faceless-youtube-video-creation` → `faceless-video` | Tahap riset→naskah esai: pilar bukti bernama, hook celah rasa penasaran, objek bookend, aturan anti-fabrikasi versi ringan | MIT |
| `seanwinslow28/anima` → `script-writing` | **Konsep saja:** pemisahan tegas lapisan urutan/struktur dari lapisan kalimat/suara; beat sheet bertabel durasi; protokol baca-meja (table read) | tanpa lisensi — konsep, bukan teks |
| Lokal user: `sw-dialogue`, `sw-scene-craft`, `sw-series-structure` (keluarga jtydhr88, MIT di repo asalnya; salinan lokal milik user) | Kerajinan dialog, desain adegan, struktur seri/episode | milik user |
| Lokal user: `writing-youtube-narratives`, `story-and-shots` | Mode kerja narasi YouTube (angle/outline/draft/critique/adaptation), disiplin janji (promise) sebelum menulis, beats→shot list | milik user |

Tulang punggung: **`pembentuk-naskah`** (milik user, dibangun 2026-12-01 dari tahap naskah `stickman-by-richy`).

---

## 1. Prinsip gabungan

1. **Satu skill, dua sumbu keputusan.** Router tidak memilih "satu gaya untuk semua kasus". Ia menjawab dua pertanyaan yang independen:
   - **Sumbu bahan** — nyata atau karangan? Sumbu ini menentukan **gerbang** mana yang mengikat (gerbang fakta atau kebebasan fiksi).
   - **Sumbu medium** — dokumenter, drama seri, film, faceless, atau stickman? Sumbu ini menentukan **struktur dan format keluaran**.
   Rumusan kuncinya: ***gerbang mengikuti bahan, struktur mengikuti medium.*** Dua kasus bisa berbagi struktur (mis. dokumenter dan drama sama-sama episodik) tetapi tidak pernah berbagi gerbang bila bahannya berbeda.
2. **Doktrin terkunci user selalu menang.** Aturan fakta keras, register sebelum diksi, gerbang humanize, emosi campuran F6, dan rumusan hook Pembentuk Naskah adalah hukum tertinggi di dalam skill gabungan. Mekanik donor yang bertabrakan tidak diadopsi apa adanya — ditundukkan, dibatasi wilayahnya, atau ditolak (daftarnya di §7).
3. **Donor menyumbang mekanik, bukan otoritas.** Yang dipinjam dari donor adalah *cara kerja yang terukur* (rumus durasi, format buku baris, gerbang yang bisa dicek skrip, tangga keluaran, protokol review). Pendirian donor tentang kebenaran bahan **tidak** ikut dipinjam.
4. **Setiap jalur berakhir di gerbang.** Tidak ada jalur yang keluarannya langsung "jadi". Tiap jalur punya gerbang kualitasnya sendiri, dan untuk bahan nyata gerbang fakta adalah gerbang pertama sekaligus terakhir.
5. **Kasus campuran diselesaikan dengan jalur utama + pinjaman terbatas**, bukan jalur baru. Aturannya di §2.4.

---

## 2. Router Kasus (inti rancangan)

### 2.1 Pertanyaan penentu rute

Di awal setiap pekerjaan, skill menjawab pertanyaan-pertanyaan penentu berikut — dari permintaan user, dari bahan yang diberikan, atau dengan bertanya bila tidak bisa disimpulkan. Jawaban dicatat di header dokumen naskah hasil, supaya rute yang diambil bisa diaudit.

| # | Pertanyaan | Pilihan jawaban | Yang ditentukan |
|---|---|---|---|
| Q0 | Apa bentuk **masukannya**? | bahan mentah / naskah jadi — untuk direvisi / naskah jadi — untuk diadaptasi atau diterjemahkan | **Rute masuk** (§2.5): pekerjaan baru / revisi di jalur asal / adaptasi ke jalur tujuan |
| Q1 | Apakah tokoh dan peristiwa utamanya **nyata dan dapat diverifikasi**? | nyata / karangan / campuran (nyata + dramatisasi) | **Gerbang**: fakta mengikat / fiksi bebas / fakta mengikat + zona dramatisasi bertanda |
| Q2 | Apa **medium dan durasi** targetnya? | dokumenter panjang (10–20 mnt) / dokumenter pendek (<±5 mnt) / seri episodik / film feature / film pendek (termasuk animasi) / video YouTube faceless / stickman / klip pendek vertikal sosmed (15–90 dtk, non-stickman) | **Struktur + format keluaran** |
| Q3 | Siapa yang **memimpin**: narasi atau dialog? | narasi-memimpin / dialog-memimpin / campuran berimbang | Lapisan penulisan utama + modul kerajinan yang aktif |
| Q4 | Apa **keluaran akhir** yang diminta? | dokumen naskah produksi (tabel baris + antarmuka suara/subtitle) / skenario format industri / naskah narasi bersih siap teleprompter / beat sheet saja | Format dokumen hasil (§4 per jalur) |
| Q5 | Apa **bahasa dan register** sasarannya? | Bahasa Indonesia (register: santai/formal/begundalan) / bahasa lain | Aktif-tidaknya gerbang humanize + catatan diksi (§3) |
| Q6 | Siapa **audiens** sasarannya? | umum / anak / remaja–keluarga | Catatan diksi diperketat per audiens + cek kesesuaian audiens di gerbang kualitas jalur. Untuk anak: kosakata sederhana dan konkret, kalimat lebih pendek, register begundalan nonaktif, kekerasan/ketakutan digambarkan lewat akibat dan rasa — bukan detail grafis. Audiens **tidak** mengubah gerbang bahan (Q1) |

Catatan Q1: jawaban "nyata" tidak gugur oleh bentuk. Sebuah drama, film, atau animasi yang menceritakan orang dan peristiwa nyata **tetap** bergerbang fakta — medium tidak pernah mencuci bahan. Inilah aturan anti-bocor utama router (§2.4 butir 1).

### 2.2 Taksonomi jalur

Lima jalur. Setiap jalur adalah kombinasi (gerbang × struktur) yang sudah dipetakan penuh di §4.

| Jalur | Nama | Pemicu khas (Q1 × Q2) | Gerbang utama |
|---|---|---|---|
| **J1** | **Dokumenter Fakta** | nyata × dokumenter (panjang/pendek), narasi-memimpin | Gerbang fakta Pembentuk Naskah (penuh) |
| **J2** | **Drama** | karangan × seri episodik / drama pendek, dialog-memimpin | Gerbang struktur & konsistensi dunia fiksi |
| **J3** | **Naskah Film** | karangan × film feature / film pendek (termasuk animasi pendek) | Gerbang struktur film + kesiapan handoff produksi |
| **J4** | **Narasi Faceless / YouTube** | topik atau kisah × video YouTube naratif, narasi-memimpin | Tergantung Q1: esai topik → gerbang bukti; biografi → gerbang fakta penuh (lihat §4.4) |
| **J5** | **Stickman** | medium stickman (bahan nyata *atau* karangan) | Mengikuti Q1: nyata → gerbang fakta; karangan → gerbang fiksi; struktur selalu jalur stickman |

**Format klip pendek vertikal sosmed (15–90 dtk, non-stickman)** dirutekan sebagai mode terkompresi dari jalur yang ada, bukan jalur baru: bahan nyata → **J1 mode pendek terkompresi** (hook tunggal + satu–dua beat + penutup objek loop; tanpa pembagian bab dan tanpa meteran berkala; gerbang fakta tetap penuh); bahan karangan → **J2 terkompresi** bila dialog memimpin (satu adegan mikro), atau **J4-E mikro** bila narasi topik memimpin (hook celah + satu pilar + CTA). Pemiminnya adalah Q3. Struktur durasi panjang tidak dipaksakan ke format ini.

**Podcast / narasi audio saja dirutekan, bukan dikecualikan**: ia adalah varian audio dari jalur naratif terdekat (J1 untuk biografi, J4-E untuk esai topik) — semua gerbang jalur asal berlaku, yang gugur hanya kolom niat visual (diganti catatan niat audio). Pemetaannya di tabel §5, penanganannya di kasus tepi §5 butir 8.

Kasus lain **tidak** ditambahkan: tidak ada jalur iklan, video musik, panggung, atau komik, karena tidak ada donor maupun skill kita yang mendukungnya dengan cukup bahan. Router menjawab kasus di luar taksonomi dengan menyatakan di luar cakupan, bukan mengarang jalur.

### 2.3 Cara router bekerja (alur)

1. Tentukan jenis masukan (Q0) dan jawab Q1–Q6 (§2.1) → catat di header. Untuk masukan berupa naskah jadi, ikuti rute masuk §2.5 terlebih dahulu.
2. Tentukan jalur dari tabel §2.2. Bila dua jalur tampak cocok, pakai aturan campuran §2.4.
3. Jalankan **gerbang masuk jalur itu** (§4). Gerbang masuk gagal = pekerjaan berhenti di situ, bukan dialihkan diam-diam ke jalur yang lebih longgar.
4. Jalankan tulang punggung bersama (§3) + modul khusus jalur (§4).
5. Kunci dengan gerbang kualitas jalur (§4) → keluaran dalam format jalur (§4).

### 2.4 Aturan kasus campuran dan tidak jelas

1. **Gerbang fakta tidak pernah gugur oleh jalur.** Bila Q1 = nyata atau campuran, gerbang fakta Pembentuk Naskah §1 + audit fakta per kalimat berlaku penuh di jalur mana pun kasus itu akhirnya dikerjakan — termasuk bila strukturnya drama (J2) atau film (J3). Kebebasan mengarang milik jalur fiksi **tidak bocor** ke bahan nyata; yang boleh menyeberang hanyalah *kerajinan* (teknik dialog, desain adegan, pola struktur), tidak pernah *izin mengarang fakta*.
2. **Dokudrama** (peristiwa nyata, dialog direka): jalur utama **J1** untuk tulang cerita dan semua klaim faktual; modul kerajinan dialog dari J2/J3 boleh dipinjam untuk *merumuskan* dialog reka. Setiap baris dialog reka wajib berstatus **dramatisasi** di tabel momen dialog (setara penanda *tafsir akting* yang sudah ada di Pembentuk Naskah §4.3–4.4), dan dialog terdokumentasi hanya boleh datang dari lembar fakta (§4.2 Pembentuk Naskah). Tidak ada kutipan karangan yang boleh tampil sebagai kutipan nyata.
3. **Film "berdasarkan kisah nyata"**: struktur **J3**, gerbang **J1**. Zona penemuan (invented detail) harus dinyatakan eksplisit per adegan di outline — adegan tanpa tanda zona dianggap faktual dan diaudit seperti dokumenter. Ini menundukkan kebiasaan donor film (creator-screenwriter) yang memisahkan "fakta teriset" dan "interpretasi dramatis" hanya sebagai label keluaran; di sini label itu menjadi **gerbang**, bukan catatan kaki.
4. **Dokumenter dengan reka adegan (reenactment)**: tetap **J1**; reka adegan adalah keputusan visual di kolom niat visual, bukan perubahan status bahan.
5. **Faceless esai topik** (sains, sejarah gagasan, bukan biografi orang): jalur **J4** dengan gerbang bukti (§4.4) — lebih ringan dari gerbang fakta biografi tetapi tetap melarang studi/angka karangan.
6. **Kasus tidak jelas** (user tidak tahu bahannya nyata atau tidak, atau brief bertentangan): router **bertanya satu pertanyaan penentu** (Q1) sebelum menulis apa pun. Menebak rute untuk bahan yang belum jelas statusnya = dilarang; menebak ke arah fiksi untuk bahan nyata adalah kegagalan terburuk router.
7. **Pinjaman lintas jalur selalu dicatat** di header hasil: jalur utama, modul pinjaman, dan gerbang yang tetap mengikat. Pinjaman yang tidak tercatat = tidak sah.

### 2.5 Rute masuk: revisi dan adaptasi/terjemahan naskah jadi

Router tidak hanya menerima bahan mentah (Q0). Bila masukan sudah berupa naskah, rute masuknya berbeda:

**Revisi naskah jadi.** Pekerjaan dimulai dari naskah yang sudah ada, terkunci atau belum:

1. Baca status terakhir naskah dari blok hasil gerbangnya; naskah tanpa catatan status diperlakukan sebagai **BELUM** terkunci.
2. Revisi berjalan **di jalur asal kasusnya** — jalur dibaca dari header naskah lama; bila header tidak ada, Q1–Q6 dijawab ulang dari isi naskah sebelum teks disentuh.
3. Router menilai status gerbang lamanya, lalu gerbang jalur dijalankan **ulang pada bagian yang berubah** — audit fakta atas baris baru/berubah, lint, dan cek konsistensi dengan bagian yang tidak berubah. Bukan gerbang masuk penuh dari nol, dan bukan tanpa gerbang.
4. Kunci ulang tetap lewat persetujuan user (gerbang persetujuan Pembentuk Naskah §5.3); riwayat revisi dicatat di blok hasil gerbang dokumen yang sama.

**Adaptasi naskah jadi ke format lain.** Dirutekan menurut **kasus tujuan**: medium tujuan menentukan jalur dan struktur baru (mis. dokumenter J1 → stickman J5; faceless J4 → dokumenter J1). Gerbang **bahan asal tetap mengikat penuh** — naskah bergerbang fakta yang diadaptasi ke medium apa pun tetap bergerbang fakta, dan status dramatisasi baris reka asal tidak hilang dalam adaptasi. Baris yang berubah bentuk diperlakukan seperti baris baru di gerbang jalur tujuan.

**Terjemahan naskah jadi.** Jalur asal dipertahankan — struktur dan gerbang bahan tidak berubah oleh bahasa. Yang ditambah: gerbang humanize bahasa tujuan (uji baca-keras + lint bahasa tujuan, §3), pengukur durasi dikalibrasi ulang ke suara bahasa tujuan sebelum kunci, dan kutipan terdokumentasi mengikuti aturan sumber (terjemahan tidak menambah nada, motif, atau penekanan yang tidak ada di aslinya).

---

## 3. Tulang punggung bersama (berlaku di semua jalur)

Bagian ini berlaku lintas jalur kecuali dinyatakan sebaliknya. Sumbernya Pembentuk Naskah, ditambah mekanik donor yang terbukti netral terhadap doktrin.

**Bersama — dari Pembentuk Naskah (milik user):**
- **Keputusan di depan dicatat di header** (register, mode genre/POV, catatan diksi, format target) sebelum baris pertama ditulis — semua jalur, semua medium. (Donor memperkuat, bukan mengganti: creator-screenwriter [MIT] juga mewajibkan pengumpulan maksud sebelum menulis dan menyatakan asumsi secara eksplisit bila user ingin cepat — pola tanya-di-depan ini diadopsi sebagai perilaku router di §2.3 langkah 1.)
- **Register sebelum diksi** untuk semua naskah berbahasa Indonesia, di jalur mana pun — termasuk dialog drama dan film. Modul gaya donor (mis. modul penulis bernama di creator-screenwriter) hanya boleh hidup **di dalam** register yang sudah diputuskan, tidak pernah menggantikannya.
- **Gerbang humanize** untuk semua keluaran berbahasa Indonesia (uji baca-keras + lint kata Pembentuk Naskah §5.2). Untuk bahasa lain, prinsipnya berlaku (baca-keras, bersihkan kata sambung khas AI) tetapi daftar lint-nya harus disusun per bahasa — daftar Indonesia tidak dipaksakan ke bahasa lain.
- **Disiplin hook di detik pertama**, dengan rumusan yang disesuaikan per jalur (§4): dokumenter memakai rumusan terkunci Pembentuk Naskah §3.1; drama memakai cold-open yang digerbang posisinya (mekanik novel-script [Apache-2.0]: hook bukan label, melainkan beat konkret yang harus sudah terwujud dalam 3 beat pertama — diadopsi sebagai *cara memeriksa*, bukan mengganti rumusan hook kita); faceless memakai hook celah rasa penasaran (roeea2 [MIT]).
- **Emosi campuran F6 (dominan + bocor)** untuk setiap baris dialog dan narasi yang akan disuarakan, di semua jalur. Ini aturan user dan tidak punya padanan di donor mana pun.
- **Pengukuran durasi sebelum kunci**: tidak ada naskah yang dikunci tanpa estimasi durasi dari hitungan teks (§3 butir donor di bawah).
- **Hasil gerbang ditulis di dokumen** (TERKUNCI / BELUM + alasan deviasi), semua jalur.

**Bersama — mekanik donor yang diadopsi lintas jalur:**
- **Pengukur durasi deterministik** (dari `novel-script`, eternityspring/shuohao-skills, Apache-2.0): durasi dihitung dari teks dengan rumus tetap dan toleransi dinyatakan (±15% di donor), bukan ditebak model. **Parameternya diganti total untuk konteks kita**: donor memakai 4,5 karakter/detik (dialog Mandarin) + 2,5 detik per beat aksi; kita memakai tempo kata terukur per suara (§2.6 Pembentuk Naskah: acuan 2,3–2,4 kata/detik; Helio terukur 0,431 dtk/kata) dan beat visual dokumenter dihitung dari kolom niat visual. Yang diadopsi adalah *disiplinnya* (rumus tetap + toleransi + gagal bila di luar pita), bukan angkanya.
- **Gerbang kualitas yang sebagian dicek skrip** (dari `novel-script`, Apache-2.0): pemeriksaan yang bersifat menghitung (total kata vs anggaran, posisi hook, kelengkapan kolom, penutur sah, payoff punya setup) dijalankan sebagai skrip/grep, bukan hanya dibaca. Pembentuk Naskah sudah punya dua perintah grep lint (§5.2); rancangan ini memperluasnya menjadi daftar cek terprogram per jalur (§4).
- **Pemisahan lapisan urutan dan lapisan kalimat** (konsep dari anima — dinyatakan dalam kata-kata sendiri): pekerjaan struktur (urutan beat, peta, outline) dan pekerjaan kalimat (diksi, dialog, suara tokoh) dilakukan sebagai dua lapisan terpisah dengan pemilik yang jelas, supaya perbaikan struktur tidak meratakan bahasa dan perbaikan bahasa tidak mengacak struktur. Ini sejalan dan memperkuat aturan rantai Pembentuk Naskah §3.2 (penempatan ≠ perataan bahasa).
- **Protokol baca-meja sebagai tahap review** (konsep dari anima): sebelum kunci, naskah dibaca lurus sekali jalan (cold read), lalu lintasan logika, lalu lintasan dialog dibaca keras, lalu lintasan pangkas — diadaptasi menjadi urutan review di dalam gerbang kualitas tiap jalur. Untuk jalur narasi, ini menyatu dengan uji baca-keras humanize yang sudah ada.

**Khusus jalur (tidak lintas):** gerbang fakta (hanya bahan nyata), kebebasan mengarang (hanya bahan karangan), format skenario industri (hanya J3), buku baris per tokoh sebagai keluaran (J2 utama, J1/J3 berdialog meminjam formatnya), pilar bukti bernama (J4), kolom niat visual (J1, J4; J5 mengikuti skill stickman).

---

## 4. Detail per jalur

### 4.1 J1 — Dokumenter Fakta

- **Gerbang masuk:** lembar fakta lolos cek Pembentuk Naskah §1 (≥2 sumber independen atau tanda SATU SUMBER + rumusan berjarak; data visual wajib untuk tokoh nyata). Tidak ada pintu lain.
- **Keputusan depan:** register + mode genre (tokoh nyata → biografi orang ketiga; orang kedua hanya sapaan pembuka) + mode dokumenter (ekspositori/puitis) + meteran faktual + kunci suara per tokoh (antarmuka).
- **Struktur khas:** persis Pembentuk Naskah §3 — hook terkunci, peta beat bertekanan, bab 2–4 menit untuk dokumenter panjang, jembatan rasa penasaran antar-bab, meteran disebut ulang, setup→payoff wajib, penutup objek loop (bukan ringkasan moral), narasi memimpin visual mengikuti (kolom niat visual, gaya Fern).
- **Modul donor aktif:**
  - Pengukur durasi deterministik + gerbang terprogram (`novel-script`, Apache-2.0) — parameter kata/detik kita; memeriksa anggaran kata per bab dan total vs durasi target.
  - Kerangka hook→promise→payoff (`youtube-factory`, MIT) — hanya sebagai *cek kelengkapan janji*: janji yang dibuka hook harus tercatat dan dibayar; struktur bab tetap milik Pembentuk Naskah. (Modul riset kompetitornya **tidak** aktif di J1 — lihat J4.)
  - Format buku baris (`novel-script`, Apache-2.0) — dipinjam untuk segmen berdialog: baris dialog dokumenter dikumpulkan per tokoh sejajar tabel momen dialog yang sudah ada, sebagai antarmuka bersih ke tahap suara.
- **Gerbang kualitas:** Pembentuk Naskah §5 penuh (audit fakta per kalimat, humanize, ritme, setup→payoff, suasana) + cek terprogram baru: total kata dalam pita toleransi durasi target; setiap payoff menunjuk setup; setiap klaim SATU SUMBER berumusan berjarak (bisa dicek dari kolom sumber).
- **Format keluaran:** dokumen `naskah-<slug>.md` format Pembentuk Naskah §6 (header, peta beat, tabel baris per beat dengan niat visual + sumber + estimasi detik, tabel momen dialog bila berdialog, hasil gerbang). Varian tanpa-suara: kartu teks parafrase hemat (§4.6 Pembentuk Naskah).
- **Dokudrama di jalur ini:** bila peristiwanya nyata tetapi dialog direka, aturan §2.4 butir 2 berlaku penuh di dalam J1 — tulang cerita dan semua klaim faktual tetap di bawah gerbang fakta; dialog reka dirumuskan dengan pinjaman kerajinan dialog J2/J3, wajib berstatus **dramatisasi** di tabel momen dialog, dan dialog terdokumentasi hanya boleh datang dari lembar fakta. Tidak ada kutipan karangan yang boleh tampil sebagai kutipan nyata.

### 4.2 J2 — Drama (fiksi seri & drama pendek)

- **Gerbang masuk:** outline/kerangka cerita ada (premis, tokoh, dunia) — padanan fiksi dari lembar fakta, isinya *keputusan cerita*, bukan verifikasi. Tanpa kerangka, router mengarahkan untuk membuatnya dulu (di luar cakupan skill ini: lapisan outline adalah pekerjaan pendahuluan, sebagaimana donor memisahkan skill outline dari skill naskah).
- **Keputusan depan:** register + catatan diksi tetap berlaku (dialog Indonesia tetap berbahasa yang diputuskan di depan); format seri (jumlah episode, durasi per episode); suara khas per tokoh (character voice) dicatat per tokoh.
- **Struktur khas:** episodik — cold-open, hook yang terwujud di 3 beat pertama, cliffhanger penutup episode, alur beat aksi↔dialog bergantian (struktur dari `novel-script`, Apache-2.0); anyaman cerita A/B/C dan bentuk musim dari `sw-series-structure` (lokal user); desain adegan dari `sw-scene-craft` (lokal user).
- **Modul donor aktif:**
  - `novel-script` (eternityspring/shuohao-skills, Apache-2.0) — **donor utama jalur ini**: format adegan + aliran beat terstruktur (setiap baris dialog = entri data: penutur + teks + nada), pengukur durasi per episode, buku baris per tokoh yang mengumpan TTS (dengan prompt suara per tokoh bila data cast tersedia), dan 10 gerbang kualitas terprogramnya (durasi ±15%, hook terwujud ≤3 beat, setiap adegan punya ≥1 beat aksi, penutup episode menggantung, titik bayar/payoff yang dijanjikan outline benar-benar muncul di naskah, rekonsiliasi tokoh/adegan/prop terhadap aset terdaftar). Angka parameter Mandarin-nya (4,5 karakter/detik; ≤35 karakter per baris) **tidak** diadopsi — diganti parameter Bahasa Indonesia (kata/detik terukur; batas kartu subtitle 42 karakter milik kita untuk baris yang akan tampil sebagai teks).
  - `sw-dialogue` (lokal user) — lapisan kerajinan dialog: dialog sebagai tindakan, subteks tiga lapis (dikatakan/ditahan/tak terucapkan — berkerabat dengan F6 tetapi untuk fiksi ia bebas penuh), suara khas per tokoh.
  - `sw-scene-craft`, `sw-series-structure` (lokal user) — dirujuk sebagai lapisan kerajinan, tidak disalin.
- **Gerbang kualitas:** gerbang terprogram ala novel-script (durasi dalam pita, hook terwujud, cliffhanger ada, payoff terdaftar muncul, tokoh/adegan konsisten dengan kerangka) + gerbang rasa kita: humanize (dialog tetap harus lulus uji baca-keras), F6 untuk baris yang disuarakan, konsistensi suara tokoh (uji tutup-nama: baris tanpa nama penutur harus tetap tertebak milik siapa — prinsip yang juga ada di sw-dialogue).
- **Format keluaran:** dokumen per episode: header (register, format seri, daftar tokoh + suara khas), daftar adegan, aliran beat (aksi/dialog terstruktur), buku baris per tokoh sebagai lampiran antarmuka TTS, hasil gerbang. **Bukan** format skenario industri (itu J3) dan **bukan** tabel baris dokumenter.
- **Larangan khusus jalur:** kebebasan mengarang di J2 hanya sah untuk bahan yang Q1-nya karangan. Bila di tengah jalan bahan ternyata kisah nyata, router wajib berhenti dan menilai ulang rute (§2.4 butir 6).

### 4.3 J3 — Naskah Film (feature & film pendek, termasuk animasi pendek)

- **Gerbang masuk:** premis + pertanyaan inti cerita + efek penonton yang dituju terumuskan. Donor jalur ini (creator-screenwriter, MIT) mewajibkan pengumpulan maksud sebelum menulis — diadopsi sebagai gerbang masuk J3: format (feature/pendek), pertanyaan inti, perubahan protagonis, genre/nada, tokoh (mau vs butuh), karya rujukan, batas produksi. Asumsi yang diambil demi kecepatan wajib dinyatakan eksplisit di header.
- **Keputusan depan:** register/diksi (untuk dialog Indonesia), struktur tulang yang dipilih (tiga babak, beat sheet, perjalanan pahlawan — dari modul creator-screenwriter [MIT], dipilih **satu** dan dinyatakan, tidak dicampur diam-diam), modul gaya penulis bernama bila diminta user (dinyatakan terbuka; tunduk pada register), untuk animasi pendek: pola struktur pendek dipilih sebagai tulang urutan (konsep dari anima: rantai sebab-akibat "oleh karena itu / tetapi" antar beat, mesin keinginan tunggal protagonis, atau struktur empat bagian tanpa antagonis — dipilih satu, dinyatakan di header).
- **Struktur khas:** tangga keluaran donor: **logline → sinopsis → treatment → outline per adegan → skenario penuh** (creator-screenwriter, MIT). Setiap anak tangga adalah dokumen yang bisa ditolak/disetujui sebelum naik — ini padanan film dari "keputusan di depan" kita. Untuk film pendek: beat sheet bertabel (nomor, beat, durasi, fungsi) mendahului skenario (konsep anima + format tabelnya dinyatakan ulang dalam format kita).
- **Modul donor aktif:**
  - `creator-screenwriter` (ilkaydemiralay/vision_art_creator, MIT) — donor utama: tangga keluaran, format skenario industri (slugline, action present-tense, nama tokoh kapital, dialog terpusat, ±1 halaman ≈ 1 menit), prinsip kerajinan (tunjukkan jangan ceritakan, subteks, setiap adegan mengubah keadaan tokoh, kekhususan mengalahkan keumuman, setup dibayar), batas producibility untuk produksi AI (adegan pendek terkandung, 1–3 tokoh, hindari kerumunan/aksi kompleks, penanda risiko `[AI-RISK]` di outline, jangkar visual tokoh untuk konsistensi).
  - `sw-scene-craft` + `sw-dialogue` (lokal user) — lapisan kerajinan adegan dan dialog.
  - Konsep anima (tanpa lisensi — konsep saja): pemisahan lapisan urutan vs kalimat (§3), beat sheet durasi, serah-terima produksi (penomoran adegan, daftar tokoh untuk model sheet, daftar SFX/musik, isolasi dialog untuk rekaman suara — sejajar dengan buku baris J2).
  - Tabel bukti bahan nyata (creator-screenwriter, MIT): untuk film berbahan nyata, donor sendiri mewajibkan baris klaim masuk tabel bukti dan label fakta vs interpretasi — di router ini label itu **dinaikkan menjadi gerbang J1** (§2.4 butir 3), bukan sekadar label.
- **Gerbang kualitas:** kelengkapan tangga (tidak ada anak tangga yang dilompati tanpa catatan), konsistensi format industri, hitungan halaman vs durasi target, setiap adegan punya tujuan dramatis tertulis, setup→payoff tertutup, protokol baca-meja (§3) sebelum kunci, humanize untuk dialog Indonesia, **F6 (dominan + bocor) untuk setiap baris dialog dan narasi yang akan disuarakan** — menegakkan klaim lintas jalur §3 di gerbang jalur ini. Untuk bahan nyata: + gerbang fakta J1 penuh.
- **Format keluaran:** berkas bertangga mengikuti donor (logline, sinopsis, treatment, character brief, outline, skenario versi bernomor, catatan revisi) — ditempatkan sebagai keluarga dokumen `naskah-<slug>/`, bukan satu dokumen tabel ala J1.

### 4.4 J4 — Narasi Faceless / YouTube

Jalur ini punya **dua sub-gerbang** tergantung Q1, dan router wajib menyatakannya:

- **J4-E (esai topik)** — bahan gagasan/topik (sains populer, sejarah benda, psikologi sehari-hari), bukan biografi orang tertentu.
  - **Gerbang masuk:** riset bukti selesai: setiap pilar bukti punya jangkar bernama (peneliti/sumber + tahun + institusi/jurnal + angka spesifik) yang benar-benar ditemukan dalam riset (mekanik `faceless-video`, roeea2, MIT). Aturan anti-fabrikasi donor diadopsi dan **diperkeras**: donor masih membolehkan "tulis intinya tanpa angka pasti bila ragu"; di sini keraguan pada klaim kunci = klaim diturunkan jadi kualitatif berumusan berjarak atau dibuang, mengikuti standar lembar fakta kita (klaim yang tampil dengan nama/angka harus bisa menunjuk sumber).
  - **Struktur khas:** pertanyaan kontraintuitif sebagai judul; hook empat beat (keseharian → poros kontras → taruhan → pertanyaan terbuka); satu baris janji yang menyebut pilar-pilar; tiga pilar bukti berkerangka sama (transisi → provokasi → studi bernama → mekanisme → bingkai-ulang → kalimat tesis) dengan taruhan menaik; tumpukan pertanyaan retoris sebagai puncak emosi; penutup puitis kembali ke **objek bookend** yang dipilih di awal (mekanik roeea2, MIT). Jenis kontras dipilih dari kebenaran bahan (hilang-dalam-sejarah vs tersembunyi-di-depan-mata) — templat tidak boleh memaksa klaim sejarah yang salah (aturan donor yang sejalan dengan fakta keras kita, diadopsi utuh).
  - **Mode orang:** orang kedua penuh adalah ciri format esai topik donor — diizinkan di J4-E karena "tokoh"nya adalah penonton, bukan orang nyata yang dibiografikan. Ini pengecualian terdaftar terhadap kriteria mode genre Pembentuk Naskah §2.2, dan hanya berlaku di sub-jalur ini.
  - **Dua tingkat gerbang bukti di J4-E.** (i) **Bukti penuh** — untuk pilar dan baris yang memuat nama/angka/studi: jangkar bernama lengkap seperti pada gerbang masuk di atas. (ii) **Bukti ringan** — hanya untuk baris pengantar, transisi, dan CTA yang **tidak memuat klaim faktual apa pun**: syaratnya bukan jangkar, melainkan nol klaim yang bisa salah — tidak ada nama, angka, tanggal, atau klaim sejarah di baris itu. Begitu satu klaim faktual muncul, baris itu naik ke tingkat bukti penuh. Tingkat tiap baris dicatat di dokumen pendamping. Inilah definisi gradasi "bukti ringan" yang dipakai tabel §5.
  - **Gerbang kualitas:** daftar cek donor (bookend tertutup, pilar berjangkar nyata, janji cocok dengan pilar, kalimat bingkai-ulang di tiap pilar, panjang sesuai, label bagian dibersihkan dari naskah bersih) + humanize + lint fakta kita + **F6 (dominan + bocor) pada catatan baris narasi yang disuarakan** — menegakkan klaim lintas jalur §3 di gerbang jalur ini + larangan narasi mengulang gambar diterapkan pada pasangan baris–visual yang direncanakan.
- **J4-B (biografi/kisah nyata di YouTube)** — bahan orang nyata: **gerbang dan struktur J1 berlaku penuh**; yang dipinjam dari J4-E hanyalah mekanik retensi (objek bookend, kalimat bingkai-ulang per segmen, tumpukan pertanyaan di puncak) sebagai *teknik penyajian* di dalam struktur bab J1. Mode orang kembali ke biografi orang ketiga. Sub-jalur ini pada praktiknya adalah J1 dengan lapisan retensi — router mencatatnya sebagai J1 + pinjaman J4, bukan jalur terpisah (mengikuti §2.4 butir 7).
- **Modul riset pasar (opsional, semua sub-jalur J4):** pembelajaran struktur dari transkrip kompetitor (`youtube-factory`, yasdelayu/kie-mcp-kit, MIT): ambil 2–3 transkrip video berperforma teratas pada sudut yang dipilih, pelajari struktur/hook/ritme/panjangnya, tulis naskah orisinal yang **panjangnya diselaraskan** ke kebiasaan niche, dengan kerangka cold-open hook (5–10 detik) → promise → beat tubuh → payoff → CTA sebagai cek kelengkapan. **Penundukan wajib:** (a) transkrip kompetitor adalah bahan *struktur*, tidak pernah bahan *fakta* — semua klaim tetap dari riset/lembar fakta sendiri; (b) di sini pembelajaran itu disambungkan ke metode golden-rules A1 milik user (pola hanya naik status bila muncul di ≥3 akun teratas niche yang sama, berangka pendukung, bisa ditulis sebagai instruksi terukur, dan tidak dibantah akun sukses lain) — jadi yang dipinjam adalah *kebiasaan meneliti transkrip*, sedangkan *standar promosi polanya* milik user, lebih ketat dari donor; (c) konektor berbayar donor (KIE, MCP data YouTube) **tidak** diadopsi — riset dijalankan dengan alat yang sudah dimiliki.
- **Modul lokal aktif:** `writing-youtube-narratives` (lokal user) — mode angle/outline/draft/critique/adaptation, penguncian janji sebelum menulis, menulis untuk telinga, dan bagian pelestarian kebenaran & atribusi yang sudah ada di skill itu; `story-and-shots` (lokal user) dirujuk bila keluaran lanjut ke daftar shot.
- **Format keluaran:** naskah narasi bersih siap teleprompter (tanpa label bagian, tanpa catatan B-roll di badan naskah — sesuai aturan donor) **ditambah** dokumen pendamping kita: header keputusan + daftar sumber per pilar + hasil gerbang. (Donor mengeluarkan naskah bersih saja; pendamping audit adalah tambahan kita dan tidak dinegosiasikan untuk bahan fakta.)

### 4.5 J5 — Stickman

- **Status:** jalur yang sudah berjalan. Struktur dan gerbangnya adalah Pembentuk Naskah apa adanya (ia memang diangkat dari tahap naskah stickman-by-richy) + antarmuka §7 Pembentuk Naskah ke produksi stickman.
- **Gerbang masuk:** bahan nyata → lembar fakta Pembentuk Naskah §1 (sama seperti J1). Bahan karangan → **kerangka cerita tertulis** sebagai dokumen pengganti lembar fakta: premis, daftar tokoh + satu sifat penentu per tokoh, taruhan, dan akhir yang dituju — padanan dokumen keputusan cerita di J2 (§4.2). Tanpa salah satu dari dua dokumen itu, jalur tidak mulai; "gerbang fakta nonaktif" di tabel §5 berarti digantikan kerangka ini, bukan berarti tanpa gerbang.
- **Router hanya menambahkan:** penentuan gerbang mengikuti Q1 (Juliane/Oscar = nyata → gerbang fakta penuh; cerita karangan stickman → gerbang fiksi, struktur tetap), dan mekanik lintas jalur dari §3 (pengukur durasi terprogram, gerbang terprogram) berlaku juga di sini sebagai peningkatan alat, bukan perubahan doktrin.
- **Modul donor aktif:** tidak ada yang baru; jalur ini adalah rumah asal tulang punggung.

---

## 5. Tabel pemetaan kasus → jalur → modul aktif

| Kasus yang datang | Jalur | Gerbang yang mengikat | Modul aktif utama |
|---|---|---|---|
| Dokumenter kisah nyata 10–20 mnt (mis. Juliane versi panjang) | J1 | Fakta penuh | Pembentuk Naskah utuh + pengukur durasi & gerbang terprogram (novel-script, Apache-2.0) + cek janji hook→payoff (youtube-factory, MIT) |
| Dokumenter pendek / segmen fakta | J1 | Fakta penuh | Pembentuk Naskah (mode pendek) + pengukur durasi |
| Dokudrama (nyata, dialog direka) | J1 utama | Fakta penuh; dialog reka berstatus dramatisasi | + kerajinan dialog J2/J3 (sw-dialogue lokal) untuk perumusan |
| Drama pendek AI episodik (karangan) | J2 | Struktur & konsistensi fiksi | novel-script (Apache-2.0) penuh + sw-dialogue, sw-scene-craft, sw-series-structure (lokal) |
| Seri fiksi panjang / musim | J2 | Struktur & konsistensi fiksi | + sw-series-structure sebagai lapisan utama struktur musim |
| Film feature karangan | J3 | Struktur film | creator-screenwriter (MIT): tangga + format industri + modul struktur |
| Film pendek / animasi pendek karangan | J3 | Struktur film | creator-screenwriter (MIT) + konsep beat sheet & handoff anima (konsep) + sw-scene-craft (lokal) |
| Film "berdasarkan kisah nyata" | J3 struktur, J1 gerbang | Fakta penuh + zona penemuan bertanda per adegan | creator-screenwriter (MIT) dengan tabel buktinya dinaikkan jadi gerbang |
| Esai YouTube topik (sains/sejarah gagasan) | J4-E | Bukti berjangkar bernama | faceless-video (roeea2, MIT): pilar + bookend + hook 4 beat; + riset kompetitor opsional (youtube-factory, MIT, ditundukkan ke golden-rules A1) |
| Video YouTube biografi orang nyata | J1 + pinjaman J4 | Fakta penuh | Struktur J1 + mekanik retensi J4-E (bookend, bingkai-ulang, tumpukan pertanyaan) |
| Faceless naratif umum (topik ringan, CTA) | J4-E | Bukti bergradasi (definisi §4.4: penuh untuk klaim bernama; ringan = nol klaim faktual, hanya baris pengantar/CTA) | youtube-factory (MIT) kerangka hook→promise→payoff→CTA + writing-youtube-narratives (lokal) |
| Stickman kisah nyata | J5 | Fakta penuh | Pembentuk Naskah + stickman-by-richy |
| Stickman karangan | J5 | Fiksi (struktur stickman) | Pembentuk Naskah (gerbang fakta diganti kerangka cerita §4.5, register & humanize tetap) |
| Klip vertikal pendek fakta (15–90 dtk) | J1 mode pendek terkompresi | Fakta penuh | Pembentuk Naskah terkompresi: hook tunggal + 1–2 beat + penutup loop (pemetaan §2.2) |
| Klip vertikal pendek karangan (15–90 dtk) | J2 terkompresi / J4-E mikro (menurut Q3) | Struktur fiksi / bukti | Satu adegan mikro (J2) atau hook celah + satu pilar + CTA (J4-E) |
| Podcast / narasi audio saja (biografi atau esai topik) | J1 atau J4-E — varian audio | Mengikuti Q1 (fakta penuh / bukti bergradasi) | Jalur asal tanpa kolom niat visual; struktur ditopang catatan sutradara, `[HENING]`, dan catatan niat audio |
| Revisi naskah jadi (kasus apa pun) | Jalur asal kasusnya (§2.5) | Gerbang jalur asal, dijalankan ulang pada bagian yang berubah | Status gerbang lama dinilai dulu; kunci ulang lewat persetujuan user |
| Adaptasi naskah jadi ke format lain | Jalur kasus **tujuan** (§2.5) | Gerbang bahan **asal** tetap mengikat + gerbang jalur tujuan | Struktur jalur tujuan; status dramatisasi asal tidak hilang |
| Terjemahan naskah jadi | Jalur asal (§2.5) | Gerbang bahan asal + humanize bahasa tujuan | Jalur asal; durasi dikalibrasi ulang ke suara bahasa tujuan |

### Kasus tepi dan penanganannya

1. **Bahan nyata, user minta "dibuat lebih dramatis dengan dialog karangan"** → bukan alasan pindah jalur. Tetap gerbang fakta; dialog masuk zona dramatisasi bertanda (§2.4 butir 2). Bila user menolak penandaan, pekerjaan berhenti di gerbang — router tidak punya jalur "fakta tanpa gerbang".
2. **Topik esai ternyata menuntut klaim sejarah yang tidak terbukti** (mis. memaksa pola "dulu tidak ada X") → kontras diganti ke jenis yang benar untuk bahan itu (mekanik donor roeea2 sendiri melarang memalsukan kontras sejarah demi templat — sejalan, diadopsi).
3. **Naskah film pendek tanpa dialog (wordless)** → J3 tetap; lapisan kalimat menyusut ke action line dan petunjuk emosi visual; gerbang dialog gugur karena tidak ada dialog, gerbang struktur tidak.
4. **Kasus berganti sifat di tengah** (novel adaptasi ternyata memoar faktual; "fiksi" ternyata roman à clef orang nyata) → router berhenti, Q1 dinilai ulang, rute dicatat ulang. Melanjutkan dengan gerbang lama = pelanggaran.
5. **Permintaan campuran dalam satu proyek** (dokumenter + sisipan animasi fiksi pendek sebagai ilustrasi) → proyek dipecah per komponen; tiap komponen dirutekan sendiri; komponen fiksi tidak boleh memuat klaim tentang tokoh nyata.
6. **Bahasa selain Indonesia/Inggris/Mandarin** → jalur tetap; gerbang humanize memakai prinsip (baca-keras) tanpa daftar lint Indonesia; pengukur durasi wajib dikalibrasi dari rekaman nyata bahasa itu sebelum dipakai mengunci.
7. **User meminta gaya penulis bernama untuk dokumenter orang nyata** → modul gaya boleh memengaruhi *ritme kalimat narasi* di dalam register, tidak boleh menghasilkan dialog karangan atas nama orang nyata (lihat konflik §7 butir 4).
8. **Podcast / audio saja** → varian audio dari jalur naratif kasusnya (J1 untuk biografi, J4-E untuk esai topik): semua gerbang jalur asal berlaku; yang gugur hanya kolom niat visual, diganti catatan niat audio (musik, jeda, penekanan). Bila kasusnya bukan naratif (mis. drama audio penuh), router menyatakannya di luar cakupan rancangan ini — tidak menggantung seperti sebelumnya.

---

## 6. Peta gabungan per lapisan (bahan pendukung)

Enam lapisan pekerjaan naskah; untuk tiap lapisan: milik kita, sumbangan donor, yang ditolak.

**(a) Masukan & gerbang fakta**
- Kita: lembar fakta bergerbang (≥2 sumber, SATU SUMBER berumusan berjarak, data visual tokoh nyata, penahan tempat BUKAN FAKTA).
- Donor: tabel bukti per klaim untuk bahan sejarah/biografi (creator-screenwriter, MIT) — kompatibel, menjadi bentuk tabel bukti di J3-fakta; riset pilar berjangkar bernama sebelum menulis (roeea2, MIT) — menjadi gerbang masuk J4-E.
- Ditolak: "riset secukupnya lalu menulis" tanpa tabel (praktik umum donor faceless) untuk bahan biografi — di bawah standar kita.

**(b) Keputusan depan**
- Kita: register, mode genre (dua sumbu terpisah), catatan diksi, format target, kunci suara antarmuka — semua dicatat di header sebelum menulis.
- Donor: daftar pertanyaan pengumpul maksud + kewajiban menyatakan asumsi (creator-screenwriter, MIT) — diadopsi sebagai perilaku router (§2.3); empat pilihan setup di depan — bahasa, suara, backend gambar, unggah (roeea2, MIT) — separuhnya (bahasa, suara) sudah ada di kita sebagai Q5 + kunci suara; separuh produksi (backend, unggah) di luar cakupan skill naskah.
- Ditolak: modul gaya sebagai keputusan yang berdiri sendiri di atas register (creator-screenwriter) — ditundukkan ke dalam register (§7 butir 4).

**(c) Struktur**
- Kita: hook terkunci, logika rantai, peta beat bertekanan + meteran, bab dokumenter, setup→payoff, objek loop, teknik suasana terdaftar.
- Donor: aliran beat aksi↔dialog + cold-open terwujud ≤3 beat + cliffhanger episodik (novel-script, Apache-2.0) untuk J2; tangga logline→treatment→skenario + tulang struktur bernama (creator-screenwriter, MIT) untuk J3; hook 4 beat + tiga pilar + bookend (roeea2, MIT) untuk J4-E; kerangka hook→promise→payoff→CTA (youtube-factory, MIT) sebagai cek janji lintas J1/J4; anyaman A/B/C + bentuk musim (sw-series-structure, lokal) untuk J2.
- Ditolak: pola struktur pendek donor animasi sebagai *rumusan* (anima tanpa lisensi) — konsepnya saja; struktur "meniru persis kompetitor" (youtube-factory) — yang dipelajari polanya, bukan ditiru susunannya mentah.

**(d) Penulisan baris & dialog**
- Kita: mesin kalimat (satu ide per kalimat, ritme tekanan, fragmen pukulan, sensorik konkret, subteks benda, [HENING]), kutipan terdokumentasi diterjemahkan, F6 dominan/bocor, tabel momen dialog, penanda penutur, kartu teks parafrase hemat.
- Donor: baris dialog sebagai data terstruktur per entri (penutur + teks + nada) dan buku baris per tokoh (novel-script, Apache-2.0) — memperkuat tabel momen dialog kita menjadi format antarmuka yang bisa diekspor; kerajinan dialog & adegan keluarga sw-* (lokal) untuk J2/J3; prinsip donor film (subteks di atas teks, setiap adegan mengubah keadaan, kekhususan benda) (creator-screenwriter, MIT) — sejalan dengan mesin kalimat kita, dipakai di J3.
- Ditolak: dialog karangan untuk orang nyata di luar zona dramatisasi bertanda; token suara fonetis di badan naskah (kebiasaan sebagian pipeline donor) — tetap hanya di input TTS tahap produksi, sesuai aturan kita.

**(e) Pengukuran & gerbang kualitas**
- Kita: gerbang §5 Pembentuk Naskah (daftar cek baca + dua grep lint), hasil gerbang tertulis, status TERKUNCI/BELUM.
- Donor: pengukur durasi deterministik + pita toleransi + gerbang yang dijalankan sebagai skrip dengan laporan (novel-script, Apache-2.0) — peningkatan alat terbesar untuk semua jalur; daftar cek kualitas akhir per format (roeea2, MIT, untuk J4-E); protokol baca-meja berurutan (konsep anima) sebagai urutan review.
- Ditolak: gerbang rasa tanpa angka untuk durasi (semua donor selain novel-script mengandalkan perkiraan model) — durasi selalu dihitung.

**(f) Keluaran & antarmuka produksi**
- Kita: dokumen naskah §6 Pembentuk Naskah (ID baris S/D dipakai hilir, kolom niat visual, estimasi detik per baris, pemecahan kartu), antarmuka ke stickman-by-richy, jalur dokumenter clipper, faceless.
- Donor: keluarga berkas bertangga + catatan revisi berversi (creator-screenwriter, MIT) untuk J3; buku baris per tokoh + laporan satu halaman berisi pengukur durasi dan panel gerbang (novel-script, Apache-2.0) sebagai inspirasi bentuk laporan gerbang kita; isolasi dialog untuk rekaman (konsep anima) sejajar buku baris.
- Ditolak: tahap produksi donor (kloning suara, generate gambar per cap waktu, rakit, unggah — roeea2/youtube-factory) — di luar cakupan skill naskah; skill ini berhenti di dokumen naskah terkunci.

---

## 7. Daftar konflik doktrin (jujur)

1. **KONFLIK KUNCI — kebebasan fiksi vs ikatan fakta.** Semua donor fiksi (novel-script, creator-screenwriter, keluarga sw-*) mengasumsikan penemuan detail itu sah dan tidak bertanda. Doktrin kita: untuk bahan nyata, penemuan = pelanggaran. **Resolusi router:** izin mengarang adalah properti *bahan* (Q1), bukan properti *jalur*. Router yang membiarkan teknik J2/J3 dipakai pada bahan J1 tanpa gerbang fakta adalah router yang rusak; karena itu §2.4 butir 1–3 adalah aturan paling keras di dokumen ini.
2. **Parameter durasi donor tidak bisa disalin.** novel-script memakai karakter/detik Mandarin (4,5) dan batas 35 karakter per baris; konteks kita kata/detik Bahasa Indonesia (2,3–2,4) dan batas kartu 42 karakter. Menyalin angka donor akan mengunci naskah pada durasi yang salah dengan percaya diri. Yang diadopsi: rumus + toleransi + disiplin gagal-lolosnya.
3. **"Fakta" versi donor faceless lebih longgar dari kita.** roeea2 melarang fabrikasi studi — bagus — tetapi membolehkan menulis inti (gist) tanpa angka bila ragu, dan risetnya satu putaran pencarian web tanpa tabel dua sumber. Untuk esai topik (J4-E) standar donor + perkerasan kita cukup; untuk biografi, standar donor **tidak** cukup dan gerbang J1 menggantikannya seluruhnya.
4. **Modul gaya penulis bernama vs register terkunci.** creator-screenwriter memperlakukan gaya (Sorkin, Nolan, …) sebagai lensa yang dipilih bebas dan dinyatakan. Doktrin kita: register adalah keputusan user yang dicatat di depan dan mengikat seluruh naskah. Resolusi: modul gaya diturunkan pangkatnya menjadi *pengaruh ritme di dalam register*, dinyatakan di header, dan dilarang menghasilkan dialog atas nama orang nyata.
5. **Mode orang kedua.** roeea2 mewajibkan orang kedua penuh ("you") untuk seluruh naskah. Kriteria mode genre kita: tokoh nyata → orang ketiga; orang kedua hanya sapaan pembuka. Resolusi: orang kedua penuh hanya sah di J4-E (esai topik, "tokoh" = penonton); di J4-B/J1 aturan kita menang.
6. **Kebenaran versi pasar.** youtube-factory mengukur naskah dari performa kompetitor; "yang menang di niche" adalah otoritasnya. Itu sah untuk *struktur dan retensi*, berbahaya bila merembes ke *isi*: hook kompetitor sering menjanjikan klaim yang tidak bisa dibuktikan. Resolusi: transkrip kompetitor tidak pernah menjadi sumber fakta (§4.4), dan promosi pola tunduk pada metode golden-rules A1 user yang lebih ketat dari donor.
7. **Hook: tiga rumusan, satu disiplin.** Rumusan hook kita (sapaan imersif + citra konkret + pukulan, tidak boleh turun), cold-open terwujud-≤3-beat (novel-script), dan hook celah-rasa-penasaran 4 beat (roeea2) tidak identik. Resolusi: disiplinnya satu (hook di awal, terukur, digerbang), rumusannya per jalur (§4) — router tidak memaksakan satu rumusan ke semua medium, tetapi tidak ada jalur tanpa gerbang hook.
8. **Dialog sebagai data vs dialog sebagai teks.** novel-script menuntut dialog terstruktur sejak ditulis (benar untuk pipeline TTS drama pendek); Pembentuk Naskah menulis baris dalam tabel sejak awal juga — kompatibel. Konflik kecil: donor mengizinkan penanda VO dan catatan pengiriman (delivery) menyatu di entri baris; kita memisahkan tegas teks baris dari catatan (arahan panggung tidak masuk teks, §4.4 Pembentuk Naskah). Aturan kita menang karena menyangkut subtitle dan TTS kita.
9. **Gerbang donor bersifat internal-produksi, gerbang kita bersifat editorial.** 10 gerbang novel-script memeriksa konsistensi terhadap aset (outline/art/cast) — ia mengasumsikan hulu-nya benar. Gerbang kita memeriksa kebenaran terhadap dunia (sumber). Keduanya dibutuhkan; mengadopsi gerbang donor tidak menggantikan audit fakta, dan audit fakta tidak menggantikan rekonsiliasi aset di J2.
10. **Lisensi membatasi kedalaman adopsi.** anima (tanpa lisensi) menyumbang konsep desain yang berharga (pemisahan urutan/kalimat, baca-meja) tetapi tidak satu pun rumusan, tabel, atau pola bernama khasnya boleh disalin ke skill live; pai-code dan theneoai (NOASSERTION) tidak dipakai sama sekali dalam rancangan ini di luar penyebutan di dokumen kategori. Bila nanti ada kebutuhan memakai isi mereka, urusannya lisensi dulu, teknis kemudian.
11. **Bahasa isi donor.** novel-script dan keluarga sw-* berbahasa Mandarin (istilah dijangkarkan ke sumbernya); gerbang humanize dan lint kita berbahasa Indonesia. Mengadopsi kerajinan mereka ke naskah Indonesia berarti menerjemahkan *prinsip*, bukan daftar kata — pekerjaan adaptasi nyata, bukan salin-tempel (dicatat sebagai risiko pemasangan di §8).

---

## 8. Catatan penahapan (bila rancangan ini disetujui untuk dibangun)

Urutan bangun yang aman — bukan keputusan, hanya rekomendasi urutan kerja:

1. **Router + J1 + J5 dulu** (tulang punggung sudah jadi; router pada tahap ini hanya perlu Q0–Q6, tabel pemetaan, aturan campuran, dan rute masuk §2.5). Risiko terendah, nilai langsung untuk dokumenter Juliane.
2. **Alat ukur bersama**: pengukur durasi terprogram (parameter Indonesia) + perluasan gerbang terprogram dari grep lint yang sudah ada. Dipakai semua jalur, dibangun sekali.
3. **J4-E** (esai topik) — donor MIT lengkap (roeea2) dan kasusnya berisiko fakta paling ringan.
4. **J2** (drama) — adopsi novel-script paling dalam; butuh adaptasi parameter + format buku baris.
5. **J3** (film) — tangga keluaran creator-screenwriter + format industri; pekerjaan format paling besar, kebutuhan saat ini paling jarang.

Setiap tahap berhenti di gerbang review user sebelum tahap berikutnya dipasang ke skill live.

---

*Dokumen ini usulan. Keputusan mengadopsi, mengubah, atau menolaknya ada pada user. Tidak ada bagian dari dokumen ini yang berlaku sebagai instruksi kerja sebelum user menyetujuinya.*
