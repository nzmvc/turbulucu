# Tour Creator Ürün Gereksinimleri Dokümanı (PRD)

## 1. Giriş

Bu doküman, mevcut TMS (Tur Yönetim Sistemi) uygulaması içerisinde, kullanıcıların harita destekli bir arayüz üzerinden tur oluşturmalarını sağlayacak "Tour Creator" özelliğinin ürün gereksinimlerini detaylandırmaktadır. Bu özellik, kullanıcıların konum (otel) bazlı başlayarak belirli bir gün veya hafta içinde farklı türdeki (dalış, safari, ATV, yamaç paraşütü vb.) turları farklı acentelerden seçerek kişiselleştirilmiş tur paketleri oluşturmasına olanak tanıyacaktır.

## 2. Amaç

Tour Creator'ın temel amacı, kullanıcı deneyimini zenginleştirerek tur planlama sürecini basitleştirmek ve kişiselleştirmektir. Bu sayede, kullanıcılar kendi ilgi alanlarına ve konaklama yerlerine göre özelleştirilmiş tur rotaları oluşturabilecek, farklı acentelerin sunduğu çeşitli tur seçenekleri tek bir platformda birleştirilebilecek ve harita tabanlı görselleştirme ile tur seçim ve planlama süreci daha sezgisel hale gelecektir. Bu gelişmeler, TMS uygulamasının rekabet gücünü artıracak ve kullanıcı bağlılığını güçlendirecektir.

## 3. Kapsam

Tour Creator özelliği, **Harita Entegrasyonu**, **Tur Seçimi ve Filtreleme**, **Günlük Planlayıcı (Itinerary Builder)**, **Rota Optimizasyonu** ve **Tur Paketi Oluşturma** gibi ana bileşenleri içerecektir. Harita entegrasyonu ile kullanıcılar başlangıç konumlarını belirleyip tur noktalarını görüntüleyebilirken, tur seçimi ve filtreleme ile istedikleri turları kolayca bulabileceklerdir. Günlük planlayıcı, seçilen turları gün bazında düzenlemeye olanak tanıyacak, rota optimizasyonu ise ulaşım rotalarını harita üzerinde gösterecektir. Son olarak, oluşturulan tur planları paket olarak kaydedilip düzenlenebilecek ve paylaşılabilecektir.

## 4. Kullanıcı Hikayeleri

Kullanıcılar, otel konumlarını harita üzerinde işaretleyerek çevredeki dalış turları gibi spesifik aktiviteleri görüntüleyebileceklerdir. Ayrıca, belirli bir hafta içinde safari ve yamaç paraşütü gibi farklı tur türlerini içeren kişiselleştirilmiş planlar oluşturabilecek, bu planları arkadaşlarıyla paylaşarak geri bildirim alabileceklerdir. Seçilen turların otelden kalkış noktalarına olan mesafesi ve tahmini ulaşım süresi harita üzerinde gösterilecek, böylece kullanıcılar farklı acentelerin sunduğu aynı türdeki turları kolayca karşılaştırabilecektir.

## 5. Özellik Detayları

### 5.1. Harita Arayüzü

Kullanıcılar, otellerini veya tercih ettikleri başka bir başlangıç noktasını harita üzerinde arayarak veya işaretleyerek belirleyebileceklerdir. Bu nokta, tur mesafesi hesaplamaları için referans alınacaktır. Harita üzerinde farklı tur türlerine ait ikonlarla işaretlenmiş tur noktaları gösterilecek olup, ikonlar tur türüne göre farklılık gösterebilir (örneğin, dalış için balık ikonu, safari için jeep ikonu). İsteğe bağlı olarak trafik, toplu taşıma veya arazi gibi farklı harita katmanları da sunulabilecektir.

### 5.2. Tur Seçimi ve Filtreleme

