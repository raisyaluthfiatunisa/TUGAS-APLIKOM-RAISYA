# Menggambar Grafik 2D dengan EMT

## Menggambar Grafik 2D dengan EMT

Notebook ini menjelaskan tentang cara menggambar berbagaikurva dan grafik 2D dengan software EMT. EMT menyediakan fungsi plot2d() untuk menggambar berbagai kurva dan grafik dua dimensi (2D).

### Basic Plots

There are very basic functions of plots. There are screen coordinates, which always range from 0 to 1024 in each axis, no matter if the screen is square or not. Ant there are plot coordinates, which can be set with setplot(). The mapping between the coordinates depends on the current plot window. E.g., the default shrinkwindow() leaves space for axis labels and a plot title.

In the example, we just draw a few random lines in various colors. For details on these functions, study the core functions of EMT.

Terjemahan

Grafik Dasar

Terdapat fungsi-fungsi dasar untuk membuat grafik. Ada koordinat layar yang selalu berkisar dari 0 sampai 1024 pada setiap sumbu, baik layarnya persegi maupun tidak. Ada pula koordinat plot yang dapat diatur dengan setplot(). Pemetaan antara kedua koordinat ini bergantung pada jendela plot yang sedang aktif. Misalnya, shrinkwindow() bawaan menyisakan ruang untuk label sumbu dan judul plot.

Pada contoh ini kita hanya menggambar beberapa garis acak dengan berbagai warna. Untuk rincian fungsi- fungsi tersebut, pelajari fungsi-fungsi inti EMT.


```text
>clg; // clear screen
>window(0,0,1024,1024); // use all of the window
>setplot(0,1,0,1); // set plot coordinates
>hold on; // start overwrite mode
>n=100; X=random(n,2); Y=random(n,2);  // get random points
>colors=rgb(random(n),random(n),random(n)); // get random colors
>loop 1 to n; color(colors[#]); plot(X[#],Y[#]); end; // plot
>hold off; // end overwrite mode
>insimg; // insert to notebook
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img000.jpeg)


```text
>reset;
```

It is necessary to hold the graphics, since the plot() command would clear the plot window.

To clear everything we did, we use reset().

Untuk menampilkan gambar hasil plot di layar notebook, perintah plot2d() dapat diakhiri dengan titik dua (:). Cara lain adalah perintah plot2d() diakhiri dengan titik koma (;), kemudian menggunakan perintah insimg() untuk menampilkan gambar hasil plot.

For another example, we draw a plot as an inset in another plot. This is done by defining a smaller plot window. Note that this window does not provide room for the axis labels outside the plot window. We have to add some margin for this as needed. Note that we save and restore the full window, and hold the current plot while we plot the inset.

Terjemahan

Grafik perlu ditahan (hold), karena perintah plot() akan menghapus jendela plot.

Untuk menghapus semua yang telah kita buat, kita gunakan reset().

Sebagai contoh lain, kita menggambar plot sebagai sisipan (inset) di dalam plot lain. Caranya dengan mendefinisikan jendela plot yang lebih kecil. Perhatikan bahwa jendela ini tidak menyediakan ruang untuk label sumbu di luar jendela plot, sehingga kita perlu menambahkan margin seperlunya. Perhatikan juga bahwa kita menyimpan dan memulihkan jendela penuh, serta menahan plot yang sedang aktif ketika menggambar sisipan.


```text
>plot2d("x^3-x");
>xw=200; yw=100; ww=300; hw=300;
>ow=window();
>window(xw,yw,xw+ww,yw+hw);
>hold on;
>barclear(xw-50,yw-10,ww+60,ww+60);
>plot2d("x^4-x",grid=6):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img001.png)


```text
>hold off;
>window(ow);
```

A plot with multiple figures is achieved in the same way. There is the utility figure() function for this.

Terjemahan

Plot dengan beberapa gambar dibuat dengan cara yang sama. Untuk itu tersedia fungsi utilitas figure().

### Plot Aspect

The default plot uses a square plot window. You can change this with the function aspect(). Do not forget to reset the aspect later. You can also change this default in the menu with "Set Aspect" to a specific aspect ratio or to the current size of the graphics window.

But you can change it also for one plot. For this, the current size of the plot area is changed, and the window is set so that the labels have enough space.

Terjemahan

Aspek Plot

Plot bawaan memakai jendela plot berbentuk persegi. Bentuk ini dapat diubah dengan fungsi aspect(). Jangan lupa mengembalikan aspek seperti semula setelahnya. Anda juga dapat mengubah pengaturan bawaan ini melalui menu "Set Aspect" ke rasio aspek tertentu atau ke ukuran jendela grafik saat ini.

Aspek juga dapat diubah hanya untuk satu plot. Untuk itu, ukuran area plot diubah dan jendela diatur sedemikian rupa sehingga label memiliki ruang yang cukup.


```text
>aspect(2); // rasio panjang dan lebar 2:1
>plot2d(["sin(x)","cos(x)"],0,2pi):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img002.png)


```text
>aspect();
>reset;
```

The reset() function restores plot defaults including the aspect ratio.

Terjemahan

Fungsi reset() mengembalikan pengaturan bawaan plot, termasuk rasio aspek.

## 2D Plots in Euler

EMT Math Toolbox has plots in 2D, both for data and functions. EMT uses the function plot2d. This function can plot functions and data.

It is possible to plot in Maxima using Gnuplot or in Python using Math Plot Lib.

Euler can plot 2D plots of

- ekspresi
- functions, variables, or parameterized curves,
- vectors of x-y-values,
- clouds of points in the plane,
- implicit curves with levels or level regions.
- Complex function Plot styles include various styles for lines and points, bar plots and shaded plots.
Terjemahan

Plot 2D dalam Euler

EMT Math Toolbox dapat membuat plot 2D, baik untuk data maupun fungsi. EMT menggunakan fungsi plot2d, yang dapat memplot fungsi dan data.

Plot juga dapat dibuat di Maxima dengan Gnuplot atau di Python dengan Matplotlib.

Euler dapat membuat plot 2D dari

- ekspresi,
- fungsi, variabel, atau kurva parametrik,
- vektor nilai x-y,
- sebaran titik pada bidang,
- kurva implisit beserta level atau daerah levelnya,
- fungsi kompleks. Gaya plot mencakup berbagai gaya untuk garis dan titik, plot batang, dan plot berarsir.
## Plot Ekspresi atau Variabel

A single expression in "x" (e.g. "4*x^2") or the name of a function (e.g. "f") produces a graph of the function.

Here is the most basic example, which uses the default range and sets a proper y-range to fit the plot of the function.

Note: If you end a command line with a colon ":", the plot will be inserted into the text window. Otherwise, press TAB to see the plot if the plot window is covered.

Terjemahan

Sebuah ekspresi dalam "x" (misalnya "4*x^2") atau nama sebuah fungsi (misalnya "f") menghasilkan grafik fungsi tersebut.

Berikut contoh paling dasar, yang memakai rentang bawaan dan menetapkan rentang y yang sesuai agar grafik fungsi tampak utuh.

Catatan: Jika baris perintah diakhiri dengan titik dua ":", plot akan disisipkan ke dalam jendela teks. Jika tidak, tekan TAB untuk melihat plot bila jendela plot tertutup.


```text
>plot2d("x^2"):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img003.png)


```text
>aspect(1.5); plot2d("x^3-x"):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img004.png)


```text
>a:=5.6; plot2d("exp(-a*x^2)/a"); insimg(30); // menampilkan
gambar hasil plot setinggi 25 baris
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img005.png)

Dari beberapa contoh sebelumnya Anda dapat melihat bahwa aslinya gambar plot menggunakan sumbu X dengan rentang nilai dari -2 sampai dengan 2. Untuk mengubah rentang nilai X dan Y, Anda dapat menambahkan nilai-nilai batas X (dan Y) di belakang ekspresi yang digambar.

The plot range is set with the following assigned parameters

- a,b: x-range (default -2,2)
- c,d: y-range (default: scale with values)
- r: alternatively a radius around the plot center
- cx,cy: the coordinates of the plot center (default 0,0)
Terjemahan

Rentang plot diatur dengan parameter-parameter berikut:

- a,b: rentang x (bawaan -2,2)
- c,d: rentang y (bawaan: menyesuaikan nilai fungsi)
- r: alternatif berupa radius di sekitar pusat plot
- cx,cy: koordinat pusat plot (bawaan 0,0)

```text
>plot2d("x^3-x",-1,2):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img006.png)


```text
>plot2d("sin(x)",-2*pi,2*pi): // plot sin(x) pada interval [-2pi,
2pi]
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img007.png)


```text
>plot2d("cos(x)","sin(3*x)",xmin=0,xmax=2pi):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img008.png)

An alternative to the colon is the command insimg(lines), which inserts the plot occupying a specified number of text lines.

In the options, the plots can be set to appear

- in a separate resizable window,
- in the notebook window. More styles can be achieved with specific plot commands.
In any case, press the tabulator key to see the plot, if it is hidden.

To split the window into several plots, use the figure() command. In the example, we plot x^1 to x^4 into 4 parts of the window. figure(0) resets the default window.

Terjemahan

Alternatif selain titik dua adalah perintah insimg(baris), yang menyisipkan plot dengan tinggi sebanyak jumlah baris teks yang ditentukan.

Pada pengaturan (options), plot dapat ditampilkan

- di jendela terpisah yang ukurannya dapat diubah,
- di jendela notebook. Gaya yang lebih beragam dapat diperoleh dengan perintah plot yang khusus.
Bagaimanapun, tekan tombol tab untuk melihat plot jika plotnya tersembunyi.

Untuk membagi jendela menjadi beberapa plot, gunakan perintah figure(). Pada contoh ini, kita memplot x^1 sampai x^4 ke dalam 4 bagian jendela. figure(0) mengembalikan jendela bawaan.


```text
>reset;
>figure(2,2); ...
>for n=1 to 4; figure(n); plot2d("x^"+n); end; ...
>figure(0):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img009.png)

In plot2d(), there are alternative styles available with grid=x. For an overview, we show the various grid styles in one figure (see below for the figure() command). The style grid=0 is not included. It shows no grid and no frame.

Terjemahan

Pada plot2d() tersedia gaya alternatif dengan grid=x. Sebagai gambaran, berbagai gaya grid ditampilkan dalam satu gambar (perintah figure() dijelaskan di bawah). Gaya grid=0 tidak disertakan, karena tidak menampilkan grid maupun bingkai.


```text
>figure(3,3); ...
>for k=1:9; figure(k); plot2d("x^3-x",-2,1,grid=k); end; ...
>figure(0):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img010.png)

If the the arguments to plot2d() are an expression followed by four numbers, these numbers are the x- and y- ranges for the plot.

Alternatively, a, b, c, d can be specified as assigned parameters as a=... etc.

In the following example, we change the grid style, add labels, and use vertical labels for the y-axis.

Terjemahan

Jika argumen plot2d() berupa sebuah ekspresi diikuti empat angka, keempat angka itu adalah rentang x dan y untuk plot.

Sebagai alternatif, a, b, c, d dapat ditentukan sebagai parameter dengan a=... dan seterusnya.

Pada contoh berikut, kita mengubah gaya grid, menambahkan label, dan memakai label vertikal untuk sumbu y.


```text
>aspect(1.5); plot2d("sin(x)",0,2pi,-
1.2,1.2,grid=3,xl="x",yl="sin(x)"):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img011.png)


```text
>plot2d("sin(x)+cos(2*x)",0,4pi):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img012.png)

The images generated by inserting the plot into the text window are stored in the same directory as the notebook, by default in a subdirectory named "images". They are also used by the HTML export.

You can simply mark any image and copy it to the clipboard with Ctrl-C. Of course, you can also export the current graphics with the functions in the File menu.

The function or the expression in plot2d is evaluated adaptively. For more speed, switch off adaptive plots with <adaptive and specify the number of subintervals with n=... This should be necessary in rare cases only.

Terjemahan

Gambar yang dihasilkan dengan menyisipkan plot ke jendela teks disimpan di direktori yang sama dengan notebook, secara bawaan di subdirektori bernama "images". Gambar-gambar itu juga dipakai pada ekspor HTML.

Anda cukup menandai gambar mana pun lalu menyalinnya ke clipboard dengan Ctrl-C. Tentu saja Anda juga dapat mengekspor grafik saat ini dengan fungsi-fungsi pada menu File.

Fungsi atau ekspresi pada plot2d dievaluasi secara adaptif. Untuk kecepatan lebih tinggi, nonaktifkan plot adaptif dengan <adaptive dan tentukan jumlah subinterval dengan n=... Hal ini hanya diperlukan pada kasus yang jarang.


```text
>plot2d("sign(x)*exp(-x^2)",-1,1,<adaptive,n=10000):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img013.png)


