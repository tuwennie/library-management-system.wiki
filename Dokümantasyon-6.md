---

## Merkezi Hata Yönetimi (Global Exception Handling)

Bu aşamada, API'nin hata durumlarında (Kullanıcı bulunamadı, Kitap başkasında vb.) istemciye (Client) anlamlı ve standart formatta cevaplar dönmesi sağlandı.

### Yapılan Geliştirmeler

#### 1. Özel Hata Sınıfları (Custom Exceptions)
Java'nın standart hataları yerine, senaryoya özgü hatalar oluşturuldu:
* `ResourceNotFoundException`: Veritabanında aranan kayıt (User, Book) bulunamadığında fırlatılır. HTTP 404 döner.

#### 2. Merkezi Yakalayıcı (Controller Advice)
`GlobalExceptionHandler` sınıfı ile tüm uygulama genelindeki hatalar tek bir noktada yakalanıp işlenmeye başlandı (`@ControllerAdvice`).

#### 3. Standart Hata Formatı (Error Response DTO)
Hataların istemciye her zaman aynı JSON yapısında dönmesi sağlandı:

```json
{
    "statusCode": 404,
    "message": "Kullanıcı bulunamadı! ID: 9999",
    "timestamp": 1705234567890
}