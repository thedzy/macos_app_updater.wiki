## 📉 Allow Downgrade (`--allow-downgrade`)

The `--allow-downgrade` option allows the installation of an older version of the application even if a newer version is already installed.

### 📝 How It Works:
- By default, the script will **not downgrade** an application. It only installs if the downloaded version is **newer**.
- When `--allow-downgrade` is specified:
  - The version of the downloaded application is compared with the installed version.
  - If the downloaded version is **older**, but this flag is set, the script will still proceed with the installation.

### 🚦 Use Cases:
- Reverting to a known stable version of an application when the latest version has issues.
- Testing older versions for compatibility.

### ✅ Example:
```bash
install_from_web.py --url "https://example.com/application-latest.dmg" --allow-downgrade
```
---

## 🔄 Reinstall (`--reinstall`)

### 📝 How It Works:
- Same as above, the script will **not reinstall** an application. It only installs if the downloaded version is **newer**.
- When `--reinstall` is specified:
  - The application will be reinstalled regardless of version

### 🚦 Use Cases:
- Apps that are actually installers and version number don't apply
- A push is being issued to repair broken installs

### ✅ Example:
```bash
install_from_web.py --url "https://example.com/application-latest.dmg" --reinstall
```
---

## 🚀 Run After Installation (`--run`)

### 📝 How It Works:
- If the app is copied, it will not normally run after
- When `--run` is specified:
  - The application will be launched after copy

### 🚦 Use Cases:
- Apps that are actually installers and need to be open to complete the install
- Apps that continue the installation after opening to install component
- The user is expecting the app
- When using it as a launcher and updater

### ✅ Example:
```bash
install_from_web.py --url "https://example.com/application-latest.dmg" --run
```

---

## 🚫 Blocking Applications (`-b, --blocking-app`)

### 📝 How It Works:
- If the app is copied/installed it can interrupt the currently running app
- When `--blocking-app <appname>` is specified:
  -  The script will not install or download the application if the specified app is running.

### 🚦 Use Cases:
- Installers that cause the app to relaunch and can be disruptive

### ✅ Example:
```bash
install_from_web.py --url "https://example.com/application-latest.dmg" --blocking-app "Application Latest.app"
```

---

## 📁 Blocking Files or Directories (`-B, --blocking-file`)

### 📝 How It Works:
- When `--blocking-file <file>` is specified:
  - The application will not install if the file/directory exists and will not start the download

### 🚦 Use Cases:
- Setting file flags on computers to target/avoid
- Detecting binaries that are incompatible
- Avoiding installation on systems where a specific configuration file indicates incompatibility

### ✅ Example:
```bash
install_from_web.py --url "https://example.com/application-latest.dmg" --blocking-file /usr/local/incompatible-app
```

---

## ✅ Required Files or Directories (`-R, --required-file`)

### 📝 How It Works:
- When `--required-file <file>` is specified:
  - The application will only install if the file/directory exists and otherwise will not start the download

### 🚦 Use Cases:
- Setting file flags on computers to target/avoid
- Detecting binaries that are installed and not required
- Detecting pre-requisites

### ✅ Example:
```bash
install_from_web.py --url "https://example.com/application-latest.dmg" --required-file /user/local/required-files
```


---

## 🔤 Case-Insensitive Blocking (`-i, --blocking-case-insensitive`)

### 📝 How It Works:
- When looking for an app running it is a case sensitive match
- When `--blocking-case-insensitive` is specified:
  - The application will match upper and lower case the same
  - Example: `Termainal.app` and `termainal.app`, will both match ``Termainal.app`

### 🚦 Use Cases:
- Ensuring consistent behaviour in environments where app names might have inconsistent casing.
- *Not* generally recommended

### ✅ Example:
```bash
install_from_web.py --url "https://example.com/application-latest.dmg" --blocking-case-insensitive
```
