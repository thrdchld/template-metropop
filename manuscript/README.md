# Manuscript

Simpan satu file Markdown untuk setiap bab. Gunakan pola nama berikut agar status naskah terbaca konsisten oleh AI dan manusia:

- `Bab 1 - [Judul] [DRAF].md`
- `Bab 2 - [Judul] [DRAF].md`

Status yang diperbolehkan:
- `[DRAF]`: draf awal yang sedang melalui tiga lapis audit.
- `[REVISI]`: bab sedang diperbaiki setelah masukan penulis atau temuan audit.
- `[DISETUJUI]`: bab telah disetujui secara eksplisit oleh penulis dan menjadi kanon.
- `[DIBATALKAN]`: bab tidak digunakan sebagai bagian cerita dan tidak menjadi kanon.

Pertahankan satu file yang sama selama penulisan dan audit; jangan membuat salinan terpisah untuk setiap tahap. Ubah penanda status pada nama file ketika status berubah. Jangan menimpa atau mengubah bab berstatus `[DISETUJUI]` tanpa izin penulis.

File bab hanya berisi naskah cerita. Jangan masukkan prompt, laporan audit, atau catatan kerja. Laporan audit disampaikan di percakapan, kecuali penulis meminta disimpan.

Setelah bab disetujui, perbarui `STORY_FACTS.md` berdasarkan versi final. Jangan memperbarui Story Facts dari draf atau revisi yang belum disetujui.
