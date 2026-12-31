# Çiz Bakalım

Quick, Draw! veri setiyle eğitilmiş üç modelle oynanan Türkçe çizim oyunu. BMT448 Derin Öğrenmeye Giriş dönem projesi.

![Ana sayfa](gorseller/ana_sayfa.png)

## Oyun modları

- **Sen çiz:** Verilen kelimeyi 20 saniyede çizersin, model çizerken canlı tahmin eder. Yeterince emin olmadan ve aynı tahminde art arda karar kılmadan söylemez. "Tahmin modeli" menüsünden CNN, Kalem LSTM ya da ikisi birlikte seçilebilir.
- **Model çizsin:** Model çizer, sen ne olduğunu yazarsın. Türkçe ve İngilizce cevap kabul edilir.
- **İki kişi yarışsın:** İki oyuncu aynı kelimeyi sırayla çizer, modele daha kısa sürede bildiren turu alır. 5 tur sürer. Hakem her zaman iki tahmin modeli birliktedir.

## Modeller

| | Tahmin eden: CNN | Tahmin eden: Kalem LSTM | Çizen: LSTM |
|---|---|---|---|
| Mimari | Artık bağlantılı CNN | İki katmanlı, çift yönlü LSTM | LSTM + karışım yoğunluk ağı (Sketch-RNN kod çözücüsü mantığı) |
| Girdi | 32×32 gri görüntü | Kalemin konumu, hareketi ve kalktığı yerler | Sınıf ve önceki kalem hareketi |
| Çıktı | 300 sınıf için olasılık | 300 sınıf için olasılık | Bir sonraki kalem hareketi (dx, dy, kalem durumu) |
| Eğitim verisi | Sınıf başına 10.000 çizim, toplam 3 milyon | CNN ile aynı | Sınıf başına en fazla 4.000 çizim |
| Epoch | 8 | 8 | 8 |

Tahmin modellerinin eğitim çizimlerinin %30'u yarım bırakıldı, çünkü oyunda model bitmemiş çizimleri de görüyor. 345 sınıftan tek hamlede biten şekiller ve birbirine çok benzeyen 45 sınıf çıkarıldı.

## Sonuçlar

CNN, eğitimde kullanılmayan 150.000 doğrulama çiziminde (sınıf başına 500):

| Ölçüt | Doğruluk |
|---|---|
| İlk tahmin | %81,4 |
| İlk üç tahmin | %94,0 |

![Eğitim grafiği](gorseller/egitim_grafigi.png)

CNN bitmemiş çizimde ne kadar doğru biliyor:

![Yarım çizimde doğruluk](gorseller/yarim_cizim_dogrulugu.png)

Çizen modelin ürettiği örnekler:

![Modelin çizimleri](gorseller/model_cizimleri.png)

Her sınıf için 40 çizim üretildi, CNN'in en çok benzettiği 10 tanesi seçildi. Oyunda bunların en fazla 4'ü kullanılıyor. Anlaşılması zor 31 sınıf "Model çizsin" modundan çıkarıldı.

## Model karşılaştırması

Sitenin ilk sürümünde yalnızca CNN vardı. Bu CNN, hiçbir modelin görmediği ayrı 150.000 test çiziminde (sınıf başına 500) başka modellerle karşılaştırıldı. Tabloda ilk tahmin doğruluğu (%) var.

| Model | Parametre (milyon) | %25 çizim | %50 çizim | %75 çizim | %100 çizim |
|---|---|---|---|---|---|
| Basit CNN | 0,71 | 4,2 | 30,1 | 59,7 | 75,1 |
| Tam çizimle CNN | 2,83 | 2,3 | 20,4 | 58,6 | 82,2 |
| CNN (ilk model) | 2,83 | 5,7 | 37,5 | 66,8 | 81,3 |
| Kalem LSTM | 2,42 | 8,0 | 44,7 | 71,9 | 85,5 |
| İkisi birlikte (CNN + Kalem LSTM) | 5,25 | 7,2 | 43,9 | 72,5 | 86,0 |

- **Yarım çizimle eğitmek**, çizimin yarısı görüldüğünde doğruluğu 17,1 puan artırdı, tam çizimde 0,9 puan azalttı.
- **Kalem LSTM** resme değil kalem hareketlerine bakar ve CNN'i dört aşamada da geçti.
- **İkisi birlikte** tam çizimde en yüksek sonucu verdi. Oyunda başlangıçta bu seçenek seçilidir. Çizimin ilk yarısında Kalem LSTM tek başına biraz daha iyidir.
- Oranlar veri setindeki çizimlerden geliyor, oyuncuların fareyle ya da parmakla çizdiklerinde ayrıca ölçülmedi.
- Her model bir kez eğitildi, bu yüzden 1 puan civarındaki farklar kesin sayılmamalı.

![Model karşılaştırması](gorseller/karsilastirma.png)

CNN'in emin olup yanıldığı çizimlerde, cevabı en çok destekleyen bölgeler (Grad-CAM):

![Isı haritası](gorseller/isi_haritasi_yanlis.png)

## Çalıştırma

Sunucu ya da kurulum gerekmez, tahmin tarayıcının içinde çalışır. Yerelde denemek için:

```
python -m http.server 8000
```

Sonra `http://localhost:8000` adresini aç. `index.html` dosyasına çift tıklamak yetmez, tarayıcı model dosyalarını yüklemez.

Modelleri yeniden eğitmek için `egitim/quickdraw_300_kaggle.ipynb` dosyasını Kaggle'da GPU T4 x2 ve internet açıkken çalıştır. Karşılaştırmayı tekrarlamak için aynı ayarlarla `egitim/quickdraw_300_karsilastirma.ipynb` dosyasını çalıştır.

## Klasörler

- `index.html`: site ve oyun
- `model/`: sitenin kullandığı iki tahmin modeli, sınıf listesi ve çizimler
- `egitim/`: eğitim, ölçüm ve karşılaştırma defterleri, ONNX modeli
- `gorseller/`: grafikler ve ekran görüntüleri

## Hazırlayanlar

[Işıl Cemre](https://github.com/isilcemre) ve [Nisa Nur Yondemir](https://github.com/NisaNurYondemir)

## Veri

[Quick, Draw! veri seti](https://github.com/googlecreativelab/quickdraw-dataset), Google, CC BY 4.0.
