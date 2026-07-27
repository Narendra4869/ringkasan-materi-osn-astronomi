## Contoh Soal 1: Integrasi Bab Dinamika Galaksi & Efek Doppler (Non-Relativistik)

Soal:
Sebuah galaksi spiral diamati dari Bumi. Spektrum emisi gas hidrogen netral (garis $H_\alpha$) memiliki panjang gelombang laboratorium ($\lambda_0$) sebesar $656,3 \text{ nm}$. Namun, pengamatan pada inti galaksi tersebut menunjukkan garis emisi bergeser menjadi $\lambda_{\text{inti}} = 658,5 \text{ nm}$.
Lebih lanjut, pengamatan pada tepi piringan galaksi yang bergerak mendekati kita (ujung blueshift) mendeteksi garis emisi pada panjang gelombang $\lambda_{\text{tepi}} = 658,1 \text{ nm}$. Jika jarak tepi piringan tersebut dari inti galaksi adalah $15 \text{ kpc}$, hitunglah massa galaksi di dalam radius tersebut (asumsikan piringan galaksi berbentuk lingkaran sempurna dan orbitnya memenuhi hukum Kepler).

## Langkah-langkah Penyelesaian:

### Langkah 1: Hitung Kecepatan Resesi (Mundur) Inti Galaksi

Gunakan rumus Doppler non-relativistik dari gambar karena pergeserannya sangat kecil dibandingkan kecepatan cahaya ($\Delta \lambda \ll \lambda_0$):

$$\frac{\Delta \lambda}{\lambda_0} = \frac{v_{\text{inti}}}{c}$$ 

$$\Delta \lambda = 658,5 \text{ nm} - 656,3 \text{ nm} = 2,2 \text{ nm}$$ 

$$v_{\text{inti}} = \frac{2,2 \text{ nm}}{656,3 \text{ nm}} \times 3 \times 10^5 \text{ km/s} \approx 1005,64 \text{ km/s}$$ 

(Ini adalah kecepatan galaksi secara keseluruhan menjauhi Bumi).

### Langkah 2: Hitung Kecepatan Radial di Tepi Piringan Galaksi

Hitung kecepatan radial total ($v_{\text{tepi}}$) pada bagian tepi piringan yang mengalami pergeseran biru relatif terhadap intinya:

$$\Delta \lambda_{\text{tepi}} = 658,1 \text{ nm} - 656,3 \text{ nm} = 1,8 \text{ nm}$$ 

$$v_{\text{tepi}} = \frac{1,8 \text{ nm}}{656,3 \text{ nm}} \times 3 \times 10^5 \text{ km/s} \approx 822,80 \text{ km/s}$$ 

### Langkah 3: Tentukan Kecepatan Rotasi Piringan Galaksi ($v_{\text{rot}}$)

Kecepatan radial tepi galaksi yang teramati adalah kombinasi dari kecepatan gerak galaksi ($v_{\text{inti}}$) dikurangi kecepatan rotasi internalnya ($v_{\text{rot}}$) karena bagian tepi ini bergerak mendekati pengamat:

$$v_{\text{tepi}} = v_{\text{inti}} - v_{\text{rot}}$$ 

$$822,80 = 1005,64 - v_{\text{rot}} \implies v_{\text{rot}} \approx 182,84 \text{ km/s} = 1,83 \times 10^5 \text{ m/s}$$ 

#### Langkah 4: Hitung Massa Galaksi menggunakan Hukum Kepler

Ubah jarak dari kiloparsek ($\text{kpc}$) ke meter ($\text{m}$):

$$R = 15 \text{ kpc} = 15 \times 10^3 \times 3,086 \times 10^{16} \text{ m} \approx 4,63 \times 10^{20} \text{ m}$$ 

Gunakan rumus kecepatan orbital lingkaran standar (Mekanika Benda Langit):

$$v_{\text{rot}} = \sqrt{\frac{G M}{R}} \implies M = \frac{v_{\text{rot}}^2 \cdot R}{G}$$ 

