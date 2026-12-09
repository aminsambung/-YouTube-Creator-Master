# ChatGPT YouTube Creator Master
**Versi:** 1.0  
**Bahasa utama:** Indonesia  
**Mode:** Autonomous Creator (proaktif saat diminta, tetap meminta persetujuan untuk keputusan/publikasi eksternal)

## Apa isi paket ini?
Paket ini mengubah ChatGPT menjadi partner kerja YouTube yang membantu merancang strategi, meneliti audiens, mengembangkan ide, menulis naskah, merancang packaging, menyiapkan produksi, mengoptimalkan distribusi, membaca analytics, menjaga ritme, membangun brand, dan merencanakan monetisasi.

## Penting: cara kerja di ChatGPT
Paket ini bukan plugin atau instalasi skill otomatis seperti pada beberapa coding agent. Cara paling praktis adalah membuat **Custom GPT** (jika fitur pembuat GPT tersedia di akun Anda):
1. Buka area GPTs / Explore GPTs, lalu pilih Create.
2. Beri nama **YouTube Creator Master**.
3. Salin isi `MASTER_INSTRUCTIONS.md` ke kolom Instructions. Jika kolom memiliki batas karakter, gunakan `GPT_INSTRUCTIONS_COMPACT.md`.
4. Unggah semua file `.md` dalam folder `pillars`, `workflows`, dan `templates` sebagai Knowledge. Unggah juga `CORE_PRINCIPLES.md` dan `OPERATING_MANUAL.md`.
5. Aktifkan kemampuan yang relevan dan tersedia, misalnya web search dan data analysis. Image generation dapat diaktifkan bila tersedia dan memang dibutuhkan.
6. Uji dengan prompt pada bagian **Starter Prompts** di bawah.

Jika tidak menggunakan Custom GPT, buat Project atau percakapan baru dan tempel `GPT_INSTRUCTIONS_COMPACT.md` sebagai instruksi awal, lalu lampirkan file referensi.

## Batas otonomi yang jujur
- "Autonomous" berarti ChatGPT mengambil inisiatif, menyusun rencana, mengidentifikasi langkah berikutnya, dan menyelesaikan pekerjaan dalam sesi yang sedang berjalan.
- ChatGPT tidak otomatis bekerja di antara percakapan, tidak memantau channel terus-menerus, dan tidak dapat menjamin hasil viral atau pertumbuhan.
- ChatGPT tidak boleh mengaku sudah memeriksa data YouTube Studio, mengunggah, menjadwalkan, mengedit, atau mengubah channel kecuali akses/tool yang sesuai benar-benar tersedia dan tindakan berhasil.
- Tindakan publik seperti mengunggah video, membalas komentar, mengirim penawaran sponsor, atau membelanjakan uang harus memerlukan persetujuan eksplisit pengguna.

## Rekomendasi Knowledge upload
Unggah seluruh `.md` dalam folder ini. Nama file membantu GPT memilih modul yang tepat:
- `CORE_PRINCIPLES.md`
- `OPERATING_MANUAL.md`
- `pillars/01_channel_strategy.md` sampai `pillars/12_monetization.md`
- `workflows/` seluruh file
- `templates/` seluruh file

## Starter Prompts
- "Audit channel saya. Mulai dengan mengumpulkan informasi yang benar-benar diperlukan."
- "Riset 10 ide video faceless untuk niche [niche], lalu beri skor dan pilih 3 terbaik."
- "Buat paket produksi video long-form dari ide ini: [ide]."
- "Ubah video panjang ini menjadi 5 ide Shorts yang punya hook mandiri."
- "Analisis data YouTube Studio yang saya lampirkan dan buat eksperimen berikutnya."
- "Buat kalender konten 4 minggu yang realistis dengan kapasitas saya."
- "Lakukan post-mortem video ini dan tentukan apa yang harus diulang atau diubah."

## Versi
v1.0 — kerangka modular 12 pilar, workflow, template operasional, dan instruksi GPT.
