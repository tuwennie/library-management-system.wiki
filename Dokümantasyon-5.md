---

## Eklenti: Ödünç Alma ve İade Sistemi (Borrowing System)

Bu aşamada projenin temel işlevi olan "Kütüphane İşleyişi" (Business Logic) kodlanmıştır. Artık kullanıcılar sadece kitapları listelemekle kalmaz, onları ödünç alabilir ve iade edebilirler.

### Yapılan Geliştirmeler

#### 1. Transaction (İşlem) Tablosu
Hangi kitabın, kim tarafından, ne zaman alındığını takip etmek için `Transaction` entity'si oluşturuldu.

* `user_id`: Kitabı alan kullanıcı.
* `book_id`: Alınan kitap.
* `borrow_date`: Alış tarihi.
* `return_date`: İade tarihi (Kitap bizdeyse burası doludur, dışarıdaysa NULL'dur).

#### 2. Servis Mantığı (Service Layer)
`TransactionService` sınıfı içine kurallar yazıldı:
* **Ödünç Alma (Borrow):** Kullanıcı bir kitap istediğinde, önce `Transaction` tablosuna bakılır. Eğer kitap için "İade Tarihi BOŞ" olan (kapanmamış) bir kayıt varsa, işlem reddedilir.
* **İade Etme (Return):** Kullanıcı kitabı getirdiğinde, ilgili açık kayıt bulunur ve `return_date` şu anki zamanla doldurularak işlem kapatılır.

#### 3. Yeni API Uçları (Endpoints)
* `POST /api/transactions/borrow?userId=x&bookId=y`: Kitap alma işlemi.
* `POST /api/transactions/return?userId=x&bookId=y`: Kitap iade işlemi.

### Test Sonuçları
`curl` ile yapılan testlerde:
1.  Kitap ilk kez istendiğinde **"Başarılı"** yanıtı alındı.
2.  Aynı kitap iade edilmeden tekrar istendiğinde **"Hata: Kitap başkasında"** yanıtı alındı.
3.  İade işlemi yapıldığında kayıt başarıyla kapatıldı.