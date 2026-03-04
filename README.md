
---

# Car Price Prediction with Regression

Bu proje, Polonya otomobil pazarına ait verileri kullanarak araç fiyatlarını tahmin etmek amacıyla geliştirilmiştir. Veri seti üzerinde keşifsel veri analizi (EDA) yapılmış ve makine öğrenmesi (regresyon) modelleri uygulanmıştır.

## Proje İçeriği

* **car_price.ipynb**: Veri temizleme, görselleştirme ve regresyon modellerinin kurulduğu ana Jupyter Notebook dosyası.
* **car-prices-poland**: Analizde kullanılan veri setini içeren klasör.

## Yapılan Çalışmalar

### 1. Veri Ön İşleme

* Eksik ve hatalı verilerin tespiti ve temizlenmesi.
* Kategorik değişkenlerin modele uygun hale getirilmesi (Encoding).
* Aykırı değerlerin (Outliers) analizi ve baskılanması.

### 2. Keşifsel Veri Analizi (EDA)

* Araç fiyatlarını en çok etkileyen özelliklerin (yıl, kilometre, motor hacmi vb.) belirlenmesi.
* Özellikler arasındaki korelasyonun ısı haritası (Heatmap) ile görselleştirilmesi.

### 3. Makine Öğrenmesi Modelleri

* Fiyat tahmini için regresyon algoritmalarının (Linear Regression, Random Forest vb.) uygulanması.
* Model performansının $R^2$ ve Hata Kareler Ortalaması (MSE) gibi metriklerle değerlendirilmesi.

## Kullanılan Teknolojiler

* **Dil:** Python
* **Kütüphaneler:** Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn.

## Nasıl Çalıştırılır?

1. Bu depoyu klonlayın.
2. Gerekli kütüphaneleri yükleyin: `pip install pandas numpy scikit-learn matplotlib seaborn`.
3. `car_price.ipynb` dosyasını Jupyter Notebook veya VS Code üzerinden çalıştırın.

---

