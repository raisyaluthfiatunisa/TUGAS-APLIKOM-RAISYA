# Masalah Menggambar Kurva dan Plot 3D dengan EMT

## Contoh Penyelesaian Masalah Menggambar Kurva/Plot 3D

Bagian ini mengikuti pola contoh soal pada tugas (paraboloid, torus, implisit, heliks, benda putar), tetapi setiap soal diberi variasi dan ditambah beberapa grafik pembanding agar lebih mudah dipahami. Jalankan setiap blok perintah di EMT; gambar akan muncul di bawah perintah masing- masing.

### Soal 1: Kalkulus - Permukaan Fungsi Dua Variabel (Paraboloid) dengan Beberapa Tampilan

Soal/masalah:

Gambarlah f(x, y) = x² + y² pada x, y ∈ [−2, 2] dengan skema spektral dan garis kontur.

Bandingkan dengan g(x, y) = x² + y²/4 (elips) dan h(x, y) = −(x² + y²) + 4 (paraboloid terbuka ke bawah).

Grafik pertama memakai >spectral dan >contour dengan n=100 agar mulus. Grafik kedua dan ketiga memperlihatkan pengaruh koefisien dan tanda: pada g, kontur berupa elips (sumbu-y lebih panjang), dan pada h, permukaan terbuka ke bawah dengan puncak di (0,0,4). Keempat tampilan digabung dalam satu jendela memakai figure(2,2).


```text
>reset;
>plot3d("x^2+y^2",r=2,n=100,>spectral,>contour,title="Paraboloid z = x^2 + y^2"):
>figure(2,2); ...
>figure(1); plot3d("x^2+y^2",r=2,>spectral,>contour,<frame,zoom=4); ...
>figure(2); plot3d("x^2+y^2/4",r=2,>spectral,>contour,<frame,zoom=4); ...
>figure(3); plot3d("-(x^2+y^2)+4",r=2,>spectral,>contour,<frame,zoom=4); ...
>figure(4); plot3d("x^2+y^2",r=2,>hue,>cp,cpcolor=spectral,<frame,zoom=4); ...
>figure(0):
```


![gambar](../Images/TugasAplikom7-8Raisya25030630111/img000.png)

Gambar 1. Pratinjau grafik 3D untuk Soal 1

Penjelasan hasil: Grafik tunggal memperlihatkan paraboloid dengan titik terendah (0,0,0) dan z maksimum 8 di sudut (±2,±2). Pada jendela 2x2, grafik (1) adalah paraboloid biasa, (2) lebih

landai pada arah-y karena koefisien 1/4, (3) terbuka ke bawah dengan puncak z = 4, dan (4) memakai bidang kontur spektral di bawah permukaan.

### Soal 2: Geometri - Torus Parametrik (Wireframe, Berarsir, dan Penampang)

Soal/masalah:

x = (3 + cos u) cos v, y = (3 + cos u) sin v, z = sin u, u, v ∈ [0, 2π]

Gambarlah torus sebagai kawat, sebagai permukaan berarsir, dan sebagai torus terpotong (0 ≤ v ≤ 3π/2).

Torus dengan jari-jari besar R=3 dan jari-jari tabung r=1 dibangun dari dua parameter: u (mengelilingi tabung) dan v (mengelilingi sumbu-z). Dengan membatasi v hanya sampai 3π/2, bagian dalam torus terlihat seperti donat yang digigit.


```text
>reset;
>u=linspace(0,2pi,60); v=linspace(0,2pi,60)';
>X=(3+cos(u))*cos(v); Y=(3+cos(u))*sin(v); Z=sin(u)+0*v;
>plot3d(X,Y,Z,>wire,>hue,color=blue,scale=1.5,title="Torus kawat"):
>plot3d(X,Y,Z,>hue,>spectral,scale=1.5,height=40°,title="Torus berarsir spektral"):
>v2=linspace(0,3pi/2,60)';
>X2=(3+cos(u))*cos(v2); Y2=(3+cos(u))*sin(v2); Z2=sin(u)+0*v2;
>plot3d(X2,Y2,Z2,>hue,color=orange,scale=1.5,angle=-40°,height=45°,title="Torus terpotong"):
```


![gambar](../Images/TugasAplikom7-8Raisya25030630111/img001.png)

Gambar 2. Pratinjau grafik 3D untuk Soal 2