```text
>plot2d("x^x",r=1.2,cx=1,cy=1):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img014.png)

Note that x^x is not defined for x<=0. The plot2d function catches this error, and starts plotting as soon as the function is defined. This works for all functions which return NAN out of their range of definition.

Terjemahan

Perhatikan bahwa x^x tidak terdefinisi untuk x<=0. Fungsi plot2d menangkap galat ini dan mulai menggambar begitu fungsinya terdefinisi. Hal ini berlaku untuk semua fungsi yang menghasilkan NAN di luar daerah definisinya.


```text
>plot2d("log(x)",-0.1,2):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img015.png)

The parameter square=true (or >square) selects the y-range automatically so that the result is a square plot window. Note that by default, Euler uses a square space inside the plot window.

Terjemahan

Parameter square=true (atau >square) memilih rentang y secara otomatis sehingga jendela plot berbentuk persegi. Perhatikan bahwa secara bawaan Euler memakai ruang persegi di dalam jendela plot.


```text
>plot2d("x^3-x",>square):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img016.png)


```text
>plot2d(''integrate("sin(x)*exp(-x^2)",0,x)'',0,2): // plot
integral
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img017.png)

If you need more space for the y-labels, call shrinkwindow() with the smaller parameter, or set a positive value for "smaller" in plot2d().

Terjemahan

Jika Anda memerlukan ruang lebih untuk label sumbu y, panggil shrinkwindow() dengan parameter smaller, atau berikan nilai positif pada "smaller" di plot2d().


```text
>plot2d("gamma(x)",1,10,yl="y-values",smaller=6,<vertical):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img018.png)

Symbolic expressions can also be used, since they are stored as simple string expressions.

Terjemahan

Ekspresi simbolik juga dapat dipakai, karena disimpan sebagai ekspresi string sederhana.


```text
>x=linspace(0,2pi,1000); plot2d(sin(5x),cos(7x)):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img019.png)


```text
>a:=5.6; expr &= exp(-a*x^2)/a; // define expression
>plot2d(expr,-2,2): // plot from -2 to 2
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img020.png)


```text
>plot2d(expr,r=1,thickness=2): // plot in a square around (0,0)
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img021.png)


```text
>plot2d(&diff(expr,x),>add,style="--",color=red): // add another
plot
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img022.png)


```text
>plot2d(&diff(expr,x,2),a=-2,b=2,c=-2,d=1): // plot in rectangle
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img023.png)


```text
>plot2d(&diff(expr,x),a=-2,b=2,>square): // keep plot square
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img024.png)


```text
>plot2d("x^2",0,1,steps=1,color=red,n=10):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img025.png)


```text
>plot2d("x^2",>add,steps=2,color=blue,n=10):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img026.png)

## Functions in one Parameter

The most important plotting function for planar plots is plot2d(). The function is implemented in the Euler language in the file "plot.e", which is loaded at the start of the program.

Here are some examples using a function. As usual in EMT, functions that work for other functions or expressions, you can pass additional parameters (besides x) which are not global variables to the function with semicolon parameters or with a call collection.

Terjemahan

Fungsi dengan Satu Parameter

Fungsi plot yang paling penting untuk plot pada bidang adalah plot2d(). Fungsi ini ditulis dalam bahasa Euler pada berkas "plot.e", yang dimuat saat program dimulai.

Berikut beberapa contoh yang memakai fungsi. Seperti biasa di EMT, untuk fungsi yang bekerja pada fungsi atau ekspresi lain, Anda dapat mengirim parameter tambahan (selain x) yang bukan variabel global ke fungsi tersebut dengan parameter titik koma atau dengan call collection.


```text
>function f(x,a) := x^2/a+a*x^2-x; // define a function
>a=0.3; plot2d("f",0,1;a): // plot with a=0.3
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img027.png)


```text
>plot2d("f",0,1;0.4): // plot with a=0.4
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img028.png)


```text
>plot2d({{"f",0.2}},0,1): // plot with a=0.2
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img029.png)


```text
>plot2d({{"f(x,b)",b=0.1}},0,1): // plot with 0.1
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img030.png)


```text
>function f(x) := x^3-x; ...
>plot2d("f",r=1):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img031.png)

Here is a summary of the accepted functions

- expressions or symbolic expressions in x
- functions or symbolic functions by name as "f"
- symbolic functions just by the name f The function plot2d() also accepts symbolic functions. For symbolic functions, the name alone works.
Terjemahan

Berikut ringkasan jenis masukan yang diterima:

- ekspresi atau ekspresi simbolik dalam x,
- fungsi atau fungsi simbolik dengan nama, misalnya "f",
- fungsi simbolik cukup dengan nama f. Fungsi plot2d() juga menerima fungsi simbolik. Untuk fungsi simbolik, cukup menuliskan namanya.

```text
>function f(x) &= diff(x^x,x)
```


```text
                            x
                           x  (log(x) + 1)
```


```text
>plot2d(f,0,2):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img032.png)

Of course, for expressions or symbolic expressions the name of the variable is enough to plot them.

Terjemahan

Tentu saja, untuk ekspresi atau ekspresi simbolik, nama variabelnya sudah cukup untuk memplotnya.


```text
>expr &= sin(x)*exp(-x)
```


```text
                              - x
                             E    sin(x)
```


```text
>plot2d(expr,0,3pi):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img033.png)


```text
>function f(x) &= x^x;
>plot2d(f,r=1,cx=1,cy=1,color=blue,thickness=2);
>plot2d(&diff(f(x),x),>add,color=red,style="-.-"):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img034.png)

For the line style there are various options.

- style="...". Select from "-", "--", "-.", ".", ".-.", "-.-".
- color: See below for colors.
- thickness: Default is 1. Colors can be selected as one of the default colors, or as an RGB color.
- 0..15: the default color indices.
- color constants: white, black, red, green, blue, cyan, olive, lightgray, gray, darkgray, orange, lightgreen, turquoise, lightblue, lightorange, yellow
- rgb(red,green,blue): parameters are reals in [0,1].
Terjemahan

Untuk gaya garis tersedia berbagai pilihan.

- style="...": pilih dari "-", "--", "-.", ".", ".-.", "-.-".
- color: lihat di bawah untuk pilihan warna.
- thickness: ketebalan garis, bawaan 1. Warna dapat dipilih dari warna bawaan atau sebagai warna RGB.
- 0..15: indeks warna bawaan.
- konstanta warna: white, black, red, green, blue, cyan, olive, lightgray, gray, darkgray, orange, lightgreen, turquoise, lightblue, lightorange, yellow
- rgb(red,green,blue): parameter berupa bilangan real dalam [0,1].

```text
>plot2d("exp(-x^2)",r=2,color=red,thickness=3,style="--"):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img035.png)

Here is a view of the predefined colors of EMT.

Terjemahan

Berikut tampilan warna-warna yang telah didefinisikan di EMT.


```text
>aspect(2); columnsplot(ones(1,16),lab=0:15,grid=0,color=0:15):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img036.png)

But you can use any color.

Terjemahan

Namun Anda dapat memakai warna apa pun.


```text
>columnsplot(ones(1,16),grid=0,color=rgb(0,0,linspace(0,1,15))):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img037.png)

## Menggambar Beberapa Kurva pada bidang koordinat yang sama

The plot more than one function (multiple functions) into one window can be done with different ways. One of the methos is using >add for several calls to plot2d in all, but the first call. We have used this feature already in the examples above.

Terjemahan

Memplot lebih dari satu fungsi (beberapa fungsi) ke dalam satu jendela dapat dilakukan dengan beberapa cara. Salah satunya adalah memakai >add pada beberapa pemanggilan plot2d, kecuali pemanggilan yang pertama. Fitur ini sudah kita gunakan pada contoh-contoh di atas.


```text
>aspect(); plot2d("cos(x)",r=2,grid=6);
plot2d("x",style=".",>add):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img038.png)


```text
>aspect(1.5); plot2d("sin(x)",0,2pi);
plot2d("cos(x)",color=blue,style="--",>add):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img039.png)

Salah satu kegunaan >add adalah untuk menambahkan titik pada kurva.


```text
>plot2d("sin(x)",0,pi); plot2d(2,sin(2),>points,>add):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img040.png)

We add the intersection point with a label (at position "cl" for center left), and insert the result into the notebook. We also add a title to the plot.

Terjemahan

Kita menambahkan titik potong dengan label (pada posisi "cl", yaitu center left atau tengah kiri), lalu menyisipkan hasilnya ke notebook. Kita juga menambahkan judul pada plot.


```text
>plot2d(["cos(x)","x"],r=1.1,cx=0.5,cy=0.5, ...
>  color=[black,blue],style=["-","."], ...
>  grid=1);
>x0=solve("cos(x)-x",1);  ...
>  plot2d(x0,x0,>points,>add,title="Intersection Demo");  ...
>  label("cos(x) = x",x0,x0,pos="cl",offset=20):
```

[Tempel tangkapan layar hasil perintah di atas]

In the following demo, we plot the sinc(x)=sin(x)/x function and its 8-th and 16-th Taylor expansion. We compute this expansion using Maxima via symbolic expressions. This plot is done in the following multi-line command with three calls to plot2d(). The second and the third have the >add flag set, which makes the plots use the previous ranges.

We add a label box explaining the functions.

Terjemahan

Pada demo berikut, kita memplot fungsi sinc(x)=sin(x)/x beserta ekspansi Taylor ke-8 dan ke-16. Ekspansi ini dihitung dengan Maxima melalui ekspresi simbolik. Plot dibuat dengan perintah multi-baris yang memanggil plot2d() tiga kali. Pemanggilan kedua dan ketiga memakai flag >add, sehingga plot memakai rentang sebelumnya.

Kita menambahkan kotak label yang menjelaskan fungsi-fungsinya.


```text
>$taylor(sin(x)/x,x,0,4)
```

[Tempel tangkapan layar hasil perintah di atas]


```text
>plot2d("sinc(x)",0,4pi,color=green,thickness=2); ...
>
plot2d(&taylor(sin(x)/x,x,0,8),>add,color=blue,style="--"); ...
>
plot2d(&taylor(sin(x)/x,x,0,16),>add,color=red,style="-.-"); ...
>  labelbox(["sinc","T8","T16"],styles=["-","--","-.-"], ...
>    colors=[black,blue,red]):
```

[Tempel tangkapan layar hasil perintah di atas]

In the following example, we generate the Bernstein-Polynomials.

Rumus LaTeX: B_i(x) = \binom{n}{i} x^i (1-x)^{n-i}

Terjemahan

Pada contoh berikut, kita membuat polinom Bernstein.

[Tempel tangkapan layar hasil perintah di atas]


```text
>plot2d("(1-x)^10",0,1); // plot first function
>for i=1 to 10; plot2d("bin(10,i)*x^i*(1-x)^(10-i)",>add); end;
>insimg;
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img041.png)

The second method is using a pair of a matrix of x-values and a matrix of y-values of the same size.

We generate a matrix of values with one Bernstein-Polynomial in each row. For this, we simply use a column vector of i. Have a look into the introduction about the matrix language to learn more details.

Terjemahan

Cara kedua adalah memakai pasangan matriks nilai x dan matriks nilai y yang berukuran sama.

Kita membuat matriks nilai dengan satu polinom Bernstein pada setiap barisnya. Untuk itu, kita cukup memakai vektor kolom i. Lihat pengantar tentang bahasa matriks untuk rincian lebih lanjut.


```text
>x=linspace(0,1,500);
>n=10; k=(0:n)'; // n is row vector, k is column vector
>y=bin(n,k)*x^k*(1-x)^(n-k); // y is a matrix then
>plot2d(x,y):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img042.png)

Note that the color parameter can be a vector. Then each color is used for each row of the matrix.

Terjemahan

Perhatikan bahwa parameter color dapat berupa vektor. Dalam hal itu, setiap warna dipakai untuk satu baris matriks.


```text
>x=linspace(0,1,200); y=x^(1:10)'; plot2d(x,y,color=1:10):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img043.png)

