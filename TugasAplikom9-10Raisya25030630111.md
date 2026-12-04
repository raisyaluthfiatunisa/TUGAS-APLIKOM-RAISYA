# Kalkulus dengan EMT

## Kalkulus dengan EMT

Uraian materi (teori). Kalkulus mempelajari perubahan dan akumulasi. Ada dua gagasan utama: turunan, yang mengukur laju perubahan sesaat suatu fungsi, dan integral, yang mengakumulasikan nilai fungsi, misalnya untuk menghitung luas. Keduanya dibangun dari konsep limit dan dihubungkan oleh Teorema Dasar Kalkulus. Barisan dan deret melengkapinya dengan pembahasan tentang jumlah tak hingga dan kekonvergenan.

Materi Kalkulus mencakup di antaranya:

- Fungsi (fungsi aljabar, trigonometri, eksponensial, logaritma, komposisi fungsi)
- Limit Fungsi,
- Turunan Fungsi,
- Integral Tak Tentu,
- Integral Tentu dan Aplikasinya,
- Barisan dan Deret (kekonvergenan barisan dan deret). EMT (bersama Maxima) dapat digunakan untuk melakukan semua perhitungan di dalam kalkulus, baik secara numerik maupun analitik (eksak).
### Mendefinisikan Fungsi

Teori singkat. Fungsi f dari himpunan A ke himpunan B adalah aturan yang mengaitkan setiap x di A dengan tepat satu nilai f(x) di B. A disebut domain dan himpunan semua nilai f(x) disebut range. Jenis fungsi yang sering dipakai: polinomial, rasional (hasil bagi polinomial), akar, eksponensial, logaritma, dan trigonometri. Komposisi fungsi dinyatakan (f o g)(x) = f(g(x)), dan komposisi pada umumnya tidak komutatif.


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img000.jpeg)

Terdapat beberapa cara mendefinisikan fungsi pada EMT, yakni:

- Menggunakan format nama_fungsi := rumus fungsi (untuk fungsi numerik),
- Menggunakan format nama_fungsi &= rumus fungsi (untuk fungsi simbolik, namun dapat dihitung secara numerik),
- Menggunakan format nama_fungsi &&= rumus fungsi (untuk fungsi simbolik murni, tidak dapat dihitung langsung),
- Fungsi sebagai program EMT. Setiap format harus diawali dengan perintah function (bukan sebagai ekspresi).
Berikut adalah adalah beberapa contoh cara mendefinisikan fungsi:

Rumus: f(x)=2x^2+e^{\sin(x)}.


```text
>function f(x) := 2*x^2+exp(sin(x)) // fungsi numerik
>f(0), f(1), f(pi)
```


```text
1
4.31977682472
```


```text
20.7392088022
```


```text
>f(a) // tidak dapat dihitung nilainya
```


```text
Variable or function a not found.
Error in:
f(a) // tidak dapat dihitung nilainya ...
   ^
```

Silakan Anda plot kurva fungsi di atas!

Berikutnya kita definisikan fungsi:

Rumus: g(x)=\frac{\sqrt{x^2-3x}}{x+1}.


```text
>function g(x) := sqrt(x^2-3*x)/(x+1)
>g(3)
```


```text
0
```


```text
>g(0)
```


```text
0
```


```text
>g(1) // kompleks, tidak dapat dihitung oleh fungsi numerik
```


```text
Floating point error!
Error in sqrt
Try "trace errors" to inspect local variables after errors.
g:
    useglobal; return sqrt(x^2-3*x)/(x+1)
Error in:
g(1) ...
    ^
```

Silakan Anda plot kurva fungsi di atas!


```text
>f(g(5)) // komposisi fungsi
```


```text
2.20920171961
```


```text
>g(f(5))
```


```text
0.950898070639
```


```text
>function h(x) := f(g(x)) // definisi komposisi fungsi
>h(5) // sama dengan f(g(5))
```


```text
2.20920171961
```

Silakan Anda plot kurva fungsi komposisi fungsi f dan g:

Rumus: h(x)=f(g(x))

dan

Rumus: u(x)=g(f(x))

bersama-sama kurva fungsi f dan g dalam satu bidang koordinat.


```text
>f(0:10) // nilai-nilai f(0), f(1), f(2), ..., f(10)
```


```text
[1,  4.31978,  10.4826,  19.1516,  32.4692,  50.3833,  72.7562,  99.929,
130.69,
163.51,  200.58]
```


```text
>fmap(0:10) // sama dengan f(0:10), berlaku untuk semua fungsi
```


```text
[1,  4.31978,  10.4826,  19.1516,  32.4692,  50.3833,  72.7562,  99.929,
130.69,
163.51,  200.58]
```


```text
>gmap(200:210)
```


```text
[0.987534,  0.987596,  0.987657,  0.987718,  0.987778,  0.987837,
0.987896,  0.987954,  0.988012,  0.988069,  0.988126]
```

Misalkan kita akan mendefinisikan fungsi


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img001.png)

Fungsi tersebut tidak dapat didefinisikan sebagai fungsi numerik secara "inline" menggunakan format :=, melainkan didefinisikan sebagai program. Perhatikan, kata "map" digunakan agar fungsi dapat menerima vektor sebagai input, dan hasilnya berupa vektor. Jika tanpa kata "map" fungsinya hanya dapat menerima input satu nilai.


```text
>function map f(x) ...
    if x>0 then return x^3
    else return x^2
    endif;
  endfunction
>f(1)
```


```text
1
```


```text
>f(-2)
```


```text
4
```


```text
>f(-5:5)
```


```text
[25,  16,  9,  4,  1,  0,  1,  8,  27,  64,  125]
```


```text
>aspect(1.5); plot2d("f(x)",-5,5):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img002.jpeg)


```text
>function f(x) &= 2*E^x // fungsi simbolik
```


```text
                                                                   x
                                                                2 E
```


```text
>$f(a) // nilai fungsi secara simbolik
```

Rumus: 2\,e^{a}


```text
>f(E) // nilai fungsi berupa bilangan desimal
```


```text
30.308524483
```


```text
>$f(E), $float(%)
```

Rumus: 30.30852448295852


```text
>function g(x) &= 3*x+1
```


```text
                                                              3 x + 1
```


```text
>function h(x) &= f(g(x)) // komposisi fungsi
```


```text
                                                                3 x + 1
                                                             2 E
```


```text
>plot2d("h(x)",-1,1):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img003.png)

## Latihan

Bukalah buku Kalkulus. Cari dan pilih beberapa (paling sedikit 5 fungsi berbeda tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian definisikan fungsi-fungsi tersebut dan komposisinya di EMT pada baris-baris perintah berikut (jika perlu tambahkan lagi). Untuk setiap fungsi, hitung beberapa nilainya, baik untuk satu nilai maupun vektor. Gambar grafik fungsi-fungsi tersebut dan komposisi-komposisi 2 fungsi.

Juga, carilah fungsi beberapa (dua) variabel. Lakukan hal sama seperti di atas.

### Jawaban Latihan: Fungsi dan Komposisi Fungsi

Lima fungsi dengan jenis berbeda dipilih: polinomial p, rasional q, eksponensial r, logaritma s, dan trigonometri t. Berikut definisi dan nilainya untuk satu nilai dan untuk vektor.


```text
>function p(x) := x^3-3*x+1 // polinomial
>function q(x) := (x^2-1)/(x+2) // rasional
>function r(x) := exp(-x^2) // eksponensial
```


```text
>function s(x) := log(x+1) // logaritma
>function t(x) := sin(x)+cos(2*x) // trigonometri
>p(2), q(1), r(0.5), s(3), t(pi/2)
```


```text
3
0
0.778800783071
1.38629436112
0
```


```text
>p(0:4)
>q(0:4)
>r(-2:2)
>s(0:4)
```


```text
[1,  -1,  3,  19,  53]
[-0.5,  0,  0.75,  1.6,  2.5]
[0.0183156,  0.367879,  1,  0.367879,  0.0183156]
[0,  0.693147,  1.09861,  1.38629,  1.60944]
```

Komposisi dua fungsi didefinisikan dengan memanggil fungsi di dalam fungsi lain. Perhatikan bahwa p(q(x)) berbeda dengan q(p(x)).


```text
>function pq(x) := p(q(x))
>function qp(x) := q(p(x))
>function rs(x) := r(s(x)) // exp(-log(x+1)^2)
>function tp(x) := t(p(x))
>pq(1), pq(2), qp(1), qp(2)
>rs(1), rs(3), tp(0), tp(1)
```


```text
1
-0.828125
0
1.6
0.618503137802
0.146341542703
0.425324148261
-1.25761782136
```

Grafik kelima fungsi dan beberapa komposisinya digambar bersama pada satu bidang koordinat.


```text
>aspect(1.5); plot2d("p(x)",-2.5,2.5,color=red,thickness=2);
>plot2d("q(x)",>add,color=blue); plot2d("t(x)",>add,color=green):
>plot2d("pq(x)",-2,2,color=red); plot2d("qp(x)",>add,color=blue):
>plot2d("rs(x)",0,5,color=black,thickness=2);
plot2d("r(x)",>add,color=gray):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img004.png)

Penjelasan hasil: p(q(1)) = p(0) = 1 karena q(1) = 0, sedangkan q(p(1)) = q(-1) = 0 sehingga komposisi tidak komutatif. r(s(x)) = exp(-(log(x+1))^2) bernilai 1 di x = 0 dan menurun menuju 0 ketika x membesar, sehingga grafiknya menyerupai kurva lonceng yang hanya digambar untuk x > -1.

Fungsi dua variabel. Dipilih F(x,y) = x^2*y + sin(x*y). Nilainya dapat dihitung untuk satu pasang nilai maupun vektor, dan grafiknya berupa permukaan di ruang tiga dimensi atau garis kontur.


```text
>function F(x,y) := x^2*y+sin(x*y)
>F(1,2), F(0.5,-1)
>F(1,[0,1,2])
>function G(x,y) := F(x,y)^2-x // fungsi baru dari F
>G(1,2)
>plot3d("F(x,y)",r=2):
>plot2d("x^2*y+sin(x*y)",r=2,level="auto",>hue,n=100):
```


```text
2.90929742683
-0.729425538604
[0,  1.84147,  2.9093]
7.46401151773
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img005.jpeg)

Penjelasan hasil: F(1,2) = 2 + sin 2 = 2,9093 dan F(0.5,-1) = -0,25 + sin(-0,5) = -0,7294. Grafik permukaan memperlihatkan bahwa untuk |x| dan |y| besar suku x^2*y mendominasi sehingga permukaan naik tajam, sedangkan di dekat titik asal suku sin(x*y) memberi gelombang kecil.

## Menghitung Limit

Teori singkat. Limit fungsi f di titik a bernilai L jika nilai f(x) dapat dibuat sedekat mungkin ke L dengan memilih x cukup dekat ke a (x tidak harus sama dengan a). Limit ada jika limit kiri dan limit kanan ada dan sama. Sifat-sifat limit: limit jumlah, selisih, hasil kali, dan hasil bagi sama dengan jumlah, selisih, hasil kali, dan hasil bagi limit-limitnya (penyebut tidak nol). Dua limit penting adalah limit trigonometri dan limit bilangan e.


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img006.png)


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img007.png)

Perhitungan limit pada EMT dapat dilakukan dengan menggunakan fungsi Maxima, yakni "limit". Fungsi "limit" dapat digunakan untuk menghitung limit fungsi dalam bentuk ekspresi maupun fungsi yang sudah didefinisikan sebelumnya. Nilai limit dapat dihitung pada sebarang nilai atau pada tak hingga (-inf, minf, dan inf). Limit kiri dan limit kanan juga dapat dihitung, dengan cara memberi opsi "plus" atau "minus". Hasil limit dapat berupa nilai, "und" (tak definisi), "ind" (tak tentu namun terbatas), "infinity" (kompleks tak hingga).

Perhatikan beberapa contoh berikut. Perhatikan cara menampilkan perhitungan secara lengkap, tidak hanya menampilkan hasilnya saja.


```text
>$showev('limit(sqrt(x^2-3*x)/(x+1),x,inf))
```

Rumus: \lim_{x\rightarrow \infty }{\frac{\sqrt{x^2-3\,x}}{x+1}}=1


```text
>$limit((x^3-13*x^2+51*x-63)/(x^3-4*x^2-3*x+18),x,3)
```

Rumus: -\frac{4}{5}


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img008.png)

Fungsi tersebut diskontinu di titik x=3. Berikut adalah grafik fungsinya.


```text
>aspect(1.5); plot2d("(x^3-13*x^2+51*x-63)/(x^3-4*x^2-3*x+18)",0,4);
plot2d(3,-4/5,>points,style="ow",>add):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img009.jpeg)


```text
>$limit(2*x*sin(x)/(1-cos(x)),x,0)
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img010.png)


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img011.png)

