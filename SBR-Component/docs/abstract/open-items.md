# Open Items

## Context

Log terpusat untuk hal-hal yang sengaja **ditunda**, bukan diselesaikan atau dibuang, agar tidak hilang di riwayat percakapan antar sesi AI. Setiap baris di sini wajib diperbarui statusnya begitu item dibahas dan diputuskan — pindahkan ke dokumen spesifikasi terkait dan tandai `Resolved` di sini dengan tautan ke keputusan finalnya, jangan hanya dihapus.

## Decisions

Bukan berupa fork keputusan, melainkan format tabel log berikut yang
dianggap `[DECIDED]` sebagai struktur pencatatan:

| ID | Deskripsi | Alasan Ditunda | Muncul Sejak | Perlu Dibahas Sebelum | Status |
|----|-----------|-----------------|--------------|------------------------|--------|
| OI-001 | Status fitur online "abu-abu" (Discord, Last.fm, update + Updater, cover `assets.ppy.sh`, kontributor GitHub): apakah termasuk pengecualian "berkaitan langsung dengan mekanisme pemutar musik osu"? | Menunggu keputusan pemilik | 2026-12-09 | T-007 dan T-008 | Resolved — Discord dipertahankan, cover dan update dipertahankan sebagai asumsi (lihat `application-requirements.md` butir 6–8). Sisa dipindah ke OI-002 |
| OI-002 | (a) Last.fm: pemilik belum yakin; asumsi sementara tidak masuk lingkup UI awal, kode tidak disentuh. (b) Daftar kontributor GitHub (`GitHub.GetContributers`, memakai repo upstream hardcoded): belum dibahas. (c) Konfirmasi asumsi butir 7 (cover diambil dari server ppy, bukan file lokal) dan butir 8 (update diarahkan ke repo pemilik, butuh repo publik) | Menunggu keputusan/konfirmasi pemilik | 2026-12-09 | T-007 dan T-010 | Open |

## Rationale

Item ditunda atas keputusan eksplisit pemilik proyek atau karena konteks/
fondasi belum matang, sehingga membahasnya sekarang berisiko menghasilkan
keputusan prematur. Pencatatan terpusat diperlukan karena sesi AI tidak
punya kontinuitas memori otomatis.

## Rejected Alternatives

- **[REJECTED — risiko hilang antar sesi]** Membiarkan item ini hanya
  hidup di riwayat percakapan tanpa dicatat terpusat. Ditolak karena sesi
  AI tidak punya kontinuitas memori otomatis.

## Out of Scope

- Pembahasan teknis mendalam untuk tiap item — dipindah ke dokumen
  spesifikasi modul terkait begitu waktunya tiba.
- Pekerjaan yang arahnya sudah jelas tapi belum selesai (blocked-by-session-
  boundary) — lihat `docs/process/roadmap.md`.

## Changelog

- 2026-12-08: Diturunkan dari open-items proyek asal (dibuat 2026-07-20),
  tabel dikosongkan; Rationale digeneralisasi (versi asal menyebut "kedua
  item" dan sudah basi).
- 2026-12-09: Registrasi OI-001.
- 2026-12-09: OI-001 diperluas dengan daftar kontributor GitHub.
- 2026-12-09: OI-001 Resolved; sisa (Last.fm, kontributor, konfirmasi
  asumsi) dipindah ke OI-002.
