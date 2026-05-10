# END TO END CAR PRICE INTELLIGENCE

## PROJENİN AMACI
> Bu projede elimizdeki araçların verileriyle araç fiyat tahmini ve analizi yapan bir derin öğrenme uygulaması geliştirilmiştir. Makineye yaklaşık 70.000 veri verilerek eğitilmiştir.

## KULLANILAN KONULAR
* Projede veri analizi ve temizleme için **pandas**, **numpy** kütüphaneleri kullanılmıştır.
* Elde edilen verilerden görsel yorumlama yapmak için **matplotlib** kütüphanesi kullanılmıştır.
* Makineyi eğitmek ve derin öğrenmeyi sağlamak için **sklearn**, **tensorflow** ve **keras** kütüphaneleri kullanılmıştır.

## ANALİZ SÜRECİ
* İlk olarak farklı araç markalarından gelen veriler tek bir dataframe'de toplanmıştır.
* Eksik veriler silinmiş, kategorik veriler makinenin öğrenimi için sayısal verilere çevrilmiştir.
* Artık işlemlere hazır olan veri seti derin öğrenme algoritmasına sokulmuş ve makine eğitilmiştir.
* Eğitilen makineyi test etmek amacıyla verinin kendisinde bulunan bir araç fiyat bilgisi hariç tüm bilgileriyle makineye verilmiş ve makine çok az hata yaparak yaklaşık değeri bulmuştur.

## GRAFİKLERİN KARAR SÜRECİNDEKİ ROLÜ
* Eğiteceğimiz modele veriyi vermeden önce görselleştirme yaparak ``outlier`` değerleri kolayca tespit ettik ve daha sonra veriden çıkarttık.
* Eğer bu değerleri çıkartmadan eğitseydik makinenin karar vermesinde negatif etkileri olacaktı.
* Farklı verilerde yine görselleştirme yaparak binlerce satır veri içerisinden eksik veya outlier değerler kolayca tespit edilebilir.

## SONUÇLAR
* Bu proje gerçek hayatta bir araç ilan sitesinde, araç satış bayilerinde ve galerilerde fiyat tahmin yapmak için kullanılabilir.
* Çıktıya göre **üst segment araçlarda** fiyat sapması biraz daha fazla olduğu gözlemlenmiştir. Daha fazla üst segment araç verisi verilerek mevcut sapma uygun seviyelere getirilebilir.
* Korelasyon analizinde araç fiyatını en çok arttıran değer engine size artışı olmuştur. 
* Beklenenin aksine fiyatı aşağı çeken en büyük etken aracın kilometresi değil, düz vites oluşudur. Veri seti ingiltere'deki araçlara aittir bundan dolayı İngiltere pazarında manuel vites araç negatif etki yaratıyor diyebiliriz.
