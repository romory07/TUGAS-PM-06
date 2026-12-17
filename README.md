# WargaHub P06 — Jetpack Compose, Material Design 3, Autentikasi, Otorisasi, Permissions & Privasi

Proyek Praktikum 06 Pemrograman Mobile (**PTI23043**) membangun **WargaHub P06** sebagai MVP demonstrator lokal satu perangkat menggunakan **Android Kotlin**, **Jetpack Compose**, **Material Design 3**, **Room 3**, **Repository**, dan **ViewModel**.

---

## 1. Identitas & Lingkungan Aktual

| Komponen | Nilai Aktual |
|---|---|
| Nama Mahasiswa | Miftahurroziqin |
| NIM | `240104040143` |
| Kelas / Semester | TI24A / Semester 5 |
| Mata Kuliah / Dosen | Praktikum Pemrograman Mobile (`PTI23043`, 1 SKS) — Muhayat, M.IT |
| Program Studi | Teknologi Informasi, UIN Antasari Banjarmasin |
| Proyek / Package | `WargaHubP06` / `id.antasari.p06.wargahub` |
| Tanggal Build & Uji | 17 Desember 2026 |
| Sistem Operasi Host | Windows 11 (10.0 amd64) |
| JDK / Compiler | Eclipse Adoptium OpenJDK `21.0.13+9-LTS` (`javac 21.0.13`), JVM Target `17` |
| Gradle Wrapper / AGP | Gradle `8.13` / Android Gradle Plugin `8.13.1` |
| Kotlin & Compose Compiler | `2.2.21` (kedua plugin) |
| Compose BOM | `2025.10.01` (Material 3 dari BOM, `material-icons-extended:1.7.8`) |
| Activity / Lifecycle / Navigation | `1.11.0` / `2.9.4` / `2.9.5` |
| KSP / Room 3 / SQLite Driver | `2.3.12` / `3.0.3` / `sqlite-framework:2.7.1` |
| SDK | `compileSdk 36`, `buildToolsVersion 36.0.0`, `targetSdk 36`, `minSdk 26` |
| Perangkat Uji (Emulator) | `Medium_Phone_API_37.0` (`sdk_gphone64_x86_64`, Android 17 / API 37) |
| Identitas APK Debug | `app/build/outputs/apk/debug/app-debug.apk` (v1.0 / versionCode 1, 18.817.891 byte, SHA-256: `C1FE9756EA6E1D4597E6D490D93E9EC6DEE48E220C2DB914F024AA98C777820A`) |

---

## 2. Cara Build, Run, dan Pengujian

Jalankan perintah berikut dari root proyek `WargaHubP06` (Windows PowerShell):

```powershell
# Verifikasi versi Gradle & JDK
.\gradlew.bat --version

# Build APK Debug + ekspor skema Room ke app/schemas/
.\gradlew.bat assembleDebug

# Jalankan seluruh JVM & Robolectric unit/host tests (15 test)
.\gradlew.bat testDebugUnitTest

# Kompilasi & jalankan Compose UI instrumentation tests pada emulator/HP (4 test)
.\gradlew.bat assembleDebugAndroidTest
.\gradlew.bat connectedDebugAndroidTest

# Analisis kualitas kode, manifest, aksesibilitas & permission
.\gradlew.bat lintDebug
```

Hasil luaran otomatis:
- **APK Debug**: `app/build/outputs/apk/debug/app-debug.apk`
- **Skema Room 3**: [`app/schemas/id.antasari.p06.wargahub.data.WargaDatabase/1.json`](app/schemas/id.antasari.p06.wargahub.data.WargaDatabase/1.json)
- **Laporan Unit Test**: `app/build/reports/tests/testDebugUnitTest/index.html` (**15/15 lulus**)
- **Laporan Connected UI Test**: `app/build/reports/androidTests/connected/debug/index.html` (**4/4 lulus** di Emulator Android 17 / API 37)
- **Laporan Lint**: `app/build/reports/lint-results-debug.html` (**0 Error**, **0 `UnusedResources`**)

---

## 3. Akun Fixture Latihan

Akun berikut merupakan kredensial fixture yang sengaja disediakan modul untuk pengujian lokal satu perangkat (bukan akun produksi):

