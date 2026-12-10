# Diyabet Risk Tahmini

Pima Indians Diabetes veri seti üzerinde, bir kişinin bazı sağlık ölçümlerine göre beş yıl içinde diyabet geçirme riskini tahmin eden basit bir makine öğrenmesi projesi.

> **Uyarı:** Bu bir eğitim ve prototip projesidir. Tıbbi tanı, tedavi ya da klinik karar için kullanılmamalıdır.

## Veri

- **Kaynak:** Pima Indians Diabetes veri seti. Veri, 21 yaş ve üzeri 768 kadını içerir.
- **Hedef sütun:** `Outcome` (1: diyabet, 0: sağlıklı). Veride sağlıklı kişiler yaklaşık %65, diyabetliler yaklaşık %35.
- **Özellikler:** Pregnancies, Glucose, BloodPressure, SkinThickness, Insulin, BMI, DiabetesPedigreeFunction, Age.

## Veri Seti Hakkında

Veri, Amerika'daki Arizona eyaletinde yaşayan Pima topluluğu üzerinde yürütülen uzun süreli bir çalışmadan gelir. Bu topluluğun diyabet oranının yüksek olması nedeniyle, 1965'ten beri Amerika'daki NIDDK (Ulusal Diyabet, Sindirim ve Böbrek Hastalıkları Enstitüsü) tarafından izlenmektedir. Çalışmada katılımcılar düzenli aralıklarla standart muayenelerden geçmiş, bu muayenelerde oral glukoz tolerans testi de yapılmıştır. Diyabet tanısı, Dünya Sağlık Örgütü ölçütlerine göre konmuştur.

Veri seti, bu çalışmanın 21 yaş ve üzeri kadınlardan oluşan bir alt kümesidir.

**Sütunların anlamı:**

| Sütun | Açıklama |
|---|---|
| Pregnancies | Hamilelik sayısı |
| Glucose | Oral glukoz tolerans testinde 2. saatteki plazma glukozu (mg/dL) |
| BloodPressure | Diyastolik kan basıncı (mm Hg) |
| SkinThickness | Triceps deri kıvrım kalınlığı (mm) |
| Insulin | 2. saatteki serum insülin değeri (mu U/ml) |
| BMI | Vücut kitle indeksi (kg/m²) |
| DiabetesPedigreeFunction | Ailesel diyabet geçmişine dayalı risk skoru |
| Age | Yaş (yıl) |
| Outcome | Beş yıl içinde diyabet başlangıcı (1: evet, 0: hayır) |

## Veri Temizliği

Glukoz, kan basıncı, cilt kalınlığı, insülin ve BMI sütunlarında 0 değerleri vardı. Bu değerler fizyolojik olarak mümkün olmadığı için eksik veri olarak kabul edildi.

| Sütun | Eksik (0) sayısı |
|---|---|
| Glucose | 5 |
| BloodPressure | 35 |
| SkinThickness | 227 |
| Insulin | 374 |
| BMI | 11 |

Eksik değerler, **yalnızca eğitim verisinden** hesaplanan medyan ile dolduruldu. Aynı medyan test verisine uygulandı. Böylece test verisinden bilgi sızması önlendi.

## Yöntem

1. Veri, %80 eğitim ve %20 test olacak şekilde ayrıldı (`stratify` ile sınıf oranları korundu).
2. Model: `StandardScaler` + `LogisticRegression(class_weight="balanced")`. Pipeline kullanıldığı için ölçekleyici yalnızca eğitim verisiyle öğrenir.
3. Sınıflandırma eşiği, eğitim verisi üzerinde 5 katlı çapraz doğrulama ile seçildi.

## Eşik Seçimi

Model, bir kişinin diyabetli olma olasılığını verir. Bu olasılığın hangi noktadan sonra "diyabetli" sayılacağı bir eşikle belirlenir. Bu projede tarama amacı gözetildiği için, diyabetli kişileri kaçırmamak öncelikli tutuldu.

**Eğitim verisi (çapraz doğrulama):**

| Eşik | Kaçırılan | Yanlış alarm | Recall |
|---|---|---|---|
| 0,3 | 22 | 187 | 0,90 |
| 0,4 | 41 | 132 | 0,81 |
| 0,5 | 64 | 82 | 0,70 |
| 0,6 | 77 | 53 | 0,64 |

**Seçilen eşik: 0,4.** Recall ile yanlış alarm arasında makul bir denge sağlıyor. Bu bir değer tercihidir, teknik bir zorunluluk değildir.

## Test Sonuçları

Eşik 0,4 ile test setinde (154 kişi) elde edilen sonuçlar:

- **Confusion matrix:** Gerçekte sağlıklı 100 kişiden 75'i doğru, 25'i yanlış alarm. Gerçekte diyabetli 54 kişiden 38'i yakalandı, 16'sı kaçırıldı (eşik 0,5 için).
- **Recall (diyabetli):** 0,83 (eşik 0,4), 0,70 (eşik 0,5)
- **ROC-AUC:** 0,81

**Not:** Test setine, eşik kararını vermeden önce bakılmıştı. Bu nedenle test sonuçları tamamen bağımsız bir değerlendirme sayılmaz. Eşik kararının dayanağı çapraz doğrulamadır. Test sonuçları yalnızca bilgi amaçlı verilmiştir.

## Sınırlamalar

- Veri yalnızca 21 yaş üstü Pima topluluğundan kadınları içerir, genellenebilirlik sınırlıdır.
- Test setinde yalnızca 54 diyabetli kişi var, bu nedenle 1-2 kişilik farklar anlamlı olmayabilir.
- Veri seti eski ve tek bir topluluğa ait. Klinik bir validasyon yapılmadı.

## Kurulum

```bash
git clone https://github.com/cerenklc/diyabet-risk-tahmini.git
cd diyabet-risk-tahmini

python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install pandas scikit-learn matplotlib jupyter
```

Veri dosyası (`data/diabetes.csv`) repoyla birlikte gelir. Notebook'u çalıştırmak için:

```bash
jupyter notebook
```

Ardından `01_kesifsel_analiz.ipynb` dosyasını aç.

## Veri Kaynağı

Veri, [jbrownlee/Datasets](https://github.com/jbrownlee/Datasets) deposundaki `pima-indians-diabetes.data.csv` dosyasından alındı. Dosyada sütun başlıkları yoktu, başlık satırı projede eklendi.
