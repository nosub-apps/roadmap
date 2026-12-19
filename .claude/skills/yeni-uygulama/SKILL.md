---
name: yeni-uygulama
description: NoSub Apps icin app-template'ten yeni uygulama reposu hazirlarken kullanilir. Repo adini, uygulama kimligini, README'leri ve dil dosyalarini sablondan uygulamaya cevirir.
---

# Yeni uygulama

Repo açmak proje sahibine aittir. Önce ona şunları yaz ve onay bekle:

- Repo adı (küçük harf, tire ile: `kesit`)
- Ayarlar: public, "Use this template" ile `nosub-apps/app-template`'ten, Issues açık, Wiki kapalı
- Android uygulama kimliği: `io.github.nosubapps.<ad>` (yayımlandıktan sonra değişmez)

Repo oturuma bağlandıktan sonra:

1. `nosub_app` geçen her yeri yeni pakete çevir: `pubspec.yaml` (`name`), `release.yml` (`APP_NAME`), `android/app/build.gradle.kts` (`namespace`, `applicationId`), Android `MainActivity` paket yolu, `linux/CMakeLists.txt` (`BINARY_NAME`, `APPLICATION_ID`), `macos/Runner/Configs/AppInfo.xcconfig`, `windows/runner/Runner.rc` ve `main.cpp`. Sonra `grep -rn nosub_app .` boş dönmeli (`build/` hariç).
2. `lib/l10n/app_tr.arb` ve `app_en.arb` içinde `appTitle`'ı ve `homeEmpty`'i uygulamaya göre yaz.
3. `README.md` ve `README.en.md`'de `UYGULAMA_ADI`, `REPO_ADI` ve köşeli parantezli notları doldur; şablon yorumunu sil.
4. `CLAUDE.md`'de "Bu uygulama" bölümünü doldur.
5. `CHANGELOG.md`'yi boş "Yayımlanmadı" bölümüyle bırak.
6. Çalıştır ve çıktısını rapora koy: `./scripts/check_translations.sh && flutter analyze && flutter test`.
7. Branch'e push'la, `feat: <ad> iskeleti` başlıklı PR aç, CI'ın yeşil olduğunu kontrol et.

Uygulamanın işi ağ gerektiriyorsa Android `main/AndroidManifest.xml`'e `INTERNET` izni ekleme kararını proje sahibine sor ve README'nin Gizlilik bölümüne yaz.

Proje sahibine hatırlat: Android imza anahtarını kendi bilgisayarında üretmeli ve dört secret'ı repoya girmeli (`README`, "Sürüm yayımlama"). Anahtar kaybolursa güncelleme yayımlanamaz; yedek şart. Anahtar üretme komutu:

```bash
keytool -genkeypair -v -keystore kesit-release.jks -keyalg RSA -keysize 4096 -validity 10000 -alias kesit
```
