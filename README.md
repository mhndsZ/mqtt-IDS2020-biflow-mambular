# MQTT Tabanlı IoT Ağlarında Saldırı Tespiti: Mambular ve Tablosal Ensemble Yöntemlerinin Karşılaştırılması

## Proje Hakkında

Bu proje, MQTT tabanlı Nesnelerin İnterneti (IoT) ağlarında sınıf dengesizliği altında çok sınıflı saldırı tespitini incelemektedir. Çalışmada, Mamba mimarisini tablosal veriye uyarlayan **Mambular** modeli; geleneksel bir karar ağacı ve tablosal ensemble yöntemleri olan **Decision Tree, XGBoost ve CatBoost** ile karşılaştırılmıştır.

Araştırmanın temel amacı, bu modellerin saldırı sınıflarını ayırt etme başarımını ve hesaplama maliyetlerini aynı veri kümesi ve grup tabanlı değerlendirme protokolü altında incelemektir.

**Araştırma sorusu:**

MQTT-IoT-IDS2020 Bi-flow veri kümesinde, sınıf dengesizliği altında Mambular modeli Decision Tree, XGBoost ve CatBoost modellerine kıyasla çok sınıflı saldırı tespiti başarımı ve hesaplama maliyeti açısından nasıl bir performans göstermektedir?

## Veri Kümesi

Çalışmada IEEE DataPort üzerinden erişilen **MQTT-IoT-IDS2020 Bi-flow** veri kümesi kullanılmıştır.

