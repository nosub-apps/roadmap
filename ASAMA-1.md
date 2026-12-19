# Aşama 1: Araştırma ve plan

Tarih: 2026-12-19. Kaynaklar en altta. 2026-12-19'da onaylandı: Flutter, Kesit.

## 1. Çatı karşılaştırması

| Ölçüt | Flutter | Tauri 2 |
|---|---|---|
| Dört platform | Windows, macOS, Linux, Android kararlı; Android en olgun hedef | Masaüstü olgun; Android çalışıyor ama daha genç |
| Kurulum boyutu | Masaüstünde birkaç on MB, APK ~10-20 MB | Masaüstünde 1-10 MB (sistem WebView'i kullanır) |
| Performans | Kendi çizim motoru, her platformda aynı görünüm | Sistem WebView'ine bağlı; Linux'ta WebKitGTK farkları olabilir |
| Bakım | Tek dil (Dart), tek arayüz katmanı, test araçları hazır | İki dil (Rust + JS/TS), WebView farklarını izlemek gerekir |
| PDF işleme | `pdfrx` (PDFium, BSD/MIT) önizleme; düzenleme için `qpdf` gibi yerel kütüphane gerekebilir | Rust'ta `lopdf` (MIT) ile tamamen cihazda |

**Öneri: Flutter.** İlk ölçüt dört platform; Android'de Tauri daha az olgun. Boyut farkı Tauri lehine, ama sırada daha düşük. Java bilgisi Dart'a daha kolay aktarılır. PDF düzenleme kütüphanesi Aşama 2'de lisansı (GPLv3 uyumu) ve gerçek APK boyutu ölçülerek kesinleşir.

## 2. GitHub Actions

- Public repolarda standart GitHub runner'ları (Linux, Windows, macOS) ücretsiz. 1 Ocak 2026 fiyat indirimi yalnızca private repoları ilgilendiriyor.
- Private repolar için duyurulan self-hosted ücreti ertelendi; bizi etkilemiyor.
- Sonuç: tüm repolar public kaldıkça ücret yok. Repo private yapılırsa önce sorulur.

## 3. Android geliştirici doğrulaması

- Doğrulama Mart 2026'da açıldı. 30 Eylül 2026'dan beri Brezilya, Endonezya, Singapur ve Tayland'da zorunlu; 2027'de tüm sertifikalı cihazlara yayılacak.
- Doğrulanmamış geliştiricinin APK'sı için "gelişmiş akış" (ek onay adımları) Ağustos 2026'dan beri var; ADB ile kurulum muaf.
- Ücretsiz "sınırlı dağıtım" hesabı en fazla **50** cihaza izin veriyor ve kimlik istemiyor (resmi sayfa, 2026-12-19: developer.android.com/developer-verification/guides/limited-distribution; ilk taslaktaki 20 yanlıştı); herkese dağıtım için tam hesap tek seferlik 25 USD ve kimlik doğrulaması istiyor.
- **Karar:** şimdilik ödeme yok; tam hesap kararı ilk APK yayınından önce verilecek. Açılmazsa README'de gelişmiş akış anlatılır.

## 4. PDF aracı için isim

| İsim | GitHub araması | Not |
|---|---|---|
| **Kesit** | `kesit-pdf` adında repo yok | Türkçe, kısa; İngilizce okunuşu da kolay |
| Folyo | 93 repo, hepsi küçük (0 yıldız) | Bilinen PDF projesi yok ama yaygın kelime |
| Pagewright | 39 repo, biri 12 yıldızlı | Çakışma riski var, önerilmez |

Öneri: **Kesit**. Yalnızca GitHub'a bakıldı; marka ve mağaza araması proje sahibine kalır.

## 5. Klasör ağacı (Flutter)

```
lib/
  app/            uygulama girişi, yönlendirme
  settings/       dil ve tema seçimi, cihazda saklama
  theme/          tek tema dosyası (açık, koyu)
  pdf/
    domain/       birleştir, böl, sırala, döndür, sil (arayüzsüz, test edilir)
    data/         PDF kütüphanesi bağlantısı, dosya okuma/yazma
    ui/           ekranlar ve bileşenler
l10n/             app_tr.arb, app_en.arb
test/             lib ile aynı düzen
.github/workflows pr.yml, release.yml
```

## 6. Özellik listesi (v1.0.0)

- Birleştirme, bölme, sayfa sıralama, döndürme, silme
- Sonuç yeni dosyaya yazılır; kaynak dosyaya dokunulmaz
- Şifreli, bozuk, çok büyük dosyada anlaşılır hata
- Türkçe/İngilizce, Açık/Koyu/Sistem, hiç ağ izni yok (Android manifestinde de)

## 7. Riskler

| Risk | Etki | Önlem |
|---|---|---|
| GPLv3 uyumlu, dört platformda çalışan PDF düzenleme kütüphanesi | Yüksek | Aşama 2 başında küçük deneme ve lisans tablosu |
| Android doğrulaması 2027'de herkese yayılıyor | Orta | Hesap kararı; README'de kurulum yolu |
| macOS ve Windows imzasız uygulama uyarıları | Orta | README'de neden ve SHA-256 doğrulaması |
| Android imzalama anahtarı kaybı | Yüksek | Anahtar proje sahibinde, yedeği şart |
| Büyük PDF'lerde bellek | Orta | Sayfa sayısı/boyut sınırı ve testi |
| Elle test edilemeyen platformlar | Düşük | Sürüm notunda "elle test edilmedi" |

## Kaynaklar

- https://github.com/resources/insights/2026-pricing-changes-for-github-actions
- https://blog.github.com/changelog/2025-12-16-coming-soon-simpler-pricing-and-a-better-experience-for-github-actions/
- https://median.co/blog/android-developer-verification-2026
- https://bayton.org/blog/2025/08/google-play-developer-verification/
- https://medium.com/andamp/tauri-v2-one-codebase-4-all-909a07e9c827
- https://blog.codercops.com/blog/tauri-2-desktop-mobile-apps-rust-web-2026

## PDF kütüphanesi denemesi (Aşama 2 başı)

`pdfrx_engine` 0.10.7 (MIT) + `pdfium_dart` 0.4.4 (MIT) + PDFium (BSD-3): üçü de GPLv3 ile uyumlu. PDFium derleme anında GitHub'dan indirilir; uygulama çalışırken ağ kullanmaz (`http` yalnızca kullanmayacağımız `openUri` içindir).

Linux'ta denendi ve pypdf ile doğrulandı: iki dosya birleştirildi, sıralandı, bir sayfa 90° döndürüldü, bir sayfa silindi, bir sayfa ayrı dosyaya bölündü. Şifreli dosya `PdfPasswordException`, bozuk dosya `PdfException` verdi, çökme yok. Windows, macOS ve Android'de bu işlemler henüz denenmedi; pdfrx bu platformları destekliyor, Kesit'in CI'ında doğrulanacak.
