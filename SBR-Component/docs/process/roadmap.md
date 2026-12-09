# Roadmap — Task Lintas Sesi AI

## Context

Proyek ini dikembangkan lintas banyak sesi AI tanpa kontinuitas memori otomatis
(lihat `docs/abstract/documentation-format.md`). Selain risiko
misinterpretasi keputusan desain (yang sudah ditangani lewat skema status
tag dan `docs/abstract/open-items.md`), ada risiko berbeda: **pekerjaan
yang arahnya sudah jelas tapi sesi habis sebelum sempat diselesaikan**,
tanpa media penampungan, berisiko hilang atau ditemukan ulang secara
tidak konsisten oleh sesi AI berikutnya.

Dokumen ini sengaja **dipisah dari `open-items.md`**, karena akar masalah
keduanya berbeda:

- `open-items.md` — item **sengaja ditunda karena keputusan/konteks belum
  matang** (blocked-by-decision).
- `roadmap.md` (dokumen ini) — pekerjaan yang **arahnya sudah jelas, tapi
  belum selesai dikerjakan** (blocked-by-session-boundary).

Dokumen ini ditempatkan di `docs/process/`, bukan `docs/abstract/`, karena
sifatnya *living* (sering berubah setiap sesi) — bertentangan dengan
karakteristik `docs/abstract/` yang didefinisikan jarang berubah. Lihat
`docs/abstract/documentation-format.md` § Decisions poin 3 untuk definisi
folder ini.

**Setiap sesi AI baru wajib membaca dokumen ini sebelum memilih atau
memulai pekerjaan apa pun**, sebagaimana diinstruksikan di meta-instruksi
proyek.

## Decisions

1. **[DECIDED]** Skema ID task: **`T-xxx`, kronologis global** (bukan
   dinamespace per modul). Modul tetap dicatat lewat kolom `Modul Terkait`
   terpisah untuk keperluan filter, bukan bagian dari ID.

