# O-NexKeyboard Voice Models

OBoard (O-NexKeyboard) uygulamasının sesli yazma özelliği için sherpa-onnx streaming ASR model dosyaları.
Bu depo sadece ikili model dosyalarını barındırır, kaynak kod içermez.

## Dil paketleri (`lang-packs/`)

- `ja-zenz-v3.1-small.gguf` — Japonca gelişmiş kana → kanji dönüşümü (OBoard "Gelişmiş dönüşüm").
  Kaynak: [Miwa-Keita/zenz-v3.1-small-gguf](https://huggingface.co/Miwa-Keita/zenz-v3.1-small-gguf)
  (`ggml-model-Q5_K_M.gguf`), lisans **CC BY-SA 4.0**. Değişiklik: resmi llama.cpp'nin yükleyebilmesi
  için GGUF meta verisindeki `tokenizer.ggml.pre` değeri `gpt2-small-japanese-char` → `gpt-2` yapıldı;
  ağırlıklar aynı.
- `zh-vimeml-tiny-v1.bin` — Çince pinyin adaylarını bağlama göre yeniden sıralama (OBoard "Gelişmiş dönüşüm").
  Kaynak: [Voltline/vimeml-tiny-zh-v1](https://huggingface.co/Voltline/vimeml-tiny-zh-v1)
  (`inference/weights.pt`, `inference/tokenizer.model`), lisans **GPL-3.0-or-later** + uygulama mağazası istisnası
  (`lang-packs/zh-vimeml/LICENSE`, `LICENSE-EXCEPTION`); eğitim verisi atfı `lang-packs/zh-vimeml/NOTICE.md`.
  Değişiklik: FP32 ağırlıklar fp16'ya yuvarlanıp SentencePiece parçalarıyla tek dosyada birleştirildi.
  Karşılık gelen kaynak: özgün ağırlıklar (yukarıdaki bağlantı) + bu klasördeki dönüştürme betikleri
  (`pt_extract.py` → `spm_extract.py` → `build_vime_pack.py`).

- `tr-v1.ngram` — Türkçe sonraki kelime tahmini, kelime tamamlama ve kaydırarak yazma için 2/3/4-gram dil
  modeli (OBoard ikili biçimi v2: 300 bin kelime, budanmış sayımlar, stupid backoff; bkz. uygulamadaki
  `NgramModel.ts`). Yalnız sayım istatistikleri içerir, metin içermez. Kaynak metinler: Leipzig Corpora
  Collection, Türkçe haber/web/Vikipedi derlemleri (D. Goldhahn, T. Eckart, U. Quasthoff: *Building Large
  Monolingual Dictionaries at the Leipzig Corpora Collection*, LREC 2012; CC BY 4.0) ve OpenSubtitles
  (OPUS; P. Lison, J. Tiedemann: *OpenSubtitles2016*, LREC 2016; http://www.opensubtitles.org/).

- `en-v1.ngram` — İngilizce sonraki kelime tahmini, kelime tamamlama ve kaydırarak yazma için 2/3/4-gram dil
  modeli (OBoard ikili biçimi v2: 300 bin kelime, budanmış sayımlar, stupid backoff; bkz. uygulamadaki
  `NgramModel.ts`, tr-v1.ngram ile aynı format/yöntem). Yalnız sayım istatistikleri içerir, metin içermez.
  Kaynak metinler: Leipzig Corpora Collection, İngilizce haber (`eng_news_2020_1M`) ve web (`eng-com_web-public_2018_1M`)
  derlemleri (D. Goldhahn, T. Eckart, U. Quasthoff: *Building Large Monolingual Dictionaries at the Leipzig
  Corpora Collection*, LREC 2012; CC BY 4.0) ve OpenSubtitles (OPUS; P. Lison, J. Tiedemann: *OpenSubtitles2016*,
  LREC 2016; http://www.opensubtitles.org/, ilk 3M satır).

- `pt-v1.ngram` — Portekizce (Avrupa + Brezilya birlikte, uygulamada tek `pt` dil kodu altında)
  sonraki kelime tahmini, kelime tamamlama ve kaydırarak yazma için 2/3/4-gram dil modeli (OBoard
  ikili biçimi v2: 300 bin kelime, budanmış sayımlar, stupid backoff; bkz. uygulamadaki
  `NgramModel.ts`, tr-v1.ngram ile aynı format/yöntem). Yalnız sayım istatistikleri içerir, metin
  içermez. Kaynak metinler: Leipzig Corpora Collection, Portekizce haber (`por_news_2020_1M`) ve
  Vikipedi (`por_wikipedia_2021_1M`) derlemleri (D. Goldhahn, T. Eckart, U. Quasthoff: *Building
  Large Monolingual Dictionaries at the Leipzig Corpora Collection*, LREC 2012; CC BY 4.0) ve
  OpenSubtitles (OPUS; P. Lison, J. Tiedemann: *OpenSubtitles2016*, LREC 2016;
  http://www.opensubtitles.org/, Brezilya altyazıları ilk 2M satır + Avrupa Portekizcesi ilk 1M satır).

- `de-v1.ngram` — Almanca sonraki kelime tahmini, kelime tamamlama ve kaydırarak yazma için
  2/3/4-gram dil modeli (OBoard ikili biçimi v2: 300 bin kelime, budanmış sayımlar, stupid backoff;
  bkz. uygulamadaki `NgramModel.ts`, tr-v1.ngram ile aynı format/yöntem). Yalnız sayım istatistikleri
  içerir, metin içermez. Kaynak metinler: Leipzig Corpora Collection, Almanca haber
  (`deu_news_2020_1M`) ve Vikipedi (`deu_wikipedia_2021_1M`) derlemleri (D. Goldhahn, T. Eckart,
  U. Quasthoff: *Building Large Monolingual Dictionaries at the Leipzig Corpora Collection*,
  LREC 2012; CC BY 4.0) ve OpenSubtitles (OPUS; P. Lison, J. Tiedemann: *OpenSubtitles2016*,
  LREC 2016; http://www.opensubtitles.org/, ilk 3M satır).

- `fr-v1.ngram` — Fransızca sonraki kelime tahmini, kelime tamamlama ve kaydırarak yazma için
  2/3/4-gram dil modeli (OBoard ikili biçimi v2: 300 bin kelime, budanmış sayımlar, stupid backoff;
  bkz. uygulamadaki `NgramModel.ts`, tr-v1.ngram ile aynı format/yöntem). Kesme işareti kelime
  ayırıcı sayıldı ("l'avion" → "l", "avion"), mevcut `frenchNextMap*.ets` kuralıyla aynı. Yalnız
  sayım istatistikleri içerir, metin içermez. Kaynak metinler: Leipzig Corpora Collection, Fransızca
  haber (`fra_news_2020_1M`) ve Vikipedi (`fra_wikipedia_2021_1M`) derlemleri (D. Goldhahn,
  T. Eckart, U. Quasthoff: *Building Large Monolingual Dictionaries at the Leipzig Corpora
  Collection*, LREC 2012; CC BY 4.0) ve OpenSubtitles (OPUS; P. Lison, J. Tiedemann:
  *OpenSubtitles2016*, LREC 2016; http://www.opensubtitles.org/, ilk 3M satır).

- `es-v1.ngram` — İspanyolca sonraki kelime tahmini, kelime tamamlama ve kaydırarak yazma için
  2/3/4-gram dil modeli (OBoard ikili biçimi v2: 300 bin kelime, budanmış sayımlar, stupid backoff;
  bkz. uygulamadaki `NgramModel.ts`, tr-v1.ngram ile aynı format/yöntem). Yalnız sayım istatistikleri
  içerir, metin içermez. Kaynak metinler: Leipzig Corpora Collection, İspanyolca haber
  (`spa_news_2020_1M`) ve Vikipedi (`spa_wikipedia_2021_1M`) derlemleri (D. Goldhahn, T. Eckart,
  U. Quasthoff: *Building Large Monolingual Dictionaries at the Leipzig Corpora Collection*,
  LREC 2012; CC BY 4.0) ve OpenSubtitles (OPUS; P. Lison, J. Tiedemann: *OpenSubtitles2016*,
  LREC 2016; http://www.opensubtitles.org/, ilk 3M satır).

- `it-v1.ngram` — İtalyanca sonraki kelime tahmini, kelime tamamlama ve kaydırarak yazma için
  2/3/4-gram dil modeli (OBoard ikili biçimi v2: 300 bin kelime, budanmış sayımlar, stupid backoff;
  bkz. uygulamadaki `NgramModel.ts`, tr-v1.ngram ile aynı format/yöntem). Kesme işareti Fransızca
  ile aynı kuralla kelime ayırıcı sayıldı. Yalnız sayım istatistikleri içerir, metin içermez.
  Kaynak metinler: Leipzig Corpora Collection, İtalyanca haber (`ita_news_2020_1M`) ve Vikipedi
  (`ita_wikipedia_2021_1M`) derlemleri (D. Goldhahn, T. Eckart, U. Quasthoff: *Building Large
  Monolingual Dictionaries at the Leipzig Corpora Collection*, LREC 2012; CC BY 4.0) ve
  OpenSubtitles (OPUS; P. Lison, J. Tiedemann: *OpenSubtitles2016*, LREC 2016;
  http://www.opensubtitles.org/, ilk 3M satır).

- `ru-v1.ngram` — Rusça sonraki kelime tahmini, kelime tamamlama ve kaydırarak yazma için 2/3/4-gram
  dil modeli (OBoard ikili biçimi v2: 300 bin kelime, budanmış sayımlar, stupid backoff; bkz.
  uygulamadaki `NgramModel.ts`, tr-v1.ngram ile aynı format/yöntem). Yalnız sayım istatistikleri
  içerir, metin içermez. Kaynak metinler: Leipzig Corpora Collection, Rusça haber
  (`rus_news_2020_1M`) ve Vikipedi (`rus_wikipedia_2021_1M`) derlemleri (D. Goldhahn, T. Eckart,
  U. Quasthoff: *Building Large Monolingual Dictionaries at the Leipzig Corpora Collection*,
  LREC 2012; CC BY 4.0) ve OpenSubtitles (OPUS; P. Lison, J. Tiedemann: *OpenSubtitles2016*,
  LREC 2016; http://www.opensubtitles.org/, ilk 3M satır).

- `el-v1.ngram` — Yunanca sonraki kelime tahmini, kelime tamamlama ve kaydırarak yazma için
  2/3/4-gram dil modeli (OBoard ikili biçimi v2: 300 bin kelime, budanmış sayımlar, stupid backoff;
  bkz. uygulamadaki `NgramModel.ts`, tr-v1.ngram ile aynı format/yöntem). Yalnız sayım
  istatistikleri içerir, metin içermez. Kaynak metinler: Leipzig Corpora Collection, Yunanca haber
  (`ell_news_2020_1M`) ve Vikipedi (`ell_wikipedia_2021_1M`) derlemleri (D. Goldhahn, T. Eckart,
  U. Quasthoff: *Building Large Monolingual Dictionaries at the Leipzig Corpora Collection*,
  LREC 2012; CC BY 4.0) ve OpenSubtitles (OPUS; P. Lison, J. Tiedemann: *OpenSubtitles2016*,
  LREC 2016; http://www.opensubtitles.org/, ilk 3M satır).

- `ar-v1.ngram` -- Arapca sonraki kelime tahmini, kelime tamamlama ve kaydirarak yazma icin
  2/3/4-gram dil modeli (OBoard ikili bicimi v2: 300 bin kelime, budanmis sayimlar, stupid backoff;
  bkz. uygulamadaki `NgramModel.ts`, tr-v1.ngram ile ayni format/yontem). Arapca icin uygulamada
  daha once hic sonraki-kelime tahmini yoktu -- bu paket yeni bir ozellik (yukseltme degil).
  Teskil (hareke/tashkeel) isaretleri tokenize edilmeden once temizlendi. Yalniz sayim
  istatistikleri icerir, metin icermez. Kaynak metinler: Leipzig Corpora Collection, Arapca haber
  (`ara_news_2020_1M`) ve Vikipedi (`ara_wikipedia_2021_1M`) derlemleri (D. Goldhahn, T. Eckart,
  U. Quasthoff: *Building Large Monolingual Dictionaries at the Leipzig Corpora Collection*,
  LREC 2012; CC BY 4.0) ve OpenSubtitles (OPUS; P. Lison, J. Tiedemann: *OpenSubtitles2016*,
  LREC 2016; http://www.opensubtitles.org/, ilk 3M satir).

- `bg-v1.ngram` -- Bulgarca sonraki kelime tahmini, kelime tamamlama ve kaydirarak yazma icin
  2/3/4-gram dil modeli (OBoard ikili bicimi v2: 300 bin kelime, budanmis sayimlar, stupid backoff;
  bkz. uygulamadaki `NgramModel.ts`, tr-v1.ngram ile ayni format/yontem). Yalniz sayim
  istatistikleri icerir, metin icermez. Kaynak metinler: Leipzig Corpora Collection, Bulgarca haber
  (`bul_news_2020_1M`) ve Vikipedi (`bul_wikipedia_2021_1M`) derlemleri (D. Goldhahn, T. Eckart,
  U. Quasthoff: *Building Large Monolingual Dictionaries at the Leipzig Corpora Collection*,
  LREC 2012; CC BY 4.0) ve OpenSubtitles (OPUS; P. Lison, J. Tiedemann: *OpenSubtitles2016*,
  LREC 2016; http://www.opensubtitles.org/, ilk 3M satir).

- `fa-v1.ngram` -- Farsca sonraki kelime tahmini, kelime tamamlama ve kaydirarak yazma icin
  2/3/4-gram dil modeli (OBoard ikili bicimi v2: 300 bin kelime, budanmis sayimlar, stupid backoff;
  bkz. uygulamadaki `NgramModel.ts`, tr-v1.ngram ile ayni format/yontem). Teskil isaretleri
  tokenize edilmeden once temizlendi (ar-v1.ngram ile ayni yontem). Yalniz sayim istatistikleri
  icerir, metin icermez. Kaynak metinler: Leipzig Corpora Collection, Farsca haber
  (`fas_newscrawl_2011_1M`) ve Vikipedi (`pes_wikipedia_2021_1M`) derlemleri (D. Goldhahn,
  T. Eckart, U. Quasthoff: *Building Large Monolingual Dictionaries at the Leipzig Corpora
  Collection*, LREC 2012; CC BY 4.0) ve OpenSubtitles (OPUS; P. Lison, J. Tiedemann:
  *OpenSubtitles2016*, LREC 2016; http://www.opensubtitles.org/, ilk 3M satir).

- `uk-v1.ngram` -- Ukraynaca sonraki kelime tahmini, kelime tamamlama ve kaydirarak yazma icin
  2/3/4-gram dil modeli (OBoard ikili bicimi v2: 300 bin kelime, budanmis sayimlar, stupid backoff;
  bkz. uygulamadaki `NgramModel.ts`, tr-v1.ngram ile ayni format/yontem). Kesme isareti tutuldu
  (Ukraynacada "п'ять", "об'єкт" gibi gercek bir yazim harfi, Fransizca/Italyancadaki gibi bir
  ayirma isareti degil). Yalniz sayim istatistikleri icerir, metin icermez. Kaynak metinler:
  Leipzig Corpora Collection, Ukraynaca haber (`ukr_news_2020_1M`) ve Vikipedi
  (`ukr_wikipedia_2021_1M`) derlemleri (D. Goldhahn, T. Eckart, U. Quasthoff: *Building Large
  Monolingual Dictionaries at the Leipzig Corpora Collection*, LREC 2012; CC BY 4.0) ve
  OpenSubtitles (OPUS; P. Lison, J. Tiedemann: *OpenSubtitles2016*, LREC 2016;
  http://www.opensubtitles.org/, tum korpus ~1.26M satir).

- `ko-v1.ngram` — Korece sonraki kelime tahmini ve kelime tamamlama için 2/3/4-gram dil modeli (OBoard
  ikili biçimi v2: 300 bin kelime (eojeol), budanmış sayımlar, stupid backoff; bkz. uygulamadaki
  `NgramModel.ts`). Kelimeler jamo'ya ayrıştırılmış "anahtar" biçiminde saklanır (안녕 → ㅇㅏㄴㄴㅕㅇ;
  bkz. `ScriptKeyCodec.ts`), böylece yazılırken ekrandaki yarım hece de önek sayılır. Yalnız sayım
  istatistikleri içerir, metin içermez. Kaynak metinler: Leipzig Corpora Collection, Korece haber
  (`kor_news_2019/2020/2022_1M`, `kor_newscrawl_2015/2016_1M`) ve Vikipedi (`kor_wikipedia_2016/2021_1M`)
  derlemleri (D. Goldhahn, T. Eckart, U. Quasthoff: *Building Large Monolingual Dictionaries at the Leipzig
  Corpora Collection*, LREC 2012; CC BY 4.0) ve OpenSubtitles (OPUS; P. Lison, J. Tiedemann:
  *OpenSubtitles2016*, LREC 2016; http://www.opensubtitles.org/). Tatoeba Korece cümleleri test için
  eğitimden çıkarıldı.

- `am-v1.ngram` — Amharca sonraki kelime tahmini ve kelime tamamlama için 2/3/4-gram dil modeli (OBoard
  ikili biçimi v2: 300 bin kelime, budanmış sayımlar, stupid backoff). Kelimeler fidel heceleri yalın
  ünsüz + biçim rakamı olarak ayrıştırılmış "anahtar" biçiminde saklanır (ሰላም → ስ0ል3ም; bkz.
  `ScriptKeyCodec.ts`). Yalnız sayım istatistikleri içerir, metin içermez. Kaynak metinler: Leipzig
  Corpora Collection (`amh_community_2017`, `amh_wikipedia_2016_30K`, `amh_wikipedia_2021_30K`; CC BY 4.0)
  ve CC-100 Amharca (A. Conneau ve ark., *Unsupervised Cross-lingual Representation Learning at Scale*,
  ACL 2020; G. Wenzek ve ark., *CCNet*, LREC 2020; Common Crawl kullanım koşullarına tabi).

- `pl-v1.ngram` — Lehçe sonraki kelime tahmini, kelime tamamlama ve kaydırarak yazma için 2/3/4-gram dil
  modeli (OBoard ikili biçimi v2: 300 bin kelime, budanmış sayımlar, stupid backoff; bkz. uygulamadaki
  `NgramModel.ts`, tr-v1.ngram ile aynı format/yöntem). Yalnız sayım istatistikleri içerir, metin içermez.
  Kaynak metinler: Leipzig Corpora Collection, Lehçe haber (`pol_news_2020_1M`, `pol_newscrawl_2018_1M`)
  ve Vikipedi (`pol_wikipedia_2021_1M`) derlemleri (D. Goldhahn, T. Eckart, U. Quasthoff: *Building Large
  Monolingual Dictionaries at the Leipzig Corpora Collection*, LREC 2012; CC BY 4.0) ve OpenSubtitles
  (OPUS; P. Lison, J. Tiedemann: *OpenSubtitles2016*, LREC 2016; http://www.opensubtitles.org/, ilk 15M
  satır). Tatoeba Lehçe test cümleleri eğitimden çıkarıldı.
- `tl-v1.ngram` — Filipince (Tagalog) sonraki kelime tahmini, kelime tamamlama ve kaydırarak yazma için 2/3/4-gram dil
  modeli (120 bin kelime, tireli kelimeler tek kelime). Kelime dizisi istatistikleri; kaynaklar: Leipzig Corpora
  Collection `tgl_community_2017` ve `tgl_wikipedia_2021_100K` (Goldhahn, Eckart, Quasthoff, LREC 2012; CC BY 4.0),
  OpenSubtitles v2024 (OPUS; Lison, Tiedemann, LREC 2016), Tatoeba (CC BY 2.0 FR). Ölçüm (ayrılmış 3000 Tatoeba
  cümlesi): NWP@3 %39,2, KSS %51,5.

### Parçalar (`lang-packs/parts/`)

Aynı dosyaların 19 MB'lık parçaları (`split -b 19922944 -d -a 2`; `cat *.part* >` ile birleşir, bayt bayt aynı).
GitHub'a erişilemeyen yerlerde (ör. Çin) uygulama bunları jsDelivr üzerinden indirir; jsDelivr tek dosyada
20 MB üstünü vermiyor.

## Sesli yazma: Lehçe (`voice-models-v1` sürümünde `pl-*`)

- `pl-encoder.int8.onnx`, `pl-decoder.int8.onnx`, `pl-joiner.int8.onnx`, `pl-tokens.txt` — NVIDIA NeMo FastConformer
  Hybrid Large (be, de, en, es, fr, hr, it, pl, ru, uk), akışsız. ONNX dışa aktarımı:
  [k2-fsa/sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx/releases/tag/asr-models)
  (`sherpa-onnx-nemo-fast-conformer-transducer-be-de-en-es-fr-hr-it-pl-ru-uk-20k-int8`), dosyalar değiştirilmedi.
  Model NVIDIA'nın [NGC kullanım koşullarına](https://ngc.nvidia.com/legal/terms) tabidir.
- `pl-silero_vad.onnx` — [Silero VAD](https://github.com/snakers4/silero-vad), MIT.
