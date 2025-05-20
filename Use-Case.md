# 🚀 Deploying, Updating, and Watching

This guide will walk you through how to deploy, update, and monitor applications using `install_from_web.py`. These methods are designed to streamline software management, ensuring that applications stay up-to-date without manual intervention.

---

## 🚀 Deploying

Deploying allows you to distribute `install_from_web` with pre-configured JSON files for each application you wish to manage.

### 📌 How It Works:
- Create a package containing `install_from_web` and all the JSON configuration files.
- Deploy this package to all target devices.
- The script will automatically determine if an application needs to be installed, updated, or left unchanged.

### ✅ Best Practices:
- Include only the configuration files for applications you want to manage.
- Use JSON files in the `sample_configs` directory as a starting point.
- Test configurations before deployment.

### ⚡ Example:
- Package `install_from_web` and JSON files as a standalone binary or app.
- Deploy with MDM (like Jamf, Mosyle, or Intune) or directly copy the files.

---

## 🔄 Updating

Updating can be automated using a launch daemon or cron job. This allows the system to check for updates regularly.

### 📌 How It Works:
- Schedule `install_from_web` to run at a set interval (daily, weekly, etc.).
- The script will automatically check each application against its JSON configuration.
- If a newer version is available, it will download and install it.

### ✅ Best Practices:
- Use a launch daemon for more control over startup and timing.
- Set the script to run in a low-priority mode to avoid system slowdowns.

### ⚡ Example:
- Create a LaunchDaemon in `/Library/LaunchDaemons` with a `plist` file.
- Point the LaunchDaemon to run `install_from_web` with the built configuration files or local.

---

## 👀 Watching for Changes

A watcher is a launch config that monitors a directory for new or modified JSON configuration files and triggers the `install_from_web` binary.

### 📌 How It Works:
- Deploy the `install_from_web` binary with a path for configuration files.
- Create a LaunchDaemon to monitor a directory for changes (new files or modifications).
- When a new configuration file appears, the script runs and processes the new file.

### ✅ Best Practices:
- Use a LaunchDaemon for system-wide watchers and install permissions.
- Set the directory to a network path for local and deploy with MDM