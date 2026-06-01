Logisim-Evolution üzerinde tasarlanmış, 4-bitlik ALU, Kontrol Ünitesi ve donanımsal bölücü (DIV) içeren işlemci projesi.

# 4-Bit ALU Processor Design (Logisim-Evolution)

Bu proje, dijital tasarım temelleri kullanılarak sıfırdan geliştirilmiş, 4-bitlik bir İşlemci ve Aritmetik Mantık Birimi (ALU) tasarımıdır.

## Proje Hakkında
Bu tasarım, standart kütüphane blokları yerine temel mantık kapıları ve kendi tasarladığım aritmetik modüller kullanılarak oluşturulmuştur. İşlemci; aritmetik ve mantıksal işlemleri yöneten bir kontrol ünitesine sahiptir.

## Özellikler
- **Aritmetik İşlemler:** ADD, SUB, INC, DEC, DIV (Donanımsal Bölücü).
- **Mantıksal İşlemler:** AND, OR, XOR, NOT.
- **Kontrol Birimi:** Durum makinesi (FSM) tabanlı operasyon yönetimi.
- **Bayrak (Flag) Yönetimi:** Zero, Carry, Sign bayrakları.

## Teknik Detaylar
- **Donanımsal Bölücü:** Ardışık çıkarma algoritması (restoring division) kullanılarak modüler yapıda tasarlandı.
- **Debugging:** Tasarım sürecinde karşılaşılan bit-kayması ve sinyal çakışmaları, canlı simülasyon ve kademeli hata ayıklama yöntemleriyle çözüldü.

## Nasıl Çalıştırılır?
1. [Logisim-Evolution](https://github.com/logisim-evolution/logisim-evolution) programını indirin.
2. `4-Bit-ALU-Processor.circ` dosyasını indirin ve açın.
3. Simülasyonu başlatın, A/B girişlerini belirleyin ve saat (CLK) sinyali ile işlemleri gerçekleştirin.

---
*Erdem Atasoy | Computer Engineering Student*
