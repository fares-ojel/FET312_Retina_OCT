# Retina OCT Görüntü Sınıflandırmasında Sızıntısız Veri Protokolü, Sıfırdan CNN ve EfficientNet-B0 Aktarım Öğrenmesi Karşılaştırması

FET312 Derin Öğrenme dersi kapsamında yürütülen bu proje, dört sınıflı makula Optik Koherens Tomografi (OCT) görüntülerinde (`CNV`, `DME`, `DRUSEN`, `Healthy`) sıfırdan eğitilen bir evrişimli sinir ağı (Model A) ile ImageNet-1K ön eğitimli `EfficientNet-B0` aktarım öğrenmesi stratejilerini (Model B: B1, B2, B3) hasta düzeyinde sızıntıdan arındırılmış tek bir değerlendirme protokolü üzerinde karşılaştırır.

## Araştırma Sorusu ve Kapsam

> Hasta kimliği ve dosya özeti düzeyinde sızıntıdan arındırılmış tek bir bölme protokolünde (4.534 / 986 / 973), sıfırdan eğitilen küçük bir CNN mimarisi (Model A) ile ImageNet-1K ön eğitimli EfficientNet-B0 aktarım öğrenmesi stratejileri (B1: dondurulmuş omurga, B2: kısmi ince ayar, B3: tam ince ayar) doğrulama ve test Macro F1 ile sınıf bazlı ayırt edicilikte nasıl farklılaşır?

- **Kapsam sadeleştirmesi:** Başlangıçtaki proje önerisinde hem OCT hem de göğüs röntgeni (Chest X-Ray) veri setleri yer almakla birlikte, dersin "tek veri seti, tek soru" ilkesi doğrultusunda çalışma yalnızca dört sınıflı OCT alt kümesiyle sınırlandırılmıştır.
- **Klasör adlandırma notu:** Veri dizini `retina_optic_disc/` ("Optik Disk") adıyla yer almakla birlikte görüntüler anatomik olarak **makula bölgesi OCT kesitleridir**.

## Ekip Üyeleri ve Görev Dağılımı

| Ad Soyad | Öğrenci No | Görev ve Sorumluluk Alanı |
|---|---|---|
| Fares Ojel | 22040301096 | Veri kalite ve sızıntı denetimi (`patient_id` + `sha256`), gruplu yeniden bölme protokolü (`split_manifest.csv`), Google Colab GPU ortamında deneylerin çalıştırılması, çıktı doğrulama ve teslim paketinin hazırlanması. |
| Abdurrahman Aljafarı | 24040501001 | Taban çizgisi modelleri (çoğunluk sınıfı ve 32×32 lojistik regresyon), Model A (sıfırdan CNN) mimari ablation ve hiperparametre arama sürecinin analizi, öğrenme eğrileri ve karşılaştırma tablosu kontrolü. |
| Yusuf Ali Çinar | 24040101024 | Model B (`EfficientNet-B0`; B1, B2, B3) aktarım öğrenmesi analizi, hata analizi (karışıklık matrisleri, ROC eğrileri, yanlış örnek görselleri), sınırlılık değerlendirmesi ve rapor/sunum metninin derlenmesi. |

## Veri Seti ve Sızıntısız Bölme Protokolü

### Hedef Sınıflar

| Sınıf | Tıbbi Karşılık | Klinik Açıklama |
|---|---|---|
| `CNV` | Koroidal Neovaskülarizasyon | Retina altında anormal damar büyümesi ve sıvı birikimi; acil tedavi öncelikli. |
| `DME` | Diyabetik Makula Ödemi | Makula dokusunda retina içi sıvı birikimi ve kalınlaşma. |
| `DRUSEN` | Drusen Birikimleri | Retina pigment epiteli altında birikintiler; erken evre YBMD belirteci. |
| `Healthy` | Sağlıklı Makula | Düzgün tabakalı, sıvısız makula yapısı (dosya ön eki `NORMAL-*`). |

### Veri Denetimi Bulguları

Ham `retina_optic_disc/` dizinindeki **7.139 dosya** üzerinde yapılan otomatik denetimde orijinal bölmenin doğrudan kullanılamayacağı dört sorunla belirlenmiştir:

