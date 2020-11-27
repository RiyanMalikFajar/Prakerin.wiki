1.Pertama buka file /etc/hosts dengan perintah "nano /etc/hosts" dan masukkan IP Address server dan juga nama domain kalian lalu anda save dengan ctrl+o,enter,ctrl+x.
![](https://1.bp.blogspot.com/-FCIN65_juBw/X8C4b_0C5qI/AAAAAAAAA2A/us8oZrhX5Lcxj2E-hEjeW4iFxpztLz_8wCLcBGAsYHQ/s800/ss1.png)






2.Buat folder dengan perintah mkdir.Contohnya: "mkdir -p /var/www/namafolder.com/public_html".
![](https://1.bp.blogspot.com/-qCSCo_tShWk/X8C5OWLKmAI/AAAAAAAAA2M/izYQV-VeT3Q5d1AOYiAav46wq0-N1_LqQCLcBGAsYHQ/s763/ss4.png)


3.Mengubah hak asesnya dengan perintah "chmod -R 755 /var/www".
![](https://1.bp.blogspot.com/-uExkd-ToTuo/X8C5c-rRzHI/AAAAAAAAA2U/7EE-dTSQQY8Tlu5xdARptlanBpV-UaB7wCLcBGAsYHQ/s687/ss%2Bchmod%2B755%2Bvar%2Bwww.png)



4.Masuk ke folder yang dibuat sebelumnya dengan perintah "cd /var/www/namafolder.com/public_html",selanjutnya buat file dengan perintah "touch nama file.html".
![](https://1.bp.blogspot.com/-VN_oaQkvhoo/X8C6-wXyNdI/AAAAAAAAA3E/R7QJcGHmPmsZwzq3DltOnBZpeGWmtd0dQCLcBGAsYHQ/s695/ss%2Bcd%2Bvar%2Bwww.png)


5.Kemudian masuk kedalam filenya.
![](https://1.bp.blogspot.com/-p3zL72ehEWc/X8C79-WqMGI/AAAAAAAAA3U/AQBnvvuQ_5wIyFdlyVmAbv8db91C2xO4QCLcBGAsYHQ/s649/ss%2Bnano%2Bindex.html.2.png)


6.Menggunakan tag html untuk membuat teks dengan perintah "<h1> kalimat atau kata yang ingin kalian buat </h1>.
![](https://1.bp.blogspot.com/-Now6HUMt3I0/X8C8awEmQKI/AAAAAAAAA3c/1jCFtRkh-kcIFEEK-_O7s3Sdz9rCjNcLACLcBGAsYHQ/s799/ss%2Bnano%2Bindex.html.png)















7.Keluar dari folder dengan perintah "cd .." lalu masuk kedalam folder dengan perintah "cd namafolder".
![](https://1.bp.blogspot.com/-DkaabJEC-J4/X8C_t_8OWoI/AAAAAAAAA40/kgWnudrZ2QsMXK1Ji13xOJ4ztO3wHmT0ACLcBGAsYHQ/s538/ss%2Bcd%2B...png)





8.Buka file yang kalian buat,setelah itu Menggunakan tag html untuk membuat teks dengan perintah "<h1> kalimat atau kata yang ingin kalian buat </h1>.
![](https://1.bp.blogspot.com/-PZHkRIntUjw/X8DAb5vU6HI/AAAAAAAAA5A/YHbyPeXdQnshNYUnw3nBWjpoyP0sSHgwQCLcBGAsYHQ/s678/ss%2Bnano%2Bindex.html%2Briyanmalikfajar.png%2B.2.png.png)
![](https://1.bp.blogspot.com/-SDSvbuTE2vQ/X8DAebNS9II/AAAAAAAAA5E/SxfgkoieWoMoyf5NUtC3FJOVRzCl48zFwCLcBGAsYHQ/s801/ss%2Bnano%2Bindex.html%2Briyanmalikfajar.png)



9.Selanjutnya masuk kedalam folder dengan perintah "cd nama folder".
Contohnya: "cd /etc/apache 2" setelah itu anda cek dengan ls,kemudian masuk ke "cd sites-available" setelah itu "ls -lah".
![](https://1.bp.blogspot.com/-soN6wOiLoGI/X8C8_dju__I/AAAAAAAAA3o/c-fMh_QiWk8sYDoPuhDdfoI8qgvLt88NQCLcBGAsYHQ/s668/ss9.png)








10.Salin file 000-default.conf ke file kalian dengan perintah "cp 000-default.conf nama fie".(tambah .conf)
![](https://1.bp.blogspot.com/-dGORt2_c1Qg/X8DA8Lb1xEI/AAAAAAAAA5g/YaiAhRryso8bLBlscfudzVqxObTtzPBSwCLcBGAsYHQ/s772/ss10.png)



11.Lalu masuk ke folder sites-available lalu buka file yang telah dibuat.Kemudian isi filenya seperti gambar dibawah lalu di save dengan ctrl+0,enter,ctrl+x.
![](https://1.bp.blogspot.com/-UIBNNoFlVlQ/X8DDDBvxw9I/AAAAAAAAA6I/ziz6FNZVhuIaU-B5DZtF_xkN3DMMwJlQwCLcBGAsYHQ/s609/ss%2Bnano%2Briyanmalik.conf.png)
![](https://1.bp.blogspot.com/-mk_2bmLSVjY/X8DBbpwxNjI/AAAAAAAAA5o/DhRNflIOpcoKgu9egMG5bdjgOAmAP1MhQCLcBGAsYHQ/s801/ss11.png)








.










12.Selanjutnya copy file 1 ke file 2 dengan perintah "cp namafile(yang ingin di copy) namafile (yang di tuju).
![](https://1.bp.blogspot.com/-fd8o03DdNYI/X8DCOBPtubI/AAAAAAAAA54/62E7lA8wg3UV61GjJXF6Bpux9GkaOpihwCLcBGAsYHQ/s792/ss12.png)



13.Lalu masuk kefile yang anda telah copy sebelumnya.Kemudian isi filenya seperti gambar dibawah lalu di save dengan ctrl+0,enter,ctrl+x.
![](https://1.bp.blogspot.com/-KUiyx0eM3mc/X8DDWkERVAI/AAAAAAAAA6Q/iXdjRjtsNjkin6WiaUkDiqo-NG2EsxUkgCLcBGAsYHQ/s666/ss%2Bnano%2Briyanmalikfajar.conf.png)
![](https://1.bp.blogspot.com/-vHSZeRJ-fvM/X8DCtBx3gFI/AAAAAAAAA6A/nvnHPGUa49Q1oekwzx0S0SmglhbJ21dogCLcBGAsYHQ/s802/ss13.png)


















14.Lalu cek apakah port 80 telah berjalan atau belum dengan perintah "netstat -tlpn".
![](https://1.bp.blogspot.com/-Dd0sk0u4P50/X8DDz33SEeI/AAAAAAAAA6Y/xjM1fsGz1Jk1nOR8dgP_13noK3Bge_cRwCLcBGAsYHQ/s797/ss%2Bnetstat%2B-tlpn.png)




15.Selanjutnya aktifkan Virtual host dengan perintah "a2ensite namafile".
![](https://1.bp.blogspot.com/-bLngVeP-lsI/X8DEbGdOl4I/AAAAAAAAA6w/BFa-jj-tW4o8VcyKiYot5tVGob7InKaegCLcBGAsYHQ/s681/ss14.png)
![](https://1.bp.blogspot.com/-WKdnsf7I67g/X8DEeBfGtFI/AAAAAAAAA60/NQONys3ZDLALliUnHYvNpA0Mra2BzqFDgCLcBGAsYHQ/s687/ss14.1.png)





16.Lalu install lynx dan bila ada ospi [y/n] pilih y.
![](https://1.bp.blogspot.com/-3qA_BAjn7Fs/X8DE3V4B1NI/AAAAAAAAA7I/G13dB8KkngIOEM3Wv3tktMY1VDvoX6YugCLcBGAsYHQ/s800/ss2%2Blynx.png)











17.Lalu reload apache2nya dengan perintah "systemctl reload apache2".
![](https://1.bp.blogspot.com/-x3eweXjLApU/X8DFKHHsu8I/AAAAAAAAA7Q/QTy2c7vkV-EJQQdfwSKlgsu986qlHP8OgCLcBGAsYHQ/s646/ss15.png)


18.Selanjutnya kita tes lynx nya dengan masuk kedalam lynx kalian dan jika ingin keluar tekan "Q" kemudian "Y".
![](https://1.bp.blogspot.com/-_A0InFr1GEY/X8DFf2G5f6I/AAAAAAAAA7Y/_Vygu78Z6B8yg_nCCAhHj5gP2nIUK-EOgCLcBGAsYHQ/s689/ss16.png)
![](https://1.bp.blogspot.com/-0H6PBSpMKcc/X8DF2ulraiI/AAAAAAAAA7k/Kk6YlxDIU_cTZB5BsxkF2ogTb7OCxSW2ACLcBGAsYHQ/s802/ss%2Bv%2Bhost.png)
















19..Selanjutnya kita tes lynx nya dengan masuk kedalam lynx kalian yang lainnya dan jika ingin keluar tekan "Q" kemudian "Y".
![](https://1.bp.blogspot.com/-S-2SzjI7NWg/X8DGGqUtGsI/AAAAAAAAA8A/3x74Yo-9ohcYDkd0yyKMOFvW31O-1KS7QCLcBGAsYHQ/s629/ss17.png)
![](https://1.bp.blogspot.com/-kKzaEEumSR8/X8DGSXMT7SI/AAAAAAAAA8I/Gzp_gELXMOYhAujhGU6BGuw-4BevirnzACLcBGAsYHQ/s800/ss%2Bv%2Bhost%2B2.png)









