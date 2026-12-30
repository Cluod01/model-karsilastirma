<div align="center">

<b>🇹🇷 Türkçe</b> | <a href="./README.en.md">🇬🇧 English</a>

</div>

# RUGD Arazi Sınıflandırma: YOLO26n-cls, ResNet-50 ve ViT-B/16

RUGD veri setindeki arazi görüntülerinin baskın yüzey sınıfına göre sınıflandırılması ve üç mimarinin aynı koşullarda karşılaştırılması. Bitirme projesi, Elektrik Elektronik Mühendisliği, Bilecik Şeyh Edebali Üniversitesi.

Tüm kod tek defterde: [`rugd_siniflandirma.ipynb`](rugd_siniflandirma.ipynb)

## Yöntem

- **Etiket:** Her görüntünün etiketi, segmentasyon maskesinde en çok piksel kaplayan sınıftır. Eğitimde en az 40, testte en az 5 görüntüsü olan sınıflar tutulur.
- **Bölme:** Test kümesi sabittir. Doğrulama kümesi, bir videonun kareleri hem eğitime hem doğrulamaya düşmeyecek şekilde sekans bazında ayrılır.
- **Eğitim:** ImageNet-1k ön eğitimi, AdamW, en fazla 30 epoch, doğrulama makro-F1 ile model seçimi ve erken durdurma, 3 tohum (42, 100, 2024).
- **İstatistik:** Sekans ve blok bazlı bootstrap güven aralıkları, Holm düzeltmeli McNemar testi.
- **Ek deneyler:** Sınıf ağırlığı, temiz eğitim alt kümesi, en-boy oranı, sıfırdan eğitim, yama karıştırma ve eğitim dışı sınıf (OOD) analizi.
- **Nitel analiz:** Üç modelin aynı test karelerindeki tahminleri yan yana gösterilir.

## Çalıştırma (Kaggle)

1. Defteri Kaggle'a yükle (*File > Import Notebook*).
2. *Accelerator* için `GPU T4 x2`, *Internet* için `On` seç.
3. RUGD `.tar` dosyasını (Dataset Ninja biçimi) *Add Input* ile ekle. Eklenmezse defter dosyayı internetten indirmeyi dener.
4. *Save & Run All* ile çalıştır.

9 ana eğitim ve 13 ek deney vardır, çalışma saatler sürer. Süre bütçesi (`TIME_BUDGET_H`) dolunca kalan ek deneyler atlanır. Yarım kalan işi sürdürmek için önceki sürümün çıktısını deftere girdi olarak ekle: biten deneyler yeniden eğitilmez.

Başka bir ortamda çalıştırmak için `pip install -r requirements.txt` yap ve ayarlar hücresindeki `ROOT` ile `INPUT_DIR` yollarını değiştir.

## Çıktılar

`/kaggle/working/rugd_sonuclar_v2/<ayar kodu>/` altına yazılır.

| Dosya | İçerik |
|---|---|
| `ana_sonuc_tablosu.csv` | Üç modelin ortalama ± standart sapma sonuçları |
| `makro_f1_guven_araligi.csv`, `makro_f1_farklari.csv`, `mcnemar.csv` | İstatistiksel karşılaştırma |
| `ek_deney_tablosu.csv`, `yama_karistirma.csv` | Ek deneyler |
| `ood_tablosu.csv`, `ood_atanan_siniflar.csv` | Eğitim dışı sınıflar |
| `<model>_matris_roc.png`, `<model>_hatalar.png` | Karmaşıklık matrisi, ROC ve hata örnekleri |
| `uc_model_test_karsilastirma.png` | Üçü de doğru, ayrışan ve üçü de yanlış kareler |
| `sinif_bazli_test_tahminleri.png` | Her sınıftan eşit aralıklı test kareleri |
| `ood_atilan_siniflar_test_ornekleri.png` | Eğitim dışı sınıflara atanan etiketler |

## Sınırlılıklar

- Test kümesinde az sayıda sekans vardır, bu yüzden sekans bazlı güven aralıkları kabadır.
- Öğrenme oranı mimariye göre farklıdır ve ayrıca arama yapılmamıştır.
- Ultralytics, YOLO eğitiminde ayrıca EMA ve gradyan kırpma kullanır.
- Ek deneyler tek tohumla yapılır.

## Veri seti

RUGD görüntüleri bu depoda yer almaz. Kaynak: M. Wigness ve ark., "A RUGD Dataset for Autonomous Navigation and Visual Perception in Unstructured Outdoor Environments", IROS 2019.
