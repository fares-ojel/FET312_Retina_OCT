# Rapor Taslak Verileri
## Problem ve kapsam
Retinal OCT görüntülerinden 4 sınıflı hastalık sınıflandırması (klinik karar destek). Proje önerisinde Kermany (2018) veri seti (OCT + Chest X-Ray, ~5,4 GB) genel olarak tanımlanmıştır. Bu çalışmada yalnızca eldeki 4 sınıflı retinal OCT alt kümesi (CNV, DME, DRUSEN, Healthy/NORMAL) kullanılmıştır; Chest X-Ray dahil değildir. Eski projede 'Optik Disk' ifadesi geçse de görüntüler makula OCT kesitleridir.

## Veri temizleme ve bölme
```json
{
 "toplam_dosya": 7139,
 "kopya_grubu": 636,
 "fazla_kopya_dosya": 646,
 "bolmeler_arasi_kopya_grubu": 32,
 "farkli_sinifta_kopya_grubu": 0,
 "hasta_sayisi": 797,
 "birden_fazla_sinifta_gorulen_hasta": 85,
 "ortak_hasta_train_val": 8,
 "etkilenen_val_goruntu_train_ile": 132,
 "ortak_hasta_train_test": 119,
 "etkilenen_test_goruntu_train_ile": 463,
 "ortak_hasta_val_test": 11,
 "etkilenen_test_goruntu_val_ile": 23,
 "temiz_goruntu": 6493
}
```
```
split       train  val  test
class_name                  
CNV           615  144   132
DME           823  177   177
DRUSEN        884  190   190
Healthy      2212  475   474
TOPLAM       4534  986   973
```

Protokol: hasta/kopya gruplu tabakalı 70/15/15 bölme; normalizasyon ve sınıf ağırlıkları yalnızca eğitimden; seçimler yalnızca doğrulamada; test en sonda.

## Karşılaştırma
| Model | Eğitilebilir Parametre | Toplam Parametre | Dondurulan Katmanlar | Dönem / Süre (sn) | Val Macro F1 | Test Accuracy | Test Macro Recall | Test Macro F1 | Test ROC-AUC |
|---|---|---|---|---|---|---|---|---|---|
| Taban (Çoğunluk) | 0 | 0 | - | - / 0 ± 0 | 0.1626 ± 0.0000 | 0.4872 ± 0.0000 | 0.2500 ± 0.0000 | 0.1638 ± 0.0000 | 0.5000 ± 0.0000 |
| Taban (Lojistik Reg.) | 4100 | 4100 | - | - / 15 ± 0 | 0.3905 ± 0.0000 | 0.4296 ± 0.0000 | 0.3555 ± 0.0000 | 0.3602 ± 0.0000 | 0.6172 ± 0.0000 |
| Model A | 388868 | 388868 | yok | 15.0 ± 0.0 / 78 ± 0 | 0.8361 ± 0.0145 | 0.8784 ± 0.0224 | 0.8821 ± 0.0173 | 0.8676 ± 0.0244 | 0.9696 ± 0.0049 |
| Model B1 | 5124 | 4012672 | features[0-8] | 15.0 ± 0.0 / 68 ± 2 | 0.7470 ± 0.0125 | 0.8575 ± 0.0021 | 0.8129 ± 0.0062 | 0.8238 ± 0.0046 | 0.9683 ± 0.0003 |
| Model B2 | 3160864 | 4012672 | features[0-5] | 10.7 ± 2.1 / 62 ± 11 | **0.9031 ± 0.0078** | **0.9469 ± 0.0039** | **0.9327 ± 0.0049** | **0.9365 ± 0.0049** | **0.9930 ± 0.0002** |
| Model B3 | 4012672 | 4012672 | yok | 15.0 ± 0.0 / 200 ± 3 | 0.8905 ± 0.0034 | 0.9428 ± 0.0006 | 0.9236 ± 0.0044 | 0.9331 ± 0.0011 | 0.9914 ± 0.0005 |

