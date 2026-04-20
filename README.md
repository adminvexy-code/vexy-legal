# Vexy Legal

Vexy AI uygulamasının hukuki metinleri (Gizlilik Politikası + Kullanım Koşulları).

## Yapı

```
vexy-legal/
├── index.html          → tarayıcı diline göre otomatik yönlendirme
├── en/
│   ├── privacy.html    → Privacy Policy (EN)
│   └── terms.html      → Terms of Service (EN)
└── tr/
    ├── privacy.html    → Gizlilik Politikası (TR)
    └── terms.html      → Kullanım Koşulları (TR)
```

Her dosya tek başına çalışır (inline CSS). Üstte sarı **DRAFT / TASLAK** banner'ı var — hukukçu onayından sonra kaldırılacak.

## GitHub Pages ile yayınlama

1. GitHub'da yeni bir **public** repo oluştur: `vexy-legal`
2. Bu klasörü repo root'u olarak push et:
   ```bash
   cd "/Users/emreyakarisik/Documents/Claude/Projects/Vexy AI/vexy-legal"
   git init
   git add .
   git commit -m "Initial legal docs (draft)"
   git branch -M main
   git remote add origin git@github.com:<KULLANICI_ADI>/vexy-legal.git
   git push -u origin main
   ```
3. GitHub repo → **Settings → Pages** → Source: `Deploy from a branch` → Branch: `main`, Folder: `/ (root)` → **Save**
4. 1-2 dakika sonra yayın URL'i: `https://<KULLANICI_ADI>.github.io/vexy-legal/`
5. Test et:
   - `https://<KULLANICI_ADI>.github.io/vexy-legal/en/privacy.html`
   - `https://<KULLANICI_ADI>.github.io/vexy-legal/tr/privacy.html`

## Flutter tarafına entegrasyon

`lib/core/config/env.dart` içindeki `legalBaseUrl` değerini GitHub Pages URL'i ile güncelle:

```dart
static const String legalBaseUrl = 'https://<KULLANICI_ADI>.github.io/vexy-legal';
```

Consent ekranındaki "Oku" linkleri `url_launcher` ile `{legalBaseUrl}/{lang}/{doc}.html` adresini açar.

## Apple App Store Connect

App Store Connect → App Information → **Privacy Policy URL** alanına şunu gir:

```
https://<KULLANICI_ADI>.github.io/vexy-legal/en/privacy.html
```

## Domain hazır olduğunda

`vexy.ai` domain'i alındığında:
1. DNS → CNAME record → `<KULLANICI_ADI>.github.io`
2. GitHub Pages → Settings → Custom domain → `vexy.ai`
3. `env.dart` → `legalBaseUrl = 'https://vexy.ai/legal'` (veya direkt root)
4. App Store Connect'teki URL'i güncelle

## Hukukçu onayından sonra

1. Hukukçunun döndüğü metinleri ilgili HTML dosyalarına yerleştir
2. `<div class="draft">…</div>` bloklarını **kaldır**
3. Header'daki `Version 1.0 (draft)` → `Version 1.0` yap
4. Commit + push → otomatik yayılır

## Notlar

- Dosyalar `noindex, nofollow` — Google'da indekslenmez, sadece direkt URL ile erişilir
- Mobil uyumlu responsive CSS, Vexy markasıyla uyumlu (purple #3C3489 / #7F77DD)
- İki dil arasında cross-link var (header'daki "English →" / "Türkçe →")
