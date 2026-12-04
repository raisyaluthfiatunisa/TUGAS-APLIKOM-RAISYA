# Perhitungan dengan Geometri EMT

## Visualisasi dan Perhitungan Geometri dengan EMT

Euler Math Toolbox (EMT) menyediakan sejumlah fungsi untuk memvisualisasikan dan menghitung objek geometri, baik secara numerik maupun secara analitik/simbolik (menggunakan Maxima). Fungsi- fungsi tersebut tersimpan dalam berkas program geometry.e, sehingga berkas tersebut harus dipanggil terlebih dahulu sebelum perintah geometri digunakan.


```text
>load geometry
Geometri numerik dan simbolik.
```

Catatan ini disusun mengikuti urutan notebook EMT4Geometry: (a) daftar fungsi, (b) delapan contoh yang catatannya diterjemahkan ke dalam bahasa Indonesia, (c) uraian teori singkat, (d) penyelesaian soal Latihan, dan (e) penjelasan hasil. Pada setiap perintah, tanda ">" menandai baris perintah Euler yang dijalankan dengan menekan ENTER; baris dengan tanda "//" adalah komentar.

Catatan: hasil numerik pada bagian Latihan telah dihitung dan diverifikasi secara terpisah dengan Python. Kode EMT pada bagian tersebut ditulis mengikuti pola contoh notebook dan sebaiknya dijalankan kembali di EMT untuk memastikan tampilan gambarnya.

## Fungsi-Fungsi Geometri pada geometry.e

### Fungsi untuk menggambar objek geometri

- 

```text
defaultd:=textheight()*1.5: nilai asli untuk parameter d
```

- 

```text
setPlotRange(x1,x2,y1,y2): menentukan rentang x dan y pada bidang koordinat
```

- 

```text
setPlotRange(r): pusat bidang koordinat (0,0); batas sumbu x dan y adalah -r sampai r
```

- 

```text
plotPoint(P,"P"): menggambar titik P dan memberi label "P"
```

- 

```text
plotSegment(A,B,"AB",d): menggambar ruas garis AB dengan label "AB" sejauh d
```

- 

```text
plotLine(g,"g",d): menggambar garis g dengan label "g" sejauh d
```

- 

```text
plotCircle(c,"c",v,d): menggambar lingkaran c dengan label "c"
```

- 

```text
plotLabel(label,P,V,d): menuliskan label pada posisi P
```

### Fungsi geometri analitik (numerik maupun simbolik)

- 

```text
turn(v,phi): memutar vektor v sejauh phi
```

- 

```text
turnLeft(v), turnRight(v): memutar vektor v ke kiri / ke kanan
```

- 

```text
normalize(v): vektor satuan (normalisasi) dari v
```

- 

```text
crossProduct(v,w): hasil kali silang vektor v dan w
```

- 

```text
lineThrough(A,B): garis melalui A dan B, hasil [a,b,c] untuk ax+by=c
```

- 

```text
lineWithDirection(A,v): garis melalui A searah vektor v
```

- 

```text
getLineDirection(g): vektor arah garis g
```

- 

```text
getNormal(g): vektor normal garis g
```

- 

```text
getPointOnLine(g): sebuah titik pada garis g
```

- 

```text
perpendicular(A,g): garis melalui A tegak lurus g
```

- 

```text
parallel(A,g): garis melalui A sejajar g
```

- 

```text
lineIntersection(g,h): titik potong garis g dan h
```

- 

```text
projectToLine(A,g): proyeksi titik A pada garis g
```

- 

```text
distance(A,B): jarak titik A dan B
```

- 

```text
distanceSquared(A,B), quadrance(A,B): kuadrat jarak A dan B
```

- 

```text
areaTriangle(A,B,C): luas segitiga ABC
```

- 

```text
computeAngle(A,B,C): besar sudut ABC
```

- 

```text
angleBisector(A,B,C): garis bagi sudut ABC
```

- 

```text
circleWithCenter(A,r): lingkaran berpusat A berjari-jari r
```

- 

```text
getCircleCenter(c), getCircleRadius(c): pusat dan jari-jari lingkaran c
```

- 

```text
circleThrough(A,B,C): lingkaran melalui A, B, C
```

- 

```text
middlePerpendicular(A,B): garis sumbu ruas garis AB
```

- 

```text
lineCircleIntersections(g,c): titik potong garis g dan lingkaran c
```

- 

```text
circleCircleIntersections(c1,c2): titik potong lingkaran c1 dan c2
```

- 

```text
planeThrough(A,B,C): bidang melalui titik A, B, C
```

### Fungsi khusus geometri simbolik

- 

```text
getLineEquation(g,x,y): persamaan garis g dalam x dan y
```

- 

```text
getHesseForm(g,x,y,A): bentuk Hesse garis g, dengan A di sisi positif
```

- 

```text
quad(A,B): kuadrat jarak AB
```

- 

```text
spread(a,b,c): spread segitiga dengan quadrance sisi a, b, c, yaitu sin² ( menghadap sisi a)
```

α α

- 

```text
crosslaw(a,b,c,sa): hukum silang: hubungan tiga quadrance dan satu spread
```

- 

```text
triplespread(sa,sb,sc): hubungan tiga spread yang membentuk segitiga
```

- 

```text
doublespread(sa): spread sudut rangkap 2 , dengan sa = sin²
```

φ φ

## Contoh 1: Luas, Lingkaran Luar, dan Lingkaran Dalam Segitiga

### Uraian materi

Untuk menggambar objek geometri, langkah pertama ialah menentukan rentang sumbu koordinat. Semua objek akan digambar pada satu bidang koordinat sampai didefinisikan bidang koordinat yang baru. Garis dinyatakan sebagai vektor [a,b,c] yang mewakili persamaan ax + by = c. Luas segitiga ABC dengan tinggi AD terhadap alas BC adalah L = ½·AD·BC. Lingkaran luar melalui ketiga titik sudut, pusatnya adalah perpotongan garis-garis sumbu sisi. Lingkaran dalam menyinggung ketiga sisi, pusatnya adalah perpotongan garis-garis bagi sudut, dan jari-jarinya adalah jarak pusat tersebut ke salah satu sisi.

### Penyelesaian dengan EMT

Tentukan bidang koordinat baru, lalu definisikan dan gambar tiga titik:


```text
>setPlotRange(-0.5,2.5,-0.5,2.5); // mendefinisikan bidang koordinat baru
>A=[1,0]; plotPoint(A,"A"); // definisi dan gambar tiga titik
>B=[0,1]; plotPoint(B,"B");
>C=[2,2]; plotPoint(C,"C");
```

Gambar tiga ruas garis (sisi segitiga):


```text
>plotSegment(A,B,"c"); // c=AB
```


```text
>plotSegment(B,C,"a"); // a=BC
>plotSegment(A,C,"b"); // b=AC
```

Fungsi geometri juga dapat membentuk garis dan lingkaran. Garis melalui B dan C:


```text
>lineThrough(B,C) // garis yang melalui B dan C
```


```text
[-1,  2,  2]
```

Artinya garis BC berpersamaan −x + 2y = 2. Selanjutnya hitung garis h yang melalui A dan tegak lurus BC, titik potongnya D dengan BC, lalu gambar:


```text
>h=perpendicular(A,lineThrough(B,C)); // garis h tegak lurus BC melalui A
>D=lineIntersection(h,lineThrough(B,C)); // D titik potong h dan BC
>plotPoint(D,value=1); // koordinat D ditampilkan
>aspect(1); plotSegment(A,D): // tampilkan semua gambar hasil plot
```


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img000.jpeg)

Hitung luas segitiga ABC, dengan tiga cara yang memberi hasil sama:


```text
>norm(A-D)*norm(B-C)/2 // AD=norm(A-D), BC=norm(B-C)
>areaTriangle(A,B,C) // rumus determinan langsung dengan fungsi
>distance(A,D)*distance(B,C)/2
```


```text
1.5   (ketiganya)
```

Besar sudut di titik C:


```text
>degprint(computeAngle(B,C,A))
```


