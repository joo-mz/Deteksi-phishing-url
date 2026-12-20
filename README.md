# Deteksi URL Phishing Berbasis Fitur Leksikal

Repositori ini berisi proyek klasifikasi tautan phishing secara statis dengan memanfaatkan 21 fitur leksikal dan struktural dari teks URL. Pengujian membandingkan tiga algoritma pembelajaran mesin, yaitu Jaringan Syaraf Tiruan berbasis *Multilayer Perceptron*, XGBoost, dan Random Forest. Selain pelatihan standar, alur pengujian juga menerapkan pembobotan sampel, penyesuaian nilai ambang batas atau *threshold*, serta daftar domain tepercaya atau *allowlist* supaya halaman login resmi tidak mudah ditandai secara keliru sebagai ancaman.

## Latar Belakang dan Pendekatan

Serangan phishing kerap memanfaatkan kemiripan nama domain, penambahan subdomain berlapis, penyamaran huruf dengan angka atau *leetspeak*, serta layanan *tunneling* sementara untuk mengelabui pengguna. Pemeriksaan berbasis isi halaman web umumnya mengharuskan sistem mengakses server tujuan secara langsung sehingga berisiko memicu muatan berbahaya sekaligus bergantung pada koneksi jaringan. Oleh karena itu, proyek ini memfokuskan deteksi pada pola teks URL semata agar proses klasifikasi dapat berjalan cepat dan aman tanpa perlu membuka tautan target.

## Sumber dan Penyusunan Dataset

Data utama disimpan dalam berkas `DatasetV3_Master_8000.csv` yang memuat 8.000 URL unik dengan proporsi seimbang, yaitu 4.000 URL normal berlabel 0 dan 4.000 URL phishing berlabel 1. Sebelum masuk ke tahap pemodelan, seluruh data dibersihkan dari nilai kosong, duplikasi, serta irisan antar-kelas agar tidak terjadi kebocoran data saat pengujian.

* **Data Normal berlabel 0 sebanyak 4.000 URL**
  Kumpulan tautan aman ini berasal dari hasil *crawling* serta kurasi berbagai situs tepercaya, meliputi portal akademik kampus, situs berita dan media, umpan RSS kanal YouTube, halaman dokumentasi teknis, serta berbagai URL halaman masuk resmi. Penyertaan URL halaman login sah sengaja dilakukan supaya model belajar membedakan kata kunci seperti *login* atau *signin* pada domain resmi dengan pola phishing.

* **Data Phishing berlabel 1 sebanyak 4.000 URL**
  Kumpulan tautan berbahaya ini merupakan gabungan dari dua sumber utama. Sumber pertama diambil dari repositori OSINT terbuka `Phishing.Database` pada daftar tautan aktif, dengan pembatasan jumlah sampel per *host* agar variasi domain tetap merata dan model tidak terpaku pada satu pola situs tertentu. Sumber kedua dihasilkan melalui simulasi pengujian lokal di lingkungan Kali Linux dengan mengacu pada struktur tautan dari beberapa *tools* seperti `setoolkit`, `gophish`, `cloudflared`, `evilginx`, `dnstwist`, dan `zphisher`, lalu diperkaya dengan variasi penyamaran karakter *leetspeak* serta tautan login tiruan sebagai pembanding.

Seluruh tautan di dalam dataset hanya diolah secara statis sebagai teks tanpa pernah diakses langsung ke alamat tujuannya dan tidak memuat data pribadi maupun kredensial pengguna mana pun.

## Rincian 21 Fitur Leksikal

Ekstraksi fitur dikerjakan langsung dari string URL melalui fungsi `ekstrak_fitur` di dalam *notebook* `ekstraksi_dan_model.ipynb`. Kedua puluh satu fitur tersebut dibagi ke dalam tiga kelompok.

* **Struktur URL dan *host***
  Kelompok ini mengukur panjang serta kerumitan susunan alamat, terdiri atas `panjang_url`, `panjang_host`, `jumlah_titik`, `jumlah_strip`, `jumlah_angka`, `jumlah_garis_miring` pada bagian *path*, `jumlah_parameter` pada *query string*, serta `jumlah_subdomain` yang sudah memperhitungkan akhiran domain ganda seperti `.co.id` atau `.ac.id`.

* **Indikator teknis mencurigakan**
  Kelompok ini menandai ciri teknis yang sering dipakai dalam rekayasa tautan phishing, yakni `pakai_https` untuk skema protokol, `pakai_ip` untuk penggunaan alamat IPv4 sebagai *host*, `pakai_port` untuk *port* selain 80 dan 443, `ada_simbol_at` khusus pada bagian *netloc* agar tidak tertukar dengan tautan profil media sosial, `pakai_shortener` untuk penyingkat tautan, `pakai_tunnel` untuk domain penerusan seperti `trycloudflare.com` atau `ngrok`, serta `tld_mencurigakan` untuk ekstensi domain berisiko tinggi seperti `.xyz`, `.top`, atau `.click`.

