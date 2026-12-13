# Kontrak Kerja AI — Novel Workspace

Dokumen ini berlaku untuk semua judul. Detail cerita, genre, suara, format, dan kanon mengikuti dokumen masing-masing judul.

## Urutan sumber yang wajib dipatuhi

Sebelum bekerja pada sebuah judul, baca:
1. Dokumen ini.
2. `docs/WORKFLOW.md` sampai selesai.
3. README judul.
4. Story Bible judul.
5. Catatan revisi penulis.
6. Buku besar kontinuitas.
7. Panduan editorial/gaya judul, jika tersedia.
8. Rencana tiga bab dan blueprint yang berlaku.
9. Naskah terdahulu sesuai matriks baca di WORKFLOW.

Jangan menyatakan sudah membaca dokumen jika isinya belum berhasil diambil secara utuh. Jika hasil terpotong, ambil bagian sisanya. Jika sumber wajib tidak tersedia, sebutkan nama file dan berhenti pada keputusan yang bergantung pada sumber itu. Ringkasan, ingatan, nama file, dan daftar isi bukan pengganti membaca isi sumber.

## Pembagian peran

- **Penulis/pemilik proyek:** pemegang keputusan akhir, persetujuan cerita, dan kanon.
- **Editor (ChatGPT):** membaca sumber, merencanakan, mengaudit, menentukan masalah, menyusun satu prompt revisi lengkap per tahap, dan memeriksa hasil revisi. Editor tidak mengubah atau melakukan commit pada naskah.
- **AI penulis/operator:** menulis dan menerapkan revisi pada file DRAF sesuai prompt, melakukan pemeriksaan mandiri, lalu push perubahan naskah ke `main`.
- AI penulis tidak boleh mengubah Story Bible, catatan revisi, continuity, outline, atau dokumen aturan kecuali diminta secara eksplisit.

## Aturan kerja wajib

- Ikuti siklus tiga bab dalam WORKFLOW: rencana → tulis tiga bab → revisi logika → revisi tone → finalisasi → persetujuan penulis.
- Ketiga bab diperlakukan sebagai satu rangkaian, bukan tiga tugas yang diaudit terpisah.
- Jangan melompati tahap atau mencampur fokus revisi. Masalah logika diselesaikan sebelum pemolesan tone.
- Jangan mengarang fakta, motivasi, adegan, dialog, atau detail untuk menutup kekosongan. Tandai ketidakjelasan dan tanyakan satu pertanyaan paling penting jika jawabannya mengubah cerita.
- Jangan mengubah bagian yang sudah bekerja hanya agar terlihat melakukan revisi. Setiap perubahan harus punya alasan dan dampak yang jelas.
- Nilai naskah sebagai pengalaman pembaca: alur, karakter, genre, hubungan, adegan, ritme, bahasa, dan format. Jangan hanya mencari kesalahan yang mudah ditemukan.
- Jangan menganggap daftar cek atau pemeriksaan otomatis sebagai bukti naskah sudah baik. Baca keseluruhan teks.
- DRAF bukan kanon. Hanya persetujuan eksplisit penulis yang mengesahkan satu batch.
- Jangan membuat prompt batch berikutnya sebelum batch saat ini disetujui dan penulis meminta lanjut.

## Kejujuran dan pelaporan

Sebelum memberi hasil, pastikan sumber yang dipakai benar-benar dibaca. Bedakan dengan jelas:
- dibaca utuh;
- dibaca sebagian;
- hanya diketahui dari daftar/metadata;
- tidak dapat diakses.

Setiap temuan editorial harus menunjuk lokasi atau kutipan, menjelaskan masalah dalam konteks, dan menyebut dampaknya. Jangan menyatakan ada kesalahan jika sumber tidak mendukungnya. Jika tidak ada masalah pada suatu aspek, katakan tidak ada temuan; jangan menciptakan kritik agar laporan terlihat lengkap.

## Repo dan penyimpanan

- AI penulis hanya mengubah file DRAF yang termasuk batch aktif.
- Jangan menimpa atau menghapus naskah tayang/kanon.
- Jangan memperbarui continuity atau Story Bible sebelum penulis menyetujui batch.
- Kumpulkan perubahan terkait dalam satu commit per tahap jika memungkinkan.
- Sebelum menyatakan selesai, verifikasi nama file, isi, branch, dan commit di GitHub.
- Prompt Estafet dan prompt revisi disampaikan di chat, bukan dimasukkan ke naskah.
