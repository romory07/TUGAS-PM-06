# Laporan Hasil Pengujian Aktual — WargaHub P06

## 1. Identitas & Lingkungan Pengujian

| Kolom | Keterangan Aktual |
|---|---|
| Proyek / Package | `WargaHubP06` / `id.antasari.p06.wargahub` |
| NIM / Nama | `240104040142` / Ahmad Firdaus (TI24A / Semester 5) |
| Tanggal Pengujian | 17 Desember 2026 |
| Identitas APK Debug | `app/build/outputs/apk/debug/app-debug.apk` (versionName `1.0`, versionCode `1`, 18.817.891 byte, SHA-256 `C1FE9756EA6E1D4597E6D490D93E9EC6DEE48E220C2DB914F024AA98C777820A`) |
| Skema Room 3 | `app/schemas/id.antasari.p06.wargahub.data.WargaDatabase/1.json` (version 1) |
| Host & JDK | Windows 11 amd64, Eclipse Adoptium OpenJDK `21.0.13+9-LTS` (`javac 21.0.13`), JVM target `17` |
| Konfigurasi Build | Gradle `8.13`, AGP `8.13.1`, Kotlin & Compose plugin `2.2.21`, Compose BOM `2025.10.01`, KSP `2.3.12`, Room 3 `3.0.3`, SQLite `2.7.1`, `compileSdk 36`, `targetSdk 36`, `minSdk 26`, `espresso-core 3.7.0` (`androidTestImplementation`) |
| Perangkat Uji (API 33+) | Android Emulator `Medium_Phone_API_37.0` (`sdk_gphone64_x86_64`, Android 17 / API 37), orientasi Portrait & Landscape, font scale default `1.0` |
| Perangkat Uji (API 26–32) | Tidak tersedia pada host pengujian ini (ditandai **Belum Diuji** pada `M22`) |

---

## 2. Ringkasan Pengujian Otomatis

| Suite Pengujian | Lingkungan | Jumlah Test | Lulus | Gagal / Skip | Bukti |
|---|---|---:|---:|---:|---|
| `PolicyAndValidationTest` | JVM (`testDebugUnitTest`) | 5 | 5 | 0 | `screenshots/25_hasil_unit_test.png` |
| `RepositoryTest` | Robolectric API 34 + SQLite `AndroidSQLiteDriver` (`testDebugUnitTest`) | 6 | 6 | 0 | `screenshots/25_hasil_unit_test.png` |
| `ComposeHostTest` | Robolectric API 34 Native Graphics (`testDebugUnitTest`) | 4 | 4 | 0 | `screenshots/25_hasil_unit_test.png` |
| **Total Unit / Host Test** | **`.\gradlew.bat testDebugUnitTest`** | **15** | **15** | **0** | `app/build/reports/tests/testDebugUnitTest/index.html` |
| `NavigationUiTest` | Emulator `Medium_Phone_API_37.0` Android 17 / API 37 (`connectedDebugAndroidTest`) | 4 | 4 | 0 | `screenshots/26_hasil_connected_ui_test.png` |
| Android Lint (`lintDebug`) | Static analysis debug + test sources | — | 0 Error | 10 Warning versi acuan/KTX | `screenshots/27_hasil_lint.png` |

---

## 3. Matriks Skenario Pengujian MVP (M01–M28)

Data fiktif yang digunakan pada pengujian manual pada APK debug final:
- **Nadia (`nadia@demo.local`)**: `P06-A-001 Lampu jalan padam` (Lampu) dan `P06-A-002 Saluran drainase tersumbat` (Drainase).
- **Raka (`raka@demo.local`)**: `P06-B-001 Sampah menumpuk di taman` (Sampah).
- **Petugas Demo (`petugas@demo.local`)**: Memeriksa semua laporan dan menaikkan status `P06-A-001`.

