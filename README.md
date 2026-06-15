# MSFT Limit Order Book Price Direction Prediction

Bu proje, LOBSTER formatındaki MSFT limit order book verisinden dakika bazlı piyasa mikro-yapısı özellikleri üreterek bir sonraki dakikadaki mid-price yönünü tahmin etmeyi amaçlamaktadır.

Problem, üç sınıflı sınıflandırma olarak ele alınmıştır:

- `down`: gelecek dakika mid-price değişimi `<= -0.01 USD`
- `flat`: gelecek dakika mutlak mid-price değişimi `< 0.01 USD`
- `up`: gelecek dakika mid-price değişimi `>= 0.01 USD`

## GitHub Deposunun İçeriği

GitHub deposunda projenin temel kod dosyaları yer almaktadır:

- `README.md`
- `requirements.txt`
- Dört adet Jupyter Notebook (`.ipynb`)

Ham veri dosyaları ve notebookların çalıştırılması sırasında oluşturulan büyük ara/final çıktılar dosya boyutu nedeniyle depoya dahil edilmemiştir.

## Depoya Dahil Edilmeyen Dosyalar

Aşağıdaki dosyalar GitHub deposunda yer almamaktadır:

- Ham LOBSTER CSV dosyaları
- Büyük boyutlu PKL ara veri dosyaları
- Feature selection ve modelleme aşamalarında oluşturulan TXT çıktı dosyaları
- Sonuç tablolarını içeren CSV çıktı dosyaları
- PNG grafikler ve diğer görsel çıktılar
- Notebookların Markdown (`.md`) dışa aktarımları
- Cache ve geçici model dosyaları

Bu dosyalar notebooklar aşağıda belirtilen sırayla çalıştırıldığında yeniden oluşturulur.

## Veri Seti

Projede Microsoft Corporation (`MSFT`) hissesine ait tek bir işlem gününü kapsayan LOBSTER örnek verisi kullanılmıştır.

Gerekli ham veri dosyaları:

- `MSFT_2012-06-21_34200000_57600000_message_10.csv`
- `MSFT_2012-06-21_34200000_57600000_orderbook_10.csv`

Veri seti aşağıdaki adresten indirilebilir:

https://data.lobsterdata.com/info/DataSamples.php

Notebookları çalıştırmadan önce ham CSV dosyaları, `1_data_preprocessing.ipynb` dosyasının başında tanımlanan veri yollarına yerleştirilmelidir. Yerel klasör yapısı farklıysa ilgili dosya yolu değişkenleri güncellenmelidir.

## Proje Akışı

Notebooklar numaralandırılmış sırayla çalışacak şekilde hazırlanmıştır.

### 1. Data Preprocessing

Dosya:

- `1_data_preprocessing.ipynb`

Bu aşamada:

- LOBSTER message ve orderbook dosyaları okunur.
- Satır hizası ve zaman sırası kontrol edilir.
- Eksik değer, dummy fiyat ve bid/ask tutarlılığı kontrolleri yapılır.
- Tekrarlanan kayıtlar event türleriyle birlikte incelenir.
- LOBSTER fiyat ölçeği gerçek fiyat seviyesine dönüştürülür.
- Sonraki notebooklarda kullanılacak işlenmiş ara veriler oluşturulur.

Notebook çalıştırıldığında başlıca şu dosyalar üretilir:

- `messages_data.pkl`
- `orderbook_data.pkl`

### 2. EDA and Feature Engineering

Dosya:

- `2_eda_and_feature_engineering.ipynb`

Bu aşamada event seviyesindeki veri dakika seviyesinde toplulaştırılır.

Başlıca özellik grupları:

- mid-price, spread ve relative spread
- event type sayıları
- trade volume ve execution ratio
- ask ve bid depth
- Order Flow Imbalance (`OFI`)
- Level 1, 3, 5 ve 10 order book imbalance
- lag özellikleri
- rolling mean, standard deviation, minimum ve maksimum özellikleri

Hedef değişken, `t` dakikasındaki bilgiler kullanılarak `t+1` dakikasındaki fiyat yönünü tahmin edecek şekilde oluşturulur.

Notebook çalıştırıldığında başlıca şu dosyalar üretilir:

- `minute_agg.pkl`
- `model_df.pkl`
- `model_feature_cols.txt`

Final model veri seti başlangıçta 700 özellik içermektedir.

### 3. Feature Selection

Dosya:

- `3_feature_selection.ipynb`

Veri kronolojik sıra korunarak aşağıdaki şekilde ayrılır:

- Train: ilk `%70`
- Validation: sonraki `%15`
- Test: son `%15`

Feature selection kararlarında test seti kullanılmaz.

Logistic Regression ve LSTM için:

- low variance filtering
- correlation threshold search
- Recursive Feature Elimination (`RFE`)
- Variance Inflation Factor (`VIF`) kontrolü

uygulanmıştır.

LightGBM için importance tabanlı backward feature selection uygulanmıştır.

Notebook çalıştırıldığında başlıca şu dosyalar üretilir:

