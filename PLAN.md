# Plan

Her aşama sonunda güncellenir. Yeni bir çalışma oturumu yalnızca bu dosyayı okuyarak devam edebilmelidir.

**Şu an:** Kıyas yayında (Worker ve Pages). 11 firmadan fiyat okunuyor, 4'ünde ek sürücü ve güvence ücretleri de var. Son kullanıcı denetimi bitti. Sıradaki: proje sahibi TR ve EN metinleri okusun. Kesit'te 1.1.0'dan uygulama içi güncellemenin elle denemesi hâlâ bekliyor.

## Aşama 0: Organization temeli

- [x] Tanıtım, katkı rehberi, güvenlik ve davranış kuralları
- [x] Issue ve pull request şablonları
- [x] Standartlar ve fikir listesi
- [x] `app-template` için belge iskeleti

## Aşama 1: Araştırma ve plan (kod yazılmaz)

- [x] Dört platformu tek kod tabanından üreten seçenekler karşılaştırıldı (en az Flutter ve Tauri 2). Ölçütler sırasıyla: dört platform desteği, kurulum dosyası boyutu, performans, bakım kolaylığı
- [x] GitHub Actions'ın public repolardaki runner ve ücret koşulları doğrulandı
- [x] Android geliştirici doğrulama kuralları doğrulandı
- [x] PDF aracı için 3 isim önerildi, aynı adlı bilinen proje olup olmadığına bakıldı
- [x] Klasör ağacı, özellik listesi ve riskler yazıldı
- [x] Proje sahibi planı onayladı

## Aşama 2: app-template