* **Pola teks dan penyamaran karakter**
  Kelompok ini mendeteksi manipulasi ejaan dan tingkat keacakan karakter, meliputi `jumlah_kata_sensitif` berdasarkan daftar istilah autentikasi dan perbankan, `entropi_url` yang dihitung memakai entropi Shannon, `konsonan_berurutan` terpanjang pada *host*, `angka_terjepit` di antara huruf, `rasio_angka_domain` terhadap panjang *host*, serta `kata_tersamar` untuk menangkap kata sensitif yang disamarkan dengan angka atau simbol seperti `l0gin` maupun `ver1fikasi`.

## Alur Pemodelan dan Pengujian

Dataset dibagi secara terstratifikasi dengan perbandingan 80 banding 20, menghasilkan 6.400 data latih dan 1.600 data uji menggunakan nilai acak tetap `SEED = 42` supaya eksperimen dapat diulang dengan hasil yang sama. Validasi internal dijalankan dengan *5-Fold Stratified Cross-Validation* pada data latih sebelum evaluasi akhir pada data uji.

Ketiga model yang dibandingkan memiliki konfigurasi sebagai berikut:

1. **JST berbasis MLP** memakai *pipeline* `StandardScaler` yang diikuti `MLPClassifier` dengan dua lapisan tersembunyi berukuran 64 dan 32 neuron, batas 300 iterasi, serta *early stopping* untuk mencegah *overfitting*.
2. **XGBoost** memakai `XGBClassifier` dengan 300 pohon, kedalaman maksimum 6, *learning rate* 0,1, serta rasio subsampling baris dan kolom sebesar 0,8.
3. **Random Forest** memakai `RandomForestClassifier` dengan 400 pohon, minimal 2 sampel per daun, serta penyeimbangan bobot kelas per subsampel.

Setelah perbandingan awal tanpa bobot, eksperimen dilanjutkan dengan pelatihan berbobot pada XGBoost dan Random Forest. Bobot sebesar 2,5 diberikan pada sampel halaman login normal, bobot 1,8 pada tautan kampus serta web umum, dan bobot 1,5 pada sampel *leetspeak* maupun login phishing kontrastif. Selanjutnya, nilai ambang batas diuji pada rentang 0,45 hingga 0,70 untuk mengamati perubahan rasio kesalahan positif palsu dan negatif palsu.

## Hasil Evaluasi

### Perbandingan Kinerja Model Tanpa Bobot

Pengujian awal pada 1.600 data uji dengan nilai ambang batas standar 0,50 memberikan hasil sebagai berikut:

| Model | CV5 F1 | CV5 AUC | Akurasi | Presisi | Recall | F1-Score | ROC-AUC | FP | FN |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| XGBoost | 0,9236 | 0,9778 | 0,9244 | 0,9473 | 0,8988 | 0,9224 | 0,9778 | 40 | 81 |
| Random Forest | 0,9186 | 0,9762 | 0,9169 | 0,9489 | 0,8812 | 0,9138 | 0,9759 | 38 | 95 |
| JST berbasis MLP | 0,9121 | 0,9683 | 0,9006 | 0,9445 | 0,8512 | 0,8955 | 0,9612 | 40 | 119 |

Dari tabel di atas, XGBoost mencatat kinerja tertinggi pada hampir seluruh metrik utama dengan nilai F1 sebesar 0,9224 dan ROC-AUC sebesar 0,9778, disusul tipis oleh Random Forest dengan F1 0,9138 dan ROC-AUC 0,9759. Model JST berbasis MLP juga memberikan hasil yang stabil dengan akurasi 90,06 persen dan ROC-AUC 0,9612. Selisih yang tipis antara skor validasi silang 5 lipatan dan skor data uji pada ketiga model menunjukkan bahwa model mampu menggeneralisasi pola baru dengan baik tanpa tanda *overfitting*.

### Penyetelan Bobot Sampel dan Ambang Batas

Pada pelatihan berbobot, XGBoost kembali unggul dengan nilai ROC-AUC 0,9770 dibandingkan Random Forest yang meraih 0,9758 sehingga model XGBoost berbobot dipilih sebagai model utama pada berkas `model_phishing_final.joblib`. Berikut rincian perubahan metrik terhadap pergeseran nilai ambang batas pada XGBoost berbobot:

