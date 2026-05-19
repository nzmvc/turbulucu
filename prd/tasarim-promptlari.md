# Tour Creator — Tasarım Promptları (Claude + Google Stitch)

> Kaynak: `degerlendirme-ve-yol-haritasi.md` (v2). Amaç: fikri görselleştirip netleştirmek için örnek tasarım.
> Kararlar: ikili kullanıcı (ortak çekirdek + satış modu katmanı) · 4-5 ekranlı rehberli akış · Türk Akdeniz modern-seyahat görseli · Claude (kodlu prototip) + Stitch (görsel mockup) ayrı varyantlar.

---

## 0. Ortak Tasarım Brief'i (her iki prompt da buna dayanır)

**Ürün:** Mevcut bir TMS'in (Tur Yönetim Sistemi) **harita-etkileşimli satış kanalı**. Turlar, acenteler, fiyat ve **canlı müsaitlik TMS'ten okunur** (bu uygulama envanter sahibi değildir). Kullanıcı otelinden başlar, çevredeki farklı acentelere ait turları (dalış, safari/jip, ATV, yamaç paraşütü, tekne turu) haritada keşfeder, gün/hafta bazında **fizibilite-farkında** bir plan kurar ve **çapraz-acente tek sepetle** satın alır.

**İki kullanıcı, tek çekirdek:**
- **Web Müşteri** (self-servis, mobil öncelikli) — kendi adına planlar/satın alır.
- **Satış Personeli** (otel resepsiyonu, asistanlı, tablet/masaüstü) — *müşteri adına* sepet kurar; **atıf** (kim sattı / hangi otel) ve **komisyon görünürlüğü** taşır; hızlı/klavye-dostu; bağlantı zayıfsa dayanıklı (senkron göstergesi).
- Çekirdek (harita + keşif + planlayıcı) ortaktır; satış modu bunun üzerine bir **bağlam çubuğu + atıf katmanı** ekler.

**5 ekranlı rehberli akış (üstte adım göstergesi):**
1. **Başlangıç & Konum** — otel/başlangıç noktası ara veya haritadan seç; mod bağlam çubuğu (Web Müşteri ↔ Satış Personeli). Satış modunda: "Müşteri adına" rozeti + müşteri adı/iletişim hızlı girişi.
2. **Harita Keşif + Filtre** — sol filtre rayı (tür, otele uzaklık 5/10/25 km, fiyat aralığı, tarih & günün saati, acente) + tür-kodlu pin'li interaktif harita + otel çapası + liste/harita geçişi. Her tur kartında **otele mesafe + tahmini transfer süresi** ve **canlı müsaitlik rozeti** ("Bugün 3 yer kaldı").
3. **Tur Detayı** — yan panel: foto galeri, acente, fiyat, süre, açıklama, yorum/puan, TMS canlı müsaitlik takvimi; "Plana ekle" + "Sepete ekle".
4. **Günlük Planlayıcı (asıl farklılaştırıcı)** — gün sekmeleri (Gün 1, Gün 2… / hafta), sürükle-bırak zaman çizelgesi, **çakışma & fizibilite uyarısı** ("09:00 Dalış → 14:00 ATV: transfer 70 dk, yetişmez" — amber/kırmızı satır-içi çip), her tura not, yanında **mini harita** (otel çapası + sıralı rota).
5. **Sepet / Özet & Satış** — çapraz-acente kalemleri, fiyat dökümü; **Web modunda** ödeme; **Satış modunda** atıf (personel + otel) ve komisyon satırı; planı PDF indir / bağlantıyla paylaş.

