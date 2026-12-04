# Perhitungan Aljabar dengan EMT

## EMT untuk Perhitungan Aljabar

Uraian materi (teori). Aljabar mempelajari simbol dan aturan untuk memanipulasi simbol tersebut. Topik pokoknya mencakup bentuk aljabar dan eksponen, fungsi, persamaan dan pertidaksamaan, sistem persamaan linear, serta matriks. EMT dapat menghitung secara numerik (bilangan titik mengambang) maupun secara simbolik (eksak) melalui Maxima, sehingga kedua pendekatan dapat dibandingkan.

Sifat-sifat eksponen yang sering dipakai (untuk a, b tidak nol dan m, n bilangan bulat):


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img000.jpeg)

Pada notebook ini Anda belajar menggunakan EMT untuk melakukan berbagai perhitungan terkait dengan materi atau topik dalam Aljabar. Kegiatan yang harus Anda lakukan adalah sebagai berikut:

- Membaca secara cermat dan teliti notebook ini;
- Menerjemahkan teks bahasa Inggris ke bahasa Indonesia;
- Mencoba contoh-contoh perhitungan (perintah EMT) dengan cara meng-ENTER setiap perintah EMT yang ada (pindahkan kursor ke baris perintah)
- Jika perlu Anda dapat memodifikasi perintah yang ada dan memberikan keterangan/penjelasan tambahan terkait hasilnya.
- Menyisipkan baris-baris perintah baru untuk mengerjakan soal-soal Aljabar dari file PDF yang saya berikan;
- Memberi catatan hasilnya.
- Jika perlu tuliskan soalnya pada teks notebook (menggunakan format LaTeX).
- Gunakan tampilan hasil semua perhitungan yang eksak atau simbolik dengan format LaTeX. (Seperti contoh-contoh pada notebook ini.)
### Contoh pertama

Menyederhanakan bentuk aljabar:


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img001.png)


```text
>$&6*x^(-3)*y^5*-7*x^2*y^(-9)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img002.jpeg)

Menjabarkan:


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img003.png)


```text
>$&showev('expand((6*x^(-3)+y^5)*(-7*x^2-y^(-9))))
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img004.jpeg)

### Baris Perintah

Satu baris perintah Euler terdiri dari satu atau beberapa perintah Euler yang diakhiri dengan titik koma ";" atau koma ",". Titik koma mencegah hasilnya dicetak. Koma setelah perintah terakhir boleh dihilangkan.

Baris perintah berikut hanya akan mencetak hasil ekspresinya, bukan penugasan maupun perintah format.


```text
>r:=2; h:=4; pi*r^2*h/3
```


```text
16.7551608191
```

Perintah-perintah harus dipisahkan dengan spasi. Baris perintah berikut mencetak kedua hasilnya.


```text
>pi*2*r*h, %+2*pi*r*h // Ingat tanda % menyatakan hasil perhitungan terakhir
sebelumnya
```


```text
50.2654824574
100.530964915
```

Baris perintah dijalankan sesuai urutan pengguna menekan tombol return. Jadi Anda mendapatkan nilai baru setiap kali menjalankan baris kedua.


```text
>x := 1;
>x := cos(x) // nilai cosinus (x dalam radian)
```


```text
0.540302305868
```


```text
>x := cos(x)
```


```text
0.857553215846
```

Jika dua baris dihubungkan dengan "...", kedua baris tersebut akan selalu dijalankan bersamaan.


```text
>x := 1.5; ...
>x := (x+2/x)/2, x := (x+2/x)/2, x := (x+2/x)/2,
```


```text
1.41666666667
1.41421568627
1.41421356237
```

Ini juga cara yang baik untuk memecah perintah yang panjang menjadi dua baris atau lebih. Anda dapat menekan Ctrl+Return untuk memisahkan satu baris menjadi dua pada posisi kursor, atau Ctrl+Back untuk menggabungkan baris-baris tersebut.

Untuk melipat semua baris-majemuk (multi-line), tekan Ctrl+L. Setelah itu, baris-baris lanjutan hanya terlihat jika salah satunya sedang difokuskan. Untuk melipat satu baris-majemuk saja, awali baris pertamanya dengan "%+ ".


```text
>%+ x=4+5; ...
> // This line will not be visible once the cursor is off the line
```

Baris yang diawali dengan %% sama sekali tidak akan terlihat.


```text
>%% x^2 // This line will be invisible.
```


```text
81
```

Euler mendukung perulangan (loop) pada baris perintah, selama masih muat dalam satu baris tunggal atau satu baris-majemuk. Tentu saja pembatasan ini tidak berlaku di dalam program. Untuk informasi lebih lanjut, bacalah pengantar berikut.


```text
>x=1; for i=1 to 5; x := (x+2/x)/2, end; // menghitung akar 2
```


```text
1.5
1.41666666667
1.41421568627
1.41421356237
1.41421356237
```

Boleh menggunakan baris-majemuk. Pastikan baris diakhiri dengan " ...".


```text
>x := 1.5; // comments go here before the ...
>repeat xnew:=(x+2/x)/2; until xnew~=x; ...
>   x := xnew; ...
>end; ...
>x,
```


```text
1.41421356237
```

Struktur kondisional juga dapat digunakan.


```text
>if E^pi>pi^E; then "Thought so!", endif;
```


```text
Thought so!
```

Ketika Anda menjalankan perintah, kursor dapat berada di posisi mana pun pada baris perintah. Anda dapat kembali ke perintah sebelumnya atau melompat ke perintah berikutnya dengan tombol panah. Anda juga dapat mengklik bagian komentar di atas perintah untuk berpindah ke perintah tersebut.

Ketika Anda menggerakkan kursor sepanjang baris, pasangan tanda kurung buka dan tutup akan disorot. Perhatikan pula baris status. Setelah kurung buka pada fungsi sqrt(), baris status akan menampilkan teks bantuan untuk fungsi tersebut. Jalankan perintah dengan tombol return.


```text
>sqrt(sin(10°)/cos(20°))
```


```text
0.429875017772
```

Untuk melihat bantuan bagi perintah terakhir, buka jendela bantuan dengan F1. Di sana Anda dapat mengetikkan teks yang ingin dicari. Pada baris kosong, akan ditampilkan bantuan untuk jendela bantuan itu sendiri. Anda dapat menekan escape untuk mengosongkan baris atau menutup jendela bantuan.

Anda dapat mengklik dua kali pada perintah mana pun untuk membuka bantuan perintah tersebut. Cobalah mengklik dua kali perintah exp pada baris perintah di bawah ini.


```text
>exp(log(2.5))
```


```text
2.5
```

Anda juga dapat menyalin dan menempel (copy-paste) di Euler. Gunakan Ctrl-C dan Ctrl-V untuk itu. Untuk menandai teks, seret mouse atau gunakan shift bersama tombol kursor mana pun. Selain itu, Anda dapat menyalin tanda kurung yang disorot.


```text
>//
```

### Sintaks Dasar

Euler mengenal fungsi-fungsi matematika yang umum. Seperti telah Anda lihat di atas, fungsi trigonometri bekerja dalam radian maupun derajat. Untuk mengonversi ke derajat, tambahkan simbol derajat (dengan tombol F7) pada nilainya, atau gunakan fungsi rad(x). Fungsi akar kuadrat di Euler bernama sqrt. Tentu saja x^(1/2) juga dapat digunakan.

Untuk menetapkan variabel, gunakan "=" atau ":=". Demi kejelasan, pengantar ini memakai bentuk yang kedua. Spasi tidak berpengaruh, tetapi spasi di antara perintah-perintah diperlukan.

Beberapa perintah dalam satu baris dipisahkan dengan "," atau ";". Titik koma menyembunyikan keluaran perintah. Pada akhir baris perintah, tanda "," dianggap ada jika ";" tidak ditulis.


```text
>g:=9.81; t:=2.5; 1/2*g*t^2
```


```text
30.65625
```

EMT menggunakan sintaks pemrograman untuk ekspresi. Untuk memasukkan


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img005.jpeg)

Anda harus memasang tanda kurung yang benar dan menggunakan / untuk pecahan. Perhatikan tanda kurung yang disorot sebagai bantuan. Perhatikan pula bahwa konstanta Euler e dinamai E di EMT.


```text
>E^2*(1/(3+4*log(0.6))+1/7)
```


```text
8.77908249441
```

Untuk menghitung ekspresi yang rumit seperti


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img006.jpeg)

Anda perlu memasukkannya dalam bentuk satu baris.


```text
>((1/7 + 1/8 + 2) / (1/3 + 1/2))^2 * pi
```


```text
23.2671801626
```

Pasanglah tanda kurung dengan hati-hati di sekitar subekspresi yang harus dihitung lebih dahulu. EMT membantu Anda dengan menyorot ekspresi yang diselesaikan oleh kurung tutup. Anda juga harus mengetikkan nama "pi" untuk huruf Yunani pi.

Hasil perhitungan ini berupa bilangan titik mengambang (floating point). Secara bawaan bilangan ini dicetak dengan ketelitian sekitar 12 digit. Pada baris perintah berikut, kita juga mempelajari cara merujuk ke hasil sebelumnya dalam baris yang sama.


```text
>1/3+1/7, fraction %
```


```text
0.47619047619
10/21
```

Perintah Euler dapat berupa ekspresi atau perintah primitif. Ekspresi tersusun dari operator dan fungsi. Jika perlu, ekspresi harus memuat tanda kurung untuk memaksakan urutan pengerjaan yang benar. Jika ragu, memasang tanda kurung adalah ide yang baik. Perhatikan bahwa EMT menampilkan tanda kurung buka dan tutup saat Anda menyunting baris perintah.


```text
>(cos(pi/4)+1)^3*(sin(pi/4)+1)^2
```


```text
14.4978445072
```

Operator numerik Euler antara lain

- + operator plus unar (tanda positif)
- - operator minus unar (tanda negatif)
- *, /
- . perkalian matriks
- a^b pangkat untuk a positif atau b bilangan bulat (a**b juga dapat digunakan)
- n! operator faktorial dan masih banyak lagi.
Berikut beberapa fungsi yang mungkin Anda perlukan. Masih banyak lagi yang lain.

- sin,cos,tan,atan,asin,acos,rad,deg
- log,exp,log10,sqrt,logbase
- bin,logbin,logfac,mod,floor,ceil,round,abs,sign
- conj,re,im,arg,conj,real,complex
- beta,betai,gamma,complexgamma,ellrf,ellf,ellrd,elle
- bitand,bitor,bitxor,bitnot
Beberapa perintah memiliki alias, misalnya ln untuk log.


```text
>ln(E^2), arctan(tan(0.5))
```


```text
2
0.5
```


```text
>sin(30°)
```


```text
0.5
```

Pastikan menggunakan tanda kurung (kurung bulat) setiap kali ragu tentang urutan pengerjaan! Perintah berikut tidak sama dengan (2^3)^4, yang merupakan nilai bawaan untuk 2^3^4 di EMT (sebagian sistem numerik melakukannya dengan cara sebaliknya).


```text
>2^3^4, (2^3)^4, 2^(3^4)
```


```text
2.41785163923e+24
4096
2.41785163923e+24
```

### Bilangan Real

Tipe data utama di Euler adalah bilangan real. Bilangan real dinyatakan dalam format IEEE dengan ketelitian sekitar 16 digit desimal.


```text
>longest 1/3
```


```text
     0.3333333333333333
```

Representasi biner internalnya memakan 8 byte.


```text
>printdual(1/3)
```


```text
1.0101010101010101010101010101010101010101010101010101*2^-2
```


```text
>printhex(1/3)
```


```text
5.5555555555554*16^-1
```

### String

String di Euler didefinisikan dengan "...".


```text
>"A string can contain anything."
```


```text
A string can contain anything.
```

String dapat digabungkan dengan | atau dengan +. Cara ini juga berlaku untuk bilangan, yang dalam hal ini diubah menjadi string.


```text
>"The area of the circle with radius " + 2 + " cm is " + pi*4 + " cm^2."
```


```text
The area of the circle with radius 2 cm is 12.5663706144 cm^2.
```

Fungsi print juga mengubah bilangan menjadi string. Fungsi ini dapat menerima jumlah digit dan jumlah tempat desimal (0 untuk keluaran padat), serta, secara opsional, sebuah satuan.


```text
>"Golden Ratio : " + print((1+sqrt(5))/2,5,0)
```


```text
Golden Ratio : 1.61803
```

Ada string khusus none yang tidak dicetak. String ini dikembalikan oleh beberapa fungsi ketika hasilnya tidak penting. (String ini dikembalikan secara otomatis jika fungsi tidak memiliki pernyataan return.)


```text
>none
```

Untuk mengubah string menjadi bilangan, cukup evaluasi string tersebut. Cara ini juga berlaku untuk ekspresi (lihat di bawah).


```text
>"1234.5"()
```


```text
1234.5
```

Untuk mendefinisikan vektor string, gunakan notasi vektor [...].


```text
>v:=["affe","charlie","bravo"]
```


```text
affe
charlie
```


```text
bravo
```

Vektor string kosong dinyatakan dengan [none]. Vektor string dapat digabungkan.


```text
>w:=[none]; w|v|v
```


```text
affe
charlie
bravo
affe
charlie
bravo
```

String dapat memuat karakter Unicode. Secara internal, string ini berisi kode UTF-8. Untuk membuat string semacam itu, gunakan u"..." dan salah satu entitas HTML.

String Unicode dapat digabungkan seperti string lainnya.


```text
>u"&alpha; = " + 45 + u"&deg;" // pdfLaTeX mungkin gagal menampilkan secara
benar
```


```text
α = 45°
```

Pada komentar, entitas yang sama seperti &alpha;, &beta; dan seterusnya dapat digunakan. Ini dapat menjadi alternatif cepat selain LaTeX. (Keterangan lebih lanjut tentang komentar ada di bawah).


```text
>//
```

Ada beberapa fungsi untuk membuat atau menganalisis string Unicode. Fungsi strtochar() akan mengenali string Unicode dan menerjemahkannya dengan benar.


```text
>v=strtochar(u"&Auml; is a German letter")
```


```text
[196,  32,  105,  115,  32,  97,  32,  71,  101,  114,  109,  97,  110,
32,  108,  101,  116,  116,  101,  114]
```

Hasilnya berupa vektor bilangan Unicode. Fungsi kebalikannya adalah chartoutf().


```text
>v[1]=strtochar(u"&Uuml;")[1]; chartoutf(v)
```


```text
ï»¿Ãœ is a German letter
```

Fungsi utf() dapat menerjemahkan string yang berisi entitas dalam sebuah variabel menjadi string Unicode.


```text
>s="We have &alpha;=&beta;."; utf(s) // pdfLaTeX mungkin gagal menampilkan
secara benar
```


```text
ï»¿We have Î±=Î².
```

Entitas numerik juga dapat digunakan.


```text
>u"&#196;hnliches"
```


```text
ï»¿Ã„hnliches
```

### Nilai Boolean

Nilai Boolean di Euler dinyatakan dengan 1=benar (true) atau 0=salah (false). String dapat dibandingkan, sama seperti bilangan.


```text
>2<1, "apel"<"banana"
```


```text
0
1
```

"and" adalah operator "&&" dan "or" adalah operator "||", seperti pada bahasa C. (Kata "and" dan "or" hanya dapat digunakan dalam kondisi untuk "if".)


