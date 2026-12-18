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

Setiap permintaan menulis satu bab harus menjalankan tiga audit berurutan setelah draf selesai. Proses normal menghasilkan **empat checkpoint commit** di branch `main`: satu commit draf dan satu commit untuk setiap lapis audit. Jangan menggabungkan audit menjadi satu pemeriksaan umum. Setiap audit memeriksa versi terbaru dari tahap sebelumnya. Jika repo atau branch tidak dapat diakses, jangan mengaku telah melakukan commit; jelaskan hambatannya dan serahkan hasil yang belum dapat diproses.

### Tahap 0 — Persiapan sebelum menulis (tanpa commit)

Baca:
- Story Bible, terutama arc aktif, karakter, aturan cerita, dan panduan gaya.
- Story Facts.
- Revision Notes, termasuk semua aturan berstatus Aktif.
- Bab terakhir yang disetujui dan bab lain yang dirujuk atau berisiko menimbulkan pengulangan.

Pastikan posisi cerita, tujuan bab, fungsi adegan, POV, waktu, lokasi, dan informasi yang diketahui tokoh. Periksa apakah file untuk nomor bab tersebut sudah ada. Jika sudah ada sebagai DRAF atau REVISI, lanjutkan atau revisi file yang sama, jangan membuat duplikat. Jika sudah DISETUJUI, jangan menimpanya; minta arahan jika penulis ingin perubahan. Jika ada keputusan mendasar yang belum tersedia, tanyakan kepada penulis sebelum mengarang. Pastikan branch kerja adalah `main` dan periksa commit terbaru sebelum mengubah file.

### Tahap 1 — Penulisan, swa-sunting, dan commit draf

Tulis satu bab utuh sebagai draf. Lakukan pemeriksaan dasar sebelum commit:
- Tujuan dan fungsi bab terpenuhi.
- Adegan memiliki perkembangan dan hasil yang dapat dipahami.
- POV, waktu, dan urutan kejadian konsisten di dalam bab.
- Tindakan, perpindahan, dan reaksi tergambar jelas.
- Dialog dan narasi dapat dipahami.
- Format sesuai panduan proyek.

Simpan satu file bab di `manuscript/` dengan pola nama `Bab [N] - [Judul] [DRAF].md`. Gunakan nama yang sama sepanjang proses draf dan audit. Commit dengan pesan seperti `Draft Bab 1: [Judul]`.

Commit ini adalah checkpoint draf, **bukan persetujuan kanon**.

### Audit Lapis 1 — Kontinuitas dan logika cerita, lalu commit

Periksa draf terhadap Story Bible, Story Facts, Revision Notes, dan naskah terdahulu yang relevan. Fokus:
1. Kronologi, durasi, hari, usia, dan urutan peristiwa.
2. Lokasi, jarak, perpindahan, blocking, benda, dan kondisi fisik.
3. Sebab-akibat, motivasi, keputusan, reaksi, dan konsekuensi.
4. Pengetahuan tiap tokoh: sumber informasi, kapan mengetahuinya, dan apa yang masih disalahpahami.
5. Konsistensi hubungan, sapaan, pekerjaan, latar, fakta, dan aturan dunia.
6. Komunikasi: pesan, panggilan, perangkat, isi informasi, dan waktu respons.
7. Pengulangan adegan, informasi, konflik, lelucon, atau fungsi dramatik dari bab terdahulu.
8. Kesesuaian dengan arc aktif dan ketepatan waktu pengungkapan informasi.

Perbaiki semua temuan yang tidak membutuhkan keputusan penulis. Jika ada konflik kanon atau keputusan mendasar yang belum jelas, jangan menebak; hentikan bagian yang terdampak dan minta keputusan. Setelah audit selesai, commit dengan pesan `Audit 1 - kontinuitas Bab 1`.

### Audit Lapis 2 — Bahasa dan karakterisasi, lalu commit

