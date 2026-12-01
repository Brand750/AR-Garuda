# AR Garuda

> **English:** An Android AR app that teaches about the Garuda Pancasila, Indonesia's national emblem. Scan one of four marker cards and a 3D Garuda model appears on top with a short info panel. Built with Unity, AR Foundation and ARCore image tracking.
>
> 🎥 [Demo video](https://www.youtube.com/watch?v=xAQp-3ftxq8)

Aplikasi AR interaktif untuk edukasi tentang Garuda Indonesia menggunakan Unity dan ARCore dengan teknologi image tracking.

## 📁 Struktur Project

```
AR-Garuda/
├── Assets/
│   ├── Scripts/          # Semua kode C# untuk AR functionality
│   ├── Prefabs/          # Marker list dan AR objects
│   ├── Scenes/           # Unity scenes
│   ├── Imported/         # Image Reference untuk track marker
│   ├── XR/               # AR/XR configurations
│   └── ...
```

## 🔍 Cara Membaca Kode

1. **Scripts Utama** - Buka folder `Assets/Scripts/`:
   - **Image Tracking**: Script untuk deteksi marker
   - **Info Screen Manager**: Script untuk tampilan interface
   - **Rotate Object**: Script untuk animasi rotasi model

2. **Marker Setup** - Cek folder `Assets/Prefabs/`:
   - Berisi konfigurasi marker 1, 2, 3, 4
   - Setup untuk image tracking database
   - Model Garuda hasil import dari Sketchfab
   - Tekstur dan material

## 🎯 Cara Kerja

1. Aplikasi menggunakan ARCore untuk image tracking
2. Scan kartu marker (1-4) dengan kamera
3. Model 3D Garuda akan muncul di atas marker
4. UI informatif muncul dengan edukasi singkat

## 📱 Platform

- Android (ARCore supported devices)
- Unity 2021.3+ 
- ARCore SDK


## Video Demonstrasi
https://www.youtube.com/watch?v=xAQp-3ftxq8

## Link Kartu Marker
https://www.canva.com/design/DAGoJ9slan0/wiYyYcf3ga0n8XZANCqLRA/view?utm_content=DAGoJ9slan0&utm_campaign=designshare&utm_medium=link2&utm_source=uniquelinks&utlId=h4fc50f0c2e 


## 🛠️ Setup

1. Clone repository
2. Buka dengan Unity
3. Import ARCore package jika belum ada
4. Build untuk Android platform


## 📜 Credits

3D models from Sketchfab, used under their Creative Commons licenses:

| Model | Author | License |
|---|---|---|
| [Garuda Pancasila](https://sketchfab.com/3d-models/garuda-pancasila-6c4b9bcc61664ea9b05373d88fe6fca8) | [adillayfajar](https://sketchfab.com/adillafajar99) | [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/) |
| [Stone Garuda - Free low-res version](https://sketchfab.com/3d-models/stone-garuda-free-low-res-version-55f8f483bf0643e4b461de4651c89ad4) | [Dystopia](https://sketchfab.com/Dystopia) | [CC BY-NC 4.0](http://creativecommons.org/licenses/by-nc/4.0/) |
| [AIRBUS A320 (Indonesian Presidential Livery)](https://sketchfab.com/3d-models/airbus-a320-indonesian-presidential-livery-548d038ab9774d079d8d4e7e560a69bd) | [drcrazzie](https://sketchfab.com/drcrazzie) | [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/) |