```text
>2<E && E<3
```


```text
1
```

Operator Boolean mengikuti aturan bahasa matriks.


```text
>(1:10)>5, nonzeros(%)
```


```text
[0,  0,  0,  0,  0,  1,  1,  1,  1,  1]
[6,  7,  8,  9,  10]
```

Anda dapat menggunakan fungsi nonzeros() untuk mengambil elemen-elemen tertentu dari sebuah vektor. Pada contoh ini, kita menggunakan kondisi isprime(n).


```text
>N=2|3:2:99 // N berisi elemen 2 dan bilangan2 ganjil dari 3 s.d. 99
```


```text
[2,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29,
31,  33,  35,  37,  39,  41,  43,  45,  47,  49,  51,  53,  55,  57,
59,  61,  63,  65,  67,  69,  71,  73,  75,  77,  79,  81,  83,  85,
87,  89,  91,  93,  95,  97,  99]
```


```text
>N[nonzeros(isprime(N))] //pilih anggota2 N yang prima
```


```text
[2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47,
53,  59,  61,  67,  71,  73,  79,  83,  89,  97]
```

### Format Keluaran

Format keluaran bawaan EMT mencetak 12 digit. Untuk memastikan kita melihat format bawaan, kita atur ulang formatnya.


```text
>defformat; pi
```


```text
3.14159265359
```

Secara internal, EMT menggunakan standar IEEE untuk bilangan double dengan sekitar 16 digit desimal. Untuk melihat seluruh digitnya, gunakan perintah "longestformat", atau gunakan operator "longest" untuk menampilkan hasil dalam format terpanjang.


```text
>longest pi
```


```text
      3.141592653589793
```

Berikut representasi heksadesimal internal dari sebuah bilangan double.


```text
>printhex(pi)
```


```text
3.243F6A8885A30*16^0
```

Format keluaran dapat diubah secara permanen dengan perintah format.


```text
>format(12,5); 1/3, pi, sin(1)
```


```text
    0.33333
    3.14159
    0.84147
```

Nilai bawaannya adalah format(12).


```text
>format(12); 1/3
```


```text
0.333333333333
```

Fungsi seperti "shortestformat", "shortformat", "longformat" bekerja pada vektor dengan cara berikut.


```text
>shortestformat; random(3,8)
```


```text
  0.66    0.2   0.89   0.28   0.53   0.31   0.44    0.3
  0.28   0.88   0.27    0.7   0.22   0.45   0.31   0.91
  0.19   0.46  0.095    0.6   0.43   0.73   0.47   0.32
```

Format bawaan untuk skalar adalah format(12). Namun ini dapat diubah.


```text
>setscalarformat(5); pi
```


```text
3.1416
```

Fungsi "longestformat" juga mengatur format skalar.


```text
>longestformat; pi
```


```text
3.141592653589793
```

Sebagai acuan, berikut daftar format keluaran yang terpenting.

shortestformat shortformat longformat, longestformat

- format(length,digits) goodformat(length)
- fracformat(length)
- defformat Ketelitian internal EMT sekitar 16 tempat desimal, sesuai standar IEEE. Bilangan disimpan dalam format internal ini.
Namun format keluaran EMT dapat diatur secara fleksibel.


```text
>longestformat; pi,
```


```text
3.141592653589793
```


```text
>format(10,5); pi
```


```text
  3.14159
```

Nilai bawaannya adalah defformat().


```text
>defformat; // default
```

Ada operator pendek yang hanya mencetak satu nilai. Operator "longest" akan mencetak semua digit valid dari sebuah bilangan.


```text
>longest pi^2/2
```


```text
      4.934802200544679
```

Ada juga operator pendek untuk mencetak hasil dalam format pecahan. Operator ini sudah kita gunakan di atas.


```text
>fraction 1+1/2+1/3+1/4
```


```text
25/12
```

Karena format internal menyimpan bilangan secara biner, nilai 0.1 tidak dapat direpresentasikan secara eksak. Kesalahannya menumpuk sedikit demi sedikit, seperti terlihat pada perhitungan berikut.


```text
>longest 0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1
```


```text
 -1.110223024625157e-16
```

Namun dengan "longformat" bawaan, hal ini tidak akan terlihat. Demi kenyamanan, keluaran bilangan yang sangat kecil ditampilkan sebagai 0.


```text
>0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1
```


```text
0
```

### Latihan A: Eksponen, Bentuk Aljabar, dan Notasi Ilmiah

Berikut enam soal latihan tentang eksponen, notasi ilmiah, penjabaran, pemfaktoran, dan penyederhanaan bentuk aljabar. Setiap soal ditulis dalam format LaTeX pada komentar, diikuti perintah EMT, hasil, dan penjelasan.

Soal 1. Sederhanakan bentuk aljabar berikut sehingga tanpa eksponen negatif.


```text
% Soal 1: Sederhanakan (3x^{-2}y^{4})(-5x^{3}y^{-6}).
>$&(3*x^(-2)*y^4)*(-5*x^3*y^(-6))
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img007.jpeg)

Penjelasan: koefisien dikalikan 3 x (-5) = -15, eksponen x dijumlahkan -2 + 3 = 1, dan eksponen y dijumlahkan 4 + (-6) = -2. Jadi hasilnya -15x/y^2.

Soal 2. Sederhanakan pecahan berpangkat negatif.


```text
% Soal 2: Sederhanakan \left(\dfrac{2a^{-3}b^{4}}{8a^{2}b^{-5}}\right)^{-2}.
>$&((2*a^(-3)*b^4)/(8*a^2*b^(-5)))^(-2)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img008.jpeg)

Penjelasan: bagian dalam kurung menjadi b^9/(4a^5). Karena dipangkatkan -2, hasilnya dibalik lalu dikuadratkan: (4a^5/b^9)^2 = 16a^10/b^18.

Soal 3. Hitung dalam notasi ilmiah.


```text
% Soal 3: Hitung \dfrac{6.4\times 10^{-7}}{8.0\times 10^{6}} dan \dfrac{1.8\
times 10^{-3}}{7.2\times 10^{-9}}.
>6.4e-7/8.0e6
>1.8e-3/7.2e-9
```


```text
8e-14
250000
```

Penjelasan: (6,4/8,0) x 10^(-7-6) = 0,8 x 10^(-13) = 8 x 10^(-14). Untuk soal kedua, (1,8/7,2) x 10^(-3+9) = 0,25 x 10^6 = 2,5 x 10^5 = 250000.

Soal 4. Jabarkan bentuk pangkat tiga.


```text
% Soal 4: Jabarkan (2x-3y)^3.
>$&expand((2*x-3*y)^3)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img009.jpeg)

Penjelasan: (a - b)^3 = a^3 - 3a^2 b + 3ab^2 - b^3 dengan a = 2x dan b = 3y, sehingga diperoleh 8x^3 - 36x^2 y + 54 x y^2 - 27 y^3.

Soal 5. Faktorkan bentuk aljabar berikut.


```text
% Soal 5: Faktorkan x^4-16 dan 6x^2+x-15.
>$&factor(x^4-16)
>$&factor(6*x^2+x-15)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img010.jpeg)


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img011.jpeg)

Penjelasan: x^4 - 16 = (x^2 - 4)(x^2 + 4) = (x-2)(x+2)(x^2+4); faktor x^2 + 4 tidak dapat difaktorkan lagi dalam bilangan real. Untuk 6x^2 + x - 15, dicari dua bilangan yang hasil kalinya 6(-15) = -90 dan jumlahnya 1, yaitu 10 dan -9, sehingga faktornya (2x-3)(3x+5).

Soal 6. Sederhanakan pecahan aljabar dan bentuk akar.


```text
% Soal 6: Sederhanakan \dfrac{x^2-9}{x^2+x-6} dan \sqrt{72}+\sqrt{50}.
>$&factor((x^2-9)/(x^2+x-6))
>$&sqrt(72)+sqrt(50)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img012.jpeg)


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img013.jpeg)

Penjelasan: x^2 - 9 = (x-3)(x+3) dan x^2 + x - 6 = (x+3)(x-2), sehingga faktor (x+3) dapat dicoret (dengan x tidak sama dengan -3). Untuk bentuk akar, sqrt(72) = 6 sqrt(2) dan sqrt(50) = 5 sqrt(2), jadi jumlahnya 11 sqrt(2) = 15,5563.

## Ekspresi

Teori singkat. Ekspresi aljabar adalah gabungan bilangan, variabel, dan operasi. Menyederhanakan ekspresi berarti menuliskannya dalam bentuk yang lebih ringkas tanpa mengubah nilainya, antara lain dengan menjabarkan, memfaktorkan, dan menyederhanakan pecahan. Dua identitas yang penting:


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img014.jpeg)

String atau nama dapat digunakan untuk menyimpan ekspresi matematika, yang dapat dievaluasi oleh EMT. Untuk itu, gunakan tanda kurung setelah ekspresi. Jika Anda ingin menggunakan string sebagai ekspresi, gunakan konvensi penamaan "fx" atau "fxy" dan seterusnya. Ekspresi diutamakan di atas fungsi.

Variabel global dapat digunakan dalam evaluasi.


```text
>r:=2; fx:="pi*r^2"; longest fx()
```


```text
      12.56637061435917
```

Parameter ditetapkan ke x, y, dan z secara berurutan. Parameter tambahan dapat ditambahkan dengan menggunakan parameter yang ditetapkan.


```text
>fx:="a*sin(x)^2"; fx(5,a=-1)
```


```text
-0.919535764538
```

Perhatikan bahwa ekspresi selalu menggunakan variabel global, meskipun di dalam fungsi ada variabel dengan nama yang sama. (Jika tidak, evaluasi ekspresi di dalam fungsi dapat memberi hasil yang sangat membingungkan bagi pengguna yang memanggil fungsi tersebut.)


```text
>at:=4; function f(expr,x,at) := expr(x); ...
>f("at*x^2",3,5) // computes 4*3^2 not 5*3^2
```


```text
36
```

Jika Anda ingin memakai nilai lain untuk "at" selain nilai globalnya, Anda perlu menambahkan "at=nilai".


```text
>at:=4; function f(expr,x,a) := expr(x,at=a); ...
>f("at*x^2",3,5)
```


```text
45
```

Sebagai catatan, koleksi pemanggilan (call collection, dibahas di tempat lain) dapat memuat ekspresi. Jadi contoh di atas dapat dibuat sebagai berikut.


```text
>at:=4; function f(expr,x) := expr(x); ...
>f({{"at*x^2",at=5}},3)
```


```text
45
```

Ekspresi dalam x sering dipakai seperti fungsi. Perhatikan bahwa mendefinisikan fungsi dengan nama yang sama dengan ekspresi simbolik global akan menghapus variabel tersebut, untuk menghindari kerancuan antara ekspresi simbolik dan fungsi.


```text
>f &= 5*x;
>function f(x) := 6*x;
>f(2)
```


```text
12
```

Menurut konvensi, ekspresi simbolik atau numerik sebaiknya dinamai fx, fxy, dan seterusnya. Skema penamaan ini sebaiknya tidak digunakan untuk fungsi.


```text
>fx &= diff(x^x,x); $&fx
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img015.png)

Bentuk khusus ekspresi memungkinkan variabel apa pun sebagai parameter tanpa nama dalam evaluasi ekspresi, tidak hanya "x", "y", dan seterusnya. Untuk itu, awali ekspresi dengan "@(variabel) ...".


```text
>"@(a,b) a^2+b^2", %(4,5)
```


```text
@(a,b) a^2+b^2
41
```

Hal ini memungkinkan kita memanipulasi ekspresi dalam variabel lain untuk fungsi-fungsi EMT yang membutuhkan ekspresi dalam "x".

Cara paling dasar untuk mendefinisikan fungsi sederhana adalah menyimpan rumusnya dalam ekspresi simbolik atau numerik. Jika variabel utamanya x, ekspresi tersebut dapat dievaluasi seperti sebuah fungsi.

Seperti terlihat pada contoh berikut, variabel global terlihat saat evaluasi.


```text
>fx &= x^3-a*x;  ...
>a=1.2; fx(0.5)
```


```text
-0.475
```

Semua variabel lain dalam ekspresi dapat ditentukan saat evaluasi dengan menggunakan parameter yang ditetapkan (assigned parameter).


```text
>fx(0.5,a=1.1)
```


```text
-0.425
```

Ekspresi tidak harus simbolik. Hal ini diperlukan jika ekspresi memuat fungsi yang hanya dikenal oleh kernel numerik, bukan oleh Maxima.

## Matematika Simbolik

EMT melakukan matematika simbolik dengan bantuan Maxima. Untuk keterangan lebih lanjut, mulailah dengan tutorial berikut atau telusuri referensi Maxima. Pakar Maxima perlu memperhatikan bahwa ada perbedaan sintaks antara sintaks asli Maxima dan sintaks bawaan ekspresi simbolik di EMT.

Matematika simbolik terintegrasi secara mulus ke dalam Euler dengan &. Setiap ekspresi yang diawali & adalah ekspresi simbolik. Ekspresi tersebut dievaluasi dan dicetak oleh Maxima.

Pertama-tama, Maxima memiliki aritmetika "tak hingga" yang dapat menangani bilangan yang sangat besar.


```text
>$&44!
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img016.png)

Dengan cara ini, Anda dapat menghitung hasil yang besar secara eksak. Mari kita hitung


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img017.jpeg)


```text
>$& 44!/(34!*10!) // nilai C(44,10)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img018.png)

Tentu saja Maxima memiliki fungsi yang lebih efisien untuk ini (seperti halnya bagian numerik EMT).


```text
>$binomial(44,10) //menghitung C(44,10) menggunakan fungsi binomial()
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img019.png)

Untuk mempelajari suatu fungsi lebih lanjut, klik dua kali fungsi tersebut. Misalnya, coba klik dua kali "&binomial" pada baris perintah sebelumnya. Ini membuka dokumentasi Maxima yang disediakan oleh para penulis program tersebut.

Anda akan mengetahui bahwa perintah berikut juga dapat digunakan.


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img020.jpeg)


```text
>$binomial(x,3) // C(x,3)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img021.jpeg)

Jika Anda ingin mengganti x dengan nilai tertentu, gunakan "with".


```text
>$&binomial(x,3) with x=10 // substitusi x=10 ke C(x,3)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img022.png)

Dengan cara itu Anda dapat menggunakan solusi suatu persamaan pada persamaan lain.

Ekspresi simbolik dicetak oleh Maxima dalam bentuk 2D. Alasannya adalah adanya penanda (flag) simbolik khusus pada string tersebut.

Seperti telah Anda lihat pada contoh-contoh sebelumnya dan berikutnya, jika LaTeX terpasang, Anda dapat mencetak ekspresi simbolik dengan LaTeX. Jika tidak, perintah berikut akan menghasilkan pesan kesalahan.

Untuk mencetak ekspresi simbolik dengan LaTeX, gunakan $ di depan & (atau & boleh dihilangkan) sebelum perintah. Jangan jalankan perintah Maxima dengan $ jika LaTeX belum terpasang.


```text
>$(3+x)/(x^2+1)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img023.jpeg)

Ekspresi simbolik diurai (parse) oleh Euler. Jika Anda memerlukan sintaks yang kompleks dalam satu ekspresi, Anda dapat mengapit ekspresi tersebut dengan "...". Menggunakan lebih dari sekadar ekspresi sederhana dimungkinkan, tetapi sangat tidak dianjurkan.


