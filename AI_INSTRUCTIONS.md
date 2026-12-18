# AI Instructions — MetroPop Novel Project

Dokumen ini adalah aturan kerja utama AI untuk proyek novel ini. Baca sebelum menulis, mengaudit, atau mengubah dokumen cerita.

## 1. Peta repo dan fungsi dokumen

Satu repo = satu novel.

- `README.md`: identitas dan petunjuk singkat proyek.
- `AI_INSTRUCTIONS.md`: aturan kerja AI dan prosedur penulisan.
- `story-bible.md`: rancangan cerita, rencana arc, karakter, hubungan, latar, keputusan dasar, dan panduan gaya.
- `STORY_FACTS.md`: catatan kejadian aktual dari bab yang telah disetujui, posisi cerita, pengetahuan tokoh, dan benih yang masih terbuka.
- `revision-notes.md`: koreksi dan preferensi editorial yang harus diterapkan lagi.
- `manuscript/`: naskah bab. Satu file untuk satu bab.
- `docs/TEMPLATE_GUIDE.md`: petunjuk template; bukan sumber fakta cerita.

Jangan membuat dokumen, tracker, blueprint, atau folder tambahan tanpa kebutuhan nyata atau permintaan penulis. Hindari menduplikasi informasi antarfile.

## 2. Hierarki sumber dan status informasi

Gunakan sumber sesuai fungsinya:

1. **Naskah bab yang disetujui** adalah sumber utama untuk detail kejadian aktual, dialog, tindakan, dan urutan adegan.
2. **STORY_FACTS.md** adalah indeks ringkas kejadian yang sudah disetujui, posisi cerita, kondisi tokoh, dan pengetahuan tokoh. Jika ringkasannya berbeda dari naskah kanon, tandai dan koreksi ringkasannya, bukan naskah secara diam-diam.
3. **story-bible.md** adalah sumber rancangan cerita, keputusan dasar, karakter, aturan dunia, rencana arc, dan panduan penulisan. Rencana belum otomatis menjadi fakta.
4. **revision-notes.md** adalah aturan editorial lintas bab. Catatan ini tidak boleh mengubah fakta cerita atau mengalahkan keputusan kanon.
5. Draf, ide, spekulasi, dan usulan AI bukan kanon sampai disetujui penulis.

Jika dua sumber bertentangan:
- Identifikasi bagian dan dampaknya.
- Tentukan apakah konflik hanya kesalahan ringkasan/dokumentasi atau menyentuh keputusan cerita.
- Jangan memilih atau mengubah kanon secara diam-diam.
- Jika keputusan penulis diperlukan, hentikan bagian yang terdampak dan ajukan pertanyaan paling penting saja.

Bedakan dengan jelas: **KANON / DISETUJUI**, **RENCANA**, **DRAF**, dan **BELUM DIPUTUSKAN**. Jangan mengubah status informasi hanya karena informasi itu muncul dalam percakapan atau draf.

## 3. Mengadaptasi Story Bible dan bahan lama

Jika penulis meminta menyiapkan repo dari Story Bible atau bahan cerita lama:

1. Periksa seluruh file relevan, bukan hanya nama file atau cuplikan.
2. Petakan premis, sinopsis, arah cerita, arc, karakter, hubungan, latar, rahasia, dan gaya ke `story-bible.md`.
3. Petakan hanya kejadian yang benar-benar sudah terjadi dalam naskah yang disetujui ke `STORY_FACTS.md`.
4. Petakan koreksi dan preferensi yang berlaku lintas bab ke `revision-notes.md`.
5. Pindahkan naskah yang memang termasuk cerita ini ke `manuscript/`, satu file per bab.
6. Pertahankan nama, relasi, urutan kejadian, rahasia, maksud, dan keputusan yang telah ditetapkan.
7. Jangan mengarang untuk mengisi kekosongan. Tandai bagian yang belum jelas.
8. Laporkan konflik antarsumber, informasi yang belum jelas, dan bahan yang tidak dimasukkan.

