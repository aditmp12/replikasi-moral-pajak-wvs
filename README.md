# Replikasi penelitian moral pajak di 16 negara mayoritas Muslim

Adit Maulana Prasetyo · World Values Survey Gelombang 7

[Unduh paket replikasi tanpa mikrodata](Replikasi_Moral_Pajak_WVS_Tanpa_Mikrodata.zip?raw=true)

## Cakupan

Paket ini memuat dua skrip R, empat skrip Python, pemeriksaan data, statistik agregat, dan parameter model. Mikrodata WVS tidak disertakan. Folder 01_Data disediakan untuk salinan data yang diperoleh pengguna sesuai ketentuan WVS. Daftar nama dan identitas berkas masukan ada di MD5SUMS.txt. Perbedaan format atau akhir baris dapat mengubah MD5.

## Akses dan penggunaan data

Unduh sendiri berkas CSV per negara melalui portal WVS Gelombang 7. Daftar negara dan nama berkas ada di MD5SUMS.txt. Lengkapi pendaftaran dan ikuti ketentuan WVSA saat mengunduh data.  
https://www.worldvaluessurvey.org/WVSDocumentationWV7.jsp  
https://www.worldvaluessurvey.org/AJDownloadLicense.jsp

WVSA membatasi penggunaan data untuk tujuan nirlaba dan melarang penyebaran ulang berkas data. Cantumkan rujukan WVS yang sesuai dalam daftar pustaka dan sampaikan sitasi setiap publikasi yang menggunakan data tersebut kepada WVSA. Jangan unggah isi 01_Data, termasuk kedua berkas induk tingkat responden yang dihasilkan oleh skrip. Folder data dalam arsip ini kosong. Hasil yang disertakan berupa statistik agregat dan estimasi model.

## Lingkungan analisis

Pemeriksaan menggunakan Python 3.12.16, NumPy 2.3.5, pandas 2.2.3, dan SciPy 1.17.0. Skrip 00 sampai 02 hanya memakai pustaka standar Python 3.10 atau lebih baru. Skrip 03 mereplikasi spesifikasi utama yang sama. Analisis dalam R dan model pembanding tidak dijalankan ulang. Dua buku kerja Excel di bawah merupakan keluaran skrip R jika dijalankan terpisah.

## Langkah pemeriksaan

Ekstrak arsip ke satu folder. Letakkan 16 CSV negara asli di 01_Data. Jalankan perintah berikut dari folder yang berisi README.txt. Simpan salinan hasil lama bila hendak mempertahankannya.

```shell
python 02_Script/00_Susun_Data.py
python 02_Script/01_Audit_Deskriptif.py
python 02_Script/02_Cocokkan_WVS.py
python 02_Script/03_Parameter_Utama.py
```

00_Susun_Data.py mempertahankan Muslim (Q289 = 5) berusia sedikitnya 18 tahun. Kode jawaban negatif menjadi NA. Kolom yang tidak tersedia pada sebagian negara, yaitu N_TOWN atau I_PSU, diisi NA. Skrip hanya menulis berkas induk yang belum ada setelah memeriksa identitas hasil penyusunan. Kedua hasil penyusunan dari berkas negara yang dipakai dalam penelitian identik dengan berkas induk penulis hingga tingkat bita.

01_Audit_Deskriptif.py memeriksa 26 variabel terhadap berkas negara serta 48 kolom bersama dalam dua berkas induk menggunakan pasangan B_COUNTRY_ALPHA dan D_INTERVIEW. Hasilnya terdapat dalam Seleksi.csv, Saliensi.csv dan Rerata_Negara.csv. Dari 23.631 wawancara, terdapat 20.413 Muslim dewasa. Sebanyak 17.271 orang masuk sampel utama dan 17.118 masuk analisis berpasangan.

02_Cocokkan_WVS.py membandingkan N dan distribusi sepuluh kategori Q180 setiap negara dengan 04_Referensi/F116.csv. Persentase dihitung dari bobot W_WEIGHT tiap kategori dibagi jumlah bobot seluruh wawancara, termasuk nonjawaban dalam penyebut. Cek_F116.csv memuat hasil pembulatan satu desimal.

03_Parameter_Utama.py dapat dijalankan tersendiri jika hanya WVS_Wave7_Master_Final_V2.csv yang tersedia. Skrip diadaptasi dari Cek_Model_WVS.py yang menyertai naskah. Semua skrip Python juga menerima lokasi folder data sebagai argumen pertama.

## Hasil dalam 03_Output

Tabel 3 menggunakan Deskriptif.csv. Bobot responden dinormalisasi agar setiap negara menyumbang 1/16 dari jumlah bobot. Simpangan baku deskriptif adalah akar rerata tertimbang kuadrat simpangan dari rerata. Nilai minimum dan maksimum merupakan nilai teramati. Komposisi.csv mencatat N tanpa bobot dan proporsi berbobot.