Kullanıcılar, tur adı, acente adı veya tur türü gibi anahtar kelimelerle arama yapabileceklerdir. Filtreleme seçenekleri arasında tur türü (Dalış, Safari, ATV, Yamaç Paraşütü vb.), acente, başlangıç noktasına olan uzaklık (örn. 10km, 25km içinde), fiyat aralığı ile belirli bir tarih aralığında veya günün belirli saatlerinde mevcut turları gösterme yer alacaktır. Harita üzerindeki bir tur ikonuna tıklandığında veya liste görünümünde seçildiğinde, tur adı, acente, fiyat, süre, açıklama, fotoğraflar ve yorumlar gibi detaylar bir açılır pencerede veya yan panelde görüntülenecektir.

### 5.3. Günlük Planlayıcı (Itinerary Builder)

Günlük Planlayıcı, kullanıcıların seçtikleri turları bir zaman çizelgesi veya gün bazlı listeye sürükleyip bırakarak tur planlarını oluşturmalarına olanak tanıyacaktır. Sistem, aynı gün veya saat diliminde çakışan turlar için uyarı verecek, kullanıcılar turların sırasını ve günlerini kolayca değiştirebilecek ve her bir tur veya gün için kişisel notlar ekleyebileceklerdir.

### 5.4. Rota Optimizasyonu ve Ulaşım

Seçilen turlar arasındaki ulaşım rotaları harita üzerinde gösterilecektir. Bu rotalar, otelden ilk tura, bir turdan diğerine ve son turdan otele dönüş rotalarını içerebilir. Her bir rota segmenti için tahmini ulaşım süresi ve mesafesi gösterilecek, ayrıca yürüme, araba, toplu taşıma gibi farklı ulaşım modları için rota seçenekleri sunulabilecektir (gelişmiş özellik olarak değerlendirilmelidir).

### 5.5. Tur Paketi Yönetimi

Kullanıcılar, oluşturdukları tur planlarını kaydedip daha sonra düzenlemek üzere yükleyebileceklerdir. Tur planları, e-posta, sosyal medya veya benzersiz bir bağlantı aracılığıyla başkalarıyla paylaşılabilecek ve planın özeti PDF olarak dışa aktarılabilecek veya yazdırılabilecektir.

## 6. Teknik Gereksinimler

### 6.1. Harita Servisi

Harita servisi için **Leaflet.js** [1] ve **OpenStreetMap** [2] açık kaynak ve maliyet etkin bir çözüm olarak önerilmektedir. Daha gelişmiş özellikler için **Mapbox GL JS** [3] değerlendirilebilir. Temel gereksinimler arasında harita üzerinde markerlar, poligonlar (rota çizimi için), coğrafi konum arama (geocoding) ve ters coğrafi konum arama (reverse geocoding) bulunmaktadır.

### 6.2. Rota ve Navigasyon Servisi

Rota ve navigasyon servisi için **OpenTripPlanner** [4] (toplu taşıma ve çok modlu rotalar için) veya **OSRM (Open Source Routing Machine)** [5] (hızlı araba rotaları için) önerilmektedir. Ticari çözümler olarak **Google Maps Directions API** [6] veya **Mapbox Directions API** [7] değerlendirilebilir. Bu servislerden beklenen gereksinimler, iki nokta arası rota hesaplama, tahmini süre ve mesafe bilgisi ile farklı ulaşım modları desteğidir.

### 6.3. Veritabanı Modeli

Veritabanı modeli, turlar, acenteler, kullanıcı tur planları ve plan detayları için ayrı tablolar içerecektir. **Turlar Tablosu** `tour_id`, `name`, `description`, `type` (dalış, safari vb.), `agency_id`, `price`, `duration`, `start_location` (lat/lng), `end_location` (lat/lng), `available_dates`, `image_urls`, `rating` gibi alanları barındıracaktır. **Acenteler Tablosu** `agency_id`, `name`, `contact_info` bilgilerini içerecektir. **Kullanıcı Tur Planları Tablosu** `plan_id`, `user_id`, `plan_name`, `creation_date`, `last_modified_date` alanlarına sahip olacak, **Plan Detayları Tablosu** ise `plan_id`, `day_number`, `tour_id`, `start_time`, `end_time`, `notes`, `order_in_day` gibi bilgileri tutacaktır.

