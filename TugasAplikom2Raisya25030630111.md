# Pengenalan Cara Kerja EMT

## Pendahuluan dan Pengenalan Cara Kerja EMT

Selamat datang! Ini adalah pengantar pertama ke Euler Math Toolbox (disingkat EMT atau Euler). EMT adalah sistem terintegrasi yang merupakan perpaduan kernel numerik Euler dan program komputer aljabar Maxima.

- Bagian numerik, GUI, dan komunikasi dengan Maxima dikembangkan oleh R. Grothmann, seorang profesor matematika di Universitas Eichstätt, Jerman. Banyak algoritma numerik dan pustaka software open source yang digunakan di dalamnya.
- Maxima adalah program open source yang matang dan sangat kaya untuk perhitungan simbolik dan aritmatika tak terbatas. Software ini dikelola oleh sekelompok pengembang di internet.
- Beberapa program lain (LaTeX, Povray, Tiny C Compiler, Python) dapat digunakan di Euler untuk memungkinkan perhitungan yang lebih cepat maupun tampilan atau grafik yang lebih baik. Yang sedang Anda baca ini adalah berkas notebook EMT. Notebook aslinya bawaan EMT (berbahasa Inggris) dapat dibuka melalui menu File, kemudian pilih "Open Tutorials and Example", lalu pilih berkas "00 First Steps.en". Berkas notebook EMT memiliki ekstensi ".en". Melalui notebook ini Anda akan belajar menggunakan software Euler untuk menyelesaikan berbagai masalah matematika.
Panduan ini ditulis dengan Euler dalam bentuk notebook, yang berisi teks (deskriptif), baris-baris perintah, tampilan hasil perintah (numerik, ekspresi matematika, atau gambar/plot), dan gambar yang disisipkan dari berkas gambar.

Untuk menambah jendela EMT, Anda dapat menekan [F11]. EMT akan menampilkan jendela grafik di layar desktop Anda. Tekan [F11] lagi untuk kembali ke tata letak favorit Anda; tata letak disimpan untuk sesi berikutnya. Anda juga dapat menggunakan [Ctrl]+[G] untuk menyembunyikan jendela grafik, lalu beralih antara grafik dan teks dengan tombol [TAB].

Notebook ini berisi tulisan (teks) berwarna hijau, yang dapat Anda edit dengan mengklik kanan teks, atau menekan menu Edit -> Edit Comment, atau menekan [F5]. Notebook juga berisi baris perintah EMT yang ditandai dengan ">" dan berwarna merah. Anda dapat menyisipkan baris perintah baru dengan menekan tiga tombol bersamaan: [Shift]+[Ctrl]+[Enter].

### Ringkasan Pembahasan

Laporan ini membahas, secara berurutan: (1) komentar dan markup teks uraian, (2) baris perintah sebagai kalkulator, (3) satuan, (4) format tampilan nilai, (5) perintah multibaris, (6) daftar variabel, (7) panduan (help), (8) vektor dan matriks, (9) bilangan kompleks, (10) matematika simbolik dengan Maxima, (11) tampilan simbolik dengan LaTeX, dan (12) latihan soal. Setiap bagian dilengkapi uraian, contoh perintah, hasil, dan penjelasan.

## Komentar (Teks Uraian)

Komentar atau teks penjelasan dapat berisi beberapa "markup" dengan sintaks sebagai berikut.


```text
- * Judul
- ** Sub-Judul
- latex: F (x) = \int_a^x f (t) \, dt
- mathjax: \frac{x^2-1}{x-1} = x + 1
- maxima: 'integrate(x^3,x) = integrate(x^3,x) + C
- http://www.euler-math-toolbox.de
- See: http://www.google.de | Google
```


```text
- image: hati.png
- ---
```

Hasil sintaks-sintaks di atas (tanpa diawali tanda strip) adalah sebagai berikut.

## Judul

### Sub-Judul


![gambar](../Images/TugasAplikom2Raisya25030630111/img000.jpeg)


![gambar](../Images/TugasAplikom2Raisya25030630111/img001.png)


![gambar](../Images/TugasAplikom2Raisya25030630111/img002.png)

http://www.euler-math-toolbox.de

See: http://www.google.de | Google


![gambar](../Images/TugasAplikom2Raisya25030630111/img003.jpeg)

Gambar diambil dari folder images di tempat berkas notebook berada dan tidak dapat dibaca dari Web. Untuk "See:", tautan (URL) web lokal dapat digunakan.

Paragraf terdiri atas satu baris panjang di editor. Pergantian baris akan memulai baris baru. Paragraf harus dipisahkan dengan baris kosong.


```text
>// baris perintah diawali dengan >, komentar (keterangan) diawali dengan //
```

### Penjelasan

