---

## Level 3: Kalıcı Veritabanı Migrasyonu (MySQL)

Projenin bu aşamasında, verilerin uygulama kapandığında kaybolmasını önlemek amacıyla **H2 (In-Memory)** veritabanından **MySQL** veritabanına geçiş yapılmıştır. Bu sayede veri kalıcılığı (Data Persistence) sağlanmıştır.

### Yapılan Teknik Değişiklikler

#### 1. Bağımlılıkların Güncellenmesi (pom.xml)
H2 veritabanı bağımlılığı kaldırılarak yerine MySQL Connector eklenmiştir. Bu kütüphane, Java uygulamasının MySQL sunucusu ile konuşmasını sağlar.

```xml
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <scope>runtime</scope>
</dependency>
```

#### 2. Konfigürasyon Ayarları (application.properties)
Spring Boot'un veritabanı bağlantı ayarları yerel MySQL sunucusuna göre yeniden düzenlenmiştir.

### Veritabanı Yapısı
Bu işlem sonucunda MySQL tarafında library_db isminde bir veritabanı ve içinde books tablosu otomatik olarak oluşturulmuştur.
Books Tablosu Şeması:

* `id (Primary Key, Auto Increment)`
* `title (VarChar)`
* `author (VarChar)`
* `isbn (VarChar, Unique)`
* `is_active (Boolean - Soft Delete için)`

## Test ve Doğrulama
Sistemin kalıcılığı şu senaryo ile doğrulanmıştır:

* Uygulama başlatıldı.
* POST isteği ile "Kalıcılık Testi" adında bir kitap eklendi.
* Uygulama tamamen durduruldu.
* Uygulama yeniden başlatıldı.
* GET isteği atıldığında verinin hala geldiği görüldü.
* MySQL Workbench üzerinden SQL sorgusu ile verinin tabloya fiziksel olarak yazıldığı teyit edildi.