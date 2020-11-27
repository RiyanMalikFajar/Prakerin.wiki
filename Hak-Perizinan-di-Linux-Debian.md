Pertama saya membuat user dengan divisinya masing-masing dan 5 file laporan di setiap foldernya.

DIVISI 1
Group: Tech_lead_IT_security
Folder: Audit and Security
User: 10

DIVISI 2
Group: Pantry
Folder: Frontline
User: 2

DIVISI 1
1.Membuat user terlebih dahulu dengan perintah "useradd".

![](https://1.bp.blogspot.com/-ELV01O6TeYY/X8DOH7IRgrI/AAAAAAAAA8s/H4pqVSRnytsxMW5Ey8rOlLJj7UUJ3SF4gCLcBGAsYHQ/s526/ss1%2Baudit%2Band%2Bsecurity.png)








2.Membuat grup dengan perintah"groupadd".

![](https://1.bp.blogspot.com/-dJymQJVm-l4/X8DOVdxRduI/AAAAAAAAA8w/YaRe2N1-PUQmXPdou4yUPvZj9X_XtIYHwCLcBGAsYHQ/s613/ss2%2Baudit%2Band%2Bsecurity.png)



3.Membuat folder dengan perintah "mkdir".

![](https://1.bp.blogspot.com/-g1o9ZGjsdaI/X8DOg2o2vyI/AAAAAAAAA84/h5HUp3IjuY0Y5JNaDj_88iIOeyoOK8fBwCLcBGAsYHQ/s527/ss3%2Baudit%2Band%2Bsecurity.png)


4.Mendaftarkan semua user di satu folder dan group yg sama dengan perintah "usermod -a namauser -d namafolder -G nama group".

![](https://1.bp.blogspot.com/-szWjC5Nqcyc/X8DOqQrv2mI/AAAAAAAAA9A/ToLfG7rT_m0mQ0lNkcE30kPpLcTguUU2QCLcBGAsYHQ/s803/ss4%2Baudit%2Band%2Bsecurity.png)









5.Mengecek daftar group dengan user dengan perintah "cat /etc/group".

![](https://1.bp.blogspot.com/-wkC9s9grSCE/X8DPF8Hy-RI/AAAAAAAAA9M/R7W7eAEScygkVpVfbQFV2m7gL_SplPFwgCLcBGAsYHQ/s519/ss5%2Baudit%2Band%2Bsecurity.png)
![](https://1.bp.blogspot.com/-H90201uCCtY/X8DPT_SWiNI/AAAAAAAAA9Q/9Y5keSj_ihUt3hIAONoqyySbdhY-AHniwCLcBGAsYHQ/s746/ss6%2Baudit%2Band%2Bsecurity.png)


















6.Setelah itu masuk ke foldernya dengan perintah "cd namafolder" dan buat filenya dengan perintah "touch namafile.txt" setelah itu cek hasilnya dengan perintah "ls -lah".

![](https://1.bp.blogspot.com/-DcOAb3HvkJU/X8DPbUPwbPI/AAAAAAAAA9Y/WhO6_xUHahUi2iDXP3RpEGmFXc22_9bRgCLcBGAsYHQ/s622/ss7%2Baudit%2Band%2Bsecurity.png)
![](https://1.bp.blogspot.com/-qneduu-ZrtQ/X8DPeRLKDbI/AAAAAAAAA9c/lHnxS9I8W94-tVkpUFQshy6nSI5peZ1fQCLcBGAsYHQ/s673/ss8%2Baudit%2Band%2Bsecurity.png)
![](https://1.bp.blogspot.com/-ejFCZyjUxQA/X8DP2Fwd3PI/AAAAAAAAA9s/zJr4Z15qU24KPtnYaPEpcFE9Fa4rgbu7ACLcBGAsYHQ/s629/ss9%2Baudit%2Band%2Bsecurity.png)











7.Lalu disini saya mengubah permission file Security1.txt yang semula rw-r--r-- menjadi rwxrwxrwx dengan perintah "chmod ugo+rwx Security1.txt".Disini ugo bermaksud User Group Other dan RWX bermaksud R= read W= write X=execute yang berarti file Security1.txt bisa di baca,tulis,maupun dijalankan.

![](https://1.bp.blogspot.com/-Go2WZ_GiesM/X8DQDsLPsEI/AAAAAAAAA9w/jFELA66y9nE801mYmq6X90U_TS_3oM_PACLcBGAsYHQ/s696/ss10%2Baudit%2Band%2Bsecurity.png)






8.Disini saya mengubah hak ases user yang dapat mengakses file Security1.txt yang awalnya dari user root sekarang menjadi user riyan dengan perintah "chown riyan Security1.txt" yang berarti user riyan dapat kontrol penuh atas file Security1.txt.

![](https://1.bp.blogspot.com/-ZUd6MdncE7k/X8DQvRhNlFI/AAAAAAAAA98/VAu8eI4UzTcFN7pBWeNGq_MawVc3xGy-wCLcBGAsYHQ/s684/ss11%2Baudit%2Band%2Bsecurity.png)






9.Disini saya mengubah perizinan dari file Security2.txt yang bermula rw-r--r-- menjadi --x--x-w- dengan perintah "chomd u=x,g=,o=w yang berarti user hanya bisa menjalankan,group hanya bisa menjalankan,other hanya bisa membaca.

![](https://1.bp.blogspot.com/-yNSrZ0eOlVc/X8DRSx3Yo2I/AAAAAAAAA-I/kbvwcx3tzpoWn8sbr9ZbljFb4w3UCVCugCLcBGAsYHQ/s758/ss12%2Baudit%2Band%2Bsecurity.png)









10.Disini saya memberikan akses kepada user khalid di file Security2.txt dan juga user riyan dengan perintah "chown riyan:khalid Security2.txt.

![](https://1.bp.blogspot.com/-KpuYdMTewVk/X8DSARmPUTI/AAAAAAAAA-Q/dxiuZXNGnDomHw5WqAT5JR7kZpnEryk2QCLcBGAsYHQ/s754/ss13%2Baudit%2Band%2Bsecurity.png)
![](https://1.bp.blogspot.com/-P3LBxj4XWlg/X8DSGoldp8I/AAAAAAAAA-U/95wnU6dmgLU-Bsord3BXQ55HiVWr-RE2wCLcBGAsYHQ/s668/ss14%2Baudit%2Band%2Bsecurity.png)







11.Saya memberi hak akses kepada user amr di file Security2.txt menggantikan user Khalid dengan perintah "chown riyan:amr Security2.txt.

![](https://1.bp.blogspot.com/-U6eXFXBuFms/X8DSrlIYjqI/AAAAAAAAA-w/s2YvVlIDZGsCHtHVH5wc_VsUkcvr3oIqgCLcBGAsYHQ/s727/ss15%2Baudit%2Band%2Bsecurity.png)









12.Saya juga mengubah perizinan file Security1.txt yang semula telah saya rubah dari rwxrwxrwx saya kurangi perizinannya menjadi r-xrw-r-x dengan perintah "chmod u-w,g-x,o-w Security2.txt".

![](https://1.bp.blogspot.com/-ATMnKSGtapE/X8DStiuce5I/AAAAAAAAA-0/HGypW_ouWdsLYgaHIoX59uXw_RLsis3_ACLcBGAsYHQ/s774/ss16%2Baudit%2Band%2Bsecurity.png)














DIVISI 2
1.Membuat user terlebih dahulu dengan perintah "useradd".

![](https://1.bp.blogspot.com/-jHGBSY-aGh4/X8DTwKsyH9I/AAAAAAAAA_E/4HQ2CpFyMwEBg03xqKYhjzeljO9kwKTqwCLcBGAsYHQ/s537/ss1%2Bfrontline.png)



2..Membuat grup dengan perintah"groupadd".

![](https://1.bp.blogspot.com/-ZOdA5Yf2xcg/X8DT4UchsDI/AAAAAAAAA_I/odRyG00-Rl0_igm8Giwf9WA3n91QbPnvQCLcBGAsYHQ/s485/ss2%2Bfrontline.png)



3.Membuat folder dengan perintah "mkdir".

![](https://1.bp.blogspot.com/-__5TayKUO_k/X8DUBfiitdI/AAAAAAAAA_Q/Nd2NYAoA3CICY8ixG2EENM-LtTDp3YCOQCLcBGAsYHQ/s487/ss3%2Bfrontline.png)



4.Mendaftarkan semua user di satu folder dan group yg sama dengan perintah "usermod -a namauser -d namafolder -G nama group".

![](https://1.bp.blogspot.com/-VzM13PUVgA0/X8DUKRRwl0I/AAAAAAAAA_Y/t3JQUC8pbdI7X5GnVKgo9NwawKKm0P_BACLcBGAsYHQ/s692/ss4%2Bfrontline.png)




5..Mengecek daftar group dengan user dengan perintah "cat /etc/group".

![](https://1.bp.blogspot.com/-rxekiCd8i54/X8DUVSJxYTI/AAAAAAAAA_w/LN0pqRB6Tgoj4Fc_BAU0XSmioKORnhd9QCLcBGAsYHQ/s546/ss5%2Bfrontline.png)
![](https://1.bp.blogspot.com/-ay55_1102kk/X8DUarqt14I/AAAAAAAAA_4/LmOiPbPJP90-t9xyZJYiUlBj5RB1d7UgACLcBGAsYHQ/s757/ss6%2Bfrontline.png)

















6.Setelah itu masuk ke foldernya dengan perintah "cd namafolder" dan buat filenya dengan perintah "touch namafile.txt" setelah itu cek hasilnya dengan perintah "ls -lah".

![](https://1.bp.blogspot.com/-kHXrrOTdr18/X8DUkTIgfHI/AAAAAAAAA_8/BaTahZIt36U00h4LZguqSAH9dHpH_vfqACLcBGAsYHQ/s548/ss7%2Bfrontline.png)
![](https://1.bp.blogspot.com/-J_BoBBpG87A/X8DVdoT9XLI/AAAAAAAABAQ/Ol6WcUjQjZUzELLxwbDD_BrHTOLXBlxEgCLcBGAsYHQ/s719/ss8%2Bfrontline.png)










7.Saya mengubah perizinan file laporan_frontline2.txt yang semula rw-r--r-- menjadi rw-rw-rw- dengan perintah "chmod ugo+rw laporan_frontline2.txt".

![](https://1.bp.blogspot.com/-tXiG1ufyw44/X8DWPGYNW9I/AAAAAAAABAc/l6QHsNZDnqwoDpD9fKtCUNJBpiYCKXtWQCLcBGAsYHQ/s746/ss9%2Bfrontline.png)






8.Disini saya memberikan akses 2 user kedalam file laporan_frontline5.txt dengan perintah "chown berto:ade laporan_frontline5.txt".

![](https://1.bp.blogspot.com/-WCrSvY1qVQ4/X8DXdBpLLeI/AAAAAAAABAo/qIo_nyzs-x41ulEBmx6WJXgJoYxOYC6ogCLcBGAsYHQ/s776/ss11%2Bfrontline.png)





9.Disini saya memberi perizinan kepada laporan_frontline3.txt yang semula rw-r--r-- menjadi rwxrwxrwx dengan perintah "chmod ugo+rwx laporan_frontline3.txt.

![](https://1.bp.blogspot.com/-ILz8XTylAy4/X8DX63nt3bI/AAAAAAAABAw/SdM19Jz2cRQD59kqjlI6JbdGKWNs0dIpACLcBGAsYHQ/s769/ss%2B12%2Bfrontlne.png)





10.saya mengurangi izin di file laporan_frontlie3.txt yang semula rwxrwxrwx menjadi rw-r-xrw- dengan perintah "chmod u-x,g-w,o-x laporan_frontline3.txt".

![](https://1.bp.blogspot.com/-uwrsG7dLJyk/X8DZCJgJuRI/AAAAAAAABBQ/bzuC1OhLPWUgJUVnWWkcKuj7sGIzjzRogCLcBGAsYHQ/s781/ss13%2Bfrontline.png)







