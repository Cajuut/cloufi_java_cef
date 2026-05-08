# 🌐 ClouFi Java-CEF

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Windows%20x64-blue.svg" alt="Platform">
  <img src="https://img.shields.io/badge/Framework-CEF%20143-orange.svg" alt="Framework">
  <img src="https://img.shields.io/badge/License-BSD-green.svg" alt="License">
</p>

This repository contains the custom build configurations and source adjustments for the **Java Chromium Embedded Framework (JCEF)** used by the **ClouFi** Minecraft client. It is specifically optimized for integration with modern Minecraft environments (1.21.8+).

---

## ✨ Features

- **Custom-Built Native DLLs**: Optimized for performance and stability on Windows 10/11.
- **Latest Chromium Core**: Based on CEF 143, providing modern web standard support and improved security.
- **Tailored for ClouFi**: Seamlessly integrates with the ClouFi browser distribution system.

## 🛠 Build Specifications

The native binaries included in the releases were built using the following environment:

| Component | Specification |
| :--- | :--- |
| **OS** | Windows 11 (x86_64) |
| **Compiler** | Visual Studio 18 2026 |
| **Build System** | CMake 3.20+ |
| **JDK** | OpenJDK 21 |
| **CEF Version** | `143.0.14+gdd46a37+chromium-143.0.7499.193` |

## 🚀 Deployment Workflow

This repository serves as the "Source & Build" hub. The compiled binary artifacts are hosted in our dedicated distribution repository:
👉 [**Cajuut/ClouFi_cef**](https://github.com/Cajuut/ClouFi_cef)

### How to Build (Native)

If you wish to compile the native libraries yourself:

```powershell
# 1. Clone the repository
git clone https://github.com/Cajuut/cloufi_java_cef.git
cd cloufi_java_cef

# 2. Create build directory
mkdir jcef_build
cd jcef_build

# 3. Generate project files
cmake -G "Visual Studio 18 2026" -A x64 ..

# 4. Build the project
cmake --build . --config Release
```

The resulting `jcef.dll` and `jcef_helper.exe` will be located in `jcef_build/native/Release/`.

## 📄 License

This project is based on the [Chromium Embedded Framework](https://bitbucket.org/chromiumembedded/cef) and the [original JCEF](https://bitbucket.org/chromiumembedded/java-cef). All modifications are released under the original BSD-style license.

---

<p align="center">
  Built with ❤️ by <b>Nimbus Development Team</b>
</p>