Ada empat jenis isi dalam notebook: judul (diawali *), sub-judul (diawali **), teks uraian biasa, dan baris perintah (diawali >). Rumus matematika dapat ditulis dengan markup latex:, mathjax:, atau maxima:. Markup "maxima:" menghitung ekspresi dengan Maxima lalu menampilkan hasilnya, sehingga ruas kanan pada contoh \int x^3 dx = x^4/4 + C dihasilkan otomatis oleh Maxima.

## Baris Perintah

Mari kita tunjukkan cara menggunakan EMT sebagai kalkulator yang sangat canggih.

EMT berorientasi pada baris perintah. Anda dapat menuliskan satu atau lebih perintah dalam satu baris perintah. Setiap perintah harus diakhiri dengan koma atau titik koma.

- Titik koma menyembunyikan output (hasil) dari perintah.
- Sebuah koma mencetak hasilnya.
- Setelah perintah terakhir, koma diasumsikan secara otomatis (boleh tidak ditulis). Dalam contoh berikut, kita mendefinisikan variabel r yang diberi nilai 1,25. Output dari definisi ini adalah nilai variabel. Tetapi karena tanda titik koma, nilai ini tidak ditampilkan. Pada kedua perintah di belakangnya, hasil kedua perhitungan tersebut ditampilkan.

```text
>r=1.25; pi*r^2, 2*pi*r
```


```text
4.90873852123
7.85398163397
```

Penjelasan: perintah pertama menyimpan r = 1,25 (tidak dicetak karena diakhiri titik koma). Perintah kedua menghitung luas lingkaran πr² = 4,9087 dan perintah ketiga menghitung keliling lingkaran 2πr = 7,8540.

### Latihan

- Sisipkan beberapa baris perintah baru
- Tulis perintah-perintah baru untuk melakukan suatu perhitungan yang Anda inginkan, boleh menggunakan variabel, boleh tanpa variabel.
Jawaban latihan:

(a) Panjang sisi miring segitiga siku-siku dengan sisi 12 dan 5, serta luasnya:


```text
>a=12; b=5; sqrt(a^2+b^2), a*b/2
```


```text
13
30
```

(b) Luas dan keliling lingkaran berjari-jari 7:


```text
>r=7; pi*r^2, 2*pi*r
```


```text
153.938040026
43.9822971503
```

(c) Perhitungan tanpa variabel, memeriksa prioritas operator:


```text
>2+3*4^2, (2+3)*4^2, 2^(2^3)
```


```text
50
80
```


```text
256
```

Penjelasan: pada 2+3*4^2, pangkat dikerjakan lebih dulu (4² = 16), lalu perkalian (3·16 = 48), lalu penjumlahan (2+48 = 50). Pada (2+3)*4^2 tanda kurung membuat penjumlahan dikerjakan lebih dulu sehingga 5·16 = 80.

Beberapa catatan yang harus Anda perhatikan tentang penulisan sintaks perintah EMT.

