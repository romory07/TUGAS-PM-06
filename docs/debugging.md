# Catatan Debugging, Eksperimen Terkendali & Temuan–Perbaikan — WargaHub P06

Dokumentasi ini mengikuti format Bagian 7.2 Modul Praktikum 06:
`langkah reproduksi → hasil yang diharapkan → hasil aktual → bukti aman → dugaan penyebab → pemeriksaan → perbaikan → hasil uji ulang`.

---

## Entri 1 — Eksperimen Reproduksi Bug Validasi Terkendali (Bagian 6.L Langkah 4)

- **Jenis masalah**: Assertion gagal pada unit test (simulasi bug logika validasi).
- **Langkah reproduksi**:
  1. Buka `app/src/main/java/id/antasari/p06/wargahub/domain/Models.kt`.
  2. Ubah sementara syarat batas panjang judul pada `Validation.errors()` dari `d.title.trim().length !in 5..100` menjadi `d.title.trim().length !in 4..100`.
  3. Jalankan perintah:
     ```powershell
     .\gradlew.bat testDebugUnitTest --tests "id.antasari.p06.wargahub.PolicyAndValidationTest.validationBoundaries" --rerun-tasks
     ```
- **Hasil yang diharapkan**: Judul 4 karakter (`"1234"`) harus ditolak dan menghasilkan key `"title"` pada map error.
- **Hasil aktual**: Test gagal dengan `AssertionError`:
  ```text
  PolicyAndValidationTest > validationBoundaries FAILED
      java.lang.AssertionError at PolicyAndValidationTest.kt:44
  1 test completed, 1 failed
  ```
- **Bukti aman**: Baris ke-44 pada `PolicyAndValidationTest.kt`:
  `assertTrue(Validation.errors(valid.copy(title = "1234")).containsKey("title"))` mengembalikan `false`.
- **Dugaan penyebab**: Batas bawah rentang panjang judul di `Validation.errors()` terlalu rendah (`4` alih-alih `5`), sehingga judul 4 karakter dianggap valid.
- **Pemeriksaan**: Memeriksa `Models.kt` baris 19 dan membandingkan dengan spesifikasi validasi modul (judul 5–100 karakter).
- **Perbaikan**: Memulihkan batas panjang judul di `Models.kt` kembali ke `5..100`.
- **Hasil uji ulang**: Menjalankan `.\gradlew.bat testDebugUnitTest` — seluruh **15/15** unit test (termasuk `PolicyAndValidationTest.validationBoundaries`) kembali **LULUS** (`screenshots/25_hasil_unit_test.png`).

---

## Entri 2 — Temuan & Perbaikan Teknis: Kegagalan `connectedDebugAndroidTest` pada Android 17 (API 37)

- **Jenis masalah**: Runtime exception pada instrumentation test di perangkat Android API 37.
- **Langkah reproduksi**:
  1. Menyalakan emulator `Medium_Phone_API_37.0` (Android 17 / API 37).
  2. Menjalankan `.\gradlew.bat connectedDebugAndroidTest` dengan konfigurasi dependensi awal tanpa `espresso-core` eksplisit.
- **Hasil yang diharapkan**: Seluruh 4 skenario pada `NavigationUiTest` berjalan dan lulus di emulator.
- **Hasil aktual**: Keempat test langsung gagal sebelum interaksi UI dimulai dengan exception:
  ```text
  id.antasari.p06.wargahub.NavigationUiTest > badLoginStaysOutsideProtectedPages[Medium_Phone_API_37.0(AVD) - 17] FAILED
      java.lang.RuntimeException: java.util.concurrent.ExecutionException:
      java.lang.RuntimeException: java.lang.NoSuchMethodException: android.hardware.input.InputManager.getInstance []
      at androidx.test.espresso.Espresso.onIdle(Espresso.java:18)
  ```
- **Bukti aman**: Output `.\gradlew.bat :app:dependencies --configuration debugAndroidTestRuntimeClasspath` memperlihatkan bahwa `androidx.compose.ui:ui-test-android:1.9.4` (dari Compose BOM `2025.10.01`) menarik `androidx.test.espresso:espresso-core:3.5.0` secara transitif.
- **Dugaan penyebab**: `espresso-core:3.5.0` memanggil metode hidden API `InputManager.getInstance()` via refleksi yang sudah dihapus pada Android 16/17 (API 36/37).
- **Pemeriksaan**: Memastikan bahwa menambahkan `espresso-core:3.7.0` hanya pada scope `androidTestImplementation` tidak mengubah satu pun versi acuan produksi modul (AGP 8.13.1, Kotlin 2.2.21, Compose BOM 2025.10.01, Room 3.0.3, compileSdk/targetSdk 36).
- **Perbaikan**: Menambahkan baris berikut pada `app/build.gradle.kts`:
  ```kotlin
  androidTestImplementation("androidx.test.espresso:espresso-core:3.7.0")
  ```
