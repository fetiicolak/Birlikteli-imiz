# CLAUDE.md

Bu dosya, bu depoda çalışan Claude Code için rehberdir.

## Proje

**Birlikteliğimiz** — kişisel bir ilişki sayacı. Tek dosyalık, bağımlılıksız bir
PWA (Progressive Web App). GitHub Pages üzerinden yayınlanır:
`https://github.com/fetiicolak/Birlikteli-imiz`

Build adımı, paket yöneticisi, test altyapısı **yoktur**. `index.html` tarayıcıda
doğrudan açılır; `npm`, `vite`, bundler vb. eklemeyin.

## Dosya Yapısı

```
index.html      ← TÜM uygulama (HTML + CSS + JS tek dosyada)
photos.json     ← arka plan fotoğraf listesi (uygulama runtime'da fetch eder)
bg*.jpg         ← arka plan fotoğrafları
favicon.*       ← ikonlar (favicon.svg ~3.5 MB, dokunmayın)
apple-touch-icon.png, web-app-manifest-192x192.png, web-app-manifest-512x512.png
README.md       ← son kullanıcı (proje sahibi) için kullanım notları
```

## Mimari Notlar

`index.html` içindeki JS tek bir `<script>` bloğu, modül yok, global scope.
Önemli parçalar:

- **Kullanıcı ayarları bloğu** (dosyanın script başı): `BASLANGIC_TARIHI`,
  `OZEL_GUNLER`, `AY_DONUMU_AKTIF`, `UYARI_ESIGI_GUN`, `FALLBACK_BG`.
  Kişisel değerler burada; davranış değişikliği isteniyorsa önce buraya bakın.
- **`setBg()`** — `photos.json?v=<timestamp>` ile fetch eder, listeden rastgele
  bir fotoğraf seçip hem `#bgLayer` (Ken Burns animasyonu) hem `#desktopBg`
  (bulanık masaüstü fonu) için uygular. Fetch başarısızsa `FALLBACK_BG` gradyanı.
- **`timeDiff(from, to)`** — yıl/ay/gün'ü takvim aritmetiğiyle, saat/dk/sn'yi
  ms bazında hesaplar. Başlangıç saati (17:15) gün hesabında dikkate alınır.
- **`tumAktifOzelGunler()`** — `UYARI_ESIGI_GUN` içindeki tüm özel günleri ve
  otomatik hesaplanan ay dönümlerini toplar, yakınlığa göre sıralar.
  Aynı anda birden fazla varsa 5 saniyede bir sırayla gösterilir
  (`_aktifMesajlar` / `_mesajIndex`).
- **`tick()`** — saniyede bir çalışır; ana sayacı, canlı sayaç satırını ve
  özel gün barını günceller.
- **PWA manifest** — ayrı dosya değil; `<head>` içinde JS ile Blob URL olarak
  üretilip `<link rel="manifest">` olarak enjekte edilir.
- **Otomatik güncelleme** — Service Worker yok. Bunun yerine IIFE her 30 saniyede
  `index.html`'e `HEAD` isteği atıp `Last-Modified`/`ETag` değişimini izler,
  değiştiyse `location.reload()` yapar. Böylece push sonrası PWA kendini yeniler.

### Responsive davranış

- `min-width: 600px` → masaüstü: bulanık tam ekran fon + ortada 390×844 telefon
  çerçevesi (`.phone-frame`).
- `max-width: 599px` → mobil: `.phone-frame` `100vw`/`100dvh`, çerçevesiz.

## Çalışma Kuralları

- **Fotoğraf ekleme/çıkarma yalnızca `photos.json` üzerinden yapılır.**
  Dosyayı klasöre koy → adını `photos.json`'a ekle. `index.html` değişmez.
  (Not: `bg12`/`bg13` listede yok, dosyaları da yok — numaralar sıralı değil,
  normaldir.)
- Türkçe metinler kullanıcıya görünür; ton samimi/sevgi dolu. Mesaj metinlerini
  değiştirirken bu tonu koruyun ("… kutlu olsun, Nicelerimize! 💕").
- Kod yorumları ve değişken adları Türkçe. Yeni kod yazarken aynı dili sürdürün.
- CSS'te renk/gölge sabitleri `:root` değişkenlerinde (`--accent`, `--shadow-text`
  vb.); yeni sabit rengi doğrudan gömmek yerine oraya ekleyin.
- Yeni dosya/bağımlılık eklemeden, mevcut tek dosya yapısını bozmadan çalışın.

## Test / Doğrulama

Otomatik test yok. Değişiklikten sonra doğrulama yolu:
`index.html`'i tarayıcıda açıp sayacın aktığını, arka planın yüklendiğini ve
(varsa) özel gün barının doğru metni gösterdiğini kontrol etmek.
Tarih mantığını denemek için `BASLANGIC_TARIHI`'ni geçici değiştirmek yerine
konsolda `tumAktifOzelGunler()` çağırmak yeterli.

## Git

- Ana dal: `main`. GitHub Pages `main / root` üzerinden yayında — **`main`'e push
  = canlı yayın**. Push etmeden önce kullanıcı onayı alın.
- `.serena/` (araç klasörü) takip edilmemeli; commit'e dahil etmeyin.
- Commit mesajları Türkçe ve kısa (örn. "fotoğraf güncellemesi").
