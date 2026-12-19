# Fikirler

Yapılmayı bekleyen uygulamalar. Yeni fikirler [issue olarak](https://github.com/nosub-apps/roadmap/issues/new/choose) gelir, uygun bulunanlar buraya eklenir.

| Uygulama | Durum |
|---|---|
| [PDF aracı](#pdf-aracı) | Sıradaki |
| [Uzak masaüstü](#uzak-masaüstü) | Fikir |

## PDF aracı

**İlk sürümün kapsamı:** birleştirme, bölme, sayfa sıralama, döndürme, silme.

- Bütün işlem cihazda yapılır, uygulama hiç ağ bağlantısı açmaz.
- Orijinal dosyanın üzerine yazılmaz.
- Şifreli, bozuk ve çok büyük dosyalarda çökmek yerine anlaşılır bir hata verir.

**Sonraya kalanlar:** OCR, imza, sıkıştırma.

## Uzak masaüstü

İki bilgisayarı doğrudan bağlayan, bağlantının ve donanımın izin verdiği en yüksek kalitede görüntü aktaran bir uygulama.

- Bağlantı doğrudan iki bilgisayar arasında ve uçtan uca şifreli olur. Projeye ait bir sunucu yoktur.
- Eşleşme elle yapılır: taraflar kodu mesajla birbirine gönderir. Kod uzun olacağı için kopyala-yapıştır ve QR desteklenir.
- Dış adresi öğrenmek için herkese açık bir STUN sunucusu gerekirse kullanıcıya açıkça söylenir (bu sunucu IP adresini görür) ve kapatılabilir.
- Doğrudan bağlantı kurulamayan ağlarda nedeni anlaşılır dille gösterilir.
- Her oturum, kontrol edilen kişinin açık onayıyla başlar. Bağlantı boyunca görünür bir gösterge ve tek tıkla kesme bulunur. Gizli çalışma modu yapılmaz.
- Görüntü kalitesi ve FPS, bant genişliğine ve donanıma göre kendiliğinden ayarlanır.

**Başlamadan önce:** [RustDesk](https://github.com/rustdesk/rustdesk) incelenecek ve bu uygulamanın farkı yazılacak.
