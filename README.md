# 2B CNN ile LSB Matching Steganografi Tespiti (`steganografi-tespiti-cnn`)

Siber güvenlik ve dijital adli bilişim odaklı bu çalışma; **LSB Matching** yöntemiyle gizli veri gömülmüş (`Stego = 1`) ve taşıyıcı (`Cover = 0`) örneklerin **2 Boyutlu Evrişimsel Sinir Ağı (2B CNN)** mimarisiyle sınıflandırılmasını ve farklı doluluk oranlarına (`payload`) göre hata analizini kapsar.

## Bağlantılar ve Kaynaklar
* **Google Colab Defteri:** [steganografi_tespiti_cnn.ipynb](https://colab.research.google.com/drive/1XvE7RILaOE-cuxetRriglrX66SwJv1WF?usp=sharing)
* **GitHub Deposu:** [furkanince48/steganografi-tespiti-cnn](https://github.com/furkanince48/steganografi-tespiti-cnn)
* **Veri Seti:** Kaggle — *Multi-Payload LSB Matching Stego Data* (`ad9190/multi-payload-lsb-matching-stego-data`)

## Veri Hazırlama ve Model Mimarisi
* **Dengeli Alt Küme:** `4.000 Cover` ve `4.000 Stego` (`0.05` ile `1.00` arası 20 `payload` seviyesinden dengeli seçilmiş toplam `8.000` örnek).
* **Veri Bölünmesi:** Katmanlı (`stratified`) ayrım ile `%70 Train (5.600)`, `%15 Validation (1.200)` ve `%15 Test (1.200: 600 Cover, 600 Stego)`.
* **2B Özellik Matrisi:** `StandardScaler` (yalnızca eğitim kümesine fit edilmiş) ardından `[-5.0, 5.0]` kırpma, `[0, 1]` ölçekleme ve sıfır dolgu ile `(42, 42, 1)` gri tonlamalı matris dönüşümü.
* **2B CNN Mimarisi:** `Conv2D(32, 3x3, ReLU)` → `MaxPooling2D(2x2)` → `Conv2D(64, 3x3, ReLU)` → `MaxPooling2D(2x2)` → `Flatten` → `Dropout(0.35)` → `Dense(64, ReLU)` → `Dense(1, Sigmoid)` (`Adam(1e-3)`, `binary_crossentropy`, `batch_size=64`, `10 epoch`).

## Test Değerlendirmesi (`n = 1.200`)
* **Genel Test Doğruluğu (Accuracy):** `0.6492` (`%64,92`)
* **Cover (0):** Precision `0.7878` | Recall `0.4083` | F1-Score `0.5379` (Support: `600`)
* **Stego (1):** Precision `0.6007` | Recall `0.8900` | F1-Score `0.7173` (Support: `600`)
* **Confusion Matrix:** `TN = 245`, `FP = 355`, `FN = 66`, `TP = 534`

## Görsel Çıktılar
* ![Cover vs Stego 2B Matris](gorseller/cover_vs_stego_2d.png)
* ![Eğitim ve Doğrulama Eğrileri](gorseller/train_val_curves.png)
* ![Confusion Matrix](gorseller/confusion_matrix.png)
* ![Payload Bazlı Stego Recall](gorseller/payload_recall_chart.png)

## Depo Yapısı
* `README.md` — Proje özeti, metodoloji, test sonuçları ve bağlantılar.
* `Steganografi_CNN_Proje_Raporu.docx` — Detaylı proje raporu.
* `steganografi_tespiti_cnn.ipynb` — Veri ön işleme, 2B CNN eğitimi ve test değerlendirme defteri.
* `gorseller/` — `cover_vs_stego_2d.png`, `train_val_curves.png`, `confusion_matrix.png` ve `payload_recall_chart.png` dosyaları.