```text
>&"v := 5; v^2"
```


```text
                                  25
```

Untuk kelengkapan, perlu dicatat bahwa ekspresi simbolik dapat digunakan dalam program, tetapi harus diapit tanda kutip. Selain itu, jauh lebih efektif memanggil Maxima pada waktu kompilasi jika memungkinkan.


```text
>$&expand((1+x)^4), $&factor(diff(%,x)) // diff: turunan, factor: faktor
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img024.png)


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img025.jpeg)

Sekali lagi, % merujuk ke hasil sebelumnya.

Agar lebih mudah, kita simpan solusinya ke variabel simbolik. Variabel simbolik didefinisikan dengan "&=".


```text
>fx &= (x+1)/(x^4+1); $&fx
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img026.jpeg)

Ekspresi simbolik dapat digunakan dalam ekspresi simbolik lainnya.


```text
>$&factor(diff(fx,x))
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img027.jpeg)

Masukan langsung perintah Maxima juga tersedia. Awali baris perintah dengan "::". Sintaks Maxima disesuaikan dengan sintaks EMT (disebut "mode kompatibilitas").


```text
>&factor(20!)
```


```text
                         2432902008176640000
```


```text
>::: factor(10!)
```


```text
                               8  4  2
                              2  3  5  7
```


```text
>:: factor(20!)
```


```text
                        18  8  4  2
                       2   3  5  7  11 13 17 19
```

Jika Anda pakar Maxima, Anda mungkin ingin menggunakan sintaks asli Maxima. Hal ini dapat dilakukan dengan ":::".


```text
>::: av:g$ av^2;
```


```text
                                   2
                                  g
```


```text
>fx &= x^3*exp(x), $fx
```


```text
                                 3  x
                                x  E
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img028.png)

Variabel semacam itu dapat digunakan dalam ekspresi simbolik lainnya. Perhatikan bahwa pada perintah berikut, ruas kanan &= dievaluasi sebelum penugasan ke Fx.


```text
>&(fx with x=5), $%, &float(%)
```


```text
                                     5
                                125 E
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img029.png)


```text
                          18551.64488782208
```


```text
>fx(5)
```


```text
18551.6448878
```

Untuk mengevaluasi ekspresi dengan nilai tertentu pada variabelnya, Anda dapat menggunakan operator "with".

Baris perintah berikut juga memperlihatkan bahwa Maxima dapat mengevaluasi ekspresi secara numerik dengan float().


```text
>&(fx with x=10)-(fx with x=5), &float(%)
```


```text
                                10        5
                          1000 E   - 125 E
```


```text
                         2.20079141499189e+7
```


```text
>$factor(diff(fx,x,2))
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img030.jpeg)

Untuk mendapatkan kode LaTeX dari suatu ekspresi, Anda dapat menggunakan perintah tex.


```text
>tex(fx)
```


```text
x^3\,e^{x}
```

Ekspresi simbolik dapat dievaluasi seperti ekspresi numerik.


```text
>fx(0.5)
```


```text
0.206090158838
```

Pada ekspresi simbolik, cara ini tidak berfungsi karena Maxima tidak mendukungnya. Sebagai gantinya, gunakan sintaks "with" (bentuk yang lebih rapi dari perintah at(...) pada Maxima).


```text
>$&fx with x=1/2
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img031.jpeg)

Penugasannya juga dapat berupa simbolik.


```text
>$&fx with x=1+t
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img032.jpeg)

Perintah solve menyelesaikan ekspresi simbolik untuk suatu variabel di Maxima. Hasilnya berupa vektor solusi.


```text
>$&solve(x^2+x=4,x)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img033.jpeg)

Bandingkan dengan perintah "solve" numerik di Euler, yang membutuhkan nilai awal dan, secara opsional, nilai target.


```text
>solve("x^2+x",1,y=4)
```


```text
1.56155281281
```

Nilai numerik dari solusi simbolik dapat dihitung dengan mengevaluasi hasil simbolik tersebut. Euler akan melewati penugasan x= dan seterusnya. Jika Anda tidak memerlukan hasil numerik untuk perhitungan selanjutnya, Anda juga dapat membiarkan Maxima mencari nilai numeriknya.


```text
>sol &= solve(x^2+2*x=4,x); $&sol, sol(), $&float(sol)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img034.jpeg)


```text
[-3.23607,  1.23607]
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img035.png)

Untuk mendapatkan solusi simbolik tertentu, kita dapat menggunakan "with" dan indeks.


```text
>$&solve(x^2+x=1,x), x2 &= x with %[2]; $&x2
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img036.jpeg)


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img037.jpeg)

Untuk menyelesaikan sistem persamaan, gunakan vektor persamaan. Hasilnya berupa vektor solusi.


```text
>sol &= solve([x+y=3,x^2+y^2=5],[x,y]); $&sol, $&x*y with sol[1]
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img038.png)


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img039.png)

Ekspresi simbolik dapat memiliki penanda (flag) yang menunjukkan perlakuan khusus di Maxima. Sebagian flag dapat digunakan juga sebagai perintah, sebagian lain tidak. Flag ditambahkan dengan "|" (bentuk yang lebih rapi dari "ev(...,flags)").


```text
>$& diff((x^3-1)/(x+1),x) //turunan bentuk pecahan
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img040.jpeg)


```text
>$& diff((x^3-1)/(x+1),x) | ratsimp //menyederhanakan pecahan
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img041.jpeg)


```text
>$&factor(%)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img042.jpeg)

## Fungsi

Teori singkat. Fungsi f memetakan setiap x di domain ke tepat satu nilai f(x). Komposisi dua fungsi didefinisikan oleh (f o g)(x) = f(g(x)), dan fungsi invers f^(-1) dibentuk dengan menukar peran x dan y, lalu menyelesaikan persamaannya untuk y.


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img043.jpeg)

Di EMT, fungsi adalah program yang didefinisikan dengan perintah "function". Fungsi dapat berupa fungsi satu baris atau fungsi banyak baris. Fungsi satu baris dapat bersifat numerik atau simbolik. Fungsi satu baris numerik didefinisikan dengan ":=".


```text
>function f(x) := x*sqrt(x^2+1)
```

Sebagai gambaran, kami tunjukkan semua kemungkinan definisi untuk fungsi satu baris. Suatu fungsi dapat dievaluasi seperti fungsi bawaan Euler mana pun.


```text
>f(2)
```


```text
4.472135955
```

Fungsi ini juga bekerja untuk vektor, mengikuti bahasa matriks Euler, karena ekspresi yang digunakan dalam fungsi tersebut sudah divektorisasi.


```text
>f(0:0.1:1)
```


```text
[0,  0.100499,  0.203961,  0.313209,  0.430813,  0.559017,  0.699714,
0.854459,  1.0245,  1.21083,  1.41421]
```

Fungsi dapat digambar grafiknya. Sebagai ganti ekspresi, kita hanya perlu memberikan nama fungsinya.

Berbeda dengan ekspresi simbolik atau numerik, nama fungsi harus diberikan dalam bentuk string.


```text
>solve("f",1,y=1)
```


```text
0.786151377757
```

Secara bawaan, jika Anda perlu menimpa fungsi bawaan, Anda harus menambahkan kata kunci "overwrite". Menimpa fungsi bawaan berbahaya dan dapat menimbulkan masalah pada fungsi lain yang bergantung padanya.

Anda tetap dapat memanggil fungsi bawaan tersebut sebagai "_...", jika fungsi itu berada di inti Euler.


```text
>function overwrite sin (x) := _sin(x°) // redine sine in degrees
>sin(45)
```


```text
0.707106781187
```

Sebaiknya kita hapus saja definisi ulang sin ini.


```text
>forget sin; sin(pi/4)
```


```text
0.707106781187
```

### Parameter Bawaan

Fungsi numerik dapat memiliki parameter bawaan (default).


```text
>function f(x,a=1) := a*x^2
```

Jika parameter ini dihilangkan, nilai bawaan yang dipakai.


```text
>f(4)
```


```text
16
```

Jika parameter ditetapkan, nilai bawaan ditimpa.


```text
>f(4,5)
```


```text
80
```

Parameter yang ditetapkan (assigned parameter) juga menimpanya. Hal ini digunakan oleh banyak fungsi Euler seperti plot2d dan plot3d.


```text
>f(4,a=1)
```


```text
16
```

Jika sebuah variabel bukan parameter, variabel tersebut harus bersifat global. Fungsi satu baris dapat melihat variabel global.


```text
>function f(x) := a*x^2
>a=6; f(2)
```


```text
24
```

Namun parameter yang ditetapkan menimpa nilai globalnya.

Jika argumen tidak ada dalam daftar parameter yang telah ditentukan, argumen tersebut harus dideklarasikan dengan ":="!


```text
>f(2,a:=5)
```


```text
20
```

Fungsi simbolik didefinisikan dengan "&=". Fungsi ini didefinisikan di Euler dan Maxima, serta bekerja di kedua dunia tersebut. Ekspresi pendefinisinya dijalankan melalui Maxima sebelum didefinisikan.


```text
>function g(x) &= x^3-x*exp(-x); $&g(x)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img044.png)

Fungsi simbolik dapat digunakan dalam ekspresi simbolik.


```text
>$&diff(g(x),x), $&% with x=4/3
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img045.png)


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img046.jpeg)

Fungsi simbolik juga dapat digunakan dalam ekspresi numerik. Tentu saja ini hanya berhasil jika EMT dapat menafsirkan semua yang ada di dalam fungsi tersebut.


```text
>g(5+g(1))
```


```text
178.635099908
```

Fungsi simbolik dapat digunakan untuk mendefinisikan fungsi atau ekspresi simbolik lainnya.


```text
>function G(x) &= factor(integrate(g(x),x)); $&G(c) // integrate:
mengintegralkan
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img047.jpeg)


```text
>
>solve(&g(x),0.5)
```


```text
0.703467422498
```

Perintah berikut juga berhasil, karena Euler menggunakan ekspresi simbolik dalam fungsi g jika tidak menemukan variabel simbolik g, dan jika ada fungsi simbolik g.


```text
>solve(&g,0.5)
```


```text
0.703467422498
```


```text
>function P(x,n) &= (2*x-1)^n; $&P(x,n)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img048.png)


```text
>function Q(x,n) &= (x+2)^n; $&Q(x,n)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img049.png)


```text
>$&P(x,4), $&expand(%)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img050.jpeg)


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img051.png)


```text
>P(3,4)
```


```text
625
```


```text
>$&P(x,4)+ Q(x,3), $&expand(%)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img052.jpeg)


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img053.png)


```text
>$&P(x,4)-Q(x,3), $&expand(%), $&factor(%)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img054.jpeg)


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img055.png)


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img056.png)


```text
>$&P(x,4)*Q(x,3), $&expand(%), $&factor(%)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img057.jpeg)


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img058.png)


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img059.jpeg)


```text
>$&P(x,4)/Q(x,1), $&expand(%), $&factor(%)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img060.jpeg)


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img061.jpeg)


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img062.jpeg)


```text
>function f(x) &= x^3-x; $&f(x)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img063.png)

Dengan &=, fungsinya bersifat simbolik dan dapat digunakan dalam ekspresi simbolik lainnya.


```text
>$&integrate(f(x),x)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img064.jpeg)

Dengan :=, fungsinya bersifat numerik. Contoh yang baik adalah integral tentu seperti


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img065.jpeg)

yang tidak dapat dievaluasi secara simbolik.

Jika kita mendefinisikan ulang fungsi tersebut dengan kata kunci "map", fungsi dapat digunakan untuk vektor x. Secara internal, fungsi dipanggil satu kali untuk setiap nilai x, dan hasilnya disimpan dalam sebuah vektor.


```text
>function map f(x) := integrate("x^x",1,x)
>f(0:0.5:2)
```


```text
[-0.783431,  -0.410816,  0,  0.676863,  2.05045]
```

Fungsi dapat memiliki nilai bawaan untuk parameternya.


```text
>function mylog (x,base=10) := ln(x)/ln(base);
```

Sekarang fungsi dapat dipanggil dengan atau tanpa parameter "base".


```text
>mylog(100), mylog(2^6.7,2)
```


```text
2
6.7
```

Selain itu, parameter yang ditetapkan (assigned parameter) juga dapat digunakan.


```text
>mylog(E^2,base=E)
```


```text
2
```

Sering kali kita ingin menggunakan fungsi untuk vektor di satu tempat dan untuk elemen individual di tempat lain. Hal ini dimungkinkan dengan parameter vektor.


```text
>function f([a,b]) &= a^2+b^2-a*b+b; $&f(a,b), $&f(x,y)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img066.png)


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img067.png)

Fungsi simbolik semacam itu dapat digunakan untuk variabel simbolik.

Namun fungsi tersebut juga dapat digunakan untuk vektor numerik.


```text
>v=[3,4]; f(v)
```


```text
17
```

Ada pula fungsi yang murni simbolik, yang tidak dapat digunakan secara numerik.


```text
>function lapl(expr,x,y) &&= diff(expr,x,2)+diff(expr,y,2)//turunan parsial
kedua
```


```text
                 diff(expr, y, 2) + diff(expr, x, 2)
```


```text
>$&realpart((x+I*y)^4), $&lapl(%,x,y)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img068.png)


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img069.png)

Tentu saja, fungsi tersebut dapat digunakan dalam ekspresi simbolik atau dalam definisi fungsi simbolik.


```text
>function f(x,y) &= factor(lapl((x+y^2)^5,x,y)); $&f(x,y)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img070.jpeg)

Ringkasnya

- &= mendefinisikan fungsi simbolik,
- := mendefinisikan fungsi numerik,
- &&= mendefinisikan fungsi yang murni simbolik.
### Latihan B: Fungsi, Komposisi, dan Invers

Misalkan f(x) = x^2 - 3x + 2 dan g(x) = sqrt(x+1). Soal-soal berikut mengevaluasi fungsi, membentuk komposisi, menentukan invers, dan menggambar grafik.

Soal 1. Hitung nilai fungsi.


```text
% Soal 1: Jika f(x)=x^2-3x+2, hitung f(-2), f(1/2), dan f(1).
>function f(x) := x^2-3*x+2
>f(-2), f(1/2), f(1)
```


```text
12
0.75
0
```

Penjelasan: f(-2) = 4 + 6 + 2 = 12; f(1/2) = 1/4 - 3/2 + 2 = 0,75; f(1) = 1 - 3 + 2 = 0, sehingga x = 1 merupakan salah satu akar f.

Soal 2. Tentukan komposisi fungsi.


```text
% Soal 2: Tentukan (f\circ g)(x) dan (g\circ f)(x), lalu hitung nilainya di
x=3.
>function f(x) &= x^2-3*x+2; function g(x) &= sqrt(x+1);
>$&f(g(x)), $&g(f(x))
>f(g(3)), g(f(3))
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img071.png)


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img072.jpeg)


```text
0
1.73205080757
```

Penjelasan: f(g(x)) = (sqrt(x+1))^2 - 3 sqrt(x+1) + 2 = x + 3 - 3 sqrt(x+1), sedangkan g(f(x)) = sqrt(x^2 - 3x + 2 + 1) = sqrt(x^2 - 3x + 3). Pada x = 3: g(3) = 2 sehingga f(g(3)) = f(2) = 0, dan f(3) = 2 sehingga g(f(3)) = g(2) = sqrt(3). Terlihat (f o g) tidak sama dengan (g o f).

