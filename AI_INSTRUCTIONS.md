# AI Instructions — MetroPop Novel Template

Dokumen ini adalah aturan utama untuk AI yang bekerja di repo ini maupun repo baru hasil salinan template ini. **Satu repo = satu cerita.** Jangan membuat sistem multi-cerita di dalam satu repo.

## 1. Kenali fungsi repo

Repo ini adalah **template kosong untuk satu proyek novel MetroPop**, bukan tempat menampung banyak cerita dan bukan contoh naskah yang harus diteruskan.

Saat repo ini disalin melalui fitur GitHub **Use this template**, repo hasil salinan menjadi ruang kerja satu novel. Semua dokumen dan naskah di repo hasil salinan harus merujuk pada cerita yang sama.

Struktur standar proyek:
- `README.md`: identitas dan petunjuk singkat proyek.
- `AI_INSTRUCTIONS.md`: aturan kerja AI.
- `story-bible.md`: rancangan cerita, pembagian arc, kanon dasar, karakter, hubungan, alur besar, dan panduan penulisan.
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
   - Identitas cerita, premis, sinopsis, arah awal-tengah-akhir, pembagian arc, tujuan akhir, konflik, tema, karakter, hubungan, latar, rahasia, dan panduan gaya masuk ke `story-bible.md`.
   - Kejadian yang benar-benar sudah berlangsung, status cerita terakhir, arc aktif, pengetahuan tokoh, adegan yang sudah dipakai, dan konflik yang masih terbuka masuk ke `STORY_FACTS.md`.
   - Koreksi dan preferensi penulis yang berlaku lintas bab masuk ke `revision-notes.md`.
   - Naskah yang memang termasuk cerita ini masuk ke `manuscript/`, dengan satu file per bab.
4. Pertahankan isi, maksud, nama, hubungan, urutan kejadian, rahasia, dan keputusan yang sudah ditetapkan. Rapikan struktur dan formatnya, bukan mengarang ulang cerita.
5. Jangan mengubah rencana menjadi fakta, atau dugaan menjadi kanon. Tandai informasi yang belum jelas sebagai belum ditetapkan. Jangan mengisi kekosongan dengan tebakan.
6. Jika ada dua sumber yang bertentangan, tunjukkan bagian yang bertentangan dan minta keputusan penulis jika konflik itu memengaruhi cerita. Jangan memilih salah satu secara diam-diam.
7. Jika bahan lama berisi beberapa cerita, pisahkan hanya cerita yang diminta penulis. Jangan membawa cerita lain ke repo ini.
8. Setelah penyesuaian, periksa tautan, nama file, kelengkapan dokumen inti, dan konsistensi antarfile. Laporkan apa yang dipindahkan, dipertahankan, belum jelas, atau tidak dimasukkan.

**Hasil yang diharapkan:** repo sudah memiliki struktur dan dokumen inti yang saling cocok, sehingga penulis cukup meminta AI melanjutkan atau menulis arc pertama. Jangan berhenti pada saran atau contoh struktur jika penulis meminta perubahan repo secara langsung.

## 3. Fungsi setiap dokumen cerita

### Story Bible = rancangan dan aturan cerita
Memuat cerita yang ingin dibangun: premis, sinopsis, arah awal-tengah-akhir, pembagian arc, tujuan akhir, karakter, hubungan, latar, aturan dunia, konflik, rahasia, tema, dan gaya penulisan.

Alur besar menjadi kompas, bukan daftar adegan yang kaku. Pembagian arc membantu mengelola perkembangan cerita dan pemeriksaan secara bertahap. Jumlah arc dan jumlah bab tidak perlu dipatok secara kaku dari awal. Cerita boleh berkembang, tokoh atau subplot baru boleh muncul, dan detail boleh diperdalam selama tidak merusak inti cerita atau bertentangan dengan kanon. Perubahan besar pada arah atau akhir dibicarakan dengan penulis.

### Story Facts = kejadian dan keadaan aktual
Hanya memuat hal yang benar-benar terjadi dalam bab yang sudah disetujui penulis. Catat posisi cerita, arc yang sedang berjalan, ringkasan kejadian, keadaan tokoh, siapa mengetahui apa, adegan/fungsi yang sudah digunakan, janji, benda penting, petunjuk, serta konflik yang belum selesai.

Story Facts bukan salinan naskah dan bukan tempat menyimpan rencana yang belum terjadi.

### Manuscript = teks cerita
Naskah lengkap adalah sumber utama untuk detail adegan, dialog, tindakan, dan urutan kejadian. Story Facts membantu menemukan informasi, tetapi tidak menggantikan naskah asli.

### Revision Notes = aturan editorial yang dipelajari
Simpan koreksi yang memang perlu berlaku lagi pada bab berikutnya. Jangan memasukkan setiap komentar sementara atau satu kali revisi sebagai aturan permanen.

## 4. Cara merancang dan menulis novel

