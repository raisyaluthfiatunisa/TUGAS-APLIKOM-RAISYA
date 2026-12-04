# Statistika dengan EMT

## EMT untuk Statistika

Uraian materi (teori). Statistika deskriptif meringkas data melalui ukuran pemusatan (rata-rata, median) dan ukuran penyebaran (simpangan baku, kuartil). Statistika inferensial memakai distribusi peluang untuk menarik kesimpulan tentang populasi dari sampel. Rumus dasar yang dipakai pada notebook ini:


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img000.png)

Fungsi dev() di EMT menghitung simpangan baku sampel s (pembagi n-1), mean() menghitung rata-rata, dan median() menghitung median.

Pada notebook ini, kita memperagakan plot statistik utama, uji statistik, dan distribusi di Euler.

Kita mulai dengan beberapa statistik deskriptif. Ini bukan pengantar statistika, sehingga Anda mungkin memerlukan latar belakang untuk memahami rinciannya.

Misalkan kita memiliki hasil pengukuran berikut. Kita ingin menghitung nilai rata-rata dan simpangan baku hasil pengukuran.


```text
>M=[1000,1004,998,997,1002,1001,998,1004,998,997]; ...
>median(M), mean(M), dev(M),
```


```text
999
999.9
2.72641400622
```

Kita dapat menggambar plot kotak-garis (box-and-whiskers plot) untuk data tersebut. Pada kasus ini tidak ada pencilan (outlier).


```text
>aspect(1.75); boxplot(M):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img001.jpeg)

Kita menghitung peluang suatu nilai lebih besar dari 1005, dengan mengasumsikan nilai-nilai hasil pengukuran berasal dari distribusi normal.

Semua fungsi distribusi di Euler berakhiran ...dis dan menghitung fungsi distribusi kumulatif (CDF).


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img002.jpeg)

Kita cetak hasilnya dalam % dengan ketelitian 2 digit menggunakan fungsi print.


```text
>print((1-normaldis(1005,mean(M),dev(M)))*100,2,unit=" %")
```


```text
      3.07 %
```

Untuk contoh berikutnya, kita misalkan jumlah laki-laki pada rentang tinggi badan tertentu sebagai berikut.


```text
>r=155.5:4:187.5; v=[22,71,136,169,139,71,32,8];
```

Berikut plot distribusinya.


```text
>plot2d(r,v,a=150,b=200,c=0,d=190,bar=1,style="\/"):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img003.jpeg)

Kita dapat memasukkan data mentah semacam itu ke dalam sebuah tabel.

Tabel adalah salah satu cara menyimpan data statistik. Tabel kita memuat tiga kolom: awal rentang, akhir rentang, dan banyaknya laki-laki dalam rentang tersebut.

Tabel dapat dicetak dengan judul kolom (header). Kita gunakan vektor string untuk menetapkan header.


```text
>T:=r[1:8]' | r[2:9]' | v'; writetable(T,labc=["BB","BA","Frek"])
```


```text
        BB        BA      Frek
     155.5     159.5        22
     159.5     163.5        71
     163.5     167.5       136
     167.5     171.5       169
     171.5     175.5       139
     175.5     179.5        71
     179.5     183.5        32
     183.5     187.5         8
```

Jika kita memerlukan rata-rata dan statistik lain dari tinggi badan, kita perlu menghitung titik tengah tiap rentang. Kita dapat menggunakan dua kolom pertama tabel untuk ini.

Simbol "|" digunakan untuk memisahkan kolom, fungsi "writetable" digunakan untuk menulis tabel, dan opsi "labc" digunakan untuk menentukan judul kolom.


```text
>(T[,1]+T[,2])/2 // the midpoint of each interval
```


```text
        157.5
        161.5
        165.5
        169.5
        173.5
        177.5
        181.5
        185.5
```

Tetapi lebih mudah jika rentang dilipat (konvolusi) dengan vektor [1/2,1/2].


```text
>M=fold(r,[0.5,0.5])
```


```text
[157.5,  161.5,  165.5,  169.5,  173.5,  177.5,  181.5,  185.5]
```

Sekarang kita dapat menghitung rata-rata dan simpangan baku sampel dengan frekuensi yang diberikan.


```text
>{m,d}=meandev(M,v); m, d,
```


```text
169.901234568
5.98912964449
```

Mari kita tambahkan distribusi normal dari nilai-nilai tersebut pada plot batang di atas. Rumus distribusi normal dengan rata-rata m dan simpangan baku d adalah:


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img004.jpeg)

Karena nilainya antara 0 dan 1, agar dapat digambar pada plot batang, nilainya harus dikalikan dengan 4 kali banyaknya seluruh data.


```text
>
>plot2d("qnormal(x,m,d)*sum(v)*4", ...
>  xmin=min(r),xmax=max(r),thickness=3,add=1):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img005.jpeg)

## Tabel

Teori singkat. Data statistik umumnya disimpan dalam tabel, yaitu baris-baris pengamatan dan kolom- kolom peubah. Peubah dapat bersifat numerik (misalnya usia) atau kategorik (misalnya jenis kelamin). Untuk data berkelompok, rata-rata dan simpangan baku dihitung memakai titik tengah kelas m_i dan frekuensi f_i.


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img006.png)

Pada direktori notebook ini terdapat sebuah file berisi tabel. Data tersebut merupakan hasil sebuah survei. Berikut empat baris pertama file tersebut. Data berasal dari buku daring berbahasa Jerman "Einführung in die Statistik mit R" karya A. Handl.


```text
>printfile("table.dat",4);
```


```text
Person Sex Age Titanic Evaluation Tip Problem
1 m 30 n . 1.80 n
2 f 23 y g 1.80 n
3 f 26 y g 1.80 y
```

Tabel tersebut memuat 7 kolom berupa bilangan atau token (string). Kita ingin membaca tabel dari file. Pertama, kita gunakan terjemahan token kita sendiri.

Untuk itu, kita mendefinisikan himpunan token. Fungsi strtokens() menghasilkan vektor string token dari string yang diberikan.


```text
>mf:=["m","f"]; yn:=["y","n"]; ev:=strtokens("g vg m b vb");
```

Sekarang kita membaca tabel dengan terjemahan tersebut.

Argumen tok2, tok4, dan seterusnya adalah terjemahan untuk kolom-kolom tabel. Argumen ini tidak ada dalam daftar parameter readtable(), sehingga harus diberikan dengan ":=".


```text
>{MT,hd}=readtable("table.dat",tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);
>load over statistics;
```

Untuk mencetak, kita perlu menentukan himpunan token yang sama. Kita hanya mencetak empat baris pertama.


```text
>writetable(MT[1:10],labc=hd,wc=5,tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);
```


```text
 Person  Sex  Age Titanic Evaluation  Tip Problem
      1    m   30       n          .  1.8       n
      2    f   23       y          g  1.8       n
      3    f   26       y          g  1.8       y
      4    m   33       n          .  2.8       n
      5    m   37       n          .  1.8       n
      6    m   28       y          g  2.8       y
      7    f   31       y         vg  2.8       n
      8    m   23       n          .  0.8       n
      9    f   24       y         vg  1.8       y
     10    m   26       n          .  1.8       n
```

Titik "." menyatakan nilai yang tidak tersedia.

Jika kita tidak ingin menentukan token terjemahan di awal, kita cukup menentukan kolom mana yang berisi token dan bukan bilangan.


```text
>ctok=[2,4,5,7]; {MT,hd,tok}=readtable("table.dat",ctok=ctok);
```

Fungsi readtable() sekarang mengembalikan himpunan token.


```text
>tok
```


```text
m
n
f
y
g
vg
```

Tabel memuat entri dari file dengan token yang telah diterjemahkan menjadi bilangan.

String khusus NA="." ditafsirkan sebagai "Not Available" (tidak tersedia), dan menjadi NAN (bukan bilangan) di dalam tabel. Terjemahan ini dapat diubah dengan parameter NA dan NAval.


```text
>MT[1]
```


```text
[1,  1,  30,  2,  NAN,  1.8,  2]
```

Berikut isi tabel dengan bilangan yang belum diterjemahkan.


```text
>writetable(MT,wc=5)
```


```text
    1    1   30    2    .  1.8    2
    2    3   23    4    5  1.8    2
    3    3   26    4    5  1.8    4
```


```text
    4    1   33    2    .  2.8    2
    5    1   37    2    .  1.8    2
    6    1   28    4    5  2.8    4
    7    3   31    4    6  2.8    2
    8    1   23    2    .  0.8    2
    9    3   24    4    6  1.8    4
   10    1   26    2    .  1.8    2
   11    3   23    4    6  1.8    4
   12    1   32    4    5  1.8    2
   13    1   29    4    6  1.8    4
   14    3   25    4    5  1.8    4
   15    3   31    4    5  0.8    2
   16    1   26    4    5  2.8    2
   17    1   37    2    .  3.8    2
   18    1   38    4    5    .    2
   19    3   29    2    .  3.8    2
   20    3   28    4    6  1.8    2
   21    3   28    4    1  2.8    4
   22    3   28    4    6  1.8    4
   23    3   38    4    5  2.8    2
   24    3   27    4    1  1.8    4
   25    1   27    2    .  2.8    4
```

Untuk kemudahan, keluaran readtable() dapat dimasukkan ke dalam sebuah daftar (list).


```text
>Table={{readtable("table.dat",ctok=ctok)}};
```

Dengan kolom token yang sama dan token yang dibaca dari file, kita dapat mencetak tabel. Kita dapat menentukan ctok, tok, dan seterusnya, atau menggunakan daftar Table.


```text
>writetable(Table,ctok=ctok,wc=5);
```


```text
 Person  Sex  Age Titanic Evaluation  Tip Problem
      1    m   30       n          .  1.8       n
      2    f   23       y          g  1.8       n
      3    f   26       y          g  1.8       y
      4    m   33       n          .  2.8       n
      5    m   37       n          .  1.8       n
      6    m   28       y          g  2.8       y
      7    f   31       y         vg  2.8       n
      8    m   23       n          .  0.8       n
      9    f   24       y         vg  1.8       y
     10    m   26       n          .  1.8       n
     11    f   23       y         vg  1.8       y
     12    m   32       y          g  1.8       n
     13    m   29       y         vg  1.8       y
     14    f   25       y          g  1.8       y
     15    f   31       y          g  0.8       n
     16    m   26       y          g  2.8       n
     17    m   37       n          .  3.8       n
     18    m   38       y          g    .       n
     19    f   29       n          .  3.8       n
     20    f   28       y         vg  1.8       n
     21    f   28       y          m  2.8       y
     22    f   28       y         vg  1.8       y
```


```text
     23    f   38       y          g  2.8       n
     24    f   27       y          m  1.8       y
     25    m   27       n          .  2.8       y
```

Fungsi tablecol() mengembalikan nilai-nilai kolom tabel, dengan melewatkan baris yang memuat NAN ("." pada file), beserta indeks kolom yang memuat nilai-nilai tersebut.


```text
>{c,i}=tablecol(MT,[5,6]);
```

Kita dapat menggunakan ini untuk mengambil kolom dari tabel untuk membuat tabel baru.


```text
>j=[1,5,6]; writetable(MT[i,j],labc=hd[j],ctok=[2],tok=tok)
```


```text
    Person Evaluation       Tip
         2          g       1.8
         3          g       1.8
         6          g       2.8
         7         vg       2.8
         9         vg       1.8
        11         vg       1.8
        12          g       1.8
        13         vg       1.8
        14          g       1.8
        15          g       0.8
        16          g       2.8
        20         vg       1.8
        21          m       2.8
        22         vg       1.8
        23          g       2.8
        24          m       1.8