### 6.4. Backend Teknolojileri

Backend teknolojileri için **RESTful API** veya **GraphQL API** (gerçek zamanlı güncellemeler ve esnek sorgular için) kullanılabilir. Geliştirme dili ve çerçevesi olarak **Node.js (Express/NestJS)**, **Python (Django/Flask)** veya **Java (Spring Boot)** seçenekleri değerlendirilebilir. Veritabanı olarak ise **PostgreSQL** (PostGIS uzantısı ile coğrafi veriler için) veya **MongoDB** (esnek şema için) tercih edilebilir.

### 6.5. Frontend Teknolojileri

Frontend teknolojileri için **React**, **Vue.js** veya **Angular** gibi modern JavaScript çerçeveleri kullanılacaktır. Harita kütüphanesi olarak **Leaflet.js** veya **Mapbox GL JS** tercih edilecek, kullanıcı arayüzü (UI) kütüphanesi olarak ise **Ant Design**, **Material-UI** veya **Tailwind CSS** gibi seçenekler değerlendirilecektir.

## 7. Açık Kaynak Projelerden Öğrenilenler

Araştırılan açık kaynak projeler, Tour Creator'ın geliştirilmesi için değerli referanslar sunmaktadır. **AdventureLog**, harita üzerinde turistik noktaların gösterimi ve günlük planlayıcı arayüzü için ilham verici bir örnektir; özellikle sürükle-bırak işlevselliği ve kullanıcı dostu arayüzü dikkate alınmalıdır. **TREK**, gerçek zamanlı işbirliği, bütçe yönetimi ve yapay zeka entegrasyonu gibi gelişmiş özellikleriyle kapsamlı bir seyahat planlayıcıdır. TREK'in "itinerary merge logic" ve harita marker yönetimi, farklı acentelerin turlarını tek bir planda birleştirme senaryoları için incelenmelidir. **OpenTripPlanner** ise çok modlu rota planlama yetenekleri sayesinde, özellikle otelden tur başlangıç noktasına veya turlar arası ulaşım rotalarının hesaplanması ve gösterilmesi için kullanılabilir bir altyapı sunar. TMS uygulamasının ana odağı olmasa da, ulaşım entegrasyonu için güçlü bir adaydır.

## 8. Sonraki Adımlar

Sonraki adımlar, detaylı teknik tasarım ve mimari planlama, harita ve rota servisleri için prototipleme ve testler, kullanıcı arayüzü (UI) ve kullanıcı deneyimi (UX) tasarımlarının oluşturulması ile geliştirme yol haritasının ve zaman çizelgesinin belirlenmesini içermektedir.

## 9. Referanslar

[1] Leaflet.js. (n.d.). *Leaflet – an open-source JavaScript library for interactive maps*. Retrieved from [https://leafletjs.com/](https://leafletjs.com/)
[2] OpenStreetMap. (n.d.). *OpenStreetMap*. Retrieved from [https://www.openstreetmap.org/](https://www.openstreetmap.org/)
[3] Mapbox GL JS. (n.d.). *Mapbox GL JS*. Retrieved from [https://docs.mapbox.com/mapbox-gl-js/api/](https://docs.mapbox.com/mapbox-gl-js/api/)
[4] OpenTripPlanner. (n.d.). *OpenTripPlanner 2*. Retrieved from [https://docs.opentripplanner.org/en/latest/](https://docs.opentripplanner.org/en/latest/)
[5] OSRM. (n.d.). *OSRM*. Retrieved from [http://project-osrm.org/](http://project-osrm.org/)
[6] Google Maps Directions API. (n.d.). *Directions API*. Retrieved from [https://developers.google.com/maps/documentation/directions](https://developers.google.com/maps/documentation/directions)
[7] Mapbox Directions API. (n.d.). *Mapbox Directions API*. Retrieved from [https://docs.mapbox.com/api/navigation/directions/](https://docs.mapbox.com/api/navigation/directions/)
