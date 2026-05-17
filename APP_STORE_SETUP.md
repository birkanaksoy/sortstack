# App Store Connect Setup Guide
**Sort & Stack — 360 GAMES**

Bu rehber, oyunu App Store'a yüklemek için gereken tüm adımları sıralı listeler.
Kod tarafında her şey hazır — burada sadece Apple Developer hesabı ve App Store Connect kurulumu var.

---

## 0. Ön şartlar

| Madde | Durum | Eylem |
|---|---|---|
| Apple Developer Program üyeliği ($99/yıl) | ⏳ | https://developer.apple.com/programs/enroll/ |
| Apple ID (kişisel veya kurumsal) | ⏳ | Yukarıda enroll esnasında |
| Türkiye banka hesabı (IBAN) | ⏳ | Apple ödemesi için (App Store satışları için) |
| Vergi formu (Türkiye için W-8BEN otomatik) | ⏳ | App Store Connect → Agreements → Tax Forms |

Apple Developer hesabı oluşana kadar buradan sonraki adımlar kilitli. Hesap onayı genelde 24-48 saat sürer.

---

## 1. App Store Connect'te yeni app oluştur

1. https://appstoreconnect.apple.com → Sign in
2. **My Apps** → **+** → **New App**
3. Formu doldur:
   - **Platforms**: iOS
   - **Name**: `Sort & Stack` (30 char limit; App Store'da görünür)
   - **Primary Language**: English (U.S.)
   - **Bundle ID**: `com.canavar.sortstack` *(önceden Developer Portal'da "App ID" olarak oluşturulmalı; aşağıda)*
   - **SKU**: `sortstack-001` (iç referans; isim kendine has)
   - **User Access**: Full Access
4. **Create**

### Bundle ID önceden oluşturulması

Eğer "Bundle ID" listesinde `com.canavar.sortstack` yoksa önce buraya gel:
1. https://developer.apple.com/account → **Certificates, Identifiers & Profiles** → **Identifiers** → **+**
2. **App IDs** → **App**
3. Description: `Sort & Stack`
4. Bundle ID: **Explicit** → `com.canavar.sortstack`
5. **Capabilities** check'le:
   - ✅ **Game Center**
   - ✅ **In-App Purchase**
   (AdMob için ekstra capability gerek yok)
6. **Continue** → **Register**

---

## 2. App Information

App Store Connect'te app sayfasında **App Information** sol menüden:

- **Category**:
  - Primary: **Games**
  - Subcategory: **Puzzle**, **Casual** (en iyi 2'si)
- **Content Rights**: "Does your app contain, display, or access third-party content?" → **No**
- **Age Rating**: aşağıda detaylı

### Age Rating

App Information → Age Rating → **Edit**. Sort & Stack için:
- Cartoon/Fantasy Violence: **None**
- Realistic Violence: **None**
- Sexual Content: **None**
- Profanity: **None**
- Alcohol/Tobacco/Drug Use: **None**
- Mature/Suggestive Themes: **None**
- Horror/Fear Themes: **None**
- Gambling and Contests: **None**
- Unrestricted Web Access: **None**
- Medical/Treatment Info: **None**

→ **Rating: 4+** ✅

---

## 3. App Privacy (Nutrition Labels)

**Apple en sıkı tarafımız bu** — yanlış doldurursan app reddedilir. Bizim toplama listemiz:

App Store Connect → **App Privacy** → **Get Started**.

### "Are you collecting data?" → **Yes**

### Veri tipleri ve amaçları:

| Data Type | Linked to User? | Tracking? | Purpose |
|---|---|---|---|
| **Device ID** (IDFA) | No | **Yes** | Third-Party Advertising |
| **Coarse Location** (IP) | No | **Yes** | Third-Party Advertising |
| **Product Interaction** (taps) | No | No | Analytics, App Functionality |
| **Gameplay Content** (level progress) | No | No | App Functionality |
| **Purchase History** | No | No | App Functionality |
| **Crash Data** | No | No | App Functionality |
| **Performance Data** | No | No | App Functionality |

**"Used for tracking"** soruları AdMob'la ilgili olanlar için **Yes**.

(Bu liste `Sources/PrivacyInfo.xcprivacy` ile birebir eşleşir.)

---

## 4. App Store Listing — URLs

App Store Connect → **App Information**:

| Field | Değer |
|---|---|
| **Support URL** | `https://birkanaksoy.github.io/sortstack/` *(veya kendi domain'in)* |
| **Marketing URL** (opsiyonel) | aynı veya pazarlama landing |
| **Privacy Policy URL** | `https://birkanaksoy.github.io/sortstack/privacy-policy.html` |

### Privacy Policy URL nasıl host edilir? (5 dakika)

**En kolay: GitHub Pages** (ücretsiz, kalıcı):

1. GitHub'da yeni repo oluştur: `sortstack-legal` (public)
2. Bilgisayarındaki bu repo klasörüne `docs/privacy-policy.html` ve `docs/terms-of-use.html` dosyalarını koy
3. Repo Settings → **Pages** → Source: `main` branch, `/ (root)`
4. URL alacaksın: `https://<username>.github.io/sortstack-legal/privacy-policy.html`

Alternatif: Netlify Drop (drag-drop), Cloudflare Pages, kendi server'ın.

---

## 5. In-App Purchases setup

App Store Connect → **In-App Purchases** → **Manage** → **+**.

5 ürün oluştur (productID'ler kod ile birebir aynı olmalı):

| Type | Product ID | Reference Name | Price |
|---|---|---|---|
| Non-Consumable | `stratum.iap.removeads` | Remove Ads | $4.99 (Tier 5) |
| Non-Consumable | `stratum.iap.starterpack` | Starter Pack | $3.99 (Tier 4) |
| Consumable | `stratum.iap.coins300` | 300 Coins | $0.99 (Tier 1) |
| Consumable | `stratum.iap.coins1000` | 1000 Coins | $1.99 (Tier 2) |
| Consumable | `stratum.iap.coins3000` | 3000 Coins | $4.99 (Tier 5) |

Her ürün için:
- **Display Name** + **Description** (en az 1 dil, English U.S.)
- **Screenshot** (opsiyonel ama önerilir — Apple review'da görünür)
- **Review notes**: "This is a virtual currency / cosmetic / ad-removal item used inside the game."

---

## 6. Game Center setup

App Store Connect → **Features** → **Game Center** → **+**.

### Leaderboards (3 tane)

| Identifier | Reference Name | Score Type | Sort |
|---|---|---|---|
| `stratum.lb.totalscore` | Highest Single-Level Score | Integer | High to Low |
| `stratum.lb.highestcombo` | Highest Combo | Integer | High to Low |
| `stratum.lb.levelscompleted` | Levels Reached | Integer | High to Low |

### Achievements (9 tane)

| Identifier | Title | Description | Points |
|---|---|---|---|
| `stratum.ach.firstpop` | First Pop | Pop your first set of blocks. | 5 |
| `stratum.ach.combo3` | Triple Threat | Hit a x3 combo. | 10 |
| `stratum.ach.combo5` | Combo Master | Hit a x5 combo. | 25 |
| `stratum.ach.level10` | Sky Done | Finish Level 10. | 10 |
| `stratum.ach.level25` | Quarter Champion | Finish Level 25. | 20 |
| `stratum.ach.level50` | Halfway Hero | Finish Level 50. | 40 |
| `stratum.ach.level100` | The Final Climb | Finish Level 100. | 100 |
| `stratum.ach.perfect10` | Sky Perfectionist | Earn 3 stars on Levels 1–10. | 30 |
| `stratum.ach.firstpurchase` | First Supporter | Make your first in-app purchase. | 10 |

Her achievement için icon yükle (512×512 PNG, sade tek-renk simge).

---

## 7. Screenshots (App Store gallery)

Apple zorunlu iOS boyutları:
- **6.9" iPhone** (iPhone 16 Pro Max): 1320×2868 — minimum 3, maksimum 10 screenshot
- **6.5" iPhone** (eski cihazlar): 1284×2778 veya 1242×2688
- **iPad Pro 13"** (eğer iPad da destekliyorsak): 2064×2752

Önerilen 5 screenshot:
1. **Splash veya hero**: "360 GAMES" reveal, "Sort, Pop, Combo!"
2. **Gameplay**: Renkli tüpler, pop anı, particle burst görünür
3. **Level Select**: 10 chapter grid, renkli tile'lar, "100 Levels"
4. **Star Milestone modal**: "100 Stars! +500 Coins"
5. **Power-ups + Boss level**: HUD'da 👑 + Hint/Boost ikonları, "Power up your moves"

Her screenshot üstüne **kısa text overlay** (caption) ekleyebilirsin:
- "Sort the Colors"
- "Build Massive Combos"
- "100 Levels of Puzzle Fun"
- "Earn Stars & Rewards"
- "Power Up Your Moves"

---

## 8. App Store Description & Keywords

### Description (max 4000 char)

```
Sort the colors. Pop the combos. Climb 100 levels of satisfying puzzle fun.

Sort & Stack is a cozy color-sort puzzle game where you drop blocks into glass tubes, group 4+ of the same color, and trigger chain reactions for huge scores.

★ FEATURES ★
• 100 hand-crafted levels across 10 themed chapters (Sky, Sunset, Forest, Lavender, Honey, Berry, Mint, Twilight, Coral, Royal)
• Boss levels every 25 levels with extra challenges
• 3 colorful power-ups: Undo, Hint, and Boost
• Daily login rewards & star milestone bonuses
• Game Center leaderboards and achievements
• Beautiful pastel visuals, satisfying animations, calming sound effects
• Play offline — no internet required
• Optional in-app purchases — Remove Ads or buy coin packs

Perfect for short breaks or long puzzle sessions. Train your brain, satisfy your sorting instinct, and chase those 3-star times.

★ HOW TO PLAY ★
1. Drag a colored piece from the queue into any tube
2. Stack 4 or more same-color blocks in a row to trigger a pop
3. Chain reactions = massive combos
4. Hit the level goal to win — fewer moves = more stars!

Sort & Stack is made by 360 GAMES.
Contact us: abirkan.aksoy@gmail.com

Privacy Policy: https://birkanaksoy.github.io/sortstack/privacy-policy.html
Terms of Use: https://birkanaksoy.github.io/sortstack/terms-of-use.html
```

### Promotional Text (max 170 char, üstte gözükür)

```
New: Watch ads to use power-ups for free, daily login rewards, and 100 levels across 10 themed chapters. Sort the colors!
```

### Keywords (max 100 char, virgülle ayır)

```
puzzle,sort,color,blocks,casual,satisfying,combo,chain,zen,brain,relax,offline,star,daily,free
```

### What's New (her versiyonda)

```
v1.0 — Welcome to Sort & Stack!
• 100 levels across 10 themed chapters
• Daily rewards & star milestones
• Game Center leaderboards
• Beautiful pastel design
Enjoy the climb!
```

---

## 9. Build & Upload

### Xcode'da:

1. **Product → Archive** (Release configuration)
2. Apple Developer hesabınla sign in
3. **Distribute App** → **App Store Connect** → **Upload**
4. Provisioning otomatik (Xcode hallediyor)
5. Apple "Processing" yapar (~15 dk)

### App Store Connect'te:

1. **TestFlight** sekmesinden build'i seç
2. Internal Testing → kendin test et
3. Build'i App Store version'a bağla:
   - **App Store** sekmesi → **+ Version** → **1.0**
   - Build seç (Apple processing tamamlandıysa görünür)

---

## 10. Submit for Review

1. Tüm bölümler tamam mı kontrol et (App Store Connect üst banner'da uyarı yoksa OK)
2. **Submit for Review** bas
3. **Export Compliance**: "Does your app use encryption?" → No (HTTPS Apple zaten OK)
4. **Content Rights**: No
5. **Advertising Identifier**: **Yes** + check "Serves advertisements within the app"

Apple review **24-72 saat** sürer. Kabul edilirse otomatik "Release" veya manuel.

---

## 11. AdMob hesabını App Store ile eşleştir (lansman sonrası)

App App Store'da yayında olduktan sonra:
1. AdMob console → **Apps** → senin app → **App settings**
2. **App store listing**: ekle → App Store URL'ini yapıştır
3. AdMob doğrulama yapar (~1-3 gün)
4. **Linked** olunca gerçek ad serving + revenue başlar

---

## 12. Apple Search Ads (opsiyonel pazarlama)

App lansmanı sonrası ilk kazançların büyük bir kısmı **organik discovery** ile gelmez — **paid acquisition** lazım:
- Apple Search Ads Basic (kolay): https://searchads.apple.com/
- $5-50/gün budget ile başla
- Targeting: "puzzle", "block puzzle", "sort puzzle" gibi yüksek-niyet anahtar kelimeler

---

## Hızlı yapılacaklar checklist

- [ ] Apple Developer Program $99 öde
- [ ] Bundle ID oluştur (Game Center + IAP capability'leri açık)
- [ ] App Store Connect'te app oluştur
- [ ] Bu repo'daki `docs/privacy-policy.html` ve `docs/terms-of-use.html`'i host et (GitHub Pages önerilir)
- [ ] App Privacy nutrition labels doldur
- [ ] 5 In-App Purchase ürünü tanımla (productID'ler kodla eşleşmeli)
- [ ] 3 Leaderboard + 9 Achievement tanımla
- [ ] 5 Screenshot hazırla + upload
- [ ] Description + Keywords + Promotional Text yaz
- [ ] Xcode Archive → App Store Connect Upload
- [ ] TestFlight'ta dene
- [ ] Submit for Review

Hazırsın! 🚀