Another method is using a vector of expressions (strings). You can then use a color array, an array of styles, and an array of thicknesses of the same length.

Terjemahan

Cara lain adalah memakai vektor ekspresi (string). Anda kemudian dapat memakai larik warna, larik gaya, dan larik ketebalan dengan panjang yang sama.


```text
>plot2d(["sin(x)","cos(x)"],0,2pi,color=4:5):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img044.png)


```text
>plot2d(["sin(x)","cos(x)"],0,2pi): // plot vector of expressions
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img045.png)

We can get such a vector from Maxima using makelist() and mxm2str().

Terjemahan

Kita dapat memperoleh vektor seperti itu dari Maxima dengan makelist() dan mxm2str().


```text
>v &= makelist(binomial(10,i)*x^i*(1-x)^(10-i),i,0,10) // make
list
```


```text
               10            9              8  2             7  3
       [(1 - x)  , 10 (1 - x)  x, 45 (1 - x)  x , 120 (1 - x)
x ,
           6  4             5  5             4  6             3
7
210 (1 - x)  x , 252 (1 - x)  x , 210 (1 - x)  x , 120 (1 - x)  x
,
          2  8              9   10
45 (1 - x)  x , 10 (1 - x) x , x  ]
```


```text
>mxm2str(v) // get a vector of strings from the symbolic vector
(1-x)^10
10*(1-x)^9*x
45*(1-x)^8*x^2
120*(1-x)^7*x^3
210*(1-x)^6*x^4
252*(1-x)^5*x^5
210*(1-x)^4*x^6
120*(1-x)^3*x^7
45*(1-x)^2*x^8
10*(1-x)*x^9
x^10
>plot2d(mxm2str(v),0,1): // plot functions
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img046.png)

Another alternative is to use the matrix language of Euler.

If an expression produces a matrix of functions, with one function in each row, all these functions will be plotted into one plot.

For this, use a parameter vector in form of a column vector. If a color array is added it will be used for each row of the plot.

Terjemahan

Alternatif lain adalah memakai bahasa matriks Euler.

Jika sebuah ekspresi menghasilkan matriks fungsi, dengan satu fungsi pada setiap baris, semua fungsi tersebut akan diplot ke dalam satu plot.

Untuk itu, gunakan vektor parameter berbentuk vektor kolom. Jika larik warna ditambahkan, warna tersebut dipakai untuk setiap baris plot.


```text
>n=(1:10)'; plot2d("x^n",0,1,color=1:10):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img047.png)

Expressions and one-line functions can see global variables.

If you cannot use a global variable, you need to use a function with an extra parameter, and pass this parameter as a semicolon parameter.

Take care, to put all assigned parameters to the end of the plot2d command. In the example we pass a=5 to the function f, which we plot from -10 to 10.

Terjemahan

Ekspresi dan fungsi satu baris dapat melihat variabel global.

Jika Anda tidak dapat memakai variabel global, Anda perlu memakai fungsi dengan parameter tambahan, lalu mengirim parameter itu sebagai parameter titik koma.

Berhati-hatilah untuk menaruh semua parameter yang diberi nilai di akhir perintah plot2d. Pada contoh, kita mengirim a=5 ke fungsi f, yang kita plot dari -10 sampai 10.


```text
>function f(x,a) := 1/a*exp(-x^2/a); ...
>plot2d("f",-10,10;5,thickness=2,title="a=5"):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img048.png)

Alternatively, use a collection with the function name and all extra parameters. These special lists are called call collections, and that is the preferred way to pass arguments to a function which is itself passed as an argument to another function.

In the following example, we use a loop to plot several functions (see the tutorial about programming for loops).

Terjemahan

Alternatif lain adalah memakai koleksi yang berisi nama fungsi dan semua parameter tambahan. Daftar khusus ini disebut call collection, dan itulah cara yang disarankan untuk mengirim argumen ke fungsi yang dikirim sebagai argumen ke fungsi lain.

Pada contoh berikut, kita memakai perulangan (loop) untuk memplot beberapa fungsi (lihat tutorial tentang pemrograman untuk loop).


```text
>plot2d({{"f",1}},-10,10); ...
>for a=2:10; plot2d({{"f",a}},>add); end:
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img049.png)

We could achieve the same result in the following way using the matrix language of EMT. Each row of the matrix f(x,a) is one function. Moreover, we can set colors for each row of the matrix. Double click on the function getspectral() for an explanation.

Terjemahan

Hasil yang sama dapat diperoleh dengan bahasa matriks EMT seperti berikut. Setiap baris matriks f(x,a) adalah satu fungsi. Selain itu, kita dapat mengatur warna untuk setiap baris matriks. Klik ganda pada fungsi getspectral() untuk melihat penjelasannya.


```text
>x=-10:0.01:10; a=(1:10)';
plot2d(x,f(x,a),color=getspectral(a/10)):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img050.png)

### Text Labels

Simple decorations can be

- a title with title="..."
- x- and y-labels with xl="...", yl="..."
- another text label with label("...",x,y) The label command will plot into the current plot at the plot oordinates (x,y). It can take a positional argument.
Terjemahan

Label Teks

Dekorasi sederhana dapat berupa

- judul dengan title="...",
- label sumbu x dan y dengan xl="...", yl="...",
- label teks lain dengan label("...",x,y). Perintah label menggambar teks pada plot yang sedang aktif di koordinat plot (x,y). Perintah ini dapat menerima argumen posisi.

```text
>plot2d("x^3-x",-1,2,title="y=x^3-x",yl="y",xl="x"):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img051.png)


```text
>expr := "log(x)/x"; ...
>  plot2d(expr,0.5,5,title="y="+expr,xl="x",yl="y"); ...
>  label("(1,0)",1,0); label("Max",E,expr(E),pos="lc"):
```

[Tempel tangkapan layar hasil perintah di atas]

There is also the function labelbox(), which can show the functions and a text. It takes vectors of strings and colors, one item for each function.

Terjemahan

Ada pula fungsi labelbox(), yang dapat menampilkan fungsi-fungsi dan sebuah teks. Fungsi ini menerima vektor string dan warna, satu elemen untuk setiap fungsi.


```text
>function f(x) &= x^2*exp(-x^2);  ...
>plot2d(&f(x),a=-3,b=3,c=-1,d=1);  ...
>plot2d(&diff(f(x),x),>add,color=blue,style="--"); ...
```


```text
>labelbox(["function","derivative"],styles=["-","--"], ...
>   colors=[black,blue],w=0.4):
```

[Tempel tangkapan layar hasil perintah di atas]

The box is anchored at the top right by default, but >left anchors it at the top left. You can move it to any place you like. The anchor position is the top right corner of the box, and the numbers are fractions of the size of the graphics window. The width is automatic.

For point plots, the label box works too. Add a parameter >points, or a vector of flags, one for each label.

In the following example, there is only one function. So we can use strings instead of vectors of strings. We set the text color to black for this example.

Terjemahan

Secara bawaan kotak diletakkan di kanan atas, tetapi >left memindahkannya ke kiri atas. Kotak dapat dipindahkan ke tempat mana pun. Posisi jangkar adalah sudut kanan atas kotak, dan angkanya merupakan pecahan dari ukuran jendela grafik. Lebarnya otomatis.

Untuk plot titik, kotak label juga dapat dipakai. Tambahkan parameter >points, atau vektor flag, satu untuk setiap label.

Pada contoh berikut hanya ada satu fungsi, sehingga kita dapat memakai string sebagai ganti vektor string. Warna teks kita atur menjadi hitam untuk contoh ini.


```text
>n=10; plot2d(0:n,bin(n,0:n),>addpoints); ...
>labelbox("Binomials",styles="[]",>points,x=0.1,y=0.1, ...
>tcolor=black,>left):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img052.png)

This style of plot is also available in statplot(). Like in plot2d() colors can be set for each row of the plot. There are more special plots for statistical purposes (see the tutorial about statistics).

Terjemahan

Gaya plot ini juga tersedia di statplot(). Seperti pada plot2d(), warna dapat diatur untuk setiap baris plot. Ada lebih banyak plot khusus untuk keperluan statistik (lihat tutorial tentang statistik).


```text
>statplot(1:10,random(2,10),color=[red,blue]):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img053.png)

A similar feature is the function textbox().

The width is by default the maximal widths of the text lines. But it can be set by the user too.

Terjemahan

Fitur serupa adalah fungsi textbox().

Secara bawaan lebarnya adalah lebar maksimum baris-baris teks, tetapi pengguna juga dapat mengaturnya.


```text
>function f(x) &= exp(-x)*sin(2*pi*x); ...
>plot2d("f(x)",0,2pi); ...
>textbox(latex("\text{Example of a damped oscillation}\ f(x)=e^{-
x}sin(2\pi x)"),w=0.85):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img054.png)

Text labels, titles, label boxes and other text can contain Unicode strings (see the syntax of EMT for more about Unicode strings).

Terjemahan

Label teks, judul, kotak label, dan teks lainnya dapat memuat string Unicode (lihat sintaks EMT untuk keterangan lebih lanjut tentang string Unicode).


```text
>plot2d("x^3-x",title=u"x &rarr; x&sup3; - x"):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img055.png)

The labels on the x- and y-axis can be vertical, as well as the axis.

Terjemahan

Label pada sumbu x dan y dapat dibuat vertikal, demikian pula sumbunya.


```text
>plot2d("sinc(x)",0,2pi,xl="x",yl=u"x &rarr; sinc(x)",>vertical):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img056.png)

### LaTeX

You can also plot LaTeX formulas if you have installed the LaTeX system. I recommend MiKTeX. The path to the binaries "latex" and "dvipng" should be in the system path, or you have to setup LaTeX in the options menu.

Note, that parsing LaTeX is slow. If you want to use LaTeX in animated plots, you should call latex() before the loop once and use the result (an image in a RGB matrix).

In the following plot, we use LaTeX for x- and y-labels, a label, a label box and the title of the plot.

Terjemahan

Anda juga dapat memplot rumus LaTeX jika sistem LaTeX sudah terpasang. Saya merekomendasikan MiKTeX. Lokasi program "latex" dan "dvipng" harus berada di system path, atau LaTeX perlu diatur pada menu options.

Perhatikan bahwa pemrosesan LaTeX lambat. Jika Anda ingin memakai LaTeX pada plot animasi, panggil latex() satu kali sebelum loop dan gunakan hasilnya (sebuah gambar dalam matriks RGB).

Pada plot berikut, kita memakai LaTeX untuk label sumbu x dan y, sebuah label, kotak label, dan judul plot.


```text
>plot2d("exp(-x)*sin(x)/
x",a=0,b=2pi,c=0,d=1,grid=6,color=blue, ...
>  title=latex("\text{Function $\Phi$}"), ...
>  xl=latex("\phi"),yl=latex("\Phi(\phi)")); ...
>textbox( ...
>  latex("\Phi(\phi) = e^{-\phi} \frac{\sin(\phi)}{\
phi}"),x=0.8,y=0.5); ...
>label(latex("\Phi",color=blue),1,0.4):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img057.png)

Often, we wish a non-conformal spacing and text labels on the x-axis. We can use xaxis() and yaxis() as we will show later.

The easiest way is to do a blank plot with a frame using grid=4, and then to add the grids with ygrid() and xgrid(). In the following example, we use three LaTeX strings for the labels on the x-axis with xtick().

Terjemahan

Sering kita menginginkan jarak yang tidak konformal dan label teks pada sumbu x. Kita dapat memakai xaxis() dan yaxis() seperti yang akan ditunjukkan nanti.

Cara termudah adalah membuat plot kosong dengan bingkai memakai grid=4, lalu menambahkan grid dengan ygrid() dan xgrid(). Pada contoh berikut, kita memakai tiga string LaTeX sebagai label sumbu x dengan xtick().


