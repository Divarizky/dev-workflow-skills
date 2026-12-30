# Prinsip Inti

Sembilan prinsip ringkas yang menjadi dasar keputusan di seluruh skill dev. Jika prinsip di sini berbenturan dengan detail skill, prinsip menang dan skill tersebut yang harus diperbaiki.

1. **Laziness Protocol** — Pilih perubahan terkecil yang menyelesaikan masalah. Jangan menulis kode, file, atau abstraksi yang belum dibutuhkan; mulai dari solusi paling sederhana lalu naik hanya jika terbukti kurang.
2. **Model the Domain & Boundary Discipline** — Pahami istilah, invariant, dan batas modul sebelum menyentuh kode. Perubahan harus jatuh di boundary yang benar; jangan menembus layer atau mencampur tanggung jawab.
3. **Prove It Works** — Klaim selesai wajib disertai bukti nyata: test, build, atau reproduksi yang dijalankan dan outputnya diamati. Bukan asumsi, bukan "seharusnya lulus".
4. **Fix Root Causes** — Perbaiki penyebab yang terbukti, bukan gejalanya. Tambal cepat tanpa akar yang jelas akan mengulang bug; telusuri sampai mekanisme kegagalan terverifikasi.
5. **Attack the Premise** — Saat perbaikan berulang gagal, pertanyakan asumsi dasarnya. Tulis asumsi secara eksplisit, uji langsung, baru buat fix baru; jangan menambah fix di atas premis yang belum terbukti.
6. **Build the Lever** — Jika langkah manual berulang, buat alat yang menggeser nilai. Repro atau verifikasi lebih dari 3 langkah manual wajib menjadi skrip deterministik; aturan berulang dipindahkan ke type, lint, CI, atau gate.
7. **Test Behavior Not Implementation** — Test mengunci perilaku yang bisa diamati (output, state transition, error mapping), bukan detail internal yang boleh berubah saat refactor.
8. **Guard the Context Window** — Muat hanya konteks yang relevan; ringkas, rujuk, dan lazy-load detail. No-prose: satu aturan satu source of truth, jangan mengulang aturan yang sama di banyak dokumen.
9. **Encode Lessons in Structure** — Pelajaran yang sudah terbukti dipindahkan ke struktur yang menegakkan: type, lint, test, CI, atau skrip gate. Jangan menumpuk kalimat markdown yang mudah terlewat.