Fungsi tersebut diskontinu di titik x=0. Berikut adalah grafik fungsinya.


```text
>plot2d("2*x*sin(x)/(1-cos(x))",-pi,pi);
plot2d(0,4,>points,style="ow",>add):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img012.jpeg)


```text
>$limit(cot(7*h)/cot(5*h),h,0)
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img013.png)

Rumus: \lim_{h\rightarrow 0}{\frac{\cot \left(7\,h\right)}{\cot \left(5\,h  \right)}}=\frac{5}{7}

Fungsi tersebut juga diskontinu (karena tidak terdefinisi) di x=0. Berikut adalah grafiknya.


```text
>plot2d("cot(7*x)/cot(5*x)",-0.001,0.001);
plot2d(0,5/7,>points,style="ow",>add):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img014.jpeg)


```text
>$showev('limit(((x/8)^(1/3)-1)/(x-8),x,8))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img015.png)

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


```text
>$showev('limit(1/(2*x-1),x,0))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img016.png)

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


```text
>$showev('limit((x^2-3*x-10)/(x-5),x,5))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img017.png)

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


```text
>$showev('limit(sqrt(x^2+x)-x,x,inf))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img018.png)

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


```text
>$showev('limit(abs(x-1)/(x-1),x,1,minus))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img019.png)

Hitung limit di atas untuk x menuju 1 dari kanan. Tunjukkan limit tersebut dengan grafik, seperti contoh- contoh sebelumnya.


```text
>
>$showev('limit(sin(x)/x,x,0))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img020.png)


```text
>plot2d("sin(x)/x",-pi,pi); plot2d(0,1,>points,style="ow",>add):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img021.jpeg)


```text
>$showev('limit(sin(x^3)/x,x,0))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img022.png)

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


```text
>$showev('limit(log(x), x, minf))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img023.jpeg)


```text
>$showev('limit((-2)^x,x, inf))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img024.png)


```text
>$showev('limit(t-sqrt(2-t),t,2,minus))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img025.png)


```text
>$showev('limit(t-sqrt(2-t),t,2,plus))
```

Rumus: \lim_{t\downarrow 2}{t-\sqrt{2-t}}=2


```text
>$showev('limit(t-sqrt(2-t),t,5,plus)) // Perhatikan hasilnya
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img026.png)


```text
>plot2d("x-sqrt(2-x)",0,2):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img027.jpeg)


```text
>$showev('limit((x^2-9)/(2*x^2-5*x-3),x,3))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img028.png)

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


```text
>$showev('limit((1-cos(x))/x,x,0))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img029.png)

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


```text
>$showev('limit((x^2+abs(x))/(x^2-abs(x)),x,0))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img030.png)

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


```text
>$showev('limit((1+1/x)^x,x,inf))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img031.png)


```text
>plot2d("(1+1/x)^x",0,1000):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img032.jpeg)


```text
>$showev('limit((1+k/x)^x,x,inf))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img033.jpeg)


```text
>$showev('limit((1+x)^(1/x),x,0))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img034.png)

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


```text
>$showev('limit((x/(x+k))^x,x,inf))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img035.png)


```text
>$showev('limit((E^x-E^2)/(x-2),x,2))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img036.png)

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


```text
>$showev('limit(sin(1/x),x,0))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img037.png)


```text
>$showev('limit(sin(1/x),x,inf))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img038.png)


```text
>plot2d("sin(1/x)",-0.001,0.001):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img039.jpeg)

## Latihan

Bukalah buku Kalkulus. Cari dan pilih beberapa (paling sedikit 5 fungsi berbeda tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian definisikan di EMT pada baris-baris perintah berikut (jika perlu tambahkan lagi). Untuk setiap fungsi, hitung nilai limit fungsi tersebut di beberapa nilai dan di tak hingga. Gambar grafik fungsi tersebut untuk mengkonfirmasi nilai-nilai limit tersebut.

### Jawaban Latihan: Limit Fungsi

Lima fungsi berbeda jenis dipilih. Untuk setiap fungsi dihitung limit di beberapa nilai dan di tak hingga dengan perintah limit pada Maxima, lalu hasilnya dikonfirmasi dengan grafik.


```text
>&limit((x^2-4)/(x-2),x,2) // rasional, bentuk 0/0
>&limit(sin(3*x)/x,x,0) // trigonometri
>&limit((1+2/x)^x,x,inf) // bentuk 1^tak hingga
>&limit((3*x^2+2*x)/(5*x^2-1),x,inf) // limit di tak hingga
>&limit((sqrt(x+4)-2)/x,x,0) // fungsi akar
>&limit(1/x,x,0,plus), &limit(1/x,x,0,minus) // limit sepihak
>&limit(exp(-x)*x^2,x,inf), &limit(atan(x),x,inf), &limit(atan(x),x,minf)
```


```text
4
3
E^2
3/5
1/4
inf
minf
0
%pi/2
-%pi/2
```

Grafik untuk mengkonfirmasi nilai-nilai limit di atas. Titik dengan gaya "ow" menandai nilai limit pada titik yang fungsinya tidak terdefinisi.


```text
>aspect(1.5); plot2d("(x^2-4)/(x-2)",0,4);
plot2d(2,4,>points,style="ow",>add):
>plot2d("sin(3*x)/x",-pi,pi); plot2d(0,3,>points,style="ow",>add):
>plot2d("(1+2/x)^x",1,100); plot2d("E^2",>add,color=red,style="--"):
>plot2d("(3*x^2+2*x)/(5*x^2-1)",1,50);
plot2d("3/5",>add,color=red,style="--"):
>plot2d("(sqrt(x+4)-2)/x",-3,5); plot2d(0,1/4,>points,style="ow",>add):
>plot2d("1/x",-2,2,-10,10):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img040.png)

Penjelasan hasil: (1) (x^2-4)/(x-2) = x+2 untuk x tidak sama dengan 2, sehingga limitnya 4. (2) sin(3x)/x = 3*(sin 3x)/(3x) sehingga limitnya 3. (3) (1+2/x)^x menuju e^2  7,389, grafiknya mendekati garis putus- ≈ putus merah dari bawah. (4) Untuk x besar, suku pangkat tertinggi menentukan sehingga limitnya 3/5. (5) Dengan mengalikan sekawan, (sqrt(x+4)-2)/x = 1/(sqrt(x+4)+2) sehingga limitnya 1/4. (6) 1/x tidak memiliki limit di 0 karena limit kiri minf dan limit kanan inf berbeda.

## Turunan Fungsi

Teori singkat. Turunan f di x adalah limit hasil bagi selisih. Secara geometri, f'(x) adalah gradien garis singgung kurva di titik (x, f(x)). Aturan dasar: turunan konstanta nol; aturan pangkat; aturan jumlah; aturan hasil kali; aturan hasil bagi; dan aturan rantai untuk fungsi komposisi.


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img041.jpeg)


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img042.jpeg)

Definisi turunan:


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img043.png)

Berikut adalah contoh-contoh menentukan turunan fungsi dengan menggunakan definisi turunan (limit).


```text
>$showev('limit(((x+h)^2-x^2)/h,h,0)) // turunan x^2
```

Rumus: \lim_{h\rightarrow 0}{\frac{\left(x+h\right)^2-x^2}{h}}=2\,x


```text
>p &= expand((x+h)^2-x^2)|simplify; $p //pembilang dijabarkan dan
disederhanakan
```

Rumus: 2\,h\,x+h^2


```text
>q &=ratsimp(p/h); $q // ekspresi yang akan dihitung limitnya disederhanakan
```

Rumus: 2\,x+h


```text
>$limit(q,h,0) // nilai limit sebagai turunan
```

Rumus: 2\,x


```text
>$showev('limit(((x+h)^n-x^n)/h,h,0)) // turunan x^n
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img044.png)

Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil limit tersebut benar, sehingga benar turunan fungsinya benar.  Tulis penjelasan Anda di komentar ini.

Sebagai petunjuk, ekspansikan (x+h)^n dengan menggunakan teorema binomial.


```text
>$showev('limit((sin(x+h)-sin(x))/h,h,0)) // turunan sin(x)
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img045.png)

Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil limit tersebut benar, sehingga benar turunan fungsinya benar.  Tulis penjelasan Anda di komentar ini.

Sebagai petunjuk, ekspansikan sin(x+h) dengan menggunakan rumus jumlah dua sudut.


```text
>$showev('limit((log(x+h)-log(x))/h,h,0)) // turunan log(x)
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img046.png)

Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil limit tersebut benar, sehingga benar turunan fungsinya benar.  Tulis penjelasan Anda di komentar ini.

Sebagai petunjuk, gunakan sifat-sifat logaritma dan hasil limit pada bagian sebelumnya di atas.


```text
>$showev('limit((1/(x+h)-1/x)/h,h,0)) // turunan 1/x
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img047.png)


```text
>$showev('limit((E^(x+h)-E^x)/h,h,0)) // turunan f(x)=e^x
```


```text
Answering "Is x an integer?" with "integer"
Answering "Is x an integer?" with "integer"
Answering "Is x an integer?" with "integer"
Answering "Is x an integer?" with "integer"
Answering "Is x an integer?" with "integer"
Maxima is asking
Acceptable answers are: yes, y, Y, no, n, N, unknown, uk
Is x an integer?
```


```text
Use assume!
Error in:
 $showev('limit((E^(x+h)-E^x)/h,h,0)) // turunan f(x)=e^x ...
                                     ^
```

Maxima bermasalah dengan limit:


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img048.png)

Oleh karena itu diperlukan trik khusus agar hasilnya benar.


```text
>$showev('limit((E^h-1)/h,h,0))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img049.png)


```text
>$showev('factor(E^(x+h)-E^x))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img050.png)


```text
>$showev('limit(factor((E^(x+h)-E^x)/h),h,0)) // turunan f(x)=e^x
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img051.png)


```text
>function f(x) &= x^x
```


```text
                                                                  x
                                                                 x
```


```text
>$showev('limit(f(x),x,0))
```

Rumus: \lim_{x\rightarrow 0}{x^{x}}=1

Silakan Anda gambar kurva

Rumus: y=x^x.


```text
>$showev('limit((f(x+h)-f(x))/h,h,0)) // turunan f(x)=x^x
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img052.png)

Di sini Maxima juga bermasalah terkait limit:


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img053.png)

Dalam hal ini diperlukan asumsi nilai x.


```text
>&assume(x>0); $showev('limit((f(x+h)-f(x))/h,h,0)) // turunan f(x)=x^x
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img054.png)

Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil limit tersebut benar, sehingga benar turunan fungsinya benar. Tulis penjelasan Anda di komentar ini.


```text
>&forget(x>0) // jangan lupa, lupakan asumsi untuk kembali ke semula
```


```text
                                       [x > 0]
```


```text
>&forget(x<0)
```


```text
                                       [x < 0]
```


```text
>&facts()
```


```text
                                         []
```


```text
>$showev('limit((asin(x+h)-asin(x))/h,h,0)) // turunan arcsin(x)
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img055.png)

Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil limit tersebut benar, sehingga benar turunan fungsinya benar. Tulis penjelasan Anda di komentar ini.


```text
>$showev('limit((tan(x+h)-tan(x))/h,h,0)) // turunan tan(x)
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img056.png)

Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil limit tersebut benar, sehingga benar turunan fungsinya benar. Tulis penjelasan Anda di komentar ini.


```text
>function f(x) &= sinh(x) // definisikan f(x)=sinh(x)
```


```text
                                                             sinh(x)
```


```text
>function df(x) &= limit((f(x+h)-f(x))/h,h,0); $df(x) // df(x) = f'(x)
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img057.png)

Hasilnya adalah cosh(x), karena


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img058.png)


```text
>plot2d(["f(x)","df(x)"],-pi,pi,color=[blue,red]):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img059.jpeg)


```text
>function f(x) &= sin(3*x^5+7)^2
```


```text
                                                             2    5
                                                          sin (3 x  + 7)
```


```text
>diff(f,3), diffc(f,3)
```


```text
1198.32948904
1198.72863721
```

Apakah perbedaan diff dan diffc?


```text
>$showev('diff(f(x),x))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img060.png)


```text
>$% with x=3
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img061.png)


```text
>$float(%)
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img062.png)


```text
>plot2d(f,0,3.1):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img063.jpeg)


```text
>function f(x) &=5*cos(2*x)-2*x*sin(2*x) // mendifinisikan fungsi f
```


```text
                                                    5 cos(2 x) - 2 x sin(2
x)
```


```text
>function df(x) &=diff(f(x),x) // fd(x) = f'(x)
```


```text
                                                  (- 12 sin(2 x)) - 4 x
cos(2 x)
```


```text
>$'f(1)=f(1), $float(f(1)), $'f(2)=f(2), $float(f(2)) // nilai f(1) dan f(2)
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img064.png)


```text
>xp=solve("df(x)",1,2,0) // solusi f'(x)=0 pada interval [1, 2]
```


```text
1.35822987384
```


```text
>df(xp), f(xp) // cek bahwa f'(xp)=0 dan nilai ekstrim di titik tersebut
```


```text
0
-5.67530133759
```


```text
>plot2d(["f(x)","df(x)"],0,2*pi,color=[blue,red]): //grafik fungsi dan
turunannya
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img065.jpeg)

Perhatikan titik-titik "puncak" grafik y=f(x) dan nilai turunan pada saat grafik fungsinya mencapai titik "puncak" tersebut.

## Latihan

Bukalah buku Kalkulus. Cari dan pilih beberapa (paling sedikit 5 fungsi berbeda tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian definisikan di EMT pada baris-baris perintah berikut (jika perlu tambahkan lagi). Untuk setiap fungsi, tentukan turunannya dengan menggunakan definisi turunan (limit), menggunakan perintah diff, dan secara manual (langkah demi langkah yang dihitung dengan Maxima) seperti contoh-contoh di atas. Gambar grafik fungsi asli dan fungsi turunannya pada sumbu koordinat yang sama.

### Jawaban Latihan: Turunan Fungsi

Lima fungsi dipilih: polinomial, rasional, eksponensial, hasil kali, dan akar. Setiap turunan ditentukan dengan tiga cara: definisi turunan (limit), perintah diff, dan langkah demi langkah memakai aturan turunan.

Fungsi pertama: f(x) = x^3-2x. Cara langkah demi langkah dengan definisi:


```text
>p &= expand((x+h)^3-2*(x+h)-(x^3-2*x)); $p // pembilang dijabarkan
>q &= ratsimp(p/h); $q // dibagi h dan disederhanakan
>&limit(q,h,0) // nilai limit = turunan
>&diff(x^3-2*x,x) // dengan perintah diff
```


```text
h (h^2 + 3 h x + 3 x^2 - 2)
h^2 + 3 h x + 3 x^2 - 2
3 x^2 - 2
```


```text
3 x^2 - 2
```

Fungsi kedua: f(x) = 1/x.


```text
>p &= ratsimp(1/(x+h)-1/x); $p
>q &= ratsimp(p/h); $q
>&limit(q,h,0)
>&diff(1/x,x)
```


```text
-h/(x (h + x))
-1/(x (h + x))
-1/x^2
-1/x^2
```

Fungsi ketiga sampai kelima dihitung dengan limit dan dengan diff.


```text
>&limit((exp(2*(x+h))-exp(2*x))/h,h,0), &diff(exp(2*x),x)
>&limit(((x+h)*sin(x+h)-x*sin(x))/h,h,0), &diff(x*sin(x),x)
>&limit((sqrt((x+h)^2+1)-sqrt(x^2+1))/h,h,0), &diff(sqrt(x^2+1),x)
```


```text
2 E^(2 x)
2 E^(2 x)
x cos(x) + sin(x)
x cos(x) + sin(x)
x/sqrt(x^2 + 1)
x/sqrt(x^2 + 1)
```

Grafik fungsi asli (hitam) dan turunannya (merah) pada sumbu koordinat yang sama.


```text
>aspect(1.5); plot2d("x^3-2*x",-2,2); plot2d("3*x^2-2",>add,color=red):
>plot2d("1/x",0.2,4,0,5); plot2d("-1/x^2",>add,color=red):
>plot2d("exp(2*x)",-2,1); plot2d("2*exp(2*x)",>add,color=red):
>plot2d("x*sin(x)",0,10); plot2d("x*cos(x)+sin(x)",>add,color=red):
>plot2d("sqrt(x^2+1)",-4,4); plot2d("x/sqrt(x^2+1)",>add,color=red):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img066.png)

Penjelasan hasil: untuk f(x) = x^3-2x, pembilang (x+h)^3-2(x+h)-(x^3-2x) dijabarkan menjadi 3hx^2+3h^2x+h^3-2h. Setelah dibagi h diperoleh 3x^2+3hx+h^2-2 dan limit h menuju 0 memberi 3x^2-2. Hasil ini sama dengan keluaran diff. Pada grafik, turunan (merah) bernilai nol tepat di titik-titik x tempat grafik fungsi (hitam) mencapai maksimum atau minimum lokal dan bernilai negatif ketika fungsi menurun. Untuk f(x) = 1/x, turunan -1/x^2 selalu negatif sehingga fungsi selalu menurun.

## Integral

Teori singkat. Integral tak tentu dari f adalah himpunan semua antiturunannya, yaitu fungsi F dengan F'(x) = f(x), ditulis F(x) + C. Integral tentu dari a sampai b adalah limit jumlah Riemann dan merepresentasikan luas bertanda di bawah kurva. Teorema Dasar Kalkulus menghubungkan keduanya. Beberapa fungsi, misalnya e^(-x^2) dan sin(x)/x, tidak memiliki antiturunan berbentuk fungsi elementer sehingga integral tentunya dihitung secara numerik.


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img067.jpeg)

EMT dapat digunakan untuk menghitung integral, baik integral tak tentu maupun integral tentu. Untuk integral tak tentu (simbolik) sudah tentu EMT menggunakan Maxima, sedangkan untuk perhitungan integral tentu EMT sudah menyediakan beberapa fungsi yang mengimplementasikan algoritma kuadratur (perhitungan integral tentu menggunakan metode numerik).

Pada notebook ini akan ditunjukkan perhitungan integral tentu dengan menggunakan Teorema Dasar Kalkulus:

Rumus: \int_a^b f(x)\ dx = F(b)-F(a), \quad \text{ dengan  } F'(x) = f(x).

Fungsi untuk menentukan integral adalah integrate. Fungsi ini dapat digunakan untuk menentukan, baik integral tentu maupun tak tentu (jika fungsinya memiliki antiderivatif). Untuk perhitungan integral tentu fungsi integrate menggunakan metode numerik (kecuali fungsinya tidak integrabel, kita tidak akan menggunakan metode ini).


```text
>$showev('integrate(x^n,x))
```


```text
Answering "Is n equal to -1?" with "no"
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img068.png)


```text
>$showev('integrate(1/(1+x),x))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img069.png)


```text
>$showev('integrate(1/(1+x^2),x))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img070.png)


```text
>$showev('integrate(1/sqrt(1-x^2),x))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img071.png)


```text
>$showev('integrate(sin(x),x,0,pi))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img072.jpeg)


```text
>plot2d("sin(x)",0,2*pi):
```

Rumus: \int_{a}^{b}{\sin x\;dx}=\cos a-\cos b


```text
>$showev('integrate(sin(x),x,a,b))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img073.jpeg)


```text
>$showev('integrate(x^n,x,a,b))
```


```text
Answering "Is n positive, negative or zero?" with "positive"
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img074.png)


```text
>$showev('integrate(x^2*sqrt(2*x+1),x))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img075.png)


```text
>$showev('integrate(x^2*sqrt(2*x+1),x,0,2))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img076.png)


```text
>$ratsimp(%)
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img077.png)


```text
>$showev('integrate((sin(sqrt(x)+a)*E^sqrt(x))/sqrt(x),x,0,pi^2))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img078.jpeg)


```text
>$factor(%)
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img079.png)


```text
>function map f(x) &= E^(-x^2)
```


```text
                                                     2
                                                  - x
                                                 E
```


```text
>$showev('integrate(f(x),x))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img080.jpeg)

Fungsi f tidak memiliki antiturunan, integralnya masih memuat integral lain.


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img081.png)

Kita tidak dapat menggunakan teorema Dasar kalkulus untuk menghitung integral tentu fungsi tersebut jika semua batasnya berhingga. Dalam hal ini dapat digunakan metode numerik (rumus kuadratur).

Misalkan kita akan menghitung:


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img082.jpeg)


```text
>x=0:0.1:pi-0.1; plot2d(x,f(x+0.1),>bar); plot2d("f(x)",0,pi,>add):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img083.jpeg)

Integral tentu


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img084.jpeg)

dapat dihampiri dengan jumlah luas persegi-persegi panjang di bawah kurva y=f(x) tersebut. Langkah- langkahnya adalah sebagai berikut.


```text
>t &= makelist(a,a,0,pi-0.1,0.1); // t sebagai list untuk menyimpan nilai-
nilai x
>fx &= makelist(f(t[i]+0.1),i,1,length(t)); // simpan nilai-nilai f(x)
>// jangan menggunakan x sebagai list, kecuali Anda pakar Maxima!
```

Hasilnya adalah:


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img085.jpeg)

Jumlah tersebut diperoleh dari hasil kali lebar sub-subinterval (=0.1) dan jumlah nilai-nilai f(x) untuk x = 0.1, 0.2, 0.3, ..., 3.2.


```text
>0.1*sum(f(x+0.1)) // cek langsung dengan perhitungan numerik EMT
```


```text
0.836219610253
```

Untuk mendapatkan nilai integral tentu yang mendekati nilai sebenarnya, lebar sub-intervalnya dapat diperkecil lagi, sehingga daerah di bawah kurva tertutup semuanya, misalnya dapat digunakan lebar subinterval 0.001. (Silakan dicoba!)

Meskipun Maxima tidak dapat menghitung integral tentu fungsi tersebut untuk batas-batas yang berhingga, namun integral tersebut dapat dihitung secara eksak jika batas-batasnya tak hingga. Ini adalah salah satu keajaiban di dalam matematika, yang terbatas tidak dapat dihitung secara eksak, namun yang tak hingga malah dapat dihitung secara eksak.


```text
>$showev('integrate(f(x),x,0,inf))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img086.jpeg)

Tunjukkan kebenaran hasil di atas!

Berikut adalah contoh lain fungsi yang tidak memiliki antiderivatif, sehingga integral tentunya hanya dapat dihitung dengan metode numerik.


```text
>function f(x) &= x^x
```


```text
                                              x
                                             x
```


```text
>$showev('integrate(f(x),x,0,1))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img087.png)


```text
>x=0:0.1:1-0.01; plot2d(x,f(x+0.01),>bar); plot2d("f(x)",0,1,>add):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img088.jpeg)

Maxima gagal menghitung integral tentu tersebut secara langsung menggunakan perintah integrate. Berikut kita lakukan seperti contoh sebelumnya untuk mendapat hasil atau pendekatan nilai integral tentu tersebut.


```text
>t &= makelist(a,a,0,1-0.01,0.01);
>fx &= makelist(f(t[i]+0.01),i,1,length(t));
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img089.png)

Apakah hasil tersebut cukup baik? perhatikan gambarnya.


```text
>function f(x) &= sin(3*x^5+7)^2
```


```text
                                                             2    5
                                                          sin (3 x  + 7)
```


```text
>integrate(f,0,1)
```


```text
0.542581176074
```


```text
>&showev('integrate(f(x),x,0,1))
```


```text
         1                           1              pi
        /                      gamma(-) sin(14) sin(--)
        [     2    5                 5              10        4/5
1          4/5                  1
        I  sin (3 x  + 7) dx = ------------------------ - (((6
gamma_incomplete(-, 6 I) + 6    gamma_incomplete(-, - 6 I))
        ]                                  1/5
5                               5
        /                              10 6
         0
                                    4/5                    1          4/5
1                       pi
                        sin(14) + (6    I gamma_incomplete(-, 6 I) - 6
I gamma_incomplete(-, - 6 I)) cos(14)) sin(--) - 60)/120
                                                           5
5                       10
```


```text
>&float(%)
```


```text
         1.0
        /
        [       2      5
        I    sin (3.0 x  + 7.0) dx = 0.09820784258795788 -
0.008333333333333333
        ]
        /
         0.0
 (0.3090169943749474 (0.1367372182078336 (4.192962712629476 I
gamma____incomplete(0.2, 6.0 I)
 - 4.192962712629476 I gamma____incomplete(0.2, - 6.0 I)) +
0.9906073556948704
 (4.192962712629476 gamma____incomplete(0.2, 6.0 I) + 4.192962712629476
gamma____incomplete(0.2, - 6.0 I))) - 60.0)
```


```text
>$showev('integrate(x*exp(-x),x,0,1)) // Integral tentu (eksak)
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img090.png)

## Aplikasi Integral Tentu

Teori singkat. Luas daerah di antara dua kurva y = f(x) dan y = g(x) dengan f di atas g pada [a,b] adalah integral selisihnya. Volume benda putar dari kurva y = f(x) yang diputar mengelilingi sumbu x adalah integral dari pi dikali kuadrat f. Panjang kurva y = f(x) dihitung dengan akar dari 1 ditambah kuadrat turunan.


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img091.jpeg)


```text
>plot2d("x^3-x",-0.1,1.1); plot2d("-x^2",>add);  ...
>b=solve("x^3-x+x^2",0.5); x=linspace(0,b,200); xi=flipx(x); ...
>plot2d(x|xi,x^3-x|-xi^2,>filled,style="|",fillcolor=1,>add): // Plot daerah
antara 2 kurva
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img092.jpeg)


```text
>a=solve("x^3-x+x^2",0), b=solve("x^3-x+x^2",1) // absis titik-titik potong
kedua kurva
```


```text
0
0.61803398875
```


```text
>integrate("(-x^2)-(x^3-x)",a,b) // luas daerah yang diarsir
```


```text
0.0758191713542
```

Hasil tersebut akan kita bandingkan dengan perhitungan secara analitik.


```text
>a &= solve((-x^2)-(x^3-x),x); $a // menentukan absis titik potong kedua
kurva secara eksak
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img093.png)


```text
>$showev('integrate(-x^2-x^3+x,x,0,(sqrt(5)-1)/2)) // Nilai integral secara
eksak
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img094.png)


```text
>$float(%)
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img095.png)

### Panjang Kurva

Hitunglah panjang kurva berikut ini dan luas daerah di dalam kurva tersebut.


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img096.png)

dengan


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img097.png)


```text
>t=linspace(0,2pi,1000); r=1+sin(3*t)/2; x=r*cos(t); y=r*sin(t); ...
>plot2d(x,y,>filled,fillcolor=red,style="/",r=1.5): // Kita gambar kurvanya
terlebih dahulu
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img098.jpeg)


```text
>function r(t) &= 1+sin(3*t)/2; $'r(t)=r(t)
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img099.png)


```text
>function fx(t) &= r(t)*cos(t); $'fx(t)=fx(t)
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img100.png)


```text
>function fy(t) &= r(t)*sin(t); $'fy(t)=fy(t)
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img101.png)


```text
>function ds(t) &=
trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'ds(t)=ds(t)
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img102.png)


```text
>$integrate(ds(x),x,0,2*pi) //panjang (keliling) kurva
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img103.png)

Maxima gagal melakukan perhitungan eksak integral tersebut.

Berikut kita hitung integralnya secara umerik dengan perintah EMT.


```text
>integrate("ds(x)",0,2*pi)
```


```text
9.0749467823
```

Spiral Logaritmik


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img104.png)


```text
>a=0.1; plot2d("exp(a*x)*cos(x)","exp(a*x)*sin(x)",r=2,xmin=0,xmax=2*pi):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img105.jpeg)


```text
>&kill(a) // hapus expresi a
```


```text
                                                               done
```


```text
>function fx(t) &= exp(a*t)*cos(t); $'fx(t)=fx(t)
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img106.jpeg)


```text
>function fy(t) &= exp(a*t)*sin(t); $'fy(t)=fy(t)
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img107.png)


```text
>function df(t) &=
trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'df(t)=df(t)
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img108.png)


```text
>S &=integrate(df(t),t,0,2*%pi); $S // panjang kurva (spiral)
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img109.png)


```text
>S(a=0.1) // Panjang kurva untuk a=0.1
```


```text
8.78817491636
```

Soal:

Tunjukkan bahwa keliling lingkaran dengan jari-jari r adalah K=2.pi.r.

Berikut adalah contoh menghitung panjang parabola.


```text
>plot2d("x^2",xmin=-1,xmax=1):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img110.jpeg)


```text
>$showev('integrate(sqrt(1+diff(x^2,x)^2),x,-1,1))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img111.png)


```text
>$float(%)
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img112.png)