Soal 3. Tentukan domain dan evaluasi fungsi rasional beserta akar.


```text
% Soal 3: Tentukan domain h(x)=\dfrac{\sqrt{x+1}}{x-2} dan hitung h(-1),
h(0), h(3), h(8).
>function h(x) := sqrt(x+1)/(x-2)
>h([-1,0,3,8])
```


```text
[0,  -0.5,  2,  0.5]
```

Penjelasan: akar mensyaratkan x + 1 >= 0 sehingga x >= -1, dan penyebut tidak boleh nol sehingga x tidak sama dengan 2. Domainnya adalah [-1, 2) dan (2, tak hingga). Nilai h(-1) = 0, h(0) = -1/2, h(3) = 2, dan h(8) = 3/6 = 0,5.

Soal 4. Tentukan fungsi invers.


```text
% Soal 4: Tentukan invers dari f(x)=\dfrac{2x+1}{x-3}.
>&solve(y=(2*x+1)/(x-3),x)
```


```text
[x = (3*y+1)/(y-2)]
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img073.jpeg)

Penjelasan: dari y(x-3) = 2x + 1 diperoleh x(y-2) = 3y + 1, sehingga x = (3y+1)/(y-2). Dengan menukar nama peubah, f^(-1)(x) = (3x+1)/(x-2). Pemeriksaan: f(f^(-1)(5)) = f(16/3) = (32/3+1)/(16/3-3) = (35/3)/(7/3) = 5.

Soal 5. Tentukan titik potong grafik dengan sumbu koordinat.


```text
% Soal 5: Tentukan titik potong grafik y=x^2-3x+2 dengan sumbu x dan sumbu
y.
>&solve(x^2-3*x+2=0,x)
>f(0)
```


```text
[x = 2, x = 1]
2
```

Penjelasan: titik potong sumbu x adalah (1, 0) dan (2, 0), sedangkan titik potong sumbu y adalah (0, 2). Puncak parabola ada di x = 3/2 dengan nilai f(3/2) = -1/4.

Soal 6. Gambar grafik f, g, dan komposisi f o g.


```text
>aspect(1.5); plot2d("x^2-3*x+2",-1,5,-2,8,color=blue);
>plot2d("sqrt(x+1)",>add,color=red); plot2d("x+3-
3*sqrt(x+1)",>add,color=green):
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img074.jpeg)

Penjelasan: grafik biru (f) berupa parabola membuka ke atas yang memotong sumbu x di 1 dan 2. Grafik merah (g) berupa kurva akar yang dimulai di x = -1. Grafik hijau (f o g) mulai di x = -1, turun hingga minimum, lalu naik kembali; ia memotong sumbu x di x = 3 (f(g(3)) = 0).

## Menyelesaikan Ekspresi

Teori singkat. Menyelesaikan persamaan berarti mencari semua nilai peubah yang membuat persamaan benar. Persamaan kuadrat ax^2 + bx + c = 0 memiliki akar yang dirumuskan oleh rumus kuadrat, dengan diskriminan D = b^2 - 4ac menentukan banyaknya akar real (D > 0: dua akar, D = 0: satu akar, D < 0: tidak ada akar real).


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img075.png)

Ekspresi dapat diselesaikan secara numerik maupun simbolik.

Untuk menyelesaikan ekspresi sederhana dengan satu variabel, kita dapat menggunakan fungsi solve(). Fungsi ini membutuhkan nilai awal untuk memulai pencarian. Secara internal, solve() menggunakan metode secant.


```text
>solve("x^2-2",1)
```


```text
1.41421356237
```

Cara ini juga berlaku untuk ekspresi simbolik. Perhatikan fungsi berikut.


```text
>$&solve(x^2=2,x)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img076.jpeg)


```text
>$&solve(x^2-2,x)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img077.jpeg)


```text
>$&solve(a*x^2+b*x+c=0,x)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img078.jpeg)


```text
>$&solve([a*x+b*y=c,d*x+e*y=f],[x,y])
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img079.jpeg)


```text
>
>
>px &= 4*x^8+x^7-x^4-x; $&px
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img080.png)

Sekarang kita cari titik di mana polinomial bernilai 2. Pada solve(), nilai target bawaan y=0 dapat diubah dengan variabel yang ditetapkan. Kita gunakan y=2 dan memeriksanya dengan mengevaluasi polinomial pada hasil sebelumnya.


```text
>solve(px,1,y=2), px(%)
```


```text
0.966715594851
2
```

Menyelesaikan ekspresi simbolik dalam bentuk simbolik menghasilkan daftar solusi. Kita menggunakan solver simbolik solve() yang disediakan Maxima.


```text
>sol &= solve(x^2-x-1,x); $&sol
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img081.jpeg)

Cara termudah untuk mendapatkan nilai numeriknya adalah mengevaluasi solusi tersebut secara numerik seperti ekspresi biasa.


```text
>longest sol()
```


```text
    -0.6180339887498949       1.618033988749895
```

Untuk menggunakan solusi secara simbolik dalam ekspresi lain, cara termudah adalah dengan "with".


```text
>$&x^2 with sol[1], $&expand(x^2-x-1 with sol[2])
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img082.jpeg)


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img083.png)

Menyelesaikan sistem persamaan secara simbolik dapat dilakukan dengan vektor persamaan dan solver simbolik solve(). Jawabannya berupa daftar dari daftar persamaan.


```text
>$&solve([x+y=2,x^3+2*y+x=4],[x,y])
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img084.png)

Fungsi f() dapat melihat variabel global. Namun sering kali kita ingin menggunakan parameter lokal.


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img085.png)

dengan a=3.


```text
>function f(x,a) := x^a-a^x;
```

Salah satu cara untuk meneruskan parameter tambahan ke f() adalah menggunakan daftar (list) yang berisi nama fungsi dan parameternya (cara lainnya adalah parameter titik koma).


```text
>solve({{"f",3}},2,y=0.1)
```


```text
2.54116291558
```

Cara ini juga berlaku untuk ekspresi. Namun dalam hal itu, elemen daftar yang bernama harus digunakan. (Keterangan lebih lanjut tentang daftar ada pada tutorial mengenai sintaks EMT).


```text
>solve({{"x^a-a^x",a=3}},2,y=0.1)
```


```text
2.54116291558
```

### Latihan C: Menyelesaikan Persamaan

Soal 1. Persamaan linear.


```text
% Soal 1: Selesaikan 3(2x-5)=4x+7.
>$&solve(3*(2*x-5)=4*x+7,x)
```


```text
[x = 11]
```

Penjelasan: 6x - 15 = 4x + 7 sehingga 2x = 22 dan x = 11. Pemeriksaan: ruas kiri 3(22-5) = 51 dan ruas kanan 44 + 7 = 51.

Soal 2. Persamaan kuadrat (difaktorkan).


```text
% Soal 2: Selesaikan x^2-5x+6=0.
>$&solve(x^2-5*x+6=0,x)
```


```text
[x = 2, x = 3]
```

Penjelasan: x^2 - 5x + 6 = (x-2)(x-3) = 0 sehingga x = 2 atau x = 3.

Soal 3. Persamaan kuadrat (rumus kuadrat), disertai grafik.


```text
% Soal 3: Selesaikan 2x^2+3x-7=0 dengan rumus kuadrat.
>&solve(2*x^2+3*x-7=0,x)
>solve("2*x^2+3*x-7",1), solve("2*x^2+3*x-7",-3)
>aspect(1.5); plot2d("2*x^2+3*x-7",-4,3); plot2d(0,>add,style="--"):
```


```text
[x = -(sqrt(65)+3)/4, x = (sqrt(65)-3)/4]
1.26556443707    -2.76556443707
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img086.png)

Penjelasan: diskriminan D = 9 + 56 = 65 > 0, sehingga ada dua akar real, x = (-3 +- sqrt(65))/4, yaitu sekitar 1,2656 dan -2,7656. Grafik parabola memotong sumbu x tepat di kedua titik tersebut (titik merah).

Soal 4. Persamaan pangkat tiga.


```text
% Soal 4: Selesaikan x^3-6x^2+11x-6=0.
>&solve(x^3-6*x^2+11*x-6=0,x)
>$&factor(x^3-6*x^2+11*x-6)
```


```text
[x = 1, x = 2, x = 3]
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img087.jpeg)

Penjelasan: dengan mencoba x = 1 diperoleh 1 - 6 + 11 - 6 = 0, sehingga (x-1) adalah faktor. Pembagian polinomial menghasilkan x^2 - 5x + 6 = (x-2)(x-3). Jadi akarnya 1, 2, dan 3.

Soal 5. Persamaan rasional.


```text
% Soal 5: Selesaikan \dfrac{1}{x}+\dfrac{1}{x+2}=\dfrac{3}{4}.
>&solve(1/x+1/(x+2)=3/4,x)
```


```text
[x = -4/3, x = 2]
```

Penjelasan: kalikan kedua ruas dengan 4x(x+2) sehingga 4(2x+2) = 3x(x+2), yaitu 3x^2 - 2x - 8 = 0 atau (3x+4)(x-2) = 0. Akarnya x = 2 dan x = -4/3; keduanya tidak membuat penyebut nol sehingga keduanya valid.

Soal 6. Persamaan dengan akar (perlu diperiksa akar palsu).


```text
% Soal 6: Selesaikan \sqrt{2x+3}=x.
>&solve(2*x+3=x^2,x)
>x=3; sqrt(2*x+3)-x
>x=-1; sqrt(2*x+3)-x
```


```text
[x = 3, x = -1]
0
2
```

Penjelasan: setelah kedua ruas dikuadratkan diperoleh x^2 - 2x - 3 = 0 dengan kandidat x = 3 dan x = -1. Pemeriksaan ke persamaan awal: untuk x = 3, sqrt(9) - 3 = 0 (benar); untuk x = -1, sqrt(1) - (-1) = 2 yang tidak nol, sehingga x = -1 adalah akar palsu. Satu-satunya solusi adalah x = 3.

Soal 7. Persamaan eksponen secara numerik.


```text
% Soal 7: Selesaikan 3^x=20.
>solve("3^x-20",2)
>log(20)/log(3)
```


```text
2.72683302786
2.72683302786
```

Penjelasan: dengan logaritma, x = ln 20 / ln 3 = 2,9957/1,0986 = 2,7268. Hasil solve() numerik (dari tebakan awal 2) sama dengan hasil rumus logaritma.

## Menyelesaikan Pertidaksamaan

Teori singkat. Pertidaksamaan diselesaikan dengan cara serupa persamaan, kecuali bahwa tanda pertidaksamaan berbalik jika kedua ruas dikalikan atau dibagi dengan bilangan negatif. Untuk bentuk kuadrat atau pecahan, cari dahulu titik-titik pembuat nol (pembilang dan penyebut), lalu uji tanda pada tiap selang. Untuk nilai mutlak berlaku:


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img088.jpeg)

Untuk menyelesaikan pertidaksamaan, EMT tidak akan dapat melakukannya, melainkan dengan bantuan Maxima, artinya secara eksak (simbolik). Perintah Maxima yang digunakan adalah fourier_elim(), yang harus dipanggil dengan perintah "load(fourier_elim)" terlebih dahulu.


```text
>&load(fourier_elim)
```


```text
        C:/Program Files/Euler x64/maxima/share/maxima/5.35.1/share/f\
ourier_elim/fourier_elim.lisp
```


```text
>$&fourier_elim([x^2 - 1>0],[x]) // x^2-1 > 0
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img089.png)


```text
>$&fourier_elim([x^2 - 1<0],[x]) // x^2-1 < 0
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img090.png)


```text
>$&fourier_elim([x^2 - 1 # 0],[x]) // x^-1 <> 0
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img091.png)


```text
>$&fourier_elim([x # 6],[x])
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img092.png)


```text
>$&fourier_elim([x < 1, x > 1],[x]) // tidak memiliki penyelesaian
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img093.png)


```text
>$&fourier_elim([minf < x, x < inf],[x]) // solusinya R
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img094.png)


```text
>$&fourier_elim([x^3 - 1 > 0],[x])
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img095.jpeg)


```text
>$&fourier_elim([cos(x) < 1/2],[x]) // ??? gagal
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img096.png)


```text
>
>$&fourier_elim([y-x < 5, x - y < 7, 10 < y],[x,y]) // sistem pertidaksamaan
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img097.png)


```text
>$&fourier_elim([y-x < 5, x - y < 7, 10 < y],[y,x])
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img098.png)


```text
>$&fourier_elim((x + y < 5) and (x - y >8),[x,y])
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img099.jpeg)


```text
>$&fourier_elim(((x + y < 5) and x < 1) or  (x - y >8),[x,y])
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img100.png)


```text
>&fourier_elim([max(x,y) > 6, x # 8, abs(y-1) > 12],[x,y])
```


```text
        [6 < x, x < 8, y < - 11] or [8 < x, y < - 11]
 or [x < 8, 13 < y] or [x = y, 13 < y] or [8 < x, x < y, 13 < y]
 or [y < x, 13 < y]
```


```text
>$&fourier_elim([(x+6)/(x-9) <= 6],[x])
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img101.png)

### Latihan D: Menyelesaikan Pertidaksamaan

Pertidaksamaan diselesaikan dengan fourier_elim() dari Maxima (perintah load(fourier_elim) sudah dijalankan di bagian sebelumnya).

Soal 1. Pertidaksamaan linear.


```text
% Soal 1: Selesaikan 3x-5 \le 2x+4.
>$&fourier_elim([3*x-5 <= 2*x+4],[x])
```


```text
[x <= 9]
```

Penjelasan: pindahkan suku x ke ruas kiri, sehingga x <= 9. Solusinya adalah selang (-tak hingga, 9].

Soal 2. Pertidaksamaan kuadrat, disertai grafik.


```text
% Soal 2: Selesaikan x^2-5x+6>0.
>$&fourier_elim([x^2-5*x+6>0],[x])
>aspect(1.5); plot2d("x^2-5*x+6",-1,5); plot2d(0,>add,style="--"):
```


```text
[x < 2] or [3 < x]
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img102.png)

Penjelasan: x^2 - 5x + 6 = (x-2)(x-3) bernilai positif di luar akar-akarnya. Pada grafik, bagian parabola yang berada di atas sumbu x (diarsir) adalah untuk x < 2 atau x > 3. Titik x = 2 dan x = 3 tidak termasuk (lingkaran kosong).

Soal 3. Pertidaksamaan nilai mutlak.


```text
% Soal 3: Selesaikan |2x-3|<7.
>$&fourier_elim([abs(2*x-3) < 7],[x])
```


```text
[-2 < x, x < 5]
```

Penjelasan: |2x - 3| < 7 setara dengan -7 < 2x - 3 < 7, yaitu -4 < 2x < 10, sehingga -2 < x < 5.

Soal 4. Pertidaksamaan rasional.


```text
% Soal 4: Selesaikan \dfrac{x+1}{x-2} \le 0.
>$&fourier_elim([(x+1)/(x-2) <= 0],[x])
```


```text
[x = -1] or [-1 < x, x < 2]
```