```text
>plot2d("sinc(x)",0,2pi,grid=4,<ticks); ...
>ygrid(-2:0.5:2,grid=6); ...
>xgrid([0:2]*pi,<ticks,grid=6);  ...
>xtick([0,pi,2pi],["0","\pi","2\pi"],>latex):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img058.png)

Of course, functions can also be used.

Terjemahan

Tentu saja, fungsi juga dapat dipakai.


```text
>function map f(x) ...
$if x>0 then return x^4
$else return x^2
$endif
$endfunction
```

The "map" parameter helps to use the function for vectors. For the plot, it would not be necessary. But to demonstrate that vectorization is useful, we add some key points to the plot at x=-1, x=0 and x=1.

In the following plot, we also enter some LaTeX code. We use it for two labels and a text box. Of course, you will only be able to use LaTeX if you have LaTeX installed properly.

Terjemahan

Parameter "map" membantu memakai fungsi untuk vektor. Untuk plot ini hal tersebut sebenarnya tidak diperlukan, tetapi untuk menunjukkan bahwa vektorisasi bermanfaat, kita menambahkan beberapa titik penting pada plot di x=-1, x=0, dan x=1.

Pada plot berikut, kita juga memasukkan kode LaTeX. Kita memakainya untuk dua label dan sebuah kotak teks. Tentu saja LaTeX hanya dapat dipakai jika sudah terpasang dengan benar.


```text
>plot2d("f",-1,1,xl="x",yl="f(x)",grid=6);  ...
>plot2d([-1,0,1],f([-1,0,1]),>points,>add); ...
>label(latex("x^3"),0.72,f(0.72)); ...
>label(latex("x^2"),-0.52,f(-0.52),pos="ll"); ...
>textbox( ...
>  latex("f(x)=\begin{cases} x^3 & x>0 \\ x^2 & x \le 0\
end{cases}"), ...
>  x=0.7,y=0.2):
```

[Tempel tangkapan layar hasil perintah di atas]

### User Interaction

When plotting a function or an expression, the parameter >user allows the user to zoom and shift the plot with the cursor keys or the mouse. The user can

- zoom with + or -
- move the plot with the cursor keys
- select a plot window with the mouse
- reset the view with space
- exit with return The space key will reset the plot to the original plot window.
When plotting a data, the >user flag will simply wait for key stroke.

Terjemahan

Interaksi Pengguna

Saat memplot fungsi atau ekspresi, parameter >user memungkinkan pengguna memperbesar (zoom) dan menggeser plot dengan tombol panah atau tetikus. Pengguna dapat

- zoom dengan + atau -,
- menggeser plot dengan tombol panah,
- memilih jendela plot dengan tetikus,
- mengembalikan tampilan dengan spasi,
- keluar dengan return (ENTER). Tombol spasi mengembalikan plot ke jendela plot semula.
Saat memplot data, flag >user hanya akan menunggu penekanan tombol.


```text
>plot2d({{"x^3-a*x",a=1}},>user,title="Press any key!"):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img059.png)


```text
>plot2d("exp(x)*sin(x)",user=true, ...
>  title="+/- or cursor keys (return to exit)"):
```

[Tempel tangkapan layar hasil perintah di atas]

The following demonstrates an advanced way of user interaction (see the tutorial about programming for details).

The built-in function mousedrag() waits for mouse or keyboard events. It reports mouse down, mouse moved or mouse up, and key presses. The function dragpoints() makes use of this, and lets the user drag any point in a plot.

We need a plot function first. For an example, we interpolate in 5 points with a polynomial. The function should plot into a fixed plot area.

Terjemahan

Berikut ini mendemonstrasikan cara interaksi pengguna yang lebih lanjut (lihat tutorial tentang pemrograman untuk rinciannya).

Fungsi bawaan mousedrag() menunggu kejadian tetikus atau papan ketik. Fungsi ini melaporkan tetikus ditekan, digerakkan, atau dilepas, serta penekanan tombol. Fungsi dragpoints() memanfaatkannya dan memungkinkan pengguna menyeret titik mana pun pada plot.

Pertama kita memerlukan fungsi plot. Sebagai contoh, kita menginterpolasi 5 titik dengan sebuah polinom. Fungsi ini harus memplot pada area plot yang tetap.


```text
>function plotf(xp,yp,select) ...
$  d=interp(xp,yp);
$  plot2d("interpval(xp,d,x)";d,xp,r=2);
$  plot2d(xp,yp,>points,>add);
$  if select>0 then
$    plot2d(xp[select],yp[select],color=red,>points,>add);
$  endif;
$  title("Drag one point, or press space or return!");
$endfunction
```

Note the semicolon parameters in plot2d (d and xp), which are passed to the evaluation of the interp() function. Without this, we must write a function plotinterp() first, accessing the values globally.

Now we generate some random values, and let the user drag the points.

Terjemahan

Perhatikan parameter titik koma pada plot2d (d dan xp), yang diteruskan ke evaluasi fungsi interp(). Tanpa ini, kita harus menulis fungsi plotinterp() terlebih dahulu yang mengakses nilai-nilainya secara global.

Sekarang kita membuat beberapa nilai acak, lalu membiarkan pengguna menyeret titik-titiknya.


```text
>t=-1:0.5:1; dragpoints("plotf",t,random(size(t))-0.5):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img060.png)

There is also a function, which plots another function depending on a vector of parameters, and lets the user adjust these parameters.

First we need the plot function.

Terjemahan

Ada juga fungsi yang memplot fungsi lain bergantung pada vektor parameter, dan memungkinkan pengguna menyesuaikan parameter tersebut.

Pertama kita memerlukan fungsi plot.


```text
>function plotf([a,b]) :=
plot2d("exp(a*x)*cos(2pi*b*x)",0,2pi;a,b);
```

Then we need names for the parameters, initial values and a nx2 matrix of ranges, optionally a heading line. There are interactive sliders, which can set values by the user. The function dragvalues() provides this.

Terjemahan

Kemudian kita memerlukan nama parameter, nilai awal, dan matriks rentang berukuran nx2, serta (opsional) baris judul. Terdapat penggeser (slider) interaktif yang dapat mengatur nilai oleh pengguna. Fungsi dragvalues() menyediakannya.


```text
>dragvalues("plotf",["a","b"],[-1,2],[[-2,2];[1,10]], ...
>  heading="Drag these values:",hcolor=black):
```

[Tempel tangkapan layar hasil perintah di atas]

It is possible to restrict the dragged values to integers. For an example, we write a plot function, which plots a Taylor polynomial of degree n to the cosine function.

Terjemahan

Nilai yang diseret dapat dibatasi pada bilangan bulat. Sebagai contoh, kita menulis fungsi plot yang memplot polinom Taylor berderajat n untuk fungsi kosinus.


```text
>function plotf(n) ...
$plot2d("cos(x)",0,2pi,>square,grid=6);
$plot2d(&"taylor(cos(x),x,0,@n)",color=blue,>add);
$textbox("Taylor polynomial of degree
"+n,0.1,0.02,style="t",>left);
$endfunction
```

Now we allow the degree n to vary from 0 to 20 in 20 stops. The result of dragvalues() is used to plot the sketch with this n, and to insert the plot into the notebook.

Terjemahan

Sekarang kita membiarkan derajat n bervariasi dari 0 sampai 20 dalam 20 langkah. Hasil dragvalues() dipakai untuk memplot sketsa dengan n tersebut dan menyisipkan plot ke notebook.


```text
>nd=dragvalues("plotf","degree",2,[0,20],20,y=0.8, ...
>   heading="Drag the value:"); ...
>plotf(nd):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img061.png)

The following is a simple demonstration of the function. The user can draw over the plot window, leaving a trace of points.

Terjemahan

Berikut demonstrasi sederhana fungsi ini. Pengguna dapat menggambar di atas jendela plot, sehingga meninggalkan jejak titik-titik.


```text
>function dragtest ...
$  plot2d(none,r=1,title="Drag with the mouse, or press any
key!");
$  start=0;
$  repeat
$    {flag,m,time}=mousedrag();
$    if flag==0 then return; endif;
$    if flag==2 then
$      hold on; mark(m[1],m[2]); hold off;
$    endif;
$  end
$endfunction
>dragtest // lihat hasilnya dan cobalah lakukan!
```

### Styles of 2D Plots

By default, EMT computes automatic axis ticks and adds labels to each tick. This can be changed with the grid parameter. The default style of the axis and the labels can be modified. Additionally, labels and a title can be added manually. To reset to the default styles, use reset().

Terjemahan

Gaya Plot 2D

Secara bawaan, EMT menghitung tanda sumbu secara otomatis dan menambahkan label pada setiap tanda. Hal ini dapat diubah dengan parameter grid. Gaya sumbu dan label bawaan dapat dimodifikasi. Selain itu, label dan judul dapat ditambahkan secara manual. Untuk mengembalikan gaya bawaan, gunakan reset().


```text
>aspect();
>figure(3,4); ...
> figure(1); plot2d("x^3-x",grid=0); ... // no grid, frame or
axis
```


```text
> figure(2); plot2d("x^3-x",grid=1); ... // x-y-axis
> figure(3); plot2d("x^3-x",grid=2); ... // default ticks
> figure(4); plot2d("x^3-x",grid=3); ... // x-y- axis with labels
inside
> figure(5); plot2d("x^3-x",grid=4); ... // no ticks, only labels
> figure(6); plot2d("x^3-x",grid=5); ... // default, but no
margin
> figure(7); plot2d("x^3-x",grid=6); ... // axes only
> figure(8); plot2d("x^3-x",grid=7); ... // axes only, ticks at
axis
> figure(9); plot2d("x^3-x",grid=8); ... // axes only, finer
ticks at axis
> figure(10); plot2d("x^3-x",grid=9); ... // default, small ticks
inside
> figure(11); plot2d("x^3-x",grid=10); ...// no ticks, axes only
> figure(0):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img062.png)

The parameter <frame switches off the frame, and framecolor=blue sets the frame to a blue color.

If you want your own ticks, you can use style=0, and add everything later.

Terjemahan

Parameter <frame mematikan bingkai, dan framecolor=blue mengatur warna bingkai menjadi biru.

Jika Anda menginginkan tanda sumbu sendiri, gunakan style=0 lalu tambahkan semuanya kemudian.


```text
>aspect(1.5);
>plot2d("x^3-x",grid=0); // plot
>frame; xgrid([-1,0,1]); ygrid(0): // add frame and grid
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img063.png)

For the plot title and labels of the axes, see the following example.

Terjemahan

Untuk judul plot dan label sumbu, lihat contoh berikut.


```text
>plot2d("exp(x)",-1,1);
>textcolor(black); // set the text color to black
>title(latex("y=e^x")); // title above the plot
>xlabel(latex("x")); // "x" for x-axis
>ylabel(latex("y"),>vertical); // vertical "y" for y-axis
>label(latex("(0,1)"),0,1,color=blue): // label a point
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img064.png)

The axis can be drawn separately with xaxis() and yaxis().

Terjemahan

Sumbu dapat digambar secara terpisah dengan xaxis() dan yaxis().


```text
>plot2d("x^3-x",<grid,<frame);
>xaxis(0,xx=-2:1,style="->"); yaxis(0,yy=-5:5,style="->"):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img065.png)

Text on the plot can be set with label(). In the following example, "lc" means lower center. It sets the position of the label relative to the plot coordinates.

Terjemahan

Teks pada plot dapat diatur dengan label(). Pada contoh berikut, "lc" berarti lower center (tengah bawah). Parameter ini mengatur posisi label relatif terhadap koordinat plot.


```text
>function f(x) &= x^3-x
```


```text
                                 3
                                x  - x
```


```text
>plot2d(f,-1,1,>square);
>x0=fmin(f,0,1); // compute point of minimum
>label("Rel. Min.",x0,f(x0),pos="lc"): // add a label there
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img066.png)

There are also text boxes.

Terjemahan

Ada juga kotak teks.


```text
>plot2d(&f(x),-1,1,-2,2); // function
>plot2d(&diff(f(x),x),>add,style="--",color=red); // derivative
>labelbox(["f","f'"],["-","--"],[black,red]): // label box
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img067.png)


```text
>plot2d(["exp(x)","1+x"],color=[black,blue],style=["-","-.-"]):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img068.png)


```text
>gridstyle("->",color=gray,textcolor=gray,framecolor=gray);  ...
> plot2d("x^3-x",grid=1);   ...
> settitle("y=x^3-x",color=black); ...
> label("x",2,0,pos="bc",color=gray);  ...
> label("y",0,6,pos="cl",color=gray); ...
> reset():
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img069.png)

For even more control, the x-axis and the y-axis can be done manually.

The command fullwindow() expands the plot window since we no longer need place for labels outside the plot window. Use shrinkwindow() or reset() to reset to the defaults.

Terjemahan

Untuk kendali yang lebih penuh, sumbu x dan sumbu y dapat dibuat secara manual.

