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
| Nama proyek | <isi> | [OPEN] |
| Ringkasan satu kalimat | <isi> | [OPEN] |
| Mode Source-Based Remaking | Redesign total / Modifikasi source / Model baru berdasar source / kombinasi | [OPEN] |
| Source acuan (nama, lokasi, versi/commit) | <isi> | [OPEN] |
| Bentuk source | kode / dokumen / spesifikasi / biner / lainnya | [OPEN] |
| Hak & lisensi source | <status & batasan; dicatat, bukan dinilai> | [OPEN] |
| Dipertahankan dari source (fidelity) | <isi> | [OPEN] |
| Sengaja diubah/dibuang (divergence) | <isi> | [OPEN] |
| Bentuk & platform output | <isi> | [OPEN] |
| Peran repo di Project Knowledge | <repo kerja = ...; repo/berkas source = ...> | [OPEN] |
| Pemilik keputusan | <isi> | [OPEN] |

## Overrides Register

| ID | Bagian instruksi default | Perilaku untuk proyek ini | Rationale | Status | Sejak |
|----|--------------------------|---------------------------|-----------|--------|-------|
| _(belum ada override — default berlaku penuh)_ | | | | | |

## Changelog

- 2026-12-08: Dokumen dibuat sebagai bagian template — memisahkan kekhasan
  proyek dari meta-instruksi lintas proyek.