**Görsel yön — Türk Akdeniz, modern seyahat (jenerik "AI moru" YOK):**
- Palet: birincil **Ege turkuazı/deniz teal** (~#0E8C99), zemin **sıcak kum/krem** (~#F7F1E6), vurgu **gün batımı mercanı/terracotta** (~#E1735A), metin **derin lacivert** (~#143A4A). Beyaz-badanalı sahil, ince terracotta detaylar hissi.
- Tipografi: modern, sıcak, okunaklı sans; cömert boşluk; satış-masası + mobilde rahat okunur büyük punto.
- Harita: açık/sade taban + canlı **tür-kodlu pin'ler** (dalış: dalgıç/balık, safari: jip, ATV: quad, yamaç paraşütü: paraşüt, tekne: yelken). Otel = ayırt edici çapa/ev pini. Seçili turun otele rota çizgisi.
- Fizibilite uyarıları modal-spam değil; satır-içi sakin amber/kırmızı çip.
- Responsive: Web müşteri mobil-öncelikli; satış modu tablet/masaüstünde veri-yoğun ve hızlı.
- Mikro his: davetkâr seyahat ürünü ama satış modunda profesyonel/hızlı.

**Örnek veri bağlamı:** Destinasyon **Fethiye / Ölüdeniz** çevresi. Örnek oteller: "Liman Hotel Fethiye", "Ölüdeniz Beach Resort". Örnek acente/tur: *Mavi Deniz Diving* (Dalış 09:00–13:00), *Babadağ SkyFly* (Yamaç Paraşütü 10:00), *OffRoad Likya* (Jip Safari 09:30 / ATV 14:30), *Kelebek Vadisi Tekne* (Tekne turu 10:30–17:00). UI metinleri **Türkçe**.

---

## 1. PROMPT A — Claude (kodlu, tıklanabilir prototip)

> Claude'a (frontend-design) yapıştırın. Tek seferde çalışan, dış API/anahtar gerektirmeyen prototip ister.

```
Mevcut bir Tur Yönetim Sistemi'nin (TMS) harita-etkileşimli SATIŞ KANALI için tıklanabilir, yüksek kaliteli bir prototip tasarla ve kodla. Ürün, kullanıcının otelinden başlayıp çevredeki FARKLI ACENTELERE ait turları (dalış, jip safari, ATV, yamaç paraşütü, tekne turu) haritada keşfetmesini, gün/hafta bazında FİZİBİLİTE-FARKINDA bir plan kurmasını ve çapraz-acente tek sepetle satın almasını sağlar. Turlar/fiyat/müsaitlik kavramsal olarak TMS'ten "canlı" gelir — bu uygulama envanter sahibi değildir; arayüzde "TMS canlı müsaitlik" hissi ver.

Teknoloji: React + TypeScript + Tailwind, tek uygulamada ekran-içi yönlendirme, BACKEND YOK, gerçekçi sahte JSON verisi. Hiçbir harici harita tile'ı / API anahtarı kullanma: haritayı, üzerine MUTLAK konumlandırılmış pin'ler yerleştirdiğin, stilize/illüstratif bir Akdeniz kıyı şeridi arka planıyla (SVG veya CSS) SİMÜLE et; hover/seçim/rota çizgisi durumları olsun. Sürükle-bırak için dnd-kit kullan.

İKİLİ KULLANICI, TEK ÇEKİRDEK: Üstte bir bağlam çubuğu ve mod anahtarı olsun — "Web Müşteri" ↔ "Satış Personeli (Ayşe @ Liman Hotel Fethiye)". Satış moduna geçilince TÜM ekranlarda kalıcı bir "Müşteri adına" rozeti + müşteri adı/iletişim hızlı girişi görünsün ve sepet özetine atıf (personel + otel) + komisyon satırı eklensin. Web modunda bunlar gizli, yerine ödeme.

5 EKRANLI REHBERLİ AKIŞ (üstte adım göstergesi/stepper):
1) Başlangıç & Konum: otel/başlangıç ara veya stilize haritadan seç; mod bağlam çubuğu burada belirgin.
2) Harita Keşif + Filtre: sol filtre rayı (tür, otele uzaklık 5/10/25 km, fiyat aralığı, tarih & günün saati, acente) + tür-kodlu pin'li harita + otel çapa pini + liste/harita geçişi. Tur kartı: ad, acente, fiyat, süre, OTELE MESAFE + tahmini transfer süresi, canlı müsaitlik rozeti ("Bugün 3 yer kaldı").
3) Tur Detayı (yan panel): foto galeri yer tutucu, acente, fiyat, süre, açıklama, puan/yorum, müsaitlik takvimi; "Plana ekle" + "Sepete ekle".
4) Günlük Planlayıcı (ASIL FARKLILAŞTIRICI — en cilalı ekran): gün sekmeleri (Gün 1/Gün 2/…), sürükle-bırak zaman çizelgesi, sahte bir seyahat-süre matrisinden hesaplanan ÇAKIŞMA & FİZİBİLİTE UYARISI satır-içi amber/kırmızı çip olarak ("Dalış 09:00–13:00 → ATV 14:00: transfer 70 dk, yetişmez"), her tura not, yanında otel çapası + sıralı rota gösteren mini harita.
5) Sepet / Özet & Satış: çapraz-acente kalemleri, fiyat dökümü; Web=ödeme formu, Satış=atıf + komisyon; "PDF indir" ve "Bağlantıyla paylaş" butonları (görsel).

GÖRSEL YÖN (jenerik AI moru/gradyan YOK): Türk Akdeniz modern-seyahat. Palet: birincil Ege turkuazı/teal ~#0E8C99, zemin sıcak krem ~#F7F1E6, vurgu mercan/terracotta ~#E1735A, metin derin lacivert ~#143A4A. Modern sıcak sans tipografi, cömert boşluk, satış-masası+mobilde okunaklı punto. Tür-kodlu canlı pin ikonları; otel için ayırt edici çapa pini. Fizibilite uyarıları modal değil sakin satır-içi çip.

RESPONSIVE: Web müşteri akışı mobil-öncelikli; satış modu tablet/masaüstünde veri-yoğun ve hızlı görünsün (ikisini de responsive olarak ele al).

VERİ: Fethiye/Ölüdeniz bağlamı. Oteller: Liman Hotel Fethiye, Ölüdeniz Beach Resort. Turlar/acenteler: Mavi Deniz Diving (Dalış 09:00–13:00, ₺), Babadağ SkyFly (Yamaç Paraşütü 10:00), OffRoad Likya (Jip Safari 09:30 / ATV 14:30), Kelebek Vadisi Tekne (Tekne 10:30–17:00) — en az 8-10 tur, koordinatlı, farklı acentelerden. Tüm UI metinleri Türkçe.

ETKİLEŞİMLER ÇALIŞSIN: filtre → pin+liste güncellenir; pin tıkla → detay paneli; plana/sepete ekle; planlayıcıda sürükle-sırala; sıra değişince fizibilite yeniden hesaplanıp uyarı güncellenir; sepet özetinde mod'a göre atıf/ödeme değişir. Önce kısa bir tasarım gerekçesi (palet, tipografi, ana ekran düzeni) ver, sonra kodu üret.
```

---

## 2. PROMPT B — Google Stitch (görsel mockup, ekran-ekran)

> Stitch ekranları tek tek üretir. Önce "Master Style", sonra her ekran ayrı blok. Her bloğu Stitch'e sırayla verin.

```
MASTER STYLE (her ekranda uygula):
Uygulama: Bir Tur Yönetim Sistemi'nin harita-etkileşimli tur satış kanalı. Kullanıcı otelinden başlar, farklı acentelere ait turları (dalış, jip safari, ATV, yamaç paraşütü, tekne turu) haritada keşfeder, gün/hafta planı kurar, tek sepette satın alır.
Kullanıcılar: (1) Web müşteri — mobil. (2) Otel satış personeli — tablet/masaüstü, "müşteri adına" çalışır, atıf/komisyon görür.
Stil: Türk Akdeniz, modern seyahat, sıcak ve davetkâr; jenerik mor/AI gradyanı YOK. Renkler: birincil Ege turkuazı/teal #0E8C99, zemin sıcak krem #F7F1E6, vurgu mercan/terracotta #E1735A, metin derin lacivert #143A4A. Modern sıcak sans tipografi, cömert boşluk, yuvarlatılmış kartlar, hafif gölge. Haritalarda tür-kodlu renkli pin'ler ve otel için çapa/ev pini. Dil: tüm metinler Türkçe.

EKRAN 1 — Başlangıç & Konum (mobil + masaüstü varyant):
Üstte adım göstergesi (1/5) ve mod bağlam çubuğu: solda "Web Müşteri" / "Satış Personeli" anahtarı; satış modunda sağda "Müşteri adına: [ad] [telefon]" alanı ve rozet. Ortada büyük bir konum arama (otel adı) + altında stilize Akdeniz haritası, "Otelimi seç" çağrısı. Alt sağda "Devam" butonu (turkuaz).

EKRAN 2 — Harita Keşif + Filtre (masaüstü: 3 kolon; mobil: harita + alttan açılır liste):
Sol kolon filtre rayı: tur türü çoklu seçim (Dalış, Jip Safari, ATV, Yamaç Paraşütü, Tekne), otele uzaklık (5/10/25 km kaydırıcı), fiyat aralığı, tarih, günün saati, acente. Orta: tür-kodlu pin'li harita, ortada otel çapa pini, seçili tura rota çizgisi. Sağ: tur kartları listesi — her kart ad, acente etiketi, fiyat, süre, "Otele 12 km · ~25 dk", yeşil canlı müsaitlik rozeti "Bugün 3 yer kaldı". Üstte adım göstergesi + mod çubuğu kalıcı.

EKRAN 3 — Tur Detayı (mobil tam ekran / masaüstü sağ yan panel):
Üstte foto galeri. Başlık + acente rozeti + puan. Fiyat, süre, açıklama. Canlı müsaitlik takvimi (gün seçimi, dolu/boş). Altta iki buton: "Plana ekle" (anahat) ve "Sepete ekle" (dolu turkuaz). Satış modunda küçük "Müşteri adına ekleniyor" notu.

EKRAN 4 — Günlük Planlayıcı (en cilalı; masaüstü: solda timeline, sağda mini harita):
Üstte gün sekmeleri (Gün 1, Gün 2, Gün 3, + Gün ekle). Timeline'da saat bloklarına yerleşmiş tur kartları (sürükle-bırak hissi: tutma çubuğu ikonu). İki tur arasında amber/kırmızı satır-içi UYARI çipi: "⚠ Dalış 13:00 → ATV 14:00: transfer 70 dk, yetişmez". Her tur kartında not ikonu. Sağda mini harita: otel çapası + numaralı sıralı duraklar + rota çizgisi. Alt sağda "Sepete geç".

EKRAN 5 — Sepet / Özet & Satış (mobil + masaüstü):
Çapraz-acente kalem listesi (her satır: tur, acente, gün/saat, kişi, fiyat). Sağda/altta fiyat dökümü ve toplam. WEB MODU varyantı: ödeme yöntemi + "Güvenli öde". SATIŞ MODU varyantı: "Satış: Ayşe Y. · Liman Hotel Fethiye" atıf kartı + "Komisyon: ₺___" satırı + "Satışı tamamla". Altta "PDF indir" ve "Bağlantıyla paylaş" ikincil butonlar. (Bu ekranı iki varyant olarak iste: Web ve Satış.)
```

---

## 3. Kullanım Notu
- Stitch'te önce **Master Style** bloğunu temel ver, sonra her ekranı sırayla üret; "satış modu" ve "web modu" varyantlarını Ekran 1 ve Ekran 5'te ayrı ayrı iste.
- Claude prototipinden çıkan ekranlar, analizin Faz 1–3 kapsamını birebir görselleştirir; gelen tasarım üzerinden analizi (TMS sözleşmesi, veri modeli, akış detayları) somutlaştırabiliriz.
