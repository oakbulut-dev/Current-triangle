# Akıntı Üçgeni (CTS Hesaplayıcı)

Hedef yer rotasında (**COG**) ilerlemek ve akıntının etkisini dengelemek için verilmesi gereken tekne rotasını (**CTS — Course to Steer**) ve oluşacak yer hızını (**SOG — Speed Over Ground**) adım adım hesaplayan, HTML5 Canvas üzerinde canlı pusula diyagramı çizen web uygulaması.

**Osman Akbulut · 2030** — Gemini ile yapıldı

## Özellikler

* **4 Adımlı Sihirbaz Akışı:**
  * **Adım 1 — Tekne Hızı (STW):** Suya göre hızın knot cinsinden girişi ve kaydırıcı ile hızlı ayarı.
  * **Adım 2 — Akıntı Bilgisi (Rate & Set):** Akıntı hızı ve akıntının aktığı yönün (`000°–360°`) girişi; akıntısız durum (`0 kn`) için hızlı geçiş.
  * **Adım 3 — Hedef Rota (COG) & Seyir Süresi:** İstenen yer rotası (`000°–360°`) ve isteğe bağlı seyir süresi (dakika) ile mesafe (`NM`) hesabı.
  * **Adım 4 — Sonuç Özeti:** `CTS`, `SOG`, düzeltme açısı (`Crab Angle` — Sancak/İskele), kat edilen/sürüklenme mesafeleri ve Doğu/Kuzey vektör bileşenlerinin özet raporu.
* **Canlı HTML5 Canvas Pusula Diyagramı:**
  * Kuzey (`N = 000°`) üstte olacak şekilde pusula gülü, derece çentikleri ve dinamik knot ölçek halkaları.
  * Tekne (`CTS`), akıntı (`Set / Rate`) ve hedef yer rotası vektörlerinin renk, ok ucu ve denizcilik ok işaretleriyle (`>`, `>>>`, `>>`) çizimi.
  * Vektörlere paralel, ters dönmeyen ve çerçevesiz değer etiketleri.
  * Aktif adıma göre görsel vurgu, uygulama tam ekran modu, diyagram büyütme (`ESC` ile çıkış) ve **PNG İndir** desteği.
* **Uç Durum Koruması:** Sıfır hız (`0 kn`) veya akıntı hızının tekne hızını aştığı imkansız rota senaryolarında çökmeden açıklayıcı uyarı üretir.
* **Sıfır Bağımlılık:** Tek bir `.html` dosyası içinde çalışır; harici kütüphane veya sunucu gerektirmez.

## Kullanım ve GitHub Pages Yayını

1. Uygulama HTML dosyasını depo kök dizinine `index.html` adıyla yükleyin.
2. Bu içeriği `README.md` dosyasına yapıştırıp **Commit changes** butonuna basın.
3. GitHub deponuzda **Settings > Pages** menüsüne girin, **Branch** bölümünden `main` seçip **Save** butonuna basın; uygulamanız kısa süre içinde tarayıcı üzerinden erişilebilir hale gelir.

## Navigasyon ve Vektör Mantığı

* Tüm açılar gerçek kuzeye (`000°`) göre saat yönünde (`000°–360°`) ölçülür.
* Akıntı yönü (**Set**), akıntının **aktığı (gittiği)** yön olarak ele alınır.
* Hedef rota (`COG`) doğrultusundaki yanal akıntı bileşeni (`Rate * sin(Set - COG)`) ve boyuna bileşeni (`Rate * cos(Set - COG)`) trigonometrik olarak ayrıştırılarak `CTS` ve `SOG` hesaplanır.
