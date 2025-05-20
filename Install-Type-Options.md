## 🍱 Type (`--type <type>`)

The `--type` tells what ype the download is

### 📝 How It Works:
- By default, download types are automatically detected
- When `--type` is specified:
  - Ignore the detection type and use this type instead

### 🚦 Use Cases:
- When a type cannot be detected
- When a type is incorrectly detected

### ✅ Example:
```bash
install_from_web.py --url "https://example.com/application-latest.dmg" ---type dmg
```

## 🍱 DMG (`--dmg`)

Same as `--type dmg'

### ✅ Example:
```bash
install_from_web.py --url "https://example.com/application-latest.dmg" ---dmg
```

## 🍱 Pkg (`--pkg`)

Same as `--type pkg'

### ✅ Example:
```bash
install_from_web.py --url "https://example.com/application-latest.dmg" ---pkg
```

## 🍱 Zip (`--zip`)

Same as `--type zip'

### ✅ Example:
```bash
install_from_web.py --url "https://example.com/application-latest.dmg" ---zip
```

## 🍱 Tar (`--tar`)

Same as `--type tar'

### ✅ Example:
```bash
install_from_web.py --url "https://example.com/application-latest.dmg" ---tar
```


## 🍣 Supported Package Types

- **[DMG (Disk Image)](#-dmg---dmg)**  
  - A macOS disk image format that can contain applications, installers, or other files. The script automatically mounts, reads, and extracts DMG files to locate the app or package inside.

- **[PKG (Installer Package)](#-pkg---pkg)**  
  - A standard macOS installer package that contains one or more installation components. The script reads, extracts, and determines if installation is necessary.

- **[ZIP (Compressed Archive)](#-zip---zip)**  
  - A compressed archive format that can contain multiple files or folders. The script automatically unzips the archive and searches for the application or installation package.

- **[TAR (Tarball - tar.gz, tar.bz, etc.)](#-tar---tar)**  
  - A standard archive format for bundling files, often compressed with gzip (.tar.gz), bzip2 (.tar.bz2), or other methods. The script extracts the tar archive and searches for the application or package.


## 🍽️ Automatic Package Detection

The script automatically detects the package type of the downloaded file, ensuring seamless installation without requiring user intervention.

### 📝 How It Works:
1. **User-Specified Type:** If you specify a package type using the `--type` option (e.g., `--pkg`, `--dmg`, `--zip`, `--tar`), the script uses that type directly.

2. **File Extension Detection:** If no type is specified, the script attempts to detect the package type based on the file extension:
   - `.dmg` → Detected as DMG
   - `.pkg` → Detected as PKG
   - `.zip` → Detected as ZIP
   - `.tar`, `.tar.gz`, `.tar.bz2` → Detected as TAR

3. **MIME Type Detection:** If the extension is ambiguous or missing, the script uses the file's MIME type to identify it:
   - `application/x-apple-diskimage` → DMG
   - `application/x-xar` → PKG
   - `application/zip` → ZIP
   - `application/x-tar` → TAR

4. **File Signature Detection:** As a last resort, the script reads the file's signature (first few bytes) to identify the type:
   - DMG: Various signatures (Apple Disk Image, Zlib Compressed, etc.)
   - PKG: XAR signature
   - ZIP: PK signature (`0x50 0x4B`)
   - TAR: USTAR header or other TAR signatures

### ✅ Example:
```bash
# Explicitly specify the type
install_from_web.py --url "https://example.com/application-latest.dmg" --type dmg

# Automatically detect the type
install_from_web.py --url "https://example.com/application-latest.dmg"
