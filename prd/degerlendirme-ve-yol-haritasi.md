# turbulucu — Konumlandırma ve Yapılacaklar Analizi (v4)

> Kaynak: `gemini-analiz.md` + `manus-analiz.md` + doğrulanmış OSS/pazar araştırması.
> Tarih: 2026-05-19 · **v4 — sorumluluk sınırı kesinleşti: TMS ince (veri+kayıt), turbulucu kalın (tüm tüketici işlevi). "reklam kanalı" = talep-yaratma yüzeyi.**

---

## 0. v3'ten Düzeltme

- **"reklam kanalı" ağırlığı = talep-yaratma yüzeyi.** turbulucu öne-çıkan-yerleşim satan bir reklam envanteri *değil*; acenteye organik **erişim/görünürlük** sağlayan pazarlama/keşif yüzeyi. Promoted yerleşim en fazla ileri/ikincil bir seçenek.
- **Sorumluluk sınırı kesinleşti:** **TMS sadece** tur verisini ve rezervasyon detaylarını tutar. **turbulucu** gösterim, seçim, planlama, satın alma yönlendirmesi ve tüm tüketici işlevini üstlenir. v3'teki "promoted/analitik verisi TMS'te mi turbulucu'da mı" karar noktası **çözüldü → turbulucu'da** (TMS ince kalır).

---

## 1. turbulucu Konumlandırması

**Tek cümle:** turbulucu, TMS'in tüketiciye dönük, harita-öncelikli **keşif → planlama → satış yönlendirme** kanalıdır; aynı yüzeyde hem talep yaratır (reklam/keşif) hem dönüştürür (satış).

**İki işlev, tek yüzey:**

| Huni | İşlev | turbulucu'nun sunduğu |
|---|---|---|
| **Üst — talep yaratma (reklam/keşif)** | Acenteye **organik** erişim/görünürlük, marka, trafik | Harita-öncelikli keşif, **paylaşılabilir public plan sayfaları (SEO + viral)**, otel ortak-markalı giriş (QR/derin link), destinasyon/sezon vitrinleri, acenteye görünürlük analitiği |
| **Alt — satış** | Dönüşüm + satın alma yönlendirme | Fizibilite-farkında çapraz-acente planlama → seçim/sepet → TMS'e rezervasyon yönlendirme; **asistanlı** (otel personeli) + **self-servis** (web) |

**"Acentelere ücretsiz" mantığı:** turbulucu acenteye *organik görünürlük/talep* sağlar; TMS bunu rezervasyon kaydına çevirir. Ücretsizlik = arz benimsemesini hızlandıran dağıtım kaldıracı. **Para:** öncelik (a) TMS rezervasyon komisyonu, (b) otel/DMC ortaklık payı. Promoted/öne-çıkan yerleşim *gelir kalemi değil*; sadece çok ileride opsiyon (talep-yaratma ağırlıklı olduğundan vitrin organik kalmalı).

**turbulucu NE DEĞİLDİR:** Viator/GYG tarzı bağımsız pazaryeri değil (arz sahibi TMS) · TMS yönetim arayüzü değil (tüketici yüzeyi) · Wanderlog tarzı seyahat günlüğü değil (wedge: fizibilite-farkında çapraz-acente dönüşüm + sahip olunan organik talep yüzeyi).

### Sistem Sınırı (kesin)

| Katman | Sahiplenir | Sahiplenmez |
|---|---|---|
| **TMS** (ince — sadece veri + kayıt) | Kanonik tur verisi (ad, tür, tarih/saat, kapasite, fiyat, acente, **koordinat**); rezervasyon kayıt/detayları; müsaitlik (= kapasite − rezervasyon türevi) | Tüketici yüzeyi, kürasyon, vitrin, analitik, kullanıcı planı — **hiçbiri** |
| **turbulucu** (kalın — tüm tüketici işlevi) | Gösterim/keşif, filtre, harita, fizibilite planlayıcı, seçim/sepet, **satın alma yönlendirme**, atıf yakalama, talep-yaratma yüzeyleri (paylaşılabilir plan, otel ortak-marka, vitrin), talep analitiği, kullanıcı planları | Kanonik tur verisi, rezervasyon kaydı — bunları **TMS'ten okur / TMS'e yazar** |

