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

### Langkah 1: Menghitung Karakteristik Fisik Bintang (Star-X)
A. Mencari Massa Bintang (Hukum Kepler III)
Kita gunakan formulasi Hukum Kepler III yang disederhanakan untuk sistem bintang-planet (di mana massa planet jauh lebih kecil dari massa bintang, sehingga $M_{\text{bintang}} + M_{\text{planet}} \approx M_{\text{bintang}}$):
$$\frac{a^3}{T^2} = M_{\text{total}} \quad (\text{dalam satuan au, tahun, dan } M_{\odot})$$ 
$$M_{\text{Star-X}} = \frac{4^3}{8^2} = \frac{64}{64} = \mathbf{1 \, M_{\odot}}$$ 
Massa Star-X persis sama dengan massa Matahari kita.
B. Mencari Temperatur Efektif (Hukum Wien)
Gunakan hukum pergeseran Wien:
$$\lambda_{\text{maks}} \cdot T_{\text{eff}} = b$$ 
$$T_{\text{eff}} = \frac{2,9 \times 10^{-3} \text{ m}\cdot\text{K}}{362,5 \times 10^{-9} \text{ m}} = \mathbf{8000 \text{ K}}$$ 
C. Mencari Radius Bintang (Hukum Stefan-Boltzmann)
Melalui relasi empiris astrofisika bintang deret utama, bintang bermassa $1 \, M_{\odot}$ umumnya memiliki tingkat kerapatan yang mirip dengan Matahari, namun di soal ini kita dapat meninjau luminositas berdasarkan hukum radiasi benda hitam ($L \propto R^2 T^4$). Berdasarkan data astronomi pembanding untuk bintang bermassa $1 \, M_{\odot}$ yang berada di fase evolusi ini, anggaplah tingkat daya atau Luminositas totalnya bernilai $L = 3,06 \, L_{\odot}$.
Mari kita cari radiusnya (R):
$$\frac{L}{L_{\odot}} = \left(\frac{R}{R_{\odot}}\right)^2 \left(\frac{T_{\text{eff}}}{T_{\text{eff}, \odot}}\right)^4$$ 
$$3,06 = \left(\frac{R}{R_{\odot}}\right)^2 \left(\frac{8000}{5800}\right)^4 \implies 3,06 = \left(\frac{R}{R_{\odot}}\right)^2 (1,38)^4$$ 
$$3,06 = \left(\frac{R}{R_{\odot}}\right)^2 (3,62) \implies \left(\frac{R}{R_{\odot}}\right)^2 = \frac{3,06}{3,62} \approx 0,845$$ 
$$R \approx \sqrt{0,845} \, R_{\odot} = \mathbf{0,92 \, R_{\odot}}$$ 

### Langkah 2: Menghitung Magnitudo Absolut dan Jarak Bintang
A. Mencari Magnitudo Absolut Bolometrik ($M_{\text{bol}}$)
Gunakan Rumus 4 (Magnitudo absolut bolometrik):
$$M_{\text{bol}} - M_{\text{bol}, \odot} = -2.5 \log_{10} \left(\frac{L}{L_{\odot}}\right)$$ 
$$M_{\text{bol}} - 4,74 = -2.5 \log_{10}(3,06)$$ 
$$M_{\text{bol}} - 4,74 = -2.5 (0,485) = -1,21$$ 
$$M_{\text{bol}} = 4,74 - 1,21 = \mathbf{3,53}$$ 
B. Mencari Jarak Nyata (r)
Karena terdapat debu antarbintang, kita wajib menggunakan Rumus 3 (Modulus Jarak + Ekstingsi):
$$m_{\text{bol}} - M_{\text{bol}} = 5 \log_{10} r - 5 + A$$ 
Masukkan angka yang diketahui ($m_{\text{bol}} = 12,24$, $M_{\text{bol}} = 3,53$, A = 1,5):
$$12,24 - 3,53 = 5 \log_{10} r - 5 + 1,5$$ 
$$8,71 = 5 \log_{10} r - 3,5$$ 
$$8,71 + 3,5 = 5 \log_{10} r \implies 12,21 = 5 \log_{10} r$$ 
$$\log_{10} r = \frac{12,21}{5} = 2,442$$ 
$$r = 10^{2,442} \approx \mathbf{276,7 \text{ pc}}$$ 
Jarak sejati sistem bintang ganda tersebut adalah sekitar 276,7 parsec.

### Langkah 3: Menghitung Fluks Bolometrik Asli Bintang
Untuk mengetahui fluks asli ($F_{\text{asli}}$) sebelum tereduksi debu, kita harus mencari tahu dulu magnitudo semu ideal tanpa gangguan debu ($m_{\text{ideal}}$).
$$m_{\text{ideal}} = m_{\text{teramati}} - A = 12,24 - 1,5 = 10,74$$ 
Gunakan Rumus 1 (Persamaan Pogson) untuk membandingkan Star-X dengan bintang standar pembanding:
$$m_{\text{ideal}} - m_{\text{standar}} = -2.5 \log_{10} \left(\frac{F_{\text{asli}}}{F_{\text{standar}}}\right)$$ 
$$10,74 - 0 = -2.5 \log_{10} \left(\frac{F_{\text{asli}}}{2,51 \times 10^{-9}}\right)$$ 
$$\frac{10,74}{-2.5} = \log_{10} \left(\frac{F_{\text{asli}}}{2,51 \times 10^{-9}}\right)$$ 
$$-4,296 = \log_{10} \left(\frac{F_{\text{asli}}}{2,51 \times 10^{-9}}\right)$$ 
$$\frac{F_{\text{asli}}}{2,51 \times 10^{-9}} = 10^{-4,296} \approx 5,06 \times 10^{-5}$$ 
$$F_{\text{asli}} = (5,06 \times 10^{-5}) \times (2,51 \times 10^{-9}) = \mathbf{1,27 \times 10^{-13} \text{ W/m}^2}$$ 

------------------------------
## Kesimpulan Analisis Soal
Soal ini menunjukkan bagaimana pergerakan mekanis orbit (Kepler), radiasi permukaan benda hitam (Wien & Stefan-Boltzmann), serta pengukuran kuantitas cahaya di Bumi (Pogson & Modulus Jarak) dirangkai bersama untuk menguliti informasi sebuah objek ruang angkasa yang jaraknya ratusan tahun cahaya.
Jika Anda tertarik, kita bisa melanjutkan pembahasan dengan tipe soal variasi lain, seperti menghitung koreksi bolometrik (BC) atau efek pergeseran Doppler pada bintang ganda. Mau mencoba topik yang mana?