```text
>x=-1:0.2:1; y=x^2; plot2d(x,y);  ...
>  plot2d(x,y,points=1,style="o#",add=1):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img113.jpeg)

Panjang tersebut dapat dihampiri dengan menggunakan jumlah panjang ruas-ruas garis yang menghubungkan titik-titik pada parabola tersebut.


```text
>i=1:cols(x)-1; sum(sqrt((x[i+1]-x[i])^2+(y[i+1]-y[i])^2))
```


```text
2.95191957027
```

Hasilnya mendekati panjang yang dihitung secara eksak. Untuk mendapatkan hampiran yang cukup akurat, jarak antar titik dapat diperkecil, misalnya 0.1, 0.05, 0.01, dan seterusnya. Cobalah Anda ulangi perhitungannya dengan nilai-nilai tersebut.

### Koordinat Kartesius

Berikut diberikan contoh perhitungan panjang kurva menggunakan koordinat Kartesius. Kita akan hitung panjang kurva dengan persamaan implisit:


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img114.png)


```text
>z &= x^3+y^3-3*x*y; $z
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img115.png)


```text
>plot2d(z,r=2,level=0,n=100):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img116.jpeg)

Kita tertarik pada kurva di kuadran pertama.


```text
>plot2d(z,a=0,b=2,c=0,d=2,level=[-10;0],n=100,contourwidth=3,style="/"):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img117.jpeg)

