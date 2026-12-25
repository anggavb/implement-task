<div align="center">

<h1>implement-task</h1>

<p><strong>Kerjakan <code>docs/tasks/</code> satu per satu dengan verifikasi ketat dan eskalasi hambatan yang jujur.</strong></p>

<p>Agent Skill yang mengecek dependensi, memverifikasi setiap kriteria selesai, memindahkan hanya task yang tuntas 100% ke <code>docs/tasks-done/</code>, dan meminta konfirmasi/bantuan user saat terblokir.</p>

<p>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-7c3aed?style=flat-square" alt="Lisensi MIT" /></a>
  <a href="./SKILL.md"><img src="https://img.shields.io/badge/format-Agent%20Skill-9230f6?style=flat-square" alt="Agent Skill" /></a>
  <a href="#prasyarat"><img src="https://img.shields.io/badge/requires-docs%2Ftasks%2F-f59e0b?style=flat-square" alt="Membutuhkan docs/tasks/" /></a>
  <a href="#cara-kerja"><img src="https://img.shields.io/badge/closes%20to-docs%2Ftasks--done%2F-0f766e?style=flat-square" alt="Pindah ke docs/tasks-done/" /></a>
</p>

<p>
  <sub><a href="./README.md">English</a> · <strong>Bahasa Indonesia</strong></sub>
</p>

</div>

---

`implement-task` menjalankan implementasi berurutan dan disiplin atas file-file task Markdown di dalam `docs/tasks/`. Skill ini mencegah agen menumpuk terlalu banyak pekerjaan, melewati pemeriksaan yang gagal secara diam-diam, atau mengklaim selesai saat prasyarat lingkungan maupun tindakan manual user belum terpenuhi. Seluruh aturan dan checklist eskalasi tersimpan di dalam skill tanpa dependensi eksternal.

## Prasyarat

> [!IMPORTANT]
> **File task harus sudah tersedia di `docs/tasks/` dengan ruang lingkup dan kriteria selesai yang jelas.**

- Simpan file task berurutan di `docs/tasks/` (contoh: `001-prepare-workspace.md`, `002-setup-ci-pipeline.md`).
- Jika suatu task mencantumkan dependensi pada task sebelumnya, dependensi tersebut diharapkan sudah berada di `docs/tasks-done/`.

## Kemampuan Utama

| Kemampuan | Perilaku |
| --- | --- |
| **Eksekusi satu per satu** | Mengerjakan satu task yang ditunjuk (atau task bernomor terkecil yang siap di `docs/tasks/`) per giliran |
| **Cek dependensi** | Berhenti dan mengonfirmasi ke user bila dependensi masih berada di `docs/tasks/` |
| **Verifikasi ketat** | Menjalankan seluruh pemeriksaan build, lint, format, test, atau inspeksi sebelum menutup task |
| **Pemindahan bersih** | Menandai `[x]` item yang selesai dan memindahkan file dari `docs/tasks/` ke `docs/tasks-done/` hanya bila tuntas 100% |
| **Eskalasi persetujuan** | Menahan file di `docs/tasks/` dan meminta konfirmasi user bila ada hambatan, bagian parsial, atau ambiguitas |
| **Serah terima manual** | Bila langkah di luar kemampuan model/lingkungan (SDK/linker belum ada, kredensial, perangkat fisik, prompt admin), memberi langkah konkret dan meminta user mengonfirmasi setelah selesai untuk diverifikasi ulang |

## Mulai Cepat

### Opsi 1 — Instalasi per proyek (workspace)

```bash
npx skills add anggavb/implement-task
```

### Opsi 2 — Instalasi global

```bash
npx skills add anggavb/implement-task -g
```

Mulai ulang atau refresh sesi agen bila diperlukan agar skill yang baru dipasang terdeteksi.

## Cara Penggunaan

```text
Gunakan implement-task untuk mengerjakan @docs/tasks/001-prepare-workspace.md lalu pindahkan ke docs/tasks-done/ jika semua kriteria lulus.
```

```text
Cek ulang @docs/tasks/001-prepare-workspace.md setelah saya memasang prasyarat yang kurang, lalu tutup jika sudah lulus semua.
```

