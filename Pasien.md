Satu-satunya data dasar yang ada di **RekamMedis-Single** adalah data pasien. Dengan data pasien, sistem informasi di **RekamMedis-Single** sudah dapat diimplementasikan.

Umumnya, pemanfaatan data pasien berkaitan langsung dengan kunjungannya. Saat ada calon pasien berkunjung, petugas menanyakan nama dan domisilinya. Jika ditemukan beberapa nama, selanjutnya petugas melakukan konfirmasi detail datanya untuk memastikan mana yang benar-benar milik calon pasien. Dan jika sudah ditentukan mana yang benar, selanjutnya data pasien tersebut dipilih untuk dikunjungkan.

Namun bagaimana jika tidak ada data pasien yang sesuai dengan calon pasien? Itu artinya pasien belum terdaftar dan petugas dapat melakukan penambahan data pasien baru.

---

Alur umum yang biasa dilakukan saat pasien berkunjung ke fasilitas kesehatan, dari dokter prakter mandiri hingga rumah sakit, kurang lebih seperti contoh di atas. Itulah sebabnya pemanfaatan data pasien umumnya memang terjadi saat ada kunjungan.

Di RekamMedis-Single, operasional pendaftaran pasien kurang lebih sama seperti pada umumnya.

## Menambah pasien

Penambahan pasien dapat dilakukan di halaman utama dan halaman pencarian.

[[https://github.com/frenyaif/rm-single-release/blob/main/asset/index1.png|alt=pasien]]

[[https://github.com/frenyaif/rm-single-release/blob/main/asset/pasien1.png|alt=pasien]]

Melalui kedua akses tersebut, anda akan diarahkan ke formulir data pasien.

[[https://github.com/frenyaif/rm-single-release/blob/main/asset/pasien2.png|alt=pasien]]

1. No. RM terisi otomatis.
2. Lengkapi data pasien.
3. Jika sudah lengkap, tekan tombol "Selesai".

Setelah selesai, anda akan diarahkan ke halaman detail pasien. Halaman tersebut merupakan titik awal dimana pasien apakah akan dikunjungan, diperbarui datanya, atau untuk melihat riwayat medisnya.

## Memperbarui pasien

Selain tambah pasien baru, sangat mungkin terjadi perubahan data pasien oleh pasien itu sendiri (misalnya perubahan domisili). Agar pemanfaatan data pasien selalu tepat, sangat direkomendasikan perubahan data oleh pasien diselaraskan juga oleh penyedia layanan kesehatan. Dan **RekamMedis-Single** juga mengakomodir kebutuhan tersebut.

[[https://github.com/frenyaif/rm-single-release/blob/main/asset/pasien3.png|alt=pasien]]

[[https://github.com/frenyaif/rm-single-release/blob/main/asset/pasien4.png|alt=pasien]]

Pembaruan data pasien dapat dilakukan dengan menekan tombol ✏️. Selanjutnya pengisian hingga selesai prosesnya sama dengan saat menambah pasien.

---

[[Kunjungan|Kunjungan]]
