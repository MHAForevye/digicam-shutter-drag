# Shutter Drag

2000'lerin başındaki Y2K / CCD kompakt dijital kameraların loş ortamlardaki **hareket kayması (shutter drag)** estetiğini tarayıcıda gerçek zamanlı simüle eden kamera uygulaması. Tek dosya (`index.html`), derleme veya bağımlılık yok.

## GitHub Pages ile yayınlama

1. Bu klasördeki dosyaları (`index.html`, `README.md`, `.nojekyll`) yeni bir GitHub deposunun ana dizinine yükle.
2. Depoda **Settings → Pages** bölümüne gir.
3. **Build and deployment → Source:** `Deploy from a branch`
4. **Branch:** `main`, klasör: `/ (root)` seç ve **Save** de.
5. Birkaç dakika sonra uygulama `https://KULLANICI_ADIN.github.io/DEPO_ADI/` adresinde açılır.

Kamera yalnızca `HTTPS` veya `localhost` üzerinden çalışır; GitHub Pages bağlantısı HTTPS olduğu için sorun çıkmaz. `file://` ile açılırsa kamera açılmaz, ama **Fotoğraf aç** ile galeri modu kullanılabilir.

## Özellikler

- **Zamansal kare biriktirme:** `I_t = α·Shift(I_{t-1}, Δx, Δy) + (1-α)·F_t`. Kayma katsayısı kare hızından bağımsızdır.
- **İki ön ayar:** Hafif bar kayması (`drag 0.76`, `4px`, `tint 0.35`, `grain 18`) ve Yoğun gece kayması (`drag 0.89`, `11px`, `tint 0.45`, `grain 26`).
- **Loş bar renk tonlaması:** `contrast / brightness / saturate` filtresi, `screen` ile kaldırılmış siyahlar, `multiply` ile sıcak/yeşilimsi denge.
- **CCD grain:** 128×128 bellek içi canvas, `createPattern` + `overlay` ile tek işlemde döşenir.
- **Galeriden fotoğraf işleme:** Seçilen fotoğrafa yönlü hareket bulanıklığı ve aynı renk/grain filtresi uygulanır; kayma açısı ayarlanabilir.
- **Retro tarih damgası:** Sağ altta turuncu, parlamalı `'06 11 24` damgası (2004–2008 yılı seçilebilir).
- **Arka perde flaşı:** 400 ms iz toplar, sonra ekranı beyazlatıp son kareyi %85 opaklıkla basar.
- **Hareket uyarlamalı kayma:** Kare farkıyla sadece hareket eden bölgelerde iz bırakır, sabit arka plan keskin kalır.
- **Çıktı:** JPEG olarak indirme veya paylaşma (destekleyen cihazlarda).

## Notlar

- Çözünürlük uzun kenarda en fazla 960 px ile sınırlıdır.
- `<video>` etiketi iOS Safari ve Android Chrome için `autoplay playsinline muted` ile tanımlıdır.
- Tarayıcı `canvas.filter` desteklemiyorsa (eski Safari) taban filtre atlanır; `screen` ve `multiply` katmanları çalışmaya devam eder.