| ID | Kondisi & Aksi Uji | Perilaku Aktual yang Diamati | Status | Bukti |
|---|---|---|---|---|
| **M01** | Depan & privasi: buka aplikasi tanpa sesi, buka dialog privasi, tutup, tekan Mulai | Halaman depan menampilkan identitas WargaHub, batas simulasi lokal, dialog privasi terbaca lengkap dan dapat ditutup; tidak ada dialog izin sistem yang muncul | **Lulus** | `screenshots/01_halaman_depan.png`, `screenshots/02_dialog_privasi.png` |
| **M02** | Login salah: `nadia@demo.local` + sandi salah (`salah12345`) | Tampil pesan netral *"Perhatian: Email atau kata sandi salah; periksa isian."* dengan kata sandi tetap tersembunyi; halaman terlindungi tidak terbuka; Logcat mencatat `AUTH_REJECTED` | **Lulus** | `screenshots/03_login_gagal.png`, `docs/logcat_wargahub_p06.txt` |
| **M03** | Login benar sebagai Nadia (`nadia@demo.local`) | Masuk ke Beranda dengan judul *"Halo, Nadia"* dan kartu *"Ruang warga"*; keempat tab (`Beranda`, `Laporan`, `Layanan`, `Akun`) terbuka normal | **Lulus** | `screenshots/04_beranda_nadia_kosong.png`, `screenshots/26_hasil_connected_ui_test.png` |
| **M04** | Navigasi empat tab berulang & buka/tutup panduan layanan | Pindah tab tidak menumpuk tujuan duplikat; tab Layanan menampilkan 4 kartu panduan yang membuka dialog bantuan dan dapat ditutup | **Lulus** | `screenshots/11_tab_layanan.png`, `screenshots/12_layanan_dialog_panduan.png`, `screenshots/13_tab_akun_terang.png` |
| **M05** | Awal kosong setelah `pm clear` | Menampilkan hitungan `Total laporan: 0` dan teks kosong informatif (berbeda dari state gagal); tombol *Buat Laporan* tampil untuk warga | **Lulus** | `screenshots/04_beranda_nadia_kosong.png` |
| **M06** | Validasi form: judul 4 char (`1234`), kategori kosong, lokasi 2 char (`ab`), deskripsi 19 char | Muncul pesan error per field (*"Judul 5–100 karakter."*, *"Pilih kategori laporan."*, *"Lokasi 3–80 karakter."*, *"Deskripsi 20–500 karakter."*); data tidak ditulis ke Room; input tetap dipertahankan | **Lulus** | `screenshots/05_form_validasi_gagal.png`, `RepositoryTest.invalidInputNeverWrites` |
| **M07** | Tambah `P06-A-001` dan `P06-A-002` valid | Kedua laporan tersimpan dengan ID berbeda (`ID 1` dan `ID 2`); Beranda memperbarui hitungan `Total laporan: 2`, `Baru: 2` | **Lulus** | `screenshots/06_form_isi_valid.png`, `screenshots/07_beranda_nadia_terisi.png` |
| **M08** | Cari judul (`Lampu`), filter status, lalu reset | Daftar menyaring tepat ke `P06-A-001`; menghapus pencarian mengembalikan semua laporan tanpa menghapus data database | **Lulus** | `screenshots/08_tab_laporan_cari_filter.png` |
| **M09** | Ubah isi `P06-A-001` (status `BARU`) | Lokasi diperbarui ke `Jalan Melati Blok A Utara` dengan `ID 1` dan `createdAt` tetap sama; jumlah total tidak bertambah | **Lulus** | `screenshots/09_rincian_nadia_baru.png`, `RepositoryTest.crudAndReopen` |
| **M10** | Hapus batal pada `P06-A-002` | Dialog *"Hapus laporan?"* muncul; menekan *Batal* menutup dialog dan `P06-A-002` tetap ada | **Lulus** | `screenshots/10_dialog_hapus_konfirmasi.png` |
| **M11** | Hapus konfirmasi pada `P06-A-002` | Menekan *Ya, hapus* menghapus `P06-A-002` dari Room, kembali ke daftar laporan dengan aman, dan hitungan berkurang | **Lulus** | `screenshots/10_dialog_hapus_konfirmasi.png`, `NavigationUiTest.createEditDeleteThroughUi` |
| **M12** | Isolasi akun warga lain: logout Nadia, login Raka, buat `P06-B-001` | Raka hanya melihat `P06-B-001` (`ID 3`) dan tidak melihat `P06-A-001` milik Nadia; panggilan langsung ke ID akun lain ditolak dengan `AccessDenied` pada `RepositoryTest` | **Lulus** | `screenshots/18_beranda_raka_gelap.png`, `screenshots/19_laporan_raka_isolasi.png`, `screenshots/25_hasil_unit_test.png` |
| **M13** | Role petugas: login Petugas Demo & uji larangan tulis isi | Tab *Semua laporan* menampilkan `P06-B-001` (Raka) dan `P06-A-001` (Nadia) tanpa tombol Tambah/Ubah/Hapus; upaya `save`/`forEdit(0)`/`delete` ditolak `AccessDenied` oleh `RepositoryTest` | **Lulus** | `screenshots/20_petugas_semua_laporan.png`, `screenshots/25_hasil_unit_test.png` |
| **M14** | Kenaikan status oleh Petugas pada `P06-A-001` | Status naik satu arah `BARU → DIPROSES → SELESAI`; tombol naik status hilang saat `SELESAI`; upaya naik lagi ditolak oleh `RepositoryTest` | **Lulus** | `screenshots/21_petugas_status_diproses.png`, `screenshots/25_hasil_unit_test.png` |
| **M15** | Pemilik membaca laporan setelah diproses/selesai | Login Nadia & buka `P06-A-001`: rincian tetap terbaca dengan `Status: SELESAI` dan pesan *"Laporan yang sudah diproses tidak dapat diubah atau dihapus oleh warga."* tanpa tombol Ubah/Hapus; penolakan lapis Repository teruji di `RepositoryTest.processedReportCannotBeEditedByOwner` | **Lulus** | `screenshots/22_nadia_setelah_selesai_terkunci.png`, `screenshots/25_hasil_unit_test.png` |
| **M16** | Logout, tekan Back & buka ulang | Sesi ditutup, kembali ke `GuestGraph` (`welcome`); `nav_reports` tidak ada di hirarki UI (`NavigationUiTest.fourTabsAndLogout`); membuka aplikasi lagi tetap ke halaman depan | **Lulus** | `screenshots/26_hasil_connected_ui_test.png` |
| **M17** | Force stop & buka ulang (`am force-stop`) | Aplikasi meminta login ulang (sesi tidak dipulihkan); setelah login Nadia, `P06-A-001` (status `SELESAI`) dan preferensi tetap pulih dari disk | **Lulus** | `screenshots/22_nadia_setelah_selesai_terkunci.png` |
| **M18** | Tema gelap/terang & urutan ID | Switch Tema gelap segera mengubah skema warna Material 3 + ikon status bar dan tersimpan di `wargahub_p06_preferences.xml`; urutan ID terbaru/terlama mengikuti preferensi | **Lulus** | `screenshots/13_tab_akun_terang.png`, `screenshots/17_tab_akun_tema_gelap.png`, `screenshots/18_beranda_raka_gelap.png` |
| **M19** | Izin notifikasi ditunda/ditolak pada API 33+ (API 37) | Dialog penjelasan kontekstual muncul sebelum izin sistem; memilih *Nanti* menutup dialog tanpa memaksa dan seluruh fitur laporan tetap berfungsi | **Lulus** | `screenshots/14_izin_notifikasi_kontekstual.png` |
| **M20** | Izin notifikasi diizinkan pada API 33+ (API 37) + Uji notifikasi | Dialog runtime `POST_NOTIFICATIONS` tampil setelah *Lanjutkan*; setelah diizinkan, menekan *Uji notifikasi* memunculkan notifikasi umum WargaHub tanpa judul/lokasi/pemilik laporan | **Lulus** | `screenshots/15_izin_notifikasi_sistem.png`, `screenshots/16_notifikasi_aman.png` |
| **M21** | Pencabutan izin notifikasi (`pm revoke POST_NOTIFICATIONS`) | Status pada layar Akun otomatis diperbarui menjadi *"Notifikasi sistem belum aktif. Fitur utama tetap tersedia."* tanpa crash; fitur laporan tetap berjalan normal | **Lulus** | `screenshots/24_izin_dicabut_offline_aman.png` |
| **M22** | Perangkat API 26–32 (jalur tanpa dialog `POST_NOTIFICATIONS`) | Tidak dijalankan karena host hanya memiliki system image Android 17 (API 37). **Rencana uji**: pasang AVD API 30/32 di SDK Manager, jalankan APK yang sama, aktifkan notifikasi di Akun, dan verifikasi tidak ada permintaan runtime `POST_NOTIFICATIONS` namun tetap mengikuti status blokir channel/global | **Belum Diuji** | — (batas perangkat uji dicatat jujur) |
| **M23** | Rotasi & keyboard pada Form (`P06-ROT Uji rotasi layar`) | Draf judul tetap bertahan saat rotasi ke Landscape; layout terpusat (`widthIn(max = 720.dp)`), dapat digulir, dan field tetap terjangkau | **Lulus** | `screenshots/23_form_landscape_rotasi.png` |
| **M24** | Ketukan berulang saat `busy` | Flag `busy` ditetapkan sinkron sebelum coroutine di `AppViewModel`, `FormViewModel`, dan `DetailViewModel`; tombol dinonaktifkan dan `BackHandler(enabled = busy)` aktif sehingga tidak terjadi operasi/record ganda | **Lulus** | Diverifikasi melalui inspeksi kode, `NavigationUiTest`, dan uji manual simpan/status |
| **M25** | Akses ID tidak sah (`-99` atau ID akun lain) | `RepositoryTest.logoutClosesRepositoryAndMissingIdIsSafe` dan `anotherCitizenCannotReadEditOrDelete` memastikan `AccessDenied` dilempar tanpa crash atau membuat record baru | **Lulus** | `screenshots/25_hasil_unit_test.png` |
| **M26** | Pemeriksaan Privasi (Manifest, Logcat, SharedPreferences, Notifikasi) | Manifest hanya meminta `POST_NOTIFICATIONS` (tanpa `INTERNET`/kamera/lokasi), `allowBackup="false"`, `SharedPreferences` hanya berisi `dark`, `newest`, `notifications`, Logcat `WargaHubP06` hanya mencatat kode peristiwa (`AUTH_REJECTED`, `SAVE_OK`, `ACTION_OK`), notifikasi tidak memuat isi laporan | **Lulus** | `docs/logcat_wargahub_p06.txt`, `screenshots/16_notifikasi_aman.png` |
| **M27** | Mode pesawat / tanpa internet | Setelah mengaktifkan airplane mode (`cmd connectivity airplane-mode enable`), login demo, navigasi empat tab, pembacaan laporan, dan pengelolaan pengaturan tetap berjalan lokal | **Lulus** | `screenshots/24_izin_dicabut_offline_aman.png` |
| **M28** | Aksesibilitas (TalkBack, font besar, dua tema) | Dua tema (terang & gelap), kontras pasangan `on*`, `contentDescription` pada switch/ikon aksi, `LiveRegionMode.Polite` pada `ErrorText`, dan area sentuh ≥ 52 dp telah diverifikasi secara visual dan semantik Compose. Namun pembacaan interaktif dengan **TalkBack aktif** dan uji skala font **200%** di perangkat nyata belum dijalankan penuh. **Rencana uji**: aktifkan TalkBack & Font Size terbesar pada perangkat uji, lalu telusuri fokus dari Welcome hingga Detail/Akun | **Belum Diuji (Parsial)** | `screenshots/13_tab_akun_terang.png`, `screenshots/17_tab_akun_tema_gelap.png` |