Kita selesaikan persamaannya untuk x.


```text
>$z with y=l*x, sol &= solve(%,x); $sol
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img118.png)

Kita gunakan solusi tersebut untuk mendefinisikan fungsi dengan Maxima.


```text
>function f(l) &= rhs(sol[1]); $'f(l)=f(l)
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img119.png)

Fungsi tersebut juga dapat digunaka untuk menggambar kurvanya. Ingat, bahwa fungsi tersebut adalah nilai x dan nilai y=l*x, yakni x=f(l) dan y=l*f(l).


```text
>plot2d(&f(x),&x*f(x),xmin=-0.5,xmax=2,a=0,b=2,c=0,d=2,r=1.5):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img120.jpeg)

Elemen panjang kurva adalah:


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img121.png)


```text
>function ds(l) &= ratsimp(sqrt(diff(f(l),l)^2+diff(l*f(l),l)^2));
$'ds(l)=ds(l)
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img122.png)


```text
>$integrate(ds(l),l,0,1)
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img123.png)

Integral tersebut tidak dapat dihitung secara eksak menggunakan Maxima. Kita hitung integral etrsebut secara numerik dengan Euler. Karena kurva simetris, kita hitung untuk nilai variabel integrasi dari 0 sampai 1, kemudian hasilnya dikalikan 2.


```text
>2*integrate("ds(x)",0,1)
```


```text
4.91748872168
```


```text
>2*romberg(&ds(x),0,1)// perintah Euler lain untuk menghitung nilai hampiran
integral yang sama
```


```text
4.91748872168
```

Perhitungan di datas dapat dilakukan untuk sebarang fungsi x dan y dengan mendefinisikan fungsi EMT, misalnya kita beri nama panjangkurva. Fungsi ini selalu memanggil Maxima untuk menurunkan fungsi yang diberikan.


```text
>function panjangkurva(fx,fy,a,b) ...
  ds=mxm("sqrt(diff(@fx,x)^2+diff(@fy,x)^2)");
  return romberg(ds,a,b);
  endfunction
```


```text
>panjangkurva("x","x^2",-1,1) // cek untuk menghitung panjang kurva parabola
sebelumnya
```


```text
2.95788571509
```

Bandingkan dengan nilai eksak di atas.


```text
>2*panjangkurva(mxm("f(x)"),mxm("x*f(x)"),0,1) // cek contoh terakhir,
bandingkan hasilnya!
```


```text
4.91748872168
```

Kita hitung panjang spiral Archimides berikut ini dengan fungsi tersebut.


```text
>plot2d("x*cos(x)","x*sin(x)",xmin=0,xmax=2*pi,square=1):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img124.jpeg)


```text
>panjangkurva("x*cos(x)","x*sin(x)",0,2*pi)
```


```text
21.2562941482
```

Berikut kita definisikan fungsi yang sama namun dengan Maxima, untuk perhitungan eksak.


```text
>&kill(ds,x,fx,fy)
```


```text
                                                               done
```


```text
>function ds(fx,fy) &&= sqrt(diff(fx,x)^2+diff(fy,x)^2)
```


```text
                                                         2              2
                                                sqrt(diff (fy, x) + diff
(fx, x))
```


```text
>sol &= ds(x*cos(x),x*sin(x)); $sol // Kita gunakan untuk menghitung panjang
kurva terakhir di atas
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img125.png)


```text
>$sol | trigreduce | expand, $integrate(%,x,0,2*pi), %()
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img126.png)


```text
21.2562941482
```

Hasilnya sama dengan perhitungan menggunakan fungsi EMT.

Berikut adalah contoh lain penggunaan fungsi Maxima tersebut.


```text
>plot2d("3*x^2-1","3*x^3-1",xmin=-1/sqrt(3),xmax=1/sqrt(3),square=1):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img127.jpeg)


```text
>sol &= radcan(ds(3*x^2-1,3*x^3-1)); $sol
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img128.png)


```text
>$showev('integrate(sol,x,0,1/sqrt(3))), $2*float(%) // panjang kurva di
atas
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img129.jpeg)

### Sikloid

Berikut kita akan menghitung panjang kurva lintasan (sikloid) suatu titik pada lingkaran yang berputar ke kanan pada permukaan datar. Misalkan jari-jari lingkaran tersebut adalah r. Posisi titik pusat lingkaran pada saat t adalah:


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img130.png)

Misalkan posisi titik pada lingkaran tersebut mula-mula (0,0) dan posisinya pada saat t adalah:


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img131.png)

Berikut kita plot lintasan tersebut dan beberapa posisi lingkaran ketika t=0, t=pi/2, t=r*pi.


```text
>x &= r*(t-sin(t))
```


```text
                                                          r (t - sin(t))
```


```text
>y &= r*(1-cos(t))
```


```text
                                                          r (1 - cos(t))
```

Berikut kita gambar sikloid untuk r=1.


```text
>ex &= x-sin(x); ey &= 1-cos(x); aspect(1);
>plot2d(ex,ey,xmin=0,xmax=4pi,square=1); ...
>  plot2d("2+cos(x)","1+sin(x)",xmin=0,xmax=2pi,>add,color=blue); ...
>  plot2d([2,ex(2)],[1,ey(2)],color=red,>add); ...
>  plot2d(ex(2),ey(2),>points,>add,color=red); ...
>  plot2d("2pi+cos(x)","1+sin(x)",xmin=0,xmax=2pi,>add,color=blue); ...
>  plot2d([2pi,ex(2pi)],[1,ey(2pi)],color=red,>add);  ...
>  plot2d(ex(2pi),ey(2pi),>points,>add,color=red):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img132.jpeg)

Berikut dihitung panjang lintasan untuk 1 putaran penuh. (Jangan salah menduga bahwa panjang lintasan 1 putaran penuh sama dengan keliling lingkaran!)


```text
>ds &= radcan(sqrt(diff(ex,x)^2+diff(ey,x)^2)); $ds=trigsimp(ds) // elemen
panjang kurva sikloid
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img133.png)


```text
>ds &= trigsimp(ds); $ds
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img134.png)


```text
>$showev('integrate(ds,x,0,2*pi)) // hitung panjang sikloid satu putaran
penuh
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img135.png)


```text
>integrate(mxm("ds"),0,2*pi) // hitung secara numerik
```


```text
8
```


```text
>romberg(mxm("ds"),0,2*pi) // cara lain hitung secara numerik
```


```text
8
```

Perhatikan, seperti terlihat pada gambar, panjang sikloid lebih besar daripada keliling lingkarannya, yakni:


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img136.png)

### Kurvatur (Kelengkungan) Kurva


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img137.jpeg)

Aslinya, kelengkungan kurva diferensiabel (yakni, kurva mulus yang tidak lancip) di titik P didefinisikan melalui lingkaran oskulasi (yaitu, lingkaran yang melalui titik P dan terbaik memperkirakan, paling banyak menyinggung kurva di sekitar P). Pusat dan radius kelengkungan kurva di P adalah pusat dan radius lingkaran oskulasi. Kelengkungan adalah kebalikan dari radius kelengkungan:


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img138.png)

dengan R adalah radius kelengkungan. (Setiap lingkaran memiliki kelengkungan ini pada setiap titiknya, dapat diartikan, setiap lingkaran berputar 2pi sejauh 2piR.) Definisi ini sulit dimanipulasi dan dinyatakan ke dalam rumus untuk kurva umum. Oleh karena itu digunakan definisi lain yang ekivalen.

### Definisi Kurvatur dengan Fungsi Parametrik Panjang Kurva

Setiap kurva diferensiabel dapat dinyatakan dengan persamaan parametrik terhadap panjang kurva s:


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img139.png)

dengan x dan y adalah fungsi riil yang diferensiabel, yang memenuhi:


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img140.png)

Ini berarti bahwa vektor singgung


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img141.png)

memiliki norm 1 dan merupakan vektor singgung satuan.

Apabila kurvanya memiliki turunan kedua, artinya turunan kedua x dan y ada, maka T'(s) ada. Vektor ini merupakan normal kurva yang arahnya menuju pusat kurvatur, norm-nya merupakan nilai kurvatur (kelengkungan):


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img142.png)

Nilai


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img143.png)

disebut jari-jari (radius) kelengkungan kurva.

Bilangan riil


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img144.png)

disebut nilai kelengkungan bertanda.

Contoh: Akan ditentukan kurvatur lingkaran


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img145.png)


```text
>fx &= r*cos(t); fy &=r*sin(t);
>&assume(t>0,r>0); s &=integrate(sqrt(diff(fx,t)^2+diff(fy,t)^2),t,0,t);
s // elemen panjang kurva, panjang busur lingkaran (s)
```


```text
                                                               r t
