# LATE-FOR-LAB
It's a game you try to not late lab class.
# Late for Lab: Betül's Işık Campus Run

Link: [LİNK BURAYA]
Hazırlayan: Betül Ezer · 25MISY1101

![Oyundan ekran görüntüsü](<img width="934" height="436" alt="Ekran görüntüsü 2026-12-17 233555" src="https://github.com/user-attachments/assets/e0542713-e841-410b-a291-f57b0a052fcf" />)

## Fikir

*Late for Lab*, Şile kampüsünde derse geç kalan bir öğrencinin koşusunu anlatan, tarayıcıda oynanan 3B bir sonsuz koşu (endless runner) oyunu. Oyun, kampüs hayatını bilen öğrenciler için yapıldı: güvenlik kapısı, kulüp fuarı standları, vize haftası, devamsızlık sınırı ve servis kaçırma derdi oyunun kendisi. Oyunu farklı kılan şey, sıradan bir koşu oyunu yerine iki aşamalı küçük bir hikâye anlatması: 1. aşamada Bilgisayar Laboratuvarı'na yetişip sıraya oturuyorsun, 2. aşamada laboratuvardan çıkıp servise koşuyorsun.

## İmza etkileşimi

Ziyaretçinin hatırlayacağı an **"Absence Lives" (devamsızlık hakkı) sistemi** ve **laboratuvara giriş sahnesi**.

- Oyuncunun 2 devamsızlık hakkı var. Bir engele çarpınca bir kalp gider, kamera sarsılır ve ekranda sallanan bir **"ATTENDANCE – ABSENT – WARNING!"** yoklama kâğıdı belirir. İki hak da biterse yoklama kâğıdı karakterin önüne süzülür ve oyun "FAILED!" ekranıyla biter.
- 1400 metreyi tamamlayınca kontrol oyuncudan alınır: karakter binaya girer, dış cephe kaybolur, sınıfın içi (sıralar, bilgisayarlar, beyaz tahta) görünür ve Betül boş sıraya oturur. Hoca "Right on time, Betül!" der.
- Yol boyunca karşılaşılan hocalar konuşma balonlarıyla uyarıyor; son hoca 300 metre kala bir **kalkan** veriyor (bir sonraki çarpmayı engelliyor).
- Toplanan kahveler bir **gardırop / mağaza** ekranında harcanıyor: şapka, tişört, çanta ve sweatshirt satın alınıp karakterin üzerinde 3B olarak görülebiliyor.

**Nasıl çalışıyor:** Karakter 3 şerit üzerinde koşuyor. `← →` / `A D` şerit değiştirir, `↑` / `W` / `Space` zıplar, `↓` / `S` kayar; mobilde kaydırma (swipe) hareketiyle oynanır. Engeller üç tip: alçak bank (zıpla), yüksek "CLUB FAIR" pankartı (kay) ve "MIDTERM WEEK" duvarı (şerit değiştir). Hız mesafe arttıkça yükselir, engeller sıklaşır. Çarpışma kontrolü her karede 4 küçük adımda yapılıyor; böylece hızlanınca karakter engelin "içinden geçmiyor".

## Görsel dil

- **Tarz:** Low-poly, düz gölgelendirmeli (flat shading) ve oyuncak gibi duran bir 3B dünya; arayüzde kalın koyu kenarlıklı, gölgesi kaydırılmış "sticker" kartlar. Bu tarzı seçtim çünkü sabah telaşını eğlenceli ve sıcak göstermek istedim; ayrıca az poligonlu modeller tarayıcıda telefonda bile akıcı çalışıyor.
- **Renkler:**
  | Renk | Hex | Kullanım |
  |---|---|---|
  | Gün doğumu şeftalisi | `#f3a183` | Gökyüzü, sis, arka plan |
  | Koyu mürdüm | `#2b2545` | Yazılar, kenarlıklar, kart gölgeleri |
  | Krem | `#fff8ee` | Kartlar, kâğıtlar |
  | Gül pembesi | `#d9567a` | Başlık, kalpler, çanta, çatı |
  | Güneş sarısı | `#ffd86b` | Ana buton, karakterin üstü, servis |
  | Lacivert | `#004489` | Kampüs vurguları, mağaza ürünleri |
  | Nane yeşili | `#3dffa2` | İkinci buton, ekranlar, pankart |
  | Çimen yeşili | `#8fae6b` | Zemin |
  | Kum | `#d9c3a5` | Kampüs yolu |
- **Yazı tipi:** Harici font yüklemedim; `ui-rounded, "Trebuchet MS", system-ui` sistem yazı tipleri kullanılıyor (yuvarlak ve samimi görünüm için).
- **Görsellerimi nasıl ürettim:** Oyunda indirilmiş görsel eğitmen kartlarında kullanılanlar. Karakterler, binalar, ağaçlar, güvenlik kapısı, sınıf ve servis tamamen kodla, Three.js'in temel şekilleriyle (kutu, silindir, küre, koni) oluşturuldu. Tabelalar ve yoklama kâğıdı gibi yazılı yüzeyler Canvas 2D ile çizilip dokuya (texture) çevrildi.
  - Kullandığım araç: [Gemini]
  - Stil cümlem: [Oyun karakteri gibi olsun]
  - Örnek prompt: [emre özkan bu buna göre oyunda bu karakteri değiştir ve oyuna oyuncu kartı sekmesi açıp özelliklerini göster ]

## Teknolojiler ve kütüphaneler

