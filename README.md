# YZM507 – Klasik Görüntü İşleme ile Hücre Sayımı

YZM507 Sayısal Görüntü İşleme dersi ara sınav projesi. Fluo-N2DH-GOWT1 floresan mikroskopi görüntülerinde hücre çekirdekleri klasik yöntemlerle (yoğunluk dönüşümü, filtreleme, eşikleme, morfoloji, watershed) bölütlenip sayılıyor. Derin öğrenme veya önceden eğitilmiş model kullanılmadı.

## Veri seti

- Cell Tracking Challenge, Fluo-N2DH-GOWT1 (sadece eğitim arşivi): https://data.celltrackingchallenge.net/training-datasets/Fluo-N2DH-GOWT1.zip
- Veri seti sayfası: https://celltrackingchallenge.net/2d-datasets/
- Notebook arşivi kendisi indirip açıyor. Colab'da `/content/data`, yerelde repository'nin bir üst klasöründeki `data/` kullanılıyor.
- Görüntüler ve referans maskeler repository'ye yüklenmedi (`.gitignore`).

## Seed ve kare seçimi

- Seed = öğrenci numarasının son 5 hanesi + 2026 = **14927**
- Development: Seq 01'den 10 kare, Validation: Seq 01'den 5 kare (iki grup arasında en az 6 kare boşluk)
- Test: Seq 02'den 3 blok × 5 ardışık kare (B1: t001–t005, B2: t034–t038, B3: t079–t083)
- Seçim `selected_frames.csv` dosyasında.

## Kurulum ve çalıştırma

Python 3.13 ile çalıştırıldı. Sürümler `requirements.txt` dosyasında.

```bash
pip install -r requirements.txt
jupyter notebook main.ipynb
```

Google Colab: `main.ipynb` dosyasını açıp **Runtime → Run all**. Ek bir ayar gerekmiyor; `imagecodecs` eksikse notebook kendisi kuruyor (TIFF dosyaları LZW sıkıştırmalı).

Notebook baştan sona sırayla çalıştırılmalı. Bölümler:

1. Veri indirme, veri inceleme, kare seçimi
2. Development ve validation referans sayıları (TRA etiketlerindeki pozitif ID sayısı)
3. Baseline (Otsu + CCL + min_area)
4. Deneyler E01–E18 (yoğunluk, filtre, segmentasyon, morfoloji)
5. Aday pipeline'lar A, B, C (development)
6. Validation ve nihai pipeline seçimi
7. Kilitleme: `final_pipeline.json` ve `test_predictions_locked.csv` (test referansları okunmadan)
8. Test değerlendirmesi
9. Rapor şekilleri ve test sonrası hata analizi

Kilit commit'i `7aea2a2`, test değerlendirmesi commit'i `a8dd125`. Notebook yeniden çalıştırıldığında 7. bölüm aynı tahminleri üretir, sadece süre sütunları değişir. Kilitli dosya `7aea2a2` commit'indeki sürümdür.

## Nihai pipeline (B)

```
CLAHE (clipLimit=2.0, 8×8) → adaptif eşikleme (Gaussian, blockSize=201, C=−10)
→ delik doldurma → alan < 50 piksel olan nesneleri atma
→ Öklid uzaklık dönüşümü → peak_local_max (min_distance=20) → watershed
→ alanı ≥ 50 piksel olan etiketleri sayma
```

Seçim kuralı: en düşük validation MAE (eşitlikte RMSE, süre, karmaşıklık). Tüm parametreler `final_pipeline.json` dosyasında.

## Sonuç dosyaları

| Dosya | İçerik |
|---|---|
| `selected_frames.csv` | Seçilen kareler, grupları, blokları ve seed |
| `reference_counts_dev_val.csv` | Development ve validation referans sayıları |
| `baseline_min_area_sweep.csv` | Baseline için min_area taraması (development) |
| `experiments.csv` | E01–E18 deneyleri: yöntem, parametre, MAE, RMSE, Bias, süre |
| `seg_fixed_T_sweep.csv`, `seg_adaptive_sweep.csv` | Sabit eşik T ve adaptif eşik (blockSize, C) taramaları |
| `watershed_min_distance_sweep.csv` | Watershed min_distance taraması |
| `pipelines_dev.csv` | A, B, C pipeline'larının development sonuçları (normal ve ×0.5 karartılmış) |
| `validation_results.csv` | Üç pipeline'ın validation sonuçları ve seçim |
| `validation_frame_preds.csv` | Validation karelerinde kare bazında tahminler |
| `final_pipeline.json` | Nihai pipeline ve baseline parametreleri |
| `test_predictions_locked.csv` | Test tahminleri (referanslar okunmadan, kilit commit'i) |
| `test_results.csv` | 15 test karesi: referans, tahminler, mutlak hatalar |
| `test_summary.csv` | Test özeti: MAE, RMSE, Bias, tam doğru oranı, ortalama süre |
| `test_error_analysis.csv` | Test sonrası hata analizi: yanlış pozitif, parçalı, kaçırılan nesne sayıları |

Hata işareti: hata = tahmin − referans (pozitif Bias = fazla sayım).

## Şekiller

`figures/` klasöründe sadece veri görüntüsü içermeyen şekiller var: `sekil1_akis.png` (nihai pipeline akış diyagramı) ve `sekil5_zamansal.png` (test bloklarında zamansal sayım). Görüntü içeren şekiller (Şekil 2, 3, 4, 6) notebook çalıştırıldığında aynı klasöre üretilir ama veri seti kuralı gereği repository'ye yüklenmez; raporda yer alıyor.

## Kaynak

Ulman, V. et al. (2017). An objective comparison of cell-tracking algorithms. *Nature Methods*, 14, 1141–1152.