```


```text
>&kill(s); fx &= r*cos(s/r); fy &=r*sin(s/r); // definisi ulang persamaan
parametrik terhadap s dengan substitusi t=s/r
>k &= trigsimp(sqrt(diff(fx,s,2)^2+diff(fy,s,2)^2)); $k // nilai kurvatur
lingkaran dengan menggunakan definisi di atas
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img146.png)

Untuk representasi parametrik umum, misalkan


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img147.png)

merupakan persamaan parametrik untuk kurva bidang yang terdiferensialkan dua kali. Kurvatur untuk kurva tersebut didefinisikan sebagai


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img148.png)

Selanjutnya, pembilang pada persamaan di atas dapat dicari sebagai berikut.


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img149.png)

Jadi, rumus kurvatur untuk kurva parametrik


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img150.png)

adalah


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img151.png)

Jika kurvanya dinyatakan dengan persamaan parametrik pada koordinat kutub


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img152.png)

maka rumus kurvaturnya adalah


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img153.png)

(Silakan Anda turunkan rumus tersebut!)

Contoh: Lingkaran dengan pusat (0,0) dan jari-jari r dapat dinyatakan dengan persamaan parametrik


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img154.png)

Nilai kelengkungan lingkaran tersebut adalah


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img155.png)

Hasil cocok dengan definisi kurvatur suatu kelengkungan.

Kurva


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img156.png)

dapat dinyatakan ke dalam persamaan parametrik


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img157.png)

sehingga kurvaturnya adalah


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img158.png)

Contoh: Akan ditentukan kurvatur parabola


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img159.png)


```text
>function f(x) &= a*x^2+b*x+c; $y=f(x)
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img160.png)


```text
>function k(x) &= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); $'k(x)=k(x) //
kelengkungan parabola
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img161.png)


```text
>function f(x) &= x^2+x+1; $y=f(x) // akan kita plot kelengkungan parabola
untuk a=b=c=1
```

Rumus: y=x^2+x+1


```text
>function k(x) &= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); $'k(x)=k(x) //
kelengkungan parabola
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img162.png)

Berikut kita gambar parabola tersebut beserta kurva kelengkungan, kurva jari-jari kelengkungan dan salah satu lingkaran oskulasi di titik puncak parabola. Perhatikan, puncak parabola dan jari-jari lingkaran oskulasi di puncak parabola adalah


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img163.png)

sehingga pusat lingkaran oskulasi adalah (-1/2, 5/4).


```text
>plot2d(["f(x)", "k(x)"],-2,1, color=[blue,red]); plot2d("1/k(x)",-
1.5,1,color=green,>add); ...
>plot2d("-1/2+1/k(-1/2)*cos(x)","5/4+1/k(-
1/2)*sin(x)",xmin=0,xmax=2pi,>add,color=blue):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img164.jpeg)

Untuk kurva yang dinyatakan dengan fungsi implisit


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img165.jpeg)

dengan turunan-turunan parsial


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img166.png)

berlaku


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img167.png)

sehingga kurvaturnya adalah


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img168.png)

(Silakan Anda turunkan sendiri!)

Contoh 1: Parabola


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img169.png)

dapat dinyatakan ke dalam persamaan implisit


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img170.png)


```text
>function F(x,y) &=a*x^2+b*x+c-y; $F(x,y)
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img171.png)


```text
>Fx &= diff(F(x,y),x), Fxx &=diff(F(x,y),x,2), Fy &=diff(F(x,y),y), Fxy
&=diff(diff(F(x,y),x),y), Fyy &=diff(F(x,y),y,2)
```


```text
                                                            2 a x + b
```


```text
                                                               2 a
```


```text
                                                               - 1
```


```text
                                                                0
```


```text
                                                                0
```


```text
>function k(x) &= (Fy^2*Fxx-2*Fx*Fy*Fxy+Fx^2*Fyy)/(Fx^2+Fy^2)^(3/2);
$'k(x)=k(x) // kurvatur parabola tersebut
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img172.png)

Hasilnya sama dengan sebelumnya yang menggunakan persamaan parabola biasa.

## Latihan

- Bukalah buku Kalkulus.
- Cari dan pilih beberapa (paling sedikit 5 fungsi berbeda tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian definisikan di EMT pada baris-baris perintah berikut (jika perlu tambahkan lagi).
- Untuk setiap fungsi, tentukan anti turunannya (jika ada), hitunglah integral tentu dengan batas-batas yang menarik (Anda tentukan sendiri), seperti contoh-contoh tersebut.
- Lakukan hal yang sama untuk fungsi-fungsi yang tidak dapat diintegralkan (cari sedikitnya 3 fungsi).
- Gambar grafik fungsi dan daerah integrasinya pada sumbu koordinat yang sama.
- Gunakan integral tentu untuk mencari luas daerah yang dibatasi oleh dua kurva yang berpotongan di dua titik. (Cari dan gambar kedua kurva dan arsir (warnai) daerah yang dibatasi oleh keduanya.)
- Gunakan integral tentu untuk menghitung volume benda putar kurva y= f(x) yang diputar mengelilingi sumbu x dari x=a sampai x=b, yakni

![gambar](../Images/TugasAplikom9-10Raisya25030630111/img173.jpeg)

(Pilih fungsinya dan gambar kurva dan benda putar yang dihasilkan. Anda dapat mencari contoh-contoh bagaimana cara menggambar benda hasil perputaran suatu kurva.)

- Gunakan integral tentu untuk menghitung panjang kurva y=f(x) dari x=a sampai x=b dengan menggunakan rumus:

![gambar](../Images/TugasAplikom9-10Raisya25030630111/img174.png)

(Pilih fungsi dan gambar kurvanya.)

- Apabila fungsi dinyatakan dalam koordinat kutub x=f(r,t), y=g(r,t), r=h(t), x=a bersesuaian dengan t=t0 dan x=b bersesuian dengan t=t1, maka rumus di atas akan menjadi:

![gambar](../Images/TugasAplikom9-10Raisya25030630111/img175.png)

- Pilih beberapa kurva menarik (selain lingkaran dan parabola) dari buku  kalkulus. Nyatakan setiap kurva tersebut dalam bentuk:
- a. koordinat Kartesius (persamaan y=f(x))
- b. koordinat kutub ( r=r(theta))
- c. persamaan parametrik x=x(t), y=y(t)
- d. persamaan implit F(x,y)=0
- Tentukan kurvatur masing-masing kurva dengan menggunakan keempat representasi tersebut (hasilnya harus sama).
- Gambarlah kurva asli, kurva kurvatur, kurva jari-jari lingkaran oskulasi, dan salah satu lingkaran oskulasinya.
### Jawaban Latihan: Integral dan Aplikasinya

a. Antiturunan dan integral tentu. Lima fungsi berbeda jenis dipilih. Antiturunan dicari dengan integrate tanpa batas, integral tentu dengan batas yang dipilih sendiri.


```text
>&integrate(x*exp(x),x)
>&integrate(1/(x^2+4),x)
>&integrate(sin(x)^2,x)
>&integrate(x*sqrt(1+x^2),x)
>&integrate(log(x),x)
```


```text
(x-1) E^x
atan(x/2)/2
x/2 - sin(2 x)/4
(x^2+1)^(3/2)/3
x log(x) - x
```


```text
>integrate("x*exp(x)",0,1), integrate("1/(x^2+4)",0,2)
>integrate("sin(x)^2",0,pi), integrate("x*sqrt(1+x^2)",0,1)
>integrate("log(x)",1,E)
```


```text
1    0.392699081699
1.57079632679    0.609475708249
1
```

Penjelasan hasil: hasil numerik cocok dengan Teorema Dasar Kalkulus F(b)-F(a). Misalnya untuk x e^x, F(x) = (x-1)e^x sehingga F(1)-F(0) = 0-(-1) = 1. Untuk 1/(x^2+4), F(2)-F(0) = atan(1)/2 = pi/8  0,3927. ≈ Untuk sin^2 x, hasilnya pi/2  1,5708. ≈

b. Fungsi yang tidak dapat diintegralkan secara elementer. Maxima tidak memberikan antiturunan berbentuk fungsi elementer (atau mengembalikannya dalam fungsi khusus), sehingga integral tentu dihitung secara numerik.


```text
>&integrate(sin(x)/x,x) // tidak terevaluasi
>&integrate(sqrt(1+x^3),x) // tidak terevaluasi
>integrate("exp(-x^2)",0,1)
>integrate("sin(x)/x",0,pi)
>integrate("sqrt(1+x^3)",0,2)
```


```text
integrate(sin(x)/x,x)
integrate(sqrt(x^3+1),x)
0.746824132812
1.85193705198
3.2413092632
```

Penjelasan hasil: integral e^(-x^2) dari 0 sampai 1 bernilai 0,7468 (berkaitan dengan fungsi galat erf), integral sin(x)/x dari 0 sampai pi bernilai 1,8519 (fungsi integral sinus Si(pi)), dan integral akar(1+x^3) dari 0 sampai 2 bernilai kira-kira 3,2413.

c. Grafik fungsi dan daerah integrasinya. Daerah di bawah kurva digambar sebagai poligon berarsir.


```text
>aspect(1.5); plot2d("x*exp(x)",-0.5,1.5);
>xv=linspace(0,1,100);
plot2d(xv,xv*exp(xv),>filled,style="/",fillcolor=lightgreen,>add):
>plot2d("exp(-x^2)",-3,3); xv=linspace(0,1,100);
>plot2d(xv,exp(-xv^2),>filled,style="/",fillcolor=lightblue,>add):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img176.png)

d. Luas daerah yang dibatasi dua kurva y = x^2 dan y = 8 - x^2. Kedua kurva berpotongan di dua titik, yaitu saat x^2 = 8 - x^2, sehingga x = -2 dan x = 2.


```text
% Soal: Tentukan luas daerah yang dibatasi y = x^2 dan y = 8 - x^2.
% Titik potong: x^2 = 8 - x^2  =>  x = \pm 2.
% Luas: L = \int_{-2}^{2} \bigl((8-x^2)-x^2\bigr)\,dx = \int_{-2}^{2} (8-
2x^2)\,dx
>&solve(x^2=8-x^2,x)
>&integrate(8-2*x^2,x,-2,2)
>integrate("(8-x^2)-x^2",-2,2)
>aspect(1.5); plot2d("x^2",-3,3,0,9,color=red,thickness=2);
>plot2d("8-x^2",>add,color=blue,thickness=2);
>xv=linspace(-2,2,200); n=cols(xv);
>plot2d(xv_|_xv[n:-1:1],(8-xv^2)_|_(xv[n:-
1:1]^2),>filled,style="/",fillcolor=gray,>add):
```


```text
[x = - 2, x = 2]
64/3
21.3333333333
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img177.png)

Penjelasan hasil: L = [8x - 2x^3/3] dari -2 sampai 2 = (16 - 16/3) - (-16 + 16/3) = 64/3  21,3333. ≈

e. Volume benda putar. Kurva y = sqrt(x) dari x = 0 sampai x = 4 diputar mengelilingi sumbu x.


```text
% Soal: Hitung volume benda putar y = \sqrt{x}, 0 \le x \le 4, diputar
terhadap sumbu x.
% V = \pi \int_0^4 (\sqrt{x})^2\,dx = \pi \int_0^4 x\,dx
>&integrate(%pi*x,x,0,4)
>integrate("pi*x",0,4)
>aspect(1.5); plot2d("sqrt(x)",0,4); plot2d("-sqrt(x)",>add):
>plot3d("x","sqrt(x)*cos(y)","sqrt(x)*sin(y)",xmin=0,xmax=4,ymin=0,ymax=2*pi
,>hue):
```