```

Tentu saja, pada kasus ini kita perlu mengambil tabelnya sendiri dari daftar Table.


```text
>MT=Table[1];
```

Tentu saja, kita juga dapat menggunakannya untuk menentukan rata-rata suatu kolom atau nilai statistik lainnya.


```text
>mean(tablecol(MT,6))
```


```text
2.175
```

Fungsi getstatistics() mengembalikan elemen-elemen dalam sebuah vektor beserta banyaknya. Kita terapkan pada nilai "m" dan "f" di kolom kedua tabel.


```text
>{xu,count}=getstatistics(tablecol(MT,2)); xu, count,
```


```text
[1,  3]
[12,  13]
```

Kita dapat mencetak hasilnya dalam tabel baru.


```text
>writetable(count',labr=tok[xu])
```


```text
         m        12
         f        13
```

Fungsi selecttable() mengembalikan tabel baru dengan nilai-nilai pada satu kolom yang dipilih dari sebuah vektor indeks. Pertama, kita cari indeks dari dua nilai pada tabel token.


```text
>v:=indexof(tok,["g","vg"])
```


```text
[5,  6]
```

Sekarang kita dapat memilih baris-baris tabel yang memiliki salah satu nilai dalam v pada kolom ke-5.


```text
>MT1:=MT[selectrows(MT,5,v)]; i:=sortedrows(MT1,5);
```

Sekarang kita dapat mencetak tabel dengan nilai-nilai terpilih dan terurut pada kolom ke-5.


```text
>writetable(MT1[i],labc=hd,ctok=ctok,tok=tok,wc=7);
```


```text
 Person    Sex    Age Titanic Evaluation    Tip Problem
      2      f     23       y          g    1.8       n
      3      f     26       y          g    1.8       y
      6      m     28       y          g    2.8       y
     18      m     38       y          g      .       n
     16      m     26       y          g    2.8       n
     15      f     31       y          g    0.8       n
     12      m     32       y          g    1.8       n
     23      f     38       y          g    2.8       n
     14      f     25       y          g    1.8       y
      9      f     24       y         vg    1.8       y
      7      f     31       y         vg    2.8       n
     20      f     28       y         vg    1.8       n
     22      f     28       y         vg    1.8       y
     13      m     29       y         vg    1.8       y
     11      f     23       y         vg    1.8       y
```

Untuk statistik berikutnya, kita ingin menghubungkan dua kolom tabel. Jadi kita ambil kolom 2 dan 4 lalu mengurutkan tabelnya.


```text
>i=sortedrows(MT,[2,4]);  ...
>  writetable(tablecol(MT[i],[2,4])',ctok=[1,2],tok=tok)
```


```text
         m         n
         m         n
         m         n
         m         n
         m         n
```


```text
         m         n
         m         n
         m         y
         m         y
         m         y
         m         y
         m         y
         f         n
         f         y
         f         y
         f         y
         f         y
         f         y
         f         y
         f         y
         f         y
         f         y
         f         y
         f         y
         f         y
```

Dengan getstatistics(), kita juga dapat menghubungkan banyaknya data pada dua kolom tabel.


```text
>MT24=tablecol(MT,[2,4]); ...
>{xu1,xu2,count}=getstatistics(MT24[1],MT24[2]); ...
>writetable(count,labr=tok[xu1],labc=tok[xu2])
```


```text
                   n         y
         m         7         5
         f         1        12
```

Tabel dapat ditulis ke dalam file.


```text
>filename="test.dat"; ...
>writetable(count,labr=tok[xu1],labc=tok[xu2],file=filename);
```

Kemudian kita dapat membaca tabel tersebut dari file.


```text
>{MT2,hd,tok2,hdr}=readtable(filename,>clabs,>rlabs); ...
>writetable(MT2,labr=hdr,labc=hd)
```


```text
                   n         y
         m         7         5
         f         1        12
```

Lalu menghapus file tersebut.


```text
>fileremove(filename);
```

## Distribusi

Teori singkat. Distribusi normal dengan rata-rata m dan simpangan baku d memiliki fungsi kepadatan berikut. Fungsi distribusi kumulatif (CDF) di EMT diberi akhiran dis, misalnya normaldis, chidis, dan tdis; inversnya diawali inv, misalnya invnormaldis.


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img007.jpeg)

Dengan plot2d, tersedia cara yang sangat mudah untuk menggambar distribusi data percobaan.


```text
>p=normal(1,1000); //1000 random normal-distributed sample p
>plot2d(p,distribution=20,style="\/"); // plot the random sample p
>plot2d("qnormal(x,0,1)",add=1): // add the standard normal distribution
plot
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img008.jpeg)

Perhatikan perbedaan antara plot batang (sampel) dan kurva normal (distribusi sebenarnya). Masukkan kembali ketiga perintah tersebut untuk melihat hasil pengambilan sampel yang lain.

Berikut perbandingan 10 simulasi dari 1000 nilai berdistribusi normal menggunakan plot kotak (box plot). Plot ini menampilkan median, kuartil 25% dan 75%, nilai minimum dan maksimum, serta pencilan.


```text
>p=normal(10,1000); boxplot(p):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img009.jpeg)

Untuk membangkitkan bilangan bulat acak, Euler memiliki intrandom. Mari kita simulasikan lemparan dadu dan menggambar distribusinya.

Kita menggunakan fungsi getmultiplicities(v,x), yang menghitung seberapa sering elemen-elemen v muncul di x. Kemudian kita menggambar hasilnya dengan columnsplot().


```text
>k=intrandom(1,6000,6);  ...
>columnsplot(getmultiplicities(1:6,k));  ...
>ygrid(1000,color=red):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img010.jpeg)

Sementara intrandom(n,m,k) mengembalikan bilangan bulat berdistribusi seragam dari 1 sampai k, kita dapat menggunakan distribusi bilangan bulat lain dengan randpint().

Pada contoh berikut, peluang untuk 1, 2, 3 berturut-turut adalah 0.4, 0.1, 0.5.


```text
>randpint(1,1000,[0.4,0.1,0.5]); getmultiplicities(1:3,%)
```


```text
[402,  90,  508]
```

Euler dapat membangkitkan nilai acak dari lebih banyak distribusi. Lihatlah referensinya.

Misalnya, kita coba distribusi eksponensial. Peubah acak kontinu X dikatakan berdistribusi eksponensial jika fungsi kepadatan peluangnya (PDF) berbentuk


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img011.jpeg)

dengan parameter


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img012.png)


```text
>plot2d(randexponential(1,1000,2),>distribution):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img013.jpeg)

Untuk banyak distribusi, Euler dapat menghitung fungsi distribusi dan inversnya.


```text
>plot2d("normaldis",-4,4):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img014.jpeg)

Berikut salah satu cara menggambar kuantil.


```text
>plot2d("qnormal(x,1,1.5)",-4,6);  ...
>plot2d("qnormal(x,1,1.5)",a=2,b=5,>add,>filled):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img015.jpeg)


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img016.jpeg)

Peluang berada di daerah hijau adalah sebagai berikut.


```text
>normaldis(5,1,1.5)-normaldis(2,1,1.5)
```


```text
0.248662156979
```

Hal ini dapat dihitung secara numerik dengan integral berikut.


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img017.jpeg)


```text
>gauss("qnormal(x,1,1.5)",2,5)
```


```text
0.248662156979
```

Mari kita bandingkan distribusi binomial dengan distribusi normal yang memiliki rata-rata dan simpangan baku sama. Fungsi invbindis() menyelesaikan interpolasi linear di antara nilai-nilai bilangan bulat.


```text
>invbindis(0.95,1000,0.5), invnormaldis(0.95,500,0.5*sqrt(1000))
```


```text
525.516721219
526.007419394
```

Fungsi qdis() adalah fungsi kepadatan distribusi khi-kuadrat. Seperti biasa, Euler memetakan vektor ke fungsi ini. Dengan demikian kita dapat dengan mudah memperoleh plot semua distribusi khi-kuadrat dengan derajat bebas 5 sampai 30 sebagai berikut.


```text
>plot2d("qchidis(x,(5:5:50)')",0,50):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img018.jpeg)

Euler memiliki fungsi yang akurat untuk mengevaluasi distribusi. Mari kita periksa chidis() dengan sebuah integral.

Penamaannya berusaha konsisten. Misalnya,

- distribusi khi-kuadrat adalah chidis(),
- fungsi inversnya adalah invchidis(),
- kepadatannya adalah qchidis(). Komplemen distribusi (ekor atas) adalah chicdis().

```text
>chidis(1.5,2), integrate("qchidis(x,2)",0,1.5)
```


```text
0.527633447259
0.527633447259
```

## Distribusi Diskret

Teori singkat. Pada distribusi binomial dengan n percobaan dan peluang sukses p, peluang tepat k sukses dan nilai harapan serta variansinya adalah:


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img019.jpeg)

Untuk mendefinisikan distribusi diskret sendiri, Anda dapat menggunakan cara berikut.

Pertama kita tetapkan fungsi distribusinya.


```text
>wd = 0|((1:6)+[-0.01,0.01,0,0,0,0])/6
```


```text
[0,  0.165,  0.335,  0.5,  0.666667,  0.833333,  1]
```

Artinya, dengan peluang wd[i+1]-wd[i] kita menghasilkan nilai acak i.

Ini hampir merupakan distribusi seragam. Mari kita definisikan pembangkit bilangan acak untuk ini. Fungsi find(v,x) mencari nilai x dalam vektor v. Fungsi ini juga bekerja untuk vektor x.


```text
>function wrongdice (n,m) := find(wd,random(n,m))
```

Galatnya begitu halus sehingga baru terlihat pada iterasi yang sangat banyak.


```text
>columnsplot(getmultiplicities(1:6,wrongdice(1,1000000))):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img020.png)

Berikut fungsi sederhana untuk memeriksa keseragaman distribusi nilai 1...K dalam v. Kita menerima hasilnya jika untuk semua frekuensi


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img021.jpeg)


```text
>function checkrandom (v, delta=1) ...
    K=max(v); n=cols(v);
    fr=getfrequencies(v,1:K);
    return max(fr/n-1/K)<delta/sqrt(n);
    endfunction
```

Memang fungsi ini menolak distribusi seragam tersebut.


```text
>checkrandom(wrongdice(1,1000000))
```


```text
0
```

Dan fungsi ini menerima pembangkit bilangan acak bawaan.


```text
>checkrandom(intrandom(1,1000000,6))
```


```text
1
```

Kita dapat menghitung distribusi binomial. Pertama ada binomialsum(), yang mengembalikan peluang i keberhasilan atau kurang dari n percobaan.


```text
>bindis(410,1000,0.4)
```


```text
0.751401349654
```

Fungsi invers Beta digunakan untuk menghitung selang kepercayaan Clopper-Pearson bagi parameter p. Tingkat bawaannya adalah alpha.

Artinya, jika p berada di luar selang tersebut, hasil pengamatan 410 dari 1000 adalah kejadian yang langka.


```text
>clopperpearson(410,1000)
```


```text
[0.37932,  0.441212]
```

Perintah berikut adalah cara langsung untuk mendapatkan hasil di atas. Namun untuk n yang besar, penjumlahan langsung tidak akurat dan lambat.


```text
>p=0.4; i=0:410; n=1000; sum(bin(n,i)*p^i*(1-p)^(n-i))
```


```text
0.751401349655
```

Ngomong-ngomong, invbinsum() menghitung invers dari binomialsum().


```text
>invbindis(0.75,1000,0.4)
```


```text
409.932733047
```

Pada permainan Bridge, kita asumsikan ada 5 kartu tersisa (dari 52) pada dua tangan (26 kartu). Mari kita hitung peluang sebaran yang lebih buruk dari 3:2 (misalnya 0:5, 1:4, 4:1, atau 5:0).


```text
>2*hypergeomsum(1,5,13,26)
```


```text
0.321739130435
```

Ada pula simulasi distribusi multinomial.


```text
>randmultinomial(10,1000,[0.4,0.1,0.5])
```


```text
          366           117           517
          400           109           491
          395            98           507
          395           103           502
          427           105           468
          414           114           472
          398           102           500
          387           102           511
          387            99           514
          423            98           479
