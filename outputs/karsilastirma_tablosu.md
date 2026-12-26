# Karşılaştırma Tablosu

| Model | Eğitilebilir Parametre | Toplam Parametre | Dondurulan Katmanlar | Dönem / Süre (sn) | Val Macro F1 | Test Accuracy | Test Macro Recall | Test Macro F1 | Test ROC-AUC |
|---|---|---|---|---|---|---|---|---|---|
| Taban (Çoğunluk) | 0 | 0 | - | - / 0 ± 0 | 0.1626 ± 0.0000 | 0.4872 ± 0.0000 | 0.2500 ± 0.0000 | 0.1638 ± 0.0000 | 0.5000 ± 0.0000 |
| Taban (Lojistik Reg.) | 4100 | 4100 | - | - / 15 ± 0 | 0.3905 ± 0.0000 | 0.4296 ± 0.0000 | 0.3555 ± 0.0000 | 0.3602 ± 0.0000 | 0.6172 ± 0.0000 |
| Model A | 388868 | 388868 | yok | 15.0 ± 0.0 / 78 ± 0 | 0.8361 ± 0.0145 | 0.8784 ± 0.0224 | 0.8821 ± 0.0173 | 0.8676 ± 0.0244 | 0.9696 ± 0.0049 |
| Model B1 | 5124 | 4012672 | features[0-8] | 15.0 ± 0.0 / 68 ± 2 | 0.7470 ± 0.0125 | 0.8575 ± 0.0021 | 0.8129 ± 0.0062 | 0.8238 ± 0.0046 | 0.9683 ± 0.0003 |
| Model B2 | 3160864 | 4012672 | features[0-5] | 10.7 ± 2.1 / 62 ± 11 | **0.9031 ± 0.0078** | **0.9469 ± 0.0039** | **0.9327 ± 0.0049** | **0.9365 ± 0.0049** | **0.9930 ± 0.0002** |
| Model B3 | 4012672 | 4012672 | yok | 15.0 ± 0.0 / 200 ± 3 | 0.8905 ± 0.0034 | 0.9428 ± 0.0006 | 0.9236 ± 0.0044 | 0.9331 ± 0.0011 | 0.9914 ± 0.0005 |

## Gerekçeli analiz

- Aktarım öğrenmesi yardımcı oldu (fark, tohumlar arası dalgalanmadan büyük). Test Macro F1: Model A 0.8676, Model B2 0.9365, lojistik regresyon 0.3602.
- Doğrulama kümesine göre en iyi senaryo **Model B2** (val Macro F1 0.9031).
- Model A: en iyi dönemde eğitim–doğrulama Macro F1 farkı +0.033; test Macro F1 0.8676.
- Model B1: en iyi dönemde eğitim–doğrulama Macro F1 farkı +0.134; test Macro F1 0.8238.
- Model B2: en iyi dönemde eğitim–doğrulama Macro F1 farkı +0.066; test Macro F1 0.9365.
- Model B3: en iyi dönemde eğitim–doğrulama Macro F1 farkı +0.076; test Macro F1 0.9331.
- İnce ayarın B1'i geçmesi, donmuş ImageNet özniteliklerinin (doğal, renkli fotoğraflar) gri tonlu OCT dokusu için tek başına yeterli olmadığı yorumuyla uyumludur.
- Not: Eğitim–doğrulama farkında eğitim skoru artırılmış veri ve train modunda ölçülür. Sonuçlar tek bir bölmeye aittir; 3 tohum bölme belirsizliğini ölçmez.
