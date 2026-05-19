# turbulucu

**turbulucu**, mevcut bir TMS'in (Tur Yönetim Sistemi) tüketiciye dönük, **harita-öncelikli keşif → planlama → satış yönlendirme** kanalıdır. Aynı yüzeyde hem talep yaratır (reklam/keşif) hem dönüştürür (satış).

Kullanıcı otelinden başlar; çevredeki farklı acentelere ait turları (dalış, jip safari, ATV, yamaç paraşütü, tekne turu) haritada keşfeder, gün/hafta bazında **fizibilite-farkında** bir plan kurar ve çapraz-acente tek-sepetle satın alır.

## Konumlandırma

İki işlev, tek yüzey:

- **Üst huni — talep yaratma (reklam/keşif):** acenteye organik erişim/görünürlük; harita-öncelikli keşif, paylaşılabilir public plan sayfaları (SEO + viral), otel ortak-markalı giriş, destinasyon/sezon vitrinleri.
- **Alt huni — satış:** fizibilite-farkında çapraz-acente planlama → seçim/sepet → rezervasyon yönlendirme; **asistanlı** (otel satış personeli) + **self-servis** (web müşteri).

Acentelere ücretsizdir (organik görünürlük = dağıtım kaldıracı); gelir TMS rezervasyon komisyonu + otel/DMC ortaklığından gelir.

## Sistem Sınırı

| Katman | Sahiplenir |
|---|---|
| **TMS** (ince) | Kanonik tur verisi (koordinat/kapasite/fiyat dahil) + rezervasyon kayıt/detayları + müsaitlik |
| **turbulucu** (kalın) | Tüm tüketici işlevi: gösterim, keşif, planlayıcı, seçim/sepet, satın alma yönlendirme, atıf, talep-yaratma yüzeyleri, analitik, kullanıcı planları |

turbulucu TMS'ten tur+müsaitlik *okur*, TMS'e atıflı rezervasyon *yazar*; geri kalan her şey turbulucu-yereldir.

## Dokümanlar (`prd/`)

| Dosya | İçerik |
|---|---|
| [`degerlendirme-ve-yol-haritasi.md`](prd/degerlendirme-ve-yol-haritasi.md) | Ana analiz (v4): konumlandırma, sistem sınırı, kaynak/turbulucu/TMS yapılacaklar, yol haritası, riskler |
| [`tasarim-promptlari.md`](prd/tasarim-promptlari.md) | Örnek tasarım için Claude (kodlu prototip) + Google Stitch (görsel mockup) promptları |
| [`opensource-sources.md`](prd/opensource-sources.md) | Doğrulanmış açık kaynak kaynak listesi (lisanslarla) |
| [`gemini-analiz.md`](prd/gemini-analiz.md) | İlk girdi analizi (Gemini) |
| [`manus-analiz.md`](prd/manus-analiz.md) | İlk girdi PRD (Manus) |

## Durum

Keşif/analiz aşaması — henüz kod yok. Teknik yön (doğrulanmış, ticari-dostu lisanslar): MapLibre GL + self-host Protomaps + dnd-kit + PostGIS `ST_DWithin` + self-host OSRM/Valhalla (+ ileride VROOM).
