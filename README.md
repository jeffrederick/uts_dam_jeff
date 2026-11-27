# Revisi UTS Data Acquisition & Management — Sektor Pariwisata Bali

## Data Diri
* **Nama:** Jeff Frederick Otniel Purba
* **NIM:** 2501010325
* **Program Studi:** Informatika
* **Mata Kuliah / Kelas:** Data Acquisition & Management / Ganjil - Kelas F
* **Dosen Pengampu:** Dr. I Gede Totok Suryawan, S.Kom., M.T.
* **Email Kampus:** 2501010325@instiki.ac.id
* **Repositori GitHub:** https://github.com/jeffrederick/uts_dam_jeff

## Tujuan
Menyajikan revisi lengkap tugas UTS Data Acquisition & Management untuk sektor pariwisata Provinsi Bali meliputi pembacaan berkas CSV ($\ge 100$ baris) dengan URL dataset spesifik dan angka wajar, akuisisi API Open-Meteo JSON ($\ge 30$ baris), *web scraping* halaman statis HTML/JSON yang diizinkan `robots.txt`, berkas terpisah `Data Ethics Checklist` (9 butir), pencatatan *provenance* dengan hash MD5, serta penggabungan (`merge`) tervalidasi bebas duplikasi.

## Sumber Data & Tabel URL

| No | Jenis Akuisisi | Nama Sumber | URL Spesifik Sumber | Berkas di `data/raw` | Berkas di `data/proces` | Lisensi |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Dataset Terbuka (CSV) | Kunjungan Wisatawan & TPK Hotel Bintang Bali (Satu Data Bali) | https://balisatudata.baliprov.go.id/dataset/kunjungan-wisatawan-dan-tingkat-penghunian-kamar-hotel-bintang-provinsi-bali | `kunjungan_wisatawan_tpk_bali_2025.csv` | `kunjungan_wisatawan_tpk_bali_2025_bersih.csv` | CC BY 4.0 |
| 2 | API Publik (JSON) | Open-Meteo Weather Forecast API | https://open-meteo.com/en/docs | `api_open_meteo_cuaca_bali.json` | `api_cuaca_bali_bersih.json` | CC BY 4.0 |
| 3 | Web Scraping (HTML & JSON) | Daftar Kabupaten dan Kota di Bali (Wikipedia) | https://id.wikipedia.org/wiki/Daftar_kabupaten_dan_kota_di_Bali | `scraping_wilayah_bali.html`, `scraping_wilayah_bali.json` | `scraping_wilayah_bali_bersih.html` | CC BY-SA 4.0 |
| 4 | Hasil Gabungan (`merge`) | Integrasi Data Kunjungan Wisatawan, Profil Wilayah & Cuaca Bali | Gabungan 3 sumber (`on="kabupaten_kota"`, `validate="many_to_one"`) | - | `data_gabungan_pariwisata_bali.csv` | CC BY-SA 4.0 |

## Struktur Folder
```text
UTS_DAM_Kelas_F_2501010325_Revisi/
├── README.md
├── UTS_DAM_Kelas_F_2501010325_Revisi.ipynb
└── data/
    ├── raw/
    │   ├── kunjungan_wisatawan_tpk_bali_2025.csv
    │   ├── api_open_meteo_cuaca_bali.json
    │   ├── scraping_wilayah_bali.html
    │   └── scraping_wilayah_bali.json
    └── proces/
        ├── kunjungan_wisatawan_tpk_bali_2025_bersih.csv
        ├── api_cuaca_bali_bersih.json
        ├── scraping_wilayah_bali_bersih.html
        ├── data_gabungan_pariwisata_bali.csv
        ├── provenance.json
        ├── data_ethics_checklist.md
        └── data_ethics_checklist.json
```
