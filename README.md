# GEN-AI — Belajar Fundamental Generative AI Submission

**Nama:** Galih Aji Pangestu  
**Kelas:** Belajar Fundamental Generative AI (BFGAI)

---

## 📌 Deskripsi Proyek

Repository ini berisi submission untuk kelas **Belajar Fundamental Generative AI** dari Dicoding. Proyek ini mengimplementasikan berbagai teknik Generative AI berbasis **Stable Diffusion 1.5** menggunakan library `diffusers` dari Hugging Face.

---

## 📂 Struktur File

| File | Deskripsi |
|------|-----------|
| `Pipeline_submission_BFGAI_Galih_Aji_Pangestu.ipynb` | Notebook pipeline utama: Text-to-Image, Image-to-Image, Inpainting, Outpainting |
| `Streamlit_submission_BFGAI_Galih_Aji_Pangestu.ipynb` | Notebook Streamlit app dengan deployment via Ngrok |
| `requirements.txt` | Daftar dependensi Python yang diperlukan |

---

## 🚀 Fitur yang Diimplementasikan

### Pipeline Notebook
- **Text-to-Image** — Generate gambar dari teks prompt
- **Hyperparameter Tuning** — Eksplorasi guidance scale & inference steps
- **Batch Inference** — Generate beberapa gambar sekaligus dari satu prompt
- **Scheduler Comparison** — Membandingkan berbagai scheduler (Euler A, DPM++, DDIM)
- **Image-to-Image (Refiner)** — Menyempurnakan gambar dengan pipeline Base + Refiner
- **Inpainting (Manual Mask)** — Mengedit bagian gambar secara selektif
- **Inpainting (Auto-mask)** — Masking otomatis menggunakan model segmentasi
- **Outpainting** — Memperluas kanvas gambar ke arah tertentu
- **Progressive Zoom-Out** — Outpainting multi-arah untuk efek zoom keluar

### Streamlit App Notebook
- **Basic Image Generation** — UI Streamlit untuk Text-to-Image
- **Memory Management** — Optimasi VRAM dengan `flush_memory()`
- **Inpainting UI** — Interface drawable canvas untuk inpainting
- **Ngrok Deployment** — Ekspor aplikasi ke public URL

---

## 🛠️ Cara Menjalankan

### Requirements
```bash
pip install -r requirements.txt
```

### Pipeline Notebook
Jalankan di Google Colab atau Jupyter dengan GPU (disarankan T4 ke atas).

### Streamlit App
1. Jalankan semua cell di `Streamlit_submission_BFGAI_Galih_Aji_Pangestu.ipynb`
2. Atur `NGROK_AUTHTOKEN` di environment variable atau Colab secrets
3. Akses URL publik yang digenerate oleh Ngrok

---

## 📦 Dependensi

- `torch` — PyTorch untuk komputasi GPU
- `diffusers` — Hugging Face Diffusers (Stable Diffusion)
- `transformers` — Model transformer dari Hugging Face
- `accelerate` — Akselerasi training & inference
- `safetensors` — Format model yang aman
- `Pillow` — Manipulasi gambar
- `numpy` — Komputasi numerik
- `matplotlib` — Visualisasi gambar
- `streamlit` — Web UI framework
- `streamlit-drawable-canvas` — Canvas interaktif untuk masking
- `pyngrok` — Ngrok Python wrapper untuk deployment

---

## 📝 Lisensi

Proyek ini dibuat untuk keperluan akademik sebagai bagian dari submission kelas Dicoding.