Penjelasan: titik pembuat nol adalah x = -1 (pembilang) dan x = 2 (penyebut). Hasil bagi negatif atau nol pada selang -1 <= x < 2. Titik x = 2 tidak termasuk karena membuat penyebut nol, sedangkan x = -1 termasuk karena hasil baginya 0.

Soal 5. Pertidaksamaan pangkat tiga.


```text
% Soal 5: Selesaikan x^3-4x \ge 0.
>$&fourier_elim([x^3-4*x >= 0],[x])
```


```text
[-2 <= x, x <= 0] or [2 <= x]
```

Penjelasan: x^3 - 4x = x(x-2)(x+2) dengan titik nol -2, 0, dan 2. Pengujian tanda memberikan nilai non- negatif pada [-2, 0] dan [2, tak hingga).

Soal 6. Sistem pertidaksamaan dengan dua peubah.


```text
% Soal 6: Tentukan daerah yang memenuhi 2x+y<8, x>0, dan y>0.
>$&fourier_elim([2*x+y<8, x>0, y>0],[x,y])
```


```text
[0 < x, x < (8-y)/2, 0 < y, y < 8]
```

Penjelasan: untuk setiap y antara 0 dan 8, nilai x harus berada di antara 0 dan (8 - y)/2. Daerahnya berupa segitiga di kuadran pertama yang dibatasi sumbu x, sumbu y, dan garis 2x + y = 8, dengan titik sudut (0,0), (4,0), dan (0,8).

## Bahasa Matriks

Teori singkat. Matriks adalah susunan bilangan dalam baris dan kolom. Dua matriks berukuran sama dapat dijumlahkan elemen demi elemen. Perkalian matriks AB terdefinisi jika banyak kolom A sama dengan banyak baris B, dengan elemen ke-(i,j) berupa hasil kali dalam baris ke-i dari A dan kolom ke-j dari B. Perkalian matriks umumnya tidak komutatif. Di EMT, perkalian matriks ditulis dengan titik (A.B), sedangkan A*B adalah perkalian elemen demi elemen.


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img103.png)

Dokumentasi inti EMT memuat pembahasan rinci tentang bahasa matriks Euler.

Vektor dan matriks dimasukkan dengan tanda kurung siku, elemen dipisahkan dengan koma, dan baris dipisahkan dengan titik koma.


```text
>A=[1,2;3,4]
```


```text
            1             2
            3             4
```

Perkalian matriks dinyatakan dengan titik.


```text
>b=[3;4]
```


```text
            3
            4
```


```text
>b' // transpose b
```


```text
[3,  4]
```


```text
>inv(A) //inverse A
```


```text
           -2             1
          1.5          -0.5
```


```text
>A.b //perkalian matriks
```


```text
           11
           25
```


```text
>A.inv(A)
```


```text
            1             0
            0             1
```

Inti dari bahasa matriks adalah bahwa semua fungsi dan operator bekerja elemen demi elemen.


```text
>A.A
```


```text
            7            10
           15            22
```


```text
>A^2 //perpangkatan elemen2 A
```


```text
            1             4
            9            16
```


```text
>A.A.A
```


```text
           37            54
           81           118
```


```text
>power(A,3) //perpangkatan matriks
```


```text
           37            54
           81           118
```


```text
>A/A //pembagian elemen-elemen matriks yang seletak
```


```text
            1             1
            1             1
```


```text
>A/b //pembagian elemen2 A oleh elemen2 b kolom demi kolom (karena b vektor
kolom)
```


```text
     0.333333      0.666667
```


```text
         0.75             1
```


```text
>A\b // hasilkali invers A dan b, A^(-1)b
```


```text
           -2
          2.5
```


```text
>inv(A).b
```


```text
           -2
          2.5
```


```text
>A\A   //A^(-1)A
```


```text
            1             0
            0             1
```


```text
>inv(A).A
```


```text
            1             0
            0             1
```


```text
>A*A //perkalin elemen-elemen matriks seletak
```


```text
            1             4
            9            16
```

Ini bukan perkalian matriks, melainkan perkalian elemen demi elemen. Hal yang sama berlaku untuk vektor.


```text
>b^2 // perpangkatan elemen-elemen matriks/vektor
```


```text
            9
           16
```

Jika salah satu operan berupa vektor atau skalar, operan tersebut diperluas dengan cara yang wajar.


```text
>2*A
```


```text
            2             4
            6             8
```

Misalnya, jika operannya vektor kolom, elemen-elemennya diterapkan pada semua baris A.


```text
>[1,2]*A
```


```text
            1             4
            3             8
```

Jika operannya vektor baris, vektor tersebut diterapkan pada semua kolom A.


```text
>A*[2,3]
```


```text
            2             6
            6            12
```

Kita dapat membayangkan perkalian ini seolah-olah vektor baris v diduplikasi hingga membentuk matriks yang berukuran sama dengan A.


```text
>dup([1,2],2) // dup: menduplikasi/menggandakan vektor [1,2] sebanyak 2 kali
(baris)
```


```text
            1             2
            1             2
```


```text
>A*dup([1,2],2)
```


```text
            1             4
            3             8
```

Hal ini juga berlaku untuk dua vektor yang satu berupa vektor baris dan yang lain vektor kolom. Kita hitung i*j untuk i,j dari 1 sampai 5. Triknya adalah mengalikan 1:5 dengan transposnya. Bahasa matriks Euler otomatis membuat tabel nilai.


```text
>(1:5)*(1:5)' // hasilkali elemen-elemen vektor baris dan vektor kolom
```


```text
            1             2             3             4             5
            2             4             6             8            10
            3             6             9            12            15
            4             8            12            16            20
            5            10            15            20            25
```

Sekali lagi, ingat bahwa ini bukan perkalian matriks!


```text
>(1:5).(1:5)' // hasilkali vektor baris dan vektor kolom
```


```text
55
```


```text
>sum((1:5)*(1:5)) // sama hasilnya
```


```text
55
```

Bahkan operator seperti < atau == bekerja dengan cara yang sama.


```text
>(1:10)<6 // menguji elemen-elemen yang kurang dari 6
```


```text
[1,  1,  1,  1,  1,  0,  0,  0,  0,  0]
```

Misalnya, kita dapat menghitung banyaknya elemen yang memenuhi kondisi tertentu dengan fungsi sum().


```text
>sum((1:10)<6) // banyak elemen yang kurang dari 6
```


```text
5
```

Euler memiliki operator perbandingan, seperti "==", yang memeriksa kesamaan.

Kita memperoleh vektor berisi 0 dan 1, dengan 1 menyatakan benar.


```text
>t=(1:10)^2; t==25 //menguji elemen2 t yang sama dengan 25 (hanya ada 1)
```


```text
[0,  0,  0,  0,  1,  0,  0,  0,  0,  0]
```

Dari vektor semacam itu, "nonzeros" memilih elemen-elemen yang tidak nol.

Dalam hal ini, kita memperoleh indeks semua elemen yang lebih besar dari 50.


```text
>nonzeros(t>50) //indeks elemen2 t yang lebih besar daripada 50
```


```text
[8,  9,  10]
```

Tentu saja, kita dapat menggunakan vektor indeks ini untuk mendapatkan nilai-nilai yang bersesuaian di t.


```text
>t[nonzeros(t>50)] //elemen2 t yang lebih besar daripada 50
```


```text
[64,  81,  100]
```

Sebagai contoh, mari kita cari semua kuadrat dari bilangan 1 sampai 1000 yang bersisa 5 modulo 11 dan bersisa 3 modulo 13.


```text
>t=1:1000; nonzeros(mod(t^2,11)==5 && mod(t^2,13)==3)
```


```text
[4,  48,  95,  139,  147,  191,  238,  282,  290,  334,  381,  425,
433,  477,  524,  568,  576,  620,  667,  711,  719,  763,  810,  854,
```


```text
862,  906,  953,  997]
```

EMT tidak sepenuhnya efektif untuk perhitungan bilangan bulat. EMT menggunakan bilangan titik mengambang berpresisi ganda secara internal. Meskipun demikian, EMT sering kali sangat berguna.

Kita dapat memeriksa kebilangan-primaan. Mari kita cari tahu berapa banyak kuadrat ditambah 1 yang merupakan bilangan prima.


```text
>t=1:1000; length(nonzeros(isprime(t^2+1)))
```


```text
112
```

Fungsi nonzeros() hanya bekerja untuk vektor. Untuk matriks, tersedia mnonzeros().


```text
>seed(2); A=random(3,4)
```


```text
     0.765761      0.401188      0.406347      0.267829
      0.13673      0.390567      0.495975      0.952814
     0.548138      0.006085      0.444255      0.539246
```

Fungsi ini mengembalikan indeks elemen-elemen yang bukan nol.


```text
>k=mnonzeros(A<0.4) //indeks elemen2 A yang kurang dari 0,4
```


```text
            1             4
            2             1
            2             2
            3             2
```

Indeks-indeks ini dapat digunakan untuk mengubah elemen-elemen tersebut menjadi nilai tertentu.


```text
>mset(A,k,0) //mengganti elemen2 suatu matriks pada indeks tertentu
```


```text
     0.765761      0.401188      0.406347             0
            0             0      0.495975      0.952814
     0.548138             0      0.444255      0.539246
```

Fungsi mset() juga dapat mengisi elemen pada indeks tertentu dengan entri-entri dari matriks lain.


```text
>mset(A,k,-random(size(A)))
```


```text
     0.765761      0.401188      0.406347     -0.126917
    -0.122404     -0.691673      0.495975      0.952814
     0.548138     -0.483902      0.444255      0.539246
```

Dan elemen-elemen tersebut dapat diambil sebagai sebuah vektor.


```text
>mget(A,k)
```


```text
[0.267829,  0.13673,  0.390567,  0.006085]
```

Fungsi lain yang berguna adalah extrema, yang mengembalikan nilai minimum dan maksimum pada setiap baris matriks beserta posisinya.


```text
>ex=extrema(A)
```


```text
     0.267829             4      0.765761             1
      0.13673             1      0.952814             4
     0.006085             2      0.548138             1
```

Kita dapat menggunakannya untuk mengambil nilai maksimum pada setiap baris.


```text
>ex[,3]'
```


```text
[0.765761,  0.952814,  0.548138]
```

Tentu saja ini sama dengan fungsi max().


```text
>max(A)'
```


```text
[0.765761,  0.952814,  0.548138]
```

Namun dengan mget(), kita dapat mengambil indeks tersebut dan menggunakan informasi itu untuk mengambil elemen pada posisi yang sama dari matriks lain.


```text
>j=(1:rows(A))'|ex[,4], mget(-A,j)
```


```text
            1             1
            2             4
            3             1
[-0.765761,  -0.952814,  -0.548138]
```

## Fungsi Matriks Lainnya (Membangun Matriks)

Untuk membangun matriks, kita dapat menumpuk satu matriks di atas matriks lain. Jika jumlah kolomnya tidak sama, matriks yang lebih pendek akan diisi dengan 0.


```text
>v=1:3; v_v
```


```text
            1             2             3
            1             2             3
```

Demikian pula, kita dapat menempelkan satu matriks di samping matriks lain jika keduanya memiliki jumlah baris yang sama.


```text
>A=random(3,4); A|v'
```


```text
     0.032444     0.0534171      0.595713      0.564454             1
      0.83916      0.175552      0.396988       0.83514             2
    0.0257573      0.658585      0.629832      0.770895             3
```

Jika jumlah barisnya tidak sama, matriks yang lebih pendek diisi dengan 0.

Ada pengecualian untuk aturan ini. Bilangan real yang ditempelkan pada matriks akan dipakai sebagai kolom yang seluruhnya berisi bilangan real tersebut.


```text
>A|1
```


```text
     0.032444     0.0534171      0.595713      0.564454             1
      0.83916      0.175552      0.396988       0.83514             1
    0.0257573      0.658585      0.629832      0.770895             1
```

Kita dapat membuat matriks dari vektor-vektor baris dan kolom.


```text
>[v;v]
```


```text
            1             2             3
            1             2             3
```


```text
>[v',v']
```


```text
            1             1
            2             2
            3             3
```

Tujuan utamanya adalah menafsirkan vektor ekspresi sebagai vektor kolom.


```text
>"[x,x^2]"(v')
```


```text
            1             1
            2             4
            3             9
```

Untuk mendapatkan ukuran A, kita dapat menggunakan fungsi-fungsi berikut.


```text
>C=zeros(2,4); rows(C), cols(C), size(C), length(C)
```


```text
2
4
[2,  4]
4
```

Untuk vektor, tersedia length().


```text
>length(2:10)
```


```text
9
```

Ada banyak fungsi lain yang menghasilkan matriks.


```text
>ones(2,2)
```


```text
            1             1
            1             1
```

Ini juga dapat digunakan dengan satu parameter. Untuk mendapatkan vektor dengan bilangan selain 1, gunakan cara berikut.


```text
>ones(5)*6
```


```text
[6,  6,  6,  6,  6]
```

Matriks bilangan acak juga dapat dibuat dengan random (distribusi seragam) atau normal (distribusi Gauß).


```text
>random(2,2)
```


```text
      0.66566      0.831835
        0.977      0.544258
```

Berikut fungsi lain yang berguna, yang menyusun ulang elemen-elemen suatu matriks menjadi matriks lain.


```text
>redim(1:9,3,3) // menyusun elemen2 1, 2, 3, ..., 9 ke bentuk matriks 3x3
```


```text
            1             2             3
            4             5             6
            7             8             9
```

Dengan fungsi berikut, kita dapat menggunakan ini bersama fungsi dup untuk menulis fungsi rep(), yang mengulang suatu vektor sebanyak n kali.


```text
>function rep(v,n) := redim(dup(v,n),1,n*cols(v))
```

Mari kita uji.


```text
>rep(1:3,5)
```


```text
[1,  2,  3,  1,  2,  3,  1,  2,  3,  1,  2,  3,  1,  2,  3]
```

Fungsi multdup() menduplikasi elemen-elemen suatu vektor.


```text
>multdup(1:3,5), multdup(1:3,[2,3,2])
```


```text
[1,  1,  1,  1,  1,  2,  2,  2,  2,  2,  3,  3,  3,  3,  3]
[1,  1,  2,  2,  2,  3,  3]
```

Fungsi flipx() dan flipy() membalik urutan baris atau kolom suatu matriks. Artinya, fungsi flipx() membalik secara horizontal.


```text
>flipx(1:5) //membalik elemen2 vektor baris
```


```text
[5,  4,  3,  2,  1]
```

Untuk rotasi, Euler memiliki rotleft() dan rotright().


```text
>rotleft(1:5) // memutar elemen2 vektor baris
```


```text
[2,  3,  4,  5,  1]
```

Fungsi khusus drop(v,i) menghapus elemen-elemen dengan indeks i dari vektor v.


```text
>drop(10:20,3)
```


```text
[10,  11,  13,  14,  15,  16,  17,  18,  19,  20]
```

Perhatikan bahwa vektor i pada drop(v,i) merujuk pada indeks elemen di v, bukan nilai elemennya. Jika Anda ingin menghapus elemen berdasarkan nilai, Anda perlu menemukan elemen tersebut terlebih dahulu. Fungsi indexof(v,x) dapat digunakan untuk mencari elemen x dalam vektor terurut v.


```text
>v=primes(50), i=indexof(v,10:20), drop(v,i)
```


