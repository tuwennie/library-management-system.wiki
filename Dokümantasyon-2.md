---

## 2: Güvenlik ve Yetkilendirme (Spring Security)

Bu aşamada projeye güvenlik katmanı eklenmiş ve Rol Tabanlı Erişim Kontrolü (RBAC) sağlanmıştır.

### Yapılan Değişiklikler
* **Spring Security** kütüphanesi projeye dahil edildi.
* **In-Memory Authentication** kuruldu. Veritabanı olmadan bellek üzerinde çalışan iki kullanıcı tanımlandı:
    * **Admin:** Tam yetkili (Ekleme, Silme, Güncelleme, Okuma).
    * **User:** Kısıtlı yetkili (Sadece Okuma).
* **Yetkilendirme (Authorization) Kuralları:**
    * `GET` istekleri -> Her iki role de açık.
    * `POST`, `PUT`, `DELETE` istekleri -> Sadece `ADMIN` rolüne açık.
    * Diğer tüm istekler için giriş yapılması zorunlu kılındı (`.authenticated()`).
* **Veri Bütünlüğü:** `Book` entity'sine `@PrePersist` eklenerek `isActive` alanının her zaman dolu (`true`) olması garanti altına alındı.

### Test Senaryoları
| Kullanıcı | İşlem | Beklenen Sonuç | Durum |
| :--- | :--- | :--- | :--- |
| **User** | Kitap Listeleme (GET) | ✅ Başarılı (200 OK) | Tamamlandı |
| **User** | Kitap Ekleme (POST) | ❌ Erişim Reddedildi (403 Forbidden) | Tamamlandı |
| **Admin** | Kitap Ekleme (POST) | ✅ Başarılı (200 OK) | Tamamlandı |