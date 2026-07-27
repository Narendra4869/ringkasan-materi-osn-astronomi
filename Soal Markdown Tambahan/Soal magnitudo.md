## SOAL

### Deskripsi Masalah:
Sebuah teleskop antariksa milik planet fiksi mendeteksi sebuah sistem bintang ganda astrometri berjarak jauh dari Bumi. Sistem tersebut terdiri dari sebuah bintang induk eksotis bernama Star-X dan sebuah planet raksasa yang mengorbitnya. Melalui analisis spektroskopi dan fotometri, astronom mengumpulkan data mentah sebagai berikut:

   1. Kurva radiasi benda hitam dari Star-X menunjukkan puncak emisi rapat energi pada panjang gelombang $\lambda_{\text{maks}} = 362,5 \text{ nm}$.
   2. Planet raksasa tersebut mengorbit Star-X pada lintasan lingkaran dengan periode orbit tepat T = 8 tahun dan jarak pisah antara planet dan bintang induknya sebesar a = 4 au.
   3. Pengamatan fotometri dari Bumi mencatat magnitudo semu bolometrik dari Star-X sebesar $m_{\text{bol}} = 12,24$.
   4. Medium antarbintang (debu galaksi) antara Bumi dan Star-X memberikan kontribusi nilai ekstingsi total sebesar A = 1,5 mag.

### Data Konstanta:

- Konstanta pergeseran Wien: b = 2,9 × 10⁻³ m⋅K
- Magnitudo absolut bolometrik Matahari: $M_{\text{bol}, \odot} = 4,74$
- Temperatur efektif Matahari: $T_{\text{eff}, \odot} = 5800 \text{ K}$
- Radius Matahari: $R_{\odot} = 6,96 \times 10^8 \text{ m}$
 
### Pertanyaan:
   1. Hitung massa Star-X (dalam satuan massa Matahari, $M_{\odot}$), temperatur efektifnya ($T_{\text{eff}}$), serta radius fisiknya (R) dalam satuan radius Matahari ($R_{\odot}$)!
   2. Berdasarkan informasi luminositasnya, tentukan magnitudo absolut bolometrik ($M_{\text{bol}}$) dari Star-X, lalu hitung jarak sesungguhnya sistem tersebut dari Bumi dalam satuan parsec (pc)!
   3. Jika fluks pancaran dari bintang standar pembanding memiliki nilai $F_{\text{standar}} = 2,51 \times 10^{-9} \text{ W/m}^2$ dengan magnitudo semu $m_{\text{standar}} = 0$, berapakah fluks bolometrik sesungguhnya ($F_{\text{asli}}$) dari Star-X sebelum tereduksi oleh atmosfer dan debu antarbintang?

------------------------------
## PEMBAHASAN SOAL

### 1. Penentuan Temperatur Efektif, Massa, dan Radius Star-X

#### a. Temperatur Efektif ($T_{\text{eff}}$)

Sesuai dengan **Hukum Pergeseran Wien**, panjang gelombang puncak emisi radiasi benda hitam berbanding terbalik dengan temperatur efektifnya:

$$\lambda_{\text{maks}} \cdot T_{\text{eff}} = b$$

Dengan memasukkan nilai $\lambda_{\text{maks}} = 362,5 \text{ nm} = 3,625 \times 10^{-7} \text{ m}$ dan $b = 2,9 \times 10^{-3} \text{ m}\cdot\text{K}$:

$$T_{\text{eff}} = \frac{2,9 \times 10^{-3} \text{ m}\cdot\text{K}}{3,625 \times 10^{-7} \text{ m}} = 8000 \text{ K}$$

#### b. Massa Star-X ($M_{\star}$)

Berdasarkan **Hukum III Kepler yang Digeneralisasi**, hubungan antara periode orbit ($T$), sumbu semi-mayor ($a$), serta massa total sistem ($M_{\star} + m_{\text{planet}}$) dinyatakan sebagai:

$$\frac{a^3}{T^2} = M_{\star} + m_{\text{planet}}$$

Di mana $a$ dalam satuan astronomi ($\text{au}$), $T$ dalam tahun ($\text{tahun}$), dan massa dalam satuan massa Matahari ($M_{\odot}$). Karena objek yang mengorbit adalah sebuah planet raksasa, massanya jauh lebih kecil daripada bintang induknya ($m_{\text{planet}} \ll M_{\star}$), sehingga $M_{\star} + m_{\text{planet}} \approx M_{\star}$.

$$M_{\star} \approx \frac{a^3}{T^2} = \frac{4^3}{8^2} = \frac{64}{64} = 1,00 \text{ } M_{\odot}$$

#### c. Radius Fisik Star-X ($R$)

Mengingat massa Star-X sama dengan massa Matahari ($1,00 \text{ } M_{\odot}$), kita dapat menggunakan hubungan empiris massa-luminositas untuk bintang deret utama ($L \propto M^{3,5}$). Oleh karena $M_{\star} = 1,00 \text{ } M_{\odot}$, maka luminositas Star-X juga bernilai:

$$L_{\star} = 1,00 \text{ } L_{\odot}$$

Menggunakan **Hukum Stefan-Boltzmann**, luminositas sebuah bintang berbanding lurus dengan luas permukaan dan pangkat empat temperatur efektifnya ($L = 4\pi R^2 \sigma T_{\text{eff}}^4$). Rasio luminositas Star-X terhadap Matahari adalah:

$$\frac{L_{\star}}{L_{\odot}} = \left( \frac{R}{R_{\odot}} \right)^2 \left( \frac{T_{\text{eff}}}{T_{\text{eff}, \odot}} \right)^4$$

Substitusi nilai yang diketahui:

$$1,00 = \left( \frac{R}{R_{\odot}} \right)^2 \left( \frac{8000}{5800} \right)^4$$

$$\left( \frac{R}{R_{\odot}} \right)^2 = \left( \frac{5800}{8000} \right)^4 = (0,725)^4 \approx 0,2762$$

$$\frac{R}{R_{\odot}} = \sqrt{0,2762} \approx 0,5255$$

Sehingga, radius fisik Star-X adalah **$0,53 \text{ } R_{\odot}$** (atau sekitar $3,66 \times 10^8 \text{ m}$).

---

### 2. Magnitudo Absolut Bolometrik dan Jarak Sistem dari Bumi

#### a. Magnitudo Absolut Bolometrik ($M_{\text{bol}}$)

Hubungan antara luminositas dan magnitudo absolut bolometrik didefinisikan melalui persamaan:

$$M_{\text{bol}, \star} - M_{\text{bol}, \odot} = -2,5 \log_{10} \left( \frac{L_{\star}}{L_{\odot}} \right)$$

Karena $L_{\star} = 1,00 \text{ } L_{\odot}$:

$$M_{\text{bol}, \star} - 4,74 = -2,5 \log_{10}(1) = 0$$

$$M_{\text{bol}} = 4,74 \text{ mag}$$

#### b. Jarak Sistem ($d$)

Persamaan Modulus Jarak yang memperhitungkan ekstingsi antarbintang ($A$) adalah:

$$m_{\text{bol}} - M_{\text{bol}} = 5 \log_{10}(d) - 5 + A$$

Substitusi nilai $m_{\text{bol}} = 12,24$, $M_{\text{bol}} = 4,74$, dan $A = 1,5$:

$$12,24 - 4,74 = 5 \log_{10}(d) - 5 + 1,5$$

$$7,50 = 5 \log_{10}(d) - 3,50$$

$$5 \log_{10}(d) = 11,00$$

$$\log_{10}(d) = 2,20$$

$$d = 10^{2,20} \approx 158,49 \text{ pc}$$

Jarak sesungguhnya sistem tersebut dari Bumi adalah **$158,5 \text{ pc}$**.

---

### 3. Fluks Bolometrik Sesungguhnya ($F_{\text{asli}}$)

Magnitudo semu bolometrik yang teramati di Bumi ($m_{\text{bol}} = 12,24$) merupakan nilai setelah mengalami reduksi akibat ekstingsi debu antarbintang ($A = 1,5 \text{ mag}$). Magnitudo semu intrinsik/asli ($m_{\text{asli}}$) sebelum terintersepsi oleh ekstingsi adalah:

$$m_{\text{asli}} = m_{\text{bol}} - A = 12,24 - 1,50 = 10,74 \text{ mag}$$

Hubungan fluks antara dua objek berdasarkan skala Pogson dinyatakan sebagai:

$$m_{\text{asli}} - m_{\text{standar}} = -2,5 \log_{10} \left( \frac{F_{\text{asli}}}{F_{\text{standar}}} \right)$$

Substitusi $m_{\text{standar}} = 0$ dan $F_{\text{standar}} = 2,51 \times 10^{-9} \text{ W/m}^2$:

$$10,74 - 0 = -2,5 \log_{10} \left( \frac{F_{\text{asli}}}{2,51 \times 10^{-9}} \right)$$

$$\log_{10} \left( \frac{F_{\text{asli}}}{2,51 \times 10^{-9}} \right) = \frac{10,74}{-2,5} = -4,296$$

$$\frac{F_{\text{asli}}}{2,51 \times 10^{-9}} = 10^{-4,296} \approx 5,058 \times 10^{-5}$$

$$F_{\text{asli}} = (2,51 \times 10^{-9} \text{ W/m}^2) \times (5,058 \times 10^{-5}) \approx 1,27 \times 10^{-13} \text{ W/m}^2$$

---

### Ringkasan Hasil Akhir

| Parameter | Nilai | Satuan |
| --- | --- | --- |
| **Temperatur Efektif ($T_{\text{eff}}$)** | $8000$ | $\text{K}$ |
| **Massa Star-X ($M_{\star}$)** | $1,00$ | $M_{\odot}$ |
| **Radius Fisik Star-X ($R$)** | $0,53$ | $R_{\odot}$ |
| **Magnitudo Absolut Bolometrik ($M_{\text{bol}}$)** | $4,74$ | $\text{mag}$ |
| **Jarak ($d$)** | $158,5$ | $\text{pc}$ |
| **Fluks Bolometrik Asli ($F_{\text{asli}}$)** | $1,27 \times 10^{-13}$ | $\text{W/m}^2$ |

------------------------------
## Kesimpulan Analisis Soal
Soal ini menunjukkan bagaimana pergerakan mekanis orbit (Kepler), radiasi permukaan benda hitam (Wien & Stefan-Boltzmann), serta pengukuran kuantitas cahaya di Bumi (Pogson & Modulus Jarak) dirangkai bersama untuk menguliti informasi sebuah objek ruang angkasa yang jaraknya ratusan tahun cahaya.
Jika Anda tertarik, kita bisa melanjutkan pembahasan dengan tipe soal variasi lain, seperti menghitung koreksi bolometrik (BC) atau efek pergeseran Doppler pada bintang ganda. Mau mencoba topik yang mana?

