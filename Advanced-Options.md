# 🌐 [Go to User Agent Setting](#user-agent-setting-user_agent) (`user_agent`)

## 📌 What is a User Agent?
A **User Agent (UA)** is a string of text sent to a web server that identifies the client making the request (in this case, your script). This string tells the server details about your browser, operating system, and device.

### 📌 Why Use a Custom User Agent?
- **Bypass User-Agent Restrictions:** Some websites block or restrict access based on User Agent.
- **Emulate Different Browsers:** You can mimic different browsers (like Chrome, Firefox, or Safari).
- **Access Platform-Specific Downloads:** Some websites serve different files depending on the User Agent (e.g., macOS vs. Windows).

## 📌 How to Set a Custom User Agent
You can set the User Agent in the script using the `--user-agent` option. If not set, a default value (typically a standard Chrome User Agent) is used.

### Example:
```bash
python3 install_from_web.py --url 'https://example.com/download' --user-agent 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/90.0.4430.93 Safari/537.36'