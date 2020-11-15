CHMOD
  Apa CHMOD itu sih? CHMOD merupakan command/perintah dari linux berupa Change mode.Tujuannya untung mengubah hak ases suatu file atau folder.

Simbol hak asesnya yaitu:

R=read(4)

w=write(2)

X=execute(1)

Nilai-nilai CHMOD antara lain:

0= ---

1= --x

2= -w-

3= -wx

4= r--

5= r-x

6= rw-

7= rwx



Selanjutnya kita akan mengedit permission/perizinan dengan command/perintah CHMOD.

1.Pertama,buatlah beberapa file dalam suatu folder,karena disini saya telah membuatnya,jadi saya akan mengecek sudah terbuat foldernya atau belum dengan command/perintah ls -lah.

![](https://1.bp.blogspot.com/-gr3CHe7_LQA/X7EIhBnZG5I/AAAAAAAAAuE/QiiW5wH98XIJW9xlV1lVWTAeHqvSuB6WACLcBGAsYHQ/s814/Screenshot_1.png)



.



2.Kemudian kalian masuk ke foldernya,disini saya sudah masuk ke foldernya,lalu saya cek permissionnya yang terdapat di filenya,permissionnya masih 644 (rw-r--r--).

![](https://1.bp.blogspot.com/-sMdzcGAkJd4/X7EI_YzH1uI/AAAAAAAAAuM/niPHzCqjnD8smfQVs7LIbbwoverKvxAjACLcBGAsYHQ/s602/ss2.png)






3.Selanjutnya saya akan mengubah permissionnya,disini saya akan merubah menjadi 655,sebenarnya kalian boleh mengubahnya menjadi 667,666,657,764,dan sebagainya.Disini saya mengubahnya menjadi 655,setelah itu kalian cek apa sudah berubah permissionnya atau belum.Command/perintahnya ada di gambar dibawah anda.
![](https://1.bp.blogspot.com/-9l_pKabN2f0/X7EJhZwb5jI/AAAAAAAAAuU/1nkb6fBd9fAk5w0oyaEote0gHGZ2CRP5ACLcBGAsYHQ/s667/ss3.png)







Dan itulaj tutorial mengubah permission menggunakan CHMOD.





CHOWN
 Apa CHOWN itu sih? CHOWN merupakan command/perintah linux yang merupakan singkatan dari Change Owner.Bertujuan untuk mengubah akses kepemilikan di suatu file dari folder kepada user tertentu.
1.Pertama,buatlah beberapa file dalam suatu folder,karena disini saya telah membuatnya,jadi saya akan mengecek sudah terbuat foldernya atau belum dengan command/perintah ls -lah.

![](https://1.bp.blogspot.com/-gCvKrSVT2yU/X7ELYRbm0JI/AAAAAAAAAu0/g_YWPxaTHA8mhxQ5aPCHeNbu1O12Z-68ACLcBGAsYHQ/s814/Screenshot_1.png)







2.Lalu kalian masuk ke foldernya menggunakan command cd "namafolder"/,setelah itu kalian cek.Disitu terlihat file nya masih dimiliki user Root.

![](https://1.bp.blogspot.com/-l0fWbicHS0A/X7EMbbpGRmI/AAAAAAAAAvI/a1NPTfE2ErkNoiorjU3EKSsjdYSS4VKBwCLcBGAsYHQ/s432/ss%2Btugas%2Bchown.png)
![](https://1.bp.blogspot.com/-9O8C9eSC1bU/X7EL2RBEFEI/AAAAAAAAAu8/bH4FOcnns6UZdJYNqW9QSXKZnPKrZ4PywCLcBGAsYHQ/s604/ss1%2Btugas%2Bchown.png)









3.Selanjutnya kita akan mengubah usernya dengan command chown -R "namauser:namauser nama folder".Kemudian cek apa user sudah terganti atau belum.Dibawah ini user sudah diganti.
![](https://1.bp.blogspot.com/-tJRTU6Zvc4I/X7ENO9anxiI/AAAAAAAAAvU/2_7sPIo6CWUeiDbc5tPMR0ldCGvTVK2CgCLcBGAsYHQ/s802/ss2%2Btugas%2Bchown.png)





4.Lalu kita akan mencoba apa user lain bisa mengakses suatu file dari folder user Tegar,sebelumnya kalian harus membuat user dahulu.Kemudian kalau sudah,anda coba mengedit salah satu filenya.
![](https://1.bp.blogspot.com/-4H6y5Kzc2Zk/X7ENx2a0PfI/AAAAAAAAAvs/QMe7hh3iV_41eRy6R9gBjS3mO7JG0_D9QCLcBGAsYHQ/s527/ss3%2Btugas%2Bchown.png)




klik enter saja.

![](https://1.bp.blogspot.com/-CJkHzlhWzqE/X7EOJWgfh-I/AAAAAAAAAv0/XfaacLmcOmcjYLre-Etd61Tqz09v2siBwCLcBGAsYHQ/s760/ss4%2Btugas%2Bchown.png)





5.Selanjutnya kalian tulis apa saja dalam filenya,dan terlihat disini bahwa ada peringatan File :processor.txt is unwritable,maksudnya user ini tidak diberi akses untuk menulis di file ini

![](https://1.bp.blogspot.com/-NepsUfr0ytY/X7EORs_RZ7I/AAAAAAAAAv4/Z-nKPqf8F6sI4fXoSMz4eaaZNUWuMwF-wCLcBGAsYHQ/s801/ss5%2Btugas%2Bchown.png)















6.Bisa kita coba dengan save hasil tulisan kita.Terlihat jika kita mensavenya akan muncul peringatan "Error writting processor.txt permission denied",maksudnya izinnya ditolak.

![](https://1.bp.blogspot.com/-wX1TgXPAO3g/X7EO48nAB2I/AAAAAAAAAwE/hyL3vMcVxekRgO0WyCgIgSM2CsBtrxfpQCLcBGAsYHQ/s805/ss6%2Btugas%2Bchown.png)

![](https://1.bp.blogspot.com/-3wyEoScMYBU/X7EPASoiPzI/AAAAAAAAAwI/n4KUVMzXqTE21Tvsvl2gJuSnh8L8zpvZACLcBGAsYHQ/s801/ss7%2Btugas%2Bchwon.png)





























