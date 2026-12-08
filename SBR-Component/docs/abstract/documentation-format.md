# Documentation Format

> Dokumen ini mendefinisikan cara seluruh dokumentasi proyek ditulis. Dokumen ini
> sendiri mengikuti format yang didefinisikannya sendiri.

## Context

Proyek ini dikembangkan lintas banyak sesi AI (puluhan hingga ratusan) tanpa
kontinuitas memori antar sesi. Risiko utama bukan kekurangan dokumentasi,
tapi **misinterpretasi** oleh AI berikutnya: keputusan yang sudah matang
dianggap masih terbuka, alternatif yang sudah ditolak diusulkan ulang seolah
baru, atau revisi diam-diam menimpa keputusan lama tanpa jejak. Dokumen ini
ada untuk mempersempit ruang tafsir ulang tersebut secara struktural, bukan
mengandalkan kehati-hatian AI pembaca semata.

## Decisions

1. **[DECIDED]** Setiap keputusan desain ditandai salah satu status:
   - `[DECIDED]` — final, mengikat, tidak boleh ditimpa diam-diam.
   - `[ASSUMPTION]` — dibuat karena informasi kurang saat ditulis, valid
     sampai dikonfirmasi/dikoreksi.
   - `[OPEN]` / `[DEFERRED]` — sengaja belum diputuskan, ada alasan
     penundaan yang eksplisit.
   - `[REJECTED — <alasan singkat>]` — alternatif yang dipertimbangkan lalu
     ditolak, dicatat agar tidak diusulkan ulang tanpa konteks.

2. **[DECIDED]** Struktur wajib untuk setiap dokumen desain/spesifikasi:
   `Context → Decisions → Rationale → Rejected Alternatives → Out of Scope
   → Changelog`. Bagian `Glossary` opsional, ditambahkan jika dokumen
   memperkenalkan istilah baru yang bisa disalahpahami.

3. **[DECIDED]** Tiga folder dengan sifat berbeda:
   - `docs/abstract/` — project-wide, lintas modul, jarang berubah
     (prinsip, aturan proses, format).
   - `docs/specification/<nama-modul>/` — spesifik satu modul, berkembang
     seiring modul dibangun, dengan satu `00-overview.md` di puncak
     tiap folder modul.
   - `docs/process/` — project-wide (bukan spesifik satu modul), namun
     bersifat *living*, berubah tiap sesi — berbeda dari `docs/abstract/`
     yang didefinisikan jarang berubah. Contoh: `roadmap.md` (task lintas
     sesi AI, sengaja dipisah dari `docs/abstract/open-items.md` karena
     akar masalah keduanya berbeda — lihat Context `roadmap.md`).

4. **[DECIDED]** Rationale wajib menyertai setiap `[DECIDED]`, bukan hanya
   kesimpulan. Kesimpulan tanpa alasan berisiko "ditingkatkan" oleh AI
   berikutnya yang tidak tahu itu sudah dipertimbangkan matang.

5. **[DECIDED]** Alternatif yang ditolak dicatat di bagian `Rejected
   Alternatives`, tidak dihapus dari riwayat dokumen.

6. **[DECIDED]** Setiap dokumen punya bagian `Out of Scope` yang menyatakan
   eksplisit apa yang TIDAK dibahas di file tersebut dan menunjuk ke mana
   seharusnya dibahas.

7. **[DECIDED]** Keputusan berstatus `[DECIDED]` tidak boleh ditimpa diam-diam
   oleh AI mana pun, termasuk saat implementasi. Jika ditemukan pendekatan
   yang tampak lebih baik, itu wajib diajukan sebagai *proposal revisi*
   eksplisit ke pemilik proyek, dengan menambah entri baru di Changelog
   dokumen terkait — bukan menyunting keputusan lama secara langsung tanpa
   jejak.

