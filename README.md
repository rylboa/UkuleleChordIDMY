# 🎸 UkuleleChord ID-MY

Aplikasi database lagu populer YouTube dari Indonesia dan Malaysia,
lengkap dengan progresi chord ukulele, diagram chord, pola strumming,
dan fitur transpose.

Dibuat dengan HTML, CSS, dan JavaScript, lalu dibungkus menjadi APK
Android menggunakan Capacitor dan di-build otomatis lewat GitHub Actions.

## ✨ Fitur

- 🔍 Pencarian judul lagu dan penyanyi
- 🇮🇩🇲🇾 Filter negara: Indonesia / Malaysia
- 🎵 Filter genre: Pop, Indie, Dangdut Melayu, Slow Rock,
  Rock Kapak, dan Religi / Sholawat
- 👑 Kategori lagu: Sepanjang Masa dan Trending di YouTube
- 🎸 Progresi chord per bagian: Intro, Verse, Chorus
- 👆 Diagram chord ukulele (senar G-C-E-A, tuning standar GCEA)
- 🖐️ Pola strumming / genjrengan untuk setiap lagu
- 🔼🔽 Transpose nada +1 / -1, diagram chord ikut berubah
- 📱 Tampilan mobile friendly, bisa di-build menjadi APK

> Catatan: lagu koplo / berbahasa Jawa sengaja tidak dimasukkan
> ke dalam database aplikasi ini.

## 📂 Struktur Project

```text
ukulelechord/
├── .github/
│   └── workflows/
│       └── build-apk.yml    # Build APK otomatis
├── www/
│   ├── index.html           # Tampilan dan logika aplikasi
│   └── data.js              # Database lagu
├── capacitor.config.json
├── package.json
└── README.md