```text
36°52'11.63''
```

Lingkaran luar segitiga ABC:


```text
>c=circleThrough(A,B,C); // lingkaran luar segitiga ABC
>R=getCircleRadius(c); // jari-jari lingkaran luar
>O=getCircleCenter(c); // titik pusat lingkaran c
>plotPoint(O,"O"); // gambar titik O
>plotCircle(c,"Lingkaran luar segitiga ABC"):
>O, R
```


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img001.jpeg)


```text
[1.16666666667,  1.16666666667]
1.17851130198
```

Lingkaran dalam: pusatnya adalah titik potong garis-garis bagi sudut.


```text
>l=angleBisector(A,C,B); // garis bagi <ACB
>g=angleBisector(C,A,B); // garis bagi <CAB
>P=lineIntersection(l,g) // titik potong kedua garis bagi sudut
>color(5); plotLine(l); plotLine(g); color(1); // gambar garis bagi
>plotPoint(P,"P"); // gambar titik potongnya
>r=norm(P-projectToLine(P,lineThrough(A,B))) // jari-jari lingkaran dalam
>plotCircle(circleWithCenter(P,r),"Lingkaran dalam segitiga ABC"):
```


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img002.jpeg)


```text
P = [0.860379610028,  0.860379610028]
r = 0.509653732104
```

### Penjelasan hasil

Ketiga cara menghitung luas menghasilkan 1,5 satuan luas, sehingga rumus ½·alas·tinggi, rumus determinan, dan fungsi areaTriangle konsisten. Karena AC = BC = √5, segitiga ABC samakaki; itulah sebabnya titik pusat lingkaran luar O dan titik pusat lingkaran dalam P sama-sama terletak pada garis y = x (sumbu simetri segitiga). Jari-jari lingkaran luar R  1,1785 sedangkan jari-jari lingkaran dalam r ≈ ≈ 0,5097, sehingga R > 2r, sesuai ketidaksamaan Euler R  2r. ≥

### Latihan

Data dasar: panjang sisi a = BC = √5  2,2361, b = AC = √5  2,2361, c = AB = √2  1,4142; luas L = 1,5; s ≈ ≈ ≈ = 2,9432; r = L/s  0,50965; R = abc/(4L)  1,17851; pusat lingkaran dalam P  (0,86038; 0,86038). ≈ ≈ ≈

Soal 1. Titik singgung lingkaran dalam dengan ketiga sisi adalah proyeksi pusat P pada masing-masing sisi.


```text
>A=[1,0]; B=[0,1]; C=[2,2];
>P=lineIntersection(angleBisector(A,C,B),angleBisector(C,A,B));
>r=norm(P-projectToLine(P,lineThrough(A,B)));
>T1=projectToLine(P,lineThrough(A,B)) // titik singgung pada AB
>T2=projectToLine(P,lineThrough(B,C)) // titik singgung pada BC
>T3=projectToLine(P,lineThrough(C,A)) // titik singgung pada CA
```


```text
T1 = [0.5, 0.5]
T2 = [0.632456, 1.316228]
T3 = [1.316228, 0.632456]
```

Soal 2. Segitiga dengan titik sudut ketiga titik singgung (disebut segitiga singgung/segitiga kontak):


```text
>setPlotRange(-0.5,2.5,-0.5,2.5); aspect(1);
>plotPoint(T1,"T1"); plotPoint(T2,"T2"); plotPoint(T3,"T3");
>color(3); plotSegment(T1,T2,""); plotSegment(T2,T3,"");
plotSegment(T3,T1,"");
color(1);
>distance(T1,T2), distance(T2,T3), distance(T3,T1)
```


```text
0.826905  0.966999  0.826905
```

Jawaban: dua sisi sama panjang (0,8269), sehingga segitiga singgung ini adalah segitiga samakaki. Hal ini wajar karena segitiga ABC sendiri samakaki (AC = BC) dan simetris terhadap garis y = x.

Soal 3. Luas segitiga singgung:


```text
>areaTriangle(T1,T2,T3) // nilai mutlak jika bertanda negatif
```


```text
0.324342
```

Pengecekan dengan rumus: luas segitiga singgung = r²·s/(2R) = 0,5097² × 2,9432 / (2 × 1,1785) = 0,3243, sama dengan hasil di atas.

Soal 4. Garis bagi sudut ketiga (di B) juga melalui pusat lingkaran dalam P.


```text
>m=angleBisector(C,B,A); // garis bagi <CBA
>plotLine(m,"garis bagi B");
>g=m; // m=[a,b,c] dan harus berlaku a*P[1]+b*P[2]-c = 0
>m[1]*P[1]+m[2]*P[2]-m[3]
```


```text
≈ 0   (galat pembulatan ~1e-16)
```

Secara numerik, vektor arah garis bagi di B adalah (A−B)/|AB| + (C−B)/|BC| = (1,6015; −0,2599), dan hasil kali silangnya dengan vektor B→P = (0,8604; −0,1396) bernilai 1,1×10 ¹  0; berarti P terletak pada ⁻ ⁶ ≈ garis bagi di B. Secara teori hal ini adalah teorema bahwa ketiga garis bagi sudut dalam segitiga bertemu di satu titik (incenter).

Soal 5. Gambar jari-jari lingkaran dalam, yaitu ruas P–T1, P–T2, P–T3:


```text
>plotSegment(P,T1,"r"); plotSegment(P,T2,"r"); plotSegment(P,T3,"r");
>plotCircle(circleWithCenter(P,r),"Lingkaran dalam"):
```

Ketiga jarak P ke titik singgung sama, yaitu 0,50965, dan setiap jari-jari tegak lurus sisi yang disinggungnya.

Soal 6. Luas lingkaran luar dan lingkaran dalam:


```text
>pi*R^2, pi*r^2, (pi*R^2)/(pi*r^2)
```


```text
luas lingkaran luar = 4.363323
luas lingkaran dalam = 0.816019
perbandingan = 5.347085  (= R²/r²)
```

Hubungan dengan luas segitiga L = 1,5: luas lingkaran luar = ·(abc/4L)² dan luas lingkaran dalam = π ·(L/s)², sehingga perbandingan luasnya adalah R²/r². Hubungan yang berlaku umum: r = L/s dan R = π abc/(4L) sehingga r·R = abc/(4s) dan L = r·s; terdapat pula ketidaksamaan Euler R  2r (di sini R/r = ≥ 2,312  2 dan sama dengan 2 hanya untuk segitiga sama sisi) serta jarak antara kedua pusat d memenuhi d² ≥ = R(R−2r) (di sini d² = 0,1876 = R(R−2r)).

## Contoh 2: Geometri Simbolik

### Uraian materi

Dengan Maxima, EMT dapat melakukan perhitungan geometri secara eksak (simbolik). Berkas geometry.e menyediakan fungsi yang sama (dan lebih banyak) di dalam Maxima. Perintah simbolik ditulis dengan operator &= dan hasilnya dapat ditampilkan dalam bentuk LaTeX dengan awalan $.

### Penyelesaian dengan EMT


```text
>A &= [1,0]; B &= [0,1]; C &= [2,2]; // menentukan tiga titik A, B, C
>c &= lineThrough(B,C) // c=BC
```


```text
[- 1, 2, 2]
```

Persamaan garis c dan persamaan garis melalui dua titik sebarang:


```text
>$getLineEquation(c,x,y), $solve(%,y) | expand // persamaan garis c
>$getLineEquation(lineThrough([x1,y1],[x2,y2]),x,y), $solve(%,y)
>$getLineEquation(lineThrough(A,[x1,y1]),x,y)
```


```text
y = x/2 + 1
y = ((x2-x)*y1 ... )/(x2-x1)  (rumus garis melalui (x1,y1) dan (x2,y2))
```

Garis h melalui A tegak lurus BC, titik potong Q, proyeksi A pada BC, dan jarak AQ:


```text
>h &= perpendicular(A,lineThrough(B,C)) // h melalui A tegak lurus BC
>Q &= lineIntersection(c,h) // Q titik potong c=BC dan h
>$projectToLine(A,lineThrough(B,C)) // proyeksi A pada BC
>$distance(A,Q) // jarak AQ
```


```text
h = [2, 1, 2]
Q = [2/5, 6/5]
jarak AQ = 3/√5
```

Lingkaran luar, jari-jari, dan sudut ACB:


```text
>cc &= circleThrough(A,B,C); $cc // (pusat dan jari-jari) lingkaran melalui
A, B,
C
>r&=getCircleRadius(cc); $r , $float(r) // nilai jari-jari
>$computeAngle(A,C,B) // nilai <ACB
```


```text
cc = [7/6, 7/6, 5/(3√2)]
r = 1.178511301977579
```

∠ACB = arccos(4/5)

Garis bagi sudut ACB dan titik potong dua garis bagi sudut (pusat lingkaran dalam):


```text
>$solve(getLineEquation(angleBisector(A,C,B),x,y),y)[1] // persamaan garis
bagi
<ACB
>P &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A)); $P
```


```text
>P() // hasil sama dengan perhitungan numerik sebelumnya
```


```text
y = x
P = [(√2√5+2)/6, (√2√5+2)/6]
P() = [0.860379610028,  0.860379610028]
```

### Perpotongan garis dan lingkaran

Garis dapat dipotongkan dengan lingkaran, dan lingkaran dengan lingkaran. Perpotongan garis dan lingkaran menghasilkan dua titik beserta banyaknya titik potong.


```text
>A &:= [1,0]; c=circleWithCenter(A,4);
>B &:= [1,2]; C &:= [2,1]; l=lineThrough(B,C);
>setPlotRange(5); plotCircle(c); plotLine(l);
>{P1,P2,f}=lineCircleIntersections(l,c);
>P1, P2, f
>plotPoint(P1); plotPoint(P2):
```


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img003.jpeg)


```text
[4.64575,  -1.64575]
[-0.645751,  3.64575]
2
```

Hal yang sama secara simbolik:


```text
>c &= circleWithCenter(A,4) // lingkaran pusat A jari-jari 4
>l &= lineThrough(B,C) // garis l melalui B dan C
>$lineCircleIntersections(l,c) | radcan
```


```text
c = [1, 0, 4];  l = [1, 1, 3]
titik potong: [√7+2, 1−√7] dan [2−√7, √7+1]
```

Selanjutnya ditunjukkan bahwa sudut-sudut keliling yang menghadap busur yang sama adalah sama besar:


```text
>C=A+normalize([-2,-3])*4; plotPoint(C); plotSegment(P1,C);
plotSegment(P2,C);
>degprint(computeAngle(P1,C,P2))
>C=A+normalize([-4,-3])*4; plotPoint(C); plotSegment(P1,C);
plotSegment(P2,C);
>degprint(computeAngle(P1,C,P2))
```


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img004.jpeg)


```text
69°17'42.68''
69°17'42.68''
```

### Garis sumbu

Langkah menggambar garis sumbu ruas garis AB: (1) gambar lingkaran berpusat A melalui B; (2) gambar lingkaran berpusat B melalui A; (3) tarik garis melalui kedua titik potong lingkaran tersebut. Garis ini adalah garis sumbu AB (melalui titik tengah dan tegak lurus AB).


```text
>A=[2,2]; B=[-1,-2];
>c1=circleWithCenter(A,distance(A,B));
>c2=circleWithCenter(B,distance(A,B));
>{P1,P2,f}=circleCircleIntersections(c1,c2);
>l=lineThrough(P1,P2);
>setPlotRange(5); plotCircle(c1); plotCircle(c2);
>plotPoint(A); plotPoint(B); plotSegment(A,B); plotLine(l):
```


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img005.jpeg)

Berikutnya hal yang sama dikerjakan dalam Maxima dengan koordinat umum:


```text
>A &= [a1,a2]; B &= [b1,b2];
>c1 &= circleWithCenter(A,distance(A,B));
>c2 &= circleWithCenter(B,distance(A,B));
>P &= circleCircleIntersections(c1,c2); P1 &= P[1]; P2 &= P[2];
>g &= getLineEquation(lineThrough(P1,P2),x,y);
>$solve(g,y)
>$solve(getLineEquation(middlePerpendicular(A,B),x,y),y)
>h &=getLineEquation(lineThrough(A,B),x,y); $solve(h,y)
```


```text
y = (−(2b1−2a1)x + b2² + b1² − a2² − a1²)/(2b2−2a2)   (kedua cara sama)
Garis AB: y = ((b2−a2)x − a1b2 + a2b1)/(b1−a1)
```

Persamaan yang diperoleh dari perpotongan dua lingkaran ternyata sama dengan persamaan garis sumbu yang dihitung dengan cara yang sama sekali berbeda. Hasil kali gradien garis g dan h adalah [−(b1−a1)/(b2−a2)] × [(b2−a2)/(b1−a1)] = −1, artinya kedua garis saling tegak lurus.

## Contoh 3: Rumus Heron

### Uraian materi

Rumus Heron menyatakan bahwa luas segitiga dengan panjang sisi a, b, dan c adalah L = √(s(s−a)(s−b) (s−c)) dengan s = (a+b+c)/2, atau dalam bentuk lain L = ¼√((a+b+c)(b+c−a)(a+c−b)(a+b−c)). Untuk membuktikannya, misalkan C(0,0), B(a,0), A(x,y), b = AC, c = AB. Luas segitiga ABC adalah L = ½·a·y. Nilai y diperoleh dari penyelesaian sistem x² + y² = b² dan (x−a)² + y² = c².

### Penyelesaian dengan EMT


```text
>setPlotRange(-1,10,-1,8); plotPoint([0,0],"C(0,0)");
plotPoint([5.5,0],"B(a,0)"); ...
```


```text
> plotPoint([7.5,6],"A(x,y)");
>plotSegment([0,0],[5.5,0],"a",25); plotSegment([5.5,0],[7.5,6],"c",15); ...
>plotSegment([0,0],[7.5,6],"b",25);
>plotSegment([7.5,6],[7.5,0],"t=y",25):
>&assume(a>0); sol &= solve([x^2+y^2=b^2,(x-a)^2+y^2=c^2],[x,y])
```


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img006.jpeg)

Ambil solusi y, lalu bentuk rumus Heron:


```text
>ysol &= y with sol[2][2]; $'y=sqrt(factor(ysol^2))
>function H(a,b,c) &= sqrt(factor((ysol*a/2)^2)); $'H(a,b,c)=H(a,b,c)
>$'Luas=H(2,5,6) // luas segitiga bersisi 2, 5, 6
>H(3,4,5) // luas segitiga siku-siku bersisi 3, 4, 5
```


```text
H(a,b,c) = √((−c+b+a)(c−b+a)(c+b−a)(c+b+a))/4
Luas = 3√39/4
6
```

Jelas bahwa segitiga siku-siku 3, 4, 5 adalah segitiga dengan luas maksimum untuk dua sisi 3 dan 4. Kurva luas segitiga dengan sisi 3, 4, x (1  x  7): ≤ ≤


```text
>aspect(1.5); plot2d(&H(3,4,x),1,7):
>$solve(diff(H(a,b,c)^2,c)=0,c)
```


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img007.jpeg)


```text
c = −√(b²+a²),  c = √(b²+a²),  c = 0
```

Sekarang dicari himpunan semua titik A dengan b + c = d (konstanta). Himpunan tersebut berupa elips:


```text
>s1 &= subst(d-c,b,sol[2]); $s1
>function fx(a,c,d) &= rhs(s1[1]); $fx(a,c,d), function fy(a,c,d) &=
rhs(s1[2]);
$fy(a,c,d)
>aspect(1); plot2d(&fx(3,x,5),&fy(3,x,5),xmin=1,xmax=4,square=1):
>$ratsimp((fx(a,c,d)-a/2)^2/u^2+fy(a,c,d)^2/v^2 with [u=d/2,v=sqrt(d^2-
a^2)/2])
```


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img008.jpeg)


