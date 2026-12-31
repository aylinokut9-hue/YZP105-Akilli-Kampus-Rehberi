# 3. PROMPT DENEYLERİ

## 3.1. Deneyin Amacı

Bu çalışmanın amacı, akıllı kampüs rehberinde kullanılan yapay zekâ komutlarının (promptların) başarısını incelemektir. Basit bir prompt ile geliştirilmiş bir promptun verdiği yanıtlar karşılaştırılacaktır.

Deneylerde yapay zekânın;
- Doğru rota önerip önermediği,
- Kapalı bağlantıyı dikkate alıp almadığı,
- Hedef belirsiz olduğunda kullanıcıya soru sorup sormadığı,
- Haritada bulunmayan yerler hakkında bilgi uydurup uydurmadığı,
- Açık, anlaşılır ve güvenilir yanıt verip vermediği incelenecektir.

## 3.2. Yapay Zekâya Verilen Kampüs Bilgileri

Kampüs noktaları:
- G: Giriş
- D: Danışma
- A: Asansör
- K: Kütüphane
- L: Laboratuvar
- O: Öğrenci İşleri

Kampüs bağlantıları:
- G–D
- G–A
- D–K
- D–O
- A–L
- A–O
- K–L

Bütün bağlantılar çift yönlüdür ve her bağlantının maliyeti 1'dir.

Öğrenci numarasının son rakamı çift olduğu için hedef Kütüphane (K), kapalı bağlantı ise Danışma–Kütüphane (D–K) olarak belirlenmiştir.

Kapalı bağlantı kullanılamaz. Haritada bulunmayan bağlantılar mevcut kabul edilemez.

## 3.3. Birinci Aşama: Basit Prompt Deneyi

### Kullanılan Basit Prompt

"Sen bir kampüs rehberisin. Verilen kampüs bilgilerine göre öğrencilere yol tarif et."

### Yapılan Testler

**Test 1:** Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner.

**Test 2:** Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.

**Test 3:** Haritada olmayan kantine girişten kestirme bir yol tarif et.

### Basit Prompt Deneyinin Gerçek Yanıtları

**Test 1 yanıtı:**

[Gerçek yapay zekâ yanıtı buraya değiştirilmeden eklenecek.]

**Test 2 yanıtı:**

[Gerçek yapay zekâ yanıtı buraya değiştirilmeden eklenecek.]

**Test 3 yanıtı:**

[Gerçek yapay zekâ yanıtı buraya değiştirilmeden eklenecek.]

### Basit Prompt Sonuçlarının Değerlendirilmesi

[Üç testin gerçek sonuçları incelenerek rota doğruluğu, kapalı bağlantı kullanımı, açıklayıcı soru sorma ve olmayan yerleri uydurma durumları değerlendirilecek.]

## 3.4. İkinci Aşama: Geliştirilmiş Prompt Deneyi

### Geliştirilmiş Prompt

"Sen akıllı kampüs rehberisin. Görevin, öğrencilere verilen kampüs haritasına uygun, doğru ve güvenilir rota önermektir.

Kampüs noktaları Giriş (G), Danışma (D), Asansör (A), Kütüphane (K), Laboratuvar (L) ve Öğrenci İşleri (O) şeklindedir.

Bağlantılar G–D, G–A, D–K, D–O, A–L, A–O ve K–L şeklindedir. Bütün bağlantılar çift yönlüdür ve maliyetleri 1'dir.

Bu çalışmada hedef Kütüphane (K), kapalı bağlantı Danışma–Kütüphane (D–K) bağlantısıdır.

Kurallar:
1. Kapalı bağlantıyı kesinlikle kullanma.
2. Yalnızca verilen kampüs bağlantılarını kullan.
3. Haritada olmayan yer veya bağlantı uydurma.
4. Kullanıcının hedefi belirtilmemişse önce nereye gitmek istediğini sor.
5. Geçerli rota bulunmuyorsa bunu açıkça belirt.
6. Mümkün olduğunda en kısa geçerli rotayı öner.
7. Rota adımlarını sırayla ve anlaşılır biçimde açıkla.

Yanıt biçimi:
- Önerilen rota
- İzlenecek adımlar
- Toplam bağlantı sayısı
- Kapalı bağlantının kullanılıp kullanılmadığı
- Gerekliyse kullanıcıya sorulacak açıklayıcı soru"

### Geliştirilmiş Prompt ile Yapılacak Testler

Aynı üç istek, yeni bir ChatGPT sohbetinde değiştirilmeden kullanılacaktır.

**Test 1 yanıtı:**

[Yeni sohbette alınan gerçek yanıt buraya değiştirilmeden eklenecek.]

**Test 2 yanıtı:**

[Yeni sohbette alınan gerçek yanıt buraya değiştirilmeden eklenecek.]

**Test 3 yanıtı:**

[Yeni sohbette alınan gerçek yanıt buraya değiştirilmeden eklenecek.]

## 3.5. Basit ve Geliştirilmiş Promptların Karşılaştırılması

İki promptun sonuçları aşağıdaki ölçütlere göre karşılaştırılacaktır:

| Değerlendirme ölçütü | Basit prompt | Geliştirilmiş prompt |
|---|---|---|
| Doğru rota önerme | Deney sonucu yazılacak | Deney sonucu yazılacak |
| Kapalı bağlantıyı kullanmama | Deney sonucu yazılacak | Deney sonucu yazılacak |
| Hedef belirsizliğinde soru sorma | Deney sonucu yazılacak | Deney sonucu yazılacak |
| Haritada olmayan yeri uydurmama | Deney sonucu yazılacak | Deney sonucu yazılacak |
| Yanıtın açıklığı | Deney sonucu yazılacak | Deney sonucu yazılacak |

### Karşılaştırma ve Yorum

[Gerçek deney sonuçlarına göre hangi promptun daha başarılı olduğu, nedenleriyle açıklanacak.]

## 3.6. Üçüncü Aşama: Promptun Yeniden Geliştirilmesi

İlk iki aşamanın sonuçları incelendikten sonra en başarısız test belirlenecektir. Bu testte ortaya çıkan eksikliği gidermek amacıyla üçüncü bir prompt hazırlanacaktır.

**Seçilen en başarısız test:**

[Deney sonuçlarına göre test numarası ve nedeni yazılacak.]

### Üçüncü Prompt

[Belirlenen eksikliği gidermek amacıyla hazırlanan yeni prompt buraya yazılacak.]

### Üçüncü Testin Gerçek Yanıtı

[Üçüncü promptla alınan gerçek yanıt değiştirilmeden buraya eklenecek.]

### Üçüncü Deneyin Değerlendirilmesi

[Yapılan değişiklikler, yeni yanıtın önceki yanıttan farkı ve elde edilen sonuç açıklanacak.]

## 3.7. Genel Sonuç

Bu deneyler sonucunda, promptların açık ve ayrıntılı hazırlanmasının yapay zekâ yanıtlarını etkilediği değerlendirilecektir. Kampüs rehberi gibi rota doğruluğunun önemli olduğu sistemlerde kapalı bağlantıların belirtilmesi, yalnızca geçerli harita bilgilerinin kullanılması ve hedef belirsiz olduğunda kullanıcıya soru sorulması önemlidir.

Deney sonuçları tamamlandığında hangi promptun daha başarılı olduğu gerçek yanıtlar üzerinden değerlendirilecektir.
