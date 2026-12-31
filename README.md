# KFR Program dari Foto

Portal pribadi untuk menyusun draf program rehabilitasi medik dari foto status pasien. Isinya sama dengan [KFR Rehabilitation Management Center](https://github.com/irawanadis/kfr-rehabilitation-management-center), ditambah pembaca foto.

**Alat bantu penyusunan program.** Isi belum divalidasi oleh klinisi. Keputusan terapi tetap pada dokter penanggung jawab.

1. Ambil foto status, lalu tutup nama, nomor rekam medis, NIK, alamat, dan wajah pada foto.
2. Masukkan kunci Claude API satu kali. Kunci disimpan di peramban saja dan tidak pernah ada di repo ini.
3. Periksa hasil bacaan, lengkapi butir keselamatan, lalu buat program.

- AI hanya menyalin isi foto. Program, dosis, dan larangan disusun oleh mesin generator di portal. Pernyataan stabil, persetujuan dokter, dan izin operator tidak pernah diisi dari foto.
- Foto dikirim ke Claude hanya setelah tombol Baca foto ditekan. Portal tidak menyimpan foto. Pembacaan perlu internet dan ditagih ke akun Claude Console pemilik kunci.
- Ketepatan bacaan tulisan tangan belum diukur.
- Jangan mengunggah foto pasien atau kunci API ke repo ini, karena repo ini dapat dilihat umum.
