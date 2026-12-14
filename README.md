# Broken Authentication in BimaTRI: Google Login Led Me into Another Customer's Account

Aminur Rochman. Dilaporkan ke Indosat Ooredoo Hutchison (Tri) pada 20 September 2026.

## Yang terjadi

Pada 20 September 2026 sekitar jam 06.30, saya mencoba fitur Login dengan Google di BimaTRI memakai akun Google saya sendiri. Setelah berhasil login, saya ternyata masuk ke akun IM3 milik orang lain yang tidak saya kenal. Di sana saya bisa melihat halaman utama, profil, kuota, dan poin BonsTri pemiliknya.

Dugaan saya, akun Google tersambung ke nomor yang dulu dipakai orang lain, dan sambungan itu tidak dibersihkan waktu nomornya dipakai ulang. Ini baru dugaan, belum dikonfirmasi Indosat.

## Yang saya lakukan

Saya tidak mengubah data, tidak membeli paket, tidak menukar poin, dan tidak transaksi apa pun. Setelah sadar itu bukan akun saya, saya langsung melapor. Selama sesinya masih jalan, saya sempat membuka akun itu beberapa kali, hanya untuk melihat apakah akunnya masih aktif dipakai. Bukti saya kirim ke Indosat, tidak saya tampilkan di sini karena berisi data orang lain.

## Kronologi

- 20 Sep: laporan pertama saya kirim ke tim audit Indosat.
- 21 Sep: dibalas, laporan sedang ditelaah.
- 24 Sep: saya tanya perkembangannya.
- 28 Sep: saya minta eskalasi ke tim IT Security/CSIRT lewat kontak di Indosat.
- 29 Sep dan 1 Okt: sesi saya logout sendiri dan akses ke akun itu tertutup. Saya kabari Indosat dan tanya apakah laporan dinyatakan valid.
- 07 Okt: 3Care membalas. Menurut mereka fitur ini berfungsi normal dan bukan kerentanan sistem. Sambungan akun Google ke nomor itu dilepas.
- 7 Okt: saya balas bahwa data di akun itu terus berubah, berarti akunnya masih dipakai pemiliknya, dan minta ditinjau ulang oleh tim keamanan.

## Apresiasi

Lewat email, Indosat mengucapkan terima kasih dan menghargai itikad baik saya. Tapi sampai laporan ini ditulis, belum ada penghargaan resmi atas laporan ini. Saya tidak mengejar hadiahnya. Hanya saja, kalau pelapor yang jujur dan tidak mengubah apa pun malah merasa tidak dianggap, lama-lama orang malas melapor, dan yang rugi akhirnya pelanggan juga.

## Catatan saya

Terima kasih Indosat sudah menindaklanjuti dan melepas akun itu. Tapi kalau masalahnya ada di cara nomor bekas dipakai ulang, melepas satu akun belum menyelesaikan apa-apa. Orang lain bisa saja mengalami hal yang sama dan tidak sadar.

Jujur, agak disayangkan laporan yang menyangkut data pelanggan ini dinilai bukan kerentanan dan selesai tanpa penghargaan resmi apa pun. Saya tidak mengejar hadiahnya. Tapi kalau pelapor yang jujur dan tidak mengubah apa pun malah merasa tidak dianggap, lama-lama orang malas melapor, dan yang rugi akhirnya pelanggan juga.

Menurut saya yang perlu dicek: apakah akun lama ikut dibersihkan saat nomor berpindah pemilik, dan apakah login lewat Google sebaiknya meminta OTP ke nomor yang aktif.

Saya menulis ini supaya masalahnya diperbaiki, bukan untuk menyerang siapa pun. Kalau ada kabar baru dari Indosat, akan saya tambahkan di sini.
