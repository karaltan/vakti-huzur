# Vakt-i Huzur 🕌

Arka planda çalışan, namaz vaktine **15 dakika kala** Hicaz makamından esinlenen melodik ses ve bildirim ile uyarı veren, aynı zamanda Kur'an-ı Kerim'den rastgele ayetler sunan modern İslami PWA web uygulaması.

## Özellikler
- **Arka Plan Zamanlayıcı (Web Worker & Service Worker):** Sekme arka planda kalsa bile geri sayım kesintisiz çalışır.
- **15 Dakika Kala Sesli & Görsel Uyarı:** Harici ses dosyasına ihtiyaç duymadan Web Audio API ile sentezlenmiş ney/gong tınısı üretir ve bildirim gönderir.
- **81 İl & GPS Konum Desteği:** Kocaeli (İzmit) varsayılan olmak üzere tüm Türkiye illerini destekler.
- **Rastgele Ayet Rehberi:** Arapça metin, Türkçe meal ve konu başlığıyla seçkin ayetleri otomatik yeniler ve tek tıkla kopyalama imkânı sunar.
- **GitHub Pages & PWA Uyumlu:** Göreli yollar (`./`) ve `manifest.json` ile ana ekrana kurulabilir.

## GitHub Pages ile Yayınlama
1. GitHub'da yeni bir repository oluşturun (ör. `vakti-huzur`).
2. Bu klasördeki `index.html`, `manifest.json`, `sw.js`, `icon.svg` ve `README.md` dosyalarını repository ana dizinine yükleyin.
3. **Settings > Pages** menüsüne gidin.
4. **Build and deployment > Source** kısmından **Deploy from a branch** seçin, dal olarak `main` ve klasör olarak `/ (root)` seçip **Save** butonuna tıklayın.
5. Birkaç dakika içinde siteniz `https://kullaniciadiniz.github.io/vakti-huzur/` adresinde yayına alınacaktır.
