# Data Ethics Checklist (9 Butir) — UTS Data Acquisition & Management

* **Nama Mahasiswa:** Jeff Frederick Otniel Purba
* **NIM:** 2501010325
* **Kelas:** F — Informatika, INSTIKI
* **Repositori:** https://github.com/jeffrederick/uts_dam_jeff

| No | Butir Data Ethics Checklist | Status | Bukti Kepatuhan |
| :--- | :--- | :--- | :--- |
| 1 | **Lisensi & Hak Penggunaan Data** | Terpenuhi | Tercatat di `data/proces/provenance.json` dan `README.md` (CC BY 4.0 untuk data statistik & Open-Meteo; CC BY-SA 4.0 untuk Wikipedia). |
| 2 | **URL Spesifik & Kewajaran Angka Dataset** | Terpenuhi | Menggunakan URL halaman dataset spesifik Satu Data Bali dengan angka kunjungan dan TPK yang wajar per kabupaten/kota. |
| 3 | **Kepatuhan `robots.txt` & Larangan Situs** | Terpenuhi | Tidak mengakses situs OTA, media sosial, atau Google Maps; `https://id.wikipedia.org/robots.txt` mengizinkan akses halaman target (`True`). |
| 4 | **Identitas Request (`User-Agent`)** | Terpenuhi | Menyertakan email kampus mahasiswa sendiri pada header request: `INSTIKI-DAM-UTS/1.0 (+mailto:2501010325@instiki.ac.id)`. |
| 5 | **Batas Waktu (`timeout`), Jeda & Retry** | Terpenuhi | Menerapkan `timeout=20`, jeda `time.sleep(1.5)` detik antar-request, dan mekanisme retry pada panggilan API. |
| 6 | **Perlindungan Privasi (PII & Quasi-Identifier)** | Terpenuhi | Seluruh data berbentuk agregat kabupaten/kota per bulan; tidak ada PII langsung (nama, NIK, telepon, email). |
| 7 | **Keamanan Kredensial & Token** | Terpenuhi | Tidak ada API key, secret, atau token yang ditulis langsung di dalam notebook `.ipynb`. |
| 8 | **Keutuhan Berkas Mentah & Hash MD5** | Terpenuhi | Seluruh file di `data/raw` disimpan tanpa diubah dan dicatat hash MD5-nya di `data/proces/provenance.json`. |
| 9 | **Keaslian Pengerjaan & Bebas Duplikasi** | Terpenuhi | Dikerjakan mandiri serta divalidasi melalui `merge(..., validate="many_to_one")` dengan hasil `0` baris duplikat. |
