# 🏗️ Building Binaries, Applications, and PKGs

This guide will walk you through building `install_from_web.py` as a standalone binary, a macOS application, or a macOS installer package (PKG).

---

## 🚀 Building a Standalone Binary

A standalone binary is a single executable file that can be run without any external dependencies, including python.
- Configuration files and be bundled into the binary for run.

### 📝 Requirements:
- Python 3.x installed.
- PyInstaller package.
- Access to the `install_from_web.py` script.

### 📌 Steps:
1. Ensure you have PyInstaller installed.
2. Use the PyInstaller command to build the binary.
3. The resulting binary will be located in the `dist` directory.

### ✅ Code:
```bash
pyinstaller -y /Users/syoung/git/macos_app_updater/installer_bin.spec
```
---

## 🚀 Building a macOS Application

A macOS application is a complete app bundle that can be run directly from the Applications folder and can be run without any external dependencies, including python.
- Configuration files and be bundled into the application for run.


### 📝 Requirements:
- Python 3.x installed.
- PyInstaller package.
- Access to the `install_from_web.py` script.
- Optional: Custom icon (`.icns` file).

### 📌 Steps:
1. Prepare a custom icon (if desired) in `.icns` format.
2. Use the PyInstaller command to build the application.
3. The resulting `.app` bundle will be located in the `dist` directory.

### ✅ Code:
```bash
pyinstaller -y /Users/syoung/git/macos_app_updater/installer_app.spec
```
---

## 🚀 Building a macOS PKG Installer

A macOS PKG installer is a distributable package that can run the code without any external dependencies, including python.
- Configuration files and be bundled into the package for run.

### 📝 Requirements:
- Python 3.x installed.
- PyInstaller package.
- Access to the `install_from_web.py` script.
- `pkgbuild` and `productbuild` tools (included in macOS).

### 📌 Steps:
1. Build the package using the scipt `make_pkg_installer.sh`

### ✅ Code:
```bash
./make_pkg_installer.sh
```
---

## ⚡ Recommended Build Options

- Use a custom icon for better user experience.
- Include necessary configuration files in the build.

### 📌 To make yourself (Binary):
```bash
pyinstaller --onefile install_from_web.py