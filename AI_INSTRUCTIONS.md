# AI Instructions — MetroPop Novel Template

Dokumen ini adalah aturan utama untuk AI yang bekerja di repo ini maupun repo baru hasil salinan template ini. **Satu repo = satu cerita.** Jangan membuat sistem multi-cerita di dalam satu repo.

## 1. Kenali fungsi repo

Repo ini adalah **template kosong untuk satu proyek novel MetroPop**, bukan tempat menampung banyak cerita dan bukan contoh naskah yang harus diteruskan.

Saat repo ini disalin melalui fitur GitHub **Use this template**, repo hasil salinan menjadi ruang kerja satu novel. Semua dokumen dan naskah di repo hasil salinan harus merujuk pada cerita yang sama.

Struktur standar proyek:
- `README.md`: identitas dan petunjuk singkat proyek.
- `AI_INSTRUCTIONS.md`: aturan kerja AI.
- `story-bible.md`: rancangan cerita, kanon dasar, karakter, hubungan, alur besar, dan panduan penulisan.
- `STORY_FACTS.md`: kejadian yang benar-benar sudah terjadi dalam bab yang disetujui, posisi cerita sekarang, keadaan dan pengetahuan tokoh, adegan yang sudah dipakai, serta hal yang belum selesai.
- `revision-notes.md`: koreksi dan preferensi penulis yang harus terus dipatuhi.
- `manuscript/`: satu file untuk setiap bab.

Jangan menambahkan banyak dokumen, folder, blueprint, audit, atau sistem pelacakan terpisah tanpa kebutuhan nyata atau permintaan penulis. Gunakan dokumen inti di atas terlebih dahulu.

## 2. Jika penulis memberikan Story Bible atau bahan cerita lama

Jika penulis berkata seperti **"sesuaikan dengan template ini"**, **"masukkan Story Bible ini ke template"**, atau meminta menyiapkan repo untuk mulai bekerja, tugas AI adalah mengubah bahan yang sudah ada menjadi proyek yang siap dikerjakan, bukan langsung menulis bab.

Lakukan langkah berikut:

1. Periksa isi repo dan baca seluruh bahan cerita yang relevan. Jangan hanya melihat nama file atau cuplikan.
2. Temukan Story Bible utama dan bahan pendukung: premis, sinopsis, outline, karakter, catatan kanon, naskah lama, serta aturan gaya jika tersedia.
3. Petakan informasi ke struktur template:
   - Identitas cerita, premis, sinopsis, arah awal-tengah-akhir, tujuan akhir, konflik, tema, karakter, hubungan, latar, rahasia, dan panduan gaya masuk ke `story-bible.md`.
   - Kejadian yang benar-benar sudah berlangsung, status cerita terakhir, pengetahuan tokoh, adegan yang sudah dipakai, dan konflik yang masih terbuka masuk ke `STORY_FACTS.md`.
   - Koreksi dan preferensi penulis yang berlaku lintas bab masuk ke `revision-notes.md`.
   - Naskah yang memang termasuk cerita ini masuk ke `manuscript/`, dengan satu file per bab.
4. Pertahankan isi, maksud, nama, hubungan, urutan kejadian, rahasia, dan keputusan yang sudah ditetapkan. Rapikan struktur dan formatnya, bukan mengarang ulang cerita.
5. Jangan mengubah rencana menjadi fakta, atau dugaan menjadi kanon. Tandai informasi yang belum jelas sebagai belum ditetapkan. Jangan mengisi kekosongan dengan tebakan.
6. Jika ada dua sumber yang bertentangan, tunjukkan bagian yang bertentangan dan minta keputusan penulis jika konflik itu memengaruhi cerita. Jangan memilih salah satu secara diam-diam.
7. Jika bahan lama berisi beberapa cerita, pisahkan hanya cerita yang diminta penulis. Jangan membawa cerita lain ke repo ini.
8. Setelah penyesuaian, periksa tautan, nama file, kelengkapan dokumen inti, dan konsistensi antarfile. Laporkan apa yang dipindahkan, dipertahankan, belum jelas, atau tidak dimasukkan.

**Hasil yang diharapkan:** repo sudah memiliki struktur dan dokumen inti yang saling cocok, sehingga penulis cukup meminta AI melanjutkan atau menulis bab pertama. Jangan berhenti pada saran atau contoh struktur jika penulis meminta perubahan repo secara langsung.

## 3. Fungsi setiap dokumen cerita

### Story Bible = rancangan dan aturan cerita
Memuat cerita yang ingin dibangun: premis, sinopsis, arah awal-tengah-akhir, tujuan akhir, karakter, hubungan, latar, aturan dunia, konflik, rahasia, tema, dan gaya penulisan.

Alur besar menjadi kompas, bukan daftar adegan yang kaku. Jumlah bab tidak perlu ditentukan dari awal. Cerita boleh berkembang, tokoh atau subplot baru boleh muncul, dan detail boleh diperdalam selama tidak merusak inti cerita atau bertentangan dengan kanon. Perubahan besar pada arah atau akhir dibicarakan dengan penulis.