Penjelasan hasil: Gambar pertama menampilkan jaring kawat torus. Gambar kedua memakai arsiran spektral sehingga perubahan ketinggian z (dari -1 sampai 1) terlihat dari perubahan warna. Gambar ketiga memperlihatkan potongan torus sehingga penampang lingkaran berjari-jari 1 tampak jelas di kedua ujungnya.

### Soal 3: Aljabar - Permukaan Kuadrik Implisit (Elipsoid, Hiperboloid, dan Kerucut)

Soal/masalah:

Elipsoid: x² + y² + 4z² − 1 = 0

Hiperboloid satu lembar: x² + y² − z² − 1 = 0

Kerucut: x² + y² − z² = 0

Permukaan kuadrik dapat digambar secara implisit sebagai himpunan nol f(x,y,z)=0. Opsi implicit=7 (1+2+4) menggambar irisan sejajar ketiga bidang koordinat sekaligus. Ketiga permukaan dibandingkan dalam satu jendela.


```text
>reset;
>plot3d("x^2+y^2+4*z^2-1",r=1.5,implicit=7,zoom=3,title="Elipsoid implisit"):
>figure(1,3); ...
>figure(1); plot3d("x^2+y^2+4*z^2-1",r=1.5,implicit=3,<frame,zoom=4); ...
>figure(2); plot3d("x^2+y^2-z^2-1",r=2,implicit=3,<frame,zoom=4); ...
>figure(3); plot3d("x^2+y^2-z^2",r=2,implicit=3,<frame,zoom=4); ...
>figure(0):
```


![gambar](../Images/TugasAplikom7-8Raisya25030630111/img002.png)

Gambar 3. Pratinjau grafik 3D untuk Soal 3

Penjelasan hasil: Elipsoid berbentuk bola yang dipipihkan di arah-z (setengah sumbu 1, 1, dan 0,5). Hiperboloid satu lembar berbentuk "pinggang" dengan lingkaran terkecil berjari-jari 1 di z = 0. Kerucut ganda memiliki titik puncak di titik asal. Perhatikan bahwa penampang sejajar bidang z = k untuk ketiganya berupa lingkaran.

### Soal 4: Kalkulus Vektor - Kurva Ruang 3D (Heliks, Heliks Mengecil, dan Heliks Ganda)

Soal/masalah:

Heliks: x = cos t, y = sin t, z = t/2π, t ∈ [0, 6π]

Heliks kerucut: x = (t/6π) cos t, y = (t/6π) sin t, z = t/2π

Heliks ganda: (cos t, sin t, t/2π) dan (−cos t, −sin t, t/2π)

Heliks adalah lintasan partikel yang berputar sambil naik dengan laju tetap. Setiap putaran penuh (2π) menaikkan z sebesar 1 satuan. Pada heliks kerucut, jari-jari membesar sebanding dengan t. Heliks ganda (seperti struktur DNA) digambar dengan dua kurva yang saling berlawanan fase memakai holding.


```text
>reset;
>t=linspace(0,6pi,1000);
>plot3d(cos(t),sin(t),t/(2pi),>wire,linewidth=3,wirecolor=blue,zoom=3,title="Heliks 3D"):
>plot3d(t/(6pi)*cos(t),t/(6pi)*sin(t),t/(2pi),>wire,linewidth=3,wirecolor=red,zoom=3,title="Heliks
```


```text
kerucut"):
```


```text
>function dna () ...
```


```text
  t=linspace(0,6pi,800);
  plot3d(cos(t),sin(t),t/(2pi),>wire,linewidth=3,wirecolor=blue,<frame);
  h=holding(1);
  plot3d(-cos(t),-sin(t),t/(2pi),>wire,linewidth=3,wirecolor=red,<frame);
  holding(h);
endfunction
```


```text
>framedplot("dna",[-1,1,-1,1,0,3],height=20°,angle=-30°,zoom=3):
```


![gambar](../Images/TugasAplikom7-8Raisya25030630111/img003.png)

Gambar 4. Pratinjau grafik 3D untuk Soal 4

Penjelasan hasil: Heliks biru berputar tiga kali dan naik dari z = 0 sampai z = 3. Heliks kerucut mulai dari titik asal dan melebar ke atas seperti spiral pegas konis. Pada gambar ketiga, dua heliks (biru dan merah) berselang setengah putaran sehingga membentuk pola untai ganda.

