# Plan

Her aşama sonunda güncellenir. Yeni bir çalışma oturumu yalnızca bu dosyayı okuyarak devam edebilmelidir.

**Şu an:** Aşama 1 bitti, proje sahibinin onayı bekleniyor. Ayrıntı: [ASAMA-1.md](ASAMA-1.md)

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
- [ ] Proje sahibi planı onayladı

## Aşama 2: app-template

- [ ] Çalışan boş uygulama: ayarlar ekranı, dil ve tema seçimi
- [ ] PR kontrolü: lint, test, eksik çeviri, derleme
- [ ] Elle başlatılan sürüm akışı: dört platform paketi, SHA-256, taslak Release
- [ ] Dependabot
- [ ] `.claude/skills/yeni-uygulama/SKILL.md`
- [ ] CI yeşil, repo template olarak işaretli

## Aşama 3: PDF aracı v1.0.0

- [ ] Kapsam: [FIKIRLER.md](FIKIRLER.md#pdf-aracı)
- [ ] [Yayın kontrol listesi](STANDARTLAR.md#yayın-kontrol-listesi) tamam

## Kararlar

| Tarih | Karar | Neden |
|---|---|---|
| 2026-12-19 | Lisans GPLv3 | Kodu alıp dağıtan da kaynağını açık tutmak zorunda kalır |
| 2026-12-19 | İlk uygulama PDF aracı, uzak masaüstü sonra | Repo ve sürüm düzeni önce küçük bir uygulamayla oturacak |
| 2026-12-19 | Uzak masaüstünde elle kod paylaşımı | Projeye ait sunucu ve bakım yükü olmayacak |
