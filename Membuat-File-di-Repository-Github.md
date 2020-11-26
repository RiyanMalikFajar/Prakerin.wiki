Membuat File di Repository Github
1.Pertama yaitu membuat folder terlebih dahulu dengan perintah "mkdir",lalu masuk ke foldernya

![](https://1.bp.blogspot.com/-wcwKgETk3gI/X7_o4GAP3lI/AAAAAAAAAw0/yDAdOjRG548OjwFgu9sw_lQPjUZu-BI4wCLcBGAsYHQ/s493/ss1.png)


2.Selanjutnya buat file dengan perintah "touch namafile.txt".Kemudian kita tampilkan satu atau lebih data string ke internet dengan perintah "echo"
contohnya: echo "Laporan_Riyan" >> Laporan_PKL.txt
![](https://1.bp.blogspot.com/-dZUqebRcx8o/X7_p13bqNnI/AAAAAAAAAxI/rea-c_ZBnikJvtTk1Ua7kT_gVNmqBw7gQCLcBGAsYHQ/s741/ss2.png)


3.Kemudian membuat repository baru menggunakan perintah "git init ."
![](https://1.bp.blogspot.com/-1WiLFA_jG0E/X7_qSN2b7cI/AAAAAAAAAxU/pdl27t9P10cPYDo5Z2ELL6t_daX_XL8wACLcBGAsYHQ/s479/ss3.png)


4.Kita tambahkan filenya ke index dengan perintah "git add ."
![](https://1.bp.blogspot.com/-HlVlFdnxfFk/X7_qhI-UirI/AAAAAAAAAxY/8w3GXhB__QMyG1c5CwrW_GC4iPRSFuXBACLcBGAsYHQ/s556/ss4.png)


5.Selanjutnya kita konfigurasi sesuai email juga username git kita.
contohnya: git config --global user.email "riyan201003@gmail.com
                   git config --global user.name "RiyanMalikFajar"
![](https://1.bp.blogspot.com/-5liP8faWUcM/X7_q2GgjkqI/AAAAAAAAAxk/mrwQVIXBvHg2uSCiyRf7bKtiVHF9VYFMwCLcBGAsYHQ/s803/ss5.png)


6.Menghubungkan repository local ke remote server dengan perintah "git remote add origin"
contohnya: git remote add origin https://github.com/RiyanMalikFajar/Prakerin.git
![](https://1.bp.blogspot.com/-yQxSpnNTmzs/X7_ruxzXUFI/AAAAAAAAAxw/qrZ54oqNreE4sOuBsHalu5XY1zVR9U3KACLcBGAsYHQ/s803/ss6.png)


7.Untuk menampilkan repository yang sedang di konfigurasi,menggunakan perintah "git remote -v"
![](https://1.bp.blogspot.com/-a5CATq1eQKw/X7_sRu1JvkI/AAAAAAAAAx4/z0nkGKrz5icCHfD76nfIgdaLeDb1OqZMACLcBGAsYHQ/s553/ss7.png)



8.Melakukan commit pada perubahan ke head(tidak akan langsung menuju remote repository).Menggunakan perintah "git commit -m"
contohnya: git commit -m "message"
![](https://1.bp.blogspot.com/-updrRmbDN7c/X7_svnyB0vI/AAAAAAAAAyU/Mqs5mrYRCRUAFUtyckYjqQFEhs1lkxNWQCLcBGAsYHQ/s638/ss8.png)




9.Kemudian menggunakan perintah "git push",bertujuan supaya push mengirimkan perubahan ke master branch yang dari remote repository yang terhubung dengan direktori kerja milik anda.
contohnya: git push origin master
Disini anda akan diminta memasukan Username dan Password github anda
![](https://1.bp.blogspot.com/-60BFm3bVojY/X7_tlIg_5BI/AAAAAAAAAyc/A3GAkW_UICw8-hbVCXd9xmBeFRDSsnnPQCLcBGAsYHQ/s682/ss9.png)







10.Masukkan perintah "git log" untuk memunculkan daftar commit yang ada di branch.
![](https://1.bp.blogspot.com/-eEgpHz_qSQk/X7_t3SI4LPI/AAAAAAAAAyk/WeIdaVTjwRITs080mt9znmz7sLWkKVaaACLcBGAsYHQ/s634/ss10.png)





11.Selanjutnya anda cek ke github anda,jika anda menemukan file yang anda buat telah ada di branch,maka telah berhasil
Pergi ke github account pergi ke code lalu ke branch
![](https://1.bp.blogspot.com/-_IkkNTkHOuE/X7_uVLnufXI/AAAAAAAAAy8/z-pSFWRg9DkdugYJn61xGBpMIWUNI9wbgCLcBGAsYHQ/s1344/ss11.png)


