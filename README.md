

https://github.com/user-attachments/assets/9eb26f8a-78cb-4cf1-8a37-421a4d154790

# TARS 3D — Windows Desktop Widget

![Windows](https://img.shields.io/badge/OS-Windows%2010%20%2F%2011-0078D6?logo=windows&logoColor=white)
![PowerShell](https://img.shields.io/badge/Built%20with-PowerShell%20%2B%20WPF%203D-5391FE?logo=powershell&logoColor=white)
![No EXE](https://img.shields.io/badge/Dependencies-None%20(No%20.exe)-brightgreen)

An interactive, transparent **3D TARS** desktop widget inspired by *Interstellar*, built natively for **Windows** using PowerShell and WPF (`Viewport3D`) — **no `.exe` compilation, no installation, and no external dependencies required.**

## Features
- **True 3D Model:** Hardware-accelerated WPF 3D model with brushed metallic slabs, modular seams, dual black telemetry bands, and the iconic vertical orange `TARS` lettering & Braille dots.
- **3 Animation Modes:**
  - **Walk Mode (Classic TARS):** Mechanical crutch-walk animation.
  - **Star / Wheel Mode:** Iconic fast-spinning pinwheel mode.
  - **Idle Mode:** Subtle zero-gravity breathing motion.
- **Speed Control:** Switch between **Slow**, **Medium**, and **Fast** speeds anytime.
- **Interactive Quotes:** Double-click TARS (or right-click → *Say Quote*) for classic Interstellar lines.
- **Desktop-Friendly:** Transparent background, draggable, resizable with mouse wheel, *Always on Top* toggle, and runs silently in the background.

## Project Structure
```text
├── TARS.bat      # Launcher (double-click to run)
└── tars.ps1      # 3D WPF widget script
```

## Quick Start (Windows 10 / 11)
1. Download or clone this repository:
```bash
git clone https://github.com/<kullanici-adin>/<repo-adin>.git
cd <repo-adin>
```
2. Double-click **`TARS.bat`** — the console window hides automatically and TARS appears on your desktop.

### Controls
| Action | Control |
| :--- | :--- |
| Move widget | Left-click & drag |
| Show a TARS quote | Double-click |
| Resize | Mouse wheel |
| Settings menu (Mode, Speed, Size, Exit) | Right-click |

---

# TARS 3D — Windows Masaüstü Widget'ı

*Interstellar* filminden esinlenilmiş, tamamen **Windows** için PowerShell ve WPF (`Viewport3D`) ile geliştirilmiş şeffaf ve etkileşimli bir **3D TARS** masaüstü widget'ı. **`.exe` derlemesi, kurulum veya ekstra program gerektirmez.**

## Özellikler
- **Gerçek 3D Model:** Fırçalanmış metal bloklar, eklem çizgileri, çift siyah telemetri bandı ve ikonik dikey turuncu `TARS` yazısı ile Braille noktaları.
- **3 Farklı Animasyon Modu:**
  - **Yürüme Modu (Klasik TARS):** Filmdeki mekanik yürüme hareketi.
  - **Yıldız / Tekerlek Modu:** İkonik hızlı dönme modu.
  - **Bekleme Modu:** Hafif hareketli bekleme animasyonu.
- **Hız Kontrolü:** Sağ tık menüsünden **Yavaş / Orta / Hızlı** seçimi.
- **Etkileşimli Replikler:** TARS'a çift tıklayarak (veya sağ tık → *Replik Söyle*) filmdeki repliklerini görüntüleyebilirsiniz.
- **Masaüstü Dostu:** Şeffaf arka plan, sürüklenebilir, fare tekerleğiyle boyutlandırılabilir, *Her Zaman Üstte* seçeneği ve siyah pencere bırakmadan arka planda çalışma.

## Kurulum ve Kullanım (Windows 10 / 11)
1. Depoyu indirin veya klonlayın.
2. **`TARS.bat`** dosyasına çift tıklayın — konsol penceresi otomatik gizlenir ve TARS masaüstünüzde belirir.

### Kontroller
| İşlem | Kontrol |
| :--- | :--- |
| Ekranda taşı | Sol tık + sürükle |
| TARS repliği göster | Çift tık |
| Büyüt / küçült | Fare tekerleği |
| Menü (Mod, Hız, Boyut, Her Zaman Üstte, Kapat) | Sağ tık |