Perintah fullwindow() memperluas jendela plot karena kita tidak lagi memerlukan ruang untuk label di luar jendela plot. Gunakan shrinkwindow() atau reset() untuk mengembalikan pengaturan bawaan.


```text
>fullwindow; ...
> gridstyle(color=darkgray,textcolor=darkgray); ...
> plot2d(["2^x","1","2^(-x)"],a=-
2,b=2,c=0,d=4,<grid,color=4:6,<frame); ...
> xaxis(0,-2:1,style="->"); xaxis(0,2,"x",<axis); ...
> yaxis(0,4,"y",style="->"); ...
> yaxis(-2,1:4,>left); ...
> yaxis(2,2^(-2:2),style=".",<left); ...
> labelbox(["2^x","1","2^-x"],colors=4:6,x=0.8,y=0.2); ...
> reset:
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img070.png)

Here is another example, where Unicode strings are used and axes outside the plot area.

Terjemahan

Berikut contoh lain, yang memakai string Unicode dan sumbu di luar area plot.


```text
>aspect(1.5);
>plot2d(["sin(x)","cos(x)"],0,2pi,color=[red,green],<grid,<frame)
; ...
> xaxis(-1.1,
(0:2)*pi,xt=["0",u"&pi;",u"2&pi;"],style="-",>ticks,>zero);  ...
> xgrid((0:0.5:2)*pi,<ticks); ...
> yaxis(-0.1*pi,-1:0.2:1,style="-",>zero,>grid); ...
>
labelbox(["sin","cos"],colors=[red,green],x=0.5,y=0.2,>left); ...
> xlabel(u"&phi;"); ylabel(u"f(&phi;)"):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img071.png)

## Plotting 2D Data

If x and y are data vectors, these data will be used as x- and y-coordinates of a curve. In this case, a, b, c, and d, or a radius r can be specified, or the plot window will adjust automatically to the data. Alternatively, >square can be set to keep a square aspect ratio.

Plotting an expression is only an abbreviation for data plots. For data plots, you need one or more rows of x- values, and one or more rows of y-values. From the range and the x-values the plot2d function will compute the data to plot, by default with adaptive evaluation of the function. For point plots use ">points", for mixed lines and points use ">addpoints".

But you can enter data directly.

- Use row vectors for x and y for one function.
- Matrices for x and y are plotted line by line. Here is an example with one row for x and y.
Terjemahan

Memplot Data 2D

Jika x dan y adalah vektor data, data tersebut dipakai sebagai koordinat x dan y suatu kurva. Dalam hal ini, a, b, c, d, atau radius r dapat ditentukan, atau jendela plot akan menyesuaikan diri dengan data secara otomatis. Alternatifnya, >square dapat diatur untuk mempertahankan rasio aspek persegi.

Memplot ekspresi hanyalah singkatan dari plot data. Untuk plot data, Anda memerlukan satu baris atau lebih nilai x dan satu baris atau lebih nilai y. Dari rentang dan nilai x, fungsi plot2d menghitung data yang akan diplot, secara bawaan dengan evaluasi adaptif. Untuk plot titik gunakan ">points", dan untuk gabungan garis dan titik gunakan ">addpoints".

Tetapi Anda juga dapat memasukkan data secara langsung.

- Gunakan vektor baris untuk x dan y bagi satu fungsi.
- Matriks untuk x dan y diplot baris demi baris. Berikut contoh dengan satu baris untuk x dan y.

```text
>x=-10:0.1:10; y=exp(-x^2)*x; plot2d(x,y):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img072.png)

Data can also be plotted as points. Use points=true for this. The plot works like polygons, but draws only the corners.

- style="...": Select from "[]", "<>", "o", ".", "..", "+", "*", "[]#", "<>#", "o#", "..#", "#", "|".
To plot sets of points use >points. If the color is a vector of colors, each points gets a different color. For a matrix of coordinates and a column vector, the color applies to the rows of the matrix. The parameter >addpoints adds points to line segments for plots of data.

Terjemahan

Data juga dapat diplot sebagai titik. Gunakan points=true untuk itu. Plotnya bekerja seperti poligon, tetapi hanya menggambar sudut-sudutnya.

- style="...": pilih dari "[]", "<>", "o", ".", "..", "+", "*", "[]#", "<>#", "o#", "..#", "#", "|".
Untuk memplot sekumpulan titik, gunakan >points. Jika color berupa vektor warna, setiap titik mendapat warna berbeda. Untuk matriks koordinat dan vektor kolom, warna berlaku untuk baris-baris matriks. Parameter >addpoints menambahkan titik pada ruas garis untuk plot data.


```text
>xdata=[1,1.5,2.5,3,4]; ydata=[3,3.1,2.8,2.9,2.7]; // data
>plot2d(xdata,ydata,a=0.5,b=4.5,c=2.5,d=3.5,style="."); // lines
>plot2d(xdata,ydata,>points,>add,style="o"): // add points
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img073.png)


```text
>p=polyfit(xdata,ydata,1); // get regression line
>plot2d("polyval(p,x)",>add,color=red): // add plot of line
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img074.png)

## Menggambar Daerah Yang Dibatasi Kurva

Data plots are really polygons. We can also plot curves or filled curves.

- filled=true fills the plot.
- style="...": Select from "#", "/", "\", "\/".
- fillcolor: See above for available colors. The fill color is determined by the argument "fillcolor", and on optional <outline prevents drawing the boundary for all styles but the default one.
Terjemahan

Plot data sebenarnya adalah poligon. Kita juga dapat memplot kurva atau kurva berisi (terisi warna).

- filled=true mengisi plot.
- style="...": pilih dari "#", "/", "\", "\/".
- fillcolor: lihat di atas untuk warna yang tersedia. Warna isi ditentukan oleh argumen "fillcolor", dan <outline opsional mencegah penggambaran batas untuk semua gaya kecuali gaya bawaan.

```text
>t=linspace(0,2pi,1000); // parameter for curve
>x=sin(t)*exp(t/pi); y=cos(t)*exp(t/pi); // x(t) and y(t)
>figure(1,2); aspect(16/9)
>figure(1); plot2d(x,y,r=10); // plot curve
>figure(2); plot2d(x,y,r=10,>filled,style="/",fillcolor=red); //
fill curve
>figure(0):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img075.png)

In the following examples we plot a filled ellips and two filled hexagons using a closed curve with 6 points with different fill style.

Terjemahan

Pada contoh berikut, kita memplot sebuah elips berisi dan dua segi enam berisi memakai kurva tertutup dengan 6 titik dan gaya isi yang berbeda.


```text
>x=linspace(0,2pi,1000);
plot2d(sin(x),cos(x)*0.5,r=1,>filled,style="/"):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img076.png)


```text
>t=linspace(0,2pi,6); ...
>plot2d(cos(t),sin(t),>filled,style="/",fillcolor=red,r=1.2):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img077.png)


```text
>t=linspace(0,2pi,6); plot2d(cos(t),sin(t),>filled,style="#"):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img078.png)

Another example is a septagon, which we create with 7 points on the unit circle.

Terjemahan

Contoh lain adalah segi tujuh, yang kita buat dengan 7 titik pada lingkaran satuan.


```text
>t=linspace(0,2pi,7);  ...
> plot2d(cos(t),sin(t),r=1,>filled,style="/",fillcolor=red):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img079.png)

The following is the set of the maximal value of four linear conditions less than or equal 3. This is A[k].v<=3 for all rows of A. To get nice corners, we use n relatively large.

Terjemahan

Berikut adalah himpunan nilai maksimum dari empat kondisi linear yang kurang dari atau sama dengan 3, yaitu A[k].v<=3 untuk semua baris A. Agar sudut-sudutnya tampak bagus, kita memakai n yang relatif besar.


```text
>A=[2,1;1,2;-1,0;0,-1];
>function f(x,y) := max([x,y].A');
>plot2d("f",r=4,level=[0;3],color=green,n=111):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img080.png)

The main point of the matrix language is that it allows to generate tables of functions easily.

Terjemahan

Inti dari bahasa matriks adalah memungkinkan pembuatan tabel fungsi dengan mudah.


```text
>t=linspace(0,2pi,1000); x=cos(3*t); y=sin(4*t);
```

We now have vectors x and y of values. plot2d() can plot these values as a curve connecting the points. The plot can be filled. In this case this yields a nice result due to the winding rule, which is used for the fill.

Terjemahan

Sekarang kita punya vektor x dan y. plot2d() dapat memplot nilai-nilai ini sebagai kurva yang menghubungkan titik-titik tersebut. Plot dapat diisi. Dalam hal ini hasilnya bagus karena aturan lilitan (winding rule) yang dipakai untuk pengisian.


```text
>plot2d(x,y,<grid,<frame,>filled):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img081.png)

A vector of intervals is plotted against x values as a filled region between lower and upper values of the intervals.

This is can be useful to plot errors of the computation. But it can also be used to plot statistical errors.

Terjemahan

Vektor interval diplot terhadap nilai x sebagai daerah terisi di antara batas bawah dan batas atas interval. Hal ini dapat berguna untuk memplot galat perhitungan, tetapi juga dapat dipakai untuk memplot galat statistik.


```text
>t=0:0.1:1; ...
> plot2d(t,interval(t-
random(size(t)),t+random(size(t))),style="|");  ...
> plot2d(t,t,add=true):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img082.png)

If x is a sorted vector, and y is a vector of intervals, then plot2d will plot the filled ranges of the intervals in the plane.The fill styles are the same as the styles of polygons.

Terjemahan

Jika x adalah vektor terurut dan y adalah vektor interval, plot2d akan memplot rentang interval yang terisi pada bidang. Gaya isinya sama dengan gaya pada poligon.


```text
>t=-1:0.01:1; x=~t-0.01,t+0.01~; y=x^3-x;
>plot2d(t,y):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img083.png)

It is possible to fill regions of values for a specific function. For this, level must be a 2xn matrix. The first row are the lower bounds and the second row contains the upper bounds.

Terjemahan

Daerah nilai untuk suatu fungsi tertentu dapat diisi. Untuk itu, level harus berupa matriks 2xn. Baris pertama adalah batas bawah dan baris kedua adalah batas atas.


```text
>expr := "2*x^2+x*y+3*y^4+y"; // define an expression f(x,y)
>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <=
1
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img084.png)

We can also fill ranges of values like

Rumus LaTeX: -1 \le (x^2+y^2)^2-x^2+y^2 \le 0.

Terjemahan

Kita juga dapat mengisi rentang nilai seperti

[Tempel tangkapan layar hasil perintah di atas]


```text
>plot2d("(x^2+y^2)^2-x^2+y^2",r=1.2,level=[-1;0],style="/"):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img085.png)


```text
>plot2d("cos(x)","sin(x)^3",xmin=0,xmax=2pi,>filled,style="/"):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img086.png)

## Grafik Fungsi Parametrik

The x-values need not be sorted. (x,y) simply describes a curve. If x is sorted, the curve is a graph of a function.

In the following example, we plot the spiral

Rumus LaTeX: \gamma(t) = t \cdot (\cos(2\pi t),\sin(2\pi t))

Terjemahan

Nilai-nilai x tidak harus terurut. (x,y) hanya menggambarkan sebuah kurva. Jika x terurut, kurvanya adalah grafik sebuah fungsi.

Pada contoh berikut, kita memplot spiral

[Tempel tangkapan layar hasil perintah di atas]

We either need to use very many points for a smooth look or the function adaptive() to evaluate the expressions (see the function adaptive() for more details).

Terjemahan

Kita perlu memakai titik yang sangat banyak agar tampilan mulus, atau memakai fungsi adaptive() untuk mengevaluasi ekspresi (lihat fungsi adaptive() untuk rincian lebih lanjut).


```text
>t=linspace(0,1,1000); ...
>plot2d(t*cos(2*pi*t),t*sin(2*pi*t),r=1):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img087.png)

Alternatively, it is possible to use two expressions for curves. The following plots the same curve as above.

Terjemahan

Alternatifnya, kurva dapat dibuat dengan dua ekspresi. Berikut memplot kurva yang sama dengan di atas.


```text
>plot2d("x*cos(2*pi*x)","x*sin(2*pi*x)",xmin=0,xmax=1,r=1):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img088.png)


```text
>t=linspace(0,1,1000); r=exp(-t); x=r*cos(2pi*t); y=r*sin(2pi*t);
>plot2d(x,y,r=1):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img089.png)

In the next example, we plot the curve

