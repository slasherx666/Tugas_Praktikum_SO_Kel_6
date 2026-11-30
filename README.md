# Sistem Backup dan Monitoring Layanan Berbasis Linux Container

## 1. Deskripsi Proyek
Proyek ini merupakan sistem backup dan monitoring layanan berbasis Linux Container untuk membantu pencadangan data serta pemeriksaan kondisi sistem sebelum backup dilakukan.

Sistem terdiri dari dua fungsi utama, yaitu backup dan restore untuk mengelola pencadangan serta pemulihan data, dan monitoring untuk memeriksa kapasitas disk serta status layanan sebelum proses backup dijalankan.

## 2. Fitur Sistem
- Backup folder sumber ke arsip `tar.gz`.
- Restore data dari arsip backup.
- Verifikasi Checksum SHA-256 sebelum restore.
- Monitoring kapasitas disk dan status layanan.
- Logging aktivitas dan kesalahan.
- Penyimpanan arsip dan log menggunakan Docker named volume.
- Penggunaan bind mount read-only untuk melindungi data sumber.
- Pembatasan resource countainer (CPU 0.5, memori 256 MB, dan 100 proses). 

## 3. Persyaratan
Sebelum menjalankan proyek, pastikan perangkat telah memiliki:
- Linux.
- Docker Engine.
- Docke Compose.
- Git.

## 4. Struktur Direktori

```text
Tugas_Praktikum_SO_Kel_6/
├── backup_folder/
├── docs/
│   └── JOBDESK2-container.md
├── dummy_assets/
│   └── rekap_pesanan/
├── evidence/
│   ├── 01_build.log
│   ├── 02_run.log
│   ├── 04_monitoring.log
│   └── hasil_uji_final.log
├── tests/
│   └── test_container.sh
├── Dockerfile
├── docker-compose.yml
├── backup_ecommerce.sh
└── README.md
```

## 5. Instalasi dan Konfigurasi
### 5.1 Clone Repository
```bash
git clone https://github.com/slasherx666/Tugas_Praktikum_SO_Kel_6.git
cd Tugas_Praktikum_SO_Kel_6
```

### 5.2 Build dan Menjalankan Container
Jalankan perintah berikut untuk membangun image dan menjalankan container menggunakan Docker Compose.
```bash
docker compose up -d --build
```

Periksa status container:
```bash
docker compose ps
```
Container yang digunakan bernama `sysguard-backup` dengan image `sysguard-backup:1.0`.

### 5.3 Konfigurasi Penyimpanan

Sistem menggunakan Docker volume untuk menyimpan arsip backup dan log agar tetap tersedia meskipun container dihentikan atau dibuat ulang.

Folder sumber dipasang menggunakan bind mount read-only sehingga container hanya dapat membaca data sumber tanpa mengubah isinya.

## 6. Cara Menjalankan Backup dan Restore
### 6.1 Backup
Backup dijalankan melalui script di dalam container dengan mode `backup`.
```bash
docker exec sysguard-backup /opt/sysguard/backup_ecommerce.sh backup /data/source /data/backup
```
Sistem akan melakukan pemeriksaan kapasitas disk dan status layanan terlebih dahulu. Jika kondisi memenuhi persyaratan, data sumber akan dikompresi menjadi arsip `.tar.gz` dan checksum SHA-256 akan dibuat.

### 6.2 Restore
Restore dilakukan menggunakan arsip terbaru ke direktoru /tmp/restore:
```bash
docker exec sysguard-backup sh -c 'ARCHIVE=$(ls -t /data/backup/*.tar.gz | head -1); /opt/sysguard/backup_ecommerce.sh restore "$ARCHIVE" /tmp/restore'
```
Restore akan memeriksa checksum apabila file checksum tersedia. Jika checksum tidak sesuai, proses restore dihentikan.

Periksa hasil pemulihan:
```bash
docker exec sysguard-backup ls -lah /tmp/restore
```

## 7. Verifikasi dan Pengujian
Verifikasi dilakukan untuk memastikan container, proses backup, dan penyimpanan berjalan sesuai konfigurasi.
### 7.1 Memeriksa Container 
```bash
docker compose ps
docker inspect sysguard-backup
```

### 7.2 Memeriksa Hasil Backup 
```bash
docker exec sysguard-backup ls -lah /data/backup
```
Periksa arsip yang dapat dibaca:
```bash
docker exec sysguard-backup sh -c 'tar -tzf "$(ls -t /data/backup/*.tar.gz | head -1)"'
```

### 7.3 Memeriksa Log
Memeriksa log aktivitas backup:
```bash
docker exec sysguard-backup cat /data/logs/backup_activity.log
```
Log container:
```bash
docker logs sysguard-backup
```

### 7.4 Menjalankan Script Pengujian
Pastikan container sudah berjalan, kemudian jalankanscript pengujian:
```bash
chmod +x tests/test_container.sh
./tests/test_container.sh
```
Script pengujian akan memeriksa backup normal, validasi input, akses read-only, pembacaan arsip, persistensi volume, resource limit, serta statistik container. 

