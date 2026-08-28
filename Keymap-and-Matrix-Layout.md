# ⌨️ Tuş Haritası ve Donanım Matrisi / Keymap & Matrix Layout

> 🌐 **Dil / Language:** 🇹🇷 **[Türkçe (Ana Dil)](#-türkçe-tuş-matrisi)** | 🇬🇧 **[English (Keymap Reference)](#-english-keymap-reference)**

---

# 🇹🇷 Türkçe (Tuş Matrisi)

GamePower LYRA 63K klavyesi, standart 63 tuşlu kompakt (60%/65%) ANSI düzenine sahiptir. Her tuş donanımsal olarak bir **Konum Kodu (Location Code: 0 - 119)** ve **HID Tuş Kodu (Key Code)** ile eşleştirilmiştir.

## 📋 63 Tuş Donanım Haritası

| Sıra (Row) | Tuşlar (Key Names) | Konum Kodları (Location Codes) |
| :--- | :--- | :--- |
| **Sıra 0 (Sayılar)** | `Esc`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, `0`, `-_`, `=+`, `Backspace` | `0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 14` |
| **Sıra 1 (QWERTY)** | `Tab`, `Q`, `W`, `E`, `R`, `T`, `Y`, `U`, `I`, `O`, `P`, `[{`, `]}`, `\\|` | `15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 29` |
| **Sıra 2 (ASDFGH)** | `Caps Lock`, `A`, `S`, `D`, `F`, `G`, `H`, `J`, `K`, `L`, `;:`, `'\"`, `Enter` | `30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 44` |
| **Sıra 3 (ZXCVBN)** | `Sol Shift`, `Z`, `X`, `C`, `V`, `B`, `N`, `M`, `,<`, `.>`, `/?`, `Sağ Shift` | `45, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 59` |
| **Sıra 4 (Alt Sıra)** | `Sol Ctrl`, `Sol Win`, `Sol Alt`, `Space (Boşluk)`, `Sağ Alt`, `Sağ Win`, `Menu`, `Sağ Ctrl` | `60, 61, 62, 66, 70, 71, 72, 74` |

---

## 🎨 Renk Bellek Eşleştirmesi (RGB555)
Serbest Stil modunda her tuşun RGB rengi 2 baytlık sözcük olarak `Konum Kodu * 2` ofsetine yazılır.
- **Formül:** `Offset = LocationCode * 2`
- **Tampon Boyutu:** 256 Bayt (120 Tuş Alanı + 14 Bayt Doldurma + 1 Bayt Checksum + 1 Bayt Footer `0xA5`).

---
---

# 🇬🇧 English (Keymap Reference)

Full hardware mapping table for the GamePower LYRA 63K 63-key matrix, including HID ScanCodes, location indexes, and memory offsets.
