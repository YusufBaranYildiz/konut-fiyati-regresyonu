# Konut Fiyatı Regresyonu

Kaggle konut veri setindeki yapısal ve konumsal özellikleri kullanarak satış fiyatını tahmin eden uçtan uca bir regresyon projesi. Eksik değer işleme, özellik mühendisliği, model karşılaştırması, öznitelik önemi analizi ve test tahmini üretimi aynı notebook içinde yürütülür.

## Öne Çıkanlar

- `LotFrontage`, nitelik sıralamaları, bodrum ve garaj alanları için eksik değer ve ölçekleme işlemleri
- `HouseAge`, `RemodAge`, `TotalSF`, `TotalBath`, `HasPool` ve `OverallQual_sq` gibi türetilmiş özellikler
- Linear, Ridge, Lasso, Random Forest ve Gradient Boosting regresyon modellerinin aynı bölünmeyle karşılaştırılması
- Gradient Boosting için öznitelik önemi analizi
- Test kümesi için `submission.csv` ve yeniden kullanılabilir model dosyası üretimi

Holdout testinde en yüksek skoru Gradient Boosting modeli alır. Sonuçlar `R² = 0,925`, `RMSE = 20.386` ve `MAE = 14.300` seviyesindedir. En önemli özellikler `TotalSF`, `OverallQual` ve `OverallQual_sq` olarak öne çıkar.

## Dosyalar

| Dosya | Açıklama |
| --- | --- |
| [konut-fiyati-regresyonu.ipynb](konut-fiyati-regresyonu.ipynb) | Veri temizleme, özellik mühendisliği, model karşılaştırması ve tahmin üretimi |

## Veri Seti

Notebook aşağıdaki dosyaları depo kökünde bekler.

| Dosya | Açıklama |
| --- | --- |
| `train.csv` | Eğitim kayıtları ve `SalePrice` hedef değişkeni |
| `test.csv` | Tahmin üretilecek test kayıtları |

Veri setleri depoya eklenmedi. Notebook çalıştırıldığında `submission.csv` ve `house_price_model.pkl` yeniden üretilir. Bu çıktılar sürüm kontrolüne dahil edilmez.

## Kurulum ve Çalıştırma

```powershell
python -m pip install -r requirements.txt
jupyter notebook
```

Ardından `konut-fiyati-regresyonu.ipynb` dosyasını açıp hücreleri sırasıyla çalıştırabilir veya GitHub üzerindeki kayıtlı çıktıları inceleyebilirsiniz.
