# YOLO26 Deteksi Gulma Kedelai

## English summary
YOLO26 soybean weed detection on the Soybean 2021 Almalybak dataset: 252 images (4000×2250), 33,299 boxes; tiling at 640 with 20% overlap → 8,578 tiles across 9 classes; YOLO26n/s (50 epochs, Adam lr 0.001, batch 16); test mAP50 macro 0.605, mAP50 weighted 0.703, mAP50-95 0.304/0.350; soybean AP50 0.959; fair-split lesson: mAP50 0.517 vs 0.505.

## Ringkasan
- Dataset: Soybean 2021 Almalybak — 252 gambar, resolusi 4000×2250, 33,299 kotak (boxes).
- Tiling: tile 640, overlap 20% → 8,578 tile; remap kelas; tulis `data.yaml`.
- Model: YOLO26n dan YOLO26s; 50 epoch; Adam, lr 0.001, batch 16.
- Evaluasi test: mAP50 (macro) 0.605; mAP50 (weighted) 0.703; mAP50-95 0.304 (macro) / 0.350 (weighted); AP50 soybean 0.959.
- Pelajaran dari split yang adil: mAP50 0.517 vs 0.505.

## Struktur folder
```
yolo26-deteksi-gulma-kedelai/
├── README.md
├── .gitignore
├── requirements.txt
├── train_yolo26_soybean.ipynb
├── soybean training versi small.ipynb
├── perbandingan_small_colab.ipynb
├── eda_soybean_almalybak.ipynb
└── mdpi_paper/
    ├── laporan_mdpi.tex
    └── laporan_assets/
```

## Cara jalan notebooks
- `eda_soybean_almalybak.ipynb` — EDA dataset (Colab, atau lokal via `pip install -r requirements.txt`; ubah `DATA_ROOT`).
- `train_yolo26_soybean.ipynb` — pipeline training (Ultralytics YOLO26; pairing gambar-label, split 80/10/10, tiling 640 overlap 20%, training Adam lr 0.001 batch 16, evaluasi test).
- `perbandingan_small_colab.ipynb` — perbandingan YOLO26n vs YOLO26s (Colab; perlu kagglehub + Kaggle Secrets untuk unduhan dataset).
- `soybean training versi small.ipynb` — versi small (YOLO26s) dari pipeline training.
- `mdpi_paper/laporan_mdpi.tex` — laporan dalam format MDPI (gambar di `mdpi_paper/laporan_assets/`).

Catatan: weights/dataset tidak disertakan.

## Catatan
- weights/dataset tidak disertakan.