- **Veri kaynağı:** [IEEE DataPort – MQTT-IoT-IDS2020](https://doi.org/10.21227/bhxy-ep04)
- **Birleştirilen kaynak dosya sayısı:** 5 CSV
- **Birleştirme sonrası kayıt sayısı:** 259.379
- **Yinelenen kayıtların çıkarılmasından sonraki kayıt sayısı:** 259.190
- **Son veri tablosu boyutu:** 259.190 × 34
- **Model girdisi:** 26 öznitelik
- **Sınıf sayısı:** 5

Hedef sınıflar:

| Sınıf | Açıklama |
|---|---|
| Normal | Normal ağ trafiği |
| Bruteforce | Kaba kuvvet saldırısı |
| Scan_A | Tarama saldırısı senaryosu |
| Scan_sU | Tarama saldırısı senaryosu |
| Sparta | Sparta saldırı senaryosu |

Ham veri kümesi bu depoya eklenmemiştir. Verinin orijinal kaynağından edinilmesi ve veri kullanım koşullarının kaynak sayfasından kontrol edilmesi gerekmektedir.

## Kullanılan Yöntemler

### Veri Ön İşleme

- Beş kaynak CSV dosyası birleştirilmiştir.
- Orijinal 32 sütun üzerinden tespit edilen 189 yinelenen kayıt çıkarılmıştır.
- Eksik ve sonsuz değer kontrolleri gerçekleştirilmiştir.
- Sabit değerli `bwd_num_urg_flags` özniteliği model girdilerinden çıkarılmıştır.
- IP adresleri, port bilgileri, hedef etiketleri ve kaynak dosya bilgileri doğrudan model girdisi olarak kullanılmamıştır.
- Modelleme için 25 sayısal trafik özniteliği ve `proto` kategorik özniteliği olmak üzere 26 girdi kullanılmıştır.
- Sınıf dengesizliğinin etkisini azaltmak için sınıf ağırlıklandırması uygulanmıştır. SMOTE veya rastgele alt örnekleme kullanılmamıştır.

### Veri Bölme ve Değerlendirme

Eğitim ve test kümeleri arasındaki olası grup örtüşmesini azaltmak amacıyla yön bağımsız beşli ağ akışı anahtarlarından (IP adresleri, portlar ve protokol) türetilen grup kimlikleri kullanılmıştır.

- **Dış veri bölme:** %80 eğitim, %20 bağımsız test
- **Dış bölme rastgele tohumu:** 42
- **Eğitim kümesi:** 207.352 kayıt
- **Test kümesi:** 51.838 kayıt
- **Çapraz doğrulama:** 5 katlı, grup tabanlı ve sınıf dağılımını gözeten çapraz doğrulama
- **Çapraz doğrulama rastgele tohumu:** 43

Veri kümesinde zaman damgası veya doğrudan fiziksel akış kimliği bulunmadığından, beşli ağ akışı anahtarlarından oluşturulan gruplar fiziksel oturumların kesin kimliği olarak değil, grup ayrımı için kullanılan bir yaklaşım olarak değerlendirilmelidir.

### Modeller

1. **Decision Tree:** Temel karar ağacı sınıflandırıcısı.
2. **XGBoost:** Gradyan artırmalı ağaç tabanlı ensemble sınıflandırıcısı.
3. **CatBoost:** Kategorik öznitelik desteğine sahip gradyan artırmalı ensemble sınıflandırıcısı.
4. **Mambular:** Mamba tabanlı tablosal derin öğrenme modeli.

Decision Tree modeli ayrıca Optuna kullanılarak 12 denemelik hiperparametre optimizasyonuna tabi tutulmuştur. Hiperparametre optimizasyonu diğer modeller için gerçekleştirilmemiştir.

### Performans Ölçütleri ve Ek Analizler

Modeller; doğruluk (Accuracy), dengeli doğruluk (Balanced Accuracy), Macro-Precision, Macro-Recall, Macro-F1 ve Macro-FPR ölçütleriyle değerlendirilmiştir.

Ek analizler kapsamında:

- Sınıf bazında hata analizi ve karmaşıklık matrisleri,
- Permutation Feature Importance (PFI) ile öznitelik önem analizi,
- 2.000 tekrarlı, grup tabanlı eşleştirilmiş bootstrap karşılaştırması

gerçekleştirilmiştir.

## Deneysel Sonuçlar

Aşağıdaki tabloda bağımsız test kümesinde elde edilen temel sonuçlar sunulmaktadır.

| Model | Accuracy | Balanced Accuracy | Macro-F1 |
|---|---:|---:|---:|
| Decision Tree (Temel) | 0,998939 | 0,999116 | 0,998102 |
| Decision Tree (Optimize) | **0,999190** | 0,999121 | **0,998533** |
| XGBoost | 0,998785 | 0,998819 | 0,997756 |
| CatBoost | 0,998727 | **0,999184** | 0,997669 |
| Mambular | 0,941028 | 0,977211 | 0,921564 |

Çapraz doğrulamadaki ortalama Macro-F1 değerleri:

| Model | Macro-F1 (Ortalama ± Standart Sapma) |
|---|---:|
| Decision Tree (Temel) | 0,997920 ± 0,000401 |
| XGBoost | 0,997807 ± 0,000501 |
| CatBoost | 0,997639 ± 0,000433 |
| Mambular | 0,888169 ± 0,138220 |

Sonuçlar, incelenen deneysel koşullar altında ağaç tabanlı modellerin Mambular'a kıyasla daha yüksek sınıflandırma başarımı ve daha düşük hesaplama maliyeti sunduğunu göstermektedir. Optimize edilmiş Decision Tree, bağımsız test kümesinde en yüksek doğruluk ve Macro-F1 değerlerini elde etmiştir. CatBoost ise dengeli doğruluk bakımından en yüksek sonucu vermiştir.

Mambular, CPU üzerinde kaynak kısıtlı bir mimari ve tek epoch ile eğitilmiştir. Bu nedenle elde edilen sonuçlar, modelin tüm olası mimari ve eğitim yapılandırmalarını temsil etmemektedir.

## Proje Ortamı

Deneyler aşağıdaki ortamda gerçekleştirilmiştir:

- İşletim sistemi: Windows 10
- Python: 3.13.1
- Geliştirme ortamı: Visual Studio Code ve Jupyter Notebook
- Donanım: CPU (GPU kullanılmamıştır)

Başlıca kullanılan kütüphaneler:

| Kütüphane | Sürüm |
|---|---:|
| NumPy | 2.5.5 |
| Pandas | 2.3.3 |
| Scikit-learn | 1.10.0 |
| PyTorch | 2.14.0+cpu |
| deeptab (Mambular) | 2.1.1 |
| XGBoost | 3.5.0 |
| CatBoost | 1.2.10 |
| Optuna | 5.0.0 |

## Kurulum ve Çalıştırma

Projeyi yerel bilgisayarınıza klonlayın:

```bash
git clone https://... cd mqtt-iot-ids2020-mambular-comparison
```

Sanal ortam oluşturun ve etkinleştirin:

```bash
python -m venv .venv
.venv\Scripts\activate
```

Gerekli kütüphaneleri yükleyin:

```bash
pip install -r requirements.txt
```

Jupyter Notebook ortamını başlatın:

```bash
jupyter notebook
```

Notebook dosyalarını numaralandırılmış çalışma sırasına göre açıp çalıştırın. Veri dosyalarının ve çıktıların bulunduğu yolların notebook içerisindeki tanımlarla uyumlu olması gerekmektedir.

**Not:** Mambular eğitimleri CPU üzerinde uzun sürebilir. Deneylerin tamamının yeniden yürütülmesi, kullanılan donanım ve yazılım ortamına bağlı olarak önemli miktarda zaman ve hesaplama kaynağı gerektirebilir.

## Proje Dosyaları

Depoda aşağıdaki bileşenlerin paylaşılması amaçlanmaktadır:

- `notebooks/`: Veri inceleme, ön işleme, modelleme, değerlendirme ve analiz aşamalarına ait numaralandırılmış Jupyter Notebook dosyaları.
- `requirements.txt`: Deney ortamında kullanılan Python bağımlılıkları.
- `README.md`: Projenin amacı, veri kaynağı, yöntemleri, sonuçları ve çalıştırma yönergeleri.

Veri bölme atamaları, çapraz doğrulama atamaları ve deneysel sonuç dosyaları ilgili `data/processed/` ve `results/` alt dizinlerinde paylaşılacaktır.

## Yeniden Üretilebilirlik

Dış eğitim/test bölmesi ve çapraz doğrulama deneyleri için kullanılan rastgele tohumlar sabitlenmiştir. Veri bölme ve çapraz doğrulama atamaları kaydedilerek deneylerin izlenebilirliği desteklenmiştir.

Bununla birlikte, donanım, kütüphane sürümleri ve derin öğrenme bileşenlerinin çalışma koşulları sonuçlarda ve eğitim sürelerinde farklılıklara neden olabilir.

## Gelecek Çalışmalar

Gelecek çalışmalarda Mambular'ın farklı mimari ve eğitim yapılandırmalarıyla daha uzun süre eğitilmesi, GPU destekli deneylerle değerlendirilmesi, tüm modeller için daha dengeli hiperparametre arama bütçelerinin kullanılması ve farklı IoT saldırı veri kümelerinde doğrulanması planlanmaktadır. Ayrıca protokol özniteliğinin etkisinin ayrı bir öznitelik çıkarma deneyiyle incelenmesi hedeflenmektedir.

## Kaynakça ve Atıf

Veri kümesi kullanıldığında orijinal veri kaynağına atıf yapılmalıdır:

[MQTT-IoT-IDS2020 Bi-flow Dataset – IEEE DataPort](https://doi.org/10.21227/bhxy-ep04)