| Email Demo | Nama | Peran | Kata Sandi Latihan |
|---|---|---|---|
| `nadia@demo.local` | Nadia | `WARGA` | `Warga#062026` |
| `raka@demo.local` | Raka | `WARGA` | `Warga#062026` |
| `petugas@demo.local` | Petugas Demo | `PETUGAS` | `Warga#062026` |

> Peran ditentukan dari daftar akun terverifikasi (`DemoAccounts`), bukan dipilih pengguna lewat form login dan tidak disimpan di `SharedPreferences`.

---

## 4. Fitur MVP yang Diimplementasikan

- **Halaman Depan & Login (`AuthScreens.kt`)**: Identitas WargaHub, ringkasan manfaat, dialog privasi & batas simulasi (`PRIVACY`), validasi login lokal dengan verifikasi PBKDF2-HMAC-SHA256 (120.000 iterasi) pada `Dispatchers.Default`, toggle tampil/sembunyi kata sandi, indikator progress, dan pesan error netral.
- **Navigasi Empat Tab + Tujuan Tambahan (`AppNavigation.kt`)**: Pemisahan `GuestGraph` (`welcome`, `login`) dan `MainGraph` (`home`, `reports`, `services`, `account`, `form/{id}`, `detail/{id}`) yang di-`key` berdasarkan identitas sesi (`user?.id ?: "guest"`), sehingga logout membuang graph terlindungi sepenuhnya.
- **Beranda & Layanan (`HomeAndServices.kt`)**: Sapaan sesuai peran, statistik jumlah laporan berdasarkan status langsung dari Room, 3 laporan terbaru, aksi cepat buat/lihat laporan, serta 4 kartu panduan lokal yang membuka dialog informasi bantuan.
- **Laporan, Pencarian, Filter, CRUD & Status (`ReportsScreen.kt`, `FormAndDetail.kt`)**:
  - `LazyColumn` dengan `key = { it.id }`, pencarian judul/lokasi, filter status (`SEMUA`, `BARU`, `DIPROSES`, `SELESAI`), dan tombol reset pencarian/filter.
  - Formulir validasi per field (Judul 5–100, Kategori wajib dari daftar, Lokasi 3–80, Deskripsi 20–500) dengan label aksi **Simpan ke Perangkat**.
  - Rincian laporan: warga pemilik dapat mengubah/menghapus hanya saat status `BARU` (dengan dialog konfirmasi hapus); petugas demo hanya dapat menaikkan status satu arah (`BARU → DIPROSES → SELESAI`).
- **Akun, Tema Material 3, Permissions & Privasi (`AccountScreen.kt`, `Theme.kt`, `Notifier.kt`)**:
  - Switch tema gelap/terang (`WargaTheme`), urutan ID terbaru/terlama, dan pilihan notifikasi bukti simpan lokal (tersimpan di `wargahub_p06_preferences` tanpa kredensial/sesi/role).
  - Izin `POST_NOTIFICATIONS` diminta secara kontekstual setelah dialog penjelasan pada API 33+; menolak izin tetap mengizinkan seluruh fitur laporan.
  - Notifikasi menggunakan `PendingIntent.FLAG_IMMUTABLE`, `VISIBILITY_SECRET`, dan teks umum (*"Operasi lokal selesai. Buka aplikasi untuk memeriksa."*) tanpa judul/lokasi/pemilik.

---

## 5. Arsitektur & Alur Data

```text
Jetpack Compose UI (AuthScreens, HomeAndServices, ReportsScreen, FormAndDetail, AccountScreen)
        │  Event aksi (login, save, act, saveSettings, logout) & observasi StateFlow
        ▼
ViewModel Layer (AppViewModel, FormViewModel, DetailViewModel)
        │  Menjaga state UI (loading, busy, error, done, draft), guard ketukan berulang
        ▼
Repository & Security Layer (ReportRepository, AuthRepository, Policy, Validation)
        │  Mutex sesi in-memory, pemeriksaan hak akses (canCreate/canRead/canEdit/canAdvance)
        ▼
Data & Platform Layer (ReportDao, WargaDatabase / Room 3 SQLite, Preferences, Notifier)
```

