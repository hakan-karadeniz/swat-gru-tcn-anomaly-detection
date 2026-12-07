# swat-gru-tcn-anomaly-detection
Ağ Bilgi ve Güvenliği Dersi 11. Hafta Ödevidir
# SCADA/ICS Anomali Tespiti: GRU-TCN ile SWaT Çalışması

Ağ Bilgi ve Güvenliği dersi projesi. SWaT su arıtma test düzeneği verisinde,
yalnızca normal veriyle eğitilen bir GRU-TCN modeliyle siber saldırı tespiti.

## İçerik
- `swat_final.ipynb`: veri hazırlama, model, eğitim ve değerlendirme
- `rapor/rapor.pdf`: proje raporu
- `sonuclar/`: grafik ve sonuç tabloları

## Yöntem (kısaca)
Model son 60 saniyeye bakıp sonraki saniyeyi tahmin eder. Tahmin hatası anomali skoru olur.
Eşik, normal doğrulama verisinden seçilir.

## Sonuçlar
| Ölçüt | Değer |
|---|---|
| AUC-ROC | 0,856 |
| F1 (standart) | 0,781 |
| F1 (en uzun saldırı hariç) | 0,343 |
| Yanlış alarm | 1.979 / 395.178 |

Skorun büyük kısmı tek bir 10 saatlik saldırıdan gelir, ayrıntı raporda.

## Veri
SWaT veri seti bu repoda **yoktur**. SUTD iTrust'tan talep edilmelidir:
https://www.sutd.edu.sg/itrust/request-for-datasets/
Notebook, xlsx dosyalarının parquet'e çevrilmiş halini `swat_proje/data` klasöründen okur.

## Çalıştırma
Google Colab'da T4 GPU ile çalıştırılmıştır.