Tabel 4 dan 9 dapat dicocokkan dengan Hipotesis.csv untuk koefisien, galat baku dan nilai p. S, K, T3 dan G berturut-turut menyatakan saliensi, persepsi korupsi, kepercayaan kepada tiga lembaga pelaksana dan preferensi tanggung jawab pemerintah. Koreksi Holm berlaku bagi keempat uji dalam model ini. Efek marginal dalam naskah mengacu pada analisis awal.

Tabel 17–19 menggunakan Komposisi.csv dan Parameter_utama.csv. Probit ordinal berbobot memuat 32 koefisien kontrol, 15 indikator negara dengan Bangladesh sebagai acuan dan sembilan ambang. Usia dipusatkan pada rerata tanpa bobot lalu dibagi 50 sebelum dikuadratkan. Kovarians menggunakan skor berbobot menurut negara, faktor 16/15 dan acuan t dengan 15 derajat bebas. Interval kepercayaan 95% bersifat nominal. Indikator negara bertepatan dengan klaster sehingga hanya estimasi titik yang ditampilkan untuk efek tetap negara. Peringkat matriks kovarians terklaster adalah 15.

## Analisis yang didokumentasikan dalam R

Lingkungan yang dilaporkan penulis menggunakan R 4.5.0, MASS 7.3-65, sandwich 3.1-3 dan openxlsx 4.2.9. Salinan skrip R dalam paket mempertahankan perhitungan asli. Pemeriksaan metadata dan keterangannya diperjelas agar kecocokan dengan berkas penelitian tidak disamakan dengan konfirmasi rilis WVS. Skrip dapat mengunduh paket yang belum tersedia dan mengganti keluaran Excel lama. Direktori kerja R harus berisi 01_Data, 02_Script dan 03_Output.

```r
source("02_Script/00_Master_Analysis_Final.R", encoding = "UTF-8")
```
Masukan 01_Data/WVS_Wave7_Master_Final_V2.csv

MD5 e47db16e6753b4df49f3b2452724e724

Keluaran 03_Output/WVS_Analysis_Final.xlsx
Lembar Development Model dan Hypothesis Results memuat hasil model Q108_main. Kode E1–E4 pada model tersebut berpadanan dengan H1–H4 dalam naskah. Penomoran model terdahulu berbeda.

```r
source("02_Script/00_WVS_Fiscal_Norms.R", encoding = "UTF-8")
```
Masukan 01_Data/WVS_Wave7_Master_Fiscal_Norms.csv

MD5 186777a55f75df8cce5406512143d19d

Keluaran 03_Output/WVS_Fiscal_Norms_Results.xlsx
Berkas kedua menambahkan Q177 dan Q179. Analisis menggunakan tiga jawaban dari responden yang sama. Data Gelombang 6 tidak dipakai dalam revisi.

## Asal data dan batas pemeriksaan

Nama 16 CSV memuat v5.1. Kolom version memuat 6-0-0 (2024-04-15) dan kolom doi memuat doi.org/10.14281/18241.20. DOI tersebut mengacu pada WVS 7 versi 5.0.0. Dokumentasi gabungan EVS/WVS mencatat sumber WVS versi 6.0.0 bertanggal 30 April 2024 dengan DOI 10.14281/18241.24. Penomoran versi gabungan EVS/WVS terpisah dari penomoran WVS. Penyebab perbedaan tanggal pada kedua metadata tersebut belum dapat dipastikan. Seluruh estimasi dan replikasi menggunakan berkas negara yang sama. Metadata CSV dibiarkan sebagaimana diterima.

Berkas 04_Referensi/F116.csv berisi N dan persentase 10 kategori jawaban yang ditranskripsikan dari tabulasi F116 untuk 16 negara. Laporan resmi menggunakan gwght. Jumlah wawancara sama untuk semua negara. Sebanyak 159 dari 160 persentase sama pada satu desimal. Kategori 1 di Bangladesh mencakup 765 dari 1.200 wawancara dengan bobot seragam. Nilai 63,75% dibulatkan menjadi 63,8% dalam kode, sedangkan laporan mencantumkan 63,7%. Perbandingan ini tidak memastikan kesamaan rekaman individu dengan rilis gabungan.

## Rujukan

World Values Survey Association, dokumentasi Gelombang 7  
https://www.worldvaluessurvey.org/WVSDocumentationWV7.jsp

Haerpfer dkk. (2022), WVS 7 versi 5.0.0  
https://doi.org/10.14281/18241.20

Haerpfer dkk. (2024), WVS 7 versi 6.0.0  
https://doi.org/10.14281/18241.24

European Values Study dan World Values Survey (2024), Joint EVS/WVS 2017–2022 Dataset, versi 5.0.0  
https://doi.org/10.4232/1.14320

Variable Report – Documentation, hlm. 4, 6–7  
https://access.gesis.org/dbk/69548

Variable Report – Tables, F116, hlm. 409–410  
https://access.gesis.org/dbk/69549

Kleiber, C., & Zeileis, A. (2008). Applied econometrics with R. Springer.  
https://doi.org/10.1007/978-0-387-77318-6

## Verifikasi unduhan

SHA-256 arsip ZIP

`8d1e14a2b20ad8756e9ec1a2db2e7d01b3654c5c7e98f1415a37822e293671b7`
