# ⌨️ Serbest Stil (Tuş Başı RGB) / Freestyle Per-Key RGB

> 🌐 **Dil / Language:** 🇹🇷 **[Türkçe (Ana Dil)](#-türkçe-serbest-stil-kılavuzu)** | 🇬🇧 **[English (Freestyle Guide)](#-english-freestyle-guide)**

---

# 🇹🇷 Türkçe (Serbest Stil Kılavuzu)

**Serbest Stil (Freestyle - Mod 16)** özelliği, GamePower LYRA 63K mekanik klavyenizdeki her bir tuşun RGB aydınlatmasını bağımsız olarak dilediğiniz renge boyamanızı sağlar.

## 🎨 Etkileşimli Klavye Tuş Matrisi

1. **Fırça Seçici:** 9 renkli hızlı paletten fırça renginizi seçin.
2. **Tuş Boyama:** Sanal klavye üzerindeki herhangi bir tuşa tıklayarak anında renklendirin.
3. **Hazır Şablonlar:**
   - 🎮 **WASD:** W, A, S, D tuşlarını kırmızıya, diğer tuşları maviye boyar.
   - ⬆️ **Yön Tuşları:** Ok tuşlarını sarı/mor temasıyla öne çıkarır.
   - 🌈 **Gökkuşağı:** Soldan sağa renk tayfı dağılımı uygular.
   - 🎨 **Tümünü Boya:** Seçili renkle tüm tuşları tek hamlede kaplar.
   - 🗑️ **Temizle:** Tüm tuş aydınlatmasını sıfırlar.
4. **💾 Profile Kaydet:** Oluşturduğunuz tuş renk matrisini o anki aktif profile kaydeder ve donanıma yazar.

---

## ⚡ Donanımsal İletim Mimarisi
- Her tuşun rengi 16-bit **RGB555** formatına dönüştürülür:
  ```csharp
  ushort packed = (ushort)(((b >> 3) << 10) | ((g >> 3) << 5) | (r >> 3));
  ```
- 256 baytlık bellek tamponu `0x5A` tohumlu XOR sağlama toplamıyla (checksum) kilitlenir ve 28 baytlık FIFO paketleri halinde USB HID donanımına aktarılır.

---
---

# 🇬🇧 English (Freestyle Guide)

The **Freestyle (Mode 16)** module allows customizing every single keycap RGB LED individually with fast RGB555 FIFO memory transmission and built-in templates (WASD, Arrows, Rainbow, Brush Fill).
