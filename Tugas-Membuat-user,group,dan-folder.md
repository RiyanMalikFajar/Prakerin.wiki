Pembuatan user,folder,group di Debian 10

 

Nama : Riyan Malik Fajar

Kelas : XI TKJ A 

 

·       Membuat user
-masukkan command/perintah /sbin/useradd namauser.Perintah tersebut berlaku pada debian versi 10,untuk debian versi 9 sampai kebawah tidak perlu menambahkan /sbin/.
![](https://1.bp.blogspot.com/-BXzJhq_jv0k/X6e0O5FE6AI/AAAAAAAAApQ/7mgma-R1mp82g1SPdOuJTDyo_uEipOU_ACLcBGAsYHQ/s507/ss1.png)



 

·       Membuat Group

-Masukkan command/perintah /sbin/groupadd namagroup.Perintah tersebut berlaku pada debian versi 10,untuk debian versi 9 sampai kebawah tidak perlu menambahkan /sbin/.

![](https://1.bp.blogspot.com/-0BoM2E0oAbQ/X6e0cAeH5KI/AAAAAAAAApc/zJ3ffpkhMPkfzpGKVHVgwUtci3Rh5moqQCLcBGAsYHQ/s538/ss2.png)
·       Membuat Folder/Direktori

-Masukkan command/perintah mkdir namafolder.

![](https://1.bp.blogspot.com/-aFdFZ8NgcJ0/X6e0lCKsU-I/AAAAAAAAApk/GVG108gWNsAuN_ww_lvUt6mfIDLzxQ3VgCLcBGAsYHQ/s436/ss3.png)



·       Memasukkan Folder kita sebagai home direktori

-Ketik command/perintah /sbin/usermod -a namauser -d namafolder -G namagroup.Perintah tersebut berlaku pada debian versi 10,untuk debian versi 9 sampai kebawah tidak perlu menambahkan /sbin/.
![](https://1.bp.blogspot.com/-4Q5559HnJdk/X6e0zKWrABI/AAAAAAAAApw/xGLIaXbonZIy95-KqyYIgZHqWtEV8jduQCLcBGAsYHQ/s738/ss4.png)



 

-Selanjutnya coba kita cek hasilnya dengan memasukkan command/perintah cat /etc/group.
![](https://1.bp.blogspot.com/-VLgaqqAYM2A/X6e09nfuZ1I/AAAAAAAAAp4/yXDvftdUI184S2rLtyFdeUJvQcuDtz9mgCLcBGAsYHQ/s498/ss5.png)

![](https://1.bp.blogspot.com/-TTxUdrsb9Qw/X6e0_mExwKI/AAAAAAAAAp8/XiAUR1cV9Ugn2EyNqB83s6fQpjSVzqdWQCLcBGAsYHQ/s600/ss6.png)




