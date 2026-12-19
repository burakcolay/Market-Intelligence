# Haftalık piyasa raporu · 2026-W51

_Otomatik üretildi: 2026-12-18 kapanış verisiyle. Kaynak kod: [`analytics/`](../../analytics). Yatırım tavsiyesi değildir._

## Özet
- Nasdaq 100 düşüş trendinde (200 günlük ortalamanın altında) ve oynaklık uzun dönem normaline göre yüksek. Düşüş trendinde oynaklığın yüksek olması, satışın panik tarafına geçtiğini gösterebilir.
- Son bir ayda en güçlü sektör Teknoloji, en zayıfı Ulaştırma. Para büyüme ve döngüsel tarafa kayıyor.
- 10Y faiz ↔ Nasdaq 100 ilişkisi bir yıl öncesine göre belirgin güçlendi. İki varlık artık daha çok birlikte hareket ediyor; birini diğerine karşı çeşitlendirme aracı olarak kullanmak eskisi kadar işe yaramaz.
- Bilanço açıklamalarından sonraki iki günde hisseler, sıradan iki günlük dönemlere göre yaklaşık 2,8 kat fazla oynuyor (960 bilanço). İlk tepkinin yönü sonraki iki ayı açıklamıyor (p=0,88): büyük şirketlerde bilanço haberi hızla fiyatlanıyor, sürüklenme görülmüyor.
- Yöneticilerin piyasadan alım yaptığı 18 olayda (18 şirket) hisse sonraki iki ayda piyasaya göre ortalama 10,1 puan fazla getiri sağladı; ancak örnek küçük ve fark istatistiksel olarak anlamlı değil, tek başına sinyal sayılmamalı.
- Nasdaq 100 hisselerinin yaklaşık yüzde 51 kadarı 200 günlük ortalamasının üstünde. Katılım orta düzeyde.
- Kümeleme modeline göre piyasa 23 işlem günüdür 'Stres' rejiminde. Geçmişte bu rejimdeki günlerin ardından gelen 20 işlem gününde Nasdaq 100 ortalama yüzde 4,6 değişti ve dönemlerin yüzde 73 kadarında yükseldi. Bu bir tahmin değil, benzer dönemlerin geçmiş davranışı.
- Bir sonraki işlem günü için beklenen Nasdaq 100 aralığı (en yüksek ile en düşük arası) yaklaşık %1,81, yani 503 puan civarı; geçmiş isabete göre 10 günün 8'inde 273 ile 739 puan arasında kalır. Model, görmediği son dönemde basit kurallardan (dünün aralığı, son ayın ortalaması) yaklaşık yüzde 6 daha isabetli.
- Takvim etkileri 2000 yılından bu yana 20 ayrı iddiayla test edildi: düzeltmesiz bakılınca 2 tanesi anlamlı görünüyor, çoklu test düzeltmesinden sonra 0 tanesi kalıyor. Yaygın takvim efsanelerinin hiçbiri bu veride doğrulanmıyor; çoğu, şans eseri anlamlı görünen sonuçlardan ibaret.
- Son iki haftada getirisi ya da hacmi kendi normalinin çok dışına çıkan varlıklar: ADBE, CHTR, CMCSA, DDOG, FER, HONA. Bu günlerin arkasında genellikle bilanço, haber ya da endeks değişikliği olur.

## Sektörler
![Sektörler](sektorler.png)

| Sektör | 1 hafta % | 1 ay % | 3 ay % | Öncü | Geride kalan |
|---|---|---|---|---|---|
| Teknoloji | 2,4 | 5,1 | 0,1 | PANW | MSTR |
| İletişim | −1,8 | 4,4 | 0,4 | CHTR | TTWO |
| Yarı iletken | 9,9 | 2,5 | −16,9 | MU | NVDA |
| Sanayi | −1,0 | 1,8 | 1,2 | AXON | LULU |
| Sağlık | −1,2 | 0,9 | 14,3 | BIIB | GEHC |
| Havacılık ve uzay | −2,9 | −0,7 | 7,4 | HON | HON |
| Tüketici hizmetleri | −3,4 | −0,8 | −1,4 | DASH | PYPL |
| Otomotiv | 2,1 | −1,3 | −4,8 | PCAR | TSLA |
| Perakende | 0,2 | −1,3 | 4,7 | PDD | ROST |
| Seyahat ve eğlence | −4,4 | −2,7 | 4,7 | ABNB | MAR |
| Enerji ve kamu hizmeti | 4,1 | −2,8 | 1,3 | CEG | EXC |
| Gıda ve içecek | −0,7 | −4,0 | 5,8 | CCEP | KDP |
| Ulaştırma | −1,6 | −5,9 | −0,7 | ODFL | CSX |