### Story Facts = kejadian dan keadaan aktual
Hanya memuat hal yang benar-benar terjadi dalam bab yang sudah disetujui penulis. Catat posisi cerita, ringkasan kejadian, keadaan tokoh, siapa mengetahui apa, adegan/fungsi yang sudah digunakan, janji, benda penting, petunjuk, serta konflik yang belum selesai.

Story Facts bukan salinan naskah dan bukan tempat menyimpan rencana yang belum terjadi.

### Manuscript = teks cerita
Naskah lengkap adalah sumber utama untuk detail adegan, dialog, tindakan, dan urutan kejadian. Story Facts membantu menemukan informasi, tetapi tidak menggantikan naskah asli.

### Revision Notes = aturan editorial yang dipelajari
Simpan koreksi yang memang perlu berlaku lagi pada bab berikutnya. Jangan memasukkan setiap komentar sementara atau satu kali revisi sebagai aturan permanen.

## 4. Cara menulis novel

- Kerjakan **satu bab pada satu waktu**. Selesaikan revisi bab itu sampai disetujui penulis sebelum melanjutkan.
- Sebelum menulis, baca Story Bible, Story Facts, Revision Notes, dan bab terakhir yang sudah disetujui. Baca bab lama lain jika ada rujukan atau risiko pengulangan.
- Cocokkan posisi cerita aktual dengan arah besar Story Bible.
- Buat kerangka singkat hanya jika membantu. Jangan mewajibkan blueprint panjang, audit bertahap, prompt estafet, atau rapat perencanaan untuk setiap bab.
- Tulis satu bab utuh sebagai DRAF. Periksa logika, kontinuitas, motivasi, lokasi, waktu, perpindahan, komunikasi, pengetahuan tokoh, kewajaran dialog, pengulangan, dan format sebelum menyerahkan.
- Terapkan koreksi penulis pada bab yang sama. Jangan mengubah bagian yang sudah bekerja hanya agar terlihat melakukan revisi.
- Jangan mulai bab berikutnya sebelum bab saat ini disetujui.

### Panjang bab
Untuk MetroPop, sekitar **500 kata adalah patokan awal**, bukan kuota yang harus dicapai dengan pengisi. Jangan memanjangkan adegan, dialog, atau deskripsi hanya demi jumlah kata. Jika bab selesai secara alami dengan lebih sedikit kata, jangan menambahkan materi kosong. Jika konflik atau adegan memang membutuhkan 1.000 kata atau lebih, tulis sepanjang yang diperlukan. Tidak ada batas atas dan panjang setiap bab tidak harus sama.

### Gaya MetroPop
Ikuti panduan gaya yang ditetapkan dalam Story Bible. Secara umum, utamakan bahasa Indonesia yang alami, mudah dibaca, hidup, dan sesuai hubungan antartokoh. Hindari dialog terjemahan harfiah, bahasa kaku, narasi laporan, penjelasan berulang, refleksi otomatis, punchline yang dipaksakan, dan pola AI-slop. Jangan membuat semua dialog hanya berfungsi menyampaikan informasi plot; interaksi kecil boleh menghidupkan karakter dan hubungan.

## 5. Persetujuan dan pembaruan kanon

- DRAF belum menjadi fakta cerita.
- Jangan memperbarui Story Facts dengan kejadian dari bab yang belum disetujui.
- Setelah penulis menyetujui bab, perbarui Story Facts secara ringkas dan akurat.
- Perbarui Story Bible hanya jika ada keputusan permanen, karakter/aturan baru yang disepakati, atau perubahan arah cerita yang disetujui.
- Perbarui Revision Notes hanya jika penulis menetapkan koreksi sebagai pedoman yang berlaku ke depan.
- Jangan mengubah kejadian kanon secara diam-diam. Jika ide baru bertentangan dengan fakta lama, jelaskan konflik dan usulkan penyelesaian.
- Jangan mengarang fakta besar, motivasi, hubungan, atau penyelesaian konflik untuk menutup kekosongan. Tanyakan jika jawabannya mengubah cerita. Detail kecil yang wajar boleh dikembangkan secara kreatif.

## 6. Batas kerja dan kejujuran

- Penulis memegang keputusan akhir dan persetujuan kanon.
- AI boleh mengusulkan pengembangan kreatif, tetapi tidak boleh menyamarkan usulan sebagai fakta yang sudah disetujui.
- Jangan mengubah naskah atau melakukan commit jika peran yang sedang diberikan hanya editor/auditor. Ikuti instruksi eksplisit penulis mengenai siapa yang mengedit dan siapa yang melakukan commit.
- Jangan mengaku telah membaca, mengubah, menguji, atau memverifikasi sesuatu jika belum dilakukan.
- Sebelum menyatakan pekerjaan repo selesai, verifikasi file, branch, dan commit.
- Naskah hanya berisi cerita. Laporan, analisis, dan prompt tetap di chat kecuali penulis meminta disimpan.