1. **Resmî test kümesiyle uyumsuzluk ve dengesizlik:** Mevcut `test` klasörü Kermany ve ark. [1] çalışmasındaki dengeli resmî test kümesi değildir (`CNV: 105`, `DME: 98`, `DRUSEN: 112`, `Healthy: 1.000`).
2. **Eğitim–test arası hasta sızıntısı:** Eğitim ve test klasörleri arasında **119 ortak hasta** ve bu hastalara ait **463 test görüntüsü** tespit edilmiştir.
3. **Bölmeler arası birebir kopyalar:** `sha256` özet denetiminde bölme sınırlarını aşan **32 kopya grubu** bulunmuş; tekilleştirme sonrasında toplam **646 fazla kopya dosya** manifest dışına alınmıştır.
4. **Birden fazla sınıfta görünen hastalar:** Toplam **797 benzersiz hasta kimliğinin 85'i** birden fazla sınıfta yer almaktadır; sızıntıyı önlemek için bu hastaların tamamı tek bir bölmede tutulmuştur.

### Yeniden Bölme Özeti (`split_manifest.csv`)

Orijinal bölme reddedilmiş ve **6.493 temiz görüntü** (`7.139 - 646`), `patient_id` ve `sha256` grupları bölünmeyecek şekilde yeniden ayrılmıştır.

| Bölme | Görüntü Sayısı | Oran (%) | Kullanım Amacı ve Kural |
|---|---:|---:|---|
| Eğitim (`train`) | 4.534 | 69,8 | Model eğitimi; veri artırma ve normalizasyon kaynağı |
| Doğrulama (`val`) | 986 | 15,2 | Hiperparametre, erken durdurma ve Macro F1 model seçimi |
| Test (`test`) | 973 | 15,0 | Yalnızca final değerlendirme (`Healthy: 474 / 973`, yakl. %48,7) |
| **Toplam (Temiz)** | **6.493** | **100,0** | Kümeler arası hasta ve özet kesişimi boş kümedir (`assert` ile doğrulanmıştır) |

Sınıf bazlı satır kırılımları `outputs/bolme_sayilari.csv`, temizleme özetleri `outputs/veri_temizleme.json` dosyasındadır.

### Ana Ölçüt Seçimi

Test kümesinin %48,7'si `Healthy` sınıfından oluştuğu için tüm görüntülere yalnızca `Healthy` diyen bir kestirici 0,4872 doğruluk (Accuracy) üretebilir. Azınlık patoloji sınıflarındaki hataları gizlememesi için ana seçim ölçütü **Macro F1** seçilmiş [8]; yanında **Test Accuracy**, **Test Macro Recall** ve **Test Macro ROC-AUC** raporlanmıştır.

## Modeller ve Deney Tasarımı

- **Taban çizgisi:** Çoğunluk sınıfı kestiricisi ve 32×32 boyutunda 4 sınıflı lojistik regresyon (`4.100` parametre).
- **Model A (Sıfırdan CNN):** Ön eğitim ağırlığı olmayan kompakt evrişimli sinir ağı. Mimari ablation ve hiperparametre arama kayıtları `outputs/model_a_deneyler.csv` dosyasındadır.
- **Model B (`EfficientNet-B0`, `IMAGENET1K_V1`):** Bileşik ölçeklemeli omurga [2] üzerinde üç aktarım öğrenmesi senaryosu [5]:
  - **B1 (Öznitelik Çıkarma):** Omurga dondurulur, yalnızca yeni 4 sınıflı sınıflandırıcı başlık eğitilir.
  - **B2 (Kısmi İnce Ayar):** Alt bloklar dondurulur, üst bloklar ve başlık eğitilir.
  - **B3 (Tam İnce Ayar):** Ağın tamamı eğitilir.
- **Ön eğitim / test çakışması kontrolü:** Kullanılan `IMAGENET1K_V1` ağırlıkları doğal nesne fotoğraflarından oluşan ImageNet-1K veri kümesiyle eğitilmiştir [3], [4]. Test kümesi klinik makula OCT kesitlerinden oluştuğundan ön eğitim verisi ile test görüntüleri arasında çakışma bulunmamaktadır.
- **Tekrarlanabilirlik:** Tüm final koşuları üç bağımsız rastgele tohumla (`42`, `123`, `2026`) sabitlenmiştir. Kesin ortam bilgileri (GPU, CUDA, Python/PyTorch/Torchvision sürümleri ve `SMOKE_TEST` durumu) `outputs/ortam.json` dosyasındadır.