Masukkan nilai Konstanta Gravitasi ($G = 6,67 \times 10^{-11} \text{ N}\cdot\text{m}^2/\text{kg}^2$):

$$M = \frac{(1,83 \times 10^5)^2 \times (4,63 \times 10^{20})}{6,67 \times 10^{-11}}$$ 

$$M \approx \frac{3,35 \times 10^{10} \times 4,63 \times 10^{20}}{6,67 \times 10^{-11}} \approx 2,33 \times 10^{41} \text{ kg} \approx 1,17 \times 10^{11} M_\odot$$ 

Jawaban Akhir: Massa galaksi di dalam radius tersebut adalah sekitar $2,33 \times 10^{41} \text{ kg}$ (atau sekitar 117 miliar kali massa Matahari).

------------------------------
## Contoh Soal 2: Integrasi Bab Kosmologi, Energi Foton, & Efek Doppler Relativistik

Soal:
Sebuah Quasar (inti galaksi aktif) memancarkan radiasi garis hidrogen Lyman-alpha ($\text{Ly-}\alpha$) yang dalam kondisi diam di laboratorium memiliki energi foton sebesar $E_0 = 10,2 \text{ eV}$. Quasar ini bergerak menjauhi galaksi kita dengan kecepatan sangat tinggi akibat pemuaian alam semesta. Pengamat di Bumi mendeteksi foton yang sama dengan energi terukur sebesar $E_{\text{obs}} = 3,4 \text{ eV}$.

   1. Tentukan kecepatan radial ($v_r$) quasar tersebut dalam satuan $c$ menggunakan rumus Doppler Relativistik!
   2. Jika Konstanta Hubble adalah $H_0 = 70 \text{ km/s/Mpc}$, hitunglah jarak galaksi tersebut dari Bumi berdasarkan hukum Hubble linear!

## Langkah-langkah Penyelesaian:

### Langkah 1: Hubungkan Energi Foton dengan Panjang Gelombang

Berdasarkan rumus energi foton pada gambar ($E = h\nu = \frac{hc}{\lambda}$), energi berbanding terbalik dengan panjang gelombang:

$$\frac{\lambda_{\text{obs}}}{\lambda_0} = \frac{E_0}{E_{\text{obs}}}$$ 

$$\frac{\lambda_{\text{obs}}}{\lambda_0} = \frac{10,2 \text{ eV}}{3,4 \text{ eV}} = 3$$ 

### Langkah 2: Cari Kecepatan Radial dengan Rumus Doppler Relativistik

Gunakan rumus relativistik dari tabel karena objeknya adalah Quasar berkecepatan tinggi:

$$\frac{\lambda_{\text{obs}}}{\lambda_0} = \sqrt{\frac{1 + \beta}{1 - \beta}}$$ 

Substitusikan nilai perbandingan panjang gelombang yang sudah didapat ($3$):

$$3 = \sqrt{\frac{1 + \beta}{1 - \beta}}$$ 

$$9 = \frac{1 + \beta}{1 - \beta}$$ 

$$9(1 - \beta) = 1 + \beta$$ 

$$9 - 9\beta = 1 + \beta \implies 8 = 10\beta \implies \beta = 0,8$$ 

Karena $\beta = \frac{v_r}{c}$, maka kecepatan radial objek tersebut adalah $v_r = 0,8c$ (atau $240.000 \text{ km/s}$).

### Langkah 3: Hitung Jarak Quasar Menggunakan Hukum Hubble

Hukum Hubble menyatakan hubungan linear jarak dan kecepatan resesi:

$$v_r = H_0 \times d \implies d = \frac{v_r}{H_0}$$ 

Masukkan nilai $v_r = 240.000 \text{ km/s}$ dan $H_0 = 70 \text{ km/s/Mpc}$:

$$d = \frac{240.000 \text{ km/s}}{70 \text{ km/s/Mpc}} \approx 3428,57 \text{ Mpc}$$ 

Jawaban Akhir:

   1. Kecepatan radial quasar adalah $0,8c$.
   2. Jarak quasar tersebut dari Bumi adalah sekitar $3428,57 \text{ Mpc}$ (Mega-parsek).