```

## Menggambar Data

Untuk menggambar data, kita coba hasil pemilu Jerman sejak 1990, yang diukur dalam jumlah kursi.


```text
>BW := [ ...
>1990,662,319,239,79,8,17; ...
>1994,672,294,252,47,49,30; ...
>1998,669,245,298,43,47,36; ...
>2002,603,248,251,47,55,2; ...
>2005,614,226,222,61,51,54; ...
>2009,622,239,146,93,68,76; ...
>2013,631,311,193,0,63,64];
```

Untuk partai-partai, kita gunakan string nama.


```text
>P:=["CDU/CSU","SPD","FDP","Gr","Li"];
```

Mari kita cetak persentasenya dengan rapi.

Pertama kita ambil kolom-kolom yang diperlukan. Kolom 3 sampai 7 adalah jumlah kursi tiap partai, dan kolom 2 adalah jumlah seluruh kursi. Kolom pertama adalah tahun pemilu.


```text
>BT:=BW[,3:7]; BT:=BT/sum(BT); YT:=BW[,1]';
```

Kemudian kita cetak statistik dalam bentuk tabel. Kita menggunakan nama sebagai judul kolom dan tahun sebagai judul baris. Lebar bawaan kolom adalah wc=10, tetapi kita lebih suka keluaran yang lebih rapat. Kolom akan diperlebar untuk label kolom jika diperlukan.


```text
>writetable(BT*100,wc=6,dc=0,>fixed,labc=P,labr=YT)
```


```text
       CDU/CSU   SPD   FDP    Gr    Li
  1990      48    36    12     1     3
  1994      44    38     7     7     4
  1998      37    45     6     7     5
  2002      41    42     8     9     0
  2005      37    36    10     8     9
  2009      38    23    15    11    12
  2013      49    31     0    10    10
```

Perkalian matriks berikut mengambil jumlah persentase dua partai besar, yang menunjukkan bahwa partai- partai kecil mendapat tempat di parlemen sampai tahun 2009.


```text
>BT1:=(BT.[1;1;0;0;0])'*100
```


```text
[84.29,  81.25,  81.1659,  82.7529,  72.9642,  61.8971,  79.8732]
```

Ada juga plot statistik sederhana. Kita menggunakannya untuk menampilkan garis dan titik sekaligus. Alternatifnya adalah memanggil plot2d dua kali dengan >add.


```text
>statplot(YT,BT1,"b"):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img022.jpeg)

Tentukan beberapa warna untuk tiap partai.


```text
>CP:=[rgb(0.5,0.5,0.5),red,yellow,green,rgb(0.8,0,0)];
```

Sekarang kita dapat menggambar hasil pemilu 2009 beserta perubahannya dalam satu plot menggunakan figure. Kita dapat menambahkan vektor kolom pada tiap plot.


```text
>figure(2,1);  ...
>figure(1); columnsplot(BW[6,3:7],P,color=CP); ...
```


```text
>figure(2); columnsplot(BW[6,3:7]-BW[5,3:7],P,color=CP);  ...
>figure(0):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img023.jpeg)

Plot data menggabungkan baris-baris data statistik dalam satu plot.


```text
>J:=BW[,1]'; DP:=BW[,3:7]'; ...
>dataplot(YT,BT',color=CP);  ...
>labelbox(P,colors=CP,styles="[]",>points,w=0.2,x=0.3,y=0.4):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img024.jpeg)

Plot kolom 3D menampilkan baris-baris data statistik dalam bentuk kolom. Kita memberi label untuk baris dan kolom. angle adalah sudut pandang.


```text
>columnsplot3d(BT,scols=P,srows=YT, ...
>  angle=30°,ccols=CP):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img025.jpeg)

Representasi lain adalah plot mosaik. Perhatikan bahwa kolom-kolom pada plot ini mewakili kolom-kolom matriks. Karena panjangnya label CDU/CSU, kita menggunakan jendela yang lebih kecil dari biasanya.


```text
>shrinkwindow(>smaller);  ...
>mosaicplot(BT',srows=YT,scols=P,color=CP,style="#"); ...
>shrinkwindow():
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img026.png)

Kita juga dapat membuat diagram lingkaran (pie chart). Karena hitam dan kuning membentuk koalisi, kita mengurutkan ulang elemen-elemennya.


```text
>i=[1,3,5,4,2]; piechart(BW[6,3:7][i],color=CP[i],lab=P[i]):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img027.jpeg)

Berikut jenis plot lainnya.


```text
>starplot(normal(1,10)+4,lab=1:10,>rays):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img028.jpeg)

Beberapa plot di plot2d cocok untuk statistik. Berikut plot impuls dari data acak yang berdistribusi seragam pada [0,1].


```text
>plot2d(makeimpulse(1:10,random(1,10)),>bar):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img029.png)

Tetapi untuk data berdistribusi eksponensial, kita mungkin memerlukan plot logaritmik.


```text
>logimpulseplot(1:10,-log(random(1,10))*10):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img030.jpeg)

Fungsi columnsplot() lebih mudah digunakan, karena hanya memerlukan vektor nilai. Selain itu, label dapat diatur sesuai keinginan, seperti yang sudah diperlihatkan pada tutorial ini.

Berikut aplikasi lain, yaitu menghitung karakter dalam sebuah kalimat dan menggambar statistiknya.


```text
>v=strtochar("the quick brown fox jumps over the lazy dog"); ...
>w=ascii("a"):ascii("z"); x=getmultiplicities(w,v); ...
>cw=[]; for k=w; cw=cw|char(k); end; ...
>columnsplot(x,lab=cw,width=0.05):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img031.jpeg)

Sumbu juga dapat diatur secara manual.


```text
>n=10; p=0.4; i=0:n; x=bin(n,i)*p^i*(1-p)^(n-i); ...
>columnsplot(x,lab=i,width=0.05,<frame,<grid); ...
>yaxis(0,0:0.1:1,style="->",>left); xaxis(0,style="."); ...
>label("p",0,0.25), label("i",11,0); ...
>textbox(["Binomial distribution","with p=0.4"]):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img032.jpeg)

Berikut cara menggambar frekuensi bilangan dalam sebuah vektor.

Kita membuat vektor bilangan bulat acak dari 1 sampai 6.


```text
>v:=intrandom(1,10,10)
```


```text
[2,  3,  6,  4,  8,  8,  10,  10,  5,  10]
```

Kemudian mengambil bilangan-bilangan yang unik dalam v.


```text
>vu:=unique(v)
```


```text
[2,  3,  4,  5,  6,  8,  10]
```

Dan menggambar frekuensinya dalam plot kolom.


```text
>columnsplot(getmultiplicities(vu,v),lab=vu,style="/"):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img033.jpeg)

Kita ingin memperagakan fungsi untuk distribusi empiris dari nilai-nilai data.


```text
>x=normal(1,20);
```

Fungsi empdist(x,vs) memerlukan larik nilai yang terurut. Jadi kita harus mengurutkan x terlebih dahulu sebelum menggunakannya.


```text
>xs=sort(x);
```

Kemudian kita menggambar distribusi empiris dan beberapa batang kepadatan dalam satu plot. Kali ini, sebagai ganti plot batang untuk distribusi, kita menggunakan plot gigi gergaji.


```text
>figure(2,1); ...
>figure(1); plot2d("empdist",-4,4;xs); ...
>figure(2); plot2d(histo(x,v=-4:0.2:4,<bar));  ...
>figure(0):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img034.jpeg)

Diagram pencar (scatter plot) mudah dibuat di Euler dengan plot titik biasa. Grafik berikut menunjukkan bahwa X dan X+Y jelas berkorelasi positif.


```text
>x=normal(1,100); plot2d(x,x+rotright(x),>points,style=".."):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img035.jpeg)

Sering kali kita ingin membandingkan dua sampel dari distribusi yang berbeda. Hal ini dapat dilakukan dengan plot kuantil-kuantil (quantile-quantile plot).

Sebagai uji, kita coba distribusi t-Student dan distribusi eksponensial.


```text
>x=randt(1,1000,5); y=randnormal(1,1000,mean(x),dev(x)); ...
>plot2d("x",r=6,style="--",yl="normal",xl="student-t",>vertical); ...
>plot2d(sort(x),sort(y),>points,color=red,style="x",>add):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img036.jpeg)

Plot tersebut dengan jelas memperlihatkan bahwa nilai-nilai berdistribusi normal cenderung lebih kecil di ujung-ujung ekstrem.

Jika kita memiliki dua distribusi dengan ukuran berbeda, kita dapat memperluas yang lebih kecil atau mengerutkan yang lebih besar. Fungsi berikut cocok untuk keduanya. Fungsi ini mengambil nilai median dengan persentase antara 0 dan 1.


```text
>function medianexpand (x,n) := median(x,p=linspace(0,1,n-1));
```

Mari kita bandingkan dua distribusi yang sama.


```text
>x=random(1000); y=random(400); ...
>plot2d("x",0,1,style="--"); ...
>plot2d(sort(medianexpand(x,400)),sort(y),>points,color=red,style="x",>add):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img037.jpeg)

## Regresi dan Korelasi

Teori singkat. Regresi linear sederhana mencocokkan garis y = a + b x dengan metode kuadrat terkecil. Koefisien korelasi Pearson r mengukur kekuatan hubungan linear dan bernilai antara -1 dan 1.


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img038.png)

Regresi linear dapat dilakukan dengan fungsi polyfit() atau berbagai fungsi fit.

Sebagai awal, kita cari garis regresi untuk data univariat dengan polyfit(x,y,1).


```text
>x=1:10; y=[2,3,1,5,6,3,7,8,9,8]; writetable(x'|y',labc=["x","y"])
```


```text
         x         y
         1         2
         2         3
         3         1
         4         5
         5         6
         6         3
         7         7
         8         8
         9         9
        10         8
```

Kita ingin membandingkan fit tanpa bobot dan fit berbobot. Pertama, koefisien fit linear.


```text
>p=polyfit(x,y,1)
```


```text
[0.733333,  0.812121]
```

Sekarang koefisien dengan bobot yang menekankan nilai-nilai terakhir.


```text
>w &= "exp(-(x-10)^2/10)"; pw=polyfit(x,y,1,w=w(x))
```


```text
[4.71566,  0.38319]
```

Kita masukkan semuanya ke dalam satu plot untuk titik-titik data dan garis-garis regresi, serta untuk bobot yang digunakan.


```text
>figure(2,1);  ...
>figure(1); statplot(x,y,"b",xl="Regression"); ...
>  plot2d("evalpoly(x,p)",>add,color=blue,style="--"); ...
>  plot2d("evalpoly(x,pw)",5,10,>add,color=red,style="--"); ...
>figure(2); plot2d(w,1,10,>filled,style="/",fillcolor=red,xl=w); ...
>figure(0):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img039.jpeg)

Untuk contoh lain, kita membaca dari file hasil survei mahasiswa: usia mereka, usia orang tua, dan jumlah saudara kandung.

Tabel ini memuat "m" dan "f" pada kolom kedua. Kita menggunakan variabel tok2 untuk menetapkan terjemahan yang sesuai, sebagai ganti membiarkan readtable() mengumpulkan terjemahannya.


```text
>{MS,hd}:=readtable("table1.dat",tok2:=["m","f"]);  ...
>writetable(MS,labc=hd,tok2:=["m","f"]);
```


