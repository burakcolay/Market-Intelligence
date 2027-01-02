# Haftalık piyasa raporu · 2026-W53

_Otomatik üretildi: 2026-12-31 kapanış verisiyle. Kaynak kod: [`analytics/`](../../analytics). Yatırım tavsiyesi değildir._

## Özet
- Nasdaq 100 düşüş trendinde (200 günlük ortalamanın altında) ve oynaklık uzun dönem normaline göre yüksek. Düşüş trendinde oynaklığın yüksek olması, satışın panik tarafına geçtiğini gösterebilir.
- Son bir ayda en güçlü sektör Teknoloji, en zayıfı Ulaştırma. Para büyüme ve döngüsel tarafa kayıyor.
- 10Y faiz ↔ Nasdaq 100 ilişkisi bir yıl öncesine göre belirgin güçlendi. İki varlık artık daha çok birlikte hareket ediyor; birini diğerine karşı çeşitlendirme aracı olarak kullanmak eskisi kadar işe yaramaz.
- Bilanço açıklamalarından sonraki iki günde hisseler, sıradan iki günlük dönemlere göre yaklaşık 2,8 kat fazla oynuyor (1032 bilanço). İlk tepkinin yönü sonraki iki ayı açıklamıyor (p=0,83): büyük şirketlerde bilanço haberi hızla fiyatlanıyor, sürüklenme görülmüyor.
- Yöneticilerin piyasadan alım yaptığı 14 olayda (14 şirket) hisse sonraki iki ayda piyasaya göre ortalama 6,6 puan fazla getiri sağladı; ancak örnek küçük ve fark istatistiksel olarak anlamlı değil, tek başına sinyal sayılmamalı.
- Nasdaq 100 hisselerinin yaklaşık yüzde 55 kadarı 200 günlük ortalamasının üstünde. Katılım orta düzeyde.
- Kümeleme modeline göre piyasa 8 işlem günüdür 'Düzeltme' rejiminde. Geçmişte bu rejimdeki günlerin ardından gelen 20 işlem gününde Nasdaq 100 ortalama yüzde 3,1 değişti ve dönemlerin yüzde 65 kadarında yükseldi. Bu bir tahmin değil, benzer dönemlerin geçmiş davranışı.
- Bir sonraki işlem günü için beklenen Nasdaq 100 aralığı (en yüksek ile en düşük arası) yaklaşık %1,42, yani 386 puan civarı; geçmiş isabete göre 10 günün 8'inde 210 ile 571 puan arasında kalır. Model, görmediği son dönemde basit kurallardan (dünün aralığı, son ayın ortalaması) yaklaşık yüzde 9 daha isabetli.
- Takvim etkileri 2000 yılından bu yana 20 ayrı iddiayla test edildi: düzeltmesiz bakılınca 1 tanesi anlamlı görünüyor, çoklu test düzeltmesinden sonra 0 tanesi kalıyor. Yaygın takvim efsanelerinin hiçbiri bu veride doğrulanmıyor; çoğu, şans eseri anlamlı görünen sonuçlardan ibaret.
- Son iki haftada getirisi ya da hacmi kendi normalinin çok dışına çıkan varlıklar: AAPL, ADP, ADSK, AMGN, AVGO, BIIB. Bu günlerin arkasında genellikle bilanço, haber ya da endeks değişikliği olur.

## Sektörler
![Sektörler](sektorler.png)

| Sektör | 1 hafta % | 1 ay % | 3 ay % | Öncü | Geride kalan |
|---|---|---|---|---|---|
| Teknoloji | 0,9 | 4,4 | 4,2 | FTNT | MSTR |
| İletişim | −2,0 | 2,5 | 9,3 | CHTR | TTWO |
| Sağlık | −0,3 | 1,0 | 18,1 | BIIB | GEHC |
| Sanayi | 0,4 | 0,3 | 6,2 | AXON | ROP |
| Perakende | −0,8 | −0,7 | 9,2 | CPRT | ROST |
| Gıda ve içecek | −0,4 | −1,5 | 9,5 | MNST | MDLZ |
| Enerji ve kamu hizmeti | −1,3 | −2,3 | 4,4 | CEG | FANG |
| Havacılık ve uzay | −2,0 | −2,8 | 6,6 | HON | HON |
| Tüketici hizmetleri | −1,9 | −3,2 | 3,2 | DASH | PYPL |
| Seyahat ve eğlence | −2,2 | −4,5 | 4,9 | BKNG | MAR |
| Otomotiv | −1,1 | −5,8 | 3,9 | PCAR | TSLA |
| Yarı iletken | −4,5 | −5,9 | −24,9 | AVGO | AMAT |
| Ulaştırma | −0,9 | −6,6 | 0,4 | CSX | ODFL |

## Haftanın en çok yükselen ve düşen hisseleri
| Kod | Şirket | 1 hafta % | 1 ay % |
|---|---|---|---|
| FTNT | Fortinet | 7,2 | 46,9 |
| CRWD | CrowdStrike Holdings | 4,9 | 15,7 |
| ZS | Zscaler | 4,8 | 16,8 |
| MSTR | Strategy | 4,4 | −24,9 |
| PANW | Palo Alto Networks | 3,5 | 29,3 |
| MU | Micron Technology | −11,8 | −7,0 |
| ARM | ARM | −8,6 | −4,4 |
| ON | ON Semiconductor | −5,6 | −9,6 |
| AMAT | Applied Materials | −5,3 | −17,2 |
| CEG | Constellation Energy | −5,1 | 5,4 |