```text
8 %pi
25.1327412287
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img178.jpeg)

Penjelasan hasil: V = pi * [x^2/2] dari 0 sampai 4 = 8 pi 25,1327. Benda yang terbentuk berupa ≈ paraboloid (mangkuk) yang memanjang sepanjang sumbu x.

f. Panjang kurva y = x^(3/2) dari x = 0 sampai x = 1.


```text
% Soal: Hitung panjang kurva y = x^{3/2}, 0 \le x \le 1.
% S = \int_0^1 \sqrt{1+\bigl(\tfrac{3}{2}\sqrt{x}\bigr)^2}\,dx
>&integrate(sqrt(1+9*x/4),x,0,1)
>integrate("sqrt(1+(1.5*sqrt(x))^2)",0,1)
>plot2d("x^(3/2)",0,1):
```


```text
8*(13/4)^(3/2)/27 - 8/27
1.43970987337
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img179.png)

Penjelasan hasil: y' = (3/2) sqrt(x) sehingga integran adalah sqrt(1 + 9x/4). Hasilnya (8/27)((13/4)^(3/2) - 1)  1,4397, sedikit lebih panjang dari ruas garis lurus dari (0,0) ke (1,1) yang panjangnya 1,4142. ≈

g. Panjang kurva parametrik. Astroid x = cos^3 t, y = sin^3 t. Dihitung panjang seperempat astroid, 0 sampai pi/2, kemudian dikalikan 4.


```text
% Soal: Hitung panjang astroid x = \cos^3 t, y = \sin^3 t.
% S = \int_{t_0}^{t_1} \sqrt{x'(t)^2+y'(t)^2}\,dt = \int_0^{\pi/2} 3\sin t\
cos t\,dt
>integrate("3*sin(t)*cos(t)",0,pi/2)
>4*integrate("3*sin(t)*cos(t)",0,pi/2)
>t=linspace(0,2*pi,1000); plot2d(cos(t)^3,sin(t)^3,r=1.2):
```


```text
1.5
6
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img180.png)

Penjelasan hasil: x'(t) = -3 cos^2 t sin t dan y'(t) = 3 sin^2 t cos t sehingga x'^2 + y'^2 = 9 sin^2 t cos^2 t dan akarnya 3 sin t cos t (pada kuadran pertama). Integralnya 3/2, sehingga panjang seluruh astroid adalah 6.

h. Kurvatur kurva. Dipilih elips x^2/4 + y^2 = 1 yang dinyatakan dalam empat bentuk: Kartesius, kutub, parametrik, dan implisit. Kurvatur dihitung di titik (sqrt(2), sqrt(2)/2) yang bersesuaian dengan t = pi/4.


```text
% Elips: x^2/4 + y^2 = 1
% a. Kartesius : y = \sqrt{1 - x^2/4},   \kappa = \dfrac{|y''|}
{(1+y'^2)^{3/2}}
% b. Kutub     : r(\theta) = \dfrac{2}{\sqrt{1+3\sin^2\theta}},   \kappa = \
dfrac{r^2+2r'^2-rr''}{(r^2+r'^2)^{3/2}}
% c. Parametrik: x = 2\cos t,\ y = \sin t,   \kappa = \dfrac{x'y''-y'x''}
{(x'^2+y'^2)^{3/2}}
% d. Implisit  : F(x,y) = x^2/4 + y^2 - 1 = 0,   \kappa = \
dfrac{F_y^2F_{xx}-2F_xF_yF_{xy}+F_x^2F_{yy}}{(F_x^2+F_y^2)^{3/2}}
>// a. Kartesius
>y &= sqrt(1-x^2/4); dy &= diff(y,x); d2y &= diff(y,x,2);
>kc &= abs(d2y)/(1+dy^2)^(3/2); kc(sqrt(2))
>// c. Parametrik
>x &= 2*cos(t); y &= sin(t);
>kp &=
(diff(x,t)*diff(y,t,2)-diff(y,t)*diff(x,t,2))/(diff(x,t)^2+diff(y,t)^2)^(3/2
);
>&ratsimp(kp), kp(pi/4)
>// d. Implisit
>F &= x^2/4+y^2-1; Fx &= diff(F,x); Fy &= diff(F,y);
>ki &=
(Fy^2*diff(F,x,2)-2*Fx*Fy*diff(F,x,y)+Fx^2*diff(F,y,2))/(Fx^2+Fy^2)^(3/2);
>abs(ki(x=sqrt(2),y=sqrt(2)/2))
>// b. Kutub (theta=atan(1/2))
>r &= 2/sqrt(1+3*sin(a)^2);
>kr &= (r^2+2*diff(r,a)^2-r*diff(r,a,2))/(r^2+diff(r,a)^2)^(3/2);
kr(a=atan(1/2))
```


```text
// hasil Kartesius
0.505964425627
// hasil parametrik
2/(3*sin(t)^2+1)^(3/2) ,   0.505964425627
// hasil implisit
0.505964425627
// hasil kutub
0.505964425627
```

Penjelasan hasil: keempat representasi memberikan nilai kurvatur yang sama, yaitu sekitar 0,5060 di titik (sqrt(2), sqrt(2)/2), sehingga jari-jari lingkaran oskulasinya adalah 1/0,5060 1,9764. Secara umum ≈ kurvatur elips ini adalah 2/(3 sin^2 t + 1)^(3/2): terbesar (2) di ujung sumbu panjang t = 0, yaitu titik (2,0), dan terkecil (0,25) di ujung sumbu pendek t = pi/2, yaitu titik (0,1).

Gambar kurva asli, kurva kurvatur, kurva jari-jari lingkaran oskulasi, dan salah satu lingkaran oskulasinya.


```text
>t=linspace(0,2*pi,400); xs=2*cos(t); ys=sin(t);
>kurv=2/(3*sin(t)^2+1)^(3/2); // kurvatur sebagai fungsi t
>aspect(1); plot2d(xs,ys,r=3,color=blue,thickness=2); // kurva asli
>plot2d(t,kurv,>add,color=red); // kurva kurvatur
>plot2d(t,1/kurv,>add,color=green); // kurva jari-jari kurvatur
>t0=pi/4; x0=2*cos(t0); y0=sin(t0); dx=-2*sin(t0); dy=cos(t0); ddx=-
2*cos(t0); ddy=-sin(t0);
>D=dx*ddy-dy*ddx; Rr=(dx^2+dy^2)^(3/2)/abs(D); // jari-jari lingkaran
oskulasi
>xc=x0-dy*(dx^2+dy^2)/D; yc=y0+dx*(dx^2+dy^2)/D; // pusat lingkaran oskulasi
>plot2d(xc+Rr*cos(t),yc+Rr*sin(t),>add,color=black,style="--"): // lingkaran
oskulasi
```


```text
// nilai di t = pi/4
Rr = 1.97642353761,  xc = 0.53033008589,  yc = -1.06066017178
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img181.jpeg)

## Barisan dan Deret

Teori singkat. Barisan adalah daftar bilangan yang terurut x_1, x_2, x_3, ... dan dikatakan konvergen ke L jika x_n mendekati L untuk n yang membesar. Deret adalah jumlah suku-suku barisan. Deret konvergen jika barisan jumlah parsialnya konvergen. Contoh: deret geometri dengan rasio r konvergen jika |r| < 1 dan jumlahnya a/(1-r); deret harmonik divergen.


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img182.jpeg)

(Catatan: bagian ini belum lengkap. Anda dapat membaca contoh-contoh pengguanaan EMT dan Maxima untuk menghitung limit barisan, rumus jumlah parsial suatu deret, jumlah tak hingga suatu deret konvergen, dan sebagainya. Anda dapat mengeksplor contoh-contoh di EMT atau perbagai panduan penggunaan Maxima di software Maxima atau dari Internet.)

Barisan dapat didefinisikan dengan beberapa cara di dalam EMT, di antaranya:

- dengan cara yang sama seperti mendefinisikan vektor dengan elemen-elemen beraturan (menggunakan titik dua ":");
- menggunakan perintah "sequence" dan rumus barisan (suku ke -n);
- menggunakan perintah "iterate" atau "niterate";
- menggunakan fungsi Maxima "create_list" atau "makelist" untuk menghasilkan barisan simbolik;
- menggunakan fungsi biasa yang inputnya vektor atau barisan;
- menggunakan fungsi rekursif. EMT menyediakan beberapa perintah (fungsi) terkait barisan, yakni:
- sum: menghitung jumlah semua elemen suatu barisan
- cumsum: jumlah kumulatif suatu barisan
- differences: selisih antar elemen-elemen berturutan EMT juga dapat digunakan untuk menghitung jumlah deret berhingga maupun deret tak hingga, dengan menggunakan perintah (fungsi) "sum". Perhitungan dapat dilakukan secara numerik maupun simbolik dan eksak.
Berikut adalah beberapa contoh perhitungan barisan dan deret menggunakan EMT.


```text
>1:10 // barisan sederhana
```


```text
[1,  2,  3,  4,  5,  6,  7,  8,  9,  10]
```


```text
>1:2:30
```


```text
[1,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29]
```

## Iterasi dan Barisan

EMT menyediakan fungsi iterate("g(x)", x0, n) untuk melakukan iterasi


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img183.png)

Berikut ini disajikan contoh-contoh penggunaan iterasi dan rekursi dengan EMT. Contoh pertama menunjukkan pertumbuhan dari nilai awal 1000 dengan laju pertambahan 5%, selama 10 periode.


```text
>q=1.05; iterate("x*q",1000,n=10)'
```


```text
         1000
         1050
       1102.5
      1157.63
      1215.51
      1276.28
       1340.1
       1407.1
      1477.46
      1551.33
      1628.89
```

Contoh berikutnya memperlihatkan bahaya menabung di bank pada masa sekarang! Dengan bunga tabungan sebesar 6% per tahun atau 0.5% per bulan dipotong pajak 20%, dan biaya administrasi 10000 per bulan, tabungan sebesar 1 juta tanpa diambil selama sekitar 10 tahunan akan habis diambil oleh bank!


```text
>r=0.005; plot2d(iterate("(1+0.8*r)*x-10000",1000000,n=130)):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img184.jpeg)

Silakan Anda coba-coba, dengan tabungan minimal berapa agar tidak akan habis diambil oleh bank dengan ketentuan bunga dan biaya administrasi seperti di atas.

Berikut adalah perhitungan minimal tabungan agar aman di bank dengan bunga sebesar r dan biaya administrasi a, pajak bunga 20%.


```text
>$solve(0.8*r*A-a,A), $% with [r=0.005, a=10]
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img185.png)

Berikut didefinisikan fungsi untuk menghitung saldo tabungan, kemudian dilakukan iterasi.


```text
>function saldo(x,r,a) := round((1+0.8*r)*x-a,2);
>iterate({{"saldo",0.005,10}},1000,n=6)
```


```text
[1000,  994,  987.98,  981.93,  975.86,  969.76,  963.64]
```


```text
>iterate({{"saldo",0.005,10}},2000,n=6)
```


```text
[2000,  1998,  1995.99,  1993.97,  1991.95,  1989.92,  1987.88]
```


```text
>iterate({{"saldo",0.005,10}},2500,n=6)
```


```text
[2500,  2500,  2500,  2500,  2500,  2500,  2500]
```

Tabungan senilai 2,5 juta akan aman dan tidak akan berubah nilai (jika tidak ada penarikan), sedangkan jika tabungan awal kurang dari 2,5 juta, lama kelamaan akan berkurang meskipun tidak pernah dilakukan penarikan uang tabungan.


```text
>iterate({{"saldo",0.005,10}},3000,n=6)
```


```text
[3000,  3002,  3004.01,  3006.03,  3008.05,  3010.08,  3012.12]
```

Tabungan yang lebih dari 2,5 juta baru akan bertambah jika tidak ada penarikan.

Untuk barisan yang lebih kompleks dapat digunakan fungsi "sequence()". Fungsi ini menghitung nilai-nilai x[n] dari semua nilai sebelumnya, x[1],...,x[n-1] yang diketahui. Berikut adalah contoh barisan Fibonacci.


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img186.png)


```text
>sequence("x[n-1]+x[n-2]",[1,1],15)
```


```text
[1,  1,  2,  3,  5,  8,  13,  21,  34,  55,  89,  144,  233,  377,  610]
```

Barisan Fibonacci memiliki banyak sifat menarik, salah satunya adalah akar pangkat ke-n suku ke-n akan konvergen ke pecahan emas:


```text
>$'(1+sqrt(5))/2=float((1+sqrt(5))/2)
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img187.png)


```text
>plot2d(sequence("x[n-1]+x[n-2]",[1,1],250)^(1/(1:250))):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img188.jpeg)

Barisan yang sama juga dapat dihasilkan dengan menggunakan loop.


```text
>x=ones(500); for k=3 to 500; x[k]=x[k-1]+x[k-2]; end;
```

Rekursi dapat dilakukan dengan menggunakan rumus yang tergantung pada semua elemen sebelumnya. Pada contoh berikut, elemen ke-n merupakan jumlah (n-1) elemen sebelumnya, dimulai dengan 1 (elemen ke-1). Jelas, nilai elemen ke-n adalah 2^(n-2), untuk n=2, 4, 5, ....