```text
[2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47]
[0,  5,  0,  6,  0,  0,  0,  7,  0,  8,  0]
[2,  3,  5,  7,  23,  29,  31,  37,  41,  43,  47]
```

Seperti terlihat, tidak masalah menyertakan indeks di luar jangkauan (seperti 0), indeks ganda, atau indeks yang tidak terurut.


```text
>drop(1:10,shuffle([0,0,5,5,7,12,12]))
```


```text
[1,  2,  3,  4,  6,  8,  9,  10]
```

Ada beberapa fungsi khusus untuk mengatur diagonal atau membuat matriks diagonal.

Kita mulai dengan matriks identitas.


```text
>A=id(5) // matriks identitas 5x5
```


```text
            1             0             0             0             0
            0             1             0             0             0
            0             0             1             0             0
            0             0             0             1             0
            0             0             0             0             1
```

Kemudian kita atur diagonal bawah (-1) menjadi 1:4.


```text
>setdiag(A,-1,1:4) //mengganti diagonal di bawah diagonal utama
```


```text
            1             0             0             0             0
            1             1             0             0             0
            0             2             1             0             0
            0             0             3             1             0
            0             0             0             4             1
```

Perhatikan bahwa kita tidak mengubah matriks A. Kita memperoleh matriks baru sebagai hasil setdiag().

Berikut fungsi yang mengembalikan matriks tridiagonal.


```text
>function tridiag (n,a,b,c) := setdiag(setdiag(b*id(n),1,c),-1,a); ...
>tridiag(5,1,2,3)
```


```text
            2             3             0             0             0
            1             2             3             0             0
            0             1             2             3             0
            0             0             1             2             3
            0             0             0             1             2
```

Diagonal suatu matriks juga dapat diambil dari matriks tersebut. Untuk memperagakannya, kita susun ulang vektor 1:9 menjadi matriks 3x3.


```text
>A=redim(1:9,3,3)
```


```text
            1             2             3
            4             5             6
            7             8             9
```

Sekarang kita dapat mengambil diagonalnya.


```text
>d=getdiag(A,0)
```


```text
[1,  5,  9]
```

Misalnya, kita dapat membagi matriks dengan diagonalnya. Bahasa matriks menjamin bahwa vektor kolom d diterapkan pada matriks baris demi baris.


```text
>fraction A/d'
```


```text
        1         2         3
      4/5         1       6/5
      7/9       8/9         1
```

## Vektorisasi

Hampir semua fungsi di Euler juga bekerja untuk masukan berupa matriks dan vektor, selama hal itu masuk akal.

Misalnya, fungsi sqrt() menghitung akar kuadrat dari semua elemen vektor atau matriks.


```text
>sqrt(1:3)
```


```text
[1,  1.41421,  1.73205]
```

Dengan demikian, Anda dapat dengan mudah membuat tabel nilai. Ini adalah salah satu cara untuk menggambar grafik fungsi (cara lainnya menggunakan ekspresi).


```text
>x=1:0.01:5; y=log(x)/x^2; // terlalu panjang untuk ditampikan
```

Dengan ini dan operator titik dua a:delta:b, vektor nilai fungsi dapat dibuat dengan mudah.

Pada contoh berikut, kita membuat vektor nilai t[i] dengan jarak 0.1 dari -1 sampai 1. Kemudian kita membuat vektor nilai fungsi


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img104.png)


```text
>t=-1:0.1:1; s=t^3-t
```


```text
[0,  0.171,  0.288,  0.357,  0.384,  0.375,  0.336,  0.273,  0.192,
0.099,  0,  -0.099,  -0.192,  -0.273,  -0.336,  -0.375,  -0.384,
-0.357,  -0.288,  -0.171,  0]
```

EMT memperluas operator untuk skalar, vektor, dan matriks dengan cara yang wajar.

Misalnya, vektor kolom dikali vektor baris diperluas menjadi matriks jika suatu operator diterapkan. Pada contoh berikut, v' adalah vektor yang ditranspos (vektor kolom).


```text
>shortest (1:5)*(1:5)'
```


```text
     1      2      3      4      5
     2      4      6      8     10
     3      6      9     12     15
     4      8     12     16     20
     5     10     15     20     25
```

Perhatikan bahwa ini sangat berbeda dari perkalian matriks. Perkalian matriks dinyatakan dengan titik "." di EMT.


```text
>(1:5).(1:5)'
```


```text
55
```

Secara bawaan, vektor baris dicetak dalam format ringkas.


```text
>[1,2,3,4]
```


```text
[1,  2,  3,  4]
```

Untuk matriks, operator khusus . menyatakan perkalian matriks, dan A' menyatakan transpos. Matriks 1x1 dapat digunakan seperti bilangan real.


```text
>v:=[1,2]; v.v', %^2
```


```text
5
25
```

Untuk mentranspos matriks, kita menggunakan tanda apostrof.


```text
>v=1:4; v'
```


```text
            1
            2
            3
            4
```

Jadi kita dapat menghitung matriks A dikali vektor b.


```text
>A=[1,2,3,4;5,6,7,8]; A.v'
```


```text
           30
           70
```

Perhatikan bahwa v masih berupa vektor baris. Jadi v'.v berbeda dari v.v'.


```text
>v'.v
```


```text
            1             2             3             4
            2             4             6             8
            3             6             9            12
            4             8            12            16
```

v.v' menghitung kuadrat norma v untuk vektor baris v. Hasilnya berupa vektor 1x1, yang bekerja seperti bilangan real.


```text
>v.v'
```


```text
30
```

Ada pula fungsi norm (bersama banyak fungsi Aljabar Linear lainnya).


```text
>norm(v)^2
```


```text
30
```

Operator dan fungsi mengikuti bahasa matriks Euler.

Berikut ringkasan aturannya.

- Fungsi yang diterapkan pada vektor atau matriks diterapkan pada setiap elemen.
- Operator yang bekerja pada dua matriks berukuran sama diterapkan secara berpasangan pada elemen-elemen kedua matriks.
- Jika kedua matriks memiliki dimensi berbeda, keduanya diperluas dengan cara yang masuk akal sehingga berukuran sama. Misalnya, nilai skalar dikali vektor mengalikan nilai tersebut dengan setiap elemen vektor. Atau matriks dikali vektor (dengan *, bukan .) memperluas vektor ke ukuran matriks dengan menduplikasinya.
Berikut kasus sederhana dengan operator ^.


```text
>[1,2,3]^2
```


```text
[1,  4,  9]
```

Berikut kasus yang lebih rumit. Vektor baris dikali vektor kolom memperluas keduanya dengan duplikasi.


```text
>v:=[1,2,3]; v*v'
```


```text
            1             2             3
            2             4             6
            3             6             9
```

Perhatikan bahwa hasil kali skalar menggunakan perkalian matriks, bukan *!


```text
>v.v'
```


```text
14
```

Ada banyak fungsi untuk matriks. Berikut daftar singkatnya. Anda sebaiknya membaca dokumentasi untuk informasi lebih lanjut tentang perintah-perintah ini.

- sum,prod menghitung jumlah dan hasil kali pada baris-baris
- cumsum,cumprod melakukan hal yang sama secara kumulatif
- menghitung nilai ekstrem pada setiap baris
- extrema mengembalikan vektor berisi informasi ekstrem
- diag(A,i) mengembalikan diagonal ke-i
- setdiag(A,i,v) mengatur diagonal ke-i
- id(n) matriks identitas
- det(A) determinan
- charpoly(A) polinomial karakteristik
- eigenvalues(A) nilai eigen

```text
>v*v, sum(v*v), cumsum(v*v)
```


```text
[1,  4,  9]
14
[1,  5,  14]
```

Operator : menghasilkan vektor baris dengan jarak sama, secara opsional dengan ukuran langkah.


```text
>1:4, 1:2:10
```


```text
[1,  2,  3,  4]
[1,  3,  5,  7,  9]
```

Untuk menggabungkan matriks dan vektor tersedia operator "|" dan "_".


```text
>[1,2,3]|[4,5], [1,2,3]_1
```


```text
[1,  2,  3,  4,  5]
            1             2             3
            1             1             1
```

Elemen matriks dirujuk dengan "A[i,j]".


```text
>A:=[1,2,3;4,5,6;7,8,9]; A[2,3]
```


```text
6
```

Untuk vektor baris atau kolom, v[i] adalah elemen ke-i dari vektor. Untuk matriks, ini mengembalikan seluruh baris ke-i dari matriks.


```text
>v:=[2,4,6,8]; v[3], A[3]
```


```text
6
[7,  8,  9]
```

Indeks juga dapat berupa vektor baris berisi indeks. Tanda : menyatakan semua indeks.


```text
>v[1:2], A[:,2]
```


```text
[2,  4]
            2
            5
            8
```

Bentuk singkat untuk : adalah dengan menghilangkan indeksnya sama sekali.


```text
>A[,2:3]
```


```text
            2             3
            5             6
            8             9
```

Untuk keperluan vektorisasi, elemen-elemen matriks dapat diakses seolah-olah matriks itu vektor.


```text
>A{4}
```


```text
4
```

Matriks juga dapat diratakan (flatten) dengan fungsi redim(). Hal ini diimplementasikan pada fungsi flatten().


```text
>redim(A,1,prod(size(A))), flatten(A)
```


```text
[1,  2,  3,  4,  5,  6,  7,  8,  9]
[1,  2,  3,  4,  5,  6,  7,  8,  9]
```

Untuk memakai matriks sebagai tabel, mari kita atur ulang ke format bawaan, lalu hitung tabel nilai sinus dan kosinus. Perhatikan bahwa sudut secara bawaan dalam radian.


```text
>defformat; w=0°:45°:360°; w=w'; deg(w)
```


```text
            0
           45
           90
          135
          180
          225
          270
          315
```


```text
          360
```

Sekarang kita tambahkan kolom ke sebuah matriks.


```text
>M = deg(w)|w|cos(w)|sin(w)
```


```text
            0             0             1             0
           45      0.785398      0.707107      0.707107
           90        1.5708             0             1
          135       2.35619     -0.707107      0.707107
          180       3.14159            -1             0
          225       3.92699     -0.707107     -0.707107
          270       4.71239             0            -1
          315       5.49779      0.707107     -0.707107
          360       6.28319             1             0
```

Dengan bahasa matriks, kita dapat membuat beberapa tabel dari beberapa fungsi sekaligus.

Pada contoh berikut, kita hitung t[j]^i untuk i dari 1 sampai n. Kita memperoleh matriks yang setiap barisnya merupakan tabel t^i untuk satu nilai i. Artinya, matriks tersebut memiliki elemen-elemen

Fungsi yang tidak bekerja untuk masukan vektor perlu "divektorisasi". Hal ini dapat dicapai dengan kata kunci "map" pada definisi fungsi. Dengan demikian fungsi akan dievaluasi untuk setiap elemen parameter vektor.

Integral numerik integrate() hanya bekerja untuk batas interval skalar. Jadi kita perlu memvektorisasinya.


```text
>function map f(x) := integrate("x^x",1,x)
```

Kata kunci "map" memvektorisasi fungsi. Sekarang fungsi bekerja untuk vektor bilangan.


```text
>f([1:5])
```


```text
[0,  2.05045,  13.7251,  113.336,  1241.03]
```

## Submatriks dan Elemen Matriks

Untuk mengakses elemen matriks, gunakan notasi kurung siku.


```text
>A=[1,2,3;4,5,6;7,8,9], A[2,2]
```


```text
            1             2             3
            4             5             6
            7             8             9
5
```

Kita dapat mengakses satu baris penuh dari matriks.


```text
>A[2]
```


```text
[4,  5,  6]
```

Pada vektor baris atau kolom, ini mengembalikan satu elemen vektor.


```text
>v=1:3; v[2]
```


```text
2
```

Untuk memastikan Anda mendapatkan baris pertama dari matriks 1xn maupun mxn, tentukan semua kolom dengan indeks kedua yang dikosongkan.


```text
>A[2,]
```


```text
[4,  5,  6]
```

Jika indeksnya berupa vektor indeks, Euler akan mengembalikan baris-baris matriks yang bersesuaian.

Di sini kita menginginkan baris pertama dan kedua dari A.


```text
>A[[1,2]]
```


```text
            1             2             3
            4             5             6
```

Kita bahkan dapat mengurutkan ulang A menggunakan vektor indeks. Tepatnya, di sini kita tidak mengubah A, melainkan menghitung versi A yang telah diurutkan ulang.


```text
>A[[3,2,1]]
```


```text
            7             8             9
            4             5             6
            1             2             3
```

Trik indeks ini juga berlaku untuk kolom.

Contoh ini memilih semua baris A serta kolom kedua dan ketiga.


```text
>A[1:3,2:3]
```


```text
            2             3
            5             6
            8             9
```

Sebagai singkatan, ":" menyatakan semua indeks baris atau kolom.


```text
>A[:,3]
```


```text
            3
            6
            9
```

Sebagai alternatif, kosongkan indeks pertama.


```text
>A[,2:3]
```


```text
            2             3
            5             6
            8             9
```

Kita juga dapat mengambil baris terakhir A.


```text
>A[-1]
```


```text
[7,  8,  9]
```

Sekarang mari kita ubah elemen-elemen A dengan memberikan suatu nilai pada submatriks A. Ini benar- benar mengubah matriks A yang tersimpan.


```text
>A[1,1]=4
```


```text
            4             2             3
            4             5             6
            7             8             9
```

Kita juga dapat memberikan nilai pada satu baris A.


```text
>A[1]=[-1,-1,-1]
```


```text
           -1            -1            -1
            4             5             6
            7             8             9
```

Kita bahkan dapat memberikan nilai pada submatriks jika ukurannya sesuai.


```text
>A[1:2,1:2]=[5,6;7,8]
```


```text
            5             6            -1
            7             8             6
            7             8             9
```

Selain itu, beberapa jalan pintas (shortcut) diperbolehkan.


```text
>A[1:2,1:2]=0
```


```text
            0             0            -1
            0             0             6
            7             8             9
```

Peringatan: indeks di luar batas mengembalikan matriks kosong atau pesan kesalahan, tergantung pengaturan sistem. Nilai bawaannya adalah pesan kesalahan. Namun ingat bahwa indeks negatif dapat digunakan untuk mengakses elemen matriks dengan menghitung dari belakang.


```text
>A[4]
```


```text
Row index 4 out of bounds!
Error in:
A[4] ...
    ^
```

## Mengurutkan dan Mengacak

Fungsi sort() mengurutkan vektor baris.


```text
>sort([5,6,4,8,1,9])
```


```text
[1,  4,  5,  6,  8,  9]
```

Sering kali kita perlu mengetahui indeks vektor yang telah terurut pada vektor aslinya. Hal ini dapat digunakan untuk mengurutkan ulang vektor lain dengan cara yang sama.

Mari kita acak sebuah vektor.


```text
>v=shuffle(1:10)
```


```text
[4,  5,  10,  6,  8,  9,  1,  7,  2,  3]
```

Indeks tersebut memuat urutan yang tepat dari v.


```text
>{vs,ind}=sort(v); v[ind]
```


```text
[1,  2,  3,  4,  5,  6,  7,  8,  9,  10]
```

Hal ini juga berlaku untuk vektor string.


```text
>s=["a","d","e","a","aa","e"]
```


