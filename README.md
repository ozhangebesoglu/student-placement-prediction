# 🎓 Öğrenci İşe Yerleşme Tahmini (Campus Placement Prediction)

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.0+-green.svg)](https://scikit-learn.org/)

Üniversite öğrencilerinin akademik performansları ve kişisel özelliklerine dayanarak **işe yerleşip yerleşemeyeceklerini** tahmin eden makine öğrenmesi projesi.

---

## 📋 Proje Özeti

| Özellik | Değer |
|---------|-------|
| **Problem Tipi** | Binary Classification |
| **Veri Seti** | Campus Recruitment (Kaggle) |
| **Toplam Örnek** | 215 öğrenci |
| **Özellik Sayısı** | 12 |
| **En İyi Model** | Random Forest |
| **Accuracy** | ~87% |

---

## 📊 Veri Seti

**Kaynak:** [Kaggle - Campus Recruitment](https://www.kaggle.com/datasets/benroshan/factors-affecting-campus-placement)

### Özellikler

| Sütun | Açıklama |
|-------|----------|
| `gender` | Cinsiyet (M/F) |
| `ssc_p` | Ortaokul not yüzdesi |
| `hsc_p` | Lise not yüzdesi |
| `hsc_s` | Lise alanı (Commerce/Science/Arts) |
| `degree_p` | Lisans not yüzdesi |
| `degree_t` | Lisans türü |
| `workex` | İş deneyimi (Yes/No) |
| `etest_p` | İşe alım testi yüzdesi |
| `specialisation` | MBA uzmanlık alanı |
| `mba_p` | MBA not yüzdesi |
| `status` | **Hedef değişken** (Placed/Not Placed) |

---

## 🔍 EDA Bulguları

### Temel İstatistikler
- **Yerleşme Oranı:** %68.8
- **Erkek Yerleşme:** %71.9
- **Kadın Yerleşme:** %63.2

### En Etkili Faktörler

| Faktör | Etki |
|--------|------|
| İş Deneyimi | Deneyimli: %86.5 vs Deneyimsiz: %59.6 |
| Ortaokul Notu | Korelasyon: 0.61 |
| Lise Notu | Korelasyon: 0.49 |
| Lisans Notu | Korelasyon: 0.48 |

---

## 🤖 Kullanılan Modeller

| Model | Accuracy | ROC-AUC |
|-------|----------|---------|
| **Random Forest** | ~87% | ~0.92 |
| Logistic Regression | ~86% | ~0.91 |
| K-Nearest Neighbors | ~84% | ~0.89 |

---

## 📁 Dosya Yapısı

```
student-placement-prediction/
│
├── Ogrenci_Yerlesme_Tahmini.ipynb   # Ana notebook
├── Placement_Data_Full_Class.csv    # Veri seti
├── README.md                        # Bu dosya
├── requirements.txt                 # Gerekli kütüphaneler
└── Proje_Raporu.pdf                 # Akademik rapor
```

---

## 🚀 Kurulum ve Çalıştırma

### 1. Repository'yi Klonla
```bash
git clone https://github.com/ozhangebesoglu/student-placement-prediction.git
cd student-placement-prediction
```

### 2. Gereksinimleri Yükle
```bash
pip install -r requirements.txt
```

### 3. Notebook'u Çalıştır
```bash
jupyter notebook Ogrenci_Yerlesme_Tahmini.ipynb
```

---

## 📈 Sonuçlar

### Model Performansı
- En iyi model **Random Forest** ile **%87** accuracy elde edildi
- ROC-AUC skoru **0.92** ile yüksek ayırt edicilik gösterdi

### Önemli Bulgular
1. **İş deneyimi** yerleşme şansını %27 artırıyor
2. **Erken dönem akademik başarı** (ortaokul/lise) kritik öneme sahip
3. **MBA notu** tek başına belirleyici değil (korelasyon: 0.08)

### Öneriler
- Öğrenciler staj/iş deneyimi edinmeli
- Üniversiteler düşük notlu öğrencilere erken müdahale programları geliştirmeli

---

## 🛠️ Kullanılan Teknolojiler

- **Python 3.8+**
- **pandas** - Veri manipülasyonu
- **numpy** - Sayısal işlemler
- **matplotlib & seaborn** - Görselleştirme
- **scikit-learn** - Makine öğrenmesi

---

## 👤 Hazırlayan

**Özhan Gebeşoğlu**

- 🎓 Mersin Üniversitesi - Bilişim Sistemleri ve Teknolojileri
- 🐙 GitHub: [@ozhangebesoglu](https://github.com/ozhangebesoglu)

---

## 📄 Lisans

Bu proje MIT lisansı altında lisanslanmıştır.

---

*Mersin Üniversitesi - Veri Analizi Dersi Projesi (2025)*