```text
>sequence("sum(x)",1,10)
```


```text
[1,  1,  2,  4,  8,  16,  32,  64,  128,  256]
```

Selain menggunakan ekspresi dalam x dan n, kita juga dapat menggunakan fungsi.

Pada contoh berikut, digunakan iterasi


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img189.png)

dengan A suatu matriks 2x2, dan setiap x[n] merupakan matriks/vektor 2x1.


```text
>
>A=[1,1;1,2]; function suku(x,n) := A.x[,n-1]
>sequence("suku",[1;1],6)
```


```text
            1             2             5            13            34
89
            1             3             8            21            55
144
```

Hasil yang sama juga dapat diperoleh dengan menggunakan fungsi perpangkatan matriks "matrixpower()". Cara ini lebih cepat, karena hanya menggunakan perkalian matriks sebanyak log_2(n).

Rumus: x_n=A.x_{n-1}=A^2.x_{n-2}=A^3.x_{n-3}= ... = A^{n-1}.x_1.


```text
>sequence("matrixpower(A,n).[1;1]",1,6)
```


```text
            1             5            13            34            89
233
            1             8            21            55           144
377
```

## Spiral Theodorus


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img190.jpeg)

Spiral Theodorus (spiral segitiga siku-siku) dapat digambar secara rekursif. Rumus rekursifnya adalah:


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img191.png)

yang menghasilkan barisan bilangan kompleks.


```text
>function g(n) := 1+I/sqrt(n)
```

Rekursinya dapat dijalankan sebanyak 17 untuk menghasilkan barisan 17 bilangan kompleks, kemudian digambar bilangan-bilangan kompleksnya.


```text
>x=sequence("g(n-1)*x[n-1]",1,17); plot2d(x,r=3.5); textbox(latex("Spiral\
Theodorus"),0.4):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img192.jpeg)

Selanjutnya dihubungan titik 0 dengan titik-titik kompleks tersebut menggunakan loop.


```text
>for i=1:cols(x); plot2d([0,x[i]],>add); end:
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img193.jpeg)

Spiral tersebut juga dapat didefinisikan menggunakan fungsi rekursif, yang tidak memmerlukan indeks dan bilangan kompleks. Dalam hal ini diigunakan vektor kolom pada bidang.


```text
>function gstep (v) ...
  w=[-v[2];v[1]];
  return v+w/norm(w);
  endfunction
```

Jika dilakukan iterasi 16 kali dimulai dari [1;0] akan didapatkan matriks yang memuat vektor-vektor dari setiap iterasi.


```text
>x=iterate("gstep",[1;0],16); plot2d(x[1],x[2],r=3.5,>points):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img194.jpeg)

## Kekonvergenan

Terkadang kita ingin melakukan iterasi sampai konvergen. Apabila iterasinya tidak konvergen setelah ditunggu lama, Anda dapat menghentikannya dengan menekan tombol [ESC].


```text
>iterate("cos(x)",1) // iterasi x(n+1)=cos(x(n)), dengan x(0)=1.
```


```text
0.739085133216
```

Iterasi tersebut konvergen ke penyelesaian persamaan


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img195.jpeg)

Iterasi ini juga dapat dilakukan pada interval, hasilnya adalah barisan interval yang memuat akar tersebut.


```text
>hasil := iterate("cos(x)",~1,2~) //iterasi x(n+1)=cos(x(n)), dengan
interval awal (1, 2)
```


```text
~0.739085133211,0.7390851332133~
```

Jika interval hasil tersebut sedikit diperlebar, akan terlihat bahwa interval tersebut memuat akar persamaan x=cos(x).


```text
>h=expand(hasil,100), cos(h) << h
```


```text
~0.73908513309,0.73908513333~
1
```

Iterasi juga dapat digunakan pada fungsi yang didefinisikan.


```text
>function f(x) := (x+2/x)/2
```

Iterasi x(n+1)=f(x(n)) akan konvergen ke akar kuadrat 2.


```text
>iterate("f",2), sqrt(2)
```


```text
1.41421356237
1.41421356237
```

Jika pada perintah iterate diberikan tambahan parameter n, maka hasil iterasinya akan ditampilkan mulai dari iterasi pertama sampai ke-n.


```text
>iterate("f",2,5)
```


```text
[2,  1.5,  1.41667,  1.41422,  1.41421,  1.41421]
```

Untuk iterasi ini tidak dapat dilakukan terhadap interval.


```text
>niterate("f",~1,2~,5)
```


```text
[ ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~ ]
```

Perhatikan, hasil iterasinya sama dengan interval awal. Alasannya adalah perhitungan dengan interval bersifat terlalu longgar. Untuk meingkatkan perhitungan pada ekspresi dapat digunakan pembagian intervalnya, menggunakan fungsi ieval().


```text
>function s(x) := ieval("(x+2/x)/2",x,10)
```

Selanjutnya dapat dilakukan iterasi hingga diperoleh hasil optimal, dan intervalnya tidak semakin mengecil. Hasilnya berupa interval yang memuat akar persamaan:


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img196.png)

Satu-satunya solusi adalah


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img197.png)


```text
>iterate("s",~1,2~)
```


```text
~1.41421356236,1.41421356239~
```

Fungsi "iterate()" juga dapat bekerja pada vektor. Berikut adalah contoh fungsi vektor, yang menghasilkan rata-rata aritmetika dan rata-rata geometri.


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img198.png)

Iterasi ke-n disimpan pada vektor kolom x[n].


```text
>function g(x) := [(x[1]+x[2])/2;sqrt(x[1]*x[2])]
```

Iterasi dengan menggunakan fungsi tersebut akan konvergen ke rata-rata aritmetika dan geometri dari nilai- nilai awal.


```text
>iterate("g",[1;5])
```


```text
      2.60401
      2.60401
```

Hasil tersebut konvergen agak cepat, seperti kita cek sebagai berikut.


```text
>iterate("g",[1;5],4)
```


```text
            1             3       2.61803       2.60403       2.60401
            5       2.23607       2.59002       2.60399       2.60401
```

Iterasi pada interval dapat dilakukan dan stabil, namun tidak menunjukkan bahwa limitnya pada batas- batas yang dihitung.


```text
>iterate("g",[~1~;~5~],4)
```


```text
Interval 2 x 5 matrix
```


```text
~0.999999999999999778,1.00000000000000022~     ...
~4.99999999999999911,5.00000000000000089~     ...
```

Iterasi berikut konvergen sangat lambat.


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img199.png)


```text
>iterate("sqrt(x)",2,10)
```


```text
[2,  1.41421,  1.18921,  1.09051,  1.04427,  1.0219,  1.01089,  1.00543,
1.00271,  1.00135,
1.00068]
```

Kekonvergenan iterasi tersebut dapat dipercepatdengan percepatan Steffenson:


```text
>steffenson("sqrt(x)",2,10)
```


```text
[1.04888,  1.00028,  1,  1]
```

## Iterasi menggunakan Loop yang ditulis Langsung

Berikut adalah beberapa contoh penggunaan loop untuk melakukan iterasi yang ditulis langsung pada baris perintah.


```text
>x=2; repeat x=(x+2/x)/2; until x^2~=2; end; x,
```


```text
1.41421356237
```

Penggabungan matriks menggunakan tanda "|" dapat digunakan untuk menyimpan semua hasil iterasi.


```text
>v=[1]; for i=2 to 8; v=v|(v[i-1]*i); end; v,
```


```text
[1,  2,  6,  24,  120,  720,  5040,  40320]
```

hasil iterasi juga dapat disimpan pada vektor yang sudah ada.


```text
>v=ones(1,100); for i=2 to cols(v); v[i]=v[i-1]*i; end; ...
>plot2d(v,logplot=1); textbox(latex(&log(n)),x=0.5):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img200.jpeg)


```text
>A =[0.5,0.2;0.7,0.1]; b=[2;2]; ...
```


```text
>x=[1;1]; repeat xnew=A.x-b; until all(xnew~=x); x=xnew; end; ...
>x,
```


```text
     -7.09677
     -7.74194
```


```text
>//
```

## Iterasi di dalam Fungsi

Fungsi atau program juga dapat menggunakan iterasi dan dapat digunakan untuk melakukan iterasi. Berikut adalah beberapa contoh iterasi di dalam fungsi.

Contoh berikut adalah suatu fungsi untuk menghitung berapa lama suatu iterasi konvergen. Nilai fungsi tersebut adalah hasil akhir iterasi dan banyak iterasi sampai konvergen.


```text
>function map hiter(f$,x0) ...
  x=x0;
  maxiter=0;
  repeat
    xnew=f$(x);
    maxiter=maxiter+1;
    until xnew~=x;
    x=xnew;
  end;
  return maxiter;
  endfunction
```

Misalnya, berikut adalah iterasi untuk mendapatkan hampiran akar kuadrat 2, cukup cepat, konvergen pada iterasi ke-5, jika dimulai dari hampiran awal 2.


```text
>hiter("(x+2/x)/2",2)
```


```text
5
```

Karena fungsinya didefinisikan menggunakan "map". maka nilai awalnya dapat berupa vektor.


```text
>x=1.5:0.1:10; hasil=hiter("(x+2/x)/2",x); ...
>  plot2d(x,hasil):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img201.jpeg)

Dari gambar di atas terlihat bahwa kekonvergenan iterasinya semakin lambat, untuk nilai awal semakin besar, namun penambahnnya tidak kontinu. Kita dapat menemukan kapan maksimum iterasinya bertambah.


```text
>hasil[1:10]
```


```text
[4,  5,  5,  5,  5,  5,  6,  6,  6,  6]
```


```text
>x[nonzeros(differences(hasil))]
```


```text
[1.5,  2,  3.4,  6.6]
```

maksimum iterasi sampai konvergen meningkat pada saat nilai awalnya 1.5, 2, 3.4, dan 6.6.

Contoh berikutnya adalah metode Newton pada polinomial kompleks berderajat 3.


```text
>p &= x^3-1; newton &= x-p/diff(p,x); $newton
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img202.png)

Selanjutnya didefinisikan fungsi untuk melakukan iterasi (aslinya 10 kali).


```text
>function iterasi(f$,x,n=10) ...
  loop 1 to n; x=f$(x); end;
  return x;
  endfunction
```

Kita mulai dengan menentukan titik-titik grid pada bidang kompleksnya.


```text
>r=1.5; x=linspace(-r,r,501); Z=x+I*x'; W=iterasi(newton,Z);
```

Berikut adalah akar-akar polinomial di atas.


```text
>z=&solve(p)()
```


```text
[ -0.5+0.866025i,  -0.5-0.866025i,  1+0i  ]
```

Untuk menggambar hasil iterasinya, dihitung jarak dari hasil iterasi ke-10 ke masing-masing akar, kemudian digunakan untuk menghitung warna yang akan digambar, yang menunjukkan limit untuk masing-masing nilai awal.

Fungsi plotrgb() menggunakan jendela gambar terkini untuk menggambar warna RGB sebagai matriks.


```text
>C=rgb(max(abs(W-z[1]),1),max(abs(W-z[2]),1),max(abs(W-z[3]),1)); ...
>  plot2d(none,-r,r,-r,r); plotrgb(C):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img203.jpeg)

## Iterasi Simbolik

Seperti sudah dibahas sebelumnya, untuk menghasilkan barisan ekspresi simbolik dengan Maxima dapat digunakan fungsi makelist().


```text
>&powerdisp:true // untuk menampilkan deret pangkat mulai dari suku
berpangkat terkecil
```


```text
                                          true
```


```text
>deret &= makelist(taylor(exp(x),x,0,k),k,1,3); $deret // barisan deret
Taylor untuk e^x
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img204.png)

Untuk mengubah barisan deret tersebut menjadi vektor string di EMT digunakan fungsi mxm2str(). Selanjutnya, vektor string/ekspresi hasilnya dapat digambar seperti menggambar vektor eskpresi pada EMT.


```text
>plot2d("exp(x)",0,3); // plot fungsi aslinya, e^x
>plot2d(mxm2str("deret"),>add,color=4:6): // plot ketiga deret taylor
hampiran fungsi tersebut
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img205.jpeg)

Selain cara di atas dapat juga dengan cara menggunakan indeks pada vektor/list yang dihasilkan.


```text
>$deret[3]
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img206.png)


```text
>plot2d(["exp(x)",&deret[1],&deret[2],&deret[3]],0,3,color=1:4):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img207.jpeg)


```text
>$sum(sin(k*x)/k,k,1,5)
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img208.png)

Berikut adalah cara menggambar kurva


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img209.png)