```text
1   (persamaan elips (x−xm)²/u² + (y−ym)²/v² = 1 terpenuhi)
```

Tinggi, dan dengan demikian luas, segitiga maksimum ketika x = a/2. Jadi segitiga dengan a+b+c = d memiliki luas maksimum bila segitiga tersebut sama sisi. Hal ini diturunkan secara analitik:


```text
>eqns &= [diff(H(a,b,d-(a+b))^2,a)=0,diff(H(a,b,d-(a+b))^2,b)=0]; $eqns
>$solve(eqns,[a,b])
>&solve([diff(H(a,b,c)^2,a)=la,diff(H(a,b,c)^2,b)=la, ...
>   diff(H(a,b,c)^2,c)=la,a+b+c=d],[a,b,c,la])
```


```text
[a=d/3, b=d/3], [a=0, b=d/2], [a=d/2, b=0], [a=d/2, b=d/2]
Metode Lagrange: solusi bermakna a=b=c=d/3 (la = d³/108)
```

Solusi lain berkaitan dengan segitiga yang salah satu sisinya 0 (luas minimum), sedangkan a = b = c = d/3 memberi luas maksimum. Selanjutnya digambar situasi umum, jari-jari lingkaran luar, dan kaitannya dengan aturan sinus.


```text
>A &= at([x,y],sol[2]); $A
>B &= [0,0]; $B, C &= [a,0]; $C
>setPlotRange(0,5,-2,3); ...
>a=4; b=3; c=2; ...
>plotPoint(mxmeval("B"),"B"); plotPoint(mxmeval("C"),"C"); ...
>plotPoint(mxmeval("A"),"A"):
>plotSegment(mxmeval("A"),mxmeval("C")); ...
>plotSegment(mxmeval("B"),mxmeval("C")); ...
>plotSegment(mxmeval("B"),mxmeval("A")):
>h &= middlePerpendicular(A,B); g &= middlePerpendicular(B,C);
>U &= lineIntersection(h,g);  // pusat lingkaran luar
```


```text
>&assume(a>0,b>0,c>0); $distance(U,B) | radcan
>plotPoint(U()); ...
>plotCircle(circleWithCenter(mxmeval("U"),mxmeval("distance(U,C)"))):
>$c^2/sin(computeAngle(A,B,C))^2 | factor
```


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img009.jpeg)


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img010.jpeg)


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img011.jpeg)


```text
R = abc/√((c−b−a)(c−b+a)(c+b−a)(c+b+a))  (hingga faktor i karena asumsi
tanda)
∠
c²/sin²( ABC) = −4a²b²c²/((c−b−a)(c−b+a)(c+b−a)(c+b+a))
```

Dari geometri diperoleh rumus sederhana a/sin  = 2r untuk jari-jari lingkaran luar. Maxima hanya dapat α memfaktorkannya bila kedua ruas dikuadratkan, sehingga yang dibuktikan adalah c²/sin²( ABC) = 4r². ∠

### Penjelasan hasil

Rumus Heron berhasil diturunkan dari sistem dua persamaan lingkaran. Untuk sisi 3, 4, 5 luasnya tepat 6 (segitiga siku-siku), dan grafik H(3,4,x) mencapai puncak 6 di x = 5. Himpunan titik dengan b + c konstan membentuk elips berfokus di B dan C, sehingga luas maksimum (tinggi maksimum) terjadi di puncak elips, yaitu ketika b = c. Dengan memaksimumkan lagi terhadap a, didapat a = b = c = d/3.

## Contoh 4: Garis Euler dan Parabola

### Uraian materi

Garis Euler adalah garis yang ditentukan dari setiap segitiga yang bukan segitiga sama sisi. Garis ini merupakan garis pusat segitiga dan melalui beberapa titik penting, yaitu ortosentrum (titik tinggi), sirkumsentrum (pusat lingkaran luar), sentroid (titik berat), titik Exeter, dan pusat lingkaran sembilan titik. Sifat penting: sentroid M membagi HO dengan perbandingan MH = 2·MO.

### Penyelesaian dengan EMT

Titik sudut segitiga didefinisikan dengan ::=, agar terlihat pada ekspresi simbolik. Semua gambar objek geometri ditambahkan pada bidang gambar yang sedang aktif.


```text
>A::=[-1,-1]; B::=[2,0]; C::=[1,2];
>setPlotRange(3); plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C");
>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,A,""):
```


```text
>$areaTriangle(A,B,C)
>c &= lineThrough(A,B)
>$getLineEquation(c,x,y)
>$getHesseForm(c,x,y,C), $at(%,[x=C[1],y=C[2]])
```


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img012.jpeg)


```text
luas (bertanda) = −7/2, sehingga luas segitiga = 7/2 (nilai mutlak)
c = [−1, 3, −2];  persamaan: 3y − x = −2
```


```text
jarak C ke AB = 7/√10
```

Bentuk Hesse memerlukan titik di sisi positif garis; memasukkan titik itu ke bentuk Hesse menghasilkan jarak positif ke garis. Berikutnya lingkaran luar, ortosentrum, dan garis Euler:


```text
>LL &= circleThrough(A,B,C); $getCircleEquation(LL,x,y)
>O &= getCircleCenter(LL); $O
>plotCircle(LL()); plotPoint(O(),"O"):
>H &= lineIntersection(perpendicular(A,lineThrough(C,B)),...
>  perpendicular(B,lineThrough(A,C))); $H
>el &= lineThrough(H,O); $getLineEquation(el,x,y)
>plotPoint(H(),"H"); plotLine(el(),"Garis Euler"):
>M &= (A+B+C)/3; $getLineEquation(el,x,y) with [x=M[1],y=M[2]]
>plotPoint(M(),"M"): // titik berat
>$distance(M,H)/distance(M,O)|radcan
```


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img013.jpeg)


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img014.jpeg)


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img015.jpeg)


```text
(y−5/14)² + (x−3/14)² = 325/98
O = [3/14, 5/14]
H = [11/7, 2/7]
garis Euler: −19y/14 − x/14 = −1/2
M memenuhi persamaan: −1/2 = −1/2
MH/MO = 2
```

Sudut dan lingkaran dalam:


```text
>$computeAngle(A,C,B), degprint(%())
>Q &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A))|radcan; $Q
>r &= distance(Q,projectToLine(Q,lineThrough(A,B)))|ratsimp; $r
>LD &= circleWithCenter(Q,r); // Lingkaran dalam
>color(5); plotCircle(LD()):
```


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img016.jpeg)

∠ACB = arccos(4/(√5√13)) = 60°15'18.43''


```text
(pusat dan jari-jari lingkaran dalam berbentuk akar yang rumit)
```

### Parabola

Parabola adalah tempat kedudukan titik yang berjarak sama ke sebuah titik (fokus) dan sebuah garis (direktriks). Di sini dicari persamaan tempat kedudukan titik yang berjarak sama ke titik C dan ke garis AB.


```text
>p &= getHesseForm(lineThrough(A,B),x,y,C)-distance([x,y],C); $p='0
>plot2d(p,level=0,add=1,contourcolor=6):
>akar &= solve(getHesseForm(lineThrough(A,B),x,y,C)^2-distance([x,y],C)^2,y)
>plot2d(&rhs(akar[1]),add=1):
>function g(x) &= rhs(akar[1]); $'g(x)= g(x) // fungsi penentu kurva
>T &=[-1, g(-1)]; // ambil sebarang titik pada kurva
>dTC &= distance(T,C); $fullratsimp(dTC), $float(%) // jarak T ke C
>U &= projectToLine(T,lineThrough(A,B)); $U // proyeksi T pada garis AB
>dU2AB &= distance(T,U); $fullratsimp(dU2AB), $float(%) // jarak T ke AB
```


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img017.jpeg)


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img018.jpeg)


```text
(3y − x + 2)/√10 − √((2−y)² + (1−x)²) = 0
g(x) = −3x − √70·√(9−2x) + 26
jarak T ke C = 2.135605779339061
jarak T ke AB = 2.135605779339061
```