## Sonuçlar

> **Güncelleme notu:** Model A ve Model B (`B1`, `B2`, `B3`) satırları `outputs/karsilastirma_tablosu.md` ve `outputs/results_summary.json` dosyalarındaki üç tohum ortalaması ± standart sapma değerleriyle güncellenmelidir.

| Model / Senaryo | Eğit. / Top. Param. | Dondurulan | Dönem / Süre | Val Macro F1 | Test Accuracy | Test Macro Recall | Test Macro F1 | Test ROC-AUC |
|---|---:|---|---:|---:|---:|---:|---:|---:|
| Çoğunluk Sınıfı | 0 / 0 | Yok | — | `[results_summary.json]` | 0,4872 | `[results_summary.json]` | 0,1638 | 0,5000 |
| Lojistik Regresyon (32×32) | 4.100 / 4.100 | Yok | — | 0,3904 | 0,4296 | 0,3555 | 0,3602 | 0,6169 |
| Model A (Sıfırdan CNN) | `[karsilastirma_tablosu.md]` | Yok | `[karsilastirma_tablosu.md]` | `[karsilastirma_tablosu.md]` | `[karsilastirma_tablosu.md]` | `[karsilastirma_tablosu.md]` | `[karsilastirma_tablosu.md]` | `[karsilastirma_tablosu.md]` |
| Model B1 (EffNet-B0) | `[karsilastirma_tablosu.md]` | Omurga | `[karsilastirma_tablosu.md]` | `[karsilastirma_tablosu.md]` | `[karsilastirma_tablosu.md]` | `[karsilastirma_tablosu.md]` | `[karsilastirma_tablosu.md]` | `[karsilastirma_tablosu.md]` |
| Model B2 (EffNet-B0) | `[karsilastirma_tablosu.md]` | Alt bloklar | `[karsilastirma_tablosu.md]` | `[karsilastirma_tablosu.md]` | `[karsilastirma_tablosu.md]` | `[karsilastirma_tablosu.md]` | `[karsilastirma_tablosu.md]` | `[karsilastirma_tablosu.md]` |
| Model B3 (EffNet-B0) | `[karsilastirma_tablosu.md]` | Yok | `[karsilastirma_tablosu.md]` | `[karsilastirma_tablosu.md]` | `[karsilastirma_tablosu.md]` | `[karsilastirma_tablosu.md]` | `[karsilastirma_tablosu.md]` | `[karsilastirma_tablosu.md]` |

## Proje Dizin Yapısı

```text
FET312_Retina_OCT_Projesi/
├── notebooks/
│   └── retina_fet312.ipynb        # Tüm deneylerin çalıştırıldığı ana not defteri
├── outputs/
│   ├── bolme_sayilari.csv         # Sınıf ve bölme bazlı görüntü sayıları
│   ├── veri_temizleme.json        # Kopya ve hasta sızıntısı denetim özeti
│   ├── ortam.json                 # GPU, CUDA ve kütüphane sürüm kayıtları
│   ├── model_a_deneyler.csv       # Model A ablation ve hiperparametre araması
│   ├── karsilastirma_tablosu.csv  # Tüm modellerin karşılaştırma metrikleri (CSV)
│   ├── karsilastirma_tablosu.md   # Tüm modellerin karşılaştırma tablosu (Markdown)
│   ├── results_summary.json       # Özet deney sonuçları
│   ├── egitim_gecmisi.json        # Dönem bazlı eğitim/doğrulama geçmişi
│   ├── test_olasiliklari.npz      # Test kümesi sınıf olasılıkları
│   ├── rapor_taslak_verileri.md   # Rapor için üretilen sayısal özet verileri
│   ├── veri_analizi.png           # Sınıf dağılımı ve yoğunluk analizi
│   ├── ogrenme_egrileri_A.png     # Model A öğrenme eğrileri
│   ├── ogrenme_egrileri_B1.png    # Model B1 öğrenme eğrileri
│   ├── ogrenme_egrileri_B2.png    # Model B2 öğrenme eğrileri
│   ├── ogrenme_egrileri_B3.png    # Model B3 öğrenme eğrileri
│   ├── roc_en_iyi_A_B.png         # En iyi Model A ve B ROC eğrileri
│   ├── cm_en_iyi_A.png            # En iyi Model A karışıklık matrisi
│   ├── cm_en_iyi_B.png            # En iyi Model B karışıklık matrisi
│   ├── yanlis_ornekler_A.png      # Model A yanlış sınıflandırılmış örnekler
│   └── yanlis_ornekler_B.png      # Model B yanlış sınıflandırılmış örnekler
├── retina_optic_disc/             # Ham OCT görüntü klasörleri (makula kesitleri)
├── split_manifest.csv             # Sızıntısız sabit bölme manifesti
├── requirements.txt               # Python bağımlılık listesi
└── README.md
```

