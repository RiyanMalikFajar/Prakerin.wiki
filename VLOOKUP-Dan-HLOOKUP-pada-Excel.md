VLOOKUP

VLOOKUP merupakan rumus excel, bertujuan untuk mencari data pada kolom pertama dalam sebuah tabel data, kemudian mengambil nilai dalam bentuk vertikal.

 HLOOKUP

HLOOKUP merupakan rumus excel, bertujuan  untuk mengambil suatu nilai dari tabel lain dalam bentuk horizontal.

Bentuk penulisan fungsi nya untuk VLOOKUP yaitu = VLOOKUP(lookup_value, tabel_array, col_index_num) atau bisa juga dengan yang lain yaitu =VLOOKUP(nilai kunci, letak table, nomor kolom).

Bentuk penulisan fungsi nya untuk HLOOKUP yaitu = HLOOKUP(lookup_value, tabel_array, row_index_num) atau bisa juga dengan yang lain yaitu =HLOOKUP(nilai kunci, letak table, nomor baris).

Keterangan lebih lanjut : 

Nilai kunci : adalah nilai yang menjadi acuan untuk membaca tabel referensi.

Tabel data : adalah range atau jangkauan dari tabel yang berisikan data referensi guna membantu mengisikan hasil yang di harapkan.

Nomor kolom(VLOOKUP) : adalah nomor urut kolom untuk pembacaan tabel referensi, berawal dari kolom paling kiri. Dimulai dengan index ke satu atau nomor 1, dan seterusnya.

Nomor baris(HLOOKUP) : adalah nomor urut data dalam tabel referensi yang akan dituliskan hasilnya. Dimulai dari baris paling atas pada tabel referensi tersebut dengan nomor index 1, dan seterusnya.

Tipe data : 2 jenis tipe data yang bisa digunakan, TRUE digunakan jika nilai datanya tidak pasti atau berada pada range tertentu dan tipe data FALSE untuk nilai data yang sudah pasti.

Dalam kesempatan kali ini, kita akan langsung mencoba kedua rumus tersebut, caranya sebagai berikut :