Solver Maxima hanya menemukan solusi jika persamaan dikuadratkan, sehingga muncul solusi palsu; solusi pertama adalah kurva yang dicari (parabola yang terotasi). Ternyata jarak T ke C sama dengan jarak T ke AB. Silakan pilih titik T yang lain dan ulangi perhitungannya.

### Penjelasan hasil

Perbandingan MH/MO = 2 membuktikan sifat garis Euler: sentroid terletak pada garis HO dan membagi ruas HO dengan perbandingan 2 : 1. Kecocokan jarak T ke C dan T ke AB memperlihatkan bahwa kurva yang diperoleh benar-benar memenuhi definisi parabola.

## Contoh 5: Trigonometri Rasional

### Uraian materi

Contoh ini terinspirasi dari ceramah N. J. Wildberger. Dalam bukunya Divine Proportions, Wildberger mengusulkan mengganti pengertian klasik jarak dan sudut dengan quadrance dan spread. Dengan keduanya, banyak persoalan dapat diselesaikan tanpa fungsi trigonometri dan tetap "rasional". Quadrance dua titik adalah kuadrat jaraknya, sehingga teorema Pythagoras menjadi a + b = c. Spread mengukur bukaan antara dua garis: bernilai 0 jika sejajar dan 1 jika tegak lurus; spread adalah kuadrat sinus sudutnya, s = sin² . Hukum kosinus menjadi hukum silang (cross law): (c + b − a)² = 4bc(1 − sa). Aturan sinus α menjadi hukum spread: a/sa = b/sb = c/sc. Tiga spread segitiga memenuhi aturan triple spread: (s1+s2+s3)² = 2(s1²+s2²+s3²) + 4 s1 s2 s3.

### Penyelesaian dengan EMT


```text
>load geometry;
>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...
>setPlotRange(-1,5,-1,5); ...
>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...
>plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...
>insimg(30);
>wa := arcsin(3/5); degprint(wa)
```


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img019.jpeg)


```text
36°52'11.63''
```

Cara biasa menghitung sudut ialah dengan invers sinus, yang hanya dapat dicetak secara hampiran. Trigonometri rasional menghindarinya:


```text
>a &= 3^2; b &= 4^2; c &= 5^2; &a+b=c
>sa &= a/c; $sa
>fracprint(sin(wa)^2)
>$crosslaw(aa,bb,cc,saa)
>$crosslaw(a,b,c,sa)
>$crosslaw(a,b,c,x), $solve(%,x)
>$solve(crosslaw(aa,bb,cc,x),x)
>$spread(a,b,c)
```


```text
25 = 25
sa = 9/25
9/25
(cc+bb−aa)² = 4·bb·cc·(1−saa)
1024 = 1024
x = 9/25
rumus umum spread dari tiga quadrance
```

Sebagai contoh, segitiga bersisi a, a, 4a/7 memiliki spread rasional:


```text
>$spread(a,a,4*a/7)
>degprint(arcsin(sqrt(6/7)))
```


```text
6/7
67°47'32.44''
```

### Contoh lanjutan


```text
>A&:=[1,2]; B&:=[4,3]; C&:=[0,4]; ...
>setPlotRange(-1,5,1,7); ...
>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...
>plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...
>insimg;
>$distance(A,B)
>c &= quad(A,B); $c, b &= quad(A,C); $b, a &= quad(B,C); $a,
>wb &= computeAngle(A,B,C); $wb, $(wb/pi*180)()
>$crosslaw(a,b,c,x), $solve(%,x)
>sb &= spread(b,a,c); $sb
>$sin(computeAngle(A,B,C))^2
>ha &= c*sb; $ha
>$sqrt(ha)
>$sqrt(ha)*sqrt(a)/2
>$areaTriangle(B,A,C)
```


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img020.jpeg)


```text
AB = √10; quadrance c = 10, b = 5, a = 17 (c+b ≠ a, segitiga tidak siku-
siku)
wb = arccos(11/(√10√17)) = 32.4711922908°
hukum silang pada (b+c−a)² = 4bc(1−x) memberi x = 49/50; spread di B
(spread(b,a,c)) = 49/170
ha = c·sb = 49/17;  √ha = 7/√17
luas = 7/2 (sama dengan areaTriangle)
```

Contoh ini menunjukkan bahwa spread di B adalah 49/170 dan Maxima memperoleh hasil yang sama dengan trigonometri biasa bila dipaksa menyelesaikan sin(arccos(...)). Tinggi ha kemudian didapat dari definisi sb = ha/c, dan luas segitiga 7/2 sama dengan hasil rumus determinan.

### Rumus Heron, aturan triple spread, garis bagi sudut, dan sudut keliling


```text
>&remvalue(a,b,c,sb,ha);
>$spread(b^2,c^2,a^2), $factor(%*c^2*a^2/4)
>&remvalue(sa,sb,sc); $triplespread(sa,sb,sc)
```


```text
>$solve(triplespread(x,x,x),x)
>$triplespread(x,y,1), $solve(%,x)
>$solve(triplespread(a,a,x),x), function doublespread(a) &=
factor(rhs(%[1]))
```


```text
(−c+b+a)(c−b+a)(c+b−a)(c+b+a)/16  (kuadrat luas: Rumus Heron)
(sc+sb+sa)² = 2(sc²+sb²+sa²) + 4·sa·sb·sc
x = 3/4 atau x = 0   (spread sudut 60° adalah 3/4)
x = 1 − y             (dua sudut yang berjumlah 90°)
doublespread(a) = −4(a−1)a  (spread sudut rangkap)
```

Aturan triple spread berlaku untuk tiga sudut yang berjumlah 180°, dan juga bila + = atau + + =0, α β γ α β γ karena spread  sama dengan spread − dan sama dengan spread −. α π α α

Panjang garis bagi sudut di A pada segitiga siku-siku 3, 4, 5 (dengan quadrance a=9, b=16):


```text
>&remvalue(a,b,c);
>$triplespread(x,x,a/(a+b)), $solve(%,x), sa2 &= rhs(%[1]); $sa2
>$sa2 with [a=3^2,b=4^2]
>wa2 := arcsin(sqrt(1/10)); degprint(wa2)
>P := [0,tan(wa2)*4]
>plotPoint(P,"P"); plotSegment(A,P):
>computeAngle(C,A,P), computeAngle(P,A,B)
>&factor(ratsimp(b/(1-sa2))); bisa &= %; $bisa
>sqrt(mxmeval("at(bisa,[a=3^2,b=4^2])")), distance(A,P)
>py&=factor(ratsimp(sa2*bisa)); $py
>sqrt(mxmeval("at(py,[a=3^2,b=4^2])"))
```


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img021.jpeg)


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img022.jpeg)


```text
sa2 = (−√b√(b+a) + b + a)/(2b+2a); untuk a=9, b=16: 1/10
wa2 = 18°26'5.82''
P = [0, 1.33333]
kedua sudut = 0.321750554397 rad (sama besar)
bisa = 2b(b+a)/(√b√(b+a)+b+a)
panjang AP = 4.21637021356 (sama dengan distance(A,P))
tinggi P = 1.33333333333
```

Persamaan triple spread mempunyai dua solusi; solusi lainnya berkaitan dengan sudut 180° − wa. Maka harus dipilih solusi yang sesuai.

Sudut keliling (chord angle). Titik A, B, C pada lingkaran satuan:


```text
>setPlotRange(1.2); ...
>color(1); plotCircle(circleWithCenter([0,0],1)); ...
>A:=[cos(1),sin(1)]; B:=[cos(2),sin(2)]; C:=[cos(6),sin(6)]; ...
>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...
>color(3); plotSegment(A,B,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a");
...
>color(1); O:=[0,0]; plotPoint(O,"0"); ...
>plotSegment(A,O); plotSegment(B,O); plotSegment(C,O,"r"); ...
>insimg;
>&remvalue(a,b,c,r);
>rabc &=
rhs(solve(triplespread(spread(b,r,r),spread(a,r,r),spread(c,r,r)),r)[4]);
$rabc
>function periradius(a,b,c) &= rabc;
>a:=quadrance(B,C); b:=quadrance(A,C); c:=quadrance(A,B);
>periradius(a,b,c)
>$spread(b,a,c)*rabc | ratsimp
>$doublespread(b/(4*r))-spread(b,r,r) | ratsimp
```


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img023.jpeg)