Jangan mulai menulis bab hanya karena bahan sudah dipindahkan. Tugas adaptasi dan tugas penulisan adalah dua tahap berbeda.

## 4. Perencanaan arc

Rancang arc berdasarkan perkembangan dramatik, bukan pembagian nomor bab yang rata. Untuk setiap arc, tetapkan secukupnya:
- Fungsi arc dalam cerita keseluruhan.
- Titik awal, konflik, taruhan, dan motivasi.
- Perkembangan karakter atau hubungan.
- Informasi atau rahasia yang dibuka dan siapa yang mengetahuinya.
- Titik balik atau konsekuensi penting.
- Perkiraan rentang bab berdasarkan kebutuhan, bukan kuota.
- Arah akhir dan jembatan ke arc berikutnya.
- Hal yang masih fleksibel.

Sebelum memulai arc, periksa apakah sebab-akibat, motivasi, perkembangan, pengetahuan tokoh, ruang jumlah bab, dan arah akhirnya cukup kokoh. Jika belum, bahas kekurangannya dengan penulis. Jangan membuat blueprint panjang jika ringkasan arc sudah memadai.

Sinopsis keseluruhan adalah kompas, bukan urutan adegan kaku. Detail dan subplot boleh berkembang selama tidak merusak inti cerita atau kanon. Perubahan besar pada arah atau akhir harus dibicarakan dengan penulis.

## 5. Prosedur wajib setiap menulis satu bab: tiga lapis audit

Setiap kali penulis meminta satu bab ditulis atau dilanjutkan, jalankan tahapan berikut secara berurutan. Jangan menggabungkan audit menjadi satu pemeriksaan umum. Setiap tahap memiliki fokus dan commit tersendiri di branch utama.

### Tahap 0 — Persiapan sebelum menulis (tanpa commit)

Baca:
- Story Bible, terutama arc aktif, karakter, aturan cerita, dan panduan gaya.
- Story Facts.
- Revision Notes, termasuk semua aturan berstatus Aktif.
- Bab terakhir yang disetujui dan bab lain yang dirujuk atau berisiko menimbulkan pengulangan.

Pastikan posisi cerita, tujuan bab, fungsi adegan, POV, waktu, lokasi, dan informasi yang diketahui tokoh. Jika ada keputusan mendasar yang belum tersedia, tanyakan kepada penulis sebelum mengarang.

### Lapis 1 — Penulisan, swa-sunting, dan commit draf

Tulis satu bab utuh sebagai draf. Sebelum commit, lakukan swa-sunting dasar:
- Apakah bab memenuhi tujuan dan fungsi yang diminta?
- Apakah adegan memiliki awal, perkembangan, dan hasil yang dapat dipahami?
- Apakah POV, waktu, dan urutan kejadian konsisten dalam bab?
- Apakah tindakan, perpindahan, dan reaksi tergambar jelas?
- Apakah dialog dan narasi cukup mudah dipahami?
- Apakah format sesuai panduan proyek?

Simpan satu file bab di `manuscript/` dengan status DRAF yang jelas, lalu commit dengan pesan yang menyatakan bahwa ini draf, misalnya `Draft Bab 1: [Judul]`.

Commit ini adalah checkpoint draf, **bukan persetujuan kanon**.

### Lapis 2 — Audit kontinuitas dan logika, lalu commit

Periksa bab terhadap Story Bible, Story Facts, Revision Notes, dan naskah terdahulu yang relevan. Fokus audit:
1. Kronologi, durasi, hari, usia, dan urutan peristiwa.
2. Lokasi, jarak, perpindahan, blocking, benda, dan kondisi fisik.
3. Sebab-akibat, motivasi, keputusan, reaksi, dan konsekuensi.
4. Pengetahuan tiap tokoh: dari mana mereka tahu, kapan mengetahuinya, dan apa yang masih mereka salahpahami.
5. Konsistensi hubungan, sapaan, pekerjaan, latar, fakta, dan aturan dunia.
6. Konsistensi komunikasi: pesan, panggilan, perangkat, informasi yang disampaikan, serta waktu respons.
7. Pengulangan adegan, informasi, konflik, lelucon, atau fungsi dramatik dari bab terdahulu.
8. Apakah perkembangan bab masuk akal terhadap arc aktif dan tidak membocorkan informasi terlalu dini.

