# Karar Ağacı Regresyonu ile Yakıt Verimliliği Tahmini

## Amaç
Araç özelliklerinden şehir içi yakıt verimliliğini (`city08`, MPG; elektriklilerde MPGe) tahmin etmek.

## Veri Kaynağı
ABD EPA (fueleconomy.gov) verisi, TidyTuesday 2019-10-15:
https://github.com/rfordatascience/tidytuesday/tree/master/data/2019/2019-10-15

41.804 satır. `vehicles.csv`, ham verinin analizde kullanılan 10 sütunudur.

## Yöntem
- Aynı marka-model eğitim ve teste birlikte düşmeyecek şekilde %80/%20 grup bazlı ayırma
- Pipeline içinde eksik veri doldurma (medyan / en sık değer) ve One-Hot Encoding
- Ağaç modeli olduğu için ölçeklendirme yapılmadı
- 5 katlı GroupKFold ile `max_depth` ve `min_samples_leaf` araması (seçilen: 20 ve 5)

## Sonuçlar
| Küme | R² | MAE | RMSE |
|---|---|---|---|
| Eğitim | 0.975 | 0.65 | 1.23 |
| Test | 0.922 | 1.19 | 2.41 |

- Model, testte hedefteki değişkenliğin yaklaşık %92'sini açıklıyor.
- Ortalama mutlak hata yaklaşık 1,19 MPG(e).
- Eğitim ve test arasındaki fark bir miktar aşırı öğrenme olduğunu gösteriyor.
- RMSE'nin MAE'den belirgin büyük olması bazı araçlarda büyük hatalar yapıldığına işaret ediyor.

## Çalıştırma
```
pip install -r requirements.txt
jupyter notebook karar_agaci_regresyonu.ipynb
```