---

## 4. Checklist Keputusan MVP (Bagian 8.2)

- [x] Build debug berhasil dari kode final, skema Room 3 dihasilkan (`app/schemas/.../1.json`), dan APK dapat dipasang pada emulator.
- [x] Seluruh alur halaman (Depan, Login, 4 tab, Form, Rincian) bekerja pada perangkat uji tanpa tombol placeholder.
- [x] `M01–M21` dan `M23–M27` lulus penuh; `M22` (API 26–32) dan `M28` (uji interaktif TalkBack & font 200%) ditandai jujur **Belum Diuji** beserta rencana ujinya.
- [x] Unit/Repository/Compose host test (15/15) dan instrumentation test di emulator (`NavigationUiTest` 4/4) lulus 100%.
- [x] Hak akses negatif ditolak di lapis Repository; logout, pencabutan izin, keadaan kosong, dan validasi gagal ditangani.
- [x] Persistensi dibuktikan dengan record buatan pengguna (`P06-A-001`, `P06-B-001`) setelah `am force-stop`.
- [ ] Uji pengguna lain tanpa arahan (*usability testing* oleh rekan mahasiswa): **Belum Diuji** — direncanakan dilakukan langsung bersama rekan praktikum sebelum demo kelas untuk melengkapi catatan temuan–perbaikan usability.

**Keputusan**: **Kandidat MVP** (seluruh fungsi inti, keamanan otorisasi, izin API 33+, persistensi, dan 19/19 test otomatis lulus pada Android 17 / API 37; kompatibilitas API 26–32, TalkBack penuh, dan uji pengguna lain dicatat terbuka secara transparan sebagai batas yang belum diverifikasi).
