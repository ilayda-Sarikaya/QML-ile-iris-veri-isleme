# Kuantum Makine Öğrenmesi - Feature Encoding Karşılaştırması

Iris veri seti üzerinde Angle Encoding ve Amplitude Encoding yöntemlerinin kuantum sınıflandırma performansının karşılaştırılması.

## Proje Hakkında

Bu proje, kuantum makine öğrenmesi (QML) alanında **Feature Encoding** yöntemlerinin performansının araştırılması amacıyla hazırlanmıştır. Iris çiçeği veri seti kullanılarak **Angle Encoding** ve **Amplitude Encoding** tekniklerinin sınıflandırma doğruluğu, kübit verimliliği ve karar sınırları karşılaştırılmıştır.

## Kullanılan Teknolojiler

- Python 3
- PennyLane (kuantum devreleri)
- scikit-learn
- pandas
- numpy
- matplotlib
- seaborn

## Kurulum

```bash
pip install pennylane scikit-learn pandas numpy matplotlib seaborn
```

## Çalıştırma

Jupyter Notebook'u açarak çalıştırın:

```bash
jupyter notebook kuantum.ipynb
```

veya Google Colab üzerinden notebook'u çalıştırabilirsiniz.

## Veri Seti

- **Veri Seti:** Iris ( çiçeği)
- **Özellik Sayısı:** 4 (sepals length, sepals width, petals length, petals width)
- **Sınıf Sayısı:** 2 (Setosa, Versicolor)
- **Örnek Sayısı:** 100 (ilk 100 örnek)

### Veri İşleme Adımları

1. **Filtreleme:** İlk 100 örnek seçildi (Setosa + Versicolor)
2. **Etiket Dönüşümü:** [0,1] → [-1,1]
3. **Bölümleme:** %80 eğitim, %20 test
4. **Ölçekleme:**
   - Angle Encoding için: MinMaxScaler [0, π]
   - Amplitude Encoding için: L2 normalization

## Kuantum Devre Tasarımı

### Angle Encoding
- **Kübit Sayısı:** 4
- **Kodlama:** Her özellik RX kapısı ile rotasyon açısına dönüştürülür
- **Avantaj:** NISQ cihazlarında gürültüye dayanıklı, O(1) devre derinliği

### Amplitude Encoding
- **Kübit Sayısı:** 2 (log₂4 = 2)
- **Kodlama:** Özellikler genliklere gömülür
- **Avantaj:** Üstsel veri sıkıştırma, kaynak tasarrufu

### Ortak Ansatz
- **Yapı:** qml.Rot (Euler rotasyonları) + CNOT kapıları
- **Katman Sayısı:** 2
- **Amaç:** Dolanıklık (entanglement) oluşturarak doğrusal olmayan ilişkileri öğrenme

## Model Eğitimi

| Parametre | Değer | Açıklama |
|-----------|-------|----------|
| Optimizer | GradientDescent | Gradyan tabanlı optimizasyon |
| Learning Rate | 0.1 | Stabil öğrenme hızı |
| Epoch | 40 | Yakınsama için yeterli |
| Loss Fonksiyonu | MSE | Kare hata |

## Sonuçlar

### Performans Karşılaştırması

| Metrik | Angle Encoding | Amplitude Encoding |
|--------|----------------|-------------------|
| Kübit Sayısı | 4 | 2 |
| Test Doğruluğu | %90 | %75 |
| Training Süresi | Değer girilecek | Değer girilecek |

### Bulgular

1. **Angle Encoding daha yüksek doğruluk** sağladı (%90)
2. **Amplitude Encoding kübit tasarrufu** sağladı (2 kübit)
3. Angle Encoding daha **keskin karar sınırları** oluşturdu
4. Her iki model de **stabil yakınsama** gösterdi

## Görselleştirmeler

- Pairplot (veri dağılımı)
- Kuantum devre şemaları
- Loss eğrileri
- Karar sınırları (contour plot)
- Confusion Matrix (karmaşıklık matrisleri)

## Dosya Yapısı

```
kuantum/
└── kuantum.ipynb    # Jupyter Notebook
```

## Kaynakça

- Kaggle Iris Dataset
- Schuld & Petruccione, "Supervised Learning with Quantum Computers", 2018
- Bergholm et al., "PennyLane: Automatic differentiation of quantum circuits", 2018
- Fisher, R. A. (1936). "The use of multiple measurements in taxonomic problems"