## Gerekçeli yorum
- Aktarım öğrenmesi yardımcı oldu (fark, tohumlar arası dalgalanmadan büyük). Test Macro F1: Model A 0.8676, Model B2 0.9365, lojistik regresyon 0.3602.
- Doğrulama kümesine göre en iyi senaryo **Model B2** (val Macro F1 0.9031).
- Model A: en iyi dönemde eğitim–doğrulama Macro F1 farkı +0.033; test Macro F1 0.8676.
- Model B1: en iyi dönemde eğitim–doğrulama Macro F1 farkı +0.134; test Macro F1 0.8238.
- Model B2: en iyi dönemde eğitim–doğrulama Macro F1 farkı +0.066; test Macro F1 0.9365.
- Model B3: en iyi dönemde eğitim–doğrulama Macro F1 farkı +0.076; test Macro F1 0.9331.
- İnce ayarın B1'i geçmesi, donmuş ImageNet özniteliklerinin (doğal, renkli fotoğraflar) gri tonlu OCT dokusu için tek başına yeterli olmadığı yorumuyla uyumludur.
- Not: Eğitim–doğrulama farkında eğitim skoru artırılmış veri ve train modunda ölçülür. Sonuçlar tek bir bölmeye aittir; 3 tohum bölme belirsizliğini ölçmez.

## Model A ablation ve arama
Deneme: 6 ablation + 8 rastgele arama. Seçilen: `{'w': 32, 'bn': False, 'dropout': 0.0, 'wd': 0.0, 'aug': False, 'es': True, 'lr': 0.001, 'bs': 64}`

```
           deney  val_macro_f1  parametre  donem
     1 Temel CNN      0.782529     388868     10
    2 +BatchNorm      0.578345     389348     10
      3 +Dropout      0.721149     389348     10
  4 +WeightDecay      0.734888     389348     10
      5 +Artırma      0.584103     389348     10
6 +ErkenDurdurma      0.571022     389348      7
         arama-1      0.594767     388868     10
         arama-2      0.782069     219076     10
         arama-3      0.662554     388868     10
         arama-4      0.769922     873604     10
         arama-5      0.748937     388868     10
         arama-6      0.162560     873604      5
         arama-7      0.668070     388868     10
         arama-8      0.588978     873604     10
```

## Hata analizi
### Model A (tohum 2026)
- Hata sayısı: 94/973. En sık karışıklıklar: Healthy→DME (21), DRUSEN→Healthy (21), Healthy→DRUSEN (16).
- Ortalama güven: yanlışlarda 0.702, doğrularda 0.892.
- Ortalama kontrast (piksel SS): yanlışlarda 49.4, doğrularda 52.2.
```
              precision    recall  f1-score   support

         CNV     0.8776    0.9773    0.9247       132
         DME     0.8641    0.8983    0.8809       177
      DRUSEN     0.8902    0.8105    0.8485       190
     Healthy     0.9318    0.9219    0.9268       474

    accuracy                         0.9034       973
   macro avg     0.8909    0.9020    0.8952       973
weighted avg     0.9040    0.9034    0.9029       973
```
### Model B2 (tohum 123)
- Hata sayısı: 56/973. En sık karışıklıklar: CNV→DRUSEN (12), DRUSEN→Healthy (11), Healthy→DRUSEN (8).
- Ortalama güven: yanlışlarda 0.792, doğrularda 0.979.
- Ortalama kontrast (piksel SS): yanlışlarda 47.0, doğrularda 52.3.
```
              precision    recall  f1-score   support

         CNV     0.9435    0.8864    0.9141       132
         DME     0.9492    0.9492    0.9492       177
      DRUSEN     0.8860    0.9000    0.8930       190
     Healthy     0.9624    0.9726    0.9675       474

    accuracy                         0.9424       973
   macro avg     0.9353    0.9270    0.9309       973
weighted avg     0.9425    0.9424    0.9423       973
```
Yorum: Sınıflar dengesizdir (Healthy çoğunlukta). DRUSEN–CNV yaşa bağlı makula dejenerasyonunun evreleriyle ilişkili olduğundan görsel örtüşme beklenebilir; bu yorum yukarıdaki sayılar ve örnek görsellerle birlikte doğrulanmalıdır.