**Veri akışı:** turbulucu → TMS'ten tur verisi + müsaitlik *okur*; turbulucu → TMS'e atıflı rezervasyon *yazar*. Diğer her şey turbulucu-yerel. (Açık nokta: ödeme turbulucu'da mı toplanır yoksa yönlendirilir mi — netleştirilecek; varsayım: turbulucu satın alma UX'ini yürütür, rezervasyon kaydı TMS'e düşer.)

---

## 2. KAYNAKLARDAN ALINAN ÖZELLİKLER (OSS — lisans sınırıyla)

Kural: **MIT/BSD/Apache → kodu da al. AGPL/GPL → sadece davranışı/UX'i incele, kod kopyalama** (temiz-oda yeniden yaz).

| Özellik / fonksiyonalite | Kaynak | Lisans | Nasıl kullan |
|---|---|---|---|
| Erişilebilir sürükle-bırak (timeline reorder, haritaya bırak) | **dnd-kit** | MIT ✅ | Doğrudan bağımlılık |
| Harita motoru (vektör, 3D, anahtarsız) | **MapLibre GL JS** | BSD-3 ✅ | Doğrudan; Leaflet yerine |
| Kendi-sunuculu tile (istek-başı ücret yok) | **Protomaps PMTiles** | kod MIT / veri ODbL ✅ | Self-host; "© OpenStreetMap" atıf |
| Otel↔aktivite seyahat-süre matrisi | **OSRM / Valhalla** | BSD-2 / MIT ✅ | Self-host; fizibilite motoru |
| Gün-içi sıralama + (ileride) pickup VRPTW | **VROOM** | BSD-2 ✅ | OSRM matrisi üstünde |
| Harita+POI+minimal planlayıcı mimarisi | **itskovacs/trip** | MIT ✅ | Kod/parça yeniden kullanılabilir |
| Harita + itinerary React bileşen desenleri | **otp-react-redux** | MIT ✅ | Desen al (transit kısmı atla) |
| Slot/müsaitlik gösterim UX deseni | **cal.com → cal.diy** | MIT ✅ (eski cal.com AGPL+EE ⚠️) | Sadece MIT kesimini referans al |
| Sürükle-bırak günlük timeline UX, "itinerary merge" davranışı, gerçek zamanlı işbirliği | **TREK** | AGPL-3.0 ⛔kod | Sadece UX'i incele; kendi kodunla yaz |
| Itinerary veri modeli, PostGIS şema deseni, gün-bazlı organizasyon | **AdventureLog** | GPL-3.0 ⛔kod | Sadece deseni öğren; temiz-oda |
| Kaynak/sağlayıcı zaman-dilimi rezervasyon tasarımı | Easy!Appointments / LibreBooking | GPL-3.0 ⛔kod | Sadece tasarım referansı |
| — | Smart-Travel-Itinerary-Planner | Lisanssız ⛔ | Kullanma (ölü demo) |
| — | Mercur/Medusa | MIT | İlgisiz (TMS zaten arz sahibi) |

Düzeltilen kaynak hataları: **OpenTripPlanner kullanma** (toplu taşıma/GTFS; gemini & manus ikisi de yanlış önermiş) → OSRM/Valhalla. **OTA standardı** konu dışı. **GERS/Overture** koordinat dedup'a faydalı olabilir, bağımlılık kurma.

---

## 3. turbulucu TARAFINDA YAPILACAKLAR / KONTROLLER

| Alan | İş / kontrol |
|---|---|
| **Konumlandırma & marka** | Çift-huni mesajı (talep yaratma + satış); otel ortak-marka giriş; "acenteye ücretsiz = organik görünürlük" değer önermesi; turbulucu ≠ pazaryeri/admin/günlük sınırı |
| **İkili kullanıcı UX** | Web (mobil-öncelikli) + satış personeli (tablet/masaüstü, "müşteri adına", **atıf** rozeti) ortak çekirdek + mod katmanı |
| **Talep-yaratma yüzeyleri** | Paylaşılabilir public plan sayfaları (**SEO + viral** — turbulucu-yerel), destinasyon/sezon vitrini, otel derin-link/QR giriş, acenteye görünürlük analitiği |
| **Harita keşif** | MapLibre + self-host Protomaps; otel çapası + tür-kodlu pin'ler; PostGIS `ST_DWithin` yarıçap (turbulucu'nun TMS'ten okuduğu koordinatlar üzerinde) |
| **Fizibilite planlayıcı (asıl wedge)** | dnd-kit timeline + çakışma/transfer uyarısı; self-host OSRM matris + Redis önbellek |
| **Veri davranışı** | Tur verisini **saklama**, TMS'ten **canlı oku** (kısa-TTL önbellek); turbulucu-yerelde: kullanıcı planı, atıf, talep analitiği, vitrin/kürasyon konfigürasyonu |
| **Satın alma yönlendirme** | Seçim/sepet → ödeme UX → TMS'e atıflı rezervasyon yazımı (ödeme toplama yeri netleştirilecek) |
| **Dayanıklılık** | Resepsiyon WiFi'si zayıf → PWA/çevrimdışı dayanıklı satış modu + senkron göstergesi |
| **Lisans hijyeni** | AGPL/GPL (TREK/AdventureLog) **kodunu kopyalama**; temiz-oda |
| **Ölçüm** | Huni-üstü + dönüşüm: gösterim, paylaşım, otel-bazlı kaynak, dönüşüm oranı |
| **İleri kapsam** | Ürün-tipi agnostik UI ("bookable") — ileride havalimanı/transfer/otel/yat aynı akışa |

---

## 4. TMS TARAFINDA YAPILACAKLAR / KONTROLLER (ince kalır)

> Risk değil — TMS'i de biz geliştiriyoruz. TMS *sadece* veri + kayıt katmanıdır; tüketici işlevi eklenmez.

| Alan | İş / kontrol |
|---|---|
| **Tur verisi alanları** | Tur: ad, tür, tarih/saat penceresi, **kapasite**, fiyat, acente, **koordinat** (koordinat yoksa şemaya ekle + zenginleştir — haritanın ön şartı, ilk kalem) |
| **Müsaitlik okuma** | Müsaitlik = kapasite − rezervasyon; turbulucu'nun sorgulayabileceği türetilmiş okuma ucu |
| **Rezervasyon yazma** | Hold/expire + idempotent rezervasyon oluştur/onayla ucu |
| **Rezervasyon detay alanları** | Kayıtta **atıf**: satış personeli + otel + kanal=turbulucu (komisyon/raporlama için zorunlu) |
| **Çapraz-acente kayıt** | Tek işlemde çoklu-acente rezervasyon TMS'te desteklensin (yoksa eklensin) |
| **Soyut bookable model** | TMS şeması baştan genel: "tur" tek tip; ileride havalimanı/transfer/otel/yat aynı modele |

Not: vitrin, kürasyon, promoted, talep analitiği, kullanıcı planı, paylaşılabilir sayfa — **TMS'e girmez**, hepsi turbulucu-yerel.

---

## 5. De-Riske Edilmiş Yol Haritası (özet)

- **Faz 0:** Konumlandırma & marka netliği (§1) + tek pilot destinasyon + TMS tur-verisi/koordinat/müsaitlik/atıf alanlarını planla (§4).
- **Faz 1:** Harita+filtre+otel çapası; ikili-kullanıcı çekirdeği; **paylaşılabilir plan + vitrin iskeleti** (talep-yaratma erken gelsin).
- **Faz 2:** dnd-kit timeline + OSRM transfer uyarısı + canlı müsaitlik (asıl farklılaşma).
- **Faz 3:** Satın alma yönlendirme: hold→ödeme→TMS'e atıflı idempotent kayıt; PDF/paylaş.
- **Faz 4:** VROOM pickup; çoklu ürün (havalimanı/transfer/yat).

## 6. Gerçek Riskler

1. **Konumlandırma bulanıklığı** — "her şey" olup ne pazaryeri ne planlayıcı olamamak. §1 sınırını koru.
2. **Talep-yaratma yüzeyini ihmal etmek** — sadece checkout yapılırsa turbulucu'nun *reklam-kanalı* değeri kaybolur; paylaşılabilir plan/SEO/vitrin erken gelmeli.
3. **Koordinat veri kalitesi** — turlar koordinatsızsa harita boş; zenginleştirme ilk kalem.
4. **İkili-kullanıcı UX'i karıştırmak** — personel akışını web sanmak satış noktasını öldürür.
5. **Atıf bütünlüğü** — "ücretsiz" model ancak "kim/hangi otel sattı" doğru TMS'e yazılırsa sürdürülebilir.
6. **Matris/tile maliyeti** — self-host OSRM + Protomaps + Redis ile API faturasından kaçın.

---

### Kaynaklar
[TREK](https://github.com/mauriceboe/TREK) (AGPL) · [AdventureLog](https://github.com/seanmorley15/AdventureLog) (GPL) · [itskovacs/trip](https://github.com/itskovacs/trip) (MIT) · [otp-react-redux](https://github.com/opentripplanner/otp-react-redux) (MIT) · [dnd-kit](https://github.com/clauderic/dnd-kit) (MIT) · [MapLibre GL JS](https://github.com/maplibre/maplibre-gl-js) (BSD-3) · [VROOM](https://github.com/VROOM-Project/vroom) · [OSRM](https://github.com/Project-OSRM/osrm-backend) · [Valhalla](https://github.com/valhalla/valhalla) · [cal.diy](https://github.com/calcom/cal.diy) · [PostGIS ST_DWithin](https://postgis.net/docs/ST_DWithin.html) · [Protomaps veri lisansı](https://github.com/protomaps/basemaps/blob/main/LICENSE_DATA.md) · [Overture/GERS](https://docs.overturemaps.org/gers/)