```text
rabc = −abc/(c² − 2bc + a(−2c−2b) + b² + a²)
periradius = 1
spread(b,a,c)·rabc = b/4
0
```

Hasilnya menunjukkan kuadrat jari-jari lingkaran luar sama dengan 1 (jari-jari lingkaran satuan), dan spread sudut keliling hanya bergantung pada tali busur b: yaitu b/(4r). Doublespread dari spread sudut keliling sama dengan spread sudut pusat, sehingga sudut pusat adalah dua kali sudut keliling (teorema sudut keliling).

## Contoh 6: Jarak Minimal pada Bidang

### Uraian materi

Fungsi yang memetakan titik M ke jarak AM (A tetap) memiliki garis kontur berupa lingkaran berpusat di A dan grafik berupa kerucut. Fungsi MA + MB memiliki garis kontur berupa elips dengan fokus A dan B; nilai minimumnya AB konstan pada ruas [AB]. Untuk tiga titik, MA + MB + MC mencapai minimum di satu titik: bila salah satu sudut segitiga ABC lebih dari 120° minimum tercapai di titik sudut itu; bila semua sudut kurang dari 120°, minimum tercapai di titik Fermat F di dalam segitiga, yaitu satu- satunya titik yang melihat ketiga sisi dengan sudut sama, yaitu 120°. Titik ini ditemukan Torricelli sebelum Fermat.

### Penyelesaian dengan EMT


```text
>&remvalue();
>A=[-1,-1];
```


```text
>function d1(x,y):=sqrt((x-A[1])^2+(y-A[2])^2)
>fcontour("d1",xmin=-2,xmax=0,ymin=-2,ymax=0,hue=1, ...
>title="Jika tampak elips, atur jendela menjadi persegi"):
>plot3d("d1",xmin=-2,xmax=0,ymin=-2,ymax=0):
>B=[1,-1];
>function d2(x,y):=d1(x,y)+sqrt((x-B[1])^2+(y-B[2])^2)
>fcontour("d2",xmin=-2,xmax=2,ymin=-3,ymax=1,hue=1):
>plot3d("d2",xmin=-2,xmax=2,ymin=-3,ymax=1):
>plot2d("abs(x+1)+abs(x-1)",xmin=-3,xmax=3):
```


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img024.jpeg)


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img025.jpeg)


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img026.jpeg)


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img027.jpeg)


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img028.jpeg)

Dua titik: tingkat kontur d2 berupa elips; pada garis AB fungsinya |x+1| + |x−1| yang bernilai konstan 2 pada [−1,1]. Tiga titik, sudut lebih dari 120° di A:


```text
>C=[-4,1];
>function d3(x,y):=d2(x,y)+sqrt((x-C[1])^2+(y-C[2])^2)
>plot3d("d3",xmin=-5,xmax=3,ymin=-4,ymax=4);
>fcontour("d3",xmin=-4,xmax=1,ymin=-2,ymax=2,hue=1,title="Minimum di A");
>P=(A_B_C_A)'; plot2d(P[1],P[2],add=1,color=12);
```


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img029.jpeg)


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img030.jpeg)

Semua sudut kurang dari 120° (titik Fermat):


```text
>C=[-0.5,1];
>plot3d("d3",xmin=-2,xmax=2,ymin=-2,ymax=2):
>fcontour("d3",xmin=-2,xmax=2,ymin=-2,ymax=2,hue=1,title="Titik Fermat");
>P=(A_B_C_A)'; plot2d(P[1],P[2],add=1,color=12);
```


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img031.jpeg)


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img032.jpeg)

Empat titik: misalkan Anda operator TV kabel yang ingin menempatkan antena sehingga empat desa terlayani dengan kabel sependek mungkin.


```text
>D=[1,1];
>function d4(x,y):=d3(x,y)+sqrt((x-D[1])^2+(y-D[2])^2)
>plot3d("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5):
>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);
>P=(A_B_C_D)'; plot2d(P[1],P[2],points=1,add=1,color=12);
>function f(x):=d4(x[1],x[2])
>neldermin("f",[0.2,0.2])
```


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img033.jpeg)


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img034.jpeg)


```text
[0.142858,  0.142857]
```

Minimum tidak tercapai di titik sudut A, B, C, maupun D, dan koordinat titik optimum tampak rasional (≈ 1/7, 1/7). Bila ABCD persegi (C diganti [−1,1]), titik optimum diharapkan di pusat persegi, yang tampak pada kontur simetris.


```text
>C=[-1,1];
```


```text
>plot3d("d4",xmin=-1,xmax=1,ymin=-1,ymax=1):
>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);
>P=(A_B_C_D)'; plot2d(P[1],P[2],add=1,color=12,points=1);
```


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img035.jpeg)


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img036.jpeg)

### Penjelasan hasil

Grafik 3D d1 berbentuk kerucut dengan minimum 0 di A; grafik d2 berbentuk "lembah" yang dasarnya datar di sepanjang ruas AB; d3 bernilai minimum di titik Fermat; dan d4 minimum di titik dalam, yang dihitung numerik dengan metode Nelder–Mead (neldermin).

## Contoh 7: Bola Dandelin dengan POV-Ray

### Uraian materi

Bola Dandelin adalah dua bola yang menyinggung kerucut dan bidang yang memotong kerucut tersebut; titik singgung bola-bola dengan bidang adalah fokus elips irisan. Demonstrasi ini memerlukan POV-Ray terpasang dan pvengine.exe berada di jalur program. Pertama dihitung jari-jari bola: dibutuhkan dua lingkaran yang menyinggung dua garis pembentuk kerucut dan satu garis yang membentuk bidang pemotong.

### Penyelesaian dengan EMT


```text
>load geometry;
>g1 &= lineThrough([0,0],[1,a])
>g2 &= lineThrough([0,0],[-1,a])
>g &= lineThrough([-1,0],[1,1])
>setPlotRange(-1,1,0,2);
>color(black); plotLine(g(),"")
>a:=2; color(blue); plotLine(g1(),""), plotLine(g2(),""):
>P &= [0,u]
>d1 &= distance(P,projectToLine(P,g1)); $d1
>d &= distance(P,projectToLine(P,g)); $d
>sol &= solve(d1^2=d^2,u); $sol
>u := sol()
>dd := d()
>color(red);
>plotCircle(circleWithCenter([0,u[1]],dd[1]),"");
>plotCircle(circleWithCenter([0,u[2]],dd[2]),"");
```


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img037.jpeg)


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img038.jpeg)


```text
g1 = [−a, 1, 0];  g2 = [−a, −1, 0];  g = [−1, 2, 1]
u = [0.333333, 1]
dd = [0.149071, 0.447214]
```

Titik P = [0,u] pada sumbu y adalah pusat lingkaran yang menyinggung g1 dan g jika jarak ke keduanya sama. Persamaan d1² = d² memberi dua solusi u, yaitu dua pusat lingkaran, dengan jari-jari 0,149 dan 0,447.

Selanjutnya digambar dengan POV-Ray (hanya jika POV-Ray terpasang):


```text
>load povray;
>defaultpovray="C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe"
>povstart(zoom=11,center=[0,0,0.5],height=10°,angle=140°);
>writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));
>writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));
>writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));
>gp=g();
>pc=povcone([0,0,0],0,[0,0,a],1,"");
>vp=[gp[1],0,gp[2]]; dp=gp[3];
>writeln(povplane(vp,dp,povlook(blue,0.5),pc));
```


