# Application Requirements

## Context

Daftar kapabilitas esensial proyek ini — bahan pertimbangan untuk tiap
keputusan desain ke depan. Pada tema Source-Based Remaking, requirement
dibagi menjadi yang **diwarisi dari source** (fidelity) dan yang **baru atau
berbeda** (divergence); pembagian ini mengacu ke Project Profile di
`additional_instructions.md`. Selama Project Profile `[OPEN]`, dokumen ini
ikut `[OPEN]`.

## Decisions

Format: satu butir per requirement, diberi tag status dan asal.

1. **[DECIDED]** Seluruh fitur online dibuang: lapisan API upstream (user/
   profil, XP, statistik, activity, badge, event, status online, party)
   dan semua yang hanya melayaninya. Pengecualian: fitur online yang
   berkaitan langsung dengan mekanisme osu!player sebagai pemutar musik
   osu. Daftar kasus abu-abu: `open-items.md` OI-001. — Asal: `modifikasi
   dari source` (pembuangan)
2. **[DECIDED]** UI didesain ulang total dengan kriteria: sederhana, jelas,
   mudah diakses, cepat, lengkap; tanpa menu atau fitur yang tidak
   diperlukan pemilik. — Asal: `baru`
3. **[ASSUMPTION]** Mekanisme internal osu!player sebagai pemutar musik osu
   dipertahankan dan hanya dirombak seperlunya (rincian per fitur menunggu
   inventaris T-007). — Asal: `source`
4. **[OPEN]** Daftar fitur QoL baru yang tidak ada di original. — Asal: `baru`
5. **[OPEN]** Tabel keep/drop/rework per fitur dan view original — menunggu
   T-004 dan T-007.

## Rationale

Butir 1: fitur online memerlukan server upstream dan menambah permukaan
kopling (paket `OsuPlayer.Api.Data` tersebar di banyak proyek). Pemilik tidak
memerlukannya dan ingin aplikasi yang lebih sederhana. Pengecualian mengikuti
pernyataan pemilik agar fungsi inti pemutar musik osu tidak ikut terbuang.
Butir 2: arah dari pemilik, sejalan dengan mode Redesign total untuk UI.
Butir 3 bersifat asumsi karena proyek aplikasi dan IO belum terbaca.

## Rejected Alternatives

- _(belum ada)_

## Out of Scope

- Desain teknis pemenuhan requirement — lihat `architecture-principles.md`
  dan `docs/specification/<nama-modul>/`.
- Hal yang sengaja ditunda — lihat `open-items.md`.

## Changelog

- 2026-12-08: Skeleton dibuat dari template. Versi proyek asal tidak
  mengikuti struktur wajib; skeleton ini mengikutinya.
- 2026-12-09: Butir 1–5 diisi dari keputusan pemilik (pembuangan fitur
  online, arah UI) dan asumsi AI; Rationale ditulis.
