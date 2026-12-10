# beacon/

OBoard kullanım sayımı için yedek yol. Telefon kendi istatistik sunucusuna (stats.onurhan.com.tr,
Cloudflare) bir günden uzun süre ulaşamazsa, o gün kullandığı dilin `g-<dil>.txt` dosyasını ve
`active.txt`'yi jsDelivr'dan (gcore/fastly) bir kez ister. Sunucu jsDelivr'ın herkese açık dosya
istatistiklerinden günlük istek sayılarını okur. Dosyaların içeriği önemsizdir (`1`); adları değişmemeli.
