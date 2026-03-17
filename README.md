# Saga Pattern in Microservices

Bu projede, mikroservis mimarisinde kullanılan Saga Pattern kavramı açıklanmış ve bir e-ticaret sipariş süreci üzerinden örnek bir tasarım gerçekleştirilmiştir.

---

## 1. Saga Pattern Hangi Sorunu Çözer?

Mikroservis mimarisinde her servis kendi veritabanına sahiptir. Bu nedenle klasik ACID transaction yaklaşımı doğrudan uygulanamaz.

Bu durum aşağıdaki problemlere yol açar:

- Dağıtılmış transaction yönetimi zorlaşır  
- İşlemler yarım kalabilir  
- Veri tutarsızlığı oluşabilir  

### Saga Pattern'in Yaklaşımı

- İş süreci küçük adımlara bölünür  
- Her adım farklı bir servis tarafından gerçekleştirilir  
- Bir adım başarısız olursa önceki adımlar geri alınır (compensation)  

Bu sayede sistem tutarlı kalır.

---

## 2. Choreography ve Orchestration Yaklaşımları

### Choreography

- Merkezi bir kontrol mekanizması yoktur  
- Servisler event üretir  
- Diğer servisler bu eventleri dinler  

### Orchestration

- Süreci yöneten merkezi bir orchestrator vardır  
- Tüm akış buradan kontrol edilir  

### Temel Fark

| Choreography | Orchestration |
|-------------|--------------|
| Dağıtık kontrol | Merkezi kontrol |
| Event tabanlı | Komut tabanlı |

---

## 3. Orchestration Avantaj ve Dezavantajları

### Avantajlar

- Sürecin merkezi yönetimi  
- Kolay debug ve loglama  
- Karmaşık akışları yönetebilme  

### Dezavantajlar

- Orchestrator bağımlılığı  
- Tek hata noktası riski  
- Ek geliştirme maliyeti  

---

## 4. E-Ticaret Saga Senaryosu

### Süreç Adımları

1. Stok kontrol edilir ve rezerve edilir  
2. Ödeme alınır  
3. Kargo hazırlanır  

### Hata Durumları

- Ödeme başarısız olursa stok iptal edilir  
- Kargo başarısız olursa ödeme iade edilir ve stok iptal edilir  

---

## 4.1 Durum Makinesi (State Machine)

```mermaid
stateDiagram-v2
    [*] --> Siparis_Verildi

    Siparis_Verildi --> Stok_Kontrol
    Stok_Kontrol --> Stok_Rezerve: Basarili
    Stok_Kontrol --> Siparis_Basarisiz: Basarisiz

    Stok_Rezerve --> Odeme_Al
    Odeme_Al --> Odeme_Tamam: Basarili
    Odeme_Al --> Stok_Iptal: Basarisiz

    Stok_Iptal --> Siparis_Basarisiz

    Odeme_Tamam --> Kargo_Hazirla
    Kargo_Hazirla --> Siparis_Tamam: Basarili
    Kargo_Hazirla --> Odeme_Iade: Basarisiz

    Odeme_Iade --> Stok_Iptal2
    Stok_Iptal2 --> Siparis_Basarisiz

    Siparis_Tamam --> [*]
    Siparis_Basarisiz --> [*]
```

## 4.2 Durumların Açıklaması

### Sipariş Verildi
Süreç başlar ve orchestrator devreye girer.

### Stok Kontrol

**Başarılı:**
- Stok rezerve edilir  
- Ödeme adımına geçilir  

**Başarısız:**
- Süreç sonlanır  

### Stok Rezerve
Ürünler ayrılmıştır ve ödeme süreci başlatılır.

### Ödeme Al

**Başarılı:**
- Kargo sürecine geçilir  

**Başarısız:**
- Stok rezervi iptal edilir  
- Süreç sonlandırılır  

### Ödeme Tamamlandı
Ödeme başarıyla alınmıştır ve kargo sürecine geçilir.

### Kargo Hazırla

**Başarılı:**
- Sipariş tamamlanır  

**Başarısız:**
- Ödeme iade edilir  
- Stok rezervi iptal edilir  

### Sipariş Tamamlandı
Tüm adımlar başarıyla tamamlanmıştır.

### Sipariş Başarısız
Herhangi bir adımda hata oluşmuş ve gerekli geri alma işlemleri uygulanmıştır.

---

## 5. Genel Mantık

Saga Pattern aşağıdaki prensiplere dayanır:

- Her adım farklı bir mikroservis tarafından gerçekleştirilir  
- İş akışı birden fazla bağımsız servisin koordinasyonu ile ilerler  
- Her başarılı adım için bir karşılık gelen geri alma (compensation) işlemi tanımlıdır  
- Bir adım başarısız olduğunda önceki adımlar geri alınır  
- Sistem hiçbir zaman tutarsız durumda bırakılmaz  

---

## 6. Sonuç

Saga Pattern, mikroservis mimarisinde dağıtılmış transaction problemini çözmek için kullanılan etkili bir yaklaşımdır.

Bu yaklaşım sayesinde:

- Mikroservisler bağımsız şekilde çalışmaya devam eder  
- Dağıtılmış sistemlerde veri tutarlılığı sağlanır  
- Uzun süren iş süreçleri güvenli şekilde yönetilir  
- Hata durumlarında sistem kontrollü şekilde geri alınabilir  

Özellikle e-ticaret gibi birden fazla servisin birlikte çalıştığı sistemlerde Saga Pattern kritik bir rol oynar.

---

## 7. Saga Pattern Mimarisi Diyagramı

Aşağıdaki diyagram, Orchestration tabanlı Saga Pattern mimarisinde sipariş sürecinin servisler arasında nasıl ilerlediğini göstermektedir.

```mermaid
flowchart TD
    C[Customer] --> O[Order Service]
    O --> ORCH[Saga Orchestrator]

    ORCH --> INV[Inventory Service]
    INV -->|Stock Reserved| ORCH
    INV -->|Stock Failed| ORCH

    ORCH --> PAY[Payment Service]
    PAY -->|Payment Success| ORCH
    PAY -->|Payment Failed| ORCH

    ORCH --> SHIP[Shipping Service]
    SHIP -->|Shipping Success| ORCH
    SHIP -->|Shipping Failed| ORCH

    ORCH -->|Create Order| DB1[(Order DB)]
    INV -->|Reserve / Release Stock| DB2[(Inventory DB)]
    PAY -->|Charge / Refund Payment| DB3[(Payment DB)]
    SHIP -->|Prepare Shipment| DB4[(Shipping DB)]

    ORCH -->|On Payment Failure| INV
    ORCH -->|On Shipping Failure| PAY
    ORCH -->|After Refund| INV
```

### Diyagram Açıklaması

Bu mimaride süreç merkezi bir Saga Orchestrator tarafından yönetilir. Sipariş oluşturulduktan sonra orchestrator sırasıyla stok, ödeme ve kargo servislerini çağırır. Her servis kendi veritabanında işlem yapar. Bir adım başarısız olursa orchestrator ilgili geri alma işlemlerini tetikler ve sistemin tutarlı kalmasını sağlar.