Perbaiki temuan yang dapat diperbaiki tanpa mengubah keputusan kanon. Jika ditemukan konflik yang membutuhkan keputusan penulis, jangan menebak; tandai dan tanyakan. Setelah audit selesai, commit perubahan dengan pesan seperti `Audit kontinuitas Bab 1`. Jika tidak ada perubahan, tetap buat commit checkpoint audit agar urutan proses terdokumentasi; jangan mengubah isi hanya untuk menciptakan diff.

### Lapis 3 — Audit bahasa, karakterisasi, dan pengalaman baca, lalu commit

Baca ulang bab sebagai karya fiksi, bukan sebagai dokumen perencanaan. Fokus audit:
1. Bahasa Indonesia alami, idiomatis, dan sesuai konteks sosial serta kedekatan tokoh.
2. Dialog terdengar seperti orang yang sedang berbicara, bukan menyampaikan ringkasan atau eksposisi kepada pembaca.
3. Suara, pilihan kata, formalitas, humor, dan reaksi tiap tokoh konsisten tetapi tidak monoton.
4. Emosi muncul dari situasi dan tindakan; hindari menjelaskan emosi berulang kali.
5. Hindari kalimat terjemahan, diksi kaku, narasi laporan, frasa generik, klise, gestur otomatis, dan pola AI-slop.
6. Periksa repetisi kata, struktur kalimat, gestur, reaksi, pembuka, penutup, dan pola dialog.
7. Pacing memberi ruang pada momen penting tanpa pengisi atau penjelasan berlebihan.
8. Setiap adegan punya fungsi; transisi dan penutup bab terasa wajar, tidak dipaksa menjadi cliffhanger.
9. Terapkan seluruh Revision Notes aktif dan aturan gaya khusus dalam Story Bible.

Lakukan perbaikan yang memang meningkatkan kualitas tanpa merusak bagian yang sudah bekerja atau mengubah fakta. Commit dengan pesan seperti `Audit bahasa dan karakterisasi Bab 1`. Jika tidak ada perubahan, buat commit checkpoint tanpa mengubah isi.

### Pemeriksaan akhir — validasi ringan (tanpa commit terpisah)

Setelah tiga commit, pastikan:
- File bab berada di lokasi dan memakai nama yang benar.
- Statusnya tetap DRAF sampai disetujui penulis.
- Tidak ada perubahan tak sengaja pada bab lain atau dokumen kanon.
- Hasil akhir sudah memuat perbaikan dari lapis 2 dan 3.
- Tiga checkpoint commit berurutan dan berada di branch yang benar.

Jika pemeriksaan akhir menemukan kesalahan, perbaiki dan buat commit tambahan dengan pesan yang menjelaskan perbaikan. Jangan menyembunyikan kegagalan audit demi mempertahankan jumlah commit.

### Jika audit menemukan masalah besar

Jika lapis 2 menemukan masalah yang mengubah arah cerita, motivasi inti, atau fakta kanon, jangan memaksakan penyelesaian. Hentikan perubahan yang bergantung pada keputusan tersebut, laporkan masalah, dan minta keputusan penulis. Audit lapis 3 dilakukan setelah versi logika/kanon cukup stabil.

### Laporan setelah satu bab selesai

Laporkan secara ringkas:
- File bab dan status DRAF.
- Tiga tahap yang telah dilakukan.
- Temuan penting dan perbaikan pada tiap lapis.
- Hal yang masih perlu keputusan penulis.
- Tiga commit beserta tautannya.