Hasil pengujian akan disimpan di folder `evidence/.`

### 7.5 Hasil Pengujian
Berdasarkan pengujian yang telah dilakukan:
- Backup normal berhasil menghasilkan arsip.
- Validasi folder sumber dan jumlah argumen berjalan sesuai kondisi.
- Penulisan pada bind mount read-only berhasil ditolak.
- Arsip backup dapat dibaca
- Arsip tetap tersedia setelah container dihentikan dan dijalankan kembali.
- Pembatasan resource container berhasil diterapkan.
- Statistik kontainer dan log aktivitas dapat diperiksa.

Bukti pengujian tersedia pada folder `evidence/` dan dokumentasi tambahan pada `docs/JOBDESK2-container.md.`

## 8. Cleanup
Untuk menghentikan dan menghapus container serta network yang dibuat oleh Docker Compose:
```bash
docker compose down
```

Perintah tersebut tidak menghapus named volume, sehingga arsip backup dan log masih tersimpan dan dapat digunakan kembali ketika container dijalankan kembali.

Jika ingin menghapus seluruh resource termasuk named volume:
Log container:
```bash
docker compose down -v
```
**Perhatian:** Perintah `docker compose down -v` akan menghapus data backup dan log yang tersimpan dalam named volume. Pastikan arsip yang masih diperlukan telah disalin atau tidak lagi dibutuhkan sebelum menjalankan perintah tersebut.


## 8. Rollback dan Pemulihan Data
Rollback dilakukan dengan memulihkan data dari arsip backup yang tersedia.

Langkah-langkah pemulihan:
1. Periksa arsip backup yang tersedia.
2. Pilih arsip yang akan dipulihkan.
3. Jalankan proses restore menggunakan script.
4. Pastikan checksum SHA-256 sesuai.
5. Periksa hasil pemulihan pada direktori tujuan.

Contoh memulihkan arsip terbaru:
```bash
docker exec sysguard-backup sh -c 'ARCHIVE=$(ls -t /data/backup/*.tar.gz | head -1); /opt/sysguard/backup_ecommerce.sh restore "$ARCHIVE" /tmp/restore'
```

Periksa data hasil restore:
```bash
docker exec sysguard-backup ls -lah /tmp/restore
```

Data hasil pemulihan ditempatkan pada direktori tujuan yang ditentukan. Sebelum mengganti data pada lokasi asli, pastikan hasil pemulihan sudah diperiksa agar tidak terjadi kehilangan data.

## 9. Rollback dan Pemulihan Data

Rollback dilakukan apabila data perlu dikembalikan menggunakan arsip backup yang tersedia.

Langkah-langkah pemulihan:

1. Periksa arsip backup yang tersedia.
2. Pilih arsip yang akan digunakan.
3. Jalankan proses restore.
4. Pastikan checksum SHA-256 sesuai.
5. Periksa data hasil pemulihan.

Contoh pemulihan arsip terbaru:

```bash
docker exec sysguard-backup sh -c 'ARCHIVE=$(ls -t /data/backup/*.tar.gz | head -1); /opt/sysguard/backup_ecommerce.sh restore "$ARCHIVE" /tmp/restore'
```

Periksa hasil restore:

```bash
docker exec sysguard-backup ls -lah /tmp/restore
```

Data hasil pemulihan ditempatkan pada direktori tujuan yang ditentukan. Sebelum mengganti data pada lokasi asli, pastikan hasil pemulihan sudah diperiksa agar tidak terjadi kehilangan data.

## 10. Exit Code

| Kode | Keterangan |
|---|---|
| 0 | Proses berhasil |
| 1 | Jumlah parameter atau mode tidak sesuai |
| 2 | Folder sumber atau arsip tidak ditemukan |
| 3 | Gagal membuat folder tujuan |
| 4 | Tidak memiliki izin menulis ke folder tujuan |
| 5 | Proses backup atau ekstraksi gagal |
| 6 | Penggunaan disk melebihi batas |
| 7 | Layanan yang dibutuhkan tidak aktif atau tidak terdeteksi |
| 8 | Verifikasi checksum gagal |
| 9 | Verifikasi hasil restore gagal |

Exit code digunakan untuk mengetahui hasil eksekusi script. Kode dapat diperiksa menggunakan perintah:
```bash
echo $?
```

## 11. Keamanan dan Keterbatasan

### Keamanan
- Container berjalan menggunakan user non-root.
- Folder sumber dipasang dalam mode read-only.
- Container tidak menggunakan privileged mode.
- Docker socket tidak dipasang ke dalam container.
- Penggunaan CPU, memori, dan jumlah proses dibatasi.

### Keterbatasan
- Backup masih dijalankan secara manual dan belum menggunakan penjadwalan otomatis.
- Container tidak membuka port untuk akses SSH/SFTP.
- Log container menggunakan zona waktu UTC.
- Pengujian dilakukan berdasarkan skenario dan lingkungan yang telah ditentukan.

## 12. Informasi Repository dan Rilis
- **Nama kelompok:** Kelompok 6
- **Repository:** Tugas_Praktikum_SO_Kel_6
- **Branch:** Main
