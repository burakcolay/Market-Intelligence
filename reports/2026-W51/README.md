# Haftalık piyasa raporu · 2026-W51

_Otomatik üretildi: 2026-12-18 kapanış verisiyle. Kaynak kod: [`analytics/`](../../analytics). Yatırım tavsiyesi değildir._

## Özet
- Nasdaq 100 düşüş trendinde (200 günlük ortalamanın altında) ve oynaklık uzun dönem normaline göre yüksek. Düşüş trendinde oynaklığın yüksek olması, satışın panik tarafına geçtiğini gösterebilir.
- Son bir ayda en güçlü sektör Teknoloji, en zayıfı Ulaştırma. Para büyüme ve döngüsel tarafa kayıyor.
- 10Y faiz ↔ Nasdaq 100 ilişkisi bir yıl öncesine göre belirgin güçlendi. İki varlık artık daha çok birlikte hareket ediyor; birini diğerine karşı çeşitlendirme aracı olarak kullanmak eskisi kadar işe yaramaz.
- Bilanço açıklamalarından sonraki iki günde hisseler, sıradan iki günlük dönemlere göre yaklaşık 2,8 kat fazla oynuyor (960 bilanço). İlk tepkinin yönü sonraki iki ayı açıklamıyor (p=0,87): büyük şirketlerde bilanço haberi hızla fiyatlanıyor, sürüklenme görülmüyor.
- Yöneticilerin piyasadan alım yaptığı 18 olayda (18 şirket) hisse sonraki iki ayda piyasaya göre ortalama 10,1 puan fazla getiri sağladı; ancak örnek küçük ve fark istatistiksel olarak anlamlı değil, tek başına sinyal sayılmamalı.
- Nasdaq 100 hisselerinin yaklaşık yüzde 56 kadarı 200 günlük ortalamasının üstünde. Katılım orta düzeyde.
- Kümeleme modeline göre piyasa 23 işlem günüdür 'Stres' rejiminde. Geçmişte bu rejimdeki günlerin ardından gelen 20 işlem gününde Nasdaq 100 ortalama yüzde 4,6 değişti ve dönemlerin yüzde 73 kadarında yükseldi. Bu bir tahmin değil, benzer dönemlerin geçmiş davranışı.
- Bir sonraki işlem günü için beklenen Nasdaq 100 aralığı (en yüksek ile en düşük arası) yaklaşık %1,81, yani 503 puan civarı; geçmiş isabete göre 10 günün 8'inde 273 ile 739 puan arasında kalır. Model, görmediği son dönemde basit kurallardan (dünün aralığı, son ayın ortalaması) yaklaşık yüzde 6 daha isabetli.
- Takvim etkileri 2000 yılından bu yana 20 ayrı iddiayla test edildi: düzeltmesiz bakılınca 2 tanesi anlamlı görünüyor, çoklu test düzeltmesinden sonra 0 tanesi kalıyor. Yaygın takvim efsanelerinin hiçbiri bu veride doğrulanmıyor; çoğu, şans eseri anlamlı görünen sonuçlardan ibaret.
- Son iki haftada getirisi ya da hacmi kendi normalinin çok dışına çıkan varlıklar: AAPL, ADBE, ADP, ADSK, AMGN, AVGO. Bu günlerin arkasında genellikle bilanço, haber ya da endeks değişikliği olur.

## Sektörler
![Sektörler](sektorler.png)

| Sektör | 1 hafta % | 1 ay % | 3 ay % | Öncü | Geride kalan |
|---|---|---|---|---|---|
| Teknoloji | 5,1 | 8,1 | 3,0 | FTNT | MSTR |
| İletişim | 1,2 | 7,8 | 3,9 | CHTR | TTWO |
| Sanayi | 0,7 | 3,8 | 2,8 | AXON | LULU |
| Yarı iletken | 10,6 | 3,0 | −16,4 | MU | LRCX |
| Havacılık ve uzay | −0,1 | 2,2 | 10,5 | HON | HON |
| Otomotiv | 5,6 | 2,0 | −1,5 | TSLA | PCAR |
| Sağlık | −0,7 | 1,4 | 14,8 | BIIB | GILD |
| Tüketici hizmetleri | −2,4 | 0,2 | −0,3 | DASH | PYPL |
| Perakende | 1,3 | −0,2 | 5,8 | PDD | ROST |
| Seyahat ve eğlence | −2,6 | −0,9 | 6,5 | ABNB | MAR |
| Enerji ve kamu hizmeti | 5,2 | −1,7 | 2,4 | CEG | EXC |
| Gıda ve içecek | 0,2 | −3,2 | 6,6 | PEP | KHC |
| Ulaştırma | −0,3 | −4,7 | 0,7 | ODFL | CSX |

## Haftanın en çok yükselen ve düşen hisseleri
| Kod | Şirket | 1 hafta % | 1 ay % |
|---|---|---|---|
| ARM | ARM | 24,4 | 6,8 |
| DDOG | Datadog | 22,8 | 21,5 |
| AMD | Advanced Micro Devices | 22,0 | −3,3 |
| CEG | Constellation Energy | 21,1 | 4,2 |
| PLTR | Palantir Technologies | 13,6 | 30,4 |
| TTWO | Take Two Interactive Software | −9,5 | −3,0 |
| CSGP | Costar Group | −6,5 | 1,9 |
| AZN | Astrazeneca | −6,2 | −3,1 |
| GILD | Gilead Sciences | −5,3 | −6,9 |
| LULU | lululemon athletica | −5,2 | −18,2 |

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
| AVGO | 0,35 | 7,8 | 4,4 |
| PANW | 0,24 | 31,1 | 0,8 |
| CSCO | 0,20 | 18,0 | 1,1 |
| COST | 0,19 | 19,3 | 1,0 |
| TSLA | 0,18 | 4,8 | 3,8 |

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
| nötr | 320 | −0,90 | −1,31 | 0,190 |
| olumlu | 320 | 0,56 | 0,61 | 0,540 |

Olumlu ve olumsuz grup farkı: 0,22 puan (Welch t-testi p=0,875). Tepki ile sonraki getiri arasındaki sıra korelasyonu: 0,037 (p=0,256).

## Veri kalitesi
- Otomatik kontroller: 4/8 geçti.
- Fiyat kaynakları uyuşuyor: geçti
- Fiyatlar güncel: geçti
- Günlük %50 üstü hareket yok: geçti
- Finansallar güncel: geçti
- Gelir tablosu kendi içinde tutarlı: 1 sorun (MELI)
- Bilanço denkliği: 1 sorun (MSTR)
- Piyasa değeri ile hisse sayısı tutarlı: 2 sorun (CHTR, CMCSA)
- Para birimi: 3 sorun (ASML, CCEP, FER)
- 121 varlıkta 200 günden uzun temiz fiyat geçmişi var.
- Temizleme sırasında 1 tek günlük hatalı fiyat düzeltildi.