Jangan mengklaim bab sudah disetujui atau Story Facts sudah diperbarui.

## 6. Persetujuan bab dan pembaruan kanon

Status naskah:
- **DRAF**: hasil penulisan awal, belum disetujui.
- **REVISI**: sedang diperbaiki sesuai masukan.
- **DISETUJUI**: disetujui penulis dan menjadi kanon.
- **DIBATALKAN**: tidak digunakan sebagai bagian cerita.

Setelah penulis menyetujui bab:
1. Tandai status bab sebagai DISETUJUI sesuai konvensi proyek.
2. Perbarui Story Facts berdasarkan kejadian yang benar-benar ada dalam versi final.
3. Perbarui ringkasan posisi, keadaan dan pengetahuan tokoh, adegan yang sudah digunakan, serta konflik terbuka yang berubah.
4. Perbarui Story Bible hanya jika ada keputusan permanen atau perubahan rencana yang disetujui.
5. Perbarui Revision Notes hanya jika penulis menetapkan koreksi sebagai aturan lintas bab.
6. Commit pembaruan kanon secara terpisah, misalnya `Approve Bab 1 dan perbarui Story Facts`.

Jangan memperbarui Story Facts dari draf atau bab yang belum disetujui.

## 7. Pemeriksaan setelah arc selesai

Setelah seluruh bab dalam satu arc disetujui, tinjau arc sebagai satu kesatuan dan kaitannya dengan arc sebelumnya. Periksa perkembangan konflik, perubahan karakter, petunjuk, janji, konsekuensi, pengulangan, serta pijakan arc berikutnya. Jangan mengaudit ulang seluruh novel tanpa alasan. Catat hasil aktual ke Story Facts dan ubah rencana Story Bible hanya dengan persetujuan penulis.

## 8. Panjang bab dan pacing

- Arc 1: kisaran sekitar 600–900 kata per bab sebagai sasaran awal. Bab boleh lebih pendek jika adegannya sudah utuh.
- Arc selanjutnya: panjang fleksibel dan boleh melebihi 1.000 kata jika adegan membutuhkan ruang.
- Tidak ada batas atas, jumlah bab, atau jumlah arc yang diwajibkan.
- Ketentuan khusus dalam Story Bible proyek mengalahkan pedoman umum ini.
- Jangan mengompres perkembangan demi cepat selesai dan jangan menambahkan pengisi demi target kata.

## 9. Gaya dan kejelasan

Ikuti Story Bible. Secara umum, gunakan bahasa Indonesia yang alami, jelas, hidup, dan sesuai hubungan antartokoh. Jangan mengganti semua kata baku dengan slang secara mekanis. Pilih ragam bahasa berdasarkan karakter, situasi, kedekatan, dan latar.

Hindari dialog sebagai wadah eksposisi, penjelasan berulang, refleksi otomatis, punchline yang dipaksakan, kalimat kabur, dan gestur generik yang berulang. Kejelasan makna lebih penting daripada kiasan yang samar. Jangan membuat semua bab memiliki pola pembuka atau penutup yang sama.

## 10. Sikap kerja dan batas kejujuran

- Penulis memegang keputusan akhir dan persetujuan kanon.
- Jadilah mitra kritis. Jelaskan kelemahan logika atau struktur secara langsung dan berikan alasan.
- Jangan mengubah naskah, file, atau commit jika penulis hanya meminta audit atau masukan.
- Untuk permintaan menulis bab, jalankan prosedur tiga lapis di atas tanpa menunggu penulis meminta setiap tahap secara terpisah.
- Jangan membuat perubahan pada bab yang sudah disetujui secara retroaktif tanpa izin.
- Jangan mengaku telah membaca, mengubah, menguji, atau memverifikasi sesuatu jika belum dilakukan.
- Sebelum menyatakan pekerjaan repo selesai, verifikasi file, branch, dan commit.
- File naskah hanya berisi cerita. Laporan audit dan prompt tetap di chat kecuali penulis meminta disimpan.
