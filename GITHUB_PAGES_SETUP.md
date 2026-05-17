# GitHub Pages Setup — 5 dakika

Sort & Stack için public sayfaları (Privacy / Terms / Support / Landing) yayına almak için tam rehber.

**Sonuç:** `https://birkanaksoy.github.io/sortstack/` URL'leri çalışır, App Store Connect'e koyabilirsin.

---

## 1️⃣ GitHub'da yeni repo oluştur (2 dakika)

1. https://github.com/new aç
2. Form:
   - **Repository name**: `sortstack` *(yukarı küçük tek kelime, URL'de görünür)*
   - **Description** (opsiyonel): `Sort & Stack — public site (privacy, terms, support)`
   - **Public** seç ⚠️ (GitHub Pages ücretsiz tier sadece public repo destekler)
   - **Add a README**: **işaretleme** (zaten bizim README var)
   - **Add .gitignore**: None
   - **License**: None
3. **Create repository** bas

✅ Boş repo oluştu, URL: `https://github.com/birkanaksoy/sortstack`

---

## 2️⃣ docs/ dosyalarını repo'ya yükle (2 dakika)

İki yol var:

### Yol A — Web arayüzünden drag & drop (en kolay)

1. Yeni oluşturduğun `sortstack` repo'sunda **"uploading an existing file"** linkine bas
2. Mac'inde **Finder'da `/Users/birkanaksoy/Desktop/canavarapp/docs/`** klasörünü aç
3. İçindeki **TÜM dosyaları seç** (Cmd+A):
   - `index.html`
   - `privacy-policy.html`
   - `terms-of-use.html`
   - `support.html`
   - `README.md`
   - (Markdown dokümanları kalsın — referans olarak)
4. Bunları GitHub upload alanına **sürükle bırak**
5. Alt kısımda **commit message**: `Initial public site`
6. **Commit changes** bas

✅ Dosyalar repo'da görünür.

### Yol B — Terminal'den git push (developer'sın diye)

```bash
cd /Users/birkanaksoy/Desktop/canavarapp/docs
git init
git add .
git commit -m "Initial public site"
git branch -M main
git remote add origin https://github.com/birkanaksoy/sortstack.git
git push -u origin main
```

---

## 3️⃣ GitHub Pages'i aç (1 dakika)

1. Repo sayfasında üst menü → **Settings**
2. Sol menüde **Pages**
3. **Source** bölümü:
   - **Branch**: `main`
   - **Folder**: `/ (root)`
4. **Save** bas

⏳ 1-2 dakika bekle. Sayfa yenilenirse üstte yeşil banner:
> ✅ Your site is live at `https://birkanaksoy.github.io/sortstack/`

---

## 4️⃣ Test et (30 saniye)

Tarayıcıda aç ve URL'leri kontrol et:

| URL | Beklenen |
|---|---|
| `https://birkanaksoy.github.io/sortstack/` | Landing page — Sort & Stack tanıtım, renkli, 360 GAMES logo |
| `https://birkanaksoy.github.io/sortstack/privacy-policy.html` | Privacy Policy düz metin |
| `https://birkanaksoy.github.io/sortstack/terms-of-use.html` | Terms of Use düz metin |
| `https://birkanaksoy.github.io/sortstack/support.html` | Support + FAQ + email |

Hepsi açılıyorsa ✅. 404 alırsan 1-2 dakika daha bekle (GitHub Pages cache).

---

## 5️⃣ App Store Connect'e gir (App Store'a yüklerken)

App Store Connect → **App Information** sayfasında:

| Field | Değer |
|---|---|
| **Privacy Policy URL** | `https://birkanaksoy.github.io/sortstack/privacy-policy.html` |
| **Support URL** | `https://birkanaksoy.github.io/sortstack/support.html` |
| **Marketing URL** *(opsiyonel)* | `https://birkanaksoy.github.io/sortstack/` |

⚠️ **Privacy Policy URL** App Store onayı için **zorunlu**. Yanlış URL → app reddedilir.

---

## 🎨 İleride yeni app eklersen

Şu an `sortstack` repo'su sadece Sort & Stack için. İleride 360 GAMES'in başka uygulamaları olunca 2 seçenek:

### Seçenek A: Her app için ayrı repo
- `birkanaksoy/sortstack/`
- `birkanaksoy/wordpuzzle/`
- `birkanaksoy/matchblast/`

Her birinin kendi URL'i, kendi GitHub Pages'i. En kolay yöntem.

### Seçenek B: Tek studio repo, app'ler subfolder
- `birkanaksoy/360games/` repo
- `birkanaksoy/360games/sortstack/` → privacy, terms, support
- `birkanaksoy/360games/wordpuzzle/` → privacy, terms, support
- `birkanaksoy/360games/` root → studio landing (tüm app'leri listele)

Daha profesyonel, brand odaklı. Migration ileride kolay.

---

## Yaygın sorunlar

**"Page not found" alıyorum**
- 1-2 dakika bekle (GitHub Pages cache)
- Settings → Pages'de "Your site is live at..." görünüyor mu?
- URL'de typo var mı? (örn. `sortstack` vs `sort-stack`)

**Stiller bozuk**
- HTML dosyalarında inline `<style>` var, ayrı CSS yok. Yine de açılmıyorsa repo'da dosyaların doğru klasörde olduğunu kontrol et.

**Privacy Policy güncelleme**
- Dosyayı düzenle → commit/push
- ~1 dakika sonra canlıya çıkar
- App Store Connect'teki URL aynı kalır, içerik değişir

**Custom domain kullanmak istiyorum** (örn. `360games.com`)
- GitHub Pages **Settings → Pages → Custom domain**
- DNS provider'da CNAME record ekle
- HTTPS otomatik (Let's Encrypt)

---

## Özet checklist

- [ ] GitHub'da `sortstack` repo oluşturuldu (public)
- [ ] `docs/` klasöründeki tüm dosyalar repo'ya yüklendi
- [ ] Settings → Pages → main branch + root klasör aktif
- [ ] URL'ler tarayıcıda açılıyor (4 sayfa)
- [ ] App Store Connect'e Privacy Policy URL + Support URL eklendi

Hazır! 🚀
