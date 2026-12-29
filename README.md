# Android Alarm App (Bilingual: EN / ID)

A native Android alarm application built using Java and compiled directly on an Android device using Gradle via Termux.

Aplikasi alarm Android native yang dibangun menggunakan bahasa Java dan di-compile langsung di perangkat Android menggunakan Gradle melalui Termux.

---

## English Documentation

### Features
* **Custom Alarm Scheduling:** Set and manage daily alarms with specific time triggers.
* **Native Android Integration:** Utilizes standard Android system services (`AlarmManager` / notifications) for reliable background execution.
* **Termux & Gradle Build Workflow:** Configured to be compiled into an installable `.apk` directly from a mobile terminal environment without requiring a desktop IDE.

### Tech Stack
* **Language:** Java
* **Build System:** Gradle & Android SDK
* **Development Environment:** Termux (Android)

### Project Goals
* **Android Fundamentals Practice:** Understanding Android application lifecycle, background scheduling, and user interface components in Java.
* **Mobile-Only Development:** Demonstrating that native Android applications can be structured, built, and packaged using command-line tools on Android.

### Development Note (AI Assistance Disclosure)
* **AI-Assisted Code Generation:** Approximately 90% of the Java source code and XML layouts in this project were generated with the assistance of AI tools as part of an accelerated learning approach.
* **My Role:** Project architecture design, prompt engineering, debugging, Gradle build configuration, and compiling/testing the `.apk` directly on an Android environment via Termux.

### How to Build (Termux)
```bash
git clone https://github.com
cd android-alarm-app
./gradlew assembleDebug
```
*(The output APK will be generated in `app/build/outputs/apk/debug/app-debug.apk`).*

---

## Dokumentasi Bahasa Indonesia

### Fitur
* **Penjadwalan Alarm Kustom:** Mengatur dan mengelola alarm harian sesuai waktu yang ditentukan.
* **Integrasi Sistem Android Native:** Menggunakan layanan sistem Android standar (`AlarmManager` / notifikasi) agar alarm tetap berjalan andal.
* **Alur Build Termux & Gradle:** Dikonfigurasi agar dapat di-compile menjadi file `.apk` siap pasang langsung dari terminal HP tanpa memerlukan IDE desktop.

### Teknologi yang Digunakan
* **Bahasa Pemrograman:** Java
* **Sistem Build:** Gradle & Android SDK
* **Lingkungan Pengembangan:** Termux (Android)

### Tujuan Proyek
* **Sarana Praktik Fundamental Android:** Memahami siklus hidup (*lifecycle*) aplikasi Android, penjadwalan latar belakang, serta komponen antarmuka pengguna dalam bahasa Java.
* **Pengembangan Mandiri via Mobile:** Membuktikan bahwa aplikasi Android native dapat disusun, di-compile, dan dikemas menggunakan alat baris perintah (*command-line*) di Android.

### Catatan Pengembangan (Penggunaan Asisten AI)
* **Pembuatan Kode Berbantuan AI:** Sekitar 90% kode sumber Java dan tata letak XML dalam proyek ini dibuat dengan bantuan AI sebagai sarana percepatan belajar (*accelerated learning*).
* **Peran Saya:** Merancang struktur proyek, menyusun instruksi (*prompting*), melakukan *debugging*, mengonfigurasi *build* Gradle, serta melakukan *compile* dan pengujian `.apk` langsung di lingkungan Android melalui Termux.

### Cara Compile (Termux)
```bash
git clone https://github.com
cd android-alarm-app
./gradlew assembleDebug
```
*(File APK hasil build akan tersedia di `app/build/outputs/apk/debug/app-debug.apk`).*