- [x] Çalışan boş uygulama: ayarlar ekranı, dil ve tema seçimi
- [x] PR kontrolü: lint, test, eksik çeviri, derleme
- [ ] Elle başlatılan sürüm akışı: dört platform paketi, SHA-256, taslak Release (yazıldı ve main'de; ilk çalıştırma Kesit'te)
- [x] Dependabot
- [x] `.claude/skills/yeni-uygulama/SKILL.md`
- [ ] CI yeşil ([#1](https://github.com/nosub-apps/app-template/pull/1) birleşti), repo template olarak işaretli (proje sahibi; oturumun ayar yetkisi yok)

## Aşama 3: PDF aracı v1.0.0

- [ ] Kapsam: [FIKIRLER.md](FIKIRLER.md#pdf-aracı)
- [ ] [Yayın kontrol listesi](STANDARTLAR.md#yayın-kontrol-listesi) tamam

## Aşama 4: Kesit 1.1.0

- [ ] Kurulum paketleri: Windows kurulum programı (Inno Setup), macOS `.dmg`, Linux AppImage (CI'da üretiliyor, [kesit#12](https://github.com/nosub-apps/kesit/pull/12); elle kurulum denemesi bekliyor)
- [ ] Uygulama içi güncelleme: Ayarlar'da "Yeni sürümleri denetle" (ilk açılışta sorulur, varsayılan kapalı); açıksa yalnızca `api.github.com`'a son sürüm sorulur, README Gizlilik'te yazar. Yeni sürümde bant ve Güncelle düğmesi: Android APK indirip kurulumu başlatır (INTERNET ve paket kurma izni), Windows kurulum programını indirip çalıştırır, macOS/Linux indirme sayfasını açar. İndirilen dosya SHA256SUMS ile doğrulanır. Yazıldı, [kesit#13](https://github.com/nosub-apps/kesit/pull/13); Android ve Windows kurulumu yayımlanmış iki sürümle elle denenecek.
- [x] Sürüm akışı notu CHANGELOG'dan iki dilde üretsin ([kesit#14](https://github.com/nosub-apps/kesit/pull/14))
- [x] APK'yı işlemci türüne göre böl; genel APK da kalıyor, güncelleme işlemciye uyanı seçiyor ([kesit#14](https://github.com/nosub-apps/kesit/pull/14))

## Aşama 5: Kesit 1.2.0

- [x] Eklenen dosyaların çubuğu; ada tıklayınca sayfalar tek karta toplanır. Kart, dosyanın ilk ve son sayfası arasını kapsar; araya konan başka dosya sayfaları kartla taşınır, iç içe dosyalarda önce başlayan dıştadır ([kesit#16](https://github.com/nosub-apps/kesit/pull/16))
- [x] Önizlemede tekerlekle imleç noktasına yakınlaştırma, sürükleyerek/ok tuşlarıyla gezinme, Page Up/Down, çift tıklama ([kesit#16](https://github.com/nosub-apps/kesit/pull/16))
- [x] 1.2.0 yayımlandı (2026-12-20), README ekran görüntüleri yenilendi ([kesit#18](https://github.com/nosub-apps/kesit/pull/18))
- [ ] 1.1.0'dan uygulama içi güncelleme Android ve Windows'ta elle denenir (proje sahibi)

## Aşama 6: Kıyas 0.1.0 (araç kiralama karşılaştırma sitesi)

- [x] Repo [nosub-apps/kiyas](https://github.com/nosub-apps/kiyas): CLAUDE.md, GPLv3, Dependabot, CI, dağıtım iş akışı
- [x] Sixt, Europcar, Enterprise ve Hertz arama akışları gerçek isteklerle çözüldü, ayrıştırıcılar kayıtlı yanıtlarla test edildi
- [x] Site: arama, süzme, sıralama, koşullar (depozito, muafiyet, yaş, ehliyet yılı, km), TR/EN, Açık/Koyu/Sistem
- [x] `wrangler dev` ve Playwright ile uçtan uca denendi
- [x] Cloudflare hesabı, `CLOUDFLARE_API_TOKEN` ve `CLOUDFLARE_ACCOUNT_ID` secret'ları, Pages kaynağı GitHub Actions (proje sahibi)
- [x] Şube seçimi: şehir, havalimanı, şehirdeki bütün şubeler ya da tek tek şubeler (362 şube); sürücü yaşı, ehliyet süresi; fiyat, depozito, km ve şube filtreleri; araç fotoğrafı ve aşan km ücreti
- [x] Garenta: fiyatı okunamıyor (API betik isteklerini engelliyor), aynı aramayı Garenta'da açan bağlantı var
- [x] Yeni firmalar canlıda denendi: Ziraat Filo, WindyCar, Praticar, Green Motion, Auto Home, Zenta Mobility, Pandora (513 şube). Rentgo doğrulama sayfası veriyor, bağlantı. Everyday'in resmî sitesi bulunamadı
- [x] Vites seçimi arama formunda, filtre paneli kendi içinde kayar, takvim ve tarih biçimi dile uyar
- [x] Avis ve Budget: fiyat okunamıyor (doğrulama sayfası), arama bağlantısı da kurulamıyor: arama Avis sayfasındaki betikten oturuma bağlı doğrulama alanıyla gönderiliyor, sonuç adresini sunucu üretiyor. Sitelerine bağlantı veriliyor
- [x] Gar, AVM ve semtler: birden çok firmanın şubesi olan her nokta tek seçenek (44 nokta)
- [x] Ek sürücü, genç sürücü ve ek güvence ücretleri: Ziraat Filo, Green Motion, Auto Home, Zenta Mobility. Araç seçilince açılan sayfadan okunur, rezervasyon oluşmaz. Sixt'te her araç için ayrı sayfa gerekiyor (araç başına ~3 sn), Europcar sepete ekleyince, Praticar kiralama kaydı açınca gösteriyor; bunlar okunmuyor
- [x] Son kullanıcı denetimi: 375 px mobil, 2 dil × 2 tema, axe taraması temiz, sunucuya ulaşılamama ve boş arama durumları, site simgesi; 11 firma 2026-12-23'te canlı denendi (Sixt Ocak iadelerine fiyat vermiyor)
- [ ] Türkçe ve İngilizce metinler bir insan tarafından okunur (proje sahibi)

## Kararlar

| Tarih | Karar | Neden |
|---|---|---|
| 2026-12-19 | Lisans GPLv3 | Kodu alıp dağıtan da kaynağını açık tutmak zorunda kalır |
| 2026-12-19 | İlk uygulama PDF aracı, uzak masaüstü sonra | Repo ve sürüm düzeni önce küçük bir uygulamayla oturacak |
| 2026-12-19 | Flutter, ilk uygulamanın adı Kesit | Android en olgun hedef; ASAMA-1.md |
| 2026-12-19 | PDF kütüphanesi pdfrx (PDFium) | MIT/BSD, dört platform, Linux denemesi geçti |
| 2026-12-19 | Ayar saklama shared_preferences | Flutter ekibinin BSD paketi, yalnızca cihazda |
| 2026-12-19 | Android tam hesap ücreti şimdilik yok | Karar ilk APK yayınından önce |
| 2026-12-19 | 1.0.0 zip ile çıkar, kurulum paketleri 1.1.0'da | Yeni araçlar denenmeden sürüme girmesin |
| 2026-12-19 | Uygulama içi güncelleme 1.1.0'da, isteğe bağlı | Standart 2: ağ bağlantısı yalnızca kullanıcı açarsa ve README'de yazılı |
| 2026-12-19 | Güncelleme için crypto, url_launcher, path_provider doğrudan bağımlılık | Zaten dolaylı olarak uygulamadaydı; BSD-3 |
| 2026-12-19 | Uzak masaüstünde elle kod paylaşımı | Projeye ait sunucu ve bakım yükü olmayacak |
| 2026-12-20 | Toplanan kart dosyanın ilk ve son sayfası arasını kapsar | Araya konan sayfa kartla taşınır; çıktı her zaman görünen sırayı izler |
| 2026-12-20 | Kıyas web sitesi: Vite + TypeScript, GitHub Pages; fiyatlar Cloudflare Worker'da | Uygulama paketi gerekmez; Worker ücretsiz katmanda ve yalnızca arama gelince çalışır |
| 2026-12-20 | Kıyas'ta herkese açık en düşük fiyat gösterilir | Kart, üyelik ve kampanya kodu indirimleri giriş gerektirir ve kişiye özeldir |
| 2026-12-20 | Kıyas `main`'e doğrudan push'lanır | Proje sahibinin isteği |
| 2026-12-20 | Garenta, Avis, Budget'ın bot koruması aşılmaz | Firmanın erişim kuralı; Garenta'ya arama bağlantısı, diğerlerine site bağlantısı verilir |
| 2026-12-20 | Pandora'nın avro fiyatı TCMB döviz satış kuruyla TL'ye çevrilir, avro fiyatı kartta yazar | Site yalnızca avro veriyor; sıralama tek para biriminde olmalı |
| 2026-12-23 | Kıyas'ta ek ücretler yalnızca firmada kayıt açmayan adımlardan okunur | Europcar sepeti ve Praticar kiralama isteği firmada kayıt oluşturur |
| 2026-12-20 | Kıyas'ta tek aramada en fazla 25 şube | Fiyat sunucusunun ücretsiz katmanı ve bekleme süresi |