### Alur Sesi & Otorisasi
1. `AuthRepository` menyimpan sesi aktif **hanya di memori** (`MutableStateFlow<User?>`) dan menserialisasi `login`, `logout`, dan `authorized { ... }` menggunakan `Mutex`.
2. Setiap operasi `ReportRepository` (`observe`, `get`, `forEdit`, `save`, `delete`, `advance`) memeriksa sesi dan aturan `Policy` secara independen dari UI. `ownerId` saat `insert` selalu diambil dari sesi aktif (`u.id`), dan SQL `UPDATE`/`DELETE` turut menyaring `WHERE id=:id AND ownerId=:owner AND status='BARU'`.
3. `WargaRoot` memakai `key(user?.id ?: "guest")` untuk mengganti seluruh pohon `NavHost` saat login/logout sehingga tidak ada state atau sisa data akun sebelumnya yang terbaca.

### Alur Permission Notifikasi
1. `WargaHubApp.onCreate()` hanya menyiapkan `NotificationChannel` (`local_receipts`) tanpa meminta izin runtime.
2. Pengguna mengaktifkan switch notifikasi di tab **Akun** → muncul dialog persetujuan kontekstual → tombol **Lanjutkan** memeriksa `notifier.allowed()`, dan hanya pada API 33+ memanggil `RequestPermission(POST_NOTIFICATIONS)`.
3. Status izin diperbarui otomatis saat `ON_RESUME` (`LifecycleEventObserver`), termasuk jika pengguna mencabut izin atau memblokir channel di setelan sistem.

---

## 6. Lingkup Lokal & Keterbatasan

- **Simulasi satu perangkat**: Tidak ada koneksi internet (`INTERNET` tidak diminta di Manifest), tidak ada backend/server kelurahan, tidak ada pendaftaran akun publik atau reset kata sandi.
- **Akun demo & verifikasi lokal**: Salt, verifier PBKDF2, dan jumlah iterasi adalah fixture pengajaran, bukan desain autentikasi produksi.
- **Privasi penyimpanan**: `allowBackup="false"`, `fullBackupContent="false"`, dan `data_extraction_rules.xml` mengecualikan data latihan dari cloud backup/device transfer, tetapi penyimpanan privat Android bukan enkripsi database dan bukan pengganti otorisasi server.
- **Batas pengujian perangkat**: Pengujian perangkat nyata baru dijalankan pada Emulator Android 17 (API 37). Perangkat API 26–32 (`M22`) dan pembaca layar TalkBack interaktif (`M28`) belum diuji secara penuh dan dicatat secara transparan pada [`docs/hasil-uji.md`](docs/hasil-uji.md).

---

## 7. Jawaban Pertanyaan Refleksi (Bagian 9.4)

1. **Apa perbedaan autentikasi, otorisasi, dan permission Android pada WargaHub?**
   - **Autentikasi** memverifikasi siapa pengguna yang masuk melalui `AuthRepository.login()` terhadap `DemoAccounts` (menghasilkan objek `User` pada sesi memori).
   - **Otorisasi** menentukan tindakan apa yang diizinkan bagi pengguna tersebut melalui `Policy` dan guard di `ReportRepository` (misalnya `WARGA` hanya boleh mengelola laporannya sendiri yang berstatus `BARU`; `PETUGAS` boleh membaca semua laporan dan menaikkan status).
   - **Permission Android** adalah izin tingkat sistem operasi (`POST_NOTIFICATIONS`) untuk mengakses kemampuan platform (menampilkan notifikasi). Memberi izin notifikasi tidak mengubah peran `WARGA` menjadi `PETUGAS`.

2. **Mengapa role tidak diambil dari checkbox login atau `SharedPreferences`?**
   Karena input UI dan `SharedPreferences` dapat dimodifikasi atau salah dipulihkan antar sesi. Pada WargaHub, peran selalu diturunkan dari akun yang lolos verifikasi kredensial di `AuthRepository` dan hanya hidup di memori selama sesi aktif.

3. **Bagaimana `Repository` tetap menolak ID akun lain walaupun route dapat dimanipulasi?**
   Route `detail/{id}` dan `form/{id}` hanya mengirim `Long` ID. Sebelum mengembalikan atau mengubah baris database, `ReportRepository` memanggil `auth.authorized { ... }` dan `readable(u, id)` yang memeriksa `Policy.canRead(u, row.ownerId)` serta `Policy.canEdit(...)`. Selain itu, query SQL `edit`/`delete` menyertakan klausa `WHERE id=:id AND ownerId=:owner AND status='BARU'`. Hal ini dibuktikan secara langsung oleh `RepositoryTest` tanpa lewat UI.

