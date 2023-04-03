Apa itu serangan brute force SSH?
SSH brute force cracking mengacu pada penyerang yang mencoba masuk ke server (menargetkan seluruh mesin jaringan) melalui kamus kata sandi atau kombinasi kata sandi acak. Serangan semacam ini umumnya tidak memiliki target serangan yang jelas, dan sebagian besar langsung memindai seluruh domain siaran melalui perangkat lunak pemindaian. atau segmen jaringan

Bagaimana cara mendeteksi serangan brute force?
1. Lihat log login terbaru: cat /var/log/secure
2. Hitung jumlah login yang gagal baru-baru ini: cat /var/log/secure|grep 'Failed password for root'|wc -l
Pengingat keamanan risiko pada panel pagoda didasarkan pada statistik log server Anda.

Bagaimana cara mempertahankan diri dari serangan brute force?
1. Periksa dan perbaiki kerentanan sistem secara teratur
2. Ubah kata sandi SSH secara teratur, atau konfigurasikan login sertifikat
3. Ubah port SSH
4. Larang Ping
5. Jika Anda tidak perlu masuk ke SSH untuk waktu yang lama, harap tutup layanan SSH di panel
6. Instal perangkat lunak keamanan seperti cermin gantung, kunci cloud, anjing keamanan (hanya satu yang diinstal)

Melalui operasi di atas, secara efektif dapat mencegah brute force login.