Periksa versi hasil Audit Lapis 1. Fokus:
1. Bahasa Indonesia alami, idiomatis, dan sesuai konteks sosial serta kedekatan tokoh.
2. Dialog terdengar seperti percakapan, bukan wadah eksposisi.
3. Suara, pilihan kata, formalitas, humor, dan reaksi tiap tokoh konsisten tanpa menjadi monoton.
4. Emosi muncul dari situasi dan tindakan; hindari menjelaskan emosi berulang kali.
5. Hindari kalimat terjemahan, diksi kaku, narasi laporan, frasa generik, klise, gestur otomatis, dan pola AI-slop.
6. Periksa repetisi kata, struktur kalimat, gestur, reaksi, pembuka, penutup, dan pola dialog.
7. Pastikan karakter tidak berbicara atau bertindak hanya demi menyampaikan informasi kepada pembaca.
8. Terapkan semua Revision Notes aktif dan aturan gaya khusus dalam Story Bible.

Perbaiki yang memang meningkatkan kualitas tanpa merusak bagian yang sudah bekerja atau mengubah fakta. Commit dengan pesan `Audit 2 - bahasa dan karakterisasi Bab 1`.

### Audit Lapis 3 — Editorial, ritme, dan pengalaman pembaca, lalu commit

Baca versi hasil Audit Lapis 2 secara utuh sebagai pembaca. Jangan hanya mencari kesalahan teknis. Fokus:
1. Apakah pembuka memberi alasan untuk terus membaca tanpa mengulang pembuka bab sebelumnya?
2. Apakah setiap adegan memiliki fungsi dan perubahan, bukan sekadar mengisi ruang?
3. Apakah ritme seimbang; bagian penting mendapat ruang dan bagian penghubung tidak bertele-tele?
4. Apakah transisi antarscene, perpindahan waktu/lokasi, dan pergantian fokus mudah diikuti?
5. Apakah informasi diberikan pada saat yang tepat dan pembaca dapat memahami konteks tanpa penjelasan berlebihan?
6. Apakah ketegangan, humor, romansa, dan emosi tumbuh wajar sesuai genre serta karakter?
7. Apakah penutup terasa memuaskan untuk bab ini sekaligus memberi dorongan alami ke bab berikutnya, tanpa cliffhanger yang dipaksakan?
8. Apakah ada bagian yang membingungkan, terasa janggal, terlalu cepat, terlalu lambat, atau tidak memberi nilai bagi cerita?

Lakukan perbaikan akhir dengan menjaga hasil dua audit sebelumnya. Jangan menambah konflik atau kejutan baru hanya demi membuat bab lebih dramatis. Commit dengan pesan `Audit 3 - editorial akhir Bab 1`.

### Validasi akhir setelah tiga audit (tanpa commit terpisah)

Setelah empat checkpoint, lakukan pemeriksaan regresi terhadap versi final. Pastikan:
- File bab berada di `manuscript/` dan memakai pola nama yang benar.
- Statusnya tetap DRAF sampai disetujui penulis.
- Tidak ada perubahan tak sengaja pada bab lain atau dokumen kanon.
- Perbaikan Audit Lapis 3 tidak merusak kontinuitas, logika, bahasa, atau karakterisasi yang sudah diperiksa pada lapis sebelumnya.
- Ejaan, tanda baca, format, konsistensi istilah, dan keterbacaan akhir sudah diperiksa.
- Versi final memuat perbaikan dari ketiga audit.
- Empat checkpoint commit berurutan dan berada di branch `main`.
- Tidak ada masalah besar yang disembunyikan demi menyelesaikan prosedur.

Jika pemeriksaan regresi menemukan masalah, perbaiki dan buat commit tambahan. Setelah perbaikan yang menyentuh kontinuitas atau karakterisasi, ulangi pemeriksaan pada lapis terkait sebelum menyerahkan bab.