4. **Mengapa kata sandi tidak memakai `rememberSaveable`, sedangkan draf form berada pada `ViewModel`?**
   `rememberSaveable` menyimpan nilai ke `Bundle` saved instance state yang dapat bertahan lebih lama pada mekanisme pemulihan state Android, sehingga tidak cocok untuk kredensial sensitif seperti kata sandi (yang cukup memakai `remember`). Sebaliknya, draf formulir laporan (`Draft`) adalah data non-sensitif yang diharapkan tidak hilang saat pengguna memutar layar, sehingga disimpan di `FormViewModel`.

5. **Apa yang hilang dan tetap ada setelah rotasi, logout, force stop, dan Clear storage?**
   - **Rotasi layar**: Sesi, data Room, preferensi, dan draf form (di `ViewModel`) tetap ada; input kata sandi di layar login hilang.
   - **Logout**: Sesi memori dihapus, notifikasi dibersihkan, graph terlindungi dibuang; data laporan Room dan preferensi tetap tersimpan di disk.
   - **Force stop**: Sesi memori dan draf belum disimpan hilang (wajib login ulang); laporan Room, status, dan preferensi tetap pulih dari disk.
   - **Clear storage / Uninstall**: Seluruh database Room (`wargahub-p06.db`) dan preferensi lokal ikut terhapus.

6. **Mengapa notifikasi yang gagal tidak boleh dianggap sebagai laporan gagal disimpan?**
   Notifikasi lokal hanyalah umpan balik tambahan (*side-effect*), sedangkan sumber kebenaran adalah penyimpanan Room. Jika izin dicabut atau layanan notifikasi sistem bermasalah setelah `app.reports.save(...)` berhasil, menganggap simpan gagal akan menyesatkan pengguna dan mendorong pengiriman ulang yang menciptakan duplikasi data.

7. **Bagaimana `Theme`, `Typography`, `Shapes`, dan komponen bersama membentuk UI konsisten?**
   `WargaTheme` menerapkan satu `ColorScheme` (Light/Dark teal dengan pasangan `on*` yang kontras), skala `Typography` (`headlineLarge` 32sp hingga `labelLarge` 14sp), dan `Shapes` (12/20/28 dp) di akar aplikasi. Komponen bersama (`Page`, `InfoCard`, `Action`, `ErrorText`, `PrivacyDialog`) mewarisi token tersebut sehingga jarak 16/20 dp, lebar maksimum 720 dp, area sentuh minimal 52 dp, dan perilaku scroll/IME seragam di seluruh layar.

8. **Bukti apa yang masih diperlukan sebelum aplikasi layak disebut MVP produksi?**
   Autentikasi dan otorisasi berbasis server (token bertanda tangan/session audit, Credential Manager), enkripsi data sensitif saat transit (HTTPS/TLS) dan saat diam jika diperlukan, pengujian pada rentang perangkat nyata (API 26–32 dan 33+), audit aksesibilitas TalkBack menyeluruh, uji keamanan/penetrasi, kebijakan retensi data resmi, serta validasi usability oleh pengguna akhir nyata.

---

## 8. Dokumentasi & Bukti Layar

- Matriks Pengujian M01–M28 & Keputusan MVP: [`docs/hasil-uji.md`](docs/hasil-uji.md)
- Catatan Debugging, Reproduksi Bug & Temuan–Perbaikan: [`docs/debugging.md`](docs/debugging.md)
- Logcat Aman (`WargaHubP06`): [`docs/logcat_wargahub_p06.txt`](docs/logcat_wargahub_p06.txt)
- Bukti Screenshot (`screenshots/`): 27 tangkapan layar mencakup halaman depan, privasi, login gagal, beranda, validasi, form, CRUD, 4 tab, isolasi peran (Nadia/Raka/Petugas), tema terang/gelap, izin notifikasi (kontekstual, sistem, notifikasi aman, pencabutan & offline), rotasi landscape, serta hasil test otomatis & lint.
