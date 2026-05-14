# 🦟 Dengue Humması Tespiti — Makine Öğrenmesi ile Hematolojik Veri Analizi

Bu proje, hematolojik (kan) verilerini kullanarak **Dengue Humması** teşhisi koymak amacıyla çeşitli makine öğrenmesi algoritmalarını karşılaştırmaktadır. Çalışma, farklı özellik seçimi stratejileri ve model kombinasyonlarını sistematik biçimde deneyen birden fazla notebook versiyonundan oluşmaktadır.

---

## 📁 Proje Yapısı

```
├── Dengue Fever Hematological Dataset.csv   # Ham veri seti
├── Dengue_Humma_Tespiti_1.ipynb             # v1: Otomatik Combined Average ile Feature Selection
├── Dengue_Humma_Tespiti_2.ipynb             # v2: Random Forest ile Feature Selection + 9 algoritma
├── Dengue_Humma_Tespiti_3.ipynb             # v3: Feature Selection yok, tüm özellikler + Cross Validation
├── makale.docx                              # Araştırma makalesi
└── sunum.pptx                               # Sunum dosyası
```

---

## 📊 Veri Seti

**Dengue Fever Hematological Dataset** — 1523 hasta kaydı ve 19 sütundan oluşmaktadır.

| Özellik | Açıklama |
|---|---|
| Gender | Cinsiyet (Male / Female) |
| Age | Yaş |
| Hemoglobin (g/dl) | Hemoglobin değeri |
| Neutrophils (%) | Nötrofil yüzdesi |
| Lymphocytes (%) | Lenfosit yüzdesi |
| Monocytes (%) | Monosit yüzdesi |
| Eosinophils (%) | Eozinofil yüzdesi |
| RBC | Kırmızı kan hücresi sayısı |
| HCT (%) | Hematokrit |
| MCV (fl) | Ortalama eritrosit hacmi |
| MCH (pg) | Ortalama eritrosit hemoglobini |
| MCHC (g/dl) | Ortalama eritrosit hemoglobin konsantrasyonu |
| RDW-CV (%) | Eritrosit dağılım genişliği |
| Total Platelet Count (/cumm) | Toplam trombosit sayısı |
| MPV (fl) | Ortalama trombosit hacmi |
| PDW (%) | Trombosit dağılım genişliği |
| PCT (%) | Trombokrit |
| Total WBC count (/cumm) | Toplam beyaz kan hücresi sayısı |
| **Result** | **Hedef değişken** (positive / negative) |

**Sınıf Dağılımı:**
- Pozitif (Dengue): 1042 örnek
- Negatif: 481 örnek

---

## 🤖 Kullanılan Algoritmalar

- Random Forest
- Gradient Boosting
- AdaBoost
- Support Vector Machine (SVM)
- Logistic Regression
- K-Nearest Neighbors (KNN)
- Naive Bayes (Gaussian)
- MLP (Çok Katmanlı Algılayıcı / Yapay Sinir Ağı)
- XGBoost

---

## 🔬 Notebook Versiyonları

### v1 — Otomatik Combined Average ile Feature Selection
`Dengue_Humma_Tespiti_1.ipynb`

Birden fazla özellik seçim yönteminin (Random Forest önem skoru, istatistiksel testler vb.) ortalamalarını birleştirerek otomatik özellik seçimi yapılmaktadır.

### v2 — Random Forest ile Feature Selection
`Dengue_Humma_Tespiti_2.ipynb`

Özellik seçimi yalnızca Random Forest önem skorlarına dayalı olarak gerçekleştirilmekte; seçilen özellikler 9 farklı algoritma ile test edilmektedir.

### v3 — Tüm Özellikler + Cross Validation
`Dengue_Humma_Tespiti_3.ipynb`

Herhangi bir özellik seçimi uygulanmadan tüm 18 özellik kullanılmakta ve modeller Stratified K-Fold çapraz doğrulama ile değerlendirilmektedir.

---

## 🛠️ Kullanılan Kütüphaneler

```python
pandas
numpy
matplotlib
seaborn
scikit-learn
xgboost
```

---

## 🚀 Kurulum ve Çalıştırma

1. Repoyu klonlayın:
   ```bash
   git clone https://github.com/<kullanici-adi>/dengue-fever-detection.git
   cd dengue-fever-detection
   ```

2. Gerekli kütüphaneleri yükleyin:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter
   ```

3. Jupyter Notebook'u başlatın:
   ```bash
   jupyter notebook
   ```

4. İstediğiniz notebook versiyonunu açıp çalıştırın.

---

## 📄 Lisans

Bu proje akademik amaçlı geliştirilmiştir.
