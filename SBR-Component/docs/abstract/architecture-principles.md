# Architecture Principles

## Context

Dokumen ini memuat prinsip arsitektur project-wide untuk proyek ini. Isi
awalnya adalah **baseline template**: prinsip yang dirumuskan di proyek asal
template dan dibawa sebagai default berstatus
`[ASSUMPTION — baseline template]`. Setiap butir wajib diratifikasi
(→ `[DECIDED]`), direvisi, atau ditolak (→ `[REJECTED]`) oleh pemilik proyek
di awal proyek, bersamaan dengan pengisian Project Profile di
`additional_instructions.md`. Sampai diratifikasi, butir baseline **tetap
diikuti sebagai default**. Prioritas keputusan umum: lihat meta-instruksi
(dapat di-override lewat `additional_instructions.md`).

Aturan keputusan struktural (disajikan sebagai fork, menunggu keputusan
eksplisit) sudah `[DECIDED]` di `documentation-format.md` poin 8 dan berlaku
tanpa ratifikasi — tidak diduplikasi di sini.

## Decisions

1. **[ASSUMPTION — baseline template]** Pemisahan modul dengan coupling
   rendah dan dependency injection sebagai default, bukan opsional. Daftar
   awal modul: `Core`, `UI`, `Engine`, `Runtime`, `Plugin`, `Script`,
   `Storage`, `Services`, `Infrastructure` — hanya titik awal; daftar final
   proyek ini: **[OPEN]**.

2. **[ASSUMPTION — baseline template]** `Core`/`Application` layer wajib
   UI-agnostic: tidak boleh ada referensi ke framework UI (WPF/WinForms/dsb)
   di layer ini. State yang relevan untuk monitoring diekspos lewat
   event/observable, bukan pemanggilan langsung yang mengasumsikan ada UI
   thread. Operasi yang bisa dipicu dari luar dibungkus sebagai command/query
   eksplisit di layer Application, bukan method internal yang kebetulan
   dipanggil dari CLI.

3. **[ASSUMPTION — baseline template]** Alur pengembangan **CLI-first per
   modul**, dengan **checkpoint probe** setiap satu modul Core selesai —
   bukan implementasi GUI penuh, hanya probe minimal (mis. satu window
   sederhana yang subscribe ke event Core) untuk memvalidasi bahwa hook yang
   diekspos Core memang bisa dikonsumsi consumer selain CLI. Probe dibuang/
   diarsipkan setelah tervalidasi. GUI produksi dikerjakan penuh belakangan,
   setelah modul Core inti matang.

4. **[ASSUMPTION — baseline template]** CLI dan GUI adalah dua consumer setara
   terhadap `Core`/`Application` layer yang sama. Keduanya hanya mengakses
   Core lewat Abstractions; tidak ada logika bisnis di lapisan presentasi.

5. **[ASSUMPTION — baseline template]** Pemisahan `Abstractions`/`Contracts`
   (interface murni, tanpa implementasi, tanpa dependency ke framework
   konkret) dari `Runtime` (implementasi konkret). Modul konsumen hanya
   bergantung ke `Abstractions`, tidak langsung ke `Runtime`.

### Ratification Log

| # | Butir baseline | Status ratifikasi proyek ini | Tanggal |
|---|----------------|------------------------------|---------|
| 1 | Pemisahan modul + DI default | [OPEN] | — |
| 2 | UI-agnostic Core | [OPEN] | — |
| 3 | CLI-first + checkpoint probe | [OPEN] | — |
| 4 | CLI & GUI consumer setara | [OPEN] | — |
| 5 | Abstractions/Runtime split | [OPEN] | — |

Cara meratifikasi: ubah tag butir di atas (`[ASSUMPTION — baseline template]`
→ `[DECIDED]`, atau revisi/`[REJECTED — alasan]`), isi baris log, tambah entri
Changelog. Penolakan atau revisi butir wajib menyertakan Rationale di
dokumen ini. Proyek yang tidak memiliki UI atau CLI (mis. library murni)
diharapkan menolak/merevisi butir 2–4 secara eksplisit, bukan mengabaikannya.

## Rationale

**UI-agnostic Core** memungkinkan monitoring dan kontrol dari luar tanpa
memaksa Core mengetahui siapa konsumennya. **CLI-first dengan checkpoint**
adalah jalan tengah dari tiga opsi (lihat Rejected Alternatives): momentum
kerja tetap tinggi dengan overhead GUI minim di awal, namun asumsi "Core
sudah UI-agnostic" tervalidasi berkala, bukan diasumsikan sampai akhir
proyek. **Abstractions/Runtime split** menjaga arah dependency tetap satu
arah dan membuat konsumen bisa diuji tanpa implementasi konkret. Seluruh
butir berstatus baseline karena belum teruji pada proyek ini; status
`[ASSUMPTION]` menjaga agar proyek dengan kebutuhan berbeda tidak terkunci
oleh keputusan yang belum pernah ia ambil sendiri.

## Rejected Alternatives

Dipertimbangkan saat baseline dirumuskan di proyek asal; dicatat agar tidak
diusulkan ulang tanpa konteks.

- **[REJECTED — validasi tertunda sampai akhir proyek]** Full CLI dulu, GUI
  dikerjakan penuh setelah semua modul Core selesai, tanpa checkpoint di
  tengah. Risiko: kalau asumsi UI-agnostic salah, baru terdeteksi setelah
  seluruh Core selesai — revisi jauh lebih mahal.
- **[REJECTED — overhead & keputusan UX prematur]** Menerapkan setiap
  fungsionalitas di CLI lalu langsung di GUI per fitur kecil. Ditolak karena
  context-switching tinggi dan memaksa keputusan UX saat fokus masih
  fungsionalitas.
- **[REJECTED — gejala coupling, bukan aturan sah]** "Uji via CLI selama
  memungkinkan, kalau tidak baru via GUI" sebagai aturan umum. Ditolak karena
  "tidak bisa dites via CLI" biasanya gejala logika inti bocor ke lapisan UI.
  Pengecualian sah hanya untuk fitur yang GUI-native (mis. canvas editor) —
  bahkan di situ, data hasilnya tetap harus bisa diuji lewat CLI.

## Out of Scope

- Kontrak konkret tiap modul — lihat `docs/specification/<nama-modul>/`.
- Item yang sengaja ditunda — lihat `docs/abstract/open-items.md`.
- Format penulisan dokumentasi — lihat `docs/abstract/documentation-format.md`.
- Prinsip yang khas domain proyek tertentu (bukan baseline lintas proyek) —
  ditambahkan sebagai butir baru oleh proyek terkait, bukan di template.

## Changelog

- 2026-12-08: Dokumen dibuat dari baseline arsitektur proyek asal (dibuat
  2026-07-20) untuk template. Prinsip generik dibawa sebagai
  `[ASSUMPTION — baseline template]` (keputusan A1). Prinsip "self-describing
  over self-executing" tidak dibawa (khas domain proyek asal). Aturan fork
  tidak diduplikasi (sudah `[DECIDED]` di `documentation-format.md` poin 8).
