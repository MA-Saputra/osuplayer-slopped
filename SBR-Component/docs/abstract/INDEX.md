# Documentation Index

## Context

Satu-satunya tempat rujukan topik → file di seluruh `docs/`. Instruksi
meta-level merujuk ke file ini untuk menemukan dokumen topik/spesifikasi
(mis. "untuk status modul, baca `docs/abstract/INDEX.md` lalu ikuti
tautannya"), bukan menyebut nama dokumen topik langsung — supaya saat
struktur dokumen berubah, hanya file ini yang perlu disunting.

**Sebelum menjawab pertanyaan prinsip/proses/status modul, baca tabel di
bawah untuk menemukan dokumen yang relevan.**

## Decisions

1. **[DECIDED]** Tabel berikut adalah satu-satunya sumber kebenaran untuk
   navigasi dokumentasi. Setiap kali dokumen baru ditambahkan ke `docs/`,
   baris baru wajib ditambahkan di sini pada commit/perubahan yang sama.

2. **[ASSUMPTION]** Meta-instruksi boleh menyebut nama file yang berperan
   sebagai entry-point/kontrak proses bernama tetap (`INDEX.md`,
   `additional_instructions.md`, `roadmap.md`, `documentation-format.md`,
   `architecture-principles.md`); rujukan ke dokumen topik/spesifikasi tetap
   lewat INDEX. Ini mencerminkan praktik meta-instruksi sebelum template dan
   merupakan **proposal pengecualian** atas `[REJECTED — sumber kebenaran
   ganda]` di bawah — menunggu konfirmasi eksplisit pemilik proyek.

### docs/abstract — project-wide, jarang berubah

| Topik | File | Ringkasan |
|-------|------|-----------|
| Format & standar penulisan dokumentasi | `documentation-format.md` | Skema status tag, struktur wajib dokumen, template, definisi folder (`abstract`/`specification`/`process`) |
| Instruksi tambahan per proyek | `additional_instructions.md` | Titik masuk wajib baca sebelum eksekusi meta-instruksi: Project Profile (Source-Based Remaking) & Overrides Register |
| Salinan meta-instruksi | `meta-instructions.md` | Salinan persis instruksi Claude Project (mirror siap-tempel; bukan dokumen desain, di luar skema struktur wajib) |
| Spesifikasi fitur esensial proyek | `application-requirements.md` | Requirement yang jadi bahan pertimbangan tiap keputusan desain |
| Prinsip arsitektur project-wide | `architecture-principles.md` | Baseline arsitektur template + log ratifikasi per proyek |
| Item yang ditunda pembahasannya | `open-items.md` | Log terpusat OI-xxx, status Open/Resolved (blocked-by-decision) |
| Uji kepatuhan meta-instruksi | `protocol-test-suite.md` | Skenario uji perilaku AI terhadap meta-instruksi, beserta pemetaan ke bagian instruksi |

### docs/specification — per modul, berkembang

| Modul | Overview | File Elemen | Status |
|-------|----------|-------------|--------|
| _(belum ada modul)_ | | | |

### docs/process — project-wide, living/sering berubah

| Topik | File | Ringkasan |
|-------|------|-----------|
| Roadmap & sinkronisasi task lintas sesi AI | `roadmap.md` | Backlog task blocked-by-session-boundary; skema ID, `Depends On`, seleksi task Ready-first, aturan eskalasi stall |

## Rationale

Level indirection (instruksi → INDEX.md → file spesifik) mengikuti prinsip
single source of truth: rujukan dokumen topik yang ditulis langsung di
level instruksi membuat instruksi basi saat dokumen di-rename/dipecah.
Instruksi sepenuhnya general tanpa index membuat AI menebak file relevan
setiap kali dan berisiko salah pilih begitu jumlah file bertambah. Index ini
murah dipelihara — satu baris per dokumen baru. `docs/process` dipisah dari
`docs/abstract` karena ekspektasi pembaruan keduanya berbeda (lihat
`documentation-format.md` § Decisions poin 3). Butir 2 ada karena entry-point
bernama tetap (mis. `additional_instructions.md`) harus dikenali instruksi
sebelum INDEX dibaca — tidak bisa dicari lewat INDEX.

## Rejected Alternatives

- **[REJECTED — sumber kebenaran ganda]** Menyebut nama file dokumen
  topik/spesifikasi langsung di instruksi meta-level. Ditolak karena
  instruksi jadi basi begitu file di-rename/dipecah.
- **[REJECTED — navigasi tidak reliable]** Instruksi sepenuhnya general
  tanpa index ("cari file relevan di docs/abstract"). Ditolak karena AI
  harus menebak setiap kali, berisiko salah pilih atau melewatkan file
  relevan.

## Out of Scope

- Isi teknis tiap dokumen — lihat file yang dirujuk tabel di atas.

## Changelog

- 2026-12-08: Diturunkan dari INDEX proyek asal (dibuat 2026-07-20) dan
  dinetralkan. Menambah baris `additional_instructions.md`,
  `meta-instructions.md`, `protocol-test-suite.md` (yang dua terakhir tidak
  terdaftar di versi asal). Menambah Decisions poin 2 (proposal
  pengecualian entry-point bernama tetap) — menunggu konfirmasi.