8. **[DECIDED]** Untuk keputusan desain berdampak struktural atau sulit
   diubah setelah modul lain dibangun di atasnya, AI wajib menyajikannya
   sebagai beberapa opsi (fork) dengan plus/minus dan rekomendasi, lalu
   menunggu keputusan eksplisit dari pemilik proyek. AI hanya boleh
   memutuskan sendiri untuk hal yang reversible/berdampak kecil, dengan
   asumsi dinyatakan eksplisit sebagai `[ASSUMPTION]`.

9. **[DECIDED]** Bahasa narasi dokumen adalah Bahasa Indonesia. Istilah
   teknis (nama tipe, pattern, nama interface) tetap ditulis apa adanya
   tanpa dipaksa diterjemahkan.

10. **[DECIDED]** Setiap dokumen memiliki bagian `Changelog` di akhir:
    tanggal, ringkasan perubahan, alasan.

## Rationale

Skema status tag adalah bagian paling kritis: tanpa itu, satu-satunya cara
AI pembaca tahu apakah sesuatu "masih boleh didebat" adalah menebak dari
nada tulisan — itu tidak reliable lintas sesi. Struktur wajib yang seragam
membuat pola dikenali otomatis tanpa AI perlu "mempelajari ulang" format
setiap membuka dokumen baru. Larangan menimpa `[DECIDED]` secara diam-diam
adalah penerapan langsung dari prinsip kerja proyek ini: *"jangan langsung
berasumsi, nyatakan asumsi yang dibuat"* — diperluas cakupannya untuk
konteks *mengubah* keputusan lama, bukan hanya *membuat* keputusan baru.
Pemisahan `docs/process/` dari `docs/abstract/` (poin 3) mengikuti alasan
yang sama seperti pemisahan dokumen lain di proyek ini: mencampur sifat
"jarang berubah" dengan "living/sering berubah" dalam satu folder membuat
ekspektasi pembaca terhadap folder itu sendiri jadi tidak konsisten.

## Rejected Alternatives

- **[REJECTED — terlalu mahal dipelihara]** Satu file dokumentasi tunggal
  berisi seluruh proyek. Ditolak karena akan tumbuh tak terkendali dan
  menyulitkan navigasi begitu jumlah modul bertambah.
- **[REJECTED — tidak reliable lintas AI]** Mengandalkan gaya bahasa/nada
  untuk menandai kepastian suatu keputusan (tanpa tag status eksplisit).
  Ditolak karena interpretasi nada bisa berbeda antar AI.

## Out of Scope

- Tooling otomatis untuk menegakkan format ini (linting, CI check) —
  saat ini murni disiplin manual, bisa dipertimbangkan lagi jika beban
  dokumentasi bertambah signifikan.
- Workflow kolaborasi multi-orang — asumsi default: satu pemilik keputusan
  (override lewat `additional_instructions.md` bila proyek berbeda).
- Kekhasan per proyek yang mengubah default meta-instruksi — lihat
  `docs/abstract/additional_instructions.md`.
- Isi teknis modul spesifik — lihat `docs/specification/<nama-modul>/`.
- Mekanisme roadmap/task-sync lintas sesi AI — lihat `docs/process/roadmap.md`.

## Document Template

Salin kerangka ini saat membuat dokumen baru:

```markdown
# <Judul Dokumen>

## Context
<kenapa dokumen ini dibuat, masalah apa yang dijawab>

## Decisions
1. **[DECIDED / ASSUMPTION / OPEN / REJECTED]** <keputusan>

## Rationale
<alasan di balik keputusan-keputusan di atas>

## Rejected Alternatives
- **[REJECTED — alasan]** <alternatif yang dipertimbangkan lalu ditolak>

## Out of Scope
- <apa yang tidak dibahas di sini, rujuk ke dokumen lain>

## Changelog

- 2026-12-08: Dokumen diturunkan dari dokumen format proyek asal (dibuat
  2026-07-20) dan dinetralkan dari rujukan spesifik proyek asal — template
  Source-Based Remaking. Isi aturan tidak diubah; hanya framing "proyek ini"
  dan rujukan ke `additional_instructions.md` di Out of Scope.
