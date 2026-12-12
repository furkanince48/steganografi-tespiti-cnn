# 2B CNN ile LSB Matching Steganografi Tespiti (`steganografi-tespiti-cnn`)

Siber güvenlik odaklı **steganaliz** çalışması kapsamında, **LSB Matching** yöntemiyle gizli veri gömülmüş (`Stego = 1`) ve temiz (`Cover = 0`) örneklerin **2 Boyutlu Evrişimsel Sinir Ağı (2B CNN)** ile tespit edilmesi ve farklı doluluk oranlarına (`payload`) göre hata analizinin yapılması amacıyla geliştirilmiş projedir.

## Bağlantılar ve Kaynaklar
* **Google Colab Defteri:** [steganografi_tespiti_cnn.ipynb](https://colab.research.google.com/drive/1XvE7RILaOE-cuxetRriglrX66SwJv1WF?usp=sharing)
* **GitHub Deposu:** [furkanince48/steganografi-tespiti-cnn](https://github.com/furkanince48/steganografi-tespiti-cnn)
* **Veri Seti:** Kaggle — *Multi-Payload LSB Matching Stego Data* (`ad9190/multi-payload-lsb-matching-stego-data`)

## Veri Hazırlama ve Model Özeti
* **Dengeli Alt Küme:** `4.000 Cover` + `4.000 Stego` (`0.05` ile `1.00` arası 20 farklı `payload` seviyesinden dengeli seçilmiş toplam `8.000` örnek).
* **Veri Bölünmesi:** Katmanlı ayrım ile `%70 Train (5.600)`, `%15 Validation (1.200)` ve `%15 Test (1.200: 600 Cover, 600 Stego)`.
* **2B Temsil:** `StandardScaler` (yalnızca eğitim kümesine fit edilmiş) sonrası `[-5.0, 5.0]` kırpma, `[0, 1]` ölçekleme ve sıfır dolgu ile `(42, 42, 1)` gri tonlamalı matris dönüşümü.
* **CNN Mimarisi:** `Conv2D(32, 3x3)` → `MaxPooling2D(2x2)` → `Conv2D(64, 3x3)` → `MaxPooling2D(2x2)` → `Flatten` → `Dropout(0.35)` → `Dense(64, ReLU)` → `Dense(1, Sigmoid)` (`Adam(1e-3)`, `binary_crossentropy`, `batch_size=64`, `10 epoch`).

## Test Sonuçları (`n = 1.200`)
* **Genel Test Doğruluğu (Accuracy):** `0.6492` (`%64,92`)
* **Cover (0):** Precision `0.7878` | Recall `0.4083` | F1-Score `0.5379` (Support: `600`)
* **Stego (1):** Precision `0.6007` | Recall `0.8900` | F1-Score `0.7173` (Support: `600`)
* **Confusion Matrix:** `TN = 245`, `FP = 355`, `FN = 66`, `TP = 534`

## Repo İçeriği
* `steganografi_tespiti_cnn.ipynb` — Veri yükleme, `42x42` dönüşüm, 2B CNN eğitimi ve test değerlendirme defteri.
* `Steganografi_CNN_Proje_Raporu_2.docx` — Yönergeye uygun proje raporu.
* `cover_vs_stego_2d.png` — Örnek `Cover` ve `Stego` `42x42` 2B matris görseli.
* `train_val_curves.png` — 10 epoch eğitim/doğrulama `Accuracy` ve `Loss` eğrileri.
* `confusion_matrix.png` — Test kümesi karışıklık matrisi görseli.
* `payload_recall_chart.png` — `0.05–1.00` `payload` seviyelerine göre `Stego Recall` grafiği.