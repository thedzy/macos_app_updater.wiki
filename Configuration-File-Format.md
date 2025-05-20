## 🏗️ Configuration File Format

Configuration files for `install_from_web.py` are written in JSON format, providing a flexible way to define installation options for multiple applications. Each configuration file should contain a JSON object with the following fields:

### JSON Configuration Structure:
```json
{
  "name": "Application Name",
  "url": "https://example.com/application-latest.dmg",
  "regex": null,
  "code": null,
  "file_type": null,
  "pkg_install_path": "/",
  "app_install_path": "/Applications",
  "allow_downgrade": false,
  "reinstall": false,
  "run": false,
  "user_agent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/90.0.4430.93 Safari/537.36",
  "blocking_app": null,
  "blocking_file": null,
  "required_file": null,
  "blocking_app_insensitive": false,
  "log_level": 4,
  "verbosity": -1,
  "log_file": null,
  "comment": "Optional description or note"
}
```
🔧 How It Works:
- Each key represents an option that can be set for the installer.
- If a key is omitted, the default value is used.
- Configuration files allow you to easily manage and update multiple applications by simply editing the JSON files.

## 🔍 Understanding Configuration Options

Configuration options for `install_from_web.py` can be specified in JSON configuration files. These options define how the application should be downloaded, installed, and managed.

### 📍 Where Configuration Files Are Searched:
- **Current Directory (`./`)**: If the script is run in a directory containing `.json` files, they are automatically detected and used.
- **Resources Directory (`./Resources`)**: If a `Resources` directory exists, `.json` files within are also processed.
- **Bundled with App (`./Contents/Resources`)**: For PyInstaller bundles, any JSON files bundled within the app's resources are processed.

### 🚦 Configuration File Prioritization:
- If multiple JSON files are found, they are processed in alphabetical order.
- Settings in each JSON file will override any command-line arguments.
- Settings from each file will override the default values.

---

## 📝 Example Configuration Files

### 📁 Where Example Configuration Files Are Located:
Example configuration files are provided in the `sample_configs` directory of the project.