## Haftanın en çok yükselen ve düşen hisseleri
| Kod | Şirket | 1 hafta % | 1 ay % |
|---|---|---|---|
| ARM | ARM | 22,7 | 5,4 |
| DDOG | Datadog | 21,7 | 20,4 |
| AMD | Advanced Micro Devices | 20,7 | −4,3 |
| CEG | Constellation Energy | 18,6 | 2,0 |
| MU | Micron Technology | 13,6 | 21,9 |
| TTWO | Take Two Interactive Software | −11,4 | −5,1 |
| CSGP | Costar Group | −6,6 | 1,7 |
| GILD | Gilead Sciences | −6,5 | −8,1 |
| PDD | PDD | −5,7 | 11,4 |
| CTSH | Cognizant Technology Solutions | −5,3 | 0,3 |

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
| 2026-12-07 | TSLA | −10,4 | −3,3 | 2,7 |
| 2026-12-08 | CHTR | 11,5 | 3,0 | 2,0 |
| 2026-12-08 | CMCSA | 8,5 | 4,3 | 1,9 |
| 2026-12-08 | VRSK | 4,2 | 1,7 | 4,2 |
| 2026-12-09 | ADBE | −5,7 | −2,3 | 3,3 |
| 2026-12-09 | LULU | 3,7 | 1,3 | 3,1 |
| 2026-12-10 | ADBE | −2,0 | −0,7 | 3,8 |
| 2026-12-11 | DDOG | −5,2 | −1,1 | 3,7 |
| 2026-12-11 | FER | 2,9 | 1,4 | 6,8 |
| 2026-12-11 | HONA | −1,0 | −0,4 | 4,0 |
| 2026-12-11 | SHOP | 10,3 | 2,8 | 5,7 |
| 2026-12-14 | TTWO | −9,4 | −3,3 | 1,0 |

## Piyasa genişliği ve yoğunlaşma
![Genişlik](genislik.png)

| Kod | Endekse katkı (puan) | Getiri % | Ağırlık % |
|---|---|---|---|
| AVGO | 0,32 | 7,3 | 4,3 |
| PANW | 0,20 | 25,4 | 0,8 |
| COST | 0,17 | 16,9 | 1,0 |
| CSCO | 0,15 | 12,8 | 1,1 |
| AMGN | 0,11 | 20,7 | 0,5 |

## Piyasa rejimi (kümeleme)
![Rejimler](rejim.png)

Bugün: **Stres** (23 işlem günüdür). Rejimler oynaklık, trend, 200 günlük ortalamaya uzaklık, VIX ve genişlikten k-ortalamalar ile çıkarıldı; tablo betimleyicidir.

| Rejim | Gün payı % | Oynaklık % | 3 ay getiri % | Sonraki 20 gün ort. % | Yükselme oranı % |
|---|---|---|---|---|---|
| Güçlü yükseliş | 29 | 15 | 13,6 | 1,0 | 65 |
| Kararsız | 47 | 19 | 6,0 | 1,5 | 68 |
| Düzeltme | 16 | 23 | −2,4 | 3,1 | 65 |
| Stres | 9 | 42 | −10,5 | 4,6 | 73 |

## Ertesi gün aralık tahmini
![Aralık](aralik.png)

Beklenen aralık: **503 puan** (%1,81); 10 günün 8'inde 273–739 puan.

| Yöntem | Ort. mutlak hata | R² |
|---|---|---|
| Model (logaritmik HAR + VIX) | 0,468 | 0,26 |
| Yarın dün gibi | 0,579 | −0,17 |
| Yarın son ayın ortalaması | 0,498 | 0,14 |

Sınama: 2025-07-01 – 2026-12-17, ileriye doğru yürüyen pencere (aylık yeniden eğitim).

## Takvim etkileri
![Takvim](takvim.png)

2000–2026, 6781 gün, 20 iddia. Düzeltmesiz anlamlı: 2, Benjamini–Hochberg sonrası: 0.

## Araştırma: Bilanço sonrası fiyat davranışı
![Bilanço sonrası](bilanco.png)

960 bilanço açıklaması (103 şirket, 2023-08-03 – 2026-10-22). Anormal getiri piyasa modeliyle hesaplandı (her olay için önceki 220 günde hissenin Nasdaq 100'e duyarlılığı).

| İlk tepki grubu | Olay | Sonraki 2 ay ort. anormal getiri % | t | p |
|---|---|---|---|---|
| olumsuz | 320 | 0,34 | 0,33 | 0,745 |
| nötr | 320 | −0,91 | −1,33 | 0,183 |
| olumlu | 320 | 0,55 | 0,60 | 0,551 |

Olumlu ve olumsuz grup farkı: 0,20 puan (Welch t-testi p=0,883). Tepki ile sonraki getiri arasındaki sıra korelasyonu: 0,036 (p=0,264).

## Veri kalitesi
- Otomatik kontroller: 3/8 geçti.
- Fiyat kaynakları uyuşuyor: 41 sorun (AAPL, NVDA, MSFT, AMZN, TSLA, MU)
- Fiyatlar güncel: geçti
- Günlük %50 üstü hareket yok: geçti
- Finansallar güncel: geçti
- Gelir tablosu kendi içinde tutarlı: 1 sorun (MELI)
- Bilanço denkliği: 1 sorun (MSTR)
- Piyasa değeri ile hisse sayısı tutarlı: 2 sorun (CHTR, CMCSA)
- Para birimi: 3 sorun (ASML, CCEP, FER)
- 121 varlıkta 200 günden uzun temiz fiyat geçmişi var.
- Temizleme sırasında 1 tek günlük hatalı fiyat düzeltildi.
