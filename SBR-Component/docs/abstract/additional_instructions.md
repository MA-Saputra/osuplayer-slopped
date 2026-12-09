# Additional Instructions

## Context

Titik masuk tetap (fixed-name) per proyek yang wajib dibaca AI sebelum
menetapkan cara mengeksekusi meta-instruksi default (lihat
`meta-instructions.md`). Meta-instruksi dipakai lintas proyek sehingga harus
netral; hal yang khas satu proyek ditaruh di sini, bukan di instruksi.
Dokumen ini punya dua fungsi: (1) **Project Profile** — identitas proyek dan
source acuan dalam tema *Source-Based Remaking*; (2) **Overrides Register** —
bagian meta-instruksi default yang untuk proyek ini diganti, dilonggarkan,
atau ditambah.

## Decisions

1. **[DECIDED]** AI wajib membaca dokumen ini sebelum menetapkan cara
   mengeksekusi meta-instruksi, di setiap sesi — bukan hanya membaca instruksi
   default.
2. **[DECIDED]** Presedensi: override yang terdaftar di Overrides Register
   mengalahkan default untuk bagian yang disebutnya; bagian yang tidak disebut
   tetap mengikuti default. Tidak ada override implisit.
3. **[DECIDED]** Override hanya sah bila tercatat di Overrides Register dengan:
   bagian instruksi yang di-override, perilaku untuk proyek ini, rationale, dan
   status tag. Kesepakatan di percakapan yang belum tercatat belum menjadi
   override permanen — AI langsung menghasilkan update dokumen ini.
4. **[DECIDED]** Override tunduk pada skema di `documentation-format.md`:
   entri `[DECIDED]` tidak ditimpa diam-diam; perubahan lewat proposal revisi
   + entri Changelog.
5. **[DECIDED]** Batas isi: dokumen ini hanya memuat hal yang mengubah
   *cara AI bekerja / default meta-instruksi* (mis. platform, bahasa, IDE,
   alur kerja). Keputusan desain proyek yang tidak bertentangan dengan default
   (daftar modul, pola, kontrak) hidup di `architecture-principles.md` atau
   `docs/specification/<modul>/`.
6. **[DECIDED]** File ini wajib selalu ada, juga saat tidak ada override
   (Overrides Register kosong), agar "tidak ada override" bisa dibedakan dari
   "file belum ter-sync".
7. **[DECIDED]** Field Project Profile berstatus `[OPEN]` sampai diisi. AI
   yang menemukan field `[OPEN]` yang relevan dengan pekerjaan saat ini wajib
   menanyakannya ke pemilik proyek (lihat "Pembukaan sesi" di meta-instruksi),
   bukan mengasumsikan atau mengarang isinya.
