## 🔨 Url

The `--url <url>` tells where to download the file *or* where to find the link to the download url

### 📝 How It Works:
- By default, the `url` will be used to download the file
- `--url` must be specified:
- When using with `--regex`, the html will be searched for a matching link
- When using with `--code`, the html will be piped into the code to find.generate a link

### ⚠️ Caution
- Thorough testing
- Testing at different times to validate the link is not time based
- Avoid very specific versions

### ✅ Example:
```bash
install_from_web.py --url "https://example.com/application-latest.dmg"
```

## 🪚 Using Regex (`--regex`)
The `--regex` option allows you to specify a regular expression pattern to search the HTML content of the page for the download link.

### 📝 How It Works:
- The HTML content of the specified `--url` is fetched.
- The regex pattern is applied to this HTML content.
- If a match is found, the matched text (usually the download URL) is used.
- If multiple matches are found, the first match is used.

### ⚠️ Caution:
- Regular expressions can be sensitive to changes in page structure.
- Ensure your regex is flexible enough to match the link reliably, even if the page is updated.
- Test the regex regularly to ensure it still works.

### ✅ Example:
```bash
install_from_web.py --url "https://example.com/downloads/" --regex "https://example.com/files/app-v[0-9.]+.dmg"
```

## 🔧 Using Code (`--code`)
The `--code` option allows you to specify a shell command or script to process the HTML content and find the download link.

### 📝 How It Works:
- The HTML content of the specified `--url` is fetched.
- The HTML is piped as standard input to the specified command (using bash).
- The command can be any valid shell command.
- The output of the command is used as the download link.

### ⚠️ Caution:
- Ensure the command is safe to run.
- Test the command thoroughly to ensure it works as expected.
- Be cautious with complex commands that might break if the page structure changes.
- Avoid using commands that depend on external tools unless you are sure they are available on all systems where this script will run.

### ✅ Example:
```bash
install_from_web.py --url "https://example.com/downloads/" --code "egrep -o 'https://example.com/files/app-v[0-9.]+.dmg' | head -n 1"
```