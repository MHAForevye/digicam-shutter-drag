# Shutter Drag + Photo Zine

Tek dosyalı HTML kamera uygulaması. Mevcut Shutter Drag kamera/efekt akışı korunmuştur. Çekimler IndexedDB üzerinde aynı cihazdaki albümde saklanır. Albümden seçilen fotoğraflarla A4 üzerinde 4×4 tek yaprak mini-zine baskı düzeni oluşturulur.

## Kullanım
1. `index.html` dosyasını HTTPS üzerinden açın (kamera izni için).
2. Fotoğraf çekin veya cihazdan fotoğraf açıp düzenledikten sonra deklanşöre basarak albüme kaydedin.
3. `Çekimlerim` veya `A4 Zine oluştur` ile albümü açın; basılacak fotoğrafları seçin.
4. `Seçilenlerle A4 hazırla` ile baskı sayfasını açın.
5. `A4 YAZDIR / PDF KAYDET` seçeneğine basın. A4 dikey, %100 ölçek ve “sayfaya sığdır” kapalı olmalı.

Fotoğraflar sunucuya yüklenmez; aynı tarayıcı/cihazdaki IndexedDB alanında kalır. Tarayıcı verileri temizlenirse albüm de silinebilir. Önce normal kâğıtta deneme çıktısı alıp kesme/katlama yönünü kontrol edin.