- **Hasil uji ulang**: Menjalankan `.\gradlew.bat connectedDebugAndroidTest` pada `Medium_Phone_API_37.0` — seluruh **4/4** test (`badLoginStaysOutsideProtectedPages`, `fourTabsAndLogout`, `createEditDeleteThroughUi`, `emptyFormShowsValidation`) **LULUS 100%** dalam 45,6 detik (`screenshots/26_hasil_connected_ui_test.png`).

---

## Entri 3 — Temuan & Perbaikan Lint: Pembersihan Resource Template Tidak Terpakai

- **Jenis masalah**: Warning static analysis (`UnusedResources`) pada `.\gradlew.bat lintDebug`.
- **Langkah reproduksi**: Menjalankan `.\gradlew.bat lintDebug` setelah bermigrasi dari template proyek awal ke arsitektur Compose WargaHub P06.
- **Hasil yang diharapkan**: Tidak ada error Lint dan tidak ada resource sisa template yang tidak terpakai.
- **Hasil aktual**: Lint melaporkan 0 Error, namun terdapat 4 peringatan `UnusedResources`:
  - `R.mipmap.ic_launcher`
  - `R.mipmap.ic_launcher_round`
  - `R.drawable.ic_launcher_background`
  - `R.drawable.ic_launcher_foreground`
- **Dugaan penyebab**: `AndroidManifest.xml` WargaHub P06 sudah menggunakan vector drawable `@drawable/ic_wargahub` untuk `android:icon` dan `android:roundIcon`, sehingga seluruh file `mipmap-*` dan `drawable/ic_launcher_*` bawaan template tidak lagi direferensikan.
- **Perbaikan**: Menghapus direktori `app/src/main/res/mipmap-*` serta `ic_launcher_background.xml` dan `ic_launcher_foreground.xml` (tanpa menambah `@Suppress` global). Warning terkait versi acuan (`OldTargetApi`, `AndroidGradlePluginVersion`, `GradleDependency`, `NewerVersionAvailable`) dipertahankan sesuai ketetapan konfigurasi tetap Bagian 3.1, sedangkan `UseKtx` pada `Preferences.kt` dipertahankan karena nilai boolean kembalian `.commit()` wajib diperiksa oleh `check(...)`.
- **Hasil uji ulang**: Menjalankan `.\gradlew.bat lintDebug` kembali — **0 Error** dan **0 `UnusedResources`** (`screenshots/27_hasil_lint.png`).

---

## Verifikasi Logcat & Penyimpanan Privasi (Bagian 6.L & M26)

1. **Logcat Tag `WargaHubP06`** (tersimpan utuh di `docs/logcat_wargahub_p06.txt`):
   ```text
   12-16 17:09:52.663  8349  8349 D WargaHubP06: AUTH_REJECTED
   12-16 17:11:16.555  8654  8654 D WargaHubP06: SAVE_OK
   12-16 17:11:46.963  8654  8654 D WargaHubP06: SAVE_OK
   12-16 17:12:26.604  8654  8654 D WargaHubP06: SAVE_OK
   12-16 17:12:56.246  8654  8654 D WargaHubP06: ACTION_OK
   12-16 17:15:01.774  8654  8654 D WargaHubP06: SAVE_OK
   12-16 17:16:09.240  8654  8654 D WargaHubP06: ACTION_OK
   12-16 17:16:15.277  8654  8654 D WargaHubP06: ACTION_OK
   ```
   Tidak ada email, kata sandi, judul, lokasi, maupun deskripsi laporan yang tercatat pada Logcat.

2. **Inspeksi `SharedPreferences` (`shared_prefs/wargahub_p06_preferences.xml`)**:
   ```xml
   <map>
       <boolean name="dark" value="false" />
       <boolean name="newest" value="true" />
       <boolean name="notifications" value="true" />
   </map>
   ```
   Hanya menyimpan preferensi tampilan/notifikasi; tidak ada token, kata sandi, sesi, ataupun role.

3. **Catatan Breakpoint Interaktif (Android Studio Debugger)**:
   Sesi debugging breakpoint interaktif pada `ReportRepository.save()` (Bagian 6.L langkah 2–3) dan pengujian usability oleh rekan mahasiswa (Bagian 8.2) dapat dijalankan langsung di Android Studio saat demo/asistensi kelas dengan memasang breakpoint pada pemeriksaan `Policy.canCreate(u)` / `Policy.canEdit(u, r.ownerId, r.state())` tanpa menampilkan nilai kata sandi pada tangkapan layar.