- Pastikan untuk menggunakan titik desimal, bukan koma desimal untuk bilangan!
- Gunakan * untuk perkalian dan ^ untuk eksponen (pangkat).
- Seperti biasa, * dan / bersifat lebih kuat daripada + atau -.
- ^ mengikat lebih kuat dari *, sehingga pi * r ^ 2 merupakan rumus luas lingkaran.
- Jika perlu, Anda harus menambahkan tanda kurung, seperti pada 2 ^ (2 ^ 3). Perintah r = 1.25 adalah menyimpan nilai ke variabel di EMT. Anda juga dapat menulis r := 1.25 jika mau. Anda dapat menggunakan spasi sesuka Anda.
Anda juga dapat mengakhiri baris perintah dengan komentar yang diawali dengan dua garis miring (//).


```text
>r := 1.25 // Komentar: Menggunakan  := sebagai ganti =
```


```text
1.25
```

Argumen atau input untuk fungsi ditulis di dalam tanda kurung.


```text
>sin(45°), cos(pi), log(sqrt(E))
```


```text
0.707106781187
-1
0.5
```

Seperti yang Anda lihat, fungsi trigonometri bekerja dengan radian, dan derajat dapat diubah dengan °. Jika keyboard Anda tidak memiliki karakter derajat, tekan [F7], atau gunakan fungsi deg() untuk mengonversi. Di sini log adalah logaritma natural (ln), sehingga log(√e) = ½.

EMT menyediakan banyak sekali fungsi dan operator matematika. Hampir semua fungsi matematika sudah tersedia di EMT. Daftar lengkap fungsi-fungsi matematika di EMT dapat dilihat pada berkas Referensi (klik menu Help -> Reference).

Untuk membuat rangkaian komputasi lebih mudah, Anda dapat merujuk ke hasil sebelumnya dengan "%". Cara ini sebaiknya hanya digunakan untuk merujuk hasil perhitungan dalam baris perintah yang sama.


```text
>(sqrt(5)+1)/2, %^2-%+1 // Memeriksa solusi x^2-x+1=0
```


```text
1.61803398875
2
```

Penjelasan: nilai (√5+1)/2 ≈ 1,618 adalah rasio emas, yang merupakan akar x² − x − 1 = 0. Karena itu x² − x + 1 = (x² − x − 1) + 2 = 0 + 2 = 2, sesuai hasil pada baris kedua. (Komentar pada notebook asli menulis x²−x+1=0; yang benar-benar diperiksa adalah x²−x−1=0.)

### Latihan

- Buka berkas Reference dan baca fungsi-fungsi matematika yang tersedia di EMT.
- Sisipkan beberapa baris perintah baru.
- Lakukan contoh-contoh perhitungan menggunakan fungsi-fungsi matematika di EMT. Jawaban latihan (fungsi dasar yang ada di berkas Reference):

```text
>sin(30°), cos(60°), tan(45°)
>exp(1), log(100)/log(10)
>sqrt(144), 5^3, floor(7.8), ceil(7.2)
>6!  // faktorial
```


```text
0.5
0.5
1
2.71828182846
2
12
125
7
8
720
```

Penjelasan: sin 30° = cos 60° = ½ dan tan 45° = 1. exp(1) adalah bilangan Euler e. log(100)/log(10) = 2 karena rumus perubahan basis log₁₀(100) = ln100/ln10. floor membulatkan ke bawah dan ceil ke atas. 6! = 720.

## Satuan

EMT dapat mengubah unit satuan menjadi sistem standar internasional (SI). Tambahkan satuan di belakang angka untuk konversi sederhana.


```text
>1miles  // 1 mil = 1609,344 m
```


```text
1609.344
```

Beberapa satuan yang sudah dikenal di dalam EMT adalah sebagai berikut. Semua unit diakhiri dengan tanda dolar ($), namun boleh tidak perlu ditulis dengan mengaktifkan easyunits.


```text
kilometer$:=1000;   km$:=kilometer$;   cm$:=0.01;   mm$:=0.001;
minute$:=60;   min$:=minute$;   minutes$:=minute$;
hour$:=60*minute$;   h$:=hour$;   hours$:=hour$;
day$:=24*hour$;   days$:=day$;   d$:=day$;
year$:=365.2425*day$;   years$:=year$;   y$:=year$;
inch$:=0.0254;   in$:=inch$;   feet$:=12*inch$;   foot$:=feet$;
ft$:=feet$;
yard$:=3*feet$;   yards$:=yard$;   yd$:=yard$;
mile$:=1760*yard$;   miles$:=mile$;
kg$:=1;   sec$:=1;   ha$:=10000;   Ar$:=100;
Tagwerk$:=3408;   Acre$:=4046.8564224;   pt$:=0.376mm;
```

Untuk konversi ke dan antar unit, EMT menggunakan operator khusus, yakni ->.


```text
>4km -> miles, 4inch -> " mm"
```


```text
2.48548476895
101.6 mm
```

Penjelasan: nilai satuan disimpan dalam satuan dasar SI (meter, kilogram, detik). Menulis 4km berarti 4×1000 = 4000 m; operator -> membaginya dengan nilai satuan tujuan (1609,344 m untuk mil) sehingga 4 km = 2,4855 mil. Untuk mencetak satuan di hasil, tuliskan satuan tujuan sebagai string, misalnya " mm".

### Latihan


```text
>100km -> miles
>6ft -> " cm"
>10inch -> " cm"
```


```text
62.1371192237
182.88 cm
25.4 cm
```

Penjelasan: 100 km ≈ 62,137 mil; 6 kaki = 6 × 30,48 cm = 182,88 cm; 10 inci = 10 × 2,54 cm = 25,4 cm.

## Format Tampilan Nilai

Akurasi internal untuk nilai bilangan di EMT adalah standar IEEE, sekitar 16 digit desimal. Aslinya, EMT tidak mencetak semua digit suatu bilangan. Ini untuk menghemat tempat dan agar terlihat lebih baik. Untuk menampilkan satu bilangan, operator berikut dapat digunakan.


```text
>pi
```


```text
3.14159265359
```


```text
>longest pi
```


```text
      3.141592653589793
```


```text
>long pi
```


```text
3.14159265359
```


```text
>short pi
```


```text
3.1416
```


```text
>shortest pi
```


```text
   3.1
```


```text
>fraction pi
```


```text
312689/99532
```


```text
>short 1200*1.03^10, long E, longest pi
```


```text
1612.7
```


```text
2.71828182846
      3.141592653589793
```

Format aslinya untuk menampilkan nilai menggunakan sekitar 10 digit. Format tampilan nilai dapat diatur secara global atau hanya untuk satu nilai.

Anda dapat mengganti format tampilan bilangan untuk semua perintah selanjutnya. Untuk mengembalikan ke format aslinya dapat digunakan perintah "defformat" atau "reset".


```text
>longestformat; pi, defformat; pi
```


```text
3.141592653589793
3.14159265359
```

Kernel numerik EMT bekerja dengan bilangan titik mengambang (floating point) dalam presisi ganda IEEE (berbeda dengan bagian simbolik EMT). Hasil numerik dapat ditampilkan dalam bentuk pecahan.


```text
>1/7+1/4, fraction %
```


```text
0.392857142857
11/28
```

Penjelasan: 1/7 + 1/4 = 11/28 ≈ 0,392857. Perintah fraction % mengubah hasil sebelumnya menjadi pecahan terdekat.

### Latihan


```text
>short 22/7, long 22/7, longest 22/7
>fraction 0.375
>longest sqrt(2)
```


```text
3.1429
3.14285714286
      3.142857142857143
3/8
      1.414213562373095
```

Penjelasan: ketiga format memperlihatkan banyak digit yang berbeda dari bilangan 22/7 (hampiran π). Desimal 0,375 sama dengan pecahan 3/8.

## Perintah Multibaris

Perintah multi-baris membentang di beberapa baris yang terhubung dengan "..." di setiap akhir baris, kecuali baris terakhir. Untuk menghasilkan tanda pindah baris tersebut, gunakan tombol [Ctrl]+[Enter]. Ini akan menyambung perintah ke baris berikutnya dan menambahkan "..." di akhir baris sebelumnya. Untuk menggabungkan suatu baris ke baris sebelumnya, gunakan [Ctrl]+[Backspace].

Contoh perintah multi-baris berikut dapat dijalankan setiap kali kursor berada di salah satu barisnya. Ini juga menunjukkan bahwa ... harus berada di akhir suatu baris meskipun baris tersebut memuat komentar.


```text
>a=4; b=15; c=2; // menyelesaikan a*x^2+b*x+c=0 secara manual ...
>D=sqrt(b^2/(a^2*4)-c/a); ...
>-b/(2*a) + D, ...
>-b/(2*a) - D
```


```text
-0.138444501319
-3.61155549868
```

Penjelasan: untuk ax² + bx + c = 0 akar-akarnya adalah x = −b/(2a) ± √(b²/(4a²) − c/a). Dengan a = 4, b = 15, c = 2 diperoleh dua akar real: −0,1384 dan −3,6116.

### Latihan

Selesaikan x² − 5x + 6 = 0 dengan cara yang sama:


```text
>a=1; b=-5; c=6; ...
>D=sqrt(b^2/(a^2*4)-c/a); ...
>-b/(2*a) + D, ...
>-b/(2*a) - D
```


```text
3
2
```

Pengecekan: x² − 5x + 6 = (x−2)(x−3), sehingga akarnya 2 dan 3.

## Menampilkan Daftar Variabel

Untuk menampilkan semua variabel yang sudah pernah Anda definisikan sebelumnya (dan dapat dilihat kembali nilainya), gunakan perintah "listvar".


```text
>listvar
```


```text
r                   1.25
a                   4
b                   15
c                   2
D                   1.73655549868123
```

Perintah listvar hanya menampilkan variabel buatan pengguna. Dimungkinkan untuk menampilkan variabel lain, dengan menambahkan string yang termuat di dalam nama variabel yang diinginkan.

Perlu Anda perhatikan, bahwa EMT membedakan huruf besar dan huruf kecil. Jadi variabel "d" berbeda dengan variabel "D".

Contoh berikut ini menampilkan semua unit yang diakhiri dengan "m" dengan mencari semua variabel yang berisi "m$".


```text
>listvar m$
```


```text
km$                 1000
cm$                 0.01
mm$                 0.001
nm$                 1853.24496
gram$               0.001
m$                  1
hquantum$           6.62606957e-34
atm$                101325
```

Untuk menghapus variabel tanpa harus memulai ulang EMT gunakan perintah "remvalue".


```text
>remvalue a,b,c,D
```


```text
>D
```


```text
Variable D not found!
Error in:
D ...
 ^
```

Penjelasan: setelah remvalue, variabel D tidak ada lagi sehingga pemanggilannya menghasilkan pesan kesalahan "Variable D not found!".

## Menampilkan Panduan

Untuk mendapatkan panduan tentang penggunaan perintah atau fungsi di EMT, buka jendela panduan dengan menekan [F1] dan cari fungsinya. Anda juga dapat mengklik dua kali pada fungsi yang tertulis di baris perintah atau di teks untuk membuka jendela panduan.

Coba klik dua kali pada perintah "intrandom" berikut ini!


```text
>intrandom(10,6)
```


```text
[4,  2,  6,  2,  4,  2,  3,  2,  2,  6]
```

Di jendela panduan, Anda dapat mengklik kata apa saja untuk menemukan referensi atau fungsi. Misalnya, coba klik kata "random" di jendela panduan. Anda akan menemukan penjelasan fungsi "random", untuk menghasilkan bilangan acak berdistribusi uniform antara 0,0 dan 1,0. Dari panduan untuk "random" Anda dapat menampilkan panduan untuk fungsi "normal", dan seterusnya.


```text
>random(10)
```


```text
[0.270906,  0.704419,  0.217693,  0.445363,  0.308411,  0.914541,
0.193585,
0.463387,  0.095153,  0.595017]
```


```text
>normal(10)
```


```text
[-0.495418,  1.6463,  -0.390056,  -1.98151,  3.44132,  0.308178,  -
0.733427,
-0.526167,  1.10018,  0.108453]
```

Penjelasan: intrandom(10,6) menghasilkan 10 bilangan bulat acak dari 1 sampai 6 (seperti 10 kali melempar dadu); random(10) menghasilkan 10 bilangan acak uniform di antara 0 dan 1; normal(10) menghasilkan 10 bilangan acak berdistribusi normal baku. Karena acak, hasil di komputer Anda akan berbeda dari tampilan di atas.

## Matriks dan Vektor

EMT merupakan suatu aplikasi matematika yang mengerti "bahasa matriks". Artinya, EMT menggunakan vektor dan matriks untuk perhitungan-perhitungan tingkat lanjut. Suatu vektor atau matriks dapat didefinisikan dengan tanda kurung siku. Elemen-elemennya dituliskan di dalam tanda kurung siku, antar elemen dalam satu baris dipisahkan oleh koma (,), antar baris dipisahkan oleh titik koma (;).

Vektor dan matriks dapat diberi nama seperti variabel biasa.


```text
>v=[4,5,6,3,2,1]
```


```text
[4,  5,  6,  3,  2,  1]
```


```text
>A=[1,2,3;4,5,6;7,8,9]
```


```text
            1             2             3
            4             5             6
            7             8             9
```

Karena EMT mengerti bahasa matriks, EMT memiliki kemampuan yang sangat canggih untuk melakukan perhitungan matematis untuk masalah-masalah aljabar linier, statistika, dan optimisasi.

Vektor juga dapat didefinisikan dengan menggunakan rentang nilai dengan interval tertentu menggunakan tanda titik dua (:), seperti contoh berikut ini.


```text
>c=1:5
```


```text
[1,  2,  3,  4,  5]
```


```text
>w=0:0.1:1
```


```text
[0,  0.1,  0.2,  0.3,  0.4,  0.5,  0.6,  0.7,  0.8,  0.9,  1]
```


```text
>mean(w^2)
```


```text
0.35
```

Penjelasan: w=0:0.1:1 adalah barisan 0; 0,1; ...; 1. Operasi w^2 mengkuadratkan setiap elemen, lalu mean menghitung rata-ratanya: (0² + 0,1² + ... + 1²)/11 = 0,35.

### Latihan


```text
>v=[1,2,3]; v^2, sum(v), mean(v)
>B=[2,1;1,3]
>det(B)
>B.B       // perkalian matriks
>B*B       // perkalian elemen demi elemen
>inv(B)
```


```text
[1,  4,  9]
6
2
            2             1
            1             3
5
            5             5
            5            10
            4             1
            1             9
          0.6          -0.2
         -0.2           0.4
```

Penjelasan: v^2 mengkuadratkan tiap elemen vektor. det(B) = 2·3 − 1·1 = 5. Tanda titik (B.B) adalah perkalian matriks, sedangkan * pada matriks adalah perkalian elemen demi elemen. inv(B) adalah invers matriks, dengan elemen 1/5·[3,−1;−1,2].

## Bilangan Kompleks

EMT juga dapat menggunakan bilangan kompleks. Tersedia banyak fungsi untuk bilangan kompleks di EMT. Bilangan imaginer


![gambar](../Images/TugasAplikom2Raisya25030630111/img004.png)

dituliskan dengan huruf I (huruf besar I), namun akan ditampilkan dengan huruf i (i kecil).

re(x) : bagian riil pada bilangan kompleks x.

im(x) : bagian imaginer pada bilangan kompleks x.

complex(x) : mengubah bilangan riil x menjadi bilangan kompleks.

conj(x) : konjugat untuk bilangan kompleks x.

arg(x) : argumen (sudut dalam radian) bilangan kompleks x.

real(x) : mengubah x menjadi bilangan riil.

Apabila bagian imaginer x terlalu besar, hasilnya akan menampilkan pesan kesalahan.


```text
>sqrt(-1) // Error!
>sqrt(complex(-1))
```


```text
>z=2+3*I, re(z), im(z), conj(z), arg(z), deg(arg(z)), deg(arctan(3/2))
```


```text
2+3i
2
3
2-3i
0.982793723247
56.309932474
56.309932474
```


```text
>deg(arg(I)) // 90°
```


```text
90
```


```text
>sqrt(-1)
```


```text
Floating point error!
Error in sqrt
Error in:
sqrt(-1) ...
        ^
```


```text
>sqrt(complex(-1))
```


```text
0+1i
```

EMT selalu menganggap semua hasil perhitungan berupa bilangan riil dan tidak akan secara otomatis mengubah ke bilangan kompleks.

Jadi akar kuadrat −1 akan menghasilkan kesalahan, tetapi akar kuadrat kompleks didefinisikan untuk bidang koordinat dengan cara seperti biasa. Untuk mengubah bilangan riil menjadi kompleks, Anda dapat menambahkan 0i atau menggunakan fungsi "complex".


```text
>complex(-1), sqrt(%)
```


```text
-1+0i
0+1i
```

Penjelasan: untuk z = 2 + 3i, bagian riil 2, bagian imaginer 3, konjugat 2 − 3i, dan argumen arctan(3/2) = 0,9828 rad = 56,31°. Bilangan i berada pada sumbu imaginer sehingga argumennya 90°.

### Latihan


```text
>z=3+4*I; abs(z), conj(z), arg(z), deg(arg(z))
>(1+2*I)*(3-I)
>z^2
```


```text
5
3-4i
0.927295218002
53.130102354
5+5i
-7+24i
```

Penjelasan: |3+4i| = √(9+16) = 5. (1+2i)(3−i) = 3 − i + 6i − 2i² = 5 + 5i. (3+4i)² = 9 + 24i + 16i² = −7 + 24i.

## Matematika Simbolik

EMT dapat melakukan perhitungan matematika simbolis (eksak) dengan bantuan software Maxima. Software Maxima otomatis sudah terpasang di komputer Anda ketika Anda memasang EMT. Meskipun demikian, Anda dapat juga memasang software Maxima tersendiri (yang terpisah dengan instalasi Maxima di EMT).

Pengguna Maxima yang sudah mahir harus memperhatikan bahwa terdapat sedikit perbedaan dalam sintaks antara sintaks asli Maxima dan sintaks ekspresi simbolik di EMT.

Untuk melakukan perhitungan matematika simbolis di EMT, awali perintah Maxima dengan tanda "&". Setiap ekspresi yang dimulai dengan "&" adalah ekspresi simbolis dan dikerjakan oleh Maxima.


```text
>&(a+b)^2
```


```text
                                           2
                                    (b + a)
```


```text
>&expand((a+b)^2), &factor(x^2+5*x+6)
```


```text
                                  2            2
                                 b  + 2 a b + a
```


```text
                                 (x + 2) (x + 3)
```


```text
>&solve(a*x^2+b*x+c,x) // rumus abc
```


```text
                          2                          2
                 (- sqrt(b  - 4 a c)) - b      sqrt(b  - 4 a c) - b
            [x = ------------------------, x = --------------------]
                           2 a                         2 a
```


```text
>&(a^2-b^2)/(a+b), &ratsimp(%) // ratsimp menyederhanakan bentuk pecahan
```


```text
                                      2    2
                                     a  - b
                                     -------
                                      b + a
```


```text
                                      a - b
```


```text
>10! // nilai faktorial (modus EMT)
```


```text
3628800
```


```text
>&10! //nilai faktorial (simbolik dengan Maxima)
```


```text
                                     3628800
```

Untuk menggunakan perintah Maxima secara langsung (seperti perintah pada layar Maxima) awali perintahnya dengan tanda "::" pada baris perintah EMT. Sintaks Maxima disesuaikan dengan sintaks EMT (disebut "modus kompatibilitas").


```text
>factor(1000) // mencari semua faktor 1000 (EMT)
```


```text
[2,  2,  2,  5,  5,  5]
```


```text
>:: factor(1000) // faktorisasi prima 1000 (dengan Maxima)
```


```text
                                       3  3
```


```text
                                      2  5
```


```text
>:: factor(20!)
```


```text
                             18  8  4  2
                            2   3  5  7  11 13 17 19
```

Jika Anda sudah mahir menggunakan Maxima, Anda dapat menggunakan sintaks asli perintah Maxima dengan menggunakan tanda ":::" untuk mengawali setiap perintah Maxima di EMT. Perhatikan, harus ada spasi antara ":::" dan perintahnya.


```text
>::: binomial(5,2); // nilai C(5,2)
```


```text
                                       10
```


```text
>::: binomial(m,4); // C(m,4)=m!/(4!(m-4)!)
```


```text
                            (m - 3) (m - 2) (m - 1) m
                            -------------------------
                                       24
```


```text
>::: trigexpand(cos(x+y)); // rumus cos(x+y)=cos(x) cos(y)-sin(x)sin(y)
```


```text
                          cos(x) cos(y) - sin(x) sin(y)
```


```text
>::: trigexpand(sin(x+y));
```


```text
                          cos(x) sin(y) + sin(x) cos(y)
```


```text
>::: trigsimp(((1-sin(x)^2)*cos(x))/cos(x)^2+tan(x)*sec(x)^2)
//menyederhanakan
fungsi trigonometri
```


```text
                                            4
                                sin(x) + cos (x)
                                ----------------
                                       3
                                    cos (x)
```

Untuk menyimpan ekspresi simbolik ke dalam suatu variabel digunakan tanda "&=".


```text
>p1 &= (x^3+1)/(x+1)
```


```text
                                      3
                                     x  + 1
                                     ------
                                     x + 1
```


```text
>&ratsimp(p1)
```


```text
                                    2
```


```text
                                   x  - x + 1
```

Untuk mensubstitusikan suatu nilai ke dalam variabel dapat digunakan perintah "with".


```text
>&p1 with x=3 // (3^3+1)/(3+1)
```


```text
                                        7
```


```text
>&p1 with x=a+b, &ratsimp(%) //substitusi dengan variabel baru
```


```text
                                         3
                                  (b + a)  + 1
                                  ------------
                                   b + a + 1
```


```text
                           2                  2
                          b  + (2 a - 1) b + a  - a + 1
```


```text
>&diff(p1,x) //turunan p1 terhadap x
```


```text
                                   2      3
                                3 x      x  + 1
                                ----- - --------
                                x + 1          2
                                        (x + 1)
```


```text
>&integrate(p1,x) // integral p1 terhadap x
```


```text
                                   3      2
                                2 x  - 3 x  + 6 x
                                -----------------
                                        6
```

### Penjelasan

Awalan & mengirim ekspresi ke Maxima sehingga hasilnya eksak (bukan hampiran desimal): (a+b)² diperluas menjadi b² + 2ab + a², x² + 5x + 6 difaktorkan menjadi (x+2)(x+3), dan rumus abc diperoleh untuk persamaan kuadrat umum. Operator "&=" menyimpan ekspresi simbolik sehingga dapat dipakai lagi, misalnya p1 = (x³+1)/(x+1) yang disederhanakan menjadi x² − x + 1 karena x³ + 1 = (x+1)(x² − x + 1). Substitusi x = 3 menghasilkan (27+1)/4 = 7, sesuai x² − x + 1 = 9 − 3 + 1 = 7. Hasil integral p1 adalah (2x³ − 3x² + 6x)/6 = x³/3 − x²/2 + x.

### Latihan


```text
>&expand((x+3)^3)
>&factor(x^2-9)
>&solve(2*x^2-7*x+3=0,x)
>&diff(x^3-2*x^2+x,x)
>&integrate(3*x^2-4*x+1,x)
>&ratsimp((x^2-4)/(x-2))
```


```text
                                  3      2
                                 x  + 9 x  + 27 x + 27
```


```text
                                    (x - 3) (x + 3)
```


```text
                                    1
                              [x = -, x = 3]
                                    2
```


```text
                                  2
                               3 x  - 4 x + 1
```


```text
                                  3      2
                                 x  - 2 x  + x
```


```text
                                     x + 2
```

Penjelasan: (x+3)³ = x³ + 9x² + 27x + 27; x² − 9 = (x−3)(x+3) (selisih dua kuadrat). Persamaan 2x² − 7x + 3 = 0 mempunyai diskriminan 49 − 24 = 25 sehingga x = (7 ± 5)/4, yaitu x = 3 atau x = 1/2. Turunan x³ − 2x² + x adalah 3x² − 4x + 1, dan integral dari 3x² − 4x + 1 mengembalikan x³ − 2x² + x (tanpa konstanta). Terakhir, (x² − 4)/(x − 2) = x + 2 untuk x ≠ 2.

## Tampilan Matematika Simbolik dengan LaTeX

Anda dapat menampilkan hasil perhitungan simbolik secara lebih bagus menggunakan LaTeX. Untuk melakukan hal ini, tambahkan tanda dolar ($) di depan tanda & pada setiap perintah Maxima. Perhatikan, hal ini hanya dapat menghasilkan tampilan yang diinginkan apabila komputer Anda sudah terpasang software LaTeX.


```text
>$&(a+b)^2
```


![gambar](../Images/TugasAplikom2Raisya25030630111/img005.png)


```text
>$&expand((a+b)^2), $&factor(x^2+5*x+6)
```


![gambar](../Images/TugasAplikom2Raisya25030630111/img006.png)


![gambar](../Images/TugasAplikom2Raisya25030630111/img007.png)


```text
>$&solve(a*x^2+b*x+c,x) // rumus abc
```


![gambar](../Images/TugasAplikom2Raisya25030630111/img008.jpeg)


```text
>$&(a^2-b^2)/(a+b), $&ratsimp(%)
```


![gambar](../Images/TugasAplikom2Raisya25030630111/img009.png)


![gambar](../Images/TugasAplikom2Raisya25030630111/img010.png)

Penjelasan: hasil yang sama dengan bagian sebelumnya kini ditampilkan sebagai rumus matematika (pecahan, akar, dan pangkat) sehingga lebih mudah dibaca.

### Latihan


```text
>$&solve(x^2-5*x+6=0,x)
```


![gambar](../Images/TugasAplikom2Raisya25030630111/img011.png)

Penjelasan: hasilnya dua akar x = 2 dan x = 3 yang sama dengan hasil perhitungan manual pada bagian Perintah Multibaris.

## Selamat Belajar dan Berlatih

Baik, itulah sekilas pengantar penggunaan software EMT. Masih banyak kemampuan EMT yang akan Anda pelajari dan praktikkan. Sebagai latihan untuk memperlancar penggunaan perintah-perintah EMT yang sudah dijelaskan di atas, berikut adalah beberapa soal matematika dari buku Matematika dan penyelesaiannya menggunakan EMT.

### Soal 1. Luas dan keliling lingkaran

Sebuah lingkaran berjari-jari 7 cm. Tentukan luas dan kelilingnya.


```text
>r=7; luas=pi*r^2, keliling=2*pi*r
```


```text
153.938040026
43.9822971503
```

Jadi luas lingkaran ≈ 153,94 cm² dan kelilingnya ≈ 43,98 cm. Dengan π ≈ 22/7, keliling = 44 cm dan luas = 154 cm².

### Soal 2. Persamaan kuadrat

Tentukan akar-akar persamaan 2x² − 7x + 3 = 0.


```text
>&solve(2*x^2-7*x+3=0,x)
>a=2; b=-7; c=3; D=b^2-4*a*c; (-b+sqrt(D))/(2*a), (-b-sqrt(D))/(2*a)
```


```text
                              1
                        [x = -, x = 3]
                              2
```


```text
3
0.5
```

Diskriminan D = 49 − 24 = 25 > 0, sehingga terdapat dua akar real berbeda: x = 3 dan x = 1/2. Perhitungan simbolik dan numerik memberi hasil yang sama.

### Soal 3. Faktorisasi dan faktorial

Faktorkan 360 menjadi faktor-faktor prima, lalu hitung 10!.


```text
>factor(360)
>:: factor(360)
>10!
```


```text
[2,  2,  2,  3,  3,  5]
```


```text
                                       3  2
                                      2  3  5
```


```text
3628800
```

360 = 2³ × 3² × 5 dan 10! = 3.628.800.

### Soal 4. Turunan dan integral

Tentukan turunan f(x) = x³ − 2x² + x, kemudian integralkan hasil turunannya.


```text
>f &= x^3-2*x^2+x;
>&diff(f,x)
>&integrate(%,x)
```


```text
                                  2
                               3 x  - 4 x + 1
```


```text
                                  3      2
                                 x  - 2 x  + x
```

Turunan f adalah 3x² − 4x + 1, dan integralnya kembali ke f(x) (hingga konstanta), sesuai teorema dasar kalkulus.

### Soal 5. Bilangan kompleks

Hitung (1 + 2i)(3 − i) dan modulus 3 + 4i.


```text
>(1+2*I)*(3-I), abs(3+4*I)
```


```text
5+5i
5
```

(1+2i)(3−i) = 3 − i + 6i − 2i² = 5 + 5i, dan |3+4i| = √(3²+4²) = 5.

### Soal 6. Kombinasi dan trigonometri

Hitung banyaknya cara memilih 3 orang dari 8 orang, yaitu C(8,3), dan jabarkan cos(x+y).


```text
>::: binomial(8,3)
>::: trigexpand(cos(x+y))
```


```text
                                       56
```


```text
                          cos(x) cos(y) - sin(x) sin(y)
```

C(8,3) = 8!/(3!·5!) = 56, dan cos(x+y) = cos x cos y − sin x sin y.

## Rangkuman Perintah

- r=1.25; : menyimpan nilai ke variabel; titik koma menyembunyikan hasil.
- pi*r^2 , 2*pi*r : perhitungan numerik; ^ untuk pangkat, * untuk kali.
- 4km -> miles : konversi satuan.
- short, long, longest, fraction, defformat : format tampilan nilai.
- ... di akhir baris : perintah multibaris.
- listvar, remvalue : menampilkan dan menghapus variabel.
- v=[...], A=[...;...], a:b:c : vektor, matriks, dan rentang.
- I, re, im, conj, arg, complex : bilangan kompleks.
- &ekspresi, &=, :: , ::: : perhitungan simbolik dengan Maxima.
- $& : menampilkan hasil simbolik dengan LaTeX. Catatan: hasil pada bagian "Latihan untuk Anda" dan "Selamat Belajar dan Berlatih!" dihitung dan diperiksa secara terpisah dengan Python; tampilan format hasil dapat sedikit berbeda ketika dijalankan langsung di EMT.