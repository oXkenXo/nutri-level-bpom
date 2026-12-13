# Nutri-Level BPOM dari Foto Label Minuman Kemasan

Sistem penentu **Nutri-Level (A–D) PerBPOM 10/2026** dari foto label minuman kemasan. Sistem ini memisahkan tiga pekerjaan: **memotong wilayah** label (YOLO), **membaca angka** gizi (*vision-language model*), dan **menghitung level** (mesin aturan berbasis regulasi).

**Disusun oleh:** Keanu Fibie Dimasyqi — Desember 2026

---

## Alur Sistem

```text
Foto label ─▶ YOLO (potong tabel gizi + komposisi) ─▶ VLM membaca takaran, gula, natrium, lemak, pemanis
           ─▶ Mesin aturan PerBPOM 10/2026 (hitung per 100 ml siap konsumsi) ─▶ Nutri-Level A/B/C/D
```

| Komponen | Implementasi |
|---|---|
| Deteksi wilayah | YOLO, dilatih sendiri untuk memotong tabel informasi nilai gizi dan daftar komposisi |
| Pembaca angka | Gemini 3.5 Flash-Lite (utama) dan Qwen2.5-VL-3B (VLM lokal, pembanding) |
| Penentu level | Mesin aturan: nilai per 100 ml produk siap konsumsi, gula dikurangi laktosa, aturan pemanis, level akhir = level terburuk |
| Penandaan ragu | Produk dengan hasil meragukan ditandai untuk dicek manual |
| Lingkungan | Python, Kaggle |

VLM (*vision-language model*) adalah model AI yang bisa membaca gambar sekaligus teks.

## Data

**69 produk** minuman kemasan difoto sendiri (data primer, sisi depan dan belakang). Subset utama pengujian berisi 67 produk.

## Hasil Utama (subset utama, N = 67)

| Konfigurasi | Akurasi level |
|---|---|
| **Gemini + potongan YOLO + mesin aturan (usulan)** | **89,6%** (IK 95%: 80,0–94,8%), rata-rata 7,9 detik/produk |
| Gemini, foto utuh + mesin aturan | 86,6% |
| Baseline mayoritas (selalu menebak C) | 62,7% |
| Qwen2.5-VL-3B + potongan YOLO + mesin aturan | 52,2% |
| Gemini menilai level sendiri (aturan diberikan di prompt) | 50,7% |
| Qwen2.5-VL-3B, foto utuh + mesin aturan | 26,9% |
| OCR klasik (PaddleOCR) + potongan YOLO + mesin aturan | 13,4% |

## Temuan

1. Memisahkan **membaca** dan **menghitung** jauh lebih akurat (89,6%) daripada meminta model menentukan level sendiri (50,7%), walaupun aturan BPOM lengkap sudah diberikan di prompt.
2. Potongan YOLO meningkatkan akurasi VLM lokal secara signifikan (26,9% → 52,2%), tetapi tidak signifikan pada Gemini (86,6% → 89,6%).
3. Aturan khusus regulasi wajib diterapkan: tanpa aturan penyajian, semua sirup konsentrat salah dinilai; tanpa pengurangan laktosa, akurasi turun menjadi 82,1%.
4. Dengan penandaan hasil meragukan, 71,6% produk dapat diputuskan otomatis dengan akurasi 93,8%.

## Keterbatasan

Jumlah data masih kecil sehingga rentang kepercayaannya lebar, dan data didominasi produk level B dan C.

## Isi Repo

| Path | Isi |
|---|---|
| `notebooks/nutrilevel_v9_colab.ipynb` | Notebook utama (Google Colab): YOLO 5-fold, OCR, Qwen, Gemini, mesin aturan, evaluasi, uji statistik |
| `notebooks/nutrilevel_v9_qwen_colab.ipynb` | Run ulang Qwen2.5-VL-3B dengan bfloat16 (run pertama memakai 4-bit dan gagal membaca angka); memakai hasil Gemini, OCR, dan bobot YOLO dari run utama |
| `hasil/` | Ringkasan hasil dari run utama: akurasi per konfigurasi, interval kepercayaan Wilson, uji McNemar, penandaan ragu, biaya dan waktu |

Catatan: angka Qwen di file `hasil/` berasal dari run pertama (4-bit). Angka Qwen final di README ini (52,2% dan 26,9%) berasal dari run ulang bfloat16 di `nutrilevel_v9_qwen_colab.ipynb`.

## Cara Menjalankan

1. Buka notebook di Google Colab, pilih Runtime → T4 GPU.
2. Simpan dataset (`nutrilevel_v3.zip`) di `MyDrive/nutrilevel/`. Dataset berisi foto produk dan belum diunggah ke repo ini.
3. Tambahkan secret `GEMINI_API_KEY` di menu Secrets Colab (opsional; tanpa key, eksperimen Gemini dilewati).
4. Jalankan semua sel (Run All).