| Threshold | Akurasi | Presisi | Recall | F1-Score | FPR % | FNR % | FP | FN |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 0,45 | 0,9237 | 0,9449 | 0,9000 | 0,9219 | 5,25 | 10,00 | 42 | 80 |
| 0,50 | 0,9237 | 0,9520 | 0,8925 | 0,9213 | 4,50 | 10,75 | 36 | 86 |
| 0,55 | 0,9187 | 0,9527 | 0,8812 | 0,9156 | 4,38 | 11,88 | 35 | 95 |
| 0,60 | 0,9231 | 0,9643 | 0,8788 | 0,9196 | 3,25 | 12,12 | 26 | 97 |
| 0,65 | 0,9194 | 0,9679 | 0,8675 | 0,9150 | 2,88 | 13,25 | 23 | 106 |
| 0,70 | 0,9181 | 0,9731 | 0,8600 | 0,9131 | 2,38 | 14,00 | 19 | 112 |

Kenaikan ambang batas secara konsisten menurunkan jumlah *false positive* dari 42 kasus pada ambang 0,45 menjadi 26 kasus pada ambang 0,60 dan 19 kasus pada ambang 0,70, meskipun diiringi peningkatan *false negative* karena model menjadi lebih ketat dalam melabeli ancaman. Pada skrip inferensi `periksa_tautan`, nilai 0,55 dipakai sebagai batas klasifikasi phishing sedangkan rentang 0,45 hingga di bawah 0,55 ditandai sebagai zona waspada.

### Uji Kasus Tautan Nyata dan Pengujian Gabungan dengan Allowlist

Pada pengujian 9 tautan skenario nyata menggunakan model pembelajaran mesin murni tanpa *allowlist*, XGBoost berbobot berhasil memprediksi 8 dari 9 kasus secara tepat. Seluruh 4 tautan phishing yang mencakup domain *leetspeak* berakhiran `.xyz` dan `.top`, penyalahgunaan simbol `@` yang mengarah ke `trycloudflare.com`, serta alamat IP dengan *port* 8080 terdeteksi dengan skor probabilitas mendekati 1,0000. Empat tautan sah, yaitu halaman masuk Google, dasbor Cloudflare, tautan video YouTube, dan portal Ilmu UPNVJT, juga lolos sebagai aman.

Satu kekeliruan muncul pada URL autentikasi OAuth milik Microsoft `login.microsoftonline.com/common/oauth2/v2.0/authorize` yang memperoleh skor 0,9615 karena memuat beberapa kata sensitif dan susunan *path* yang panjang. Temuan ini memperlihatkan batas alami dari analisis leksikal murni. Untuk menutup celah tersebut, fungsi `periksa_tautan` menggabungkan skor model dengan pemeriksaan *allowlist* terhadap *host* resmi sekaligus memeriksa agar tidak ada simbol `@` pada *netloc*. Dengan aturan gabungan ini, halaman masuk Microsoft terbaca aman sedangkan tautan tipuan `accounts.google.com@secure-auth-session.trycloudflare.com/signin` tetap diblokir sebagai phishing dengan skor 0,9999.

### Visualisasi Hasil

![Confusion Matrix Perbandingan Model](hasil/confusion_matrix_perbandingan.png)

![Perbandingan Kurva ROC](hasil/roc_curve_perbandingan.png)

![Feature Importance XGBoost dan Random Forest](hasil/feature_importance.png)

![Perbandingan Threshold dan Metrik](hasil/threshold_tradeoff.png)

## Struktur Berkas Repositori

```text
.
├── DatasetV3_Master_8000.csv
├── ekstraksi_dan_model.ipynb
├── requirements.txt
└── hasil/
    ├── ringkasan_evaluasi_model.csv
    ├── model_phishing_final.joblib
    ├── confusion_matrix_perbandingan.png
    ├── roc_curve_perbandingan.png
    ├── feature_importance.png
    └── threshold_tradeoff.png
```

## Cara Menjalankan Ulang

Pastikan Python versi 3.10 atau yang lebih baru sudah terpasang pada perangkat, lalu jalankan perintah berikut melalui terminal untuk menyalin repositori dan memasang pustaka yang dibutuhkan:

```bash
git clone https://github.com/joo-mz/Deteksi-phishing-url.git
cd Deteksi-phishing-url
pip install -r requirements.txt
```

Setelah seluruh pustaka terpasang, buka berkas `ekstraksi_dan_model.ipynb` melalui Visual Studio Code atau Jupyter Notebook, pilih lingkungan Python yang sesuai, lalu jalankan seluruh sel secara berurutan dari atas hingga bawah. Seluruh keluaran berupa tabel ringkasan CSV, empat grafik PNG, dan berkas model `.joblib` akan tersimpan otomatis ke dalam folder `hasil/`.

## Kontributor

* **joo-mz** bertugas merancang ekstraksi 21 fitur leksikal, membangun serta melatih model JST berbasis MLP, XGBoost, dan Random Forest, hingga menyusun evaluasi eksperimen.
* **sanafazahro** bertugas mengumpulkan, membersihkan, serta menyusun `DatasetV3_Master_8000.csv` sekaligus menyiapkan dokumentasi repositori dan berkas dependensi.