## Varlıklar arası ilişki
![Korelasyon](korelasyon.png)

![İlişkilerin zaman içindeki değişimi](iliskiler.png)

## Risk
![Risk haritası](risk.png)

![Zirveden uzaklık](dusus.png)

## Olağandışı günler (son 10 işlem günü)
Getirisi ya da hacmi, önceki 63 günün ortalamasından en az 3 standart sapma uzak olanlar.

| Tarih | Kod | Getiri | Getiri z | Hacim z |
|---|---|---|---|---|
| 2026-12-18 | AAPL | 2,7 | 2,0 | 4,5 |
| 2026-12-18 | ADP | 1,5 | 0,8 | 3,4 |
| 2026-12-18 | ADSK | 1,9 | 0,8 | 3,3 |
| 2026-12-18 | AMGN | 0,8 | 0,2 | 4,1 |
| 2026-12-18 | AVGO | 0,5 | 0,1 | 3,9 |
| 2026-12-18 | BIIB | 0,7 | 0,1 | 3,2 |
| 2026-12-18 | CCEP | −0,7 | −0,6 | 3,7 |
| 2026-12-18 | CMCSA | 4,2 | 2,0 | 3,4 |
| 2026-12-18 | CPRT | −0,8 | −0,4 | 3,2 |
| 2026-12-18 | CSCO | 4,6 | 1,5 | 3,9 |
| 2026-12-18 | CTAS | −0,4 | −0,4 | 3,1 |
| 2026-12-18 | DXCM | −0,4 | −0,1 | 5,4 |

## Piyasa genişliği ve yoğunlaşma
![Genişlik](genislik.png)

| Kod | Endekse katkı (puan) | Getiri % | Ağırlık % |
|---|---|---|---|
| AMZN | 0,61 | 8,8 | 6,9 |
| AVGO | 0,54 | 12,8 | 4,2 |
| TSLA | 0,37 | 10,1 | 3,6 |
| AAPL | 0,27 | 2,2 | 12,3 |
| CSCO | 0,26 | 24,0 | 1,1 |

## Piyasa rejimi (kümeleme)
![Rejimler](rejim.png)

Bugün: **Düzeltme** (8 işlem günüdür). Rejimler oynaklık, trend, 200 günlük ortalamaya uzaklık, VIX ve genişlikten k-ortalamalar ile çıkarıldı; tablo betimleyicidir.

| Rejim | Gün payı % | Oynaklık % | 3 ay getiri % | Sonraki 20 gün ort. % | Yükselme oranı % |
|---|---|---|---|---|---|
| Güçlü yükseliş | 29 | 15 | 13,5 | 1,1 | 64 |
| Kararsız | 47 | 19 | 6,1 | 1,5 | 68 |
| Düzeltme | 16 | 24 | −2,7 | 3,1 | 65 |
| Stres | 8 | 43 | −10,9 | 5,0 | 76 |

## Ertesi gün aralık tahmini
![Aralık](aralik.png)

Beklenen aralık: **386 puan** (%1,42); 10 günün 8'inde 210–571 puan.

| Yöntem | Ort. mutlak hata | R² |
|---|---|---|
| Model (logaritmik HAR + VIX) | 0,467 | 0,25 |
| Yarın dün gibi | 0,587 | −0,19 |
| Yarın son ayın ortalaması | 0,511 | 0,10 |

Sınama: 2025-07-14 – 2026-12-30, ileriye doğru yürüyen pencere (aylık yeniden eğitim).

## Takvim etkileri
![Takvim](takvim.png)

2000–2026, 6789 gün, 20 iddia. Düzeltmesiz anlamlı: 1, Benjamini–Hochberg sonrası: 0.

## Araştırma: Bilanço sonrası fiyat davranışı
![Bilanço sonrası](bilanco.png)

1032 bilanço açıklaması (107 şirket, 2023-08-03 – 2026-11-03). Anormal getiri piyasa modeliyle hesaplandı (her olay için önceki 220 günde hissenin Nasdaq 100'e duyarlılığı).

| İlk tepki grubu | Olay | Sonraki 2 ay ort. anormal getiri % | t | p |
|---|---|---|---|---|
| olumsuz | 344 | 0,15 | 0,15 | 0,883 |
| nötr | 344 | −0,85 | −1,27 | 0,203 |
| olumlu | 344 | 0,43 | 0,50 | 0,619 |

Olumlu ve olumsuz grup farkı: 0,28 puan (Welch t-testi p=0,834). Tepki ile sonraki getiri arasındaki sıra korelasyonu: 0,030 (p=0,336).

## Veri kalitesi
- Otomatik kontroller: 3/8 geçti.
- Fiyat kaynakları uyuşuyor: geçti
- Fiyatlar güncel: 2 sorun (ALNY, CRWV)
- Günlük %50 üstü hareket yok: geçti
- Finansallar güncel: geçti
- Gelir tablosu kendi içinde tutarlı: 1 sorun (MELI)
- Bilanço denkliği: 2 sorun (MDLN, MSTR)
- Piyasa değeri ile hisse sayısı tutarlı: 2 sorun (CHTR, CMCSA)
- Para birimi: 3 sorun (ASML, CCEP, FER)
- 125 varlıkta 200 günden uzun temiz fiyat geçmişi var.
- Temizleme sırasında 1 tek günlük hatalı fiyat düzeltildi.
