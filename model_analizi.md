# GÖREV 2 – YAPAY ZEKÂ MODELİ SONUÇLARININ ANALİZİ

## 1. Modelin Test Sonuçları

Hocamız tarafından verilen model sonuçları aşağıdaki gibidir:

| Örnek | Gerçek Sınıf | Tahmin | Güven Skoru | Sonuç |
|---|---|---|---|---|
| 1 | K | K | %93 | Doğru |
| 2 | L | K | %84 | Yanlış |
| 3 | O | O | %92 | Doğru |
| 4 | K | L | %55 | Yanlış |
| 5 | L | L | %95 | Doğru |
| 6 | O | K | %52 | Yanlış |

**Doğru tahminler:** 1, 3 ve 5. örneklerdir.

**Yanlış tahminler:** 2, 4 ve 6. örneklerdir.

## 2. Accuracy (Doğruluk Oranı) Hesaplama

Accuracy, modelin yaptığı tahminlerin ne kadarının doğru olduğunu gösterir.

Formül:

Accuracy = Doğru Tahmin Sayısı / Toplam Tahmin Sayısı

Hesaplama:

Accuracy = 3 / 6

Accuracy = 0,50

**Accuracy = %50**

Model, altı tahminin üçünde doğru sonuç vermiştir.

## 3. Kütüphane (K) Sınıfı İçin Precision Hesaplama

Benim hedef sınıfım Kütüphane (K) olduğu için Precision hesabını K sınıfına göre yaptım.

- TP (Doğru Pozitif): Gerçek sınıfı K ve tahmini K olan örnek. Örnek 1.
- FP (Yanlış Pozitif): Gerçek sınıfı K olmadığı hâlde K tahmin edilen örnekler. Örnek 2 ve 6.

TP = 1

FP = 2

Formül:

Precision = TP / (TP + FP)

Hesaplama:

Precision = 1 / (1 + 2)

Precision = 1 / 3

**Precision = %33,33**

Modelin Kütüphane tahminlerinin yaklaşık %33,33'ü doğrudur.

## 4. İnsan Kontrolüne Gönderilecek Örnekler

Güven skoru %80 ve üzerinde olan tahminler otomatik kabul edilir. %80'in altında kalanlar insan kontrolüne gönderilir.

| Örnek | Güven Skoru | Yapılacak İşlem |
|---|---|---|
| 1 | %93 | Otomatik kabul |
| 2 | %84 | Otomatik kabul |
| 3 | %92 | Otomatik kabul |
| 4 | %55 | İnsan kontrolü |
| 5 | %95 | Otomatik kabul |
| 6 | %52 | İnsan kontrolü |

**İnsan kontrolüne gönderilecek örnekler: 4 ve 6. örneklerdir.**

## 5. Yüksek Güven Skoruna Rağmen Yanlış Tahmin

Örnek 2'de gerçek sınıf L olmasına rağmen model K tahmininde bulunmuştur.

Güven skoru %84'tür.

Bu örnek, yüksek güven skorunun her zaman doğru tahmin anlamına gelmediğini göstermektedir.

## 6. Yüksek Güven Skoru Neden Her Zaman Doğru Değildir?

Güven skoru, modelin kendi tahminine ne kadar güvendiğini gösterir. Ancak modelin tahmininin kesinlikle doğru olduğunu kanıtlamaz.

Bulanık görüntüler, yetersiz ışık, yanlış eğitim verileri ve birbirine benzeyen tabelalar modelin hata yapmasına neden olabilir.

Bu nedenle yüksek güven skoruna sahip tahminler bile zaman zaman insan tarafından kontrol edilmelidir.

## 7. Genel Değerlendirme

Yaptığım incelemede modelin doğruluk oranının %50 olduğunu gördüm.

Kütüphane sınıfı için Precision değeri %33,33 olarak hesaplanmıştır.

Modelin özellikle ikinci örnekte %84 güven skoruyla yanlış tahmin yapması dikkat çekicidir.

Bu nedenle kampüs rehberinde yalnızca güven skoruna bakılmamalı, gerekli durumlarda insan kontrolü de kullanılmalıdır.