```text
>function turnz(v) := return [-v[2],v[1],v[3]]
>P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);
>writeln(povpoint(P1,povlook(yellow)));
>P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);
>writeln(povpoint(P2,povlook(yellow)));
>P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];
>writeln(povpoint(P3,povlook(yellow)));
>P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];
>writeln(povpoint(P4,povlook(yellow)));
>t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)*(P2-P1);
>writeln(povpoint(P5,povlook(yellow)));
>writeln(povsegment(P1,P2,povlook(yellow)));
>writeln(povsegment(P5,P3,povlook(yellow)));
>writeln(povsegment(P5,P4,povlook(yellow)));
>povend();
```


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img039.jpeg)

Penjelasan: P1 dan P2 adalah titik singgung bola dengan kerucut, P3 dan P4 titik singgung bola dengan bidang (fokus elips), dan P5 titik potong P1P2 dengan bidang. Ruas P5P3 dan P5P4 digambar untuk memperlihatkan sifat elips. Untuk anaglif (kacamata merah/cyan), seluruh perintah dimasukkan dalam fungsi

scene()

lalu

dipanggil

dengan povanaglyph("scene",zoom=11,center=[0,0,0.5],height=10°,angle=140°).


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img040.jpeg)

## Contoh 8: Geometri Bumi

### Uraian materi

Perhitungan pada bola dan elipsoid bumi dilakukan dengan fungsi dalam berkas spherical.e. Posisi geografis dinyatakan sebagai vektor dua koordinat dalam radian (lintang utara, bujur timur; nilai negatif untuk selatan dan barat). Lintasan terpendek antara dua titik pada bola adalah busur lingkaran besar, yang umumnya tidak memiliki arah (heading) tetap.

### Penyelesaian dengan EMT


```text
>load "spherical.e";
>FMIPA=[rad(-7,-46.467),rad(110,23.05)]
>sposprint(FMIPA) // posisi lintang dan bujur FMIPA UNY
>Solo=[rad(-7,-34.333),rad(110,49.683)]; Semarang=[rad(-6,-
59.05),rad(110,24.533)];
>sposprint(Solo), sposprint(Semarang),
>br=svector(FMIPA,Solo); degprint(br[1]), br[2]*rearth(7°)->km // perkiraan
jarak
FMIPA-Solo
>esdist(FMIPA,Semarang)->" km" // perkiraan jarak FMIPA-Semarang
>sdegprint(esdir(FMIPA,Solo))
>asum=sangle(Solo,FMIPA,Semarang)+sangle(FMIPA,Solo,Semarang)
+sangle(FMIPA,Semara
ng,Solo); degprint(asum)
>(asum-pi)*rearth(48°)^2->" km^2" // perkiraan luas segitiga FMIPA-Solo-
Semarang
>esarea(Solo,FMIPA,Semarang)->" km^2"
```


```text
[-0.13569,  1.92657]
S 7°46.467' E 110°23.050'
S 7°34.333' E 110°49.683'
S 6°59.050' E 110°24.533'
65°20'26.60''  jarak FMIPA-Solo ≈ 53.8945 km
jarak FMIPA-Semarang ≈ 88.0114 km
arah FMIPA-Solo ≈ 65.34°
jumlah sudut = 180°0'10.77''
luas ≈ 2123.67 km² (esarea: 2123.64 km²)
```

Jumlah sudut segitiga pada bola melebihi 180° (excess sferis), dan luasnya = (jumlah sudut − )·R². Untuk π segitiga kecil rumus ini kurang akurat karena kesalahan pengurangan, sehingga esarea() dipakai (memakai lintang rata-rata dan menangani galat pembulatan).

Menambahkan vektor ke posisi (svector menghasilkan [arah, jarak] dalam radian; saddvector menambahkannya):


```text
>v=svector(FMIPA,Solo); sposprint(saddvector(FMIPA,v)), sposprint(Solo),
>sposprint(esadd(FMIPA,esdir(FMIPA,Solo),esdist(FMIPA,Solo))),
sposprint(Solo),
```


```text
S 7°34.333' E 110°49.683'  (sama dengan Solo, dua cara)
```

Contoh yang lebih besar: Tugu Jogja dan Monas Jakarta (koordinat dari Google Earth).


```text
>Tugu=[-7.7833°,110.3661°]; Monas=[-6.175°,106.811944°];
>sposprint(Tugu), sposprint(Monas)
>esdist(Tugu,Monas)->" km" // perkiraan jarak Tugu Jogja - Monas Jakarta
>degprint(esdir(Tugu,Monas))
>sposprint(esadd(Tugu,esdir(Tugu,Monas),esdist(Tugu,Monas)))
>dist=esdist(Tugu,Monas); hd=esdir(Tugu,Monas);
>p=Tugu; loop 1 to 10; p=esadd(p,hd,dist/10); end;
>sposprint(p), skmprint(esdist(p,Monas))
```


```text
S 7°46.998' E 110°21.966'
S 6°10.500' E 106°48.717'
431.565659488 km   (Google Earth: 429.66 km)
294°17'2.85''
hasil p setelah 10 langkah dengan arah tetap: S 6°11.250' E 106°48.372',
selisih
1.529 km dari Monas
```

Arah pelayaran yang tetap tidak menghasilkan lintasan terpendek: bila terbang ke arah timur laut dari titik mana pun, lintasan akan melingkar menuju kutub utara. Lingkaran besar tidak mengikuti arah tetap. Berikut contoh dua titik pada lintang sama, P1=[30°,10°] dan P2=[30°,50°], dengan penyesuaian arah tiap 1/10 jarak:


```text
>P1=[30°,10°]; P2=[30°,50°];
>sdegprint(esdir(P1,P2))
>p=P1; dist=esdist(P1,P2); ...
>  loop 1 to 10; dir=esdir(p,P2); sdegprint(dir), p=esadd(p,dir,dist/10);
end;
>skmprint(esdist(p,P2))
```


```text
>p=Tugu; dist=esdist(Tugu,Monas); ...
>  loop 1 to 100; p=esadd(p,esdir(p,Monas),dist/100); end;
>skmprint(esdist(p,Monas))
```


```text
79.69° (arah awal), lalu berubah 81.67°, 83.71°, ..., 98.33°
sisa jarak setelah 10 langkah: 0.203 km
setelah 100 langkah Tugu→Monas: 0.000 km
```

Untuk keperluan navigasi, barisan posisi GPS sepanjang lingkaran besar diperoleh dengan fungsi navigate:


```text
>load spherical; v=navigate(Tugu,Monas,10); ...
>  loop 1 to rows(v); sposprint(v[#]), end;
>function testplot ...
$useglobal;
$plotearth;
$plotpos(Tugu,"Tugu Jogja"); plotpos(Monas,"Tugu Monas");
$plotposline(v);
$endfunction
>plot3d("testplot",angle=25, height=6,>own,>user,zoom=4):
```


```text
>plot3d("testplot",angle=25,height=6,distance=5,own=1,anaglyph=1,zoom=4):
```


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img041.jpeg)


![gambar](../Images/TugasAplikom11-12Raisya25030630111/img042.jpeg)


```text
S 7°46.998' E 110°21.966'  →  S 7°37.422' E 110°0.573'  →  ...  →  S
6°10.500' E
106°48.717'  (11 titik)
```

### Penjelasan hasil

Jarak Tugu–Monas hasil EMT (431,57 km) sangat dekat dengan hasil Google Earth (429,66 km); selisih sekitar 1,9 km ( 0,4%). Penyesuaian arah tiap 1/100 jarak membuat galat posisi akhir menjadi sekitar 0 ≈ km, sedangkan memakai arah awal yang tetap menimbulkan galat 1,5 km.

## Latihan

Soal 1. Gambar segi-n beraturan jika diketahui pusat O, n, dan jari-jari lingkaran luar r. Titik-titik sudutnya adalah (r·cos( 0 + 2 k/n), r·sin( 0 + 2 k/n)), k = 0,…,n−1, dengan sudut pusat tiap sisi φ π φ π 360°/n. Untuk n ganjil pilih 0 = 90° (satu titik sudut di atas); untuk n genap pilih 0 = 0° (dua titik di φ φ kanan dan kiri segaris dengan pusat).


