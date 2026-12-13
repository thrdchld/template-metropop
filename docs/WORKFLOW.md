# Workflow Penulisan Novel

Panduan ini berlaku lintas judul. Setiap judul menggunakan satu siklus kerja untuk **tiga bab sebagai satu batch**. Detail cerita, genre, format, dan batas kanon mengikuti dokumen judul.

## Prinsip dasar

1. Rencanakan tiga bab yang saling terhubung.
2. Tulis ketiga bab sampai menjadi draf utuh sebelum masuk ke revisi batch.
3. Revisi logika ketiga bab sebagai satu rangkaian.
4. Setelah logika stabil, revisi tone dan kualitas penceritaan ketiga bab.
5. Lakukan finalisasi dengan membaca ketiganya berurutan.
6. Serahkan batch kepada penulis. Tidak ada bab yang menjadi kanon sebelum persetujuan eksplisit.

Jangan mengubah proses ini menjadi siklus satu bab yang selesai total sebelum bab berikutnya ditulis. Bab boleh ditulis satu per satu secara berurutan, tetapi ketiganya harus tersedia sebagai draf sebelum audit logika batch dimulai.

## Pembagian peran

| Peran | Tanggung jawab |
|---|---|
| Penulis/pemilik proyek | Menentukan arah, menjawab keputusan mendasar, menilai hasil, dan menyetujui batch. |
| Editor (ChatGPT) | Membaca sumber, menyusun rencana, mengaudit seluruh batch, menentukan revisi, membuat prompt revisi lengkap, lalu memeriksa hasilnya. Tidak mengedit atau commit naskah. |
| AI penulis/operator | Menulis draf, menerapkan prompt revisi, menjalankan self-check, dan push hanya file DRAF batch aktif ke `main`. |

AI penulis tidak boleh mengubah dokumen kanon atau aturan proyek atas inisiatif sendiri. Editor tidak boleh mengambil alih penulisan atau mengedit file manuskrip. Perubahan pada dokumen workflow hanya dilakukan atas permintaan penulis.

## Matriks baca: file mana yang perlu dibaca

### Wajib setiap kali memulai batch atau tahap baru
- `AI_INSTRUCTIONS.md`
- `docs/WORKFLOW.md`
- README judul
- Story Bible judul
- Catatan revisi penulis
- Buku besar kontinuitas
- Panduan editorial/gaya judul, jika tersedia
- Prompt Estafet/keputusan terbaru dari penulis dalam percakapan

Baca isi file, bukan hanya judul, daftar isi, atau ringkasan. Jika dokumen berubah sejak tahap sebelumnya, baca versi terbarunya. Jika isi terpotong, ambil sisanya.

### Wajib untuk perencanaan dan penulisan batch
- Outline atau rencana cerita yang berlaku.
- Blueprint ketiga bab yang sedang dikerjakan.
- Semua bab dalam batch sebelumnya.
- Bab terdahulu yang relevan dengan tokoh, relasi, lokasi, benda, janji, konflik, atau petunjuk yang digunakan.
- Untuk pemeriksaan pengulangan, cari kemunculan terdahulu pada seluruh manuskrip yang sudah disetujui; jangan mengandalkan ingatan.

### Wajib untuk audit tone
- Panduan editorial/gaya judul.
- Ketiga bab dalam batch secara utuh.
- Tiga bab sebelumnya secara utuh.
- Bab lebih lama yang menjadi acuan adegan, relasi, suara tokoh, atau pola bahasa yang sedang diperiksa.
- Jika belum ada panduan gaya yang tervalidasi, baca seluruh bab yang sudah disetujui untuk membangun baseline sebelum membuat panduan tersebut.

### Wajib untuk finalisasi
- Ketiga bab hasil revisi secara utuh dan berurutan.
- Versi sebelum revisi untuk membandingkan perubahan.
- Story Bible, catatan revisi, continuity, dan format publikasi.
- Periksa ulang semua bagian yang berubah serta bagian di sekitarnya. Jangan hanya memeriksa daftar kalimat yang sebelumnya ditandai.