2. **[DECIDED]** Task berstatus `Done` **immutable** — tidak pernah ditulis
   ulang statusnya kembali terbuka. Kalau muncul kebutuhan lanjutan atas
   modul/area yang sama setelah satu task selesai, itu didaftarkan sebagai
   **ID baru**, ditaut ke ID lama lewat kolom `Terkait` (mis. "Terkait:
   T-001 — lanjutan"). Alasan: menjaga jejak historis "unit kerja ini
   benar-benar selesai pada titik tertentu" tetap valid, dan mencegah
   scope lama tercampur alasan baru tanpa jejak.

3. **[DECIDED]** Skema kolom tabel backlog:

   | Kolom | Keterangan |
   |-------|------------|
   | `ID` | `T-xxx`, kronologis, sekali diberi tidak berubah |
   | `Deskripsi` | Ringkas, cukup jelas dibaca tanpa transkrip sesi asli |
   | `Modul Terkait` | Free text — nama modul arsitektur atau folder spesifikasi; boleh lebih dari satu |
   | `Prioritas` | `High` / `Medium` / `Low` — **[ASSUMPTION]** skala sederhana, reversible, lihat § Rationale |
   | `Depends On` | ID task lain / `OI-xxx` / rujukan keputusan dokumen yang harus ada dulu. Kosong = tidak ada prasyarat |
   | `Terkait` | Opsional, menaut ke ID task lain (lineage lanjutan/dekomposisi) |
   | `Status` | `Not Started` / `In Progress` / `Blocked` / `Done` / `Decomposed` / `Superseded` |
   | `Catatan Terkini` | 1–3 baris, **ditimpa** tiap kali disentuh, bukan diakumulasi — lihat poin 4 |
   | `Diusulkan Sejak` | Tanggal task pertama didaftarkan |
   | `Update Terakhir` | Tanggal baris ini terakhir disentuh sesi mana pun |

4. **[DECIDED]** `Catatan Terkini` bersifat **overwrite, bukan append**.
   Isinya singkat: blocker saat ini / langkah berikut yang disarankan. Kalau
   sesi menghasilkan sesuatu substansial, catatan cukup menunjuk ke jejak
   detailnya (mis. "lihat Changelog `method-contract.md` 2026-07-22"),
   **tidak** meringkas ulang isinya di sini — histori penuh sudah
   difasilitasi Changelog dokumen spesifikasi modul terkait
   (`docs/abstract/documentation-format.md` poin 10).

   **Aturan eskalasi stall**: kalau satu task berulang kali stall dengan
   alasan yang **sama**, itu sinyal task salah kategori:
   - Penyebab **keputusan/informasi yang belum ada** → status diubah jadi
     `Superseded`, dieskalasi jadi entri baru di `open-items.md` (OI-xxx),
     `Catatan Terkini` menunjuk ke entri OI-xxx tersebut.
   - Penyebab **scope terlalu besar** untuk satu unit kerja → task
     didekomposisi jadi beberapa `T-xxx` baru yang lebih kecil, ID lama
     ditandai `Decomposed` menaut ke ID-ID turunannya.

5. **[DECIDED]** `Depends On` **mutable** — field deskriptif tentang
   kesiapan task, bukan keputusan `[DECIDED]` yang butuh proposal revisi
   formal:
   - **Menambah** dependency baru (sesi lain sadar ada prasyarat yang
     belum diketahui) → bebas diedit langsung, tanpa justifikasi khusus.
   - **Menghapus/melonggarkan** dependency (menyatakan sesuatu yang tadinya
     dikira prasyarat ternyata tidak) → boleh, **wajib** disertai satu
     baris alasan di `Catatan Terkini`.

6. **[DECIDED]** Mekanisme seleksi task untuk sesi AI baru:
   1. Filter dulu ke task **Ready** — task berstatus `Not Started`/`Blocked`
      yang seluruh `Depends On`-nya sudah terpenuhi. `Ready` bukan status
      tersimpan terpisah, melainkan kondisi turunan dari `Status` +
      `Depends On`.
   2. Dari task yang Ready, pilih prioritas tertinggi, **lintas modul
      manapun** — modul adalah label filter, bukan pagar kerja.
   3. Kalau task prioritas tertinggi **tidak** Ready, jangan dipaksakan
      dengan menambal prasyarat seadanya di tengah jalan. Prasyarat yang
      hilang idealnya sudah/harus jadi task/OI-xxx tersendiri di rantai
      `Depends On`-nya — kerjakan itu duluan.
   4. Kalau **tidak ada satu pun** task Ready, itu bukan hal yang
      diputuskan sendiri untuk "diselesaikan seadanya" — sampaikan
      eksplisit ke pemilik proyek.

7. **[DECIDED]** Kriteria registrasi task baru — gerbang wajib **(a) DAN
   (b)**, bukan opsional salah satu:
   - (a) Diidentifikasi perlu dikerjakan, **DAN**
   - (b) Belum selesai ketika sesi berakhir.

   Begitu (a) dan (b) terpenuhi, **wajib** didaftarkan — tanpa
   pengecualian karena konteks dirasa belum matang. (c) **bukan** gerbang
   ketiga, melainkan kewajiban yang menyertai tindakan registrasi: AI wajib
   menuliskan konteks sebaik yang tersedia saat itu, sekasar apa pun,
   bukan mengecualikan task dari daftar karena konteksnya tipis (registrasi dengan detail minim dianggap cukup).

8. **[DECIDED]** Timing update: **real-time**, setiap kali sesi
   menyelesaikan atau menunda unit kerja bermakna — bukan menunggu "akhir
   sesi" (sinyal yang tidak terdeteksi di sesi chat-based). Konsisten
   dengan pola Changelog yang sudah berjalan di seluruh dokumen proyek.

9. **[DECIDED]** Task remeh yang **selesai dalam sesi yang sama** tidak
   perlu didaftarkan (gagal gerbang (b)). Task besar yang selesai jejaknya
   ada di Changelog dokumen spesifikasi modul terkait — **tidak**
   diduplikasi di sini; roadmap merepresentasikan state pekerjaan yang
   **belum tuntas**, bukan arsip historis kedua.

## Rationale

Pemisahan dari `open-items.md` diperlukan karena mencampur "blocked by
decision" dengan "blocked by session boundary" akan membuat kedua dokumen
kehilangan kejelasan tujuannya masing-masing — sesi AI yang butuh tahu
"apa yang siap dikerjakan" harus menyaring campuran dua jenis berbeda
setiap kali. ID immutable + `Terkait` untuk lineage (poin 2) meniru pola
yang sudah terbukti jalan di `open-items.md` (status `Resolved` dengan
tautan, bukan penghapusan). `Catatan Terkini` overwrite (poin 4) sengaja
tidak dibuat log naratif penuh karena proyek sudah punya tempat resmi
untuk histori keputusan — Changelog per dokumen spesifikasi; menduplikasi
itu di roadmap melanggar prinsip satu sumber kebenaran yang sudah
mendasari `INDEX.md`. Mekanisme seleksi lintas-modul (poin 6) sengaja
tidak memaksa linearitas per modul karena dependency asli antar modul di
proyek ini memang saling silang (modul yang satu sering bergantung pada keputusan modul lain) — memaksa satu jalur
linear akan mengabaikan struktur modular yang sudah disepakati di
`architecture-principles.md`. Gerbang registrasi (a) AND (b) di poin 7
sengaja tidak menyertakan "konteks cukup terekam" sebagai syarat ketiga
yang setara, karena itu justru akan mengecualikan task dengan konteks
paling tipis — skenario yang risikonya paling tinggi untuk hilang antar
sesi.

## Rejected Alternatives

- **[REJECTED — kehilangan jejak historis]** Menimpa status `Done` task
  lama langsung menjadi `Blocked`/`Not Started` lagi saat muncul kebutuhan
  lanjutan. Ditolak karena menghilangkan fakta historis bahwa unit kerja
  tertentu pernah benar-benar tuntas pada titik waktu tertentu, dan
  mencampur scope lama dengan alasan baru tanpa jejak pemisah.
- **[REJECTED — tidak scannable]** Log naratif append-only per sesi
  sebagai isi utama dokumen. Ditolak karena akan membengkak cepat dan
  kehilangan fungsi utama roadmap sebagai snapshot state cepat, bukan
  arsip histori penuh (histori penuh sudah difasilitasi Changelog di
  dokumen spesifikasi modul terkait).
- **[REJECTED — menggabungkan dua tujuan berbeda]** Menyatukan roadmap ini
  sebagai section baru di dalam `open-items.md`. Ditolak karena akar
  masalah keduanya berbeda (blocked-by-decision vs
  blocked-by-session-boundary) — menyatukan berisiko dua sifat ini
  tercampur ulang di satu tempat, persis hal yang ingin dihindari dengan
  memisahkannya sejak awal.
- **[REJECTED — memaksa linearitas semu]** Mewajibkan AI selalu
  menyelesaikan seluruh prasyarat dalam modul yang sama sebelum boleh
  pindah ke task modul lain. Ditolak karena scope kerja terbaik untuk satu
  sesi seringkali memang lintas modul, sesuai desain arsitektur modular
  proyek ini sendiri (lihat `architecture-principles.md`).
- **[REJECTED — gerbang registrasi salah kerangka]** Menjadikan "konteks
  terekam cukup" sebagai syarat gerbang setara (OR) bersama dua syarat
  lain untuk registrasi task. Ditolak karena berisiko mengecualikan task
  dengan konteks paling tipis dari daftar — padahal itu skenario paling
  berisiko hilang kalau tidak dicatat sama sekali.

## Out of Scope

- Alasan/keputusan desain yang sengaja ditunda karena belum matang
  (blocked-by-decision) — lihat `docs/abstract/open-items.md`.
- Detail teknis implementasi tiap task — lihat
  `docs/specification/<nama-modul>/` atau Changelog dokumen terkait begitu
  task dikerjakan.
- Histori lengkap task yang sudah `Done` — jejak detail ada di Changelog
  dokumen spesifikasi modul terkait, bukan diarsipkan ulang di sini.

## Backlog

| ID | Deskripsi | Modul Terkait | Prioritas | Depends On | Terkait | Status | Catatan Terkini | Diusulkan Sejak | Update Terakhir |
|----|-----------|----------------|-----------|------------|---------|--------|------------------|--------------------|--------------------|
| T-001 | Isi Project Profile di `additional_instructions.md` | docs/abstract | High | | | In Progress | Draft sudah diterapkan pemilik 2026-12-09. Sisa: pin baseline (T-006), fidelity/divergence rinci (T-007), update field Dipertahankan/Divergence sesuai butir 6–9 requirements, konfirmasi ringkasan dan pemilik keputusan | 2026-12-09 | 2026-12-09 |
| T-002 | Ratifikasi 5 butir baseline di `architecture-principles.md` | docs/abstract | High | T-001 | | Not Started | Butir 2 sudah dilanggar original (Core memakai Avalonia). Ajukan fork, jangan ratifikasi apa adanya. Bahas bersama T-008 | 2026-12-09 | 2026-12-09 |
| T-003 | Putuskan bentuk Source Map | docs/abstract | High | | | Not Started | Pemilik condong ke C. Tinggal pilih C1 (Roslyn, tool di `SBR-Component/tools/`) atau C2 (skrip regex) | 2026-12-09 | 2026-12-09 |
| T-004 | Sync ulang file yang belum terbaca: `meta-instructions.md`, `protocol-test-suite.md`, `TEMPLATE-SETUP.md`, proyek `OsuPlayer` (app), `OsuPlayer.IO`, `OsuPlayer.NativeLibs` | Project Knowledge | Medium | | | Not Started | Tidak disimpulkan "tidak ada", hanya belum terbaca | 2026-12-09 | 2026-12-09 |
| T-005 | Bangun Source Map level L0 (graf proyek) dan L1 (overview per modul) | source-map | Medium | T-003, T-004 | | Not Started | | 2026-12-09 | 2026-12-09 |
| T-006 | Catat pin baseline: hash commit atau tag original sebelum modifikasi | docs/abstract | Medium | | T-001 | Not Started | Butuh pemilik menjalankan `git log -1 --format=%H` dan paste hasilnya | 2026-12-09 | 2026-12-09 |
| T-007 | Inventaris fitur/view lalu tabel keep/drop/rework untuk `application-requirements.md` | docs/abstract | High | T-004, OI-002 | | Not Started | Online: diputuskan dibuang kecuali butir 6–8. Sisa: fitur non-online dan OI-002 | 2026-12-09 | 2026-12-09 |
| T-008 | Petakan jejak lapisan online dan rencana pencabutannya (termasuk paket `OsuPlayer.Api.Data`, test terkait), lalu ajukan fork cara pencabutan | architecture | High | T-004 | T-007 | Not Started | `DiscordService` menyimpan `IProfileManagerService` via `Locator` tapi tidak memakainya di file terbaca (ditangani T-009). View/ViewModel belum terbaca | 2026-12-09 | 2026-12-09 |
| T-009 | Discord: ganti identitas upstream (ID aplikasi Discord, aset `logo`, URL tombol) dengan milik pemilik; cabut kopling `IProfileManagerService` di constructor default | Services (DiscordService) | Medium | T-008 | T-010 | Not Started | Pemilik perlu membuat aplikasi Discord sendiri di Developer Portal dan mengunggah aset bernama `logo`. Cek juga: ID set `-1` lolos pengecekan `!= 0` dan memicu request 404 sia-sia | 2026-12-09 | 2026-12-09 |
| T-010 | Update: arahkan `GitHub.cs` (owner/repo hardcoded) ke repo pemilik; verifikasi pemilihan aset zip dan pemanggilan Updater di app; putuskan perlakuan build lokal tanpa `RELEASE_VERSION` | Network (GitHub), Updater, CI | Medium | T-004 | T-009 | Not Started | Butuh owner/nama repo dan konfirmasi repo publik. Perlu cek bagaimana app memilih aset per platform | 2026-12-09 | 2026-12-09 |

## Changelog

- 2026-12-08: Dokumen diturunkan dari roadmap proyek asal (dibuat
  2026-07-20) dan dinetralkan. Mekanisme (Decisions, Rationale, Rejected
  Alternatives) tidak diubah; rujukan contoh spesifik proyek asal diganti
  frasa generik, Backlog dikosongkan.
- 2026-12-09: T-001 diperbarui, registrasi T-006, T-007, T-008; penyesuaian
  catatan T-002.
- 2026-12-09: Catatan T-001 dan T-008 diperbarui.
- 2026-12-09: OI-001 ditutup dan dipecah ke OI-002; T-007 dan T-008
  disesuaikan; registrasi T-009 (identitas Discord) dan T-010 (pengalihan
  update ke repo pemilik).