## Sınırlılıklar
- Orijinal klasör bölmesinde hasta ve kopya sızıntısı vardı; yeni bölme bunu dosya adındaki hasta kimliğine dayanarak giderir (kimliklerin doğruluğu bağımsız olarak denetlenemez).
- Yalnızca birebir (SHA-256) kopyalar ayıklandı; yakın kopyalar aranmadı (aynı hasta aynı bölmede tutulur).
- Görüntüler 224x224'e küçültülmüş gri JPEG olarak gelmiştir; eski not defterinde yeniden kaydetme (kalite 85) kodu vardır, ayrıntı kaybı olabilir.
- Alt küme ve sınıf oranları Kermany'nin tam veri setini temsil etmez; yalnızca OCT, tek kaynak; dış/klinik doğrulama yoktur. Klinik tanı amacıyla kullanılamaz.
- Bazı taramalarda beyaz (255) dolgu kenarları vardır; model bunları kısayol olarak kullanabilir (ayrıca test edilmedi).

## Ekip görev dağılımı
| Üye | Kod / analiz | Rapor ve sunum |
|---|---|---|
| Fares | Veri analizi, kopya/sızıntı kontrolü, `split_manifest.csv`; Model B (B1, B2, B3) | Veri ve transfer öğrenme bölümleri; videoda bu kısımlar |
| Kişi 2 | Taban çizgileri, Model A, ablation, hiperparametre araması | Problem tanımı, taban çizgisi ve Model A bölümleri; video kurgusu |
| Kişi 3 | Karşılaştırma tablosu, hata analizi ve görseller; README, requirements, Colab testi | Sonuç/hata analizi bölümleri, Word raporunun birleştirilmesi; videoda bu kısımlar |

Kişi 2 ve Kişi 3 etiketleri son teslimde gerçek isimlerle değiştirilecektir.

## Kaynaklar (IEEE)
[1] D. S. Kermany et al., "Identifying medical diagnoses and treatable diseases by image-based deep learning," Cell, vol. 172, no. 5, pp. 1122-1131.e9, 2018, doi: 10.1016/j.cell.2018.02.010.
[2] D. Kermany, K. Zhang, and M. Goldbaum, "Large dataset of labeled optical coherence tomography (OCT) and chest X-ray images," Mendeley Data, V3, 2018, doi: 10.17632/rscbjbr9sj.3. [DOĞRULANACAK: ekibin indirdiği sürüm ve yazar sırası]
[3] A. Paszke et al., "PyTorch: An imperative style, high-performance deep learning library," in Proc. NeurIPS, 2019. [DOĞRULANACAK: sayfa]
[4] TorchVision maintainers and contributors, "TorchVision: PyTorch's computer vision library," GitHub, 2016. [Online]. Available: https://github.com/pytorch/vision. EfficientNet_B0_Weights.IMAGENET1K_V1. [DOĞRULANACAK]
[5] M. Tan and Q. V. Le, "EfficientNet: Rethinking model scaling for convolutional neural networks," in Proc. ICML, 2019. [DOĞRULANACAK: sayfa]
[6] J. Deng et al., "ImageNet: A large-scale hierarchical image database," in Proc. IEEE CVPR, 2009, pp. 248-255. [DOĞRULANACAK: sayfa]
[7] F. Pedregosa et al., "Scikit-learn: Machine learning in Python," J. Mach. Learn. Res., vol. 12, pp. 2825-2830, 2011. [DOĞRULANACAK: sayfa]
