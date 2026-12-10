# YZM101 - Ödev: Algoritma ve Dokümantasyon

* **Öğrenci Adı Soyadı:** Sezgin Efe Körcük
* **Öğrenci Numarası:** ---
* **Seçilen Senaryo:** Senaryo B (Öğrenci Not Değerlendirme)

## 1. Problem Tanımı ve Süreç
Bu sistem, öğrencinin vize ve final notlarını girdi olarak alarak %40 vize ve %60 final ağırlıklarıyla ortalamayı hesaplar. Ortalama 40'ın altındaysa "Kaldı", 40 ve üzerindeyse puan aralığına karşılık gelen harf notunu (CC, CB, BB, AA) çıktı olarak verir.

## 2. Sözde Kod (Pseudocode)
```text
BAŞLA
GİRDİ: Kullanıcıdan vize ve final notlarını oku (vize, final)
Ortalama hesapla: ort = (vize * 0.40) + (final * 0.60)
Ortalama değerini ekrana yazdır
EĞER (ort < 40) İSE: Ekrana "Kaldı (FF)" yazdır
DEĞİLSE EĞER (ort < 60) İSE: Ekrana "Geçti - Harf Notu: CC" yazdır
DEĞİLSE EĞER (ort < 75) İSE: Ekrana "Geçti - Harf Notu: CB" yazdır
DEĞİLSE EĞER (ort < 85) İSE: Ekrana "Geçti - Harf Notu: BB" yazdır
DEĞİLSE: Ekrana "Geçti - Harf Notu: AA" yazdır
BİTİR
```
## 3. Akış Şeması (Flowchart)
![Akış Şeması](assets/flowchart.png)

## 4. Kullanılan Araçlar ve Karşılaşılan Zorluklar
* **Akış Şeması Aracı:** draw.io (app.diagrams.net) / Python Diyagram Üretici
* **Kısa Değerlendirme:** Harf notu aralıkları için ardışık karar yapılarını akış şemasında okunaklı şekilde hizalamak ve Markdown görsel bağlantı yolunu doğru bağlamak en dikkat gerektiren kısım oldu.

## 5. GitHub Depo Bağlantısı
(https://github.com/sezginefesebby/yzm101-odev)
