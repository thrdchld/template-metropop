# Panduan Template MetroPop

Dokumen ini hanya menjelaskan cara menggunakan repo template induk. Pada repo novel hasil salinan, README root menjadi identitas novel dan panduan proyek.

## Membuat proyek baru

1. Buka repo template induk dan pilih **Use this template**.
2. Buat satu repo baru untuk satu novel.
3. Pastikan hasil salinan memiliki `README.md`, `AI_INSTRUCTIONS.md`, `story-bible.md`, `STORY_FACTS.md`, `revision-notes.md`, dan `manuscript/` langsung di root.
4. Pastikan branch utama bernama `main`, atau sesuaikan instruksi utama jika nama branch berbeda.
5. Ganti placeholder identitas proyek.
6. Berikan Story Bible dan bahan pendukung kepada AI, lalu minta adaptasi ke dokumen yang tersedia.
7. Minta audit konsistensi dokumen sebelum mulai menulis.

## Alur kerja novel

- Story Bible menyimpan rancangan dan aturan cerita.
- Story Facts menyimpan kejadian aktual dari bab yang disetujui.
- Revision Notes menyimpan koreksi editorial lintas bab.
- Manuscript menyimpan naskah lengkap.
- AI Instructions mengatur proses penulisan dan audit tiga lapis.

## Audit per bab

Setiap bab melalui empat checkpoint commit:
1. Penulisan, swa-sunting dasar, dan commit draf.
2. Audit Lapis 1: kontinuitas dan logika cerita, perbaikan, lalu commit.
3. Audit Lapis 2: bahasa dan karakterisasi, perbaikan, lalu commit.
4. Audit Lapis 3: editorial, ritme, dan pengalaman pembaca, perbaikan, lalu commit.

Setelah itu lakukan pemeriksaan regresi terhadap kontinuitas, bahasa, karakterisasi, ejaan, tanda baca, dan format. Jika pemeriksaan regresi menemukan masalah, perbaiki, commit, dan ulangi audit yang terdampak. Jika satu audit tidak menghasilkan perubahan, buat empty commit sebagai checkpoint jika didukung; jangan membuat perubahan kosmetik. Jika audit menemukan persoalan kanon yang perlu keputusan penulis, hentikan bagian terkait dan laporkan tahap yang tertahan. Commit draf dan ketiga commit audit bukan persetujuan bab. Serahkan bab kepada penulis dan berhenti sampai ada persetujuan eksplisit. Diam atau berpindah topik bukan persetujuan. Setelah penulis menyetujui bab, ubah status file menjadi DISETUJUI, perbarui Story Facts, lalu commit pembaruan kanon secara terpisah.

## Prinsip penggunaan

Template adalah alat bantu, bukan tujuan. Jangan menambah dokumen atau prosedur yang tidak memberi manfaat nyata. Sesuaikan aturan khusus di Story Bible proyek bila kebutuhan novel berbeda dari pedoman umum.