```text
a
d
e
a
aa
e
```


```text
>{ss,ind}=sort(s); ss
```


```text
a
a
aa
d
e
e
```

Seperti terlihat, posisi entri ganda agak acak.


```text
>ind
```


```text
[4,  1,  5,  2,  6,  3]
```

Fungsi unique mengembalikan daftar terurut dari elemen-elemen unik suatu vektor.


```text
>intrandom(1,10,10), unique(%)
```


```text
[4,  4,  9,  2,  6,  5,  10,  6,  5,  1]
[1,  2,  4,  5,  6,  9,  10]
```

Hal ini juga berlaku untuk vektor string.


```text
>unique(s)
```


```text
a
aa
d
e
```

### Latihan E: Matriks dan Vektor

Misalkan A = [1 2; 3 4] dan B = [0 1; -1 2].

Soal 1. Perkalian matriks dan perkalian elemen demi elemen.


```text
% Soal 1: Hitung AB dan bandingkan dengan A*B (elemen demi elemen).
>A=[1,2;3,4]; B=[0,1;-1,2];
>A.B
>A*B
```


```text
          -2             5
          -4            11
           0             2
          -3             8
```

Penjelasan: pada perkalian matriks, elemen (1,1) = 1(0) + 2(-1) = -2, elemen (1,2) = 1(1) + 2(2) = 5, dan seterusnya sehingga AB = [-2 5; -4 11]. Perkalian dengan * di EMT hanya mengalikan elemen yang bersesuaian, sehingga hasilnya [0 2; -3 8]. Keduanya berbeda.

Soal 2. Penjumlahan, transpos, dan perkalian skalar.


```text
% Soal 2: Hitung A+2B dan A'.
>A+2*B
>A'
```


```text
           1             4
           1             8
           1             3
           2             4
```

Penjelasan: A + 2B = [1+0, 2+2; 3-2, 4+4] = [1 4; 1 8]. Transpos A' menukar baris dan kolom sehingga A' = [1 3; 2 4].

Soal 3. Perkalian vektor dan norma.


```text
% Soal 3: Untuk v=(1,2,3,4,5), hitung v\cdot v^T, jumlah kuadrat, dan norma
v.
>v=1:5; v.v'
>sum(v^2), norm(v)
```


```text
55
55
7.41619848710
```

Penjelasan: v.v' adalah hasil kali dalam v dengan dirinya sendiri, yaitu 1 + 4 + 9 + 16 + 25 = 55, sama dengan sum(v^2). Norma v adalah akar kuadratnya, sqrt(55) = 7,4162.

Soal 4. Tabel perkalian dengan bahasa matriks.


```text
% Soal 4: Buat tabel perkalian i x j untuk i,j=1,...,4.
>(1:4)'*(1:4)
```


```text
           1             2             3             4
           2             4             6             8
           3             6             9            12
```


```text
           4             8            12            16
```

Penjelasan: vektor kolom (1:4)' dikalikan dengan * pada vektor baris 1:4 diperluas oleh bahasa matriks menjadi tabel 4 x 4 yang elemen (i,j)-nya adalah i x j, tanpa perulangan.

Soal 5. Menyambung matriks.


```text
% Soal 5: Sambungkan A dan B secara horizontal dan vertikal.
>A|B
>A_B
```


```text
           1             2             0             1
           3             4            -1             2
           1             2
           3             4
           0             1
          -1             2
```

Penjelasan: operator | menempelkan B di samping A (matriks 2 x 4), sedangkan operator _ menumpuk B di bawah A (matriks 4 x 2).

Soal 6. Submatriks dan jumlah baris.


```text
% Soal 6: Untuk M=[16 2 3 13; 5 11 10 8; 9 7 6 12; 4 14 15 1], ambil M[2,3],
submatriks baris 1-2 kolom 2-3, dan jumlah tiap baris.
>M=[16,2,3,13;5,11,10,8;9,7,6,12;4,14,15,1];
>M[2,3]
>M[1:2,2:3]
>sum(M)'
```


```text
10
           2             3
          11            10
          34
          34
          34
          34
```

Penjelasan: M[2,3] adalah elemen baris ke-2 kolom ke-3 yaitu 10. Submatriks M[1:2,2:3] adalah [2 3; 11 10]. Fungsi sum(M) menjumlahkan tiap baris, dan karena M adalah kuadrat ajaib (magic square) setiap baris berjumlah 34.

## Aljabar Linear

Teori singkat. Sistem persamaan linear dapat ditulis sebagai Ax = b. Jika determinan A tidak nol, A mempunyai invers dan solusinya tunggal, yaitu x = A^(-1) b. Jika determinannya nol, sistem tidak mempunyai solusi atau mempunyai tak hingga banyak solusi. Nilai eigen lambda dan vektor eigen v dari matriks persegi A memenuhi Av = lambda v, dengan lambda akar dari det(A - lambda I) = 0.


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img105.jpeg)

EMT memiliki banyak fungsi untuk menyelesaikan sistem linear, sistem jarang (sparse), atau masalah regresi.

Untuk sistem linear Ax=b, Anda dapat menggunakan algoritma Gauss, matriks invers, atau fit linear. Operator A\b menggunakan salah satu versi algoritma Gauss.


```text
>A=[1,2;3,4]; b=[5;6]; A\b
```


```text
           -4
          4.5
```

Sebagai contoh lain, kita bangkitkan matriks 200x200 beserta jumlah baris-barisnya. Kemudian kita selesaikan Ax=b menggunakan matriks invers. Kita ukur galatnya sebagai simpangan maksimum semua elemen dari 1, yang tentu saja merupakan solusi yang benar.


```text
>A=normal(200,200); b=sum(A); longest totalmax(abs(inv(A).b-1))
```


```text
  8.790745908981989e-13
```

Jika sistem tidak memiliki solusi, fit linear meminimumkan norma galat Ax-b.


```text
>A=[1,2,3;4,5,6;7,8,9]
```


```text
            1             2             3
            4             5             6
            7             8             9
```

Determinan matriks ini adalah 0.


```text
>det(A)
```


```text
0
```

## Matriks Simbolik

Maxima memiliki matriks simbolik. Tentu saja Maxima dapat digunakan untuk masalah aljabar linear sederhana semacam ini. Kita dapat mendefinisikan matriks untuk Euler dan Maxima dengan &:=, lalu menggunakannya dalam ekspresi simbolik. Bentuk [...] yang biasa untuk mendefinisikan matriks dapat digunakan di Euler untuk mendefinisikan matriks simbolik.


```text
>A &= [a,1,1;1,a,1;1,1,a]; $A
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img106.jpeg)


```text
>$&det(A), $&factor(%)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img107.jpeg)


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img108.jpeg)


```text
>$&invert(A) with a=0
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img109.jpeg)


```text
>A &= [1,a;b,2]; $A
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img110.jpeg)

Seperti semua variabel simbolik, matriks-matriks ini dapat digunakan dalam ekspresi simbolik lainnya.


```text
>$&det(A-x*ident(2)), $&solve(%,x)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img111.png)


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img112.jpeg)

Nilai eigen juga dapat dihitung secara otomatis. Hasilnya berupa vektor dengan dua vektor, yaitu nilai eigen dan multiplisitasnya.


```text
>$&eigenvalues([a,1;1,a])
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img113.png)

Untuk mengambil vektor eigen tertentu diperlukan pengindeksan yang cermat.


```text
>$&eigenvectors([a,1;1,a]), &%[2][1][1]
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img114.png)


```text
                               [1, - 1]
```

Matriks simbolik dapat dievaluasi secara numerik di Euler seperti ekspresi simbolik lainnya.


```text
>A(a=4,b=5)
```


```text
            1             4
            5             2
```

Pada ekspresi simbolik, gunakan with.


```text
>$&A with [a=4,b=5]
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img115.jpeg)

Akses ke baris matriks simbolik bekerja seperti pada matriks numerik.


```text
>$&A[1]
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img116.png)

Ekspresi simbolik dapat memuat penugasan. Dan itu mengubah matriks A.


```text
>&A[1,1]:=t+1; $&A
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img117.jpeg)

Ada fungsi simbolik di Maxima untuk membuat vektor dan matriks. Untuk itu, lihat dokumentasi Maxima atau tutorial tentang Maxima di EMT.


```text
>v &= makelist(1/(i+j),i,1,3); $v
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img118.jpeg)


```text
>B &:= [1,2;3,4]; $B, $&invert(B)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img119.jpeg)


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img120.jpeg)

Hasilnya dapat dievaluasi secara numerik di Euler. Untuk informasi lebih lanjut tentang Maxima, lihat pengantar Maxima.


```text
>$&invert(B)()
```


```text
           -2             1
          1.5          -0.5
```

Euler juga memiliki fungsi xinv() yang andal, yang berusaha lebih keras dan memberi hasil yang lebih eksak.

Perhatikan bahwa dengan &:=, matriks B telah didefinisikan sebagai simbolik pada ekspresi simbolik dan sebagai numerik pada ekspresi numerik. Jadi kita dapat menggunakannya di sini.


```text
>longest B.xinv(B)
```


```text
                      1                       0
                      0                       1
```

Misalnya, nilai eigen A dapat dihitung secara numerik.


```text
>A=[1,2,3;4,5,6;7,8,9]; real(eigenvalues(A))
```


```text
[16.1168,  -1.11684,  0]
```

Atau secara simbolik. Lihat tutorial tentang Maxima untuk rinciannya.


```text
>$&eigenvalues(@A)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img121.jpeg)

## Nilai Numerik dalam Ekspresi Simbolik

Ekspresi simbolik hanyalah string yang berisi ekspresi. Jika kita ingin mendefinisikan suatu nilai untuk ekspresi simbolik sekaligus ekspresi numerik, kita harus menggunakan "&:=".


```text
>A &:= [1,pi;4,5]
```


```text
            1       3.14159
            4             5
```

Masih ada perbedaan antara bentuk numerik dan bentuk simbolik. Ketika matriks dipindahkan ke bentuk simbolik, hampiran pecahan untuk bilangan real akan digunakan.


```text
>$&A
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img122.jpeg)

Untuk menghindari hal ini, tersedia fungsi "mxmset(variabel)".


```text
>mxmset(A); $&A
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img123.jpeg)

Maxima juga dapat menghitung dengan bilangan titik mengambang, bahkan bilangan titik mengambang besar (big float) dengan 32 digit. Namun evaluasinya jauh lebih lambat.


```text
>$&bfloat(sqrt(2)), $&float(sqrt(2))
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img124.png)


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img125.png)

Presisi bilangan titik mengambang besar dapat diubah.


```text
>&fpprec:=100; &bfloat(pi)
```


```text
        3.14159265358979323846264338327950288419716939937510582097494\
4592307816406286208998628034825342117068b0
```

Variabel numerik dapat digunakan dalam ekspresi simbolik apa pun dengan "@var".

Perhatikan bahwa hal ini hanya diperlukan jika variabel tersebut didefinisikan dengan ":=" atau "=" sebagai variabel numerik.


```text
>B:=[1,pi;3,4]; $&det(@B)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img126.png)

### Latihan F: Sistem Persamaan Linear, Determinan, dan Nilai Eigen

Soal 1. Sistem dua persamaan linear.


```text
% Soal 1: Selesaikan 2x+3y=7 dan x-y=1.
>A=[2,3;1,-1]; b=[7;1];
>A\b
>&solve([2*x+3*y=7,x-y=1],[x,y])
```


```text
           2
           1
[[x = 2, y = 1]]
```

Penjelasan: operator A\b menyelesaikan Ax = b dengan algoritma Gauss. Dari persamaan kedua x = y + 1; substitusi ke persamaan pertama 2(y+1) + 3y = 7 sehingga y = 1 dan x = 2. Hasil numerik dan simbolik sama.

Soal 2. Sistem tiga persamaan linear.


```text
% Soal 2: Selesaikan x+y+z=6, 2y+5z=-4, 2x+5y-z=27.
>A=[1,1,1;0,2,5;2,5,-1]; b=[6;-4;27];
>A\b
>det(A)
```


```text
           5
           3
          -2
-21
```

Penjelasan: solusinya x = 5, y = 3, z = -2. Pemeriksaan: 5 + 3 - 2 = 6; 2(3) + 5(-2) = -4; 2(5) + 5(3) - (-2) = 27. Determinan A = -21 tidak nol sehingga solusinya tunggal.

Soal 3. Determinan dan invers matriks.


```text
% Soal 3: Hitung determinan dan invers A=\begin{pmatrix}2&1\\5&3\
end{pmatrix}.
>A=[2,1;5,3]; det(A)
>inv(A)
>A.inv(A)
```


```text
1
```


```text
           3            -1
          -5             2
           1             0
           0             1
```

Penjelasan: det(A) = 2(3) - 1(5) = 1. Invers 2 x 2 adalah (1/det) [d -b; -c a] = [3 -1; -5 2]. Perkalian A dengan inversnya menghasilkan matriks identitas, yang membuktikan benarnya invers.

Soal 4. Nilai eigen dan vektor eigen.


```text
% Soal 4: Tentukan nilai eigen dari A=\begin{pmatrix}2&1\\1&2\end{pmatrix}.
>A=[2,1;1,2]; $&charpoly(A,lambda)
>&eigenvalues(A)
```


```text
[[1, 3], [1, 1]]
```

Penjelasan: polinom karakteristiknya det(A - lambda I) = (2 - lambda)^2 - 1 = lambda^2 - 4 lambda + 3 = (lambda - 1)(lambda - 3). Jadi nilai eigennya 1 dan 3, masing-masing dengan multiplisitas 1. Vektor eigennya (1, -1) untuk lambda = 1 dan (1, 1) untuk lambda = 3.

Soal 5. Matriks simbolik.


```text
% Soal 5: Hitung determinan dan invers dari M=\begin{pmatrix}a&b\\c&d\
end{pmatrix}.
>M &:= [a,b;c,d]
>&determinant(M)
>&invert(M)
```


```text
a d - b c
[ d/(a d - b c)   - b/(a d - b c) ]
[ - c/(a d - b c)    a/(a d - b c) ]
```

Penjelasan: determinan matriks 2 x 2 adalah ad - bc, dan inversnya (1/(ad - bc)) [d -b; -c a], yang hanya ada jika ad - bc tidak sama dengan nol.

Soal 6. Sistem yang tidak memiliki solusi.


```text
% Soal 6: Selidiki sistem x+y=2 dan 2x+2y=5.
>A=[1,1;2,2]; det(A)
>&solve([x+y=2,2*x+2*y=5],[x,y])
```


```text
0
[]
```

Penjelasan: determinan A = 0 sehingga A tidak memiliki invers. Persamaan kedua dibagi 2 menjadi x + y = 2,5, yang bertentangan dengan x + y = 2. Garis-garisnya sejajar, sehingga sistem tidak memiliki solusi (daftar solusi kosong).

## Demo - Suku Bunga

Teori singkat. Pada bunga majemuk, bunga pada setiap periode dihitung dari saldo awal periode tersebut. Jika modal awal K dibungakan dengan suku bunga i per periode selama n periode, nilai akhirnya adalah K_n. Untuk anuitas (setoran/cicilan tetap R pada akhir tiap periode), nilai akhir dan cicilan pinjaman dirumuskan sebagai berikut.


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img127.png)

Di bawah ini, kita menggunakan Euler Math Toolbox (EMT) untuk menghitung suku bunga. Kita melakukannya secara numerik dan simbolik untuk menunjukkan bagaimana Euler dapat digunakan untuk menyelesaikan masalah kehidupan nyata.

Misalkan Anda memiliki modal awal sebesar 5000 (misalnya dalam dolar).


```text
>K=5000
```


```text
5000
```

Sekarang kita andaikan suku bunga 3% per tahun. Mari kita tambahkan satu kali bunga sederhana dan hitung hasilnya.


```text
>K*1.03
```


```text
5150
```

Euler juga memahami sintaks berikut.


```text
>K+K*3%
```


```text
5150
```

Namun lebih mudah menggunakan faktor


```text
>q=1+3%, K*q
```


```text
1.03
5150
```

Untuk 10 tahun, kita cukup mengalikan faktor-faktornya dan memperoleh nilai akhir dengan bunga majemuk.


```text
>K*q^10
```


```text
6719.58189672
```

Untuk keperluan kita, format dapat diatur menjadi 2 digit di belakang titik desimal.


```text
>format(12,2); K*q^10
```


```text
    6719.58