1. Kita buka dahulu Microsoft Excelnya, lalu kita buat tabel seperti dibawah ini.
![](https://1.bp.blogspot.com/-68g2ceMUBms/YDk_xpWnIWI/AAAAAAAABEQ/GqpnzSQCoPEI0EH7hHwHxaqAVf-YsqcigCLcBGAsYHQ/s1048/ss1.png)














2. Untuk menghitung gaji pokoknya, kita gunakan fungsi vlookup di sel D5 dengan rumus vlookup dibawah ini, kita copy formulanya pada sel D5 atau bisa juga di tarik sel D5 sampai ke sel D9. Tidak lupa kita tambahkan "$" untuk mengupsolutkan sel/range nya.
![](https://1.bp.blogspot.com/-7yY_taCLKd8/YDlJUiMXziI/AAAAAAAABFc/uCI1A0ZYVJwkX3kx5QTT7BQ2_NvAa9rRACLcBGAsYHQ/s738/SS2.png)
![](https://1.bp.blogspot.com/-CBYTvVGdXWY/YDlJX9HpH7I/AAAAAAAABFg/3dE56PSjBS4GxUMD27TcGnpYE1z9bdRfACLcBGAsYHQ/s794/ss3.png)



3. Untuk cara penghitungan tunjangan, kita gunakan fungsi vlookup di sel E5 dengan rumus vlookup dibawah ini, kita copy formulanya pada sel E5 atau bisa juga di tarik sel E5 sampai ke sel E9. 
![](https://1.bp.blogspot.com/-Sur0UtiRKwY/YDlKrVp5keI/AAAAAAAABFs/rYpSY6EkQfE7V18IdaobxtRkxXoXfq-XwCLcBGAsYHQ/s751/ss4.png)
![](https://1.bp.blogspot.com/-J5hYR-vPRv0/YDlKtZ2GmaI/AAAAAAAABFw/lVmhpflCLP8R-VM-PnyHvGU5eTO78TasACLcBGAsYHQ/s728/ss5.png)





4.  Bila penghitungan transportasi, kita gunakan fungsi vlookup di sel F5 dengan rumus vlookup dibawah ini, kita copy formulanya pada sel F5 atau bisa juga di tarik sel F5 sampai ke sel F9.
![](https://1.bp.blogspot.com/-TTvoH50UTDs/YDlK7egPnuI/AAAAAAAABF4/7Dh5nAPYI5smwRU5eoBFM8czzpR8Id7RgCLcBGAsYHQ/s701/SS6.png)
![](https://1.bp.blogspot.com/-WhTo5k__ArI/YDlLET-ySgI/AAAAAAAABGA/9EFuJm7k4RMfKFWAfXsXv1RdX_X5SisJwCLcBGAsYHQ/s657/ss7.png)





5. Menghitung Total gaji,  kita gunakan rumus SUM yaitu, =SUM(D5:F5) di sel G5, Setelah itu tekan enter lalu tarik sampai G9.
![](https://1.bp.blogspot.com/-07giBrM0TRw/YDlMeGBm10I/AAAAAAAABGM/CVqf61eRtjQVppE_M5NxC6iOJRMvsvi9QCLcBGAsYHQ/s729/ss8.png)
![](https://1.bp.blogspot.com/-EBOjXAbGt88/YDlMhHnReII/AAAAAAAABGQ/qHD0L2PCUN8TDNlAo4qDITM_KpcIUKv7QCLcBGAsYHQ/s762/ss9.png)




6.  Untuk menghitung pajak, kita gunakan rumus hlookup seperti dibawah ini di sel H5 kemudian  tekan enter, tarik rumusnya sampai H9.
![](https://1.bp.blogspot.com/-vuispWeH8og/YDlO-6qpx_I/AAAAAAAABGY/cGqFjvGo8lgq4CFvQ7EifXy9t1Vgyqa_gCLcBGAsYHQ/s664/ss10.png)

![](https://1.bp.blogspot.com/-QTHx2RWX68A/YDlPBo2QU4I/AAAAAAAABGc/M3m0TJy4EKQ0U_QunC1zB5O9KFXD1p3lwCLcBGAsYHQ/s673/ss11.png)




7. Menghitung gaji bersih,  kita gunakan rumus SUM yaitu =SUM(G5-H5), masukan rumus pada I5 lalu tekan enter, kemudian kalian tarik sampai I9.
![](https://1.bp.blogspot.com/-gIdTW_HFpks/YDlP-i38D9I/AAAAAAAABGo/D9ZBuV0SOTMqRxET7NRbYLFK-sw23f_eACLcBGAsYHQ/s683/SS12.png)

![](https://1.bp.blogspot.com/-9qhryG3ZBIY/YDlQApgsi_I/AAAAAAAABGs/KGDAZ6bICXgmuAM1wuZt0fjbEfm63fNHgCLcBGAsYHQ/s747/SS13.png)




8.  Menghitung total, kita gunakan rumus SUM pada sel D10 yaitu =SUM(D5:D9) kemudian  tekan enter, setelah tarik sampai sel I10,
![](https://1.bp.blogspot.com/-8YEIVYztL74/YDlSD39caYI/AAAAAAAABG0/virB7kgenEI7TAPJsiAyY3QE4cZS8-lYwCLcBGAsYHQ/s744/SS%2B14.png)

![](https://1.bp.blogspot.com/-jbbtCEcxwRQ/YDlSGJNHGzI/AAAAAAAABG4/Msx4YseeCSgwLUQTEf31qlAfdIhUyeQdgCLcBGAsYHQ/s872/SS15.png)




9. Pembuatan chart, disini saya menggunakan Mircrosoft Excel versi 2010, jadi caranya yaitu, klik insert, setelah itu anda bebas pilih chart yang anda inginkan.
![](https://1.bp.blogspot.com/-fRacxxrDw-A/YDlTcCWxL4I/AAAAAAAABHE/QTnETmoQCUIuQAxpoYOsrTB8AYtvyrkvgCLcBGAsYHQ/s662/ss16.png)
![](https://1.bp.blogspot.com/-AZ3dtXIg6U4/YDlTeTgfPEI/AAAAAAAABHI/PrvGmlf4KucU8jD2McXsR83Rm9FoF3bCACLcBGAsYHQ/s1206/ss17.png)




