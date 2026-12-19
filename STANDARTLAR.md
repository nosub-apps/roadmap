# Standartlar

NoSub Apps altındaki her uygulama bu kurallara uyar. Bir kural bir uygulamada uygulanamıyorsa nedeni o uygulamanın README'sinde yazılır. 1-5 arasındaki kuralların istisnası yoktur.

## Temel kurallar

1. **Veri toplanmaz.** Telemetri, analitik, çökme raporu gönderimi, reklam, hesap açma ve uzaktan kullanıcı verisi saklama eklenmez. Ayarlar yalnızca kullanıcının cihazında tutulur.
2. **Gereksiz ağ bağlantısı kurulmaz.** Uygulamanın işi bağlantı gerektiriyorsa hangi adrese neden bağlandığı ve karşı tarafın ne gördüğü README'de yazılır.
3. **Her şey ücretsizdir.** Ücretli özellik, deneme süresi ve kilitli buton olmaz.
4. **Kopya yapılmaz.** Başka bir ürünün adı, logosu, ikonu, arayüz tasarımı ya da kodu kullanılmaz. Yalnızca işlev benzer olabilir.
5. **Lisans GPLv3'tür.** Her bağımlılığın lisansı GPLv3 ile uyumlu olmalıdır.
6. **Hedef platformlar** Windows, macOS, Linux ve Android'dir (APK).

## Dil

- Her uygulamada Türkçe ve İngilizce bulunur. Ayarlardan değiştirilir, yeniden başlatmadan uygulanır.
- İlk açılışta cihaz dili kullanılır. Cihaz dili Türkçe değilse uygulama İngilizce açılır.
- Çeviri kelime kelime yapılmaz. Her metin, o dilde uygulamayı sıfırdan yazan birinin kullanacağı şekilde yazılır.
- Buton ve menülerde yerleşik terimler kullanılır: Save → Kaydet, Settings → Ayarlar.
- Hata mesajları ne olduğunu ve ne yapılacağını söyler.
- Metinler dil dosyalarında durur. Bir dilde eksik anahtar varsa CI hata verir.

## Tema

- Açık, Koyu ve Sistem seçenekleri bulunur. Varsayılan Sistem'dir, seçim cihazda saklanır ve yeniden başlatmadan uygulanır.
- Renkler tek bir tema dosyasında tanımlanır, bileşenlerin içine renk kodu yazılmaz.
- İki temada da normal metin kontrastı en az 4.5:1 olur (WCAG AA).

## Kod

- Arayüz, iş mantığı ve platforma özel kod ayrı katmanlarda durur. İş mantığı arayüz olmadan test edilebilir.
- Klasörler özelliğe göre ayrılır. `utils` ya da `helpers` gibi her şeyin atıldığı klasör açılmaz.
- Her dosyanın tek sorumluluğu olur. İsimler yorum gerektirmeyecek kadar açıktır; yorum yalnızca "neden"i anlatır.
- İş mantığının her fonksiyonu, hata durumları dahil test edilir.
- "İleride lazım olur" diye özellik ya da soyutlama eklenmez.
- Kullanıcının dosyası üzerine, kullanıcı açıkça istemeden yazılmaz.

## README

Her uygulamada `README.md` (Türkçe) ve `README.en.md` bulunur. İkisi aynı bilgiyi verir ama cümle cümle çeviri değildir.

- Kurulum, hiç teknik bilgisi olmayan biri için yazılır: hangi dosya indirilecek, nereye tıklanacak, hangi uyarı çıkacak.
- Terminal komutu yalnızca "Kaynaktan derleme" bölümünde yer alır.
- İşletim sisteminin imzasız uygulama uyarıları gizlenmez; neden çıktığı ve dosyanın nasıl doğrulanacağı anlatılır.
- Ekran görüntüleri gerçek uygulamadan alınır.

## Sürüm

- Sürüm numaraları [SemVer](https://semver.org/lang/tr/) düzenindedir: `1.2.3`
- Paketler GitHub Actions'ta derlenir ve **Releases** bölümünden dağıtılır.
- Her sürümde SHA-256 sağlamaları ve iki dilde sürüm notu bulunur.
- Elle denenmemiş platformlar sürüm notunda "elle test edilmedi" diye yazılır.

## Yayın kontrol listesi

- [ ] Tüm testler geçiyor
- [ ] Windows, macOS, Linux ve APK paketleri ile SHA-256 listesi hazır
- [ ] Kod ve bağımlılıklar ağ çağrısı ve telemetri için tarandı
- [ ] Tüm ekranlar 2 dil × 2 tema olarak 4 kombinasyonda kontrol edildi
- [ ] Türkçe ve İngilizce metinler bir insan tarafından okundu
- [ ] İki README güncel, bağlantılar çalışıyor
- [ ] `CHANGELOG.md` güncel
