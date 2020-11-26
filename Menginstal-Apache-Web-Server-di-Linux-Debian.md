Apakah itu Apache? Apache adalah software web server yang gratis dan bersifat open source. Server ini telah menjadi platform bagi 46% website di seluruh dunia.

Kita langsung ke tahap penginstalan.

1.Pertama kita ping Google untuk memastikan jaringan.
![](https://1.bp.blogspot.com/-Jy3mKojtc50/X7_yeK4eXqI/AAAAAAAAAzY/G7j3royu0KM0fTyuZe7nkv6E5apMFXJpgCLcBGAsYHQ/s747/ss1.png)










2.Lalu install apache nya dengan perintah "apt install apache2 -y" dan tunggu proses instalasi nya.
![](https://1.bp.blogspot.com/-WcKqi_rInmg/X7_ywTGARXI/AAAAAAAAAzg/3sFv_a7kDccdw53Cea_GqMe-eywP-ZHYgCLcBGAsYHQ/s802/ss2.png)
![](https://1.bp.blogspot.com/-fcN3JqyW1_4/X7_y-Z2waDI/AAAAAAAAAzk/4-3gKM_0Eo0d0TZQnaWMB0p9XFsvxH4YQCLcBGAsYHQ/s795/ss3.png)





























3.Setelah itu izinkan semua koneksi (HTTP) port 80 masuk,dengan perintah

sudo iptables -A INPUT -p tcp --dport 80 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT

sudo iptables -A OUTPUT -p tcp --sport 80 -m conntrack --ctstate ESTABLISHED -j ACCEPT
![](https://1.bp.blogspot.com/-y4L7yqsQT8s/X7_zITTQ3yI/AAAAAAAAAzs/kTMkqImFzRkpAVEPdSRuj_N_WvSHZbKkwCLcBGAsYHQ/s949/ss4.png)












4.Kemudian cek status apa telah siap untuk memunculkan service yang sedang berjalan dengan perintah "systemctl status apache2"
![](https://1.bp.blogspot.com/-GZR09gyWa3w/X7_0WH7n9QI/AAAAAAAAAz8/dRvGEqD6gbopwTyesRTLkGqXgRFhfa3LwCLcBGAsYHQ/s1351/ss5.png)






5.Jika sudah akan muncul tampilan seperti ini.
![](https://1.bp.blogspot.com/-NBwHycfjK6g/X7_003reJHI/AAAAAAAAA0U/IIsLRMoegTwfaYMe1NozZ3eUiiUqv6P4wCLcBGAsYHQ/s1362/ss6.png)












6.Selanjutnya masuk ke folder apache dengan perintah "cd /etc/apache2" setelah itu tampilkan semua file dengan perintah "ls -lah".

![](https://1.bp.blogspot.com/-CZCspntoV7Q/X7_1PJWgPkI/AAAAAAAAA0c/dTrfX3VV_tQvHDz4CG38J13_svF7a5TiQCLcBGAsYHQ/s599/ss7.png)










7.Masuk ke folder sites-available dengan perintah "cd sites-available" lalu buka filenya.
![](https://1.bp.blogspot.com/-y30hr_dkGWw/X7_1lEAwJwI/AAAAAAAAA0k/0V40MZhO3bAa6yFI_ylCg-7qQVctqRBuwCLcBGAsYHQ/s509/ss8.png)








8.Lalu tampilkan konten file dari suatu perintah di dalam halaman 000-default.conf dengan perintah "less 000-default.conf".
![](https://1.bp.blogspot.com/-IYjh09uLgkA/X7_16dPBxGI/AAAAAAAAA0s/2zUlJyIscEUXcIRVNkaMzMPliWi1_pFjACLcBGAsYHQ/s750/ss9.png)
















9..Lalu tampilkan konten file dari suatu perintah di dalam halaman default-ssl.conf dengan perintah "less default-ssl.conf".
![](https://1.bp.blogspot.com/-OLBHxRDtCwk/X7_2DNMMLaI/AAAAAAAAA0w/FbaSJB0zqjIdl9V5n5z4mD0WVQG8GjpFQCLcBGAsYHQ/s608/ss10.png)
![](https://1.bp.blogspot.com/-FAKle0WuDC0/X7_2O9xi3uI/AAAAAAAAA04/9vtRlWD4HlAIVE98npWvm0XM5AlqL0tqQCLcBGAsYHQ/s790/ss11.png)




10.Selanjutnya keluar dari folder sites-available dengan perintah "cd .." lalu tampilkan seluruh filenya.Kemudian masuk kedalam folder sites-enabled dan tampilkan seluruh filenya.
![](https://1.bp.blogspot.com/-GROLQNW_SSY/X7_2et7A1EI/AAAAAAAAA1E/4xkjqQW7NSMlR7yEknhDn_zJpyJCm4R_QCLcBGAsYHQ/s794/ss12.png)


11.Selanjutnya lihat isi dalam file 000-default.conf dengan perintah "cat 000-default.conf".
![](https://1.bp.blogspot.com/-KypTq8hEcF0/X7_2n2dZkqI/AAAAAAAAA1I/iCrlpZJ6-Pkd2L6tNoIi75aOf3yFVmhswCLcBGAsYHQ/s668/ss13.png)