## Kurulum ve Yeniden Çalıştırma

### Google Colab (T4 GPU — Önerilen)

1. Proje arşivini (`FET312_Retina_OCT_Projesi.zip`) Google Drive ana dizinine (`MyDrive`) yükleyin.
2. Yeni bir Colab not defterinde **Çalışma zamanı > Çalışma zamanı türünü değiştir > T4 GPU** seçeneğini etkinleştirin.
3. Aşağıdaki adımları sırayla çalıştırın:

```python
from google.colab import drive
drive.mount('/content/drive')

!cp "/content/drive/MyDrive/FET312_Retina_OCT_Projesi.zip" /content/
!rm -rf /content/proje
!unzip -q /content/FET312_Retina_OCT_Projesi.zip -d /content/proje
```

```python
%cd /content/proje/FET312_Retina_OCT_Projesi
!grep -viE '^[[:space:]]*(torch|torchvision|torchaudio)([^a-zA-Z0-9_-]|$)' requirements.txt > /tmp/req_colab.txt
!pip install -q -r /tmp/req_colab.txt
!python3 -c "import torch, torchvision; print('Torch:', torch.__version__, '| CUDA:', torch.cuda.is_available(), '| GPU:', torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'YOK')"
```

```python
!jupyter nbconvert --to notebook --execute --inplace \
  --ExecutePreprocessor.timeout=-1 \
  notebooks/retina_fet312.ipynb
```

Çalışma tamamlandıktan sonra güncel proje klasörünü Drive'a arşivleyin:

```python
!cd /content/proje && zip -r /content/drive/MyDrive/FET312_Retina_OCT_Projesi_final.zip \
  FET312_Retina_OCT_Projesi \
  -x "*.ipynb_checkpoints/*" "*__pycache__/*"
```

### Yerel Çalıştırma (Linux Terminal)

```bash
cd FET312_Retina_OCT_Projesi
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt notebook nbconvert ipykernel
jupyter nbconvert --to notebook --execute --inplace \
  --ExecutePreprocessor.timeout=-1 \
  notebooks/retina_fet312.ipynb 2>&1 | tee run.log
```

## Görsel Çıktılar ve Hata Analizi

| Görsel Dosyası | İçerik |
|---|---|
| `outputs/veri_analizi.png` | Temizlenen OCT alt kümesinin sınıf dağılımı, piksel yoğunluğu ve örnek görüntü analizi. |
| `outputs/ogrenme_egrileri_A.png` | En iyi Model A eğitim ve doğrulama öğrenme eğrileri. |
| `outputs/ogrenme_egrileri_B1.png`–`B3.png` | Model B1, B2 ve B3 senaryolarına ait öğrenme eğrileri. |
| `outputs/roc_en_iyi_A_B.png` | En iyi Model A ve Model B sınıf bazlı/makro ROC eğrisi karşılaştırması. |
| `outputs/cm_en_iyi_A.png`, `cm_en_iyi_B.png` | Test kümesindeki (973 görüntü) karışıklık matrisleri (CNV/DME yanlış negatif kontrolü). |
| `outputs/yanlis_ornekler_A.png`, `yanlis_ornekler_B.png` | Yanlış sınıflandırılan örnekler üzerinden morfolojik örtüşme ve kenar dolgusu/artefact incelemesi. |

## Sınırlılıklar ve Etik Not