Rumus LaTeX: \gamma(t) = (r(t) \cos(t), r(t) \sin(t))

Terjemahan

Pada contoh berikutnya, kita memplot kurva

[Tempel tangkapan layar hasil perintah di atas]

with

Rumus LaTeX: r(t) = 1 + \dfrac{\sin(3t)}{2}.

Terjemahan

dengan

[Tempel tangkapan layar hasil perintah di atas]


```text
>t=linspace(0,2pi,1000); r=1+sin(3*t)/2; x=r*cos(t);
y=r*sin(t); ...
>plot2d(x,y,>filled,fillcolor=red,style="/",r=1.5):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img090.png)

## Menggambar Grafik Bilangan Kompleks

An array of complex numbers can also be plotted. Then the grid points will be connected. If a number of grid lines is specified (or a 1x2 vector of grid lines) in the argument cgrid only those grid lines are visible.

A matrix of complex numbers will automatically plot as a grid in the complex plane.

In the following example, we plot the image of the unit circle under the exponential function. The cgrid parameter hides some of the grid curves.

Terjemahan

Larik bilangan kompleks juga dapat diplot. Titik-titik kisinya akan dihubungkan. Jika jumlah garis kisi ditentukan (atau vektor 1x2 garis kisi) pada argumen cgrid, hanya garis kisi tersebut yang terlihat.

Matriks bilangan kompleks secara otomatis diplot sebagai kisi pada bidang kompleks.

Pada contoh berikut, kita memplot bayangan lingkaran satuan di bawah fungsi eksponensial. Parameter cgrid menyembunyikan sebagian kurva kisi.


```text
>aspect(); r=linspace(0,1,50); a=linspace(0,2pi,80)';
z=r*exp(I*a);...
>plot2d(z,a=-1.25,b=1.25,c=-1.25,d=1.25,cgrid=10):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img091.png)


```text
>aspect(1.25); r=linspace(0,1,50); a=linspace(0,2pi,200)';
z=r*exp(I*a);
>plot2d(exp(z),cgrid=[40,10]):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img092.png)


```text
>r=linspace(0,1,10); a=linspace(0,2pi,40)'; z=r*exp(I*a);
>plot2d(exp(z),>points,>add):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img093.png)

A vector of complex numbers is automatically plotted as a curve in the complex plane with real part and imaginary part.

In the example, we plot the unit circle with

Rumus LaTeX: \gamma(t) = e^{it}

Terjemahan

Vektor bilangan kompleks secara otomatis diplot sebagai kurva pada bidang kompleks dengan bagian real dan bagian imajinernya.

Pada contoh ini, kita memplot lingkaran satuan dengan

[Tempel tangkapan layar hasil perintah di atas]


```text
>t=linspace(0,2pi,1000); ...
```


```text
>plot2d(exp(I*t)+exp(4*I*t),r=2):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img094.png)

## Statistical Plots

There are many functions which are specialized on statistical plots. One of the often used plots is a column plot.

A cumulative sum of a 0-1-normal distributed values produces a random walk.

Terjemahan

Plot Statistik

Ada banyak fungsi yang khusus untuk plot statistik. Salah satu yang sering dipakai adalah plot kolom.

Jumlah kumulatif nilai-nilai berdistribusi normal 0-1 menghasilkan random walk (jalan acak).


```text
>plot2d(cumsum(randnormal(1,1000))):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img095.png)

Using two rows shows a walk in two dimensions.

Terjemahan

Memakai dua baris menampilkan jalan acak dalam dua dimensi.


```text
>X=cumsum(randnormal(2,1000)); plot2d(X[1],X[2]):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img096.png)


```text
>columnsplot(cumsum(random(10)),style="/",color=blue):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img097.png)

It can also show strings as labels.

Terjemahan

Plot ini juga dapat menampilkan string sebagai label.


```text
>months=["Jan","Feb","Mar","Apr","May","Jun", ...
>  "Jul","Aug","Sep","Oct","Nov","Dec"];
>values=[10,12,12,18,22,28,30,26,22,18,12,8];
>columnsplot(values,lab=months,color=red,style="-");
>title("Temperature"):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img098.png)


```text
>k=0:10;
>plot2d(k,bin(10,k),>bar):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img099.png)


```text
>plot2d(k,bin(10,k)); plot2d(k,bin(10,k),>points,>add):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img100.png)


```text
>plot2d(normal(1000),normal(1000),>points,grid=6,style=".."):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img101.png)


```text
>plot2d(normal(1,1000),>distribution,style="O"):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img102.png)


```text
>plot2d("qnormal",0,5;2.5,0.5,>filled):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img103.png)

To plot an experimental statistical distribution, you can use distribution=n with plot2d.

Terjemahan

Untuk memplot distribusi statistik hasil percobaan, Anda dapat memakai distribution=n pada plot2d.


```text
>w=randexponential(1,1000); // exponential distribution
>plot2d(w,>distribution): // or distribution=n with n intervals
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img104.png)

Or you can compute the distribution from the data and plot the result with >bar in plot3d, or with a column plot.

Terjemahan

Atau Anda dapat menghitung distribusi dari data lalu memplot hasilnya dengan >bar pada plot3d, atau dengan plot kolom.


```text
>w=normal(1000); // 0-1-normal distribution
>{x,y}=histo(w,10,v=[-6,-4,-2,-1,0,1,2,4,6]); // interval bounds
v
>plot2d(x,y,>bar):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img105.png)

The statplot() function sets the style with a simple string.

Terjemahan

Fungsi statplot() mengatur gaya dengan string sederhana.


```text
>statplot(1:10,cumsum(random(10)),"b"):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img106.png)


```text
>n=10; i=0:n; ...
>plot2d(i,bin(n,i)/2^n,a=0,b=10,c=0,d=0.3); ...
>plot2d(i,bin(n,i)/
2^n,points=true,style="ow",add=true,color=blue):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img107.png)

Moreover, data can be plotted as bars. In this case, x should be sorted and one element longer than y. The bars will extend from x[i] to x[i+1] with values y[i]. If x has the same size as y, it will be extended by one element with the last spacing.

Fill styles can be used just as above.

Terjemahan

Selain itu, data dapat diplot sebagai batang. Dalam hal ini, x harus terurut dan satu elemen lebih panjang daripada y. Batang membentang dari x[i] sampai x[i+1] dengan nilai y[i]. Jika x berukuran sama dengan y, x diperpanjang satu elemen dengan jarak terakhir.

Gaya isi dapat dipakai seperti di atas.


```text
>n=10; k=bin(n,0:n); ...
>plot2d(-0.5:n+0.5,k,bar=true,fillcolor=lightgray):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img108.png)

The data for bar plots (bar=1) and histograms (histogram=1) can either be explicitly given in xv and yv, or can be computed from an empirical distribution in xv with >distribution (or distribution=n). Histograms of xv values will be computed automatically with >histogram. If >even is specified, the xv values will be counted in integer intervals.

Terjemahan

Data untuk plot batang (bar=1) dan histogram (histogram=1) dapat diberikan secara eksplisit pada xv dan yv, atau dihitung dari distribusi empiris pada xv dengan >distribution (atau distribution=n). Histogram nilai xv dihitung otomatis dengan >histogram. Jika >even ditentukan, nilai xv dihitung pada interval bilangan bulat.


```text
>plot2d(normal(10000),distribution=50):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img109.png)


```text
>k=0:10; m=bin(10,k); x=(0:11)-0.5; plot2d(x,m,>bar):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img110.png)


```text
>columnsplot(m,k):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img111.png)


```text
>plot2d(random(600)*6,histogram=6):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img112.png)

For distributions, there is the parameter distribution=n, which counts values automatically and prints the relative distribution with n sub-intervals.

Terjemahan

Untuk distribusi, ada parameter distribution=n yang menghitung nilai secara otomatis dan mencetak distribusi relatif dengan n subinterval.


```text
>plot2d(normal(1,1000),distribution=10,style="\/"):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img113.png)

With the parameter even=true, this will use integer intervals.

Terjemahan

Dengan parameter even=true, interval yang dipakai adalah interval bilangan bulat.


```text
>plot2d(intrandom(1,1000,10),distribution=10,even=true):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img114.png)

Note that there are many statistical plots, which might be useful. Have a look at the tutorial about statistics.

Terjemahan

Perhatikan bahwa ada banyak plot statistik yang mungkin berguna. Lihat tutorial tentang statistik.


```text
>columnsplot(getmultiplicities(1:6,intrandom(1,6000,6))):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img115.png)


```text
>plot2d(normal(1,1000),>distribution); ...
>  plot2d("qnormal(x)",color=red,thickness=2,>add):
```

[Tempel tangkapan layar hasil perintah di atas]

There are also many special plots for statistics. A boxplot shows the quartiles of this distribution and lots of outliers. By definition, outliers in a boxplot are data which exceed 1.5 times the middle 50% range of the plot.

Terjemahan

Ada juga banyak plot khusus untuk statistik. Boxplot menunjukkan kuartil distribusi dan banyak pencilan. Menurut definisi, pencilan pada boxplot adalah data yang melebihi 1,5 kali rentang 50% tengah dari plot.


```text
>M=normal(5,1000); boxplot(quartiles(M)):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img116.png)

## Implicit Functions

Implicit plots show level lines solving f(x,y)=level, where "level" can be a single value or a vector of values. If level="auto", there will be nc level lines, which will spread between the minimum and the maximum of the function evenly. Darker or lighter color can be added with >hue to indicate value of the function. For implicit functions, xv must be a function or an expression of the parameters x and y, or, alternatively, xv can be a matrix of values.

Euler can mark the level lines

Rumus LaTeX: f(x,y) = c

Terjemahan

Fungsi Implisit

Plot implisit menampilkan garis level yang menyelesaikan f(x,y)=level, dengan "level" dapat berupa satu nilai atau vektor nilai. Jika level="auto", akan ada nc garis level yang tersebar merata antara nilai minimum dan maksimum fungsi. Warna yang lebih gelap atau lebih terang dapat ditambahkan dengan >hue untuk menunjukkan nilai fungsi. Untuk fungsi implisit, xv harus berupa fungsi atau ekspresi dalam parameter x dan y, atau xv dapat berupa matriks nilai.

Euler dapat menandai garis level

[Tempel tangkapan layar hasil perintah di atas]

of any function.

To draw the set f(x,y)=c for one or more constants c you can use plot2d() with its implicit plots in the plane. The parameter for c is level=c, where c can be vector of level lines. Additionally, a color scheme can be drawn in the background to indicate the value of the function for each point in the plot. The parameter "n" determines the fineness of the plot.

Terjemahan

dari fungsi apa pun.

Untuk menggambar himpunan f(x,y)=c untuk satu atau lebih konstanta c, Anda dapat memakai plot2d() dengan plot implisitnya pada bidang. Parameter untuk c adalah level=c, dengan c dapat berupa vektor garis level. Selain itu, skema warna dapat digambar di latar belakang untuk menunjukkan nilai fungsi di setiap titik pada plot. Parameter "n" menentukan kehalusan plot.


```text
>aspect(1.5);
>plot2d("x^2+y^2-x*y-x",r=1.5,level=0,contourcolor=red):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img117.png)


```text
>expr := "2*x^2+x*y+3*y^4+y"; // define an expression f(x,y)
```


```text
>plot2d(expr,level=0): // Solutions of f(x,y)=0
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img118.png)


```text
>plot2d(expr,level=0:0.5:20,>hue,contourcolor=white,n=200): //
nice
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img119.jpeg)


```text
>plot2d(expr,level=0:0.5:20,>hue,>spectral,n=200,grid=4): //
nicer
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img120.jpeg)

This works for data plots too. But you will have to specify the ranges for the axis labels.

Terjemahan

Hal ini juga berlaku untuk plot data, tetapi Anda harus menentukan rentang untuk label sumbu.


```text
>x=-2:0.05:1; y=x'; z=expr(x,y);
>plot2d(z,level=0,a=-1,b=2,c=-2,d=1,>hue):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img121.jpeg)


```text
>plot2d("x^3-y^2",>contour,>hue,>spectral):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img122.jpeg)


```text
>plot2d("x^3-y^2",level=0,contourwidth=3,>add,contourcolor=red):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img123.jpeg)


```text
>z=z+normal(size(z))*0.2;
>plot2d(z,level=0.5,a=-1,b=2,c=-2,d=1):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img124.png)


```text
>plot2d(expr,level=[0:0.2:5;0.05:0.2:5.05],color=lightgray):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img125.jpeg)