```text
    Person       Sex       Age    Mother    Father  Siblings
         1         m        29        58        61         1
         2         f        26        53        54         2
         3         m        24        49        55         1
         4         f        25        56        63         3
         5         f        25        49        53         0
         6         f        23        55        55         2
         7         m        23        48        54         2
         8         m        27        56        58         1
         9         m        25        57        59         1
        10         m        24        50        54         1
        11         f        26        61        65         1
        12         m        24        50        52         1
        13         m        29        54        56         1
        14         m        28        48        51         2
        15         f        23        52        52         1
        16         m        24        45        57         1
        17         f        24        59        63         0
        18         f        23        52        55         1
        19         m        24        54        61         2
```


```text
        20         f        23        54        55         1
```

Bagaimana usia-usia tersebut saling bergantung? Kesan pertama diperoleh dari diagram pencar berpasangan.


```text
>scatterplots(tablecol(MS,3:5),hd[3:5]):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img040.jpeg)

Jelas bahwa usia ayah dan ibu saling bergantung. Mari kita tentukan dan gambar garis regresinya.


```text
>cs:=MS[,4:5]'; ps:=polyfit(cs[1],cs[2],1)
```


```text
[17.3789,  0.740964]
```

Ini jelas model yang salah. Garis regresinya adalah s=17+0.74t, dengan t usia ibu dan s usia ayah. Selisih usia mungkin sedikit bergantung pada usia, tetapi tidak banyak.

Sebaliknya, kita menduga fungsi berbentuk s=a+t. Maka a adalah rata-rata dari s-t, yaitu selisih usia rata- rata antara ayah dan ibu.


```text
>da:=mean(cs[2]-cs[1])
```


```text
3.65
```

Mari kita gambar ini dalam satu diagram pencar.


```text
>plot2d(cs[1],cs[2],>points);  ...
>plot2d("evalpoly(x,ps)",color=red,style=".",>add);  ...
>plot2d("x+da",color=blue,>add):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img041.jpeg)

Berikut plot kotak untuk kedua usia tersebut. Plot ini hanya menunjukkan bahwa usianya berbeda.


```text
>boxplot(cs,["mothers","fathers"]):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img042.jpeg)

Menarik bahwa selisih median tidak sebesar selisih rata-ratanya.


```text
>median(cs[2])-median(cs[1])
```


```text
1.5
```

Koefisien korelasi menunjukkan korelasi positif.


```text
>correl(cs[1],cs[2])
```


```text
0.7588307236
```

Korelasi peringkat merupakan ukuran kesamaan urutan pada kedua vektor. Korelasi ini juga cukup positif.


```text
>rankcorrel(cs[1],cs[2])
```


```text
0.758925292358
```

## Membuat Fungsi Baru

Tentu saja bahasa EMT dapat digunakan untuk memprogram fungsi baru. Misalnya, kita definisikan fungsi kemencengan (skewness).


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img043.jpeg)

dengan m adalah rata-rata dari x.


```text
>function skew (x:vector) ...
  m=mean(x);
  return sqrt(cols(x))*sum((x-m)^3)/(sum((x-m)^2))^(3/2);
  endfunction
```

Seperti terlihat, kita dapat dengan mudah menggunakan bahasa matriks untuk mendapatkan implementasi yang sangat singkat dan efisien. Mari kita coba fungsi ini.


```text
>data=normal(20); skew(normal(10))
```


```text
-0.442260891308
```

Berikut fungsi lain, yang disebut koefisien kemencengan Pearson.


```text
>function skew1 (x) := 3*(mean(x)-median(x))/dev(x)
>skew1(data)
```


```text
-0.0512737797453
```

## Simulasi Monte Carlo

Teori singkat. Simulasi Monte Carlo memakai bilangan acak untuk menaksir besaran yang sulit dihitung secara analitik. Menurut hukum bilangan besar, rata-rata hasil simulasi mendekati nilai harapan jika jumlah simulasi diperbesar. Simpangan baku rata-rata n pengamatan bebas yang masing-masing bersimpangan baku sigma adalah sigma/sqrt(n).

Euler dapat digunakan untuk mensimulasikan kejadian acak. Kita sudah melihat contoh sederhana di atas. Berikut contoh lain, yang mensimulasikan 1000 kali lemparan 3 dadu, lalu menanyakan distribusi jumlahnya.


```text
>ds:=sum(intrandom(1000,3,6))';  fs=getmultiplicities(3:18,ds)
```


```text
[2,  13,  33,  44,  61,  109,  126,  125,  118,  114,  92,  76,  41,  36,
9,  1]
```

Sekarang kita dapat menggambarnya.


```text
>columnsplot(fs,lab=3:18):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img044.png)

Menentukan distribusi yang diharapkan tidaklah mudah. Kita menggunakan rekursi tingkat lanjut untuk ini.

Fungsi berikut menghitung banyaknya cara bilangan k dapat dinyatakan sebagai jumlah n bilangan dalam rentang 1 sampai m. Fungsi ini bekerja secara rekursif dengan cara yang jelas.


```text
>function map countways (k; n, m) ...
    if n==1 then return k>=1 && k<=m
    else
      sum=0;
      loop 1 to m; sum=sum+countways(k-#,n-1,m); end;
      return sum;
    end;
  endfunction
```

Berikut hasilnya untuk tiga lemparan dadu.


```text
>countways(5:25,5,5)
```


```text
[1,  5,  15,  35,  70,  121,  185,  255,  320,  365,  381,  365,  320,
255,  185,  121,  70,  35,  15,  5,  1]
```


```text
>cw=countways(3:18,3,6)
```


```text
[1,  3,  6,  10,  15,  21,  25,  27,  27,  25,  21,  15,  10,  6,  3,  1]
```

Kita tambahkan nilai harapan pada plot.