```text
>function segin(n,r) ...
$  if mod(n,2)==1 then phi0=pi/2; else phi0=0; endif;
$  t=phi0+linspace(0,2*pi,n+1);
$  plot2d(r*cos(t),r*sin(t),r=1.3*r,square=1,color=3);
$  loop 1 to n; plotPoint([r*cos(t[#]),r*sin(t[#])],""); end;
$  plotCircle(circleWithCenter([0,0],r),"");
$endfunction
>segin(3,2):
>segin(4,2):
>segin(5,2):
>segin(6,2):
```


```text
>segin(7,2):
```

Pengecekan: panjang sisi segi-n beraturan = 2r·sin( /n); misalnya segienam beraturan dengan r = 2 berisi π sisi sepanjang 2. Hal ini dapat dicek dengan distance antara dua titik sudut berurutan.

Soal 2. Parabola melalui tiga titik, misalnya (−1,2), (1,0), (3,6). Substitusi ke y = ax² + bx + c menghasilkan sistem a − b + c = 2, a + b + c = 0, 9a + 3b + c = 6.


```text
>M=[1,-1,1; 1,1,1; 9,3,1]; w=[2;0;6];
>abc=M\w   // menyelesaikan SPL
>a=abc[1]; b=abc[2]; c=abc[3];
>setPlotRange(-2,4,-1,7);
>plot2d("a*x^2+b*x+c",-2,4);
>plotPoint([-1,2],"P1"); plotPoint([1,0],"P2"); plotPoint([3,6],"P3"):
```


```text
a = 1, b = -1, c = 0  →  y = x² − x
```

Pengecekan: x = −1 → 1 + 1 = 2; x = 1 → 0; x = 3 → 9 − 3 = 6. Ketiga titik terpenuhi. Parabola membuka ke atas dengan titik puncak (1/2, −1/4).

Soal 3. Segi-4 garis singgung. Syarat: jumlah panjang sisi-sisi yang berhadapan sama, AB + CD = BC + DA (teorema Pitot), atau keempat garis bagi sudutnya bertemu di satu titik. Contoh belah ketupat A(0,0), B(4,−3), C(8,0), D(4,3): semua sisi 5, sehingga 5+5 = 5+5. Pusat lingkaran dalam (4,0), jari-jari = jarak ke garis AB: 3x + 4y = 0 → |3·4|/5 = 2,4.


```text
>A=[0,0]; B=[4,-3]; C=[8,0]; D=[4,3];
>setPlotRange(-1,9,-4,4);
>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); plotPoint(D,"D");
>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,D,"");
plotSegment(D,A,"");
>distance(A,B)+distance(C,D), distance(B,C)+distance(D,A)  // syarat Pitot
>I=lineIntersection(angleBisector(D,A,B),angleBisector(A,B,C)); // pusat
lingkaran dalam
>m=angleBisector(B,C,D); m[1]*I[1]+m[2]*I[2]-m[3]  // harus ≈ 0
```


```text
>r=distance(I,projectToLine(I,lineThrough(A,B)));
>plotCircle(circleWithCenter(I,r),"Lingkaran dalam"):
```


```text
10  10
≈ 0
I = [4, 0], r = 2.4
```

Sebagai pembanding, segi-4 A(0,0), B(6,0), C(6,4), D(0,2) memiliki AB + CD = 6 + 6,3246 = 12,3246 sedangkan BC + DA = 4 + 2 = 6, tidak sama, sehingga bukan segi-4 garis singgung. Pembuktian: bila lingkaran dalam menyinggung sisi di titik-titik yang membagi tiap sisi menjadi dua ruas garis singgung dari satu titik sudut (panjangnya x, y, z, w untuk A, B, C, D), maka AB + CD = (x+y) + (z+w) = (y+z) + (w+x) = BC + DA.

Soal 4. Elips dengan fokus P dan Q: tempat kedudukan titik X dengan |XP| + |XQ| = 2a konstan. Misal P = (−2,0), Q = (2,0), 2a = 6 → a = 3, c = 2, b = √(a²−c²) = √5.


```text
>P=[-2,0]; Q=[2,0]; setPlotRange(-4,4,-3,3); aspect(1);
>plot2d("3*cos(t)","sqrt(5)*sin(t)",xmin=0,xmax=2pi,square=1);
>plotPoint(P,"P"); plotPoint(Q,"Q");
```


```text
>X=[3*cos(1),sqrt(5)*sin(1)]; plotPoint(X,"X");
>distance(X,P)+distance(X,Q)
```


```text
6   (konstan, sama dengan 2a)
```

Persamaan elips: x²/9 + y²/5 = 1.

Soal 5. Hiperbola dengan fokus P dan Q: tempat kedudukan titik dengan selisih jarak ke P dan Q konstan (| XP| − |XQ| = 2a). (Catatan: pada soal tertulis "ellips", yang dimaksud hiperbola.) Misal P = (−3,0), Q = (3,0), 2a = 4 → a = 2, c = 3, b = √(c²−a²) = √5. Persamaan: x²/4 − y²/5 = 1.


```text
>P=[-3,0]; Q=[3,0]; setPlotRange(-8,8,-6,6); aspect(1);
>plot2d("2*cosh(t)","sqrt(5)*sinh(t)",xmin=-2,xmax=2,square=1); // cabang
kanan
>plot2d("-2*cosh(t)","sqrt(5)*sinh(t)",xmin=-2,xmax=2,>add); // cabang kiri
>plotPoint(P,"P"); plotPoint(Q,"Q");
>X=[2*cosh(1),sqrt(5)*sinh(1)]; plotPoint(X,"X");
>abs(distance(X,P)-distance(X,Q))
```


```text
4   (konstan, sama dengan 2a)
```

## Topik Tambahan (Daftar Tugas No. 1–11)

Beberapa subtopik yang disebutkan dalam tugas tetapi belum tercakup contoh di notebook dilengkapi di sini.

### Titik tengah, garis berat, dan keliling segitiga

Untuk segitiga A(1,0), B(0,1), C(2,2): titik tengah BC adalah (1 ; 1,5); garis berat dari A adalah garis melalui A dan titik tengah BC; titik berat adalah (A+B+C)/3 = (1,1). Keliling = √5 + √5 + √2 = 5,886.


```text
>A=[1,0]; B=[0,1]; C=[2,2];
>MA=(B+C)/2; MB=(A+C)/2; MC=(A+B)/2;  // titik tengah sisi
>gA=lineThrough(A,MA); gB=lineThrough(B,MB); // garis berat
>G=lineIntersection(gA,gB)    // titik berat
>keliling=distance(A,B)+distance(B,C)+distance(C,A)
>setPlotRange(-0.5,2.5,-0.5,2.5);
```


```text
>plotPoint(MA,"MA"); plotPoint(MB,"MB"); plotLine(gA); plotLine(gB);
plotPoint(G,"G"):
```


```text
G = [1, 1]
```


```text
keliling = 5.8860
```

### Parabola dari fokus dan direktriks

Parabola dengan fokus F(0,1) dan direktriks y = −1: titik (x,y) berjarak sama ke F dan ke garis: √(x² + (y−1)²) = |y+1| → x² = 4y, yaitu y = x²/4.


```text
>F=[0,1]; g=lineWithDirection([0,-1],[1,0]);  // garis y=-1
>setPlotRange(-4,4,-2,5);
>plot2d("x^2/4",-4,4); plotPoint(F,"F"); plotLine(g,"direktriks");
>X=[2,1]; distance(X,F), 1-(-1)  // jarak X ke fokus dan ke direktriks
```


```text
2
2
```

Titik X = (2,1) memang terletak pada parabola karena 2²/4 = 1, jarak ke fokus F(0,1) adalah √(4+0) = 2 dan jarak ke direktriks y = −1 adalah 2; keduanya sama.

### Luas dan keliling lingkaran


```text
>r=3; luas=pi*r^2, keliling=2*pi*r
```


```text
luas = 28.2743
keliling = 18.8496
```