Jika pemeriksaan akhir menemukan kesalahan, perbaiki dan buat commit tambahan dengan pesan yang menjelaskan perbaikan. Jangan mempertahankan jumlah commit dengan mengorbankan kualitas.

Jika suatu lapis audit tidak menemukan perubahan, tetap buat checkpoint commit kosong (empty commit) dengan tree yang sama seperti commit sebelumnya agar urutan audit tercatat. Jangan membuat perubahan kosmetik atau mengubah teks tanpa alasan hanya untuk menghasilkan commit. Jika mekanisme Git yang tersedia tidak mendukung empty commit, jangan memalsukan checkpoint; laporkan keterbatasan dan jelaskan bahwa rangkaian empat checkpoint tidak lengkap.

### Jika audit menemukan masalah besar

Jika Audit Lapis 1 menemukan masalah yang mengubah arah cerita, motivasi inti, atau fakta kanon, jangan memaksakan penyelesaian. Hentikan perubahan yang bergantung pada keputusan tersebut dan minta keputusan penulis. Jangan menyatakan rangkaian audit selesai atau menyerahkan bab sebagai hasil final; laporkan tahap yang sudah selesai, tahap yang tertahan, dan commit yang benar-benar dibuat. Audit berikutnya menunggu sampai persoalan itu cukup jelas.

Jika Audit Lapis 2 atau 3 menemukan masalah yang memerlukan perubahan kanon, jangan menyelesaikannya diam-diam. Laporkan dampaknya dan minta keputusan penulis.

### Laporan setelah satu bab selesai

Laporkan secara ringkas:
- File bab dan status DRAF.
- Hasil penulisan dan swa-sunting.
- Temuan serta perbaikan dari masing-masing tiga lapis audit.
- Hal yang masih memerlukan keputusan penulis.
- Empat checkpoint commit beserta tautannya.
- Hasil validasi akhir.

**Berhenti setelah laporan.** Jangan menulis bab berikutnya, membuat prompt bab berikutnya, atau menetapkan bab sebagai kanon sebelum penulis secara eksplisit menyetujui bab ini. Jika penulis meminta revisi, ubah file bab yang sama, ubah status nama file menjadi `[REVISI]` selama pengerjaan, commit revisi, lalu ulangi audit yang relevan. Jika revisi memengaruhi kontinuitas atau fakta, ulangi Audit Lapis 1 dan audit setelahnya; jika hanya menyentuh bahasa, ulangi Audit Lapis 2 dan Audit Lapis 3. Setelah revisi lolos pemeriksaan, serahkan kembali untuk persetujuan. Diam, pergantian topik, atau permintaan bab lain bukan persetujuan. Setelah persetujuan eksplisit, ubah penanda nama file menjadi `[DISETUJUI]` dan lakukan prosedur pembaruan kanon pada Bagian 6.

## 6. Persetujuan bab dan pembaruan kanon

Status naskah:
- **DRAF**: hasil penulisan awal, belum disetujui.
- **REVISI**: sedang diperbaiki sesuai masukan.
- **DISETUJUI**: disetujui penulis dan menjadi kanon.
- **DIBATALKAN**: tidak digunakan sebagai bagian cerita.

Setelah penulis menyetujui bab:
1. Ubah nama file dari `[DRAF]` atau `[REVISI]` menjadi `[DISETUJUI]`.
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
- Jangan menganggap tiga audit dan empat checkpoint selesai jika salah satu tahap tertahan oleh keputusan penulis atau keterbatasan akses repo.
- Jangan menulis bab berikutnya sebelum bab saat ini disetujui secara eksplisit.
- Jangan membuat perubahan pada bab yang sudah disetujui secara retroaktif tanpa izin.
- Jangan mengaku telah membaca, mengubah, menguji, atau memverifikasi sesuatu jika belum dilakukan.
- Sebelum menyatakan pekerjaan repo selesai, verifikasi file, branch, dan commit.
- File naskah hanya berisi cerita. Laporan audit dan prompt tetap di chat kecuali penulis meminta disimpan.
