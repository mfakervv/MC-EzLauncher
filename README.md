# MC EzLauncher 🚀

A lightweight, performance-optimized, and secure custom launcher for **Minecraft: Java Edition**, written in Python.

Легковесный, оптимизированный и безопасный кастомный лаунчер для **Minecraft: Java Edition**, написанный на Python.

---

## 🇬🇧 English Description

**MC EzLauncher** is designed for players who want to get the maximum performance out of their game "out of the box", along with convenient management of game versions, Java runtimes, and accounts.

### ✨ Key Features
*   ⚡ **Performance Optimization**: Automatically applies advanced JVM arguments (G1GC presets) and boosts the game process priority (Windows) to reduce stuttering and maximize FPS.
*   ☕ **Smart Java Management**: The launcher detects the required Java version for the specific Minecraft version (e.g., Java 8 for 1.12.2, Java 17 for 1.20) and helps you download it directly.
*   🔐 **Secure Authentication**:
    *   **Microsoft**: Official OAuth 2.0 login. (Requires an official Minecraft account).
    *   **Ely.by**: Support for the popular third-party authentication service (via authlib-injector).
    *   **Offline**: Classic mode for single-player.
*   📦 **Version Manager**: Download and install any release version of Minecraft directly from the launcher.
*   🎨 **Modern UI**: Built with `CustomTkinter` for a clean, dark-themed, and user-friendly interface.
*   🐍 **Open Source**: 100% transparent Python code.

### ⚠️ Important Disclaimer
*   This launcher **does NOT** bypass Mojang/Microsoft authentication. You must own a legitimate copy of Minecraft to log in via Microsoft and play on official servers.
*   This project is not affiliated with Mojang Studios or Microsoft.

### 🚀 How to Run
1. Install [Python 3.10+](https://www.python.org/downloads/).
2. Clone this repository or download the ZIP.
3. Run `run.bat` (for Windows). *The script will automatically create a virtual environment, install dependencies, and start the launcher.*
4. Or run manually:
   ```bash
   python -m venv venv
   venv\Scripts\activate
   pip install -r requirements.txt
   python main.py