- **Hasta kimliği varsayımı:** Gruplama dosya adlarındaki kimlik örüntüsüne dayanır; aynı hastaya ait farklı kayıt numaraları varsa kalıntı korelasyon olasılığı sıfırlanamaz.
- **Yalnızca birebir kopya temizliği:** `sha256` özeti bit düzeyinde özdeş dosyaları yakalar; hafif kırpma veya parlaklık farkı içeren algısal yakın kopyalar (`pHash`/`SSIM`) kontrol edilmemiştir.
- **Ön işleme ve kısayol riski:** Görüntüler 224×224 çözünürlüğe sıkıştırılmıştır; ince patolojilerde çözünürlük kaybı ve beyaz kenar dolgusu nedeniyle kısayol öğrenimi riski mevcuttur.
- **Alt küme temsiliyeti:** 6.493 temiz görüntülük alt küme, tam Kermany veri setini ve resmî dengeli test kümesini temsil etmez; sonuçlar dış doğrulama olmadan farklı cihaz veya hastanelere genellenemez.
- **Etik kullanım sınırı:** Geliştirilen modeller yalnızca akademik eğitim ve karar destek araştırması amaçlıdır; bağımsız tıbbi tanı cihazı olarak kullanılamaz. Veri seti anonimleştirilmiş kamuya açık araştırma görüntülerinden oluşmaktadır; kişisel hasta verisi işlenmemiştir.

## Kaynakça

1. D. S. Kermany, M. Goldbaum, W. Cai, C. C. S. Valentim, H. Liang, S. L. Baxter, A. McKeown, G. Yang, X. Wu, F. Yan, J. Dong, M. K. Prasadha, J. Pei, M. Y. L. Ting, J. Zhu, C. Li, S. Hewett, J. Dong, I. Ziyar, A. Shi, R. Zhang, L. Zheng, R. Hou, W. Shi, X. Fu, Y. Duan, V. A. N. Huu, C. Wen, E. D. Zhang, C. L. Zhang, O. Li, X. Wang, M. A. Singer, X. Sun, J. Xu, A. Tafreshi, M. A. Lewis, H. Xia, and K. Zhang, "Identifying Medical Diagnoses and Treatable Diseases by Image-Based Deep Learning," *Cell*, vol. 172, no. 5, pp. 1122–1131.e9, Feb. 2018.
2. M. Tan and Q. V. Le, "EfficientNet: Rethinking Model Scaling for Convolutional Neural Networks," in *Proc. 36th Int. Conf. Mach. Learn. (ICML)*, Long Beach, CA, USA, 2019, pp. 6105–6114.
3. J. Deng, W. Dong, R. Socher, L.-J. Li, K. Li, and L. Fei-Fei, "ImageNet: A large-scale hierarchical image database," in *Proc. IEEE Conf. Comput. Vis. Pattern Recognit. (CVPR)*, Miami, FL, USA, 2009, pp. 248–255.
4. O. Russakovsky, J. Deng, H. Su, J. Krause, S. Satheesh, S. Ma, Z. Huang, A. Karpathy, A. Khosla, M. Bernstein, A. C. Berg, and L. Fei-Fei, "ImageNet Large Scale Visual Recognition Challenge," *Int. J. Comput. Vis.*, vol. 115, no. 3, pp. 211–252, Dec. 2015.
5. S. J. Pan and Q. Yang, "A Survey on Transfer Learning," *IEEE Trans. Knowl. Data Eng.*, vol. 22, no. 10, pp. 1345–1359, Oct. 2010.
6. A. Paszke, S. Gross, F. Massa, A. Lerer, J. Bradbury, G. Chanan, T. Killeen, Z. Lin, N. Gimelshein, L. Antiga, A. Desmaison, A. Köpf, E. Yang, Z. DeVito, M. Raison, A. Tejani, S. Chilamkurthy, B. Steiner, L. Fang, J. Bai, and S. Chintala, "PyTorch: An Imperative Style, High-Performance Deep Learning Library," in *Adv. Neural Inf. Process. Syst. (NeurIPS)*, vol. 32, 2019, pp. 8024–8035.
7. F. Pedregosa, G. Varoquaux, A. Gramfort, V. Michel, B. Thirion, O. Grisel, M. Blondel, P. Prettenhofer, R. Weiss, V. Dubourg, J. Vanderplas, A. Passos, D. Cournapeau, M. Brucher, M. Perrot, and É. Duchesnay, "Scikit-learn: Machine Learning in Python," *J. Mach. Learn. Res.*, vol. 12, pp. 2825–2830, 2011.
8. M. Sokolova and G. Lapalme, "A systematic analysis of performance measures for classification tasks," *Inf. Process. Manag.*, vol. 45, no. 4, pp. 427–437, Jul. 2009.