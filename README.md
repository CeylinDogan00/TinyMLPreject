TinyML Dynamic Tensor Framework
Mikrodenetleyiciler (ESP32, Arduino, STM32) gibi RAM kısıtlı cihazlar için tasarlanmış, Multi-Precision (Çoklu Hassasiyetli) dinamik bir tensör veri yapısıdır. Bu kütüphane, derin öğrenme modellerinin bellek kullanımını optimize etmek için Quantization (Kuantizasyon) tekniklerini kullanır.

🚀 Temel Özellikler
Dinamik Veri Yapısı: Tek bir tensör objesi içinde FLOAT32, FLOAT16 ve INT8 verileri saklayabilir.
Bellek Optimizasyonu: INT8 kuantizasyonu sayesinde standart float dizilerine oranla %75 RAM tasarrufu sağlar.
Low-Level Yaklaşımı: Java'nın ByteBuffer sınıfı kullanılarak C dilindeki union ve pointer mantığına yakın bir bellek yönetimi sunar.
Agentic Mimari: Modüler dosya yapısı sayesinde genişletilebilir ve taşınabilir kod tabanı.

🛠️ Teknik Mimari
Proje, sorumlulukların ayrılması ilkesine (Separation of Concerns) göre 3 temel katmandan oluşur:
Core (DataType & DynamicTensor): Ham baytların (raw bytes) nasıl yönetileceğini ve bellekte nasıl konumlanacağını belirler.
Math (Quantizer): Sayısal verilerin hassasiyet dönüşümlerini (Scaling) yönetir.
App (Main): Oluşturulan yapının TinyML senaryolarında test edildiği uygulama katmanıdır.