```text
>plot2d("x^2+y^3+x*y",level=1,r=4,n=100):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img126.png)


```text
>plot2d("x^2+2*y^2-
x*y",level=0:0.1:10,n=100,contourcolor=white,>hue):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img127.jpeg)

It is also possible to fill the set

Rumus LaTeX: a \le f(x,y) \le b

Terjemahan

Himpunan

[Tempel tangkapan layar hasil perintah di atas]

with a level range.

It is possible to fill regions of values for a specific function. For this, level must be a 2xn matrix. The first row are the lower bounds and the second row contains the upper bounds.

Terjemahan

juga dapat diisi dengan rentang level.

Daerah nilai untuk suatu fungsi tertentu dapat diisi. Untuk itu, level harus berupa matriks 2xn. Baris pertama adalah batas bawah dan baris kedua adalah batas atas.


```text
>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <=
1
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img128.png)

Implicit plots can also show ranges of levels. Then level must be a 2xn matrix of level intervals, where the first row contains the start and the second row the end of each interval. Alternatively, a simple row vector can be used for level, and a parameter dl extends the level values to intervals.

Terjemahan

Plot implisit juga dapat menampilkan rentang level. Dalam hal ini level harus berupa matriks 2xn interval level, dengan baris pertama berisi awal dan baris kedua berisi akhir setiap interval. Alternatifnya, vektor baris sederhana dapat dipakai untuk level, dan parameter dl memperluas nilai level menjadi interval.


```text
>plot2d("x^4+y^4",r=1.5,level=[0;1],color=blue,style="/"):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img129.png)


```text
>plot2d("x^2+y^3+x*y",level=[0,2,4;1,3,5],style="/",r=2,n=100):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img130.png)


```text
>plot2d("x^2+y^3+x*y",level=-10:20,r=2,style="-",dl=0.1,n=100):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img131.png)


```text
>plot2d("sin(x)*cos(y)",r=pi,>hue,>levels,n=100):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img132.jpeg)

It is also possible to mark a region

Rumus LaTeX: a \le f(x,y) \le b.

Terjemahan

Suatu daerah a  f(x,y)  b juga dapat ditandai. ≤ ≤

[Tempel tangkapan layar hasil perintah di atas]

This is done by adding a level with two rows.

Terjemahan

Hal ini dilakukan dengan menambahkan level dengan dua baris.


```text
>plot2d("(x^2+y^2-1)^3-x^2*y^3",r=1.3, ...
>  style="#",color=red,<outline, ...
>  level=[-2;0],n=100):
```

[Tempel tangkapan layar hasil perintah di atas]

It is possible to specify a specific level. E.g., we can plot the solution of an equation like

Rumus LaTeX: x^3-xy+x^2y^2=6

Terjemahan

Dimungkinkan untuk menentukan level tertentu. Misalnya, kita dapat memplot solusi persamaan seperti

[Tempel tangkapan layar hasil perintah di atas]


```text
>plot2d("x^3-x*y+x^2*y^2",r=6,level=1,n=100):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img133.png)


```text
>function starplot1 (v, style="/", color=green, lab=none) ...
$  if !holding() then clg; endif;
$  w=window(); window(0,0,1024,1024);
$  h=holding(1);
$  r=max(abs(v))*1.2;
$  setplot(-r,r,-r,r);
$  n=cols(v); t=linspace(0,2pi,n);
$  v=v|v[1]; c=v*cos(t); s=v*sin(t);
$  cl=barcolor(color); st=barstyle(style);
$  loop 1 to n
$    polygon([0,c[#],c[#+1]],[0,s[#],s[#+1]],1);
$    if lab!=none then
$      rlab=v[#]+r*0.1;
$      {col,row}=toscreen(cos(t[#])*rlab,sin(t[#])*rlab);
$      ctext(""+lab[#],col,row-textheight()/2);
$    endif;
$  end;
$  barcolor(cl); barstyle(st);
$  holding(h);
$  window(w);
$endfunction
```

There is no grid or axis ticks here. Moreover, we use the full window for the plot.

We call reset before we test this plot to restore the graphics defaults. This is not necessary, if you are sure that your plot works.

Terjemahan

Di sini tidak ada grid maupun tanda sumbu. Selain itu, kita memakai seluruh jendela untuk plot.

Kita memanggil reset sebelum mencoba plot ini untuk mengembalikan pengaturan grafik bawaan. Hal ini tidak diperlukan jika Anda yakin plot Anda berfungsi.


```text
>reset; starplot1(normal(1,10)+5,color=red,lab=1:10):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img134.png)

Sometimes, you may want to plot something that plot2d cannot do, but almost.

In the following function, we do a logarithmic impulse plot. plot2d can do logarithmic plots, but not for impulse bars.

Terjemahan

Kadang Anda ingin memplot sesuatu yang tidak dapat dilakukan plot2d, tetapi hampir bisa.

Pada fungsi berikut, kita membuat plot impuls logaritmik. plot2d dapat membuat plot logaritmik, tetapi tidak untuk batang impuls.


```text
>function logimpulseplot1 (x,y) ...
$  {x0,y0}=makeimpulse(x,log(y)/log(10));
$  plot2d(x0,y0,>bar,grid=0);
$  h=holding(1);
$  frame();
$  xgrid(ticks(x));
$  p=plot();
$  for i=-10 to 10;
$    if i<=p[4] and i>=p[3] then
$       ygrid(i,yt="10^"+i);
$    endif;
$  end;
$  holding(h);
$endfunction
```

Let us test it with exponentially distributed values.

Terjemahan

Mari kita uji dengan nilai-nilai berdistribusi eksponensial.


```text
>aspect(1.5); x=1:10; y=-log(random(size(x)))*200; ...
>logimpulseplot1(x,y):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img135.png)

Let us animate a 2D curve using direct plots. The plot(x,y) command simply plots a curve into the plot window. setplot(a,b,c,d) sets this window.

The wait(0) function forces the plot to appear on the graphics windows. Otherwise, the redraw takes place in sparse time intervals.

Terjemahan

Mari kita menganimasikan kurva 2D memakai plot langsung. Perintah plot(x,y) cukup memplot kurva ke jendela plot. setplot(a,b,c,d) mengatur jendela ini.

Fungsi wait(0) memaksa plot muncul pada jendela grafik. Jika tidak, penggambaran ulang hanya terjadi pada selang waktu yang jarang.


```text
>function animliss (n,m) ...
$t=linspace(0,2pi,500);
$f=0;
$c=framecolor(0);
$l=linewidth(2);
$setplot(-1,1,-1,1);
$repeat
$  clg;
$  plot(sin(n*t),cos(m*t+f));
$  wait(0);
$  if testkey() then break; endif;
$  f=f+0.02;
$end;
$framecolor(c);
$linewidth(l);
$endfunction
```

Press any key to stop this animation.

Terjemahan

Tekan tombol apa saja untuk menghentikan animasi ini.


```text
>animliss(2,3); // lihat hasilnya, jika sudah puas, tekan ENTER
```

## Logarithmic Plots

EMT uses the "logplot" parameter for logarithmic scales. Logarithmic plots can be plotted either using a logarithmic scale in y with logplot=1, or using logarithmic scales in x and y with logplot=2, or in x with logplot=3.

- logplot=1: y-logarithmic - logplot=2: x-y-logarithmic - logplot=3: x-logarithmic
Terjemahan

Plot Logaritmik

EMT memakai parameter "logplot" untuk skala logaritmik. Plot logaritmik dapat dibuat dengan skala logaritmik pada y dengan logplot=1, skala logaritmik pada x dan y dengan logplot=2, atau pada x dengan logplot=3.

- logplot=1: y logaritmik; logplot=2: x dan y logaritmik; logplot=3: x logaritmik

```text
>plot2d("exp(x^3-x)*x^2",1,5,logplot=1):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img136.png)


```text
>plot2d("exp(x+sin(x))",0,100,logplot=1):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img137.png)


```text
>plot2d("exp(x+sin(x))",10,100,logplot=2):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img138.png)


```text
>plot2d("gamma(x)",1,10,logplot=1):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img139.png)


