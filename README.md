# Knight Expedition ⚔️🛡️

An epic 2D Action-Platformer game built with **Unity 6**. Take control of the Noble Knight, survive relentless hordes, and face your darkest reflection in an ultimate showdown!

---

## 📸 Tangkapan Layar (Screenshots)

Berikut adalah beberapa tampilan cuplikan keseruan petualangan di **Knight Expedition**:

| ![Main Menu](screenshots/main-menu.png) | ![Gameplay-Survival](screenshots/gameplay-1.png) | ![Boss Fight](screenshots/gameplay-2.png) |
| :---: | :---: | :---: |
| **Main Menu* | **Gameplay-Survival** | **Boss Fight** |

---

## 🌟 Fitur Utama Game

### 1. Sistem Progresi Multi-Level yang Cerdas
Game ini menggunakan arsitektur `LevelManager` tunggal berbasis *enum* yang modular untuk mengelola 3 tantangan berbeda di setiap *scene*:
* **Level 1 (Extermination Mode):** Menguji ketangkasan bertarung pemain dengan target membasmi **21 prajurit Skeleton**.
* **Level 2 (Survival Mode):** Pemain harus bertahan hidup dari gempuran musuh yang muncul tanpa henti selama **3 menit penuh (180 detik)**.
* **Level 3 (Boss Showdown):** Pertarungan pamungkas satu lawan satu melawan **Shadow Knight**—klon bayangan merah gelap dari karakter utama.

### 2. Mekanik Pertarungan Dinamis & Imersif
* **Variasi Kombo Serangan:** Mendukung berbagai tipe eksekusi serangan, mulai dari serangan biasa, serangan berat, serangan sambil berlari, hingga serangan udara.
* **Directional Blocking System:** Sistem menangkis cerdas menggunakan perisai. Serangan musuh hanya bisa ditangkis jika Ksatria menghadap ke arah datangnya serangan, dilengkapi dengan efek suara pelindung baju besi (*Armor SFX*).
* **Hit-Stun & Knockback Physics:** Setiap tebasan pedang memberikan dampak fisik nyata. Musuh dan Boss akan sedikit terpental ke belakang (*knockback*) dan mengalami interupsi gerakan (*hit-stun*) saat menerima *damage*.

### 3. Antarmuka (UI) & Estetika ala Game Souls-Like
* **Souls-Like Boss Health Bar:** Tampilan bar darah Boss memanjang, tebal, dan dramatis di bagian bawah tengah layar lengkap dengan nama legendarisnya.
* **Efek Visual Hit & Damage:** Karakter dan Boss akan berkedip merah (*damage flash*) serta memicu animasi meringis kesakitan (`doHurt`) yang sinkron saat terkena hit.
* **Dynamic Victory Panel:** Setelah menyelesaikan Level 3 (mengalahkan boss), alih-alih maju ke level berikutnya, panel kemenangan akan menampilkan tombol interaktif **"Back to Home"** untuk kembali ke Menu Utama.

### 4. Optimalisasi Game Feel & Kontrol Modern
* **Dukungan Penuh Gamepad/Controller:** Navigasi menu UI dan pergerakan karakter sepenuhnya mendukung stik (D-Pad/Analog Xbox).
* **Sistem Getar (Vibration Rumble):** Memanfaatkan `VibrationManager` untuk memberikan getaran controller yang bervariasi—getaran sedang saat menangkis/terluka, dan getaran maksimal saat Ksatria gugur.
* **Smooth Cloud Transitions:** Perpindahan antar level dikelola secara elegan menggunakan animasi transisi awan yang mulus lewat skrip `MenuManager`.

---

## 🛠️ Spesifikasi & Teknologi

* **Game Engine:** Unity 6 (6000.4.1f1)
* **Bahasa Pemrograman:** C# (.NET / Scripting Backend)
* **Grafis & Aset:** 2D Pixel Art (Fantasy Battlegrounds Pack)
* **Sistem Input:** Unity Input System (Gamepad & Keyboard Support)
* **Teks UI:** TextMesh Pro (TMP)

---

## 🎮 Cara Memainkan

1.  **Ekspedisi Dimulai:** Ksatria akan memulai petualangan di *Battleground_1*. Habisi 21 Skeleton untuk membuka gerbang level selanjutnya.
2.  **Gempuran Waktu:** Di *Battleground_2*, teruslah bergerak, menghindar, atau menangkis untuk bertahan hidup selama 3 menit.
3.  **Hadapi Bayanganmu:** Di *Battleground_3*, dekati takhta untuk membangunkan **Shadow Knight**. Hati-hati, ia sangat agresif, berlari cepat, dan memiliki kombo serangan berkecepatan tinggi! Gunakan teknik menangkis dan manfaatkan jeda serangannya untuk menang.