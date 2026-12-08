# Open Items

## Context

Log terpusat untuk hal-hal yang sengaja **ditunda**, bukan diselesaikan atau dibuang, agar tidak hilang di riwayat percakapan antar sesi AI. Setiap baris di sini wajib diperbarui statusnya begitu item dibahas dan diputuskan — pindahkan ke dokumen spesifikasi terkait dan tandai `Resolved` di sini dengan tautan ke keputusan finalnya, jangan hanya dihapus.

## Decisions

Bukan berupa fork keputusan, melainkan format tabel log berikut yang
dianggap `[DECIDED]` sebagai struktur pencatatan:

| ID | Deskripsi | Alasan Ditunda | Muncul Sejak | Perlu Dibahas Sebelum | Status |
|----|-----------|-----------------|--------------|------------------------|--------|
| _(belum ada item)_ | | | | | |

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