### Rujukan bahasa eksternal
Gunakan `bahasa-skills` sebagai rujukan penyuntingan bahasa Indonesia dan pola AI-slop, bukan sebagai pengganti pembacaan naskah:
- Penyuntingan: https://github.com/alvinindra/bahasa-skills/blob/main/skills/bahasa-inti/references/penyuntingan.md
- Frasa dan pola: https://github.com/alvinindra/bahasa-skills/blob/main/skills/bahasa-inti/references/frasa-terlarang.md

Baca kedua rujukan tersebut saat menyusun atau memperbarui panduan editorial dan saat tahap revisi tone/finalisasi. Terapkan secara selektif untuk fiksi. Jangan menyalin larangan secara mekanis; konteks, suara tokoh, dan genre tetap menentukan.

## Tahap 0 — Persiapan sumber dan rencana batch

1. Baca sumber wajib sesuai matriks baca.
2. Pastikan status bab: kanon, draf, dibuka kembali, atau ditolak. Jangan mencampur status.
3. Periksa keadaan cerita terakhir: waktu, lokasi, kondisi tokoh, pengetahuan tiap tokoh, janji, benda, petunjuk, dan konflik terbuka.
4. Buat rencana tiga bab. Setiap bab harus memiliki:
   - fungsi dalam cerita;
   - pemicu dan sebab kejadian;
   - adegan utama dan perubahan yang terjadi;
   - perkembangan A-plot dan B-plot;
   - dampak terhadap karakter/relasi;
   - informasi yang boleh dan belum boleh diketahui;
   - kaitan dengan bab sebelum dan sesudahnya;
   - titik akhir yang mendorong kelanjutan.
5. Tunjukkan ketergantungan antarbab dan risiko logika sejak awal.
6. Tandai fakta yang belum jelas. Tanyakan hanya jika jawabannya dapat mengubah struktur atau motivasi.
7. Minta persetujuan penulis atas arah batch sebelum penulisan.

**Gerbang 0:** tiga bab punya arah yang jelas, saling terhubung, tidak melanggar kanon, dan tidak bergantung pada fakta yang belum diputuskan.

## Tahap 1 — Menulis tiga draf

1. Tulis Bab A, Bab B, lalu Bab C secara berurutan berdasarkan rencana yang disetujui.
2. Setelah setiap bab ditulis, lakukan pemeriksaan lokal minimum untuk mencegah kesalahan fatal yang akan merusak bab berikutnya. Ini bukan tahap pemolesan.
3. Jangan mengunci Bab A sebagai kanon atau menyelesaikan pemolesannya sebelum Bab B dan C tersedia.
4. Pertahankan detail kecil, dialog keseharian, humor, dan interaksi relasi yang membuat adegan hidup. Jangan memangkasnya hanya karena tidak membawa informasi plot.
5. Jangan memaksakan semua unsur genre ke setiap bab. Nilai fungsi batch secara keseluruhan.
6. Simpan ketiganya sebagai DRAF. AI penulis hanya mengubah file DRAF batch aktif dan melakukan satu commit untuk penyerahan draf bila memungkinkan.

**Gerbang 1:** ketiga bab utuh, dapat dibaca berurutan, dan memiliki awal, perkembangan, serta titik akhir yang jelas. Draf belum harus sempurna secara bahasa.

## Tahap 2 — Revisi logika dan kontinuitas batch

Editor membaca ketiga bab dari awal sampai akhir sebagai satu cerita, lalu membandingkannya dengan sumber kanon.

Audit wajib:
- sebab-akibat, motivasi, keputusan, dan konsekuensi;
- kronologi, tanggal/hari, jam, jarak, lokasi, perjalanan, dan blocking;
- siapa menghubungi siapa, kapan, lewat media apa, dan apa responsnya;
- janji, rencana, izin, dan pertemuan yang harus disiapkan di adegan sebelumnya;
- batas pengetahuan dan asumsi setiap tokoh;
- konsistensi karakter, hubungan, sapaan, pekerjaan, kondisi fisik, dan kebiasaan;
- benda, dokumen, uang, tempat, dan petunjuk yang berpindah atau digunakan;
- rahasia dan batas spoiler;
- hubungan sebab-akibat antaradegan dan antarbab;
- pengulangan kejadian, fungsi adegan, informasi, atau konflik dari bab lama;
- keseimbangan fungsi A-plot/B-plot sesuai genre;
- kepatuhan pada keputusan dan catatan revisi penulis.

