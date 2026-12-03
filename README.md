# 🏎️ F1 SMAPA – Mathematics Racing Challenge

> *"Think Fast, Calculate Smart, Race to Victory!"*

Game pembelajaran matematika berbasis web (HTML5 Canvas) dengan mekanisme balapan mobil real-time. Dibuat untuk **SMA Negeri 4 Purwokerto (SMAPA)**.

## 📚 Identitas Pembelajaran

| | |
|---|---|
| Mata pelajaran | Matematika Tingkat Lanjut |
| Kelas / Fase | XII / F |
| Materi | Aplikasi Turunan Fungsi Aljabar |
| Alokasi waktu | ± 15 menit |
| Mode | Individu (single player) |

### Tujuan Pembelajaran
1. Menentukan gradien garis singgung kurva menggunakan turunan pertama.
2. Menentukan interval fungsi naik dan turun.
3. Menentukan titik stasioner.
4. Menentukan nilai maksimum dan minimum fungsi.
5. Menerapkan turunan untuk menyelesaikan masalah optimasi.
6. Menginterpretasikan hasil perhitungan dalam konteks permainan.

## 🎮 Cara Bermain

| Kontrol | Fungsi |
|---|---|
| ↑ | Gas |
| ↓ | Rem / mundur |
| ← → | Belok kiri / kanan |
| Spasi | Turbo |
| P | Pause / lanjut |

Di HP dan tablet, gunakan tombol virtual di layar.

1. Masukkan nama pembalap, pilih mobil dan sirkuit, lalu tekan **START**.
2. Tetap di aspal. Keluar lintasan memperlambat mobil dan mengurangi poin.
3. Lewati 3 checkpoint di setiap level. Checkpoint kuning (**?**) adalah misi matematika.
4. Jawaban benar memberi turbo. Jawaban salah memberi petunjuk bertahap (3 kesempatan).
5. Selesaikan 3 level berurutan untuk melihat halaman finish dan gelar pembalap.

## 🧮 Misi Matematika

| Level | Misi | Kompetensi |
|---|---|---|
| 1 – SMAPA Speed Circuit | Slope Master: f(x) = x² + 2x, gradien di x = 3 | Gradien garis singgung |
| 2 – Mathematics Challenge Circuit | Uphill or Downhill: f(x) = x³ − 6x² + 9x + 2 | Interval fungsi naik/turun |
| 3 – Grand Final SMAPA Circuit | Optimum Champion: A(x) = x(20 − x), 0 < x < 20 | Nilai maksimum/minimum |

## 🏆 Sistem Skor

| Aktivitas | Poin |
|---|---:|
| Setiap misi matematika benar | +100 |
| Menyelesaikan level | +100 |
| Finish level tanpa keluar lintasan | +50 |
| Menyelesaikan semua level | +100 |
| Jawaban salah | −10 |
| Keluar lintasan | −5 |
| Checkpoint terlewat | −15 |

**Gelar** (berdasarkan persentase penguasaan materi): 90–100% Mathematics Racing Champion · 80–89% Master Driver · 70–79% Pro Racer · 60–69% Rookie Racer · di bawah 60% Keep Practicing.

Leaderboard disimpan lokal di browser (`localStorage`).

## 🚀 Menjalankan

**Lokal:** buka `index.html` langsung di Chrome, Edge, atau Firefox. Tidak perlu instalasi atau server.

**Deploy ke GitHub Pages:**
1. Buat repository baru di GitHub.
2. Unggah `index.html` dan `README.md` ke branch `main`.
3. Buka **Settings → Pages**.
4. Pada *Source*, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
5. Tunggu 1–2 menit. Game tersedia di `https://<username>.github.io/<nama-repo>/`.

## 🛠️ Teknologi

HTML5, CSS3, dan JavaScript murni dalam satu file. Rendering memakai Canvas, suara memakai Web Audio API, tanpa library eksternal.

## 📄 Catatan

- Semua aset grafis dibuat sendiri; tidak memakai logo atau aset berhak cipta Formula 1.
- Soal taman memakai model A(x) = x(20 − x) dengan pagar 40 m mengelilingi seluruh keliling taman.

---
Dibuat untuk pembelajaran matematika di **SMAPA – SMA Negeri 4 Purwokerto**.
