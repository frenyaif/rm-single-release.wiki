Jika anda adalah pengguna yang beralih dari aplikasi lain, fitur ini sedikit banyak dapat membantu untuk memulai **RekamMedis-Single** tanpa harus mengisi data secara manual dari awal. Jadi, impor data adalah fitur untuk memasukkan data yang telah anda miliki (dari aplikasi lama) ke dalam **RekamMedis-Single**.

Meskipun terkesan sederhana, namun **RekamMedis-Single** hanya dapat melakukan impor data pasien. Data lain yang bersifat transaksional (kunjungan, anamnesis, dll) tidak dapat diimpor ke **RekamMedis-Single**.

## Masalah Pada Impor Data

Sebelum masuk ke fitur impor data yang ada di **RekamMedis-Single**, mari kita lihat satu masalah pada impor data. Sudut pandang contoh ini bisa anda bawa pada aplikasi apapun, karena masalah impor data seperti ini merupakan masalah umum.

Di sini kita ambil contoh pada data pasien. Kita asumsikan data pasien pada aplikasi lama terdiri dari "No RM" - "Nama" - "Tanggal Lahir", dan pada **RekamMedis-Single** terdiri dari "No RM" - "Nama" - "Tanggal Lahir" - "Jenis Kelamin". Maka syarat impor nantinya adalah terpenuhinya data "Jenis Kelamin" di setiap pasien pada data lama. Jika tidak, data pasien yang nantinya masuk ke **RekamMedis-Single** bisa dipastikan tidak dapat memenuhi kebutuhan yang telah **RekamMedis-Single** disediakan. Kenapa demikian? Karena impor data mempersyaratkan data yang pasti digunakan di aplikasi, sehingga pemenuhan datanya bersifat wajib, tidak bisa diabaikan.

Mari kita lihat lebih detail. Pemenuhan data "Jenis Kelamin" secara teknis mungkin terkesan sederhana, yaitu tinggal dipenuhi saja datanya. Yang jadi masalah adalah data jenis kelamin pasien tidak bisa didapat tanpa adanya kehadiran pasien secara langsung atau pengakuannya melalui telepon (jika ada nomor telepon yang bisa dihubungi). Meskipun terdapat alternatif lain, yaitu dengan memprediksinya melalui nama, namun bukan berarti prediksi dapat mewakili fakta sebenarnya seperti apa. Pemenuhan data dengan model prediksi seperti ini yang sebisa mungkin kita hindari.

Pada kenyataannya contoh di atas tidak mungkin terjadi, mengingat data jenis kelamin adalah salah satu syarat data pasien. Namun bukankah sudah cukup untuk diambil kesimpulan bahwa satu saja perbedaan dalam merepresentasikan data antara data lama dan data di **RekamMedis-Single** dapat menimbulkan masalah tersendiri yang belum tentu mudah dicari solusinya. Belum lagi jika harus merepresentasikan data transaksional yang pasti memiliki struktur data lebih kompleks.

---

## Impor Data Pada **RekamMedis-Single**

Impor data pada **RekamMedis-Single** memanfaatkan berkas Microsoft Office Excel minimal versi 2007 sebagai media representasi datanya. Contoh formatnya sudah tersedia di dalam **RekamMedis-Single** dan dapat anda gunakan sebagai acuan mengisi data pasien.

[[https://github.com/frenyaif/rm-single-release/blob/main/asset/import1.png|alt=import]]

Jika data pada berkas sudah dipenuhi, ikuti langkah berikut untuk melakukan impor data.

1. Pilih berkas.
   [[https://github.com/frenyaif/rm-single-release/blob/main/asset/import2.png|alt=import]]
2. Akan muncul statistik sederhana yang menunjukkan total data, jumlah data yang benar, dan jumlah data yang salah. Terdapat juga daftar data yang salah, dimana daftar tersebut dapat anda catat dan anda gunakan sebagai acuan perbaikan pada berkas yang dipilih.
   [[https://github.com/frenyaif/rm-single-release/blob/main/asset/import3.png|alt=import]]
3. Meskipun terdapat data yang salah, anda dapat mengabaikannya untuk diperbaiki nanti. Sehingga proses impor dapat tetap anda lakukan dengan menekan tombol Impor.

Anda dapat melakukan impor berkali-kali, terutama jika mendapati kesalahan data untuk diperbaiki dan melakukan impor lagi. Namun perlu diperhatikan, bahwa **RekamMedis-Single** tidak melakukan validasi apapun untuk menghindari "satu" data pasien tersimpan lebih dari sekali. **RekamMedis-Single** lebih mengutamakan menyediakan No RM baru jika terdapat No RM yang sama yang telah masuk terlebih dahulu. **RekamMedis-Single** selalu mengasumsikan setiap baris data pasien yang ada di berkas .xlsx adalah berbeda.

Sehingga, sebelum benar-benar akan melakukan impor data, pastikan anda telah melakukan validasi data pada berkas semaksimal mungkin.

---

[[Perawatan data|Perawatan data]]
