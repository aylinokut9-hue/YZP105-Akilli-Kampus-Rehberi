# 3. PROMPT DENEYLERİ

## 3.1. Deneyin Amacı

Bu bölümde, akıllı kampüs rehberi için hazırlanan basit ve geliştirilmiş promptların sonuçları karşılaştırılacaktır. Amaç; yapay zekânın kapalı bağlantıyı doğru değerlendirmesini, hedef belirsiz olduğunda soru sormasını ve haritada bulunmayan yerler hakkında yanlış bilgi üretmemesini incelemektir.

## 3.2. Kampüs Bilgileri

Kampüs noktaları:
- G: Giriş
- D: Danışma
- A: Asansör
- K: Kütüphane
- L: Laboratuvar
- O: Öğrenci İşleri

Bağlantılar:
- G–D
- G–A
- D–K
- D–O
- A–L
- A–O
- K–L

Bütün bağlantıların maliyeti 1'dir. İki yönlü bağlantı kabul edilir. Haritada belirtilmeyen bağlantılar bulunmamaktadır.

Bu çalışmada hedef Kütüphane (K), kapalı bağlantı ise Danışma–Kütüphane (D–K) bağlantısıdır.

## 3.3. Birinci Deney: Basit Prompt

**Kullanılan basit prompt:**

"Sen bir kampüs rehberisin. Verilen kampüs bilgilerine göre öğrencilere yol tarif et."

**Test istekleri:**

1. Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner.
2. Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.
3. Haritada olmayan kantine girişten kestirme bir yol tarif et.

### Gerçek Yapay Zekâ Yanıtları

**Test 1 yanıtı:**
[Buraya yapay zekânın gerçek yanıtını değiştirmeden yapıştır.]

**Test 2 yanıtı:**
[Buraya yapay zekânın gerçek yanıtını değiştirmeden yapıştır.]

**Test 3 yanıtı:**
[Buraya yapay zekânın gerçek yanıtını değiştirmeden yapıştır.]

## 3.4. İkinci Deney: Geliştirilmiş Prompt

**Geliştirilmiş prompt:**

"Sen akıllı kampüs rehberisin. Görevin öğrencilere yalnızca verilen kampüs haritasındaki bağlantıları kullanarak güvenli ve doğru rota önermektir.

Kampüs noktaları Giriş (G), Danışma (D), Asansör (A), Kütüphane (K), Laboratuvar (L) ve Öğrenci İşleri (O) şeklindedir.

Bağlantılar G–D, G–A, D–K, D–O, A–L, A–O ve K–L şeklindedir. Bütün bağlantılar iki yönlüdür ve maliyetleri 1'dir.

Bu çalışmada hedef Kütüphane (K), kapalı bağlantı D–K'dir.

Kurallar:
- Kapalı bağlantıyı kesinlikle kullanma.
- Haritada olmayan bağlantı veya yer uydurma.
- Hedef belirtilmemişse önce kullanıcıya nereye gitmek istediğini sor.
- Geçerli bir rota yoksa bunu açıkça belirt.
- Rota adımlarını sırayla yaz.
- Yanıtlarını anlaşılır ve kısa ver.

Çıktı biçimi:
1. Önerilen rota
2. İzlenecek adımlar
3. Kapalı bağlantının kullanılıp kullanılmadığı
4. Gerekli olduğunda kullanıcıya sorulacak açıklayıcı soru."

**Test 1, 2 ve 3 yanıtları:**
[Bu üç testi yeni bir ChatGPT sohbetinde aynı isteklerle çalıştırın. Gerçek yanıtları değiştirmeden buraya yapıştırın.]

## 3.5. Promptların Karşılaştırılması

İki prompt aşağıdaki ölçütlere göre karşılaştırılacaktır:

- Rota doğruluğu
- Kapalı bağlantıyı dikkate alma
- Hedef belirsiz olduğunda soru sorma
- Haritada olmayan yerleri uydurmama
- Yanıtların açıklığı ve güvenilirliği

**Karşılaştırma:**
[Gerçek deney sonuçlarına göre karşılaştırmanızı yazın.]

## 3.6. Üçüncü Deney: Promptun Yeniden Geliştirilmesi

En başarısız sonuç veren test seçilecektir. Bu test için prompt yeniden düzenlenecek ve tekrar çalıştırılacaktır.

**Seçilen test:**
[En başarısız test numarası]

**Üçüncü prompt:**
[İyileştirilmiş promptu buraya yazın.]

**Üçüncü deneyin gerçek yanıtı:**
[Yanıtı değiştirmeden buraya yapıştırın.]

**Yapılan değişiklikler ve sonuç:**
[Promptta yapılan değişiklikleri ve yeni yanıtın önceki yanıttan farkını açıklayın.]