```

Mari kita cetak hasil yang dibulatkan ke 2 digit tersebut dalam kalimat lengkap.


```text
>"Starting from " + K + "$ you get " + round(K*q^10,2) + "$."
```


```text
Starting from 5000$ you get 6719.58$.
```

Bagaimana jika kita ingin mengetahui hasil antara dari tahun ke-1 sampai tahun ke-9? Untuk ini, bahasa matriks Euler sangat membantu. Anda tidak perlu menulis perulangan, cukup masukkan


```text
>K*q^(0:10)
```


```text
Real 1 x 11 matrix
```


```text
    5000.00     5150.00     5304.50     5463.64     ...
```

Bagaimana keajaiban ini bekerja? Pertama, ekspresi 0:10 menghasilkan vektor bilangan bulat.


```text
>short 0:10
```


```text
[0,  1,  2,  3,  4,  5,  6,  7,  8,  9,  10]
```

Kemudian semua operator dan fungsi di Euler dapat diterapkan pada vektor elemen demi elemen. Jadi


```text
>short q^(0:10)
```


```text
[1,  1.03,  1.0609,  1.0927,  1.1255,  1.1593,  1.1941,  1.2299,
1.2668,  1.3048,  1.3439]
```

adalah vektor faktor q^0 sampai q^10. Vektor ini dikalikan dengan K, dan kita memperoleh vektor nilai.


```text
>VK=K*q^(0:10);
```

Tentu saja, cara yang realistis untuk menghitung bunga ini adalah dengan membulatkan ke sen terdekat setelah setiap tahun. Mari kita tambahkan fungsi untuk itu.


```text
>function oneyear (K) := round(K*q,2)
```

Mari kita bandingkan kedua hasil, dengan dan tanpa pembulatan.


```text
>longest oneyear(1234.57), longest 1234.57*q
```


```text
                1271.61
              1271.6071
```

Sekarang tidak ada rumus sederhana untuk tahun ke-n, dan kita harus melakukan perulangan sepanjang tahun. Euler menyediakan banyak solusi untuk ini.

Cara termudah adalah fungsi iterate, yang mengiterasi suatu fungsi tertentu sebanyak beberapa kali.


```text
>VKr=iterate("oneyear",5000,10)
```


```text
Real 1 x 11 matrix
```


```text
    5000.00     5150.00     5304.50     5463.64     ...
```

Kita dapat mencetaknya dengan cara yang ramah, menggunakan format kita dengan tempat desimal tetap.


```text
>VKr'
```


```text
    5000.00
    5150.00
    5304.50
    5463.64
    5627.55
    5796.38
    5970.27
    6149.38
    6333.86
    6523.88
    6719.60
```

Untuk mengambil elemen tertentu dari vektor, kita menggunakan indeks dalam kurung siku.


```text
>VKr[2], VKr[1:3]
```


```text
    5150.00
    5000.00     5150.00     5304.50
```

Mengejutkannya, kita juga dapat menggunakan vektor indeks. Ingat bahwa 1:3 menghasilkan vektor [1,2,3].

Mari kita bandingkan elemen terakhir dari nilai yang dibulatkan dengan nilai penuhnya.


```text
>VKr[-1], VK[-1]
```


```text
    6719.60
    6719.58
```

Selisihnya sangat kecil.

## Menyelesaikan Persamaan

Sekarang kita ambil fungsi yang lebih lanjut, yang menambahkan sejumlah uang tertentu setiap tahun.


```text
>function onepay (K) := K*q+R
```

Kita tidak perlu menentukan q atau R pada definisi fungsi. Nilai-nilai ini baru perlu didefinisikan ketika perintah dijalankan. Kita pilih R=200.


```text
>R=200; iterate("onepay",5000,10)
```


```text
Real 1 x 11 matrix
```


```text
    5000.00     5350.00     5710.50     6081.82     ...
```

Bagaimana jika kita mengambil jumlah yang sama setiap tahun?


```text
>R=-200; iterate("onepay",5000,10)
```


```text
Real 1 x 11 matrix
```


```text
    5000.00     4950.00     4898.50     4845.45     ...
```

Kita melihat bahwa uangnya berkurang. Jelas, jika kita hanya mendapat bunga 150 pada tahun pertama tetapi mengambil 200, kita kehilangan uang setiap tahun.

Bagaimana kita menentukan berapa tahun uang tersebut akan bertahan? Untuk itu kita harus menulis perulangan. Cara termudah adalah mengiterasi cukup lama.


```text
>VKR=iterate("onepay",5000,50)
```


```text
Real 1 x 51 matrix
```


```text
    5000.00     4950.00     4898.50     4845.45     ...
```

Dengan bahasa matriks, kita dapat menentukan nilai negatif pertama dengan cara berikut.


```text
>min(nonzeros(VKR<0))
```


```text
      48.00
```

Alasannya adalah nonzeros(VKR<0) mengembalikan vektor indeks i di mana VKR[i]<0, dan min menghitung indeks terkecil.

Karena vektor selalu dimulai dari indeks 1, jawabannya adalah 47 tahun.

Fungsi iterate() memiliki satu trik lagi. Fungsi ini dapat menerima kondisi akhir sebagai argumen. Fungsi akan mengembalikan nilai dan banyaknya iterasi.


```text
>{x,n}=iterate("onepay",5000,till="x<0"); x, n,
```


```text
     -19.83
      47.00
```

Mari kita coba menjawab pertanyaan yang lebih terbuka. Misalkan kita tahu bahwa nilainya 0 setelah 50 tahun. Berapa suku bunganya?

Ini adalah pertanyaan yang hanya dapat dijawab secara numerik. Di bawah ini kita akan menurunkan rumus-rumus yang diperlukan. Kemudian Anda akan melihat bahwa tidak ada rumus sederhana untuk suku bunga. Namun untuk saat ini, kita menargetkan solusi numerik.

Langkah pertama adalah mendefinisikan fungsi yang melakukan iterasi sebanyak n kali. Kita menambahkan semua parameter pada fungsi ini.


```text
>function f(K,R,P,n) := iterate("x*(1+P/100)+R",K,n;P,R)[-1]
```

Iterasinya sama seperti di atas


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img128.jpeg)

Tetapi kita tidak lagi menggunakan nilai global R dalam ekspresi kita. Fungsi seperti iterate() memiliki trik khusus di Euler. Anda dapat meneruskan nilai variabel dalam ekspresi sebagai parameter titik koma. Dalam hal ini P dan R.

Selain itu, kita hanya tertarik pada nilai terakhir. Jadi kita ambil indeks [-1].

Mari kita coba uji.


```text
>f(5000,-200,3,47)
```


```text
     -19.83
```

Sekarang kita dapat menyelesaikan masalah kita.


```text
>solve("f(5000,-200,x,50)",3)
```


```text
       3.15
```

Rutin solve menyelesaikan ekspresi=0 untuk variabel x. Jawabannya adalah 3.15% per tahun. Kita mengambil nilai awal 3% untuk algoritmanya. Fungsi solve() selalu membutuhkan nilai awal.

Kita dapat memakai fungsi yang sama untuk menyelesaikan pertanyaan berikut: berapa banyak yang dapat kita ambil per tahun agar modal awal habis setelah 20 tahun, dengan asumsi suku bunga 3% per tahun.


```text
>solve("f(5000,x,3,20)",-200)
```


```text
    -336.08
```

Perhatikan bahwa kita tidak dapat menyelesaikan untuk banyaknya tahun, karena fungsi kita mengasumsikan n sebagai bilangan bulat.

### Solusi Simbolik untuk Masalah Suku Bunga

Kita dapat menggunakan bagian simbolik Euler untuk mempelajari masalah ini. Pertama kita definisikan fungsi onepay() secara simbolik.


```text
>function op(K) &= K*q+R; $&op(K)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img129.png)

Sekarang kita dapat mengiterasinya.


```text
>$&op(op(op(op(K)))), $&expand(%)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img130.png)


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img131.png)

Kita melihat suatu pola. Setelah n periode kita memiliki


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img132.jpeg)

Rumus tersebut adalah rumus jumlah deret geometri, yang dikenal oleh Maxima.


```text
>&sum(q^k,k,0,n-1); $& % = ev(%,simpsum)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img133.jpeg)

Ini agak rumit. Jumlah dievaluasi dengan flag "simpsum" untuk menyederhanakannya menjadi hasil bagi.

Mari kita buat fungsi untuk ini.


```text
>function fs(K,R,P,n) &= (1+P/100)^n*K + ((1+P/100)^n-1)/(P/100)*R;
$&fs(K,R,P,n)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img134.jpeg)

Fungsi ini melakukan hal yang sama seperti fungsi f kita sebelumnya, tetapi lebih efektif.


```text
>longest f(5000,-200,3,47), longest fs(5000,-200,3,47)
```


```text
     -19.82504734650985
     -19.82504734652684
```

Sekarang kita dapat menggunakannya untuk menanyakan waktu n. Kapan modal kita habis? Tebakan awal kita adalah 30 tahun.


```text
>solve("fs(5000,-330,3,x)",30)
```


```text
      20.51
```

Jawaban ini menyatakan bahwa nilainya akan menjadi negatif setelah 21 tahun.

Kita juga dapat menggunakan sisi simbolik Euler untuk menghitung rumus-rumus pembayaran.

Misalkan kita memperoleh pinjaman sebesar K dan membayar n kali cicilan sebesar R (dimulai setelah tahun pertama), dengan sisa utang Kn (pada saat pembayaran terakhir). Rumus untuk ini jelas


```text
>equ &= fs(K,R,P,n)=Kn; $&equ
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img135.jpeg)

Biasanya rumus ini dinyatakan dalam


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img136.jpeg)


```text
>equ &= (equ with P=100*i); $&equ
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img137.jpeg)

Kita dapat menyelesaikan untuk cicilan R secara simbolik.


```text
>$&solve(equ,R)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img138.jpeg)

Seperti terlihat dari rumusnya, fungsi ini menghasilkan galat titik mengambang untuk i=0. Namun Euler tetap menggambarnya.

Tentu saja, kita memiliki limit berikut.


```text
>$&limit(R(5000,0,x,10),x,0)
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img139.jpeg)

Jelas bahwa tanpa bunga kita harus membayar 10 cicilan masing-masing sebesar 500.

Persamaan ini juga dapat diselesaikan untuk n. Hasilnya tampak lebih rapi jika kita menerapkan penyederhanaan.


```text
>fn &= solve(equ,n) | ratsimp; $&fn
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img140.jpeg)

### Latihan G: Bunga Majemuk dan Anuitas

Soal 1. Nilai akhir tabungan.


```text
% Soal 1: Modal Rp5.000.000 dibungakan 6% per tahun (majemuk) selama 8
tahun. Hitung nilai akhirnya.
>K=5000000; q=1.06;
>K*q^8
>K*q^(0:8)
```


```text
7969240.37265
[5000000,  5300000,  5618000,  5955080,  6312385,  6691128,  7092596,
7518151,  7969240]
```

Penjelasan: K_8 = 5.000.000 x 1.06^8 = Rp7.969.240.37. Vektor kedua memperlihatkan nilai tabungan pada tahun ke-0 sampai ke-8 sekaligus berkat bahasa matriks.

Soal 2. Bunga yang dimajemukkan tiap bulan.


```text
% Soal 2: Modal Rp10.000.000 dengan bunga 12% per tahun, dimajemukkan tiap
bulan selama 3 tahun.
>1e7*(1+0.12/12)^36
```


```text
14307687.8359
```

Penjelasan: suku bunga per bulan 12%/12 = 1% dan banyak periode 3 x 12 = 36. sehingga nilai akhirnya 10.000.000 x 1.01^36 = Rp14.307.687.84.

Soal 3. Waktu modal menjadi dua kali lipat.


```text
% Soal 3: Berapa tahun agar modal menjadi dua kali lipat pada bunga 7% per
tahun?
>log(2)/log(1.07)
>solve("1.07^x-2",10)
```


```text
10.2447683511
10.2447683511
```

Penjelasan: dari (1,07)^n = 2 diperoleh n = ln 2 / ln 1,07 = 10,245 tahun, atau sedikit di atas 10 tahun. Penyelesaian numerik dengan solve() menghasilkan nilai yang sama.

Soal 4. Cicilan pinjaman (anuitas).


```text
% Soal 4: Pinjaman Rp100.000.000 dengan bunga 12% per tahun dilunasi dengan
5 cicilan tahunan yang sama. Hitung cicilannya.
>K=1e8; i=0.12; n=5;
>K*i/(1-(1+i)^(-n))
```


```text
27740973.1941
```

Penjelasan: dari rumus anuitas R = K i / (1 - (1+i)^(-n)) diperoleh cicilan sekitar Rp27.740.973.19 per tahun. Total pembayaran 5R lebih besar daripada pinjaman karena memuat bunga.

Soal 5. Tabungan berkala, disertai grafik.


```text
% Soal 5: Menabung Rp500.000 setiap akhir tahun dengan bunga 5% per tahun
selama 10 tahun. Hitung saldo akhir.
>function fs(K,R,P,n) &= (1+P/100)^n*K + ((1+P/100)^n-1)/(P/100)*R;
>fs(0,500000,5,10)
>plot2d(0:10,fs(0,500000,5,0:10),>points,>addpoints):
```


```text
6288946.26777
```


![gambar](../Images/TugasAplikom3-4Raisya25030630111/img141.png)

Penjelasan: dengan modal awal K = 0. saldo akhirnya 500.000 x ((1.05^10 - 1)/0.05) = Rp6.288.946.27. Titik-titik pada grafik memperlihatkan saldo bertambah semakin cepat karena bunga atas bunga.

Soal 6. Menentukan suku bunga.


```text
% Soal 6: Modal Rp5.000.000 menjadi Rp8.000.000 dalam 8 tahun. Berapa suku
bunga majemuk per tahun?
>solve("5e6*(1+x)^8-8e6",0.05)
>(8/5)^(1/8)-1
```


```text
0.060510561183
0.060510561183
```

Penjelasan: dari (1+i)^8 = 1,6 diperoleh i = 1,6^(1/8) - 1, yaitu sekitar 6,05% per tahun. Rumus langsung dan penyelesaian numerik dengan solve() memberikan hasil yang sama.
