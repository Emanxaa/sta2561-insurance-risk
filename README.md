# Pemodelan dan Simulasi Risiko Biaya Asuransi Kesehatan (STA2561)

Repositori ini berisi kode program R dan luaran analisis untuk Mini Project Mata Kuliah **Pemrograman Statistika (STA2561)**, Departemen Statistika, IPB University.

## Ringkasan Proyek

Biaya medis tahunan individu memiliki sebaran miring kanan dan pola non-linear yang kuat, khususnya pada kelompok perokok dengan indeks massa tubuh (BMI) di atas 30. Proyek ini membangun alur komputasi statistika modular di R menggunakan dataset terbuka *Medical Cost Personal Dataset* (`data/insurance.csv`, 1.338 observasi awal) untuk:

1. Membersihkan data, menerapkan transformasi logaritma alami, dan membagi data secara terstratifikasi (80% data latih, 20% data uji).
2. Memodelkan biaya medis dengan **Random Forest Regresi** yang dibungkus dalam kelas **OOP S3** (`rf_risk_model`).
3. Mengevaluasi kontribusi prediktor secara *Leave-One-Covariate-Out* (LOCO) pada kesalahan *Out-of-Bag* (OOB) dan melakukan *tuning* parameter (`mtry`, `min.node.size`).
4. Membandingkan kinerja pohon keputusan tunggal, Random Forest 6 fitur, dan Random Forest 5 fitur hasil seleksi pada data uji dengan selang kepercayaan *Bootstrap* 95%.
5. Mengukur stabilitas prediksi tiap polis menggunakan *Infinitesimal Jackknife* ($B = 1.000$ pohon) serta mensimulasikan cadangan klaim portofolio menggunakan **MCMC Metropolis-Hastings 3 rantai** ($\hat{R}$, ESS) dan **Empirical Residual Bootstrap**.

## Hasil Utama pada Data Uji (268 Polis)

| Model | Jumlah Fitur | Test RMSE (log) | 95% Bootstrap CI | Test MAE (log) | Test $R^2$ | Test RMSE (USD) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Single Decision Tree | 6 | 0,4340 | `[0,3641; 0,4986]` | 0,2712 | 0,7925 | \$5.596,72 |
| Random Forest Default (`mtry=2, node=5`) | 6 | 0,4077 | `[0,3364; 0,4744]` | 0,2460 | 0,8169 | \$5.085,21 |
| **Random Forest Tuned & Pruned (Tanpa `sex`)** | **5** | **0,3975** | `[0,3260; 0,4654]` | **0,2259** | **0,8260** | **\$5.022,74** |

- **Konvergensi 3-Chain MCMC**: $\hat{R} = 1,0002$ ($\mu_e$) dan $0,9999$ ($\sigma_e$), ESS $= 1.339$ dan $1.278$, rata-rata *acceptance rate* $37,78\%$.
- **Simulasi Risiko Portofolio (268 Polis Uji, Klaim Aktual = \$3.782.747)**:
  - MCMC Normal: rata-rata \$3.606.846, VaR 95% = \$3.817.170.
  - Empirical Residual Bootstrap: rata-rata **\$3.750.996**, VaR 95% = **\$4.202.946** (selisih +\$385.776 akibat ekor berat residual dengan kurtosis 14,26).

![Perbandingan Kinerja Model pada Data Uji](output/figures/04_perbandingan_model.png)

![Perbandingan Posterior Predictive Check MCMC Normal vs Residual Bootstrap](output/figures/07_mcmc_vs_bootstrap_var.png)

## Materi Perkuliahan yang Diimplementasikan

| Sesi | Materi | Implementasi | File |
| :--- | :--- | :--- | :--- |
| UTS | Algoritma & Flowchart | Alur kerja modular dan diagram alir analisis | `main.R`, `R/00_flowchart.R` |
| UTS | Teknik Munging / Wrangling | Audit duplikat, transformasi log, *stratified split* 80/20 | `R/01_wrangling_eda.R` |
| UTS | Visualisasi Data | Grafik `ggplot2` 300 DPI untuk EDA, evaluasi, dan simulasi | Semua modul di `R/` |
| UTS | Pengembangan Fungsi & OOP (S3) | Kelas S3 `rf_risk_model` (`print`, `summary`, `predict`, `plot`) | `R/02_rf_oop.R` |
| UAS | Resampling (Bagging, Jackknife, Bootstrap) | Random Forest, LOCO OOB, *Infinitesimal Jackknife*, *Bootstrap* CI & *Residual Bootstrap* | `R/02_rf_oop.R`, `R/03_jackknife_mcmc.R` |
| UAS | Metode Monte Carlo & MCMC | Metropolis-Hastings 3 rantai ($\hat{R}$, ESS) dan *Posterior Predictive Check* | `R/03_jackknife_mcmc.R` |

## Struktur Repositori

```text
.
├── data/
│   └── insurance.csv                 # Dataset open-source (Medical Cost Personal Dataset)
├── R/
│   ├── 00_flowchart.R                # Pembuatan diagram alir analisis
│   ├── 01_wrangling_eda.R            # Prapemrosesan data, stratified split 80/20, dan EDA
│   ├── 02_rf_oop.R                   # Kelas S3 rf_risk_model, LOCO OOB, tuning, uji data test
│   └── 03_jackknife_mcmc.R           # Infinitesimal Jackknife, 3-Chain MCMC, Residual Bootstrap
├── output/
│   ├── figures/                      # Grafik PNG 300 DPI untuk laporan
│   └── tables/                       # Tabel ringkasan CSV untuk laporan
├── docs/
│   └── Laporan_Akhir_STA2561.pdf     # Laporan akhir mini project (tanpa sintaks kode)
├── main.R                            # Skrip utama menjalankan seluruh alur analisis
└── README.md
```

## Cara Menjalankan Proyek

Pastikan R beserta paket `dplyr`, `tidyr`, `ggplot2`, `scales`, `gridExtra`, dan `ranger` telah terpasang (`rpart` dimuat dari pustaka bawaan sistem R agar portabel di Windows). Jalankan perintah berikut dari direktori utama repositori:

```bash
Rscript R/00_flowchart.R
Rscript main.R
```

*Catatan teknis*: Paket `ranger` digunakan sebagai mesin Random Forest karena jauh lebih cepat dan mendukung penghitungan varians *Infinitesimal Jackknife* secara langsung (`keep.inbag = TRUE`), sekaligus menghindari kendala kebijakan DLL pada pustaka lokal Windows.

## Tim Proyek

| Anggota | NIM | Peran Utama |
| :--- | :--- | :--- |
| Emanuel Marthen Embuai | M0501261019 | Pengelolaan repositori GitHub, integrasi kode R, dan verifikasi komputasi |
| Yuvani Oksarianti | M0501261008 | Perancangan metodologi, evaluasi fitur LOCO, dan perbandingan model |
| Raihanindita Jasmine | M0501261033 | Penyusunan interpretasi hasil, simulasi risiko, dan penyuntingan laporan PDF |

## Sumber Data

- Brett Lantz, *Machine Learning with R* — Medical Cost Personal Dataset (Kaggle: `mirichoi0218/insurance`).
