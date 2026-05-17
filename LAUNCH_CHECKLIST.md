# 🚀 Launch Checklist — Sort & Stack

Lansman öncesi son kontrol. Her madde **YEŞİL** olduğunda App Store'a submit edebilirsin.

## 🟢 KOD TARAFI (HAZIR)

- [x] Core gameplay (drag-drop, pop, combo, chain reaction)
- [x] 100 procedural level + 10 chapter
- [x] Power-ups (Undo, Hint, Boost) + coin economy
- [x] Ad fallback (coin yetersizken Watch Ad veya IAP)
- [x] Daily login reward + streak system
- [x] Star milestone rewards (25/50/100/200/300⭐)
- [x] Best score tracking + NEW HIGH SCORE / FIRST WIN badge
- [x] Boss level intro banner (Level 25/50/75/100)
- [x] Chapter intro banner (yeni chapter girişinde)
- [x] Tutorial Level 1 (pre-seeded board + forced first piece)
- [x] Game Over → Continue (Watch Ad) → REVIVED akışı
- [x] Synthesized SFX library (12 sound) + haptic + music
- [x] All animations (particle, screen shake, confetti, coin flight, vs.)
- [x] App Icon (3-blok tasarımı, tüm boyutlar)
- [x] Splash screen (360 GAMES color pop morph)
- [x] Tutorial onboarding card
- [x] Settings (sound/haptic/music + GC + help + legal)
- [x] Help / FAQ
- [x] Privacy Policy + Terms of Use (in-app)
- [x] Game Center (auth + leaderboards + 9 achievements)
- [x] StoreKit2 (gerçek API, productID'ler hazır)
- [x] AdMob production IDs aktif
- [x] UMP consent flow (GDPR/CCPA)
- [x] App Tracking Transparency prompt
- [x] PrivacyInfo.xcprivacy (Apple privacy manifest)
- [x] 113 SKAdNetwork ID
- [x] Toast system (success/error/info feedback)
- [x] Share sheet (Level Complete sonrası)
- [x] Rate the App prompt (Level 3/10/25/60'ta)
- [x] Chapter unlock celebration
- [x] Restart simulator = progress persist (UserDefaults)

---

## 🟡 KOD TARAFI (OPSİYONEL/İLERİDE)

- [ ] Localization katmanı (Localizable.strings) — şu an EN hardcoded
- [ ] Interstitial ad gerçekten oyuna entegre (kod hazır, tetiklenmiyor — örn. her 3 level'da 1)
- [ ] Crashlytics / Firebase Analytics
- [ ] Cloud save (iCloud) — şu an sadece local
- [ ] Pause menu — şu an Settings dolaylı
- [ ] Cosmetic store (block/tube/background skinleri)
- [ ] Daily challenge (özel level seti, retention için)
- [ ] Yeni mekanikler (bomba blok, joker, kilitli tüp)
- [ ] iPad layout optimizasyonu

---

## 🔴 LANSMAN ÖNCESİ ZORUNLU (SEN YAPACAKSIN)

### Apple Developer
- [ ] Apple Developer Program kaydı ($99/yıl)
- [ ] Bundle ID Developer Portal'da: `com.canavar.sortstack`
- [ ] Capabilities açık: Game Center, In-App Purchase

### App Store Connect
- [ ] App oluştur (Name, Bundle ID, SKU)
- [ ] App Information (Category: Games > Puzzle/Casual)
- [ ] Age Rating: 4+
- [ ] App Privacy nutrition labels doldur (bkz. `APP_STORE_SETUP.md` §3)
- [ ] **Support URL** ekle (zorunlu)
- [ ] **Privacy Policy URL** ekle (zorunlu) — `docs/privacy-policy.html` host et
- [ ] **Marketing URL** ekle (opsiyonel)

### Legal docs hosting
- [ ] `docs/privacy-policy.html` host et (GitHub Pages önerilir)
- [ ] `docs/terms-of-use.html` host et
- [ ] `abirkan.aksoy@gmail.com` yerine gerçek email koy
- [ ] URL'leri App Store Connect'e ekle

### In-App Purchases (App Store Connect'te tanımla — productID'ler kodla aynı)
- [ ] `stratum.iap.removeads` — Non-Consumable, $4.99
- [ ] `stratum.iap.starterpack` — Non-Consumable, $3.99
- [ ] `stratum.iap.coins300` — Consumable, $0.99
- [ ] `stratum.iap.coins1000` — Consumable, $1.99
- [ ] `stratum.iap.coins3000` — Consumable, $4.99

### Game Center (App Store Connect'te tanımla — ID'ler kodla aynı)
- [ ] Leaderboard: `stratum.lb.totalscore`
- [ ] Leaderboard: `stratum.lb.highestcombo`
- [ ] Leaderboard: `stratum.lb.levelscompleted`
- [ ] 9 Achievement (bkz. `APP_STORE_SETUP.md` §6 tablosu)

### AdMob
- [ ] AdMob hesabı oluştur ✅ (yapıldı)
- [ ] App ekle + Ad unit'ler ✅ (yapıldı, ID'ler kodda)
- [ ] **Test device kaydet** (gerçek iPhone'da çalıştırıp UUID'yi AdMob console'a ekle)
- [ ] GDPR consent message yarat (AdMob console → Privacy & messaging)
- [ ] Lansman sonrası: AdMob'a App Store URL ekle (1-3 gün doğrulama)
- [ ] Lansman sonrası: ödeme bilgileri (banka hesabı, vergi formu)

### App Store materials
- [ ] **5 screenshot** (1320×2868) hazırla (bkz. `APP_STORE_SETUP.md` §7)
- [ ] App Store **Description** (4000 char) yaz
- [ ] **Promotional Text** (170 char)
- [ ] **Keywords** (100 char)
- [ ] **What's New** (her versiyon için)

### Build & submit
- [ ] Xcode → Product → Archive (Release config)
- [ ] Upload to App Store Connect
- [ ] TestFlight'ta internal test (kendi cihazında)
- [ ] App Store version oluştur (v1.0) + build bağla
- [ ] **Submit for Review**
- [ ] Apple review onayı (24-72 saat)

---

## 🟢 LANSMAN SONRASI

- [ ] Marketing: Apple Search Ads veya organic discovery
- [ ] AdMob revenue tracking dashboard
- [ ] Daily active users monitor (Game Center built-in veya Firebase)
- [ ] App Store reviews + ratings — yanıt ver
- [ ] Update planı: v1.1 ne içerecek? (örn. localization, yeni mekanik)
- [ ] $100 revenue threshold'a ulaşınca AdMob ödeme bilgileri tamamla

---

## Acil sorulara cevaplar

**Apple Developer hesabı zorunlu mu?**
Evet. $99/yıl. AdMob için bile bağlantı için lazım.

**TestFlight kaç kişi destekler?**
İnternal: 100 tester (Apple ID gerekli)
External: 10,000 tester (public link ile)

**Apple review red sebepleri (en sık):**
1. Privacy Policy URL ulaşılmıyor (404, hosting hatası)
2. App Privacy nutrition labels eksik/yanlış
3. In-app purchase Receipt validation yapmıyor (StoreKit2'de otomatik OK)
4. ATT prompt eksik (bizimde var ✅)
5. Crash on launch

**Reklamlar lansman gününde çalışır mı?**
Genelde **HAYIR** — AdMob "app review" yapar (1-3 gün). Bu süreçte test ad'ler dolaşır, gerçek ad'ler bekleyişte. Sabret, 2-3 gün sonra revenue başlar.

**İlk ne kadar kazanırım?**
Tamamen değişken. ABD/EU oyuncularda CPM (1000 gösterim başına) ~$3-15, Türkiye'de daha düşük.
Casual puzzle ortalama: $0.05-0.15 ARPDAU (kullanıcı başına günlük gelir).
1000 daily active user → günde ~$50-150.

Bol şans! 🎮
