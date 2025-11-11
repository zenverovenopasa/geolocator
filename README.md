# Praktikum Geolocator — Laporan

Nama: Zen Vero Peno Pasa

Kelas: TRPL 2B

NIM: 362458302071

---

## Ringkasan
Proyek Flutter ini adalah hasil praktikum untuk mempelajari paket `geolocator` dan `geocoding`. Aplikasi menampilkan koordinat (lat/lng), alamat hasil reverse-geocoding dari koordinat tersebut, dan menghitung jarak secara real-time dari posisi perangkat ke sebuah titik tetap (PNB).

Hasil screenshot tersedia di: `assets/screenshots/hasil.jpg`

---

## Tugas yang Dikerjakan

### Tugas 1 — Geocoding (Alamat dari Koordinat)
Tujuan: Tampilkan alamat (nama jalan, kota, provinsi, negara, dsb.) berdasarkan koordinat yang didapat.

Implementasi utama:
- Paket yang dipakai: `geocoding` (`placemarkFromCoordinates`).
- Tambahan di `lib/main.dart`:
	- Import: `import 'package:geocoding/geocoding.dart';`
	- State: `String? currentAddress;`
	- Fungsi: `Future<void> getAddressFromLatLng(Position position)` yang memanggil `placemarkFromCoordinates(position.latitude, position.longitude)` dan menyusun string alamat dari `Placemark`.
	- Pemanggilan fungsi:
		- Setelah mendapatkan lokasi sekali pada `_handleGetLocation()`.
		- Di listener pada `_handleStartTracking()` setiap kali update posisi diterima.
- UI: Menampilkan `currentAddress` di bawah Lat/Lng pada layar utama.

Catatan: Jika `placemarkFromCoordinates` gagal atau return kosong, UI menampilkan pesan error yang relevan.

### Tugas 2 — Jarak Real-time ke Titik Tetap
Tujuan: Menghitung jarak real-time (meter) dari posisi saat ini ke sebuah titik tetap (contoh: PNB) menggunakan `Geolocator.distanceBetween`.

Implementasi utama:
- State: `String? distanceToPNB;`
- Konstanta target PNB (dapat diubah sesuai kebutuhan):
	- `_pnbLat = -6.966667`
	- `_pnbLng = 107.633333`
- Di listener pada `_handleStartTracking()` setiap kali posisi baru diterima:
	- Hitung `double distMeters = Geolocator.distanceBetween(pos.lat, pos.lng, _pnbLat, _pnbLng);`
	- Simpan ke `distanceToPNB = "${distMeters.toStringAsFixed(1)} m";` via `setState`.
- UI: Tampilkan `Jarak ke PNB: <nilai>` di bawah alamat.

---

## Perubahan Berkas (ringkasan)
- `lib/main.dart`
	- Menambahkan import `geocoding`.
	- Menambahkan `currentAddress`, `distanceToPNB`, dan konstanta `_pnbLat`/`_pnbLng`.
	- Menambahkan `getAddressFromLatLng(...)` dan memanggilnya setelah mendapat lokasi serta di stream listener.
	- Menghitung jarak menggunakan `Geolocator.distanceBetween(...)` pada stream listener.
	- Menambahkan tampilan alamat dan jarak di UI.

- `pubspec.yaml`
	- Menambahkan dependency:
		- `geolocator: ^9.0.2`
		- `geocoding: ^2.0.5`
	- (Catatan: package name proyek diubah dari `geolocator` ke `geolocator_app` karena proyek tidak boleh mempunyai nama yang sama dengan dependency.)

- `android/app/src/main/AndroidManifest.xml`
- `android/app/src/debug/AndroidManifest.xml`
- `android/app/src/profile/AndroidManifest.xml`
	- Menambahkan permission:
		- `ACCESS_COARSE_LOCATION`
		- `ACCESS_FINE_LOCATION`
	- (Komentar juga disertakan untuk `ACCESS_BACKGROUND_LOCATION` jika dibutuhkan untuk pelacakan background.)

---

## Cara Menjalankan (PowerShell)

1. Di root proyek (`d:\\zero\\geolocator`):

```powershell
flutter pub get
flutter run
```

Pilih device/emulator yang tersedia. Jika menjalankan di emulator, Anda bisa memanipulasi lokasi emulator untuk melihat update alamat dan jarak.

---

## Izin dan Catatan Platform

Android:
- Saya telah menambahkan `ACCESS_COARSE_LOCATION` dan `ACCESS_FINE_LOCATION` ke `AndroidManifest.xml` (main/debug/profile).
- Jika Anda butuh pelacakan saat aplikasi berada di background, tambahkan `ACCESS_BACKGROUND_LOCATION` dan pastikan mengikuti kebijakan Play Store (akan memerlukan penanganan permission runtime dan justifikasi yang jelas).


- Jika menjalankan di iOS, tambahkan keys ke `ios/Runner/Info.plist`:
	- `NSLocationWhenInUseUsageDescription` — deskripsi penggunaan lokasi saat app aktif.
	- `NSLocationAlwaysAndWhenInUseUsageDescription` — hanya jika Anda perlu akses always/background.

---

## File Hasil (Screenshot)
![Hasil Praktikum](assets/screenshots/hasil.jpg)

