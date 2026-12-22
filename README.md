# Quiz Interaktif

Aplikasi kuis interaktif berbasis web untuk latihan soal sekolah (persiapan LKS). Pengguna bisa memilih mata pelajaran, mengatur jumlah soal, menjawab pilihan ganda, lalu melihat skor akhir.

## ✨ Fitur

- Pilihan mata pelajaran: **Pendidikan Pancasila, Bahasa Indonesia, Bahasa Inggris, Agama, dan Matematika**
- Soal matematika dengan dukungan render rumus menggunakan **KaTeX** dan gambar SVG
- Mode terang / gelap
- Kuis dapat dimainkan langsung di browser tanpa server

## 🧰 Teknologi

- HTML, CSS, JavaScript (vanilla)
- [KaTeX](https://katex.org/) via CDN untuk render ekspresi matematika
- Data soal disimpan sebagai JSON (`public/data/soal.json`, `soal_bergambar.json`)

## 🗂️ Struktur

```
Quiz/
├── index.html              # Tampilan & alur kuis
├── style.css               # Styling + tema gelap
├── script.js               # Logika kuis
├── public/
│   ├── data/soal.json      # Bank soal
│   └── assets/mtk/svg/     # Gambar soal matematika
├── tools/                  # Script build/penjelasan data soal
└── kumpulan_*soal*.md      # Sumber soal dalam bentuk markdown
```

## 🚀 Menjalankan

```bash
git clone https://github.com/rawidya/Quiz.git
cd Quiz
python3 -m http.server 8000
```

Buka `http://localhost:8000/` di browser.