8. **[ASSUMPTION]** Skema field Project Profile (termasuk "Hak & lisensi
   source" dan "Peran repo di Project Knowledge") dan skema ID `OV-xxx` untuk
   override — valid sampai dikoreksi.
9. **[ASSUMPTION]** Satu Claude Project dipakai untuk satu proyek (satu repo
   kerja, ditambah repo/berkas source acuannya bila perlu). Alasan dan
   alternatif: lihat `TEMPLATE-SETUP.md` (dokumen sementara) dan Rationale.

## Rationale

Meta-instruksi yang ditulis ulang per proyek akan drift: perbaikan di satu
proyek tidak sampai ke proyek lain. Menaruh kekhasan proyek di dokumen
versioned di repo (bukan di kolom instruksi Claude Project) menjaga instruksi
tetap satu bentuk, membuat kekhasan terlacak lewat Changelog, dan tunduk pada
skema `[DECIDED]/[OPEN]` yang sama dengan seluruh dokumentasi. Source acuan
dicatat eksplisit karena pada tema Source-Based Remaking, "apa yang
dipertahankan vs diubah" adalah informasi paling menentukan yang tidak boleh
ditebak AI. Keputusan 9 ada karena setiap repo turunan template memiliki path
dokumen yang identik (`docs/abstract/INDEX.md`, `roadmap.md`, dst.); bila
beberapa repo proyek dimuat dalam satu Claude Project, AI tidak punya cara
andal membedakan salinan mana milik proyek mana.

## Rejected Alternatives

- **[REJECTED — drift antar proyek]** Menyalin dan menyunting seluruh
  meta-instruksi per proyek.
- **[REJECTED — tidak terlacak]** Menaruh kekhasan proyek langsung di kolom
  instruksi Claude Project: tidak ada Changelog, tidak ada status tag, tidak
  ikut siklus update dokumen.
- **[REJECTED — override implisit]** Membiarkan AI menyimpulkan kebutuhan
  khusus proyek dari isi dokumen lain tanpa register eksplisit.

## Out of Scope

- Keputusan desain proyek — lihat `architecture-principles.md` dan
  `docs/specification/<modul>/`.
- Mekanisme menyebarkan perubahan template ke proyek turunan.

## Project Profile

| Field | Isi | Status |
|-------|-----|--------|
| Nama proyek | osuplayer-slopped (nama kerja dari pemilik) | [DECIDED] |
| Ringkasan satu kalimat | Modifikasi osu!player: mekanisme pemutar musik osu dipertahankan, UI didesain ulang total (sederhana, jelas, mudah diakses, cepat, lengkap, tanpa menu/fitur yang tidak diperlukan), fitur online dibuang, ditambah fitur QoL yang tidak ada di original | [ASSUMPTION] rumusan AI dari penjelasan pemilik |
| Mode Source-Based Remaking | Kombinasi: Modifikasi source (internal, seperlunya) + Redesign total (UI) | [DECIDED] |
| Source acuan (nama, lokasi, versi/commit) | osu!player upstream (URL di kode: `github.com/osu-player/osuplayer`; owner lama `Founntain/osuplayer`), berada di repo yang sama dengan repo kerja. Pin commit/tag baseline belum tercatat (T-006) | [OPEN] nama terisi, pin belum |
| Bentuk source | Kode (C#/.NET 8, Avalonia 11, ReactiveUI, Realm, ManagedBass) | [ASSUMPTION] dari observasi file |
| Hak & lisensi source | MIT © 2023 Founntain (`LICENSE`). Model di `LazerModels` membawa header MIT © ppy Pty Ltd. Original memanggil server online upstream (`osuplayer.founntain.dev`) yang punya `ProfileTOS.md`; turunan membuang fitur online sehingga server itu tidak dipakai. Dicatat, tidak dinilai | [ASSUMPTION] terbatas pada file yang terbaca |
| Dipertahankan dari source (fidelity) | Mekanisme osu!player sebagai pemutar musik osu: pembacaan `osu!.db`/`client.realm`, pemutaran, playlist, shuffle, dsb., diubah hanya seperlunya. Fitur online yang berkaitan langsung dengan mekanisme itu: lihat OI-001. Rincian per fitur belum dipetakan | [OPEN] |
| Sengaja diubah/dibuang (divergence) | (a) UI didesain ulang total. (b) Seluruh fitur online dibuang (lapisan API upstream: user/profil, XP, statistik, activity, badge, event, status online, party), kecuali yang berkaitan langsung dengan mekanisme pemutar musik osu. (c) Menu/fitur lain yang tidak diperlukan dan fitur QoL baru: belum ditentukan | (a),(b) [DECIDED]; (c) [OPEN] |
| Bentuk & platform output | Aplikasi desktop Avalonia/.NET 8, Windows-first, kode tetap lintas platform | [ASSUMPTION] |
| Peran repo di Project Knowledge | Satu repo: root = repo kerja turunan osu!player. `SBR-Component/` di dalamnya = lingkungan Development AI (docs, kelak source-map dan tooling). Project Knowledge = salinan parsial hasil sync manual | [DECIDED] |
| Pemilik keputusan | Pemilik proyek (satu orang) | [ASSUMPTION] |

## Overrides Register

| ID | Bagian instruksi default | Perilaku untuk proyek ini | Rationale | Status | Sejak |
|----|--------------------------|---------------------------|-----------|--------|-------|
| OV-001 | Constraint teknis "Target Windows Desktop" | Windows-first: satu-satunya platform yang diuji dan dioptimalkan. Kode tidak sengaja diputus dari lintas platform. API khusus Windows ditaruh di balik interface | Windows-only tidak mengurangi pekerjaan, dan source asli sudah lintas platform | [ASSUMPTION] | 2026-12-09 |

## Changelog

- 2026-12-08: Dokumen dibuat sebagai bagian template — memisahkan kekhasan
  proyek dari meta-instruksi lintas proyek.
- 2026-12-09: Project Profile diisi dari penjelasan pemilik: nama, mode,
  peran repo, platform, dan keputusan membuang fitur online (dengan
  pengecualian yang dirinci di OI-001). Registrasi OV-001. Field pin baseline,
  fidelity, dan sebagian divergence tetap [OPEN].