```text
>plot2d("log(x*(2+sin(x/100)))",10,1000,logplot=3):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img140.png)

This does also work with data plots.

Terjemahan

Hal ini juga berlaku untuk plot data.


```text
>x=10^(1:20); y=x^2-x;
>plot2d(x,y,logplot=2):
```


![gambar](../Images/TugasAplikom5-6Raisya25030630111/img141.png)


```text
>
```

## Rujukan Lengkap Fungsi plot2d()


```text
function plot2d (xv, yv, btest, a, b, c, d, xmin, xmax, r, n,  .. logplot, grid, frame, framecolor, square, color,
thickness, style, .. auto, add, user, delta, points, addpoints, pointstyle, bar, histogram,  .. distribution, even,
steps, own, adaptive, hue, level, contour,  .. nc, filled, fillcolor, outline, title, xl, yl, maps, contourcolor, ..
contourwidth, ticks, margin, clipping, cx, cy, insimg, spectral,  .. cgrid, vertical, smaller, dl, niveau, levels)
```

Multipurpose plot function for plots in the plane (2D plots). This function can do plots of functions of one variables, data plots, curves in the plane, bar plots, grids of complex numbers, and implicit plots of functions of two variables.

Parameters


```text
x,y       : equations, functions or data vectors a,b,c,d   : Plot area (default a=-2,b=2) r         : if r is set,
then a=cx-r, b=cx+r, c=cy-r, d=cy+r r can be a vector [rx,ry] or a vector [rx1,rx2,ry1,ry2]. xmin,xmax : range of
the parameter for curves auto      : Determine y-range automatically (default) square    : if true, try to keep
square x-y-ranges n         : number of intervals (default is adaptive) grid      : 0 = no grid and labels, 1 = axis
only, 2 = normal grid (see below for the number of grid lines) 3 = inside axis 4 = no grid 5 = full grid including
margin 6 = ticks at the frame 7 = axis only 8 = axis only, sub-ticks frame     : 0 = no frame framecolor: color of
the frame and the grid margin    : number between 0 and 0.4 for the margin around the plot color     : Color of
curves. If this is a vector of colors, it will be used for each row of a matrix of plots. In the case of point
plots, it should be a column vector. If a row vector or a full matrix of colors is used for point plots, it will be
used for each data point. thickness : line thickness for curves This value can be smaller than 1 for very thin
lines. style     : Plot style for lines, markers, and fills. For points use "[]", "<>", ".", "..", "...", "*", "+",
"|", "-", "o" "[]#", "<>#", "o#" (filled shapes) "[]w", "<>w", "ow" (non-transparent) For lines use "-", "--", "-.",
".", ".-.", "-.-", "->" For filled polygons or bar plots use "#", "#O", "O", "/", "\", "\/", "+", "|", "-", "t"
points    : plot single points instead of line segments addpoints : if true, plots line segments and points add
: add the plot to the existing plot user      : enable user interaction for functions delta     : step size for user
interaction bar       : bar plot (x are the interval bounds, y the interval values) histogram : plots the
frequencies of x in n subintervals distribution=n : plots the distribution of x with n subintervals even      : use
inter values for automatic histograms. steps     : plots the function as a step function (steps=1,2) adaptive  : use
adaptive plots (n is the minimal number of steps) level     : plot level lines of an implicit function of two
variables outline   : draws boundary of level ranges.
If the level value is a 2xn matrix, ranges of levels will be drawn in the color using the given fill style. If
outline is true, it will be drawn in the contour color. Using this feature, regions of f(x,y) between limits can be
marked.
hue       : add hue color to the level plot to indicate the function value contour   : Use level plot with automatic
levels nc        : number of automatic level lines title     : plot title (default "") xl, yl    : labels for the x-
and y-axis smaller   : if >0, there will be more space to the left for labels. vertical  : Turns vertical labels on
or off. This changes the global variable verticallabels locally for one plot. The value 1 sets only vertical text,
the value 2 uses vertical numerical labels on the y axis. filled    : fill the plot of a curve fillcolor : fill
color for bar and filled curves outline   : boundary for filled polygons logplot   : set logarithmic plots 1 =
logplot in y, 2 = logplot in xy, 3 = logplot in x own       : A string, which points to an own plot routine. With
>user, you get the same user interaction as in plot2d. The range will be set before each call to your function. maps
: map expressions (0 is faster), functions are always mapped. contourcolor : color of contour lines contourwidth :
width of contour lines clipping  : toggles the clipping (default is true) title     : This can be used to describe
the plot. The title will appear above the plot. Moreover, a label for the x and y axis can be added with xl="string"
or yl="string". Other labels can be added with the functions label() or labelbox(). The title can be a unicode
string or an image of a Latex formula. cgrid     : Determines the number of grid lines for plots of complex grids.
Should be a divisor of the the matrix size minus 1 (number of subintervals). cgrid can be a vector [cx,cy].
```

Overview

The function can plot

- expressions, call collections or functions of one variable,
- parametric curves,
- x data against y data,
- implicit functions,
- bar plots,
- complex grids,
- polygons. If a function or expression for xv is given, plot2d() will compute values in the given range using the function or expression. The expression must be an expression in the variable x. The range must be defined in the parameters a and b unless the default range [-2,2] should be used. The y-range will be computed automatically, unless c and d are specified, or a radius r, which yields the range [-r,r] for x and y. For plots of functions, plot2d will use an adaptive evaluation of the function by default. To speed up the plot for complicated functions, switch this off with <adaptive, and optionally decrease the number of intervals n. Moreover, plot2d() will by default use mapping. I.e., it will compute the plot element for element. If your expression or your functions can handle a vector x, you can switch that off with <maps for faster evaluation.
Note that adaptive plots are always computed element for element. If functions or expressions for both xv and for yv are specified, plot2d() will compute a curve with the xv values as x-coordinates and the yv values as y-coordinates. In this case, a range should be defined for the parameter using xmin, xmax. Expressions contained in strings must always be expressions in the parameter variable x.

Terjemahan

Fungsi serbaguna untuk plot pada bidang (plot 2D). Fungsi ini dapat membuat plot fungsi satu variabel, plot data, kurva pada bidang, plot batang, kisi bilangan kompleks, dan plot implisit fungsi dua variabel.

Gambaran umum

Fungsi ini dapat memplot

- ekspresi, call collection, atau fungsi satu variabel,
- kurva parametrik,
- data x terhadap data y,
- fungsi implisit,
- plot batang,
- kisi bilangan kompleks,
- poligon. Jika fungsi atau ekspresi untuk xv diberikan, plot2d() menghitung nilai pada rentang yang diberikan memakai fungsi atau ekspresi tersebut. Ekspresi harus berupa ekspresi dalam variabel x. Rentang harus ditentukan pada parameter a dan b, kecuali rentang bawaan [-2,2] yang dipakai. Rentang y dihitung otomatis, kecuali c dan d ditentukan, atau radius r yang menghasilkan rentang [-r,r] untuk x dan y. Untuk plot fungsi, plot2d secara bawaan memakai evaluasi adaptif. Untuk mempercepat plot fungsi yang rumit, nonaktifkan dengan <adaptive, dan kurangi jumlah interval n bila perlu. Selain itu, plot2d() secara bawaan memakai pemetaan (mapping), yaitu menghitung elemen plot satu per satu. Jika ekspresi atau fungsi Anda dapat menangani vektor x, Anda dapat menonaktifkannya dengan <maps agar evaluasi lebih cepat.
Perhatikan bahwa plot adaptif selalu dihitung elemen demi elemen. Jika fungsi atau ekspresi ditentukan untuk xv dan yv, plot2d() menghitung kurva dengan nilai xv sebagai koordinat x dan nilai yv sebagai koordinat y. Dalam hal ini, rentang untuk parameter harus ditentukan dengan xmin, xmax. Ekspresi yang ditulis dalam string harus selalu berupa ekspresi dalam variabel parameter x.

## 14. Contoh Soal Tambahan

Soal-soal berikut ditulis sendiri sebagai latihan. Soal ditulis dalam LaTeX pada komentar, kemudian diselesaikan dengan EMT. Jalankan setiap perintah di EMT, tempelkan tangkapan layarnya, dan bandingkan hasil dengan perhitungan manual yang diberikan sebagai pemeriksaan.

### Soal 1. Titik potong parabola dan garis


```text
% Diketahui f(x) = x^2 - 2x - 3 dan g(x) = x - 1.
% a) Plot kedua fungsi pada x \in [-3, 5].
% b) Tentukan titik potongnya secara numerik.
>reset; aspect(1.5);
>function f(x) := x^2 - 2*x - 3
```


```text
>function g(x) := x - 1
>plot2d("f",-3,5,color=red,thickness=2);
>plot2d("g",>add,color=blue,thickness=2):
>title("Titik Potong f(x) dan g(x)"):
>function h(x) := f(x) - g(x)
>x1 = solve("h",-1)
>x2 = solve("h",4)
>"Titik potong 1:", [x1, f(x1)]
>"Titik potong 2:", [x2, f(x2)]
```

[Tempel tangkapan layar grafik f(x) dan g(x) beserta hasil titik potong]

Catatan: Titik potong memenuhi f(x) = g(x), yaitu h(x) = x² − 3x − 2 = 0. Dengan rumus kuadrat, x = (3 ± √17)/2, sehingga x  −0,5616 dan x  3,5616. Hasil solve() harus mendekati kedua nilai ini. Tebakan awal −1 dan 4 ≈ ≈ dipilih karena grafik menunjukkan perpotongan di sekitar kedua nilai itu. Nilai y kedua titik sama dengan g(x) = x − 1, yaitu  −1,5616 dan  2,5616. ≈ ≈

### Soal 2. Titik ekstrem fungsi kubik


```text
% Diketahui f(x) = x^3 - 6x^2 + 9x + 1.
% a) Plot f(x) pada x \in [-1, 5].
% b) Tentukan titik maksimum dan minimum lokalnya.
>reset; aspect(1.5);
>function f(x) := x^3 - 6*x^2 + 9*x + 1
>function df(x) := 3*x^2 - 12*x + 9
>plot2d("f",-1,5,color=blue,thickness=2):
>xa = solve("df",0.5); xb = solve("df",4);
>plot2d([xa,xb],[f(xa),f(xb)],>points,>add):
>label("maks",xa,f(xa),pos="ur"); label("min",xb,f(xb),pos="lr");
>"Titik ekstrem:", [xa,f(xa)], [xb,f(xb)]
```

[Tempel tangkapan layar grafik kubik dengan dua titik ekstrem ditandai]

Catatan: Turunan f'(x) = 3x² − 12x + 9 = 3(x−1)(x−3), sehingga titik kritis di x = 1 dan x = 3. Karena f'' (x) = 6x − 12 bernilai −6 di x = 1 (cekung ke bawah) dan +6 di x = 3 (cekung ke atas), maka titik (1, 5) adalah maksimum lokal dan titik (3, 1) adalah minimum lokal.

### Soal 3. Luas daerah di antara parabola dan garis


```text
% Diketahui f(x) = x^2 dan g(x) = 2x + 3.
% a) Gambar daerah yang dibatasi kedua kurva dan arsir.
% b) Hitung luasnya dengan integral numerik:
```


```text
%    L = \int_{-1}^{3} (g(x) - f(x))\,dx
>reset; aspect(1.5);
>function f(x) := x^2
>function g(x) := 2*x + 3
>function h(x) := g(x) - f(x)
>plot2d("f",-2,4,color=red,thickness=2);
>plot2d("g",>add,color=blue,thickness=2);
>xv = linspace(-1,3,200); n = cols(xv);
>Xf = [xv, xv[n:-1:1]];
>Yf = [g(xv), f(xv[n:-1:1])];
>plot2d(Xf,Yf,>filled,style="/",fillcolor=gray,>add):
>luas = integrate("h",-1,3)
```

[Tempel tangkapan layar daerah arsiran di antara parabola dan garis, beserta nilai luas]

Catatan: Perpotongan terjadi saat x² = 2x + 3, yaitu x² − 2x − 3 = 0, sehingga x = −1 dan x = 3. Secara manual, L = [x² + 3x − x³/3] dari −1 sampai 3 = 9 − (−5/3) = 32/3  10,6667. Nilai integrate() harus sama dengan ≈ angka tersebut.

### Soal 4. Kardioid (kurva polar)


```text
% Gambarlah kurva polar r = 1 + \cos(\theta), 0 \le \theta \le 2\
pi,
% dengan x = r\cos\theta dan y = r\sin\theta, lalu isi daerahnya.
>reset; aspect();
>t=linspace(0,2pi,1000); r=1+cos(t);
>x=r*cos(t); y=r*sin(t);
>plot2d(x,y,>filled,style="/",fillcolor=red,r=2,cx=0.5,title="Kar
dioid r=1+cos(t)"):
```

[Tempel tangkapan layar kardioid berarsir]

Catatan: Kurva berbentuk hati dengan lancip di titik asal (saat  = , r = 0) dan jarak terjauh 2 di  = 0. Kurva θ π θ simetris terhadap sumbu x karena cos(−) = cos( ). Luas yang dibatasi adalah (1/2) r² d = 3 /2  4,712. θ θ ∫ θ π ≈

### Soal 5. Kurva Lissajous


```text
% Gambarlah kurva parametrik x = \sin(3t), y = \sin(2t), 0 \le
t \le 2\pi.
>reset; aspect();
>t=linspace(0,2pi,1000);
>plot2d(sin(3*t),sin(2*t),r=1.2,title="Kurva Lissajous 3:2"):
```

[Tempel tangkapan layar kurva Lissajous 3:2]

Catatan: Perbandingan frekuensi 3:2 menghasilkan kurva tertutup dengan tiga puncak mendatar dan dua puncak tegak. Kurva berada di dalam persegi [−1,1]×[−1,1]. Coba ganti 3 dan 2 dengan pasangan bilangan lain dan amati perubahannya.

### Soal 6. Lingkaran sebagai kurva implisit


```text
% Gambarlah lingkaran x^2 + y^2 = 4 dan garis y = x pada bidang
yang sama,
% lalu cari titik potongnya.
>reset; aspect();
>plot2d("x^2+y^2",r=3,level=4,contourcolor=blue);
>plot2d("x",>add,color=red,style="--"):
>title("Lingkaran dan garis y=x"):
```

[Tempel tangkapan layar lingkaran x^2+y^2=4 dan garis y=x]

Catatan: Substitusi y = x ke x² + y² = 4 memberi 2x² = 4, sehingga x = ±√2  ±1,414. Titik potongnya adalah (√2, ≈ √2) dan (−√2, −√2). Pada grafik, garis merah memotong lingkaran tepat di kedua titik itu.

### Soal 7. Data dan garis regresi


```text
% Data: x = 1,...,6 dan y = 2,1; 3,9; 6,2; 7,8; 10,1; 12,2.
% Tentukan garis regresi linear y = a + bx dan gambarkan bersama
datanya.
>reset; aspect(1.5);
>x=[1,2,3,4,5,6]; y=[2.1,3.9,6.2,7.8,10.1,12.2];
>plot2d(x,y,>points,style="o",a=0,b=7,c=0,d=14,title="Data dan
regresi");
>p=polyfit(x,y,1)
>plot2d("polyval(p,x)",>add,color=red):
```

[Tempel tangkapan layar titik data dan garis regresi merah beserta nilai p]

Catatan: Dengan rumus kuadrat terkecil: x̄ = 3,5, ȳ = 7,05, Σ(x−x̄)(y−ȳ) = 35,35, dan Σ(x−x̄)² = 17,5. Maka b = 2,02 dan a = 7,05 − 2,02·3,5 = −0,02. Garis regresinya y  −0,02 + 2,02x. Nilai p dari polyfit harus berisi ≈ dua koefisien dengan besar yang sama (periksa urutannya, mana suku konstan dan mana koefisien x).

### Soal 8. Pertumbuhan eksponensial pada skala logaritmik


```text
% Gambarlah y = 2^x pada 0 \le x \le 30 dengan skala linear dan
skala logaritmik pada sumbu y.
>reset; figure(1,2);
>figure(1); plot2d("2^x",0,30,title="Skala linear");
>figure(2); plot2d("2^x",0,30,logplot=1,title="Skala log y");
>figure(0):
```

[Tempel tangkapan layar dua grafik 2^x: skala linear dan skala logaritmik]

Catatan: Pada skala linear, kurva hampir datar lalu melonjak tajam. Pada skala logaritmik di sumbu y, log(2^x) = x·log 2 sehingga grafiknya berupa garis lurus. Kemiringan garis itu menunjukkan laju pertumbuhan.