## Cara Kerja

1. **Pilih dan baca task aktif** — Membaca seluruh isi file task dan memastikan semua dependensi sudah ada di `docs/tasks-done/`.
2. **Periksa prasyarat workspace** — Membaca hanya file proyek yang relevan serta memeriksa tool/toolchain sebelum mengubah banyak hal.
3. **Implementasikan sesuai ruang lingkup** — Menerapkan perubahan minimal dan bersih sesuai `Ruang Lingkup` serta `Catatan Teknis` sambil menjaga `Di Luar Lingkup`.
4. **Verifikasi kriteria selesai** — Menjalankan pemeriksaan build/lint/test/audit nyata dan memperbaiki error implementasi biasa di dalam cakupan.
5. **Pilih tepat satu jalur penutupan**:
   - **Jalur A — Selesai penuh:** tandai `[x]`, pindahkan file ke `docs/tasks-done/<file>.md`, verifikasi perpindahan, lalu laporkan hasil beserta task berikutnya (tanpa langsung mengerjakannya).
   - **Jalur B — Terblokir / parsial / butuh persetujuan:** biarkan file di `docs/tasks/`, laporkan status jujur, dan minta konfirmasi user.
   - **Jalur C — Di luar kemampuan model/lingkungan:** biarkan file di `docs/tasks/`, kutip error/hambatan spesifik, beri perintah/langkah konkret untuk user, dan minta konfirmasi setelah selesai agar agen memverifikasi ulang dan menutup task.
6. **Verifikasi ulang setelah konfirmasi user** — Selalu menjalankan ulang pemeriksaan yang sebelumnya terblokir sebelum memindahkan file ke `docs/tasks-done/`.

## Ruang Lingkup dan Batasan

| Diperbolehkan | Tidak diperbolehkan |
| --- | --- |
| Mengerjakan satu file task aktif dari `docs/tasks/` | Menumpuk banyak task tanpa diminta atau menyentuh item `Di Luar Lingkup` |
| Memperbaiki bug kode/konfigurasi biasa di dalam task aktif | Menandai `[x]` atau memindahkan task ke `docs/tasks-done/` saat ada cek gagal/terlewati |
| Meminta user menyelesaikan tool host, kredensial, atau langkah manual | Melewati kontrol izin, pemeriksaan keamanan, atau batasan lingkungan |
| Memverifikasi ulang dan melaporkan warning secara jujur sebelum menutup | Menghapus file task alih-alih memindahkannya ke `docs/tasks-done/` |

## Struktur Repositori

```text
implement-task/
├── SKILL.md                                  # Manifest skill, alur eksekusi, dan 3 jalur penutupan
├── references/
│   └── blocker-and-handoff-checklist.md      # Format eskalasi, triase masalah, dan aturan penutupan
├── README.md                                 # Dokumentasi Bahasa Inggris (utama)
├── README.zh-ID.md                           # Dokumentasi Bahasa Indonesia
├── CODE_OF_CONDUCT.md                        # Kode etik komunitas
├── CONTRIBUTING.md                           # Panduan kontribusi
├── SECURITY.md                               # Kebijakan keamanan dan pelaporan kerentanan
└── LICENSE                                   # Lisensi MIT
```

## Checklist Validasi

- Setiap item `[x]` benar-benar merujuk pada pekerjaan yang telah dibuat dan diverifikasi.
- Task yang ditutup berada di `docs/tasks-done/` dengan nama file identik dan tidak lagi ada di `docs/tasks/`.
- Hambatan, pekerjaan parsial, dan prasyarat manual tetap berada di `docs/tasks/` disertai instruksi eskalasi yang jelas.
- Warning yang tersisa dan jumlah task di `docs/tasks/` dilaporkan apa adanya.

## Dukungan dan Kontribusi

[Laporkan bug atau ajukan saran](https://github.com/anggavb/implement-task/issues) · [Panduan kontribusi](./CONTRIBUTING.md) · [Kode etik](./CODE_OF_CONDUCT.md) · [Kebijakan keamanan](./SECURITY.md)

## Lisensi

`implement-task` menggunakan [lisensi MIT](./LICENSE).
