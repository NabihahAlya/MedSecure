# MedSecure-XR

Aplikasi untuk melindungi foto rontgen dada saat dikirim antar rumah sakit. Data pasien dikunci, dan kalau fotonya diubah orang, aplikasi akan memberi tahu.

![Simulasi serangan: foto rontgen yang dipotong langsung terdeteksi sebagai TAMPERED](assets/simulasi-serangan.png)

Project ini adalah demo tugas mata kuliah kriptografi dan keamanan data.

## Cara kerjanya

1. **Pengirim** memilih foto rontgen dan mengisi data pasien.
2. Data pasien dienkripsi, lalu disembunyikan di bagian hitam foto (RONI). Area yang dipakai dokter untuk diagnosis tidak diubah.
3. Foto diberi tanda tangan digital dokter, lalu seluruhnya dienkripsi.
4. **Penerima** membuka foto. Aplikasi memeriksa apakah foto masih asli dan benar dari dokter tersebut.

| Kebutuhan | Metode |
|---|---|
| Merahasiakan data pasien (EPR) | AES-256-GCM |
| Merahasiakan foto | AES-256-SIV |
| Menemukan bagian yang diubah | HMAC-SHA256 per blok |
| Membuktikan pengirimnya | Tanda tangan Ed25519 |
| Menyisipkan data ke foto | Watermarking *fragile* di RONI |

## Menjalankan

```bash
git clone https://github.com/NabihahAlya/MedSecure.git
cd MedSecure
pip install -r requirements.txt
streamlit run app.py
```

Buka `http://localhost:8501`, lalu coba urutan ini: **Sender → Protect & encrypt → Receiver → Attack Simulation**. Foto contoh sudah tersedia.

Eksperimen lengkapnya (10 ukuran payload, keamanan, serangan, kapasitas) ada di `MedSecure_XR_Colab.ipynb`. Buka di Google Colab, lalu pilih **Runtime → Run all**.

## Isi repo

| Berkas | Fungsi |
|---|---|
| `app.py` | Aplikasi Streamlit |
| `core.py` | Library inti, dipakai aplikasi dan notebook |
| `MedSecure_XR_Colab.ipynb` | Notebook eksperimen |
| `sample_xray.jpg` | Foto contoh dari dataset Kaggle Chest X-Ray Images (Pneumonia) |
| `tools/build_notebook.py` | Membangun ulang notebook dari `core.py` |
| `tools/stub_test.py` | Uji otomatis alur aplikasi tanpa membuka browser |

## Batasan

- Watermark sengaja dibuat mudah rusak, jadi kompresi JPEG pun dianggap manipulasi. Simpan foto sebagai PNG.
- Foto harus punya area latar hitam.
- Kunci dibuat baru di setiap sesi. File `*keys*.json` berisi kunci privat, jangan di-commit.
- Cara membagikan kunci antar rumah sakit di luar cakupan demo ini.
