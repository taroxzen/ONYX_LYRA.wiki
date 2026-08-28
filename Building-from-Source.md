# 🛠️ Kaynak Koddan Geliştirme / Building from Source

> 🌐 **Dil / Language:** 🇹🇷 **[Türkçe (Ana Dil)](#-türkçe-geliştirici-kılavuzu)** | 🇬🇧 **[English (Build Guide)](#-english-build-guide)**

---

# 🇹🇷 Türkçe (Geliştirici Kılavuzu)

Bu kılavuz, ONYX LYRA projesini kaynak koddan derlemek, geliştirmek ve yeni özellikler eklemek isteyenler içindir.

## 🧰 Gerekli Araçlar
1. **[.NET 10.0 SDK](https://dotnet.microsoft.com/download)** veya üzeri.
2. **Visual Studio 2022** (v17.10+) veya **VS Code** (C# Dev Kit & Avalonia eklentileri ile).
3. **Avalonia UI Previewer** (XAML arayüzünü canlı önizlemek için).

---

## 💻 Derleme Adımları

```bash
# 1. Depoyu klonlayın
git clone https://github.com/taroxzen/ONYX_LYRA.git
cd ONYX_LYRA

# 2. Bağımlılıkları geri yükleyin
dotnet restore

# 3. Release modunda derleyin
dotnet build -c Release

# 4. Bağımsız Tek Dosya EXE olarak paketleyin
dotnet publish LyraRGB.csproj -c Release -r win-x64 --self-contained false -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -o publish
```

---
---

# 🇬🇧 English (Build Guide)

Step-by-step instructions for cloning, restoring dependencies, compiling with .NET 10, and publishing single-file binaries.
