# Bilgisayar-Organizasyonu.Veri-Haberlesmesi
Bilgisayar Organizasyonu ve Mimarisi ile Veri Haberleşmesi ve Bilgisayar Ağları derslerinin fotoğraf görüntüleri

# Dallanma Tahmincisi (Branch Predictor) Performans Analizi Ödevi

Bu çalışma, **Döngü / 2-bit öğrenme** örneği üzerinde farklı dallanma tahmin (branch prediction) algoritmalarının işlemci performansına (CPI, çevrim sayısı, flush miktarı ve tahmin doğruluğu) etkisini incelemek amacıyla yapılmıştır.

## Deney Adımları
1. Simülatörde **Döngü / 2-bit öğrenme** örneği seçildi.
2. `Branch predictor` alanından sırasıyla `not-taken`, `taken`, `1-bit` ve `2-bit` seçenekleri aktif edildi.
3. Her seçim sonrası **Sıfırla / Derle** ve **Oynat** adımları izlenerek metrikler kaydedildi.
4. **İleri** ve **Geri** adımları kullanılarak çevrim bazında BHT (Branch History Table) sayaç değişimleri gözlemlendi.

---

## Deney Sonuçları Tablosu

Aşağıdaki tabloda farklı tahmin yöntemleri için elde edilen performans metrikleri yer almaktadır:

| Tahmin Yöntemi (Branch Predictor) | Tamamlanan Komut | Toplam Çevrim (Cycle) | CPI | Toplam Tahmin | Doğru Tahmin | Yanlış Tahmin | Doğruluk Oranı (%) | Flush Sayısı |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Not-Taken** | 17 | 31 | 1.82 | 9 | 4 | 5 | %44.4 | 6 |
| **Taken** | 17 | 29 | 1.71 | 9 | 5 | 4 | %55.6 | 4 |
| **1-Bit Predictor** | 17 | 25 | 1.47 | 9 | 7 | 2 | %77.8 | 3 |
| **2-Bit Predictor** | 17 | 25 | 1.47 | 9 | 7 | 2 | %77.8 | 3 |

---