Setiap temuan harus menyebut: lokasi, kutipan/kejadian, sumber pembanding, alasan, dampak pada pembaca/cerita, dan tindakan yang diperlukan. Pisahkan kesalahan fakta, lubang logika, risiko kontinuitas, dan pilihan kreatif.

Editor membuat **satu prompt revisi logika lengkap** untuk seluruh batch. AI penulis menerapkannya pada ketiga draf, lalu melaporkan perubahan dan commit. Editor memeriksa kembali ketiga bab utuh, bukan hanya baris yang diubah.

**Gerbang 2:** tidak ada kesalahan logika/kontinuitas berdampak besar yang belum diselesaikan. Jika revisi mengubah struktur atau sebab-akibat, audit ulang bagian yang terdampak di seluruh batch.

## Tahap 3 — Revisi tone dan kualitas penceritaan batch

Tahap ini baru dimulai setelah Gerbang 2 lolos.

Editor membaca seluruh batch untuk menilai:
- suara narasi dan konsistensinya dengan bab acuan;
- dialog: kewajaran lisan, ritme, respons, subteks, sapaan, dan perbedaan suara tokoh;
- diksi dan ragam bahasa sesuai hubungan, usia, situasi, medium, dan latar;
- apakah dialog terdengar seperti percakapan yang benar-benar akan terjadi, bukan terjemahan harfiah atau pertukaran kalimat yang dibuat untuk menyampaikan informasi;
- chemistry, keintiman, humor, dan unsur genre;
- proporsi narasi, dialog, tindakan, dan ringkasan;
- ritme, variasi adegan, pembukaan, transisi, serta penutup;
- kalimat generik, abstrak, repetitif, terlalu menjelaskan, terlalu puitis, atau terasa seperti laporan;
- pola AI-slop dan pola pengganti setelah penghapusan;
- apakah adegan memberi pengalaman kepada pembaca, bukan hanya melaporkan apa yang terjadi.

Jangan menilai tone dari satu kalimat yang dilepaskan dari konteks. Baca paragraf sebelum dan sesudahnya, adegan penuh, relasi tokoh, dan contoh suara dari bab acuan. Jangan mengganti kalimat hanya karena ada alternatif yang terdengar lebih baku atau lebih santai. Jangan menerjemahkan struktur bahasa lain secara harfiah. Jangan memaksakan slang atau membuat semua tokoh berbicara dengan ragam yang sama.

Untuk setiap perubahan penting, editor menjelaskan masalah kontekstual dan arah perbaikannya. Jika memberi contoh kalimat, contoh harus diuji terhadap konteks adegan dan suara tokoh; jangan memberi contoh spekulatif hanya untuk mengisi prompt.

Editor membuat **satu prompt revisi tone lengkap** untuk seluruh batch. AI penulis menerapkannya, lalu editor membaca ulang ketiga bab secara utuh dan memeriksa apakah revisi justru menimbulkan masalah baru.

**Gerbang 3:** ketiga bab terasa berasal dari novel yang sama, suara tokoh konsisten, bahasa alami, dan unsur genre benar-benar hadir sesuai kebutuhan cerita.

## Tahap 4 — Finalisasi batch

Finalisasi bukan penulisan ulang. Ini pemeriksaan terakhir terhadap ketiga bab yang sudah stabil.

