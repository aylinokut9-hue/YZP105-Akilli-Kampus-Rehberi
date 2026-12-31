# GÖREV 1 – ROTA VE KARAR KURALLARI

## 1. Kampüs Bilgileri

Kampüste bulunan noktalar:

- G: Giriş
- D: Danışma
- A: Asansör
- K: Kütüphane
- L: Laboratuvar
- O: Öğrenci İşleri

Noktalar arasındaki çift yönlü bağlantılar:

- G – D
- G – A
- D – K
- D – O
- A – L
- A – O
- K – L

Her bağlantının maliyeti 1 adımdır.

**Öğrenci numaramın son rakamı:** 8

**Öğrenci grubum:** Çift

**Hedef noktam:** Kütüphane (K)

**Kapalı bağlantı:** D – K

## 2. Bütün Bağlantılar Açıkken En Kısa Rota

Giriş noktasından Kütüphaneye ulaşmak için en kısa rota:

**G → D → K**

Adımlar:

1. Giriş (G) – Danışma (D)
2. Danışma (D) – Kütüphane (K)

**Toplam adım sayısı: 2**

Bütün bağlantılar açıkken Kütüphaneye ulaşmak için en kısa yol 2 adımdır.

## 3. Kapalı Bağlantıya Göre Alternatif Rota

D – K bağlantısı kapalı olduğunda bu bağlantı kullanılamaz.

Bu durumda alternatif en kısa rota:

**G → A → L → K**

Adımlar:

1. Giriş (G) – Asansör (A)
2. Asansör (A) – Laboratuvar (L)
3. Laboratuvar (L) – Kütüphane (K)

**Toplam adım sayısı: 3**

Kapalı olan D – K bağlantısını kullanmadan Kütüphaneye ulaşmak mümkündür.

## 4. BFS ve DFS Algoritmalarının Karşılaştırılması

### BFS (Genişlik Öncelikli Arama)

BFS algoritması başlangıç noktasından başlayarak önce yakın noktaları ziyaret eder. Kuyruk (Queue) veri yapısını kullanır.

Eşit maliyetli bağlantılarda en kısa yolu bulmayı garanti eder.

### DFS (Derinlik Öncelikli Arama)

DFS algoritması bir noktadan başlayarak bir yol üzerinde olabildiğince derine ilerler. Yığın (Stack) veri yapısını kullanır.

Ancak her zaman en kısa yolu bulmayı garanti etmez.

### Hangi Algoritma Daha Uygundur?

Bu problem için BFS algoritması daha uygundur.

Çünkü kampüsteki bütün bağlantıların maliyeti 1 adımdır. BFS, başlangıç noktasından hedefe en az adım içeren rotayı bulur.

DFS ise önce daha uzun bir yolu takip edebilir.

Bu nedenle kampüs rehberinde en kısa rotayı bulmak için BFS tercih edilmelidir.

## 5. IF–THEN Karar Kuralları

### Kural 1: Bağlantının Kapalı Olması

**IF:** Kullanıcının gitmek istediği rotadaki bağlantı kapalıysa,

**THEN:** Sistem kapalı bağlantıyı kullanmaz ve açık bağlantıları kullanarak alternatif en kısa rotayı hesaplar.

**Benim senaryomda çalışması:**

Kütüphaneye gitmek istiyorum. Ancak D – K bağlantısı kapalıdır. Sistem bu bağlantıyı kullanmaz ve G → A → L → K rotasını önerir.

### Kural 2: Hedef Bilgisinin Belirtilmemesi

**IF:** Kullanıcı gitmek istediği yeri belirtmemişse,

**THEN:** Sistem kullanıcıya hangi noktaya gitmek istediğini sorar.

**Benim senaryomda çalışması:**

Kullanıcı sadece "Bana yol göster" derse sistem hemen rota oluşturmaz.

Önce "Kampüste nereye gitmek istiyorsunuz? Kütüphane, Laboratuvar, Danışma veya Öğrenci İşleri mi?" diye sorar.

## 6. Genel Değerlendirme

Bu çalışmada bütün bağlantılar açıkken Kütüphaneye ulaşmanın en kısa yolu G → D → K olarak bulunmuştur ve 2 adımdır.

D – K bağlantısı kapatıldığında alternatif en kısa yol G → A → L → K olarak belirlenmiştir ve 3 adımdır.

BFS algoritması en kısa yolu garanti ettiği için bu problemde DFS algoritmasına göre daha uygundur.
