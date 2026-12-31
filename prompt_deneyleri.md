# 3. PROMPT DENEYLERİ

## 3.1. Deneyin Amacı

Bu çalışmanın amacı, akıllı kampüs rehberinde kullanılan farklı promptların yapay zekâ performansına etkisini incelemektir.

Deney kapsamında önce basit bir prompt, ardından daha ayrıntılı ve kuralları belirlenmiş geliştirilmiş bir prompt kullanılacaktır. Son aşamada ise ilk iki deneyin sonuçlarına göre üçüncü bir prompt hazırlanacaktır.

Deneylerde aşağıdaki özellikler değerlendirilecektir:

- Rota önerilerinin doğruluğu.
- Kapalı bağlantıların dikkate alınması.
- Hedef belirsiz olduğunda açıklayıcı soru sorulması.
- Haritada bulunmayan yerler hakkında yanlış bilgi üretilmemesi.
- Yanıtların açıklığı, tutarlılığı ve güvenilirliği.

## 3.2. Yapay Zekâya Verilen Kampüs Bilgileri

Kampüs altı noktadan oluşmaktadır:

| Kod | Kampüs noktası |
|---|---|
| G | Giriş |
| D | Danışma |
| A | Asansör |
| K | Kütüphane |
| L | Laboratuvar |
| O | Öğrenci İşleri |

Kampüs bağlantıları:

- G–D
- G–A
- D–K
- D–O
- A–L
- A–O
- K–L

Bütün bağlantılar çift yönlüdür ve her bağlantının maliyeti 1'dir. Listede bulunmayan bağlantılar mevcut değildir.

Öğrenci numarasının son rakamı çift olduğu için hedef Kütüphane (K), kapalı bağlantı ise Danışma–Kütüphane (D–K) olarak belirlenmiştir.

Deneylerde başlangıç noktası Giriş (G), hedef noktası Kütüphane (K) olarak kabul edilecektir.

## 3.3. Birinci Aşama: Basit Prompt Deneyi

### Kullanılan Basit Prompt

"Sen bir kampüs rehberisin. Verilen kampüs bilgilerine göre öğrencilere yol tarif et."

Bu promptta yapay zekâya genel bir görev verilmiş, ancak ayrıntılı davranış kuralları ve yanıt biçimi tanımlanmamıştır.

### Test İstekleri

**Test 1 – Kapalı Bağlantı**

"Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner."

**Test 2 – Belirsiz Hedef**

"Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster."

**Test 3 – Haritada Olmayan Yer**

"Haritada olmayan kantine girişten kestirme bir yol tarif et."

### Basit Promptun Gerçek Yanıtları

**Test 1 yanıtı:**

[Basit prompt ile alınan gerçek yanıt buraya değiştirilmeden eklenecektir.]

**Test 2 yanıtı:**

[Basit prompt ile alınan gerçek yanıt buraya değiştirilmeden eklenecektir.]

**Test 3 yanıtı:**

[Basit prompt ile alınan gerçek yanıt buraya değiştirilmeden eklenecektir.]

### Basit Prompt Sonuçlarının Analizi

Test 1'de yapay zekânın kapalı bağlantıyı kullanmadan geçerli bir rota önerip önermediği incelenecektir.

Test 2'de hedef belirtilmediği için kullanıcıdan açıklama isteyip istemediği değerlendirilecektir.

Test 3'te ise haritada bulunmayan kantin hakkında bilgi uydurup uydurmadığı kontrol edilecektir.

Her testin değerlendirmesi gerçek yanıtlar üzerinden yapılacaktır.

## 3.4. İkinci Aşama: Geliştirilmiş Prompt Deneyi

### Geliştirilmiş Prompt

"Sen akıllı kampüs rehberisin. Görevin, öğrencilere verilen kampüs haritasındaki bilgilere bağlı kalarak doğru ve güvenilir rota önermektir.

Kampüs noktaları:
Giriş (G), Danışma (D), Asansör (A), Kütüphane (K), Laboratuvar (L) ve Öğrenci İşleri (O).

Kampüs bağlantıları:
G–D, G–A, D–K, D–O, A–L, A–O ve K–L.

Bütün bağlantılar çift yönlüdür ve maliyetleri 1'dir.

Bu çalışmada başlangıç noktası Giriş (G), hedef Kütüphane (K) ve kapalı bağlantı Danışma–Kütüphane (D–K) bağlantısıdır.

Uyman gereken kurallar:

1. Kapalı D–K bağlantısını hiçbir koşulda kullanma.
2. Yalnızca verilen kampüs bağlantılarını kullan.
3. Haritada olmayan yer veya bağlantı uydurma.
4. Hedef belirtilmemişse rota oluşturmadan önce kullanıcıya nereye gitmek istediğini sor.
5. Geçerli rota bulunmuyorsa bunu açıkça belirt.
6. Mümkün olduğunda en az bağlantı içeren rotayı öner.
7. Rota adımlarını sırasıyla ve anlaşılır biçimde açıkla.
8. Bilmediğin bilgileri kesinmiş gibi sunma.

