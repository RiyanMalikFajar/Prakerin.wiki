COUNTIF
 Dalam Excel kita bisa mengitung banyaknya data dengan mudah menggunakan COUNTIF, COUNTIFS, COUNTA, DAN COUNTBLANK. Dalam kesempatan kali ini saya hanya akan memberikan tutorial penghitungan data menggunakan rumus COUNTIF.

Rumus COUNTIF
=COUNTIF(Range,Criteria)

- Range adalah satu atau beberapa sel yang akan dihitung, isinya berupa angka yang akan dihitung jumlah datanya.

- Criteria adalah operasi logika, teks atau angka yang akan diuji pada range.
 
Contoh Kasus :
Disini saya akan menggunakan rumus countif dan saya menambahkan tanda ("...") karena di tabel yang saya buat mencakup simbol ekspresi logika atau matematika, teteapi jika kriterianya adalah numerik maka tidak perlu tanda ("..."). Contoh rumus yang saya akan pakai diantaranya :

=COUNTIF(B2:B8;">80") adalah untuk menghitung jumlah cell pada range B2 sampai B8 yang terdapat keterangan "Jumlah Siswa Dengan Nilai Lebih Dari 80".

=COUNTIF(B5:B8;"<80") adalah untuk menghitung jumlah cell pada range B2 sampai B8 yang terdapat keterangan "Jumlah Siswa Dengan Nilai Kurang Dari 80".

=COUNTIF(B2:B8;"80") adalah untuk menghitung jumlah cell pada range B2 sampai B8 yang terdapat keterangan "Jumlah Siswa Dengan Nilai 80".

![](https://1.bp.blogspot.com/-vtZ77xZQ_hM/YDt6B2XIcKI/AAAAAAAABOo/_4F0Gg1rlSEv6Vaa-Jza2BYIabV7H52gACLcBGAsYHQ/s1105/ss1.png)