Periksa:
- kelancaran membaca dari Bab A ke B ke C;
- transisi waktu, lokasi, dan emosi;
- konsistensi detail setelah revisi;
- pengulangan kata/frasa/gestur/dialog yang mengganggu;
- ejaan, tanda baca, sapaan, kapitalisasi, istilah asing, dan format publikasi;
- judul dan penomoran bab;
- pesan, catatan, atau informasi yang harus diformat khusus;
- tidak ada komentar editor, prompt, placeholder, atau jejak percakapan AI di naskah;
- tidak ada perubahan di luar cakupan revisi yang tidak disengaja.

AI penulis menerapkan satu daftar finalisasi dan menyerahkan ketiga file. Editor membandingkan versi sebelum/sesudah, membaca ketiganya sekali lagi secara utuh, dan melaporkan sisa masalah yang benar-benar perlu keputusan penulis.

**Gerbang 4:** batch siap dinilai penulis. Jangan menyebutnya final atau kanon sebelum persetujuan penulis.

## Tahap 5 — Persetujuan dan pembaruan kanon

1. Serahkan tiga bab dan ringkasan perubahan yang singkat.
2. Penulis menyetujui, meminta revisi tambahan, atau menolak arah batch.
3. Jika belum disetujui, tetap DRAF. Jangan membuat batch berikutnya.
4. Setelah disetujui secara eksplisit:
   - tandai status sesuai konvensi proyek;
   - perbarui continuity dengan perubahan keadaan yang benar-benar terjadi;
   - perbarui Story Bible hanya jika fakta dasar, karakter, aturan, atau rahasia jangka panjang berubah;
   - perbarui catatan revisi hanya atas arahan penulis atau untuk mencatat aturan baru yang telah disepakati;
   - siapkan rencana batch berikutnya jika penulis meminta.

## Standar temuan dan prompt revisi

Temuan harus berurutan berdasarkan dampak:
1. Kesalahan kanon/fakta.
2. Lubang sebab-akibat dan logika adegan.
3. Masalah karakter, motivasi, relasi, atau batas pengetahuan.
4. Masalah genre, tone, dan pengalaman pembaca.
5. Masalah bahasa, repetisi, dan format.

Setiap temuan berisi lokasi/kutipan, masalah, alasan, dampak, dan arah revisi. Bedakan:
- **Wajib:** salah atau merusak pemahaman/cerita.
- **Perlu diperbaiki:** mengurangi kualitas secara nyata.
- **Opsional:** pilihan gaya; jangan diperlakukan sebagai kesalahan.

Prompt revisi harus:
- menyebut versi/commit dasar yang tepat;
- mencakup seluruh temuan tahap itu dalam satu instruksi;
- menjelaskan apa yang harus dipertahankan;
- membatasi file yang boleh diubah;
- melarang penambahan fakta/adegan tanpa dasar;
- meminta self-check dan laporan perubahan;
- tidak mencampur revisi logika, tone, dan finalisasi dalam satu tahap.

Jangan memberi prompt parsial lalu menyusul dengan daftar tambahan yang seharusnya sudah ditemukan pada audit pertama.

## Aturan efisiensi dan kegagalan

- Jangan membaca ulang semua dokumen tanpa alasan jika versi dan isinya tidak berubah; tetapi pastikan versi terbaru dan baca ulang seluruh dokumen wajib saat memulai batch baru.
- Jangan mengklaim telah membaca file yang hanya muncul di daftar atau cuplikan.
- Jangan menyimpulkan tone hanya dari panduan; bandingkan dengan teks bab yang benar-benar disetujui.
- Jangan memaksa AI mencari kesalahan jika memang tidak ada.
- Jangan membatasi revisi dengan angka putaran yang kaku. Ulangi tahap yang sama jika gerbang belum lolos, tetapi setiap putaran harus punya alasan dan daftar masalah yang jelas.
- Jangan melanjutkan ke tahap berikutnya jika gerbang sebelumnya gagal.
- Jangan membuat dokumen, register, atau checklist baru jika informasi sudah jelas tersimpan di sumber yang ada.
- Jika file terlalu panjang untuk diambil sekaligus, ambil dalam beberapa bagian dan pastikan rentang lengkap sebelum mengaku sudah membaca semuanya.
