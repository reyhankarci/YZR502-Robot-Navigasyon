YZR502 - MiniGrid Robot Navigasyonu

## Açıklama
MiniGrid-Empty-8x8 ortamında PPO algoritması ile robot navigasyonu öğrenmesi.
YZR502 Robotik Sistemler ve Algoritmalar dersi ödevi.

## Yazar
- **Ad Soyad:** Reyhan KARCI
- **Üniversite:** Ankara Üniversitesi
- **E-posta:** reyhankarci0@gmail.com

## Deney Konfigürasyonları

| Deney | Learning Rate | Gamma | Açıklama |
|-------|-------------|-------|----------|
| Deney 1 | 3e-4 | 0.99 | Varsayılan |
| Deney 2 | 1e-4 | 0.99 | Düşük lr |
| Deney 3 | 3e-4 | 0.95 | Düşük gamma |
| Deney 4 | 5e-4 | 0.95 | Yüksek lr + düşük gamma |

## Sonuç Özeti
Tüm deneyler -125.0 platosunda buluşmuştur. En hızlı yakınsama
Deney 4'te (lr=5e-4, gamma=0.95) gözlemlenmiştir.

## Dosyalar
- `notebook.ipynb` - Colab notebook
- `deney1_grafik.png` - Deney 1 öğrenme eğrisi
- `karsilastirma_grafigi.png` - 4 deney karşılaştırması
  
  ## Linkler
- 📹 YouTube: https://youtu.be/h7r9cKfA6p0

- ## Etiketler
#YZR502 #ReinforcementLearning #Robotics #PPO #MiniGrid
