LEFT, MID, RIGHT 
LEFT, MID, RIGHT termasuk rumus dalam Excel yang sering digunakan, kegunaan rumus tersebut untuk memudahkan kita memanipulasi data teks. Dalam rumus ini "spasi"  dianggap 1 karakter, jadi jika menggunakan nama anda mempunyai 15 karakter, ketika menggunakan "spasi" akan lebih dari 15 karakter. Masing- masing ketiga rumus tersebut memiliki fungsinya masing masing, diantaranya :

LEFT =  Berfungsi mengambil karakter dari suatu sel dimulai dari kiri.

MID = Berfungsi mengambil karakter dari suatu sel dimulai dari tengah.

RIGHT= Berfungsi mengambil karakter dari suatu dimulai dari kanan.


LEFT
Format rumusnya adalah =LEFT(text,[num_chars]). Keterangan pada rumusnya antara lain:
 LEFT digunakan untuk menunjukkan fungsi teks untuk mengambil karakter paling kiri.
text adalah teks langsung yang berada di dalam sel.
[num_chars] adalah jumlah karakter yang ingin digunakan.
Contoh kasus :

Disini saya akan mengambil karakter dengan jumlah yang telah ditentukan oleh tabel yang saya buat. Rumus yang saya pakai adalah =LEFT(C1,2) dan seterusnya sesuai keterangan di dalam tabel.

![](https://1.bp.blogspot.com/-DhEdHhrNVnc/YDtaDOyyj5I/AAAAAAAABOM/nawjQbH6kyAh9LNISVn6U8qm3nRgJCBIACLcBGAsYHQ/s535/ss1.png)









MID
Format rumusnya adalah =MID(text, start_num, num_chars). Keterangan pada rumusnya antara lain:
 MID digunakan untuk menunjukkan fungsi teks untuk mengambil karakter paling kiri.
start_num : Posisi karakter pertama yang ingin kita ambil. Contohnya  adalah kata Riyan terdiri dari 5 karakter dan kita akan menggunakan index ini dengan angka 2, maka hasilnya akan dimulai dari karakter "I".
text adalah teks langsung yang berada di dalam sel.
[num_chars] adalah jumlah karakter yang ingin digunakan.

Contoh kasus :

Disini saya akan mengambil karakter dengan jumlah yang telah ditentukan oleh tabel yang saya buat. Rumus yang saya pakai adalah =MID(C1;2;2) dan seterusnya sesuai keterangan di dalam tabel.

![](https://1.bp.blogspot.com/-Zj0najfxu_o/YDte8r3pIkI/AAAAAAAABOU/h_BYew0MJRc8a6q0OrYCzH2WlG3j3bmGQCLcBGAsYHQ/s681/SS2.png)








RIGHT
Format rumusnya adalah =RIGHT(text,[num_chars]). Keterangan pada rumusnya antara lain:
 RIGHT digunakan untuk menunjukkan fungsi teks untuk mengambil karakter paling kiri.
text adalah teks langsung yang berada di dalam sel.
[num_chars] adalah jumlah karakter yang ingin digunakan.
Contoh kasus :

Disini saya akan mengambil karakter dengan jumlah yang telah ditentukan oleh tabel yang saya buat. Rumus yang saya pakai adalah =RIGHT(C1,2) dan seterusnya sesuai keterangan di dalam tabel.

![](https://1.bp.blogspot.com/-q_YoDrCtCcc/YDtjkT2GahI/AAAAAAAABOc/uVohn5r8BTA0Swn56dh8nyE8RVg-tWg6ACLcBGAsYHQ/s532/SS3.png)




