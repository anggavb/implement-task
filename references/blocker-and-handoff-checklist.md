# Panduan Penanganan Hambatan, Eskalasi & Penutupan Task

Gunakan panduan ini saat menjalankan skill `implement-task` untuk memastikan setiap keputusan berhenti, meminta bantuan user, atau memindahkan file ke `docs/tasks-done/` konsisten dan jujur.

## 1. Membedakan Jenis Masalah

| Situasi | Tindakan | File Task |
|---|---|---|
| **Error implementasi biasa** (typo, import salah, type mismatch, lint warning yang jelas, test gagal karena bug kode baru) | Perbaiki langsung di dalam cakupan task lalu verifikasi ulang | Tetap di `docs/tasks/` selama perbaikan |
| **Ambiguitas / butuh keputusan user** (dua opsi desain valid, konflik dengan PRD/kode lama, dependensi task belum selesai, warning yang butuh keputusan apakah diterima/diperbaiki) | Jelaskan kondisi & opsi secara ringkas, minta persetujuan user sebelum melanjutkan | Tetap di `docs/tasks/` |
| **Di luar kemampuan model / lingkungan** (compiler/linker/SDK host belum terpasang, butuh hak admin/UAC/reboot, kredensial/login rahasia, perangkat keras fisik, layanan berbayar, GUI eksternal tanpa tool) | Hentikan langkah yang terblokir, berikan instruksi konkret untuk user, **minta user menyelesaikan dan mengonfirmasi setelah selesai** | Tetap di `docs/tasks/` |
| **Seluruh checklist & kriteria selesai lulus 100%** (tanpa blocker atau bagian tertunda) | Tandai `[x]`, pindahkan ke `docs/tasks-done/`, verifikasi perpindahan | Dipindah ke `docs/tasks-done/` |

## 2. Pola Pesan Eskalasi ke User (Jalur B & C)

Saat meminta user membantu atau mengonfirmasi, sertakan 4 elemen ringkas berikut:

1. **Status jujur:** apa yang **sudah selesai** dan terverifikasi vs **tepat satu atau beberapa syarat yang masih terblokir/belum selesai**.
2. **Penyebab spesifik:** kutip pesan error inti atau alasan teknis/izin yang menghalangi.
3. **Langkah konkret untuk user:** perintah tepat atau tindakan manual yang perlu dilakukan user (sesuaikan OS/shell yang dipakai).
4. **Permintaan konfirmasi jelas:** misalnya *"Kabari saya setelah langkah di atas selesai agar saya verifikasi ulang `<perintah>` dan memindahkan `<file>.md` ke `docs/tasks-done/`."*

## 3. Aturan Checklist & Pemindahan ke `docs/tasks-done/`

- Ubah `- [ ]` menjadi `- [x]` **hanya** pada item yang benar-benar sudah diimplementasikan dan terverifikasi.
- Pastikan direktori tujuan `docs/tasks-done/` dibuat bila belum ada (pertahankan nama file persis sama: `<order-number>-<task-name>.md`).
- **Jangan menghapus** file task — selalu **pindahkan** (`move`) dari `docs/tasks/` ke `docs/tasks-done/` agar riwayat pekerjaan & pelacakan dependensi tetap utuh.
- Setelah memindahkan file, pastikan:
  - File ada di `docs/tasks-done/<file>.md` dan tidak kosong.
  - File sudah tidak ada di `docs/tasks/<file>.md`.
  - Hitung ulang sisa file di `docs/tasks/` bila dilaporkan ke user.
- Pada laporan penutupan, sebutkan warning yang masih muncul secara jujur (mis. warning *unused dependency* yang memang menunggu task berikutnya) dan jangan mengubah file task berikutnya sebelum diminta user.
