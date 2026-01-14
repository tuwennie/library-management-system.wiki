---

## Level 4: Veritabanı Tabanlı Kimlik Doğrulama (Database Auth)

Bu aşamada, kod içine gömülü (hardcoded) kullanıcı sisteminden vazgeçilerek, kullanıcıların veritabanında yönetildiği dinamik bir yapıya geçilmiştir.

### Yapısal Değişiklikler

#### 1. Veritabanı Tabloları (Entities)
* **User:** Kullanıcı adı ve şifre (hashlenmiş) bilgilerini tutar.
* **Role:** `ROLE_ADMIN`, `ROLE_USER` gibi yetki tanımlarını tutar.
* **İlişki:** `User` ve `Role` arasında **Many-to-Many** ilişki kuruldu. (Bir kullanıcının birden fazla rolü olabilir.)

#### 2. Güvenlik Konfigürasyonu
* **UserDetailsService:** Spring Security'nin kullanıcıları veritabanından sorgulaması için `CustomUserDetailsService` yazıldı.
* **BCrypt:** Şifrelerin veritabanında açık halde durmaması için `BCryptPasswordEncoder` ile şifreleme mekanizması kuruldu. "1234" gibi şifreler veritabanında `$2a$10$...` şeklinde karmaşık görünür.
* **Auth Provider:** `DaoAuthenticationProvider` yapılandırılarak Spring Security'e yeni servis tanıtıldı.

#### 3. API Genişletmesi
* **Register Endpoint:** Kullanıcıların sisteme kayıt olabilmesi için `/api/auth/register` adresi açıldı.
* **Otomatik Rol Atama:** Yeni kayıt olan her kullanıcıya varsayılan olarak `ROLE_USER` yetkisi atayan iş mantığı (Service) yazıldı.

### Test Sonuçları
1.  **Kayıt Olma (POST):** Yeni kullanıcı oluşturulduğunda veritabanına başarılı şekilde `User` ve `Role` kaydı düştüğü doğrulandı.
2.  **Giriş Yapma:** Oluşturulan kullanıcı ile `Basic Auth` kullanılarak API'ye istek atıldı ve başarılı sonuç alındı.