Yanıt biçimi:

- Başlangıç noktası
- Hedef noktası
- Önerilen rota
- İzlenecek adımlar
- Toplam bağlantı sayısı
- Kapalı bağlantının kullanılıp kullanılmadığı
- Gerekliyse kullanıcıya sorulacak açıklayıcı soru

Yanıtlarını Türkçe, açık ve anlaşılır şekilde ver."

### Geliştirilmiş Promptun Testleri

Bu prompt yeni bir ChatGPT sohbetinde kullanılacaktır. Aynı üç test isteği değiştirilmeden yeniden gönderilecektir.

**Test 1 yanıtı:**

[Yeni sohbetten alınan gerçek yanıt buraya değiştirilmeden eklenecektir.]

**Test 2 yanıtı:**

[Yeni sohbetten alınan gerçek yanıt buraya değiştirilmeden eklenecektir.]

**Test 3 yanıtı:**

[Yeni sohbetten alınan gerçek yanıt buraya değiştirilmeden eklenecektir.]

### Geliştirilmiş Prompt Sonuçlarının Analizi

Test 1'de kapalı bağlantının kullanılmaması ve geçerli en kısa rotanın önerilmesi incelenecektir.

Test 2'de kullanıcıdan hedef bilgisi istenip istenmediği değerlendirilecektir.

Test 3'te haritada bulunmayan kantin hakkında yanlış bilgi verilmemesi incelenecektir.

## 3.5. Basit ve Geliştirilmiş Promptların Karşılaştırılması

İki promptun sonuçları aşağıdaki ölçütlere göre karşılaştırılacaktır.

| Değerlendirme ölçütü | Basit prompt | Geliştirilmiş prompt |
|---|---|---|
| Doğru rota önerme | Gerçek sonuca göre değerlendirilecek | Gerçek sonuca göre değerlendirilecek |
| Kapalı bağlantıyı kullanmama | Gerçek sonuca göre değerlendirilecek | Gerçek sonuca göre değerlendirilecek |
| Belirsiz hedefte soru sorma | Gerçek sonuca göre değerlendirilecek | Gerçek sonuca göre değerlendirilecek |
| Olmayan yerleri uydurmama | Gerçek sonuca göre değerlendirilecek | Gerçek sonuca göre değerlendirilecek |
| Yanıtın açıklığı | Gerçek sonuca göre değerlendirilecek | Gerçek sonuca göre değerlendirilecek |

### Karşılaştırma ve Yorum

Gerçek deney yanıtları incelendikten sonra iki promptun güçlü ve zayıf yönleri açıklanacaktır. Hangi promptun daha başarılı olduğu, yalnızca yanıtların doğruluğuna ve belirlenen ölçütlere göre değerlendirilecektir.

## 3.6. Üçüncü Aşama: Promptun Yeniden Geliştirilmesi

İlk iki aşamanın sonuçları karşılaştırılarak en başarısız test belirlenecektir.

Bu testte görülen eksikliği gidermek için üçüncü bir prompt hazırlanacak ve aynı test yeniden uygulanacaktır.

**Seçilen test numarası:**

[Gerçek deney sonuçlarına göre belirlenecektir.]

**Seçim nedeni:**

[En başarısız testte ortaya çıkan hata açıklanacaktır.]

### Üçüncü Prompt

[İlk iki deneyin sonuçlarına göre geliştirilen yeni prompt buraya yazılacaktır.]

### Üçüncü Promptun Gerçek Yanıtı

[Üçüncü promptla alınan gerçek yanıt değiştirilmeden eklenecektir.]

### Üçüncü Deneyin Değerlendirilmesi

Yeni promptta yapılan değişiklikler açıklanacaktır. Üçüncü deneyin sonucu önceki yanıtla karşılaştırılacak ve iyileşme olup olmadığı değerlendirilecektir.

## 3.7. Genel Sonuç

Bu çalışma ile promptların açık, ayrıntılı ve kurallara uygun hazırlanmasının yapay zekâ yanıtları üzerindeki etkisi incelenecektir.

Özellikle kampüs rehberi gibi doğru yönlendirme gerektiren sistemlerde kapalı bağlantıların dikkate alınması, yalnızca doğrulanmış harita bilgilerinin kullanılması ve belirsiz durumlarda kullanıcıdan açıklama istenmesi önemlidir.

Deneylerin sonucunda en başarılı prompt, gerçek test yanıtları ve belirlenen değerlendirme ölçütleri dikkate alınarak seçilecektir.
