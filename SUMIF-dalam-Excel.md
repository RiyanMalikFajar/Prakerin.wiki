 SUMIF
 Dalam Excel kita bisa menghitung jumlah suatu nilai sesuai dengan yang akan kita tentukan menggunakan SUMIF. SUMIF berfungsi untuk menjumlahkan nilai dengan sebuah kriteria atau menjumlahkan nilai sebuah range tertentu atau yang anda tentukan.

Rumus SUMIF
=SUMIF(Range;Kriteria;[Sum_Range])

-Range
 Range data yang akan diterapkan. Di setiap rentang sel harus berbentuk angka, array, ataupun referensi yang berisikan angka, bila kosong nilai teks akan diabaikan.

-Kriteria
 Kriteria yang diterapkan dalam argumen range, berfungsi menentukkan sel mana yang ingin dijumlahkan.

-Sum_Range
 Sifatnya opsional, apabila range data yg dijumlah berbeda dengan range data di kriteria yang kita tetapkan, maka range data akan ditulis jumlahnya di bagian ini. Jika di isi maka range data ini yang dijumlahkan. Apabila dihilangkan maupun tidak kita isi, Excel sendiri yang akan menjumlahkan sel yang telah di tentukan pada argumen.

Contoh Kasus
Disini saya membuat tabel sebuah data. Rumus SUMIF yang akan saya gunakan adalah diantaranya:

1. =SUMIF(B2:B8;100) yang akan digunakan untuk menjumlahkan nilai 100 di setiap sel pada range B2 sampai B8.

2. =SUMIF(B2:B8;">100") yang akan digunakan untuk menjumlahkan nilai yang lebih dari 100 di setiap sel pada range B2 sampai B8.

3. =SUMIF(B2:B8;"<100") yang akan digunakan untuk menjumlahkan nilai yang kurang dari 100 di setiap sel pada range B2 sampai B8.

4. =SUMIF(B2:B8;B6) yang akan digunakan untuk menjumlahkan nilai yang sama seperti dalam sel B6 pada range B2 sampai B8.

5. =SUMIF(B2:B8;">"&B6) yang akan digunakan untuk menjumlahkan nilai yang lebih dari sel B6 pada range B2 sampai B8.

6. =SUMIF(B2:B8;"<100") yang akan digunakan untuk menjumlahkan nilai yang kurang dari sel B6 pada range B2 sampai B8.

![](https://1.bp.blogspot.com/-lZT8WaDiJ3U/YDuJs-hRZxI/AAAAAAAABPE/9dpRwiT3JyIO9gM97rjrO8o8AJM3jrp4gCLcBGAsYHQ/s886/ss1.png)