| Teknoloji | Sitemde ne yapıyor? |
|---|---|
| **HTML5 / CSS3** | Başlangıç ekranı, HUD (kalpler, kahve sayısı, ilerleme çubuğu, kampüs mini haritası), gardırop/mağaza ve bitiş ekranları |
| **JavaScript (ES Modules)** | Oyun döngüsü, şerit/zıplama/kayma fiziği, çarpışma kontrolü, engel üretimi, aşama ve hikâye akışı |
| **Three.js 0.160** (jsDelivr CDN, `importmap`) | 3B sahne, kamera, ışıklar (gün ışığı + gölgeler), sis, tüm modeller ve kamera geçişleri |
| **Canvas 2D API** | Tabela, isim etiketi ve yoklama kâğıdı yazılarını çizip Three.js dokusuna çeviriyor |
| **Web Audio API** | Zıplama, çarpma, kahve toplama ve kazanma seslerini dosya kullanmadan, osilatörle anlık üretiyor |
| **Pointer Events** | Mobilde kaydırma hareketini algılayıp şerit değiştirme / zıplama / kaymaya çeviriyor |

Site tek bir `index.html` dosyasından oluşuyor; derleme (build) adımı yok.

## Yapay zekâ ile nasıl çalıştım

- **Kullandığım araçlar:** [ARAÇLAR]
- **En çok işe yarayan üç prompt:**
  1. [YUKARIDAKİ KODA BU DEDİĞİM ÖZELLİKLERİ EKLE https://web.meozkan.com/hafta/12 sitesindeki şile hikayelerini oyununun grafiğini kullanarak tample run tarzında bir oyun tasarla oyunun konsepti emre hocanın verdiği web design an programming dersinin labına yetişmeye çalışan bir öğrenci oyun okulun giriş kapısından başlıycak ve sonunda bilgisayar labına giriş yapıcak oyuna hocalarda ekleyeceksin lab hocası emre özkan sınıfın kapısında bekleyen ve derse yetişmeye çalışırken dersi veren habibe aktayda salı gğnkü derse gelmen için uyarıcak şahin hoca da yolda geç kaldığın için kızacak dersin devamsızlığı 2 bunu bir can gibi kullan başarısız gidişte bu candan düşsün yeni bölümde de dersten çıkıp shutle ı yakalasın OKUL MAPİNİ KULLAN ]
  2. [habibe hoca beyaz tenli olucak oyundaki ana karakter betül ve kız beyaz tenli.çarptıktan sonraki attandence kağıdı görüş açısını kapatmasın karakterimizi hala görebilelim .https://share.google/8Ob97HBnExfEuDIE4 bu görseldeki gibi olucak giriş kapısı öğrenci güvenlikten girdikten sonra koşmaya başlıycak .ilk bölümün sonunda bilgisayar labına giriş yapıp sıraya otursun sonra labdan çıkıp shutle a koşsun.shutle bölümünde şevval terzi koş yetişemezsek 139T mi yapsak desin ingilizce olarak bunlarıda ekle]
  3. [ek olarak da kızın saçları üst kısımdan ayrılmış gibi o dümdüz insin ve kapıyı attığım oyundaki gibi daha görkemli yap daha güzel olur. topladığımız kahvelerle aldıklarımızı giyip seçebilelim ek bir bölüm yap kıyafet dolabı tarzı çorap tişört sweat hırka gibi giriş sekmesinde. ve kapak biraz daha güzel olsun çok basite kaçılmış gibi duruyor
- **Ajanın yanlış yaptığı ve benim düzelttiğim bir şey:** [karakter oturduğunda ayakları ters kapanıyordu]
- **İlk hâlden son hâle yaptığım en önemli tasarım değişikliği ve nedeni:** [Okulun giriş kapısımım değişmesi ve karakterlerin daha gerçekçi olması,başta cinsiyetleri algılamadı karakterler siyahiydi güvenlik kapısını yapamayıp direkt içerden başlatıyordu]
- **Yapay zekânın önerdiği ama kabul etmediğim bir şey ve nedeni:** [AÇIKLAMA] ]

## Zorluklar ve öğrendiklerim

- **Hızlanınca çarpışmanın kaçması:** Karakter hızlandığında bir karede engelin üstünden atlayabiliyordu. Her kareyi 4 küçük adıma bölerek çarpışmayı her adımda kontrol ettim.
- **Sonsuz yol hissi:** Yolu sonsuz uzunlukta yapmak yerine zemini karakterle birlikte taşıdım; geride kalan ağaç ve binaları ileriye geri gönderdim. Böylece sahnede hep az sayıda nesne var ve oyun akıcı kalıyor.
- **Sınıfa giriş sahnesi:** Kontrolü oyuncudan alıp karakteri yürütmek, döndürmek ve oturtmak, kamerayı da yumuşakça içeri almak için ayrı bir oyun durumu (`entering_lab`) yazmam gerekti.
- **Tekrar deneme kuralı:** Bir aşamayı tekrar oynarken o aşamada toplanan kahvelerin silinmesi gerekiyordu; aşama başındaki kahve sayısını saklayarak çözdüm.
  

## Kaynaklar ve lisanslar

- **Three.js** — https://threejs.org · MIT Lisansı (jsDelivr CDN üzerinden yükleniyor)
- **Yazı tipleri:** Harici font yok; cihazın sistem yazı tipleri kullanılıyor.
- **İkonlar:** Arayüzdeki ikonlar (☕ ❤️ 👕 🧢 🎒 🧥) cihazın kendi emoji yazı tipinden geliyor.
- **3B modeller:** Hepsi kodla oluşturuldu, harici model yok.
- **Sesler:** Hepsi Web Audio API ile anlık üretiliyor, ses dosyası yok.
- **Görseller:** geminiyle eğitmen kartı görselleri; kalan görseller sahte,kodla üretildi.
