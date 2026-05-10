# 🚗 End-to-End Car Price Intelligence
> Bu proje, 100.000'den fazla araç verisini kullanarak, araçların teknik özelliklerine göre piyasa değerini tahmin eden uçtan uca bir derin öğrenme uygulaması oluşturur. Projede ham verinin temizlenmesinden, yapay sinir ağları ile model eğitimine ve modelin performans analizine kadar tüm süreçler kapsanmıştır.

## 📊 Proje Özeti
* Veri Seti: Popüler markaların 100k+ satırlık verileri.
* Kullanılan Teknolojiler: Python, Pandas, Matplotlib, TensorFlow, Scikit-Learn.
* Model: Artificial Neural Networks. 

## 🧹 Veri Temizleme ve İşleme Süreci
* Glob kütüphanesi ile farklı CSV dosyaları dinamik olarak birleştirildi.
* Outlier değerler görselleştirme sonucu farkedildi ve ayıklandı.
* Hangi özelliklerin fiyatı ne yönde etkilediği görselleştirildi.

## 📈 Model Performansı
* Mean Absolute Error (MAE): 2660.08
* Genel Hata Oranı: %15.74
* Gözlem: Model 10k-40k bandındaki araçlarda çok iyi performans gösterirken, yüksek segmentte veri azlığı nedeniyle daha dar tahminler yapmaktadır.