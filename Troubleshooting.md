## 🐞Common Errors
1. My download is no being detected as DMG (or pkg, etc)
- For some downloads there is no file extension and magic number somtimes overlaps file types
- Consider using the option to specify the file type
2. I am getting a 403 but the page loads fine or curl works fine
- Try different user agents, some websites treat different browser different
- Example `curl/7.79.1` can act different than `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7)` and visa-versa 


## 🐞 Debugging Tips

Debugging is an essential part of ensuring `macos_app_updater` works as expected. This guide will help you understand how to leverage the built-in debugging options for troubleshooting and diagnosing issues.

---

## 🔧 Debugging Options

### **1. Enabling Debug Mode**
- Use the hidden `--debug` option to immediately set the logging level to `DEBUG` (Level 4).
- This provides the most detailed logs and is useful for diagnosing complex issues.

```bash
install_from_web.py --debug --url "https://example.com/app.dmg"
```

### **2. Logging to a File**
- You can direct the logs to a file using the --log option.
- This will log all output to /tmp/app_install.log in addition to the console.
- The file will use the same logging format and levels as the console.

```bash
install_from_web.py --debug --log /tmp/app_install.log --url "https://example.com/app.dmg"
```

## 💬 FAQs
- 

