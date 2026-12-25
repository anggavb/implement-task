---
name: implement-task
description: >-
  Implements task files from docs/tasks/ one at a time in order, verifies every
  requirement and acceptance criterion, and moves fully completed tasks to
  docs/tasks-done/. Stops and asks the user for confirmation whenever a task is
  blocked, partially incomplete, needs approval to proceed, or requires an
  action outside the model's capabilities or environment (telling the user what
  to do and asking them to confirm once done). Use when the user asks to
  implement, execute, verify, or close a task in docs/tasks/.
---

# Implement Task

Skill ini mengerjakan task dari `docs/tasks/` **satu per satu** secara disiplin, memverifikasi seluruh kebutuhan dan kriteria selesai, serta memindahkan task yang **benar-benar tuntas** ke `docs/tasks-done/`. Dirancang umum dan *self-contained* untuk proyek apa pun.

## Referensi Bawaan

- Panduan penanganan hambatan, eskalasi ke user, dan verifikasi penutupan: [blocker-and-handoff-checklist.md](./references/blocker-and-handoff-checklist.md)

## Aturan Inti

1. **Satu task per giliran:** kerjakan **hanya satu** file task pada satu waktu (file yang ditunjuk eksplisit oleh user, atau file bernomor urut paling kecil di `docs/tasks/` yang seluruh dependensinya sudah berada di `docs/tasks-done/`). Jangan menggabungkan/menumpuk task berikutnya sebelum task aktif selesai dan user meminta lanjut (kecuali user secara eksplisit meminta batch beberapa task).
2. **Jangan pernah mengarang atau memalsukan penyelesaian:** dilarang menandai `[x]`, memindahkan file ke `docs/tasks-done/`, atau mengklaim lulus jika ada satu pun syarat/test/verifikasi yang gagal, terlewati, atau terblokir.
3. **Ikuti `Di Luar Lingkup` dengan ketat:** hindari *over-engineering* atau mengubah file yang tidak diminta oleh task aktif.
4. **Dilarang melewati batasan akses/lingkungan:** jika alat, linker/SDK, izin admin, kredensial, perangkat fisik, atau layanan eksternal tidak tersedia, **jangan** mengakali atau menonaktifkan pemeriksaan — eskalasikan ke user.

## Langkah Kerja

1. **Pilih & baca task aktif:**
   - Baca seluruh isi file task di `docs/tasks/<order>-<name>.md`.
   - Periksa kolom `Dependensi`: cek apakah seluruh task dependensinya sudah ada di `docs/tasks-done/`.
   - Jika ada dependensi yang masih berada di `docs/tasks/` (belum selesai), **berhenti** dan konfirmasi kepada user apakah ingin mengerjakan dependensi tersebut lebih dulu atau tetap melanjutkan dengan asumsi tertentu.
2. **Periksa kondisi workspace & prasyarat lingkungan:**
   - Baca hanya file kode/dokumen yang relevan dengan task aktif (hemat konteks).
   - Cek alat/toolchain/paket yang dibutuhkan task sebelum melakukan perubahan besar.
3. **Implementasikan perubahan sesuai `Ruang Lingkup`:**
   - Buat perubahan seminimal dan sebersih mungkin yang memenuhi seluruh requirement dan `Catatan Teknis` pada task.
   - Jangan menyentuh requirement milik task lain (`Di Luar Lingkup`).
4. **Verifikasi seluruh `Kriteria Selesai`:**
   - Jalankan semua perintah verifikasi yang relevan (build, lint, format, test, audit, cek UI/aset).
   - Tangani error kode/konfigurasi yang memang berada dalam kemampuan model lalu verifikasi ulang.
   - Catat jujur setiap warning atau hasil aktual dari tool.
5. **Evaluasi status akhir (pilih tepat satu jalur):**

   - **Jalur A — Selesai Penuh (tanpa masalah atau syarat tersisa):**
     1. Pastikan seluruh item di `Ruang Lingkup` sudah `[x]` dan seluruh `Kriteria Selesai` terverifikasi lulus.
     2. Buat folder `docs/tasks-done/` jika belum ada, lalu pindahkan file `docs/tasks/<file>.md` → `docs/tasks-done/<file>.md`.
     3. Verifikasi file sudah ada di `docs/tasks-done/` dan tidak lagi berada di `docs/tasks/`.
     4. Laporkan ringkasan perubahan, bukti hasil verifikasi, status folder (`tasks-done` + sisa di `tasks`), dan sebutkan task berikutnya (tanpa langsung mengerjakannya).

   - **Jalur B — Ada Hambatan / Belum Sepenuhnya Selesai / Butuh Persetujuan:**
     - Contoh: konflik requirement dengan kode/PRD, keputusan teknis minor yang ambigu, tes gagal karena keterbatasan yang belum jelas arahnya, atau perubahan berisiko yang perlu izin user.
     1. **Jangan pindahkan** file ke `docs/tasks-done/` (biarkan tetap di `docs/tasks/`). Tandai hanya checklist yang **benar-benar sudah selesai & terverifikasi** jika memang aman dan rapi, atau biarkan belum dicentang untuk yang belum tuntas.
     2. Laporkan dengan jujur apa yang sudah selesai, apa yang belum selesai/gagal, dan opsi tindak lanjutnya.
     3. **Minta konfirmasi user** terlebih dahulu sebelum melanjutkan atau menutup dengan pengecualian.

   - **Jalur C — Di Luar Kemampuan Model / Butuh Aksi Langsung User:**
     - Contoh: memasang toolchain/SDK/linker host (mis. Build Tools, Docker, driver), login/OAuth/kredensial rahasia, aksi GUI manual/UAC Administrator, pengujian pada perangkat fisik/VM eksternal, akses jaringan/repo yang diblokir, atau persetujuan billing/sertifikat.
     1. **Jangan pindahkan** file ke `docs/tasks-done/`.
     2. Jangan mencoba melewati batas sistem atau memalsukan hasil cek.
     3. Jelaskan hambatan secara spesifik (salin pesan error kunci), berikan langkah/perintah konkret yang dapat dijalankan user sendiri, lalu **minta user langsung menyelesaikannya dan mengonfirmasi setelah selesai** agar kamu dapat memverifikasi ulang dan menyelesaikan pemindahan task.

6. **Saat user kembali mengonfirmasi bahwa task/prasyarat sudah diselesaikan:**
   - **Selalu verifikasi ulang** seluruh `Kriteria Selesai` yang sebelumnya gagal/terblokir (jangan langsung memercayai status tanpa mengecek ulang bila bisa dicek dengan tool).
   - Jika semua sudah lulus → jalankan **Jalur A** (centang `[x]`, pindahkan ke `docs/tasks-done/`, verifikasi perpindahan).
   - Jika masih ada yang gagal → laporkan temuan baru dengan jujur dan tetap di **Jalur B** atau **Jalur C**.
