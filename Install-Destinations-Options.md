## 📍 PKG Installation Path (`--pkg-path`)

The `--pkg-path <path>` tells where to install the package to

### 📝 How It Works:
- By default, packages get installed to `/`
- When `--pkg-path` is specified:
  - The package will be installed to an alternate location

### 🚦 Use Cases:
- Installing to another drive

### ⚠️ Caution
- This *DOES NOT* dictate where the application is installed but rather the root that the package will install from
- *NOT* Recommended unless you know that this needs to be changed

### ✅ Example:
```bash
install_from_web.py --url "https://example.com/application-latest.dmg" --pkg-path /Volumes/external-drive
```

---

## 📍 PKG Installation Path (`--app-path`)

The `--app-path <path>` tells where to copy the application to

### 📝 How It Works:
- By default, application get copied to `/Applications`
- When `--app-path` is specified:
  - The application will be copied to an alternate location

### 🚦 Use Cases:
- The application is actually an installer
- The application is not a user application and there for system adminstration

### ⚠️ Caution
- Most instances `/Applications` is the correct location

### ✅ Example:
```bash
install_from_web.py --url "https://example.com/application-latest.dmg" --app-path /tmp
```