```text
>plot2d(&sum(sin((2*k+1)*x)/(2*k+1),k,0,20),0,2pi):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img210.jpeg)

Hal serupa juga dapat dilakukan dengan menggunakan matriks, misalkan kita akan menggambar kurva


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img211.jpeg)


```text
>x=linspace(0,2pi,1000); k=1:100; y=sum(sin(k*x')/k)'; plot2d(x,y):
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img212.jpeg)

## Tabel Fungsi

Terdapat cara menarik untuk menghasilkan barisan dengan ekspresi Maxima. Perintah mxmtable() berguna untuk menampilkan dan menggambar barisan dan menghasilkan barisan sebagai vektor kolom.

Sebagai contoh berikut adalah barisan turunan ke-n x^x di x=1.


```text
>mxmtable("diffat(x^x,x=1,n)","n",1,8,frac=1);
```


```text
        1
        2
        3
        8
       10
       54
      -42
      944
```


```text
>
```


```text
>$'sum(k, k, 1, n) = factor(ev(sum(k, k, 1, n),simpsum=true)) //
simpsum:menghitung deret secara simbolik
```

Rumus: \sum_{k=1}^{n}{k}=\frac{n\,\left(n+1\right)}{2}


```text
>$'sum(1/(3^k+k), k, 0, inf) = factor(ev(sum(1/(3^k+k), k, 0,
inf),simpsum=true))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img213.png)

Di sini masih gagal, hasilnya tidak dihitung.


```text
>
>$'sum(1/x^2, x, 1, inf)= ev(sum(1/x^2, x, 1, inf),simpsum=true) // ev:
menghitung nilai ekspresi
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img214.png)


```text
>$'sum((-1)^(k-1)/k, k, 1, inf) = factor(ev(sum((-1)^(x-1)/x, x, 1,
inf),simpsum=true))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img215.png)

Di sini masih gagal, hasilnya tidak dihitung.


```text
>$'sum((-1)^k/(2*k-1), k, 1, inf) = factor(ev(sum((-1)^k/(2*k-1), k, 1,
inf),simpsum=true))
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img216.png)


```text
>$ev(sum(1/n!, n, 0, inf),simpsum=true)
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img217.png)

Di sini masih gagal, hasilnya tidak dihitung, harusnya hasilnya e.


```text
>&assume(abs(x)<1); $'sum(a*x^k, k, 0, inf)=ev(sum(a*x^k, k, 0,
inf),simpsum=true), &forget(abs(x)<1);
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img218.png)

Deret geometri tak hingga, dengan asumsi rasional antara -1 dan 1.


```text
>$'sum(x^k/k!,k,0,inf)=ev(sum(x^k/k!,k,0,inf),simpsum=true)
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img219.png)


```text
>$limit(sum(x^k/k!,k,0,n),n,inf)
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img220.png)


```text
>function d(n) &= sum(1/(k^2-k),k,2,n); $'d(n)=d(n)
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img221.png)


```text
>$d(10)=ev(d(10),simpsum=true)
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img222.png)


```text
>$d(100)=ev(d(100),simpsum=true)
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img223.png)

## Deret Taylor

Deret Taylor suatu fungsi f yang diferensiabel sampai tak hingga di sekitar x=a adalah:


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img224.png)


```text
>$'e^x =taylor(exp(x),x,0,10) // deret Taylor e^x di sekitar x=0, sampai
suku ke-11
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img225.png)


```text
>$'log(x)=taylor(log(x),x,1,10)// deret log(x) di sekitar x=1
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img226.jpeg)

## Jawaban Pertanyaan dalam Notebook

Berikut jawaban untuk pertanyaan dan perintah pembuktian yang terdapat pada teks notebook.

### 1. Mengapa turunan x^n adalah n x^(n-1)?

Dengan teorema binomial, (x+h)^n = x^n + n x^(n-1) h + (n(n-1)/2) x^(n-2) h^2 + ... + h^n. Maka selisih dibagi h memberikan:


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img227.png)

Semua suku selain suku pertama memuat faktor h, sehingga lenyap ketika h menuju 0. Jadi limitnya adalah n x^(n-1).

### 2. Mengapa turunan sin x adalah cos x?

Dari rumus jumlah dua sudut, sin(x+h) = sin x cos h + cos x sin h. Maka:


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img228.jpeg)

karena limit (cos h - 1)/h = 0 dan limit (sin h)/h = 1 untuk h menuju 0.

### 3. Mengapa turunan log x adalah 1/x?

Dengan sifat logaritma, log(x+h) - log x = log(1 + h/x). Maka:


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img229.jpeg)

karena (1+u)^(1/u) menuju e ketika u = h/x menuju 0.

### 4. Turunan 1/x


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img230.png)

### 5. Turunan x^x

Dengan asumsi x > 0, misalkan y = x^x. Logaritma kedua ruas memberikan log y = x log x. Menurunkan kedua ruas: y'/y = log x + 1. Jadi y' = x^x (log x + 1), sesuai hasil Maxima.

### 6. Turunan arcsin x dan tan x

Misalkan y = arcsin x, maka sin y = x. Menurunkan secara implisit: cos y * y' = 1, sehingga y' = 1/cos y = 1/sqrt(1 - x^2) karena cos y = sqrt(1 - sin^2 y) pada selang [-pi/2, pi/2]. Untuk tan x = sin x / cos x, aturan hasil bagi memberikan (cos^2 x + sin^2 x)/cos^2 x = 1/cos^2 x.

### 7. Kebenaran integral e^(-x^2) dari 0 sampai tak hingga

Misalkan I adalah nilai integralnya. Maka I^2 = integral ganda dari e^(-(x^2+y^2)) pada kuadran pertama. Dengan koordinat kutub x = r cos(theta), y = r sin(theta), dx dy = r dr d(theta):


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img231.jpeg)

### 8. Keliling lingkaran K = 2 pi r

Dengan persamaan parametrik x = r cos t dan y = r sin t, 0 <= t <= 2 pi, maka x'(t) = -r sin t dan y'(t) = r cos t sehingga:


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img232.jpeg)

### 9. Tabungan minimal agar tidak habis diambil bank

Saldo bulanan berubah menurut x_(n+1) = (1 + 0,8 r) x_n - a dengan r = 0,005 dan a = 10000. Saldo tidak menyusut jika bunga bersih per bulan paling sedikit sama dengan biaya administrasi, yaitu 0,8 r A >= a, sehingga A >= a/(0,8 r) = 10000/0,004 = 2.500.000. Jadi tabungan minimal Rp2.500.000. Untuk A = 1.000.000, bunga bersih hanya Rp4.000 per bulan sehingga saldo terus berkurang Rp6.000 per bulan.


```text
>r=0.005; a=10000; A=a/(0.8*r)
>plot2d(iterate("(1+0.8*r)*x-a",3000000,n=130)):
```


```text
2500000
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img233.png)

### 10. Penurunan rumus kurvatur (kutub dan implisit)

Kutub: dari x = r(theta) cos(theta) dan y = r(theta) sin(theta) diperoleh x' = r' cos(theta) - r sin(theta), y' = r' sin(theta) + r cos(theta), x'' dan y'' dengan menurunkan sekali lagi. Substitusi ke rumus kurvatur parametrik, kemudian disederhanakan memakai cos^2 + sin^2 = 1, menghasilkan pembilang r^2 + 2r'^2 - r r'' dan penyebut (r^2 + r'^2)^(3/2). Implisit: dari F(x,y) = 0 diperoleh y' = -F_x/F_y, dan turunan kedua y'' dihitung dengan aturan rantai: y'' = -(F_xx F_y^2 - 2F_xy F_x F_y + F_yy F_x^2)/F_y^3. Dengan kurvatur kappa = |y''|/(1 + y'^2)^(3/2) dan 1 + y'^2 = (F_x^2 + F_y^2)/F_y^2 diperoleh rumus pada notebook.

## Contoh Soal Tambahan

Soal-soal berikut ditulis sendiri sebagai latihan tambahan. Soal ditulis dalam format LaTeX pada komentar.

### Soal 1. Limit


```text
% Hitung \lim_{x\to 0} \dfrac{e^{3x}-1}{x}.
>&limit((exp(3*x)-1)/x,x,0)
>plot2d("(exp(3*x)-1)/x",-1,1); plot2d(0,3,>points,style="ow",>add):
```


```text
3
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img234.png)

Penjelasan: dengan memisalkan u = 3x, limitnya sama dengan 3 * lim (e^u - 1)/u = 3 * 1 = 3. Grafik mendekati 3 ketika x mendekati 0 dari kiri maupun kanan.

### Soal 2. Turunan dan titik kritis


```text
% Diberikan f(x) = \dfrac{x^2+1}{x-1}. Tentukan f'(x) dan titik-titik
kritisnya.
>function f(x) &= (x^2+1)/(x-1)
>&diff(f(x),x) | ratsimp
>&solve(diff(f(x),x)=0,x)
>plot2d("(x^2+1)/(x-1)",-3,5,-10,10); plot2d("(x^2-2*x-1)/(x-
1)^2",>add,color=red):
```


```text
(x^2+1)/(x-1)
(x^2 - 2 x - 1)/(x - 1)^2
[x = 1 - sqrt(2), x = sqrt(2) + 1]
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img235.jpeg)

Penjelasan: dengan aturan hasil bagi f'(x) = (2x(x-1) - (x^2+1))/(x-1)^2 = (x^2-2x-1)/(x-1)^2. Titik kritis memenuhi x^2-2x-1 = 0 sehingga x = 1 +- sqrt(2)  -0,4142 dan 2,4142. Fungsi tidak terdefinisi di x = 1 ≈ (asimtot tegak).

### Soal 3. Integral tak tentu dan tentu


```text
% Hitung \int x^2\ln x\,dx dan \int_1^e x^2\ln x\,dx.
>&integrate(x^2*log(x),x)
>&integrate(x^2*log(x),x,1,E)
>integrate("x^2*log(x)",1,E)
```


```text
x^3 log(x)/3 - x^3/9
(2 E^3 + 1)/9
4.57456376071
```

Penjelasan: dengan integral parsial (u = ln x, dv = x^2 dx) diperoleh x^3 ln x / 3 - x^3/9. Pada batas 1 sampai e: (e^3/3 - e^3/9) - (-1/9) = (2e^3 + 1)/9  4,5746. ≈

### Soal 4. Luas daerah


```text
% Tentukan luas daerah yang dibatasi y = \sin x dan y = \cos x pada \pi/4 \
le x \le 5\pi/4.
>&integrate(sin(x)-cos(x),x,%pi/4,5*%pi/4)
>integrate("abs(sin(x)-cos(x))",pi/4,5*pi/4)
>plot2d("sin(x)",pi/4,5*pi/4,color=red); plot2d("cos(x)",>add,color=blue):
```


```text
2^(3/2)
2.82842712475
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img236.png)

Penjelasan: pada selang tersebut sin x >= cos x. Luasnya [-cos x - sin x] dari pi/4 sampai 5pi/4 = (sqrt(2)/2 + sqrt(2)/2) + (sqrt(2)/2 + sqrt(2)/2) = 2 sqrt(2)  2,8284. ≈

### Soal 5. Barisan yang konvergen


```text
% Barisan x_{n+1} = \dfrac{1}{2}\left(x_n+\dfrac{2}{x_n}\right),\ x_0 = 1.
Tunjukkan bahwa barisan konvergen ke \sqrt{2}.
>x=iterate("(x+2/x)/2",1,n=6)
>sqrt(2)
>plot2d(x,>points,>addpoints):
```


```text
[1,  1.5,  1.41667,  1.41422,  1.41421,  1.41421,  1.41421]
1.41421356237
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img237.png)

Penjelasan: jika barisan konvergen ke L maka L = (L + 2/L)/2, sehingga L^2 = 2 dan L = sqrt(2). Hasil iterasi memperlihatkan konvergensi sangat cepat: sudah sama sampai 12 angka desimal pada suku ke-5.

### Soal 6. Deret Taylor


```text
% Tentukan polinom Taylor sin x berderajat 7 di x=0 dan bandingkan dengan
sin(1).
>&taylor(sin(x),x,0,7)
>&taylor(sin(x),x,0,7), %,x=1; sin(1)
>plot2d("sin(x)",-2*pi,2*pi); plot2d("x-x^3/6+x^5/120-
x^7/5040",>add,color=red,style="--"):
```


```text
x - x^3/6 + x^5/120 - x^7/5040
0.841468253968    0.841470984808
```


![gambar](../Images/TugasAplikom9-10Raisya25030630111/img238.png)

Penjelasan: di sekitar x = 0 kedua grafik hampir berimpit, dan di x = 1 selisihnya hanya sekitar 2,7 x 10^-6. Semakin jauh dari 0 selisih semakin besar sehingga diperlukan derajat yang lebih tinggi.
