# Kalkulator Titik Didih Larutan

Kalkulator interaktif untuk menghitung kenaikan titik didih larutan (sifat koligatif). Berupa satu file HTML tanpa instalasi dan tanpa server. Antarmukanya berbahasa Indonesia.

## Fitur

- **Tiga mode hitung**
  - **Titik didih larutan**: hitung T<sub>b</sub> larutan dari konsentrasi.
  - **Cari massa zat**: hitung massa zat terlarut agar larutan mendidih pada suhu yang diinginkan.
  - **Cari Mr zat**: hitung massa molar relatif zat dari data percobaan.
- **12 pelarut siap pakai** dengan T<sub>b</sub> dan K<sub>b</sub> literatur.
- **26 zat terlarut siap pakai**, dikelompokkan menjadi non-elektrolit, elektrolit kuat, dan elektrolit lemah.
- **Isi manual**: titik didih pelarut, K<sub>b</sub>, M<sub>r</sub>, jumlah ion (n), derajat ionisasi (α), dan faktor van't Hoff (i) bisa diketik sendiri. Pilihan pelarut atau zat otomatis berpindah ke "manual" saat nilainya diubah.
- **Tiga cara memasukkan konsentrasi**: massa zat dan massa pelarut (mg, g, kg), molalitas langsung, atau persen massa (% b/b).
- **Hasil lengkap**: angka utama, termometer, rincian, langkah pengerjaan, dan grafik titik didih terhadap molalitas.
- **Satuan suhu**: °C, K, atau °F.
- **Tambahan**: contoh cepat, riwayat hasil, tombol salin langkah, dan peringatan otomatis untuk larutan pekat.
- **Tampilan**: otomatis mengikuti mode terang atau gelap perangkat, dan nyaman dipakai di ponsel.

## Cara memakai

1. Simpan `titik-didih.html`.
2. Buka file itu dengan browser modern (Chrome, Firefox, Edge, Safari).
3. Pilih jenis perhitungan pada tab di bagian atas.
4. Pilih pelarut dan zat terlarut, atau ketik nilainya sendiri.
5. Isi data larutan. Hasil langsung muncul di panel kanan (di ponsel, di bagian bawah halaman).

Font dimuat dari Google Fonts. Tanpa internet, kalkulator tetap berfungsi dan hanya tampil dengan font bawaan sistem.

## Rumus yang dipakai

| Besaran | Rumus |
| --- | --- |
| Molalitas dari massa | `m = (g / Mr) × (1000 / p)` (g dan p dalam gram) |
| Molalitas dari persen massa | `m = w / (100 − w) × 1000 / Mr` |
| Faktor van't Hoff | `i = 1 + (n − 1) α` |
| Kenaikan titik didih | `ΔTb = Kb × m × i` |
| Titik didih larutan | `Tb = Tb° + ΔTb` |
| Molalitas dari ΔTb | `m = ΔTb / (Kb × i)` |
| Mol zat terlarut | `n = m × p / 1000` |
| Massa zat terlarut | `g = n × Mr` |
| Massa molar relatif | `Mr = g / n` |

Nilai `i` menurut sifat zat:

- **Non-elektrolit**: `i = 1`.
- **Elektrolit kuat**: `α = 1`, sehingga `i = n`.
- **Elektrolit lemah**: `i = 1 + (n − 1) α` dengan α dari Anda.
- **i manual**: nilai `i` diketik langsung.

Langkah pengerjaan selalu ditampilkan dalam °C. Hasil utama, termometer, dan grafik mengikuti satuan suhu yang dipilih.

## Data pelarut bawaan

| Pelarut | T<sub>b</sub> murni (°C) | K<sub>b</sub> (°C·kg/mol) |
| --- | --- | --- |
| Air | 100,00 | 0,512 |
| Etanol | 78,37 | 1,22 |
| Metanol | 64,7 | 0,83 |
| Aseton | 56,05 | 1,71 |
| Benzena | 80,1 | 2,53 |
| Toluena | 110,6 | 3,33 |
| Sikloheksana | 80,74 | 2,79 |
| Kloroform | 61,2 | 3,63 |
| Karbon tetraklorida | 76,72 | 5,03 |
| Asam asetat | 118,1 | 3,07 |
| Dietil eter | 34,55 | 2,02 |
| Karbon disulfida | 46,2 | 2,34 |

Nilai di atas adalah data literatur pada tekanan 1 atm. Sumber yang berbeda bisa memberi angka yang sedikit berbeda, jadi gunakan nilai dari soal atau tabel Anda bila ada.

## Catatan dan batasan

- Rumus berlaku untuk **zat terlarut yang tidak mudah menguap** dan **larutan encer**. Kalkulator memberi peringatan saat molalitas lebih dari 2 mol/kg.
- Derajat ionisasi elektrolit lemah bergantung pada konsentrasi. Nilai bawaan hanyalah perkiraan, jadi ganti dengan α dari soal bila ada.
- Elektrolit kuat sering tidak terionisasi penuh di pelarut selain air. Periksa nilai `i` pada kasus seperti itu.
- Riwayat hasil hanya disimpan di halaman yang sedang terbuka dan hilang saat halaman ditutup atau dimuat ulang.
- Isian angka menerima koma maupun titik sebagai pemisah desimal (`0,5` atau `0.5`).

## Struktur proyek

```
titik-didih.html   # seluruh aplikasi (HTML, CSS, dan JavaScript dalam satu file)
README.md          # dokumen ini
```

## Menambah pelarut atau zat sendiri

Buka `titik-didih.html`, cari array `SOLVENTS` dan `SOLUTES` di bagian `<script>`, lalu tambahkan entri baru dengan format yang sama:

- Pelarut: `{id:'kode',name:'Nama (rumus)',tb:100,kb:0.512}`
- Zat: `{id:'kode',name:'Nama (rumus)',mr:58.44,n:2,a:1,t:'kuat'}`

Nilai `t` adalah `'non'`, `'kuat'`, atau `'lemah'`. Pastikan `id` unik.