```text
>plot2d(cw/6^3*1000,>add); plot2d(cw/6^3*1000,>points,>add):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img045.jpeg)

Untuk simulasi lain, simpangan baku rata-rata n peubah acak berdistribusi normal baku (0-1) adalah 1/sqrt(n).


```text
>longformat; 1/sqrt(10)
```


```text
0.316227766017
```

Mari kita periksa dengan simulasi. Kita membangkitkan 10 vektor acak sebanyak 10000 kali.


```text
>M=normal(10000,10); dev(mean(M)')
```


```text
0.312808356044
```


```text
>plot2d(mean(M)',>distribution):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img046.jpeg)

Median dari 10 bilangan acak berdistribusi normal baku memiliki simpangan yang lebih besar.


```text
>dev(median(M)')
```


```text
0.365189017877
```

Karena kita dapat dengan mudah membangkitkan jalan acak (random walk), kita dapat mensimulasikan proses Wiener. Kita mengambil 1000 langkah dari 1000 proses. Kemudian kita menggambar simpangan baku dan rata-rata langkah ke-n dari proses-proses tersebut bersama nilai harapannya dengan warna merah.


```text
>n=1000; m=1000; M=cumsum(normal(n,m)/sqrt(m)); ...
>t=(1:n)/n; figure(2,1); ...
>figure(1); plot2d(t,mean(M')'); plot2d(t,0,color=red,>add); ...
>figure(2); plot2d(t,dev(M')'); plot2d(t,sqrt(t),color=red,>add); ...
>figure(0):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img047.jpeg)

## Uji Hipotesis

Teori singkat. Uji hipotesis membandingkan hipotesis nol H0 dengan hipotesis alternatif H1 memakai statistik uji. Nilai p adalah peluang memperoleh hasil yang setidaknya sama ekstremnya dengan data, jika H0 benar. Jika nilai p lebih kecil dari taraf signifikansi alpha (biasanya 0,05), H0 ditolak. Uji khi-kuadrat untuk kecocokan distribusi memakai statistik:


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img048.png)

Di EMT, fungsi uji mengembalikan nilai p tersebut (peluang galat jika H0 ditolak).

Uji hipotesis adalah alat penting dalam statistika. Di Euler, banyak uji telah diimplementasikan. Semua uji tersebut mengembalikan besarnya galat (peluang kesalahan) yang kita terima jika menolak hipotesis nol.

Sebagai contoh, kita menguji keseragaman lemparan dadu. Dari 600 lemparan, kita memperoleh nilai-nilai berikut, yang kita masukkan ke uji khi-kuadrat.


```text
>chitest([90,103,114,101,103,89],dup(100,6)')
```


```text
0.498830517952
```

Uji khi-kuadrat juga memiliki mode yang menggunakan simulasi Monte Carlo untuk menguji statistiknya. Hasilnya seharusnya hampir sama. Parameter >p menafsirkan vektor y sebagai vektor peluang.


```text
>chitest([90,103,114,101,103,89],dup(1/6,6)',>p,>montecarlo)
```


```text
0.529
```

Galat ini jauh terlalu besar. Jadi kita tidak dapat menolak distribusi seragam. Ini tidak membuktikan bahwa dadu kita adil, tetapi kita tidak dapat menolak hipotesis kita.

Selanjutnya kita membangkitkan 1000 lemparan dadu menggunakan pembangkit bilangan acak, dan melakukan uji yang sama.


```text
>n=1000; t=random([1,n*6]); chitest(count(t*6,6),dup(n,6)')
```


```text
0.471366391089
```

Mari kita uji nilai rata-rata 100 dengan uji t.


```text
>s=200+normal([1,100])*10; ...
>ttest(mean(s),dev(s),100,200)
```


```text
0.226642848601
```

Fungsi ttest() memerlukan nilai rata-rata, simpangan baku, banyaknya data, dan nilai rata-rata yang diuji.

Sekarang mari kita periksa apakah dua pengukuran memiliki rata-rata yang sama. Kita menolak hipotesis bahwa keduanya memiliki rata-rata sama jika hasilnya <0.05.


```text
>tcomparedata(normal(1,10),normal(1,10))
```


```text
0.122700802664
```

Jika kita menambahkan bias pada salah satu distribusi, penolakan menjadi lebih banyak. Ulangi simulasi ini beberapa kali untuk melihat efeknya.


```text
>tcomparedata(normal(1,10),normal(1,10)+2)
```


```text
6.05989394731e-06
```

Pada contoh berikut, kita membangkitkan 20 lemparan dadu acak sebanyak 100 kali dan menghitung banyaknya angka satu di dalamnya. Rata-ratanya harus 20/6=3.3 angka satu.


```text
>R=random(100,20); R=sum(R*6<=1)'; mean(R)
```


```text
3.39
```

Sekarang kita bandingkan banyaknya angka satu dengan distribusi binomial. Pertama kita gambar distribusi banyaknya angka satu.


```text
>plot2d(R,distribution=max(R)+1,even=1,style="\/"):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img049.jpeg)


```text
>t=count(R,21);
```

Kemudian kita hitung nilai harapannya.


```text
>n=0:20; b=bin(20,n)*(1/6)^n*(5/6)^(20-n)*100;
```

Kita harus menggabungkan beberapa bilangan untuk mendapatkan kategori yang cukup besar.


```text
>t1=sum(t[1:2])|t[3:7]|sum(t[8:21]); ...
>b1=sum(b[1:2])|b[3:7]|sum(b[8:21]);
```

Uji khi-kuadrat menolak hipotesis bahwa distribusi kita adalah binomial jika hasilnya <0.05.


```text
>chitest(t1,b1)
```


```text
0.216232784449
```

Contoh berikut memuat hasil dua kelompok orang (misalnya laki-laki dan perempuan) yang memilih salah satu dari enam partai.


```text
>A=[23,37,43,52,64,74;27,39,41,49,63,76];  ...
>  writetable(A,wc=6,labr=["m","f"],labc=1:6)
```


```text
           1     2     3     4     5     6
     m    23    37    43    52    64    74
     f    27    39    41    49    63    76
```

Kita ingin menguji kebebasan (independensi) pilihan terhadap jenis kelamin. Uji tabel khi-kuadrat (chi^2) melakukannya. Hasilnya jauh terlalu besar untuk menolak independensi. Jadi dari data ini kita tidak dapat mengatakan apakah pilihan bergantung pada jenis kelamin.


```text
>tabletest(A)
```


```text
0.990701632326
```

Berikut tabel harapan, jika kita mengasumsikan frekuensi pemilihan yang teramati.


```text
>writetable(expectedtable(A),wc=6,dc=1,labr=["m","f"],labc=1:6)
```


```text
           1     2     3     4     5     6
     m  24.9  37.9  41.9  50.3  63.3  74.7
     f  25.1  38.1  42.1  50.7  63.7  75.3
```

Kita dapat menghitung koefisien kontingensi terkoreksi. Karena nilainya sangat dekat dengan 0, kita simpulkan bahwa pilihan tidak bergantung pada jenis kelamin.


```text
>contingency(A)
```


```text
0.0427225484717
```

## Beberapa Uji Lainnya

Selanjutnya kita menggunakan analisis variansi (uji F) untuk menguji tiga sampel data berdistribusi normal terhadap kesamaan rata-rata. Metode ini disebut ANOVA (analysis of variance). Di Euler, digunakan fungsi varanalysis().


```text
>x1=[109,111,98,119,91,118,109,99,115,109,94]; mean(x1),
```


```text
106.545454545
```


```text
>x2=[120,124,115,139,114,110,113,120,117]; mean(x2),
```


```text
119.111111111
```


```text
>x3=[120,112,115,110,105,134,105,130,121,111]; mean(x3)
```


```text
116.3
```


```text
>varanalysis(x1,x2,x3)
```


```text
0.0138048221371
```

Artinya, kita menolak hipotesis bahwa rata-ratanya sama. Hal ini dilakukan dengan peluang galat 1.3%.

Ada pula uji median, yang menolak sampel data dengan distribusi rata-rata berbeda dengan menguji median dari gabungan sampel.


```text
>a=[56,66,68,49,61,53,45,58,54];
>b=[72,81,51,73,69,78,59,67,65,71,68,71];
>mediantest(a,b)
```


```text
0.0241724220052
```

Uji kesamaan lainnya adalah uji peringkat (rank test). Uji ini jauh lebih tajam daripada uji median.


```text
>ranktest(a,b)
```


```text
0.00199969612469
```

Pada contoh berikut, kedua distribusi memiliki rata-rata yang sama.


```text
>ranktest(random(1,100),random(1,50)*3-1)
```


```text
0.153721132329
```

Sekarang mari kita simulasikan dua perlakuan a dan b yang diterapkan pada orang-orang yang berbeda.


```text
>a=[8.0,7.4,5.9,9.4,8.6,8.2,7.6,8.1,6.2,8.9];
>b=[6.8,7.1,6.8,8.3,7.9,7.2,7.4,6.8,6.8,8.1];
```

Uji tanda (signum test) memutuskan apakah a lebih baik daripada b.


```text
>signtest(a,b)
```


```text
0.0546875
```

Galat ini terlalu besar. Kita tidak dapat menolak bahwa a sama baiknya dengan b.

Uji Wilcoxon lebih tajam daripada uji ini, tetapi bergantung pada nilai kuantitatif selisihnya.


```text
>wilcoxon(a,b)
```


```text
0.0296680599405
```

Mari kita coba dua uji lagi menggunakan deret yang dibangkitkan.


```text
>wilcoxon(normal(1,20),normal(1,20)-1)
```


```text
0.000445901348481
```


```text
>wilcoxon(normal(1,20),normal(1,20))
```


```text
0.814869364774
```

## Bilangan Acak

Berikut uji untuk pembangkit bilangan acak. Euler menggunakan pembangkit yang sangat baik, sehingga kita tidak perlu mengharapkan masalah.

Pertama kita membangkitkan sepuluh juta bilangan acak pada [0,1].


```text
>n:=10000000; r:=random(1,n);
```

Selanjutnya kita menghitung jarak antara dua bilangan yang kurang dari 0.05.


```text
>a:=0.05; d:=differences(nonzeros(r<a));
```

Terakhir, kita menggambar banyaknya kemunculan tiap jarak, lalu membandingkannya dengan nilai harapan.


```text
>m=getmultiplicities(1:100,d); plot2d(m); ...
>  plot2d("n*(1-a)^(x-1)*a^2",color=red,>add):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img050.jpeg)

Hapus data.


```text
>remvalue n;
```

## Pengantar untuk Pengguna R Project

Jelas bahwa EMT tidak bersaing dengan R sebagai paket statistik. Namun, banyak prosedur dan fungsi statistik yang tersedia di EMT juga. Jadi EMT dapat memenuhi kebutuhan dasar. Bagaimanapun, EMT dilengkapi paket numerik dan sistem aljabar komputer.

Notebook ini untuk Anda yang sudah mengenal R, tetapi perlu mengetahui perbedaan sintaks EMT dan R. Kami berusaha memberikan gambaran tentang hal-hal yang jelas maupun kurang jelas yang perlu Anda ketahui.

Selain itu, kita juga melihat cara bertukar data antara kedua sistem.


```text
>//
```

Perhatikan bahwa ini masih dalam pengerjaan.


```text
>//
```

## Sintaks Dasar

Hal pertama yang dipelajari di R adalah membuat vektor. Di EMT, perbedaan utamanya adalah operator : dapat menerima ukuran langkah. Selain itu, operator ini memiliki prioritas pengikatan yang rendah.


```text
>n=10; 0:n/20:n-1
```


```text
[0,  0.5,  1,  1.5,  2,  2.5,  3,  3.5,  4,  4.5,  5,  5.5,  6,  6.5,  7,
7.5,  8,  8.5,  9]
```

Fungsi c() tidak ada. Vektor dapat digunakan untuk menggabungkan sesuatu.

Contoh berikut, seperti banyak contoh lain, berasal dari "An Introduction to R" yang menyertai R project. Jika Anda membaca PDF tersebut, Anda akan menemukan bahwa saya mengikuti alurnya dalam tutorial ini.


```text
>x=[10.4, 5.6, 3.1, 6.4, 21.7]; [x,0,x]
```


```text
[10.4,  5.6,  3.1,  6.4,  21.7,  0,  10.4,  5.6,  3.1,  6.4,  21.7]
```

Operator titik dua dengan ukuran langkah di EMT digantikan oleh fungsi seq() di R. Kita dapat menulis fungsi ini di EMT.


```text
>function seq(a,b,c) := a:b:c; ...
>seq(0,-0.1,-1)
```


```text
[0,  -0.1,  -0.2,  -0.3,  -0.4,  -0.5,  -0.6,  -0.7,  -0.8,  -0.9,  -1]
```

Fungsi rep() dari R tidak ada di EMT. Untuk masukan vektor, fungsi ini dapat ditulis sebagai berikut.


```text
>function rep(x:vector,n:index) := flatten(dup(x,n)); ...
>rep(x,2)
```


```text
[10.4,  5.6,  3.1,  6.4,  21.7,  10.4,  5.6,  3.1,  6.4,  21.7]
```

Perhatikan bahwa "=" atau ":=" digunakan untuk penugasan. Operator "->" digunakan untuk satuan di EMT.


```text
>125km -> " miles"
```


```text
77.6713990297 miles
```

Operator "<-" untuk penugasan memang membingungkan dan bukan ide yang baik dari R. Perintah berikut akan membandingkan a dan -4 di EMT.


```text
>a=2; a<-4
```


```text
0
```

Di R, "a<-4<3" berfungsi, tetapi "a<-4<-3" tidak. Di EMT dulu juga ada ambiguitas serupa, tetapi saya berusaha menghilangkannya sedikit demi sedikit.

EMT dan R memiliki vektor bertipe Boolean. Namun di EMT, bilangan 0 dan 1 digunakan untuk menyatakan salah dan benar. Di R, nilai true dan false tetap dapat dipakai dalam aritmetika biasa, seperti di EMT.


```text
>x<5, %*x
```


```text
[0,  0,  1,  0,  0]
[0,  0,  3.1,  0,  0]
```

EMT memunculkan galat atau menghasilkan NAN tergantung pada flag "errors".


```text
>errors off; 0/0, isNAN(sqrt(-1)), errors on;
```


```text
NAN
1
```

String sama di R dan EMT. Keduanya menggunakan locale saat ini, bukan Unicode.

Di R ada paket untuk Unicode. Di EMT, string dapat berupa string Unicode. String Unicode dapat diterjemahkan ke pengodean lokal dan sebaliknya. Selain itu, u"..." dapat memuat entitas HTML.


```text
>u"&#169; Ren&eacut; Grothmann"
```


```text
ï»¿Â© RenÃ© Grothmann
```

Berikut mungkin tampil benar atau tidak di sistem Anda sebagai huruf A dengan titik dan garis di atasnya. Hal ini bergantung pada font yang Anda gunakan.


```text
>chartoutf([480])
```


```text
ï»¿Ç
```

Penggabungan string dilakukan dengan "+" atau "|". Penggabungan dapat menyertakan bilangan, yang akan dicetak dalam format saat ini.


```text
>"pi = "+pi
```


```text
pi = 3.14159265359
```

## Pengindeksan

Sebagian besar waktu, ini akan bekerja seperti di R.

Tetapi EMT menafsirkan indeks negatif sebagai penghitungan dari belakang vektor, sedangkan R menafsirkan x[-n] sebagai x tanpa elemen ke-n.


```text
>x, x[1:3], x[-2]
```


```text
[10.4,  5.6,  3.1,  6.4,  21.7]
[10.4,  5.6,  3.1]
6.4
```

Perilaku R dapat dicapai di EMT dengan drop().


```text
>drop(x,2)
```


```text
[10.4,  3.1,  6.4,  21.7]
```

Vektor logika tidak diperlakukan secara khusus sebagai indeks di EMT, berbeda dengan R. Di EMT, Anda perlu mengambil elemen-elemen tak nol terlebih dahulu.


```text
>x, x>5, x[nonzeros(x>5)]
```


```text
[10.4,  5.6,  3.1,  6.4,  21.7]
[1,  1,  0,  1,  1]
[10.4,  5.6,  6.4,  21.7]
```

Seperti di R, vektor indeks dapat memuat pengulangan.


```text
>x[[1,2,2,1]]
```


```text
[10.4,  5.6,  5.6,  10.4]
```

Namun nama untuk indeks tidak dimungkinkan di EMT. Untuk paket statistik, hal ini sering kali diperlukan untuk memudahkan akses ke elemen vektor.

Untuk meniru perilaku ini, kita dapat mendefinisikan fungsi sebagai berikut.


```text
>function sel (v,i,s) := v[indexof(s,i)]; ...
>s=["first","second","third","fourth"]; sel(x,["first","third"],s)
```


```text
[10.4,  3.1]
```

## Tipe Data

EMT memiliki tipe data yang lebih tetap dibanding R. Jelas bahwa di R ada vektor yang dapat tumbuh. Anda dapat menetapkan vektor numerik kosong v dan memberikan nilai pada elemen v[17]. Hal ini tidak dimungkinkan di EMT.

Berikut cara yang agak tidak efisien.


```text
>v=[]; for i=1 to 10000; v=v|i; end;
```

EMT sekarang akan membangun vektor dengan v dan i yang ditambahkan pada stack, lalu menyalin vektor tersebut kembali ke variabel global v.

Cara yang lebih efisien adalah mendefinisikan vektor terlebih dahulu.


```text
>v=zeros(10000); for i=1 to 10000; v[i]=i; end;
```

Untuk mengubah tipe data di EMT, Anda dapat menggunakan fungsi seperti complex().


```text
>complex(1:4)
```


```text
[ 1+0i ,  2+0i ,  3+0i ,  4+0i  ]
```

Konversi ke string hanya dimungkinkan untuk tipe data dasar. Format saat ini digunakan untuk penggabungan string sederhana. Namun ada fungsi seperti print() atau frac().

Untuk vektor, Anda dapat dengan mudah menulis fungsi sendiri.


```text
>function tostr (v) ...
  s="[";
  loop 1 to length(v);
     s=s+print(v[#],2,0);
     if #<length(v) then s=s+","; endif;
  end;
  return s+"]";
  endfunction
>tostr(linspace(0,1,10))
```


```text
[0.00,0.10,0.20,0.30,0.40,0.50,0.60,0.70,0.80,0.90,1.00]
```

Untuk komunikasi dengan Maxima, tersedia fungsi convertmxm(), yang juga dapat digunakan untuk memformat vektor sebagai keluaran.


```text
>convertmxm(1:10)
```


```text
[1,2,3,4,5,6,7,8,9,10]
```

Untuk LaTeX, perintah tex dapat digunakan untuk memperoleh perintah LaTeX.


```text
>tex(&[1,2,3])
```


```text
\left[ 1 , 2 , 3 \right]
```

## Faktor dan Tabel

Dalam pengantar R terdapat contoh dengan apa yang disebut faktor.

Berikut daftar wilayah dari 30 negara bagian.


```text
>austates = ["tas", "sa", "qld", "nsw", "nsw", "nt", "wa", "wa", ...
>"qld", "vic", "nsw", "vic", "qld", "qld", "sa", "tas", ...
>"sa", "nt", "wa", "vic", "qld", "nsw", "nsw", "wa", ...
>"sa", "act", "nsw", "vic", "vic", "act"];
```

Misalkan kita memiliki pendapatan yang bersesuaian di tiap negara bagian.


```text
>incomes = [60, 49, 40, 61, 64, 60, 59, 54, 62, 69, 70, 42, 56, ...
>61, 61, 61, 58, 51, 48, 65, 49, 49, 41, 48, 52, 46, ...
>59, 46, 58, 43];
```

Sekarang kita ingin menghitung rata-rata pendapatan pada tiap wilayah. Sebagai program statistik, R memiliki factor() dan tapply() untuk ini.

EMT dapat melakukannya dengan mencari indeks wilayah dalam daftar wilayah yang unik.


```text
>auterr=sort(unique(austates)); f=indexofsorted(auterr,austates)
```


```text
[6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
8,  7,  4,  2,  2,  8,
5,  1,  2,  7,  7,  1]
```

Pada tahap ini, kita dapat menulis fungsi perulangan sendiri untuk melakukan sesuatu pada satu faktor saja.

Atau kita dapat meniru fungsi tapply() dengan cara berikut.


```text
>function map tappl (i; f$:call, cat, x) ...
```


```text
  u=sort(unique(cat));
  f=indexof(u,cat);
  return f$(x[nonzeros(f==indexof(u,i))]);
  endfunction
```

Cara ini agak tidak efisien, karena menghitung wilayah unik untuk setiap i, tetapi berfungsi.


```text
>tappl(auterr,"mean",austates,incomes)
```


```text
[44.5,  57.3333333333,  55.5,  53.6,  55,  60.5,  56,  52.25]
```

Perhatikan bahwa cara ini bekerja untuk setiap vektor wilayah.


```text
>tappl(["act","nsw"],"mean",austates,incomes)
```


```text
[44.5,  57.3333333333]
```

Sekarang, paket statistik EMT mendefinisikan tabel seperti di R. Fungsi readtable() dan writetable() dapat digunakan untuk masukan dan keluaran.

Jadi kita dapat mencetak rata-rata pendapatan negara bagian pada tiap wilayah dengan cara yang rapi.


```text
>writetable(tappl(auterr,"mean",austates,incomes),labc=auterr,wc=7)
```


```text
    act    nsw     nt    qld     sa    tas    vic     wa
   44.5  57.33   55.5   53.6     55   60.5     56  52.25
```

Kita juga dapat mencoba meniru perilaku R sepenuhnya.

Faktor sebaiknya disimpan dalam sebuah koleksi bersama tipe dan kategorinya (negara bagian dan wilayah pada contoh kita). Untuk EMT, kita menambahkan indeks yang telah dihitung sebelumnya.


```text
>function makef (t) ...
  ## Factor data
  ## Returns a collection with data t, unique data, indices.
  ## See: tapply
  u=sort(unique(t));
  return {{t,u,indexofsorted(u,t)}};
  endfunction
>statef=makef(austates);
```

Sekarang elemen ketiga dari koleksi akan memuat indeks-indeks tersebut.


```text
>statef[3]
```


```text
[6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
8,  7,  4,  2,  2,  8,
5,  1,  2,  7,  7,  1]
```

Sekarang kita dapat meniru tapply() dengan cara berikut. Fungsi ini akan mengembalikan tabel berupa koleksi data tabel dan judul kolom.


```text
>function tapply (t:vector,tf,f$:call) ...
  ## Makes a table of data and factors
  ## tf : output of makef()
  ## See: makef
  uf=tf[2]; f=tf[3]; x=zeros(length(uf));
  for i=1 to length(uf);
     ind=nonzeros(f==i);
     if length(ind)==0 then x[i]=NAN;
     else x[i]=f$(t[ind]);
     endif;
  end;
  return {{x,uf}};
  endfunction
```

Kita tidak menambahkan banyak pemeriksaan tipe di sini. Satu-satunya kewaspadaan menyangkut kategori (faktor) tanpa data. Namun kita sebaiknya memeriksa panjang t yang benar dan kebenaran koleksi tf.

Tabel ini dapat dicetak sebagai tabel dengan writetable().


```text
>writetable(tapply(incomes,statef,"mean"),wc=7)
```


```text
    act    nsw     nt    qld     sa    tas    vic     wa
   44.5  57.33   55.5   53.6     55   60.5     56  52.25
```

## Larik (Array)

EMT hanya memiliki dua dimensi untuk larik. Tipe datanya disebut matriks. Namun menulis fungsi untuk dimensi lebih tinggi atau pustaka C untuk itu sangat mudah.

R memiliki lebih dari dua dimensi. Di R, larik adalah vektor dengan bidang dimensi.

Di EMT, vektor adalah matriks dengan satu baris. Vektor dapat diubah menjadi matriks dengan redim().


```text
>shortformat; X=redim(1:20,4,5)
```


```text
        1         2         3         4         5
        6         7         8         9        10
       11        12        13        14        15
       16        17        18        19        20
```

Pengambilan baris dan kolom, atau submatriks, sangat mirip dengan di R.


```text
>X[,2:3]
```


```text
        2         3
        7         8
```


```text
       12        13
       17        18
```

Namun di R, dimungkinkan menetapkan daftar indeks tertentu pada vektor menjadi suatu nilai. Hal yang sama dimungkinkan di EMT hanya dengan perulangan.


```text
>function setmatrixvalue (M, i, j, v) ...
  loop 1 to max(length(i),length(j),length(v))
     M[i{#},j{#}] = v{#};
  end;
  endfunction
```

Kita memperagakan ini untuk menunjukkan bahwa matriks diteruskan melalui referensi di EMT. Jika Anda tidak ingin mengubah matriks asli M, Anda perlu menyalinnya di dalam fungsi.


```text
>setmatrixvalue(X,1:3,3:-1:1,0); X,
```


```text
        1         2         0         4         5
        6         0         8         9        10
        0        12        13        14        15
       16        17        18        19        20
```

Perkalian luar (outer product) di EMT hanya dapat dilakukan antar vektor. Hal ini otomatis karena bahasa matriks. Satu vektor harus berupa vektor kolom dan yang lain vektor baris.


```text
>(1:5)*(1:5)'
```


```text
        1         2         3         4         5
        2         4         6         8        10
        3         6         9        12        15
        4         8        12        16        20
        5        10        15        20        25
```

Pada PDF pengantar R terdapat contoh yang menghitung distribusi ab-cd untuk a,b,c,d yang dipilih acak dari 0 sampai n. Solusi di R adalah membentuk matriks 4 dimensi lalu menjalankan table() padanya.

Tentu saja ini dapat dicapai dengan perulangan. Namun perulangan tidak efektif di EMT maupun R. Di EMT, kita dapat menulis perulangan dalam C dan itu akan menjadi solusi tercepat.

Tetapi kita ingin meniru perilaku R. Untuk itu, kita perlu meratakan perkalian ab dan membuat matriks ab-cd.


```text
>a=0:6; b=a'; p=flatten(a*b); q=flatten(p-p'); ...
>u=sort(unique(q)); f=getmultiplicities(u,q); ...
>statplot(u,f,"h"):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img051.jpeg)

Selain multiplisitas yang eksak, EMT dapat menghitung frekuensi dalam vektor.


```text
>getfrequencies(q,-50:10:50)
```


```text
[0,  23,  132,  316,  602,  801,  333,  141,  53,  0]
```

Cara termudah untuk menggambar ini sebagai distribusi adalah sebagai berikut.


```text
>plot2d(q,distribution=11):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img052.jpeg)

Namun kita juga dapat menghitung terlebih dahulu banyaknya data dalam interval yang dipilih. Tentu saja, cara berikut menggunakan getfrequencies() secara internal.

Karena fungsi histo() mengembalikan frekuensi, kita perlu menskalakannya agar integral di bawah grafik batang sama dengan 1.


```text
>{x,y}=histo(q,v=-55:10:55); y=y/sum(y)/differences(x); ...
>plot2d(x,y,>bar,style="/"):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img053.jpeg)

## Daftar (List)

EMT memiliki dua jenis daftar. Yang satu adalah daftar global yang dapat diubah (mutable), dan yang lain adalah tipe daftar yang tidak dapat diubah (immutable). Kita tidak membahas daftar global di sini.

Tipe daftar yang tidak dapat diubah disebut koleksi (collection) di EMT. Koleksi berperilaku seperti struktur di C, tetapi elemen-elemennya hanya bernomor dan tidak bernama.


```text
>L={{"Fred","Flintstone",40,[1990,1992]}}
```


```text
Fred
Flintstone
40
[1990,  1992]
```

Saat ini elemen-elemen tidak memiliki nama, meskipun nama dapat ditetapkan untuk keperluan khusus. Elemen diakses dengan nomor.


```text
>(L[4])[2]
```


```text
1992
```

## Masukan dan Keluaran File (Membaca dan Menulis Data)

Anda akan sering ingin mengimpor matriks data dari sumber lain ke EMT. Tutorial ini menjelaskan banyak cara untuk melakukannya. Fungsi sederhananya adalah writematrix() dan readmatrix().

Mari kita peragakan cara membaca dan menulis vektor bilangan real ke sebuah file.


```text
>a=random(1,100); mean(a), dev(a),
```


```text
0.55269
0.29344
```

Untuk menulis data ke file, kita menggunakan fungsi writematrix().

Karena pengantar ini kemungkinan berada di direktori yang tidak dapat ditulisi pengguna, kita menulis data ke direktori home pengguna. Untuk notebook sendiri hal ini tidak perlu, karena file data akan ditulis di direktori yang sama.


```text
>filename="test.dat";
```

Sekarang kita tulis vektor kolom a' ke file. Ini menghasilkan satu bilangan pada tiap baris file.


```text
>writematrix(a',filename);
```

Untuk membaca data, kita menggunakan readmatrix().


```text
>a=readmatrix(filename)';
```

Dan menghapus file tersebut.


```text
>fileremove(filename);
>mean(a), dev(a),
```


```text
0.55269
0.29344
```

Fungsi writematrix() atau writetable() dapat dikonfigurasi untuk bahasa lain.

Misalnya, jika Anda memakai sistem berbahasa Indonesia (titik desimal berupa koma), Excel Anda memerlukan nilai dengan koma desimal yang dipisahkan titik koma pada file csv (bawaannya adalah nilai dipisahkan koma). File "test.csv" berikut seharusnya muncul di folder Anda saat ini.


```text
>filename="test.csv"; ...
>writematrix(random(5,3),file=filename,separator=",");
```

Sekarang Anda dapat membuka file ini langsung dengan Excel berbahasa Indonesia.


```text
>fileremove(filename);
```

Kadang kita memiliki string dengan token seperti berikut.


```text
>s1:="f m m f m m m f f f m m f";  ...
>s2:="f f f m m f f";
```

Untuk memecahnya menjadi token, kita definisikan vektor token.


```text
>tok:=["f","m"]
```


```text
f
```


```text
m
```

Kemudian kita dapat menghitung berapa kali tiap token muncul dalam string, lalu memasukkan hasilnya ke dalam tabel.


```text
>M:=getmultiplicities(tok,strtokens(s1))_ ...
>  getmultiplicities(tok,strtokens(s2));
```

Tulis tabel dengan judul token.


```text
>writetable(M,labc=tok,labr=1:2,wc=8)
```


```text
               f       m
       1       6       7
       2       5       2
```

Untuk statistika, EMT dapat membaca dan menulis tabel.


```text
>file="test.dat"; open(file,"w"); ...
>writeln("A,B,C"); writematrix(random(3,3)); ...
>close();
```

File tersebut tampak seperti berikut.


```text
>printfile(file)
```


```text
A,B,C
0.870270022178512,0.02481087162574944,0.466040156601655
0.3026325231063014,0.6220889584522515,0.9367082489748491
0.7466896392724567,0.7368844620115959,0.3419781863075429
```

Fungsi readtable() dalam bentuk paling sederhana dapat membaca ini dan mengembalikan koleksi berisi nilai dan baris judul.


```text
>L=readtable(file,>list);
```

Koleksi ini dapat dicetak dengan writetable() ke notebook atau ke sebuah file.


```text
>writetable(L,wc=10,dc=5)
```


```text
         A         B         C
   0.87027   0.02481   0.46604
   0.30263   0.62209   0.93671
   0.74669   0.73688   0.34198
```

Matriks nilai adalah elemen pertama dari L. Perhatikan bahwa mean() di EMT menghitung rata-rata baris- baris suatu matriks.


```text
>mean(L[1])
```


```text
  0.45371
  0.62048
  0.60852
```


```text
>
>//
```

## File CSV

Pertama, mari kita tulis sebuah matriks ke file. Untuk keluarannya, kita membuat file di direktori kerja saat ini.


```text
>file="test.csv";  ...
>M=random(3,3); writematrix(M,file);
```

Berikut isi file ini.


```text
>printfile(file)
```


```text
0.8644485191805866,0.823403481389068,0.790241662026635
0.5906186300341895,0.1676904904906134,0.6263113968244143
0.2579517401409792,0.8455384857350826,0.721718522415531
```

CSV ini dapat dibuka di sistem berbahasa Inggris pada Excel dengan klik ganda. Jika Anda mendapatkan file seperti ini pada sistem berbahasa Jerman, Anda perlu mengimpor data ke Excel dengan memperhatikan titik desimal.

Namun titik desimal juga merupakan format bawaan EMT. Anda dapat membaca matriks dari file dengan readmatrix().


```text
>readmatrix(file)
```


```text
  0.86445    0.8234   0.79024
  0.59062   0.16769   0.62631
  0.25795   0.84554   0.72172
```

Beberapa matriks dapat ditulis ke satu file. Perintah open() dapat membuka file untuk ditulis dengan parameter "w". Nilai bawaannya adalah "r" untuk membaca.


```text
>open(file,"w"); writematrix(M); writematrix(M'); close();
```

Matriks-matriks dipisahkan oleh baris kosong. Untuk membaca matriks-matriks tersebut, buka file lalu panggil readmatrix() beberapa kali.


```text
>open(file); A=readmatrix(); B=readmatrix(); A==B, close();
```


```text
        1         0         0
        0         1         0
        0         0         1
```

Pada Excel atau spreadsheet serupa, Anda dapat mengekspor matriks sebagai CSV (comma separated values). Pada Excel 2007, gunakan "save as" dan "other formats", lalu pilih "CSV". Pastikan tabel saat ini hanya memuat data yang ingin Anda ekspor.

Berikut contohnya.


```text
>printfile("excel-data.csv")
```


```text
0;1000;1000
1;1051,271096;1072,508181
2;1105,170918;1150,273799
3;1161,834243;1233,67806
4;1221,402758;1323,129812
5;1284,025417;1419,067549
6;1349,858808;1521,961556
7;1419,067549;1632,31622
8;1491,824698;1750,6725
9;1568,312185;1877,610579
10;1648,721271;2013,752707
```

Seperti terlihat, sistem Jerman saya menggunakan titik koma sebagai pemisah dan koma desimal. Anda dapat mengubahnya pada pengaturan sistem atau di Excel, tetapi hal itu tidak diperlukan untuk membaca matriks ke EMT.

Cara termudah untuk membaca ini ke Euler adalah readmatrix(). Semua koma diganti dengan titik oleh parameter >comma. Untuk CSV berbahasa Inggris, cukup hilangkan parameter ini.


```text
>M=readmatrix("excel-data.csv",>comma)
```


```text
        0      1000      1000
        1    1051.3    1072.5
        2    1105.2    1150.3
        3    1161.8    1233.7
        4    1221.4    1323.1
        5      1284    1419.1
        6    1349.9      1522
        7    1419.1    1632.3
        8    1491.8    1750.7
        9    1568.3    1877.6
       10    1648.7    2013.8
```

Mari kita gambar ini.


```text
>plot2d(M'[1],M'[2:3],>points,color=[red,green]'):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img054.jpeg)

Ada cara yang lebih dasar untuk membaca data dari file. Anda dapat membuka file dan membaca bilangan baris demi baris. Fungsi getvectorline() akan membaca bilangan dari satu baris data. Secara bawaan fungsi ini mengharapkan titik desimal. Namun fungsi ini juga dapat menggunakan koma desimal, jika Anda memanggil setdecimaldot(",") sebelum menggunakan fungsi ini.

Fungsi berikut adalah contoh untuk ini. Fungsi akan berhenti pada akhir file atau baris kosong.


```text
>function myload (file) ...
  open(file);
  M=[];
  repeat
     until eof();
     v=getvectorline(3);
     if length(v)>0 then M=M_v; else break; endif;
  end;
  return M;
  close(file);
  endfunction
>myload(file)
```


```text
  0.86445    0.8234   0.79024
  0.59062   0.16769   0.62631
  0.25795   0.84554   0.72172
```

Semua bilangan pada file tersebut juga dapat dibaca dengan getvector().


```text
>open(file); v=getvector(10000); close(); redim(v[1:9],3,3)
```


```text
  0.86445    0.8234   0.79024
  0.59062   0.16769   0.62631
  0.25795   0.84554   0.72172
```

Dengan demikian sangat mudah menyimpan vektor nilai, satu nilai pada tiap baris, dan membaca kembali vektor tersebut.


```text
>v=random(1000); mean(v)
```


```text
0.51267
```


```text
>writematrix(v',file); mean(readmatrix(file)')
```


```text
0.51267
```

## Menggunakan Tabel

Tabel dapat digunakan untuk membaca atau menulis data numerik. Sebagai contoh, kita menulis tabel dengan judul baris dan kolom ke sebuah file.


```text
>file="test.tab"; M=random(3,3);  ...
>open(file,"w");  ...
>writetable(M,separator=",",labc=["one","two","three"]);  ...
>close(); ...
>printfile(file)
```


```text
one,two,three
      0.91,      0.19,      0.01
       0.9,      0.05,      0.94
      0.16,      0.81,      0.37
```

Ini dapat diimpor ke Excel.

Untuk membaca file di EMT, kita menggunakan readtable().


```text
>{M,headings}=readtable(file,>clabs); ...
>writetable(M,labc=headings)
```


```text
       one       two     three
      0.91      0.19      0.01
       0.9      0.05      0.94
      0.16      0.81      0.37
```

## Menganalisis Satu Baris

Anda bahkan dapat mengevaluasi tiap baris secara manual. Misalkan kita memiliki baris dengan format berikut.


```text
>line="2020-11-03,Tue,1'114.05"
```


```text
2020-11-03,Tue,1'114.05
```

Pertama kita dapat memecah baris menjadi token.


```text
>vt=strtokens(line)
```


```text
2020-11-03
Tue
1'114.05
```

Kemudian kita dapat mengevaluasi setiap elemen baris dengan evaluasi yang sesuai.


```text
>day(vt[1]),  ...
>indexof(["mon","tue","wed","thu","fri","sat","sun"],tolower(vt[2])),  ...
>strrepl(vt[3],"'","")()
```


```text
7.3816e+05
2
1114
```

Dengan ekspresi reguler (regular expression), hampir semua informasi dapat diambil dari sebuah baris data.

Misalkan kita memiliki baris berikut pada dokumen HTML.


```text
>line="<tr><td>1145.45</td><td>5.6</td><td>-4.5</td><tr>"
```


```text
<tr><td>1145.45</td><td>5.6</td><td>-4.5</td><tr>
```

Untuk mengambilnya, kita menggunakan ekspresi reguler yang mencari

- tanda kurung penutup >,
- string apa pun yang tidak memuat tanda kurung dengan sub-kecocokan "(...)",
- tanda kurung buka dan tutup menggunakan solusi terpendek,
- lagi-lagi string apa pun yang tidak memuat tanda kurung,
- dan tanda kurung buka <. Ekspresi reguler agak sulit dipelajari tetapi sangat andal.

```text
>{pos,s,vt}=strxfind(line,">([^<>]+)<.+?>([^<>]+)<");
```

Hasilnya adalah posisi kecocokan, string yang cocok, dan vektor string untuk sub-kecocokan.


```text
>for k=1:length(vt); vt[k](), end;
```


```text
1145.5
5.6
```

Berikut fungsi yang membaca semua butir numerik di antara <td> dan </td>.


```text
>function readtd (line) ...
  v=[]; cp=0;
  repeat
     {pos,s,vt}=strxfind(line,"<td.*?>(.+?)</td>",cp);
     until pos==0;
```


```text
     if length(vt)>0 then v=v|vt[1]; endif;
     cp=pos+strlen(s);
  end;
  return v;
  endfunction
>readtd(line+"<td>non-numerical</td>")
```


```text
1145.45
5.6
-4.5
non-numerical
```

## Membaca dari Web

Situs web atau file dengan URL dapat dibuka di EMT dan dibaca baris demi baris.

Pada contoh ini, kita membaca versi terkini dari situs EMT. Kita menggunakan ekspresi reguler untuk memindai "Version ..." pada sebuah judul.


```text
>function readversion () ...
  urlopen("http://www.euler-math-toolbox.de/Programs/Changes.html");
  repeat
    until urleof();
    s=urlgetline();
    k=strfind(s,"Version ",1);
    if k>0 then substring(s,k,strfind(s,"<",k)-1), break; endif;
  end;
  urlclose();
  endfunction
>readversion
```


```text
Version 2021-04-30
```

## Masukan dan Keluaran Variabel

Anda dapat menulis variabel dalam bentuk definisi Euler ke sebuah file atau ke baris perintah.


```text
>writevar(pi,"mypi");
```


```text
mypi = 3.141592653589793;
```

Sebagai uji, kita membuat file Euler di direktori kerja EMT.


```text
>file="test.e"; ...
```


```text
>writevar(random(2,2),"M",file); ...
>printfile(file,3)
```


```text
M = [ ..
0.106576066957305, 0.3792882958611032;
0.7685505432667192, 0.8279275951785248];
```

Sekarang kita dapat memuat file tersebut. File akan mendefinisikan matriks M.


```text
>load(file); show M,
```


```text
M =
  0.10658   0.37929
  0.76855   0.82793
```

Ngomong-ngomong, jika writevar() digunakan pada sebuah variabel, fungsi ini akan mencetak definisi variabel dengan nama variabel tersebut.


```text
>writevar(M); writevar(inch$)
```


```text
M = [ ..
0.106576066957305, 0.3792882958611032;
0.7685505432667192, 0.8279275951785248];
inch$ = 0.0254;
```

Kita juga dapat membuka file baru atau menambahkan pada file yang sudah ada. Pada contoh ini kita menambahkan ke file yang dibuat sebelumnya.


```text
>open(file,"a"); ...
>writevar(random(2,2),"M1"); ...
>writevar(random(3,1),"M2"); ...
>close();
>load(file); show M1; show M2;
```


```text
M1 =
  0.87558   0.40272
 0.010018   0.99217
M2 =
  0.66841
  0.91819
   0.3323
```

Untuk menghapus file apa pun, gunakan fileremove().


```text
>fileremove(file);
```

Vektor baris di dalam file tidak memerlukan koma, jika tiap bilangan berada di baris baru. Mari kita buat file seperti itu, dengan menulis tiap baris satu per satu menggunakan writeln().


```text
>open(file,"w"); writeln("M = ["); ...
>for i=1 to 5; writeln(""+random()); end; ...
>writeln("];"); close(); ...
>printfile(file)
```


```text
M = [
0.699685893708
0.56495656726
0.566012751828
0.913964584324
0.75449923013
];
```


```text
>load(file); M
```


```text
[0.69969,  0.56496,  0.56601,  0.91396,  0.7545]
```

## Analisis Data Tambahan

Bagian ini berisi analisis data statistika dari file data terlampir (sample.csv, GOOG.csv, test.csv, dan excel- data.csv), lengkap dengan perintah EMT, hasil, grafik, dan penjelasan. Hasil dihitung dengan Python (numpy dan scipy), sehingga format tampilannya dapat sedikit berbeda dari keluaran EMT.

### Analisis A: Statistik Deskriptif Nilai Siswa

Data sample.csv memuat nilai membaca (read), menulis (write), dan matematika (math) dari 200 siswa, serta peubah female (1 = perempuan), hon (1 = nilai tinggi), dan femalexmath. Kita hitung rata-rata, median, dan simpangan baku setiap nilai, lalu menggambar plot kotak dan histogram.


```text
% Soal: Hitung median, rata-rata, dan simpangan baku nilai read, write, dan
math.
>{M,hd}=readtable("sample.csv",>csv); read=M[:,2]; write=M[:,3];
math=M[:,4];
>median(read), mean(read), dev(read)
>median(write), mean(write), dev(write)
>median(math), mean(math), dev(math)
```


```text
50   52.23   10.2529368265
54   52.775   9.47858602139
52   52.645   9.36844779408
```

Penjelasan: rata-rata nilai membaca 52.23, menulis 52.77, dan matematika 52.65. Median hampir sama dengan rata-rata pada ketiga nilai, sehingga sebaran data cenderung simetris. Simpangan baku sekitar 10.3 sampai 9.4 poin.


```text
>aspect(1.5); boxplot(read|write|math):
>histo(write,10,>distribution);
plot2d("normal(x,mean(write),dev(write))",>add,color=red):
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img055.png)


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img056.png)

Penjelasan: plot kotak memperlihatkan median (garis tengah), kuartil pertama dan ketiga (tepi kotak), serta pencilan jika ada. Histogram nilai menulis (batang biru) cukup mendekati kurva normal (merah), sehingga asumsi kenormalan masuk akal untuk uji-uji berikutnya.

### Analisis B: Uji-t Dua Sampel (Perempuan vs Laki-laki)

Kita menguji apakah rata-rata nilai menulis siswa perempuan berbeda dari siswa laki-laki. Hipotesis nol H0: kedua rata-rata sama; H1: kedua rata-rata berbeda. H0 ditolak jika nilai p kurang dari 0,05.


```text
% Soal: Uji H0: mu_perempuan = mu_laki-laki untuk nilai menulis.
>wf=write[nonzeros(female==1)]; wm=write[nonzeros(female==0)];
>mean(wf), mean(wm), dev(wf), dev(wm)
```


```text
>ttest(mean(wf)-mean(wm),sqrt(dev(wf)^2/cols(wf)+dev(wm)^2/
cols(wm)),cols(wf)+cols(wm)-2,0)
```


```text
54.9908256881   50.1208791209   8.13371516959   10.3051606973
0.000340884935943
```

Penjelasan: ada 109 siswa perempuan (rata-rata 54.99) dan 91 siswa laki-laki (rata-rata 50.12). Statistik uji t = 3.656 dengan nilai p = 0.00034, yang lebih kecil dari 0,05. Jadi H0 ditolak: pada data ini, rata-rata nilai menulis perempuan secara signifikan berbeda (lebih tinggi) daripada laki-laki.

### Analisis C: Korelasi dan Regresi Linear

Kita mengkaji hubungan antara nilai membaca (x) dan nilai menulis (y) melalui koefisien korelasi dan garis regresi y = a + b x.


```text
% Soal: Tentukan garis regresi write terhadap read dan koefisien
korelasinya.
>p=polyfit(read,write,1)
>correl(read,write)
>aspect(1.4); plot2d(read,write,>points);
plot2d("p[1]+p[2]*x",25,80,>add,color=red):
```


```text
[23.9594443823,  0.551705066393]
0.596776479088
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img057.png)

Penjelasan: garis regresinya adalah write = 23.96 + 0.552 x read. Koefisien korelasi Pearson r = 0.597 (korelasi Spearman = 0.617) menunjukkan hubungan linear positif yang cukup kuat: siswa dengan nilai membaca tinggi cenderung memiliki nilai menulis tinggi. Koefisien determinasi r^2 = 0.356, artinya sekitar 36% variasi nilai menulis dapat dijelaskan oleh nilai membaca.

### Analisis D: Uji Independensi Khi-Kuadrat

Kita menguji apakah status nilai tinggi (hon) bergantung pada jenis kelamin. H0: hon dan jenis kelamin saling bebas.


```text
% Soal: Uji independensi hon dan female dengan uji tabel khi-kuadrat.
>T=[74,17;77,32];
>tabletest(T)
>expected(T)
```


```text
0.0804298313601
68.705   22.295
82.295   26.705
```

Penjelasan: tabel kontingensi (baris: laki-laki, perempuan; kolom: tidak hon, hon) adalah [[74, 17], [77, 32]]. Frekuensi harapan di bawah H0 ditunjukkan pada matriks hasil kedua. Statistik chi-kuadrat = 3.056 dengan nilai p = 0.080. Karena nilai p lebih besar dari 0,05, H0 tidak dapat ditolak, sehingga tidak ada bukti bahwa status hon bergantung pada jenis kelamin.

### Analisis E: Harga Saham Mingguan GOOG

Data GOOG.csv berisi harga mingguan saham dari 4 November 2019 sampai 2 November 2020 (53 minggu; satu baris yang berisi nilai kosong 'null' dibuang). Kita analisis harga penutupan (Close), return logaritmik mingguan, dan tren linearnya.


```text
% Soal: Hitung statistik return mingguan dan tren linear harga penutupan.
>{G,hd}=readtable("GOOG.csv",>csv); c=G[:,5];
>r=log(c[2:cols(c)]/c[1:cols(c)-1]); mean(r), dev(r)
>p=polyfit(1:cols(c),c,1)
>aspect(1.5); plot2d(1:cols(c),c,>points,>addpoints);
plot2d("p[1]+p[2]*x",1,cols(c),>add,color=red):
```


```text
0.00428110066755   0.0407085854856
[1279.7732956,  5.18865387405]
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img058.png)

Penjelasan: rata-rata return logaritmik mingguan 0.43% dengan simpangan baku 4.07% (volatilitas mingguan). Garis tren menaik dengan kemiringan sekitar 5.2 poin per minggu. Pada grafik terlihat penurunan tajam sekitar Maret 2020 (awal pandemi), yang tidak tertangkap baik oleh model linear; ini memperlihatkan keterbatasan regresi linear untuk data finansial. Data ini hanya untuk latihan statistika, bukan saran investasi.

### Analisis F: Uji Keseragaman Bilangan Acak (test.csv)

File test.csv memuat 1000 bilangan hasil pembangkit acak. Kita periksa apakah bilangan-bilangan tersebut berdistribusi seragam pada [0,1]. Untuk distribusi seragam, rata-rata harapannya 0,5 dan simpangan bakunya 1/sqrt(12) = 0,2887.


```text
% Soal: Uji keseragaman data dengan uji khi-kuadrat pada 10 interval sama
panjang.
>v=readmatrix("test.csv"); mean(v), dev(v)
>f=getfrequencies(v,0:0.1:1); f
>chitest(f,dup(100,10)')
```


```text
0.512667867015   0.291328500748
97   102   83   101   100   111   93   89   107   117
0.40827508192
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img059.png)

Penjelasan: rata-rata sampel 0.5127 dan simpangan baku 0.2913 sangat dekat dengan nilai teoretisnya. Banyaknya data pada tiap interval ditunjukkan pada grafik batang, dan garis merah putus-putus menandai frekuensi harapan 100. Uji khi-kuadrat memberi nilai p = 0.408 (> 0,05), sehingga hipotesis keseragaman tidak dapat ditolak: data konsisten dengan distribusi seragam.

### Analisis G: Pertumbuhan Eksponensial (excel-data.csv)

File excel-data.csv (pemisah titik koma dan koma desimal, format Excel berbahasa Indonesia) memuat t = 0..10 dan dua kolom nilai pertumbuhan. Kita membacanya dengan readmatrix(...,>comma), lalu mengestimasi laju pertumbuhan dengan regresi linear pada logaritma nilai.


```text
% Soal: Estimasi laju pertumbuhan kontinu r pada y = y0 * exp(r t) untuk
kedua kolom.
>M=readmatrix("excel-data.csv",>comma); t=M[:,1];
>polyfit(t,log(M[:,2]),1)
>polyfit(t,log(M[:,3]),1)
>plot2d(t,M[:,2:3],>points,>addpoints):
```


```text
[6.90775527898,  0.0500000000233]
[6.90775527898,  0.0699999999893]
```


![gambar](../Images/TugasAplikom13-14Raisya25030630111/img060.png)

Penjelasan: intersep ln(1000) = 6,9078 dan kemiringan menghasilkan laju r = 0.0500 (5% per periode) untuk kolom 2 dan r = 0.0700 (7%) untuk kolom 3; data tepat mengikuti y = 1000 e^(rt) tanpa galat, sehingga regresinya sempurna. Pada t = 10 nilainya 1648,72 dan 2013,75. Laju yang lebih besar menyebabkan jarak kedua kurva makin lebar.

### Analisis H: Peluang Binomial dan Normal

Dua contoh perhitungan peluang: (1) peluang memperoleh sedikitnya 7 gambar pada 10 lemparan koin seimbang, dan (2) peluang nilai lebih dari 1005 pada data pengukuran awal notebook (rata-rata 999,9 dan simpangan baku 2,726) dengan asumsi distribusi normal.


```text
% Soal: Hitung P(X>=7) untuk X~Bin(10,0.5) dan P(Y>1005) untuk Y~N(999.9,
2.726).
>1-binomialsum(6,10,0.5)
>M=[1000,1004,998,997,1002,1001,998,1004,998,997]; 1-
normaldis(1005,mean(M),dev(M))
```


```text
0.171875
0.0307010364841
```

Penjelasan: P(X >= 7) = 1 - P(X <= 6) = 0.1719, yaitu sekitar 17.2%. Untuk distribusi normal, 1005 berada 1.87 simpangan baku di atas rata-rata sehingga P(Y > 1005) = 0.0307 atau sekitar 3.1%.
