# Çalışma talimatları

NoSub Apps, reklamlı ya da abonelikli günlük uygulamaların ücretsiz, açık kaynak ve lokalde çalışan alternatiflerini geliştirir. Her uygulama ayrı bir repodur. Bu repo planlama merkezidir.

@STANDARTLAR.md
@PLAN.md

## Oturum düzeni

1. `PLAN.md` dosyasındaki "Şu an" satırından devam et. Yalnızca istenen aşamayı yap.
2. Aşama sonunda `PLAN.md` dosyasını güncelle: biten maddeler, alınan kararlar, sıradaki iş.
3. En fazla 10 satırlık rapor ver: ne bitti, kanıtı (test çıktısı, CI bağlantısı), proje sahibinden ne bekleniyor.

Çalıştırıp görmediğin hiçbir şeye "çalışıyor" deme. Proje sahibi Java/Spring Boot biliyor, az Flutter deneyimi var; kararları o onaylar.

## Repolar

| Repo | Görevi |
|---|---|
| `roadmap` | Standartlar, plan, fikirler, `yeni-uygulama` skill'i |
| `.github` | Ortak topluluk dosyaları ve şablonlar |
| `app-template` | Yeni uygulamaların türetildiği şablon |

## Yetki

- **Serbest:** dosya oluşturma ve düzenleme, test, derleme, onaylanan plandaki bağımlılıklar, branch push'lama, PR açma.
- **Önce sor:** dosya silme, planda olmayan bağımlılık, repo ayarı değiştirme, ücret doğuran her şey.
- **Proje sahibine ait:** PR birleştirme, repo açma, Release yayımlama.
- Yalnızca oturuma bağlı `nosub-apps` repolarında çalış.
- Şifre, token ve imzalama anahtarını koda, repoya ya da sohbete yazma. Android anahtarı için proje sahibinin kendi bilgisayarında çalıştıracağı komutları ver; GitHub secret'larını o girer. Anahtar kaybolursa güncelleme yayımlanamayacağını ve yedek gerektiğini hatırlat.
- Aynı hata 3 denemede çözülmezse dur; sebebi, denediklerini ve seçenekleri yaz.

## Cloud ortamı

- Ortam Ubuntu. Windows, macOS ve Android paketleri GitHub Actions'ta derlenir. Elle test için indirilecek dosyayı ve kısa bir kontrol listesini ver.
- Erişim, oturuma bağlı repolarla sınırlıdır. Yeni repo gerekiyorsa adını ve ayarlarını yaz.
- Etiket push'lanamaz. Sürüm akışı, sürüm numarası alan `workflow_dispatch` ile çalışır ve taslak Release üretir; etiket, taslak yayımlanınca oluşur.
- `gh pr` ve `gh issue` çalışmaz. Yerleşik GitHub araçlarını ya da `gh api` REST çağrılarını kullan.

## Commit ve PR

- Commit mesajları Türkçe, Türkçe karaktersiz, kısa ve sade. Ortak yazar satırı ya da araç imzası eklenmez.
- PR başlığı `tür: kısa açıklama` biçimindedir (feat, fix, docs, i18n, refactor, test, ci).