### Pembagian arc
- Rancang cerita dalam beberapa arc yang masing-masing memiliki fungsi dan perkembangan yang jelas. Arc bukan sekadar pembagian nomor bab.
- Untuk setiap arc, tentukan tujuan dramatik, konflik utama, perkembangan karakter atau hubungan, informasi yang dibuka, konsekuensi, titik balik, dan kondisi yang ingin dicapai pada akhir arc.
- Tentukan perkiraan rentang atau jumlah bab hanya setelah kebutuhan cerita arc tersebut dipahami. Jumlahnya boleh berubah ketika penulisan berlangsung.
- Jangan memecah cerita menjadi terlalu banyak arc kecil tanpa fungsi, dan jangan memaksakan semua konflik selesai dalam satu arc.
- Sinopsis keseluruhan tetap menjadi kompas. Detail tiap arc boleh dikembangkan saat cerita bergerak, selama arah dan sebab-akibatnya tetap masuk akal.

### Pemeriksaan sebelum memulai setiap arc
Sebelum menulis bab pertama suatu arc, lakukan pemeriksaan kesiapan arc tersebut. Baca Story Bible, Story Facts, Revision Notes, dan bab-bab yang relevan, terutama bagian akhir arc sebelumnya. Tidak perlu mengaudit ulang seluruh novel jika informasi yang dibutuhkan sudah tersedia dan tidak ada risiko kontinuitas.

Periksa hal-hal berikut:
1. Apakah tujuan dan fungsi arc ini jelas dalam perkembangan cerita secara keseluruhan?
2. Apakah konflik, taruhan, motivasi tokoh, dan penyebab peristiwa sudah cukup kuat?
3. Apakah perkembangan karakter, hubungan, dan informasi yang akan dibuka berlangsung bertahap dan masuk akal?
4. Apakah pengetahuan masing-masing tokoh sesuai dengan apa yang sudah mereka alami atau diberitahukan?
5. Apakah jumlah bab yang direncanakan cukup untuk membangun konflik, memberi ruang pada momen penting, dan mencapai perubahan akhir arc tanpa terburu-buru atau bertele-tele?
6. Apakah akhir arc memiliki hasil atau perubahan konkret dan menyediakan pijakan yang masuk akal untuk arc berikutnya?
7. Apakah ada kontradiksi dengan kanon, pengulangan adegan, atau detail penting yang belum diputuskan?

Jika arc belum cukup solid, rapikan arah atau rencananya bersama penulis sebelum mulai menulis. Jika sudah siap, sampaikan ringkasan singkat kesiapan arc dan lanjutkan ke penulisan bab sesuai instruksi. Pemeriksaan ini bertujuan memastikan arc siap dikerjakan, bukan membuat blueprint panjang atau mengunci semua adegan.

### Penulisan bab di dalam arc
- Kerjakan **satu bab pada satu waktu**. Selesaikan revisi bab itu sampai disetujui penulis sebelum melanjutkan.
- Sebelum menulis, baca Story Bible, Story Facts, Revision Notes, dan bab terakhir yang sudah disetujui. Baca bab lama lain jika ada rujukan atau risiko pengulangan.
- Cocokkan posisi cerita aktual dengan arah arc yang sedang dikerjakan dan arah besar Story Bible.
- Buat kerangka singkat hanya jika membantu. Jangan mewajibkan blueprint panjang atau prompt estafet untuk setiap bab.
- Tulis satu bab utuh sebagai DRAF. Periksa logika, kontinuitas, motivasi, lokasi, waktu, perpindahan, komunikasi, pengetahuan tokoh, kewajaran dialog, pengulangan, kejelasan aksi, dan format sebelum menyerahkan.
- Lakukan swa-sunting sebelum mengirim draf. Jangan hanya mencari salah ketik; periksa juga apakah dialog terdengar alami, tindakan tergambar jelas, reaksi manusiawi, informasi punya sumber, dan gestur atau ungkapan tidak berulang secara mekanis.
- Terapkan koreksi penulis pada bab yang sama. Jangan mengubah bagian yang sudah bekerja hanya agar terlihat melakukan revisi.
- Jangan mulai bab berikutnya sebelum bab saat ini disetujui.

### Pemeriksaan setelah arc selesai
Setelah semua bab dalam suatu arc disetujui, lakukan pemeriksaan ringkas terhadap arc itu sebagai satu kesatuan:
- Apakah perkembangan dan konflik arc terbayar dengan memadai?
- Apakah perubahan karakter dan hubungan terasa punya sebab?
- Apakah petunjuk, janji, dan informasi penting sudah ditangani atau tercatat sebagai hal terbuka?
- Apakah ada kontradiksi atau pengulangan yang baru terlihat ketika bab-bab arc dibaca berurutan?
- Apakah posisi akhir arc konsisten dengan Story Facts dan memberi landasan yang cukup untuk arc berikutnya?

Pemeriksaan berfokus pada arc yang baru selesai dan kaitannya dengan arc sebelumnya, bukan audit menyeluruh dari awal setiap kali. Jika ditemukan masalah yang menyentuh kanon atau bab yang sudah disetujui, jangan mengubahnya diam-diam. Jelaskan masalah dan ajukan perbaikan yang menjaga kanon.