- `filtered_feature_cols.txt`
- `lgbm_selected_feature_cols.txt`
- `correlation_threshold_results.csv`
- `rfe_feature_count_results.csv`
- `vif_threshold_results_after_rfe.csv`
- `final_filtered_feature_vif_table.csv`
- `lgbm_backward_selection_history.csv`
- `lgbm_backward_removed_features.csv`
- `lgbm_selected_feature_importance.csv`

Logistic Regression ve LSTM için 35, LightGBM için 220 özellik seçilmiştir.

### 4. Modelling

Dosya:

- `4_modelling.ipynb`

Bu aşamada üç model karşılaştırılmıştır:

- Logistic Regression
- LightGBM
- LSTM

LightGBM ve LSTM modellerinde Optuna ile hiperparametre optimizasyonu uygulanmıştır. Model seçimi tamamlandıktan sonra final modeller train ve validation verileri birleştirilerek yeniden eğitilmiş, test seti yalnızca final değerlendirme aşamasında kullanılmıştır.

Notebook çalıştırıldığında başlıca şu çıktılar oluşturulur:

- `logreg_results/`
- `lgbm_results/`
- `lstm_results/`
- `final_model_comparison_test.csv`
- model karşılaştırma grafikleri
- confusion matrix ve değerlendirme görselleri

## Final Test Sonuçları

| Model | Accuracy | Balanced Accuracy | Macro F1 | Weighted F1 | MCC | Macro ROC-AUC |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| LightGBM | 0.3519 | 0.3652 | 0.3147 | 0.3023 | 0.0381 | 0.5266 |
| LSTM | 0.2963 | 0.3044 | 0.2959 | 0.2935 | -0.0468 | 0.4521 |
| Logistic Regression | 0.2963 | 0.3295 | 0.2592 | 0.2468 | -0.0112 | 0.5329 |

LightGBM, test setinde Macro F1, balanced accuracy ve MCC bakımından karşılaştırılan modeller arasında en yüksek sonuçları vermiştir. Bununla birlikte skorlar, sınıflar arasındaki ayrımın sınırlı kaldığını göstermektedir.

## Kurulum

Gerekli Python paketleri `requirements.txt` dosyasında verilmiştir.

Kurulum için:

```bash
pip install -r requirements.txt
```

Notebooklar Jupyter Notebook veya JupyterLab ortamında çalıştırılabilir.

## Çalıştırma Sırası

Notebooklar aşağıdaki sırayla çalıştırılmalıdır:

```text
1_data_preprocessing.ipynb
2_eda_and_feature_engineering.ipynb
3_feature_selection.ipynb
4_modelling.ipynb
```

Her notebook, kendisinden önceki notebook tarafından oluşturulan dosyaları kullandığı için çalışma sırası önemlidir.

Özellikle `3_feature_selection.ipynb` tarafından oluşturulan TXT özellik listeleri, `4_modelling.ipynb` tarafından kullanılmaktadır. Bu TXT dosyaları GitHub deposuna dahil edilmediğinden modelleme notebookundan önce feature selection notebooku çalıştırılmalıdır.

## Yeniden Üretilebilirlik

- Veri kronolojik sıraya göre train, validation ve test dönemlerine ayrılmıştır.
- Test seti feature selection, hiperparametre optimizasyonu veya model seçimi aşamalarında kullanılmamıştır.
- Mümkün olan işlemlerde sabit random seed değerleri kullanılmıştır.
- Notebookların temiz bir kernel üzerinde sırasıyla `Restart Kernel and Run All` seçeneğiyle çalıştırılması önerilir.
- Depoya dahil edilmeyen PKL, TXT, CSV ve PNG çıktıları notebooklar çalıştırıldığında yeniden oluşturulur.

## Dizin Yapısı

GitHub deposunda bulunacak temel dosyalar:

```text
.
├── README.md
├── requirements.txt
├── 1_data_preprocessing.ipynb
├── 2_eda_and_feature_engineering.ipynb
├── 3_feature_selection.ipynb
└── 4_modelling.ipynb
```

Notebookların kod, açıklama ve kayıtlı hücre çıktıları doğrudan `.ipynb` dosyaları üzerinden incelenebilir. Depoya dahil edilmeyen veri ve çıktı dosyaları notebooklar belirtilen sırayla çalıştırıldığında yeniden oluşturulur.

## Önemli Notlar

- Veri yalnızca tek bir işlem gününü kapsadığı için sonuçlar genellenebilir bir trading stratejisi olarak yorumlanmamalıdır.
- Finansal mikro-yapı verisi yüksek gürültü ve sınıf dengesizliği içerdiğinden test performansı sınırlı kalmıştır.
- Projenin temel amacı limit order book verisinden özellik üretimi, feature selection, hiperparametre optimizasyonu ve model karşılaştırma sürecini uçtan uca göstermektir.
- Ayrıntılı yöntem açıklamaları, sonuç yorumları ve AI Usage Disclosure bölümü final raporda sunulmuştur.