### Soal 5: Terapan - Permukaan Benda Putar (Beberapa Kurva Diputar)

Soal/masalah:

Kurva z = √x, 0 ≤ x ≤ 4 diputar mengelilingi sumbu-z dan sumbu-x.

Vₓ = π ∫₀⁴ (√x)² dx = 8π, V_z = 2π ∫₀⁴ x√x dx = 128π/5

Opsi rotate=2 memutar kurva mengelilingi sumbu-z sehingga terbentuk permukaan z = sqrt(r), sedangkan rotate=1 memutarnya mengelilingi sumbu-x menghasilkan mangkuk (paraboloid putar) sepanjang sumbu-x. Volume dihitung dengan metode cakram (sumbu-x) dan metode kulit tabung (sumbu-z), lalu diperiksa secara numerik.


```text
>reset;
>plot3d("sqrt(x)",a=0,b=4,rotate=2,grid=10,title="Diputar mengelilingi sumbu-z"):
>plot3d("sqrt(x)",a=0,b=4,rotate=1,grid=10,>hue,color=blue,title="Diputar mengelilingi sumbu-
```


```text
x"):
```


```text
>figure(1,3); ...
>figure(1); plot3d("x^2+1",a=-1,b=1,rotate=1,grid=5,<frame,zoom=4); ...
>figure(2); plot3d("sqrt(25-x^2)",a=0,b=5,rotate=1,<frame,zoom=4); ...
>figure(3); plot3d("x*sin(x)",a=0,b=6pi,rotate=2,<frame,zoom=4); ...
>figure(0):
>pi*integrate("x",0,4)
>2*pi*integrate("x*sqrt(x)",0,4)
```


![gambar](../Images/TugasAplikom7-8Raisya25030630111/img004.png)

Gambar 5. Pratinjau grafik 3D untuk Soal 5

Penjelasan hasil: Rotasi sumbu-z menghasilkan "tutup" melengkung yang naik cepat dekat sumbu lalu melandai. Rotasi sumbu-x menghasilkan mangkuk sepanjang sumbu-x dengan jari-jari maksimum 2 di x = 4. Tiga grafik tambahan memperlihatkan benda putar lain: cincin pipih (x^2+1), belahan bola (sqrt(25-x^2)), dan riak melingkar (x sin x). Dua perintah terakhir menghitung V_x = 8π ≈ 25,1327 dan V_z = 128π/5 ≈ 80,4248.

### Soal 6: Trigonometri - Permukaan Gelombang dan Pita Möbius (Grafik Tambahan)

Soal/masalah:

z = sin x cos y, z = cos(√(x²+y²)) · e^(−r/6), dan pita Möbius.

Hasil kali sinus-kosinus menghasilkan pola kotak-kotak, sedangkan gelombang radial teredam menyerupai riak air yang makin kecil menjauhi pusat. Pita Möbius adalah permukaan satu sisi

yang dibangun dari dua parameter.


```text
>reset;
>figure(1,3); ...
>figure(1); plot3d("sin(x)*cos(y)",r=2*pi,n=60,>spectral,<frame,zoom=4); ...
>figure(2); plot3d("cos(sqrt(x^2+y^2))*exp(-sqrt(x^2+y^2)/6)",r=3*pi,n=100,>spectral,
```


```text
<frame,zoom=4); ...
```


```text
>u=linspace(-1,1,10); v=linspace(0,2pi,60)'; ...
>X=(3+u*cos(v/2))*cos(v); Y=(3+u*cos(v/2))*sin(v); Z=u*sin(v/2); ...
>figure(3); plot3d(X,Y,Z,>hue,color=green,<frame,scale=2.3,zoom=4); ...
>figure(0):
```


![gambar](../Images/TugasAplikom7-8Raisya25030630111/img005.png)

Gambar 6. Pratinjau grafik 3D untuk Soal 6

Penjelasan hasil: Grafik (1) menunjukkan 4x4 puncak dan lembah. Grafik (2) menunjukkan riak berpusat di titik asal dengan amplitudo menurun karena faktor e^(-r/6). Grafik (3) adalah pita Möbius berarsir; menelusuri pita sekali putaran membawa kita ke sisi "sebaliknya", tanda bahwa

permukaan ini hanya memiliki satu sisi.


```text
>
```
