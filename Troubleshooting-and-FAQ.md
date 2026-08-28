# ❓ Sorun Giderme ve Sık Sorulan Sorular / Troubleshooting & FAQ

> 🌐 **Dil / Language:** 🇹🇷 **[Türkçe (Ana Dil)](#-türkçe-sorun-giderme)** | 🇬🇧 **[English (Troubleshooting)](#-english-troubleshooting)**

---

# 🇹🇷 Türkçe (Sorun Giderme)

## ⚡ 1. "Bağlantı Bekleniyor..." Uyarısı Alıyorum, Ne Yapmalıyım?
- **Sebep:** Klavyenin USB kablosu tam takılı olmayabilir veya arka planda eski resmi GamePower sürücüsü USB HID portunu meşgul ediyor olabilir.
- **Çözüm:**
  1. Klavyenin USB kablosunu çıkarıp tekrar takın.
  2. Görev Yöneticisi'nden varsa eski `Gamepower LYRA.exe` sürecini sonlandırın. ONYX LYRA açılırken çakışan süreçleri otomatik temizler.
  3. Klavyenin `VID_32C2` ve `PID_0015` olarak Windows Aygıt Yöneticisi'nde göründüğünden emin olun.

---

## ⌨️ 2. Serbest Stil (Freestyle) Tuş Renkleri Klavyede Değişmiyor?
- **Çözüm:**
  1. ONYX LYRA arayüzünde üstten **"Serbest Stil (Tuş Başı)"** butonuna tıklayın.
  2. Fırça renginizi seçip tuşlara tıkladıktan veya **WASD / Gökkuşağı** şablonuna bastıktan sonra **"Profile Kaydet"** butonuna tıklayın.
  3. Renkler 28 baytlık FIFO paketleri halinde klavye belleğine milisaniyeler içinde yazılacaktır.

---

## 🎮 3. Oyun Açıldığında Profil Otomatik Değişmiyor?
- **Çözüm:**
  1. **"Oyun Profilleri"** sekmesine geçin.
  2. Sol listeden açık olan oyununuzu seçip sağdaki profile bağlayın veya oyunun `.exe` dosya adını (örn: `cs2.exe`) manuel olarak ekleyin.
  3. Değişiklikleri Kaydet butonuna tıklayın.
  4. ONYX LYRA arka planda çalışırken oyuna odaklandığınızda profil otomatik devreye girecektir.

---

## 📥 4. Programı Kapattığımda Nereye Gidiyor?
- **Cevap:** ONYX LYRA, oyun profillerinizin kesintisiz çalışması için varsayılan olarak **Windows Bildirim Alanına (System Tray)** küçülür. Görev çubuğunun sağ altındaki yeşil klavye simgesine çift tıklayarak pencereyi geri açabilirsiniz. Tamamen çıkmak için sağ tıklayıp **"Uygulamadan Çık"** diyebilirsiniz.

---
---

# 🇬🇧 English (Troubleshooting)

### Q: Keyboard shows "Waiting for connection"?
- **Fix:** Replug the USB cable and ensure no conflicting OEM software is locking the HID endpoint.

### Q: Freestyle colors not updating?
- **Fix:** Click **"Save to Profile"** or select a template like **WASD / Rainbow** in the Freestyle tab.

### Q: How to completely exit?
- **Fix:** Right-click the green keyboard tray icon in the taskbar and select **"Exit Application"**.