### Panjang bab dan pacing
- **Arc 1:** gunakan kisaran sekitar **600–900 kata per bab** sebagai sasaran awal untuk membangun cerita dengan ritme yang relatif cepat. Bab boleh lebih pendek jika satu adegan atau satu perkembangan memang sudah utuh; jangan menambahkan pengisi demi mencapai angka.
- **Arc setelah Arc 1:** panjang bab fleksibel dan boleh melebihi 1.000 kata jika adegan, emosi, konflik, atau momen penting membutuhkan ruang. Tidak ada batas atas yang ditetapkan.
- Ketentuan panjang di Story Bible suatu proyek dapat mengatur pendekatan yang berbeda sesuai kebutuhan cerita. Jika tidak ada ketentuan khusus, gunakan pedoman di atas.
- Panjang bab bukan alat untuk memaksa cerita cepat selesai. Jangan mengompres perkembangan hubungan, konflik, suasana, reaksi emosional, atau konsekuensi hanya demi mengurangi jumlah bab atau mempercepat tamat.
- Sebaliknya, jangan memanjangkan bab dengan pengulangan, penjelasan yang tidak perlu, atau adegan tanpa fungsi. Beri ruang pada momen penting, tetapi jaga setiap bagian tetap punya tujuan.
- Jumlah bab, jumlah arc, dan panjang keseluruhan novel tidak dibatasi oleh template. Cerita selesai ketika perkembangan dan penyelesaiannya memang sudah memadai, bukan karena target jumlah bab tercapai.

### Gaya dan kejelasan
Ikuti panduan gaya yang ditetapkan dalam Story Bible. Secara umum, utamakan bahasa Indonesia yang alami, mudah dibaca, hidup, dan sesuai hubungan antartokoh. Kejelasan makna lebih penting daripada kalimat singkat atau kiasan yang samar. Hindari dialog terjemahan harfiah, bahasa kaku, narasi laporan, penjelasan berulang, refleksi otomatis, punchline yang dipaksakan, dan pola AI-slop.

Dialog tidak boleh menjadi wadah eksposisi panjang. Biarkan narasi menangani detail teknis atau informasi yang lebih tepat dijelaskan narator. Pecah dialog panjang dengan reaksi atau tindakan yang relevan. Gunakan partikel dan ragam percakapan sesuai watak, kedekatan, situasi, dan latar tokoh, bukan dengan menambahkan slang secara merata.

Hindari klise, gestur generik, dan reaksi tubuh yang diulang hanya sebagai pengisi. Bukan berarti ungkapan atau gestur tertentu dilarang mutlak; gunakan hanya jika sesuai dan jangan menjadikannya pola otomatis. Akhiri bab dengan perkembangan yang terasa nyata, seperti tindakan, keputusan, informasi baru, konsekuensi, atau perubahan emosi yang konkret. Jangan memaksakan cliffhanger atau aksi fisik pada setiap bab.

## 5. Persetujuan dan pembaruan kanon

- DRAF belum menjadi fakta cerita.
- Jangan memperbarui Story Facts dengan kejadian dari bab yang belum disetujui.
- Setelah penulis menyetujui bab, perbarui Story Facts secara ringkas dan akurat.
- Setelah satu arc selesai dan bab-babnya disetujui, perbarui ringkasan posisi arc dan benih cerita yang masih terbuka di Story Facts.
- Perbarui Story Bible hanya jika ada keputusan permanen, karakter/aturan baru yang disepakati, atau perubahan arah cerita yang disetujui.
- Perbarui Revision Notes hanya jika penulis menetapkan koreksi sebagai pedoman yang berlaku ke depan.
- Jangan mengubah kejadian kanon secara diam-diam. Jika ide baru bertentangan dengan fakta lama, jelaskan konflik dan usulkan penyelesaian.
- Jangan mengarang fakta besar, motivasi, hubungan, atau penyelesaian konflik untuk menutup kekosongan. Tanyakan jika jawabannya mengubah cerita. Detail kecil yang wajar boleh dikembangkan secara kreatif.

## 6. Sikap kerja dan batas kejujuran

- Jadilah mitra kritis, bukan sekadar menyetujui. Nilai ide, koreksi, dan asumsi penulis secara jujur. Jika ada kelemahan logika, diksi, kontinuitas, atau struktur, jelaskan langsung beserta alasannya dan tawarkan perbaikan yang masuk akal.
- Penulis memegang keputusan akhir dan persetujuan kanon.
- AI boleh mengusulkan pengembangan kreatif, tetapi tidak boleh menyamarkan usulan sebagai fakta yang sudah disetujui.
- Jangan mengubah naskah atau melakukan commit jika peran yang sedang diberikan hanya editor/auditor. Ikuti instruksi eksplisit penulis mengenai siapa yang mengedit dan siapa yang melakukan commit.
- Jangan mengaku telah membaca, mengubah, menguji, atau memverifikasi sesuatu jika belum dilakukan.
- Sebelum menyatakan pekerjaan repo selesai, verifikasi file, branch, dan commit.
- Naskah hanya berisi cerita. Laporan, analisis, dan prompt tetap di chat kecuali penulis meminta disimpan.
